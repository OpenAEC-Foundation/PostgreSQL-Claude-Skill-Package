# ROADMAP — PostgreSQL Skill Package

## Current Status

| Phase | Description | Status | Progress |
|-------|------------|--------|----------|
| Phase 1 | Raw Masterplan | ✅ Complete | 100% |
| Phase 2 | Deep Research (Vooronderzoek) | ⏳ In Progress | 0% |
| Phase 3 | Masterplan Refinement | ⏳ Pending | 0% |
| Phase 4 | Topic-Specific Research | ⏳ Pending | 0% |
| Phase 5 | Skill Creation | ⏳ Pending | 0% |
| Phase 6 | Validation | ⏳ Out of scope (user: stop after Phase 5) | 0% |
| Phase 7 | Publication | ⏳ Out of scope (user: no push) | 0% |

**Overall Progress**: 15% (Phase 1 done, ~35 skills inventoried across 5 categories)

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
| core/ | 6 | 0 | 0 |
| syntax/ | 8 | 0 | 0 |
| impl/ | 13 | 0 | 0 |
| errors/ | 5 | 0 | 0 |
| agents/ | 3 | 0 | 0 |
| **Total** | **35** | **0** | **0** |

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
