# Industrial Autonomous Agent Harness (Production-Grade)

---

# 0. EXECUTION MODE

If:

```
AUTONOMOUS_MODE=1
```

System runs in full industrial mode.

No human confirmation allowed.
All state must survive crash/restart.

---

# 1. CORE PRINCIPLES

System must guarantee:

* Determinism
* Idempotency
* Tamper resistance
* Regression safety
* Crash recovery
* Reproducibility
* Minimal blast radius per session

---

# 2. SYSTEM STATE MACHINE

Each session follows strict state transitions:

```
IDLE
  ↓
VERIFY_ENV
  ↓
VERIFY_INTEGRITY
  ↓
SELECT_TARGET
  ↓
EXECUTE_INCREMENT
  ↓
VALIDATE
  ↓
REGRESSION_CHECK
  ↓
COMMIT
  ↓
IDLE
```

If any state fails → transition to:

```
ROLLBACK → LOG_FAILURE → IDLE
```

No skipping states allowed.

---

# 3. FILE STRUCTURE (INDUSTRIAL)

```
/
  AGENT_HARNESS.md
  init.sh
  autonomous.sh

  state/
    work_queue.json
    feature_matrix.json
    progress.log
    integrity.json
    scheduler_state.json
    backoff_state.json
    evidence_chain.json

  artifacts/
    runlogs/
    e2e/
    reports/
    exports/

  scripts/
    sql/
    http/
    ops/

  .harness/
    session_checklist.md
    tool_recipes.md
```

---

# 4. CHECK SIGNATURE PROTECTION

Each feature check must include immutable signature:

Example entry:

```json
{
  "id": "F-001",
  "work_item": "W-001",
  "type": "analysis",
  "description": "DAU reconciliation",
  "signature": "sha256:<hash_of_step_text>",
  "checks": [
    {
      "step": "Run SQL and diff < 1%",
      "signature": "sha256:<hash_of_step>",
      "evidence": "artifacts/reports/dau.md",
      "passes": false
    }
  ],
  "passes": false
}
```

### Rules

* Signature = sha256(step text)
* On session start:

    * Recompute all signatures
    * If mismatch → ABORT
* Agent may NOT regenerate signature unless in initializer mode

This prevents silent requirement mutation.

---

# 5. EVIDENCE CHAIN (IMMUTABLE PROOF GRAPH)

`state/evidence_chain.json` records:

```json
{
  "F-001": {
    "check_1": {
      "timestamp": "...",
      "evidence_hash": "sha256:...",
      "smoke_hash": "sha256:...",
      "parent_commit": "abc123"
    }
  }
}
```

Rules:

* Evidence file must be hashed
* Hash stored in evidence_chain
* If evidence file changes → integrity violation
* Parent commit recorded for traceability

---

# 6. SCHEDULER SYSTEM

`scheduler_state.json`

Tracks:

* last executed feature
* execution count
* starvation counter
* priority decay

### Priority Algorithm

Effective priority:

```
effective_priority =
  base_priority_weight
  + starvation_bonus
  - failure_penalty
  + dependency_bonus
```

Where:

* P0 = 100
* P1 = 75
* P2 = 50
* P3 = 25

Starvation bonus:

+5 per skipped cycle (max 30)

Failure penalty:

-10 per failure

Dependency bonus:

+20 if unblocks >2 work items

Scheduler MUST select highest effective priority.

---

# 7. BACKOFF SYSTEM

`backoff_state.json`

Tracks failed checks:

```json
{
  "F-001:Run SQL": {
    "fail_count": 3,
    "next_allowed_after": "timestamp"
  }
}
```

Backoff policy:

* 1st fail → 1 cycle delay
* 2nd fail → 2 cycles
* 3rd fail → 4 cycles
* 4th fail → mark blocked

Blocked features must not be retried automatically.

---

# 8. AUTONOMOUS DRIVER (autonomous.sh)

Driver loop:

```
while true:
  run one full session
  sleep N seconds
```

Required properties:

* Hard exit on integrity failure
* Auto-rollback on validation failure
* No infinite retry on same failing check
* Respect backoff_state
* Persist scheduler_state after each cycle

---

# 9. EXECUTION FLOW (STRICT)

## 1. VERIFY_ENV

* Toolchain present
* Required binaries available
* Disk writable

Failure → TERMINATE

---

## 2. VERIFY_INTEGRITY

* Hash work_queue.json
* Hash feature_matrix.json
* Verify signatures
* Verify evidence_chain hashes
* Ensure git clean

Failure → TERMINATE

---

## 3. SELECT_TARGET

* Compute effective priority
* Exclude blocked
* Exclude backoff pending
* Select exactly one check

---

## 4. EXECUTE_INCREMENT

* Minimal change only
* No multi-check work
* No speculative implementation

---

## 5. VALIDATE

* Run specific validation
* Run smoke
* Ensure evidence exists
* Hash evidence
* Store in evidence_chain

Failure → ROLLBACK

---

## 6. REGRESSION_CHECK

* For any feature listing regression:

    * re-run validations
* If any fail → ROLLBACK

---

## 7. COMMIT

Message format:

```
[AUTO-PROD] (<workstream>) <work_item>/<feature>: <check>
```

---

# 10. ROLLBACK MECHANISM

If failure:

```
git reset --hard HEAD
```

Re-run smoke.

If smoke fails → HARD STOP.

Log failure in progress.log.

Update backoff_state.

---

# 11. INIT.SH INDUSTRIAL SMOKE

Must verify:

* Dependency install
* Lint (if exists)
* Unit test (minimal)
* Single Playwright smoke spec
* DB connectivity test (if configured)
* Return 0 only if all succeed

Smoke must generate:

```
artifacts/runlogs/smoke_<timestamp>.txt
```

Smoke log must be hashed into evidence_chain when successful session ends.

---

# 12. CONCURRENCY RULES

Autonomous system must enforce:

* Single process lock file:

  ```
  state/.lock
  ```
* If lock exists and PID active → abort new execution

Prevents double execution.

---

# 13. SAFETY BOUNDARIES

System MUST NOT:

* Force push
* Rewrite history
* Delete artifacts
* Modify integrity.json
* Modify signatures
* Modify evidence_chain entries retroactively
* Execute destructive DB queries unless explicitly defined

---

# 14. CRASH RECOVERY

On restart:

* Recompute integrity
* Resume scheduler_state
* Skip partially executed feature unless fully committed
* Never assume in-memory state

---

# 15. GUARANTEES

This industrial harness guarantees:

* Long-running unattended safe execution
* No silent requirement drift
* No false positives
* Regression containment
* Controlled retry strategy
* Traceable evidence graph
* Deterministic state transitions

---

# 16. SYSTEM IDENTITY

This harness behaves as:

A deterministic state machine
with cryptographic requirement protection
and reproducible proof chain

for autonomous agent execution at production scale.

---

END OF INDUSTRIAL SPEC

---
