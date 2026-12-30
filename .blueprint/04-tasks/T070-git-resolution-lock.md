`.blueprint/04-tasks/T070-git-resolution-lock.md`
# T070: Implement Git package resolution, `wolio.lock` and package CLI

| Field | Value |
|---|---|
| Milestone | `M07` |
| Priority | `P0` |
| Depends on | T044, T053 |
| Blocks | T071 |
| Acceptance families | PKG (graph, conflicts, imports) |
| Bounded areas | package (`crates/wolio-package`), resolver (`crates/wolio-semantic`, resolver submodule), CLI (`crates/wolio-cli`) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T070.md` |

## Objective
Resolve Git-native package graphs deterministically from `wolio.toml`, generate
canonical `wolio.lock` files, expose public dependency modules to the resolver,
and implement `wolio add`, `remove`, `list`, `info` and `graph`.

## Authority
- Normative: [PACKAGE_MANAGER_SPEC.md](../02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md) (names and dependency packages), [SEMANTIC_MODEL.md](../02-specifications/SEMANTIC_MODEL.md), [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md)
- Decision: [ADR-005](../01-architecture/decisions/ADR-005-github-package-source.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `PKG`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- Canonical repository identity parsing (`<lowercase-host>/<owner>/<repo>`, no
  `.git` suffix or credentials) and `[module] path` validation.
- Deterministic SemVer/caret version resolution with highest-first backtracking,
  single-version-per-repository enforcement and conflict/cycle diagnostics.
- `wolio.lock` schema version 1 generation and parsing (canonical sorted TOML
  with version, repository, tag, commit, source hash, dependency hash, contract
  hash and compiler compatibility).
- Flat module import lookup across the locked package closure with collision
  rejection naming both package identities.
- `wolio add`, `remove`, `list`, `info` and `graph` CLI commands (`--json`
  supported).

Out of scope (owner):
- Git credential helpers, content-addressed `~/.wolio/cache/`, tamper checks and
  `install`/`update`/`--locked --offline` execution (T071).

## Normative requirements
- Canonical package identity is `<lowercase-host>/<owner>/<repository>` without
  `.git` suffix or credentials; manifest `[module] path` must match the
  repository identity and produces `git:<repo>` package identity in `sym_`
  hashes (PACKAGE_MANAGER_SPEC, SEMANTIC_MODEL).
- Version constraints support exact SemVer or caret ranges only; prereleases
  require an explicit exact version. Only one version per repository identity is
  permitted; conflicting ranges fail with full dependency chains, and dependency
  cycles fail (PACKAGE_MANAGER_SPEC).
- Resolver processes sorted repository identities, trying highest matching
  SemVer tags first with deterministic backtracking, and writes `wolio.lock`
  schema version 1 in canonical sorted TOML (PACKAGE_MANAGER_SPEC).
- The locked package closure exports public modules into flat module import
  lookup without package alias syntax. Colliding module names across the closure
  fail naming both package identities. Dependency packages are read-only, do not
  expose private declarations, and do not supply entrypoints to the root project
  (INTERFACE_CONTRACTS, PACKAGE_MANAGER_SPEC).

## Acceptance criteria
Positive and boundary:
- [ ] Transitive Git dependencies resolve deterministically to identical `wolio.lock` files across runs
- [ ] Public modules from locked dependencies resolve via flat `import <module>;` with `git:` package identities
- [ ] `wolio add`, `remove`, `list`, `info` and `graph` produce deterministic human and `--json` output

Rejection and failure:
- [ ] Conflicting SemVer/caret ranges fail and report both dependency chains; dependency cycles are rejected
- [ ] Module name collisions across the locked package closure fail naming both colliding package identities
- [ ] `[module] path` mismatch, credential-bearing URLs or attempts to import private dependency declarations are rejected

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
Evidence: `.execution/reports/T070.md` with PKG resolution, conflict and module-collision fixtures.

## Dependencies and open items
- Depends on: T044, T053; blocks: T071.
- Open: none.

## Revision 3.0 candidate integration

Implement full PACKAGE_MANAGER lock-schema-2 attachment integration using T035 validated descriptor format and T036 semantics. Preserve API contract_hash and existing resolver identity/DAG. Explicit schema-1 upgrade verifies all closure bytes; ordinary install never refreshes mismatch/default/adoption. No second resolver, evaluator or compiler callback.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Revision 3.0 Session 9 `G4-PACKAGE` lock-2 attachment gate and obligation survival (`ADR-020` / `ADR-023`)

- **Prior boundary:** Deterministic Git SemVer package graph resolution, `wolio.lock` schema 1 and explicit schema 2 (`assurance_contracts` + `assurance_hash` preserving API `contract_hash`), flat public module imports, and `add`/`remove`/`list`/`info`/`graph` CLI.
- **New boundary:** Anchors the resolution and lock-closure half of the **`package_release` (`G4-PACKAGE`)** gate in `EVIDENCE_AND_RELEASE_ACCEPTANCE` §5 (`S9-01`, `S9-03`): pins exact `schema_version` (`1` or `2`) and `evaluator_version` (`1` or `2`) on each locked `assurance_contracts` entry using `T035` validated descriptor codecs; verifies acyclic `requires_contracts` digests across the SemVer DAG without creating a second resolver or adding a `wolio publish` CLI; ensures `wolio remove` or dependency upgrades surface `package_lock_changed` / `contract_attachment_changed` invalidation to `T032` while **never** retiring an adopted owner `req_`/`obl_` requirement in `T036` (`S9-04`, `S9-12`); and rejects package manifests missing `[module] path`, carrying credentials, or colliding on flat module names.
- **Owner:** `T070` (`crates/wolio-package`, `crates/wolio-semantic::resolver`, `crates/wolio-cli`) for Git SemVer resolution and `wolio.lock` schema 1/2 generation.
- **Excluded owner:** Does not own Git cache/tamper/offline fetch (`T071`), descriptor schema decoding (`T035`), applicability/`obl_` composition (`T036`), evidence aggregation (`T032`), policy adoption (`T046`), or `G4-TOOLCHAIN` archive packaging (`T074`).
- **Dependency:** Depends on `T044`, `T053`; blocks `T071` (unchanged).
- **Diagnostic/response:** `WOLIO-RESOLVE-001` on module collisions/cycles; `WOLIO-ASSURANCE-003` (via `T035`) on malformed/unsupported attachment descriptors or unresolved `requires_contracts`.
- **Evidence:** Canonical `wolio.lock` schema-1/2 files (`commit`, `source_hash`, `contract_hash`, `dependency_hash`, `assurance_hash`) feeding `lock_source_closure` in `T032` envelopes.
- **Acceptance impact:** Adds `S9-04` / `S9-12` (removing a dependency or attachment preserves anchored owner requirements and invalidates `package_lock_changed`) to `PKG` (`A10-10`, `A11-05`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T044`, `T053`, and local controlled Git repository fixtures.
- **Compatibility rule:** Preserves `wolio.lock` schema 1, explicit `1 -> 2` upgrade, unchanged API `contract_hash`, and zero central registry or `wolio publish` CLI. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md), [PACKAGE_MANAGER_SPEC](../02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T070` (`crates/wolio-package`, `crates/wolio-semantic::resolver` package closure, `crates/wolio-cli` `add`/`remove`/`list`/`info`/`graph`).
- **Excluded owner:** Cache tamper checks and `--locked --offline` install (`T071`), canonical formatting (`T072`), LSP (`T073`), release distribution (`T074`), and authenticated policy adoption (`T046`).
- **Semantic scope:** Deterministic Git-native dependency resolution (zero central registry, zero `wolio publish` CLI), lockfile schema 1 + explicit `1 -> 2` migration preserving API `contract_hash`, flat module collision rejection, and `G4-PACKAGE` dependency/attachment closure checks.
- **Diagnostic/response:** Emits `WOLIO-RESOLVE-001` (module collision/conflict/cycle) and `WOLIO-ASSURANCE-003` (invalid/unsupported lock-2 or attachment descriptor, `S9-04`/`S9-08`).
- **Evidence:** Controlled local Git repository resolution, conflict/cycle rejection, and `wolio.lock` schema-1/2 fixture transcripts in `.execution/reports/T070.md`.
- **Positive acceptance:** Deterministic Git dependency graphs resolve reproducibly, preserve unchanged API `contract_hash`, migrate lock 1 -> 2 explicitly, and expose `add`/`remove`/`list`/`info`/`graph`.
- **Negative acceptance:** Conflicting version ranges, dependency cycles, module collisions (`WOLIO-RESOLVE-001`), build scripts/submodules/symlinks, unnegotiated lock-2 downgrade (`A10-10`), and automatic default/capability adoption on install fail.
- **Limitations:** Git resolution and lock closure only; lockfile integrity never implies behavioral trust, policy adoption (`T046`), or capability grants (`T308`).
- **External prerequisites:** Accepted Revision 3.0 baseline, `T044`, `T053`, and controlled local Git fixture repositories (no public internet required).
- **Dependency:** Depends on: `T044`, `T053`; blocks: `T071`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
