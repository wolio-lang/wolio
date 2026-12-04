# T318: Execute sandboxed WASI components with checked Canonical ABI boundaries

| Field | Value |
|---|---|
| Milestone | `M14` |
| Priority | `P0` |
| Depends on | T317 |
| Blocks | T319 |
| Acceptance families | V3-FFI |
| Bounded areas | `crates/wolio-semantic`, `crates/wolio-runtime`, `crates/wolio-verify` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T318.md` |

## Objective

Execute sandboxed WASI components with checked Canonical ABI boundaries, following the Session 3 ADR-010 language amendment.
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

- Instantiate only digest-verified components in a pinned Component Model runtime.
  Host imports default to deny; exposed adapters intersect the component request
  with manifest network/filesystem/effect limits and declare ownership, lifetime,
  release/drop, quota, and error mapping. No host pointers or native dlopen.
- Marshal CORE_V3 §11 types using WIT Canonical ABI; validate nominal refinements
  on decode before exposing values. Reject malformed UTF-8, invalid enum tags,
  length/range violations or bad refinements as `WitError::DecodeError`.
- Imported operations return an outer `Result<T, WitError>`, with any component
  business Result nested in T. The complete closed error enum is Trap, DecodeError,
  FuelExhausted, MemoryLimit; errors lists include all four. Never forge success.
- Traps, memory limit and fuel exhaustion end the invocation safely and return the
  corresponding error. Isolation reduces host-memory exposure; it does not prove component business
  correctness, policy correctness, or absence of all resource/denial-of-service risk.
  Record runtime version and resource limits.
- T317 supplies resource ownership/drop rules; runtime dispatch enforces instance
  identity and exactly-once cleanup on success, error, trap and unwind.
- Refinements are always checked. Optional requires/ensures run only inside the
  adversarial fuzz harness, with independent oracle provenance.
- Stage 1 may use schema adapters or real deterministic embedded WASI with no host
  OS access. Stage 2 routes authorized imports into T309 ephemeral services only.

Use the existing 14-crate dependency graph: diagnostics is a leaf; AST depends
on diagnostics; lexer/parser depend on AST/diagnostics; semantic owns resolver,
types, graph, contracts, effects, analyzer; runtime depends on AST/semantic/
diagnostics; verify consumes semantic/runtime; IR consumes semantic; codegen
consumes IR/runtime; agent consumes parser/semantic/verify. No LLVM dependency
outside codegen and no new crate cycle. Scope is limited to the listed areas;
other tasks consume these results instead of implementing a second model.

## Acceptance criteria

Positive and boundary:
- [ ] Typed component success and nested business errors survive round trip.
- [ ] Refinement decode validation and cleanup work on every exit path.

Rejection and failure:
- [ ] Trap/fuel/memory failure returns the matching WitError without host termination.
- [ ] Unauthorized host import fails closed.
- [ ] Bad WIT payload produces DecodeError, never nominal construction bypass.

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

Depends on: T317; blocks: T319. No owner baseline acceptance is implied.
