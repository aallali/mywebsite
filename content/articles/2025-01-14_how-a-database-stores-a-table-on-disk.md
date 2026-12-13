---
title: "How a Database Stores a Table on Disk"
date: 2025-01-14 22:41:07
type: articles
tags: [db, internals, sqlite, storage]
description: "Learn how a database lays out a table on disk by opening a real SQLite file with xxd and decoding its file header, pages, cells and rows byte by byte."
keywords: ["database internals", "SQLite file format", "database page layout", "how databases store data", "B-tree pages", "xxd", "storage engine"]
active: true
---

## Context
When you run `INSERT`, the new row has to end up somewhere on disk. Where exactly, and in what shape? This article answers that. We use SQLite because the whole database is one file that we can open and read ourselves.

## Why not write rows one after another
The simplest idea is a file where each row is appended after the previous one. It breaks fast: an update that makes a row longer has no room to grow, and deleting a row leaves a hole. To find one row we would have to read the whole file from the start. And a disk does not hand out single bytes: the OS reads and writes blocks. So the database should work with blocks too.

## Pages
SQLite cuts the file into fixed size blocks called pages. The default size is 4096 bytes. The database always reads or writes a whole page, never a single row. Pages are numbered from 1, and page 1 also holds the database header and the schema (the `CREATE TABLE` text).
```c
file
+-----------+-----------+-----------+-----------+-----+
|  page 1   |  page 2   |  page 3   |  page 4   | ... |
| header +  |   rows    |   rows    |   rows    |     |
| schema    |           |           |           |     |
+-----------+-----------+-----------+-----------+-----+
  4096 B      4096 B      4096 B      4096 B
```

## Inside one page
A page starts with a small header, followed by an array of pointers, one per row. Each pointer says where a row starts inside the page. The rows themselves (called cells) are written from the end of the page going backward. Between the two there is free space.
```c
start of page
+--------------------------------+
| page header                    |
|--------------------------------|
| pointer 1 | pointer 2 | ...    |  ---> grows toward the end
|--------------------------------|
|                                |
|          free space            |
|                                |
|--------------------------------|
|              ... | row 2 | row 1 |  <--- grows toward the start
+--------------------------------+
end of page
```
Why this shape? Rows have variable sizes (a name can be 4 or 40 characters). The pointers stay sorted and fixed size, so we can reorder or search rows by touching only the small array, without moving the rows. The page is full when the two sides meet in the middle. (Two caveats: a row bigger than a page spills into overflow pages, and a deleted row leaves a free block inside the page. We ignore both here.)

## How a row is encoded
A row is stored as a record: first a header that lists the type of each column, then the values one after another.
```c
example row: (3, 'khad', 24)    (made up, only to show the shape)

+----------------------+--------+--------+--------+
| header: type of      | value  | value  | value  |
| each column          | col 1  | col 2  | col 3  |
+----------------------+--------+--------+--------+
                         3       'khad'     24
```
The types in the header also give the size of each value, so the reader knows where every column ends.

## From pages to a tree
One page does not hold much. SQLite solves this by turning the table into a tree of pages, a B+tree: rows live only in the leaves. Every row has a row id, a hidden 64 bit integer key (an `INTEGER PRIMARY KEY` column is that key). Interior pages only hold row ids and the numbers of their child pages. Leaf pages hold the rows. In SQLite a table leaf page has the type byte `0x0d` and an interior page has `0x05`.
```c
                  +----------------------+
   interior page  | key 254 | key 494 |  |   (keys + child page numbers)
                  +--+-------------+-----+
                     |             |
        +------------+      +------+-----+
        |                   |            |
   +----+-----+       +-----+----+  +----+-----+
   | leaf     |       | leaf     |  | leaf     |
   | rows     |       | rows     |  | rows     |
   | 1..254   |       | 255..494 |  | 495..    |
   +----------+       +----------+  +----------+
```
This is the same idea as the [binary search tree](/articles/binary-search-tree.html) and the [AVL tree](/articles/avl-tree.html), except that each node is a 4096 byte page with hundreds of keys instead of one. So the tree stays very flat.

