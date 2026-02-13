# Agent Harness Specification (Shell + Playwright + DB)

> Purpose: Provide an operational harness for long-running agents that can implement code, ops scripts, data analysis, and customer-support processes reliably across many sessions.
> This document is the single source of truth for how the agent must work, what files define state, and what constitutes completion.

## 1. Non-Negotiable Rules (Hard Policy)

1. **State must live in files, not chat.** The only authoritative project state is: git history + `/state/*.json` + evidence files under `/artifacts`.
2. **Single-increment sessions.** Each session MUST complete at most **one** acceptance check (one “check” item) end-to-end.
3. **Evidence-driven passing.** A check may be marked passing only if reproducible evidence exists (command logs, DB query outputs, Playwright reports, screenshots/videos, documents with walkthrough records).
4. **No standard-lowering.** The agent MUST NOT “make it pass” by deleting/weakening checks, reducing scope, or disabling tests.
5. **Always leave the repo in a clean, runnable state.** Every session ends with a green baseline: `./init.sh smoke` must succeed.
6. **Small commits, easy rollback.** Every completed session ends in at least one commit. If unsure, revert/rollback rather than patching blindly.
7. **Append-only progress log.** Session notes must be appended to `state/progress.log` (never rewritten/overwritten).

Violation of these rules is considered failure.

---

## 2. Repository Layout (Required)

The agent MUST create and use the following layout:

```
/
  AGENT_HARNESS.md            # this file (single source of harness rules)
  init.sh                     # entrypoint for setup & verification (required)

  .harness/                   # harness support files
    tool_recipes.md           # commands & recipes for tools (required)
    session_checklist.md      # exact steps for every session (required)

  state/                      # durable state (authoritative)
    work_queue.json           # what to do (ordered tasks)
    feature_matrix.json       # how to prove it's done (checks + evidence + passes)
    progress.log              # append-only session progress log

  artifacts/                  # immutable-ish evidence outputs
    runlogs/                  # command logs, http logs, sql outputs, etc
    e2e/                      # playwright reports/videos/screenshots
    reports/                  # analysis reports, reconciliation results
    exports/                  # SOPs, templates, CS materials, etc

  scripts/                    # ops scripts, sql scripts, automation drivers
    sql/
    http/
    ops/

  src/                        # application code (if any)
  tests/                      # unit/integration tests (if any)
```

**Authoritative State**

* `state/work_queue.json`: prioritized work items across domains (engineering/ops/data/cs).
* `state/feature_matrix.json`: acceptance checks with explicit evidence paths.
* `state/progress.log`: append-only narrative record of what was done and why.

---

## 3. Workstreams and Scope

The harness supports multiple workstreams in one repo:

* `eng`: code changes, scripts, automation
* `ops`: operational scripts, scheduled jobs, automations
* `data`: analysis, reconciliation, metrics, reports, SQL artifacts
* `cs`: customer support processes, SOPs, playbooks, templates, QA checklists

A work item belongs to exactly one workstream.
A session may work on only one work item and should complete at most one check.

---

## 4. JSON Schemas (Must Follow)

### 4.1 `state/work_queue.json`

A list of work items sorted by priority and sequence.

**Schema (informal):**

* `id`: string, unique (e.g., `W-0001`)
* `workstream`: one of `eng|ops|data|cs`
* `title`: short description
* `priority`: `P0|P1|P2|P3`
* `status`: `todo|in_progress|blocked|done`
* `definition_of_done`: array of high-level bullet criteria
* `dependencies`: array of work_item ids
* `risk`: `low|medium|high`
* `inputs`: object (freeform constraints, channels, SLAs, etc.)

**Example:**

```json
[
  {
    "id": "W-0001",
    "workstream": "data",
    "title": "DAU reconciliation between events and warehouse",
    "priority": "P0",
    "status": "todo",
    "inputs": { "source": ["events", "warehouse"], "tolerance": "1%" },
    "definition_of_done": [
      "SQL and parameters are saved under scripts/sql/",
      "Reconciliation report is saved under artifacts/reports/",
      "At least one acceptance check is passing with evidence"
    ],
    "dependencies": [],
    "risk": "medium"
  }
]
```

### 4.2 `state/feature_matrix.json`

Acceptance checks, each tied to a work item.

**Schema (informal):**

* `id`: string unique (e.g., `F-DATA-001`)
* `work_item`: string (e.g., `W-0001`)
* `type`: `code|analysis|process|automation`
* `description`: string (end-to-end expectation)
* `checks`: array of check objects

    * `step`: string (must be stable)
    * `evidence`: string path (file path + optional anchor)
    * `passes`: boolean
