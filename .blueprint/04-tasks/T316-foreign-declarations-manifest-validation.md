# T316: Parse WIT component imports and validate pinned WASI manifest entries

| Field | Value |
|---|---|
| Milestone | `M14` |
| Priority | `P0` |
| Depends on | T311 |
| Blocks | T317 |
| Acceptance families | V3-FFI |
| Bounded areas | `crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-package`, `crates/wolio-diagnostics` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T316.md` |

## Objective

Parse WIT component imports and validate pinned WASI manifest entries, following the Session 3 ADR-010 language amendment.
Existing task IDs and filenames remain stable for navigation; their former
C-glue/mock implementation instructions are replaced by this contract.

## Authority

- [CORE_V3.md](../02-specifications/language/CORE_V3.md)
- [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md)
- [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md)
- [IMPLEMENTATION_SPECIFICATION_V3.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md)
- [DIAGNOSTIC_SPEC.md](../02-specifications/verification/DIAGNOSTIC_SPEC.md)
- [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md)
- [EXECUTION_CONTRACTS.md](EXECUTION_CONTRACTS.md)

## Self-contained implementation context and normative scope

- Parse `wit Alias = "namespace:package/interface@version" { resource Name;
  operation Name(params) -> type { clauses } }` as `WitImportDecl` with resource
  and operation members. Member operations do not require Wolio implementations.
- Resolve members as `Alias::Member`; validate signatures against pinned WIT bytes.
  `sym_` kinds are `wit_import`, `wit_op`, and `resource`; member symbol paths
  include the alias to avoid collisions between equally named interface members.
- Read `[capabilities.wasi].allowed_components` records containing id, component
  path, WIT path, both SHA-256 digests, positive memory/fuel quotas. Reject absent,
  unauthorized, or mismatched artifacts with `WOLIO-WASI-001` before loading.
  Use normalized project-relative paths; reject symlink/traversal escapes.
- Include WIT/component bytes, quotas, and capability policy in snapshot hashes.
  `wolio.lock` records component IDs and digests; offline builds use exact pinned
  artifacts and never fetch mutable/latest versions implicitly.
- Only external grants/quota increases/breaking exported schema changes trigger
  HUMAN_REQUIRED. Binding internal code within the envelope remains AUTO.
- Reject legacy `foreign` syntax with WOLIO-SYNTAX-001. Runtime execution belongs
  to T318, ownership/fixed widths to T317, native lowering to T319.

Use the existing 14-crate dependency graph: diagnostics is a leaf; AST depends
on diagnostics; lexer/parser depend on AST/diagnostics; semantic owns resolver,
types, graph, contracts, effects, analyzer; runtime depends on AST/semantic/
diagnostics; verify consumes semantic/runtime; IR consumes semantic; codegen
consumes IR/runtime; agent consumes parser/semantic/verify. No LLVM dependency
outside codegen and no new crate cycle. Scope is limited to the listed areas;
other tasks consume these results instead of implementing a second model.

## Acceptance criteria

Positive and boundary:
- [ ] Pinned local component and matching WIT resolve deterministic member identities.
- [ ] Offline resolution checks component and WIT hashes.

Rejection and failure:
- [ ] Unknown component, changed bytes or path escape fails WOLIO-WASI-001.
- [ ] V3 syntax in V1/V2 fails WOLIO-FEATURE-001.
- [ ] Legacy foreign declarations fail WOLIO-SYNTAX-001.

Completion:
- [ ] Common gates pass and conformance evidence is recorded in the report.
- [ ] Version 1/2 execution remains unchanged; V3 syntax uses the version gate.

## Verification

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

These are future implementation checks, not checks executed during blueprint
preparation. Record actual fixture inputs, exits, and failures under the report
contract; missing runtimes/services are blocked evidence, never a simulated pass.

## Dependencies and open items

Depends on: T311; blocks: T317. No owner baseline acceptance is implied.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T316` (`crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-package`, `crates/wolio-diagnostics`; legacy filename retained per `ADR-010`).
- **Excluded owner:** WIT resource linearity & fixed-width integers (`T317`), WASI sandbox execution & Canonical ABI marshalling (`T318`), native WASI LLVM lowering (`T319`), and legacy host C-FFI (`foreign`, permanently retired).
- **Semantic scope:** Parsing `wit Alias = "namespace:package/interface@version" { ... }` declarations, assigning `wit_import`/`wit_op`/`resource` `sym_` IDs, validating `[capabilities.wasi].allowed_components` (normalized paths, dual `.wasm`/`.wit` SHA-256 pins, positive memory/fuel quotas, `wolio.lock` pinning), and rejecting legacy `foreign` syntax.
- **Diagnostic/response:** Owns `WOLIO-WASI-001` (missing, unauthorized, unpinned, digest-mismatched, escaping-path, or disallowed-host-import components), `WOLIO-SYNTAX-001` (legacy `foreign`), and `WOLIO-FEATURE-001` (V1/V2).
- **Evidence:** `V3-FFI` component/WIT parsing, dual SHA-256 pin verification, offline lock validation, and rejection fixtures (`S7-12`, `S9-06`/`08`) recorded in `.execution/reports/T316.md`.
- **Positive acceptance:** Pinned local `.wasm` components and matching `.wit` interfaces parse, bind deterministic `sym_` identities, hash into project snapshots/locks, and pass offline digest checks.
- **Negative acceptance:** Unknown/unpinned components, altered `.wasm`/`.wit` bytes, path/symlink escapes (`WOLIO-WASI-001`), legacy `foreign` declarations (`WOLIO-SYNTAX-001`), and V3 syntax under V1/V2 (`WOLIO-FEATURE-001`) fail.
- **Limitations:** Compile-time declaration and digest-pin validation only; does not execute Wasm code (`T318`), verify component internal correctness, or permit native C-FFI (`-l`/`dlopen`).
- **External prerequisites:** Accepted Revision 3.0 baseline, `T311`, and pinned local `.wasm`/`.wit` conformance test fixtures.
- **Dependency:** Depends on: `T311`; blocks: `T317`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
