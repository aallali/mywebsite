---
title: "VACUUM and the 4-Billion-Transaction Limit"
date: 2025-04-27 11:38:09
type: articles
tags: [db, internals, postgres, vacuum, mvcc]
description: "PostgreSQL transaction IDs are 32-bit and wrap around. See how freezing keeps old rows visible, how VACUUM FREEZE works, and why Sentry and Mailchimp went down."
keywords: ["PostgreSQL transaction ID wraparound", "VACUUM FREEZE", "autovacuum_freeze_max_age", "datfrozenxid", "xid wraparound", "anti-wraparound autovacuum", "Sentry outage", "Mandrill outage"]
active: true
---

## Context
In the previous article, [Where Updated Rows Go: Heap, MVCC and Dead Tuples](/articles/where-updated-rows-go-heap-mvcc-and-dead-tuples.html), we saw that every row version carries two hidden numbers: `xmin`, the ID of the transaction that created it, and `xmax`, the ID of the transaction that deleted it. A query decides what it can see by comparing those IDs with its snapshot, the list of transactions it is allowed to see. This article is about that comparison.

Transaction IDs are stored in 32 bits, so they wrap around. The way PostgreSQL deals with that is one of the few places where a database stops accepting writes to protect itself. Two real companies went through it. On a small database we then watch the counter, the age of each table and database, and what `VACUUM FREEZE` does to a row.

## Transaction IDs are 32-bit numbers
Each transaction that writes something gets the next number from a counter: 731, 732, 733, and so on. This number is the XID. It is stored in every row header as `xmin`, so it has to be small. PostgreSQL uses 32 bits, which gives 2^32 = 4,294,967,296 values (about 4 billion). A busy system can burn through that: at 1,000 write transactions per second, the whole 4 billion space lasts about 50 days. The real deadline is half of that. As the next section shows, a row becomes invisible once the counter is 2^31 (about 2.1 billion) XIDs past it, which is about 25 days at that rate. PostgreSQL starts freezing long before: the default `autovacuum_freeze_max_age` of 200 million is reached after about 2 days (200,000,000 / 1,000 / 86,400 = 2.3).

When the counter reaches the top, it does not stop. It wraps around to the small numbers again. That is the problem: to know if row version A was created before row version B, we cannot simply compare the two numbers any more, because a small number may now mean "very recent".

## Visibility on a circle
PostgreSQL compares XIDs modulo 2^32, as if they were placed on a circle. For any XID, the 2^31 (about 2.1 billion) IDs just before it are "in the past", and the 2^31 IDs just after it are "in the future". (XIDs 0 to 2 are special values and are not compared this way.)

```text
                      NOW (current XID)
                             |
                     .-------+-------.
                 .-'         |         '-.
              .-'            |            '-.
             /     PAST      |    FUTURE     \
            |   (2^31 XIDs)  |   (2^31 XIDs)  |
            |   already      |   not started  |
            |   happened:    |   yet:         |
            |   visible      |   invisible    |
             \               |               /
              '-.            |            .-'
                 '-.         |         .-'
                     '-------+-------'
                             |
                  EDGE: 2^31 XIDs from NOW
      a row that reaches the edge flips from PAST to FUTURE
```
The counter moves clockwise. NOW moves with it, so a row's `xmin` slides from just before NOW toward the edge. Once it crosses the edge it lands in FUTURE.

A row version whose `xmin` is in the past of my snapshot (and committed) is visible. A row version whose `xmin` is in the future is not: that transaction has not happened yet, so I must not see its work.

Now the danger. A row inserted by XID 1000 is fine while the counter is at 5 million. But as the counter moves forward, the distance from 1000 to now grows. XID 1000 stays in the past until the counter reaches 1000 + 2^31 = 2,147,484,648. One more XID and the row looks like it comes from the future.