* `regression`: array of feature ids to re-check when this changes (optional)
* `passes`: boolean (derived; may be set true only when all checks pass)

**Example:**

```json
[
  {
    "id": "F-DATA-001",
    "work_item": "W-0001",
    "type": "analysis",
    "description": "DAU reconciliation: diff < 1% for last 14 days",
    "checks": [
      {
        "step": "Run reconciliation SQL and store output",
        "evidence": "artifacts/runlogs/sql/dau_recon_YYYYMMDD.txt",
        "passes": false
      },
      {
        "step": "Publish reconciliation report with methodology and findings",
        "evidence": "artifacts/reports/dau_recon.md",
        "passes": false
      }
    ],
    "passes": false
  }
]
```

**Hard constraints on editing these JSON files**

* The agent MAY set `passes` from `false` to `true` only when evidence exists.
* The agent MUST NOT remove or rewrite `step` text.
* The agent MUST NOT delete checks to “make progress”.
* If requirements must change, create a NEW work item + feature entry documenting the change, and mark the original as blocked with rationale in `progress.log`.

---

## 5. Evidence Rules (What Counts as Proof)

A passing check must link to evidence that another agent (or human) can reproduce or inspect.

Acceptable evidence includes:

### 5.1 Shell command logs (required for most checks)

* Store command output under:

    * `artifacts/runlogs/<category>/<name>_<timestamp>.txt`
* Always include the command executed at the top of the file.

### 5.2 Database query artifacts (Postgres / MySQL / Mongo)

* SQL files MUST be saved under `scripts/sql/`.
* Query outputs saved under `artifacts/runlogs/sql/`.
* Mongo queries saved under `scripts/sql/` (as `.js` or `.mongo`) or `scripts/ops/` with clear naming.

### 5.3 HTTP artifacts

* Store request definitions under `scripts/http/` (curl scripts or `.http` files).
* Store response headers/body under `artifacts/runlogs/http/`.

### 5.4 Playwright artifacts (browser automation)

* All Playwright runs must output to:

    * `artifacts/e2e/<timestamp>/`
* Must include at least one of:

    * HTML report
    * screenshots
    * video traces

### 5.5 Process/SOP evidence (CS)

* SOP documents saved under `artifacts/exports/`.
* Must include “walkthrough” sections proving the flow for:

    * ≥ 5 common scenarios
    * ≥ 3 exception scenarios
* If role-play scripts are used, save them under `artifacts/exports/` and reference them in evidence.

---

## 6. `init.sh` Contract (Required Interface)

`init.sh` is the single canonical entrypoint for environment verification.

It MUST support at least:

* `./init.sh smoke`
  Minimal check that the repo is in a runnable state. Must exit non-zero on failure.
  It should:

    1. verify required tooling is present (`node`, `npm`, `psql`/`mysql`/`mongosh` if configured)
    2. install dependencies if needed
    3. run a minimal verification:

        * if an app exists: start it (or ensure build passes)
        * run a minimal test or command
        * if e2e exists: run a single lightweight Playwright smoke spec
    4. write logs to `artifacts/runlogs/smoke_<timestamp>.txt`

Optional but recommended:

* `./init.sh e2e`
* `./init.sh test`
* `./init.sh db-check`
* `./init.sh lint`

**Important:** The agent must NOT claim success without `./init.sh smoke` passing.

---

## 7. Tool Recipes (Playwright + DB + HTTP) — Required Conventions

All tool commands must be reproducible and logged.

### 7.1 Playwright conventions

* Prefer Playwright test runner.
* Always run with an explicit output directory:

    * `PLAYWRIGHT_HTML_REPORT=artifacts/e2e/<timestamp>/report`
    * Store traces/videos/screenshots under `artifacts/e2e/<timestamp>/`

### 7.2 Postgres conventions

* SQL in `scripts/sql/*.sql`
* Outputs in `artifacts/runlogs/sql/*.txt`
* Use environment variables:

    * `DB_URL` or `PGHOST/PGUSER/PGDATABASE/PGPASSWORD`

Example:

* `psql "$DB_URL" -f scripts/sql/dau_recon.sql | tee artifacts/runlogs/sql/dau_recon_<timestamp>.txt`

### 7.3 MySQL conventions

* `MYSQL_PWD` env var or config file; avoid hardcoding credentials
* `mysql -h ... -u ... < scripts/sql/query.sql | tee artifacts/runlogs/sql/...`

### 7.4 MongoDB conventions

* Scripts under `scripts/ops/mongo/` (e.g., `recon.js`)
* Run:

    * `mongosh "$MONGO_URL" scripts/ops/mongo/recon.js | tee artifacts/runlogs/sql/mongo_recon_<timestamp>.txt`

