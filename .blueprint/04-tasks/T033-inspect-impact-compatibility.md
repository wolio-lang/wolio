`.blueprint/04-tasks/T033-inspect-impact-compatibility.md`
# T033: Implement `inspect`, `impact` and contract compatibility analysis

| Field | Value |
|---|---|
| Milestone | `M03` |
| Priority | `P0` |
| Depends on | T032 |
| Blocks | T034 |
| Acceptance families | QUERY |
| Bounded areas | semantic/query (`crates/wolio-semantic`), CLI (`crates/wolio-cli`) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T033.md` |

## Objective
Provide read-only `wolio inspect` and `wolio impact` commands returning
deterministic semantic graphs, reverse-reachability paths and old/new contract
compatibility classifications.

## Authority
- Normative: [SEMANTIC_MODEL.md](../02-specifications/SEMANTIC_MODEL.md), [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `QUERY`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- `wolio inspect [symbol-id]` over the T023 semantic graph in human and `--json`
  modes.
- Contract and declaration compatibility classifier between two snapshots.
- Reverse-reachability impact traversal over typed edges with edge-path
  explanations.
- `wolio impact --before <project-dir> --after <project-dir>` CLI command.

Out of scope (owner):
- Agent protocol `inspect`/`impact` JSONL transport and provenance links from
  structured rename/move plans (T040–T041).
- LSP workspace references and rename edits (T073).

## Normative requirements
- `inspect [symbol-id]` returns sorted nodes, sorted edges and the snapshot
  hash; omitting `symbol-id` returns the whole package graph. `inspect` with
  `kind: "context_spine"` returns the schema-versioned root/detail generation and
  rejects mixed, malformed, tampered, unsupported, or stale output. `inspect
  --register-ids` is not supported. Neither `inspect` nor `impact` writes to the
  project (SEMANTIC_MODEL, INTERFACE_CONTRACTS).
- `impact --before <project-dir> --after <project-dir>` compares two explicit
  snapshots and reports semantic declaration/clause changes, compatibility
  classifications and reverse-reachable callers/tests with explicit typed edge
  paths (`imports`, `calls`, `depends_on`, `returns`, `uses_type`,
  `has_contract`, `has_effect`, `tests`), without claiming reachability alone
  proves behavioral breakage (SEMANTIC_MODEL, INTERFACE_CONTRACTS).
- Read-only snapshot comparison reports rename/move as removal plus addition and
  never infers lineage from similarity; changing package identity (`local:` to
  `git:`) changes all declaration IDs and requires an explicit impact report
  (SEMANTIC_MODEL, INTERFACE_CONTRACTS).
- Compatibility compares signatures, nominal/refinement bounds, optional normalized
  predicates, and `error`/`effect`/`dependency` sets, aligned with
  `APPROVAL_MATRIX_V1.md` and `CONTRACT_DESIGN.md`:
  - Internal private mutations within `[capabilities]` classify as compatible / `AUTO` for internal evolution.
  - Non-breaking additive `pub` additions classify as `POST_REVIEW`.
  - Removed `pub` symbols, changed nominal/refinement types or arity on `pub` operations, weakened `pub` refinement bounds or `ensures`, added external capability escalations, and removed `pub enum` error variants classify as breaking (`HUMAN_REQUIRED`).
  - Non-identical optional `requires`/`ensures` predicate edits on `pub` operations classify implication as `unknown`, requiring `HUMAN_REQUIRED` if weakening public guarantees (CONTRACT_DESIGN, APPROVAL_MATRIX_V1).
- Compatibility reports keep language profile, JSONL protocol, Context Spine schema, runtime ABI, and persisted-data schema as separate axes; a change on one axis never silently reinterprets another.

## Acceptance criteria
Positive and boundary:
- [ ] `inspect` outputs identical sorted nodes, edges and snapshot hash across runs
- [ ] `impact` reports reverse-reachable callers and tests with typed edge paths
- [ ] Edits preserving normalized predicates, signatures and sets classify as compatible

Rejection and failure:
- [ ] Removed public API, changed nominal type/signature/arity, added error/effect/dependency or removed public error variant is classified breaking
- [ ] Non-identical `requires`/`ensures` predicate edits classify as `unknown`, never compatible
- [ ] Package identity change without impact or implicit rename transfer in read-only comparison is rejected

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass
- [ ] No semantics beyond the cited authority; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo run -p wolio-cli -- inspect --project <query-fixture-project> --json
cargo run -p wolio-cli -- impact --before <before-dir> --after <after-dir> --json
```
Evidence: `.execution/reports/T033.md` with the QUERY fixture list.

## Dependencies and open items
- Depends on: T032; blocks: T034.
- Open: none.

## Revision 3.0 candidate integration

Consume T036 rooted assessments and T032 coverage; include removed requirement/provider/decision/contract edges and exported libraries without main. Query schema 2 may succeed with affects_command:false findings for a blocked business gate. Test protected requirement survival and unchanged-public-API private semantic risk; no second graph or domain guessing.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T033` (`crates/wolio-semantic` query/compatibility engine, `crates/wolio-cli` `wolio inspect` & `wolio impact`).
- **Excluded owner:** Agent JSONL transport (`T040`), mutation rename provenance generation (`T041`), LSP workspace references/rename (`T073`), and evidence execution (`T032`).
- **Semantic scope:** Read-only `wolio inspect [symbol-id]` (including Context Spine v2 inspection) and `wolio impact --before <dir> --after <dir>` reverse-reachability traversal, contract/refinement/predicate compatibility classification (`AUTO`/`POST_REVIEW`/`HUMAN_REQUIRED`), and `T036`/`T032` rooted assessment queries.
- **Diagnostic/response:** No new `WOLIO-*` diagnostic code; surfaces `WOLIO-SPINE-001`/`WOLIO-STALE-001` on invalid/stale Spine inspection and schema-2 `affects_command: false` findings for blocked business gates.
- **Evidence:** Deterministic `QUERY` fixture transcripts (`inspect` sorted graph/snapshot hashes, typed `impact` edge paths, and compatibility classifications) recorded in `.execution/reports/T033.md`.
- **Positive acceptance:** Repeated `inspect` runs return identical sorted nodes/edges/hashes; `impact` emits typed reverse-reachability paths (`calls`, `depends_on`, `has_contract`, `tests`, etc.) and marks preserved normalized predicates compatible.
- **Negative acceptance:** Removed `pub` APIs, weakened `pub` refinements/sets, removed error variants, and non-identical `pub` optional predicates (`unknown` -> `HUMAN_REQUIRED`) are flagged; package-ID changes without impact and implicit rename inference are rejected.
- **Limitations:** Static structural/reachability analysis only; reverse reachability does not prove behavioral breakage, and `inspect` success never authorizes `apply`, `finalize`, or release.
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T032`.
- **Dependency:** Depends on: `T032`; blocks: `T034`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
