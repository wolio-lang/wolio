`.blueprint/04-tasks/T313-agent-protocol-v3-mutations.md`
# T313: Upgrade Agent Protocol to v3 (WIT, actors, schema environments and properties)

| Field | Value |
|---|---|
| Milestone | `M15` |
| Priority | `P0` |
| Depends on | T312 |
| Blocks | T314 |
| Acceptance families | V3-FUZZ, AGENT |
| Bounded areas | `crates/wolio-agent`, `crates/wolio-semantic` (submodule `analyzer`) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T313.md` |

## Objective

Support protocol_version 3 and wolio.mutation.v3 for the complete revised V3
language, preserving transactional planning, MCTS rollback, approvals, and CAS.

## Authority

- [CORE_V3.md](../02-specifications/language/CORE_V3.md)
- [MUTATION_SCHEMA_V1.md](../02-specifications/protocol/MUTATION_SCHEMA_V1.md)
- [LOCAL_PROTOCOL_V1.md](../02-specifications/protocol/LOCAL_PROTOCOL_V1.md)
- [APPROVAL_MATRIX_V1.md](../02-specifications/protocol/APPROVAL_MATRIX_V1.md)
- [IMPLEMENTATION_SPECIFICATION_V3.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md)
- [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md)

## Self-contained implementation context

- Extend existing protocol envelopes with version 3; retain version 1/2 isolation.
  Hash plans using length-prefixed wolio.mutation.v3, base_snapshot and canonical
  JSON params. AST payloads and canonical `code: string` parse to the same plan;
  raw text/regex patches remain forbidden.
- Resource declarations carry name/public; parameters carry value/resource mode;
  operation clauses include modifies. Old/transaction nodes carry expression or
  handle/block. Property nodes carry target, parameters, optional where, TestEnv
  and body. TestEnv is absent, schema(id) or sandbox(profile).
- WitImport nodes carry alias/component ID and resource/operation projections.
  Actor nodes carry name/public/parameters/state_type/clauses/init/message_type/
  receive bindings/handler. Supervise nodes carry strategy/restart count/window/
  body; spawn/send/ask carry the corresponding CORE_V3 argument expressions.
  No foreign_type, foreign_op or with_mock mutation nodes are valid.
- Typed payload validation must match parser-produced AST exactly, including
  source spans, nominal refinements, WIT ownership, Reply linearity and fixed widths.
  Existing wolio-agent dependencies remain parser/semantic/verify/diagnostics.
- Internal frame, actor, property and WIT binding edits within the envelope are
  AUTO, nonbreaking exported additions POST_REVIEW. HUMAN_REQUIRED is limited
  to external grant escalation, external public schema breakage and quota increases.
  No approval can waive a failed language or evidence check.
- Run global regression plus adversarial fuzzing on the staged candidate before
  apply/finalize; run required integration profiles before finalization. Missing
  required evidence blocks, and failed branches roll back without changing live
  sources. Record Critic provenance; implementation authors cannot certify their
  own oracle or erase required verification obligations.
- Export actor/WIT/refinement graph changes to the snapshot-bound Context Spine;
  reject stale plans and redact Secret values from logs and counterexamples.

## Acceptance and verification

- [ ] Both AST and code payloads produce identical semantic plans for every V3 construct.
- [ ] Version 1/2 reject V3 payloads before staging; legacy C-FFI/mock nodes reject.
- [ ] Internal changes remain AUTO; each of the three escalation triggers requires a valid bound approval.
- [ ] Failing fuzz/regression/integration evidence prevents finalization and branches roll back.
- [ ] Stale snapshot, secret redaction and actor/WIT spine updates are covered.

Run common fmt/clippy/test gates from EXECUTION_CONTRACTS during implementation.
Store actual results in `.execution/reports/T313.md`. T314 consumes these schemas;
this task does not reimplement the runtime or imply baseline acceptance.

## Revision 3.0 candidate integration

In addition to legacy protocol 3, enable language-3 body validation under ASSURANCE_PROTOCOL_V4. Resource/WIT/actor/property bodies retain their current checks; envelope authority does not legalize unsupported syntax or target. No policy self-adoption or hidden host effects.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.
