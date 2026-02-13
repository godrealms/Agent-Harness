# Agent Operating System — Deterministic Autonomous Execution Kernel

---

# 0. SYSTEM IDENTITY

Agent OS is:

* A deterministic execution kernel
* A DAG-based task scheduler
* A cryptographically protected assertion engine
* A reproducible evidence ledger
* A regression propagation system
* A crash-safe autonomous runtime

It behaves more like:

> Git + Make + CI + Database + State Machine
> fused into a self-healing AI execution core.

---

# 1. CORE ARCHITECTURE

Agent OS consists of five subsystems:

```
1. Execution Kernel
2. Task Graph Engine (DAG)
3. Assertion Engine
4. Evidence Ledger
5. Scheduler & Backoff Controller
```

---

# 2. EXECUTION KERNEL

The kernel is a strict state machine:

```
BOOT
  ↓
LOAD_STATE
  ↓
VERIFY_INTEGRITY
  ↓
PLAN_NEXT_NODE
  ↓
EXECUTE_NODE
  ↓
ASSERT
  ↓
PROPAGATE
  ↓
COMMIT
  ↓
SLEEP
  ↓
BOOT
```

If failure at any stage:

```
ROLLBACK
  ↓
RECORD_FAILURE
  ↓
BACKOFF
  ↓
SLEEP
```

No direct transitions allowed.

---

# 3. TASK GRAPH ENGINE (DAG)

Unlike basic harness systems, Agent OS uses a full DAG.

## 3.1 Graph Model

Each task is a node:

```
Node:
  id
  type (code|analysis|process|automation)
  inputs[]
  outputs[]
  assertions[]
  depends_on[]
  unlocks[]
  priority
```

Graph is stored in:

```
state/task_graph.json
```

### Example

```json
{
  "nodes": [
    {
      "id": "N-DAU-RECON",
      "type": "analysis",
      "depends_on": ["N-DB-CONNECT"],
      "assertions": ["A-DAU-DIFF"],
      "priority": 90
    }
  ]
}
```

---

## 3.2 DAG Properties

* No cycles allowed
* On boot → graph must be topologically validated
* If cycle detected → HARD STOP

---

# 4. ASSERTION ENGINE

Assertions replace simple "checks".

Each assertion is:

```
Assertion:
  id
  expression
  evidence_path
  signature
  state (pending|pass|fail)
```

Stored in:

```
state/assertions.json
```

---

## 4.1 Assertion Types

* File existence
* Command exit code
* SQL numeric threshold
* JSON schema validation
* HTTP status validation
* Playwright report success
* Text pattern match
* Custom script

Example:

```json
{
  "id": "A-DAU-DIFF",
  "expression": "sql_diff < 0.01",
  "evidence_path": "artifacts/reports/dau.md",
  "signature": "sha256:....",
  "state": "pending"
}
```

---

## 4.2 Assertion Execution Model

Execution steps:

1. Generate evidence
2. Evaluate expression
3. Update assertion state
4. Hash evidence
5. Append to ledger

If any assertion fails → ROLLBACK.

---

# 5. EVIDENCE LEDGER (PROOF CHAIN)

Agent OS uses an append-only ledger:

```
state/ledger.log
```

Each entry:

```
timestamp
node_id
assertion_id
evidence_hash
commit_hash
previous_ledger_hash
current_ledger_hash
```

This forms a hash chain (blockchain-like).

Tampering detection guaranteed.

---

# 6. REGRESSION PROPAGATION SYSTEM

When a node changes:

1. Mark its unlocks[] nodes as “dirty”
2. Dirty nodes must re-evaluate assertions
3. Propagation continues downstream

Algorithm:

```
on node_pass:
  for each child in unlocks:
      mark child.dirty = true
```

Dirty nodes cannot be considered valid until re-asserted.

---

# 7. SCHEDULER

Scheduler operates on DAG frontier.

Eligible nodes:

* All dependencies passed
* Not dirty
* Not in backoff
* Not blocked

Scoring function:

```
score =
  base_priority
  + starvation_bonus
  - failure_penalty
  + dependency_weight
  - regression_cost
```

Node with highest score executes next.

---

# 8. BACKOFF CONTROLLER

On repeated failure:

```
fail_count++
delay = 2^fail_count cycles
```

Stored in:

```
state/backoff.json
```

If fail_count > 5 → node.blocked = true

---

# 9. CRASH RECOVERY

On boot:

1. Recompute:

    * DAG integrity
    * Assertion signatures
    * Ledger chain
2. If mismatch → HARD STOP
3. Resume from last committed node
4. Re-evaluate dirty nodes

System is stateless between sessions except for state files.

---

# 10. EXECUTION ISOLATION

Each node execution:

* Must run in isolated workspace
* Must produce versioned artifacts
* Must not modify unrelated nodes
* Must commit atomically

Atomicity guarantee:

Node either fully passes and commits
OR fully rolls back.

No partial state allowed.

---

# 11. PLAYWRIGHT INTEGRATION (NODE TYPE: automation)

Node must:

* Execute single spec or flow
* Store artifacts in unique directory
* Produce assertion:

    * status=passed
    * report exists

---

# 12. DATABASE INTEGRATION (NODE TYPE: analysis)

Rules:

* SQL saved under scripts/sql
* Output saved
* Assertion verifies:

    * threshold condition
    * row count condition
    * schema condition

Destructive operations require explicit node flag:

```
"destructive": true
```

Otherwise forbidden.

---

# 13. PROCESS NODES (CS)

Assertions verify:

* SOP file exists
* Contains required scenario markers
* Contains exception markers
* Contains compliance keywords

Assertion engine performs pattern matching.

---

# 14. AUTONOMOUS RUNTIME LOOP

Agent OS runtime:

```
while true:
  BOOT
  LOAD_STATE
  VERIFY_INTEGRITY
  VALIDATE_GRAPH
  SELECT_NODE
  EXECUTE_NODE
  ASSERT
  PROPAGATE
  COMMIT
  SLEEP
```

Sleep interval configurable.

Lock file required:

```
state/.kernel_lock
```

---

# 15. SYSTEM INVARIANTS

At all times:

* DAG is acyclic
* Ledger chain is intact
* Assertions immutable
* Evidence hash matches
* Git clean between cycles
* No node half-executed

---

# 16. WHAT THIS ENABLES

This architecture enables:

* Fully unattended long-term execution
* Self-healing regression propagation
* Cryptographically verifiable requirement stability
* Deterministic incremental improvement
* Safe large-scale automation
* Resilience to context resets
* Formal correctness guarantees (pragmatic)

---

# 17. SYSTEM MODEL

This is no longer a “harness”.

It is:

> A deterministic assertion-driven autonomous execution kernel
> operating on a DAG of verifiable work units
> with cryptographic integrity and rollback safety.

---

END OF AGENT OS SPEC

---
