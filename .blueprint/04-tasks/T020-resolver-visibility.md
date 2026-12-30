`.blueprint/04-tasks/T020-resolver-visibility.md`
# T020: Resolve modules, imports, visibility and cycle checks

| Field | Value |
|---|---|
| Milestone | `M02` |
| Priority | `P0` |
| Depends on | T004 |
| Blocks | T021 |
| Acceptance families | SEM (resolution, visibility, cycles) |
| Bounded areas | `crates/wolio-semantic` (resolver submodule), semantic support |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T020.md` |

## Objective
Resolve every name in a discovered project to exactly one declaration or
binding, enforcing module uniqueness, import rules, visibility, binding rules,
and the V1 import/call cycle bans with `WOLIO-RESOLVE-001` diagnostics.

## Authority
- Normative: [CORE_V1.md](../02-specifications/language/CORE_V1.md) (modules, calls, and execution), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md) (project inputs; names; lexical and binding clarifications), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md) (code registry)
- Decision: [ADR-008](../01-architecture/decisions/ADR-008-multi-version-anti-workaround-roadmap.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `SEM`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Crate:** `crates/wolio-semantic` (submodule `resolver`, depends on `wolio-parser`, `wolio-ast`, `wolio-diagnostics`).
- **Diagnostic code:** All resolution, duplicate, visibility, shadowing, missing/duplicate implementation, import cycle, and recursive call cycle violations emit `WOLIO-RESOLVE-001`.
- **Reserved builtins & binding names (`WOLIO-RESOLVE-001` if redeclared or shadowed):** `Bool`, `Int`, `String`, `Unit`, `Option`, `Result`, `None`, `Some`, `Ok`, `Err`, `unit`, `console`, `result`.

## Scope
In scope:
- Module table for the compiled package from T004 discovery; `tests/**/*.wol` modules excluded from ordinary compilation.
- Import resolution, qualified `module::symbol`, and lexical local names.
- Binding rules (reserved names, shadowing, duplicates) and 1-to-1 `operation` to `implementation` pairing in the same module.
- Import-cycle and recursive operation call-cycle rejection on the resolved graph (`WOLIO-RESOLVE-001`).

Out of scope (owner):
- Project discovery and CLI envelopes (T004); types and recursive value types (T021); builtin generics and match (T022); persistent `sym_` IDs and query graph (T023); `dependencies` list enforcement (T031); test-module inclusion in `test`/`verify` (T032); package-closure imports (T070).

## Normative requirements
- One flat module per file; module names are unique within the package; duplicate module names fail with `WOLIO-RESOLVE-001` (CORE_V1, INTERFACE_CONTRACTS).
- Imports name modules, not paths. `module::symbol` resolves only imported public declarations; local names resolve lexically; no implicit prelude except builtins; imports cannot access private declarations (`WOLIO-RESOLVE-001`) (CORE_V1, INTERFACE_CONTRACTS).
- Imports may not form cycles, and operation calls may not form direct or indirect recursive call cycles; both emit `WOLIO-RESOLVE-001` (CORE_V1, INTERFACE_CONTRACTS, EVIDENCE_MODEL).
- Builtin type/constructor names and `console` cannot be redeclared; `result` is reserved as a binding name; parameters, `let` bindings, and pattern payloads may not shadow visible bindings; duplicate fields, variants, and declarations fail with `WOLIO-RESOLVE-001` (INTERFACE_CONTRACTS).
- Each operation has exactly one implementation in the same module (`WOLIO-RESOLVE-001`) (CORE_V1, INTERFACE_CONTRACTS).

## Acceptance criteria
Positive and boundary:
- [ ] Imported public symbols resolve across modules; local names resolve lexically
- [ ] Builtins (`Bool`, `Int`, `String`, `Unit`, `Option`, `Result`, `unit`, `console::print`) resolve without an import; nothing else is implicitly visible
- [ ] Test modules do not enter ordinary compilation

Rejection and failure:
- [ ] Duplicate module, declaration, field, and variant names are rejected (`WOLIO-RESOLVE-001`)
- [ ] Private and missing symbols, and qualified use without `import`, are rejected (`WOLIO-RESOLVE-001`)
- [ ] Import cycles and direct/indirect recursive call cycles are rejected (`WOLIO-RESOLVE-001`)
- [ ] Redeclared builtin/`console`, `result` bindings, and variable shadowing are rejected (`WOLIO-RESOLVE-001`)
- [ ] Missing or duplicate operation implementations are rejected (`WOLIO-RESOLVE-001`)

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass
- [ ] No semantics beyond the cited authority; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo run -p wolio-cli -- check --project <sem-fixture-project> --json
```
Evidence: `.execution/reports/T020.md` with the SEM fixture list.

