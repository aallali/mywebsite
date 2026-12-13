---
title: "What Happens When You Run a SQL Query"
date: 2025-02-13 19:36:24
type: articles
tags: [db, internals, postgres, sql, query-planner]
description: "Learn what a database does between receiving a SQL query and returning rows by reading real PostgreSQL parser errors, query plans and cost estimates."
keywords: ["SQL query execution", "PostgreSQL query planner", "query plan", "EXPLAIN", "cost estimation", "SQL parser", "database internals"]
active: true
---

## Context
A SQL query says what we want, not how to get it. Between the text we type and the rows we get back, the database has to parse the text, check the names, choose a way to run it and then run it. This article walks through those steps with PostgreSQL, and we look at each one on a real query. The payoff is that we can read an `EXPLAIN` plan and see why a query is slow, and why bad statistics make the planner choose a bad plan.

## The pipeline
A query goes through these stages, one after the other. The last one, storage, is where the data lives.
```c
"SELECT ... FROM orders JOIN customers ..."      (text)
        |
        v
+------------------+
| parser           |  checks the syntax, builds a raw parse tree
+------------------+
        |
        v
+------------------+
| analyzer, then   |  analyzer resolves names (query tree),
| rewriter         |  rewriter expands views with rules
+------------------+
        |
        v
+------------------+
| planner /        |  considers many plans (not all), estimates cost,
| optimizer        |  keeps the cheapest
+------------------+
        |
        v
+------------------+
| executor         |  runs the plan, node by node
+------------------+
        |
        v
+------------------+
| storage          |  reads pages from disk or from memory
+------------------+
        |
        v
      rows
```

## Parser
The parser only looks at the text. It checks that the words follow the SQL grammar and turns the query into a tree. It does not know yet whether a table exists. A typo in a keyword stops here.

## Analyzer and rewriter
The analyzer takes the raw parse tree and looks up every name in the catalog, which is the set of internal tables where the database stores its own metadata (tables, columns, types). A table or column that does not exist is an error at this stage. The analyzer outputs a query tree. The rewriter then applies rules to it, mainly view expansion: a view is replaced by the query it was defined with, so the next stages only see real tables.

## Planner
This is the part that decides how the query runs. For one query there are many possible plans, and the planner considers many of them (not all, it prunes the search): which table to read first, whether to use an index, which join algorithm to use. They all return the same rows but they do not cost the same.

The planner gives each plan a cost, a number in arbitrary units. The cost is computed from the statistics the database keeps about the data: number of rows, number of pages, and for each column the most common values and how often they appear. Then it keeps the cheapest plan. The costs are estimates, so a plan can be chosen wrongly when the statistics are wrong.

## Plan tree
A plan is a tree. Each node does one small job, such as reading a table, filtering, or joining two inputs.
```c
            +-------------+
            |  Hash Join  |        <- root: sends rows to the client
            +------+------+
                   |
        +----------+----------+
        |                     |
+-------+-------+        +----+----+
| Seq Scan      |        |  Hash   |
| orders        |        +----+----+
+---------------+             |
                         +----+--------+
                         | Seq Scan    |
                         | customers   |
                         +-------------+
```
To understand a plan we read it leaves first, because the leaves are the nodes that touch the tables. The executor works the other way, as we see next.

## Executor
The executor pulls rows from the root. This is called the iterator (or Volcano) model. The root asks its children for a row, the children ask their own children, and so on down to the leaves. Each node returns one row at a time to its parent. Some nodes have to wait for all of their input before they can answer. A hash join, for example, first reads one whole side to build a hash table (the build side), then streams the other side (the probe side) and looks each row up in that table.

## Storage
The leaves of the tree read the table pages. This is the layout we decoded in [How a Database Stores a Table on Disk](/articles/how-a-database-stores-a-table-on-disk.html). The leaves can read every page of the table (a sequential scan) or use an index to read only some of them, which is the subject of [Why Indexes Make Queries Fast](/articles/why-indexes-make-queries-fast.html).