This layout is how SQLite stores a table. InnoDB (MySQL) also keeps rows in a B+tree. PostgreSQL does not: it keeps rows in an unordered heap, with no tree for the table itself. The next article, [why indexes make queries fast](/articles/why-indexes-make-queries-fast.html), covers that.

Now let's check all of this on a real file. We read it with `xxd`: the left column is the offset in hex, the middle shows the bytes in hex, and the right column shows them as ASCII. A number with `0x` in front is hex.

## Creating a small database
A table is not a CSV. To see what it really is, we create a tiny SQLite database and read the file with `xxd`.
```bash
$ sqlite3 test.db
sqlite> CREATE TABLE users(id INTEGER PRIMARY KEY, name TEXT, age INTEGER);
sqlite> INSERT INTO users VALUES (1,'abdellah',27),(2,'mouad',30),(3,'khad',24);
```
```bash
$ stat -c '%s %n' test.db
8192 test.db

$ sqlite3 test.db "PRAGMA page_size; PRAGMA page_count;"
4096
2
```
The file has 2 pages: page 1 holds the header and the schema, and page 2 holds our three rows. Page N starts at offset `(N - 1) * 4096`, so page 1 starts at 0 and page 2 starts at `0x1000`, which is 4096.

## The first 100 bytes: the file header
Every SQLite file starts with a 100 byte header. Here it is:
```bash
$ xxd -l 100 test.db
00000000: 5351 4c69 7465 2066 6f72 6d61 7420 3300  SQLite format 3.
00000010: 1000 0101 0040 2020 0000 0002 0000 0002  .....@  ........
00000020: 0000 0000 0000 0000 0000 0001 0000 0004  ................
00000030: 0000 0000 0000 0000 0000 0001 0000 0000  ................
00000040: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000050: 0000 0000 0000 0000 0000 0000 0000 0002  ................
00000060: 002e 7689                                ..v.
```
Most of it is zeros. The other non-zero bytes (such as the `40 20 20` at offsets 21 to 23 and the change counter at offset 24) are details we skip. These are the fields we read:

| offset | size | bytes | meaning |
|---|---|---|---|
| 0 | 16 | `53 51 4c 69 74 65 20 66 6f 72 6d 61 74 20 33 00` | the text `SQLite format 3` and a zero byte |
| 16 | 2 | `10 00` | page size: `0x1000` is 4096 |
| 28 | 4 | `00 00 00 02` | number of pages: 2 |
| 44 | 4 | `00 00 00 04` | schema format: 4 |
| 56 | 4 | `00 00 00 01` | text encoding: 1 means UTF-8 |
| 96 | 4 | `00 2e 76 89` | SQLite version: `0x002e7689` is 3045001, so 3.45.1 |

Numbers are stored big endian, the most significant byte first. The page size and page count are the same values the two PRAGMAs returned, we just read them from the file this time.

## Page 1: the schema
After the 100 byte header, page 1 is a normal page. It holds a special table called `sqlite_schema`, and our `CREATE TABLE` text is stored there as is. Since the rows grow from the end of the page, we look at the last bytes of page 1:
```bash
$ xxd -s 0xfb0 -l 80 test.db
00000fb0: 626c 6575 7365 7273 7573 6572 7302 4352  bleusersusers.CR
00000fc0: 4541 5445 2054 4142 4c45 2075 7365 7273  EATE TABLE users
00000fd0: 2869 6420 494e 5445 4745 5220 5052 494d  (id INTEGER PRIM
00000fe0: 4152 5920 4b45 592c 206e 616d 6520 5445  ARY KEY, name TE
00000ff0: 5854 2c20 6167 6520 494e 5445 4745 5229  XT, age INTEGER)
```
This is one row of `sqlite_schema`, stored as a record: type `table`, name `users`, tbl_name `users`, rootpage `2` (the `02` just before `CREATE`), and the `CREATE TABLE` text. The first bytes of page 1's b-tree header, at offset 100, show a leaf with a single cell:
```bash
$ xxd -s 100 -l 16 test.db
00000064: 0d00 0000 010f a500 0fa5 0000 0000 0000  ................
```
SQLite also tells us where the table lives:
```bash
$ sqlite3 test.db "SELECT rootpage, name FROM sqlite_schema;"
2|users
```
`rootpage = 2`, so the table starts at offset `(2 - 1) * 4096 = 4096`.

