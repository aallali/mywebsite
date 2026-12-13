---
title: "Transactions and ACID, With Real Failures"
date: 2025-03-08 15:52:41
type: articles
tags: [db, transactions, acid, concurrency, postgres]
description: "Learn what a transaction and the four ACID properties really guarantee by breaking atomicity, consistency and isolation on purpose in PostgreSQL and reading the real errors."
keywords: ["database transactions", "ACID", "atomicity consistency isolation durability", "PostgreSQL isolation levels", "lost update", "concurrency"]
active: true
---

## Context
Most explanations of ACID stay abstract: four letters and a definition each. Here we do the opposite. For atomicity, consistency and isolation we first see what goes wrong without the guarantee, then we reproduce the failure on a real PostgreSQL 16 database, and then we see how the guarantee fixes it. Durability is only explained here, and we break it for real in the next article. The previous article, [How a Database Stores a Table on Disk](/articles/how-a-database-stores-a-table-on-disk.html), showed where rows live. This one is about how they change safely.

## What is a transaction
A transaction is a group of statements that succeed or fail together. We open it with `BEGIN`, and we end it with `COMMIT` (keep everything) or `ROLLBACK` (throw everything away). From the outside, the group looks like one single step.
```c
BEGIN;
  UPDATE ...;     -- step 1
  UPDATE ...;     -- step 2
COMMIT;           -- both are kept, or none of them
```
Without `BEGIN`, every statement is its own tiny transaction, committed right away (this is called autocommit).

The second idea is that a database has many clients at the same time. Each client has its own session, and sessions run in parallel:
```c
time ->
session A:  BEGIN ---- read ---- write ---- COMMIT
session B:        BEGIN ---- read ---- write ---- COMMIT
                  |<------ they overlap ------>|
```
Most bugs we see below come from this overlap.

## The four letters
- **A**tomicity: all the statements of a transaction happen, or none of them.
- **C**onsistency: a transaction moves the database from one valid state to another valid state. "Valid" is defined by the application, for example "the total money is always 100". The database cannot know these rules by itself: it helps us enforce them with constraints (for the rules we can declare) and with transactions (for the rest).
- **I**solation: concurrent transactions do not see each other's half finished work.
- **D**urability: once `COMMIT` returns, the data survives a crash.

We use one small database for all the demos. We run everything with `psql` inside a PostgreSQL container, on a database called `acid_demo`.

## Atomicity: a transfer that fails in the middle
A bank transfer is two writes: take money from alice, give it to bob. If the program stops between the two writes, money is lost or created. Atomicity says that the pair is one unit.
```c
without atomicity:                  with atomicity:

alice -60   ok                      BEGIN
  (error here)                      alice -60   ok
bob   +60   never happens           bob   +60   error
                                    ROLLBACK -> alice is back to 100
alice 40, bob 0: 60 are gone
```
Let's try it. The table has a `CHECK` so a balance can never be negative:
```sql
CREATE TABLE accounts (name text PRIMARY KEY, balance int NOT NULL CHECK (balance >= 0));
INSERT INTO accounts VALUES ('alice',100),('bob',0);
```
We move 60 from alice to bob, but we make the second statement fail on purpose with a division by zero:
```sql
BEGIN;
UPDATE accounts SET balance = balance - 60 WHERE name = 'alice';
SELECT * FROM accounts ORDER BY name;
UPDATE accounts SET balance = balance / 0 WHERE name = 'bob';
COMMIT;
SELECT * FROM accounts ORDER BY name;
```
```bash
BEGIN
UPDATE 1
 name  | balance 
-------+---------
 alice |      40
 bob   |       0
(2 rows)

ERROR:  division by zero
ROLLBACK
 name  | balance 
-------+---------
 alice |     100
 bob   |       0
(2 rows)
```
Inside the transaction, alice really was at 40. After the error, the transaction is aborted, and even our `COMMIT` is answered with `ROLLBACK`. The first update is gone and alice is back to 100.

