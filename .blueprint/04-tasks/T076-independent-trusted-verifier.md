# T076: Implement the independent trusted verifier boundary

| Field | Value |
|---|---|
| Milestone | `M07-F` |
| Priority | `P1` |
| Depends on | T075 |
| Blocks | T077, T078, T079 |
| Owner | `crates/wolio-assurance` (independent verifier service/binary boundary) |
| Acceptance families | `ASSURANCE` (`S3-02`, `S3-08`, `S3-09`, `S3-10`, `S3-14`) |
| Bounded areas | `crates/wolio-assurance` (artifact replay, verifier API, method-specific TCB manifest), `crates/wolio-diagnostics` (shared receipt DTO boundary) |
| Execution status | `.execution/task-status.md` (sole source; no status asserted here) |
| Report | `.execution/reports/T076.md` |

## Objective
Replay and validate `T075`-admitted assurance artifacts inside an independent
verifier boundary separated from the agent, compiler, critic, evidence aggregator,
and release controller, emitting immutable replay receipts and method-specific
Trusted Computing Base (TCB) manifests.

## Authority
- Decisions: [ADR-015](../01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md), [ADR-016](../01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md), [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md)
- Normative: [CHECKED_IR_PROOF_ARCHITECTURE.md](../02-specifications/verification/CHECKED_IR_PROOF_ARCHITECTURE.md), [ASSURANCE_MODEL.md](../02-specifications/verification/ASSURANCE_MODEL.md), [EXECUTION_TRUST_V1.md](../03-implementation/EXECUTION_TRUST_V1.md) (Role `V` proof verifier), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) (`ASSURANCE`, `S3-02`/`08`/`09`/`10`/`14`), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Crate & trust boundary:** Implemented inside `crates/wolio-assurance` as an
  isolated verifier entrypoint/process boundary runnable under `T025` host admission
  and `EXECUTION_TRUST_V1` principal separation. Allowed workspace dependencies:
  `wolio-semantic`, `wolio-ir`, `wolio-diagnostics` (NEVER `wolio-agent` or
  `wolio-verify`).
- **Logical assessment statuses:** Distinct from schema-2 execution enums, the
  verifier classifies replay outcomes strictly per `ASSURANCE_MODEL` §3:
  `proven`, `disproven`, `model_checked`, `tested`, `runtime_enforced`, `unknown`,
  `not_run`, `blocked`, and `not_applicable` (admitted into `T032` only through the
  coordinated formal receipt boundary once Session 9 wire schemas are finalized).
- **Method-specific TCB manifest:** Every replay receipt must enumerate the exact
  trusted base relied upon (canonicalizer, obligation/IR checker, decoder, pinned
  verifier/kernel, declared solver/model checker, and host assumptions) and explicitly
  exclude the generator agent (`A`), critic (`C`), source compiler (`K`), evidence
  aggregator (`E`), and release controller (`L`) from self-certification.
- **Diagnostics and responses:** Uses structured replay/status receipts; missing
  pinned verifier/kernel yields `not_run` with `unknown` adequacy and `blocked` gate
  eligibility. Invalid/corrupt certificates fail certificate validation (`unknown`
  for the underlying theorem unless a separate validated in-scope counterexample
  establishes `disproven`).

## Scope
In scope:
- Independent verifier execution boundary validating `T075` envelopes, exact
  proposition/premise closure, semantic snapshot bindings, and replay determinism.
- Method-specific TCB manifest generation and producer/verifier privilege-separation
  enforcement.
- Distinguishing certificate-validation failure from theorem refutation (`disproven`)
  and rejecting stale, corrupt, non-replayable, or mismatched artifacts.

Out of scope (owner):
- Canonical `CheckedWolioIr`/`SPO`/artifact admission (`T075`).
- Method-specific bounded model extraction (`T077`), deductive obligation generation (`T078`),
  and lowering relation extraction (`T079`).
- Evidence aggregation and gate evaluation (`T032`, `T044`, `T074`).
- Host OS isolation primitives (`T025`) and protected policy adoption (`T046`).

## Normative requirements
- Neither the generator agent, compiler, critic, evidence aggregator, nor release
  controller can self-certify its own output (`ADR-015`, `ADR-019`, `EXECUTION_TRUST_V1`).
- Replay binds the exact artifact digest, `CheckedWolioIr`/semantic snapshot,
  verifier version, pinned kernel/solver digest, target, adapter, and policy/oracle
  inputs (`CHECKED_IR_PROOF_ARCHITECTURE`, `ASSURANCE_MODEL` §4).
- A solver success string, stored certificate filename, or signature alone never
  opens a gate without actual independent replay (`ASSURANCE_MODEL` §§2–4).
- Non-replayable, corrupt, stale, or mismatched artifacts are rejected or yield
  `unknown`/`failed`/`not_run`/`blocked`, never `proven` (`ADR-019`).
- `T076` does not claim kernel soundness or completeness without an explicit
  soundness argument; missing verifier/kernel remains `not_run`/`blocked`.

## Acceptance criteria
Positive and boundary:
- [ ] Independent-process fixtures replay valid `T075` artifacts and emit immutable receipts with complete method-specific TCB manifests
- [ ] Receipts bind exact artifact, semantic/IR snapshot, verifier/kernel digest, target, and policy/oracle inputs
- [ ] Validated in-scope counterexample replay emits `disproven` while preserving exact scope and trace (`S3-09`)

