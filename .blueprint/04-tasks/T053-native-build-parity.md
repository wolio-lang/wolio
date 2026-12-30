`.blueprint/04-tasks/T053-native-build-parity.md`
# T053: Expose `wolio build` and pass interpreter/native release parity

| Field | Value |
|---|---|
| Milestone | `M05` |
| Priority | `P0` |
| Depends on | T052 |
| Blocks | T070, T079 |
| Acceptance families | NATIVE (all); completes M05 |
| Bounded areas | CLI (`crates/wolio-cli`), `tests/native` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T053.md` |

## Objective
Expose native compilation through `wolio build` and prove differential parity
between the interpreter and release-optimized native binaries across the full
conformance corpus, completing M05.

## Authority
- Normative: [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md), [CORE_V1.md](../02-specifications/language/CORE_V1.md), [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `NATIVE`, M05 row of [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- `wolio build` CLI command in human and `--json` modes (checking and verifying
  IR before native emission).
- Release-optimized native codegen configuration preserving all arithmetic and
  contract guards.
- Automated differential parity harness (`tests/native`) running all M01–M03
  conformance and trial fixtures through both the interpreter and release
  native builds.

Out of scope (owner):
- Release archive packaging and clean-machine installation (T074).

## Normative requirements
- `run` and `test` use the interpreter by default; `build` explicitly invokes
  native codegen after running full static checks and IR verification, and
  requires a public manifest `[entrypoint]` (`main() -> Unit` or
  `main() -> Int`) (INTERFACE_CONTRACTS, DELIVERY_POLICY).
- Failed builds never produce an executable or reuse stale success evidence;
  `POST_REVIEW` changes that are still `pending` or `rejected` cannot produce a
  release artifact (DELIVERY_POLICY, APPROVAL_MATRIX_V1).
- The selected backend must preserve all arithmetic/refinement checks in release builds
  and optional clause checks in fuzz-mode builds; interpreter and native execution must agree on
  program output, return values, exit codes, fault categories and violated
  contract clause identities across the entire conformance corpus (CORE_V1,
  CONTRACT_DESIGN, DELIVERY_POLICY, DELIVERY_PLAN).

## Acceptance criteria
Positive and boundary:
- [ ] `wolio build` compiles valid projects into runnable Linux x86_64 binaries and emits valid `--json` envelopes
- [ ] Release-optimized native binaries and the interpreter produce identical stdout, result values, exit codes, fault codes and violated clause IDs across all conformance fixtures and M03 trial examples

Rejection and failure:
- [ ] Projects failing static checks, missing a public entrypoint or failing IR verification fail `wolio build` before linking
- [ ] Release optimization never removes or reorders observable arithmetic/refinement checks; fuzz-mode optional clauses retain WOLIO-CONTRACT-002/003/004 behavior

Completion:
- [ ] All M05 DELIVERY_PLAN and ACCEPTANCE_MATRIX `NATIVE` gates pass
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo run -p wolio-cli -- build --project <native-fixture-project> --json
```
Run the full conformance corpus under both the interpreter and release-optimized
native backend and compare normalized outputs, faults and violated clause
identities.
Evidence: `.execution/reports/T053.md` with differential parity matrix and binary reproducibility notes.

## Dependencies and open items
- Depends on: T052; blocks: T070, T079.
- Execution prerequisites: pinned LLVM and Linux x86_64 linker toolchain.
- Open: none.


Execution-mode rule: production run/test/build retain arithmetic and nominal
refinement boundary checks. Optional requires/ensures are executed only by the
adversarial verification harness; any contract-guard IR or parity case above is
scoped to that harness, never production native instrumentation.

## Revision 3.0 candidate integration

Interpreter/native differential invocation uses the same T025 admission envelope,
input tuple and trusted collector. T032 records parity as a child result; it does
not turn structural IR or a passing differential corpus into universal business
proof. Unsupported target, missing runtime, sandbox or cleanup remains explicit
not_run/unknown and T314 retains full V3 parity ownership.

## Revision 3.0 Session 6 handoff (`ADR-020`)

