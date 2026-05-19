# Architectural Decisions

Numbered decisions (D-XXX) with rationale. Immutable once recorded — new decisions can supersede but never delete old ones.

---

## D-001: English-Only Skills

- **Date**: 2026-05-19
- **Decision**: All skill content MUST be in English only.
- **Rationale**: Skills are instructions FOR Claude, not for end users. Claude reads English and responds in the user's language. Bilingual skills double maintenance with zero functional benefit. Proven in ERPNext (28 skills) and Blender-Bonsai (73 skills).
- **Consequence**: No translations needed. All descriptions, code comments, and documentation in English.

---

## D-002: MIT License

- **Date**: 2026-05-19
- **Decision**: Project uses MIT License.
- **Rationale**: Most permissive license, maximizes adoption. Consistent with OpenAEC Foundation standards.
- **Consequence**: No commercial restrictions. Community-friendly.

---

## D-003: SKILL.md Under 500 Lines

- **Date**: 2026-05-19
- **Decision**: SKILL.md files MUST be under 500 lines.
- **Rationale**: Keeps main skill focused on decision trees and quick reference. Heavy content belongs in references/ directory. Proven optimal in ERPNext (180-427 lines per skill).
- **Consequence**: Complex topics split between SKILL.md (quick reference + patterns) and references/ (complete API, examples, anti-patterns).

---

## D-004: 7-Phase Research-First Methodology

- **Date**: 2026-05-19
- **Decision**: Follow the 7-phase research-first development methodology.
- **Rationale**: Proven in ERPNext (28 skills), Blender-Bonsai (73 skills), and Tauri 2 (27 skills). Research prevents hallucination. Deterministic skills require deep understanding.
- **Consequence**: No skill creation without prior deep research. Phases are sequential with defined exit criteria.

---

## D-005: ROADMAP.md as Single Source of Truth

- **Date**: 2026-05-19
- **Decision**: ROADMAP.md is the ONLY place for project status.
- **Rationale**: Multiple status locations cause drift and "which is current?" confusion. Single source of truth enables reliable session recovery.
- **Consequence**: Never duplicate status in CLAUDE.md or other files. All status references point to ROADMAP.md.

---

## D-006: WebFetch for Research Verification

- **Date**: 2026-05-19
- **Decision**: Use WebFetch to verify all code examples against latest official documentation.
- **Rationale**: Technology APIs evolve. Training data may be stale. WebFetch ensures latest official docs are consulted, not outdated cached knowledge.
- **Consequence**: All code examples must be verified against current official documentation before inclusion in skills.

---

## D-007: GitHub Publication Under OpenAEC Foundation

- **Date**: 2026-05-19
- **Decision**: Publish all skill packages under the OpenAEC Foundation GitHub organization.
- **Rationale**: Centralized, consistent branding. Community ownership. Discoverability.
- **Consequence**: All repos follow OpenAEC naming conventions and include social preview banners with OpenAEC branding.

---

## D-008: MERGE Explain + Forensics into Query Performance Toolkit

- **Date**: 2026-05-19 (Phase 3 refinement)
- **Decision**: MERGE `postgres-impl-explain-analyze` + `postgres-impl-query-forensics` into single `postgres-impl-query-performance-toolkit` skill.
- **Rationale**: 70% context overlap (EXPLAIN ANALYZE BUFFERS, pg_stat_statements, the planner). Merge avoids cross-reference loops between two near-duplicates.
- **Source**: vooronderzoek §22.3
- **Consequence**: Single performance-toolkit SKILL.md ; references/ split into explain-plans.md + stat-statements.md + extended-statistics.md.

---

## D-009: SPLIT PostGIS Fundamentals

- **Date**: 2026-05-19 (Phase 3 refinement)
- **Decision**: SPLIT `postgres-impl-postgis-fundamentals` into `postgres-impl-postgis-geometry-2d` + `postgres-impl-postgis-3d-raster`.
- **Rationale**: PostGIS surface too large for one <500-line SKILL.md. 2D geometry covers ~80% of real-world use, 3D/raster covers SFCGAL + raster.
- **Source**: vooronderzoek §22.4 + masterplan §Risks
- **Consequence**: Two skills with distinct scope ; cross-link via See Also.

---

## D-010: DROP Types/Domains Standalone Skill