## Page 2: where the rows live
The first bytes of page 2 are its b-tree page header:
```bash
$ xxd -s 4096 -l 16 test.db
00001000: 0d00 0000 030f da00 0ff1 0fe5 0fda 0000  ................
```
Offsets below are relative to the start of the page.

| offset | size | bytes | meaning |
|---|---|---|---|
| 0 | 1 | `0d` | page type: table leaf (`0x05` would be a table interior page) |
| 1 | 2 | `00 00` | first free block: none |
| 3 | 2 | `00 03` | number of cells (rows): 3 |
| 5 | 2 | `0f da` | start of the cell content area: `0x0fda` is 4058 |
| 7 | 1 | `00` | fragmented free bytes: 0 |
| 8 | 6 | `0f f1 0f e5 0f da` | cell pointers, 2 bytes each: 4081, 4069, 4058 |

The header is 8 bytes and the three pointers come right after it. So the rows are not at the start of the page. Let's look at the end of it:
```bash
$ xxd -s 4096 test.db | tail -3
00001fd0: 0000 0000 0000 0000 0000 0903 0400 1501  ................
00001fe0: 6b68 6164 180a 0204 0017 016d 6f75 6164  khad.......mouad
00001ff0: 1e0d 0104 001d 0161 6264 656c 6c61 681b  .......abdellah.
```
The first row inserted (`abdellah`) sits at the very end of the page, and the last one (`khad`) is the closest to the middle. The cells grow from the end of the page toward the start, and the pointer array grows from the start toward the end. Here is the page with its real offsets:
```c
0        +---------------------------+
         | page header (8 bytes)     |
8        |---------------------------|
         | cell pointers (2B each)   |  ---> grows down
14       |---------------------------|
         |                           |
         |        free space         |
         |                           |
4058     |---------------------------|
         | cell 3: khad              |  <--- grows up
4069     | cell 2: mouad             |
4081     | cell 1: abdellah          |
4096     +---------------------------+
```
The cells use 38 bytes (`4096 - 4058`), which leaves 4044 bytes of free space for the next rows.

## Decoding one row byte by byte
Row 3 starts at 4058 (`0x0fda`). Its bytes are:
```c
09 03 04 00 15 01 6b 68 61 64 18
```
We read them from left to right:

| bytes | meaning |
|---|---|
| `09` | payload size: 9 bytes follow the row id (stored as a varint, a number that takes 1 to 9 bytes, here a single byte) |
| `03` | row id: 3 |
| `04 00 15 01` | record header, 4 bytes long (the `04` counts itself), then one serial type per column (a code that gives the type and size of the value) |
| `6b 68 61 64` | the text `khad` |
| `18` | `0x18` is 24, the age |

The serial types in the record header describe the three columns:
```c
00 ... column 1 (id): NULL
15 ... column 2 (name): 0x15 is 21, and 21 = 13 + 2n, so text of n = 4 bytes
01 ... column 3 (age): an 8 bit integer
```
Why is `id` stored as NULL? Because `id INTEGER PRIMARY KEY` is an alias of the row id, which is already the `03` just before the record. The value is not stored twice.

The other two rows have the same shape, only the sizes change:
```c
0a 02 04 00 17 01 "mouad" 1e     // 0x17 = 23 = 13 + 2*5  ... 0x1e = 30
0d 01 04 00 1d 01 "abdellah" 1b  // 0x1d = 29 = 13 + 2*8  ... 0x1b = 27
```
We can check the sizes. Row 3 takes 1 + 1 + 9 = 11 bytes, and `4058 + 11 = 4069`, which is exactly where row 2 starts.

