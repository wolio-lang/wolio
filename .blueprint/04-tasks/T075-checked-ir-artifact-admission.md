# T075: Admit canonical checked IR, obligation graph, SPOs, and assurance artifacts

| Field | Value |
|---|---|
| Milestone | `M07-F` |
| Priority | `P1` |
| Depends on | T023, T036, T050 |
| Blocks | T076, T077, T078 |
| Owner | `crates/wolio-assurance` (consuming `wolio-semantic`, `wolio-ir`, and `wolio-diagnostics`) |
| Acceptance families | `ASSURANCE` (`S3-02`, `S3-05`, `S3-10`, `S3-12`, `S3-13`, `S3-14`) |
| Bounded areas | `crates/wolio-assurance` (checked IR projection, obligation/SPO derivation, canonical artifact codec), `crates/wolio-diagnostics` (shared formal DTO boundary) |
| Execution status | `.execution/task-status.md` (sole source; no status asserted here) |
| Report | `.execution/reports/T075.md` |

## Objective
Produce deterministic `CheckedWolioIr`, the canonical `ObligationGraph` projection
(`obl_`), and compiler-derived Structured Proof Obligations (`SPO`, `wolio.spo.v1`)
from the `T023`/`T036`/`T050` semantic and structural IR snapshots, and admit only
canonically bound, versioned assurance artifact envelopes for downstream independent
verification (`T076`–`T079`).

## Authority
- Decisions: [ADR-016](../01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md), [ADR-017](../01-architecture/decisions/ADR-017-semantic-obligation-model.md), [ADR-018](../01-architecture/decisions/ADR-018-language-assurance-surface.md), [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md)
- Normative: [CHECKED_IR_PROOF_ARCHITECTURE.md](../02-specifications/verification/CHECKED_IR_PROOF_ARCHITECTURE.md), [SEMANTIC_OBLIGATION_MODEL.md](../02-specifications/SEMANTIC_OBLIGATION_MODEL.md), [LANGUAGE_ASSURANCE_MODEL.md](../02-specifications/LANGUAGE_ASSURANCE_MODEL.md), [ASSURANCE_MODEL.md](../02-specifications/verification/ASSURANCE_MODEL.md), [SEMANTIC_MODEL.md](../02-specifications/SEMANTIC_MODEL.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) (`ASSURANCE`, `S3-02`/`05`/`10`/`12`/`13`/`14`), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Crate & strict DAG boundary:** Creates optional workspace crate `crates/wolio-assurance`
  (outside the core 14-crate `M01`–`M07` release build). Allowed workspace dependencies for
  `T075`: `wolio-semantic`, `wolio-ir`, `wolio-diagnostics` (NEVER `wolio-agent`,
  `wolio-verify`, or C++ LLVM FFI). Shared formal receipt/envelope boundary DTOs live in
  `crates/wolio-diagnostics` once the coordinated formal wire-schema amendment (Session 9)
  is adopted; `wolio-verify` (`T032`) never imports `wolio-assurance`.
- **Relationship to `T050` `VerifiedWolioIr`:** `T050` owns structural `VerifiedWolioIr`
  used by core V1 native codegen (`T051`–`T053`). `T075` constructs `CheckedWolioIr` as
  the canonical assurance projection bound to the exact `T023` typed semantic graph,
  `T036` protected requirement/obligation graph (`obl_`), and `T050` `VerifiedWolioIr`
  snapshot digest. It never mutates or replaces `T050`.
- **Obligation (`obl_`) and SPO (`wolio.spo.v1`) projection:**
  - Consumes `T036` protected requirement/decision/root and `obl_` identities/revisions
    across the 13 obligation categories (`SEMANTIC_OBLIGATION_MODEL`).
  - Derives canonical compiler-emitted SPO records:
    `spo_id = H("wolio.spo.v1", obligation_revision, category, proposition_digest, scope_digest, semantic_snapshot)`
    containing obligation/revision, assumptions, scope, source/semantic snapshots, required
    methods, enforcer boundary, discharge candidates, failure modes, limitations, and provenance.
  - Emitting an SPO never asserts discharge or pass; deleting a source declaration leaves
    the protected `obl_` root unresolved.
