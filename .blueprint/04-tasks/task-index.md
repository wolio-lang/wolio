`.blueprint/04-tasks/task-index.md`
# Task index (V1, V2, and V3)

Register of every allocated Wolio task ID across V1 (`M01`–`M07`, including the
optional formal-assurance lane), V2
(`M08`–`M11`), and V3 (`M12`–`M15`). Read [DOCUMENT_AUTHORITY.md](../DOCUMENT_AUTHORITY.md)
and [BASELINE-V1.md](../BASELINE-V1.md) first, then
[EXECUTION_CONTRACTS.md](EXECUTION_CONTRACTS.md) for shared rules. Live task
states belong only to `.execution/task-status.md`.

---

## Part I — V1 Tasks (`M01`–`M07`, `[language] version = "1"`)

Milestone summary: [V1-TASKS.md](V1-TASKS.md). Individual task contract files below are the sole normative authority.

### M01 — Frontend (entry: owner V1 baseline acceptance)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T001 | [T001-workspace-skeleton.md](T001-workspace-skeleton.md) | owner baseline acceptance | common gates |
| T002 | [T002-minimal-lexer.md](T002-minimal-lexer.md) | T001 | FRONT lexical (incl. V1+V2+V3 reserved keywords) |
| T003 | [T003-minimal-parser-ast.md](T003-minimal-parser-ast.md) | T002 | FRONT grammar |
| T004 | [T004-diagnostics-cli.md](T004-diagnostics-cli.md) | T003 | FRONT CLI; all M01 |

### M02 — Executable core (entry: M01)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T020 | [T020-resolver-visibility.md](T020-resolver-visibility.md) | T004 | SEM resolution/cycles; orphan mapping/logic (`WOLIO-MODULE-001`/`002`) |
| T021 | [T021-nominal-record-enum-types.md](T021-nominal-record-enum-types.md) | T020 | SEM constructors/types |
| T022 | [T022-generics-match-result.md](T022-generics-match-result.md) | T021 | SEM matches/Result |
| T023 | [T023-semantic-identity-graph.md](T023-semantic-identity-graph.md) | T022 | ID |
| T025 | [T025-host-execution-admission.md](T025-host-execution-admission.md) | T023 | EXECUTION console-stage admission |
| T024 | [T024-interpreter-run.md](T024-interpreter-run.md) | T025 | RUN; all M02 |

### M03 — Trial (entry: M02)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T030 | [T030-contract-predicates-guards.md](T030-contract-predicates-guards.md) | T024 | CONTRACT |
| T031 | [T031-errors-effects-dependencies.md](T031-errors-effects-dependencies.md) | T030 | EFFECT |
| T035 | [T035-assurance-input-normalization.md](T035-assurance-input-normalization.md) | T031 | ASSURANCE-INPUT |
| T036 | [T036-requirement-decision-evaluator.md](T036-requirement-decision-evaluator.md) | T035 | ASSURANCE |
| T032 | [T032-test-runner-evidence-verify.md](T032-test-runner-evidence-verify.md) | T036 | EVID |
| T033 | [T033-inspect-impact-compatibility.md](T033-inspect-impact-compatibility.md) | T032 | QUERY |
| T034 | [T034-trial-examples-pilot.md](T034-trial-examples-pilot.md) | T033 | TRIAL; all M03 |

### M04 — Agent (entry: M03)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T040 | [T040-agent-envelopes-replay.md](T040-agent-envelopes-replay.md) | T034 | AGENT versions/query/replay |
| T041 | [T041-typed-plans-ast-diffs.md](T041-typed-plans-ast-diffs.md) | T040 | AGENT plan/raw-text/ID mapping |
| T046 | [T046-protected-authority-controller.md](T046-protected-authority-controller.md) | T041, T036 | AUTHORITY |
| T042 | [T042-scope-approval-tiers.md](T042-scope-approval-tiers.md) | T046 | AGENT deny/traversal/tier/expiry/revocation |
| T043 | [T043-transactional-apply-recovery.md](T043-transactional-apply-recovery.md) | T042 | AGENT crash/concurrent edits |
| T047 | [T047-assurance-business-dialogue.md](T047-assurance-business-dialogue.md) | T043, T046 | DIALOGUE |
| T044 | [T044-repair-finalize-review-analyzer.md](T044-repair-finalize-review-analyzer.md) | T043, T047 | AGENT repair/review/schema-versioned spine integrity/auto-prune/global regression; ANALYZER root causes; all M04 |

