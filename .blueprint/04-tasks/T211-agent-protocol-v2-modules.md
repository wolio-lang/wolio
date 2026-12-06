`.blueprint/04-tasks/T211-agent-protocol-v2-modules.md`
# T211: Upgrade Agent Protocol to v2 (`create_module`, `delete_module`, `add_import`, `remove_import`)

| Field | Value |
|---|---|
| Milestone | `M10` |
| Priority | `P0` |
| Depends on | T210 |
| Blocks | T212 |
| Acceptance families | V2-AGENT |
| Bounded areas | `crates/wolio-agent` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T211.md` |

## Objective
Extend `crates/wolio-agent` to support `protocol_version: 2` (`wolio.mutation.v2`),
adding multi-module plan operations (`create_module`, `delete_module`,
`add_import`, `remove_import`) and typed AST payloads for all `CORE_V2`
constructs (`Stream` combinators, `fn` lambdas, `NonEmptyList`, `predicate`,
`List`/`Map`/`Set`/`Decimal`/`UInt`/`Bytes`/`format`) while preserving
backward-compatible `protocol_version: 1` handling and `ADR-010` risk tiers.

## Authority
- Normative: [CORE_V2.md](../02-specifications/language/CORE_V2.md) (Section 6: V2 agent mutations), [LOCAL_PROTOCOL_V1.md](../02-specifications/protocol/LOCAL_PROTOCOL_V1.md), [MUTATION_SCHEMA_V1.md](../02-specifications/protocol/MUTATION_SCHEMA_V1.md), [APPROVAL_MATRIX_V1.md](../02-specifications/protocol/APPROVAL_MATRIX_V1.md)
- Decision: [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V2.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V2-AGENT`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Protocol version negotiation (`crates/wolio-agent`):**
  - `protocol_version: 1`: continues to use hash domain `"wolio.mutation.v1"` and rejects V2 operation kinds/AST nodes.
  - `protocol_version: 2`: uses hash domain `"wolio.mutation.v2"` for plan hashes (`length_prefix("wolio.mutation.v2") || length_prefix(base_snapshot) || length_prefix(canonical_json(params))`).
- **New operation kinds in `protocol_version: 2`:**
  1. `create_module`: `target: null`, `expected_old_hash: null`, `payload: { "module": identifier, "path": "src/<name>.wol", "imports": [identifier, ...] }`.
     - `path` must be a normalized path under `src/` or `tests/` within `scope.paths` (rejecting `..`, symlinks, or overwriting an existing file/module with `WOLIO-SCOPE-001` / `WOLIO-RESOLVE-001`).
  2. `delete_module`: `target: "mod_<module_name>"` (or module snapshot hash), `expected_old_hash: "<sha256>"`, `payload: { "module": identifier }`.
     - Rejects deletion if any remaining module imports `module`.
  3. `add_import`: `target: "mod_<module_name>"`, `expected_old_hash: "<sha256>"`, `payload: { "module": identifier, "import": identifier }`.
  4. `remove_import`: `target: "mod_<module_name>"`, `expected_old_hash: "<sha256>"`, `payload: { "module": identifier, "import": identifier }`.
- **New V2 AST payload objects in `protocol_version: 2`:**
  - Declaration kind `"predicate"`: `{ "kind": "predicate", "name": identifier, "public": boolean, "parameters": [{ "name", "type" }], "body": expr }`.
  - Expression kind `"lambda"`: `{ "kind": "lambda", "parameters": [{ "name", "type?" }], "return_type"?: type, "body": expr }`.
  - Expression kind `"method_call"`: `{ "kind": "method_call", "receiver": expr, "method": identifier, "turbofish"?: [type, ...], "args": [expr, ...] }`.
  - Expression kind `"format"`: `{ "kind": "format", "template": string, "args": [expr, ...] }`.
- **Approval tier assignment (`APPROVAL_MATRIX_V1.md` + `CORE_V2.md`):**
  - `create_module` with private declarations and `add_import`/`remove_import` satisfying `[architecture]` and `[capabilities]`: `AUTO`.
  - Non-breaking `create_module` with additive `pub` exports or permitted public module reorganization: `POST_REVIEW`.
  - `delete_module` removing `pub` declarations, breaking `pub` schema/predicate changes, external capability or quota escalations: `HUMAN_REQUIRED`.
  - Any `add_import` violating `[architecture]` fails verification with `WOLIO-ARCH-001` and cannot be applied regardless of tier.

## Scope
In scope:
- `protocol_version: 2` envelope, `"wolio.mutation.v2"` canonical plan hashing, and V2 AST JSON deserialization/rendering (plus canonical `code: string` parsing) in `wolio-agent`.
- `create_module`, `delete_module`, `add_import`, and `remove_import` staging, CAS journal recovery (including newly created/deleted module files), Context Spine updates, and tier classification.
- Maintaining 100% compatibility for `protocol_version: 1` requests.

Out of scope (owner):
- V2 anti-workaround analyzer checks on predicates and constant folding (T212).

## Normative requirements
- `protocol_version: 2` adds `create_module`, `delete_module`, `add_import`, and `remove_import`, and encodes `Stream` combinators, `fn` lambdas, `predicate`, `format`, and V2 types either as structured AST objects or as canonical Wolio code snippet strings (`code: string`) parsed server-side into verified AST diffs—never arbitrary unstructured file patches or regex edits (CORE_V2, MUTATION_SCHEMA_V1).
- Scope validation checks `scope.paths` and `scope.symbols` before and after staging; path traversal (`..`), paths outside `src/`/`tests/`, and symlink escapes fail with `WOLIO-SCOPE-001` (LOCAL_PROTOCOL_V1).
- Crash recovery journal in `.wolio-log/` atomically rolls back or completes file creation/deletion for `create_module` and `delete_module` (LOCAL_PROTOCOL_V1).

## Acceptance criteria
Positive and boundary:
- [ ] `protocol_version: 2` plans can create a new module, add an allowed import, declare a `predicate` and `Stream` pipeline operation, verify, apply, and finalize
- [ ] Private `create_module` and allowed `add_import` classify as `AUTO`; additive public exports classify as `POST_REVIEW`; breaking external public deletions or capability/quota increases classify as `HUMAN_REQUIRED`
- [ ] Crash recovery during `create_module` / `delete_module` restores the workspace cleanly without orphaned files

Rejection and failure:
- [ ] `add_import` violating `wolio.toml` `[architecture]` fails plan verification with `WOLIO-ARCH-001`
- [ ] `create_module` outside `scope.paths` or with `..` path traversal fails with `WOLIO-SCOPE-001`
- [ ] Sending V2 operations (`create_module`, `lambda` / `method_call` AST) under `protocol_version: 1` fails schema validation before staging

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T211.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T211.md` with `V2-AGENT` multi-module mutation, tier classification, and journal recovery fixtures.

## Dependencies and open items
- Depends on: T210; blocks: T212.
- Open: none.

## Revision 3.0 candidate integration

In addition to legacy protocol 2, enable language-2 body validation under ASSURANCE_PROTOCOL_V4 after T041/T047. Preserve module/stream/predicate/version isolation, authority bindings and exact schemas. Profile negotiation cannot bypass unsupported language or mutate unknown assurance fields in legacy v2.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.
