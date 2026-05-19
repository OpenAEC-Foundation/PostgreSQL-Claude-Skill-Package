# Handoff : PostgreSQL-Claude-Skill-Package

> Last updated : 2026-05-19 23:29
> Generated from Skill-Package-Workflow-Template BOOTSTRAP-RUNBOOK

## Status

- **Phase** : Phase 5 batch-loop, B4/13 done (12/38 skills)
- **Skills** : 12 / 38 created + validated
- **GitHub remote** : NOT created yet (user override: no push until Phase 5 complete)
- **Last commit** : ec476ef feat(skill): postgres-syntax-lateral-joins
- **Paused** : 2026-05-19 23:29, Claude Max session quota near limit (91%+), resets 01:00 Europe/Amsterdam. Auto-resume scheduled ~01:30.

## What is done

- Phase 1: raw masterplan (38-skill inventory)
- Phase 2: deep research (10k-word vooronderzoek + 51 sources)
- Phase 3: masterplan refinement (12 decisions D-008..D-019, 13 batches)
- Phase 5 B1: postgres-core-architecture, postgres-core-api-surface, postgres-core-version-matrix
- Phase 5 B2: postgres-core-security-model, postgres-core-rls-policies, postgres-core-schema-design
- Phase 5 B3: postgres-syntax-dml-ddl, postgres-syntax-upsert-merge, postgres-syntax-jsonb
- Phase 5 B4: postgres-syntax-window-functions, postgres-syntax-cte-recursive, postgres-syntax-lateral-joins
- All 12 skills pass validate-frontmatter / validate-language / validate-line-count
- tmux-orchestration infra: roles/skill-builder.md, state/, .vscode/tasks.json

## What is open

- Phase 5 B5-B13 : 26 skills remaining
- After Phase 5 : STOP (user override: no Phase 6/7, no push)

## Next-session entry point (auto-resume)

Resume Phase 5 batch-loop at B5. Steps:

1. Spawn 3 fresh tmux workers:
   ```bash
   cd /home/freek/GitHub/PostgreSQL-Claude-Skill-Package
   for n in 1 2 3; do tmux new-session -d -s worker-$n -c "$PWD" "TMO_SESSION=worker-$n TMO_STATE_DIR=$PWD/state claude"; done
   ```
2. Wait until each worker REPL shows "bypass permissions" banner.
3. Per batch: create tmo tasks, write bundles to /tmp/tmo-bundle-bN-worker-{1,2,3}.txt, inject via tmux load-buffer + paste-buffer + 2-step Enter.
4. Bundle format: see roles/skill-builder.md + masterplan per-skill scope. Each bundle ~2KB: worker identity, tmo task ID, file-scope, research sections, scope bullets, exact YAML frontmatter, commit+done instructions.
5. QG after each batch: validate-frontmatter.js + validate-language.js + validate-line-count.js per skill, all exit 0.
6. Commit happens inside worker (feat(skill): postgres-{cat}-{topic}).
7. Respawn workers every ~3-4 batches (L-007 context overflow + quota).

## Remaining batches (masterplan docs/masterplan/postgresql-masterplan.md §Execution Plan)

| Batch | Skills | tmo tasks |
|-------|--------|-----------|
| B5 | postgres-syntax-arrays-ranges, postgres-syntax-full-text-search, postgres-impl-indexing-strategy | T-13..T-15 |
| B6 | postgres-impl-postgis-geometry-2d, postgres-impl-postgis-3d-raster, postgres-impl-pgvector-similarity | T-16..T-18 |
| B7 | postgres-impl-partitioning, postgres-impl-logical-replication, postgres-impl-streaming-replication | T-19..T-21 |
| B8 | postgres-impl-vacuum-bloat, postgres-impl-query-performance-toolkit, postgres-impl-bulk-loading | T-22..T-24 |
| B9 | postgres-impl-zero-downtime-migrations, postgres-impl-backup-restore, postgres-impl-schema-archaeology | T-25..T-27 |
| B10 | postgres-impl-listen-notify, postgres-impl-advisory-locks, postgres-errors-deadlocks | T-28..T-30 |
| B11 | postgres-errors-serialization, postgres-errors-constraint-violations, postgres-errors-connection-auth | T-31..T-33 |
| B12 | postgres-errors-replication-lag, postgres-errors-statement-timeouts, postgres-agents-query-reviewer | T-34..T-36 |
| B13 | postgres-agents-migration-reviewer, postgres-agents-schema-reviewer (2 skills) | T-37..T-38 |

Each skill's exact scope bullets + YAML frontmatter draft are in docs/masterplan/postgresql-masterplan.md §Per-Skill Scope.

## Decisions blocking next step

- None. Masterplan + user-checkpoint approved 2026-05-19.

## Special notes

- **Quota**: workers share the user's Claude Max session quota with the orchestrator. ~6 skills per quota-window observed before 90%+. Pace batches to quota resets.
- **tmux server can die**: if `tmux ls` shows "no server running", respawn all workers and re-inject current batch bundle.
- **Paste collapse**: large bundle paste shows "paste again to expand"; send Enter twice (paste-buffer then 2x send-keys Enter with sleep) to submit.
- **File-scope per worker**: never two workers on same skill folder. B5+ allocations in masterplan §Execution Plan worker-allocation column.
- **No push**: user override. All commits stay local until user authorizes push. No Phase 6/7.

---

**Anti-pattern caveat** : HANDOFF.md MOET synchroon blijven met ROADMAP.md. Bij elke phase-completion : update beide in dezelfde commit. Cross-Tech L-016 toonde dat drift tussen HANDOFF en ROADMAP leidt tot foute aannames.
