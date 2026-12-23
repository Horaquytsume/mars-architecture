# Multi-Agent Refactoring System (MARS)

**Architecture Design Document · Supervisor–Worker Pattern · v1.0**

---

## 1. Purpose and Scope

MARS automates large-scale software refactoring — dependency upgrades, API migrations, pattern modernization, dead-code removal — across repositories that are too large for a single LLM context and too risky for a single unreviewed pass.

The system is built on a supervisor–worker topology: one Supervisor owns planning, state, and policy; a pool of stateless Workers each perform one bounded transformation and return a verifiable result. The design goal is not "an agent that edits code" but a system whose every edit is attributable, reversible, and provable.

### 1.1 Design goals

- **Determinism over autonomy.** The Supervisor never lets a Worker decide what to do next. Workers propose; the Supervisor disposes.
- **Every step is a transaction.** A refactoring unit either lands completely (edit + tests + commit) or leaves no trace.
- **Failure is a first-class state.** Retries, rollbacks, and escalations are normal transitions, not exception paths.
- **Resumability.** A run can be killed at any point and resumed from durable state without redoing completed work.
- **Human authority at the boundary.** The system may propose a merge; it may never merge to a protected branch unattended.

### 1.2 Non-goals

- Real-time pair programming or interactive editing.
- Semantic feature development (new behavior). MARS is behavior-preserving by contract; any diff that changes observable behavior is a defect.
- Replacing code review. MARS produces reviewable, atomic change sets; humans still approve.

---

## 2. System Overview

```
                        ┌──────────────────────────────────────────┐
                        │              CONTROL PLANE               │
                        │                                          │
   Repo / CI ──────────▶│  ┌────────────┐      ┌───────────────┐   │
   signals             │  │  Planner   │◀────▶│  Supervisor   │   │
                        │  │ (LLM)      │      │  (state owner)│   │
                        │  └────────────┘      └───────┬───────┘   │
                        │                              │           │
                        │        ┌─────────────────────┼─────┐     │
                        │        │   Scheduler / Router  │     │     │
                        │        └──┬───────┬───────┬────┘     │     │
                        └───────────┼───────┼───────┼──────────┘     │
                                    │       │       │
                    ┌───────────────▼─┐ ┌───▼─────┐ ┌▼──────────────┐
                    │  Worker: Analyze│ │ Worker: │ │ Worker: Verify│
                    │  (read-only)    │ │ Transform│ │ (tests, lint) │
                    └───────────────┬─┘ └───┬─────┘ └┬──────────────┘
                                    │       │        │
                        ┌───────────▼───────▼────────▼──────────┐
                        │        EXECUTION SANDBOX (per task)    │
                        │  git worktree · container · toolchain  │
                        └───────────────────┬───────────────────┘
                                            │
                        ┌───────────────────▼───────────────────┐
                        │           DURABLE STATE STORE          │
                        │  run state · task graph · artifacts    │
                        │  event log · checkpoints · leases      │
                        └───────────────────────────────────────┘
```

### 2.1 Component responsibilities

**Supervisor (control plane, single writer)** — Owns the run. It expands the plan into a task graph, dispatches tasks, validates Worker output against acceptance criteria, commits or rolls back, and records every transition. It is the only component allowed to mutate run state. It is deliberately not an LLM loop over free-form text: it is a deterministic state machine with LLM calls at two well-defined seams (planning and diagnosis).

**Planner (LLM, invoked by Supervisor)** — Turns a refactoring intent plus a repository map into a task graph. Called once at run start and again only on replan events. Output is schema-validated; invalid plans are rejected and retried with the validation error appended.

**Scheduler / Router** — Picks the next ready task, enforces concurrency limits and file-level locks, assigns a Worker, and manages leases and heartbeats. Deterministic, no LLM.

**Workers (stateless, disposable)** — Each Worker receives a task envelope, a scoped checkout, and a tool budget. It returns a structured result: patch, evidence, and a self-assessment. Workers have no memory between tasks and no ability to write run state. Worker types:

- **Analyze** — read-only. Builds the dependency/call graph, locates call sites, classifies risk. Output: findings + affected-file set.
- **Transform** — applies one refactoring unit. Output: unified diff + rationale + confidence.
- **Verify** — runs the acceptance suite (build, tests, linters, type checks, optional mutation/semantic checks). Output: pass/fail + logs + coverage delta.
- **Repair** — a Transform variant invoked with the failure evidence from a failed Verify, scoped to the failing unit only.