### M05 — Native (entry: M03, independent of M04)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T050 | [T050-typed-ir-verifier.md](T050-typed-ir-verifier.md) | T034 | NATIVE invalid IR |
| T051 | [T051-llvm-lowering.md](T051-llvm-lowering.md) | T050 | NATIVE arithmetic/branches |
| T052 | [T052-runtime-abi-linking.md](T052-runtime-abi-linking.md) | T051 | NATIVE records/enums/strings/console/guards |
| T053 | [T053-native-build-parity.md](T053-native-build-parity.md) | T052 | NATIVE all; all M05 |

### M06 — Evaluation (entry: M04)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T060 | [T060-benchmark-corpus.md](T060-benchmark-corpus.md) | T044 | BENCH corpus/eligibility |
| T061 | [T061-baseline-runners.md](T061-baseline-runners.md) | T060 | BENCH capabilities/budgets |
| T062 | [T062-paired-benchmark-runs.md](T062-paired-benchmark-runs.md) | T061 | BENCH complete runs |
| T063 | [T063-benchmark-analysis-report.md](T063-benchmark-analysis-report.md) | T062 | BENCH intervals/negative findings; all M06 |

### M07 — Toolchain core (entry: M04 and M05)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T070 | [T070-git-resolution-lock.md](T070-git-resolution-lock.md) | T044, T053 | PKG graph/conflicts/imports |
| T071 | [T071-package-integrity-offline.md](T071-package-integrity-offline.md) | T070 | PKG tamper/offline; all PKG |
| T072 | [T072-formatter.md](T072-formatter.md) | T071 | TOOL formatting |
| T073 | [T073-language-server.md](T073-language-server.md) | T072 | TOOL editor |
| T074 | [T074-release-distribution.md](T074-release-distribution.md) | T073 | TOOL clean install; all M07 |

### M07-F — Optional formal assurance lane (entry: applicable V1 semantic/native outputs)

The lane is part of the V1 blueprint but is not on the core T070→T074 release
chain. Each method is independently gated; a required assurance method blocks
only the obligation/release gate that names it. T032, T050, T053, and T074 retain
their existing owners and consume the explicit handoffs in their contracts.

| T075 | [T075-checked-ir-artifact-admission.md](T075-checked-ir-artifact-admission.md) | T023, T036, T050 | canonical CheckedWolioIr, ObligationGraph (`obl_`), SPO (`wolio.spo.v1`), and assurance-artifact admission |
| T076 | [T076-independent-trusted-verifier.md](T076-independent-trusted-verifier.md) | T075 | independent verifier and method-specific TCB declaration |
| T077 | [T077-bounded-model-checking.md](T077-bounded-model-checking.md) | T075, T076 | bounded state/actor/transaction model-check artifacts |
| T078 | [T078-deductive-proof-replay.md](T078-deductive-proof-replay.md) | T075, T076 | deductive obligations and replayable proof certificates |
| T079 | [T079-translation-validation.md](T079-translation-validation.md) | T050, T053, T076 | per-artifact source-to-target translation validation |

---

## Part II — V2 Tasks (`M08`–`M11`, `[language] version = "2"`)

Milestone summary: [V2-TASKS.md](V2-TASKS.md). Individual task contract files below are the sole normative authority.

### M08 — V1 Bug-Fix & Regression Gate (entry: V1 completion and owner V2 gate acceptance)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T201 | [T201-v1-defect-triage-regressions.md](T201-v1-defect-triage-regressions.md) | T063, T074 | V2-REGRESSION (triage & `BUG-*` fixtures) |
| T202 | [T202-v1-defect-remediation.md](T202-v1-defect-remediation.md) | T201 | V2-REGRESSION, all V1 families |
| T203 | [T203-language-version-isolation-gate.md](T203-language-version-isolation-gate.md) | T202 | V2-REGRESSION; all M08 |

### M09 — Finite Functional Streams, Immutable Collections & Exact Decimal (entry: M08)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T204 | [T204-v2-loop-predicate-parser.md](T204-v2-loop-predicate-parser.md) | T203 | V2-STREAM syntax |
| T205 | [T205-uint-bytes-decimal-scalars.md](T205-uint-bytes-decimal-scalars.md) | T204 | V2-DATA scalars, exact math, bitwise (`UInt`, `Bytes`, `Decimal`, bitwise) |
| T206 | [T206-bounded-for-loop-guards.md](T206-bounded-for-loop-guards.md) | T205 | V2-STREAM (Functional Stream Combinators; legacy filename) |
| T207 | [T207-immutable-list-canonical-map.md](T207-immutable-list-canonical-map.md) | T206 | V2-DATA collections (`List<T>`, `Map<K,V>`, `Set<T>`) |
| T208 | [T208-deterministic-typechecked-format.md](T208-deterministic-typechecked-format.md) | T207 | V2-DATA `format`; all M09 |

