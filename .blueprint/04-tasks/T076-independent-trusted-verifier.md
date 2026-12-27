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
