---
title: "When the OS Upgrade Broke the Index"
date: 2025-06-30 21:51:18
type: articles
tags: [db, internals, postgres, index, collation]
description: "A text B-tree depends on the C library's sort order. Change the library under the same data and lookups miss rows and duplicates get in. We reproduce it and catch it with amcheck."
keywords: ["PostgreSQL collation", "glibc 2.28", "corrupt index", "REINDEX", "amcheck", "bt_index_check", "locale change", "ICU collation", "collation version", "database internals"]
active: true
---

## Context
After an operating system upgrade, a query like `WHERE name = 'Apple'` can return nothing while the row is in the table. On PostgreSQL 14 and older there is no warning at all. On 15 and newer you may get a warning, but only if the C library reports a version. The data files are intact. What changed is the meaning of "sorted".

This article builds on [Why Indexes Make Queries Fast](/articles/why-indexes-make-queries-fast.html): an index keeps its keys in sorted order and the search relies on that order. For numbers, the order never changes. For text, someone has to define it, and that someone is not the database.

## A B-tree on text stores an order
A B-tree does not store "the keys". It stores the keys in the order given by a comparison function, and every search, insert and uniqueness check uses that same function. If the function ever answers differently for the same two keys, the stored order and the search disagree.

For `int`, the comparison is built into PostgreSQL. For `text`, the order depends on a collation: the rules for comparing strings. With a libc collation such as `en_US.utf8`, PostgreSQL calls the C library function `strcoll`, which compares two strings under the current locale. A locale is the operating system data that defines language rules, such as `en_US.utf8`. It lives in the operating system, not in the PostgreSQL data directory.

The rules are not the same as byte order. Byte order puts all uppercase letters before all lowercase ones, and `é` after `z`. The glibc order we will see in the demo compares letters first and treats case as a detail. The underscore in `_x` is skipped when comparing (so `_x` lands between `éclair` and `x`), but the space in `a b` and the `-` in `a-b` are not skipped. Here are the same 13 words in both orders:
```text
glibc (en_US.utf8):  a b  a-b  ab  apple  Apple  banana  Banana  eclair  éclair  _x  x  zebra  Zebra
byte order:          Apple  Banana  Zebra  _x  a b  a-b  ab  apple  banana  eclair  x  zebra  éclair
```
Both are valid orders. An index built with one of them is only correct for that one.

## What goes wrong if the rules change
Say the index was built when `apple` sorted before `Apple` and `a b` sorted before both, and now the library sorts by bytes. The index page still holds the old order:
```text
stored in the index:  a b, a-b, ab, apple, Apple, banana, Banana, ...
search for 'Apple':   compare with a key from the page: by bytes, Apple < that key (A is 0x41, a is 0x61)
                      so go left; the same answer for every key, down to a b
                      stop before the first key, found nothing
```
`Apple` is stored in the fifth position, but the search only looks to the left of everything. The demo index is a single page, so this "binary search" happens inside that page; in a bigger tree the same wrong turn happens at every level. The row is in the table and in the index, but the search never reaches it. A unique index has the same problem: it checks for an existing key by searching, misses it, and accepts a duplicate.

