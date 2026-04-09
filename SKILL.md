---
name: PlanFirst
description: This skill should be used when the user asks to "開始規劃專案", "幫我規劃專案", "/planfirst", "plan this project", "start project planning", or provides a project prompt and asks to begin planning. Core principle — never execute directly; always build a complete plan and get user confirmation first.
version: 1.0.0
---

# PlanFirst — Project Planning Workflow

Build a complete plan and get user confirmation before any implementation. Follow Phases 0 → 1 → 2 → 3 in order.

---

## Phase 0: Evaluate Prompt Clarity

Upon receiving a project prompt, check whether all three conditions are met:

| Condition | Clear Enough When |
|---|---|
| Goal | Can be described in one sentence: "what this system does" |
| Modules | At least 2 main functional modules can be identified |
| Tech Boundary | Enough information to decide tech stack (language / framework / deployment environment — at least one) |

**All three conditions met → proceed directly to Phase 1.**

If any condition is missing, ask the **1–2 most impactful questions** (never more than 2) — only ask what affects module structure or tech decisions. Defer UI details, naming preferences, and other cosmetic choices to Phase 2.

```
Before I start planning, I need to clarify a few key points:

1. [Question for gap A]
2. [Question for gap B (if applicable)]
```

After receiving answers, proceed to Phase 1.

---

## Phase 1: Analyze Prompt, Produce Plan Draft

**Do not implement anything.** Perform global analysis first:

### Step 1: Identify Checkpoints

Decompose the prompt into core goals, modules, and tech requirements. Identify Checkpoint positions and types:

| Checkpoint Trigger | Document Type | Corresponding Document Created in Phase 2 |
|---|---|---|
| Cross-module integration point (e.g., API + database connection) | integration | `security-rules.md` |
| Standalone new module completed | module | `architecture.md` |
| Deployment or environment setup completed | deployment | `security-rules.md` |

> Each Checkpoint also checks: `naming-conventions.md` and `error-handling.md` (conditional — see Feedback Loop section).

### Step 2: Output A — Task Tree (Mermaid flowchart)

Output a Mermaid flowchart visualizing the full task architecture:

- Tree structure showing task and sub-task hierarchy
- Each node labeled with task name and type (Feature / Infrastructure / Integration)
- **Checkpoint nodes** highlighted with `classDef checkpoint fill:#f90` and labeled with the corresponding document type

```mermaid
flowchart TD
    T1[Task 1: Set Up Project Structure] --> T2[Task 2: Build Database Module]
    T2 --> T3[Task 3: Build API Layer]
    T3 --> CP1([🔁 CHECKPOINT 1\nCheck: security-rules]):::checkpoint
    CP1 --> T4[Task 4: Build Scraper Module]
    T4 --> T5[Task 5: Connect Scraper to Database]
    T5 --> CP2([🔁 CHECKPOINT 2\nCheck: architecture]):::checkpoint
    CP2 --> T6[Task 6: Integration Testing]
    T6 --> CP3([🔁 CHECKPOINT 3\nCheck: security-rules]):::checkpoint
    CP3 --> T7[Task 7: Deployment Setup]
    classDef checkpoint fill:#f90,color:#000
```

### Step 3: Output B — TODO List

Ordered task list. Each `[🔁]` entry includes the targeted check documents for that Checkpoint:

```
[ ] Task 1: Set up project structure and folders
[ ] Task 2: Build database module
[ ] Task 3: Build API layer
[🔁] CHECKPOINT 1 — Targeted check: security-rules.md (integration point)
[ ] Task 4: Build scraper module
[ ] Task 5: Connect scraper to database
[🔁] CHECKPOINT 2 — Targeted check: architecture.md (new module completed)
[ ] Task 6: Build frontend interface
[ ] Task 7: Integration testing
[🔁] CHECKPOINT 3 — Targeted check: security-rules.md (pre-deployment)
[ ] Task 8: Deployment setup
```

