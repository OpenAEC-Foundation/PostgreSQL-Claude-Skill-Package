# Masterplan : PostgreSQL Claude Skill Package

> Status : Phase 3 refined : executable
> Generated : 2026-05-19 (raw) → Refined : 2026-05-19 (post-vooronderzoek)
> Total skills : **38** across 5 categories
> Batches : **13** (3 workers parallel, file-scope per batch)

## Scope

- Technology : PostgreSQL (single-tech package)
- Versions : 15 (LTS), 16, 17 (current). **v14 dropped** per Phase 3 D-LOCK-VERS.
- Languages : SQL, Python (psycopg/psycopg2/asyncpg context), Bash (psql, pg_dump, pg_restore)
- Prefix : `postgres`
- License : MIT
- Naming pattern : `postgres-{category}-{topic}`

## Extension Coverage (in-scope, locked)

- **PostGIS** : 3.4+ (split across 2 skills : 2D geometry + 3D/raster)
- **pgvector** : 0.7+ (HNSW + IVFFlat, embeddings, similarity search)
- **pg_cron** : scheduled jobs inside the database (referenced inside impl-listen-notify + impl-advisory-locks anti-patterns)
- **postgres_fdw** + **file_fdw** : foreign data wrappers (covered inside impl-bulk-loading per D-FDW-MERGE)
- **pg_partman** : declarative partition automation (covered inside impl-partitioning)
- **pg_stat_statements** : query forensics (folded into impl-query-performance-toolkit per D-MERGE-PERF)
- **pg_dump** / **pg_restore** : logical backup tooling
- Supabase RLS context : USING vs WITH CHECK, policy ordering, auth.uid(), auth.jwt()

## Out of Scope (formally rejected, v1.0.0)

Per Phase 2 §22.8 + D-REJECT-EXT :

- pl/pgSQL deep-dive (snippets allowed inline where needed for RLS / triggers, no dedicated skill)
- TimescaleDB / Citus / pgRouting (defer to dedicated v1.x extension packages)
- Prepared transactions / 2PC (`PREPARE TRANSACTION`)
- pg_audit (defer to security-focused package)
- pg_repack (mentioned inside impl-vacuum-bloat anti-patterns only)
- hstore (legacy ; JSONB supersedes)

## Refinement Decisions

| ID | Decision | Reden | Bron |
|----|----------|-------|------|
| D-MERGE-PERF | MERGE `postgres-impl-explain-analyze` + `postgres-impl-query-forensics` → single `postgres-impl-query-performance-toolkit` | 70% context overlap (EXPLAIN, pg_stat_statements, planner) ; merge avoids cross-reference loops | vooronderzoek §22.3 |
| D-SPLIT-POSTGIS | SPLIT `postgres-impl-postgis-fundamentals` → `postgres-impl-postgis-geometry-2d` + `postgres-impl-postgis-3d-raster` | PostGIS surface too large for one <500-line SKILL.md ; geometry-2d covers 80% of real-world use, 3d-raster covers SFCGAL + raster | vooronderzoek §22.4 + masterplan §Risks |
| D-DROP-TYPES-DOMAINS | DROP `postgres-syntax-types-domains` as standalone skill ; absorb material into `postgres-core-architecture` references/type-system.md | Topic is too thin for standalone ; type system overview belongs with architecture | vooronderzoek §22.7 |
| D-ADD-FTS | ADD `postgres-syntax-full-text-search` (tsvector/tsquery/GIN/ts_rank/dictionaries) | Top-3-asked PG topic, masterplan had zero coverage | vooronderzoek §22.1 |
| D-ADD-LISTEN | ADD `postgres-impl-listen-notify` (LISTEN/NOTIFY, pg_notify, PgBouncer-transaction-mode incompat, payload size limit) | Production pattern with unique gotchas, no current coverage | vooronderzoek §22.2 |
| D-ADD-ADV-LOCKS | ADD `postgres-impl-advisory-locks` (pg_advisory_lock, session vs xact-level, try_*) | Distributed-coordination pattern not covered by deadlocks skill | vooronderzoek §22.6 |
| D-ADD-TIMEOUTS | ADD `postgres-errors-statement-timeouts` (statement_timeout, lock_timeout, idle_in_transaction_session_timeout, idle_session_timeout v14+, transaction_timeout v17+) | Top operations question, currently absent from errors/ | vooronderzoek §22.5 |
| D-LOCK-VERS | LOCK supported versions to 15, 16, 17 ; drop v14 from coverage | v14 receives security-only patches ; aligns with "current N+2" PG community policy | vooronderzoek §22.10 |
| D-KEEP-CEILING | KEEP scope ceiling at 38-40 skills | masterplan §Risks warns against creep ; deferred topics catalogued for v1.1 | vooronderzoek §22.8 |
| D-FDW-MERGE | FDW (postgres_fdw + file_fdw) covered inside `postgres-impl-bulk-loading` references/ ; no standalone skill | FDW write-back niche ; cross-DB-join pattern best taught with bulk-loading | vooronderzoek §21 PROPOSE-DEFER |
| D-KEYWORDS-P011 | Every SKILL.md `Keywords:` line MUST contain >=1 symptom-based phrase | P-011 + Frappe v3.1.1 lesson : "slow page" matches user prompts that "performance optimization" misses | vooronderzoek §22.9 |
| D-REJECT-EXT | Formally reject pl/pgSQL standalone, TimescaleDB, Citus, pgRouting, 2PC, pg_audit, hstore for v1.0.0 | Scope discipline ; each is its own package | vooronderzoek §22.8 |

These decisions are recorded into DECISIONS.md as D-008 through D-019 by Phase 3 commit.

## Final Skill Inventory

### Core (5 skills)

