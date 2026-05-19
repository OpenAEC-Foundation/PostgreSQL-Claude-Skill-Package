# Vooronderzoek : PostgreSQL Skill Package

> Last Verified : 2026-05-19
> Versions : 15 (LTS), 16, 17 (current)
> Author : Phase 2 research-agent
> Sources : `SOURCES.md`
> Scope target : 35 skills across 5 categories (core, syntax, impl, errors, agents)

## Executive Summary

PostgreSQL is a mature, ACID-compliant, open-source object-relational database management system whose surface area dwarfs almost every other single technology a Claude skill package can target. The combined SQL surface, type system, extension ecosystem (PostGIS, pgvector, pg_cron, pg_partman, postgres_fdw, pg_stat_statements), declarative partitioning, MVCC concurrency, replication stack (streaming + logical), and rich security model (roles, GRANT matrix, Row-Level Security) make it the foundation technology for many downstream packages. The PostgreSQL Claude Skill Package targets the three currently-supported major versions (15 LTS, 16, and 17 which dropped on 2024-09-26) and consciously stays out of plug-in DBs like TimescaleDB, Citus, and pgRouting in v1.0.0.

This research document is the bridge between the raw Phase 1 masterplan (35 estimated skills) and the Phase 3 refinement decisions. It systematically covers every required topic against the official documentation at `postgresql.org/docs/17` (cross-checked against 15 and 16 where behavior diverges), the PostGIS 3.4 manual, the pgvector GitHub README, and the Supabase RLS guide. Every operator, parameter, version annotation, and anti-pattern in this document has been verified via WebFetch in this session.

The skill package will cover five categories: `core` (architecture, governance, security model, version matrix), `syntax` (SQL surface : DDL, DML, JSONB, window functions, CTEs, LATERAL, arrays, ranges, UPSERT/MERGE), `impl` (operational workflows : indexing strategy, partitioning, replication, vacuum/bloat, EXPLAIN, query forensics, bulk loading, zero-downtime migrations, backup/restore, PostGIS, pgvector, schema archaeology), `errors` (deadlocks, serialization failures, constraint violations, connection/auth, replication lag), and `agents` (query reviewer, migration reviewer, schema reviewer).

The version delta is significant : v15 introduced MERGE, security_invoker views, logical-replication row filters and column lists, and removed default `CREATE` on the public schema for new databases. v16 added logical replication from standby, bi-directional logical replication, role-membership rewrite (ADMIN OPTION semantics), and `pg_stat_io`. v17 added MERGE-RETURNING, JSON_TABLE, COPY ON_ERROR ignore, pg_createsubscriber, incremental backup via `pg_basebackup --incremental` + `pg_combinebackup`, a streaming I/O subsystem, and the `MAINTAIN` privilege. Skills must annotate version applicability per pattern.

## 1. Architecture + Runtime Model

PostgreSQL implements Multi-Version Concurrency Control (MVCC) so that readers never block writers and writers never block readers : every SQL statement sees a consistent snapshot of the database as of a specific moment, regardless of what concurrent transactions are doing. Concretely, every row version (tuple) carries `xmin` (the transaction-ID that inserted it) and `xmax` (the transaction-ID that deleted or updated it) header fields. Visibility is determined per-snapshot by comparing these XIDs against a snapshot's `xmin`/`xmax`/`xip_list`. Hint bits are set lazily on first access to record commit status of `xmin`/`xmax`, which is why a `SELECT` against just-loaded data can produce surprising I/O : the read is also writing hint bits.

The process model is a postmaster + per-connection backend architecture. The `postmaster` (also called the supervisor) accepts incoming connections and forks a dedicated backend process per client connection. Auxiliary processes include the WAL writer, background writer, checkpointer, autovacuum launcher + workers, logical replication launcher + workers, archiver, stats collector (replaced by shared memory in v15), and (v17+) the WAL summarizer when `summarize_wal=on`. There is no thread-per-connection model. This makes `max_connections` a hard resource limit and is the architectural reason connection pooling (PgBouncer in transaction mode, or pgcat) is mandatory in production.

The Write-Ahead Log (WAL) is the single source of durability and replication. Per the official rule : changes to data files must be written **only after** those changes have been logged. WAL records describing changes are flushed to permanent storage first, then dirty pages can be lazily written. This means crash recovery (REDO) can rebuild any committed transaction by replaying WAL from the last checkpoint, regardless of which data pages reached disk before the crash. WAL is also the substrate for streaming replication, logical replication (via logical decoding), point-in-time recovery (PITR), and v17 incremental backups (via the WAL summarizer that records changed block numbers per LSN range).

Key buffer-pool parameters are documented in `runtime-config-resource.html` : `shared_buffers` (default 128MB, recommended 25% of system RAM, max effective 40%, server-start only), `work_mem` (default 4MB, per-operation memory before spilling to disk — total memory = `work_mem` x concurrent operations x sessions), `maintenance_work_mem` (default 64MB, used by VACUUM, CREATE INDEX, ALTER TABLE ADD FOREIGN KEY), `effective_cache_size` (planner hint, set to RAM minus `shared_buffers`), and `temp_buffers` (per-session temp table memory). v17 introduced `io_combine_limit` (groups filesystem reads up to 128KB) and a new memory-management system for VACUUM that removes the historical 1GB cap when `maintenance_work_mem` is set higher.

