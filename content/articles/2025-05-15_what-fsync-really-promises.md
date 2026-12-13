---
title: "What fsync Really Promises"
date: 2025-05-15 23:02:51
type: articles
tags: [db, internals, postgres, fsync, durability]
description: "What write() and fsync() really guarantee on Linux: page cache, device cache, the fsyncgate bug, and real fsync timings measured in C and in PostgreSQL."
keywords: ["fsync", "fdatasync", "page cache", "durability", "fsyncgate", "PostgreSQL", "pg_test_fsync", "wal_sync_method", "data_sync_retry", "database internals"]
active: true
---

## Context
In [How Databases Survive a Crash](/articles/how-databases-survive-a-crash.html) we killed PostgreSQL with `docker kill` and the committed rows came back. The rows came back from the WAL (the write-ahead log, the file where PostgreSQL records each change before it touches the data files).

That test has a gap: `docker kill` stops the processes, but the operating system keeps its file cache (the page cache), so the WAL was still there even if nobody had flushed it. It tested the WAL replay, not `fsync`. We did not cut the power either, so no test in this article shows lost data: that would need a virtual machine that can be powered off, or a device-mapper target such as `dm-flakey` that drops writes. What we show is the path of a write, a real bug (fsyncgate) where a failed `fsync` lost data without any error on the retry, and the cost of `fsync` on this machine, in C and in PostgreSQL. Times are in microseconds (us) and milliseconds (ms): 1 ms = 1000 us.

## The path of a write
When a program calls `write()`, the data does not go to the disk. It crosses several layers, and each layer can lose it in a different failure.
```
process memory      kernel                    device                 media
+-----------+     +--------------+         +--------------+      +-----------+
| buffer    | --> | page cache   | ------> | write cache  | ---> | flash /   |
| (your     |     | (dirty page) |         | (volatile)   |      | platters  |
|  array)   |     +--------------+         +--------------+      +-----------+
+-----------+
   write()  returns here          writeback         flush      stable
```
1. The program fills a buffer in its own memory.
2. `write()` copies the bytes into the kernel page cache. The page is now dirty. `write()` returns. For the program the data is "written".
3. Later, the kernel does writeback: it sends dirty pages to the device, on its own schedule (a timer, or memory pressure).
4. The device may keep the data in its own write cache first, which is fast memory that is lost if the power is cut.
5. Only the last step, the stable media, survives a power cut.

