---
title: "Why Indexes Make Queries Fast"
date: 2025-02-02 10:17:53
type: articles
tags: [db, internals, postgres, index, btree]
description: "Learn why an index turns a full table read into a handful of page reads by building one on a million row PostgreSQL table and inspecting its B-tree."
keywords: ["database index", "B-tree index", "PostgreSQL index", "index scan vs sequential scan", "query performance", "database internals"]
active: true
---

## Context
`SELECT * FROM users WHERE email = '...'` can take 60 ms or 0.1 ms on the same table. The only difference is one `CREATE INDEX`. This article explains what the database does in each case. It follows [How a Database Stores a Table on Disk](/articles/how-a-database-stores-a-table-on-disk.html), where we saw that a table is a list of fixed size pages. Here we use PostgreSQL, whose pages are 8192 bytes.

## What a query does without an index
The table file is called the heap: its rows are stored in no particular order. If we ask for one email, the database has no way to know which page holds it. It has to read the pages one after another and test every row. This is called a sequential scan.
```c
table users (heap)
+--------+--------+--------+--------+-----+--------+
| page 0 | page 1 | page 2 | page 3 | ... | page N |
| rows   | rows   | rows   | rows   |     | rows   |
+--------+--------+--------+--------+-----+--------+
   ^        ^        ^        ^                ^
   read     read     read     read     ...     read     (all of them)
```
The cost grows linearly with the table. Double the rows, double the pages to read.

## What an index is
An index is a second structure, stored apart from the table. It keeps the keys (here the emails) in sorted order, and next to each key it stores where the row lives. In PostgreSQL that location is the `ctid`: a pair `(page number, slot in the page)`. A `ctid` is only the current address of a row. It changes when the row is updated or when the table is rewritten (`VACUUM FULL`), which is why an index must be updated when its rows move.
```c
index on email (sorted)            table users (heap)

 key                 ctid           page 0    page 1    page 2
+------------------+--------+      +-------+ +-------+ +-------+
| user1@...        | (0,1)  | ---> | slot1 | |       | |       |
| user1000000@...  | (7352,128) -----------------------------> page 7352
| user100000@...   | (735,40) -------------------------------> page 735
| ...              | ...    |      |  ...  | |       | |       |
+------------------+--------+
```
The keys are text, so they sort character by character, not by number: `user1@`, then `user1000000@`, then `user100000@`. The order of the rows in the heap has nothing to do with the order of the keys, so neighbouring keys can point to far away pages. Because the keys are sorted, the database can binary search them: jump to the middle, decide left or right, repeat. Then it follows the `ctid` and reads exactly one heap page.

## Why not a binary tree
A [binary search tree](/articles/binary-search-tree.html) (or a balanced one like the [AVL tree](/articles/avl-tree.html)) does this search with about log2(n) steps. For 1,000,000 keys that is 20 steps. In memory this is great. On disk each step is a different node, so each step can be a different page read. That is 20 potential random reads for one lookup (in practice the upper levels stay in memory).

A B-tree fixes this by making each node a whole page. One page holds hundreds of keys, so one page read removes most of the search space instead of half of it.
```c
                      root page
                +-------+-------+-------+
                | k1    | k2    | k3    |      up to a few hundred keys
                +---+-------+-------+---+      and child page numbers
                                               (our root will have 32)
                    |       |       |
          +---------+       |       +----------+
          |                 |                  |
     internal page     internal page      internal page
     +--+--+--+--+     +--+--+--+--+      +--+--+--+--+
     |  |  |  |  |     |  |  |  |  |      |  |  |  |  |
     +--+--+--+--+     +--+--+--+--+      +--+--+--+--+
      |                                       |
 leaf page                                leaf page
 +------------------+                     +------------------+
 | key -> ctid      |                     | key -> ctid      |
 | key -> ctid      |  <--- leaves are    | key -> ctid      |
 | ...              |       linked in     | ...              |
 +------------------+       sorted order  +------------------+
```
The number of children of an internal page is the fanout. The height of the tree is about log base fanout of n. With a fanout around 200 and a million keys:
```c
200^2 =        40,000   (2 levels are not enough)
200^3 =     8,000,000   (3 levels are enough for 1,000,000)
```
So we expect 3 levels, which means 3 index pages to read, plus 1 heap page for the row. Let's check this on a real table.