1. `postgres-core-architecture` : MVCC, transaction visibility, snapshot isolation, process model (postmaster + backend + auxiliary), shared buffers, WAL, visibility map, hint bits. References: type-system.md (absorbed from dropped types-domains skill).
2. `postgres-core-api-surface` : SQL surface overview (DDL, DML, DCL, TCL), psql meta-commands, system catalogs map (pg_catalog vs information_schema).
3. `postgres-core-version-matrix` : v15 MERGE + security_invoker views + row filters ; v16 logical-rep-from-standby + role-membership rewrite + COPY DEFAULT ; v17 incremental backup + MERGE-RETURNING + JSON_TABLE + COPY ON_ERROR + transaction_timeout + pg_createsubscriber.
4. `postgres-core-security-model` : roles vs users, GRANT/REVOKE matrix, predefined roles (pg_read_all_data, pg_write_all_data, pg_monitor, pg_maintain v17), ALTER DEFAULT PRIVILEGES, RLS as security layer (overview only, deep-dive in rls-policies).
5. `postgres-core-rls-policies` : USING vs WITH CHECK semantics, PERMISSIVE vs RESTRICTIVE, policy-evaluation order, FORCE ROW LEVEL SECURITY, BYPASSRLS role attribute, Supabase auth.uid() + auth.jwt() patterns.
6. `postgres-core-schema-design` : naming conventions (snake_case, plural tables, IDENTITY not serial), multi-schema layout, search_path semantics + injection risks, schema-as-namespace patterns, public-schema hygiene (v15 default lockdown).

### Syntax (8 skills)

7. `postgres-syntax-dml-ddl` : CREATE/ALTER/DROP grammar, INSERT/UPDATE/DELETE, RETURNING, DEFAULT, GENERATED columns (STORED v12+), identity columns vs serial, transactional DDL.
8. `postgres-syntax-upsert-merge` : INSERT...ON CONFLICT (v9.5+), MERGE (v15+), MERGE...RETURNING (v17+), conflict-target rules, EXCLUDED pseudo-table, DO NOTHING vs DO UPDATE.
9. `postgres-syntax-jsonb` : ->, ->>, #>, @>, <@, ?, ?&, ?|, jsonb_path_query, jsonb_path_match (v12+), JSON_TABLE (v17+), jsonb_set, JSONB containment, GIN jsonb_ops vs jsonb_path_ops tradeoffs.
10. `postgres-syntax-window-functions` : OVER, PARTITION BY, frame clauses (ROWS vs RANGE vs GROUPS), named windows, LAG/LEAD/FIRST_VALUE/NTH_VALUE/NTILE, window vs aggregate decision tree.
11. `postgres-syntax-cte-recursive` : non-recursive CTE, RECURSIVE CTE, MATERIALIZED vs NOT MATERIALIZED (v12+), data-modifying CTE (INSERT/UPDATE/DELETE in WITH), CTE optimization fence pre/post-v12.
12. `postgres-syntax-lateral-joins` : LATERAL semantics, correlated subquery alternatives, per-row computed joins, top-N-per-group pattern, LATERAL vs scalar subquery decision tree.
13. `postgres-syntax-arrays-ranges` : array literal + operators (= ANY, @>, &&), unnest + ordinality, range types (int4range, tstzrange, daterange), range operators (-|-, &<, &>), multirange (v14+), range exclusion constraints with GiST.
14. `postgres-syntax-full-text-search` : tsvector + tsquery, to_tsvector, plainto_tsquery vs phraseto_tsquery vs websearch_to_tsquery, GIN/GiST index choice, ts_rank + ts_rank_cd, custom dictionaries, language config, FTS vs trigram (pg_trgm).

### Implementation (15 skills)