- **Prior boundary:** Exposing `wolio build` and proving empirical interpreter/native differential parity across the V1 conformance corpus under `T025` admission and `T032` child recording.
- **New boundary:** Retains empirical V1 interpreter/native parity ownership unchanged, and explicitly hands off the exact emitted `.ll`/native artifact, target capability declaration, and snapshot digest to optional `T079` whenever formal per-lowering translation validation (`A09`) is required.
- **Owner:** `T053` (`crates/wolio-cli`, `tests/native`) for `wolio build` and empirical differential parity.
- **Excluded owner:** `T079` (`crates/wolio-assurance`) owns independent per-artifact translation validation against `CheckedWolioIr`; `T314` owns full V3 native parity. `T053` never self-certifies lowering soundness or imports `wolio-assurance`.
- **Dependency:** Depends on `T052`; blocks `T070` (core M07) and optional `T079` (`M07-F`).
- **Diagnostic/response:** Retains existing `wolio build` and target-rejection diagnostics; no new code.
- **Evidence:** Empirical differential parity matrix (`test` method) bound to snapshot/target/toolchain; never promoted to `A09` `proven`.
- **Acceptance impact:** Retains `NATIVE` (`S3-03`) parity fixtures; formal lowering validation fixtures belong to `T079` (`S3-16`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T052`, pinned LLVM and Linux x86_64 linker toolchain.
- **Compatibility rule:** Core `M05` build/parity workflow and CLI `--json` contract remain unchanged; `M07-F` is not a prerequisite of `T053`. Authority: [ADR-013](../01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md), [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md).

## Revision 3.0 Session 9 `target_artifact_digest` envelope binding, Signal-2 firewall, and `C47-02` `M05` independence (`ADR-020` / `ADR-023`)

- **Prior boundary:** `wolio build` CLI and automated `M01`–`M03` interpreter-vs-release-native differential parity harness (`tests/native`) under `T025` admission, handing off emitted `.ll`/native artifacts to optional `T079` (with historical line 49 mentioning `POST_REVIEW` release-artifact blocking).
- **New boundary:** Supplies `source_ir_digest.target_artifact_digest` (`wolio.assurance-input.v3` group `14` `ir_lowering_closures`), pinned `toolchain.{llvm_clang, runtime_abi}`, `target` (`x86_64-unknown-linux-gnu`, `execution_mode: "differential_parity"`), and `test_artifact` (`stage: "differential_native"`, `cleanup_receipt_ref` `pass`) inputs for `wolio.evidence-envelope` (`schema_version: 3`, `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§2, 5–7, `S9-02`–`S9-05`): enforces Signal 2 of the six-signal non-sufficiency firewall (`wolio build` exit `0` and empirical differential parity cap at `A04` `assessment: "tested"` and **never** self-certify `A09` `proven` `S9-01` or authorize `G4-TOOLCHAIN` / `G5` deployment); rejects non-Linux-x86_64 targets and meaning-changing lowering fallbacks fail-closed (`S9-08`); triggers `target_artifact_changed` / `toolchain_or_verifier_changed` invalidation on any `.ll`/clang/ABI change (`S9-02`); and clarifies `C47-02` without erasing line 49 (`M05` `wolio build` compiles local binaries independently of `M04` `wolio-agent`, whereas `G4-TOOLCHAIN` release-artifact `POST_REVIEW` gating belongs strictly to `T074`/`T216`/`T315` reading the protected `T046` controller).
- **Owner:** `T053` (`crates/wolio-cli` `build`, `tests/native` differential parity harness).
- **Excluded owner:** Does not normalize or aggregate envelopes (`T032`), perform `A09` formal translation validation (`T079`), read `.wolio-log/` or `T046` `POST_REVIEW` dispositions (`T074`/`T216`/`T315`), or package release archives (`T074`).
- **Dependency:** Depends on `T052`; blocks `T070` and optional `T079` (unchanged; `M05` stays independent of `M04`).
- **Diagnostic/response:** `WOLIO-FEATURE-001` on unsupported target/capability (`S9-08`); build/parity failure diagnostics on guard omission or divergence; `not_run`/`blocked` when pinned LLVM/`clang` or `T025` host admission is absent (`S9-07`).
- **Evidence:** `target_artifact_digest` (`.ll` and linked binary), pinned `llvm_clang`/`runtime_abi` `Ref`s, and `differential_native` `test_artifact` receipts with `T025` `cleanup_receipt_ref` consumed by `T032`, `T074`, and optional `T079`.
- **Acceptance impact:** Adds `S9-01` (`wolio build` / differential parity cannot spoof `A09` `proven`), `S9-02` (changed `.ll`/clang/ABI invalidates parity & `A09` envelopes), `S9-07` (missing LLVM/cleanup blocks parity child), `S9-08` (unsupported target rejected without fallback), and `C47-02` (`M05` independence preserved) to `NATIVE` (`S3-03`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T052`, `T025` host admission, and pinned LLVM/`clang` + Linux x86_64 linker toolchain.
- **Compatibility rule:** Preserves `wolio build --json`, `evidence: 2` and `evidence: 3` compatibility, and zero `M05 -> M04` or `M05 -> M07-F` crate dependency. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md), [PREP-0047-evidence-release-conflicts](../../.execution/blockers/PREP-0047-evidence-release-conflicts.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T053` (`crates/wolio-cli` `wolio build`, `tests/native` interpreter-vs-release-native differential harness).
- **Excluded owner:** M04 agent/`POST_REVIEW` authority (`T044`/`T046`, reconciled via `C47-02`: `M05` stays independent of `M04`), V1 release archive packaging (`T074`), V2/V3 native parity (`T213`, `T314`), and formal translation validation (`T079`).
- **Semantic scope:** Exposing `wolio build` (human and `--json`), enforcing `T025` host admission + `cleanup == "pass"` on differential runs, verifying 100% observable/fault/refinement-guard parity between interpreter and release-optimized Linux x86_64 binaries, and emitting `wolio.evidence-envelope` v3 / schema-2 `target_artifact_digest` records.
- **Diagnostic/response:** Emits `WOLIO-FEATURE-001` on unsupported targets/operations (`S9-08`) and preserves `WOLIO-RUNTIME-001` / fuzz-mode `WOLIO-CONTRACT-002`..`004` parity.
- **Evidence:** Differential parity matrix, exact `verified_ir_digest` / `target_artifact_digest` / `target_capabilities_ref` receipts, and `T025` admission/cleanup records (`S3-03`, `S9-08`) in `.execution/reports/T053.md`.
- **Positive acceptance:** `wolio build` produces runnable Linux x86_64 binaries matching interpreter outputs, fault categories, and dynamic refinement behavior across 100% of V1 conformance fixtures.
- **Negative acceptance:** Any interpreter-vs-native behavioral/fault divergence, unsupported target fallback (`S9-08`), failed `T025` cleanup, or attempt to treat empirical parity as `A09` translation proof (`S3-03`) fails.
- **Limitations:** Empirical differential testing (`A04`) only—does not rule out common-mode interpreter/codegen bugs or prove semantic preservation (`T079` `A09`), and never grants `G4` or `G5` release authority.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T052`, `T025` host admission, and pinned LLVM/`clang` + Linux x86_64 linker toolchain.
- **Dependency:** Depends on: `T052`; blocks: `T070`, `T079`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