## Creating a table with 1,000,000 rows
We use PostgreSQL 16 in a container. The `pageinspect` extension lets us read raw index pages and needs a superuser, so we connect as `postgres`:
```bash
$ docker run -d --name pg -e POSTGRES_PASSWORD=x postgres:16
$ docker exec -it pg psql -U postgres -c "CREATE DATABASE idx_demo"
$ docker exec -it pg psql -U postgres -d idx_demo
idx_demo=# CREATE EXTENSION pageinspect;
idx_demo=# CREATE TABLE users(id int, email text, age int);
idx_demo=# INSERT INTO users
           SELECT g, 'user'||g||'@example.com', 18+(g%60)
           FROM generate_series(1,1000000) g;
idx_demo=# VACUUM ANALYZE users;
```
`VACUUM` marks the pages as all visible and `ANALYZE` collects the statistics the planner uses to choose a plan. How big is the table, in pages?
```bash
idx_demo=# SELECT pg_relation_size('users')/8192 AS pages,
                  pg_size_pretty(pg_relation_size('users')) AS size;
 pages | size
-------+-------
  7353 | 57 MB
```
7353 pages of 8192 bytes. That is the number to remember. The `ctid` column shows where rows live:
```bash
idx_demo=# SELECT ctid,* FROM users WHERE id IN (1,2,3,500000);
   ctid    |   id   |         email          | age
-----------+--------+------------------------+-----
 (0,1)     |      1 | user1@example.com      |  19
 (0,2)     |      2 | user2@example.com      |  20
 (0,3)     |      3 | user3@example.com      |  21
 (3676,64) | 500000 | user500000@example.com |  38
```
The first rows are in page 0, and row 500000 is in the middle of the table, page 3676, slot 64.

## The query without an index
We turn off parallel workers so the plan stays simple, and ask for one email with `EXPLAIN (ANALYZE, BUFFERS)`. `BUFFERS` counts the pages the query touched: `hit` is a page found in PostgreSQL's memory cache (shared buffers), `read` is a page that had to be fetched from the operating system or the disk.
```bash
idx_demo=# SET max_parallel_workers_per_gather = 0;
idx_demo=# EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM users
           WHERE email = 'user500000@example.com';
 Seq Scan on users  (cost=0.00..19853.00 rows=1 width=30) (actual time=30.276..62.173 rows=1 loops=1)
   Filter: (email = 'user500000@example.com'::text)
   Rows Removed by Filter: 999999
   Buffers: shared hit=7353
 Execution Time: 62.206 ms
```
We read the plan:

| line | meaning |
|---|---|
| `Seq Scan` | the database read the table from start to end |
| `Rows Removed by Filter: 999999` | it tested all the rows and threw away all but one |
| `Buffers: shared hit=7353` | it touched 7353 pages, exactly the size of the table |
| `Execution Time: 62.206 ms` | the cost of reading everything (the data was already in memory, on a cold cache it is worse) |

To return one row, the database read the whole table.

## Creating the index
```bash
idx_demo=# CREATE INDEX users_email_idx ON users(email);
idx_demo=# VACUUM ANALYZE users;
```
Then the same query:
```bash
idx_demo=# EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM users
           WHERE email = 'user500000@example.com';
 Index Scan using users_email_idx on users  (cost=0.42..8.44 rows=1 width=30) (actual time=0.098..0.101 rows=1 loops=1)
   Index Cond: (email = 'user500000@example.com'::text)
   Buffers: shared hit=1 read=3
 Execution Time: 0.124 ms
```
It touched 4 pages (`hit=1` plus `read=3`) instead of 7353, and ran in 0.124 ms instead of 62.206 ms. The estimate said 3 index pages plus 1 heap page. The comparison is not like for like: the table scan ran from the cache, while this first index query had to fetch 3 pages from outside it. If we run the same query again, every page is in the cache:
```bash
idx_demo=# EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM users
           WHERE email = 'user500000@example.com';
 Index Scan using users_email_idx on users  (cost=0.42..8.44 rows=1 width=30) (actual time=0.006..0.007 rows=1 loops=1)
   Index Cond: (email = 'user500000@example.com'::text)
   Buffers: shared hit=4
 Execution Time: 0.010 ms
```
Still 4 pages, now all hits, and 0.010 ms. I left out the `Planning` lines of the plans. Let's verify that the tree really has 3 levels.

## Reading the index structure
The index is a relation of its own, with its own pages:
```bash
idx_demo=# SELECT pg_relation_size('users_email_idx')/8192 AS pages,
                  pg_size_pretty(pg_relation_size('users_email_idx')) AS size;
 pages |  size
-------+-------
  4961 | 39 MB
```
`bt_metap` reads the meta page of a B-tree:
```bash
idx_demo=# SELECT root, level FROM bt_metap('users_email_idx');
 root | level
------+-------
  164 |     2
```

