# T078: Replay deductive proof obligations and certificates

| Field | Value |
|---|---|
| Milestone | `M07-F` |
| Priority | `P1` |
| Depends on | T075, T076 |
| Blocks | none |
| Owner | `crates/wolio-assurance` (deductive proof-obligation & certificate replay service) |
| Acceptance families | `ASSURANCE` (`S3-01`, `S3-07`, `S3-08`, `S3-09`, `S3-10`, `S3-11`, `S3-14`) |
| Bounded areas | `crates/wolio-assurance` (VC/proof-obligation derivation from SPOs, certificate/proof-term codec, `T076` kernel replay) |
| Execution status | `.execution/task-status.md` (sole source; no status asserted here) |
| Report | `.execution/reports/T078.md` |

## Objective
Translate `T075` `CheckedWolioIr` and `SPO` (`wolio.spo.v1`) records into explicit
deductive verification conditions / proof obligations and independently replay
proof certificates, proof terms, or replayable solver traces through `T076`—admitting
`proven` only for exact checked theorems under declared semantics and premises.

## Authority
- Decisions: [ADR-016](../01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md), [ADR-017](../01-architecture/decisions/ADR-017-semantic-obligation-model.md), [ADR-018](../01-architecture/decisions/ADR-018-language-assurance-surface.md), [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md)
- Normative: [ASSURANCE_MODEL.md](../02-specifications/verification/ASSURANCE_MODEL.md) (`A07`/`A08`), [SEMANTIC_OBLIGATION_MODEL.md](../02-specifications/SEMANTIC_OBLIGATION_MODEL.md), [LANGUAGE_ASSURANCE_MODEL.md](../02-specifications/LANGUAGE_ASSURANCE_MODEL.md), [CHECKED_IR_PROOF_ARCHITECTURE.md](../02-specifications/verification/CHECKED_IR_PROOF_ARCHITECTURE.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) (`ASSURANCE`, `S3-01`/`07`/`08`/`09`/`10`/`11`/`14`), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Crate & DAG boundary:** Lives in `crates/wolio-assurance` consuming `T075`
  `CheckedWolioIr`/`SPO` inputs and invoking `T076` independent verification. Allowed
  workspace dependencies: `wolio-semantic`, `wolio-ir`, `wolio-diagnostics` (NEVER
  `wolio-agent` or `wolio-verify`).
- **Proof obligation & certificate rules (`ASSURANCE_MODEL` `A07`/`A08`):**
  - Proof generation (by an AI agent or external solver) may be untrusted; only
    independent certificate/proof-term replay by the pinned kernel via `T076`
    establishes `proven`. A raw solver `"unsat"`/`"valid"` string without an
    independently checked certificate remains `unknown` for proof admission.
  - Every deductive claim records exact theorem digest, logic/semantics revision,
    assumption and lemma dependency DAG (rejecting circular lemmas and vacuous
    domains), source-to-VC provenance, kernel/solver digests, TCB, and limitations.
  - No new general source-level proof or loop-invariant syntax is added (`ADR-018`).
- **Version scope:** Covers V1 pure relational, checked arithmetic, nominal/refinement,
  and explicit state-transition obligations; V2 pure predicate / finite stream and
  V3 relational extensions plug in once their V2/V3 semantic tasks exist.

## Scope
In scope:
- Deriving explicit deductive proof obligations and verification conditions from
  `T075` `CheckedWolioIr` and `SPO` records.
- Canonical certificate / proof-term / replayable solver-trace encoding and
  premise-closure / non-circularity / vacuity checks.
- Submitting proof artifacts to `T076` for independent kernel replay and emitting
  scoped `proven`/`disproven`/`unknown`/`not_run`/`blocked` outcomes.

Out of scope (owner):
- `CheckedWolioIr`/`SPO` admission (`T075`) and generic independent verifier boundary (`T076`).
- Property fuzzing and unit testing (`T030`, `T032`, `T312`).
- Bounded model checking (`T077`) and lowering translation validation (`T079`).
- Cross-record ledger invariants, database isolation, adapter enforcement, and
  business/deployment authority (`T309`, `T311`, `A10`, `G5`).

## Normative requirements
- Deductive proof never substitutes for required runtime guards (`A03`), external
  adapter/database enforcement (`A10`), or business policy authority (`ASSURANCE_MODEL` §1, `S3-11`).
- Tests, property fuzzing, schema validity, or AI Critic approval can never be
  promoted to `proven` (`ADR-015`, `ADR-016`, `S3-01`).
- Circular lemma/assumption dependencies, weakened premises, wrong-obligation
  certificates, vacuous/contradictory preconditions without witness checks, and
  missing source-to-VC correspondence block `proven` (`ASSURANCE_MODEL` §§3–4, `S3-07`).
- Non-replayable, malformed, or stale certificates fail validation (`unknown` for
  the theorem) and never become `proven` (`ADR-019`, `S3-08`, `S3-10`).
- `T078` makes no universal completeness or kernel-soundness claim; unsupported
  theories or unavailable pinned kernels remain `unknown`/`not_run`/`blocked`.

