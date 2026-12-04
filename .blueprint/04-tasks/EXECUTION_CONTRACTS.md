`.blueprint/04-tasks/EXECUTION_CONTRACTS.md`
# V1–V3 task execution rules

Shared rules for every registered Wolio task across V1 (`T001`–`T074`), V2
(`T201`–`T216`), and V3 (`T301`–`T320`). Every V1 (`T001`–`T074`), V2
(`T201`–`T216`), and V3 (`T301`–`T320`) task's complete contract lives in its
own self-contained file registered in [task-index.md](task-index.md) (with
milestones also summarized in [V1-TASKS.md](V1-TASKS.md), [V2-TASKS.md](V2-TASKS.md), and
[V3-TASKS.md](V3-TASKS.md)). Actual readiness and live states belong only to
`.execution/task-status.md`.

## 1. Self-contained task execution principle

Every task file is engineered so an AI coding agent or human engineer can execute
that single task **without reading the entire repository**:
- Each task file embeds its **Self-contained implementation context** (exact
  crate path, allowed Cargo dependencies, required AST/data structures, exact
  diagnostic codes, and CLI/JSON behavior).
- You only need to read:
  1. `.execution/current-state.md` and `.execution/task-status.md` (to confirm readiness),
  2. The assigned task file (`04-tasks/Tnnn-*.md`), and
  3. Only if a deeper grammar/protocol edge case is needed, the specific normative
     file linked under `## Authority`.

## 2. Single source per fact

| Fact | Sole source |
|---|---|
| Language, protocol, package, and evidence behavior | Normative documents listed in [../DOCUMENT_AUTHORITY.md](../DOCUMENT_AUTHORITY.md) |
| Acceptance family definitions | [../05-quality/ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) |
| Milestone order and milestone gates | [../06-project-management/DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md) |
| One task's objective, scope, dependencies, self-contained rules, and verification | That task's individual contract file (`04-tasks/Tnnn-*.md`) as sole normative authority (`task-index.md`, `V1-TASKS.md`, `V2-TASKS.md`, `V3-TASKS.md` are non-normative indexes) |
| Task ID allocation and file location | [task-index.md](task-index.md) |
| Live status, blockers, decisions, and evidence | Repository `.execution/` |

On any difference between a task summary and a cited normative specification, stop
the affected task, record the exact conflict under `.execution/blockers/`, and
fix it in one documentation amendment.

## 3. Task registry, version blocks, and bug-fix control

- **Numbering blocks:**
  - **V1 (`M01`–`M07`):** `M01` `T001`–`T019`, `M02` `T020`–`T029`, `M03` `T030`–`T039`, `M04` `T040`–`T049`, `M05` `T050`–`T059`, `M06` `T060`–`T069`, `M07` `T070`–`T079`.
  - **V2 (`M08`–`M11`):** `M08` `T201`–`T203` (V1 Bug-Fix Gate), `M09` `T204`–`T208` (Finite Streams & Collections), `M10` `T209`–`T212` (Predicates, Architecture & Agent v2), `M11` `T213`–`T216` (V2 Native & Benchmark).
  - **V3 (`M12`–`M15`):** `M12` `T301`–`T303` (V2 Bug-Fix & Perf Gate), `M13` `T304`–`T307` (`std::*` & `Secret<T>`), `M14` `T308`–`T311`, `T316`–`T320` (Capability I/O, Transactions, WASI & Actors), `M15` `T312`–`T315` (Property Fuzzing & V3 Release).
- **Bug-fix records (`BUG-nnnn`):** Defects discovered during or after a task use
  `.execution/reports/BUG-nnnn.md` and must add a permanent failing-then-passing
  regression fixture under `tests/conformance/regressions/BUG-nnnn/`.
- IDs are never reused or renumbered. ADR-010 amends the existing feature contracts
(notably T044, T206, T309, and T316–T320) in place; legacy filenames remain navigation keys.
T206 is the Functional Stream Combinator contract despite its historical filename;
T309 is the schema/sandbox contract despite its historical mock filename; T316–T319
are the WASI/WIT contracts despite their historical foreign/mock filenames. Every behavior has exactly one
  implementing task. When a later task needs an earlier task's analysis, it
  consumes that analysis instead of reimplementing it.

## 4. Common gates

Every Rust work unit runs:
- `cargo fmt --all -- --check`
- `cargo clippy --workspace --all-targets -- -D warnings`
- `cargo test --workspace`
(`T001` additionally runs `cargo check --workspace`).
Store compiler conformance fixtures under `tests/conformance/<family>/`, executed
by host-side tests through the real frontend/runtime. Keep tests independent of
network except explicitly marked Git integration tests with controlled local
repositories and V3 Stage 2 local ephemeral database/HTTP sandboxes. Integration
requires the EVIDENCE_MODEL lifecycle, pinned images and cleanup evidence; missing
Docker/services never count as a pass. Never require production credentials in CI.

## 5. Readiness and report contract

`READY` means the task contract exists, every `Depends on` task is `DONE`, and
the owner baseline for that version is accepted in `.execution/baseline-acceptance.md`.
Missing external prerequisites (LLVM toolchain for `M05`, model API access/budget
for `T034`/`M06`, owner license decision for `T074`) make the task `BLOCKED` with
a record under `.execution/blockers/`; they never permit simulated evidence.

Record implementation reports in `.execution/reports/Tnnn.md` and preparation
reports in `.execution/reports/PREP-nnnn.md`: task ID, baseline identity, changed
paths, implemented behavior, commands/exit results, fixture families, limitations,
and follow-up.

## Session 2 assurance and release rules

Every task that produces evidence names the obligation scope, enforcing component,
method, normalized snapshot, dependency closure, policy/oracle, toolchain,
adapter, inputs, and status. Changed bound inputs invalidate dependent evidence;
missing, failed, `not_run`, or required `unknown` records block the applicable
task gate. Implementation agents cannot weaken or replace owner policy/oracles to
obtain a pass. Source mutation acceptance, Wolio toolchain release, and financial
application deployment are separate decisions; task completion or a compiler
check never authorizes deployment. These rules extend EVIDENCE_MODEL,
APPROVAL_MATRIX_V1, LOCAL_PROTOCOL_V1, and RELEASE_CRITERIA without adding a
parallel evidence model or mandatory human code review.

## Session 3 financial execution rules

Financial task evidence must identify currency/policy inputs, the production
enforcer for any cross-record ledger invariant, and the resource adapter's
transaction scope. `Decimal` remains unitless fixed-scale 6 with explicit
rounding. Transaction outcomes distinguish rejection, rollback, rollback failure,
commit, and commit unknown; a timeout after a commit attempt is not payment
failure. Direct external effects are rejected inside a transaction unless a
future adapter declares deferred/compensating behavior. Retry claims bind an
operation identity, namespace, and retention interval; actor restart and crash
recovery do not imply cancellation or exactly-once effects. Persisted replay binds
schema ID/version, canonical encoding hash, and an explicit migration rule.
Missing policy, enforcer, adapter capability, or replay evidence is unknown and
blocks the relevant gate. These are documentation rules only until the owning
tasks become ready; no task status changes follow from them.
