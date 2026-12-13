---
title: "Locks, and the Queue Behind Them"
date: 2025-07-24 09:47:26
type: articles
tags: [db, internals, postgres, locks, concurrency]
description: "See how one quick ALTER TABLE can freeze a PostgreSQL table: lock modes, the lock queue, a real pg_locks timeline, and lock_timeout as the simple fix."
keywords: ["PostgreSQL locks", "ACCESS EXCLUSIVE", "ALTER TABLE lock queue", "lock_timeout", "pg_locks", "pg_blocking_pids", "zero downtime migrations", "idle_in_transaction_session_timeout"]
active: true
---

## Context
A schema change that takes a few milliseconds can still take a whole application down for many seconds. The change itself is fast. What hurts is the time it spends waiting for a lock, and what that wait does to every other query that comes after it.

This article builds on [Transactions and ACID, With Real Failures](/articles/transactions-and-acid-with-real-failures.html), where sessions run in parallel and transactions stay open. A session is one connection to the database, and a transaction is a group of statements that commit or roll back together. A lock is held until the transaction commits or rolls back, not until the statement ends. Here we look at the locks PostgreSQL takes on a table, at the queue those locks wait in, and we reproduce the outage with three `psql` sessions. Then we fix it with a timeout.

## Table-level lock modes
Every statement that touches a table takes a lock on it first. There are eight modes. The names are historical, and all eight are table-level locks, even the ones with "row" in their name. The only real difference between two modes is the set of modes they conflict with. Two transactions cannot hold conflicting modes on the same table at the same time. A transaction never conflicts with itself.

Five modes matter in practice. The other three are `ROW SHARE` (taken by `SELECT FOR UPDATE`), `SHARE ROW EXCLUSIVE` and `EXCLUSIVE`; we skip them.

| Mode | Taken by |
|---|---|
| `ACCESS SHARE` | `SELECT` |
| `ROW EXCLUSIVE` | `INSERT`, `UPDATE`, `DELETE` |
| `SHARE UPDATE EXCLUSIVE` | `VACUUM` (not `FULL`), `CREATE INDEX CONCURRENTLY` |
| `SHARE` | `CREATE INDEX` (without `CONCURRENTLY`) |
| `ACCESS EXCLUSIVE` | `DROP TABLE`, `TRUNCATE`, and most forms of `ALTER TABLE` |

The conflict table for these five (X means the two modes conflict). It comes from the PostgreSQL 16 documentation, section "Explicit Locking":

| requested \ held | ACCESS SHARE | ROW EXCLUSIVE | SHARE UPDATE EXCL. | SHARE | ACCESS EXCLUSIVE |
|---|---|---|---|---|---|
| ACCESS SHARE | | | | | X |
| ROW EXCLUSIVE | | | | X | X |
| SHARE UPDATE EXCL. | | | X | X | X |
| SHARE | | X | X | | X |
| ACCESS EXCLUSIVE | X | X | X | X | X |

Read the first row: a `SELECT` conflicts with one mode only, `ACCESS EXCLUSIVE`. Read the last row: `ACCESS EXCLUSIVE` conflicts with everything, including a plain `SELECT`. The docs say it directly: only an `ACCESS EXCLUSIVE` lock blocks a `SELECT` without `FOR UPDATE` or `FOR SHARE`.

So reads and writes do not block each other (that is MVCC, from [the heap article](/articles/where-updated-rows-go-heap-mvcc-and-dead-tuples.html)), but a schema change that needs `ACCESS EXCLUSIVE` has to wait until nobody is using the table at all.

## The queue
Now the important part. When a lock cannot be granted, the request does not fail. It waits in a queue. And a request in that queue also blocks the requests that come after it, if they conflict with it.

Here is the situation, with `accounts` as the table:
```text
session A:  BEGIN; SELECT ...            holds ACCESS SHARE (still open)
session B:  ALTER TABLE ...              wants ACCESS EXCLUSIVE, must wait for A
session C:  SELECT ...                   wants ACCESS SHARE
```
Look at C. A `SELECT` does not conflict with A's `ACCESS SHARE`, so on its own it could run right now. But it does conflict with B's pending `ACCESS EXCLUSIVE`. If PostgreSQL let C go ahead, B could wait forever, because new readers would keep arriving. This is why requests are queued in order. So C joins the queue behind B:
```text
granted:   [A: ACCESS SHARE]
waiting:   [B: ACCESS EXCLUSIVE] -> [C: ACCESS SHARE] -> [every later query]
```
B waits for A. Everyone else waits for B. A single old transaction, plus one quick `ALTER TABLE`, stops all traffic on the table. This is a well known behavior. The docs list which modes conflict, and the queueing follows from that. We will see it in `pg_locks` below. (The order is not strictly first come first served, because PostgreSQL can reorder the queue to resolve a deadlock.)

