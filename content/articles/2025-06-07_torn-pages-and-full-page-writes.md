---
title: "Torn Pages and full_page_writes"
date: 2025-06-07 16:24:37
type: articles
tags: [db, internals, postgres, wal, durability]
description: "Why PostgreSQL logs a full page image after each checkpoint: torn pages, full_page_writes, the WAL cost measured on and off, and InnoDB's doublewrite buffer."
keywords: ["torn page", "partial page write", "full_page_writes", "full page image", "WAL", "checkpoint", "checkpoint_timeout", "max_wal_size", "data checksums", "doublewrite buffer", "pg_waldump", "database internals"]
active: true
---

## Context
In [How Databases Survive a Crash](/articles/how-databases-survive-a-crash.html) the crash recovery was simple: replay the WAL (the write-ahead log, where PostgreSQL records each change before it changes the data file) on top of the data files. In [What fsync Really Promises](/articles/what-fsync-really-promises.html) we looked at how a write reaches stable media. This article is about a gap between the two: what if the data file page itself is damaged when the replay starts? (A checkpoint is the moment when all dirty pages are flushed to the data files, so recovery can start from there.)

This one is not an outage story. It is a design problem that the PostgreSQL authors had to solve, and the solution has a visible cost that we can measure. The facts below come from the PostgreSQL 16 documentation, pages [WAL Configuration](https://www.postgresql.org/docs/16/runtime-config-wal.html) and [Reliability](https://www.postgresql.org/docs/16/wal-reliability.html), and from the MySQL 8.0 manual for the InnoDB part. The numbers come from a throwaway container on this machine.

## Pages are bigger than what the disk writes atomically
PostgreSQL reads and writes its tables in pages of 8192 bytes (8 KB). The storage below it works in smaller units. The PostgreSQL documentation says that disk platters are divided into sectors, commonly 512 bytes each, and that every physical write processes a whole sector. A write of 8192 bytes is 16 sectors. If the power is lost in the middle, some sectors can be written and others not. No one promises that one 8 KB write is all or nothing. We did not reproduce a torn page here.

The result is a torn page (also called a partial page write): a page on disk that is half old and half new (each half in the drawing is 8 sectors).
```
8 KB page, old version:  [ A A A A | A A A A ]
we write the new one:    [ B B B B | B B B B ]
power cut in the middle: [ B B B B | A A A A ]   <- torn: valid-looking, but a mix
```
This needs the machine or the operating system to stop, for example a power loss or a kernel crash. If only the PostgreSQL process dies, the kernel still finishes the write it was given.

## Why WAL replay cannot fix a torn page
Most WAL records do not contain the new page. They are "physiological": they name a page and describe a change inside it: "insert this tuple at slot 5 of block 17", "set this tuple's xmax". Replaying such a record assumes the page is in a known state, either the state before the change or already after it. A torn page is neither. The documentation says it plainly: the row-level change data normally stored in WAL will not be enough to completely restore such a page during post-crash recovery.

So the recovery from [How Databases Survive a Crash](/articles/how-databases-survive-a-crash.html) has a hole. It is correct only if every page it touches is intact.

## The fix: full_page_writes
When `full_page_writes` is on (the default), the server writes the content of a page to the WAL the first time it modifies that page after a checkpoint. This record is called a full page image (FPI), and it is stored inside the normal WAL record of that change. The image skips the free space inside the page, so it is often smaller than 8 KB (we measure it below).

During crash recovery, when the replay meets a record with an FPI, it restores the page from the log and only then goes on with the later small records. The old content of the page is not even read. Whatever state the page had on disk, torn or not, it is replaced by a good copy. The WAL itself is protected by a CRC-32C on each record, so the FPI inside it can be checked.

Why only the first change after a checkpoint? The documentation explains it: WAL replay always starts from a checkpoint, so one image per page per checkpoint is enough. Any change after the first one is replayed on top of an image that the replay will restore anyway.
```
checkpoint            first change to page 17          later changes to page 17
    |                 WAL: [ full image + change ]     WAL: [ small change ] [ small change ]
    v
--------------------------------------------------------------------------> WAL
```

## The cost, and why checkpoint spacing matters
An FPI is up to a whole page, against a record of a few dozen bytes. The documentation says this increases the amount of data written to WAL, and that one way to reduce the cost is to increase the checkpoint interval parameters. The reasoning: each checkpoint restarts the "first change" rule for every page. Checkpoints that are close together mean many pages get a new image each time. The two settings are:

- `checkpoint_timeout`: the maximum time between automatic checkpoints. The default is five minutes. A larger value can increase the time needed for crash recovery.
- `max_wal_size`: the WAL size that triggers a checkpoint during automatic checkpoints. It is a soft limit.

So WAL volume does not follow the amount of work. Because of the "first change per page" rule, it jumps right after a checkpoint, then falls back. The documentation also lists `wal_compression` (off by default), which compresses the images. Next we measure the spike.

## Setup
A throwaway container, using the local image:
```bash
$ docker run -d --name blog-f9 -e POSTGRES_PASSWORD=x postgres:16
$ for i in $(seq 20); do docker exec blog-f9 pg_isready -U postgres && break; sleep 1; done
/var/run/postgresql:5432 - no response
/var/run/postgresql:5432 - no response
/var/run/postgresql:5432 - accepting connections
```
We want a workload that touches many pages and changes very little in each one. This table has 60000 rows of about 100 bytes, with `fillfactor = 50` so that an update stays on the same page (a HOT update, no index change, see [Where Updated Rows Go](/articles/where-updated-rows-go-heap-mvcc-and-dead-tuples.html)). `fillfactor = 50` means each page is filled to half only, and the rest is left free so that an update fits in the same page:
```sql
CREATE TABLE t (id int PRIMARY KEY, n int, pad text) WITH (fillfactor = 50);
INSERT INTO t SELECT g, 0, repeat('x', 100) FROM generate_series(1, 60000) g;
SELECT count(DISTINCT (ctid::text::point)[0]::int) AS pages FROM t;
```
```
 pages 
-------
  2069
(1 row)
```
The table has 2069 heap pages. The workload updates one row in each page (the row with the lowest `id` of each block, found from `ctid`), so 2069 rows. The script, saved as `run.sql`, reads the WAL position (LSN, the byte address in the log) before and after, and the `pg_stat_wal` counters (`wal_fpi` is the number of full page images, `wal_bytes` the WAL bytes written). `pg_stat_force_next_flush()` makes this session publish its statistics at once, because they are otherwise sent with a delay:
```sql
SELECT pg_stat_force_next_flush();
SELECT pg_current_wal_lsn() AS start_lsn \gset
SELECT wal_fpi AS fpi0, wal_bytes AS bytes0 FROM pg_stat_wal \gset
UPDATE t SET n = n + 1 WHERE id IN (SELECT min(id) FROM t GROUP BY (ctid::text::point)[0]::int);
SELECT pg_current_wal_lsn() AS end_lsn \gset
SELECT pg_stat_force_next_flush();
SELECT pg_wal_lsn_diff(:'end_lsn', :'start_lsn') AS wal_bytes_lsn,
       (SELECT wal_fpi FROM pg_stat_wal) - :fpi0 AS fpi,
       (SELECT wal_bytes FROM pg_stat_wal) - :bytes0 AS wal_bytes_stat;
```
We run it with `docker exec -i blog-f9 psql -U postgres < run.sql`.

## Run 1: full_page_writes on, right after a checkpoint
```bash
$ docker exec blog-f9 psql -U postgres -c "SHOW full_page_writes;"   # on
$ docker exec blog-f9 psql -U postgres -c "CHECKPOINT;"
$ docker exec -i blog-f9 psql -U postgres < run.sql
```
```
 wal_bytes_lsn | fpi  | wal_bytes_stat 
---------------+------+----------------
       8914432 | 2069 |        8873835
```
The update of 2069 rows wrote 8914432 bytes of WAL (about 8.5 MiB), and `wal_fpi` went up by 2069: exactly one image per page we touched.

## Run 2: the same statement again, no checkpoint in between
We run the same `run.sql` a second time, without `CHECKPOINT`:
```
 wal_bytes_lsn | fpi | wal_bytes_stat 
---------------+-----+----------------
        282200 |   0 |         268945
```
Same rows, same change, 282200 bytes and no image. All 2069 pages were already modified since the last checkpoint, so each one only needed a small record. That is about 32 times less WAL than run 1 for the same statement.

## Runs 3 and 4: full_page_writes off
The setting can be changed with a reload, no restart:
```bash
$ docker exec blog-f9 psql -U postgres -c "ALTER SYSTEM SET full_page_writes = off;" -c "SELECT pg_reload_conf();"
$ docker exec blog-f9 psql -U postgres -c "SHOW full_page_writes;"   # off
$ docker exec blog-f9 psql -U postgres -c "CHECKPOINT;"
$ docker exec -i blog-f9 psql -U postgres < run.sql
```
```
 wal_bytes_lsn | fpi | wal_bytes_stat 
---------------+-----+----------------
        282240 |   0 |         273142
```
Right after a checkpoint, with the setting off, the same statement writes 282240 bytes and no image, the same as a run that needs none. That is run 3. Run 4 is the same statement again without a checkpoint, same pages, so it should cost the same:
```bash
$ docker exec -i blog-f9 psql -U postgres < run.sql
```
```
 wal_bytes_lsn | fpi | wal_bytes_stat 
---------------+-----+----------------
        282200 |   0 |         273081
```

| Run | full_page_writes | Checkpoint before | WAL bytes (LSN difference) | FPIs |
|---|---|---|---|---|
| 1 | on | yes | 8914432 | 2069 |
| 2 | on | no | 282200 | 0 |
| 3 | off | yes | 282240 | 0 |
| 4 | off | no | 282200 | 0 |

The cost of the setting is the difference between run 1 and run 3: about 8.2 MiB (8632192 bytes) for 2069 pages, and it is paid once per page per checkpoint. The two byte counts (the LSN difference and `wal_bytes`) differ by 0.5% in run 1 and by 3% to 5% in the others. We did not look into why. They tell the same story.

## What an image looks like in the log
`pg_waldump` prints WAL records, and in its output a record that carries a full page image is marked `FPW` (the option `-b` lists block details and `--stats` counts the images). First we look up the page of row 40000. Then we run a checkpoint, remember the WAL position, update row 1, row 2 (same page as row 1) and row 40000, and print the heap records after that position:
```bash
$ docker exec blog-f9 psql -U postgres -t -A -c "SELECT (ctid::text::point)[0]::int FROM t WHERE id = 40000;"
1379
$ docker exec blog-f9 psql -U postgres -c "CHECKPOINT;"
$ docker exec blog-f9 psql -U postgres -t -A -c "SELECT pg_current_wal_lsn();"
0/3000150
$ docker exec blog-f9 psql -U postgres -c "UPDATE t SET n = n + 1 WHERE id = 1;"
$ docker exec blog-f9 psql -U postgres -c "UPDATE t SET n = n + 1 WHERE id = 2;"
$ docker exec blog-f9 psql -U postgres -c "UPDATE t SET n = n + 1 WHERE id = 40000;"
$ docker exec blog-f9 psql -U postgres -c "SELECT pg_switch_wal();"
$ docker exec blog-f9 sh -c "/usr/lib/postgresql/16/bin/pg_waldump -p /var/lib/postgresql/data/pg_wal -s 0/3000150 | grep Heap"
```
Output, with the `tx` field removed and each line cut after the block number:
```
rmgr: Heap2       len (rec/tot):     60/  4152, lsn: 0/03000150, prev 0/030000D8, desc: PRUNE ... blkref #0: rel 1663/5/16384 blk 0 FPW
rmgr: Heap        len (rec/tot):     71/    71, lsn: 0/03001188, prev 0/03000150, desc: HOT_UPDATE ... blkref #0: rel 1663/5/16384 blk 0
rmgr: Heap2       len (rec/tot):     61/    61, lsn: 0/030011F8, prev 0/030011D0, desc: PRUNE ... blkref #0: rel 1663/5/16384 blk 0
rmgr: Heap        len (rec/tot):     71/    71, lsn: 0/03001238, prev 0/030011F8, desc: HOT_UPDATE ... blkref #0: rel 1663/5/16384 blk 0
rmgr: Heap        len (rec/tot):     65/  4297, lsn: 0/030012A8, prev 0/03001280, desc: HOT_UPDATE ... blkref #0: rel 1663/5/16384 blk 1379 FPW
```
Read `len (rec/tot)` as the record's own data against its total size with images. The first change to block 0 is a `PRUNE` record (the page cleans up old row versions before the update, see the article on heap and MVCC) of 60 bytes of its own and 4152 in total, marked `FPW`. The next records for block 0 are 61 and 71 bytes, with no image. Block 1379, the page of row 40000, gets its own image on its first change after the checkpoint, here the `HOT_UPDATE` record (65 bytes of its own, 4297 in total).

The images are about 4 KB, not 8192. PostgreSQL leaves the unused gap between `pd_lower` and `pd_upper` out of a full page image (the "hole"). We checked this in the source, in the [`xloginsert.c`](https://github.com/postgres/postgres/blob/REL_16_STABLE/src/backend/access/transam/xloginsert.c) of the 16 branch: it records the hole offset and length of the page and does not copy those bytes. With `fillfactor = 50` each page holds about 29 rows, around 4 KB, and the other 4 KB is that gap. The size of an image follows how full the page is, which is why block 0 and block 1379 differ. The numbers fit: an image of about 4.1 KB, times 2069 pages, is most of the 8914432 bytes of run 1.

## Data checksums detect, they do not repair
`initdb --data-checksums` turns on checksums on data pages. The documentation says data pages are not checksummed by default, while the full page images in WAL are protected (by the record CRC). A checksum can tell that a page read from disk is wrong, for example torn. It gives no other copy of the page, so it cannot fix anything: you restore from a backup or from the WAL. The documentation also notes that with checksums enabled, hint bit changes are always WAL-logged, as with `wal_log_hints = on`, so they also get a full page image after a checkpoint. `full_page_writes` and checksums solve two different parts of the problem, one repairs a page that crashed in the middle of a write, the other notices a page that went bad.

## How InnoDB solves it
MySQL's InnoDB has the same problem and a different answer, the doublewrite buffer. According to the MySQL 8.0 manual, it is a storage area where InnoDB writes pages flushed from the buffer pool before writing them to their proper position in the data files. If the operating system, the storage or the `mysqld` process fails in the middle of a page write, InnoDB finds a good copy of the page in the doublewrite buffer during crash recovery. The manual adds that the data is written in a large sequential chunk with a single `fsync()` call, so it does not need twice the I/O operations. PostgreSQL puts the safe copy in the WAL, once per checkpoint. InnoDB puts it in a separate area, on every page flush. We did not measure InnoDB here. See the [manual page](https://dev.mysql.com/doc/refman/8.0/en/innodb-doublewrite-buffer.html).

## Clean up, and keep the setting on
We put the setting back to its default, checked it, and removed the container:
```bash
$ docker exec blog-f9 psql -U postgres -c "ALTER SYSTEM RESET full_page_writes;" -c "SELECT pg_reload_conf();"
$ docker exec blog-f9 psql -U postgres -t -A -c "SHOW full_page_writes;"
on
$ docker rm -f blog-f9
```
The setting must stay on in nearly every real system. The documentation says that turning it off speeds normal operation but might lead to unrecoverable data corruption, or silent data corruption, after a system failure, with risks similar to turning off `fsync`. The only case it mentions for turning it off is a file system that prevents partial page writes, ZFS for example. Our table shows what the setting costs: a spike after each checkpoint. The documentation's suggestion to reduce it is longer checkpoint spacing, which also means a longer crash recovery.

## Summary
- PostgreSQL writes 8 KB pages, but disks write sectors (commonly 512 bytes), so a crash during a write can leave a page half old and half new.
- Most WAL records describe a change, not a page, so replaying them on a torn page cannot repair it.
- Torn pages need an operating system crash or a power loss, not just a PostgreSQL process crash.
- With `full_page_writes = on`, the first change to a page after each checkpoint puts a full page image in the WAL, and recovery restores it first.
- Measured here: updating one row in each of 2069 pages wrote 8914432 bytes of WAL right after a checkpoint (2069 images) and 282200 bytes the second time (no image). With the setting off, the same statement wrote 282240 bytes.
- Longer `checkpoint_timeout` and bigger `max_wal_size` mean fewer checkpoints, so fewer images. Data checksums only detect a bad page. InnoDB uses a doublewrite buffer instead.