## Creating the data
We use PostgreSQL 16. We create two tables: 10,000 customers spread over 50 cities, and 200,000 orders.
```sql
CREATE TABLE customers (id int PRIMARY KEY, name text, city text);
CREATE TABLE orders (id int PRIMARY KEY, customer_id int, amount numeric(10,2), status text);

INSERT INTO customers
SELECT i, 'customer'||i, 'city'||(i%50) FROM generate_series(1,10000) i;

INSERT INTO orders
SELECT i, 1+(i*7919)%10000, (i%500)+0.99,
       CASE WHEN i%10=0 THEN 'cancelled' ELSE 'paid' END
FROM generate_series(1,200000) i;

ANALYZE;
```
`ANALYZE` reads a sample of the tables and stores statistics about them. The planner uses these numbers later. Do not mix it up with the analyzer stage above, or with `EXPLAIN ANALYZE` below: they are three unrelated things. For example, here is what it knows about the size of each table:
```sql
SELECT relname, relpages, reltuples FROM pg_class
WHERE relname IN ('customers','orders');
```
```bash
  relname  | relpages | reltuples
-----------+----------+-----------
 customers |       64 |     10000
 orders    |     1299 |    200000
```
`relpages` is the number of 8 KB pages: 64 for customers and 1299 for orders.

## A syntax error: the parser
First we break the keyword `SELECT`:
```sql
SELEC * FROM orders;
```
```bash
ERROR:  syntax error at or near "SELEC"
LINE 1: SELEC * FROM orders;
        ^
```
The parser does not know what `SELEC` is, so it stops at the first word. It never looked at the table `orders`.

## A wrong column name: the analyzer
Now the syntax is correct, but the column does not exist:
```sql
SELECT o.amount, c.nam
FROM orders o JOIN customers c ON c.id = o.customer_id;
```
```bash
ERROR:  column c.nam does not exist
LINE 1: SELECT o.amount, c.nam FROM orders o JOIN customers c ON c.i...
                         ^
HINT:  Perhaps you meant to reference the column "c.name".
```
This query passed the parser, because the grammar is right. It failed when the analyzer looked for `nam` in the catalog. It even suggests the closest real column.

## The query we study
From now on we use this query: the amounts above 400 for the customers of one city.
```sql
SELECT c.name, o.amount
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE c.city = 'city7' AND o.amount > 400;
```

## EXPLAIN: the plan and its estimates
`EXPLAIN` shows the plan without running the query.
```sql
EXPLAIN SELECT c.name, o.amount ... ;
```
```bash
 Hash Join  (cost=191.50..4094.66 rows=789 width=18)
   Hash Cond: (o.customer_id = c.id)
   ->  Seq Scan on orders o  (cost=0.00..3799.00 rows=39663 width=10)
         Filter: (amount > '400'::numeric)
   ->  Hash  (cost=189.00..189.00 rows=200 width=16)
         ->  Seq Scan on customers c  (cost=0.00..189.00 rows=200 width=16)
               Filter: (city = 'city7'::text)
```
Each node has four numbers: `cost=a..b` where `a` is the cost before the first row can be returned and `b` the total cost, then `rows` (estimated number of rows returned) and `width` (estimated bytes per row).

We read it from the bottom:

- `Seq Scan on customers`: read all the pages of the table and keep the rows where `city = 'city7'`. Estimated cost 189.00, estimated 200 rows.
- `Hash`: put those 200 rows in a hash table, keyed on `c.id`. The start cost 189.00 equals the total of its child, because the table must be complete before anything is returned. This is the build side of the join (the inner one). The `Seq Scan on orders` is the probe side (the outer one): its rows are streamed and looked up in the table. In the plan, the first child is the one that is probed and the second is the one that is hashed.
- `Seq Scan on orders`: read all the pages of the table and keep the rows where `amount > 400`. Estimated 39663 rows.
- `Hash Join`: for each order coming from the scan, look up its `customer_id` in the hash table. Estimated 789 rows in the end.

The root cost 4094.66 is the number the planner compares with other plans.

## Where the cost comes from
By default a sequential page read costs 1 (`seq_page_cost`), a row processed costs 0.01 (`cpu_tuple_cost`) and a filter test on one row costs 0.0025 (`cpu_operator_cost`). A random page read, as used by an index lookup, costs 4 (`random_page_cost`). We need that one later. For `customers` we have 64 pages and 10,000 rows:
```c
64 pages  * 1      =  64
10000 rows * 0.01  = 100
10000 rows * 0.0025 = 25      (the filter city = 'city7')
                     ----
                      189     matches cost=0.00..189.00
```
For `orders` we have 1299 pages and 200,000 rows, so `1299 + 2000 + 500 = 3799`, which is the cost shown above. We only derived the scan costs. The join totals (191.50 start and 4094.66 total for the hash join) add more terms that we do not compute here, for example about 2.5 for building the hash table.