**Execution Sandbox** — One ephemeral container per task, backed by a git worktree at the task's base commit. No network egress by default; package installs go through an allowlisted proxy. Destroyed on task completion.

**Durable State Store** — The source of truth. Relational tables for run/task state plus an append-only event log and a content-addressed artifact store for patches and logs.

---

## 3. The Supervisor–Worker Protocol

### 3.1 Task envelope

Every dispatch is a self-contained, serializable message. A Worker needs nothing else.

```json
{
  "task_id": "t-0042",
  "run_id": "r-7f3a",
  "type": "transform",
  "unit": "migrate_requests_to_httpx",
  "base_commit": "9c1e4ab",
  "scope": {
    "files": ["src/api/client.py", "src/api/session.py"],
    "forbidden_paths": ["src/api/legacy/**"]
  },
  "acceptance": {
    "must_pass": ["pytest -q tests/api", "ruff check src/api"],
    "invariants": ["public_api_unchanged", "no_new_network_calls"]
  },
  "budget": { "max_tokens": 120000, "max_wall_seconds": 900, "max_tool_calls": 80 },
  "attempt": 1,
  "prior_failures": []
}
```

### 3.2 Result envelope

```json
{
  "task_id": "t-0042",
  "status": "success | failed | needs_human | budget_exhausted",
  "patch": "diff --git a/src/api/client.py ...",
  "evidence": {
    "commands": [{"cmd": "pytest -q tests/api", "exit": 0, "tail": "..."}],
    "files_touched": ["src/api/client.py"],
    "confidence": 0.86
  },
  "notes": "Replaced Session with httpx.Client; retry adapter preserved."
}
```

### Contract rules

- A Worker's `status: success` is a **claim, not a fact**. The Supervisor accepts it only after an independent Verify task passes on the patched tree.
- A patch touching a file outside `scope.files` is rejected outright — no partial acceptance.
- Workers never see the full run state, only their envelope. This keeps prompts small and prevents cross-task contamination.
- All Worker output is schema-validated before it reaches the Supervisor's state machine. Malformed output is a task failure, not a crash.

### 3.3 Dispatch loop

```python
while run is active:
    task = scheduler.next_ready()          # deterministic ordering
    if task is None: break
    lease = acquire(task, ttl=120s)
    result = dispatch(worker_pool, task, lease)
    if lease.expired(): requeue(task); continue
    verdict = supervisor.evaluate(task, result)
    supervisor.apply(verdict)              # commit | retry | rollback | escalate
    emit(event_log, task, verdict)
```

The Supervisor is single-threaded per run. Parallelism lives entirely in the Worker pool; this removes an entire class of race conditions from the control plane.

---

## 4. State Management

### 4.1 State model

State is split into three tiers with different durability and mutability guarantees.

**Tier 1 — Run state (mutable, transactional).** The current truth of the run. Stored in Postgres, updated only inside Supervisor transactions.

```sql
runs(id, intent, repo, base_commit, status, created_at, updated_at)
tasks(id, run_id, type, unit, status, attempt, max_attempts,
      base_commit, result_commit, lease_owner, lease_expires_at,
      payload_json, created_at, updated_at)
task_edges(run_id, from_task, to_task, kind)   -- depends_on | blocks | supersedes
locks(run_id, path_glob, task_id)              -- file-level mutual exclusion
```

**Tier 2 — Event log (append-only, immutable).** Every state transition is an event. The log is the audit trail and the replay source.

```sql
events(seq, run_id, task_id, type, payload_json, actor, created_at)
-- types: RUN_STARTED, TASK_DISPATCHED, TASK_SUCCEEDED, TASK_FAILED,
--        VERIFY_PASSED, VERIFY_FAILED, COMMIT_CREATED, ROLLBACK,
--        RETRY_SCHEDULED, ESCALATED, RUN_PAUSED, RUN_COMPLETED
```

**Tier 3 — Artifacts (content-addressed, immutable).** Patches, test logs, analysis reports, and checkpoints, keyed by SHA-256. Referenced from events and tasks; never mutated.

### 4.2 Task lifecycle

```
                 ┌──────────┐
                 │  PENDING │
                 └────┬─────┘
              deps met│
                 ┌────▼─────┐   lease lost    ┌──────────┐
                 │  READY   ├────────────────▶│ REQUEUED │
                 └────┬─────┘                 └────┬─────┘
              dispatch│                            │
                 ┌────▼─────┐                      │
                 │ RUNNING  │◀─────────────────────┘
                 └────┬─────┘
        ┌─────────────┼──────────────┐
   verified      failed/retryable   needs_human
        │             │              │
   ┌────▼────┐   ┌────▼────┐    ┌────▼──────┐
   │COMMITTED│   │ RETRY   │    │ ESCALATED │
   └─────────┘   └────┬────┘    └───────────┘
                      │ attempts exhausted
                 ┌────▼─────┐
                 │  FAILED  │
                 └──────────┘
```

