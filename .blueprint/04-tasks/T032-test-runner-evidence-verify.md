`.blueprint/04-tasks/T032-test-runner-evidence-verify.md`
# T032: Implement test discovery, runner, evidence model and `verify` CLI

| Field | Value |
|---|---|
| Milestone | `M03` |
| Priority | `P0` |
| Depends on | T036 |
| Blocks | T033 |
| Acceptance families | EVID |
| Bounded areas | verification (`crates/wolio-verify`), CLI (`crates/wolio-cli`) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T032.md` |

## Objective
Discover and execute Wolio `test` declarations deterministically with contract
refinement checks enabled, aggregate obligation evidence bound to the snapshot, and expose
`wolio test` and `wolio verify`.

## Authority
- Normative: [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md), [CORE_V1.md](../02-specifications/language/CORE_V1.md), [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `EVID`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- Inclusion of `tests/**/*.wol` and in-module `test <name> for <op> { ... }`
  declarations in `test` and `verify` modes.
- Deterministic test execution order, per-test captured console output, and
  guard/fault reporting.
- Obligation evidence records (`static`, `runtime_guard`, `test`, `property_fuzz`, `review`;
  `pass`, `fail`, `not_run`, `unknown`) bound to snapshot/declaration hashes.
- `wolio test` and `wolio verify` CLI commands in human and `--json` modes.
- Automated scalar boundary and property fuzzing mode (`wolio verify --fuzz`) to
  proactively defeat AI test-overfitting and hardcoded shortcuts on scalar operations.

Out of scope (owner):
- `inspect` and `impact` CLI commands and compatibility comparison (T033).
- M04 analyzer policy checks, review disposition ledger and `finalize` (T044).

## Normative requirements
- Test blocks must type-check as `Bool` and resolve their target operation;
  `true` passes, `false` or any runtime/contract fault fails. Source tests
  cannot catch or suppress contract violations (CORE_V1, INTERFACE_CONTRACTS).
- `test` executes in deterministic module/name order with isolated captured
  `console::print` output (CORE_V1, INTERFACE_CONTRACTS).
- Each obligation records `id`, `symbol`, `clause`, `source_hash`,
  `tool_version`, `method` (`static`, `runtime_guard`, `test`, `property_fuzz`, `review`),
  `status` (`pass`, `fail`, `not_run`, `unknown`) and related diagnostic/test
  IDs (EVIDENCE_MODEL).
- An installed runtime guard is reported with method `runtime_guard`, never as
  universal static proof; test success applies only to recorded test inputs;
  unsupported checks remain `not_run` (EVIDENCE_MODEL).
- Required records identify obligation scope, enforcer, normalized snapshot,
  dependency closure, policy/oracle, toolchain, adapter, and inputs. Optional
  clauses remain `property_fuzz`; a required production invariant without an
  enforcer is `unknown` and blocks its gate.
- `verify` runs `check`, `test` and M03 evidence gates (including required tests
  for operations and reachable declared error/boundary paths), binding evidence
  to exact source, manifest, lockfile, compiler and policy hashes. Any changed
  input or delete/recreate incarnation invalidates prior evidence
  (CONTRACT_DESIGN, SEMANTIC_MODEL, EVIDENCE_MODEL).
- `wolio verify --fuzz` exercises operations against scalar and nominal-refinement
  boundary values (`Int::MIN`, `Int::MAX`, `-1`, `0`, `1`, refinement thresholds,
  inequality bounds) and seeded deterministic PRNG fuzz samples satisfying
  parameter refinement types and optional `requires`, verifying optional `ensures`
  and Critic-synthesized adversarial properties; falsifications fail with
  `WOLIO-VERIFY-002` (or `WOLIO-CONTRACT-003`) (ADR-010, CONTRACT_DESIGN, DIAGNOSTIC_SPEC).

## Acceptance criteria
Positive and boundary:
- [ ] `wolio test` and `wolio verify` execute tests in deterministic module/name order
- [ ] Evidence distinguishes `static`, `runtime_guard`, `test` and `review` methods and `pass`/`fail`/`not_run`/`unknown` statuses
- [ ] Evidence is bound to `(symbol, declaration_hash, snapshot_hash)` and tool version
- [ ] Required records include enforcer, policy/oracle provenance, dependency closure, toolchain/adapter and input identities
- [ ] `wolio verify --fuzz` passes for correct contract-bounded scalar operations

Rejection and failure:
- [ ] Any source, manifest, lockfile or policy edit — or delete/recreate at the same semantic key — invalidates old evidence
- [ ] Missing required boundary or reachable declared-error test coverage fails `verify`
- [ ] False test results and runtime or contract faults inside tests fail with exit code 1 and structured diagnostics
- [ ] Under `wolio verify --fuzz`, an operation violating `ensures` on boundary/fuzz inputs fails with `WOLIO-VERIFY-002`
- [ ] Oracle/policy weakening cannot produce a pass; changed source/schema/toolchain/adapter/input invalidates affected evidence
- [ ] A fuzz pass cannot satisfy an obligation whose production invariant lacks a production enforcer

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass
- [ ] No semantics beyond the cited authority; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo run -p wolio-cli -- test --project <evid-fixture-project> --json
cargo run -p wolio-cli -- verify --project <evid-fixture-project> --json
```
Evidence: `.execution/reports/T032.md` with the EVID fixture list.