- **Date**: 2026-05-19 (Phase 3 refinement)
- **Decision**: DROP `postgres-syntax-types-domains` as standalone skill. Material absorbed into `postgres-core-architecture` references/type-system.md.
- **Rationale**: Topic too thin for standalone ; type system overview belongs with architecture.
- **Source**: vooronderzoek §22.7
- **Consequence**: core-architecture skill gains 4th reference file (type-system.md).

---

## D-011: ADD Full-Text Search Skill

- **Date**: 2026-05-19 (Phase 3 refinement)
- **Decision**: ADD `postgres-syntax-full-text-search` (tsvector/tsquery/GIN/ts_rank/dictionaries).
- **Rationale**: Top-3-asked PostgreSQL topic, masterplan had zero coverage.
- **Source**: vooronderzoek §22.1

---

## D-012: ADD Listen/Notify Skill

- **Date**: 2026-05-19 (Phase 3 refinement)
- **Decision**: ADD `postgres-impl-listen-notify` (LISTEN/NOTIFY, pg_notify, PgBouncer-transaction-mode incompat, payload size).
- **Rationale**: Production pattern with unique gotchas (PgBouncer incompat, 8000-byte payload limit, no replay).
- **Source**: vooronderzoek §22.2

---

## D-013: ADD Advisory Locks Skill

- **Date**: 2026-05-19 (Phase 3 refinement)
- **Decision**: ADD `postgres-impl-advisory-locks` (pg_advisory_lock patterns, session vs xact-level, try_*).
- **Rationale**: Distributed-coordination + cron-at-most-once pattern not covered by deadlocks skill.
- **Source**: vooronderzoek §22.6

---

## D-014: ADD Statement Timeouts Skill

- **Date**: 2026-05-19 (Phase 3 refinement)
- **Decision**: ADD `postgres-errors-statement-timeouts` (statement_timeout, lock_timeout, idle_in_transaction_session_timeout, idle_session_timeout v14+, transaction_timeout v17+).
- **Rationale**: Top operations question, currently absent from errors/ category.
- **Source**: vooronderzoek §22.5

---

## D-015: LOCK Version Coverage to 15/16/17

- **Date**: 2026-05-19 (Phase 3 refinement)
- **Decision**: Skill content covers PostgreSQL 15, 16, 17 only. v14 dropped.
- **Rationale**: v14 receives security-only patches ; community supports current N-2.
- **Source**: vooronderzoek §22.10
- **Consequence**: All version annotations use v15/v16/v17. Features pre-v15 noted as "available since vX" without examples.

---

## D-016: KEEP Scope Ceiling at 38-40 Skills

- **Date**: 2026-05-19 (Phase 3 refinement)
- **Decision**: Hard ceiling 38-40 skills for v1.0.0. Deferred topics catalogued for v1.1+.
- **Rationale**: Masterplan §Risks warns scope creep ; each deferred topic is its own package.
- **Source**: vooronderzoek §22.8

---

## D-017: FDW Coverage Inside Bulk-Loading

- **Date**: 2026-05-19 (Phase 3 refinement)
- **Decision**: postgres_fdw + file_fdw covered inside `postgres-impl-bulk-loading` references/ ; no standalone skill.
- **Rationale**: FDW write-back is niche ; cross-DB-join pattern best taught with bulk-loading workflow.
- **Source**: vooronderzoek §21 PROPOSE-DEFER

---

## D-018: Keywords MUST Contain Symptom-Based Phrases

- **Date**: 2026-05-19 (Phase 3 refinement)
- **Decision**: Every SKILL.md `Keywords:` frontmatter line MUST contain >=1 symptom-based phrase ("slow query", "lock wait", "out of disk", "permission denied", "no pg_hba entry", etc).
- **Rationale**: P-011 discoverability + Frappe v3.1.1 lesson : symptom phrases match user prompts that technical-term-only keywords miss.
- **Source**: vooronderzoek §22.9
- **Consequence**: Phase 5 worker quality-gate validates Keywords line.

---

## D-019: REJECT Extension Standalone Skills for v1.0.0

- **Date**: 2026-05-19 (Phase 3 refinement)
- **Decision**: REJECT for v1.0.0 : pl/pgSQL deep-dive standalone, TimescaleDB, Citus, pgRouting, prepared transactions / 2PC, pg_audit, hstore.
- **Rationale**: Each is its own ecosystem worthy of dedicated v1.x package. v1.0.0 covers core PostgreSQL + PostGIS + pgvector + RLS only.
- **Source**: vooronderzoek §22.8
- **Consequence**: pl/pgSQL snippets allowed inline in RLS/trigger skills ; no dedicated SKILL.md.