- **Version staging boundary (V1 core vs V2/V3 extensions):**
  - In V1 `M07-F`, `CheckedWolioIr` and SPO derivation cover all **V1 constructs**
    (nominal/refinement types, checked `Int`, `Result`/`Option`, exhaustive `match`,
    explicit `errors`/`effects`/`dependencies`, optional fuzz clauses, and protected
    business/policy roots).
  - Typed extension slots for V2 (`predicate`, finite `Stream`) and V3 (`resource`,
    `transaction`, `actor`, `wit`, `Secret<T>` provenance) are version-gated and activate
    only after the corresponding V2/V3 semantic tasks (`T204`–`T209`, `T306`–`T320`) exist;
    V1 builds reject unimplemented V2/V3 constructs explicitly without fabricating semantics.
- **Diagnostics and responses:** No new closed schema-2 wire diagnostic code is invented
  here; `T075` consumes existing `WOLIO-ASSURANCE-001`..`003` and `WOLIO-FEATURE-001` for
  unsupported constructs/methods and emits structured assurance-admission rejection records
  binding producer, method, TCB, inputs, status (`not_run`/`unknown`/`blocked`), and
  limitations until the coordinated Session 9 wire-schema amendment pins formal codes.

## Scope
In scope:
- Creating `crates/wolio-assurance` with canonical deterministic encoding for
  `CheckedWolioIr`, `ObligationGraph` (`obl_`), and derived `SPO` (`wolio.spo.v1`).
- Versioned assurance artifact envelope decoding, digest binding, dependency-closure checks,
  hash-cycle rejection, and snapshot invalidation checks.
- Rejecting missing bindings, unknown methods, unresolved obligations, unsupported
  operations/targets, and non-canonical encodings.

Out of scope (owner):
- Structural SSA IR verification for core V1 native codegen (`T050`).
- Protected requirement/decision evaluation and `obl_` root preservation (`T036`).
- Evidence aggregation and invalidation across schema-2 records (`T032`).
- Independent artifact replay and TCB execution boundary (`T076`).
- Bounded model checking (`T077`), deductive proof replay (`T078`), translation validation (`T079`).
- Protected policy adoption or business authority (`T046`), runtime/adapter enforcement (`T025`, `T308`–`T311`, `T320`).

## Normative requirements
- `CheckedWolioIr` is deterministic and canonical for its active language version;
  unsupported operations or targets are rejected before lowering without meaning-changing
  fallback (`ADR-013`, `ADR-019`, `CHECKED_IR_PROOF_ARCHITECTURE`).
- Every assurance envelope binds exact obligation/requirement/decision/contract identities,
  source/semantic/IR digests, policy/oracle digest, producer, method, toolchain, target,
  adapter, TCB declaration, dependency closure, method payload, status, limitations, and
  invalidation causes (`CHECKED_IR_PROOF_ARCHITECTURE`, `ASSURANCE_MODEL` §4).
- Deleting a source declaration, test, package, or manifest pointer never retires a
  protected `obl_` obligation or turns it into `not_applicable` (`SEMANTIC_OBLIGATION_MODEL` §4).
- `T075` validates structure, canonical encoding, and bindings only; it never verifies
  proofs, self-certifies producer output, chooses business policy, or replaces runtime/adapter
  enforcers (`ADR-015`, `ADR-019`).
- Legacy schema-2 execution enums and profile-4 closed payloads remain unchanged; admitting
  an envelope never maps `proven` into schema-2 `pass` or disguises formal methods as
  `static`/`review` (`ADR-016`, `EVIDENCE_MODEL`).

## Acceptance criteria
Positive and boundary:
- [ ] Valid V1 semantic/obligation/`VerifiedWolioIr` snapshots deterministically produce identical `CheckedWolioIr`, `ObligationGraph` (`obl_`), and `SPO` (`wolio.spo.v1`) digests on repeated runs
- [ ] Valid versioned assurance artifact envelopes round-trip canonically with exact bound snapshot and closure digests
- [ ] Protected `obl_` obligations remain present as unresolved edges when a source declaration or test is removed

Rejection and failure:
- [ ] Mutating source, policy, oracle, compiler/toolchain, target, adapter, schema, or solver invalidates the bound `CheckedWolioIr`/SPO/artifact digest
- [ ] Missing bindings, unknown methods, unresolved obligations, unsupported V2/V3 or target operations, hash cycles, and non-canonical encodings are rejected explicitly
- [ ] Attempts to encode formal statuses inside closed schema-2 execution fields or treat a structurally valid SPO/envelope as discharged proof are rejected (`S3-13`, `S3-14`)
- [ ] Missing canonical schema version or unavailable prerequisites yield `not_run`/`blocked`, never `pass` or `proven`

Completion:
- [ ] Common Rust gates in `EXECUTION_CONTRACTS` pass (`cargo fmt`, `clippy`, `test`)
- [ ] Crate DAG remains acyclic; `wolio-verify` does not import `wolio-assurance`
- [ ] Report written in `.execution/reports/T075.md` recording actual fixtures and limitations