The row has not changed at all, but it now looks like it was created by a transaction that has not happened yet. It disappears from every query. No error, no warning: the data is just invisible.
```text
age of the row (XIDs since its xmin):  0         1 billion      2^31 - 1       2^31 (about 2.147 billion)
what a query sees:                     visible   visible        visible        "in the future": invisible
```
The data is not lost, but you cannot read it. PostgreSQL does not allow this to happen; it stops instead.

## Freezing
The fix is to mark old row versions as frozen. A frozen row version is treated as older than every XID, always, whatever the counter says. It is out of the circle, so its creation is never a problem again and it will never "move into the future". It can still be deleted like any other row.

The work of freezing is done by `VACUUM`, the same command that cleans dead tuples. While it scans a page, it looks at every row version, and if the `xmin` is old enough and committed, it marks the row as frozen. Since PostgreSQL 9.4 the `xmin` number stays in the header and PostgreSQL sets two bits in `t_infomask`, a 16-bit field of flags in the row header. Before 9.4, VACUUM overwrote `xmin` with a special XID instead. `HEAP_XMIN_COMMITTED` (256) alone means "the creator committed" and `HEAP_XMIN_INVALID` (512) alone means "the creator aborted". Both set together is not a real state, so PostgreSQL uses it to mean frozen: 256 + 512 = 768. We read these bits in the hands-on part.

VACUUM also records progress. Each table has `relfrozenxid` in `pg_class`: a promise that every unfrozen XID in this table is at least this new. Each database has `datfrozenxid` in `pg_database`: the oldest `relfrozenxid` of its tables. The distance between now and these values is the `age`: how many XIDs have been assigned since that XID. It is the number to watch:
```c
age(datfrozenxid) = how many XIDs have been assigned since the oldest unfrozen row
```
The age must stay well below 2^31. VACUUM resets it to a small value by freezing the old rows.

## The settings that drive it
Three settings control when freezing happens:
- `vacuum_freeze_min_age`: how old a row version must be before a normal VACUUM freezes it.
- `vacuum_freeze_table_age`: when `age(relfrozenxid)` of a table passes this (150 million by default, capped at 0.95 * `autovacuum_freeze_max_age`), VACUUM scans the whole table (it normally skips pages that have nothing to clean) and freezes everything eligible.
- `autovacuum_freeze_max_age`: the hard limit. When a table's age passes it, autovacuum, the background process that runs VACUUM for you, starts an anti-wraparound vacuum on that table, even if autovacuum is switched off in the configuration, and even if the table has no dead tuples. Unlike a normal autovacuum, it is not cancelled when it conflicts with other lock requests.

Normal autovacuum, triggered by updates, deletes and (since PostgreSQL 13) inserts, usually freezes rows long before the limit. The anti-wraparound vacuum is the safety net for tables where those vacuums never scanned the old pages: mostly append-only tables with a high `vacuum_freeze_min_age`, or autovacuum that was blocked.

