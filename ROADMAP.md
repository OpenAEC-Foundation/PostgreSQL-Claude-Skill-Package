# ROADMAP — PostgreSQL Skill Package

## Current Status

| Phase | Description | Status | Progress |
|-------|------------|--------|----------|
| Phase 1 | Raw Masterplan | ✅ Complete | 100% |
| Phase 2 | Deep Research (Vooronderzoek) | ✅ Complete | 100% |
| Phase 3 | Masterplan Refinement | ✅ Complete | 100% |
| Phase 4 | Topic-Specific Research | ⏳ In Progress | 0% |
| Phase 5 | Skill Creation (tmux-orchestration) | ⏳ Pending | 0% |
| Phase 6 | Validation | ⏳ Out of scope (user: stop after Phase 5) | 0% |
| Phase 7 | Publication | ⏳ Out of scope (user: no push) | 0% |

**Overall Progress**: 35% (Phase 1-3 done : 38 skills, 13 batches, 12 refinement decisions)

## Next Steps

1. Phase 2: Deep Research (single opus research-agent)
   - Research PostgreSQL 15/16/17 + PostGIS + pgvector + RLS comprehensively
   - Output: `docs/research/vooronderzoek-postgresql.md` (>=2000 words)
   - Update SOURCES.md with Last-Verified=2026-05-19
2. Phase 3: Refinement + user-checkpoint
   - Decisions tabel (target: >=1 MERGE/DROP/SPLIT)
   - Batch-planning + agent-prompts per skill
3. Phase 4+5: tmux-orchestration with 3 workers (file-scope-isolation)

## Skill Summary

| Category | Estimated | Created | Validated |
|----------|-----------|---------|-----------|
| core/ | 6 | 6 | 6 |
| syntax/ | 8 | 6 (B5: 2 remain) | 6 |
| impl/ | 15 | 0 | 0 |
| errors/ | 6 | 0 | 0 |
| agents/ | 3 | 0 | 0 |
| **Total** | **38** | **12** | **12** |

**Batch progress**: B1-B4 done (12 skills). B5-B13 pending (26 skills). Paused 2026-05-19 23:29 — Claude Max session quota near limit (resets 01:00 Europe/Amsterdam). Auto-resume scheduled.

## Changelog

### Phase 1 — Infrastructure (2026-05-19)
- Repository structure created
- Core files initialized (CLAUDE.md, ROADMAP.md, REQUIREMENTS.md, DECISIONS.md, SOURCES.md, WAY_OF_WORK.md, LESSONS.md, CHANGELOG.md)
- Skill category directories created

### Phase 1 — Raw Masterplan Complete (2026-05-19)
- Filled `docs/masterplan/postgresql-masterplan.md` with 35-skill inventory across 5 categories
- Locked source plan (PostgreSQL 15/16/17 docs, PostGIS, pgvector, Supabase RLS, pg_cron, pg_partman)
- Scope: schema design, indexing, JSON/JSONB, window/CTE/LATERAL, PostGIS, RLS, pgvector, replication, partitioning, EXPLAIN, vacuum/bloat, zero-downtime migrations, backup, security
- Out-of-scope: TimescaleDB, Citus, pgRouting (defer to v1.1+)

### Phase 2 — Deep Research Complete (2026-05-19)
- 10k-word `docs/research/vooronderzoek-postgresql.md` covering 22 sections (architecture, SQL, JSONB, indexing, query features, EXPLAIN, VACUUM, partitioning, replication, PostGIS, pgvector, RLS, security, configuration, bulk loading, zero-downtime migrations, backup, extensions, anti-patterns, version matrix, newly-discovered sub-topics, masterplan implications)
- 20 real-world anti-patterns documented with SQLSTATE + fix-pattern
- SOURCES.md populated : 51 verified URLs (postgresql.org/docs/{15,16,17}, postgis.net, pgvector, supabase, pg_cron, pg_partman, wiki) all Last-Verified=2026-05-19
- 11 Newly Discovered Sub-Topics tagged PROPOSE-ADD / PROPOSE-DEFER / PROPOSE-IGNORE
- 10 concrete masterplan implications surfaced for Phase 3

### Phase 3 — Masterplan Refinement Complete (2026-05-19)
- Recorded 12 refinement decisions (D-008 through D-019 in DECISIONS.md)
- ADD 4 skills (full-text-search, listen-notify, advisory-locks, statement-timeouts)
- MERGE explain-analyze + query-forensics → query-performance-toolkit
- SPLIT postgis-fundamentals → geometry-2d + 3d-raster
- DROP types-domains as standalone (absorbed into core-architecture)
- Final count : 38 skills (core 6, syntax 8, impl 15, errors 6, agents 3)
- 13 batches × 3 workers (B1-B13) with file-scope-isolation
- Per-skill scope bullets + research references defined for all 38 skills
- User-checkpoint : akkoord 2026-05-19
