# Changelog

All notable changes to the PostgreSQL Skill Package.

Format follows [Keep a Changelog](https://keepachangelog.com/).

## [1.0.0] - 2026-05-20

### Added
- 38 deterministic Claude skills for PostgreSQL 15, 16, and 17 across 5 categories
- **core/** (6) : architecture (MVCC), api-surface, version-matrix, security-model, rls-policies, schema-design
- **syntax/** (8) : dml-ddl, upsert-merge, jsonb, window-functions, cte-recursive, lateral-joins, arrays-ranges, full-text-search
- **impl/** (15) : indexing-strategy, postgis-geometry-2d, postgis-3d-raster, pgvector-similarity, partitioning, logical-replication, streaming-replication, vacuum-bloat, query-performance-toolkit, bulk-loading, zero-downtime-migrations, backup-restore, schema-archaeology, listen-notify, advisory-locks
- **errors/** (6) : deadlocks, serialization, constraint-violations, connection-auth, replication-lag, statement-timeouts
- **agents/** (3) : query-reviewer, migration-reviewer, schema-reviewer
- Each skill : SKILL.md (< 500 lines) + references/ (methods, examples, anti-patterns)
- Extension coverage : PostGIS 3.4, pgvector 0.7, pg_cron, postgres_fdw, file_fdw, pg_partman, pg_stat_statements
- 10k-word deep research document with 51 verified sources
- Discovery manifests : package.json agents.skills[], agents/openai.yaml, INDEX.md
- Compliance audit score : 100%

### Methodology
- Built with the 7-phase research-first methodology (Skill-Package-Workflow-Template)
- Phase 5 skill creation via tmux-orchestration with 3 file-scope-isolated workers