## Where the row estimate comes from
The planner says `rows=200` for the customers of `city7` before reading any row. It reads this from the statistics collected by `ANALYZE`:
```sql
SELECT n_distinct,
       array_length(most_common_vals::text::text[], 1) AS n_vals,
       (most_common_vals::text::text[])[array_position(most_common_vals::text::text[], 'city7')] AS val,
       most_common_freqs[array_position(most_common_vals::text::text[], 'city7')] AS freq
FROM pg_stats WHERE tablename='customers' AND attname='city';
```
```bash
 n_distinct | n_vals |  val  | freq
------------+--------+-------+------
         50 |     50 | city7 | 0.02
```
The most common values list holds all 50 cities, `city7` among them, and the frequency stored for `city7` is 0.02 (which is 1/50, because the cities are evenly spread). So the estimate is `10000 * 0.02 = 200`. For `amount > 400` the planner uses a histogram of the column. `pg_stats` stores 101 bounds for `amount`, which cut the sampled values into 100 buckets of equal size. From these buckets the planner estimates that about 20% of the rows are above 400, which gives 39663 rows. The real count is 40000: a histogram is an approximation built from a sample, so a small gap is normal. Costs, parallel choices and timings in this article depend on the version, the settings and the `ANALYZE` sample, so a rerun can differ a little.

## EXPLAIN ANALYZE: estimates against reality
`EXPLAIN ANALYZE` runs the query and adds what really happened next to the estimates. Because it really executes the query, we must be careful with `INSERT`, `UPDATE` and `DELETE`: they would change the data.
```sql
EXPLAIN ANALYZE SELECT c.name, o.amount ... ;
```
```bash
 Hash Join  (cost=191.50..4094.66 rows=789 width=18) (actual time=0.789..22.251 rows=800 loops=1)
   Hash Cond: (o.customer_id = c.id)
   ->  Seq Scan on orders o  (cost=0.00..3799.00 rows=39663 width=10) (actual time=0.050..19.427 rows=40000 loops=1)
         Filter: (amount > '400'::numeric)
         Rows Removed by Filter: 160000
   ->  Hash  (cost=189.00..189.00 rows=200 width=16) (actual time=0.719..0.719 rows=200 loops=1)
         Buckets: 1024  Batches: 1  Memory Usage: 19kB
         ->  Seq Scan on customers c  (cost=0.00..189.00 rows=200 width=16) (actual time=0.006..0.688 rows=200 loops=1)
               Filter: (city = 'city7'::text)
               Rows Removed by Filter: 9800
```
| node | estimated rows | actual rows |
|---|---|---|
| Seq Scan on customers | 200 | 200 |
| Seq Scan on orders | 39663 | 40000 |
| Hash Join | 789 | 800 |

The estimates are close to the real numbers, so the costs can be trusted here. (Close row counts are necessary for a good plan, not sufficient, and this is one data point.) The scan on `orders` read 200,000 rows and threw away 160,000 of them, and it is where most of the time goes. The time values are in milliseconds and change from one run to another. The row counts do not.

## Why a hash join
The planner chose a hash join because one side is small. The 200 customers fit easily in a hash table (19 kB), and then each of the 40,000 orders costs one lookup. Each table is read once.

We can ask the planner what it would do without this option, and compare. `SET enable_hashjoin = off` strongly discourages hash joins for the current session (they are avoided, but still used if nothing else exists):
```sql
SET enable_hashjoin = off;
EXPLAIN SELECT c.name, o.amount ... ;
```
```bash
 Gather  (cost=5658.90..5860.08 rows=789 width=18)
   Workers Planned: 1
   ->  Merge Join  (cost=4658.90..4781.18 rows=464 width=18)
         Merge Cond: (o.customer_id = c.id)
         ->  Sort  (cost=4462.25..4520.58 rows=23331 width=10)
               Sort Key: o.customer_id
               ->  Parallel Seq Scan on orders o  (cost=0.00..2769.59 rows=23331 width=10)
                     Filter: (amount > '400'::numeric)
         ->  Sort  (cost=196.64..197.14 rows=200 width=16)
               Sort Key: c.id
               ->  Seq Scan on customers c  (cost=0.00..189.00 rows=200 width=16)
                     Filter: (city = 'city7'::text)
```
The planner now uses a merge join: it sorts both inputs on the join key, then walks the two sorted lists side by side and pairs the equal keys. That is why two `Sort` nodes appear.

