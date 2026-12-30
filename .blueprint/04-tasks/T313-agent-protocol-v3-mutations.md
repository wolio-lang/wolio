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

## Revision 3.0 Session 8 V3 counterexample repair integration, human firewall, and external-pillar honesty (`ADR-020` / `ADR-022`)

- **Prior boundary:** `protocol_version: 3` (`wolio.mutation.v3`) and profile-4 language-3 AST / server-parsed `{code: string}` mutations (`resource`, `modifies`/`old`/`transaction`, `wit`, `actor`/`supervise`, `property` with `schema`/`sandbox` `TestEnv`), 3-trigger risk tiers, Critic provenance checks, secret redaction, Context Spine actor/WIT updates, and staged fuzz/regression/integration gates.
- **New boundary:** Binds `M15` V3 agent mutations to the full Session 8 zero-code-review workflow (`AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` §§4–7, `S8-02`–`S8-04`): confines V3 AST and `{code: string}` payloads to machine `plan` requests (rejecting legacy `foreign_*`/`with_mock`, raw diffs/patches, and any human code/diff/patch/test-waiver/code-safety prompt); feeds `Secret<T>`-redacted shrunk `WOLIO-FUZZ-001` counterexamples (`T312`), Stage 1/Stage 2 schema/sandbox failures (`T309`), and transaction/WASI/actor diagnostics (`T310`/`T311`/`T318`/`T320`, including `rollback_failed` handle fencing and `commit_unknown`) directly into `T044` autonomous MCTS branch rollback and repair under `T025` parent quotas; restricts `HUMAN_REQUIRED` (capability/WASI/public-schema/quota escalations) and `POST_REVIEW` prompts strictly to Plane-4 business consequences (`T047`/`T046`); enforces Critic (`C`) independence (`S2-02`); and fails closed (`Response.class = "unsupported"` or `"configuration_failure"`) with explicit residual uncertainty whenever any of Session 7's six financial pillars, Docker/WASI/formal tools, or unallocated vendor banking/chain adapters are absent.
- **Owner:** `T313` (`crates/wolio-agent`, `crates/wolio-semantic` `analyzer` V3 protocol integration for `protocol_version: 3` and profile-4 language-3 mutations).
- **Excluded owner:** Does not own the `WOLIO-FUZZ-001` PRNG/shrinker engine (`T312`), Stage 1/2 sandbox runtime (`T309`), resource/transaction/WASI/actor runtimes (`T310`–`T311`, `T316`–`T320`), protected authority signing (`T046`), V3 native LLVM/formatter/LSP parity (`T314`), or external vendor bank/chain adapters.
- **Dependency:** Depends on `T312`; blocks `T314` (unchanged).
- **Diagnostic/response:** Rejects legacy `foreign`/`with_mock` and raw patches (`WOLIO-SYNTAX-001` / `WOLIO-ANALYZER-006`); routes repairable `WOLIO-FUZZ-001`/contract/effect/resource/actor failures to MCTS `repair` (`verification_failure` on budget exhaustion); emits `unsupported` or `configuration_failure` on missing sandbox/WASI/adapter/formal prerequisites without human code review.
- **Evidence:** Canonical `wolio.mutation.v3` / profile-4 language-3 plan hashes, Critic-independent `property` provenance bindings, redacted counterexample MCTS repair traces, updated actor/WIT Context Spine v2 records, and `finalize` residual-uncertainty receipts.
- **Acceptance impact:** Extends `V3-FUZZ` and `AGENT` with V3 coverage of `S8-05`–`S8-10` (human firewall, non-waiver of failing fuzz/integration tests, structured V3 plans, Spine v2 integrity) and `S8-12`–`S8-14` (redacted `FUZZ-001` counterexample MCTS repair, 6-pillar residual uncertainty, and fail-closed `unsupported` target/adapter rejection).
- **Prerequisites:** Accepted revision-3.0 baseline, owner V3 `M12` gate acceptance, `T312`, and provisioned local OCI/WASI controls for Stage 2 / WASI mutation tests.
- **Compatibility rule:** Retains 100% `protocol_version: 1` and `2` isolation, closed `wolio.mutation.v3`/`v4` schemas, Context Spine schema 2, and open conflict pointers `D12-02`, `C45-01`–`C45-03`, and `C46-01`–`C46-02` without silent semantic invention. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [ADR-022](../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md), [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T313` (`crates/wolio-agent`, `crates/wolio-semantic::analyzer` V3 protocol integration).
- **Excluded owner:** Property fuzzer/shrinker (`T312`), Stage 1/2 sandbox runtime (`T309`), `resource`/`transaction`/WASI/actor runtimes (`T310`–`T311`, `T316`–`T320`), protected authority signing (`T046`), V3 native/LSP/fmt parity (`T314`), and external vendor bank/chain adapters.
- **Semantic scope:** `protocol_version: 3` (`wolio.mutation.v3`) and negotiated `ASSURANCE_PROTOCOL_V4` language-3 mutations (`resource`, `modifies`/`old`/`transaction`, `wit`, `actor`/`supervise`, `property` with `schema`/`sandbox` `TestEnv`), exact AST/`{code: string}` parity, 3-trigger risk tiers, Context Spine v2 actor/WIT export, redacted `FUZZ-001` MCTS repair integration, and Session 8 zero-code-review firewall.
- **Diagnostic/response:** Rejects legacy `foreign_*`/`with_mock` and raw patches (`WOLIO-SYNTAX-001`/`WOLIO-ANALYZER-006`); routes `WOLIO-FUZZ-001`/contract/resource/actor failures to MCTS `repair` (`verification_failure` on budget exhaustion) and missing sandboxes/adapters/formal tools to `unsupported`/`configuration_failure`.
- **Evidence:** Canonical `wolio.mutation.v3`/profile-4 plan hashes, Critic-independent `property` provenance bindings, redacted MCTS repair logs, actor/WIT Spine v2 updates, and `V3-FUZZ`/`AGENT` (`S8-05`–`10`, `S8-12`–`14`) transcripts in `.execution/reports/T313.md`.
- **Positive acceptance:** Equivalent AST and `{code: string}` V3 payloads yield identical plans; internal edits remain `AUTO`; valid bound approvals pass the 3 triggers; redacted counterexamples drive autonomous MCTS repair and Spine updates.
- **Negative acceptance:** V3 payloads on `protocol_version: 1`/`2`, legacy C-FFI/`with_mock` nodes, raw patches, failing fuzz/regression/integration gates, stale snapshots, secret leaks, or human code-review asks (`S8-05`–`07`) are rejected with clean rollback.
- **Limitations:** V3 mutation protocol layer only; never waives failed technical checks, invents missing financial pillars, or claims live vendor adapter support.
- **External prerequisites:** Accepted Revision 3.0 baseline, owner V3 M12 gate acceptance, `T312`, and provisioned local OCI/WASI controls for Stage 2 / WASI mutation tests.
- **Dependency:** Depends on: `T312`; blocks: `T314`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
