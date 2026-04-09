# Structure Specs for the 6 Core Documents

Reference guide for building each of the 6 core planning documents. All content must reflect the actual project — never fill in generic examples.

---

## decisions.md

**Index table at top** — one row per entry, sync-updated on every new write:

```
| ID      | Date       | Status    | Scope    | Tags              | Summary                            |
|---------|------------|-----------|----------|-------------------|------------------------------------|
| DEC-001 | 2024-04-01 | validated | backend  | tech-choice       | Selected PostgreSQL as primary DB  |
| DEC-002 | 2024-04-01 | decided   | infra    | tech-choice       | Deploy to Railway                  |
| DEC-003 | 2024-04-02 | validated | backend  | checkpoint-1      | Checkpoint 1 security rules review |
| DEC-004 | 2024-04-03 | incident  | backend  | runtime-error     | Scraper rate limit error handling  |
```

> Index usage: filter by Tags (find all `checkpoint-*`), by Status (find all `deferred`), by Scope (find all `infra` decisions). Full entries follow in ID order below the table.

Full entry fields:
- **ID** / Date / Status / Scope / Tags / Related
- Context (background)
- Options (alternatives considered)
- Decision (final choice)
- Rationale (why this was chosen — the core point)
- Trade-offs (downsides and limitations)
- Consequences (resulting changes)

---

## architecture.md

1. System overview (1–2 sentences describing the system's purpose)
2. Architecture diagram (ASCII or Mermaid)
3. Module descriptions (3–5 lines per module)
4. Tech choices (explain *why* each technology was chosen, not just *what* is used)
5. Future extensions (optional)

---

## security-rules.md

Include this notice at the top of every new file:

```
> This document is a reusable security checklist template. Checklist items always remain `[ ]` unchecked.
> Actual audit results from each Checkpoint are recorded in `docs/decisions.md` (Tags: checkpoint-N).
```

Sections:
1. Sensitive data rules (`.env` management, no committing keys)
2. Access control (authentication method, IP restrictions)
3. Third-party service rules (API key restrictions, retry/fallback)
4. Security checklist (`[ ]` format, always remains unchecked)

---

## naming-conventions.md

- General naming principles (lowercase, hyphens, prohibited characters)
- Three-tier naming rules:

  | Target | Format | Example |
  |---|---|---|
  | External deliverables (reports, proposals) | `[type]-[topic]-[description]-[version]-[date].[ext]` | `report-auth-review-v1-20240401.md` |
  | Internal project documents | `[topic]-[description].md` | `auth-flow.md` |
  | Code files | Follow language/framework conventions, `[topic]-[description].[ext]` | `user-service.ts`, `auth_middleware.py` |

  > Git handles versioning and dates; folders handle type — the filename just needs to say "what this is."

- Project folder structure:

  ```
  project-root/
  ├── external/        # External deliverables → full naming format
  ├── frontend/        # Frontend code → follow framework conventions
  ├── backend/         # Backend code → follow framework conventions
  ├── data/            # Data sources, datasets
  ├── docs/            # Internal project documents (5 core .md files) → simplified naming
  ├── tests/           # Test files
  ├── scripts/         # Deployment scripts, data processing scripts, one-off tools
  ├── infra/           # CI/CD, Docker, Terraform, and other infrastructure
  ├── AGENTS.md        # Claude operating guide
  ├── README.md
  ├── .env.example
  ├── .gitignore
  └── Makefile / justfile   # Common command shortcuts
  ```

- Concrete naming examples (3–5 examples specific to this project)

---

## error-handling.md

1. Error classification (Business / System / External)
2. API response format (unified JSON structure)
3. Logging rules (always log, record request ID, never log sensitive data)
4. Retry strategy (attempt count, backoff method)
5. Prohibited practices (swallowing errors, using console.log as a logger)

---

## AGENTS.md (root directory, keep under 100 lines)

1. Project intro (one sentence)
2. Repo structure (key folders)
3. Quick start (install and run commands)
4. Key document index (paths to the 6 core .md files)
5. Common tasks (which document to check when adding a feature)
6. Dev rules (condensed, 3–5 rules)
7. Feedback Loop Checkpoints (table format, see SKILL.md)
