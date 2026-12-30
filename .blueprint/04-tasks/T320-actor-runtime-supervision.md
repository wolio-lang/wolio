# T320: Implement isolated actors, typed mailboxes and supervision trees

| Field | Value |
|---|---|
| Milestone | `M14` |
| Priority | `P0` |
| Depends on | T319 |
| Blocks | T312 |
| Acceptance families | V3-ACTOR, NATIVE; completes M14 |
| Bounded areas | `crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-runtime`, `crates/wolio-ir`, `crates/wolio-codegen`, `crates/wolio-verify`, `crates/wolio-diagnostics` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T320.md` |

## Objective

Implement isolated actors, typed mailboxes and supervision trees, following the Session 3 ADR-010 language amendment.
Existing task IDs and filenames remain stable for navigation; their former
C-glue/mock implementation instructions are replaced by this contract.

## Authority

- [CORE_V3.md](../02-specifications/language/CORE_V3.md)
- [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md)
- [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md)
- [IMPLEMENTATION_SPECIFICATION_V3.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md)
- [DIAGNOSTIC_SPEC.md](../02-specifications/verification/DIAGNOSTIC_SPEC.md)
- [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md)
- [EXECUTION_CONTRACTS.md](EXECUTION_CONTRACTS.md)

## Self-contained implementation context and normative scope

- Parse `actor Name(params) -> State { clauses init_block
  receive (state, msg: Msg) handler_block }` and `supervise`, `spawn`, `send`, `ask`
  according to CORE_V3. Initialization and handler results must be State.
- Implement ActorRef<Msg>, linear Reply<R>, ActorError and RestartStrategy with
  the exact fields/variants/rules in CORE_V3 §10–11. Messages are immutable closed
  values; only a one-shot reply field is exempt from the linear-value ban.
- Isolate private actor state and WASI instances. Each bounded mailbox runs one
  handler at a time. FIFO follows enqueue order; concurrent senders have no global
  order guarantee. Capture scheduling traces and use virtual time in verification.
- Actor::Spawn and Actor::Send effects and called-operation dependencies propagate
  from init/handler. Calls remain acyclic; actor message graphs may contain cycles.
- Supervise uses OneForOne, AllForOne, RestForOne; restart from the initial checkpoint,
  drop queued/in-flight messages and replies, retain mailbox identity, and respect
  max_restarts/window_ms. Scope exit joins/stops children and invalidates references.
- `send` returns MailboxFull/DeadActor; `ask` additionally returns Timeout and does
  not cancel already accepted work. Late replies are discarded; duplicate reply,
  reference escape, unsendable messages and unsupervised spawn reject statically
  with WOLIO-ACTOR-001. Deadlines prevent indefinite asks, not distributed deadlocks.
- Positive max_actors/max_mailbox_depth manifest quotas are mandatory. Capacity or
  restart exhaustion returns SupervisorExhausted and stops the affected subtree.
  Proposed quota increases require HUMAN_REQUIRED; runtime failure is not approval.
- Export actor state/message schemas, call/message edges and supervisor topology
  to the semantic graph and Context Spine. Add ActorSpawn/Send/Ask/SuperviseRegion
  IR and wolio_rt_actor_* ABI; T314 consumes these for tooling integration.
- T312 depends on this M14 gate; no prior task ID is reassigned.

Use the existing 14-crate dependency graph: diagnostics is a leaf; AST depends
on diagnostics; lexer/parser depend on AST/diagnostics; semantic owns resolver,
types, graph, contracts, effects, analyzer; runtime depends on AST/semantic/
diagnostics; verify consumes semantic/runtime; IR consumes semantic; codegen
consumes IR/runtime; agent consumes parser/semantic/verify. No LLVM dependency
outside codegen and no new crate cycle. Scope is limited to the listed areas;
other tasks consume these results instead of implementing a second model.

## Acceptance criteria

Positive and boundary:
- [ ] Sequential state transitions and typed request/reply work.
- [ ] Each restart strategy resets exactly the selected children in spawn order.
- [ ] Interpreter/native replay agrees for a recorded schedule and virtual clock.
- [ ] Scope exit releases all actors, replies and component resources.

Rejection and failure:
- [ ] Mutable/resource messages, reused replies, escaping references or unsupervised spawn fail WOLIO-ACTOR-001.
- [ ] Full mailbox, dead actor, timeout and exhausted supervisor produce their exact ActorError variants.
- [ ] External effects are not claimed rolled back by restart.
- [ ] A timeout, crash, or restart does not imply cancellation, automatic resend,
  or exactly-once delivery of an external financial effect; retry/deduplication
  needs an application-defined operation identity and retention scope.

Completion:
- [ ] Common gates pass and conformance evidence is recorded in the report.
- [ ] Version 1/2 execution remains unchanged; V3 syntax uses the version gate.

## Verification

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

These are future implementation checks, not checks executed during blueprint
preparation. Record actual fixture inputs, exits, and failures under the report
contract; missing runtimes/services are blocked evidence, never a simulated pass.

## Dependencies and open items

Depends on: T319; blocks: T312. No owner baseline acceptance is implied.

## Revision 3.0 candidate integration

Bind actor schedules/restart/late replies/quotas to schema-2 evidence and T025 host admission. Restart cannot undo an external effect or establish durable deduplication/ledger isolation. Required recovery uses the selected adapter identity/reconciliation policy. Generic ingress/pool/indefinite service lifetime is deferred; no hidden self-send loop is promised.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Revision 3.0 Session 7 actor restart, delivery, supervision, quota, and financial non-overclaim boundary (`ADR-020` / `ADR-021`)

- **Prior boundary:** Process-isolated `actor` state and WASI instances, sequential bounded FIFO mailboxes, typed `spawn`/`send`/`ask`/`Actor::reply`, `OneForOne`/`AllForOne`/`RestForOne` supervision trees, mandatory `max_actors`/`max_mailbox_depth` quotas, schedule/virtual-clock replay traces, and exclusion of external-effect rollback or `exactly-once`.
- **New boundary:** Consolidates `Domains 10–12, 18, 20, 21` and `S7-03` financial exclusions from `INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY`:
  1. **Actor restart & cleanup (`Domains 10, 21`):** Faulting handlers fail-stop without peer corruption; restarts reuse mailbox identity, reset private state to the initial checkpoint, isolate fresh WASI instances, **discard queued/in-flight messages**, **invalidate pending `Reply<R>`**, and never roll back, cancel, or auto-resend prior external effects. Supervisor scope exit stops/joins all children, drops queued messages and resources, and invalidates `ActorRef`s (`fail` if cleanup fails, `unknown` if ambiguous).
  2. **Message delivery & clock separation (`Domains 11, 18`):** Enforces single-message FIFO per runtime enqueue order; `ask` `timeout_ms` uses the **monotonic runtime clock** (virtual clock in verification), returns `ActorError::Timeout` **without retracting an enqueued message**, and discards late replies. `Actor::Send` is rejected inside `transaction(handle)` by default (`T311`).
  3. **Supervision quotas & financial boundary (`Domains 12, 20`, `S7-03`):** Missing `max_actors` or `max_mailbox_depth` denies execution; quota/window breach terminates the subtree with `SupervisorExhausted` without silent quota expansion (`HUMAN_REQUIRED` to raise manifest quotas). Post-crash financial recovery must query durable adapter state by `(tenant, namespace, operation_id)` (`T311`) under all six financial pillars—actor isolation never substitutes for database isolation (`Serializable`/`CAS`) or `exactly-once`. *(Note open staging conflict `C45-02` with `T308` regarding `"Actor::Spawn"`/`"Actor::Send"` in `[capabilities].allowed_effects`.)*
- **Owner:** `T320` (`crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-runtime`, `crates/wolio-ir`, `crates/wolio-codegen`, `crates/wolio-verify`, `crates/wolio-diagnostics`) for V3 actor concurrency, mailboxes, and supervision trees (`M14` completion).
- **Excluded owner:** Does not own `T077` optional bounded formal actor model checking (`M07-F`), `T311` durable transaction/idempotency adapters, `T314` `wolio fmt`/`wolio lsp` V3 parity (`M15`), or indefinite cross-scope daemon/pool lifetimes (`X9-04`, deferred).
- **Dependency:** Depends on `T319`; blocks `T312` (unchanged).
- **Diagnostic/response:** Retains static `WOLIO-ACTOR-001`, missing-quota execution denial, and closed runtime `ActorError::{MailboxFull, DeadActor, Timeout, SupervisorExhausted}`.
- **Evidence:** Schedule ordering, monotonic/virtual-clock configuration, restart strategy traces, mailbox/actor quota enforcement, and scope-exit cleanup receipts (`stage: actor` in `EVIDENCE_MODEL` schema 2).
- **Acceptance impact:** Embeds `S7-02`, `S7-04`, `S7-07`, `S7-11`, and `S7-13` into `V3-ACTOR` (`A11-08`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T319`, `T025` host admission, pinned LLVM/`clang` for M14 actor ABI parity, and coordinated resolution of `C45-02` with `T308`.
- **Compatibility rule:** Preserves zero shared mutable memory, zero `async`/`await` coloring, Context Spine schema-2 actor topology export, and closed wire schemas. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md).