The transaction-isolation model implements three of the four SQL-standard levels (READ UNCOMMITTED is mapped to READ COMMITTED). READ COMMITTED is the default and per-statement-snapshot. REPEATABLE READ is per-transaction-snapshot and prevents non-repeatable reads + phantom reads (PostgreSQL's REPEATABLE READ is stricter than the standard). SERIALIZABLE implements Serializable Snapshot Isolation (SSI) with predicate locking; concurrent reads/writes that would violate serial-execution semantics raise SQLSTATE 40001 `serialization_failure`. The visibility map is a per-relation bitmap that tracks which pages are all-visible (no tuple needs visibility check) and (since 9.6) which are all-frozen — this powers index-only scans and skip-scanning in autovacuum freeze.

## 2. Full SQL Surface

PostgreSQL's SQL surface covers DDL (CREATE/ALTER/DROP for TABLE, INDEX, VIEW, MATERIALIZED VIEW, SCHEMA, ROLE, FUNCTION, PROCEDURE, TRIGGER, TYPE, DOMAIN, OPERATOR, EXTENSION, PUBLICATION, SUBSCRIPTION, POLICY), DML (SELECT, INSERT, UPDATE, DELETE, MERGE since v15, TRUNCATE, COPY), DCL (GRANT, REVOKE, ALTER DEFAULT PRIVILEGES, ALTER POLICY), and TCL (BEGIN, COMMIT, ROLLBACK, SAVEPOINT, RELEASE SAVEPOINT, ROLLBACK TO SAVEPOINT, SET TRANSACTION, SET CONSTRAINTS, PREPARE TRANSACTION + COMMIT/ROLLBACK PREPARED for two-phase commit).

The UPSERT pattern uses `INSERT ... ON CONFLICT`. The conflict target is either a column list (`ON CONFLICT (col)`), a constraint name (`ON CONFLICT ON CONSTRAINT pkey_name`), or an expression matching a partial unique index (`ON CONFLICT (col) WHERE is_active`). The conflict action is `DO NOTHING` or `DO UPDATE SET col = EXCLUDED.col [WHERE ...]`. The `EXCLUDED` pseudo-table refers to the values proposed for insertion, allowing patterns like `SET dname = EXCLUDED.dname || ' (formerly ' || d.dname || ')'`. Only NOT DEFERRABLE constraints and unique indexes are valid arbiters. INSERT with RETURNING returns the actually-inserted-or-updated rows.

MERGE (v15+) is the standards-compliant alternative for batch-oriented upserts. Syntax : `MERGE INTO target USING source ON join_condition WHEN MATCHED THEN UPDATE/DELETE WHEN NOT MATCHED THEN INSERT/DO NOTHING [RETURNING merge_action(), col*]`. v17 added `WHEN NOT MATCHED BY SOURCE` (lets you delete or update target rows that no longer exist in source — full-sync pattern), `RETURNING` with the `merge_action()` function (returns 'INSERT'/'UPDATE'/'DELETE' per affected row), and MERGE on updatable views with RULES. Critical restriction : the join must produce **at most one candidate row per target row** — otherwise the statement errors. MERGE cannot target materialized views, foreign tables, or use WITH RECURSIVE.

GENERATED columns come in two flavors. `GENERATED ALWAYS AS (expr) STORED` materializes the computed value at write time (the only flavor supported in v15-17 — virtual generated columns are v18+ feature). `GENERATED { ALWAYS | BY DEFAULT } AS IDENTITY` is the SQL-standard replacement for `serial` and is preferred since v10 — it avoids the privilege foot-gun where `serial` creates an implicit sequence without granting USAGE on it.

`RETURNING` is supported on INSERT, UPDATE, DELETE, and (v17+) MERGE and works exactly like a `SELECT` against the affected rows, including expressions. Combined with `WITH` (data-modifying CTE) this enables atomic multi-step operations : `WITH moved_rows AS (DELETE FROM products WHERE date < '2010-01-01' RETURNING *) INSERT INTO products_archive SELECT * FROM moved_rows`.

`psql` meta-commands are a parallel surface : `\d` family for object introspection, `\dt`/`\di`/`\dv`/`\df`/`\dp`/`\dn`/`\du`/`\dx` for tables/indexes/views/functions/permissions/schemas/roles/extensions, `\timing`, `\watch [seconds]`, `\copy` for client-side COPY, `\set`/`\gexec` for scripting. v15 added `\dconfig`, `\getenv`. v16 added `\bind`, `\drg`. These are out-of-band from raw SQL but are how operators actually drive the DB.

## 3. Type System + JSON/JSONB

PostgreSQL's type system is uniquely rich : numeric (`smallint`, `integer`, `bigint`, `decimal`/`numeric`, `real`, `double precision`, `smallserial`/`serial`/`bigserial` — but prefer IDENTITY columns since v10), monetary (`money`), character (`varchar(n)`, `char(n)`, `text` — performance is identical between `text` and `varchar` without a length constraint), binary (`bytea`), date/time (`date`, `time [with time zone]`, `timestamp [with time zone]`, `interval`), boolean, enumerated (`CREATE TYPE x AS ENUM (...)`), geometric (`point`, `line`, `lseg`, `box`, `path`, `polygon`, `circle`), network (`inet`, `cidr`, `macaddr`), bit strings, text search (`tsvector`, `tsquery`), UUID, XML, JSON/JSONB, arrays (any type), composite types (`CREATE TYPE x AS (a int, b text)`), range types, multirange types, domain types, object identifiers (`oid`, `regclass`, `regtype`), and pg_lsn.

JSONB stores JSON as a decomposed binary format : no whitespace, no key ordering, no duplicate keys (last value wins), supports indexing (GIN, B-tree, hash), supports containment operators (`@>`, `<@`), and is parsed once. JSON (text type) preserves everything but cannot be indexed for containment and reparses on every access. Universal recommendation : use `jsonb` unless you specifically need lossless round-tripping.

JSONB operators (verified against postgresql.org/docs/17/datatype-json.html) :
- `->` : object member as jsonb (e.g. `'{"a":1}'::jsonb -> 'a'` returns `1::jsonb`)
- `->>` : object member as text
- `#>` : nested path access as jsonb (e.g. `'{"a":{"b":2}}'::jsonb #> '{a,b}'` returns `2`)
- `#>>` : nested path as text
- `@>` : containment (left contains right)
- `<@` : inverse containment
- `?` : top-level key/element exists
- `?|` : any of the listed keys/elements exists
- `?&` : all listed keys/elements exist
- `||` : concatenation/merge
- `-` : delete key (text) or array index (int)
- `#-` : delete at path
- `@?` : jsonpath match exists (v12+)
- `@@` : jsonpath predicate is true (v12+)

Array subscripting on jsonb works since v14 : `(j::jsonb)['a']`, `(j::jsonb)[0]`, nested `j['a']['b']['c']`. Update via subscript : `UPDATE t SET j['key'] = '1'`. Padding behavior : assigning index 2 to `[]` produces `[null, null, 2]`.

The SQL/JSON path language (`jsonpath` type, v12+) supports `$.key`, `$.*` (member wildcard), `$.**` (recursive wildcard — PostgreSQL extension), `$[idx]`, `$[start to end]`, `$[*]`, `$[last]`, filter expressions `? (@.x > 0)`, and variables via the third argument to `jsonb_path_query`. v16 added jsonpath methods `.bigint()`, `.boolean()`, `.date()`, `.timestamp()`, etc.

v17 introduces JSON_TABLE for relational projection from JSON :
```sql
SELECT * FROM JSON_TABLE(
  json_column, '$.items[*]'
  COLUMNS (id INT PATH '$.id', name TEXT PATH '$.name')
) AS jt;
```
v17 also added JSON constructors `JSON()`, `JSON_SCALAR()`, `JSON_SERIALIZE()`, and query functions `JSON_EXISTS()`, `JSON_QUERY()`, `JSON_VALUE()`. v16 added `JSON_ARRAY()`, `JSON_OBJECT()`, `JSON_ARRAYAGG()`, `JSON_OBJECTAGG()`, and `IS JSON` predicates.

Indexing tradeoff (verified) : `GIN (jdoc)` uses default `jsonb_ops` which indexes every key + value as separate entries and supports `?`, `?|`, `?&`, `@>`, `@?`, `@@`. `GIN (jdoc jsonb_path_ops)` indexes only key+value pairs as a single hash entry — much smaller, faster for `@>` containment queries, but **does not support key-existence operators** (`?`, `?|`, `?&`). Choose `jsonb_path_ops` when queries are always containment-shaped.

## 4. Indexing Strategy

PostgreSQL provides six built-in index access methods plus `bloom` as a contrib extension. The choice is not stylistic — the wrong access method makes queries unindexable.

- **B-tree** (default) : equality and range on sortable types. Supports `<`, `<=`, `=`, `>=`, `>`, `BETWEEN`, `IN`, `IS NULL`, `IS NOT NULL`, `LIKE 'prefix%'`, `~ '^anchor'`, and sorted output. Only B-tree supports unique constraints and is the only method useful for sort avoidance.
- **Hash** : equality only. Crash-safe and WAL-logged since v10. Rarely better than B-tree in practice; use B-tree unless you have a measured benefit.
- **GiST** (Generalized Search Tree) : extensible framework for geometric, spatial (PostGIS), range, full-text-search, trigram, exclusion-constraint, and nearest-neighbor (`ORDER BY col <-> point` k-NN) use cases.
- **SP-GiST** (Space-Partitioned GiST) : non-balanced structures (quadtrees, k-d trees, radix trees). Best for naturally hierarchical non-balanced data, like IP-prefix hierarchies.
- **GIN** (Generalized Inverted Index) : multi-valued columns — arrays, full-text (tsvector), jsonb, trigram (pg_trgm). The dominant index for jsonb.
- **BRIN** (Block Range INdex) : summarizes min/max per block range. Tiny on disk, only useful when physical row order strongly correlates with the indexed value (timestamp on insert-only event tables is the canonical fit).

Partial indexes (`CREATE INDEX ... WHERE predicate`) reduce index size and write cost by indexing only relevant rows. Common patterns : `WHERE NOT archived`, `WHERE status = 'active'`, `WHERE error_count > 0`. Critical caveat : the planner only uses a partial index when the query's WHERE clause **mathematically implies** the index predicate, and parameterized queries (`WHERE x < $1`) cannot match `WHERE x < 100`.

Expression indexes (`CREATE INDEX ON t ((lower(title)))`) require IMMUTABLE functions and enable case-insensitive search, JSON-path-based lookup, computed-key search. Both partial and expression indexes need `ANALYZE` to produce planner statistics.

Multicolumn B-tree indexes match prefix queries : an index on `(a, b, c)` serves `WHERE a = ? AND b = ? AND c = ?`, `WHERE a = ? AND b = ?`, and `WHERE a = ?`, but **not** `WHERE b = ?` alone. Column ordering matters : the most-selective and most-frequently-queried-equality column belongs first, range predicates last (range predicates stop further index probing).

`INCLUDE` columns (v11+) attach non-key payload columns to an index so the planner can satisfy queries via **index-only scan** without heap visits : `CREATE UNIQUE INDEX title_idx ON films (title) INCLUDE (director, rating)`. The INCLUDE columns do not participate in uniqueness or ordering, do not need operator classes, and supported by B-tree, GiST, SP-GiST. Caveats : larger index, disables B-tree deduplication, can exceed max index tuple size.

`CREATE INDEX CONCURRENTLY` (and `REINDEX INDEX CONCURRENTLY` since v12) build indexes without an `ACCESS EXCLUSIVE` lock, performing two table scans rather than one. Cannot run inside a transaction block. Not supported directly on partitioned tables — must be built per-partition then attached via `ALTER INDEX ... ATTACH PARTITION`. If a CONCURRENTLY build fails, it leaves an INVALID index that still incurs update overhead; recovery is `DROP INDEX` + retry.

HOT (Heap-Only Tuples) updates skip new index entries when **no indexed column is modified AND** there is sufficient free space on the page. Tune `fillfactor` (default 100, drop to 80-90 for hot-update-heavy tables) on `CREATE TABLE ... WITH (fillfactor = 80)` to reserve free space and maximize HOT eligibility. Monitor with `pg_stat_all_tables.n_tup_hot_upd / n_tup_upd`.

## 5. Query Features (Windows, CTE, LATERAL, Arrays, Ranges)

Window functions (`func() OVER (...)`) compute across a row set without collapsing rows into groups. The `OVER` clause is mandatory. Components : `PARTITION BY col` (resets the window per group), `ORDER BY col` (defines the row sequence inside the partition), and frame clause (`ROWS BETWEEN x PRECEDING AND y FOLLOWING`, `RANGE BETWEEN ...`, `GROUPS BETWEEN ...`). Without `ORDER BY` the frame is the entire partition. Without an explicit frame clause but with `ORDER BY`, the default frame is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. Window functions are only allowed in `SELECT` list and `ORDER BY` — never in `WHERE`, `GROUP BY`, `HAVING` (use a subquery or CTE if needed). Named windows via the `WINDOW` clause avoid duplication : `SELECT sum(s) OVER w, avg(s) OVER w FROM t WINDOW w AS (PARTITION BY dep ORDER BY hire_date)`. Key functions : `row_number()`, `rank()`, `dense_rank()`, `percent_rank()`, `cume_dist()`, `ntile(n)`, `lag(col, n, default)`, `lead(col, n, default)`, `first_value(col)`, `last_value(col)`, `nth_value(col, n)`. v15 improved `row_number()`, `rank()`, `dense_rank()`, `count()` performance.

Common Table Expressions (`WITH name AS (...)`) factor named subqueries. Non-recursive CTEs from v12+ are inlined by default (`NOT MATERIALIZED`) when referenced once and side-effect-free — this is a behavior change from v11 where they were always materialized. Force the v11 behavior with `WITH name AS MATERIALIZED (...)` (useful when a CTE wraps an expensive function whose result must be cached). Force inlining with `NOT MATERIALIZED`.

Recursive CTEs (`WITH RECURSIVE`) handle hierarchies and graphs. Pattern : anchor `SELECT` + `UNION ALL` + recursive reference to the CTE name itself, terminating when no new rows are produced. Built-in `SEARCH DEPTH FIRST BY id SET ordercol` / `SEARCH BREADTH FIRST` (v14+) and `CYCLE id SET is_cycle USING path` (v14+) avoid hand-coded path arrays.

Data-modifying CTEs (`WITH foo AS (DELETE FROM ... RETURNING *) INSERT INTO ... SELECT * FROM foo`) execute all sub-statements **with the same snapshot** — they cannot see each other's effects. Use `RETURNING` to surface affected rows for downstream consumption.

LATERAL joins (`FROM a, LATERAL (SELECT ... FROM b WHERE b.x = a.x) sub`) allow a subquery in `FROM` to reference earlier `FROM` items. Without `LATERAL` each `FROM` subquery is evaluated independently. LATERAL is essential for : invoking set-returning functions per outer row (`SELECT ... FROM polygons p, LATERAL vertices(p.poly)`), `LEFT JOIN LATERAL ... ON true` patterns to keep outer rows when the subquery returns nothing, top-N-per-group queries (`LATERAL (SELECT * FROM child WHERE child.parent_id = p.id ORDER BY x DESC LIMIT 3)`). For table-returning functions LATERAL is optional but clarifies intent. Choose a scalar subquery when a single value suffices; LATERAL when the subquery produces multiple rows or multiple columns.

Arrays : declare as `int[]`, `text[]`, `int[][]`. Literals : `ARRAY[1,2,3]` or `'{1,2,3}'::int[]`. Operators : `=`, `<>`, `<`, `<=`, `>`, `>=`, `@>` (contains), `<@`, `&&` (overlap), `||` (concat), `array_length(arr, dim)`, `unnest(arr)`, `array_agg(col)`, `any(arr)`, `all(arr)`. GIN-indexable for containment/overlap.

Range types (`int4range`, `int8range`, `numrange`, `tsrange`, `tstzrange`, `daterange`) represent intervals with bracket notation : `[3,7)` (3 inclusive, 7 exclusive), `(,3]` (unbounded below, 3 inclusive), `'empty'::int4range`. Operators : `@>`, `<@`, `&&` (overlap), `<<`/`>>` (strictly left/right of), `-|-` (adjacent). Discrete ranges (integer, date) have canonical `[)` form. Critical pattern : exclusion constraint via GiST `CREATE TABLE room_reservation (room text, during tsrange, EXCLUDE USING GIST (room WITH =, during WITH &&))` prevents overlapping reservations of the same room atomically. Multirange types (v14+) : `int4multirange`, `tstzmultirange`, etc., represent unions of disjoint ranges.

## 6. Performance + EXPLAIN

`EXPLAIN query` shows the planner's chosen plan with cost estimates. `EXPLAIN ANALYZE query` actually executes the query and shows real timing. `EXPLAIN (ANALYZE, BUFFERS, VERBOSE, FORMAT JSON)` shows buffer cache hits/reads (essential for I/O analysis), output columns, and machine-readable form for tooling. Cost is in arbitrary units (conventionally one disk page fetch = `seq_page_cost` = 1.0). The two cost numbers are `startup_cost..total_cost`.

Core plan node types :
- **Seq Scan** : reads every row. Fine for small tables, bad for large filtered tables.
- **Index Scan** : reads index, then heap. Best for selective predicates (~1-10% of table).
- **Index Only Scan** : reads only the index; uses the visibility map to skip heap visits.
- **Bitmap Index Scan + Bitmap Heap Scan** : index identifies row locations into a bitmap, heap is fetched in physical order. Best for medium-selectivity queries or combining multiple indexes via `BitmapAnd`/`BitmapOr`.
- **Nested Loop** : inner side runs once per outer row. Optimal when outer is tiny.
- **Hash Join** : hash one input, probe the other. Optimal for medium-large equality joins where input fits in memory.
- **Merge Join** : both inputs sorted on join keys, merged linearly. Optimal for very large equality joins, especially with pre-sorted input.
- **Sort** : in-memory `quicksort`, external-disk `mergesort`, or `top-N heapsort` for `LIMIT k`.
- **Incremental Sort** (v12+) : reuses partial sort order from a pre-sorted prefix.
- **Aggregate**, **HashAggregate**, **GroupAggregate** : grouping. HashAggregate when input is unsorted, GroupAggregate when input is sorted.
- **Memoize** (v14+) : per-row cache for inner side of nested loop joins on parameterized scans — huge wins for hot repeated lookups.
- **Append**, **Merge Append** : combines partition or UNION results.

ANALYZE-only fields : `actual time=min..max`, `rows=actual`, `loops=N` (multiply by loops for total). `Rows Removed by Filter` indicates expensive WHERE conditions. `Sort Method : quicksort  Memory : 74kB` means in-memory; `external merge  Disk : 1024kB` means spilled. `Buffers : shared hit=N read=M` distinguishes cache hits from cold reads.

Cost-vs-actual discrepancies usually mean : stale statistics (run `ANALYZE`), missing extended statistics (`CREATE STATISTICS s ON col1, col2 FROM t` then `ANALYZE` — required when columns are correlated), bad row estimates due to JOIN or function evaluations, or `LIMIT` early termination. Disable specific plan types for diagnostic comparison : `SET enable_seqscan = off`, `SET enable_nestloop = off`, but never permanently — these are diagnostic switches, not configuration.

`pg_stat_statements` (extension) tracks normalized query stats : `total_exec_time`, `mean_exec_time`, `calls`, `rows`, `shared_blks_hit`, `shared_blks_read`. Enable via `shared_preload_libraries = 'pg_stat_statements'` + `compute_query_id = on` then `CREATE EXTENSION`. Top-N slowest queries : `SELECT query, calls, total_exec_time, mean_exec_time FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 10`. Reset with `pg_stat_statements_reset()`. `pg_stat_activity` shows running sessions with `state`, `wait_event_type`, `wait_event`, `query_start`. `pg_locks` shows lock waits and grants.

Extended statistics (`CREATE STATISTICS`) capture multi-column correlation that the planner cannot infer from per-column histograms : functional dependencies (`(zip) -> (city)`), MCV multi-column (most-common-value combinations), and n-distinct over column groups. Critical when joining on correlated columns or filtering on multiple AND'd predicates where the planner over-estimates selectivity.

## 7. VACUUM, Bloat, Autovacuum

VACUUM serves four jobs : (1) reclaim space from dead tuples (left behind by UPDATE/DELETE per MVCC), (2) update planner statistics (`VACUUM ANALYZE` or autoanalyze), (3) update the visibility map so index-only scans work, (4) prevent transaction-ID wraparound by freezing old tuples. Standard `VACUUM` is online — only `SHARE UPDATE EXCLUSIVE` lock, allows reads + writes. `VACUUM FULL` requires `ACCESS EXCLUSIVE` (blocks everything), rewrites the entire table, returns space to OS but kills concurrency.

Autovacuum thresholds : `vacuum_threshold = autovacuum_vacuum_threshold (default 50) + autovacuum_vacuum_scale_factor (default 0.1) * reltuples`. For a 1M-row table : vacuum fires at 100,050 dead tuples. `analyze_threshold = autovacuum_analyze_threshold (50) + autovacuum_analyze_scale_factor (0.05) * reltuples`. v13+ added `autovacuum_vacuum_insert_threshold` + `autovacuum_vacuum_insert_scale_factor` to trigger vacuum on insert-heavy tables (otherwise pure-insert tables only get vacuumed when wraparound forces it).

Per-table override : `ALTER TABLE big_table SET (autovacuum_vacuum_scale_factor = 0.02, autovacuum_analyze_scale_factor = 0.01)`. Pattern : drop scale_factor for large tables (10% of 100M rows = 10M dead tuples before vacuum fires — too many).

Transaction ID wraparound is the most dangerous issue. PostgreSQL uses 32-bit XIDs; after ~2 billion the cycle wraps. Tuples whose `xmin` is more than 2^31 transactions older than the current XID become invisible. Mitigation : VACUUM marks old tuples as "frozen" (XID treated as always-older). `vacuum_freeze_min_age` (default 50M) is the threshold for freezing during normal vacuum; `autovacuum_freeze_max_age` (default 200M) triggers a forced anti-wraparound vacuum that cannot be skipped — these forced vacuums can lock partitions of insert-only tables for long periods. Warning at 40M XIDs remaining, error at 3M. Monitor : `SELECT datname, age(datfrozenxid) FROM pg_database` and per-table `SELECT c.oid::regclass, age(c.relfrozenxid) FROM pg_class c WHERE relkind IN ('r','m')`.

Bloat detection : compare `pg_class.relpages` to expected pages from row count + average row width. Or use the `pgstattuple` extension : `SELECT * FROM pgstattuple('my_table')` returns `tuple_count`, `dead_tuple_count`, `dead_tuple_percent`, `free_percent`. For frequent UPDATEs causing bloat, repair with online tools `pg_repack` or `pg_squeeze` rather than `VACUUM FULL`.

HOT updates (Heap-Only Tuples) avoid index churn when no indexed column changes AND the page has free space. Drop `fillfactor` to 80-90 for hot-update-heavy tables. Monitor `pg_stat_all_tables.n_tup_hot_upd` vs `n_tup_upd` — if HOT ratio is low on a heavily-updated table, either an indexed column is being touched or fillfactor is too high.

v17 vacuum improvements : removed 1GB cap on dead-tuple memory when `maintenance_work_mem` is higher (was `dead_tuples` bitmap limited to 1GB), increased default `vacuum_buffer_usage_limit` to 2MB. v16 added `BUFFER_USAGE_LIMIT` option to `VACUUM`, `ONLY_DATABASE_STATS` option, and `pg_stat_io` for I/O monitoring.

## 8. Partitioning

PostgreSQL supports declarative partitioning (v10+) with three strategies. `RANGE` partitions by ordered ranges of one or more columns : `PARTITION BY RANGE (logdate)`, then `CREATE TABLE m_2024_01 PARTITION OF m FOR VALUES FROM ('2024-01-01') TO ('2024-02-01')`. Bounds are inclusive lower, exclusive upper. `LIST` partitions by enumerated value sets : `PARTITION BY LIST (region)` then `FOR VALUES IN ('US', 'CA')`. `HASH` (v11+) distributes by hash modulo : `PARTITION BY HASH (order_id)` then `FOR VALUES WITH (modulus 4, remainder 0)`. A `DEFAULT` partition catches values that match no other partition.

Partition pruning is on by default (`enable_partition_pruning = on`). The planner statically eliminates partitions that cannot contain matching rows based on the partition key predicate. Plan-time pruning is reported in `EXPLAIN` as missing children; execution-time pruning happens via parameterized scans and is visible via `loops=0` in `EXPLAIN ANALYZE`. Critical rule : queries must filter by the partition key to benefit. Queries without a partition-key filter scan every partition.

Partition-wise join (v11+, requires `enable_partitionwise_join = on`, off by default) joins corresponding partitions of two compatibly-partitioned tables independently. Partition-wise aggregate (v11+, `enable_partitionwise_aggregate`) similarly. Both increase memory consumption per partition pair, so PostgreSQL leaves them off by default — enable per-session or `SET` in `postgresql.conf` after testing.

ATTACH / DETACH manage partitions without downtime. Friendly pattern : create the partition as a standalone table, add a `CHECK` constraint matching the future partition bounds (`CHECK (logdate >= '2024-02-01' AND logdate < '2024-03-01')`), load and validate data, then `ALTER TABLE parent ATTACH PARTITION child FOR VALUES FROM (...) TO (...)`. With the matching CHECK constraint, attach acquires only `SHARE UPDATE EXCLUSIVE` and skips the full table scan it would otherwise need. After attach, drop the redundant CHECK. `DETACH PARTITION ... CONCURRENTLY` (v14+) detaches with the same weaker lock.

Constraints on partitioned tables : unique and primary-key constraints **must include all partition-key columns**. Foreign keys are supported (with all partitions individually verified). Exclusion constraints on partitioned tables (v17+). Identity columns on partitioned tables (v17+). Table access methods on partitioned tables (v17+).

Indexes on partitioned tables : `CREATE INDEX ON parent (col)` creates index on every existing partition and auto-creates on future ones. Limitation : `CREATE INDEX CONCURRENTLY` is not supported on partitioned tables — must `CREATE INDEX CONCURRENTLY` per-partition then attach. Same applies to `REINDEX CONCURRENTLY`.

`pg_partman` (requires v14+) automates time/serial partition creation and retention via a background worker (`pg_partman_bgw`). Configure target via `pg_partman_bgw.dbname`. `SELECT partman.create_parent('schema.table', 'created_at', 'native', 'daily')` creates the partition set. `SELECT partman.run_maintenance_proc()` (called by the bgw on a schedule) creates upcoming partitions and removes expired ones per `retention` setting. Since 5.0.1, pg_partman only uses declarative partitioning (deprecated trigger-based mode).

## 9. Replication (Streaming + Logical)

Streaming replication ships WAL records over TCP from primary to one or more standbys. Primary setup : `wal_level = replica` (or higher), `max_wal_senders >= 3`, `wal_keep_size = 1GB` (retain WAL for slow standbys, or use replication slots instead), `archive_mode = on` (for PITR), `archive_command = 'cp %p /archive/%f'`. A replication user : `CREATE ROLE repuser REPLICATION LOGIN PASSWORD '...'`. pg_hba.conf : `host replication repuser 10.0.0.0/24 scram-sha-256`. Base backup : `pg_basebackup -h primary -D /standby/data -U repuser -X stream -P -R`. The `-R` writes `standby.signal` and `primary_conninfo` to `postgresql.auto.conf`. Start standby; it streams from primary.

`hot_standby = on` (default since v10) makes the standby accept read-only queries during recovery. Replication slots prevent the primary from recycling WAL before the standby consumes it : `SELECT pg_create_physical_replication_slot('s1')` on primary, `primary_slot_name = 's1'` on standby. Warning : a slot whose consumer stops connecting causes unbounded WAL growth on the primary. Always alarm on `pg_replication_slots.confirmed_flush_lsn` lag versus `pg_current_wal_lsn()`.

`synchronous_commit` modes : `off` (commits without any disk flush — fastest, lossy on crash), `local` (waits for primary local flush — default level of safety), `remote_write` (waits for standby OS write — survives standby OS crash), `on` (alias for `remote_write` when sync standby exists), `remote_apply` (waits for standby to replay — transaction visible on standby on return). Set `synchronous_standby_names = 'FIRST 2 (s1, s2, s3)'` for priority-based sync, or `'ANY 2 (s1, s2, s3)'` for quorum-based.

Promotion : `pg_ctl promote` or `SELECT pg_promote()`. Lag monitoring (run on primary) : `SELECT client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn, write_lag, flush_lag, replay_lag FROM pg_stat_replication`. On standby : `SELECT pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn()`.

Logical replication is row-level, publication-subscription based, and works across major versions and platforms. `CREATE PUBLICATION p FOR TABLE t1, t2 [WITH (publish = 'insert,update,delete,truncate')]`. `CREATE SUBSCRIPTION s CONNECTION '...' PUBLICATION p [WITH (copy_data = true, streaming = on, two_phase = false, failover = false)]`. The subscriber creates and manages a replication slot on the publisher.

Replication identity controls how the subscriber locates the target row : `DEFAULT` (primary key), `USING INDEX idx_name` (a candidate unique index), `FULL` (all columns — expensive, used when no PK exists), `NOTHING` (cannot UPDATE/DELETE — INSERT only). Configure : `ALTER TABLE t REPLICA IDENTITY FULL`.

v15 added row filters (`CREATE PUBLICATION ... FOR TABLE t WHERE (region = 'EU')`) and column lists (`FOR TABLE t (id, name, region)`). Row filter expressions must use only columns from the table and immutable functions. v16 added logical decoding from standby (lets you set up a logical subscription against a hot standby), bi-directional logical replication (with origin-based loop prevention via `origin = 'none'`), parallel apply (`STREAMING parallel`), and binary table sync. v17 added `pg_createsubscriber` (convert a physical standby to a logical subscriber in one command), failover slots (`WITH (failover = true)` survives publisher promotion), and `pg_upgrade` preservation of subscription state.

## 10. PostGIS

PostGIS is the de-facto spatial extension for PostgreSQL. Install : `CREATE EXTENSION postgis`. Optional companions : `postgis_topology`, `postgis_sfcgal` (3D geometric operations via SFCGAL), `postgis_raster`, `postgis_tiger_geocoder`. PostGIS 3.4 is the current stable line as of 2026-05-19.

Two primary spatial types : `geometry` and `geography`. `geometry` uses planar (projected) math in the units of its SRID (Spatial Reference Identifier) — fast, supports all PostGIS functions, but distances in degrees if SRID is 4326 (WGS84 lat/lon). `geography` uses spheroidal math on the WGS84 ellipsoid — slower, supports a smaller function subset, but distances always in meters and works correctly across the antimeridian and poles. Rule of thumb : if you do global-scale queries with lat/lon and need true distances, use `geography`. Otherwise transform to an appropriate projected SRID and use `geometry`.

SRIDs are integers identifying the coordinate system. `EPSG:4326` is WGS84 lat/lon. `EPSG:3857` is Web Mercator (used by tile servers). Local projections (EPSG codes per country/region) give accurate planar geometry for limited areas. `ST_Transform(geom, 3857)` reprojects between SRIDs. Mismatched SRIDs in spatial predicates cause errors — always declare with `geometry(Point, 4326)`.

Spatial indexing uses GiST (R-tree-equivalent for spatial bounding boxes) : `CREATE INDEX ON places USING GIST (geom)`. SP-GiST is also supported for points (k-d tree). BRIN works for spatially-correlated insert order. The GiST index covers `&&` (bounding box overlap), `~`, `@`, and is implicitly used by all the `ST_*` predicates that have a bounding-box-test phase (ST_Intersects, ST_Within, ST_DWithin, etc.).

Core relationship predicates : `ST_Intersects(a, b)` (share at least one point — most common spatial filter), `ST_Within(a, b)` (a entirely inside b), `ST_Contains(a, b)` (inverse of Within), `ST_Disjoint(a, b)`, `ST_Touches(a, b)`, `ST_Crosses(a, b)`, `ST_Overlaps(a, b)`. `ST_DWithin(a, b, dist)` (a is within `dist` of b — fastest distance check because it uses the spatial index). `ST_Distance(a, b)` for actual distance.

Measurement and construction : `ST_Area`, `ST_Length`, `ST_Perimeter`, `ST_Centroid`, `ST_Envelope` (bounding box), `ST_Buffer(geom, radius)` (offset polygon), `ST_Union` (aggregate dissolve), `ST_Intersection`, `ST_Difference`, `ST_Simplify(geom, tolerance)`. Constructors : `ST_MakePoint(x, y)`, `ST_MakePoint(x, y, z)` for 3D, `ST_GeomFromText('POINT(0 0)', 4326)`, `ST_GeomFromGeoJSON(...)`.

3D operations require `postgis_sfcgal`. Functions prefixed `ST_3D*` operate on 3D geometry : `ST_3DIntersects`, `ST_3DDistance`, `ST_3DClosestPoint`, `ST_Volume`, `ST_Extrude`. SFCGAL is mandatory for true 3D — without it, `ST_3D*` functions exist but compute on 2.5D projections.

Raster support (`postgis_raster`) handles gridded data (DEMs, satellite imagery). Loaded via `raster2pgsql` CLI tool, queried via `ST_Value(rast, geom)`, `ST_Clip(rast, geom)`, `ST_MapAlgebra(...)`. Raster + vector queries combine via `ST_Intersects(rast, geom)`.

## 11. pgvector

pgvector adds vector similarity search to PostgreSQL while preserving ACID, transactions, and standard SQL. Install : `CREATE EXTENSION vector`. Verified against the GitHub README at github.com/pgvector/pgvector, current line 0.7+.

Vector types :
- `vector(n)` : single-precision float32, up to 16000 dimensions, 4 bytes/element + 8 bytes overhead.
- `halfvec(n)` : half-precision float16, up to 16000 dimensions, 2 bytes/element. Use for memory-constrained workloads where the recall hit is acceptable.
- `sparsevec(n)` : sparse representation, up to 16000 non-zero elements at 8 bytes each + 16 bytes overhead. Use for high-dimensional but mostly-zero embeddings (BM25-style).
- `bit(n)` : binary vectors with Hamming and Jaccard distance.

Distance operators (lower = closer for L2, cosine, L1, Hamming, Jaccard; lower = more similar for negated inner product) :
- `<->` : L2 / Euclidean
- `<=>` : cosine
- `<#>` : inner product (negated, because the index is ordered ascending)
- `<+>` : L1 / taxicab (v0.7+)
- `<~>` : Hamming (bit)
- `<%>` : Jaccard (bit)

Two index types :
- `ivfflat` : Inverted File Flat. Lists clustered centroids, query probes nearest lists. Lower memory, faster build, but recall degrades at high dimensions. Supports up to 16000 dimensions. Tune `lists` (sqrt of row count is a starting heuristic) at index time and `ivfflat.probes` at query time. Required step : the index must be built **after** representative data is loaded so centroids are reasonable.
- `hnsw` : Hierarchical Navigable Small Worlds. Graph-based. Higher build time and memory, but better recall and query speed in practice. Supports up to **2000 dimensions** (hard limit). Tune `m` (graph degree) and `ef_construction` at index time, `hnsw.ef_search` at query time.

Operator classes are per-distance : `vector_l2_ops`, `vector_ip_ops`, `vector_cosine_ops` for `vector`; analogous `halfvec_*_ops` and `sparsevec_*_ops`; `bit_hamming_ops`, `bit_jaccard_ops` for `bit`. Critical rule : **the index operator class must match the query operator**, otherwise the index is not used.

Pattern : `CREATE INDEX ON items USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64)` then query `SELECT id FROM items ORDER BY embedding <=> '[...]' LIMIT 10`. Filter then sort patterns (`WHERE category = 'x' ORDER BY embedding <=> ... LIMIT 10`) require either a multicolumn workaround, partial indexes (`WHERE category = 'x'` predicate on the HNSW), or post-filtering. Hybrid search (semantic + lexical) combines pgvector with full-text-search (`tsvector` + GIN) via reciprocal rank fusion in application code.

Supported PostgreSQL versions : 13+. pgvector evolves quickly (HNSW arrived in 0.5, sparsevec + halfvec in 0.7). Lock the pgvector version in skill content : skills should pin to 0.7+ and note that older patterns (ivfflat-only) appear in pre-0.5 documentation.

## 12. Row-Level Security

RLS adds per-row visibility/mutability filters that act as implicit WHERE clauses on every query against a table. Enable per-table : `ALTER TABLE t ENABLE ROW LEVEL SECURITY`. When enabled and no policy matches, the default is **deny everything** — table owner sees nothing unless `FORCE ROW LEVEL SECURITY` is set, but they still bypass by default. Apply `ALTER TABLE t FORCE ROW LEVEL SECURITY` so the table owner is also subject to policies.

`CREATE POLICY name ON table [AS PERMISSIVE | RESTRICTIVE] [FOR { ALL | SELECT | INSERT | UPDATE | DELETE }] [TO role] [USING (expr)] [WITH CHECK (expr)]`.

`USING` filters **existing** rows for SELECT, UPDATE, DELETE. `WITH CHECK` validates **new** row values for INSERT and post-UPDATE rows. Common bug : omitting `WITH CHECK` on an UPDATE policy allows users to UPDATE existing rows to values they could not INSERT — always specify both. Common safety pattern :
```sql
CREATE POLICY user_can_modify ON tasks FOR UPDATE
USING (user_id = current_user_id())
WITH CHECK (user_id = current_user_id());
```

PERMISSIVE policies (default) are OR'd; at least one must pass. RESTRICTIVE policies are AND'd; all must pass. Combined evaluation order : (RESTRICTIVE_1 AND RESTRICTIVE_2 ...) AND (PERMISSIVE_1 OR PERMISSIVE_2 OR ...). Common shape : a permissive policy for the happy path plus a restrictive policy for global constraints (e.g., admins only via local socket).

Roles with the `BYPASSRLS` attribute skip all policies. Superusers always skip. Table owner skips unless FORCE is set. Operations that bypass RLS unconditionally : `TRUNCATE`, `REFERENCES` (foreign-key checks). The FK-bypass is a real attack surface — design schemas so referenced columns are not leakage vectors.

Supabase RLS patterns (verified against supabase.com/docs/guides/database/postgres/row-level-security) lean on helper functions : `auth.uid()` returns the current user UUID from the JWT, `auth.jwt()` returns the parsed JWT, `auth.role()` returns the role claim. Roles in Supabase : `anon` (unauthenticated) and `authenticated` (logged in). The official performance recommendation : wrap `auth.uid()` in a subquery — `USING ((SELECT auth.uid()) = user_id)` — to make Postgres evaluate it once per query instead of per row, which dramatically speeds up large result sets. Always index policy-referenced columns (`CREATE INDEX ON tasks (user_id)`). Specify `TO authenticated` to skip policy evaluation for `anon` requests entirely. For trusted background work, use security-definer functions to bypass RLS in controlled ways.

Detect-don't-silently-filter pattern for backups : `SET row_security = off` raises an error if any query would be filtered, preventing silent data loss in pg_dump output.

## 13. Security Model

Roles in PostgreSQL unify users and groups — there is no separate "user" type. Attributes on `CREATE ROLE name [WITH] ...` : `LOGIN` / `NOLOGIN` (allow client connection; default NOLOGIN), `SUPERUSER` (override all access checks), `CREATEDB`, `CREATEROLE` (v16+ requires ADMIN on the target role for granting non-attribute privileges), `INHERIT` / `NOINHERIT` (inherit privileges from member roles automatically vs only via `SET ROLE`), `REPLICATION` (open replication connections), `BYPASSRLS` (skip RLS policies), `CONNECTION LIMIT n`, `[ENCRYPTED] PASSWORD '...'`, `VALID UNTIL 'timestamp'`. v16 rewrote role-membership semantics : `GRANT role TO member [WITH ADMIN OPTION] [WITH INHERIT TRUE|FALSE] [WITH SET TRUE|FALSE] [GRANTED BY grantor]`. Members no longer auto-administer themselves — `ADMIN OPTION` must be explicit.

GRANT matrix per object type (verified) :
- TABLE : SELECT, INSERT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER, MAINTAIN (v17+)
- SEQUENCE : SELECT, UPDATE, USAGE
- DATABASE : CREATE, CONNECT, TEMPORARY
- SCHEMA : CREATE, USAGE
- FUNCTION/PROCEDURE/ROUTINE : EXECUTE
- LANGUAGE / DOMAIN / TYPE / FOREIGN SERVER : USAGE
- TABLESPACE : CREATE

`ALTER DEFAULT PRIVILEGES` sets future-object privileges per role: `ALTER DEFAULT PRIVILEGES FOR ROLE app IN SCHEMA public GRANT SELECT ON TABLES TO reader`. Applies to objects created **after** the ALTER DEFAULT PRIVILEGES statement — existing objects need explicit GRANT.

Predefined roles (built-in, cannot be dropped) : `pg_read_all_data` (SELECT + USAGE everywhere — does **not** bypass RLS by default), `pg_write_all_data` (INSERT/UPDATE/DELETE everywhere), `pg_read_all_settings`, `pg_read_all_stats`, `pg_stat_scan_tables`, `pg_monitor` (combo of the three above + scan tables), `pg_signal_backend` (cancel/terminate other sessions), `pg_read_server_files` / `pg_write_server_files` / `pg_execute_server_program` (dangerous — effectively superuser via file path / shell), `pg_checkpoint` (v15+), `pg_maintain` (v17+ — VACUUM/ANALYZE/CLUSTER/REINDEX/REFRESH/LOCK TABLE), `pg_use_reserved_connections`, `pg_create_subscription` (v16+).

pg_hba.conf (Host-Based Authentication) is evaluated top-down, **first match wins**. Record types : `local` (Unix socket), `host` (any TCP), `hostssl` (TCP with SSL), `hostnossl` (TCP without SSL), `hostgssenc` (TCP with GSSAPI encryption), `hostnogssenc`. Authentication methods : `trust` (no auth — only for tightly-controlled paths), `reject`, `scram-sha-256` (preferred since v10), `md5` (downgrade to SCRAM if both peers support it), `peer` (Unix socket — matches OS user to DB role), `cert` (SSL client certificate, with optional `verify-ca` or `verify-full`), `ident`, `ldap`, `gss`, `sspi`, `radius`, `pam`. Reload via `SELECT pg_reload_conf()` after edits. Inspect parsed rules : `SELECT * FROM pg_hba_file_rules`. v16 added regex support in pg_hba.conf and `include` directives.

SSL/TLS : set `ssl = on`, point `ssl_cert_file` and `ssl_key_file` at certificates, restart server. Client connects with `sslmode=require` (insist on SSL), `sslmode=verify-ca` (validate CA), or `sslmode=verify-full` (validate CA + hostname). v17 added `sslnegotiation=direct` which performs the TLS handshake without the libpq SSL-request round-trip (requires ALPN, v17 server only).

## 14. Configuration Patterns

`postgresql.conf` parameters in priority order for OLTP workloads :
- `shared_buffers` : 25% of system RAM, max effective 40%. Server-start only.
- `effective_cache_size` : RAM minus shared_buffers (planner hint, not allocation).
- `work_mem` : 4-64MB per operation. Total memory budget = work_mem × concurrent operations × sessions, so cap conservatively.
- `maintenance_work_mem` : 256MB - 1GB. Used by VACUUM, CREATE INDEX. Up to autovacuum_max_workers × this amount during autovacuum.
- `max_connections` : 100-300. Higher numbers need PgBouncer in front.
- `wal_buffers` : -1 (auto = 1/32 of shared_buffers, capped at WAL segment size).
- `checkpoint_timeout` : 15min (longer = fewer checkpoints, more recovery time).
- `max_wal_size` : 1GB-4GB+. Larger = fewer checkpoints under load.
- `random_page_cost` : 1.1 for SSD, 4.0 for spinning disk. Lower values make the planner prefer index scans.
- `effective_io_concurrency` : 200 for SSD, 2 for spinning. Drives bitmap-heap-scan prefetch depth.

PostgreSQL roles map onto operating-system users only when `peer` authentication is used (default for `local` in many distros : the OS user `freek` connects as PG role `freek` without a password). Rest of the time roles are independent identities. The `postgres` superuser exists by default; treat it like Unix root.

Connection pooling : PgBouncer in **transaction mode** is the dominant production pattern. Transaction mode releases the server connection back to the pool at COMMIT/ROLLBACK, which is incompatible with session-state features : prepared statements (without `--max_prepared_statements` workaround), session-level advisory locks, `LISTEN`/`NOTIFY`, temporary tables, `SET LOCAL` survives within a transaction but session-`SET` does not. v17's protocol pipelining and direct-TLS reduce the case for client-side pooling somewhat but PgBouncer remains the standard.

## 15. Bulk Loading

`COPY` is the fast path for bulk data, an order of magnitude faster than `INSERT`. Direction is server-side (`COPY t FROM '/path/file.csv'` — requires file readable by PG process) or client-side via `STDIN` / `STDOUT` (psql `\copy t FROM 'file.csv'`). Formats : `text` (default — tab-separated, `\N` for NULL, backslash escapes), `csv` (RFC4180-ish), `binary` (fastest, less portable, 15-byte header + tuples + trailer).

Options : `FORMAT csv`, `DELIMITER ';'`, `NULL 'N/A'`, `HEADER true` (skip first line on FROM), `HEADER MATCH` (v17+ validates header column names against table columns), `QUOTE '"'`, `ESCAPE '\\'`, `FORCE_NULL (col, col)` (treat quoted empty string as NULL), `FORCE_NOT_NULL (col, col)`, `FREEZE true` (pre-freeze tuples for write-once tables — bypasses MVCC visibility, only safe when no concurrent transactions can see the table), `ENCODING 'UTF-8'`.

v17 added `ON_ERROR ignore` (continue on row-level errors, emit a NOTICE with skipped count — only for text/csv) and `LOG_VERBOSITY verbose` (per-row error reporting with line numbers and column names). v17 also extended `FORCE_NULL` / `FORCE_NOT_NULL` to accept all columns (`FORCE_NULL *`).

Bulk-load best practices :
1. Drop indexes (especially non-unique secondary indexes), drop foreign-key constraints, drop check constraints with `NOT VALID` flag if loading known-good data.
2. Use UNLOGGED tables (`CREATE UNLOGGED TABLE staging`) for ETL staging — skips WAL but is truncated on crash and not replicated.
3. Set `synchronous_commit = off` for the session (per-statement durability tradeoff).
4. Increase `maintenance_work_mem` to 1GB+ for the load session.
5. Disable autovacuum on target during load : `ALTER TABLE t SET (autovacuum_enabled = false)`. Re-enable and `VACUUM ANALYZE` after.
6. For partitioned targets : load into a standalone table that matches the partition schema, then ATTACH.
7. Re-create indexes after load : `CREATE INDEX CONCURRENTLY` post-load is faster than maintaining live indexes during INSERT.
8. Run `ANALYZE` after load — the planner has zero stats on freshly-loaded data and will pick bad plans until ANALYZE runs.

`file_fdw` provides read-only foreign tables over CSV files for ad-hoc queries against files-as-tables. `postgres_fdw` provides write-back to other Postgres instances. Both are first-class extensions.

## 16. Zero-Downtime Migrations

PostgreSQL DDL is transactional (most statements) but still acquires locks. The goal of zero-downtime schema change is to never hold `ACCESS EXCLUSIVE` for longer than a query's `statement_timeout`. The rules :

**Always safe (metadata only)** : `ADD COLUMN` without `DEFAULT` (NULLable, NULL existing rows), `ADD COLUMN ... DEFAULT non_volatile_literal` (v11+, no rewrite — the default is stored in pg_attribute and materialized lazily), `DROP COLUMN` (just hides the column, autovacuum reclaims space lazily), `DROP DEFAULT`, `SET STATISTICS`, `ALTER TABLE ... ADD CONSTRAINT ... NOT VALID` for CHECK and FOREIGN KEY.

**Requires table rewrite (avoid online)** : `ALTER COLUMN ... TYPE new_type` (unless the type cast is binary-coercible AND no USING clause is needed), `ADD COLUMN ... DEFAULT volatile_function()` (e.g., `now()`), `ADD COLUMN ... DEFAULT non_volatile_expression()` (depending on expression).

**Requires table scan but not rewrite** : `SET NOT NULL` (validates all existing rows are non-null — fast if no NULLs). v12+ optimization : if a `CHECK (col IS NOT NULL) NOT VALID` constraint is added then `VALIDATE`d before `SET NOT NULL`, the SET NOT NULL skips its scan because the proven CHECK constraint already enforced it.

**Concurrent variants** : `CREATE INDEX CONCURRENTLY`, `REINDEX INDEX CONCURRENTLY` (v12+), `REINDEX TABLE CONCURRENTLY` (v12+), `DETACH PARTITION ... CONCURRENTLY` (v14+). These all do two scans of the data, take longer wall-clock, but acquire only `SHARE UPDATE EXCLUSIVE`. Failed builds leave INVALID indexes — clean up with `DROP INDEX`.

The NOT VALID + VALIDATE constraint pattern : `ALTER TABLE t ADD CONSTRAINT fk FOREIGN KEY (other_id) REFERENCES o(id) NOT VALID` (no scan, briefly takes ACCESS EXCLUSIVE for metadata), then later `ALTER TABLE t VALIDATE CONSTRAINT fk` (takes only SHARE UPDATE EXCLUSIVE, scans without blocking writes). For CHECK constraints : `ADD CONSTRAINT c CHECK (...) NOT VALID` then `VALIDATE CONSTRAINT c`.

Backfilling large tables in chunks avoids long-running statements that would block. Pattern :
```sql
DO $$
DECLARE r record;
BEGIN
  FOR r IN SELECT ctid FROM t WHERE col IS NULL LIMIT 10000 LOOP
    UPDATE t SET col = compute(...) WHERE ctid = r.ctid;
  END LOOP;
END$$;
```
Or use a "chunked update" pattern with `WHERE id BETWEEN x AND x+1000` and a small `statement_timeout`.

`lock_timeout` (default 0 = wait forever) is the foot-gun safeguard : `SET lock_timeout = '5s'; ALTER TABLE ... ;` fails fast rather than blocking concurrent queries indefinitely. Combine with retries.

Schema migration tools (out of skill scope but referenced in skill content) : `sqitch`, `alembic` (Python), `knex` (Node), `flyway` (Java), `migrate` (Go). These wrap the above primitives but the actual safety relies on the migration author using them correctly.

## 17. Backup + Restore

Logical backup : `pg_dump`. Single-database, consistent snapshot, online (no locks beyond AccessShareLock). Formats :
- `-Fp` plain : SQL script. Restore with `psql -f`. Slowest, but human-readable.
- `-Fc` custom : compressed binary archive. Restore with `pg_restore`. Supports selective restore, parallel restore.
- `-Fd` directory : one file per table + TOC. Required for `pg_dump --jobs=N` parallel dump.
- `-Ft` tar : tar archive, no compression. Mostly legacy.

Common patterns : `pg_dump -Fc -Z9 mydb > my.dump` (max gzip compression), `pg_dump -Fd -j 8 mydb -f dump_dir` (8-way parallel directory dump). v15 added LZ4 and Zstandard compression (`--compress=lz4:9`, `--compress=zstd:6`). Schema-only : `-s`, data-only : `-a`, section-specific : `--section=pre-data|data|post-data` (the standard order for parallel-loaded restores is pre-data → data → post-data, allowing indexes/constraints to be added after data load for speed).

`pg_dumpall` dumps the entire cluster including roles, tablespaces, and `pg_settings`. Always run `pg_dumpall --globals-only` alongside per-database `pg_dump` for full DR coverage.

`pg_restore` supports parallel : `pg_restore -j 8 -d newdb my.dump`. Selective restore via `--table`, `--schema`, `--exclude-table`, or via a TOC file edited with `pg_restore -l my.dump > toc; pg_restore -L toc -d newdb my.dump`.

Physical backup : `pg_basebackup` produces a binary copy of the data directory. Together with archived WAL it enables Point-In-Time Recovery. Required setup : `archive_mode = on`, `archive_command = '...'` (or use `pg_receivewal` as a streaming archiver), `max_wal_senders >= 2`, a replication slot or `wal_keep_size`. Take backup : `pg_basebackup -D /backup -Fp -X stream -P -R -S backup_slot`. Recovery : restore the data directory, set `restore_command` and `recovery_target_time`, create `recovery.signal`, start server.

v17 incremental backup : configure `summarize_wal = on` and `wal_summary_keep_time = '7d'` on the primary, take a baseline full backup, then `pg_basebackup --incremental=/path/to/previous_manifest.json -D /backup/incr1`. Combine before restore : `pg_combinebackup -o /restore /backup/full /backup/incr1 /backup/incr2`. The incremental files are unusable standalone — you always need pg_combinebackup. Validate any backup with `pg_verifybackup`.

Logical vs physical choice : logical backups (pg_dump) work cross-version, allow per-database / per-table restore, allow schema transformation, but are slow for large DBs and consistent only at backup-start. Physical backups (pg_basebackup + WAL) restore the entire cluster, support PITR to any second within retention, are fast for large DBs, but pin to the same major version. Real-world : do both — physical for DR + PITR, logical for cross-version migrations and accidental-drop recovery.

## 18. Extensions Ecosystem

In-scope extensions (Phase 1 lock) :
- `pg_stat_statements` : query forensics (covered §6).
- `pg_cron` : in-database cron scheduler. Background worker, requires `shared_preload_libraries = 'pg_cron'`, single-cluster install with `cron.schedule_in_database()` to target other DBs. Cron syntax + extensions (`$` = month-end, `'10 seconds'` interval). Job rows in `cron.job`, history in `cron.job_run_details`. PostgreSQL 10+.
- `postgres_fdw` : query and write back to remote PostgreSQL instances via `CREATE SERVER`, `CREATE USER MAPPING`, `IMPORT FOREIGN SCHEMA`, `CREATE FOREIGN TABLE`. Pushdown of WHERE / JOIN / aggregate / sort / LIMIT to remote — verify via EXPLAIN VERBOSE.
- `file_fdw` : read-only foreign tables over CSV/text files. Useful for ad-hoc ETL inspection.
- `pg_partman` : declarative partition automation (covered §8). v14+, declarative-only since 5.0.1.
- `PostGIS` (covered §10).
- `pgvector` (covered §11).

Explicit out-of-scope for v1.0.0 : TimescaleDB, Citus, pgRouting, pg_repack (mentioned in §7 patterns but not its own skill), pg_squeeze, plv8, pg_audit, pgcrypto, pg_trgm, postgis_topology / postgis_sfcgal beyond mention in PostGIS skill, hstore (legacy — JSONB superseded it).

The contrib path is where many of these ship : `/usr/share/postgresql/17/extension/` on Debian-flavored distros. `SELECT * FROM pg_available_extensions` lists installable, `pg_extension` shows installed.

## 19. Anti-Patterns (real-world)

1. **`serial` instead of `IDENTITY`** : `CREATE TABLE t (id serial PRIMARY KEY)` creates a sequence and a default. Anyone who can INSERT into the table sees the sequence by accident, ALTER COLUMN to change type breaks the dependency, GRANT logic gets confused. **Fix** : `CREATE TABLE t (id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY)` (v10+). Source : postgresql.org/docs/17/sql-createtable.html.
2. **Missing index on foreign-key column** : the column referenced by a FK constraint must be unique on the parent (and is — that's how FKs work), but the **child** column needs its own index. Without it, every parent DELETE/UPDATE does a Seq Scan of the child table to enforce the FK. **Fix** : `CREATE INDEX ON child (parent_id)`. Source : postgresql.org/docs/17/sql-createtable.html.
3. **`SELECT *` in production code** : breaks when columns are added/reordered (especially via ORM model classes), suppresses index-only scan possibility (the planner has to fetch every column including TOAST'ed ones), wastes network bandwidth. **Fix** : enumerate columns. Source : standard practice; postgresql.org/docs/17/queries-select-lists.html.
4. **`GIN (jsonb_col)` when query is `@>` only** : default `jsonb_ops` indexes every key + value separately, 3-5x larger and slower for containment queries than `jsonb_path_ops`. **Fix** : `CREATE INDEX ON t USING GIN (jsonb_col jsonb_path_ops)` when you do not need `?`, `?|`, `?&`. Source : postgresql.org/docs/17/datatype-json.html.
5. **`WITH CHECK` omitted on UPDATE policy** : RLS allows the user to UPDATE rows to values they could not INSERT, leaking via UPDATE-then-SELECT. **Fix** : always include `WITH CHECK` matching the `USING` clause unless intentionally different. Source : postgresql.org/docs/17/ddl-rowsecurity.html.
6. **`ALTER COLUMN TYPE` blocking online queries** : full table rewrite with `ACCESS EXCLUSIVE`. **Fix** : multi-step (add new column, backfill, swap, drop old) or use a binary-coercible type cast. Source : postgresql.org/docs/17/sql-altertable.html.
7. **`citext` instead of functional index** : `citext` works but has type-system rough edges (collation issues, join surprises). **Fix** : `CREATE INDEX ON users ((lower(email)))` and query `WHERE lower(email) = lower($1)`. Source : postgresql.org/docs/17/citext.html.
8. **Implicit cast suppressing index use** : `WHERE varchar_col = 123` causes a cast on every row, defeating the index. **Fix** : cast the parameter, not the column : `WHERE varchar_col = '123'`. Source : observed widely in pg-issues, mechanism documented in postgresql.org/docs/17/indexes-expressional.html.
9. **No ANALYZE after bulk load** : the planner has zero statistics on freshly loaded data and picks Seq Scan for everything. **Fix** : `VACUUM ANALYZE t` after every bulk load. Source : postgresql.org/docs/17/sql-analyze.html.
10. **`VACUUM FULL` on live system** : `ACCESS EXCLUSIVE` for the entire rewrite. Brings the app down. **Fix** : `pg_repack` for online table rewrite or accept the downtime in maintenance window. Source : postgresql.org/docs/17/sql-vacuum.html.
11. **Sequential scans on partitioned tables** : query lacks the partition-key filter, planner cannot prune. Every partition is scanned. **Fix** : always filter by partition key when querying a partitioned table; alarm on partition-wise queries that do not. Source : postgresql.org/docs/17/ddl-partitioning.html.
12. **Replication slot leak causing WAL growth** : a stopped subscriber or paused physical replica retains its slot, primary cannot recycle WAL, disk fills. **Fix** : alarm on `pg_replication_slots.confirmed_flush_lsn` lag, drop unused slots with `SELECT pg_drop_replication_slot('s')`. Source : postgresql.org/docs/17/warm-standby.html.
13. **Tuple visibility issue after pg_dump on hot standby** : `pg_dump` on a hot standby can fail with "canceling statement due to conflict with recovery" when WAL replay removes a tuple the dump still needs. **Fix** : set `hot_standby_feedback = on` on the standby, or `max_standby_streaming_delay = -1` (wait forever for queries — recovery lags). Source : postgresql.org/docs/17/hot-standby.html.
14. **PgBouncer transaction-mode + session state** : prepared statements, `SET` (non-`SET LOCAL`), `LISTEN`/`NOTIFY`, session advisory locks, temp tables all break in transaction mode. **Fix** : use session mode for these features, or refactor app to use `SET LOCAL` and avoid session state. Source : pgbouncer.org docs.
15. **JSONB containment query missing GIN index** : `WHERE jsonb_col @> '{"k":"v"}'` is a Seq Scan without a GIN index. **Fix** : `CREATE INDEX ON t USING GIN (jsonb_col jsonb_path_ops)`. Source : postgresql.org/docs/17/datatype-json.html.
16. **Window function where aggregate would be cheaper** : `SUM(x) OVER (PARTITION BY g)` joined to itself is more expensive than `SUM(x) GROUP BY g` joined. **Fix** : if you do not need per-row output, use `GROUP BY`. Source : postgresql.org/docs/17/tutorial-window.html.
17. **LATERAL when scalar subquery suffices** : `FROM a, LATERAL (SELECT count(*) FROM b WHERE b.id = a.id)` is heavier than `SELECT a.*, (SELECT count(*) FROM b WHERE b.id = a.id) FROM a`. **Fix** : scalar subquery for single-value results. Source : postgresql.org/docs/17/queries-table-expressions.html.
18. **`search_path` injection via SECURITY DEFINER functions** : a function `CREATE FUNCTION x() SECURITY DEFINER` runs as the function owner; if it references `mytable` without schema-qualification, a caller who sets their `search_path` first can replace the resolution target. **Fix** : `SET search_path = pg_catalog, public` on the function definition, schema-qualify all references. Source : postgresql.org/docs/17/sql-createfunction.html (Security DEFINER caveats).
19. **RLS bypassed because role has BYPASSRLS** : a role granted BYPASSRLS for a legitimate ETL job silently bypasses every policy for **every** query. **Fix** : grant BYPASSRLS only to controlled service roles, audit `SELECT rolname FROM pg_roles WHERE rolbypassrls`. Source : postgresql.org/docs/17/ddl-rowsecurity.html.
20. **Connection leak with long-running idle transactions** : `idle in transaction` sessions hold locks and prevent VACUUM from cleaning up. **Fix** : `idle_in_transaction_session_timeout = '30s'` + `statement_timeout` per-app. Source : postgresql.org/docs/17/runtime-config-client.html.

## 20. Version Matrix (v15 / v16 / v17)

| Feature | v15 (2022-10-13) | v16 (2023-09-14) | v17 (2024-09-26) |
|---|---|---|---|
| MERGE statement | Introduced | (extends) | MERGE-RETURNING, WHEN NOT MATCHED BY SOURCE, MERGE on view with RULE |
| Logical replication row filters / column lists | Introduced | (extends) | (extends) |
| Logical replication from standby | not yet | Introduced | (extends) |
| Bi-directional logical replication | not yet | Introduced | (extends) |
| Logical replication slot preservation in pg_upgrade | not yet | not yet | Introduced |
| pg_createsubscriber | not yet | not yet | Introduced |
| Failover slots (`WITH (failover = true)`) | not yet | not yet | Introduced |
| Incremental backup (pg_basebackup --incremental + pg_combinebackup + summarize_wal) | not yet | not yet | Introduced |
| Streaming I/O subsystem | not yet | not yet | Introduced |
| JSON_TABLE | not yet | not yet | Introduced |
| COPY ON_ERROR ignore + LOG_VERBOSITY verbose | not yet | not yet | Introduced |
| COPY HEADER MATCH | not yet | not yet | Introduced |
| MAINTAIN privilege | not yet | not yet | Introduced |
| pg_stat_io | not yet | Introduced | (extends) |
| Role membership rewrite (ADMIN OPTION required) | not yet | Introduced | (extends) |
| pg_dump --filter, LZ4 / Zstd compression | (LZ4/Zstd in 15) | --filter added | (extends) |
| security_invoker views | Introduced | (extends) | (extends) |
| Public schema not writable by default (new DBs) | Introduced | (extends) | (extends) |
| `pg_checkpoint` predefined role | Introduced | (extends) | (extends) |
| JSON_ARRAY / JSON_OBJECT / IS JSON | not yet | Introduced | (extends) |
| Parallel apply for logical replication | not yet | Introduced | (extends) |
| `pg_stat_statements` track_planning | (since v13) | (extends) | (extends) |
| Non-decimal integer literals (`0x42F`, `0b101`) | not yet | Introduced | (extends) |
| Direct TLS handshake (`sslnegotiation=direct`) | not yet | not yet | Introduced |

Skill content **must** annotate which version each pattern is valid for. A skill that recommends MERGE-RETURNING without noting "v17+" misleads users on v15/16. The agents/ skills include a version-checker that flags missing version annotations.

## 21. Newly Discovered Sub-Topics

These items came up during research and are NOT in the raw masterplan. Tagged for Phase 3 refinement.

- **PROPOSE-ADD `postgres-syntax-full-text-search`** : `tsvector` + `tsquery` + `to_tsvector` + `plainto_tsquery` + GIN index + `ts_rank` are a self-contained module with its own anti-patterns (forgetting language config, GIN vs GiST, partial-match limits). Frequently asked about, frequently mis-implemented. Belongs in syntax/ alongside JSONB.
- **PROPOSE-ADD `postgres-syntax-pl-pgsql`** : `CREATE FUNCTION ... LANGUAGE plpgsql` with `DECLARE`, control flow, exceptions, cursors. Pl/pgSQL is mentioned twice in DECISIONS.md as out-of-scope but reality is RLS policies, triggers, and stored procedures use it constantly. Should be at minimum a small "syntax cheatsheet" skill so other skills can reference it.
- **PROPOSE-ADD `postgres-impl-listen-notify`** : `LISTEN channel` / `NOTIFY channel, 'payload'` + `pg_notify(channel, payload)`. Pub-sub between Postgres clients without polling. Pairs with row-level triggers for change-notification patterns. Has its own anti-patterns (PgBouncer transaction mode breaks LISTEN, payload size limit 8000 bytes, no replay).
- **PROPOSE-ADD `postgres-impl-advisory-locks`** : `pg_advisory_lock`, `pg_advisory_xact_lock`, `pg_try_advisory_lock`, session-level vs transaction-level. Used for distributed-app coordination, cron-jobs-at-most-once, queue patterns. Currently scattered across deadlock + errors content.
- **PROPOSE-ADD `postgres-errors-statement-timeouts`** : `statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout`, `idle_session_timeout` (v14+), `transaction_timeout` (v17+). All four sit between app retry logic and DB safety. Currently absent from the errors/ inventory.
- **PROPOSE-DEFER `postgres-impl-foreign-data-wrappers`** : `postgres_fdw` + `file_fdw` are in scope but worth a dedicated skill. Phase 1 inventory bundles into `postgres-impl-bulk-loading` but FDW is its own architectural pattern (pushdown, USER MAPPING, cross-DB joins). Could be a skill if budget allows; otherwise merge into bulk-loading.
- **PROPOSE-DEFER `postgres-impl-transactional-ddl`** : Postgres uniquely allows DDL inside transactions (almost all of it), enabling atomic multi-statement migrations. This is widely under-leveraged. Maybe merge into `postgres-impl-zero-downtime-migrations`.
- **PROPOSE-DEFER `postgres-syntax-procedures-vs-functions`** : `CREATE FUNCTION` vs `CREATE PROCEDURE` (v11+), `CALL` statement, transaction control inside procedures (`COMMIT` / `ROLLBACK` within a PROCEDURE only). Niche enough to defer to v1.1+.
- **PROPOSE-IGNORE TimescaleDB / Citus / pgRouting** : explicitly out of scope per masterplan §Risks.
- **PROPOSE-IGNORE prepared transactions / 2PC** : `PREPARE TRANSACTION` exists but is rarely used outside XA-coordinator setups. Out of scope.
- **PROPOSE-IGNORE pg_audit** : audit-logging extension. Important but specialized; defer to security-focused future package.

## 22. Implications for Masterplan (Phase 3 input)

Concrete recommendations for the Phase 3 refinement decisions table :

1. **ADD `postgres-syntax-full-text-search`** to syntax/ category. tsvector/tsquery/GIN/ts_rank/dictionaries are a top-3-asked PostgreSQL topic and the masterplan has no coverage. Estimated effort : 1 batch slot.

2. **ADD `postgres-impl-listen-notify`** to impl/ category. Real production pattern, has unique gotchas (PgBouncer-transaction-mode incompat, payload size, no replay). Pairs with row-level triggers.

3. **MERGE `postgres-impl-explain-analyze` + `postgres-impl-query-forensics`** into a single `postgres-impl-query-performance-toolkit` skill. They share 70% of context (`pg_stat_statements`, `EXPLAIN ANALYZE BUFFERS`, the planner) and a unified skill avoids duplication and cross-reference loops.

4. **SPLIT `postgres-impl-postgis-fundamentals`** into two : `postgres-impl-postgis-geometry-2d` (planar geometry, ST_* predicates, GiST indexing, SRID 4326 vs projected) and `postgres-impl-postgis-3d-raster` (postgis_sfcgal 3D functions, raster, advanced topology). PostGIS surface is too large for a single < 500-line SKILL.md. Aligns with masterplan §Risks "may SPLIT into geometry vs raster vs 3D".

5. **ADD `postgres-errors-statement-timeouts`** to errors/ category. Statement / lock / idle-in-transaction / idle-session / transaction (v17) timeouts each have specific failure modes and are a top operations question.

6. **ADD `postgres-impl-advisory-locks`** to impl/ category. Currently no skill covers `pg_advisory_lock` patterns despite their ubiquity in cron-at-most-once + distributed-coordination.

7. **MERGE `postgres-syntax-types-domains` into `postgres-core-architecture` references**. The base type system overview belongs with architecture; only enum/composite/domain warrant their own SKILL.md section, which is too thin for a standalone skill.

8. **KEEP scope hard at 35-40 skills**. The masterplan §Risks already warns against creep. Phase 3 should formally reject : pl/pgSQL deep-dive (defer to v1.1), TimescaleDB / Citus / pgRouting, prepared transactions / 2PC, pg_audit, pg_repack as standalone skill, hstore.

9. **ADD a polish-pass requirement to Phase 6** : every skill's `Keywords:` frontmatter line must contain at least one symptom-based phrase (per P-011 discoverability protocol — "slow query", "lock wait", "out of disk", "permission denied", "no pg_hba entry"). The Frappe v3.1.1 lesson applies directly.

10. **LOCK Postgres version coverage at 15, 16, 17**. Drop v14 (out-of-support in skill content even if technically still receiving security patches). All examples must compile against v15+; version annotations for features that arrived later (MERGE = v15, MERGE-RETURNING = v17, etc.).

After Phase 3 refinement, the skill count likely settles at 36-38 (35 base ± 1 to 3 net ADDs after merges), still inside the `groot` package size range. Phase 4 + 5 then proceeds via tmux-orchestration with 3 workers in batches of 3 skills each (12-13 batches).