### M10 — Pure Predicates, Architecture Policy & Agent Protocol v2 (entry: M09)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T209 | [T209-reusable-pure-predicates.md](T209-reusable-pure-predicates.md) | T208 | V2-PRED |
| T210 | [T210-architecture-module-policy.md](T210-architecture-module-policy.md) | T209 | V2-ARCH (`WOLIO-ARCH-001`) |
| T211 | [T211-agent-protocol-v2-modules.md](T211-agent-protocol-v2-modules.md) | T210 | V2-AGENT (`protocol_version: 2`) |
| T212 | [T212-v2-anti-workaround-analyzer.md](T212-v2-anti-workaround-analyzer.md) | T211 | V2-AGENT, ANALYZER; all M10 |

### M11 — V2 Native Parity, Tooling & Algorithmic Benchmark (entry: M10)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T213 | [T213-v2-ir-llvm-native-lowering.md](T213-v2-ir-llvm-native-lowering.md) | T212 | V2-NATIVE |
| T214 | [T214-v2-formatter-lsp-parity.md](T214-v2-formatter-lsp-parity.md) | T213 | V2-NATIVE, TOOL |
| T215 | [T215-v2-algorithmic-benchmark.md](T215-v2-algorithmic-benchmark.md) | T214 | V2-BENCH, BENCH |
| T216 | [T216-v2-release-distribution.md](T216-v2-release-distribution.md) | T215 | V2-NATIVE, TOOL; all M11 |

---

## Part III — V3 Tasks (`M12`–`M15`, `[language] version = "3"`)

Milestone summary: [V3-TASKS.md](V3-TASKS.md). Individual task contract files below are the sole normative authority.

### M12 — V2 Bug-Fix, Memory & Performance Gate (entry: V2 completion and owner V3 gate acceptance)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T301 | [T301-v2-defect-triage-regressions.md](T301-v2-defect-triage-regressions.md) | T216 | V3-REGRESSION (V2 `BUG-*` suite & fixes) |
| T302 | [T302-cow-refcount-collections.md](T302-cow-refcount-collections.md) | T301 | V3-REGRESSION (CoW `List`/`Map` & zero leaks) |
| T303 | [T303-v3-version-isolation-lsp-profiling.md](T303-v3-version-isolation-lsp-profiling.md) | T302 | V3-REGRESSION; all M12 |

### M13 — Industrial Standard Library (`std::*`) & Opaque `Secret<T>` (entry: M12)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T304 | [T304-std-string-math-modules.md](T304-std-string-math-modules.md) | T303 | V3-STD (`std::string`, `std::math`) |
| T305 | [T305-std-collections-json-modules.md](T305-std-collections-json-modules.md) | T304 | V3-STD (`std::collections`, `std::json`) |
| T306 | [T306-opaque-secret-validation-provenance.md](T306-opaque-secret-validation-provenance.md) | T305 | V3-SECRET (`WOLIO-SECURITY-001`) |
| T307 | [T307-std-crypto-module.md](T307-std-crypto-module.md) | T306 | V3-STD, V3-SECRET (`std::crypto`); all M13 |