| field | meaning |
|---|---|
| `root` | the root page is page 164 of the index |
| `level` | the root is at level 2. Leaves are level 0, so the tree has levels 0, 1 and 2: 3 levels |

That matches the estimate: root, one internal page, one leaf, then the heap page. We can look at how many entries each page holds with `bt_page_stats`:
```bash
idx_demo=# SELECT type, live_items FROM bt_page_stats('users_email_idx', 164);
 type | live_items
------+------------
 r    |         32

idx_demo=# SELECT type, live_items FROM bt_page_stats('users_email_idx', 1);
 type | live_items
------+------------
 l    |        204
```
The root (`r`) has 32 entries, so it already splits the 1,000,000 keys in 32 parts. It is only partly full, which is fine for a root. A leaf (`l`) holds 204 entries, close to the 200 that we guessed. The arithmetic: an email is about 22 bytes, plus 1 byte of length, plus an 8 byte entry header, rounded up to 32, plus a 4 byte line pointer: about 36 bytes per entry. 8192 / 36 is 227, and leaf pages are filled to 90% when the index is built, which leaves about 204. An internal page has the same size and holds links to children, so its number of children is the fanout.

## Walking the tree: from root to heap
`bt_page_items` prints the entries of a page. Its `data` column is raw bytes, so we first define a small function that turns it into text:
```bash
idx_demo=# CREATE FUNCTION k(d text) RETURNS text LANGUAGE sql AS $$
 SELECT CASE WHEN d='' THEN '(minus infinity)'
        ELSE convert_from(substring(b from 2 for (get_byte(b,0)>>1)-1),'UTF8') END
 FROM (SELECT decode(replace(d,' ',''),'hex') b) s $$;
```
We look for `user100000@example.com`. First the root. In an internal page, the first number of the `ctid` is the child page. The first entry has no key: it means "everything smaller than the next key".
```bash
idx_demo=# SELECT itemoffset, ctid, k(data) AS key
           FROM bt_page_items('users_email_idx', 164) LIMIT 4;
 itemoffset |  ctid   |          key
------------+---------+------------------------
          1 | (3,0)   | (minus infinity)
          2 | (163,1) | user128869@example.com
          3 | (323,1) | user157735@example.com
          4 | (482,1) | user186601@example.com
```
Our key sorts before `user128869@`, so we follow entry 1 to page 3. This is a level 1 page, an internal page:
```bash
idx_demo=# SELECT itemoffset, ctid, k(data) AS key
           FROM bt_page_items('users_email_idx', 3) LIMIT 4;
 itemoffset |  ctid   |          key
------------+---------+------------------------
          1 | (160,1) | user128869@example.com
          2 | (1,0)   | (minus infinity)
          3 | (2,1)   | user100183@example.com
          4 | (4,1)   | user100366@example.com
```
Entry 1 of this page is not a child. It is the high key: the upper bound of this page, the same value as the root entry that led here. Every page that has a right neighbour starts with its high key. The children start at entry 2: our key is before `user100183@`, so we follow entry 2 to page 1, a leaf:
```bash
idx_demo=# SELECT itemoffset, ctid, k(data) AS key
           FROM bt_page_items('users_email_idx', 1) LIMIT 4;
 itemoffset |    ctid    |           key
------------+------------+-------------------------
          1 | (736,1)    | user100183@example.com
          2 | (7352,128) | user1000000@example.com
          3 | (735,40)   | user100000@example.com
          4 | (735,41)   | user100001@example.com
```
Entry 1 is again the high key. The real keys start at entry 2, and they are in text order: `user1000000@` comes before `user100000@` because the character `0` after `user10000` sorts before `@`. In a leaf, the `ctid` is the location of the row in the heap. Entry 3 says `(735,40)`, and we can check it against the table:
```bash
idx_demo=# SELECT ctid,email FROM users WHERE email='user100000@example.com';
   ctid   |         email
----------+------------------------
 (735,40) | user100000@example.com
```
The walk was: root (page 164), internal page 3, leaf page 1, then one read of heap page 735, slot 40. That is the 4 pages we counted.

## What the index costs
An index is not free.

- **Disk.** The email index takes 39 MB, while the table takes 57 MB.
- **Writes.** Every `INSERT` must also insert a key in each index, at the right place in the sorted order. If the leaf page is full, it is split in two, and the parent gets a new entry. An `UPDATE` that changes an indexed column, or that cannot be a HOT update (a heap only update that needs no new index entry), adds a new entry too. A `DELETE` leaves the index entries in place, and `VACUUM` removes them later.

