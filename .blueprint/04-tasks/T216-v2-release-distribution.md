`.blueprint/04-tasks/T216-v2-release-distribution.md`
# T216: Package and verify Wolio V2 Linux x86_64 release distribution

| Field | Value |
|---|---|
| Milestone | `M11` |
| Priority | `P0` |
| Depends on | T215 |
| Blocks | T301 (V3 M12 entry) |
| Acceptance families | V2-NATIVE, TOOL; completes M11 and full V2 |
| Bounded areas | release packaging, user/install documentation, CI workflows |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T216.md` |

## Objective
Package the reproducible Wolio V2 Linux x86_64 `.tar.gz` distribution archive
with SHA-256 checksums, pinned toolchain metadata, license, and V2 release
notes, and verify clean-machine installation for both `[language] version = "1"`
and `[language] version = "2"` workflows, completing M11 and V2.

## Authority
- Normative: [BASELINE-V2.md](../BASELINE-V2.md), [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md), [RELEASE_CRITERIA.md](../05-quality/RELEASE_CRITERIA.md), [APPROVAL_MATRIX_V1.md](../02-specifications/protocol/APPROVAL_MATRIX_V1.md)
- Assurance release binding: [EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md), [ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md), [EXECUTION_TRUST_V1](../03-implementation/EXECUTION_TRUST_V1.md); [ADR-014 C12-01](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md).
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V2.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V2-NATIVE` and `TOOL`, M11 row of [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Release bundle contents:**
  - `wolio` binary (supporting `[language] version = "1"` and `"2"`, legacy `protocol_version: 1` and `2` plus negotiated assurance profile 4 for supported language bodies, native `build`, `fmt`, `lsp`, and package manager commands).
  - `SHA256SUMS` manifest covering the archive and binary.
  - `TOOLCHAIN.json` recording exact pinned Rust version, `Cargo.lock` SHA-256, LLVM version/digest, and target triple (`x86_64-unknown-linux-gnu`).
  - `LICENSE` and `RELEASE_NOTES_V2.md` (summarizing `M08` bug fixes, `M09` finite pure streams/collections/`Decimal`, `M10` predicates/`[architecture]`/Protocol v2 and assurance profile 4, and `M11` native parity & benchmark findings).
- **Clean-machine verification:**
  - Verify that a fresh Linux x86_64 environment without a Rust build tree can unpack the archive, verify `SHA256SUMS`, run a V1 project (`version = "1"`) with unchanged hashes, and run/test/verify/fmt/build a V2 project (`version = "2"`) using finite pure `Stream` combinators, `List`/`Map`, `Decimal`, `predicate`, and `[architecture]` rules. Legacy loop syntax remains rejected with `WOLIO-SYNTAX-001`.

## Scope
In scope:
- Building and verifying the V2 Linux x86_64 `.tar.gz` release archive and `SHA256SUMS`.
- Verifying release eligibility gates (zero `pending` or `rejected` `POST_REVIEW` records, 100% of V1 and V2 conformance and `BUG-*` regression suites passing).
- Clean-environment installation test running both V1 (`version = "1"`) and V2 (`version = "2"`) end-to-end sample workflows.

Out of scope (owner):
- V3 (`M12`–`M15`, `T301`–`T320`) features (`std::*`, `Secret<T>`, capability I/O, FFI, transactions, property fuzzing).

## Normative requirements
- Release artifacts require a Linux x86_64 `.tar.gz`, SHA-256 checksums, exact pinned toolchain/lock metadata, license, and release notes (DELIVERY_POLICY, RELEASE_CRITERIA).
- Any `pending`, `rejected`, or missing required `POST_REVIEW` disposition in the protected T046 controller, or any failing V1/V2 conformance or `BUG-*` regression test, blocks release publication. Generator-writable `.wolio-log/` is a mirror, never disposition authority (APPROVAL_MATRIX_V1, ASSURANCE_PROTOCOL_V4, RELEASE_CRITERIA).
- Clean-machine installation must verify both upward V1 compatibility (`[language] version = "1"`) and full V2 capability (`[language] version = "2"`) across `init`, `check`, `run`, `test`, `verify`, `fmt`, and `build` (BASELINE-V2, DELIVERY_POLICY).

## Acceptance criteria
Positive and boundary:
- [ ] V2 Linux x86_64 `.tar.gz` archive, `SHA256SUMS`, `TOOLCHAIN.json`, `LICENSE`, and `RELEASE_NOTES_V2.md` are generated reproducibly
- [ ] Clean-machine install passes checksum verification and executes both a V1 sample workflow (`version = "1"`) and a V2 sample workflow (`version = "2"`) through `check`, `run`, `test`, `verify`, `fmt`, and native `build`

Rejection and failure:
- [ ] Corrupted archive bytes or mismatched SHA-256 checksums are rejected by verification scripts
- [ ] Any `pending` or `rejected` `POST_REVIEW` record blocks release packaging
- [ ] A forged accepted checkout review or missing protected disposition cannot grant release; stale/missing/unknown/not_run required schema-2 evidence blocks the affected G4 gate
- [ ] Clean-install fixtures negotiate profile 4 with language-1/2 bodies, reject unsupported consumers/language-3 bodies, and reject legacy loop syntax; ordinary legacy profiles retain their scope

Completion:
- [ ] All M08–M11 gates in `DELIVERY_PLAN` and `ACCEPTANCE_MATRIX` (`V2-REGRESSION`, `V2-STREAM`, `V2-DATA`, `V2-PRED`, `V2-ARCH`, `V2-AGENT`, `V2-NATIVE`, `V2-BENCH`) pass
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T216.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Install the V2 `.tar.gz` archive in a clean Linux x86_64 environment, verify
`SHA256SUMS`, and execute the V1 and V2 end-to-end workflows.
Evidence: `.execution/reports/T216.md` with archive SHA-256 digests and clean-install verification transcript.

## Dependencies and open items
- Depends on: T215; blocks: T301 (V3 M12 entry).
- Open: none.

Session 2 assurance boundary: release eligibility binds source/dependency,
policy/oracle, schema/adapter, toolchain/runtime/backend and input provenance to
one snapshot; changed inputs invalidate dependent evidence. V2 toolchain release
does not authorize financial application deployment (EVIDENCE_MODEL,
RELEASE_CRITERIA).

## Session 12 release reconciliation (ADR-014 C12-01)

Consume the existing T032 evidence engine, T025 execution admission and T046
protected review authority. Do not implement another evaluator/controller or
assume a fresh machine already has host controls installed. Provision the declared
host envelope for clean-install tests; missing controls deny execution/not_run.
For adopted assurance scope bind current CLI/diagnostic 2, evidence 2, local or
lock-2 contract closure, policy/epoch and installed producer. A12-01 covers clean
install, stream/legacy rejection, forged review, stale evidence and old consumers.
This consumes existing semantics without a new CLI, schema or dependency edge;
G4 never authorizes application deployment G5. License/toolchain/host/authority
provisioning remain actual prerequisites, not documentation evidence.

## Revision 3.0 Session 9 `G4-TOOLCHAIN` V2 release receipt and six-signal firewall (`ADR-020` / `ADR-023`)

- **Prior boundary:** V2 Linux x86_64 `.tar.gz` distribution (`SHA256SUMS`, `TOOLCHAIN.json`, `LICENSE`, `RELEASE_NOTES_V2.md`), V1/V2 clean-machine workflow verification, and `ADR-014 C12-01` validation of `T025` admission, `T032` evidence, and protected `T046` `POST_REVIEW` dispositions.
- **New boundary:** Binds V2 distribution to the standardized **`toolchain_release` (`G4-TOOLCHAIN`)** contract of `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§5–7 (`S9-03`, `S9-04`): emits `RELEASE_EVIDENCE.json` (`wolio.release-gate-receipt.v1`, `gate_role: "toolchain_release"`) alongside `SHA256SUMS` and `TOOLCHAIN.json` (zero floating versions); verifies both `evidence: 2` (`policy: 1`) and coordinated `evidence: 3` (`policy: 2`) consumer support for language-1 and language-2 bodies while rejecting language-3 constructs (`S9-08`); enforces the six-signal non-sufficiency firewall (`cargo test`, compiler exit `0`, fuzz pass, schema pass, Critic agreement, or forged `.wolio-log/` review files never open V2 `G4-TOOLCHAIN` when any V1 `BUG-*` regression, upward version-isolation check, `T213` V2 native differential parity, `T025` clean-install cleanup, or `T046` protected `POST_REVIEW` `accepted` disposition is missing, stale, `unknown`, `not_run`, or failed); and keeps V2 `G4-TOOLCHAIN` strictly separate from `G4-PACKAGE`, `G5-ADAPTER`, and `G5-FINANCIAL`.
- **Owner:** `T216` (V2 release packaging, `RELEASE_EVIDENCE.json` emission, CI release workflow, V1+V2 clean-machine Linux x86_64 verification).
- **Excluded owner:** Does not aggregate raw evidence (`T032`), host `POST_REVIEW` dispositions (`T046`), implement V3 features (`T301`–`T320`), or authorize external operator `G5` deployment.
- **Dependency:** Depends on `T215`; blocks `T301` (unchanged).
- **Diagnostic/response:** Fails closed on stale/missing/`unknown`/`not_run` required envelopes (`WOLIO-ASSURANCE-001` / `WOLIO-STALE-001`), forged `.wolio-log/` dispositions, floating tool versions (`WOLIO-ASSURANCE-003`), higher-version V3 constructs (`WOLIO-FEATURE-001`), or checksum/archive corruption.
- **Evidence:** V2 Linux x86_64 `.tar.gz`, `SHA256SUMS`, `TOOLCHAIN.json`, `LICENSE`, `RELEASE_NOTES_V2.md`, `RELEASE_EVIDENCE.json` (`wolio.release-gate-receipt.v1`), and V1+V2 clean-install transcripts under provisioned `T025` controls.
- **Acceptance impact:** Adds `S9-02` (stale evidence blocks V2 release), `S9-05` (policy/epoch drift invalidates release), `S9-07` (missing host/parity evidence blocks release), and `S9-08` (unsupported target/language-3 body rejected) alongside `A12-01`.
- **Prerequisites:** Accepted revision-3.0 baseline, `T215`, owner license decision, pinned Rust/LLVM toolchain, and clean Linux x86_64 host with provisioned `T025`/`T046` controls.
- **Compatibility rule:** Preserves V1 (`[language] version = "1"`) `sym_` hashes and diagnostics unchanged, adds zero `wolio release` CLI subcommand, and never implies `G5` deployment authority. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md), [RELEASE_CRITERIA](../05-quality/RELEASE_CRITERIA.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T216` (V2 Linux x86_64 release packaging, release docs, CI workflow, `.execution/reports/T216.md`).
- **Excluded owner:** V2 compiler/benchmark implementation (`T201`–`T215`), V3 language/runtime features (`T301`–`T320`), `G4-PACKAGE` Git publishing (`T070`–`T071`), and external operator `G5` deployment (`RELEASE_CRITERIA`).
- **Semantic scope:** Reproducible V2 Linux x86_64 `.tar.gz` archive (`SHA256SUMS`, pinned `TOOLCHAIN.json`, `LICENSE`, `RELEASE_NOTES_V2.md`, `RELEASE_EVIDENCE.json` `wolio.release-gate-receipt.v1`), clean-machine verification of `version = "1"` and `version = "2"` workflows (finite streams, `Decimal`, legacy-loop rejection, negotiated `evidence: 2`/`3`), protected `T046` `POST_REVIEW` gate (`A12-01`), and six-signal firewall.
- **Diagnostic/response:** Enforces `WOLIO-ASSURANCE-001`/`003`, `WOLIO-STALE-001`, `WOLIO-SYNTAX-001` (legacy loops), and `WOLIO-FEATURE-001` (higher-version syntax); zero `wolio release` CLI subcommand.
- **Evidence:** `RELEASE_EVIDENCE.json` (`wolio.release-gate-receipt.v1`), `SHA256SUMS`, `TOOLCHAIN.json`, clean-machine install log (`A12-01`), and `T046` `POST_REVIEW` verification in `.execution/reports/T216.md`.
- **Positive acceptance:** Clean Linux x86_64 install executes both V1 core and V2 finite-stream/`Decimal` workflows with verified checksums, pinned tools, current `T032` evidence, and accepted `T046` `POST_REVIEW`.
- **Negative acceptance:** Legacy `for` loops, forged `.wolio-log/` `POST_REVIEW` entries, pending/rejected `T046` dispositions, stale/missing/unknown required evidence, or missing `T025` host admission block `G4-TOOLCHAIN` (`A12-01`, `S9-02`/`04`/`05`/`07`).
- **Limitations:** V2 `G4-TOOLCHAIN` distribution only—never authorizes live V3 banking adapters (`G5-ADAPTER`) or `G5-FINANCIAL` deployment.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T215`, recorded owner distribution license, clean Linux x86_64 host with `T025`/`T046` controls, and pinned Rust/LLVM toolchain.
- **Dependency:** Depends on: `T215`; blocks: `T301` (V3 M12 entry).
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