### M14 — Capability I/O, Schema Sandboxes, Transactions, WASI & Actors (entry: M13)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T308 | [T308-capability-gated-time-fs-net.md](T308-capability-gated-time-fs-net.md) | T307 | V3-IO (`std::time`, `std::fs`, `std::net`, `[capabilities]`) |
| T309 | [T309-hermetic-test-with-mock-sandbox.md](T309-hermetic-test-with-mock-sandbox.md) | T308 | V3-IO (schema-driven tests and ephemeral sandbox; legacy filename) |
| T310 | [T310-linear-resource-modifies-old-snapshots.md](T310-linear-resource-modifies-old-snapshots.md) | T309 | V3-TX (`resource` acquisition, `modifies`, `old(...)`, `WOLIO-RESOURCE-001`) |
| T311 | [T311-atomic-transaction-rollback.md](T311-atomic-transaction-rollback.md) | T310 | V3-TX (`transaction` rollback) |
| T316 | [T316-foreign-declarations-manifest-validation.md](T316-foreign-declarations-manifest-validation.md) | T311 | V3-FFI (WIT imports, WOLIO-WASI-001) |
| T317 | [T317-foreign-type-check-fixed-width-integers.md](T317-foreign-type-check-fixed-width-integers.md) | T316 | V3-FFI, V3-DATA (WIT ownership, WOLIO-WASI-002, UInt8..Int32) |
| T318 | [T318-foreign-contract-boundary-marshalling.md](T318-foreign-contract-boundary-marshalling.md) | T317 | V3-FFI (WASI sandbox and Canonical ABI) |
| T319 | [T319-foreign-llvm-lowering-with-mock.md](T319-foreign-llvm-lowering-with-mock.md) | T318 | V3-FFI, NATIVE (WASI LLVM/runtime parity; legacy filename) |
| T320 | [T320-actor-runtime-supervision.md](T320-actor-runtime-supervision.md) | T319 | V3-ACTOR, NATIVE; all M14 |

### M15 — Contract Property Fuzzing, Agent Protocol v3 & Industrial Release (entry: M14)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T312 | [T312-property-fuzz-shrinking-verifier.md](T312-property-fuzz-shrinking-verifier.md) | T320 | V3-FUZZ (`property`, `wolio verify --fuzz`, `WOLIO-FUZZ-001`) |
| T313 | [T313-agent-protocol-v3-mutations.md](T313-agent-protocol-v3-mutations.md) | T312 | V3-FUZZ, AGENT (`protocol_version: 3`) |
| T314 | [T314-v3-ir-llvm-formatter-lsp-parity.md](T314-v3-ir-llvm-formatter-lsp-parity.md) | T313 | V3-RELEASE, NATIVE, TOOL |
| T315 | [T315-v3-industrial-benchmark-release.md](T315-v3-industrial-benchmark-release.md) | T314 | V3-RELEASE, BENCH (W01–W16); all M15 |

## Revision 3.0 candidate allocation

ADR-014 adds T025 (M02), T035/T036 (M03), T046/T047 (M04) in previously
unallocated legal blocks. ADR-019 allocates T075–T079 to optional formal assurance
without making them release or deployment prerequisites. There is no T045. Rows are dependency mirrors, not live
status. [REVISION-3-MIGRATION](../06-project-management/REVISION-3-MIGRATION.md)
covers every old task and changed authority. No milestone/version feature is
moved and no task ID is recycled.

## Session 11 dependency DAG (derived view)

Each arrow is an immediate prerequisite edge from the task contracts above.
External baseline/version acceptance, installed host controls, model/tools/budget
and selected adapters remain readiness gates, not invented task nodes. M06 uses
local descriptor data; package/framework and V3 live evidence cannot be required
early. No concrete framework task is allocated; T035/T036 and T070/T071 provide
contract input support before any future framework consumer can be proposed.

```mermaid
flowchart TD
  T001 --> T002 --> T003 --> T004 --> T020 --> T021 --> T022 --> T023 --> T025 --> T024
  T024 --> T030 --> T031 --> T035 --> T036 --> T032 --> T033 --> T034
  T034 --> T040 --> T041 --> T046 --> T042 --> T043 --> T047 --> T044
  T023 --> T075
  T036 --> T075
  T050 --> T075
  T075 --> T076
  T075 --> T077
  T076 --> T077
  T075 --> T078
  T076 --> T078
  T050 --> T079
  T053 --> T079
  T076 --> T079
  T036 --> T046
  T046 --> T047
  T043 --> T044
  T034 --> T050 --> T051 --> T052 --> T053
  T044 --> T060 --> T061 --> T062 --> T063
  T044 --> T070
  T053 --> T070 --> T071 --> T072 --> T073 --> T074
  T063 --> T201
  T074 --> T201 --> T202 --> T203 --> T204 --> T205 --> T206 --> T207 --> T208
  T208 --> T209 --> T210 --> T211 --> T212 --> T213 --> T214 --> T215 --> T216
  T216 --> T301 --> T302 --> T303 --> T304 --> T305 --> T306 --> T307 --> T308
  T308 --> T309 --> T310 --> T311 --> T316 --> T317 --> T318 --> T319 --> T320
  T320 --> T312 --> T313 --> T314 --> T315
```