`COMMITTED` and `FAILED` are terminal. `ESCALATED` is terminal for the automated run and hands off to a human queue.

### 4.3 Checkpointing and resumability

A checkpoint is written after every committed task: the run's task-graph frontier, the current integration branch SHA, and the set of completed task IDs. Checkpoints are cheap (a few hundred bytes) and idempotent.

On restart, the Supervisor:

1. Loads the latest checkpoint.
2. Reconciles against the event log — any event after the checkpoint is replayed to rebuild in-flight state.
3. Reclaims expired leases: tasks in `RUNNING` with a dead lease return to `READY` with attempt unchanged (a crash is not a failed attempt).
4. Resumes the dispatch loop.

Because Workers are stateless and patches are content-addressed, a resumed run never needs to re-derive a completed transformation — it re-attaches the stored patch.

### 4.4 Concurrency and isolation

- **File-level locks.** A task declares the paths it will touch; the Scheduler grants a lock on those globs. Two tasks that overlap cannot run concurrently. This is the primary defense against merge conflicts between parallel Workers.
- **Task graph ordering.** `depends_on` edges encode semantic ordering (e.g. "update the wrapper before migrating call sites"). The Scheduler only dispatches tasks whose dependencies are `COMMITTED`.
- **Integration branch.** Each committed task produces one commit on a per-run integration branch. Workers branch from the current integration head, so their patches apply cleanly by construction.
- **Bounded parallelism.** Default pool size 4–8, capped by repository size and CI capacity. The Supervisor never dispatches more tasks than it can verify.

---

## 5. Failure Recovery

Failures are classified before they are handled. The classification determines the recovery path, and it is made by the Supervisor from structured evidence — never by the Worker's own opinion.

### 5.1 Failure taxonomy

| Class | Examples | Detection | Recovery |
|---|---|---|---|
| Transient | Worker timeout, container OOM, API 429/5xx, lease expiry | Infrastructure signal | Retry same task, exponential backoff, no attempt penalty for infra faults |
| Contract | Malformed result JSON, patch outside scope, empty patch | Schema validation | Retry with the validation error appended to the envelope |
| Verification | Tests fail, lint errors, type errors, behavior change | Verify task | Repair task with failure evidence; then retry Transform |
| Semantic | Patch compiles but changes public API or observable behavior | Invariant checks, API diff, optional mutation testing | Roll back, escalate — do not retry blindly |
| Conflict | Patch does not apply, overlapping edits | `git apply` failure | Rebase onto current integration head; if still failing, re-plan the unit |
| Budget | Token/wall-clock/tool-call limit hit | Budget monitor | Split the unit into smaller tasks via Planner; retry children |
| Policy | Touches forbidden path, attempts network egress, edits tests to pass | Policy engine | Hard fail, escalate, flag the run |

### 5.2 Retry policy

Retries are bounded, differentiated, and evidence-carrying.

- **Max attempts per task:** 3 (configurable per unit type). Attempt 1 is the original; attempts 2–3 are repairs.
- **Backoff:** 2s, 8s, 30s with jitter for transient faults. Verification failures retry immediately — the failure is deterministic, waiting does not help.
- **Evidence injection.** Every retry envelope carries `prior_failures`: the failing command, its exit code, and the last N lines of output. A retry without new evidence is a wasted attempt.
- **No-progress detection.** If two consecutive attempts produce the same patch hash, the Supervisor stops retrying and escalates. Repeating an identical failure is not a retry, it is a loop.
- **Attempt accounting.** Infrastructure faults (timeout, OOM, lease loss) do not consume an attempt. Only contract, verification, and semantic failures do.

### 5.3 Rollback

Rollback is per-task and always available, because every task is a commit.

- **Task rollback:** `git revert` the task's commit on the integration branch, or reset to the pre-task checkpoint if the commit is the head. The task moves to `FAILED`; dependents are invalidated and returned to `PENDING`.
- **Cascade invalidation:** when a task fails permanently, every task that transitively depends on it is marked `BLOCKED`. The Supervisor then asks the Planner for a revised subgraph for the affected unit only — not a full re-plan.
- **Run rollback:** if the failure rate exceeds a threshold (default: >30% of tasks failed, or any policy violation), the run pauses and the integration branch is preserved for inspection. Nothing is merged.

