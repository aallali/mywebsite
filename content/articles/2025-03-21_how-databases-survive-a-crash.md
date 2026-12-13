---
title: "How Databases Survive a Crash"
date: 2025-03-21 23:08:16
type: articles
tags: [db, internals, wal, recovery, postgres]
description: "Learn how a database recovers committed data after a crash by reading the PostgreSQL write-ahead log with pg_waldump, killing the server and watching recovery."
keywords: ["write-ahead log", "WAL", "crash recovery", "PostgreSQL WAL", "pg_waldump", "checkpoint", "durability", "database internals"]
active: true
---

## Context
The server is killed in the middle of work: power cut, out of memory, `kill -9`. When it starts again, every transaction that returned `COMMIT` must still be there. This article explains how that works, then we check it on a real PostgreSQL server that we kill on purpose. It continues the Durability part of [Transactions and ACID with Real Failures](/articles/transactions-and-acid-with-real-failures.html).

## Data lives in memory first
A database does not read and write the table file directly for every query. It keeps recently used pages in a cache in memory, called the buffer pool. An `INSERT` changes a page in memory, and the page is marked dirty. The dirty page goes to the data file later, in the background. (How the pages look inside the file is in [How a Database Stores a Table on Disk](/articles/how-a-database-stores-a-table-on-disk.html).)
```c
        memory                              disk
+-----------------------+          +-----------------------+
|     buffer pool       |          |      data file        |
|  +------+  +------+   |  later   |  +------+  +------+   |
|  | page |  | page |   | -------> |  | page |  | page |   |
|  | dirty|  | clean|   |          |  +------+  +------+   |
|  +------+  +------+   |          +-----------------------+
+-----------------------+
```
This is fast, but memory is lost when the process dies. If a commit only changed a page in memory, the commit is gone after the crash.

## Why not write the pages at each COMMIT
The safe and simple idea: at `COMMIT`, write every page touched by the transaction to the data file and flush. It is too slow. One transaction can touch pages in many places of the file (the table, each index), and these writes are random writes. Random writes are slow, on a spinning disk and still slower than sequential ones on an SSD. We would also write a full 8 kB page to save a row of 20 bytes.

## The WAL: log first, data later
The fix is a second file, the write-ahead log (WAL). Before a page is changed, the database appends a small record that describes the change. The log is only ever appended at the end, so the writes are sequential. At `COMMIT`, it flushes the log (and only the log) to disk and then answers the client. The dirty pages can wait.
```c
INSERT row
  |
  +--> change the page in memory (dirty)
  +--> append a record to the WAL buffer: "insert this row in page X"

COMMIT
  |
  +--> append a COMMIT record
  +--> flush the WAL to disk (fsync, with default settings)  <- durable here
  +--> answer "COMMIT" to the client

much later
  +--> write the dirty page to the data file
```
The rule is in the name: the log record must reach the disk before the page it describes. This is why the data file can be behind the log, and why the log is enough to catch up.

## Checkpoints
If the log grew forever, recovery would have to replay everything since the creation of the database. So from time to time the database runs a checkpoint. When it starts, it notes the current WAL position: this is the redo point. Then it writes the dirty pages to the data file, and when this is finished it writes a checkpoint record in the WAL that stores the redo point. Pages that were dirty when the checkpoint started are on disk after it, so recovery only needs the log from the redo point. Pages changed during the checkpoint may or may not be on disk, and that is fine because the log from the redo point covers them. Old WAL before the redo point can be removed or reused when nothing else needs it (archiving, replication).

## Recovery: replay the log
On startup after a crash, the database reads the position of the last checkpoint and replays the log from the redo point to the end. Each record is applied again to the page it describes (redo). A record that was already applied is skipped, because the page remembers the position of the last record that changed it.

What about a transaction that was running at the crash and never committed? PostgreSQL does not undo it. Its rows are written in the table too, but they belong to a transaction that has no commit record, so every query treats them as invisible. Vacuum removes them later. This means recovery is redo only. (The classic design called ARIES also has an undo pass for unfinished transactions. PostgreSQL does not need it.)