Now the same two statements in autocommit, without `BEGIN`:
```sql
UPDATE accounts SET balance = balance - 60 WHERE name = 'alice';
UPDATE accounts SET balance = balance / 0 WHERE name = 'bob';
SELECT sum(balance) FROM accounts;
```
```bash
UPDATE 1
ERROR:  division by zero
 sum 
-----
  40
(1 row)
```
The first statement was already committed when the second one failed. The total was 100 and it is now 40: 60 disappeared. This is exactly what the transaction prevented.

## Consistency: the database refuses a bad state
Consistency is the application's promise that the data always follows its rules. The part of the rules we can declare, the database enforces with constraints, so a bug in the application cannot store an invalid row. The rule "the total stays 100" has no constraint, and autocommit broke it above: it is protected by atomicity, not by a constraint. We add three more tables:
```sql
CREATE TABLE customers (id int PRIMARY KEY, email text UNIQUE NOT NULL);
CREATE TABLE orders (id int PRIMARY KEY,
                     customer_id int NOT NULL REFERENCES customers(id),
                     qty int CHECK (qty > 0));
```
Now we break each rule once:
```bash
INSERT INTO customers VALUES (1,'a@x.com');
INSERT 0 1

INSERT INTO customers VALUES (2,'a@x.com');
ERROR:  duplicate key value violates unique constraint "customers_email_key"
DETAIL:  Key (email)=(a@x.com) already exists.

INSERT INTO orders VALUES (1, 99, 1);
ERROR:  insert or update on table "orders" violates foreign key constraint "orders_customer_id_fkey"
DETAIL:  Key (customer_id)=(99) is not present in table "customers".

INSERT INTO orders VALUES (2, 1, 0);
ERROR:  new row for relation "orders" violates check constraint "orders_qty_check"
DETAIL:  Failing row contains (2, 1, 0).
```
A valid order is accepted, and then we try to delete the customer it points to, and to give bob a negative balance:
```bash
INSERT INTO orders VALUES (3, 1, 2);
INSERT 0 1

DELETE FROM customers WHERE id = 1;
ERROR:  update or delete on table "customers" violates foreign key constraint "orders_customer_id_fkey" on table "orders"
DETAIL:  Key (id)=(1) is still referenced from table "orders".

UPDATE accounts SET balance = -5 WHERE name='bob';
ERROR:  new row for relation "accounts" violates check constraint "accounts_balance_check"
DETAIL:  Failing row contains (bob, -5).
```
Every bad statement was rejected. In PostgreSQL, a rejection inside a transaction aborts the whole transaction, as we saw in the atomicity demo (other databases differ, and savepoints can recover part of it). Note that consistency only covers the rules we wrote down. The database cannot know that "alice should not give more than she owns" unless we express it, here as `balance >= 0`.

## Isolation: two sessions at the same time
This is where most real bugs live. Take the common pattern read, compute, write: read the balance in the application, add 10, write the result back.
```c
alice has 100. Two sessions each want to add 10. Expected: 120.

session A: read 100 ------------------- write 110 -- COMMIT
session B:        read 100 ------------------------------- write 110 -- COMMIT
                  |                                        |
                  B read the old value, so it                 final value: 110
                  overwrites A's work                         (A's +10 is lost)
```
This is called a lost update. First we reset alice to 100 (the autocommit demo left her at 40) and create the table for later:
```sql
UPDATE accounts SET balance = 100 WHERE name = 'alice';
CREATE TABLE seats (id int PRIMARY KEY, booked_by text);
INSERT INTO seats VALUES (12, NULL);
```
Two words first. A snapshot is the version of the data a transaction sees. A lock is a flag on a row that makes other writers wait. To reproduce the bug we run two `psql` sessions in the background from a bash script. Session A starts first, session B starts 1 second later, and each one sleeps 2 seconds between its read and its write, so they overlap:
```bash
session() { psql -X -q -d acid_demo -v label=$1 -f session.sql 2>&1 | sed "s/^/$1| /"; }
session A & sleep 1; session B & wait
```
The `sed` adds the `A|` / `B|` prefix. `session.sql` is below: `\gset` stores the value read in a psql variable, and `pg_sleep(2)` pauses for 2 seconds.
```sql
BEGIN;
SELECT balance AS bal FROM accounts WHERE name='alice' \gset
\echo :label read :bal
SELECT pg_sleep(2);
UPDATE accounts SET balance = :bal + 10 WHERE name='alice';
\echo :label wrote
COMMIT;
\echo :label committed
```
Both sessions run in the default isolation level, READ COMMITTED. The output of each, with the `pg_sleep` table trimmed:
```bash
A| A read 100                 B| B read 100
A| A wrote                    B| B wrote
A| A committed                B| B committed

SELECT balance FROM accounts WHERE name='alice';
 balance 
---------
     110
(1 row)
```
Both sessions read 100, both wrote 110, and both got `COMMIT` without any error. The final value is 110 and not 120. Each transaction was fine alone, and the database did what we asked, but the result is wrong. As a timeline:

| step | session A | session B |
|---|---|---|
| 1 | `BEGIN`, reads 100 | |
| 2 | sleeps | `BEGIN`, reads 100 |
| 3 | writes 110, `COMMIT` | sleeps |
| 4 | | writes 110 (based on the old 100), `COMMIT` |

The SQL standard defines three useful isolation levels. They decide how much of the other sessions' work a transaction can see:
- READ COMMITTED (the PostgreSQL default): each statement sees what was committed before it started. Dirty reads are prevented, but a later statement can see new data.
- REPEATABLE READ: the whole transaction sees one snapshot. In PostgreSQL this is snapshot isolation.
- SERIALIZABLE: the result is the same as if transactions ran one after the other.

The standard also lists READ UNCOMMITTED, which PostgreSQL treats as READ COMMITTED. We try three ways to fix the lost update.

### Fix 1: REPEATABLE READ
In this level a transaction works on a snapshot taken at its first query. If a row it wants to change was changed and committed by someone else since, the database refuses. We only change the first line to `BEGIN ISOLATION LEVEL REPEATABLE READ;`. The result:
```bash
A| A read 100                 B| B read 100
A| A wrote                    B| ERROR:  could not serialize access due to concurrent update
A| A committed                B| B wrote
                              B| B committed

 balance 
---------
     110
(1 row)
```
Session B got a real error instead of a silent wrong result. The database applies a first-updater-wins rule: A updated the row first, so B's later update is refused. The `B wrote` and `B committed` lines are just our `\echo` lines, which print anyway: the `COMMIT` of an aborted transaction is a `ROLLBACK`. The value is 110 because only A's +10 was applied. The application must catch this error and retry the whole transaction, and then it reads 110 and writes 120.

This fixes this bug, but REPEATABLE READ is not full protection. Because it is snapshot isolation, a different anomaly called write skew still gets through: two transactions read overlapping rows, each writes a different row, and no write conflicts. Only SERIALIZABLE prevents it, and it also asks the application to retry on errors.

### Fix 2: lock the row with SELECT ... FOR UPDATE
We stay in READ COMMITTED, but the read takes a lock on the row: `SELECT balance AS bal FROM accounts WHERE name='alice' FOR UPDATE \gset`. Session B has to wait for A to commit before it can even read:
```bash
A| A read 100                 B| B read 110
A| A wrote                    B| B wrote
A| A committed                B| B committed

 balance 
---------
     120
(1 row)
```
B read 110, the value A committed, because B's read waited for A's lock. The final value is 120. The cost is that B is blocked during A's whole transaction.

### Fix 3: do the math in one statement
The best fix is often to not read at all. We let the database compute the new value in a single atomic statement:
```sql
UPDATE accounts SET balance = balance + 10 WHERE name='alice';
```
```bash
A| A read 100                 B| B read 100
A| A wrote                    B| B wrote
A| A committed                B| B committed

 balance 
---------
     120
(1 row)
```
The "read 100" lines are still printed (our script still reads), but the write no longer uses that value. In this run A committed (at about 2 seconds) before B's `UPDATE` ran (at about 3 seconds), so there was no lock wait: under READ COMMITTED, the `UPDATE` works on the latest committed version of the row, which is 110, and adds 10. If A were still open, B's `UPDATE` would wait for A's lock, then re-read the committed 110 the same way. Both cases give 120, and no application retry is needed.