### 5.4 Escalation

A task escalates to a human when: attempts are exhausted, a semantic or policy failure occurs, or the Worker returns `needs_human`. The escalation record contains the task envelope, all attempt patches, the failure evidence, and the Supervisor's diagnosis. The run continues with independent tasks; only the escalated unit's subtree is blocked.

### 5.5 Circuit breakers

- **Per-repository:** if a run produces more than N consecutive verification failures, pause the run and require human acknowledgement before resuming.
- **Per-worker-type:** if a Worker type's failure rate exceeds a threshold over a sliding window, the Scheduler stops dispatching that type and the run degrades to sequential mode.
- **Global:** a kill switch on the Supervisor halts dispatch, drains in-flight tasks, and checkpoints.

---

## 6. Verification and Safety

Verification is a separate Worker type, not a step inside Transform. This separation is the core safety property: **the agent that made the change is never the agent that certifies it.**

### Acceptance suite per task

- Build succeeds.
- Existing tests pass (the full suite for the touched package, plus a smoke subset of dependents).
- Linters and type checks pass with no new suppressions.
- Invariant checks: public API surface unchanged (unless the unit explicitly permits it), no new network calls, no test files modified, no new `# noqa`/`@ts-ignore`.
- Diff hygiene: patch size within the unit's expected bound; no unrelated files; no generated artifacts committed.

### Run-level gates

- Full test suite on the integration branch before any merge proposal.
- A human-readable change report: per-unit diff summary, verification evidence, and any escalated items.
- Merge to a protected branch is always a human action. MARS opens a pull request; it does not merge it.

---

## 7. Observability

- **Event log is the primary debugging surface.** Every decision is reconstructable from events plus artifacts.
- **Per-run metrics:** tasks committed/failed/escalated, retry rate, mean attempts per unit, verification pass rate, wall-clock per unit, token spend per unit.
- **Tracing:** each task carries a trace ID spanning dispatch → Worker → sandbox → Verify, so a slow or failing unit can be followed end to end.
- **Cost control:** token and tool-call budgets are enforced per task and aggregated per run; the Supervisor pauses the run when the run budget is exhausted.

---

## 8. Deployment Topology

- **Supervisor:** single process per run, backed by Postgres with advisory locks to guarantee single-writer semantics. Horizontally scalable across runs (one Supervisor per run), not within a run.
- **Worker pool:** stateless containers, autoscaled on queue depth. Each Worker is a thin agent runtime with a fixed tool set (read file, write file, run command, search) and no persistent credentials.
- **Sandbox:** one container per task, ephemeral, no egress by default, destroyed on completion. Repository access is a read-only clone plus a writable worktree.
- **State store:** Postgres for run/task state and events; object storage for artifacts. Both are the only durable components — everything else is replaceable.

---

## 9. Trade-offs and Open Questions

**Chosen: deterministic Supervisor, LLM only at planning and diagnosis.** This trades some adaptability for auditability. A fully LLM-driven orchestrator could handle novel failures more gracefully, but its decisions would be hard to reproduce and harder to bound. The design keeps the LLM where judgment is genuinely needed and makes everything else a state machine.

**Chosen: per-task commits on an integration branch.** This makes rollback trivial and parallelism safe, at the cost of a noisier history. Squashing happens at PR time.

**Open: semantic equivalence checking.** Invariant checks catch API and test regressions, but not all behavior changes. Mutation testing and differential testing are promising but expensive; the current design treats them as optional per-unit gates.

**Open: cross-repository refactors.** The task graph and locks are scoped to one repository. Multi-repo changes would need a coordination layer above the Supervisor — out of scope for v1.

**Open: cost of verification.** Running the full suite per task is the dominant cost. Incremental test selection (test impact analysis) is the obvious optimization and is deliberately left as a follow-up rather than baked into the contract.

---

## 10. Summary

MARS is a supervisor–worker system in which the Supervisor is a deterministic state machine that owns all state, and Workers are stateless, disposable executors of bounded tasks. State lives in three tiers — transactional run state, an append-only event log, and content-addressed artifacts — with checkpoints after every committed task for resumability. Failure recovery is a taxonomy, not an exception handler: transient faults retry with backoff, verification failures trigger evidence-carrying repairs, semantic and policy failures roll back and escalate, and every task is a commit that can be reverted. The safety property that makes the whole thing trustworthy is simple: the agent that changes the code is never the agent that certifies it, and no merge happens without a human.