One more detail. A page is 8 kB but a disk may write it only in part if the power fails in the middle (a torn page). To protect against this, the first change to a page after a checkpoint writes the whole page image in the WAL (`full_page_writes`, on by default). Replaying the log then rebuilds the page even if the file holds a half-written one.
```c
time ------------------------------------------------------------>

memory      INSERT      COMMIT                   CRASH
(buffer)    page dirty  page still dirty         page lost
               |           |                        |
WAL file    [ckpt][INSERT][COMMIT]                  |   (flushed, survives)
               ^                                    |
               | redo point                         |
                                                    |
data file   old page ...........................    |   page never written
                                                    |
restart                                             +--> read WAL from the redo
                                                         point, redo INSERT and
                                                         COMMIT, page is back
```
In this picture nothing was written to the data file between `COMMIT` and the crash, and nothing is lost: the WAL had it. If the page had been written already, redo is still safe: the page remembers the position of its last change, so the record is skipped.

Now let's watch it happen.

## Setup
We use PostgreSQL 16 in a throwaway Docker container named `dbblog-pg`, and a database `crash_demo`.
```bash
$ psql -U postgres -d crash_demo
crash_demo=# CREATE TABLE accounts(id int PRIMARY KEY, owner text, balance int);
CREATE TABLE
```
We force a checkpoint, so that the log starts from a known place, and we read the current WAL position (the LSN, log sequence number, a byte offset in the log):
```bash
crash_demo=# CHECKPOINT;
CHECKPOINT
crash_demo=# SELECT pg_current_wal_lsn();
 pg_current_wal_lsn 
--------------------
 0/C65FCD8
(1 row)
```
Now one committed transaction with three rows, and the position again:
```bash
crash_demo=# BEGIN;
crash_demo=# INSERT INTO accounts VALUES (1,'alice',100),(2,'bob',50),(3,'carol',75);
INSERT 0 3
crash_demo=# COMMIT;
COMMIT
crash_demo=# SELECT pg_current_wal_lsn();
 pg_current_wal_lsn 
--------------------
 0/C65FEF8
(1 row)
```
The log grew from `0/C65FCD8` to `0/C65FEF8`, which is 544 bytes for the whole transaction. (This is a new page and a new index, so each record is small. In general the first change to a page after a checkpoint logs the full 8 kB page, see `full_page_writes` above.)

## Reading the WAL with pg_waldump
`pg_waldump` decodes the WAL files. We give it the start and end LSN and the file name. The first part of the file name is the timeline, the rest is the position.
```bash
$ cd /var/lib/postgresql/data/pg_wal
$ pg_waldump -s 0/C65FCD8 -e 0/C65FEF8 00000001000000000000000C
rmgr: Heap        len (rec/tot):     71/    71, tx:        830, lsn: 0/0C65FCD8, prev 0/0C65FC60, desc: INSERT+INIT off: 1, flags: 0x00, blkref #0: rel 1663/16503/16504 blk 0
rmgr: Btree       len (rec/tot):     90/    90, tx:        830, lsn: 0/0C65FD20, prev 0/0C65FCD8, desc: NEWROOT level: 0, blkref #0: rel 1663/16503/16509 blk 1, blkref #2: rel 1663/16503/16509 blk 0
rmgr: Btree       len (rec/tot):     64/    64, tx:        830, lsn: 0/0C65FD80, prev 0/0C65FD20, desc: INSERT_LEAF off: 1, blkref #0: rel 1663/16503/16509 blk 1
rmgr: Heap        len (rec/tot):     67/    67, tx:        830, lsn: 0/0C65FDC0, prev 0/0C65FD80, desc: INSERT off: 2, flags: 0x00, blkref #0: rel 1663/16503/16504 blk 0
rmgr: Btree       len (rec/tot):     64/    64, tx:        830, lsn: 0/0C65FE08, prev 0/0C65FDC0, desc: INSERT_LEAF off: 2, blkref #0: rel 1663/16503/16509 blk 1
rmgr: Heap        len (rec/tot):     71/    71, tx:        830, lsn: 0/0C65FE48, prev 0/0C65FE08, desc: INSERT off: 3, flags: 0x00, blkref #0: rel 1663/16503/16504 blk 0
rmgr: Btree       len (rec/tot):     64/    64, tx:        830, lsn: 0/0C65FE90, prev 0/0C65FE48, desc: INSERT_LEAF off: 3, blkref #0: rel 1663/16503/16509 blk 1
rmgr: Transaction len (rec/tot):     34/    34, tx:        830, lsn: 0/0C65FED0, prev 0/0C65FE90, desc: COMMIT ...
```
The timestamp at the end of the `COMMIT` line was replaced by `...` here. Nothing else is changed. There are 8 records. The fields:

| field | meaning |
|---|---|
| `rmgr` | the resource manager that owns the record, and knows how to replay it. `Heap` is the table, `Btree` is an index, `Transaction` is commit and abort |
| `len (rec/tot)` | size of the record in bytes (71 bytes for the first row) |
| `tx` | the transaction id. All 8 records say 830, they belong to the same transaction |
| `lsn` | the position of this record in the log |
| `prev` | the position of the previous record. Each line's `prev` is the `lsn` of the line above |
| `desc` | what the record does: insert a row at slot `off` of the page, add a key to the index, commit |
| `blkref` | which page the record changes: `rel 1663/16503/16504` is tablespace / database / file, and `blk 0` is page 0 of that file |

We can match the file numbers with the catalog:
```bash
crash_demo=# SELECT oid, relname FROM pg_class WHERE relname = 'accounts';
  oid  | relname  
-------+----------
 16504 | accounts
(1 row)

crash_demo=# SELECT pg_relation_filepath('accounts');
 pg_relation_filepath 
----------------------
 base/16503/16504
(1 row)
```
So `16504` is our table. The `Heap` records write to its page 0, one per row (`off: 1`, `2`, `3` are the slots in the page). The `Btree` records go to `16509`, the index of the primary key (found with the same `pg_class` query on `accounts_pkey`, not pasted): one `NEWROOT` for the first key, then one `INSERT_LEAF` per row. The last record, `COMMIT`, is tiny (34 bytes). It is the one that makes the whole transaction count.

What matters is the size: for this transaction, 544 bytes in one sequential append, instead of several 8 kB pages at random places. After a checkpoint the first change of a page costs more, but the writes stay sequential.

## Killing the server
Now we crash it. `SIGKILL` cannot be caught, so PostgreSQL gets no chance to write its dirty pages or to shut down cleanly. A limit of this test: `docker kill` kills the processes only, not the machine. The operating system keeps its own file cache, so the WAL the server wrote is still there at restart, even if it was never fsynced. This demo tests the WAL replay, not `fsync`. The case that `fsync` protects against is a power cut or an OS crash, which we cannot reproduce in a container.
```bash
$ docker kill -s KILL dbblog-pg
$ docker start dbblog-pg
```
The recovery shows in the server log. Here are the lines after the restart. The timestamp at the start of each line and the dates inside the messages are replaced by `...`:
```bash
$ docker logs dbblog-pg
...
... [35] LOG:  database system was interrupted; last known up at ... UTC
... [35] LOG:  database system was not properly shut down; automatic recovery in progress
... [35] LOG:  redo starts at 0/C65FC28
... [35] LOG:  invalid record length at 0/C65FEF8: expected at least 24, got 0
... [35] LOG:  redo done at 0/C65FED0 system usage: CPU: user: 0.00 s, system: 0.00 s, elapsed: 0.00 s
... [33] LOG:  checkpoint starting: end-of-recovery immediate wait
... [33] LOG:  checkpoint complete: wrote 6 buffers (0.0%); 0 WAL file(s) added, 0 removed, 0 recycled; write=0.005 s, sync=0.009 s, total=0.030 s; sync files=4, longest=0.003 s, average=0.003 s; distance=0 kB, estimate=0 kB; lsn=0/C65FEF8, redo lsn=0/C65FEF8
... [1] LOG:  database system is ready to accept connections
```
(Lines about the server version and the listening addresses, and a few `FATAL: the database system is starting up` from our connection checks, are left out.) Our rows:
```bash
crash_demo=# SELECT * FROM accounts;
 id | owner | balance 
----+-------+---------
  1 | alice |     100
  2 | bob   |      50
  3 | carol |      75
(3 rows)
```
All three rows are back. The log tells us how:

- `redo starts at 0/C65FC28` is the redo point of the last checkpoint, our `CHECKPOINT`. It is the WAL position when that checkpoint started, so it is before the checkpoint record itself and before our first insert at `0/C65FCD8`. The records in between belong to the checkpoint (`pg_waldump` on that range shows them; we did not paste the output).
- `redo done at 0/C65FED0` is the position of the last record replayed. It is exactly the `COMMIT` record of transaction 830 from the dump above.
- `invalid record length at 0/C65FEF8` is how recovery finds the end of the log. `0/C65FEF8` is where the next record would start, and there is only zero bytes there. It is the same value as our last `pg_current_wal_lsn()`. This line looks like an error, but it is the normal end.
- The replay went from `0/C65FC28` to `0/C65FED0`, so it covers our inserts from `0/C65FCD8` to the commit.
- At the end, the server runs a checkpoint (`end-of-recovery`) so the next crash will not have to replay the same records again.

## Counter-example: synchronous_commit = off
Durability has a price, the flush at each commit. PostgreSQL lets us skip the wait with `synchronous_commit = off`. The `COMMIT` returns at once and the WAL is flushed a bit later by a background process, the WAL writer, which wakes up every `wal_writer_delay`:
```bash
crash_demo=# SHOW wal_writer_delay;
 wal_writer_delay 
------------------
 200ms
(1 row)
```
So there is a window where a commit was acknowledged but its record is only in memory. The documented bound is up to three times `wal_writer_delay`, so 600 ms here. A busy server loses much less than this maximum, because the WAL writer also flushes when more than `wal_writer_flush_after` (1 MB by default) of WAL is waiting and when the WAL buffers fill. This setting loses recent commits but never corrupts data. We test it: a table `events(n int)`, a file `loop.sql` of 200000 single-row inserts (each one is its own transaction), with `SET synchronous_commit = off;` on the first line. We built it with `seq 1 200000 | sed 's/.*/INSERT INTO events VALUES (&);/'`.
```bash
crash_demo=# CREATE TABLE events(n int);
CREATE TABLE
$ psql -U postgres -d crash_demo -f loop.sql > out.txt &
```
The file `out.txt` receives one `INSERT 0 1` line each time the server acknowledges a commit. After 1.5 seconds we kill the server and restart it:
```bash
$ docker kill -s KILL dbblog-pg
$ docker start dbblog-pg
$ grep -c '^INSERT 0 1' out.txt
41566
```
The client was told `COMMIT` 41566 times. Now we count what survived:
```bash
crash_demo=# SELECT count(*), max(n) FROM events;
 count | max   
-------+-------
 41556 | 41556
(1 row)
```
41556 rows, so ten acknowledged commits are gone. The table has rows 1 to 41556 with no hole: the lost commits are the most recent ones, which is expected because the WAL is sequential and a crash cuts it at one point. The data is consistent, it only went back in time. The loop did about 27,000 commits per second, so ten commits are less than a millisecond of work, far below the 600 ms maximum. The count of acknowledgements comes from the output file, which can lag behind the server, so the real loss may be a little larger or smaller.

As a control we ran the same test with `SET synchronous_commit = on;`. That run is slower (it flushes at each commit), so it ended with fewer commits: 726 acknowledged, and the table had 727 rows with no hole. Nothing acknowledged was lost. The extra row is a commit that the server finished but the output file did not record yet.

Remember the limit from the previous section: `docker kill` does not cut the power. With a real power cut, WAL that was written but not yet fsynced is lost too, so the loss with `off` can be larger than what we measured. With the default `on`, this window does not exist.

## Summary
- Pages are changed in memory and written to the data file later, so a crash loses memory. Writing all the pages at each commit would be slow random I/O.
- The WAL is the fix: append a small record to a sequential log and flush only the log at `COMMIT`. The log is written before the data ("write-ahead").
- A checkpoint notes a redo point when it starts and writes the dirty pages. After a crash, recovery replays the WAL from the redo point to the end (`redo starts at` to `redo done at` in the log), and our committed rows came back. Recovery is redo only: unfinished transactions stay invisible.
- `synchronous_commit = off` skips the flush at commit. It can lose the last acknowledged commits (10 in our test, 600 ms at most by design) but never corrupts data. Our process kill does not test `fsync`, which matters for a power cut.