## Dependencies and open items
- Depends on: T004; blocks: T021.
- Open: none.

## Session 3 module registration amendment

T020 validates `[modules]` exact name-to-project-relative-source mappings from
INTERFACE_CONTRACTS before symbol resolution. Reject unmapped .wol files, duplicate
paths, mismatched declarations and symlink/traversal escapes with WOLIO-MODULE-001
(Tier 0). Includes test modules only for test/verify; standalone frontend checks
remain diagnostic-only. Positive fixture: registered renamed module with updated
manifest. Negative fixtures: orphan source, duplicate mapping, wrong name, escape.

## Session 4 verification contract

Emit WOLIO-MODULE-001 (Tier 0 fatal) for source mapping failures and
WOLIO-MODULE-002 (Tier 0 fatal) for parsed declarations/logic without a registered
module/body owner. Include root_cause origin and module repair hints. Malformed
syntax remains SYNTAX-001. Callbacks belong to their containing operation;
host tooling is not Wolio source. Cover unmapped files, unowned parsed nodes,
legal callbacks and normal unused private bindings separately.

Authority: [DIAGNOSTIC_SPEC](../02-specifications/verification/DIAGNOSTIC_SPEC.md) and
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T020` (`crates/wolio-semantic`, `resolver` submodule).
- **Excluded owner:** Project discovery/CLI envelopes (`T004`), typing (`T021`–`T022`), `sym_` identity graph (`T023`), `dependencies [...]` checking (`T031`), `test`/`verify` module discovery (`T032`), and package-closure imports (`T070`).
- **Semantic scope:** Single-target name resolution, module uniqueness, qualified visibility/imports, 1-to-1 `operation`/`implementation` pairing, import/recursion cycle rejection, and anti-orphan module/logic enforcement (`WOLIO-MODULE-001`/`002`).
- **Diagnostic/response:** Emits `WOLIO-MODULE-001` (fatal unmapped/orphan file), `WOLIO-MODULE-002` (fatal parsed unowned logic), and `WOLIO-RESOLVE-001` (duplicate/private/missing/shadowed symbols, import/call cycles, missing implementation) with `root_cause`.
- **Evidence:** Resolver unit tests and `SEM` resolution/cycle/orphan conformance fixture results recorded in `.execution/reports/T020.md`.
- **Positive acceptance:** Imported `pub` symbols resolve across modules, local lexical bindings resolve uniquely, and V1 builtins resolve without import while callbacks and host docs are not flagged as orphan logic.
- **Negative acceptance:** Unmapped files (`WOLIO-MODULE-001`), unowned logic (`WOLIO-MODULE-002`), duplicate/private/missing/shadowed names, missing implementations, and import or recursive call cycles (`WOLIO-RESOLVE-001`) are rejected.
- **Limitations:** Static name/module binding only (`A02` subset); does not check types, refinement bounds, effects, or runtime behavior.
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T004` (no external toolchain or host prerequisites beyond Rust).
- **Dependency:** Depends on: `T004`; blocks: `T021`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
