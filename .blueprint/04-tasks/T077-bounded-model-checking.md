# T077: Produce bounded model-checking artifacts

| Field | Value |
|---|---|
| Milestone | `M07-F` |
| Priority | `P1` |
| Depends on | T075, T076 |
| Blocks | none |
| Owner | `crates/wolio-assurance` (bounded model-checking service) |
| Acceptance families | `ASSURANCE` (`S3-05`, `S3-06`, `S3-09`, `S3-10`, `S3-14`) |
| Bounded areas | `crates/wolio-assurance` (finite state-transition model extraction, bound/fairness/environment declarations, trace replay) |
| Execution status | `.execution/task-status.md` (sole source; no status asserted here) |
| Report | `.execution/reports/T077.md` |

## Objective
Extract finite, explicitly bounded transition models from `T075` `CheckedWolioIr`
and `SPO` records, execute pinned bounded model checking, and emit replayable
model-check artifacts verified through `T076`—strictly bounded to declared state,
step, fairness, and environment assumptions.

## Authority
- Decisions: [ADR-016](../01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md), [ADR-017](../01-architecture/decisions/ADR-017-semantic-obligation-model.md), [ADR-018](../01-architecture/decisions/ADR-018-language-assurance-surface.md), [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md)
- Normative: [ASSURANCE_MODEL.md](../02-specifications/verification/ASSURANCE_MODEL.md) (`A05`/`A06`), [SEMANTIC_OBLIGATION_MODEL.md](../02-specifications/SEMANTIC_OBLIGATION_MODEL.md), [CHECKED_IR_PROOF_ARCHITECTURE.md](../02-specifications/verification/CHECKED_IR_PROOF_ARCHITECTURE.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) (`ASSURANCE`, `S3-05`/`06`/`09`/`10`/`14`), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Crate & DAG boundary:** Lives in `crates/wolio-assurance` using `T075`
  `CheckedWolioIr`/`SPO` inputs and `T076` independent replay. Allowed workspace
  dependencies: `wolio-semantic`, `wolio-ir`, `wolio-diagnostics` (NEVER
  `wolio-agent`, `wolio-verify`, or V3 runtime crates).
- **Version staging (V1 core vs V3 model extensions):**
  - **V1 `M07-F` deliverable:** Finite state-transition extraction and bounded
    exhaustive / model-checking execution for V1 constructs (algebraic enum/record
    state machines, explicit domain state-transition obligations, bounded step/value
    domains) plus generic finite transition-model fixture ingestion.
  - **V3-scoped extensions (activated only after V3 `M14` `T310`/`T311`/`T320`):**
    Extraction of Wolio V3 actor-mailbox/supervision restart models and V3
    resource-transaction outcome models (`commit`/`rollback`/`rollback_failed`/
    `commit_unknown`). `T077` in V1 does NOT implement V3 actor or transaction
    runtime semantics and does NOT expand `T309`/`T311`/`T320` into model checkers.
- **Result semantics (`ASSURANCE_MODEL` `A05`/`A06`):**
  - Complete finite exploration within declared bounds, fairness rules, and
    environment model yields `model_checked` for that exact model only (never
    automatically promoted to unbounded `proven`).
  - Timeout, state-space explosion, partial exploration, missing fairness (for
    liveness), or unmodeled external environment yields `unknown`, never pass.
  - Missing pinned solver/model checker yields `not_run`/`blocked`.

## Scope
In scope:
- Finite transition-system extraction from `T075` `CheckedWolioIr` for V1 state-transition
  obligations (plus version-gated V3 actor/transaction model-extraction hooks).
- Explicit encoding of state/step bounds, fairness assumptions, environment model,
  and explored state-space completion records.
- Replayable counterexample/lasso trace artifacts validated through `T076`.

Out of scope (owner):
- `CheckedWolioIr` and `SPO` admission (`T075`), independent verifier kernel (`T076`).
- Deductive proof replay (`T078`), translation validation (`T079`).
- V3 schema sandboxes (`T309`), transaction runtime (`T311`), and actor runtime/supervision (`T320`).
- Live database isolation, external service durability, and production enforcement (`A10`).

## Normative requirements
- Every model-check artifact declares initial states, transition relation, bounds,
  fairness assumptions, abstraction/environment model, solver digest, `CheckedWolioIr`
  snapshot, and independent oracle (`ASSURANCE_MODEL` `A05`/`A06`).
- Cutoff / bound exhaustion is strictly distinguished from exhaustive finite completion;
  incomplete exploration or unverified abstraction correspondence yields `unknown`
  (`ASSURANCE_MODEL` §2–§3).
- A spurious abstraction trace leaves concrete adequacy `unknown` rather than falsely
  marking the concrete program `disproven` (`ASSURANCE_MODEL` §3, `S3-09`).
- Finite trace absence never establishes liveness without declared fairness and
  infinite-trace treatment (`ASSURANCE_MODEL` §2, `S3-06`).
- Bounded model checking never replaces runtime guards (`A03`) or external
  adapter/database enforcement (`A10`) (`SEMANTIC_OBLIGATION_MODEL` §2).

## Acceptance criteria
Positive and boundary:
- [ ] Complete finite state-transition exploration within declared bounds emits `model_checked` artifact replayed through `T076` with full bound/fairness/environment metadata
- [ ] Validated in-scope state-transition violation emits a replayable counterexample trace (`disproven` for the exact scoped obligation)
- [ ] Version-gated actor-restart and transaction-ambiguity model schemas validate explicitly as finite model inputs without claiming V3 runtime execution in V1

Rejection and failure:
- [ ] Bound exhaustion, solver timeout, or partial exploration yields `unknown`, never `model_checked` or `proven` (`S3-05`, `S3-06`)
- [ ] Liveness claim without fairness/infinite-trace declarations is rejected or remains `unknown` (`S3-06`)
- [ ] Unsupported external environment models or changed bounds/IR/solver invalidate prior artifacts (`S3-10`)
- [ ] Unavailable pinned model checker yields `not_run`/`blocked`

Completion:
- [ ] Common Rust gates in `EXECUTION_CONTRACTS` pass (`cargo fmt`, `clippy`, `test`)
- [ ] Report written in `.execution/reports/T077.md` recording actual bounds, fixtures, and limitations

## Compatibility and limitations
- Optional `M07-F` claim producer; does not block core `M01`–`M07` release.
- Model-to-production correspondence, external database isolation, and V3 live
  actor/transaction execution remain outside `T077` scope.
- Requires the coordinated formal wire-schema amendment (Session 9) before receipt
  ingestion by `T032`.

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T077.md` with finite-completion, counterexample,
bound-exhaustion, missing-fairness, and invalidation `ASSURANCE` fixtures.

## Dependencies and open items
- Depends on: `T075`, `T076`; blocks: none.
- Execution prerequisites: owner acceptance of revision-3.0 baseline, `T075`/`T076`,
  pinned model checker/solver, explicit finite model semantics, independent oracle,
  and coordinated formal wire schema (Session 9).
- Open: pinned model checker selection and V3 actor/transaction correspondence
  rules (V3 extraction activates after `T310`/`T311`/`T320`).