## What happens with 10,000 rows
One page fills up quickly. A row takes about 15 bytes, plus a 2 byte pointer, so about 17 bytes. That gives 10,000 x 17 = 170,000 bytes, and `170000 / 4096` is about 42 pages. Page 2 is full after a few hundred rows, so SQLite moves its rows into new leaf pages (`0x0d`) and rewrites page 2 as an interior page (`0x05`) that holds, for each child, a page number and a row id. The root keeps its page number, so `sqlite_schema` never needs updating.

Here is what we get. We copy the database and insert 10,000 more rows:
```bash
$ cp test.db big.db
$ sqlite3 big.db "
WITH RECURSIVE c(x) AS (SELECT 4 UNION ALL SELECT x+1 FROM c WHERE x<10003)
INSERT INTO users SELECT x, 'user'||x, 20+x%40 FROM c;"

$ stat -c '%s %n' big.db
188416 big.db

$ sqlite3 big.db "PRAGMA page_count; SELECT count(*) FROM users; SELECT rootpage FROM sqlite_schema;"
46
10003
2
```
The file is 188416 bytes, and `188416 / 4096 = 46` pages, close to our estimate of 42 (one of the 46 is the root, and one is page 1). The root is still page 2, as expected. Its first bytes:
```bash
$ xxd -s 4096 -l 32 big.db
00001000: 0500 0000 2b0e fe00 0000 002e 0ffa 0ff4  ....+...........
00001010: 0fee 0fe8 0fe2 0fdc 0fd6 0fd0 0fca 0fc4  ................
```
| offset | size | bytes | meaning |
|---|---|---|---|
| 0 | 1 | `05` | page type: table interior |
| 3 | 2 | `00 2b` | number of cells: 43 |
| 8 | 4 | `00 00 00 2e` | right most child: page 46 (only interior pages have this field) |

So page 2 is now an interior page. It has 43 cells plus the right most pointer, which makes 44 children: pages 3 to 46. Let's read the first cell. The first pointer (right after the 12 byte interior header) says `0x0ffa`, which is 4090:
```bash
$ xxd -s $((4096+0xffa)) -l 6 big.db
00001ffa: 0000 0003 817e                           .....~
```
The first 4 bytes, `00 00 00 03`, are the child page number: page 3. The next bytes, `81 7e`, are a varint for the largest row id in that child. A varint uses 7 bits per byte, and the high bit says that another byte follows. So we compute `(0x01 << 7) | 0x7e`, which is 254. Page 3 holds the rows with row id up to 254, and its own header agrees:
```bash
$ xxd -s 8192 -l 8 big.db
00002000: 0d00 0000 fe02 0700                      ........
```
The first byte `0d` says leaf, and `00 fe` is 254 cells. The next two bytes (`02 07`) are where its cell content starts. The other leaves hold fewer rows, because longer values take more bytes: pages 4, 5 and 6 hold 240 each, page 7 holds 228, and page 46 holds 175. Over all the leaves the cells add up to 10003.

To find rowid 300, we start at the root. 300 is larger than 254, so we skip child 1 (page 3). The next key tells us which child holds 300, and we read that one leaf page and search its sorted pointers. That is 2 pages.

## Summary
- A SQLite file is a list of fixed size pages, 4096 bytes by default. Page N starts at `(N - 1) * page_size`.
- Page 1 starts with a 100 byte header and holds the schema, which says where each table's root page is.
- Inside a page, the pointers grow from the start and the rows grow from the end, so the free space is in the middle.
- A row is a record: a header with one type per column, then the values. The `INTEGER PRIMARY KEY` is the row id, so it is not stored twice.
- When a page is full, the table becomes a B-tree: interior pages hold keys and child page numbers, leaves hold the rows. The root here has 43 cells, so it addresses 44 leaves; a full interior page holds 500 or more, so 10003 rows need only 2 levels, so a lookup reads 2 pages, once the schema is loaded.

Pages are a common idea (PostgreSQL uses 8 KB pages, InnoDB 16 KB), but only SQLite and InnoDB keep the table's rows in a B+tree.
