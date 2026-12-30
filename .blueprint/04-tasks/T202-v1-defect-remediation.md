`.blueprint/04-tasks/T202-v1-defect-remediation.md`
# T202: Fix all V1 compiler, protocol, runtime and native codegen defects

This remediation task must replay the ADR-010 global regression gate for every
repaired mutation branch and preserve the Context Spine and macro-capability
envelope hashes. A local fixture passing without whole-project verification is
insufficient evidence.

| Field | Value |
|---|---|
| Milestone | `M08` |
| Priority | `P0` |
| Depends on | T201 |
| Blocks | T203 |
| Acceptance families | V2-REGRESSION, all V1 families (`FRONT`..`TOOL`) |
| Bounded areas | `crates/wolio-*`, `tests/conformance/regressions/` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T202.md` |

## Objective
Resolve every V1 compiler, semantic, analyzer, agent protocol, runtime
interpreter, LLVM codegen, package manager, formatter, and LSP defect cataloged
in `T201` so that 100% of `tests/conformance/regressions/BUG-*` and all V1
conformance suites pass in both interpreter and native builds.

## Authority
- Baseline: [BASELINE-V2.md](../BASELINE-V2.md), [BASELINE-V1.md](../BASELINE-V1.md)
- Policy: [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md), [IMPLEMENTATION_SPECIFICATION_V2.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V2-REGRESSION` and all V1 families (`FRONT`..`TOOL`), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Target crates:** All 14 consolidated V1 crates (`crates/wolio-diagnostics`, `crates/wolio-ast`, `crates/wolio-lexer`, `crates/wolio-parser`, `crates/wolio-semantic` [submodules `resolver`, `types`, `graph`, `contracts`, `effects`, `analyzer`], `crates/wolio-verify`, `crates/wolio-runtime`, `crates/wolio-ir`, `crates/wolio-codegen`, `crates/wolio-agent`, `crates/wolio-package`, `crates/wolio-format`, `crates/wolio-lsp`, `crates/wolio-cli`).
- **Differential parity rule:** Every `BUG-nnnn` fixture that reaches runtime execution must produce identical stdout, exit code, arithmetic fault (`WOLIO-RUNTIME-001`), and contract violation code/clause (`WOLIO-CONTRACT-002`..`004`) in `wolio run` (interpreter) and `wolio build` (native LLVM binary).
- **No contract/analyzer weakening:** Fixes must never relax `WOLIO-ANALYZER-001`..`005`, `APPROVAL_MATRIX_V1.md` tier computation, or `VerifiedWolioIr` structural checks.

## Scope
In scope:
- Root-cause fixes across `crates/wolio-*` for all `BUG-nnnn` records created in `T201`.
- Updating `.execution/reports/BUG-nnnn.md` with root-cause analysis, changed files, and verification status (`RESOLVED`).
- Full regression and differential parity verification across all V1 conformance families (`FRONT`, `SEM`, `ID`, `RUN`, `CONTRACT`, `EFFECT`, `EVID`, `QUERY`, `TRIAL`, `AGENT`, `ANALYZER`, `NATIVE`, `PKG`, `TOOL`) and `V2-REGRESSION`.

Out of scope (owner):
- `[language] version = "2"` flag enablement (T203).
- Any V2 syntax, types, or protocol v2 operations (T204–T216).

## Normative requirements
- Every `BUG-nnnn` fixture from `T201` must transition from failing (or edge-case reproduction) to passing in CI without modifying or deleting any V1 conformance test (DELIVERY_POLICY, BASELINE-V2).
- Zero open P0 or P1 defects from V1 may remain unresolved at the completion of `T202` (BASELINE-V2, DELIVERY_PLAN).
- Interpreter (`wolio-runtime`) and native codegen (`wolio-codegen`) must maintain 100% behavioral parity across all `BUG-*` and V1 fixtures (DELIVERY_POLICY, ACCEPTANCE_MATRIX).

## Acceptance criteria
Positive and boundary:
- [ ] 100% of `tests/conformance/regressions/BUG-*` fixtures pass in both interpreter and native LLVM execution
- [ ] 100% of V1 conformance families (`FRONT`, `SEM`, `ID`, `RUN`, `CONTRACT`, `EFFECT`, `EVID`, `QUERY`, `TRIAL`, `AGENT`, `ANALYZER`, `NATIVE`, `PKG`, `TOOL`) pass without regression
- [ ] Every `.execution/reports/BUG-nnnn.md` record documents the exact fix and verification result

Rejection and failure:
- [ ] Zero P0 or P1 V1 defects remain open
- [ ] No existing V1 contract, analyzer rule, or IR verification invariant is weakened or bypassed

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass
- [ ] No unrelated changes
- [ ] Report written in `.execution/reports/T202.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T202.md` with per-`BUG-nnnn` resolution summary and full workspace test transcript.

## Dependencies and open items
- Depends on: T201; blocks: T203.
- Open: none.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T202` (`crates/wolio-*` remediation across affected V1 crates, `tests/conformance/regressions/`).
- **Excluded owner:** Defect triage (`T201`), `[language] version = "2"` flag enablement (`T203`), and V2 language/protocol features (`T204`–`T216`).
- **Semantic scope:** Fixing all root causes reproduced in `T201` across interpreter, native backend, protocol, analyzer, and package crates without weakening any V1 contract, analyzer rule, or acceptance case.
- **Diagnostic/response:** Preserves all V1 diagnostic codes (`WOLIO-ANALYZER-001`, `WOLIO-CONTRACT-002`, `WOLIO-RUNTIME-001`, etc.); introduces no new diagnostic code or suppression mechanism.
- **Evidence:** Zero open V1 P0/P1 defects and 100% passing `tests/conformance/regressions/BUG-*` + all V1 families (`FRONT`..`TOOL`) in interpreter and native builds recorded in `.execution/reports/T202.md`.
- **Positive acceptance:** Every `BUG-nnnn` fixture transitions from failing to passing in both `wolio-runtime` interpreter and `wolio-codegen` native builds alongside 100% of V1 conformance families.
- **Negative acceptance:** Weakening a V1 contract/analyzer/acceptance fixture to pass (`WOLIO-ANALYZER-001`), leaving any P0/P1 `BUG-*` failing, or regressing interpreter/native parity fails `T202`.
- **Limitations:** V1 defect remediation only; makes zero V2 feature claims and does not claim zero future defects.
- **External prerequisites:** Accepted Revision 3.0 baseline, completed `T201`, and pinned Rust + LLVM/`clang` toolchain.
- **Dependency:** Depends on: `T201`; blocks: `T203`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