## Dependencies and open items
- Depends on: T036; blocks: T033.
- Open: none.

## Session 4 verification contract

Implement EVIDENCE_MODEL aggregation with pass/fail/not_run/unknown preserved.
Record source/provenance hashes and required-obligation coverage; never count
missing oracle or zero valid samples as passing fuzz evidence. Provide old/new
reverse-closure invalidation and original-code root_cause regression records for
T044 to consume; unsupported V3 schema/container stages are not_run, not simulated.
Verify a changed producer invalidates downstream evidence, and unrelated exact
cached obligations are reusable only with recorded unchanged dependencies.

Authority: [DIAGNOSTIC_SPEC](../02-specifications/verification/DIAGNOSTIC_SPEC.md) and
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md).

## Revision 3.0 candidate integration

Consume T036 required sets and T025 trusted invocation receipts. Own evidence schema-2 normalization, child coverage, aggregation, invalidation and exact-closure reuse in EVIDENCE_MODEL. Bound decision/default/contract/schema/enforcer/producer/epoch drift invalidates affected evidence. Reject self-published guest pass, missing enforcer and stale tuple; preserve unknown plus not_run children. Test admission never requires the future test result. This is the single evidence engine consumed by agent/release.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Session 3 assurance boundary (no formal implementation allocation)

Consume [ASSURANCE_MODEL](../02-specifications/verification/ASSURANCE_MODEL.md)
and ADR-016 claim limits. Keep the five existing methods and four execution
statuses in evidence schema 2. Reject proof/model-check/certificate/translation
claims disguised as static/review pass; required unsupported formal examination
remains not_run with unknown adequacy and ineligible affected gate. No new wire
status or prover/kernel service belongs to T032. Existing closure/invalidation
and immutable child history rules apply; do not remove a requirement to fit a
consumer. S3-01/02/05/09/10/12/13/15 acceptance designs exercise these boundaries
through current input rejection, scoped reporting and aggregation. Future formal
positive runs require separately allocated methods/schemas/tools, not mock proof.

## Revision 3.0 Session 6 handoff

T032 remains the single evidence aggregation and invalidation owner. It admits
formal results only after their method-specific producer has supplied a valid
result through the formal-assurance boundary; it does not parse certificates,
run a proof kernel, perform model checking, or validate lowering. T075–T079 own
those producers. This is an explicit handoff, not an expansion of T032 and not
a second evidence engine.