We measure the write cost. We copy the table three times, give the copies 0, 1 and 2 indexes, and time the insertion of 100,000 more rows into each:
```bash
idx_demo=# \timing on
idx_demo=# INSERT INTO w0 SELECT g, 'user'||g||'@example.com', 18+(g%60)
           FROM generate_series(1000001,1100000) g;
INSERT 0 100000
Time: 102.568 ms
```
`w1` has the index on `email` and `w2` has the indexes on `email` and `age`:

| indexes | time for 100,000 inserts |
|---|---|
| 0 | 103 ms |
| 1 (`email`) | 591 ms |
| 2 (`email`, `age`) | 738 ms |

The timings vary from one machine to another, but the order does not: one index made the same insert about 6 times slower here. The email keys land in many different leaf pages, while the `age` index only has 60 distinct values.

## When a sequential scan still wins
An index helps when the query returns a small part of the table. Let's ask for something that matches almost every row. First we create an index on `age`:
```bash
idx_demo=# CREATE INDEX users_age_idx ON users(age);
idx_demo=# VACUUM ANALYZE users;
idx_demo=# SELECT pg_size_pretty(pg_relation_size('users_age_idx'));
 pg_size_pretty
----------------
 6832 kB
```
This index is much smaller than the email one, because of B-tree deduplication (PostgreSQL 13 and later): there are only 60 distinct ages, so one entry stores a key followed by a list of `ctid`. The two indexes together take about 46 MB, close to the 57 MB of the table. (In real life the index on emails would be a `UNIQUE` index.) Now the queries, with the cost estimate (`cost=`) and the real numbers. The table is already in the cache:
```bash
idx_demo=# EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM users WHERE age > 20;
 Seq Scan on users  (cost=0.00..19853.00 rows=950200 width=30) (actual time=0.012..75.694 rows=950000 loops=1)
   Filter: (age > 20)
   Rows Removed by Filter: 50000
   Buffers: shared hit=7353
 Execution Time: 102.004 ms
```
The index exists, and the planner ignores it. About 95% of the rows match, so following the index would mean visiting every heap page anyway. Reading the table once from start to end is cheaper. Now `age = 20`:
```bash
idx_demo=# EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM users WHERE age = 20;
 Bitmap Heap Scan on users  (cost=180.94..7734.78 rows=16067 width=30) (actual time=2.288..8.185 rows=16667 loops=1)
   Recheck Cond: (age = 20)
   Heap Blocks: exact=7353
   Buffers: shared hit=7370
   ->  Bitmap Index Scan on users_age_idx  (cost=0.00..176.93 rows=16067 width=0) (actual time=1.521..1.521 rows=16667 loops=1)
         Index Cond: (age = 20)
         Buffers: shared hit=17
 Execution Time: 8.818 ms
```
The planner reads the index first, builds a bitmap of the heap pages that hold a match, then visits those pages in order. This is a bitmap scan, and `Recheck Cond` is the condition tested again on each row of those pages. But look at `Heap Blocks: exact=7353`: it visited all 7353 pages. The rows of one age are spread over the whole table (about 136 rows per page, 1 row in 60 matches), so almost every page holds a match. 1.6% of the rows is not a narrow condition when the rows are scattered. Here is the same query forced to a sequential scan (`enable_bitmapscan` and `enable_indexscan` off):
```bash
 Seq Scan on users  (cost=0.00..19853.00 rows=16067 width=30) (actual time=0.005..42.832 rows=16667 loops=1)
   Filter: (age = 20)
   Rows Removed by Filter: 983333
   Buffers: shared hit=7353
 Execution Time: 43.323 ms
```
Same 7353 pages, but the bitmap scan took 8.8 ms instead of 43.3 ms, because it only decodes the rows that match instead of testing a million rows. So the bitmap scan is a real gain here, but not because it reads fewer pages. The gain in pages comes with the email query: 4 pages for 1 row out of 1,000,000.

## Summary
- Without an index a query reads the whole table: 7353 pages and 62 ms for one row here. With a B-tree on `email` it read 4 pages (root, internal page, leaf, heap page).
- The B-tree is flat because each node is a page: 3 levels for 1,000,000 rows.
- Every index costs disk space and slows the writes (100,000 inserts: 103 ms with no index, 738 ms with two).
- Add an index when the query returns a small, selective part of the table. A condition that matches rows spread over every page gains little.
