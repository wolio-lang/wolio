# T309: Implement schema-bound unit verification and ephemeral integration sandboxes

> **Active contract:** Schema-driven hermetic testing and ephemeral live sandboxes.
> The filename is retained as a navigation key; handwritten mocks are rejected.

| Field | Value |
|---|---|
| Milestone | `M14` |
| Priority | `P0` |
| Depends on | T308 |
| Blocks | T310 |
| Acceptance families | V3-IO |
| Bounded areas | `crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-verify`, `crates/wolio-runtime` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T309.md` |

## Objective

Implement schema-bound unit verification and ephemeral integration sandboxes, following the Session 3 ADR-010 language amendment.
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

- Parse `test name for Op [with schema("id") | with sandbox("profile")] block`
  into `TestEnv::{Schema, Sandbox}`; T312 reuses this on `property` declarations.
- `[schemas]` pins authoritative OpenAPI/JSON Schema/Protobuf/SQL DDL/WIT inputs.
  Unit adapters generate seeded schema-valid payloads and explicitly tagged invalid
  boundary cases. No agent-written handler body or arbitrary return table is allowed.
- `[sandbox]` profiles identify pinned container images, schema IDs, and local
  network/filesystem limits. `verify --integration` runs real ephemeral services
  with bounded startup/readiness/teardown and captures service/schema hashes.
- `test` and ordinary `verify` run the hermetic unit stage. Integration declarations
  remain `not_run` until `--integration`; required integration evidence blocks
  finalization. The integration flag adds integration tests, not a bypass of unit tests.
- Runtime dispatch uses schema adapters in unit mode and authorized real adapters
  in integration mode. Unconfigured or ambient host I/O fails `WOLIO-EFFECT-002`.
  Reject legacy `with_mock` with `WOLIO-ANALYZER-006`.
- Refinement checks run in both stages. Optional requires/ensures run only in
  adversarial fuzz mode; schema mocks never certify behavior of a live service.
- Persisted fixtures and replay inputs must bind schema ID/version, canonical
  encoding hash, and an explicit migration/replay rule. Stable field names alone
  do not authorize replay; unsupported or missing versions are `unknown`/blocked.
- T310 adds resource adapter acquisition and T318 adds real WASI component execution;
  this task owns test-environment isolation and lifecycle only.

Use the existing 14-crate dependency graph: diagnostics is a leaf; AST depends
on diagnostics; lexer/parser depend on AST/diagnostics; semantic owns resolver,
types, graph, contracts, effects, analyzer; runtime depends on AST/semantic/
diagnostics; verify consumes semantic/runtime; IR consumes semantic; codegen
consumes IR/runtime; agent consumes parser/semantic/verify. No LLVM dependency
outside codegen and no new crate cycle. Scope is limited to the listed areas;
other tasks consume these results instead of implementing a second model.

## Acceptance criteria

Positive and boundary:
- [ ] Same seed/schema produces the same unit cases offline.
- [ ] Integration runs a pinned local service, captures evidence, and cleans up on failure.
- [ ] Missing integration execution is recorded as not_run.

Rejection and failure:
- [ ] Hand-authored with_mock is rejected (WOLIO-ANALYZER-006).
- [ ] Unconfigured effects or sandbox escape fail WOLIO-EFFECT-002.
- [ ] Missing service/runtime/schema cannot yield pass evidence.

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

Depends on: T308; blocks: T310. No owner baseline acceptance is implied.

## Session 4 verification contract

Implement EVIDENCE_MODEL schema closure/provenance and both lifecycle stages.
Unit response substitution is generated exclusively from pinned schemas, including
referenced OpenAPI/JSON Schema files and imported Protobuf descriptors. Unsupported
constraints/missing behavioral oracle are unknown/not_run, not permissive defaults.
Normal test inputs/assertions remain legal; fabricated external response handlers
or tables fail ANALYZER-006. Missing/conflicting manifest configuration exits 2.
Use a local Testcontainers/Docker harness for real HTTP and database fixtures;
require unique network/volumes, generated credentials/data, bounded readiness and
run deadlines, and finally cleanup on success/failure/timeout/cancellation. No
production endpoints or guest Docker control. Capture actual requests/assertions,
image/runtime/profile hashes, readiness and cleanup outcomes. Cleanup failure fails
the obligation; unavailable runtime/image yields not_run and blocks finalization.
Derive required stages from reachable external operations and policy, not selected
tests. Stage 1 failure blocks that obligation's Stage 2; pure code needs no sandbox.
Required fixtures: schema hash/reference drift; same-seed offline cases; invalid
case tagging; missing oracle/zero valid cases; handwritten override rejection;
real pinned HTTP/database round-trip; missing Docker; readiness timeout; assertion
failure with teardown; cleanup failure; omitted integration blocks finalization.
T312 adds property syntax/shrinking and consumes these adapters, not duplicate mocks.

Authority: [DIAGNOSTIC_SPEC](../02-specifications/verification/DIAGNOSTIC_SPEC.md) and
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md).

Session 2 assurance boundary: policy/oracle provenance is owner-controlled and
immutable for a candidate. Changing it, the schema closure, adapter, toolchain or
input invalidates affected evidence; the agent cannot rewrite expectations to make
a candidate pass. Schema validity is not business correctness.

## Revision 3.0 candidate integration

Extend T025 minimum host admission with pinned schema/OCI/generator, run-owned service lifecycle, readiness/teardown receipts and protected harness/oracle in schema-2 evidence. Missing runtime/image/service is not_run, no synthetic Stage-1 result becomes Stage-2 pass. Cleanup failure fail/ambiguity unknown; no production credentials. Valid schema does not prove business semantics.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.
