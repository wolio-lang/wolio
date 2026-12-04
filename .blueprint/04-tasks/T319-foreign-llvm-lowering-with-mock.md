# T319: Lower WASI calls and fixed-width integers to verified native IR

> **Active contract:** WASI Component Model/WIT lowering and runtime parity. The
> filename is retained as a navigation key from the superseded foreign/mock draft.

| Field | Value |
|---|---|
| Milestone | `M14` |
| Priority | `P0` |
| Depends on | T318 |
| Blocks | T320 |
| Acceptance families | V3-FFI, NATIVE |
| Bounded areas | `crates/wolio-ir`, `crates/wolio-codegen`, `crates/wolio-verify` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T319.md` |

## Objective

Lower WASI calls and fixed-width integers to verified native IR, following the Session 3 ADR-010 language amendment.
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

- Add `WitComponentCall` and `WitResourceDrop` IR nodes plus opaque runtime handle
  types and fixed-width i8/i16/i32 mappings. Only VerifiedWolioIr reaches codegen.
- Native output calls `wolio_rt_wasi_*` runtime entrypoints implementing T318;
  interpreter and native share component loading, resource policy and WIT mapping.
- Emit verified textual LLVM IR (.ll) and use pinned clang to link the Wolio runtime
  plus the pinned embedded WASI runtime. Component imports never become -l flags
  or arbitrary extern C library declarations. Unsupported target capabilities fail
  explicitly; codegen cannot silently reinterpret a WIT call or use a native fallback. The internal runtime C ABI remains.
- Preserve refinement decode checks, typed WitError branches, integer arithmetic
  checks and resource cleanup. Production calls do not install optional clause
  guards; a separate verification execution mode runs adversarial clauses.
- Run differential fixtures with identical components, seeds and quotas for both
  backends, including traps, invalid payloads, memory/fuel failures and drops.
  T320 completes M14 by adding actor execution; T314 handles full V3 tool parity.

Use the existing 14-crate dependency graph: diagnostics is a leaf; AST depends
on diagnostics; lexer/parser depend on AST/diagnostics; semantic owns resolver,
types, graph, contracts, effects, analyzer; runtime depends on AST/semantic/
diagnostics; verify consumes semantic/runtime; IR consumes semantic; codegen
consumes IR/runtime; agent consumes parser/semantic/verify. No LLVM dependency
outside codegen and no new crate cycle. Scope is limited to the listed areas;
other tasks consume these results instead of implementing a second model.

## Acceptance criteria

Positive and boundary:
- [ ] Pinned components execute identically in interpreter/native.
- [ ] Fixed-width checked arithmetic and resource drops agree.

Rejection and failure:
- [ ] Unverified IR and arbitrary native library imports are rejected.
- [ ] Traps and quota failures match typed error categories across backends.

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

Depends on: T318; blocks: T320. No owner baseline acceptance is implied.