## Revision 3.0 Session 9 `stage: "actor"` envelope v3 traces, post-restart `commit_unknown`, and `S9-09`/`S9-11` (`ADR-020` / `ADR-023`)

- **Prior boundary:** Process-isolated `actor` state/WASI instances, single-handler bounded FIFO mailboxes, monotonic/virtual-clock `ask` timeouts, `OneForOne`/`AllForOne`/`RestForOne` supervision trees with message drop and `Reply<R>` invalidation, mandatory `max_actors`/`max_mailbox_depth` quotas, and schema-2 `stage: actor` traces.
- **New boundary:** Produces `test_artifact` (`stage: "actor"`, recorded virtual-clock/schedule `trace_refs`, `cleanup_receipt_ref` verifying scope-exit child join/drop) and actor quota bindings (`target.profile_quotas_ref`) for `wolio.evidence-envelope` (`schema_version: 3`, `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§2, 5, 7, `S9-02`–`S9-04`): gates actor-using `G3` and **`G5-FINANCIAL` (`financial_deployment`)** workloads; enforces `S9-09` (`commit_unknown`: actor crash, `ask` timeout, or supervisor restart after an external commit dispatch never claims rollback, cancellation, or `exactly-once` and keeps financial status `"unknown"` with preserved `(tenant, namespace, operation_id, payload_digest)` until durable adapter reconciliation + independent oracle check); and enforces `S9-11` (`concurrency_race`: deterministic virtual-clock replay of concurrent sender enqueue races, `ActorError::Timeout` without message retraction, late-reply discard, and `Reply<R>` invalidation across restarts).
- **Owner:** `T320` (`crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-runtime`, `crates/wolio-ir`, `crates/wolio-codegen`, `crates/wolio-verify`, `crates/wolio-diagnostics`) for V3 actor runtime, supervision, and `stage: "actor"` trace production (`M14` completion).
- **Excluded owner:** Does not own `T032` global envelope normalization/aggregation, `T311` durable database transaction/idempotency adapters, `T077` optional bounded formal actor model checking (`M07-F`), `T314` V3 `fmt`/`lsp` parity, or external operator `G5` deployment authority.
- **Dependency:** Depends on `T319`; blocks `T312` (unchanged).
- **Diagnostic/response:** Retains `WOLIO-ACTOR-001`, closed `ActorError::{MailboxFull, DeadActor, Timeout, SupervisorExhausted}`, and feeds `WOLIO-ASSURANCE-001` (unresolved post-restart `commit_unknown` or `stage_not_run`) and `execution_input_changed` / `target_or_quota_changed` invalidation triggers to `T032`.
- **Evidence:** Deterministic `stage: "actor"` `test_artifact` schedule/virtual-clock/restart traces, `max_actors`/`max_mailbox_depth` quota receipts, and scope-exit `cleanup_receipt_ref` records consumed by `T032`.
- **Acceptance impact:** Directly anchors `S9-09` (actor crash/timeout/restart after commit attempt preserves `commit_unknown` and blocks `G3`/`G5-FINANCIAL`) and `S9-11` (actor mailbox enqueue race, non-cancelling `ask` timeout, late-reply discard, and restart `Reply<R>` invalidation) in `V3-ACTOR` (`A11-08`, `S7-04`/`07`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T319`, `T025` host admission, pinned LLVM/`clang` for M14 actor ABI parity, and coordinated resolution of `C45-02` with `T308`.
- **Compatibility rule:** Supports both `evidence: 2` and coordinated `evidence: 3` envelopes while preserving Context Spine schema-2 actor topology export and open conflict `C45-02`. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md).