### 7.5 HTTP conventions

* Keep requests as scripts under `scripts/http/`
* Run with:

    * `curl -sS -D artifacts/runlogs/http/<name>_headers_<timestamp>.txt -o artifacts/runlogs/http/<name>_body_<timestamp>.json ...`

---

## 8. Session Protocol (Must Follow Exactly)

The agent MUST follow `.harness/session_checklist.md`. If it doesn’t exist, create it immediately.

### 8.1 Start-of-session: Get Bearings

1. `pwd`
2. `git status`
3. `git log --oneline -20`
4. Open and read:

    * `state/progress.log` (last 50–100 lines)
    * `state/work_queue.json`
    * `state/feature_matrix.json`
5. Choose exactly ONE target:

    * A single `check` in `feature_matrix.json` with `passes=false`
6. Run baseline:

    * `./init.sh smoke`
    * If smoke fails: fix baseline only (no feature work) and commit.

### 8.2 Execution: One Increment

1. Implement only what is necessary to satisfy the chosen check.
2. Run validations relevant to the check (tests/queries/e2e).
3. Produce evidence files under `artifacts/` with timestamps.
4. Ensure the evidence path matches the check’s `evidence` field.

### 8.3 End-of-session: Clean State

1. Re-run `./init.sh smoke`
2. Only if evidence exists and validations pass:

    * set the check’s `passes=true`
    * if all checks in a feature pass, set feature `passes=true`
3. Append to `state/progress.log` with:

    * date/time
    * what check was targeted (feature id + check step)
    * what changed (files)
    * how it was validated (commands)
    * evidence paths
    * next candidate check(s)
4. Commit with message format:

    * `(<workstream>) <work_item>/<feature_id>: <short summary>`

---

## 9. Progress Log Format (Append-Only)

`state/progress.log` entries MUST follow:

```
[YYYY-MM-DD HH:MM] Session Summary
Target: <FeatureID> / <Check step text>
Work item: <WorkItemID> (<workstream>) <title>

Changes:
- <file1>
- <file2>

Validation:
- <command 1>
- <command 2>

Evidence:
- <path 1>
- <path 2>

Notes/Risks:
- <any caveats>

Next:
- <FeatureID> / <next check step>
```

---

## 10. Change Management (When Requirements Shift)

If a check must change:

1. Do NOT edit the existing `step` text.
2. Create a NEW work item (e.g., `W-0105`) describing the change and rationale.
3. Create NEW feature/check entries aligned with the new requirements.
4. Mark the original work item as `blocked` and explain in `progress.log`.

---

## 11. Bootstrap Procedure (First Run / Initializer Duties)

If the harness is not yet present, the initializer agent must:

1. Create the required directories and files.
2. Initialize git (if needed).
3. Create initial `state/work_queue.json` and `state/feature_matrix.json` with:

    * at least 10 work items across `eng/ops/data/cs` (or whatever scope is known)
    * at least 30 checks total (granular, evidence-based)
4. Create `init.sh` implementing at least `smoke`.
5. Create `.harness/tool_recipes.md` and `.harness/session_checklist.md`.
6. Make an initial commit.

The initializer must NOT implement business features. It only builds the harness and baseline.

---

## 12. Minimal Example Checks by Workstream (Templates)

Use these as patterns when adding checks:

### 12.1 Engineering (code)

* “API endpoint returns 200 and schema matches”

    * Evidence: curl output + test log + optional e2e
* “CLI script idempotent and handles retries”

    * Evidence: repeated run logs + exit codes

### 12.2 Ops (automation)

* “Cron job dry-run produces expected plan”

    * Evidence: dry-run log under artifacts/runlogs
* “Rate limit respected under load”

    * Evidence: runlog + metrics snapshot

### 12.3 Data (analysis)

* “Metric reconciliation diff < threshold”

    * Evidence: SQL file + output + report describing methodology
* “Dataset build is reproducible”

    * Evidence: command log + output hashes

### 12.4 CS (process)

* “SOP covers top scenarios and exceptions”

    * Evidence: SOP doc with walkthrough + QA checklist
* “Policy compliance checks included”

    * Evidence: explicit constraints section + example responses

---

## 13. What “Done” Means

A work item can be set to `done` only when:

* all associated features have `passes=true`, AND
* `./init.sh smoke` passes, AND
* evidence exists for every passing check, AND
* progress log records validation and evidence.

---

## 14. Operating Philosophy

This harness is intentionally conservative:

* It trades speed for correctness and continuity.
* It assumes context will be lost across long runs.
* It therefore externalizes truth into files and logs.
* It biases toward reproducibility, rollback, and incremental delivery.

---

**End of Spec**

---
