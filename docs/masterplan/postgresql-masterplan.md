# Masterplan : PostgreSQL Claude Skill Package

> Status : Phase 1 raw : pre-research
> Generated : 2026-05-19
> Authoritative inventory before Phase 2 deep research. Counts are estimates : refinement happens in Phase 3.

## Scope

- Technology : PostgreSQL (single-tech package)
- Versions : 15 (LTS), 16, 17 (current)
- Languages : SQL, Python (psycopg/psycopg2/asyncpg context), Bash (psql, pg_dump, pg_restore)
- Prefix : `postgres`
- License : MIT
- Naming pattern : `postgres-{category}-{topic}`

## Extension Coverage (in-scope)

- **PostGIS** : 3.4+ (geometry, geography, raster, 3D, spatial index, ST_* surface)
- **pgvector** : 0.7+ (HNSW + IVFFlat, embeddings, similarity search)
- **pg_cron** : scheduled jobs inside the database
- **postgres_fdw** + **file_fdw** : foreign data wrappers
- **pg_partman** : declarative partition automation
- **pg_stat_statements** : query forensics
- **pg_dump** / **pg_restore** : logical backup tooling
- Supabase RLS context : USING vs WITH CHECK, policy ordering, auth.uid()

## Cross-Package Boundaries

PostgreSQL is a foundation technology. Downstream skill packages that lean on it :
- **Supabase** (future) : auth, edge functions, realtime sit on top of PostgreSQL + RLS
- **Cross-Tech-AEC** : PostGIS pairs with QGIS spatial pipelines
- **Symitech** : uses `pg ^8.13` client, depends on PostgreSQL semantics

Companion-skills section will be added in Phase 7 README per P-011.

## Skill Category Strategy

Standard 5 categories : `core`, `syntax`, `impl`, `errors`, `agents`. Schema-archaeology (legacy DB navigation) goes under `impl/` (workflow-driven). Performance-tuning lives in `impl/` (operational workflow), not a separate `perf/` category.

## Identified Topics (raw, pre-research)

Estimated counts assume one skill per topic. Phase 3 will MERGE/SPLIT based on actual API surface and overlap discovered in Phase 2.

### Core (architecture, governance, version matrix) : ~6 skills

- `postgres-core-architecture` : MVCC model, transaction visibility, snapshot isolation, process model, WAL basics
- `postgres-core-api-surface` : SQL surface overview (DDL, DML, DCL, TCL), psql meta-commands, system catalogs map
- `postgres-core-version-matrix` : v15 MERGE, v16 logical-replication-to-standby + role-membership rewrite, v17 incremental backup + streaming I/O + MERGE-RETURNING
- `postgres-core-security-model` : roles vs users, GRANT/REVOKE matrix, predefined roles, ALTER DEFAULT PRIVILEGES, RLS as security layer
- `postgres-core-rls-policies` : USING vs WITH CHECK, PERMISSIVE vs RESTRICTIVE, policy-evaluation order, FORCE ROW LEVEL SECURITY, Supabase auth.uid() pattern
- `postgres-core-schema-design` : naming conventions, multi-schema layout, search_path semantics, schema-as-namespace patterns, public-schema hygiene

### Syntax (SQL surface, query language) : ~8 skills

- `postgres-syntax-dml-ddl` : CREATE/ALTER/DROP grammar, INSERT/UPDATE/DELETE, RETURNING, DEFAULT, GENERATED columns
- `postgres-syntax-upsert-merge` : INSERT...ON CONFLICT (v9.5+), MERGE (v15+), MERGE...RETURNING (v17+), conflict-target rules
- `postgres-syntax-jsonb` : ->, ->>, #>, @>, <@, jsonb_path_query, jsonb_set, JSONB containment, JSONB indexing (GIN jsonb_ops vs jsonb_path_ops)
- `postgres-syntax-window-functions` : OVER, PARTITION BY, frame clauses (ROWS vs RANGE vs GROUPS), named windows, LAG/LEAD/FIRST_VALUE
- `postgres-syntax-cte-recursive` : non-recursive CTE, RECURSIVE CTE, MATERIALIZED vs NOT MATERIALIZED (v12+), data-modifying CTE (INSERT/UPDATE/DELETE in WITH)
- `postgres-syntax-lateral-joins` : LATERAL semantics, correlated subquery alternatives, per-row computed joins, common LATERAL patterns
- `postgres-syntax-arrays-ranges` : array literal + operators, unnest, range types (int4range, tstzrange), range operators, multirange (v14+)
- `postgres-syntax-types-domains` : built-in types, custom types (composite, enum), domain types, type casting rules, ::cast vs CAST()