This is not a theory. The PostgreSQL wiki page [Locale data changes](https://wiki.postgresql.org/wiki/Locale_data_changes) describes it: in glibc 2.28, released 2018-08-01, the locale data got a major update. The wiki says the update itself is legitimate, since it brings the data in line with current standards, but applying it to an existing database can give wrong query results and let a unique index accept data it should refuse. The cases it lists as affected are:
- upgrading the Linux distribution while keeping the data directory,
- a streaming replication standby with different locale data,
- restoring a binary backup (for example from `pg_basebackup`) on a system with different locale data.

`pg_dump` and logical replication are not affected, because they move the data as rows and the new side builds its own index. `pg_upgrade` does not help, since it keeps the index files. The wiki also lists the affected types (btree indexes on `text`, `varchar`, `char`, and range partitioned tables with a text partition key) and the unaffected ones (numbers, `bytea`, GIN `tsvector` and `pg_trgm` indexes).

## Reproducing it without waiting for a glibc upgrade
We cannot easily upgrade glibc under a running database. But we can swap the whole C library: the Debian based `postgres:16` image uses glibc, and the `postgres:16-alpine` image uses musl. In the output below, musl compares bytes. Both images use the same data directory path, so we can build the index with one and open the same volume with the other.

This is not the glibc 2.28 change. It is a stand-in that produces the same kind of failure: the data files were sorted by one comparison function and are read by another. A real glibc upgrade differs in two ways. The new order is subtler than a switch to bytes, and PostgreSQL 15 and newer would show a version mismatch warning instead of the "no version" warning we will get here.

The plan:
1. Build the index with glibc.
2. Open the same files with musl.
3. Look at the symptoms: wrong order, missed row, duplicate.
4. Check with `amcheck`.
5. Fix with `REINDEX`.

We start a glibc container on a volume, and check that the locale exists:
```bash
docker run -d --name blog-a10 -e POSTGRES_PASSWORD=x -e LANG=en_US.utf8 \
  -v blog-a10-data:/var/lib/postgresql/data postgres:16
docker exec blog-a10 locale -a
```
```text
C
C.utf8
en_US.utf8
POSIX
```
We open psql in the container:
```bash
docker exec -it blog-a10 psql -U postgres
```
and create a database that uses `en_US.utf8` through the libc provider, then connect to it:
```sql
CREATE DATABASE demo TEMPLATE template0 LOCALE_PROVIDER libc LOCALE 'en_US.utf8';
\c demo
```
```text
CREATE DATABASE
You are now connected to database "demo" as user "postgres".
```
Then a table of words chosen so that the two orders disagree (mixed case, punctuation, an accent, a leading underscore), a unique index, and a sorted read. `EXPLAIN` first shows how this plain `ORDER BY` runs:
```sql
CREATE TABLE words (w text);
INSERT INTO words VALUES ('apple'),('Apple'),('banana'),('Banana'),('a-b'),('ab'),('a b'),
  ('éclair'),('eclair'),('zebra'),('Zebra'),('_x'),('x');
CREATE UNIQUE INDEX idx ON words (w);
EXPLAIN (costs off) SELECT w FROM words ORDER BY w;
SELECT w FROM words ORDER BY w;
```
```text
CREATE TABLE
INSERT 0 13
CREATE INDEX
       QUERY PLAN        
-------------------------
 Sort
   Sort Key: w
   ->  Seq Scan on words
(3 rows)

   w    
--------
 a b
 a-b
 ab
 apple
 Apple
 banana
 Banana
 eclair
 éclair
 _x
 x
 zebra
 Zebra
(13 rows)
```
The planner reads the table and sorts the rows with the comparison function. This is the glibc order, and the B-tree `idx` stores its keys in exactly this order. PostgreSQL also recorded a collation version for this database:
```sql
SELECT datname, datcollversion FROM pg_database WHERE datname = 'demo';
```
```text
 datname | datcollversion 
---------+----------------
 demo    | 2.41
(1 row)
```
On glibc, PostgreSQL uses the version of the C library as the collation version.

## Opening the same files with another C library
We leave psql (`\q`), stop the glibc container and start the Alpine one on the same volume. PostgreSQL does not check which C library built the data directory:
```bash
docker stop blog-a10
docker run -d --name blog-a10m -e POSTGRES_PASSWORD=x \
  -v blog-a10-data:/var/lib/postgresql/data postgres:16-alpine
docker logs blog-a10m
```
```text
WARNING:  database "postgres" has no actual collation version, but a version was recorded

PostgreSQL Database directory appears to contain a database; Skipping initialization

LOG:  starting PostgreSQL ... on x86_64-pc-linux-musl, compiled by gcc ...
LOG:  database system was shut down at ...
LOG:  database system is ready to accept connections
WARNING:  database "postgres" has no actual collation version, but a version was recorded
```
The server accepts the data and starts. We connect to `demo` and run the same `ORDER BY`:
```bash
docker exec -it blog-a10m psql -U postgres -d demo
```
```sql
SELECT w FROM words ORDER BY w;
```
```text
WARNING:  database "demo" has no actual collation version, but a version was recorded
   w    
--------
 Apple
 Banana
 Zebra
 _x
 a b
 a-b
 ab
 apple
 banana
 eclair
 x
 zebra
 éclair
(13 rows)
```
The answer is different because the sort happens in memory with the new comparison, and it is the byte order. The warning is PostgreSQL noticing something. musl does not report a collation version. PostgreSQL only records one on glibc (where the glibc version stands in for the collation version), FreeBSD and Windows. So it compares the recorded `2.41` with nothing, and prints a warning on every new connection. That is easy to miss, and nothing stops the server. We can see both sides:
```sql
SELECT datname, datcollversion, pg_database_collation_actual_version(oid) AS actual
FROM pg_database WHERE datname = 'demo';
```
```text
 datname | datcollversion | actual 
---------+----------------+--------
 demo    | 2.41           | 
(1 row)
```
The recorded version is `2.41`, the actual version is empty.

Now we force PostgreSQL to read the same query through the index:
```sql
SET enable_seqscan = off;
EXPLAIN (costs off) SELECT w FROM words ORDER BY w;
SELECT w FROM words ORDER BY w;
```
```text
SET
             QUERY PLAN             
------------------------------------
 Index Only Scan using idx on words
(1 row)

   w    
--------
 a b
 a-b
 ab
 apple
 Apple
 banana
 Banana
 eclair
 éclair
 _x
 x
 zebra
 Zebra
(13 rows)
```
An index scan walks the leaf pages from left to right and returns the keys as they are stored, so PostgreSQL skips the sort. An index only scan means the query needs only the indexed column, so the answer comes from the index and the table may not be read at all. The plan trusts the stored order and returns it as it is.

Same query, same table, two orders. One comes from the sort, the other from the file. They cannot both be right, and the index is the one that is wrong for this library.

## Catching it: amcheck
`amcheck` is a contrib extension that checks the structure of indexes. `bt_index_check` walks a B-tree and verifies its invariants, the rules that must always hold. One of them is that the keys on a page are in order according to the current comparison function. The second argument (`heapallindexed`) additionally checks that every table row has an index entry; it reads the table and is slower. We reset the planner settings first, then run the basic check:
```sql
RESET ALL;
CREATE EXTENSION amcheck;
SELECT bt_index_check('idx');
```
```text
RESET
CREATE EXTENSION
ERROR:  item order invariant violated for index "idx"
DETAIL:  Lower index tid=(1,4) (points to heap tid=(0,1)) higher index tid=(1,5) (points to heap tid=(0,2)) page lsn=0/19464B8.
```
`(1,4)` and `(1,5)` are positions in the index: page 1, items 4 and 5. They point to the table rows `(0,1)` and `(0,2)`, which hold `apple` and `Apple`. The tree says item 4 (`apple`) comes before item 5 (`Apple`). The current library says `Apple` comes before `apple`, the opposite of what glibc said. That is the corruption, and the basic check finds it without reading the table. We ran `bt_index_check('idx', true)` too: it gives the same error here, since the order problem is found before the table is needed.

## Lookups that miss rows
We ask for `Apple` twice, once through the index and once with a sequential scan, which reads the table and does not use the index:
```sql
SET enable_seqscan = off; SET enable_bitmapscan = off;
EXPLAIN (costs off) SELECT * FROM words WHERE w = 'Apple';
SELECT * FROM words WHERE w = 'Apple';
SET enable_seqscan = on; SET enable_indexscan = off; SET enable_indexonlyscan = off;
SELECT * FROM words WHERE w = 'Apple';
```
```text
SET
SET
             QUERY PLAN             
------------------------------------
 Index Only Scan using idx on words
   Index Cond: (w = 'Apple'::text)
(2 rows)

 w 
---
(0 rows)

SET
SET
SET
   w   
-------
 Apple
(1 row)
```
The index returns no rows. The table has the row. Which answer a user gets depends on which plan the planner chooses.

## The unique index accepts a duplicate
`words.w` has a unique index. We put the planner settings back to their defaults, then insert `Apple` a second time:
```sql
RESET ALL;
SHOW enable_indexscan;
INSERT INTO words VALUES ('Apple');
SELECT w, ctid FROM words WHERE w = 'Apple';
```
```text
RESET
 enable_indexscan 
------------------
 on
(1 row)

INSERT 0 1
   w   |  ctid  
-------+--------
 Apple | (0,2)
 Apple | (0,14)
(2 rows)
```
The insert searched the index for an existing `Apple`, did not find it, and succeeded. The table now holds two rows that a unique constraint should have prevented. This kind of damage is the worst one, because it stays after the library is put back: the duplicate is real data.

## The fix: rebuild
The index is a copy that can be rebuilt from the table. First we remove the duplicate (a `REINDEX` of a unique index would fail on it), then rebuild and check again:
```sql
DELETE FROM words WHERE ctid = (SELECT max(ctid) FROM words WHERE w = 'Apple');
REINDEX INDEX idx;
SELECT bt_index_check('idx');
SET enable_seqscan = off; SET enable_bitmapscan = off;
SELECT * FROM words WHERE w = 'Apple';
```
```text
DELETE 1
REINDEX
 bt_index_check 
----------------
 
(1 row)

SET
SET
   w   
-------
 Apple
(1 row)
```
`bt_index_check` returns without an error, and the index scan finds the row again. The rebuilt index has the keys in the order of the library that is running now. In a real upgrade, the wiki says to reindex every index on `text`, `varchar`, `char` and `citext` (an extension type for case-insensitive text) columns before the instance goes back to production. Its query for finding them is:
```sql
SELECT DISTINCT indrelid::regclass::text, indexrelid::regclass::text, collname, pg_get_indexdef(indexrelid) 
FROM (SELECT indexrelid, indrelid, indcollation[i] coll FROM pg_index, generate_subscripts(indcollation, 1) g(i)) s 
  JOIN pg_collation c ON coll=c.oid
WHERE collprovider IN ('d', 'c') AND collname NOT IN ('C', 'POSIX');
```

## Collation version tracking
PostgreSQL 15 added version tracking for the database default collation: `pg_database.datcollversion`, and `ALTER DATABASE ... REFRESH COLLATION VERSION`. We saw `datcollversion` above. The [ALTER COLLATION page in the PostgreSQL 16 docs](https://www.postgresql.org/docs/16/sql-altercollation.html) says that the version of a collation is recorded when it is created, that it is checked when the collation is used, and that a warning is printed on a mismatch. Its example is `collation "xx-x-icu" has version mismatch`. The docs say that when this happens all objects that depend on the collation should be rebuilt, for example with `REINDEX`. Then the version can be updated:
```sql
ALTER COLLATION "xx-x-icu" REFRESH VERSION;   -- for one collation
ALTER DATABASE demo REFRESH COLLATION VERSION; -- for a database default collation
```
The docs add that this only updates the recorded version: it does not check that everything was rebuilt. A `REFRESH VERSION` before the `REINDEX` silences the warning and keeps the corruption. On our musl container the database command fails, because there is no actual version to record:
```sql
ALTER DATABASE demo REFRESH COLLATION VERSION;
```
```text
ERROR:  invalid collation version change
```
On glibc the version is the C library version, used as a stand-in for the collation version. The docs call this imperfect, because distributions can back-port newer collation rules into an older glibc release. The wiki still says PostgreSQL has no way to reliably detect an incompatible glibc update, so I treat the warning as a hint, not a guarantee. On PostgreSQL 14 and older there is nothing to warn you.

What the tracking cannot do is stop anyone. It is a warning, printed once per connection, and our test shows that a different C library only gives a warning and the server runs. The wiki says that databases using the `C` or `POSIX` locales are not affected, and that after a C library change the text indexes must be reindexed. It also says columns that use an ICU collation are not affected by glibc changes. ICU collations can change too when the ICU library is upgraded, which is why PostgreSQL tracks their version.

## Choosing a collation so it does not happen
- The `C` collation compares bytes. It never changes, and it is the fastest. The price is an order that looks wrong to humans (all capitals first, `é` after `z`).
- An ICU collation is provided by the ICU library, which PostgreSQL tracks with a version per collation. Upgrading the operating system does not change it unless the ICU library is upgraded as well, and then the version mismatch warning applies.
- A libc collation such as `en_US.utf8` follows the operating system. Every OS upgrade, every new standby on another distribution and every binary restore on another machine is a possible change.

Whatever the choice, before an OS upgrade or a move to a new host, find the affected indexes with the query above, and plan a `REINDEX` or a logical copy of the data. A plain `REINDEX` locks out writes while it runs. The [REINDEX docs](https://www.postgresql.org/docs/16/sql-reindex.html) describe `REINDEX INDEX CONCURRENTLY`, which rebuilds with minimal locking of writes but does more work and takes longer. A unique index that already holds duplicates fails to rebuild either way, as in the section above.

## Cleaning up
```bash
docker rm -f blog-a10 blog-a10m
docker volume rm blog-a10-data
```

## Summary
- A text B-tree stores keys in the order of the collation. With a libc collation, that order comes from the operating system's locale data.
- If the order changes (glibc 2.28 changed it), the index can miss rows that exist and a unique index can accept duplicates. In our test, a different C library gave an empty index lookup, a duplicate `Apple`, and an `amcheck` error.
- `bt_index_check('idx')` detects it. `REINDEX` fixes it.
- Run `ALTER DATABASE ... REFRESH COLLATION VERSION` (or `ALTER COLLATION ... REFRESH VERSION` for a named collation) only after the reindex.
