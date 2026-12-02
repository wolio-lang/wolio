# T317: Type-check WIT resource ownership and fixed-width integers

| Field | Value |
|---|---|
| Milestone | `M14` |
| Priority | `P0` |
| Depends on | T316 |
| Blocks | T318 |
| Acceptance families | V3-FFI, V3-DATA |
| Bounded areas | `crates/wolio-semantic`, `crates/wolio-runtime` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T317.md` |

## Objective

Type-check WIT resource ownership and fixed-width integers, following the Session 3 ADR-010 language amendment.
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

- Introduce `Type::WitResource(instance, resource_id)` with opaque handles.
  Borrowed resource parameters cannot escape. Owned constructor results have the
  sole exception `Result<Handle, WitError>` and must be immediately exhaustively
  matched into a lexical owned binding. Drop once at scope exit or unwinding.
- Reject copying, aliasing, repeated arguments, ordinary composite/collection
  storage, lambda capture, actor messaging and cross-instance use with
  `WOLIO-WASI-002`. Ordinary resource rules retain `WOLIO-RESOURCE-001`.
- Add UInt8/UInt16/UInt32 and Int8/Int16/Int32 with the exact 8/16/32-bit ranges.
  Arithmetic is checked; overflow, divide-by-zero and invalid shifts (`n < 0` or
  `n >= width`) fault WOLIO-RUNTIME-001. Signed MIN / -1 faults; MIN % -1 is zero.
- Narrowing uses `UInt8::from_uint(x)` / `Int8::from_int(x)` and corresponding
  wider names; widening uses `UInt8::to_uint(x)` / `Int8::to_int(x)`, never methods.
  No implicit casts; boundary 255/256 and -128/-129 distinguish success/fault.
- Check the recursive WIT type mapping in CORE_V3 §11, including nominal decoding
  validation. Unsupported Stream/Secret/ActorRef/Reply/Decimal mappings reject
  with WOLIO-TYPE-001. T318 owns actual marshalling.
- WIT calls require `Wasi::Call` and explicit dependencies; missing declarations
  fail WOLIO-EFFECT-001 / WOLIO-DEPENDENCY-001.

Use the existing 14-crate dependency graph: diagnostics is a leaf; AST depends
on diagnostics; lexer/parser depend on AST/diagnostics; semantic owns resolver,
types, graph, contracts, effects, analyzer; runtime depends on AST/semantic/
diagnostics; verify consumes semantic/runtime; IR consumes semantic; codegen
consumes IR/runtime; agent consumes parser/semantic/verify. No LLVM dependency
outside codegen and no new crate cycle. Scope is limited to the listed areas;
other tasks consume these results instead of implementing a second model.

## Acceptance criteria

Positive and boundary:
- [ ] Owned resource result immediately matched and dropped once succeeds.
- [ ] Integer boundary and widening behavior match exact ranges.

Rejection and failure:
- [ ] Resource alias/storage/cross-instance transfer fails WOLIO-WASI-002.
- [ ] Implicit integer conversion fails WOLIO-TYPE-001.
- [ ] Overflow or invalid shifts fail WOLIO-RUNTIME-001.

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

Depends on: T316; blocks: T318. No owner baseline acceptance is implied.