### Implementation (workflows, ops, integrations) : ~13 skills

- `postgres-impl-indexing-strategy` : B-tree vs GIN vs GiST vs SP-GiST vs BRIN vs Hash, partial index, expression index, multicolumn index ordering, INCLUDE columns
- `postgres-impl-postgis-fundamentals` : geometry vs geography, SRID, spatial indexing (GiST), ST_Intersects/ST_Within/ST_DWithin, raster basics, 3D extensions
- `postgres-impl-pgvector-similarity` : pgvector setup, HNSW vs IVFFlat tradeoffs, dimension limits, cosine vs L2 vs inner product, hybrid search (vector + BM25 / tsvector)
- `postgres-impl-partitioning` : RANGE/LIST/HASH native partitioning, partition pruning, attach/detach, pg_partman automation, partition-wise joins
- `postgres-impl-logical-replication` : publications, subscriptions, slot management, replication identity (default vs FULL vs INDEX), row filters (v15+), column lists (v15+), v16 logical-to-standby
- `postgres-impl-streaming-replication` : primary + hot-standby setup, synchronous_commit modes, replica promotion, replication slots vs WAL archiving, lag monitoring
- `postgres-impl-vacuum-bloat` : autovacuum thresholds, MVCC bloat detection, HOT updates, FILLFACTOR tuning, VACUUM FULL vs pg_repack, freezing + transaction-id wraparound
- `postgres-impl-explain-analyze` : EXPLAIN vs EXPLAIN ANALYZE vs EXPLAIN (ANALYZE, BUFFERS), reading plans (Seq Scan, Index Scan, Bitmap, Nested Loop, Hash Join, Sort), cost vs actual time discrepancies
- `postgres-impl-query-forensics` : pg_stat_statements setup + queries, pg_stat_activity, pg_locks, finding slow queries, query normalization
- `postgres-impl-bulk-loading` : COPY vs INSERT, COPY FROM STDIN, file_fdw, prepared statements, batch sizing, disabling indexes/constraints during load
- `postgres-impl-zero-downtime-migrations` : ALTER TABLE rewrite-rules, CREATE INDEX CONCURRENTLY, REINDEX CONCURRENTLY, ADD COLUMN with default, NOT NULL via NOT VALID + VALIDATE, backfill chunked patterns
- `postgres-impl-backup-restore` : pg_dump (plain/custom/directory/tar), pg_restore parallel jobs, base backup + WAL archiving (PITR), v17 incremental backup, logical vs physical backup choice
- `postgres-impl-schema-archaeology` : information_schema vs pg_catalog, FK-graph navigation queries, table-size + index-size queries, finding unused indexes, identifying orphan rows, system catalog cheatsheet

### Errors (failure patterns, debugging) : ~5 skills

- `postgres-errors-deadlocks` : deadlock detection, lock-cycle analysis, advisory locks, NOWAIT/SKIP LOCKED, retry-on-40P01 pattern
- `postgres-errors-serialization` : SERIALIZABLE isolation, 40001 serialization_failure, retry pattern, READ COMMITTED vs REPEATABLE READ vs SERIALIZABLE tradeoffs
- `postgres-errors-constraint-violations` : 23505 unique_violation, 23503 foreign_key_violation, 23502 not_null_violation, 23514 check_violation, ON CONFLICT DO UPDATE root-cause patterns
- `postgres-errors-connection-auth` : pg_hba.conf rules, SSL/TLS errors, "password authentication failed", "no pg_hba.conf entry for host", peer vs md5 vs scram-sha-256
- `postgres-errors-replication-lag` : lag detection queries, slot bloat, "could not start WAL streaming", subscription stuck, recovery patterns

