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