## Acceptance criteria
Positive and boundary:
- [ ] Valid V1 checked arithmetic, nominal/refinement, pure relational, and explicit state-transition obligations replay through `T076` and emit `proven` with complete theorem, assumption, TCB, and kernel receipts
- [ ] Validated in-scope counterexample disproves only the exact scoped obligation (`S3-09`)

Rejection and failure:
- [ ] Raw solver success text without independently checked certificate yields `unknown`, never `proven`
- [ ] Tautological, circular-lemma, weakened-assumption, wrong-obligation, stale, and malformed certificates are rejected or yield `unknown` (`S3-07`, `S3-08`, `S3-10`)
- [ ] Fuzz/test passes cannot discharge a deductive-proof child (`S3-01`), and pure deductive proof cannot discharge an external database/ledger child (`S3-11`)
- [ ] Unavailable pinned proof kernel/solver yields `not_run`/`blocked`

Completion:
- [ ] Common Rust gates in `EXECUTION_CONTRACTS` pass (`cargo fmt`, `clippy`, `test`)
- [ ] Report written in `.execution/reports/T078.md` recording actual proof-replay fixtures and limitations

## Compatibility and limitations
- Optional `M07-F` claim producer; does not block core `M01`–`M07` release.
- Does not invent source proof syntax (`ADR-018`) or modify legacy schema-2
  execution enums (`ADR-016`); receipt ingestion by `T032` requires the coordinated
  formal wire-schema amendment (Session 9).
- VC-generator soundness, semantic-encoding adequacy, and kernel soundness remain
  explicit conditional TCB assumptions.

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T078.md` with valid replay and adversarial rejection
(tautology, circular lemma, weakened assumption, stale, malformed) fixtures.

## Dependencies and open items
- Depends on: `T075`, `T076`; blocks: none.
- Execution prerequisites: owner acceptance of revision-3.0 baseline, `T075`/`T076`,
  versioned obligation/VC semantics, pinned proof kernel/solver, and coordinated
  formal wire schema (Session 9).
- Open: concrete proof kernel/format selection, VC correspondence argument, and
  formal wire schema (Session 9).

## Revision 3.0 Session 9 deductive certificate wire schema and false/stale proof defenses (`ADR-020` / `ADR-023`)

- **Prior boundary:** Deductive VC/proof-obligation derivation from `T075` `CheckedWolioIr`/`SPO` records and independent kernel replay via `T076` (`A07`/`A08`), awaiting Session 9 wire serialization.
- **New boundary:** Serializes deductive proof proposals using `wolio.assurance-artifact.v1` (`payload.format` in `{"proof_certificate", "replayable_solver_trace", "proof_term"}`, acyclic `lemma_dependencies`, exact `theorem_digest` and `premise_closure_digest`) and `T076` `wolio.verifier-receipt.v1` into `wolio.evidence-envelope` (`schema_version: 3`, `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§2.2–3, `S9-01`, `S9-02`, `S9-04`): admits `status.assessment = "proven"` strictly when `T076` confirms `certificate_validation == "valid"`, `theorem_match == true`, `premise_closure_match == true`, `non_circular_lemmas == true`, and non-vacuous domain checks, while keeping raw solver `"unsat"` text, malformed certificates, circular lemmas, or undischarged assumptions `"unknown"` (`S9-01`), invalidating on any source/IR/VC/kernel drift (`S9-02`), and populating mandatory `conditional_premises` / `tcb_boundary` `limitations` (never substituting pure proof for `A03` runtime guards or `A10` database enforcers).
- **Owner:** `T078` (`crates/wolio-assurance` deductive VC & certificate replay service).
- **Excluded owner:** Does not own `CheckedWolioIr`/`SPO` admission (`T075`), isolated verifier boundary (`T076`), model checking (`T077`), translation validation (`T079`), property fuzzing (`T032`/`T312`), external `A10` database enforcement (`T309`/`T311`), or `T032` aggregation.
- **Dependency:** Depends on `T075`, `T076`; blocks: none (unchanged).
- **Diagnostic/response:** Emits `wolio.assurance-artifact.v1` and `T076` replay outcomes; false/corrupt certificates fail certificate validation (`assessment: "unknown"`), unavailable kernels yield `not_run`/`blocked`.
- **Evidence:** `wolio.assurance-artifact.v1` (`proof_certificate` / `replayable_solver_trace` / `proof_term`) + `T076` `wolio.verifier-receipt.v1` bound into `wolio.evidence-envelope.v3`.
- **Acceptance impact:** Directly exercises `S9-01` (`false proof`: corrupt certificate, circular lemma, vacuous domain, raw solver stdout, fuzz-to-proof spoof) and `S9-02` (`stale proof`: 1-byte source/IR/VC/kernel drift invalidates `proven`) alongside `S3-01`/`07`–`11`/`14`.
- **Prerequisites:** Accepted revision-3.0 baseline, `T075`, `T076`, and pinned proof kernel/solver + VC correspondence argument (Session 9 wire schema is now specified in `EVIDENCE_AND_RELEASE_ACCEPTANCE`).
- **Compatibility rule:** Adds zero source proof/loop-invariant syntax (`ADR-018`), leaves closed `evidence: 2` untouched (`S3-13`), and keeps `M07-F` optional. Authority: [ADR-018](../01-architecture/decisions/ADR-018-language-assurance-surface.md), [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md).
