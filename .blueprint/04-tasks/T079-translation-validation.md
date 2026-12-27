# T079: Validate each lowering artifact against CheckedWolioIr

| Field | Value |
|---|---|
| Milestone | `M07-F` |
| Priority | `P1` |
| Depends on | T050, T053, T076 |
| Blocks | none |
| Owner | `crates/wolio-assurance` (consuming read-only `T050`/`T053` target/lowering outputs from `wolio-ir` and `wolio-codegen`) |
| Acceptance families | `ASSURANCE`, `NATIVE` (`S3-03`, `S3-10`, `S3-14`, `S3-16`) |
| Bounded areas | `crates/wolio-assurance` (source/IR-to-target semantic relation & independent validator invocation), read-only `crates/wolio-codegen` target capability descriptors |
| Execution status | `.execution/task-status.md` (sole source; no status asserted here) |
| Report | `.execution/reports/T079.md` |

## Objective
Independently validate, per lowering artifact, that the target artifact emitted by
the native pipeline (`T050`–`T053`) preserves the declared observable semantics of
its exact `T075` `CheckedWolioIr` snapshot—rejecting unsupported operations and
meaning-changing fallbacks without claiming a universally verified compiler.

## Authority
- Decisions: [ADR-013](../01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md), [ADR-016](../01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md), [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md)
- Normative: [CHECKED_IR_PROOF_ARCHITECTURE.md](../02-specifications/verification/CHECKED_IR_PROOF_ARCHITECTURE.md), [ASSURANCE_MODEL.md](../02-specifications/verification/ASSURANCE_MODEL.md) (`A09`), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) (`ASSURANCE`, `NATIVE`, `S3-03`/`10`/`14`/`16`), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Crate & DAG boundary:** Lives in `crates/wolio-assurance` and consumes
  `T075`/`T076` (transitively via `T076 -> T075`) plus read-only `T050`
  `VerifiedWolioIr` and `T053` emitted `.ll`/target-capability artifacts from
  `wolio-ir` and `wolio-codegen`. `wolio-codegen` never imports `wolio-assurance`
  (zero dependency cycle; core `M01`–`M07` builds remain independent of `M07-F`).
- **Relation validated (`ASSURANCE_MODEL` `A09`):**
  - Verifies the exact per-artifact relation between the `T075` `CheckedWolioIr`
    snapshot (bound to `T050` `VerifiedWolioIr`) and the emitted textual LLVM IR
    (`.ll`) / target artifact from `T053` across values, checked arithmetic faults,
    refinement guards, errors, effects, capabilities, observable evaluation order,
    and target capability declarations.
  - Explicitly records unchecked downstream stages (e.g., pinned `clang`, linker,
    C runtime ABI) in the TCB manifest rather than claiming end-to-end machine-code
    verification where unchecked (`S3-16`).
- **Non-substitution rule:** Neither `T050` structural `VerifiedWolioIr` nor `T053`
  empirical differential parity satisfies an `A09` translation-validation child
  (`S3-03`). Compiler/backend self-certification is forbidden (`ADR-015`, `ADR-019`).

## Scope
In scope:
- Extracting and checking the per-artifact semantic preservation relation between
  `CheckedWolioIr` and emitted lowering artifacts through `T076`'s independent
  verifier boundary.
- Rejecting changed arithmetic semantics, dropped/reordered faults or guards,
  dropped errors/effects, weakened capability checks, unsupported target operations,
  and stale IR/target mismatches.
- Recording target capability declarations, pass/config digests, unchecked
  downstream TCB boundaries, and invalidation triggers.

Out of scope (owner):
- Structural SSA IR verification (`T050`), textual LLVM emission (`T051`), C/runtime
  ABI (`T052`), and empirical interpreter/native parity (`T053`).
- `CheckedWolioIr` admission (`T075`), generic independent verifier boundary (`T076`),
  bounded model checking (`T077`), and deductive proof replay (`T078`).
- Runtime/database/adapter enforcement (`A03`/`A10`) and release packaging (`T074`).

## Normative requirements
- Lowering validation binds exact before/after digests (`source`, `VerifiedWolioIr`,
  `CheckedWolioIr`, emitted target artifact), observable relation, pass/config
  chain, target capability declaration, validator digest, and toolchain (`ASSURANCE_MODEL` `A09`).
- Unsupported operations or target capabilities are rejected explicitly; no
  meaning-changing fallback is permitted (`ADR-013`, `ADR-019`).
- Validation is strictly per-artifact (`CheckedWolioIr` ↔ emitted artifact); `T079`
  never claims a universally verified compiler (`ADR-019`).
- Missing backend assumptions, unsupported instructions, stale IR/target digests,
  or validator timeout/failure yield `unknown`/`failed`/`not_run`/`blocked`, never
  `proven` (`ASSURANCE_MODEL` `A09`, `S3-16`).

## Acceptance criteria
Positive and boundary:
- [ ] Valid V1 `CheckedWolioIr` ↔ emitted `.ll` artifact pairs pass independent per-artifact relation replay via `T076`, recording exact pass/config/target digests and explicit downstream (`clang`/linker/runtime) TCB boundaries (`S3-16`)
- [ ] Target capability declarations and observable fault/refinement-guard preservation are bound into the validation receipt

Rejection and failure:
- [ ] Adversarial lowering mutations (changed checked arithmetic, dropped/reordered refinement or fault guards, dropped errors/effects, weakened capability checks) are detected and rejected
- [ ] Stale IR snapshots, wrong target triples, unsupported operations, or compiler self-certified flags are rejected or yield `unknown`/`failed` (`S3-10`, `S3-16`)
- [ ] `T050` structural IR validity or `T053` differential parity alone cannot satisfy an `A09` translation-validation child (`S3-03`)
- [ ] Missing backend semantics or unavailable pinned validator yields `not_run`/`blocked`

Completion:
- [ ] Common Rust gates in `EXECUTION_CONTRACTS` pass (`cargo fmt`, `clippy`, `test`)
- [ ] `wolio-codegen` has zero dependency on `wolio-assurance`
- [ ] Report written in `.execution/reports/T079.md` recording actual lowering-validation fixtures and TCB limits

## Compatibility and limitations
- Optional `M07-F` claim producer; does not block core `M05` (`T050`–`T053`) or
  core `M07` (`T070`–`T074`) release.
- Does not verify `clang`, host linker, OS, or runtime ABI implementation unless
  separately validated; all unchecked downstream stages remain declared in the TCB.
- Receipt ingestion by `T032` requires the coordinated formal wire-schema amendment
  (Session 9).

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T079.md` with preservation, adversarial lowering
mutation, target-mismatch, and TCB-manifest fixtures.

## Dependencies and open items
- Depends on: `T050`, `T053`, `T076`; blocks: none.
- Execution prerequisites: owner acceptance of revision-3.0 baseline, `T050`/`T053`
  and `T076` outputs, pinned target/backend semantics, pinned translation validator,
  and coordinated formal wire schema (Session 9).
- Open: concrete LLVM-relation validator selection, unchecked-stage TCB scope, and
  formal wire schema (Session 9).