It has also caused real outages. A GoCardless engineering post, [Zero-downtime Postgres migrations - the hard parts](https://gocardless.com/blog/zero-downtime-postgres-migrations-the-hard-parts/), describes one. (The post shows no year. A related talk on the same topic was given in 2015.) During a planned migration they dropped and recreated foreign keys on empty tables. The lock that hurt was the one on the referenced table, which was busy, and the `ALTER TABLE` had to wait for it. Their post states the rule we just drew: "Any locks that conflict with the queued lock will queue up behind it." Read and write queries from their API piled up behind the `ALTER TABLE`, and clients timed out. Their post puts the unexpected downtime at about 15 seconds. The statement was fast, the waiting was not. Their advice is to set `lock_timeout` in migration scripts, which is where we end up too.

One version note. In their version, adding a foreign key took `ACCESS EXCLUSIVE` locks. In PostgreSQL 16, `ADD FOREIGN KEY` takes `SHARE ROW EXCLUSIVE` (on both tables), which blocks writes but not a plain `SELECT`. So on a current version you will not reproduce the read freeze with a foreign key. The queue works the same way for any lock mode.

## Reproducing it with three sessions
We use a throwaway container and a database called `demo`:
```bash
docker run -d --name blog-f11 -e POSTGRES_PASSWORD=x postgres:16
until docker exec blog-f11 pg_isready -U postgres; do sleep 1; done
docker exec blog-f11 psql -U postgres -c "CREATE DATABASE demo"
```
The `pg_isready` loop waits until the server accepts connections, otherwise `CREATE DATABASE` can fail on a cold container.
```text
CREATE DATABASE
```
Before each run, the script recreates a small table:
```sql
DROP TABLE IF EXISTS accounts;
CREATE TABLE accounts (id int primary key, balance int);
INSERT INTO accounts SELECT g, 100 FROM generate_series(1,3) g;
```
Then it starts three `psql` processes in the background, each one a separate session. A starts first, B one second later, C half a second after B. Here is the whole launcher, so you can reproduce it. `P` is the `psql` command, and the `sleep` lines set the spacing:
```bash
P="docker exec -i blog-f11 psql -U postgres -d demo -X -q"
$P -c "DROP TABLE IF EXISTS accounts; CREATE TABLE accounts (id int primary key, balance int); INSERT INTO accounts SELECT g, 100 FROM generate_series(1,3) g;"

# session A, at t = 0 s: a long transaction
$P > A.txt 2>&1 <<SQL &
BEGIN;
SELECT count(*) FROM accounts;
SELECT pg_sleep(8);
COMMIT;
SQL
sleep 1

# session B, at t = 1 s: the quick schema change
$P > B.txt 2>&1 <<SQL &
ALTER TABLE accounts ADD COLUMN note text;
SQL
sleep 0.5

# session C, at t = 1.5 s: a plain read, with timing on
$P > C.txt 2>&1 <<SQL &
\timing on
SELECT count(*) FROM accounts;
SQL
sleep 2

# monitor, at t = 3.5 s: who holds a lock, who waits, who blocks whom
$P > L.txt 2>&1 -c "SELECT a.pid, l.mode, l.granted, a.wait_event_type,
       pg_blocking_pids(a.pid) AS blocked_by, left(a.query,40) AS query
FROM pg_locks l JOIN pg_stat_activity a USING (pid)
WHERE l.relation = 'accounts'::regclass AND a.pid <> pg_backend_pid()
ORDER BY l.granted DESC, a.backend_start;"
wait
```
Session A stands for any transaction that stays open for a while: a slow report, a forgotten `BEGIN` in a script, a client that crashed halfway. `pg_sleep(8)` just keeps it open for eight seconds. Each `psql` takes about 0.1 s to connect, so a query really arrives a little after its start time. The monitor joins `pg_locks` with `pg_stat_activity` (`regclass` turns the table name into the id that `pg_locks` uses) and asks `pg_blocking_pids()` who blocks whom. Its output, `L.txt`:
```text
 pid |        mode         | granted | wait_event_type | blocked_by |                  query                   
-----+---------------------+---------+-----------------+------------+------------------------------------------
 117 | AccessShareLock     | t       | Timeout         | {}         | SELECT pg_sleep(8);
 124 | AccessExclusiveLock | f       | Lock            | {117}      | ALTER TABLE accounts ADD COLUMN note tex
 131 | AccessShareLock     | f       | Lock            | {124}      | SELECT count(*) FROM accounts;
(3 rows)
```
`pg_locks` writes the modes as `AccessShareLock` and `AccessExclusiveLock`, the same ones as in the tables above. `granted = f` means the request is waiting. `pg_blocking_pids` returns the process ids (pids) that stand in the way: the ones holding a conflicting lock, or waiting ahead in the queue. A pid is the server process that serves one connection, so pid 124 is session B. Three things to see:
- A (pid 117) holds `AccessShareLock`, granted. Its wait event is `Timeout` because it is inside `pg_sleep`: it is not waiting for a lock.
- B (pid 124) wants `AccessExclusiveLock`, `granted = f`, blocked by 117. So `ADD COLUMN` needs `ACCESS EXCLUSIVE`, as the docs say.
- C (pid 131) wants only `AccessShareLock`, which does not conflict with A's lock. Still `granted = f`, and `blocked_by` is 124, the `ALTER TABLE`, not 117. This is the queue.

Session C printed this when it finally ran (`C.txt`):
```text
 count 
-------
     3

Time: 6510.268 ms (00:06.510)
```
A plain `SELECT count(*)` on a three-row table took six and a half seconds. The timeline, measured from the start of session A:

| Time | Session | Event |
|---|---|---|
| 0 s | A | `BEGIN`, `SELECT` gets `AccessShareLock`, starts `pg_sleep(8)` |
| about 1.1 s | B | `ALTER TABLE` asks for `AccessExclusiveLock`, waits for A |
| about 1.6 s | C | `SELECT` asks for `AccessShareLock`, waits for B |
| 3.5 s | monitor | `pg_locks`: A granted, B not granted, C not granted (blocked by B) |
| 8.1 s | A | `COMMIT`, lock released |
| 8.1 s | B | `ALTER TABLE` gets its lock, finishes, releases it |
| 8.1 s | C | `SELECT` runs, after 6510 ms |

On a production table, C is not one query. It is every request your application sends to that table for as long as A stays open. In production this usually means connection pools fill up, and then the whole application stops answering, not only the code that uses this table. We did not measure that here.

## Fix 1: lock_timeout
`lock_timeout` aborts any statement that waits longer than a given time while trying to get a lock. The docs say the limit applies to each lock acquisition attempt, and that zero (the default) disables it. It is not the same as `statement_timeout`, which limits the total run time of a statement. `lock_timeout` only counts the time spent waiting for a lock. The docs also note that a nonzero `statement_timeout` of the same or a smaller value makes a `lock_timeout` pointless, because the statement timeout fires first. Both timeouts cancel the statement, and the connection stays open. We repeat the same run, with one change: session B sets the timeout first. In the launcher, session B becomes:
```sql
-- session B, at t = 1 s
SET lock_timeout = '1s';
ALTER TABLE accounts ADD COLUMN note text;
```
Session B output (`B.txt`):
```text
ERROR:  canceling statement due to lock timeout
```
B arrived at about 1.1 s, waited one second, and gave up at 2.1 s. Session C is still queued behind B when that happens, because it arrived at 1.6 s, before B left. Its output:
```text
 count 
-------
     3

Time: 499.248 ms
```
C waited 499 ms, which is B's remaining timeout, and then ran. So `lock_timeout` does not make the freeze disappear. It caps it at the timeout. The monitor query at 3.5 s shows only A, still holding its lock:
```text
 pid |      mode       | granted | wait_event_type | blocked_by |        query        
-----+-----------------+---------+-----------------+------------+---------------------
 152 | AccessShareLock | t       | Timeout         | {}         | SELECT pg_sleep(8);
(1 row)
```
The queue now looks like the first drawing, with B removed:
```text
granted:   [A: ACCESS SHARE]
waiting:   (empty), C runs as soon as B leaves
```
The migration failed, and that is the point. A failed migration can be retried in a minute. An application that cannot read its main table cannot.

The timeout does not remove the freeze, it limits it. Every try can still hold the whole table for up to one second, which is why the value must be a pause your app can tolerate (GoCardless says the same).

The usual pattern is to run the migration with a short `lock_timeout` (a second or two) and to retry it in a loop with a pause between tries, until it gets the lock in a quiet moment. A loop for that:
```bash
ok=0
for i in 1 2 3 4 5; do
  if PGOPTIONS='-c lock_timeout=1s' psql -U postgres -d demo -v ON_ERROR_STOP=1 \
       -c "ALTER TABLE accounts ADD COLUMN note text"; then ok=1; break; fi
  sleep 5
done
[ "$ok" = 1 ] || { echo "migration gave up"; exit 1; }
```
`PGOPTIONS` sets the timeout for that connection only. After five failures the script exits with an error, so a migration that never ran does not look like a success. We ran it inside the container while a session held `ACCESS SHARE` on `accounts` for four seconds. The first try waited one second and was canceled, the script slept five seconds, and the second try went through:
```text
ERROR:  canceling statement due to lock timeout
ALTER TABLE
```
One caveat: this loop retries on any error, including a typo or a missing table (we saw this by accident, a retry of an already applied migration failed five times with `column "note" of relation "accounts" already exists`). A real script should retry only on a lock timeout, which is SQLSTATE `55P03`, and stop on anything else.

The docs advise against setting `lock_timeout` in `postgresql.conf`, because it would affect all sessions. Set it in the migration session only, as we did.

## Fix 2: keep transactions short
The queue only forms because session A was open for a long time. So the other half of the fix is on the application side:
- Do not hold a transaction open while waiting for something slow: an HTTP call, a user, a sleep.
- Commit or roll back in `finally` blocks, so a crash in the application code does not leave a `BEGIN` hanging.
- Set `idle_in_transaction_session_timeout`. It terminates any session that sits idle inside an open transaction for longer than the limit. The docs say it can be used to make sure idle sessions do not hold locks for an unreasonable time. Zero (the default) disables it. It also helps `VACUUM`, because an old open transaction keeps dead rows alive (see [the heap and MVCC article](/articles/where-updated-rows-go-heap-mvcc-and-dead-tuples.html) in this series).

In our demo, A was busy in `pg_sleep`, so this timeout would not have fired. A forgotten transaction is different: its session is idle, and this setting is the one that closes it. Unlike the other timeouts, it terminates the whole session, so the application sees a closed connection.

## Fix 3: pick migrations that need little locking
Some changes cannot avoid `ACCESS EXCLUSIVE`, but the lock can be held for a very short time:
- **Add a column with a default**: since PostgreSQL 11, a constant default is stored in the catalog and the table is not rewritten. The lock is still `ACCESS EXCLUSIVE`, but only for a moment. Before that version, the same statement rewrote every row while holding the lock. (This is from the PostgreSQL 11 release notes.) A volatile default such as `random()` or `clock_timestamp()` still rewrites the table.
- **Create an index**: use `CREATE INDEX CONCURRENTLY`. It takes `SHARE UPDATE EXCLUSIVE` instead of `SHARE`, so reads and writes keep working while the index builds. It is slower, and it cannot run inside a transaction block. It also waits for older open transactions to finish, so session A would stall it too (it just does not block anyone else while it waits). And if it fails, it leaves an `INVALID` index behind that you have to drop.
- **Everything else**: combine the rules. Short `lock_timeout`, retries, and no long transactions around the migration.

## What to do before running a migration
1. Look for long open transactions: `SELECT pid, state, xact_start, now() - xact_start AS age FROM pg_stat_activity WHERE xact_start IS NOT NULL ORDER BY xact_start;` A `state` of `idle in transaction` is a forgotten one. Also check `pg_prepared_xacts`, another place where forgotten locks hide.
2. Set `lock_timeout` in the migration session.
3. Know which lock your statement takes. The docs list it for every `ALTER TABLE` form.
4. Retry on failure instead of removing the timeout.

## Summary
- Table locks have modes. A `SELECT` takes `ACCESS SHARE`, most `ALTER TABLE` forms take `ACCESS EXCLUSIVE`, and `ACCESS EXCLUSIVE` conflicts with every mode.
- Lock requests wait in a queue. A waiting `ACCESS EXCLUSIVE` request blocks all later requests, even plain reads that do not conflict with the current holder.
- In our test, one open transaction plus one quick `ALTER TABLE` stopped a read for 6510 ms. With `lock_timeout = '1s'` the `ALTER TABLE` failed after a second, and a read that was already queued waited 499 ms.
- `lock_timeout` caps the freeze, it does not remove it. Use it with retries, keep transactions short, set `idle_in_transaction_session_timeout`, and prefer migrations like `CREATE INDEX CONCURRENTLY`.

We cleaned up with `docker rm -f blog-f11`.
