`.blueprint/04-tasks/T050-typed-ir-verifier.md`
# T050: Implement typed IR lowering and the `VerifiedWolioIr` structural verifier

| Field | Value |
|---|---|
| Milestone | `M05` |
| Priority | `P0` |
| Depends on | T034 |
| Blocks | T051, T075, T079 |
| Acceptance families | NATIVE (invalid IR and verified boundary) |
| Bounded areas | IR (`crates/wolio-ir`) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T050.md` |

## Objective
Lower checked Wolio semantics into a typed SSA-like intermediate representation
with explicit arithmetic/refinement checks and fuzz-only optional clause checks, enforced by a structural verifier
that alone constructs `VerifiedWolioIr`.

## Authority
- Normative: [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md), [CORE_V1.md](../02-specifications/language/CORE_V1.md) (including Zero-Unsafe Invariant), [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md), [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)
- Decision: [ADR-007](../01-architecture/decisions/ADR-007-deterministic-identity-and-gated-automation.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `NATIVE`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- Typed SSA-like IR data structures covering blocks, branches, calls,
  constructors, tags, checked arithmetic guards, nominal refinement checks
  (`try_from`), and optional fuzz-only requires/ensures checks.
- Lowering from the checked M03 semantic representation into Wolio IR.
- Structural IR verifier validating types, control-flow edges, terminators and
  guard invariants, returning the opaque `VerifiedWolioIr` token bound to the
  snapshot hash.

Out of scope (owner):
- LLVM toolchain pinning and machine/object emission (T051); native runtime ABI
  and linking (T052); `wolio build` CLI and differential parity suite (T053).

## Normative requirements
- M05 lowers checked semantics into typed SSA-like IR with explicit basic
  blocks, branches, calls, constructors, variant tags, arithmetic fault guards
  and fuzz-only requires/ensures checks (DELIVERY_POLICY).
- The structural IR verifier rejects ill-typed values or edges, invalid tag/field
  accesses, missing or malformed block terminators, and missing arithmetic or
  contract guard instructions (DELIVERY_POLICY, ACCEPTANCE_MATRIX).
- Only the IR verifier may construct the opaque `VerifiedWolioIr` value accepted
  by native codegen. `VerifiedWolioIr` binds immutable IR to the snapshot hash
  and completed static checks; any IR transformation requires re-verification
  (DELIVERY_POLICY, ADR-007).
- `wolio-ir` has no dependency on LLVM or `wolio-codegen` (DELIVERY_POLICY).
- The IR must never contain raw pointer operations, unsafe memory access, or
  unchecked type casts; the structural verifier rejects any such construct per
  the Zero-Unsafe Invariant (CORE_V1).
- Structural validity is evidence for IR shape only. Compiler and backend
  transformations must separately preserve observable faults, effects, refinement
  checks and evaluation order; a valid `VerifiedWolioIr` is not proof of every
  transformation. Evidence names the verifier, runtime and backend involved.

## Acceptance criteria
Positive and boundary:
- [ ] All valid M01–M03 conformance programs lower to Wolio IR and pass the verifier to produce `VerifiedWolioIr`
- [ ] Arithmetic fault guards and source-ordered fuzz-only requires/ensures checks are explicit in IR
- [ ] `VerifiedWolioIr` cannot be constructed outside the verifier module and binds to the snapshot hash

Rejection and failure:
- [ ] Hand-crafted or mutated IR with ill-typed edges, mismatched branch types, bad tags or missing terminators is rejected by the verifier
- [ ] IR missing required arithmetic or contract guard nodes is rejected
- [ ] IR containing raw pointer operations, unsafe memory access, or unchecked casts is rejected (Zero-Unsafe Invariant)
- [ ] Structural IR acceptance is not reported as semantic-preservation proof; required parity/equivalence evidence is recorded separately

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass
- [ ] No semantics beyond the cited authority; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T050.md` with valid/invalid IR verifier fixtures.

## Dependencies and open items
- Depends on: T034; blocks: T051, T075, T079.
- Open: none.


Execution-mode rule: production run/test/build retain arithmetic and nominal
refinement boundary checks. Optional requires/ensures are executed only by the
adversarial verification harness; any contract-guard IR or parity case above is
scoped to that harness, never production native instrumentation.

## Revision 3.0 candidate integration

Native builds consume T025 pre-effect admission and EXECUTION_TRUST_V1 before
running generated artifacts. IR structural validity and target capability remain
separate from assurance eligibility; schema-valid IR, old evidence or a local flag
cannot create a business or deployment pass. T050 does not import the assurance
normalizer or protected controller.