**Wait for user confirmation of the task tree and TODO list before proceeding to Phase 2.**

---

## Phase 2: Create 6 Core Documents

After confirmation, create the following 6 documents based on the prompt + task tree + TODO list. **All content must reflect this specific project — no generic examples.**

| # | Document | Core Content | Key Notes |
|---|---|---|---|
| 1 | `docs/decisions.md` | Decision container, first document created in Phase 2 | Create the container first so decisions from subsequent documents can be recorded immediately |
| 2 | `docs/architecture.md` | System overview, architecture diagram, module descriptions, tech choices (Why) | Explain *why* a technology was chosen, not just *what* is used |
| 3 | `docs/security-rules.md` | Sensitive data rules, access control, security checklist | Must include a Checklist; Checklist items always remain `[ ]` unchecked |
| 4 | `docs/naming-conventions.md` | File naming rules, folder structure, naming examples | Three-tier rules: full format for external docs, simplified for internal docs, follow framework conventions for code |
| 5 | `docs/error-handling.md` | Error classification, API response format, logging rules, retry strategy | Must define API error response format |
| 6 | `AGENTS.md` *(root directory)* | Project intro, repo structure, quick start, key document index, dev rules, checkpoint list | Keep under 100 lines |

> The 6 core documents are exempt from the `doc-` prefix and date-versioning naming rule.

### decisions.md Writing Rules

**First action in Phase 2**: create `decisions.md` as an empty container (with ID rules and field structure).

Then, while building each subsequent document, **immediately write an entry** when encountering:
- Tech choices (what technology was selected and why)
- Architecture decisions (how modules are divided and why)
- Security rule choices (what authentication method was chosen and why)

### AGENTS.md — Checkpoint List Format

Place this block at the end of AGENTS.md:

```markdown
## Feedback Loop Checkpoints

| # | Trigger | Base Items | Targeted Items |
|---|---|---|---|
| 1 | After API layer completed | Naming conventions, error handling (conditional) | Security rules |
| 2 | After scraper module completed | Naming conventions, error handling (conditional) | Architecture rules |
| 3 | After integration testing completed | Naming conventions, error handling (conditional) | Security rules |

> "Error handling (conditional)": only check when tasks completed before this Checkpoint involve APIs, function return values, or external service calls; otherwise mark as skipped.
```

---

## Phase 3: Confirm Execution Start

Once all planning documents are ready, present a summary and ask:

```
Planning documents are ready. Please review and decide on the next step:

✓ docs/architecture.md — [system overview summary, module count, tech choices]
✓ docs/security-rules.md — [key security rules, checklist item count]
✓ docs/naming-conventions.md — [naming rules, folder structure]
✓ docs/error-handling.md — [error classification, API response format]
✓ docs/decisions.md — N technical decisions recorded
✓ AGENTS.md — index complete, N Checkpoints marked

→ If any document needs revision, specify the changes
→ When ready, reply "Start execution"
```

On receiving a revision request: update the file → sync `decisions.md` if affected → re-present the summary.

On receiving "Start execution": execute tasks in TODO list order.

### Task Completion Criteria

Before triggering any `[🔁]`, confirm all preceding tasks meet their completion criteria:

| Task Type | Completion Criteria |
|---|---|
| Create file / module | File exists, and core logic is implemented (not an empty shell) |
| Integration / connection | Both ends callable, basic happy path verified |
| Setup / environment | Command runs without errors |

> If a task hasn't met its completion criteria, continue completing it — do not trigger the Checkpoint early.

### Real-time decisions.md Updates (During Execution)

Without waiting for a Checkpoint, **immediately write to decisions.md** when:

- **Ad-hoc tech decisions**: a tech choice deviates from the original plan during execution (`Status: decided`)
- **Errors / incidents discovered during execution** (`Status: incident`, `Tags: runtime-error`)