Rejection and failure:
- [ ] Self-certified output from agent, compiler, critic, aggregator, or release controller is rejected
- [ ] Mutating any bound input (source, IR, policy, oracle, target, adapter, schema, solver/kernel) invalidates prior receipts (`S3-10`)
- [ ] Corrupt, malformed, or unbound certificates fail validation without marking the underlying theorem `disproven` or `proven` (`S3-08`)
- [ ] Unavailable pinned verifier/kernel yields `not_run`/`unknown`/`blocked` without fallback (`S3-02`)

Completion:
- [ ] Common Rust gates in `EXECUTION_CONTRACTS` pass (`cargo fmt`, `clippy`, `test`)
- [ ] Independent verifier boundary has zero write access to policy/evidence/release stores
- [ ] Report written in `.execution/reports/T076.md` recording actual checks and limitations

## Compatibility and limitations
- Optional `M07-F` lane; does not alter core `M01`–`M07` release dependencies or
  schema-2 closed execution statuses.
- Receipt ingestion by `T032` requires the coordinated formal wire-schema amendment
  (Session 9).
- Host kernel/admin compromise and kernel soundness/completeness remain explicit
  trust boundaries, not claims established by replay receipts.

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T076.md` with independent-process separation, TCB
manifest, invalidation, and malformed-certificate fixtures.

## Dependencies and open items
- Depends on: `T075`; blocks: `T077`, `T078`, `T079`.
- Execution prerequisites: owner acceptance of revision-3.0 baseline, `T075`,
  pinned independent verifier/kernel toolchain, reproducible replay environment
  under `T025` host admission, and coordinated formal wire schema (Session 9).
- Open: concrete kernel/solver selection and soundness argument remain open.

## Revision 3.0 Session 9 `wolio.verifier-receipt.v1` wire adoption and false/stale proof rejection (`ADR-020` / `ADR-023`)

- **Prior boundary:** Isolated independent verifier boundary (`V`) replaying `T075`-admitted artifacts under `T025` host admission and emitting method-specific TCB manifests, awaiting Session 9 formal receipt wire schemas for `T032` ingestion.
- **New boundary:** Emits the closed `wolio.verifier-receipt` (`schema_version: 1`, domain `"wolio.verifier-receipt.v1"`) leaf DTO from `crates/wolio-diagnostics` (`EVIDENCE_AND_RELEASE_ACCEPTANCE` §3.4, `S9-01`, `S9-02`, `S9-04`) across the `T025` trusted collector channel to `T032`: binds `artifact_ref`, `spo_ref`, `checked_ir_ref`, `verifier_executable_ref`, `kernel_or_solver_ref`, `host_admission_receipt_ref`, `theorem_match`, `premise_closure_match`, `non_circular_lemmas`, `non_vacuous_domain`, `certificate_validation` (`valid | invalid | not_run`), `outcome_assessment`, `counterexample_validated_in_scope`, `tcb_manifest` (explicitly excluding `A`, `C`, `K`, `E`, `L` and naming unchecked downstream stages), and non-empty `limitations`. Enforces `S9-01` (corrupt/wrong-theorem certificates set `certificate_validation: "invalid"` and leave theorem `assessment: "unknown"`, never `proven` or spurious `disproven`) and `S9-02` (any `source_ir_digest` / kernel / solver drift invalidates prior receipts).
- **Owner:** `T076` (`crates/wolio-assurance` isolated verifier boundary, consuming `crates/wolio-diagnostics` leaf DTOs).
- **Excluded owner:** Does not own `CheckedWolioIr`/`SPO` projection (`T075`), bounded model extraction (`T077`), VC derivation (`T078`), lowering relation extraction (`T079`), or `T032` envelope aggregation (`wolio-verify` never imports `wolio-assurance`).
- **Dependency:** Depends on `T075`; blocks `T077`, `T078`, `T079` (unchanged).
- **Diagnostic/response:** Emits `wolio.verifier-receipt.v1` failures/unknowns consumed by `T032` as `WOLIO-ASSURANCE-001` (`evidence_stale`, `stage_not_run`) or failed certificate-validation children.
- **Evidence:** Immutable `wolio.verifier-receipt.v1` records and method-specific TCB manifests feeding `wolio.evidence-envelope` (`schema_version: 3`) `artifact.verifier_receipt_ref` and `wolio.assurance-input.v3` group `16`.
- **Acceptance impact:** Adds `S9-01` (false/corrupt/self-certified proof rejection), `S9-02` (stale proof invalidation on source/IR/kernel change), and `S9-07` (missing kernel stays `not_run`/`blocked`) to `ASSURANCE` (`S3-02`/`08`/`09`/`10`/`14`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T075`, `T025` principal-isolated host execution, and pinned external proof kernel/solver binaries (concrete kernel selection and soundness argument remain open prerequisites).
- **Compatibility rule:** Preserves closed `evidence: 2` non-promotion rules (`S3-13`) and admits `wolio.verifier-receipt.v1` strictly into `wolio.evidence-envelope` (`schema_version: 3`). Authority: [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md).