This plan is also parallel, which we did not see before. `Gather` collects the rows produced by worker processes. Here one worker is planned, and with the main process (the leader) that makes 1.7 processes in the cost model. Each process scans a part of `orders`, so `rows=23331` is a per-process estimate: `39663 / 1.7 = 23331`. Starting workers has a fixed cost, `parallel_setup_cost = 1000`. We see it in the startup costs: Gather starts at 5658.90 and the Merge Join below at 4658.90, exactly 1000 apart.

The total is 5860.08 against 4094.66 for the hash join, a gap of about 1765. About 1000 of it is the parallel setup and the rest is mostly the sort of the orders, which the hash join does not need. The two plans differ in parallelism, so to compare like for like we turn parallelism off:
```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN SELECT c.name, o.amount ... ;
```
```bash
 Merge Join  (cost=7025.03..7232.19 rows=789 width=18)
   Merge Cond: (o.customer_id = c.id)
   ->  Sort  (cost=6828.36..6927.52 rows=39663 width=10)
         Sort Key: o.customer_id
         ->  Seq Scan on orders o  (cost=0.00..3799.00 rows=39663 width=10)
               Filter: (amount > '400'::numeric)
   ->  Sort  (cost=196.64..197.14 rows=200 width=16)
         Sort Key: c.id
         ->  Seq Scan on customers c  (cost=0.00..189.00 rows=200 width=16)
               Filter: (city = 'city7'::text)
```
Without workers the merge join costs 7232.19. Sorting the 39,663 orders adds about 3030 on top of the scan (3799.00 to 6828.36), and that is what makes this plan expensive.

We turn parallelism back on, and also discourage merge joins to see what is left (`enable_hashjoin` is still off):
```sql
RESET max_parallel_workers_per_gather;
SET enable_mergejoin = off;
EXPLAIN SELECT c.name, o.amount ... ;
```
```bash
 Gather  (cost=1000.29..7556.56 rows=789 width=18)
   Workers Planned: 1
   ->  Nested Loop  (cost=0.30..6477.66 rows=464 width=18)
         ->  Parallel Seq Scan on orders o  (cost=0.00..2769.59 rows=23331 width=10)
               Filter: (amount > '400'::numeric)
         ->  Memoize  (cost=0.30..0.32 rows=1 width=16)
               Cache Key: o.customer_id
               Cache Mode: logical
               ->  Index Scan using customers_pkey on customers c  (cost=0.29..0.31 rows=1 width=16)
                     Index Cond: (id = o.customer_id)
                     Filter: (city = 'city7'::text)
```
A nested loop takes each row of the outer input (here the orders) and looks up the matching rows of the inner input (here `customers`) through its primary key index. `Memoize` remembers the answers by `customer_id`, so a customer seen again is not looked up again. The scan returns about 40,000 orders, but there are only about 10,000 distinct customers, so Memoize saves most of the lookups. This plan still costs more, 7556.56. Each lookup that is not cached is a random index access, and `random_page_cost` is 4, four times a sequential page read. That is why this plan loses here.

| plan | join | total cost |
|---|---|---|
| default | Hash Join | 4094.66 |
| `enable_hashjoin = off` | Merge Join (parallel) | 5860.08 |
| same, no parallelism | Merge Join | 7232.19 |
| hash and merge off | Nested Loop (parallel) | 7556.56 |

All three plans return the same rows. The planner picked the first one because it has the lowest estimated cost. These `enable_*` settings are not for production. They are a way to look at the plans the planner considered and rejected. We put the settings back with:
```sql
RESET enable_hashjoin;
RESET enable_mergejoin;
```

## Summary
- A query goes through the parser (syntax), the analyzer (names), the rewriter (views), the planner (choice of plan) and the executor (running it).
- The planner picks the plan with the lowest estimated cost, and the estimates come from statistics. Bad statistics can mean a bad plan.
- `EXPLAIN` shows the plan and `EXPLAIN ANALYZE` adds the real rows, so we can check the estimates.