### Agents (orchestration, code review) : ~3 skills

- `postgres-agents-query-reviewer` : SQL quality validator (cross-references syntax + impl skills), index-usage check, anti-pattern detection
- `postgres-agents-migration-reviewer` : zero-downtime check, locking-impact analyzer, breaking-change detection
- `postgres-agents-schema-reviewer` : naming + normalization + RLS-coverage + index-redundancy check

## Estimated Skill Count

| Category | Estimated |
|----------|-----------|
| core | 6 |
| syntax | 8 |
| impl | 13 |
| errors | 5 |
| agents | 3 |
| **Total** | **35** |

Pkg-size estimate : `groot` (30-60). Phase 3 may consolidate to ~28-32 after MERGE decisions emerge from research.

## Source Plan (Phase 2 input)

WebFetch targets (single source of truth, locked at Phase 2 start) :

- `https://www.postgresql.org/docs/17/index.html` (current, default)
- `https://www.postgresql.org/docs/16/index.html`
- `https://www.postgresql.org/docs/15/index.html`
- `https://www.postgresql.org/docs/release/` (release notes for version matrix)
- `https://postgis.net/documentation/` (latest = 3.4)
- `https://github.com/pgvector/pgvector` (README + docs)
- `https://supabase.com/docs/guides/database/postgres/row-level-security` (RLS context)
- `https://supabase.com/docs/guides/auth/row-level-security` (RLS in Supabase)
- `https://github.com/citusdata/pg_cron` (pg_cron)
- `https://github.com/pgpartman/pg_partman` (pg_partman)
- `https://wiki.postgresql.org/wiki/Performance_Optimization` (curated wiki)

SOURCES.md will be populated with Last-Verified=2026-05-19 by Phase 2 research-agent.

## Cross-Tech Notes

- **Supabase package (future)** : will depend on `postgres-core-rls-policies`, `postgres-syntax-jsonb`, `postgres-impl-postgis-fundamentals`, `postgres-impl-pgvector-similarity`. Companion-link in Phase 7.
- **QGIS package (existing)** : pairs with `postgres-impl-postgis-fundamentals`. Cross-reference in PostGIS skill references/.
- **Symitech (private)** : uses node-postgres against PG. No skill produced here, but reviewers reference these skills.

## Risks (raw)

- **Surface area** : PostgreSQL is huge. Risk = scope creep into pl/pgSQL, FTS, full text search, pub/sub corner cases. Phase 3 must enforce 35-skill ceiling unless research surfaces critical gap.
- **Version drift** : v17 dropped 2024-09-26. Skills must annotate version applicability per pattern (e.g. MERGE-RETURNING is v17 only).
- **PostGIS sub-package size** : single skill may overflow ; Phase 3 may SPLIT into geometry vs raster vs 3D.
- **pgvector velocity** : pgvector evolves fast (HNSW added in 0.5, sparse vectors 0.7). Phase 2 must lock the version studied.
- **Extension ecosystem** : ignoring TimescaleDB / Citus / pgRouting consciously (out of scope for v1.0.0). Can be added in v1.1+.

## Next : Phase 2 Deep Research

Dispatch single opus research-agent. Output : `docs/research/vooronderzoek-postgresql.md` (>=2000 words), updated SOURCES.md, fragments per topic-cluster in `docs/research/fragments/`.

After Phase 2 :
- Phase 3 refinement decisions tabel (target : >=1 MERGE/DROP/SPLIT)
- Phase 3 user-checkpoint on batch plan
- Phase 4+5 via tmux-orchestration (3 workers, file-scope per batch)
