# INDEX : PostgreSQL 15,16,17 Skill Package Catalog

## Overview

38 skills across 5 categories for PostgreSQL 15,16,17.

## Summary

| Category | Skills | Focus |
|----------|:------:|-------|
| **core** | 0 | Architecture, cross-cutting concerns |
| **syntax** | 0 | API syntax, signatures, code patterns |
| **impl** | 0 | Development workflows, end-to-end implementations |
| **errors** | 0 | Error handling, debugging, anti-patterns |
| **agents** | 0 | Validation, code generation, orchestration |
| **Total** | **38** | |

## Other (38)

| Skill | Path | Description |
|-------|------|-------------|
| `postgres-agents-migration-reviewer` | `skills/source/postgres-agents/postgres-agents-migration-reviewer` | reviewing a database migration for production safety before it runs, or auditing a migration file in a pull request. |
| `postgres-agents-query-reviewer` | `skills/source/postgres-agents/postgres-agents-query-reviewer` | reviewing SQL queries for correctness and performance before they ship, or auditing existing queries in a codebase. |
| `postgres-agents-schema-reviewer` | `skills/source/postgres-agents/postgres-agents-schema-reviewer` | reviewing a PostgreSQL schema or DDL design before it ships, or auditing an existing schema for structural problems. |
| `postgres-core-api-surface` | `skills/source/postgres-core/postgres-core-api-surface` | navigating PostgreSQL's SQL surface, picking the right system catalog, or learning psql meta-commands. |
| `postgres-core-architecture` | `skills/source/postgres-core/postgres-core-architecture` | designing for PostgreSQL concurrency, understanding why a query sees old rows, or debugging "table is bloated" / "where did the rows go" symptoms. |
| `postgres-core-rls-policies` | `skills/source/postgres-core/postgres-core-rls-policies` | implementing multi-tenant isolation, Supabase auth-based row access, or any per-row authorization in PostgreSQL. |
| `postgres-core-schema-design` | `skills/source/postgres-core/postgres-core-schema-design` | starting a new PostgreSQL database, picking naming conventions, deciding multi-schema layout, or hardening search_path against SECURITY DEFINER injection. |
| `postgres-core-security-model` | `skills/source/postgres-core/postgres-core-security-model` | designing PostgreSQL permission models, picking which role attributes to grant, or auditing existing privileges before a security review. |
| `postgres-core-version-matrix` | `skills/source/postgres-core/postgres-core-version-matrix` | targeting PostgreSQL 15, 16, or 17 and needing to know which feature is available where, or migrating across versions. |
| `postgres-errors-connection-auth` | `skills/source/postgres-errors/postgres-errors-connection-auth` | connections fail with authentication errors, no pg_hba. |
| `postgres-errors-constraint-violations` | `skills/source/postgres-errors/postgres-errors-constraint-violations` | inserts or updates fail with unique, foreign-key, not-null, check, or exclusion constraint errors. |
| `postgres-errors-deadlocks` | `skills/source/postgres-errors/postgres-errors-deadlocks` | transactions fail with deadlock detected, designing locking order, or building a queue with row locks. |
| `postgres-errors-replication-lag` | `skills/source/postgres-errors/postgres-errors-replication-lag` | a replica is behind, a replication slot is bloating WAL, or a logical subscription is stuck. |
| `postgres-errors-serialization` | `skills/source/postgres-errors/postgres-errors-serialization` | choosing a transaction isolation level, handling serialization_failure errors, or preventing write-skew anomalies. |
| `postgres-errors-statement-timeouts` | `skills/source/postgres-errors/postgres-errors-statement-timeouts` | queries are canceled by timeout, sessions hold locks while idle, or you need to bound query and transaction duration safely. |
| `postgres-impl-advisory-locks` | `skills/source/postgres-impl/postgres-impl-advisory-locks` | coordinating across application instances, ensuring a scheduled job runs at most once, or building a distributed mutex with PostgreSQL. |
| `postgres-impl-backup-restore` | `skills/source/postgres-impl/postgres-impl-backup-restore` | setting up backups, choosing logical vs physical, doing point-in-time recovery, or configuring v17 incremental backup. |
| `postgres-impl-bulk-loading` | `skills/source/postgres-impl/postgres-impl-bulk-loading` | importing large datasets, choosing COPY vs INSERT, querying CSV files as tables, or setting up cross-database queries. |
| `postgres-impl-indexing-strategy` | `skills/source/postgres-impl/postgres-impl-indexing-strategy` | a query is slow, picking which index type to create, or auditing a table for missing and redundant indexes. |
| `postgres-impl-listen-notify` | `skills/source/postgres-impl/postgres-impl-listen-notify` | building cache invalidation, job-queue wakeups, or real-time change notifications between PostgreSQL clients without polling. |
| `postgres-impl-logical-replication` | `skills/source/postgres-impl/postgres-impl-logical-replication` | replicating selected tables between databases, setting up zero-downtime upgrades, or debugging a stuck subscription. |
| `postgres-impl-partitioning` | `skills/source/postgres-impl/postgres-impl-partitioning` | splitting a large table by time or category, automating partition creation, or debugging why a query scans every partition. |
| `postgres-impl-pgvector-similarity` | `skills/source/postgres-impl/postgres-impl-pgvector-similarity` | storing embeddings for semantic search, picking hnsw vs ivfflat, or debugging why a vector query does a seqscan. |
| `postgres-impl-postgis-3d-raster` | `skills/source/postgres-impl/postgres-impl-postgis-3d-raster` | working with 3D geometry, volumetric calculations, or raster (gridded) data in PostGIS. |
| `postgres-impl-postgis-geometry-2d` | `skills/source/postgres-impl/postgres-impl-postgis-geometry-2d` | querying spatial data, picking geometry vs geography, or speeding up "find points near X" queries with PostGIS. |
| `postgres-impl-query-performance-toolkit` | `skills/source/postgres-impl/postgres-impl-query-performance-toolkit` | a query is slow, reading an EXPLAIN plan, finding the worst queries on a server, or diagnosing lock waits. |
| `postgres-impl-schema-archaeology` | `skills/source/postgres-impl/postgres-impl-schema-archaeology` | exploring an unfamiliar database, finding what references a table, locating unused or redundant indexes, or auditing a mature schema. |
| `postgres-impl-streaming-replication` | `skills/source/postgres-impl/postgres-impl-streaming-replication` | setting up a hot-standby replica, choosing synchronous_commit durability, or debugging replica lag and query cancellation. |
| `postgres-impl-vacuum-bloat` | `skills/source/postgres-impl/postgres-impl-vacuum-bloat` | a table is bloated, queries slow down over time, autovacuum is not keeping up, or you see transaction-ID wraparound warnings. |
| `postgres-impl-zero-downtime-migrations` | `skills/source/postgres-impl/postgres-impl-zero-downtime-migrations` | altering a table on a live production database, adding indexes or constraints without downtime, or backfilling a new column. |
| `postgres-syntax-arrays-ranges` | `skills/source/postgres-syntax/postgres-syntax-arrays-ranges` | storing list-valued columns, modelling time/number intervals, or preventing overlapping bookings with exclusion constraints. |
| `postgres-syntax-cte-recursive` | `skills/source/postgres-syntax/postgres-syntax-cte-recursive` | writing readable multi-stage queries, traversing parent/child trees, or constructing data-modifying CTEs that return both before and after states. |
| `postgres-syntax-dml-ddl` | `skills/source/postgres-syntax/postgres-syntax-dml-ddl` | authoring CREATE TABLE / ALTER TABLE / INSERT / UPDATE / DELETE statements, picking IDENTITY vs SERIAL, or learning the RETURNING clause. |
| `postgres-syntax-full-text-search` | `skills/source/postgres-syntax/postgres-syntax-full-text-search` | building search over text columns, ranking results by relevance, or choosing between full-text search and trigram fuzzy matching. |
| `postgres-syntax-jsonb` | `skills/source/postgres-syntax/postgres-syntax-jsonb` | querying JSON columns, picking the right GIN opclass, or extracting values from jsonb payloads. |
| `postgres-syntax-lateral-joins` | `skills/source/postgres-syntax/postgres-syntax-lateral-joins` | computing per-row dynamic subqueries, top-N-per-group results, or expanding JSON arrays per row in a JOIN clause. |
| `postgres-syntax-upsert-merge` | `skills/source/postgres-syntax/postgres-syntax-upsert-merge` | writing idempotent inserts, multi-action data sync, or migrating from MySQL INSERT . |
| `postgres-syntax-window-functions` | `skills/source/postgres-syntax/postgres-syntax-window-functions` | computing running totals, rank within partition, top-N-per-group via window, or comparing rows to neighbours. |

## Discovery

- npm-agentskills manifest : [package.json](package.json) `agents.skills[]`
- OpenAI Codex : [agents/openai.yaml](agents/openai.yaml)
- GitHub topic : `agentskills`

This INDEX.md is generated from skills frontmatter. To regenerate :

```bash
node /path/to/Skill-Package-Workflow-Template/scripts/generate-index.js . --write
```
