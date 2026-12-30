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

## Revision 3.0 Session 9 `translation_relation` wire schema, target-rejection, and TCB limitations (`ADR-020` / `ADR-023`)

- **Prior boundary:** Per-artifact `CheckedWolioIr` ↔ emitted `.ll` semantic-preservation validation (`A09`) via `T076` independent replay, awaiting Session 9 wire serialization.
- **New boundary:** Serializes per-lowering preservation witnesses using `wolio.assurance-artifact.v1` (`payload.format = "translation_relation"`, `lowering_pair: { before_checked_ir_digest, after_target_digest, observable_relation }`) and `T076` `wolio.verifier-receipt.v1` into `wolio.evidence-envelope` (`schema_version: 3`, `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§2.2–3, `S9-01`, `S9-02`, `S9-04`): binds exact `source_ir_digest` (`verified_ir_digest`, `checked_ir_digest`, `target_artifact_digest`) and `target` (`target_triple`, `target_capabilities_ref`) in `wolio.assurance-input.v3` group `14`; records unchecked downstream `clang`/linker/runtime/OS stages in `tcb_manifest.unchecked_downstream_stages` and mandatory `unchecked_downstream_lowering` `limitations`; invalidates immediately on `checked_ir_changed`, `target_artifact_changed`, `target_or_quota_changed`, or `toolchain_or_verifier_changed` (`S9-02`); and rejects unsupported target operations or meaning-changing lowering fallbacks fail-closed (`S9-08`).
- **Owner:** `T079` (`crates/wolio-assurance` per-artifact translation-validation service).
- **Excluded owner:** Does not own `T050` structural `VerifiedWolioIr`, `T051`–`T053` LLVM lowering/differential parity, `T075` `CheckedWolioIr` projection, `T076` generic verifier kernel, `T032` aggregation, or `T074` release packaging (`wolio-codegen` never imports `wolio-assurance`).
- **Dependency:** Depends on `T050`, `T053`, `T076`; blocks: none (unchanged).
- **Diagnostic/response:** Rejects unsupported targets/operations (`WOLIO-FEATURE-001` / `Response.class = "unsupported"`) and fails/invalidates mismatched lowering pairs via `T076` `wolio.verifier-receipt.v1`.
- **Evidence:** `wolio.assurance-artifact.v1` (`translation_relation`) + `T076` `wolio.verifier-receipt.v1` bound into `wolio.evidence-envelope.v3` (`method.assurance_level: "A09"`).
- **Acceptance impact:** Adds `S9-01` (compiler self-certified flag / `T050` IR shape / `T053` parity cannot satisfy `A09`), `S9-02` (changed `.ll` or `CheckedWolioIr` invalidates `A09` receipt), and `S9-08` (unsupported target capability or meaning-changing fallback rejected) to `ASSURANCE` and `NATIVE` (`S3-03`/`10`/`14`/`16`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T050`, `T053`, `T076`, and pinned LLVM-relation translation validator (Session 9 wire schema is now specified in `EVIDENCE_AND_RELEASE_ACCEPTANCE`).
- **Compatibility rule:** Keeps `T079` strictly per-artifact (never claiming a universally verified compiler), preserves closed `evidence: 2` (`S3-13`), and leaves core `M05`/`M07` builds independent of `M07-F`. Authority: [ADR-013](../01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md), [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md).
