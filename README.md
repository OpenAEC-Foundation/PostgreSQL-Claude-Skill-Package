# PostgreSQL : Claude Skill Package

<p align="center">
  <img src="docs/social-preview.png" alt="38 Deterministic Skills for PostgreSQL" width="100%">
</p>

![Claude Code Ready](https://img.shields.io/badge/Claude_Code-Ready-blue?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15,16,17-0A66C2?style=flat-square)
![Skills](https://img.shields.io/badge/Skills-38-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)
![Agent Skills](https://img.shields.io/badge/agent--skills-compatible-purple?style=flat-square)

**38 deterministic Claude AI skills for PostgreSQL 15, 16, and 17 : schema design, indexing, MVCC, replication, JSON/JSONB, PostGIS, pgvector, RLS, partitioning, query performance, zero-downtime migrations, and more.**

Built on the [Agent Skills](https://agentskills.org) open standard. Discoverable via npm-agentskills manifest and OpenAI Codex skill discovery.

## Why This Exists

Without skills, Claude lacks deterministic guidance for PostgreSQL patterns:

```sql
-- Wrong : ST_Distance in WHERE cannot use the GiST spatial index, forces a seqscan
SELECT * FROM places
WHERE ST_Distance(geom, :point) < 1000;

-- Wrong : ON CONFLICT without a matching unique index raises 23505 under concurrency
INSERT INTO users (email) VALUES (:email) ON CONFLICT (email) DO NOTHING;
```

With this skill package, Claude produces correct patterns:

```sql
-- Correct : ST_DWithin uses the GiST index
SELECT * FROM places
WHERE ST_DWithin(geom, :point, 1000);

-- Correct : MERGE-RETURNING for multi-action sync (v17+), or ON CONFLICT with a real unique index
CREATE UNIQUE INDEX IF NOT EXISTS users_email_key ON users (email);
INSERT INTO users (email) VALUES (:email)
ON CONFLICT (email) DO UPDATE SET last_seen = now()
RETURNING id;
```

## What's Inside

| Category | Count | Purpose |
|----------|:-----:|---------|
| **core/** | 6 | Architecture, MVCC, security, RLS, schema design, version matrix |
| **syntax/** | 8 | SQL surface, UPSERT/MERGE, JSONB, windows, CTEs, LATERAL, arrays, FTS |
| **impl/** | 15 | Indexing, PostGIS, pgvector, partitioning, replication, vacuum, performance, migrations, backup |
| **errors/** | 6 | Deadlocks, serialization, constraints, auth, replication lag, timeouts |
| **agents/** | 3 | Query reviewer, migration reviewer, schema reviewer |
| **Total** | **38** | |

See [INDEX.md](INDEX.md) for the complete skill catalog with descriptions and dependency graph.

## Installation

### Claude Code (recommended)

```bash
# Clone the full package
git clone https://github.com/OpenAEC-Foundation/PostgreSQL-Claude-Skill-Package.git
cp -r PostgreSQL-Claude-Skill-Package/skills/source/ ~/.claude/skills/postgres/
```

### As git submodule

```bash
git submodule add https://github.com/OpenAEC-Foundation/PostgreSQL-Claude-Skill-Package.git .claude/skills/postgres
```

### Via npm-agentskills standard

```bash
npx skills add @openaec/postgres-claude-skill-package
```

### Claude.ai (web)

Upload individual SKILL.md files as project knowledge.

## Skill Structure

Every skill follows 3-level progressive disclosure:

```
postgres-{category}-{topic}/
├── SKILL.md              # Main guidance (< 500 lines)
└── references/
    ├── methods.md        # Complete API signatures
    ├── examples.md       # Working code examples
    └── anti-patterns.md  # What NOT to do (with explanations)
```

YAML frontmatter uses folded scalar `>`, "Use when..." opener, and a `Keywords:` line with technical + symptom-based + plain-language terms for maximum discoverability.

## Quality Guarantees

- **Deterministic language** : ALWAYS / NEVER, no "you might consider"
- **Version-explicit code** : every example annotated with applicable versions
- **WebFetch-verified** : all code-snippets validated against official docs
- **CI/CD validated** : frontmatter, line count, structure, language, em-dash checks on every push
- **Compliance audit** : score >= 90% required for releases

## Companion Skills : Cross-Technology Integration

For projects combining PostgreSQL with other AEC technologies, see [Cross-Tech-AEC-Claude-Skill-Package](https://github.com/OpenAEC-Foundation/Cross-Tech-AEC-Claude-Skill-Package).

## Related Skill Packages (OpenAEC Foundation)

| Package | Skills | Repo |
|---------|--------|------|
| Blender-Bonsai-ifcOpenshell-Sverchok | 73 | [Link](https://github.com/OpenAEC-Foundation/Blender-Bonsai-ifcOpenshell-Sverchok-Claude-Skill-Package) |
| Frappe | 61 | [Link](https://github.com/OpenAEC-Foundation/Frappe_Claude_Skill_Package) |
| Speckle | 25 | [Link](https://github.com/OpenAEC-Foundation/Speckle-Claude-Skill-Package) |

See full list at [OpenAEC-Foundation](https://github.com/OpenAEC-Foundation).

## License

MIT : OpenAEC Foundation

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Built with the [Skill Package Workflow Template](https://github.com/OpenAEC-Foundation/Skill-Package-Workflow-Template) methodology.
