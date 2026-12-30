`.blueprint/04-tasks/T023-semantic-identity-graph.md`
# T023: Compute deterministic identities, snapshot graph and provenance model

| Field | Value |
|---|---|
| Milestone | `M02` |
| Priority | `P0` |
| Depends on | T022 |
| Blocks | T025, T075 |
| Acceptance families | ID |
| Bounded areas | `crates/wolio-semantic` (graph submodule), CLI (diagnostic targets) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T023.md` |

## Objective
Assign deterministic `sym_` declaration IDs and clause identities, build the
sorted typed semantic graph bound to a snapshot hash, and define the change
provenance representation, reproducibly from source alone.

## Authority
- Normative: [SEMANTIC_MODEL.md](../02-specifications/SEMANTIC_MODEL.md), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md) (canonical hashes and identities)
- Decision: [ADR-007](../01-architecture/decisions/ADR-007-deterministic-identity-and-gated-automation.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `ID` (including the additional ID fixtures), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope: identity hashing, package identity derivation, clause identity,
typed nodes/edges, snapshot hashing, rebuildable cache, provenance data model,
IDs as diagnostic `target`.

Out of scope (owner):
- `inspect` and `impact` commands and compatibility (T033; commands are M03).
- Evidence binding/invalidation (T032); recording provenance for mutations
  (T041, T043); Git repository identity resolution (T070).

## Normative requirements
- ID = `sym_` + lowercase SHA-256 hex over length-prefixed fields (unsigned
  64-bit big-endian lengths): domain `wolio.symbol.v1`, package identity, module
  identifier, declaration kind, symbol path. Kinds: `nominal`, `record`, `enum`,
  `operation`, `implementation`, `test`. No path, signature, source bytes or
  version enters the hash (SEMANTIC_MODEL, INTERFACE_CONTRACTS).
- Package identity: `git:` + canonical repository identity when `module.path`
  exists, else `local:` + manifest package name. Standalone check has no package
  identity and null targets (SEMANTIC_MODEL).
- No `wolio.ids.json`, UUIDs, registration or `inspect --register-ids`
  (SEMANTIC_MODEL, INTERFACE_CONTRACTS, ADR-007).
- Formatting, relocation, implementation edits and file moves preserving module
  declarations preserve IDs; rename or move between modules changes IDs;
  read-only comparison never infers lineage (SEMANTIC_MODEL).
- Duplicate semantic keys fail resolution; distinct keys with the same hash fail
  checking (SEMANTIC_MODEL).
- Clause identity = operation ID + normalized clause hash + occurrence index;
  normalization ignores comments/spans/formatting, keeps order, resolves names
  to IDs, sorts set-valued clauses only (SEMANTIC_MODEL, INTERFACE_CONTRACTS).
- Nodes and edges `imports`, `calls`, `depends_on`, `returns`, `uses_type`,
  `has_contract`, `has_effect`, `tests`; queries sort IDs and edges and carry the
  snapshot hash; snapshots hash sorted relative paths and bytes, manifest,
  lockfile and policy with explicit absent markers; caches and generated Context Spine
  files are excluded. The Context Spine is a rebuildable schema-versioned projection
  of this graph, not an additional identity registry or graph (SEMANTIC_MODEL,
  INTERFACE_CONTRACTS).
- Change provenance holds intent, actor, base/result hashes, approved diff,
  affected IDs and evidence references; rename/move links are explicit old/new
  pairs bound to base/result snapshots (SEMANTIC_MODEL, INTERFACE_CONTRACTS).

## Acceptance criteria
Positive and boundary:
- [ ] IDs are identical after reformatting, checkout relocation and module-preserving file moves
- [ ] Module identity is stable; fixed identity maps are used in tests
- [ ] Deleting the cache reproduces an identical graph and snapshot hash
- [ ] Delete then recreate at the same semantic key yields the same ID with a different snapshot
- [ ] Local-to-Git package identity migration changes every declaration ID

Rejection and failure:
- [ ] Duplicate semantic keys and forced hash collisions are rejected
- [ ] Rename is reported as removal plus addition; no implicit lineage transfer
- [ ] Stale cache or graph data bound to another snapshot is never reused; a rebuilt Context Spine has the same detail hashes and generation identity for the same inputs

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
Evidence: `.execution/reports/T023.md` with ID fixtures and hash vectors.

## Dependencies and open items
- Depends on: T022; blocks: T025, T075.
- Hand-off: the "package identity change without impact" and evidence
  invalidation cases are completed by T033 and T032 using these identities.
- Open: none.

## Revision 3.0 candidate integration

Expose typed graph storage/query interfaces for T036 requirement/root/decision nodes without changing sym_ identity. T036 owns normalization and required-set derivation; T023 does not infer business intent. Acceptance includes same declaration IDs after formatting and requirement mappings bound to source incarnation/revision, never current pass from Spine presence.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Revision 3.0 Session 4–6 obligation and assurance handoff (`ADR-020`)

- **Prior boundary:** Exposed typed semantic graph storage for `sym_` declaration identities plus `req_`/`root_`/`dec_` requirement/decision nodes consumed by `T036`.
- **New boundary:** Retains `sym_` identity and graph storage ownership unchanged, and exposes typed extension storage for protected `obl_` obligation nodes and discharge edges (`SEMANTIC_OBLIGATION_MODEL`) consumed by `T036` and optional `T075`.
- **Owner:** `T023` (`crates/wolio-semantic::graph`) for deterministic identity hashing, snapshot graph storage, and sorted query interfaces.
- **Excluded owner:** Does not derive requirement/obligation applicability (`T036`), emit `SPO` (`wolio.spo.v1`) or `CheckedWolioIr` (`T075`), or run formal verifiers (`T076`–`T079`).
- **Dependency:** Depends on `T022`; blocks `T025` (core M02) and optional `T075` (`M07-F`).
- **Diagnostic/response:** No new diagnostic code; retains existing duplicate-key and hash-collision rejections (`WOLIO-RESOLVE-001`).
- **Evidence:** Deterministic snapshot/graph digests; graph storage never asserts test execution or proof discharge.
- **Acceptance impact:** Retains `ID` fixtures plus typed storage stability for protected `obl_` nodes across formatting and declaration deletion.
- **Prerequisites:** Accepted revision-3.0 baseline and `T022`.
- **Compatibility rule:** `sym_` hashing (`wolio.symbol.v1`), snapshot hashing, and Context Spine schema 2 remain unchanged; `T023` adds no dependency on `crates/wolio-assurance`. Authority: [ADR-017](../01-architecture/decisions/ADR-017-semantic-obligation-model.md), [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [SEMANTIC_OBLIGATION_MODEL](../02-specifications/SEMANTIC_OBLIGATION_MODEL.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T023` (`crates/wolio-semantic`, `graph` submodule; `crates/wolio-cli` diagnostic target population).
- **Excluded owner:** `inspect`/`impact` CLI commands (`T033`), `req_`/`dec_`/`obl_` evaluation (`T036`), evidence aggregation (`T032`), mutation provenance recording (`T041`), Context Spine schema-2 publication (`T043`/`T044`), and `CheckedWolioIr`/`SPO` projection (`T075`).
- **Semantic scope:** Deterministic SHA-256 `sym_` declaration/clause IDs (`wolio.symbol.v1`), topologically sorted typed semantic graph, project snapshot hash (excluding `.wolio/` Spine), provenance model, and typed storage interfaces for `req_`/`root_`/`dec_`/`obl_` nodes.
- **Diagnostic/response:** Emits `WOLIO-RESOLVE-001` on duplicate semantic keys or hash collisions; populates non-null `sym_` diagnostic targets (never placing `req_`/`obl_` inside `sym_`).
- **Evidence:** `ID` conformance fixture results proving formatting/relocation invariance, cache-deletion reproducibility, and collision rejection in `.execution/reports/T023.md`.
- **Positive acceptance:** Identical `sym_` IDs and sorted graph/snapshot hashes across reformatting, checkout relocation, and cache deletion; deterministic typed edge storage for downstream `T036`/`T075`.
- **Negative acceptance:** Duplicate semantic keys, forced hash collisions, implicit rename identity transfer, and stale/mixed snapshot inputs are rejected.
- **Limitations:** Graph identity/storage only—identity hashes never assert authority, test execution, or formal discharge; `T023` never imports `crates/wolio-assurance`.
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T022`.
- **Dependency:** Depends on: `T022`; blocks: `T025`, `T075`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
