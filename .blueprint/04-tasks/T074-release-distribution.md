`.blueprint/04-tasks/T074-release-distribution.md`
# T074: Package Linux x86_64 release artifacts, checksums and clean-install verification

| Field | Value |
|---|---|
| Milestone | `M07` |
| Priority | `P0` |
| Depends on | T073 |
| Blocks | T201 |
| Acceptance families | TOOL (clean install); completes M07 and full V1 |
| Bounded areas | release packaging, user/install documentation, CI workflows |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T074.md` |

## Objective
Build the reproducible Linux x86_64 `.tar.gz` release distribution with SHA-256
checksums, toolchain/lock metadata, owner-approved license and release notes,
and verify clean-machine installation, completing M07 and V1.

## Authority
- Normative: [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md) (Manifest and versions), [RELEASE_CRITERIA.md](../05-quality/RELEASE_CRITERIA.md) (Full V1), [APPROVAL_MATRIX_V1.md](../02-specifications/protocol/APPROVAL_MATRIX_V1.md), [BASELINE-V1.md](../BASELINE-V1.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `TOOL`, M07 row of [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md), [RELEASE_CRITERIA.md](../05-quality/RELEASE_CRITERIA.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- Release packaging script and CI workflow producing the Linux x86_64 `.tar.gz`
  binary archive, SHA-256 checksum manifest, pinned Rust/LLVM/`Cargo.lock`
  metadata, release notes and the owner-selected license file.
- Release eligibility gate verifying that all M01–M07 checks pass and no
  `POST_REVIEW` record is `pending` or `rejected`.
- Clean-environment Linux x86_64 installation verification and corrupt-archive/
  checksum-mismatch rejection tests.

Out of scope (owner):
- Non-Linux or non-x86_64 target distributions (requires a separate platform
  support amendment under `PROJECT_COVERAGE.md`).

## Normative requirements
- Release artifacts consist of a Linux x86_64 `.tar.gz` archive, SHA-256
  checksums, exact toolchain/lock metadata, the owner-selected project license
  and release notes; never invent ownership or a license grant (DELIVERY_POLICY,
  RELEASE_CRITERIA, EXECUTION_CONTRACTS).
- No floating tool version is permitted in recorded release evidence; failed
  builds or `pending`/`rejected` `POST_REVIEW` records block release artifact
  publication (DELIVERY_POLICY, APPROVAL_MATRIX_V1).
- Release evidence must match the complete source/dependency, manifest,
  policy/oracle, adapter, toolchain/runtime/backend and input snapshot. A valid
  schema, Critic result or structural IR check cannot replace required behavior
  or parity evidence. Toolchain release does not authorize financial application
  deployment (EVIDENCE_MODEL, RELEASE_CRITERIA).
- Clean-machine binary installation on Linux x86_64 must verify SHA-256
  checksums, reject corrupt archives or mismatched checksums, and execute the
  documented sample workflow without requiring a repository source build
  (ACCEPTANCE_MATRIX, DELIVERY_PLAN, RELEASE_CRITERIA).

## Acceptance criteria
Positive and boundary:
- [ ] Release packaging produces the Linux x86_64 `.tar.gz`, SHA-256 checksum file, pinned toolchain metadata, release notes and owner-selected license
- [ ] Installing the built archive in a clean Linux x86_64 environment passes checksum validation and runs the documented sample workflow (`init`, `check`, `run`, `test`, `verify`, `fmt`, `build`)

Rejection and failure:
- [ ] Corrupt archive bytes or modified SHA-256 checksums are rejected by the installer/verification check
- [ ] Missing owner license decision or any `pending`/`rejected` `POST_REVIEW` record blocks release packaging
- [ ] Changed policy/oracle, dependency, adapter, toolchain, backend, or test input invalidates release evidence and blocks packaging until the gate is rerun

Completion:
- [ ] All M07 and full V1 gates in DELIVERY_PLAN, ACCEPTANCE_MATRIX and RELEASE_CRITERIA pass
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Install the built `.tar.gz` archive in a fresh Linux x86_64 environment,
validate SHA-256 checksums, test corrupt-archive rejection, and run the
documented sample workflow.
Evidence: `.execution/reports/T074.md` with archive SHA-256 digests, pinned toolchain versions, owner license reference and clean-install transcript.

## Dependencies and open items
- Depends on: T073; blocks: T201 (with T063 and owner V2 gate acceptance).
- Execution prerequisites: owner license decision recorded under
  `.execution/decisions/` before publication (record a blocker under
  `.execution/blockers/` if absent).
- Open: none.

## Revision 3.0 candidate integration

Consume EVIDENCE_MODEL G4 and protected T046 review dispositions on the current tuple. Missing/stale/unknown/not_run required evidence, missing license, pending/rejected/missing review blocks packaging. Toolchain release does not authorize G5 application deployment. No new wolio release CLI is introduced by this amendment.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Revision 3.0 Session 6 boundary (`ADR-020`)

- **Prior boundary:** V1 toolchain/release packaging (`G4`) consuming `EVIDENCE_MODEL` schema-2 aggregates (`T032`) and protected `T046` business `POST_REVIEW` dispositions on the core `T070`→`T074` chain.
- **New boundary:** Retains core V1 release packaging ownership unchanged without adding `T075`–`T079` as implicit release prerequisites; clarifies that if an explicit release policy requires a formal method from `M07-F`, `T074` checks that method's admitted status and evidence via `T032` and blocks the affected gate on missing, stale, failed, `unknown`, or `not_run` formal evidence.
- **Owner:** `T074` (release packaging, CI workflows, clean-install verification).
- **Excluded owner:** `T075`–`T079` (`crates/wolio-assurance`) own formal-assurance production and independent verification; `T032` owns evidence aggregation; `T046` owns protected dispositions; operator/environment authority owns `G5` application deployment.
- **Dependency:** Depends on `T073`; blocks `T201` (with `T063` and owner V2 gate acceptance). Core chain `T070`→`T074` is unchanged.
- **Diagnostic/response:** Retains existing `G4` gate rejection behavior; never converts `unknown`, `not_run`, or failed formal evidence into a pass.
- **Evidence:** Release archive, SHA-256 checksums, pinned toolchain/lock metadata, owner license, clean-install transcript, and current `T032`/`T046` gate receipts (plus required formal receipts only when explicitly demanded by policy).
- **Acceptance impact:** Retains `TOOL` (`A11-11`, `S2-09`, `S2-12`, `S3-15`) fixtures; optional formal gate fixtures require coordinated Session 9 wire-schema support.
- **Prerequisites:** Accepted revision-3.0 baseline, `T073`, owner license decision under `.execution/decisions/`, and clean Linux x86_64 verification host.
- **Compatibility rule:** No new release CLI command, no implicit dependency on `M07-F`, and no conflation of `G4` toolchain release with `G5` application deployment. Authority: [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [RELEASE_CRITERIA](../05-quality/RELEASE_CRITERIA.md).