Corrected immediate Blocks mirrors are T063/T074→T201, T204→T205 and T205→T206;
no actual Depends-on edge, task ID, milestone or version is moved in Session 11.
T001's contract names pending revision-3.0 owner acceptance; predecessor execution
records are not silently upgraded. BENCHMARK_PLAN delegates corpus/harness/runs/
analysis to T060/T061/T062/T063 and later dataset extensions to T215/T315.

## Session 6 formal-assurance allocation

`T075`–`T079` (`M07-F`) are allocated to optional workspace crate `crates/wolio-assurance`
as optional claim producers outside the core 14-crate `T070`→`T074` release chain.
They do not block existing language/toolchain/release tasks and do not grant
deployment authority. `T075`–`T079` cover V1-present constructs in `M07-F` with
version-gated extensions for V2/V3 constructs once those semantic tasks exist.
Their contracts require the accepted revision-3.0 baseline, exact semantic
snapshots, coordinated formal wire schemas (Session 9), independent verifier
inputs, and pinned method-specific tools.

## Session 9 unified evidence envelope, formal wire DTOs, and five industrial release gates

[ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
and [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md)
fulfill the coordinated Session 9 wire-schema specification prerequisite above
without adding task IDs, crates, CLI subcommands, or DAG edges: leaf crate
`crates/wolio-diagnostics` (`T035`) hosts closed DTOs for `wolio.evidence-envelope`
(`schema_version: 3`), 16-group `wolio.assurance-input.v3`, `policy: 2` /
`contract: 2`, `wolio.checked-ir.v1`, `wolio.spo.v1`, `wolio.assurance-artifact.v1`,
`wolio.verifier-receipt.v1`, and `wolio.release-gate-receipt.v1` (preserving
closed `policy: 1, contract: 1, evidence: 2`), while 24 existing producer,
authority, aggregator, package, formal, and release task contracts (`T025`,
`T032`, `T035`, `T036`, `T040`, `T043`, `T044`, `T046`, `T053`, `T070`, `T071`,
`T074`, `T075`–`T079`, `T216`, `T309`, `T311`, `T312`, `T315`, `T318`, `T320`)
are amended in place per `ADR-020`. Pinned `M07-F` formal verifier/solver
binaries, owner distribution license, external vendor adapters, and owner
baseline acceptance remain independent readiness prerequisites.

## Session 10 professional vibe-coding benchmark (`BENCHMARK_PLAN` `r4`, `ADR-024`)

[ADR-024](../01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md)
and [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md) (`r4`) amend
`T034`, `T044`, `T060`–`T063`, `T215`, and `T315` in place per `ADR-020` with
zero task ID, crate, wire-schema, or DAG changes: `M06` (`350`), `M11` (`1,680`),
and `M15` (`2,100`) compare 7 primary arms (`WC`, `WD`, `GO`, `RUST`, `TS`,
`SPARK`, `OAC`) plus optional non-blocking `formal-r4` (`WF` consuming `T075`–`T079`
via `T032` without adding any `M06`→`M07-F` edge) and `OAC-TS` strata across all
19 metrics (`M01`–`M19`) under `max_candidate_evaluations = 16` (`C46-02`
resolved), `B-RULE-01` (no diagnostic-count correctness proxy), and `B-RULE-02`
(Five-Artifact Pre-Claim Freeze Gate). Pinned `GNAT`/`GNATprove` provisioning,
owner budget approval for the 7-arm `r4` matrices, independent corpus labeling,
and owner baseline acceptance remain open readiness prerequisites.

## Session 11 consolidated migration and 12-element contract completeness (`ADR-025`)

[ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md)
and [REVISION-3-MIGRATION](../06-project-management/REVISION-3-MIGRATION.md)
confirm the complete Revision 3.0 DAG (**78 registered tasks**, **88 immediate
dependency edges**, **0 cycles**, **0 `Depends on`/`Blocks` mismatches**, **0
invalidated tasks**, **0 recycled IDs**, no `T045`) and normalize all `78/78`
standalone contracts to explicit 12-element completeness while preserving
`T001` `BLOCKED`, `T002`–`T320` `PLANNED`, and pending owner baseline
acceptance. Non-semantic conflicts `C45-01` (`T302`), `C45-02` (`T308`/`T320`),
`C46-01` (`MUTATION_SCHEMA_V1`), and `C49-01` (mirrors) are reconciled at
candidate design; V3 semantic conflicts `D12-02` (`T304`) and `C45-03` (`T306`)
remain explicitly `OPEN`.
