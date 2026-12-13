---
title: "Where Updated Rows Go: Heap, MVCC and Dead Tuples"
date: 2025-04-09 20:13:44
type: articles
tags: [db, internals, postgres, mvcc, storage]
description: "See what a PostgreSQL UPDATE really writes: a new row version in the heap, dead tuples until VACUUM, index entries, and HOT updates, checked with pageinspect."
keywords: ["PostgreSQL UPDATE", "MVCC", "dead tuples", "VACUUM", "HOT update", "heap-only tuple", "pageinspect", "write amplification", "ctid"]
active: true
---

## Context
We usually think that `UPDATE` changes a row in place. In PostgreSQL it does not. It writes a new copy of the row and leaves the old copy where it was. This explains table bloat, why `VACUUM` exists, and why some updates cost much more than others.

This article builds on [How a Database Stores a Table on Disk](/articles/how-a-database-stores-a-table-on-disk.html) (pages and ctids), [Why Indexes Make Queries Fast](/articles/why-indexes-make-queries-fast.html) (what an index entry points to) and [Transactions and ACID, With Real Failures](/articles/transactions-and-acid-with-real-failures.html) (snapshots). We check everything on a real PostgreSQL 16 database with the `pageinspect` extension. The cost of this design was also the subject of a well known complaint from Uber's engineers in 2016, which we look at below.

## An UPDATE writes a new row version
Each row version in the heap (the table file) carries two transaction ids in its header:
- `xmin`: the transaction that created this version.
- `xmax`: the transaction that deleted or replaced it (0 if nobody did).

An `UPDATE` is a delete of the old version plus an insert of a new one. The old version gets an `xmax`, and its `ctid` field is changed to point at the new version. In the diagrams, `lp` is the line pointer, the slot number of a row version inside the page:
```text
before:   page 0
          lp 1: [xmin=734 xmax=0   ctid=(0,1)] alice, note=a

UPDATE ... SET note='a2' WHERE id=1      (transaction 735)

after:    page 0
          lp 1: [xmin=734 xmax=735 ctid=(0,4)] alice, note=a    old version
                                       |
                                       v
          lp 4: [xmin=735 xmax=0   ctid=(0,4)] alice, note=a2   new version
```
The old versions of one row form a chain, from the oldest to the newest. Space in the page is used by both versions until something cleans the old one.

## Why: readers do not wait for writers
This design is called MVCC (multi version concurrency control). Remember from the ACID article that a transaction sees a snapshot. A reader that started before the update must keep seeing the old value, and a reader that starts after must see the new one. If the update overwrote the row, the first reader would lose its data, or we would need a lock to make one side wait.

With versions, nobody waits. Each version is visible to a transaction only if its `xmin` is committed in the transaction's snapshot and its `xmax` is not. Readers never block writers and writers never block readers (writers still block other writers on the same row). The price is that old versions pile up. A version that no running transaction can see anymore is a dead tuple. It still takes space until it is cleaned. `VACUUM` (or autovacuum, which runs it in the background) cleans dead versions everywhere and removes their index entries. A nearly full page can also clean its own dead HOT versions on the fly, which is called pruning (more on HOT below).

## Indexes point at ctids
An index entry does not store the row. It stores the key and the ctid of a row version, as we saw in the index article:
```text
index on name                heap page 0
  alice  -> (0,1)  ------->  lp 1: alice  (old version)
  bob    -> (0,2)            lp 2: bob
  carol  -> (0,3)            lp 3: carol
```
When an update creates a new version at a new ctid, every index of the table needs a new entry pointing at it, even an index on a column that did not change. The old entries usually stay until vacuum removes them. So an update on a table with five indexes writes one heap tuple and five index entries, one per index. We call this write amplification: one logical change causing several physical writes.

