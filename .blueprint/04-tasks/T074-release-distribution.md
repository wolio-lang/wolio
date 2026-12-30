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

## Revision 3.0 Session 9 `G4-TOOLCHAIN` V1 release receipt and six-signal firewall (`ADR-020` / `ADR-023`)

- **Prior boundary:** V1 Linux x86_64 `.tar.gz` distribution packaging (`G4`), SHA-256 checksums, pinned toolchain metadata, owner-approved license, clean-install verification, and consumption of `T032` aggregates plus protected `T046` `POST_REVIEW` dispositions.
- **New boundary:** Implements the V1 **`toolchain_release` (`G4-TOOLCHAIN`)** gate contract of `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§5–7 (`S9-03`, `S9-04`): standardizes the V1 release bundle alongside V2 (`T216`) and V3 (`T315`) as `wolio` binary + `SHA256SUMS` + `TOOLCHAIN.json` (pinned Rust, `Cargo.lock`, LLVM/`clang`, target triple `x86_64-unknown-linux-gnu`; zero floating versions) + `LICENSE` + `RELEASE_NOTES_V1.md` + `RELEASE_EVIDENCE.json` (`wolio.release-gate-receipt.v1`, `gate_role: "toolchain_release"`); enforces the six-signal non-sufficiency firewall (`cargo test`, compiler exit `0`, fuzz pass, schema pass, Critic agreement, or forged `.wolio-log/` `POST_REVIEW` files never open `G4-TOOLCHAIN` when any `M01`–`M07` family, `T053` native differential parity, `T071` `--locked --offline` check, `T025` clean-install host admission/cleanup, owner license decision, or `T046` protected `POST_REVIEW` `accepted` disposition is missing, stale, `unknown`, `not_run`, or failed); and keeps `G4-TOOLCHAIN` strictly separate from `G4-PACKAGE`, `G3`, `G5-ADAPTER`, and `G5-FINANCIAL`.
- **Owner:** `T074` (V1 release packaging, `RELEASE_EVIDENCE.json` emission, CI release workflow, clean-machine Linux x86_64 verification).
- **Excluded owner:** Does not aggregate raw evidence (`T032`), manage `POST_REVIEW` state (`T046`), verify `M07-F` proofs (`T075`–`T079`), or authorize external operator `G5-ADAPTER` / `G5-FINANCIAL` deployment.
- **Dependency:** Depends on `T073`; blocks `T201` (with `T063` and owner V2 gate acceptance; core `T070`→`T074` chain unchanged).
- **Diagnostic/response:** Fails closed on stale/missing/`unknown`/`not_run` required envelopes (`WOLIO-ASSURANCE-001` / `WOLIO-STALE-001`), forged `.wolio-log/` dispositions, floating tool versions (`WOLIO-ASSURANCE-003`), missing license blocker, or corrupt archive/checksum mismatch.
- **Evidence:** Linux x86_64 `.tar.gz`, `SHA256SUMS`, `TOOLCHAIN.json`, `LICENSE`, `RELEASE_NOTES_V1.md`, `RELEASE_EVIDENCE.json` (`wolio.release-gate-receipt.v1`), and clean-install transcript under provisioned `T025` host controls.
- **Acceptance impact:** Adds `S9-02` (stale evidence/proof blocks release), `S9-05` (policy/epoch drift invalidates release), `S9-07` (missing stage/host control blocks release), and `S9-08` (unsupported target rejected) to `TOOL` (`A11-11`, `S2-09`/`12`, `S3-15`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T073`, owner license decision under `.execution/decisions/`, pinned Rust/LLVM toolchain, and clean Linux x86_64 host with provisioned `T025` controls.
- **Compatibility rule:** Introduces zero `wolio release` CLI subcommand, keeps `M07-F` optional unless explicitly required by release policy, and never implies `G5` deployment authority. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md), [RELEASE_CRITERIA](../05-quality/RELEASE_CRITERIA.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T074` (Linux x86_64 release packaging scripts, install/user documentation, release CI workflow, `.execution/reports/T074.md`).
- **Excluded owner:** Core compiler/package/LSP implementation (`T001`–`T073`), optional `M07-F` formal lane (`T075`–`T079` unless explicitly required by release policy), V2/V3 releases (`T216`, `T315`), and external operator `G5` deployment (`RELEASE_CRITERIA`).
- **Semantic scope:** Reproducible V1 Linux x86_64 `.tar.gz` release archive (`SHA256SUMS`, pinned `TOOLCHAIN.json`, owner `LICENSE`, `RELEASE_NOTES_V1.md`, `RELEASE_EVIDENCE.json` `wolio.release-gate-receipt.v1`), clean-machine install verification, protected `T046` `POST_REVIEW` verification (`G4-TOOLCHAIN`), and six-signal non-sufficiency firewall.
- **Diagnostic/response:** Enforces `WOLIO-ASSURANCE-001`, `WOLIO-ASSURANCE-003`, `WOLIO-STALE-001`, and `G4-TOOLCHAIN` `eligible: false`; introduces zero `wolio release` CLI subcommand.
- **Evidence:** `RELEASE_EVIDENCE.json` (`wolio.release-gate-receipt.v1`), `SHA256SUMS`, `TOOLCHAIN.json`, clean-machine install transcript, and `T046` `POST_REVIEW` verification (`S2-09`/`12`, `S3-15`, `S9-02`/`04`/`05`/`07`/`08`) in `.execution/reports/T074.md`.
- **Positive acceptance:** Clean Linux x86_64 machine installs the verified `.tar.gz`, checks `SHA256SUMS`, and passes V1 core + negotiated `evidence: 2`/`3` workflows with zero floating versions and valid `T046` `POST_REVIEW`.
- **Negative acceptance:** Corrupt archive/checksum, pending/rejected/missing `T046` `POST_REVIEW` (or forged `.wolio-log/`), stale/missing/unknown required evidence, missing owner license, or opening `G4` merely on `cargo test`/compiler/fuzz/Critic pass fails release gate.
- **Limitations:** V1 `G4-TOOLCHAIN` distribution only—never grants `G5-ADAPTER` or `G5-FINANCIAL` production deployment authority; non-Linux/non-x86_64 platforms are excluded.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T073`, recorded owner distribution license in `.execution/decisions/`, pinned Rust/LLVM toolchain, `T046` protected controller, and clean Linux x86_64 host.
- **Dependency:** Depends on: `T073`; blocks: `T201` (with `T063` and owner V2 gate acceptance).
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