## When the safety net fails
Suppose autovacuum cannot finish: it is blocked, or too slow for the write rate, or the vacuum is held back so that old rows cannot be frozen. The age keeps growing. According to the documentation for PostgreSQL 16 (the [routine vacuuming page](https://www.postgresql.org/docs/16/routine-vacuuming.html)), there are two stages:
- The wraparound point is 2^31 XIDs after the oldest unfrozen XID (the same horizon as above). When the oldest XID is 40 million transactions before that point, the server starts to print a warning that the database must be vacuumed within the remaining number of transactions.
- When fewer than 3 million transactions are left, the server refuses to assign new XIDs. Transactions already running can continue and read-only transactions can start, but anything that writes fails with an error that says the database is not accepting commands to avoid wraparound data loss. `VACUUM` still runs, and it is the way out: run it as a superuser (see the last section). The 3 million margin exists so the administrator can still run `VACUUM` or drop and truncate tables.

The order of events, with the age of the oldest XID:
```text
age:  0 ......... 200M ......... 2,107M ....... 2,144M ... 2,147M (2^31)
                  |              |              |           |
        autovacuum_freeze_max_age   warning       writes stop  wraparound
        (anti-wraparound vacuum)    (40M left)    (3M left)
```

The database stops on purpose. A stopped database is better than one that keeps accepting writes while old rows become invisible. The Sentry post below quotes a margin of about one million; the PostgreSQL 16 docs say three million.

## Two real outages
**Sentry, 2015.** David Cramer's post [Transaction ID Wraparound in Postgres](https://blog.sentry.io/transaction-id-wraparound-in-postgres) describes how Sentry hit the limit. Postgres halts command processing when fewer than about one million transactions remain before the maximum XID. Sentry was down for most of a US working day on 20 July 2015.

**Mailchimp, Mandrill, 2019.** In [What We Learned from the Recent Mandrill Outage](https://mailchimp.com/what-we-learned-from-the-recent-mandrill-outage/), Mailchimp's postmortem describes transaction ID wraparound on one of the five Postgres instances behind Mandrill. A spike of writes on 3 February 2019 came while autovacuum was falling behind, Mailchimp says the database went into a safety shutdown, and the outage lasted from about 05:35 UTC on 4 February to 22:09 UTC on 5 February.

In the Mandrill case the cause was that freezing did not keep up: a write spike came while autovacuum was falling behind. The Sentry post tells the same end of the story, a database that had to stop because it ran out of XIDs. In both, the counter wrapping is normal; what failed is the protection reaching its stop point.

## Hands-on: watching the XID counter
We use a throwaway PostgreSQL container, with default settings. Wait a few seconds for the server to start, then open `psql`:
```bash
docker run -d --name blog-a7 -e POSTGRES_PASSWORD=x postgres:16
docker exec -it blog-a7 psql -U postgres
```
The XID values below (731 and so on) differ on each run; only the differences matter.

First, the three settings from above:
```sql
SHOW autovacuum_freeze_max_age;
SHOW vacuum_freeze_min_age;
SHOW vacuum_freeze_table_age;
```
```text
 autovacuum_freeze_max_age 
---------------------------
 200000000

 vacuum_freeze_min_age 
-----------------------
 50000000

 vacuum_freeze_table_age 
-------------------------
 150000000
```
By default, an anti-wraparound vacuum starts at an age of 200 million, which is about a tenth of the 2^31 limit (9.3%), so there is a lot of room before the real danger.

`txid_current()` returns the XID of the current transaction, and assigns one if there is none yet. Each call outside a transaction is its own transaction, so it moves the counter by one. Inside `BEGIN ... COMMIT`, the same transaction keeps the same XID. (`txid_current()` returns a 64-bit number, epoch and XID; on a new cluster it equals the 32-bit XID.)
```sql
SELECT txid_current();
SELECT txid_current();
BEGIN; SELECT txid_current(); SELECT txid_current(); COMMIT;
```
```text
 txid_current 
--------------
          731

 txid_current 
--------------
          732

BEGIN
 txid_current 
--------------
          733

 txid_current 
--------------
          733

COMMIT
```
Now the age of each database, from `pg_database`. Look at the `age` column; it should be small on a new cluster:
```sql
SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY datname;
```
```text
  datname  | age 
-----------+-----
 postgres  |  11
 template0 |  11
 template1 |  11
```
The age is only 11: the cluster is new. We create a database and a small table with 5 rows, and look at the table's `relfrozenxid` (735 is the XID of the `CREATE TABLE`, the rows come one XID later):
```sql
CREATE DATABASE wrap_demo;
\c wrap_demo
CREATE TABLE t (id int, v text);
INSERT INTO t SELECT g, 'row' FROM generate_series(1,5) g;
SELECT relname, relfrozenxid, age(relfrozenxid) FROM pg_class WHERE relname='t';
```
```text
 relname | relfrozenxid | age 
---------+--------------+-----
 t       |          735 |   2
```

## Hands-on: the frozen bits
The `pageinspect` extension shows the row headers, as in the previous articles. We read `t_xmin` and `t_infomask`, and test if both bits of the mask 768 are set. Look at the `frozen` column:
```sql
CREATE EXTENSION pageinspect;
SELECT lp, t_xmin, t_xmax, t_infomask, (t_infomask & 768)=768 AS frozen
FROM heap_page_items(get_raw_page('t',0));
```
```text
 lp | t_xmin | t_xmax | t_infomask | frozen 
----+--------+--------+------------+--------
  1 |    736 |      0 |       2050 | f
  2 |    736 |      0 |       2050 | f
  3 |    736 |      0 |       2050 | f
  4 |    736 |      0 |       2050 | f
  5 |    736 |      0 |       2050 | f
```
All five rows were created by transaction 736 and none of them is frozen. The mask 2050 is 0x0802: `HEAP_XMAX_INVALID` (0x0800, nobody deleted the row) plus `HEAP_HASVARWIDTH` (0x0002, the row has a text column).

## Hands-on: burning XIDs
To make the age grow, we need many transactions. The counter should jump by about 300,000. A procedure that runs `txid_current()` in a loop, with a `COMMIT` after each iteration, creates one transaction per iteration:
```sql
CREATE PROCEDURE burn(n int) LANGUAGE plpgsql AS $$
BEGIN
  FOR i IN 1..n LOOP
    PERFORM txid_current();
    COMMIT;
  END LOOP;
END $$;

SELECT txid_current();
CALL burn(300000);
SELECT txid_current();
```
```text
 txid_current 
--------------
          739

CALL
 txid_current 
--------------
       300740
```
The counter moved by 300,000. This is nothing compared to 2^31, but it is enough to see the ages move. Look at the two age columns:
```sql
SELECT relname, relfrozenxid, age(relfrozenxid) FROM pg_class WHERE relname='t';
SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY datname;
```
```text
 relname | relfrozenxid |  age   
---------+--------------+--------
 t       |          735 | 300006

  datname  |  age   
-----------+--------
 postgres  | 300018
 template0 | 300018
 template1 | 300018
 wrap_demo | 300018
```
The table's age and the databases' ages are all at about 300,000.

## Hands-on: VACUUM and VACUUM FREEZE
A plain `VACUUM` does not freeze these rows, because they are only 300,000 XIDs old and `vacuum_freeze_min_age` is 50 million. It does move `relfrozenxid` a little, but the age stays high. It moves to 736 because 736 is now the oldest XID that remains in the table (735 was the `CREATE TABLE`):
```sql
VACUUM t;
SELECT relname, relfrozenxid, age(relfrozenxid) FROM pg_class WHERE relname='t';
```
```text
VACUUM
 relname | relfrozenxid |  age   
---------+--------------+--------
 t       |          736 | 300005
```
Now `VACUUM (FREEZE, VERBOSE)`. `FREEZE` makes VACUUM freeze every row it can, no matter how young (it behaves as if `vacuum_freeze_min_age` was 0). We keep the lines about the table `t` and cut the rest. The two lines that matter are `new relfrozenxid` and `frozen`:
```sql
VACUUM (FREEZE, VERBOSE) t;
```
```bash
INFO:  aggressively vacuuming "wrap_demo.public.t"
INFO:  finished vacuuming "wrap_demo.public.t": index scans: 0
pages: 0 removed, 1 remain, 1 scanned (100.00% of total)
tuples: 0 removed, 5 remain, 0 are dead but not yet removable
removable cutoff: 300741, which was 0 XIDs old when operation ended
new relfrozenxid: 300741, which is 300005 XIDs ahead of previous value
frozen: 1 pages from table (100.00% of total) had 5 tuples frozen
```
The five rows were frozen, and `relfrozenxid` jumped from 736 to 300741. The age of the table and the row bits confirm it:
```sql
SELECT relname, relfrozenxid, age(relfrozenxid) FROM pg_class WHERE relname='t';
SELECT lp, t_xmin, t_infomask, (t_infomask & 768)=768 AS frozen
FROM heap_page_items(get_raw_page('t',0));
```
```text
 relname | relfrozenxid | age 
---------+--------------+-----
 t       |       300741 |   0

 lp | t_xmin | t_infomask | frozen 
----+--------+------------+--------
  1 |    736 |       2818 | t
  2 |    736 |       2818 | t
  3 |    736 |       2818 | t
  4 |    736 |       2818 | t
  5 |    736 |       2818 | t
```
The mask went from 2050 to 2818. 2818 is 0x0B02, and the difference is 768 = 256 + 512: after `VACUUM FREEZE` both bits are set, which PostgreSQL reads as frozen. The `t_xmin` is still 736, but the row is now treated as older than any XID.

One detail: 2050 is the mask right after the `INSERT`. In a separate run on a fresh table of 5 rows, a plain `SELECT` already changed it from 2050 to 2306 (0x0902), because reading the rows sets the `HEAP_XMIN_COMMITTED` hint bit (256). The mask stayed 2306 after a plain `VACUUM`, and `VACUUM FREEZE` made it 2818. So the `HEAP_XMIN_INVALID` bit (512) is the one that completes the frozen state.

The age of the database did not change yet:
```sql
SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY datname;
```
```text
  datname  |  age   
-----------+--------
 postgres  | 300018
 template0 | 300018
 template1 | 300018
 wrap_demo | 300018
```
This is expected: `datfrozenxid` is the minimum over all the tables of the database, and the system catalogs of `wrap_demo` are still old. A database-wide `VACUUM FREEZE` freezes them too. We run it in `postgres` first, then in `wrap_demo`:
```sql
VACUUM FREEZE;
SELECT datname, age(datfrozenxid) FROM pg_database ORDER BY datname;
```
```text
-- connected to postgres:
  datname  |  age   
-----------+--------
 postgres  |      0
 template0 | 300018
 template1 | 300018
 wrap_demo | 300018

-- then connected to wrap_demo:
  datname  |  age   
-----------+--------
 postgres  |      0
 template0 | 300018
 template1 | 300018
 wrap_demo |      0
```
Each database has to be vacuumed on its own: a `VACUUM` only works on the database it is connected to. Here `template0` and `template1` are still at 300,018, because we did not vacuum them. `template0` does not accept connections, so you cannot run `VACUUM` there by hand; autovacuum handles it, and only when its age reaches `autovacuum_freeze_max_age`. A wraparound problem is cluster-wide because the stop limit uses the oldest `datfrozenxid` of all the databases.

We remove the container:
```bash
docker rm -f blog-a7
```

## What to watch in production
- `age(datfrozenxid)` per database, and `age(relfrozenxid)` per table, compared with `autovacuum_freeze_max_age` (the default 200 million) and with the 2^31 limit. An alert should fire well before the 40 million warning from the server.
- Anything that blocks the freezing: a transaction left open for hours, a replication slot (or a standby with `hot_standby_feedback`) that holds back the xmin horizon, or a prepared transaction that nobody committed (`PREPARE TRANSACTION` leaves it open until someone commits it). They hold back the oldest XID that VACUUM may freeze, so the age keeps growing even when autovacuum runs.
- Autovacuum that cannot keep up: very large tables, too few workers, or a vacuum throttled too much. In the Mandrill story, autovacuum fell behind during a write spike.
- If the limit is close, run `VACUUM` on the oldest tables first. As the documentation says, it must be run by a superuser (a role that bypasses all permission checks), otherwise it skips the system catalogs and does not advance `datfrozenxid`.

## Summary
- XIDs are 32-bit and compared on a circle: 2^31 are in the past and 2^31 are in the future. A row that gets too old would flip into the future and vanish.
- `VACUUM` freezes old rows, and `age(datfrozenxid)` and `age(relfrozenxid)` show how far behind it is. In our test, 300,000 burned transactions gave an age of 300,018, and `VACUUM FREEZE` brought it back to 0.
- Autovacuum is forced at `autovacuum_freeze_max_age` (200 million by default). If it still fails, PostgreSQL warns 40 million transactions before the limit and stops assigning new XIDs 3 million before it. Sentry in 2015 and Mandrill in 2019 both went down when the XID limit was reached.
