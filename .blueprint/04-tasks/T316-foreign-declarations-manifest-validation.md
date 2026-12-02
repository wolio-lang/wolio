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