## Session 3 claim boundary

Under [ASSURANCE_MODEL](../02-specifications/verification/ASSURANCE_MODEL.md)
A02/A09 and ADR-016, the retained API name VerifiedWolioIr means its structural
rules passed for the bound artifact; it supplies no deductive, certificate or
translation proof. S3-03 requires scoped reporting with obligation/enforcer/method/
scope/TCB/snapshot/evidence. T053 differential parity remains empirical. No source-
to-VC, solver, proof kernel or verified-lowering implementation is assigned here;
unsupported formal requirements stay unknown/not_run at the consuming gate.

## Revision 3.0 Session 6 handoff (`ADR-020`)

- **Prior boundary:** Lowering checked M03 semantics to typed SSA-like IR and structurally verifying it to construct opaque `VerifiedWolioIr` for `T051`–`T053`, with non-promotion claim limits under `ADR-016`.
- **New boundary:** Retains structural `VerifiedWolioIr` ownership unchanged for core V1 native codegen (`T051`–`T053`), and explicitly hands off immutable `VerifiedWolioIr` snapshots to optional `T075` (to build the separate canonical assurance `CheckedWolioIr` projection) and optional `T079` (for per-lowering translation validation).
- **Owner:** `T050` (`crates/wolio-ir`) for structural SSA IR lowering and `VerifiedWolioIr` verification.
- **Excluded owner:** `T075` (`crates/wolio-assurance`) owns canonical `CheckedWolioIr`, `SPO` (`wolio.spo.v1`), and assurance artifact admission; `T076`–`T078` own independent replay, model checking, and deductive proof; `T079` owns per-lowering translation validation. `wolio-ir` never imports `wolio-assurance` or LLVM.
- **Dependency:** Depends on `T034`; blocks `T051` (core M05) and optional `T075`, `T079` (`M07-F`).
- **Diagnostic/response:** Retains existing structural IR verifier rejections; no new diagnostic code.
- **Evidence:** Scoped structural IR validity evidence bound to snapshot hash; never reported as semantic-preservation proof.
- **Acceptance impact:** Retains `NATIVE` (`S3-03`) structural validity and mutated-IR rejection fixtures.
- **Prerequisites:** Accepted revision-3.0 baseline and `T034`.
- **Compatibility rule:** `VerifiedWolioIr` API and core `M05` pipeline remain unchanged; `T051`–`T053` do not require `M07-F`. Authority: [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [CHECKED_IR_PROOF_ARCHITECTURE](../02-specifications/verification/CHECKED_IR_PROOF_ARCHITECTURE.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T050` (`crates/wolio-ir` SSA-like typed IR lowering and structural `VerifiedWolioIr` verifier).
- **Excluded owner:** Textual LLVM `.ll` emission (`T051`), C/runtime ABI (`T052`), `wolio build` differential parity (`T053`), canonical `CheckedWolioIr`/`SPO` admission (`T075`), and translation validation (`T079`).
- **Semantic scope:** Deterministic lowering of checked `CORE_V1` ASTs into typed SSA-like IR with explicit arithmetic/nominal-refinement guards (and fuzz-mode-only optional clause hooks), plus structural verifier emitting opaque `VerifiedWolioIr`.
- **Diagnostic/response:** No new `WOLIO-*` source diagnostic code; structural IR verification returns typed internal verifier errors and rejects unsupported target/operation IR before `wolio-codegen`.
- **Evidence:** IR structural-verifier unit tests, mutated-IR rejection fixtures (`NATIVE`, `S3-03`), and deterministic `verified_ir_digest` records in `.execution/reports/T050.md`.
- **Positive acceptance:** All valid `CORE_V1` constructs lower to well-typed SSA IR passing `verify_ir` and emitting `VerifiedWolioIr` with explicit arithmetic and dynamic refinement checks.
- **Negative acceptance:** Hand-crafted/mutated ill-typed IR, malformed CFG terminators, missing arithmetic/refinement guard blocks, and attempts to treat `VerifiedWolioIr` as semantic-preservation proof (`S3-03`, `S9-01`) are rejected.
- **Limitations:** Structural IR validity only (`A02`/shape evidence); does not prove lowering semantics preservation (`T079` `A09`), does not depend on LLVM/MLIR (`ADR-013`), and never imports `crates/wolio-assurance`.
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T034` (no LLVM binary required yet at `T050`).
- **Dependency:** Depends on: `T034`; blocks: `T051`, `T075`, `T079`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