## Revision 3.0 Session 11 `C45-02` `[capabilities]` coordination with `T308` (`ADR-020` / `ADR-025`)

- **Prior boundary:** `T320` required `Actor::Spawn` and `Actor::Send` in operation/actor `effects [...]` and `max_actors`/`max_mailbox_depth` quotas without specifying whether `T308` or `T320` registered `"Actor::Spawn"`/`"Actor::Send"` in `[capabilities].allowed_effects` (`C45-02`).
- **New boundary:** Coordinates with `T308`'s Session 11 `C45-02` revision under `ADR-025` (`S11-02`): `T308` recognizes all 11 `CORE_V3` §5 `[capabilities].allowed_effects` identifiers up front (including `"Actor::Spawn"` and `"Actor::Send"`), while `T320` consumes that manifest authorization and retains exclusive ownership of `actor`/`receive`/`spawn`/`send`/`ask`/`supervise` AST, typing (`WOLIO-ACTOR-001`), runtime isolation, supervision trees, quotas, and `V3-ACTOR` fixtures.
- **Owner:** `T320` (`crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-runtime`, `crates/wolio-ir`, `crates/wolio-codegen`, `crates/wolio-verify`, `crates/wolio-diagnostics`).
- **Excluded owner:** Does not reimplement `[capabilities]` manifest parsing (`T308`), transaction rollback (`T311`), Critic `property` fuzzing (`T312`), or formal bounded model checking (`T077`).
- **Dependency:** Depends on `T319`; blocks `T312` (unchanged).
- **Diagnostic/response:** Retains `WOLIO-ACTOR-001`, `WOLIO-EFFECT-001` (consuming `T308`), typed `ActorError::{MailboxFull, DeadActor, Timeout, SupervisorExhausted}`, and `WOLIO-ASSURANCE-001`.
- **Evidence:** `V3-ACTOR` capability-checked spawn/send, virtual-clock schedule, restart-strategy, and cleanup trace envelopes (`stage: actor`) in `.execution/reports/T320.md`.
- **Acceptance impact:** Closes `C45-02` cleanly across `T308` and `T320`.
- **Prerequisites:** Accepted Revision 3.0 baseline, `T319`, `T025` host quotas, and pinned LLVM/`clang` toolchain.
- **Compatibility rule:** Preserves `CORE_V3` §5 and §10–11 without adding new syntax or wire keys. Authority: [CORE_V3](../02-specifications/language/CORE_V3.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md), [PREP-0045-runtime-boundary-conflicts](../../.execution/blockers/PREP-0045-runtime-boundary-conflicts.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T320` (`crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-runtime`, `crates/wolio-ir`, `crates/wolio-codegen`, `crates/wolio-verify`, `crates/wolio-diagnostics`).
- **Excluded owner:** Manifest `[capabilities]` parsing (`T308`, `C45-02` resolved), transactions (`T311`), Critic `property` fuzzing (`T312`), bounded formal actor model checking (`T077`), and post-V3 distributed multi-node clustering (`E04`).
- **Semantic scope:** Process-isolated `actor`s with sequential bounded FIFO mailboxes, linear one-shot `Reply<R>`, supervised `spawn`/`send`/`ask`, `supervise` (`OneForOne`/`AllForOne`/`RestForOne`), monotonic runtime / deterministic virtual verification clock separation, mandatory positive `max_actors`/`max_mailbox_depth` quotas, scope-exit cleanup, and `stage: actor` evidence envelopes.
- **Diagnostic/response:** Owns `WOLIO-ACTOR-001` (invalid state/message, unsendable handle, duplicate `Reply`, unsupervised `spawn`, escaped `ActorRef`); surfaces typed `ActorError::{MailboxFull, DeadActor, Timeout, SupervisorExhausted}`, `WOLIO-EFFECT-001`, and `WOLIO-ASSURANCE-001`.
- **Evidence:** Schedule-order traces, monotonic/virtual-clock configs, restart-strategy outcomes, quota/cleanup receipts, and `stage: actor` `wolio.evidence-envelope` v3 records (`V3-ACTOR`, `A11-08`, `S7-07`/`11`/`13`, `S9-09`/`11`) in `.execution/reports/T320.md`.
- **Positive acceptance:** Sequential state transitions, typed `send`/`ask`/`Reply<R>`, all three supervision restart strategies in spawn order, deterministic virtual-clock replay, and clean scope-exit teardown pass in interpreter and native builds.
- **Negative acceptance:** Mutable/resource/WIT messages, reused `Reply<R>`, escaping `ActorRef`, unsupervised `spawn` (`WOLIO-ACTOR-001`), missing quotas, mailbox overflow/dead-actor/timeout/exhausted-supervisor errors, and claiming external rollback or `exactly-once` on restart fail.
- **Limitations:** Single-node isolated actor runtime (`Plane 2`) only; restart never cancels or rolls back emitted external effects (`commit_unknown` requires durable reconciliation), concurrent senders are not globally deterministic without recorded schedule traces, and `T320` is empirical tracing rather than `T077` temporal model checking.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T319`, `T025` host quotas, and pinned LLVM/`clang` toolchain.
- **Dependency:** Depends on: `T319`; blocks: `T312` (completes M14).
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