15. `postgres-impl-indexing-strategy` : B-tree vs GIN vs GiST vs SP-GiST vs BRIN vs Hash decision tree, partial index, expression index, multicolumn index column-ordering, INCLUDE columns (v11+), covering index, opclass selection, CREATE INDEX CONCURRENTLY.
16. `postgres-impl-postgis-geometry-2d` : geometry vs geography, SRID semantics (4326 vs 3857 vs projected), GiST spatial index, ST_Intersects/ST_Within/ST_Contains/ST_DWithin/ST_Distance, ST_Buffer, ST_Transform, ST_MakeEnvelope, ST_Cluster*.
17. `postgres-impl-postgis-3d-raster` : ST_3D* predicate functions, postgis_sfcgal for 3D ops, raster type + ST_Raster, raster vs vector decision, postgis_topology overview.
18. `postgres-impl-pgvector-similarity` : vector + halfvec + sparsevec + bit types, ivfflat vs hnsw index tradeoffs, opclass (vector_l2_ops, vector_ip_ops, vector_cosine_ops), distance operators (<->, <=>, <#>, <+>), dimension limits (16000 ivfflat / 2000 hnsw), hybrid search (vector + tsvector).
19. `postgres-impl-partitioning` : RANGE/LIST/HASH native partitioning, partition pruning, partition-wise join (v11+), ATTACH/DETACH CONCURRENTLY (v14+), default partition, pg_partman automation patterns, sub-partitioning.
20. `postgres-impl-logical-replication` : publications, subscriptions, slot management, replication identity (DEFAULT/FULL/INDEX), row filters (v15+), column lists (v15+), logical-from-standby (v16+), bidirectional (v16+), pg_createsubscriber (v17+), DDL change handling.
21. `postgres-impl-streaming-replication` : primary + hot-standby setup, synchronous_commit modes (off/local/remote_write/on/remote_apply), replica promotion, replication slots vs WAL archiving, pg_basebackup, lag monitoring queries.
22. `postgres-impl-vacuum-bloat` : autovacuum thresholds (vacuum_scale_factor, analyze_scale_factor), MVCC bloat detection queries, HOT updates, FILLFACTOR tuning, VACUUM FULL vs pg_repack tradeoffs, freezing + transaction-ID wraparound + multixact freezing.
23. `postgres-impl-query-performance-toolkit` : EXPLAIN vs EXPLAIN ANALYZE vs (ANALYZE, BUFFERS), reading plans (Seq/Index/Bitmap/Nested-Loop/Hash/Merge/Sort/Aggregate/Memoize v14+), cost vs actual time discrepancy, pg_stat_statements setup + queries, pg_stat_activity, pg_locks, extended statistics (CREATE STATISTICS).
24. `postgres-impl-bulk-loading` : COPY (FROM/TO/FROM STDIN), COPY format (CSV/BINARY/TEXT), COPY FREEZE (v14+), v17 ON_ERROR ignore + HEADER MATCH, file_fdw, postgres_fdw cross-DB joins, prepared statements, batch sizing, drop-indexes-during-load pattern, unlogged tables.
25. `postgres-impl-zero-downtime-migrations` : ALTER TABLE rewrite-rules (which need full rewrite vs metadata-only), CREATE INDEX CONCURRENTLY, REINDEX CONCURRENTLY (v12+), ADD COLUMN with default no-rewrite (v11+), NOT NULL via NOT VALID + VALIDATE, backfill chunked patterns, lock_timeout safety, atomic multi-statement DDL.
26. `postgres-impl-backup-restore` : pg_dump (plain/custom/directory/tar), pg_dump --jobs parallel (directory only), pg_restore --jobs parallel, pg_dumpall (cluster-wide), base backup + WAL archiving for PITR, pg_basebackup, **v17 incremental backup** (summarize_wal=on + --incremental + pg_combinebackup), logical vs physical backup decision tree.
27. `postgres-impl-schema-archaeology` : information_schema vs pg_catalog, FK-graph navigation queries, table-size + index-size queries (pg_relation_size + pg_total_relation_size), unused index detection (pg_stat_user_indexes), orphan row queries, sequence-vs-IDENTITY audit, dependency graph (pg_depend).
28. `postgres-impl-listen-notify` : LISTEN channel / NOTIFY channel, 'payload' + pg_notify(channel, payload), session-bound semantics, **PgBouncer transaction-mode incompatibility**, 8000-byte payload limit, no-replay limitation, trigger-based change-notification pattern.
29. `postgres-impl-advisory-locks` : pg_advisory_lock vs pg_advisory_xact_lock, pg_try_advisory_lock, session-level vs transaction-level, key-namespacing pattern, cron-at-most-once pattern, queue patterns with SKIP LOCKED, leak detection.

### Errors (6 skills)

30. `postgres-errors-deadlocks` : deadlock detection, lock-cycle analysis, advisory locks, NOWAIT/SKIP LOCKED, retry-on-40P01 pattern, log_lock_waits diagnostic.
31. `postgres-errors-serialization` : SERIALIZABLE isolation, 40001 serialization_failure, retry pattern, READ COMMITTED vs REPEATABLE READ vs SERIALIZABLE decision tree, SSI predicate locks.
32. `postgres-errors-constraint-violations` : 23505 unique_violation, 23503 foreign_key_violation, 23502 not_null_violation, 23514 check_violation, 23P01 exclusion_violation, ON CONFLICT DO UPDATE root-cause patterns, deferrable constraints.
33. `postgres-errors-connection-auth` : pg_hba.conf rules, SSL/TLS errors, "password authentication failed", "no pg_hba.conf entry for host", peer vs md5 vs scram-sha-256 vs cert vs trust, password verifier vs raw password.
34. `postgres-errors-replication-lag` : lag detection queries (pg_stat_replication), slot bloat (pg_replication_slots), "could not start WAL streaming", subscription stuck patterns, max_slot_wal_keep_size tuning, recovery procedures.
35. `postgres-errors-statement-timeouts` : statement_timeout, lock_timeout, idle_in_transaction_session_timeout, idle_session_timeout (v14+), transaction_timeout (v17+), SQLSTATE 57014 query_canceled, 25P03 idle_in_transaction_session_timeout error mapping, retry vs fail-fast decision tree.

### Agents (3 skills)

36. `postgres-agents-query-reviewer` : SQL quality validator. Reviews queries for index-usage (cross-ref postgres-impl-indexing-strategy), SELECT *, implicit casts, missing WHERE on UPDATE/DELETE, GIN opclass-mismatch (cross-ref postgres-syntax-jsonb), N+1 patterns vs JOIN, EXPLAIN-plan inspection (cross-ref postgres-impl-query-performance-toolkit).
37. `postgres-agents-migration-reviewer` : Migration reviewer. Checks zero-downtime compliance (cross-ref postgres-impl-zero-downtime-migrations), locking-impact analysis, breaking-change detection (DROP COLUMN, type changes), CONCURRENTLY enforcement, NOT VALID + VALIDATE pattern.
38. `postgres-agents-schema-reviewer` : Schema reviewer. Checks naming conventions, normalization, RLS-coverage (cross-ref postgres-core-rls-policies), index-redundancy (cross-ref postgres-impl-indexing-strategy + postgres-impl-schema-archaeology), FK coverage, IDENTITY vs serial.

## Skill Count by Category

| Category | Count |
|----------|-------|
| core | 6 |
| syntax | 8 |
| impl | 15 |
| errors | 6 |
| agents | 3 |
| **Total** | **38** |

Note : core has 6 entries but D-DROP-TYPES-DOMAINS absorbs material into core-architecture references/, so the SKILL.md count for core remains 6.

## Execution Plan : Batches

13 batches × 3 workers parallel. File-scope per worker per batch is non-overlapping. Dependency chain : core → syntax → impl → errors → agents.

| Batch | Skills (3 unless noted) | Dep | Worker Allocation |
|-------|------------------------|-----|-------------------|
| B1 | core-architecture, core-api-surface, core-version-matrix | none | w1=arch, w2=api, w3=version |
| B2 | core-security-model, core-rls-policies, core-schema-design | B1 | w1=security, w2=rls, w3=schema |
| B3 | syntax-dml-ddl, syntax-upsert-merge, syntax-jsonb | B1 | w1=dml-ddl, w2=upsert, w3=jsonb |
| B4 | syntax-window-functions, syntax-cte-recursive, syntax-lateral-joins | B3 | w1=window, w2=cte, w3=lateral |
| B5 | syntax-arrays-ranges, syntax-full-text-search, impl-indexing-strategy | B3 | w1=arrays, w2=fts, w3=indexing |
| B6 | impl-postgis-geometry-2d, impl-postgis-3d-raster, impl-pgvector-similarity | B5 | w1=postgis-2d, w2=postgis-3d, w3=pgvector |
| B7 | impl-partitioning, impl-logical-replication, impl-streaming-replication | B5 | w1=partition, w2=logical-rep, w3=stream-rep |
| B8 | impl-vacuum-bloat, impl-query-performance-toolkit, impl-bulk-loading | B5 | w1=vacuum, w2=qpt, w3=bulk |
| B9 | impl-zero-downtime-migrations, impl-backup-restore, impl-schema-archaeology | B5 + B7 | w1=zdm, w2=backup, w3=archaeology |
| B10 | impl-listen-notify, impl-advisory-locks, errors-deadlocks | B5 | w1=listen, w2=advisory, w3=deadlocks |
| B11 | errors-serialization, errors-constraint-violations, errors-connection-auth | B5 + core | w1=serial, w2=constraint, w3=conn-auth |
| B12 | errors-replication-lag, errors-statement-timeouts, agents-query-reviewer | B7 | w1=rep-lag, w2=timeouts, w3=query-rev |
| B13 | agents-migration-reviewer, agents-schema-reviewer (2 skills, w3 idle) | ALL | w1=mig-rev, w2=schema-rev, w3=idle |

Estimated duration : 15-25 min per batch (including topic-research + worker write + QG). Total ~5h with no stalls.

## Agent Prompt Template (used for every skill)

Every skill block below uses this template. Worker pulls scope bullets + research references from the skill-specific section.

```
Workspace : /home/freek/GitHub/PostgreSQL-Claude-Skill-Package/
Output dir : skills/source/postgres-{cat}/postgres-{cat}-{topic}/
Files to create :
  - SKILL.md (max 500 lines)
  - references/methods.md (API surface + parameter tables)
  - references/examples.md (working code samples, version-annotated)
  - references/anti-patterns.md (anti-patterns + why they fail + fix-pattern)

Research input :
  - docs/research/vooronderzoek-postgresql.md : sections [<list>]
  - docs/research/topic-research/postgres-{cat}-{topic}-research.md (Phase 4, in-process)

SKILL.md YAML frontmatter :
  name: postgres-{cat}-{topic}
  description: >
    Use when <trigger scenario>.
    Prevents <anti-pattern>.
    Covers <key topics>.
    Keywords: <technical>, <symptom-based>, <plain-language>
  license: MIT
  compatibility: "Designed for Claude Code. Requires PostgreSQL 15, 16, or 17."
  metadata:
    author: OpenAEC-Foundation
    version: "1.0"

Scope bullets : <see per-skill section>

Quality rules :
  - English-only, deterministic (ALWAYS X / NEVER Y, no "you might want to")
  - Section headings use `:` (NEVER em-dash)
  - Every code example WebFetch-verified against SOURCES.md URLs
  - Version annotations per pattern (e.g. "v15+ : MERGE")
  - Anti-patterns reference real SQLSTATE codes where applicable
  - Description folded scalar `>` (NEVER quoted string)
  - Keywords MUST include >=1 symptom-based phrase (per D-KEYWORDS-P011)
  - 3 reference files mandatory (P-005)
  - No README.md inside skill folder (L-010 QGIS)

Quality gate (worker self-check) :
  - node /home/freek/GitHub/Skill-Package-Workflow-Template/scripts/validate-frontmatter.js <skill-dir> exit 0
  - node /home/freek/GitHub/Skill-Package-Workflow-Template/scripts/validate-language.js <skill-dir> exit 0
  - node /home/freek/GitHub/Skill-Package-Workflow-Template/scripts/validate-line-count.js <skill-dir> exit 0
  - wc -l SKILL.md returns < 500
  - All 3 reference files present + non-empty

Commit per skill : `feat(skill): postgres-{cat}-{topic}`
```

## Per-Skill Scope (worker-bundle inputs)

Each entry lists the scope bullets and vooronderzoek section references that the worker bundle MUST include verbatim.

### B1 : Foundation core (3)

**postgres-core-architecture** (worker-1)
- Research §1 (Architecture + Runtime Model)
- Scope : MVCC tuple visibility, snapshot isolation semantics, process model (postmaster + per-connection backend + autovacuum launcher + walwriter + checkpointer), shared_buffers, WAL durability chain, visibility map, hint bits, free space map, transactional DDL guarantee
- References/type-system.md : built-in types overview (numeric, text, date/time, boolean, uuid, network, range, array, composite, enum, domain) — absorbed per D-DROP-TYPES-DOMAINS

**postgres-core-api-surface** (worker-2)
- Research §2 (Full SQL Surface)
- Scope : DDL grammar (CREATE/ALTER/DROP), DML grammar (INSERT/UPDATE/DELETE/SELECT/MERGE/UPSERT), DCL (GRANT/REVOKE), TCL (BEGIN/COMMIT/ROLLBACK/SAVEPOINT), psql meta-commands (\d, \dt, \df, \dn, \du, \l, \timing, \watch), pg_catalog vs information_schema decision tree

**postgres-core-version-matrix** (worker-3)
- Research §20 (Version Matrix)
- Scope : per-version feature delta table v15 (MERGE, security_invoker views, row filters, column lists, public schema lockdown), v16 (logical-from-standby, bidirectional, role-membership rewrite, COPY DEFAULT, pg_dump --filter), v17 (incremental backup, streaming I/O, MERGE-RETURNING, JSON_TABLE, COPY ON_ERROR, transaction_timeout, pg_createsubscriber, COPY FORCE_NULL/FORCE_NOT_NULL all)

### B2 : Security + governance core (3)

**postgres-core-security-model** (worker-1)
- Research §13 (Security Model)
- Scope : roles vs users, role attributes (LOGIN/NOLOGIN/SUPERUSER/REPLICATION/BYPASSRLS/CREATEDB/CREATEROLE/INHERIT), GRANT/REVOKE matrix (database/schema/table/column/sequence/function), ALTER DEFAULT PRIVILEGES, predefined roles (pg_read_all_data, pg_write_all_data, pg_monitor, pg_maintain v17), role membership semantics post-v16

**postgres-core-rls-policies** (worker-2)
- Research §12 (Row-Level Security)
- Scope : ENABLE/FORCE ROW LEVEL SECURITY semantics, CREATE POLICY syntax, USING vs WITH CHECK (read vs write), PERMISSIVE vs RESTRICTIVE, policy evaluation order (per-command + per-role), BYPASSRLS, Supabase pattern (auth.uid()::uuid, auth.jwt() ->> 'role'), policy per role decomposition

**postgres-core-schema-design** (worker-3)
- Research §13 + §16 (search_path injection)
- Scope : naming conventions (snake_case, singular vs plural tables, IDENTITY columns vs SERIAL), schema-as-namespace patterns, search_path semantics + SECURITY DEFINER injection risks, public schema lockdown (v15 default), multi-tenant via schema vs RLS decision tree

### B3 : Core SQL syntax (3)

**postgres-syntax-dml-ddl** (worker-1)
- Research §2 + §16
- Scope : CREATE TABLE grammar, IDENTITY columns (v10+) vs serial deprecation, GENERATED ALWAYS AS STORED (v12+), RETURNING clause, DEFAULT semantics, ALTER TABLE rewrite-rules summary (deep-dive in zero-downtime-migrations), transactional DDL examples

**postgres-syntax-upsert-merge** (worker-2)
- Research §2 (UPSERT, MERGE)
- Scope : INSERT...ON CONFLICT target-rules (column list, constraint name), DO NOTHING vs DO UPDATE SET, EXCLUDED pseudo-table, MERGE statement (v15+) syntax (WHEN MATCHED/NOT MATCHED), MERGE-RETURNING (v17+), upsert vs merge decision tree, anti-pattern : MERGE non-deterministic source

**postgres-syntax-jsonb** (worker-3)
- Research §3 (Type System + JSON/JSONB)
- Scope : json vs jsonb storage, operators (->, ->>, #>, #>>, @>, <@, ?, ?&, ?|, ||, -), jsonb_set, jsonb_path_query + jsonpath grammar, jsonb_path_match (v12+), JSON_TABLE (v17+), GIN jsonb_ops (default, all keys+values) vs jsonb_path_ops (containment-only, smaller), JSONB containment index pattern

### B4 : Query features syntax (3)

**postgres-syntax-window-functions** (worker-1)
- Research §5 (Query Features)
- Scope : OVER clause, PARTITION BY, ORDER BY inside OVER, frame clauses (ROWS BETWEEN ... AND ..., RANGE, GROUPS), named windows (WINDOW w AS), LAG/LEAD/FIRST_VALUE/LAST_VALUE/NTH_VALUE/NTILE/RANK/DENSE_RANK/ROW_NUMBER/PERCENT_RANK/CUME_DIST, window vs aggregate decision tree (anti-pattern : window when GROUP BY suffices)

**postgres-syntax-cte-recursive** (worker-2)
- Research §5
- Scope : non-recursive CTE (WITH ... AS ...), RECURSIVE CTE (WITH RECURSIVE base UNION ALL recur), MATERIALIZED vs NOT MATERIALIZED (v12+ default-NOT for inlineable single-ref CTEs), data-modifying CTE (INSERT/UPDATE/DELETE inside WITH with RETURNING), v12 optimization fence change, classic patterns : tree-walk, graph traversal, generated series

**postgres-syntax-lateral-joins** (worker-3)
- Research §5
- Scope : LATERAL semantics (per-row dynamic subquery), correlated subquery alternatives, top-N-per-group pattern (LATERAL + LIMIT N), per-row computed joins (e.g. JSONB array unnest), LATERAL vs scalar subquery decision tree, anti-pattern : LATERAL where simple JOIN suffices

### B5 : Syntax tail + indexing kickoff (3)

**postgres-syntax-arrays-ranges** (worker-1)
- Research §5
- Scope : ARRAY literal, ARRAY[1,2,3], = ANY/= ALL, @> containment, && overlap, unnest, unnest WITH ORDINALITY, generate_series, range types (int4range, numrange, tstzrange, daterange), range operators (-|-, &<, &>, <<, >>, *, +), multirange (v14+), exclusion constraint with GiST + && for booking systems

**postgres-syntax-full-text-search** (worker-2)
- Research §21 PROPOSE-ADD + WebFetch postgresql.org/docs/17/textsearch.html
- Scope : tsvector + tsquery types, to_tsvector('english', text), plainto_tsquery vs phraseto_tsquery vs websearch_to_tsquery vs to_tsquery, GIN vs GiST index for FTS (GIN default = faster query, slower update), ts_rank + ts_rank_cd, custom dictionaries, language configurations, FTS vs pg_trgm (trigram similarity)

**postgres-impl-indexing-strategy** (worker-3)
- Research §4 (Indexing Strategy)
- Scope : decision tree B-tree (default) vs GIN (JSONB, array, FTS) vs GiST (geometry, range exclusion, FTS) vs SP-GiST (non-balanced data, phone numbers, IP ranges) vs BRIN (very large, naturally-ordered tables) vs Hash (exact equality, replicated since v10), partial index, expression (function-based) index, multicolumn column-ordering rule, INCLUDE columns (v11+ covering index), opclass selection, CREATE INDEX CONCURRENTLY safety

### B6 : Spatial + vector impl (3)

**postgres-impl-postgis-geometry-2d** (worker-1)
- Research §10 + WebFetch postgis.net/docs/manual-3.4/
- Scope : PostGIS install (CREATE EXTENSION postgis), geometry vs geography (planar vs spherical), SRID semantics (4326 lat/lon, 3857 web-mercator, projected meter-based), GiST spatial index syntax, ST_Intersects vs ST_Contains vs ST_Within vs ST_DWithin vs ST_Distance, ST_Buffer, ST_Transform, ST_MakeEnvelope, ST_ClusterDBSCAN, anti-pattern : ST_Distance in WHERE without ST_DWithin

**postgres-impl-postgis-3d-raster** (worker-2)
- Research §10 (3D + raster section)
- Scope : postgis_sfcgal extension (CREATE EXTENSION postgis_sfcgal), 3D ST_3DDistance / ST_3DIntersects / ST_3DClosestPoint, ST_Extrude, raster type (CREATE EXTENSION postgis_raster), ST_AsRaster, ST_Value, raster vs vector decision tree, postgis_topology overview

**postgres-impl-pgvector-similarity** (worker-3)
- Research §11 + github.com/pgvector/pgvector
- Scope : install (CREATE EXTENSION vector), vector + halfvec + sparsevec + bit types, ivfflat vs hnsw decision tree (build-time vs query-time vs accuracy), opclasses (vector_l2_ops, vector_ip_ops, vector_cosine_ops), distance operators (<-> L2, <=> cosine, <#> inner-product, <+> L1 v0.7+), dimension limits (16000 ivfflat / 2000 hnsw), hybrid search (vector + tsvector via UNION/UNION ALL), reindex on dimension change

### B7 : Partition + replication impl (3)

**postgres-impl-partitioning** (worker-1)
- Research §8
- Scope : RANGE vs LIST vs HASH partitioning, partition pruning (constraint-exclusion auto in v11+, RUNTIME pruning v11+), partition-wise join + aggregate (v11+), ATTACH PARTITION / DETACH PARTITION CONCURRENTLY (v14+), default partition, pg_partman setup (run_maintenance_proc), sub-partitioning, partition key constraints

**postgres-impl-logical-replication** (worker-2)
- Research §9
- Scope : CREATE PUBLICATION + ALTER PUBLICATION, CREATE SUBSCRIPTION + slot creation, REPLICA IDENTITY (DEFAULT/FULL/INDEX, FULL = perf cost), row filters (v15+ WHERE clause), column lists (v15+), logical-from-standby (v16+), bidirectional (v16+ origin-filter), pg_createsubscriber (v17+ physical-to-logical conversion), DDL not replicated, conflict resolution

**postgres-impl-streaming-replication** (worker-3)
- Research §9
- Scope : primary_conninfo, pg_basebackup --pgdata, hot_standby = on, synchronous_commit modes (off/local/remote_write/on/remote_apply tradeoffs), synchronous_standby_names, replication slots (primary_slot_name) vs WAL archiving (restore_command), pg_promote, lag monitoring (pg_stat_replication + pg_replication_slots), max_slot_wal_keep_size safeguard

### B8 : Vacuum + perf + bulk impl (3)

**postgres-impl-vacuum-bloat** (worker-1)
- Research §7
- Scope : autovacuum thresholds (autovacuum_vacuum_scale_factor 0.2 default, autovacuum_analyze_scale_factor 0.1), MVCC dead-tuple semantics, bloat detection (pg_stat_user_tables.n_dead_tup vs n_live_tup), HOT updates (FILLFACTOR < 100 + no indexed column update), VACUUM FULL exclusive-lock tradeoff, pg_repack alternative, freezing (vacuum_freeze_min_age, autovacuum_freeze_max_age), transaction-ID wraparound prevention, multixact wraparound

**postgres-impl-query-performance-toolkit** (worker-2)
- Research §6 + §7 (merged per D-MERGE-PERF)
- Scope : EXPLAIN vs EXPLAIN ANALYZE vs EXPLAIN (ANALYZE, BUFFERS, VERBOSE, COSTS, TIMING), reading plan nodes (Seq Scan, Index Scan, Index-Only Scan, Bitmap Index Scan + Bitmap Heap Scan, Nested Loop, Hash Join, Merge Join, Sort, Aggregate, Memoize v14+, Materialize), cost-vs-actual-time discrepancy detection (statistics stale), CREATE EXTENSION pg_stat_statements + queries (top by total_exec_time, top by mean_exec_time, top by calls), pg_stat_activity (active queries, wait events), pg_locks join, CREATE STATISTICS for multi-column correlation, query plan stability

**postgres-impl-bulk-loading** (worker-3)
- Research §15 + §18 (FDW per D-FDW-MERGE)
- Scope : COPY FROM/TO/FROM STDIN, COPY format (CSV/BINARY/TEXT, DELIMITER, NULL, HEADER), COPY FREEZE (v14+ requires owned table + initial txn), v17 ON_ERROR ignore + LOG_VERBOSITY verbose + HEADER MATCH, file_fdw for CSV-as-table, postgres_fdw cross-DB joins (CREATE SERVER + CREATE USER MAPPING + IMPORT FOREIGN SCHEMA), prepared statements via psycopg, batch sizing rule of thumb (1000-10000 rows per COPY), drop-indexes-during-load pattern, UNLOGGED tables for staging

### B9 : Migration + backup + archaeology impl (3)

**postgres-impl-zero-downtime-migrations** (worker-1)
- Research §16
- Scope : ALTER TABLE rewrite-rules (ADD COLUMN with default v11+ no-rewrite, ALTER TYPE often-rewrite, RENAME no-rewrite), CREATE INDEX CONCURRENTLY semantics (no exclusive lock, fails on partial fill = INVALID index → REINDEX CONCURRENTLY), REINDEX CONCURRENTLY (v12+), ADD COLUMN NOT NULL DEFAULT (v11+ in-place), NOT NULL via NOT VALID + VALIDATE CONSTRAINT pattern, lock_timeout for safety, backfill chunked patterns (WHERE id BETWEEN ... AND ... LIMIT 10000), atomic multi-statement DDL (transactional DDL)

**postgres-impl-backup-restore** (worker-2)
- Research §17
- Scope : pg_dump format choice (plain/text vs custom/binary vs directory vs tar), pg_dump --jobs (directory only, parallel dump), pg_restore --jobs (parallel restore from custom/directory), pg_dumpall (cluster-wide roles + tablespaces), base backup + WAL archiving for PITR, pg_basebackup --pgdata, **v17 incremental backup** (summarize_wal=on + pg_basebackup --incremental=backup_manifest + pg_combinebackup), logical vs physical decision tree, anti-pattern : pg_dump on hot standby tuple-visibility issue

**postgres-impl-schema-archaeology** (worker-3)
- Research §2 + §6 (pg_stat_* surface)
- Scope : information_schema (SQL-standard) vs pg_catalog (PG-specific) decision, FK-graph query (find tables pointing to X), table+index size queries (pg_relation_size, pg_total_relation_size, pg_indexes_size), unused index detection (pg_stat_user_indexes.idx_scan = 0), orphan row detection (LEFT JOIN parent on FK), sequence-vs-IDENTITY audit query, dependency graph (pg_depend + pg_class.oid), psql shortcut cheatsheet (\d+, \det, \dn+, \df+)

### B10 : Async + locks impl + deadlock errors (3)

**postgres-impl-listen-notify** (worker-1)
- Research §21 PROPOSE-ADD + WebFetch postgresql.org/docs/17/sql-listen.html + sql-notify.html
- Scope : LISTEN channel, NOTIFY channel, 'payload', pg_notify(channel, payload), payload max 8000 bytes, session-bound (no replay), **PgBouncer transaction-mode incompatibility** (LISTEN is session-state), connection-pool implication (use session-mode pool or dedicated listener connection), trigger-based pattern (AFTER INSERT/UPDATE → pg_notify)

**postgres-impl-advisory-locks** (worker-2)
- Research §21 PROPOSE-ADD + WebFetch postgresql.org/docs/17/explicit-locking.html#ADVISORY-LOCKS + WebFetch postgresql.org/docs/17/functions-admin.html
- Scope : pg_advisory_lock(key) session-level, pg_advisory_xact_lock(key) txn-level (auto-released), pg_try_advisory_lock (non-blocking), pg_advisory_unlock vs auto-release, key-namespacing pattern (two-int keys for app-id + record-id), cron-at-most-once pattern, queue with SKIP LOCKED pattern, leak detection (pg_locks WHERE locktype = 'advisory')

**postgres-errors-deadlocks** (worker-3)
- Research §19 anti-patterns + §6
- Scope : deadlock_timeout (default 1s), 40P01 deadlock_detected SQLSTATE, log_lock_waits = on diagnostic, lock-cycle analysis via pg_locks + pg_stat_activity, NOWAIT vs SKIP LOCKED (SELECT FOR UPDATE NOWAIT/SKIP LOCKED), retry-on-40P01 pattern with exponential backoff, consistent lock-order rule

### B11 : Concurrency + constraint + auth errors (3)

**postgres-errors-serialization** (worker-1)
- Research §1 (Isolation Levels) + §19
- Scope : SERIALIZABLE isolation (SSI predicate locks), 40001 serialization_failure SQLSTATE, retry pattern (ALWAYS retry on 40001, NEVER retry on 23xxx), READ COMMITTED (default, statement-level snapshot) vs REPEATABLE READ (txn snapshot, no phantom protection in PG since txn-snapshot blocks it) vs SERIALIZABLE (snapshot + predicate locks) decision tree, false-positive cost of SSI

**postgres-errors-constraint-violations** (worker-2)
- Research §19
- Scope : 23505 unique_violation, 23503 foreign_key_violation, 23502 not_null_violation, 23514 check_violation, 23P01 exclusion_violation, ON CONFLICT DO UPDATE common root causes (concurrent insert race, missing unique index), deferrable constraints (INITIALLY DEFERRED), CASCADE vs RESTRICT on FK, anti-pattern : catching constraint error to "try insert then update"

**postgres-errors-connection-auth** (worker-3)
- Research §13
- Scope : pg_hba.conf rule format (TYPE DATABASE USER ADDRESS METHOD), auth methods (peer, md5, scram-sha-256, cert, trust), "password authentication failed" → method mismatch or wrong password, "no pg_hba.conf entry for host" → missing IP/network entry, SSL/TLS errors (sslmode=verify-full vs verify-ca vs require), password verifier scram-vs-md5 migration, anti-pattern : trust auth in production

### B12 : Replication errors + timeouts + first agent (3)

**postgres-errors-replication-lag** (worker-1)
- Research §9
- Scope : lag detection (pg_stat_replication.replay_lag, pg_stat_replication.write_lag), slot bloat (pg_replication_slots.confirmed_flush_lsn vs pg_current_wal_lsn), "could not start WAL streaming" (slot dropped + primary advanced), subscription stuck (subscription falls behind primary publication), max_slot_wal_keep_size (v13+) to prevent unbounded WAL growth, recovery (DROP REPLICATION SLOT if abandoned, recreate subscription)

**postgres-errors-statement-timeouts** (worker-2)
- Research §21 PROPOSE-ADD + §16
- Scope : statement_timeout (per-query, SQLSTATE 57014), lock_timeout (waiting on lock, SQLSTATE 55P03), idle_in_transaction_session_timeout (open txn idle, SQLSTATE 25P03), idle_session_timeout (v14+, idle connection, SQLSTATE 08006), **transaction_timeout (v17+, txn duration cap, SQLSTATE 57014)**, fail-fast vs retry decision tree, per-role/per-DB timeout overrides

**postgres-agents-query-reviewer** (worker-3)
- Research §19 (anti-patterns) + §4 + §6
- Scope : agent reviews SQL for : index-usage (cross-ref postgres-impl-indexing-strategy), SELECT * usage, implicit casts (column type vs literal type), missing WHERE on UPDATE/DELETE, GIN opclass mismatch for JSONB (cross-ref postgres-syntax-jsonb), N+1 patterns vs JOIN suggestion, EXPLAIN-plan inspection (cross-ref postgres-impl-query-performance-toolkit), output : structured review with severity + cite-skill

### B13 : Remaining agents (2, worker-3 idle)

**postgres-agents-migration-reviewer** (worker-1)
- Research §16 + §19
- Scope : agent reviews migrations for : CREATE INDEX without CONCURRENTLY, ALTER TABLE rewrite triggers, ADD COLUMN NOT NULL DEFAULT v10-and-prior rewrite (warn), DROP COLUMN breaking-change detection, type-change full-rewrite warnings, backfill chunked-vs-single-update check, NOT VALID + VALIDATE missing, lock_timeout missing, transactional DDL block coverage, cross-ref postgres-impl-zero-downtime-migrations

**postgres-agents-schema-reviewer** (worker-2)
- Research §22 conventions + §4 + §12
- Scope : agent reviews schema DDL for : naming (snake_case, plural tables, FK columns with _id), IDENTITY vs serial (warn serial), RLS-coverage on multi-tenant tables (cross-ref postgres-core-rls-policies), FK indexes present (cross-ref postgres-impl-indexing-strategy), redundant index detection (multi-prefix overlap, cross-ref postgres-impl-schema-archaeology), normalization (1NF/2NF/3NF check, denormalization warnings), public schema usage in production

## Phase 4 Topic Research (interleaved with Phase 5)

For each batch B :
1. Spawn 3 in-process opus topic-research agents in parallel (one per skill)
2. Each produces `docs/research/topic-research/postgres-{cat}-{topic}-research.md` (200-500 words, WebFetched URLs only)
3. Wait until all 3 done
4. Inject bundle into worker-1/2/3 via tmux-orchestration

**Skip-criteria** (Docker L-001) : if vooronderzoek already covers >40 doc-pages on a topic with sufficient depth, skip Phase 4 for that skill ; document in DECISIONS.md per case.

## Phase 5 Worker Execution (tmux-orchestration)

Per Phase 4+5 of BOOTSTRAP-RUNBOOK §6 :
- 3 tmux workers (worker-1, worker-2, worker-3) spawned via VS Code panels
- Custom role `skill-builder` (defined per BOOTSTRAP-RUNBOOK §6.2)
- Comm mode : jsonl + tmux-direct
- Quality-gate cadence : every worker reply (no sync-points)
- Reply language : Nederlands
- Bypass permissions ON (workers inherit `.claude/settings.json`)
- File-scope per worker per batch (NEVER two workers on same skill folder)
- Quality-gate verdicts : APPROVE / RE-INSTRUCT / REPLACE (per BOOTSTRAP-RUNBOOK §6.4)
- Worker context overflow mitigation (L-007 Tailwind 2026-05-19) : respawn workers between batches OR include explicit "stay idle in REPL after done-signal" instruction in skill-builder context bundle

## Phase 5 STOP (per user override)

After all 13 batches complete + verify Phase 5 (BOOTSTRAP-RUNBOOK §6.6) passes :
- **STOP**. No Phase 6 validation. No Phase 7 publication. No push to remote.
- HANDOFF.md updated for next session to continue with Phase 6/7 manually.
- All Phase 5 commits remain local.

## Risks (refined)

- **Worker context overflow** : after ~5 skills per worker, REPL may silently exit (L-007). Mitigation : respawn between batches (kill-session + spawn fresh) + explicit "stay idle" instruction.
- **WebFetch rate limits** : 38 skills × ~5 WebFetches each ≈ 190 requests. May hit rate limits. Mitigation : batch WebFetches at start of topic-research phase, cache in fragments/.
- **PostGIS 3.4 vs Supabase 3.3** : Supabase pins PostGIS version. Skill should annotate "PostGIS 3.3+ unless noted ; 3.4 features marked v3.4+".
- **pgvector velocity** : 0.7+ has sparsevec but v0.5+ has hnsw. Skill must lock at v0.7 baseline and annotate older fallbacks.

## Next Steps

1. User-checkpoint : present this masterplan + decisions table + 1 sample agent prompt
2. On `ja` : commit Phase 3 (`feat(phase-3): masterplan refinement (decisions + batches + agent prompts)`)
3. Update DECISIONS.md with D-008 through D-019
4. Invoke tmux-orchestration skill for Phase 4+5
5. Execute 13 batches per BOOTSTRAP-RUNBOOK §6
6. STOP after Phase 5 verify passes