`fsync(fd)` asks the kernel to do steps 3 and 4 for this file now, and to wait until the device says the data is stable. `fdatasync(fd)` is the same, but it skips metadata that is not needed to read the data back (like the modification time), so it can do less work. When `fsync` returns without an error, the file data is on stable media, as far as the kernel and the device can tell (see the [fsync(2) man page](https://man7.org/linux/man-pages/man2/fsync.2.html)). That is the whole promise. It does not cover a new file's name in its directory (the directory needs its own `fsync`), and it is only as honest as the device that answers the flush. `fdatasync` still flushes the file size when it changed, since the data could not be read back without it.

To make the device cache durable, the kernel sends either a cache flush command (empty the whole cache) or marks a single write as "force unit access" (FUA: this write must reach stable media before it is acknowledged). `fsync` uses these, and this is the step that costs milliseconds.

## What each failure keeps
The failures are not equal, and this is the gap in the previous article.

| What happens | Process memory | Page cache | Device cache | Stable media |
|---|---|---|---|---|
| Process crash (`kill -9`, `docker kill`) | lost | kept | kept | kept |
| Operating system crash (power stays on) | lost | lost | kept, the device keeps running | kept |
| Power cut | lost | lost | lost, unless flushed (or the device has a battery or capacitor) | kept |

A process crash keeps everything that `write()` already handed to the kernel, because the kernel and the machine are still running. So a database that never calls `fsync` still looks perfectly safe in a kill test. The page cache protects it. An operating system crash and a power cut both remove the page cache, but only the power cut also empties the device cache. Then only the data that `fsync` pushed down is still there. This is why the `docker kill` test could not tell `fsync = on` from `fsync = off`.

## Where fsync fits in a database
PostgreSQL uses it at `COMMIT`. The WAL record of the commit is written, then the WAL file is flushed with the sync method set in `wal_sync_method`, and only then the client gets the answer. If the flush is skipped, a power cut can remove a commit that the client was told was done. (The same flush appears in [How Databases Survive a Crash](/articles/how-databases-survive-a-crash.html) as "flush the WAL to disk".)
```
COMMIT
  |
  +--> write() the WAL record      -> page cache (fast, not durable)
  +--> fdatasync(wal fd)           -> device flush (slow, durable)  <- here
  +--> answer "COMMIT" to the client
```
There is also `O_DIRECT`, a flag on `open()` that skips the page cache and sends the data straight to the device. It does not promise durability: the data can still sit in the device write cache, and the file's metadata may not be on disk. Separately, opening a file with `O_DSYNC` makes every `write()` wait as if `fdatasync()` followed it. PostgreSQL's `open_datasync` method uses this (the benchmark below also adds `O_DIRECT` to it).

## fsyncgate: when fsync fails
What should happen when `fsync` returns an error, for example an I/O error on the disk? A natural answer is: call it again until it works. In 2018 the PostgreSQL community found that on Linux this is wrong. The story is in the LWN article [PostgreSQL's fsync() surprise](https://lwn.net/Articles/752063/) and on the PostgreSQL wiki page [Fsync Errors](https://wiki.postgresql.org/wiki/Fsync_Errors); the thread is known as fsyncgate.

The mechanism, as these sources describe it:
```
dirty page P
  |
  +--> writeback fails (I/O error)
  +--> kernel reports the error to fsync ONCE, to the open descriptors
  +--> the page may be dropped from the cache / marked clean
  |
retry: fsync()
  +--> nothing is dirty any more, no new error   -> returns 0 (success)
  +--> the program believes the data is on disk  -> it is not
```
After a failed writeback, Linux reports the error once and may drop the dirty pages. The second `fsync` has nothing left to flush, so it succeeds. A database that retried would then go on, write a checkpoint, remove the WAL that covered those pages, and the change would be lost with no error anywhere. (The "reported once" is a simplification of how the kernel tracks errors, but it is what matters for the retry.)

A second part of the bug was in how PostgreSQL used files: it closed and reopened files and let another process (the checkpointer) call `fsync`. On Linux before 4.13, and between 4.13 and 4.15, that process could miss the error entirely. Newer kernels (4.14, and 4.16 and later) fix that, but they still report the error only once, so the retry problem remains. This is also why "keep the file open and retry" is not an answer.

PostgreSQL's answer is to stop trusting the cache after such an error. If `fsync` fails, the server raises a PANIC and restarts, and recovery rebuilds the pages from the WAL, which is still there because the checkpoint did not finish. The PANIC arrived in the February 2019 minor releases for 9.4 through 11 (for example 11.2), together with a setting, `data_sync_retry`, whose default `off` means "do not retry, crash". The rule it teaches is general: after a failed `fsync`, the state of the file is unknown, and the only safe path is to go back to a source that you know is durable, here the log.

## Setup
We use a throwaway Docker container with PostgreSQL 16, and a small C program. First the settings that matter, on a fresh server:
```bash
$ docker exec blog-a8 psql -U postgres -c "SHOW wal_sync_method;" -c "SHOW fsync;" -c "SHOW data_sync_retry;"
 wal_sync_method 
-----------------
 fdatasync
(1 row)

 fsync 
-------
 on
(1 row)

 data_sync_retry 
-----------------
 off
(1 row)
```
The server uses `fdatasync` for the WAL, `fsync` is on, and a failed sync is not retried. Do not turn `fsync` off on a real database: after a power cut the files can be corrupted, not only a few commits lost (the PostgreSQL documentation for the `fsync` setting says the same).

The C programs below ran on the host, in a directory on an ext4 filesystem on an NVMe SSD (`lsblk` shows the disk with an `nvme` transport, `df -T .` shows ext4), not on a Docker overlay layer. The `pg_test_fsync` numbers further down come from the container, in an earlier run, so they are not directly comparable with the C numbers. Other containers were running on this machine, so some runs are noisy.

## The cost of fsync in C
The program below appends 2000 records of 100 bytes to a file. It does it twice: once with only `write()`, once with `fsync()` after each `write()`. We ran it 5 times.
```c
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <unistd.h>

static double now(void) {
    struct timespec t;
    clock_gettime(CLOCK_MONOTONIC, &t);
    return t.tv_sec + t.tv_nsec / 1e9;
}

static double run(const char *path, int n, int do_sync) {
    int fd = open(path, O_WRONLY | O_CREAT | O_TRUNC, 0644);
    char rec[100];
    memset(rec, 'x', sizeof rec);
    double start = now();
    for (int i = 0; i < n; i++) {
        if (write(fd, rec, sizeof rec) != sizeof rec) { perror("write"); exit(1); }
        if (do_sync && fsync(fd) != 0) { perror("fsync"); exit(1); }
    }
    double secs = now() - start;
    close(fd);
    unlink(path);
    return secs;
}

int main(int argc, char **argv) {
    int n = 2000;
    const char *path = argc > 1 ? argv[1] : "test.dat";
    double a = run(path, n, 0);
    double b = run(path, n, 1);
    printf("%d writes of 100 bytes\n", n);
    printf("write() only      : %8.1f ms  (%7.1f us per write)\n", a * 1e3, a * 1e6 / n);
    printf("write() + fsync() : %8.1f ms  (%7.1f us per write)\n", b * 1e3, b * 1e6 / n);
    return 0;
}
```
```bash
$ gcc -O2 -o writes writes.c
$ ./writes ./test.dat
2000 writes of 100 bytes
write() only      :      1.8 ms  (    0.9 us per write)
write() + fsync() :   5300.4 ms  ( 2650.2 us per write)
```
Over the 5 runs:

| Loop | Median | Min | Max |
|---|---|---|---|
| `write()` only | 2.7 ms (1.4 us per write) | 1.8 ms | 3.0 ms |
| `write()` + `fsync()` | 5231 ms (2616 us per write) | 5151 ms | 5300 ms |

Without `fsync`, a write takes about 1 microsecond, mostly the system call and the copy into the page cache. With `fsync` after each write it takes about 2.6 milliseconds, and the 2000 records take 5 seconds. The synced loop varies by 3% between runs (an earlier run, on a busier machine, gave 8441 ms), and the unsynced loop varies by more than 60% because it is only a couple of milliseconds. The ratio between the loops, from the medians, is about 1900, and across runs it ranges from about 1700 to about 2900. So the gap is roughly three orders of magnitude, but the exact ratio is not stable. Most of the 2.6 ms is the flush and the filesystem work needed to make the new file size durable. We did not measure the parts separately. For a real benchmark, repeat more and take the median.

This is also the reason for group commit in databases (several transactions share one flush): if many transactions commit at the same time, one flush can make all of their WAL records durable. The cost per commit is then the cost of one flush divided by the number of waiting commits.

## Comparing sync methods with pg_test_fsync
PostgreSQL ships a tool that measures the sync methods it supports. We run it inside the container, with 2 seconds per test. The output is trimmed to the parts we use.
```bash
$ docker exec blog-a8 /usr/lib/postgresql/16/bin/pg_test_fsync -s 2 -f /var/lib/postgresql/data/testfile
2 seconds per test
O_DIRECT supported on this platform for open_datasync and open_sync.

Compare file sync methods using one 8kB write:
        open_datasync                      2872.710 ops/sec     348 usecs/op
        fdatasync                           526.468 ops/sec    1899 usecs/op
        fsync                               387.267 ops/sec    2582 usecs/op
        fsync_writethrough                              n/a
        open_sync                           416.130 ops/sec    2403 usecs/op

Test if fsync on non-write file descriptor is honored:
        write, fsync, close                 383.134 ops/sec    2610 usecs/op
        write, close, fsync                 384.489 ops/sec    2601 usecs/op

Non-sync'ed 8kB writes:
        write                            723821.243 ops/sec       1 usecs/op
```
How to read it:

| Line | Meaning |
|---|---|
| `fdatasync` | `write()` then `fdatasync()`: about 1.9 ms per 8 kB. This is the default on Linux and what our server uses. |
| `fsync` | The same with `fsync()`: about 2.6 ms. In this run it was slower than `fdatasync`, which fits the documentation (it also flushes metadata), but we ran it once. This is close to the 2.6 ms of our C program, although that program appends and `pg_test_fsync` overwrites one file. |
| `fsync_writethrough` | `n/a` on Linux: this method exists for other systems. |
| `open_datasync`, `open_sync` | The file is opened with `O_DSYNC` or `O_SYNC` (and `O_DIRECT`, as the first line of the output says), so each `write()` is synchronous and no separate call is needed. |
| `write, close, fsync` | `fsync` on a descriptor that did not do the write. The times are about the same as the normal case, which suggests the sync still covers the data. |
| `write` (non-synced) | Only the page cache: 1 microsecond, 723821 operations per second, against 387 to 526 with a sync. |

The difference between a plain write and a synced write is about three orders of magnitude, as in our C program. The differences between the sync methods are much smaller, but one stands out: `open_datasync` was far faster than the others (348 us against 1899 us for `fdatasync`). We do not treat 348 us as proof of anything. The `open_*` tests use `O_DIRECT` and the `fdatasync` and `fsync` tests use ordinary buffered writes, so they do not follow the same path in the kernel. But `open_sync`, also direct, took 2403 us, so the gap is not only about `O_DIRECT`.

To check this we wrote a second C program (same directory, same disk). It overwrites one preallocated 8192-byte block 500 times, with an aligned buffer, and times four ways to make each write durable:
```c
#define _GNU_SOURCE
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <unistd.h>

static double now(void) {
    struct timespec t;
    clock_gettime(CLOCK_MONOTONIC, &t);
    return t.tv_sec + t.tv_nsec / 1e9;
}

static double run(const char *path, int n, int flags, int use_fdatasync) {
    char *buf;
    if (posix_memalign((void **)&buf, 4096, 8192)) exit(1);
    memset(buf, 'x', 8192);
    int fd = open(path, O_WRONLY | O_CREAT | flags, 0644);
    if (fd < 0) { perror("open"); exit(1); }
    if (ftruncate(fd, 8192) != 0) { perror("ftruncate"); exit(1); }
    if (pwrite(fd, buf, 8192, 0) != 8192) { perror("pwrite"); exit(1); }
    fsync(fd);
    double start = now();
    for (int i = 0; i < n; i++) {
        if (pwrite(fd, buf, 8192, 0) != 8192) { perror("pwrite"); exit(1); }
        if (use_fdatasync && fdatasync(fd) != 0) { perror("fdatasync"); exit(1); }
    }
    double us = (now() - start) * 1e6 / n;
    close(fd);
    unlink(path);
    return us;
}

int main(int argc, char **argv) {
    const char *p = argc > 1 ? argv[1] : "m.dat";
    printf("fdatasync (buffered)  %8.1f us\n", run(p, 500, 0, 1));
    printf("O_DSYNC               %8.1f us\n", run(p, 500, O_DSYNC, 0));
    printf("O_DSYNC|O_DIRECT      %8.1f us\n", run(p, 500, O_DSYNC | O_DIRECT, 0));
    printf("O_SYNC|O_DIRECT       %8.1f us\n", run(p, 500, O_SYNC | O_DIRECT, 0));
    return 0;
}
```
Five runs, microseconds per write:

| Run | `fdatasync` (buffered) | `O_DSYNC` | `O_DSYNC` + `O_DIRECT` | `O_SYNC` + `O_DIRECT` |
|---|---|---|---|---|
| 1 | 1950 | 1905 | 337 | 2533 |
| 2 | 4582 | 5539 | 2713 | 9515 |
| 3 | 5141 | 6217 | 3210 | 9785 |
| 4 | 8304 | 10123 | 2963 | 5545 |
| 5 | 1947 | 1930 | 430 | 2715 |
| Median | 4582 | 5539 | 2713 | 5545 |

Runs 2 to 4 were noisy (the machine was busy), so look at the quiet runs 1 and 5. There, `O_DSYNC` without `O_DIRECT` costs the same as `fdatasync` (about 1900 us), `O_DSYNC` with `O_DIRECT` is about 4 to 6 times faster (337 and 430 us), and `O_SYNC` with `O_DIRECT` is the slowest (about 2500 to 2700 us). In every run, `O_DSYNC | O_DIRECT` was the fastest of the four. This reproduces the shape of the `pg_test_fsync` result: the fast row is the one that combines `O_DSYNC` and `O_DIRECT`. We did not find out why. One possible cause is that the kernel sends a direct `O_DSYNC` write as a single write with the FUA flag, instead of a write followed by a cache flush. Another is that the virtual disk acknowledges early. We tested neither. The PostgreSQL documentation also warns that these differences may not show up in real throughput. Before changing `wal_sync_method`, run the tool on the real disk, and do not trust a number that looks too good until you know the disk really flushes.

## Seeing the sync call of a COMMIT
We can look at the system calls of a backend at `COMMIT`. We start a throwaway container with the `SYS_PTRACE` capability, which `strace` needs to attach to a process:
```bash
$ docker run -d --name blog-f8 --cap-add=SYS_PTRACE -e POSTGRES_PASSWORD=x postgres:16
```
The image has no `strace`, so we copy the host binary and the libraries it needs (`ldd /usr/bin/strace` lists them; `libc` is already in the image):
```bash
$ docker exec blog-f8 mkdir -p /tmp/st
$ docker cp -L /usr/bin/strace blog-f8:/tmp/st/strace
$ for l in libunwind-ptrace.so.0 libunwind-x86_64.so.8 libunwind.so.8 liblzma.so.5; do
>   docker cp -L /lib/x86_64-linux-gnu/$l blog-f8:/tmp/st/$l; done
$ docker exec -e LD_LIBRARY_PATH=/tmp/st blog-f8 /tmp/st/strace -V | head -1
```
This works only because the host and the image have a compatible `libc`. Installing `strace` with `apt-get` in the container is the cleaner route, but it needs network access; we copied the host binary instead. Another route that needs no copy is to run `sudo strace` on the host, since the container's processes are visible there.

In one session we ask for the backend process id with `SELECT pg_backend_pid();` (it printed `119`), and keep the session open. From a second shell we attach `strace` to that pid (`-T` prints the time spent in each call, `-f` follows threads and children, `-e trace=` limits the output to the calls we care about, so all other system calls are hidden), and then run an `INSERT` in the first session:
```bash
$ docker exec -e LD_LIBRARY_PATH=/tmp/st blog-f8 /tmp/st/strace -f -T -e trace=write,pwrite64,fsync,fdatasync -p 119
/tmp/st/strace: Process 119 attached
pwrite64(16, "\23\321\5\0\1\0\0\0\0\240Q\1\0\0\0\0\315\32\0\0\0\0\0\0\2100\0\270\2100\0\240"..., 8192, 5349376) = 8192 <0.000039>
fdatasync(16)                           = 0 <0.002192>
+++ exited with 0 +++
```
With `synchronous_commit = on`, the backend itself writes and syncs the WAL. There are two calls for the whole `INSERT` and its commit. `pwrite64` writes one 8192-byte WAL page at an offset in the WAL file (8192 is the WAL block size) and took 39 us. `fdatasync` on the same descriptor makes it durable, took 2.2 ms, and `COMMIT` waits for it. This is the `fdatasync` set by `wal_sync_method`. The last line only shows that the session ended. The first call is the `write()` of our diagram, the second is the flush, and it is where the time goes in the benchmarks above. We removed the container afterwards.

## Summary
- `write()` only copies data into the kernel page cache. Data reaches stable media after writeback and a device flush, which `fsync` and `fdatasync` force and wait for.
- A process crash keeps the page cache, an operating system crash or a power cut does not, and only a power cut also empties the device cache. A `docker kill` test checks the WAL replay but cannot check `fsync`.
- On this machine, 2000 small writes took a median of 2.7 ms without `fsync` and 5231 ms with `fsync` after each one: about three orders of magnitude, with a ratio that varies between runs.
- PostgreSQL syncs the WAL at `COMMIT`: we saw one `pwrite64` (39 us) and one `fdatasync` (2.2 ms) in the backend. `pg_test_fsync` compares the sync methods on your own disk, and a fast `open_datasync` row is not proof that the disk flushes.
- fsyncgate: a retry of a failed `fsync` can succeed while the data is lost, so PostgreSQL PANICs instead (`data_sync_retry = off`, since the February 2019 minor releases).