This is the cost Uber described in 2016 in [Why Uber Engineering Switched from Postgres to MySQL](https://www.uber.com/blog/postgres-to-mysql-migration/). Their point was that in the PostgreSQL version they used, indexes refer to the physical location of a row version, so when a version moves, every index must change. The same post also criticised how replicas apply the physical log of changes, and says itself that the critique may be dated.

## HOT: heap-only tuples
HOT, added in PostgreSQL 8.3 (2008), skips the index work for some updates. A HOT (heap-only tuple) update applies when two things are true:
- no indexed column changed, and
- the new version fits in the same heap page as the old one.

It does not help when an indexed column changes. Then the indexes keep pointing at the old version, and the old version points to the new one through its ctid:
```text
index on name
  alice -> (0,1)
              |
              v
   page 0
   lp 1: old version  --ctid--> lp 4: new version   (heap only, no index entry)
```
A reader follows the index to lp 1, then walks the chain to the version it can see. No index is touched. Once the old version is dead, a page can free its storage by itself (pruning) and turn lp 1 into a redirect to lp 4. That is why a HOT chain does not grow forever and why the index entry never has to change.

HOT also needs room in the same page. A page packed full by the first insert has none, so most updates there are not HOT, and the `fillfactor` storage option leaves room on purpose. Once old HOT versions are dead, a page can free their space by itself, so a full table is not blocked forever.

## How InnoDB does it
MySQL's InnoDB usually updates the row in place in its primary (clustered) index. It copies the old values to an undo log, and readers that need an older snapshot rebuild the old version from there. Its secondary indexes store the primary key and not a physical location, so an update that does not change indexed columns does not touch the secondary indexes. The cost moves elsewhere: undo records must be kept and purged, and a secondary index lookup goes through the primary key.

## Hands-on: setup
We start a throwaway container and enable `pageinspect`, which lets us read raw heap and index pages from SQL.
```bash
docker run -d --name blog-a6 -e POSTGRES_PASSWORD=x postgres:16
docker exec -it blog-a6 psql -U postgres
```
```sql
CREATE EXTENSION pageinspect;
CREATE TABLE t (id int PRIMARY KEY, name text, note text);
CREATE INDEX t_name_idx ON t (name);
INSERT INTO t VALUES (1,'alice','a'),(2,'bob','b'),(3,'carol','c');
```
The table has two indexes: the primary key and one on `name`. The column `note` is not indexed.

## Hands-on: the heap page before and after an UPDATE
The three rows sit in page 0. `heap_page_items` shows every row version in the page, including the ones a normal `SELECT` hides:
```sql
SELECT lp, t_xmin, t_xmax, t_ctid FROM heap_page_items(get_raw_page('t',0));
```
```text
 lp | t_xmin | t_xmax | t_ctid 
----+--------+--------+--------
  1 |    734 |      0 | (0,1)
  2 |    734 |      0 | (0,2)
  3 |    734 |      0 | (0,3)
(3 rows)
```
Now we update the unindexed column, and show the same page with two flags from the header: `heap_only_tuple` (bit `0x8000`) marks a version without its own index entry, and `hot_updated` (bit `0x4000`) marks a version that was replaced by a HOT update.
```sql
UPDATE t SET note='a2' WHERE id=1;
SELECT lp, t_xmin, t_xmax, t_ctid,
       (t_infomask2 & 32768)<>0 AS heap_only_tuple,
       (t_infomask2 & 16384)<>0 AS hot_updated
FROM heap_page_items(get_raw_page('t',0));
```
```text
 lp | t_xmin | t_xmax | t_ctid | heap_only_tuple | hot_updated 
----+--------+--------+--------+-----------------+-------------
  1 |    734 |    735 | (0,4)  | f               | t
  2 |    734 |      0 | (0,2)  | f               | f
  3 |    734 |      0 | (0,3)  | f               | f
  4 |    735 |      0 | (0,4)  | t               | f
(4 rows)
```
Row 1 was not overwritten. Version lp 1 got `xmax = 735` and now points to lp 4, which is the new version created by transaction 735. We now have 4 versions for 3 rows.

A normal `SELECT` shows only the newest visible version, so its `ctid` for alice is now `(0,4)`, while bob and carol stay at `(0,2)` and `(0,3)`:
```sql
SELECT ctid, * FROM t;
```
```text
 ctid  | id | name  | note 
-------+----+-------+------
 (0,2) |  2 | bob   | b
 (0,3) |  3 | carol | c
 (0,4) |  1 | alice | a2
(3 rows)
```

## Hands-on: the indexes after a HOT update
`bt_page_items` lists the entries of a btree page. Page 0 of a btree index is a metadata page, so the entries start on page 1, the only leaf page (the bottom level, which holds the entries) of these small indexes. After the update above:
```sql
SELECT itemoffset, ctid FROM bt_page_items('t_pkey',1);
SELECT itemoffset, ctid FROM bt_page_items('t_name_idx',1);
```
```text
-- t_pkey
 itemoffset | ctid  
------------+-------
          1 | (0,1)
          2 | (0,2)
          3 | (0,3)
(3 rows)

-- t_name_idx
 itemoffset | ctid  
------------+-------
          1 | (0,1)
          2 | (0,2)
          3 | (0,3)
(3 rows)
```
Both indexes still point at `(0,1)`, the old version, and no entry points at `(0,4)`. The new version is reached through the chain. The statistics agree. `n_tup_upd` counts updates and `n_tup_hot_upd` counts the HOT ones:
```sql
SELECT n_tup_upd, n_tup_hot_upd FROM pg_stat_user_tables WHERE relname='t';
```
```text
 n_tup_upd | n_tup_hot_upd 
-----------+---------------
         1 |             1
(1 row)
```
One update, one of them HOT.

## Hands-on: a non-HOT update
Now we change the indexed column `name`:
```sql
UPDATE t SET name='alice2' WHERE id=1;
SELECT lp, t_xmin, t_xmax, t_ctid FROM heap_page_items(get_raw_page('t',0));
SELECT itemoffset, ctid FROM bt_page_items('t_pkey',1);
SELECT itemoffset, ctid FROM bt_page_items('t_name_idx',1);
```
```text
 lp | t_xmin | t_xmax | t_ctid 
----+--------+--------+--------
  1 |    734 |    735 | (0,4)
  2 |    734 |      0 | (0,2)
  3 |    734 |      0 | (0,3)
  4 |    735 |    736 | (0,5)
  5 |    736 |      0 | (0,5)
(5 rows)

-- t_pkey
 itemoffset | ctid  
------------+-------
          1 | (0,1)
          2 | (0,5)
          3 | (0,2)
          4 | (0,3)
(4 rows)

-- t_name_idx
 itemoffset | ctid  
------------+-------
          1 | (0,1)
          2 | (0,5)
          3 | (0,2)
          4 | (0,3)
(4 rows)
```
The ctid chain is lp 1, then lp 4, then lp 5, but only lp 1 and lp 4 are one HOT chain, reached through the old index entry `(0,1)`. The HOT chain ends at lp 4. lp 5 is a new version with its own index entries `(0,5)`: the ctid of lp 4 points at it, but a reader does not need to follow that to find it.

Both indexes gained one entry, pointing at `(0,5)`. The primary key did not change, and it still got a new entry. That is the write amplification: one logical change to one column, and every index paid for it.
```text
 n_tup_upd | n_tup_hot_upd 
-----------+---------------
         2 |             1
(1 row)
```
Two updates in total, one HOT.

## Hands-on: many updates, dead tuples and VACUUM
One row proves the mechanism. To see the cost we make three tables with 1000 rows and the same two indexes. `hot` will get updates of the unindexed column `note`. `nonhot` will get updates that append a character to the indexed column `name`. `hot70` is like `hot` but created with `WITH (fillfactor = 70)`, which leaves 30% of each page free.
```sql
CREATE TABLE hot    (id int PRIMARY KEY, name text, note text);
CREATE TABLE nonhot (id int PRIMARY KEY, name text, note text);
CREATE TABLE hot70  (id int PRIMARY KEY, name text, note text) WITH (fillfactor = 70);
CREATE INDEX hot_name_idx    ON hot (name);
CREATE INDEX nonhot_name_idx ON nonhot (name);
CREATE INDEX hot70_name_idx  ON hot70 (name);
INSERT INTO hot    SELECT g, 'user' || g, 'n' FROM generate_series(1,1000) g;
INSERT INTO nonhot SELECT g, 'user' || g, 'n' FROM generate_series(1,1000) g;
INSERT INTO hot70  SELECT g, 'user' || g, 'n' FROM generate_series(1,1000) g;
```
We measure sizes in 8 kB pages with `pg_relation_size`, before and after the updates:
```sql
SELECT relname,
       pg_relation_size(oid)/8192 AS heap_pages,
       pg_relation_size(relname||'_pkey')/8192 AS pkey_pages,
       pg_relation_size(relname||'_name_idx')/8192 AS name_pages
FROM pg_class WHERE relname IN ('hot','hot70','nonhot') ORDER BY 1;
```
```text
 relname | heap_pages | pkey_pages | name_pages 
---------+------------+------------+------------
 hot     |          6 |          5 |          6
 hot70   |          8 |          5 |          6
 nonhot  |          6 |          5 |          6
(3 rows)
```
Each round is one `UPDATE` statement per table that touches all 1000 rows, and we run 5 rounds, so 5000 updates per table:
```sql
UPDATE hot SET note = note || 'x';
UPDATE hot70 SET note = note || 'x';
UPDATE nonhot SET name = name || 'x';
```
After every round we read the statistics. `n_dead_tup` is the estimated number of dead versions:
```sql
SELECT relname, n_tup_upd, n_tup_hot_upd, n_dead_tup
FROM pg_stat_user_tables WHERE relname IN ('hot','hot70','nonhot');
```
The `n_tup_hot_upd` and `n_dead_tup` values after each round:

| round | `hot` HOT | `hot70` HOT | `nonhot` HOT | `hot` dead | `hot70` dead | `nonhot` dead |
|---|---|---|---|---|---|---|
| 1 | 0 | 448 | 0 | 1000 | 1000 | 1000 |
| 2 | 68 | 1156 | 0 | 2000 | 1552 | 2000 |
| 3 | 141 | 1936 | 0 | 2932 | 2068 | 3000 |
| 4 | 242 | 2798 | 0 | 3894 | 2064 | 4000 |
| 5 | 378 | 3719 | 0 | 4894 | 2299 | 5000 |

`nonhot` never gets a HOT update, as expected. `hot` should be all HOT since no indexed column changes, but only 378 of 5000 were. Its pages were packed full after the insert, so most new versions did not fit in the same page and went to another one, which is not HOT. In round 1 none could be HOT: inside one statement the old versions are not dead yet, so nothing can be pruned and the pages stay full. Later rounds find some dead versions to prune, which is why the count grows a little. With 30% free space, `hot70` gets 3719 HOT updates. Even so it stays below 5000, because pages still fill up as versions pile up. This is the second condition at work.

The dead counts show pruning too. `hot` has 4894 dead versions, not 5000, and `hot70` only 2299, and we ran no `VACUUM`: pruning already removed the rest. The sizes after the updates:

| table | heap pages | primary key index pages | `name` index pages |
|---|---|---|---|
| `hot` (fillfactor 100) | 33 | 11 | 12 |
| `hot70` (fillfactor 70) | 19 | 8 | 8 |
| `nonhot` | 34 | 11 | 31 |

The `name` index of `nonhot` grew from 6 to 31 pages for 1000 live rows, because it holds one entry per row version. In `nonhot`, 1000 versions are live and 5000 are dead, 5 per row, so the `name` index holds 6000 entries for 1000 rows. `hot70` does not add anything new here, so we run `VACUUM` on the other two. It marks dead versions as reusable:
```sql
VACUUM hot; VACUUM nonhot;
SELECT relname, n_live_tup, n_dead_tup FROM pg_stat_user_tables WHERE relname IN ('hot','nonhot');
```
```text
 relname | n_live_tup | n_dead_tup 
---------+------------+------------
 hot     |       1000 |          0
 nonhot  |       1000 |          0
(2 rows)
```
`n_dead_tup` goes from 4894 and 5000 to 0. The space is free inside the files, but the files do not shrink: after the vacuum the sizes are still 33 and 34 heap pages, and 31 pages for the `nonhot` name index. New rows and new versions reuse that space. A plain `VACUUM` can only truncate empty pages at the end of the file, so it rarely gives space back to the operating system. `VACUUM FULL` rewrites the table and does. This is why heavily updated tables grow ("bloat") when vacuum cannot keep up. A long transaction (for example a session left `idle in transaction`) makes it worse, because versions it might still see cannot be removed.

Finally we remove the container:
```bash
docker rm -f blog-a6
```

## Summary
- An `UPDATE` writes a new row version and leaves the old one dead until it is pruned or vacuumed. Here 3 rows became 4 versions after one update.
- A non-HOT update adds an entry to every index. In our test the `name` index grew from 6 to 31 pages for 5000 updates of 1000 rows.
- HOT needs no indexed column change and room in the same page: 378 of 5000 updates were HOT on full pages, and 3719 with `fillfactor = 70`.
- `VACUUM` took `n_dead_tup` to 0 but did not shrink the files.