```
DEC-005 | Status: incident | Tags: runtime-error
Context: Rate limit error occurred during Task 4 scraper execution
Decision: Added exponential backoff with 2/4/8 second intervals
Rationale: Prevents IP blocking; consistent with error-handling.md Retry strategy
```

> `error-handling.md` remains the canonical rules document. Runtime incidents are recorded in `decisions.md` only.

### Scope Change Handling

If a task needs to be added, split, or removed during execution:

1. **Pause the current task** and explain the reason and impact to the user
2. After confirmation, **update the TODO list** (add / mark `[REMOVED]` / split)
3. If module structure is affected, sync update the **Mermaid task tree**
4. Write a scope-change entry in `decisions.md` (`Status: decided`, `Tags: scope-change`):

```
DEC-NNN | Status: decided | Tags: scope-change
Context: During Task N, discovered [reason]
Decision: [Add / Remove / Split] task: [task name]
Rationale: [Why the change is needed]
Consequences: TODO List updated; continue from Task N+1
```

---

## Feedback Loop (Triggered at Each Checkpoint)

1. Pause execution, announce "Running Feedback Loop - Checkpoint N"
2. **Base items**:
   - Check naming against `docs/naming-conventions.md` (**always check**)
   - Check error handling against `docs/error-handling.md` (**conditional**: only check when completed tasks involve APIs, function return values, or external service calls; otherwise mark "not yet applicable, skipped")
3. **Targeted items** (per this Checkpoint's tag):
   - `security-rules.md` → check for security risks
   - `architecture.md` → check whether modules conform to architecture rules
4. List all violations
5. Fix all violations
6. Write a Checkpoint audit entry in `decisions.md` (`Status: validated`, `Tags: checkpoint-N`):

```
DEC-NNN | Status: validated | Tags: checkpoint-1
Context: Checkpoint 1 security rules review
Decision: Passed (with notes on incomplete items)
Rationale:
  [x] API key not hardcoded
  [x] .env added to .gitignore
  [ ] Rate limiting — not yet implemented, to be handled in Task 6
Consequences: Rate limiting added to Task 6 backlog
```

> `security-rules.md` Checklist items stay permanently `[ ]` — it is a reusable template, not an audit log. Audit results always go to `decisions.md`.

7. Announce "Feedback Loop complete, resuming execution"

---

## decisions.md Structure Rules

**Index table at the top** — sync update each time a new entry is added (one line per entry, no full content in the table):

```
| ID      | Date       | Status    | Scope    | Tags          | Summary                           |
|---------|------------|-----------|----------|---------------|-----------------------------------|
| DEC-001 | 2024-04-01 | validated | backend  | tech-choice   | Selected PostgreSQL as primary DB |
| DEC-002 | 2024-04-01 | decided   | infra    | tech-choice   | Deploy to Railway                 |
```

**Decision ID rules**: `DEC-NNN` (zero-padded to 3 digits). IDs are never reassigned; deprecated decisions are marked `[DEPRECATED]` but retain their ID.

**Status state machine**:

| Status | Meaning |
|---|---|
| `deferred` | Decision point identified, resolution postponed (must fill Consequences with when it will be revisited) |
| `decided` | Decision made (initial state in Phase 2 / Phase 3) |
| `validated` | Confirmed correct after Feedback Loop review |
| `reverted` | Decision overturned (ID and original content preserved; reason for reversal appended) |
| `incident` | Error or incident that occurred during execution (paired with `Tags: runtime-error`) |

State flow: `deferred` → `decided` → `validated` | `decided` → `reverted`

Each entry contains: ID / Date / Status / Scope / Tags / Related / Context / Options / Decision / Rationale / Trade-offs / Consequences

---

## Additional Resources

- **`references/document-structures.md`** — Detailed structure specs for each of the 6 core documents (architecture, security-rules, naming-conventions, error-handling, decisions, AGENTS.md)
