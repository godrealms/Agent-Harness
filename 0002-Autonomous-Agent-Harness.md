# Autonomous Deterministic Agent Harness (Unsupervised Mode)

---

# 0. EXECUTION MODE

If environment variable is set:

```
AUTONOMOUS_MODE=1
```

The agent MUST:

* Execute without human clarification
* Fail fast on any uncertainty
* Never guess silently
* Never relax acceptance criteria
* Never continue after a failed validation
* Never skip regression
* Never rewrite historical state

---

# 1. ABSOLUTE RULES

1. All truth lives in:

    * git history
    * state/*.json
    * artifacts/*
2. One session = one check.
3. A check passes ONLY if:

    * Evidence file exists
    * Validation command succeeded
    * Smoke passed
4. If any validation fails → immediate termination.
5. If smoke fails after change → automatic rollback.
6. Checks are immutable.
7. If a check’s text changes → hash mismatch → abort execution.
8. Never proceed with dirty git state.
9. All executions must be reproducible from a clean clone.

---

# 2. DIRECTORY CONTRACT

Required structure:

```
/
  AGENT_HARNESS.md
  init.sh
  .harness/
    session_checklist.md
    tool_recipes.md
  state/
    work_queue.json
    feature_matrix.json
    progress.log
    integrity.json
  artifacts/
    runlogs/
    e2e/
    reports/
    exports/
  scripts/
    sql/
    http/
    ops/
  src/
  tests/
```

---

# 3. INTEGRITY PROTECTION SYSTEM

To prevent silent mutation:

## 3.1 integrity.json

Contains hashes of:

* feature_matrix.json (full file hash)
* each feature id + concatenated check steps hash
* work_queue.json hash

Example structure:

```json
{
  "feature_matrix_hash": "sha256:xxxx",
  "work_queue_hash": "sha256:xxxx",
  "feature_hashes": {
    "F-DATA-001": "sha256:yyyy"
  }
}
```

### Rules:

* On session start → recompute hashes
* If mismatch → ABORT
* Agent MUST NOT regenerate integrity.json unless explicitly in INITIALIZER mode

This prevents check rewriting.

---

# 4. SESSION EXECUTION (AUTONOMOUS STRICT FLOW)

The agent MUST execute this exact flow.

---

## STEP 1 — HARD STOP IF DIRTY

```
git status --porcelain
```

If not empty → ABORT.

---

## STEP 2 — INTEGRITY CHECK

* Recompute hashes of:

    * state/feature_matrix.json
    * state/work_queue.json
* Compare with state/integrity.json

If mismatch → ABORT.

---

## STEP 3 — BASELINE VERIFICATION

Run:

```
./init.sh smoke
```

If fails:

* Attempt automatic rollback to last commit:

  ```
  git reset --hard HEAD
  ```
* Re-run smoke.
* If still fails → ABORT.

No feature work allowed until smoke passes.

---

## STEP 4 — SELECT TARGET

From work_queue.json:

* Highest priority
* status = todo OR in_progress
* Not blocked
* Has at least one feature with passes=false

From feature_matrix.json:

* Select EXACTLY one check where passes=false.

Lock target internally.

---

## STEP 5 — IMPLEMENT MINIMAL CHANGE

Constraints:

* Only modify files required for that check.
* Do not preemptively solve future checks.
* Do not modify other features.

---

## STEP 6 — PRODUCE EVIDENCE

Timestamp format:

```
YYYYMMDD_HHMMSS
```

Evidence MUST be written before marking pass.

Evidence must match path declared in check exactly.

---

## STEP 7 — VALIDATION PHASE

Mandatory sequence:

1. Run specific validation (SQL/test/e2e/http).
2. Confirm evidence file exists.
3. Run:

   ```
   ./init.sh smoke
   ```
4. If feature has regression list:

    * Re-run those validations.

If ANY failure → automatic rollback:

```
git reset --hard HEAD
```

Re-run smoke.
Append failure to progress.log.
ABORT.

---

## STEP 8 — MARK PASS

Only if:

* Validation succeeded
* Smoke succeeded
* Evidence exists
* No regression failure

Then:

* Set check.passes = true
* If all checks true → set feature.passes = true
* Update work_item status if applicable

---

## STEP 9 — APPEND PROGRESS

Append STRICT entry to state/progress.log.

Include:

* Hash of feature before/after
* Evidence paths
* Exit codes
* Smoke result
* Regression result

---

## STEP 10 — COMMIT

Message format:

```
[AUTO] (<workstream>) <work_item>/<feature_id>: <check short name>
```

---

# 5. init.sh — AUTONOMOUS CONTRACT

Smoke MUST verify:

1. Toolchain exists
2. Dependencies installed
3. Build (if applicable)
4. Minimal test
5. Minimal Playwright smoke (if exists)
6. Exit 0 only if all above succeed

Smoke MUST log:

```
artifacts/runlogs/smoke_<timestamp>.txt
```

Smoke MUST fail on:

* missing tools
* test failure
* build failure
* e2e failure

---

# 6. PLAYWRIGHT AUTONOMOUS RULES

* Must have at least one `.smoke.spec.ts`
* Smoke run must use isolated output dir
* Must store:

    * report
    * trace OR screenshot

Failure to generate artifacts → fail session.

---

# 7. DATABASE AUTONOMOUS RULES

* All queries versioned in scripts/sql/
* Outputs timestamped
* No inline SQL execution without file
* No destructive queries unless work item explicitly allows

---

# 8. REGRESSION SYSTEM

Each feature may define:

```
"regression": ["F-001", "F-010"]
```

If feature marked pass:

* Automatically re-run regression feature validations
* If any fail → rollback and ABORT

No partial success allowed.

---

# 9. FAILURE HANDLING

If failure occurs:

1. Rollback:

   ```
   git reset --hard HEAD
   ```
2. Append failure entry to progress.log
3. Do NOT retry same check in same session
4. Exit session

---

# 10. AUTONOMOUS SAFETY GUARDS

The agent MUST NOT:

* Edit integrity.json
* Rewrite history
* Use force push
* Bypass smoke
* Modify more than one check per session
* Ignore regression failures
* Silence command errors

---

# 11. INITIALIZER MODE

If state directory missing:

Agent MUST:

1. Create full structure
2. Create ≥10 work items
3. Create ≥30 checks
4. Generate integrity.json with hashes
5. Create init.sh
6. Commit

Initializer MUST NOT implement features.

---

# 12. TERMINATION CONDITIONS

Session MUST terminate if:

* Smoke fails after rollback
* Integrity mismatch
* Git dirty
* Regression failure
* Evidence missing
* Hash mismatch
* Toolchain missing
* Unexpected runtime error

No continuation allowed.

---

# 13. SYSTEM PROPERTIES

This harness guarantees:

* Deterministic progress
* Tamper detection
* Automatic rollback
* Regression safety
* Session isolation
* Survivability under context loss
* Safe unattended execution

---

END OF SPEC

---
