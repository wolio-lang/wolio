`.blueprint/04-tasks/T071-package-integrity-offline.md`
# T071: Enforce Git package integrity, content-addressed cache and offline install

| Field | Value |
|---|---|
| Milestone | `M07` |
| Priority | `P0` |
| Depends on | T070 |
| Blocks | T072 |
| Acceptance families | PKG (tamper, offline); completes all PKG |
| Bounded areas | package (`crates/wolio-package`), CLI (`crates/wolio-cli`) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T071.md` |

## Objective
Implement `wolio install` and `wolio update`, content-addressed caching under
`~/.wolio/cache/`, Git credential delegation, cryptographic integrity checks
(`WOLIO-PACKAGE-INTEGRITY-001`) and `--locked --offline` builds.

## Authority
- Normative: [PACKAGE_MANAGER_SPEC.md](../02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md), [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `PKG`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- HTTPS and SSH transport enforcement and delegation to the user's configured
  Git credentials/SSH agent/credential helper without storing tokens.
- SHA-256 source hash, contract hash and dependency hash computation and
  verification; rejection of escaping symlinks, Git submodules and build
  scripts.
- Content-addressed cache under `~/.wolio/cache/` with integrity verification on
  every cache hit.
- `wolio install` (including `--locked` and `--offline`) and `wolio update
  [<pkg>]`.

Out of scope (owner):
- Canonical source formatter (T072); LSP server (T073); release distribution
  archives (T074).

## Normative requirements
- Only HTTPS and SSH Git transports are permitted; private repositories use the
  user's configured Git credentials, SSH agent or credential helper; tokens or
  secrets must never be stored in `wolio.toml`, `wolio.lock`, source or
  diagnostics (PACKAGE_MANAGER_SPEC, EVIDENCE_MODEL).
- Source hash is SHA-256 over sorted relative tracked-file paths, executable
  bit, length and bytes at the pinned commit (excluding `.git`). Symlinks
  escaping the package root, Git submodules and package build/install scripts
  are rejected in V1 (PACKAGE_MANAGER_SPEC, DELIVERY_POLICY).
- Contract hash covers normalized public signatures and predicates; dependency
  hash covers sorted child identities and lock entries (PACKAGE_MANAGER_SPEC).
- Ordinary `wolio install` uses the existing `wolio.lock` and never upgrades it;
  `wolio update` explicitly re-resolves. `install --locked --offline` never
  resolves new versions or touches the network, and fails explicitly if required
  objects are missing from `~/.wolio/cache/` (PACKAGE_MANAGER_SPEC,
  DELIVERY_POLICY).
- Any moved tag (pointing to a different commit than locked), altered source or
  cache bytes, or hash mismatch fails with `WOLIO-PACKAGE-INTEGRITY-001`
  (PACKAGE_MANAGER_SPEC, EVIDENCE_MODEL).

## Acceptance criteria
Positive and boundary:
- [ ] `wolio install` populates `~/.wolio/cache/` and verifies commit, source, contract and dependency hashes
- [ ] `wolio install --locked --offline` succeeds with zero network access when cache entries are present and intact
- [ ] Private repository fixtures authenticate through standard Git credential helpers without persisting tokens

Rejection and failure:
- [ ] Moved Git tag, modified repository commit or corrupted `~/.wolio/cache/` entry fails with `WOLIO-PACKAGE-INTEGRITY-001`
- [ ] Missing cache entries under `--offline` fail explicitly without attempting network access
- [ ] Packages containing escaping symlinks, Git submodules or non-HTTPS/SSH transports are rejected

Completion:
- [ ] All ACCEPTANCE_MATRIX `PKG` cases pass
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Run isolated local Git repository fixtures both online and with network
disconnected, capturing exact `add`, `install`, `update` and `install --locked
--offline` results.
Evidence: `.execution/reports/T071.md` with online/offline Git fixture transcripts and tamper-rejection checks.

## Dependencies and open items
- Depends on: T070; blocks: T072.
- Open: none.

## Revision 3.0 candidate integration

Verify all transitive assurance descriptors/schema closure and separate attachment digests under lock 2. Offline never fetches; missing bytes are configuration/unrun, tamper PACKAGE-INTEGRITY-001. Old consumer cannot satisfy anchored assurance claim from exit 0. Publisher signature/cache/pin does not grant authority, oracle correctness or capability.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Revision 3.0 Session 9 `G4-PACKAGE` tamper, offline closure, and non-authority gate (`ADR-020` / `ADR-023`)

- **Prior boundary:** `wolio install` (`--locked`, `--offline`) and `wolio update`, HTTPS/SSH Git helper delegation, `~/.wolio/cache/` SHA-256 verification, and `WOLIO-PACKAGE-INTEGRITY-001` rejection of moved tags, altered bytes, symlinks, submodules, and build scripts.
- **New boundary:** Enforces the integrity, offline-closure, and non-authority admission rules of the **`package_release` (`G4-PACKAGE`)** gate in `EVIDENCE_AND_RELEASE_ACCEPTANCE` §5 (`S9-03`, `S9-04`): verifies complete transitive source, `wolio.assurance-contract` (schema 1 or 2), schema-closure, and WASI artifact bytes against `wolio.lock` digests on every cache hit and `--locked --offline` run; rejects moved SemVer tags or modified commit/cache/descriptor bytes with `WOLIO-PACKAGE-INTEGRITY-001`; enforces that package installation, cache presence, or publisher Git signatures **never** auto-adopt `delegated_candidate` defaults, **never** grant `[capabilities]`, and **never** substitute for an independent owner oracle (`O`); and triggers `package_lock_changed` / `contract_attachment_changed` invalidation in `T032` whenever `wolio update` changes any locked digest.
- **Owner:** `T071` (`crates/wolio-package`, `crates/wolio-cli`) for Git fetch helper isolation, `~/.wolio/cache/` integrity, and `install`/`update` execution.
- **Excluded owner:** Does not own SemVer graph solving (`T070`), descriptor semantic composition (`T036`), evidence envelope aggregation (`T032`), policy adoption (`T046`), or `G4-TOOLCHAIN` binary archives (`T074`).
- **Dependency:** Depends on `T070`; blocks `T072` (unchanged).
- **Diagnostic/response:** `WOLIO-PACKAGE-INTEGRITY-001` on moved tag or source/cache/descriptor hash mismatch; `WOLIO-ASSURANCE-003` / configuration exit `2` (with dependent `not_run`) on missing offline closure bytes or unsupported consumer schema.
- **Evidence:** Verified lock-closure and offline-reproduction integrity receipts bound into `T032` `input_snapshot.lock_closure_digest`.
- **Acceptance impact:** Reinforces `PKG` (`A10-10`, `A11-05`), `S9-04` (package removal/upgrade cannot retire anchored owner obligations), and `S9-07` (missing offline bytes remain `not_run`, never fabricated pass).
- **Prerequisites:** Accepted revision-3.0 baseline, `T070`, isolated Git helper process (`EXECUTION_TRUST_V1`), and local Git repository fixtures.
- **Compatibility rule:** Preserves zero-network `--locked --offline` semantics, no package build scripts, and closed `wolio.lock` schema 1/2 compatibility. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md), [PACKAGE_MANAGER_SPEC](../02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T071` (`crates/wolio-package` cache/integrity/credential-helper layer, `crates/wolio-cli` `install`/`update`).
- **Excluded owner:** Graph resolution (`T070`), formatter (`T072`), LSP (`T073`), release distribution (`T074`), and business policy adoption (`T046`).
- **Semantic scope:** HTTPS/SSH Git transport delegation (zero embedded secrets), SHA-256 source/contract/dependency/attachment verification, content-addressed `~/.wolio/cache/`, `--locked --offline` reproducible installs, and consumer-side `G4-PACKAGE` tamper verification.
- **Diagnostic/response:** Emits `WOLIO-PACKAGE-INTEGRITY-001` (moved Git tag, altered bytes, hash mismatch) and `WOLIO-ASSURANCE-003` (missing/tampered offline assurance closure).
- **Evidence:** Controlled local Git tamper/offline/cache-integrity fixture results (`PKG`, `A10-10`, `A11-05`) recorded in `.execution/reports/T071.md`.
- **Positive acceptance:** Pinned Git packages populate `~/.wolio/cache/` deterministically and pass `wolio install --locked --offline` with verified SHA-256 source, contract, and lock-2 digests.
- **Negative acceptance:** Moved Git tags, altered cache/source/attachment bytes (`WOLIO-PACKAGE-INTEGRITY-001`), missing offline data, escaping symlinks/submodules, and silent network refresh under `--offline` fail closed.
- **Limitations:** Byte-level supply-chain integrity only; cryptographic hash pinning proves byte identity, never package behavioral safety or business authorization.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T070`, and controlled local Git fixture repositories.
- **Dependency:** Depends on: `T070`; blocks: `T072`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