### Seat booking: the same bug with a check
The lost update has a cousin: check, then act. Two people book seat 12. Each session checks that the seat is free, waits, then books it. The wait stands for the user typing a card number; holding a transaction open that long is itself a bad idea, and we use it here only to force the overlap:
```sql
BEGIN;
SELECT count(*) AS free FROM seats WHERE id=12 AND booked_by IS NULL \gset
\echo free seats seen: :free
SELECT pg_sleep(2);
UPDATE seats SET booked_by='alice' WHERE id=12;   -- 'bob' in session B
COMMIT;
```
```bash
A| A free seats seen: 1
A| A booked
B| B free seats seen: 1
B| B booked

SELECT * FROM seats;
12|bob
```
Both saw one free seat, both booked it, and bob silently took alice's seat. The fix is to put the check inside the write, so the test and the change are one atomic step:
```bash
UPDATE seats SET booked_by='alice' WHERE id=12 AND booked_by IS NULL;
UPDATE 1
UPDATE seats SET booked_by='bob' WHERE id=12 AND booked_by IS NULL;
UPDATE 0

 id | booked_by 
----+-----------
 12 | alice
(1 row)
```
This output is sequential, so on its own it does not prove the overlap case. Under READ COMMITTED, a concurrent B would wait for A's lock on the row, then re-check `booked_by IS NULL` on the committed row, find it false, and also get 0 rows. The second `UPDATE` matches 0 rows, so the application knows the seat is taken and can tell bob. The same guarantee can come from a `UNIQUE` constraint on a bookings table, or from `SELECT ... FOR UPDATE`.

## Durability: COMMIT means it is on disk
Durability is the promise that once `COMMIT` returns, a power cut or a crash does not erase the data. Writing every change straight into the table pages would be slow, because pages are scattered on disk. So PostgreSQL first appends a short description of the change to a sequential log, the WAL (write-ahead log), and only then answers `COMMIT`. The table pages can be written later. After a crash, the database replays the log to rebuild what was committed.
```c
COMMIT
  |
  v
1. append the change to the WAL        (sequential write)
2. flush the WAL to disk (fsync)
3. answer "COMMIT" to the client       <- the promise starts here
   ...
later: write the dirty table pages in the background
```
The setting that controls step 2 is:
```bash
SHOW synchronous_commit;
 synchronous_commit 
--------------------
 on
(1 row)
```
With `on`, `COMMIT` waits for the WAL flush (and for synchronous standbys, if any are configured). This relies on `fsync = on`, on the `wal_sync_method` (`fdatasync` by default on Linux), and on a disk that really honors flush requests. Setting `synchronous_commit` to `off` makes commits faster, but a crash can lose the last commits, up to about 3 times `wal_writer_delay` (default 200 ms, so roughly 600 ms), even though they were reported as committed. It does not corrupt the data: the database comes back consistent, just without those last transactions. We do not crash the server here. The next article does it for real and watches the recovery: [How Databases Survive a Crash](/articles/how-databases-survive-a-crash.html).

## Summary
- Autocommit commits each statement alone, so a failure between two writes loses money (100 became 40). A transaction makes them one unit. Consistency is the application's rule; constraints and transactions help enforce it.
- Under READ COMMITTED, read then write loses updates (110 instead of 120). One atomic statement (`balance = balance + 10`) or `SELECT ... FOR UPDATE` fixes it, and `REPEATABLE READ` plus a retry fixes this bug but still allows write skew; only `SERIALIZABLE` prevents that.
- Durability depends on the WAL flush at `COMMIT`, which is what `synchronous_commit = on` waits for.