## Compatibility and limitations
- Optional `M07-F` lane; does not block core `M01`–`M07` (`T070`→`T074`) toolchain release
  unless an explicit release policy names a formal method.
- Exact serialized wire schemas and protocol/evidence negotiation for `CheckedWolioIr`,
  `SPO`, and formal envelopes require the coordinated Session 9 wire-schema amendment
  before coding begins; no new closed wire key is invented by this contract.
- Structural admission does not claim proof soundness, verified lowering, or external
  database/adapter correctness.

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T075.md` with canonical round-trip, invalidation,
deleted-declaration survival, and schema-rejection `ASSURANCE` fixtures.

## Dependencies and open items
- Depends on: `T023`, `T036`, `T050`; blocks: `T076`, `T077`, `T078`.
- Execution prerequisites: owner acceptance of revision-3.0 baseline, coordinated
  formal wire-schema amendment (Session 9), deterministic canonical codec, and
  completed `T023`/`T036`/`T050` outputs.
- Open: exact serialized wire schema and negotiation version (deferred to Session 9).

## Revision 3.0 Session 8 `assumption` premise closure and untrusted agent proof-attempt handoff (`ADR-020` / `ADR-022`)

- **Prior boundary:** Deterministic `CheckedWolioIr`, `ObligationGraph` (`obl_`), and compiler-derived `SPO` (`wolio.spo.v1`) projection from `T023`/`T036`/`T050` snapshots, plus canonical versioned assurance-artifact envelope admission for `T076`–`T079`.
- **New boundary:** Connects optional `M07-F` admission to `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` §§3 & 6.1 (`S8-01`, `S8-04`): represents the **`assumption`** category of the five-way epistemic partition explicitly inside `SPO` (`wolio.spo.v1`) and `ObligationGraph` premise/lemma closures so conditional premises are never silently erased or treated as unconditional business `policy`/`fact`; treats every candidate proof attempt authored by generator agent `A` or an external prover (certificate, proof term, solver trace, finite model, lowering witness) strictly as untrusted input outside closed `wolio.mutation.v1`–`v4` keys; admits well-formed bound envelopes solely via `crates/wolio-diagnostics` DTOs after Session 9 formal wire-schema adoption for `T076` isolated replay (never self-certifying or mapping to legacy schema-2 `static`/`review` `pass`); and keeps required formal children `not_run`/`unknown` when `M07-F`, Session 9 wire schemas, or pinned verifiers are unavailable.
- **Owner:** `T075` (`crates/wolio-assurance` `CheckedWolioIr`/`SPO`/artifact admission, `crates/wolio-diagnostics` shared formal DTO boundary).
- **Excluded owner:** Does not orchestrate agent JSONL dialogue or MCTS repair (`T040`–`T047`), adopt business policy (`T046`), aggregate schema-2 evidence (`T032`), or execute independent proof/model/lowering verification (`T076`–`T079`).
- **Dependency:** Depends on `T023`, `T036`, `T050`; blocks `T076`, `T077`, `T078` (unchanged; `wolio-assurance` never imports `wolio-agent` or `wolio-verify`).
- **Diagnostic/response:** Consumes `WOLIO-ASSURANCE-001`..`003` and `WOLIO-FEATURE-001`, emitting structured admission-rejection or `not_run`/`unknown`/`blocked` records (routed by `T047` to `Response.class = "unsupported"` when unavailable).
- **Evidence:** Canonical `CheckedWolioIr`/`SPO` (`wolio.spo.v1`) digests with explicit `assumption` premise closures and untrusted-artifact admission receipts for `T076`.
- **Acceptance impact:** Adds `S8-04` (undischarged `SPO` `assumption` stays conditional/`unknown` and generates dependent `A03`/`A10` requirements) and `S8-11` (agent/compiler proof attempts cannot self-certify or disguise as `static`/`review` `pass`) alongside `S3-02`/`05`/`10`/`12`/`13`/`14`.
- **Prerequisites:** Accepted revision-3.0 baseline, coordinated Session 9 formal wire-schema amendment, and completed `T023`/`T036`/`T050`.
- **Compatibility rule:** Keeps optional `crates/wolio-assurance` outside the core 14-crate `M01`–`M07` build and leaves closed `wolio.mutation.v1`–`v4`, schema-1 inputs, and schema-2 evidence untouched until Session 9. Authority: [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-022](../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md), [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md).
