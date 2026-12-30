`.blueprint/04-tasks/EXECUTION_CONTRACTS.md`
# V1–V3 task execution rules

Shared rules for every registered Wolio task across V1 (`T001`–`T079`), V2
(`T201`–`T216`), and V3 (`T301`–`T320`). Every V1 (`T001`–`T079`), V2
(`T201`–`T216`), and V3 (`T301`–`T320`) task's complete contract lives in its
own self-contained file registered in [task-index.md](task-index.md) (with
milestones also summarized in [V1-TASKS.md](V1-TASKS.md), [V2-TASKS.md](V2-TASKS.md), and
[V3-TASKS.md](V3-TASKS.md)). Actual readiness and live states belong only to
`.execution/task-status.md`.

## 1. Self-contained task execution principle

Every task file is engineered so an AI coding agent or human engineer can execute
that single task **without reading the entire repository**:
- Each task file embeds its **Self-contained implementation context** (exact
  crate path, allowed Cargo dependencies, required AST/data structures, exact
  diagnostic codes, and CLI/JSON behavior).
- You only need to read:
  1. `.execution/current-state.md` and `.execution/task-status.md` (to confirm readiness),
  2. The assigned task file (`04-tasks/Tnnn-*.md`), and
  3. Only if a deeper grammar/protocol edge case is needed, the specific normative
     file linked under `## Authority`.

## 2. Single source per fact

| Fact | Sole source |
|---|---|
| Language, protocol, package, and evidence behavior | Normative documents listed in [../DOCUMENT_AUTHORITY.md](../DOCUMENT_AUTHORITY.md) |
| Acceptance family definitions | [../05-quality/ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) |
| Milestone order and milestone gates | [../06-project-management/DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md) |
| One task's objective, scope, dependencies, self-contained rules, and verification | That task's individual contract file (`04-tasks/Tnnn-*.md`) as sole normative authority (`task-index.md`, `V1-TASKS.md`, `V2-TASKS.md`, `V3-TASKS.md` are non-normative indexes) |
| Task ID allocation and file location | [task-index.md](task-index.md) |
| Live status, blockers, decisions, and evidence | Repository `.execution/` |

On any difference between a task summary and a cited normative specification, stop
the affected task, record the exact conflict under `.execution/blockers/`, and
fix it in one documentation amendment.

## 3. Task registry, version blocks, and bug-fix control

- **Numbering blocks:**
  - **V1 (`M01`–`M07`):** `M01` `T001`–`T019`, `M02` `T020`–`T029`, `M03` `T030`–`T039`, `M04` `T040`–`T049`, `M05` `T050`–`T059`, `M06` `T060`–`T069`, `M07` `T070`–`T079`.
  - **V2 (`M08`–`M11`):** `M08` `T201`–`T203` (V1 Bug-Fix Gate), `M09` `T204`–`T208` (Finite Streams & Collections), `M10` `T209`–`T212` (Predicates, Architecture & Agent v2), `M11` `T213`–`T216` (V2 Native & Benchmark).
  - **V3 (`M12`–`M15`):** `M12` `T301`–`T303` (V2 Bug-Fix & Perf Gate), `M13` `T304`–`T307` (`std::*` & `Secret<T>`), `M14` `T308`–`T311`, `T316`–`T320` (Capability I/O, Transactions, WASI & Actors), `M15` `T312`–`T315` (Property Fuzzing & V3 Release).
- **Bug-fix records (`BUG-nnnn`):** Defects discovered during or after a task use
  `.execution/reports/BUG-nnnn.md` and must add a permanent failing-then-passing
  regression fixture under `tests/conformance/regressions/BUG-nnnn/`.
- IDs are never reused or renumbered. ADR-010 amends the existing feature contracts
(notably T044, T206, T309, and T316–T320) in place; legacy filenames remain navigation keys.
T206 is the Functional Stream Combinator contract despite its historical filename;
T309 is the schema/sandbox contract despite its historical mock filename; T316–T319
are the WASI/WIT contracts despite their historical foreign/mock filenames. Every behavior has exactly one
  implementing task. When a later task needs an earlier task's analysis, it
  consumes that analysis instead of reimplementing it.

### Existing-task amendment rule

Adding a task is allowed only when the behavior has a distinct implementation
owner, boundary, dependency, acceptance family, or lifecycle that cannot be
expressed by an existing contract. A later design must amend the existing task
in place when it only clarifies, narrows, extends, or hands off that task's
already-owned behavior. Every such amendment must add an explicit `Revision`
section to the affected contract naming the old boundary, new boundary, owner,
excluded owner, dependency, acceptance/evidence impact, and compatibility rule.
The index, baseline, milestone summary, authority register, and live preparation
report must then be updated together. A new task must never be used as a silent
replacement for an existing task, and a task contract must never be expanded by
implication from an ADR or a session report.

## 4. Common gates

Every Rust work unit runs:
- `cargo fmt --all -- --check`
- `cargo clippy --workspace --all-targets -- -D warnings`
- `cargo test --workspace`
(`T001` additionally runs `cargo check --workspace`).
Store compiler conformance fixtures under `tests/conformance/<family>/`, executed
by host-side tests through the real frontend/runtime. Keep tests independent of
network except explicitly marked Git integration tests with controlled local
repositories and V3 Stage 2 local ephemeral database/HTTP sandboxes. Integration
requires the EVIDENCE_MODEL lifecycle, pinned images and cleanup evidence; missing
Docker/services never count as a pass. Never require production credentials in CI.

## 5. Readiness and report contract

`READY` means the task contract exists, every `Depends on` task is `DONE`, and
the owner baseline for that version is accepted in `.execution/baseline-acceptance.md`.
Missing external prerequisites (LLVM toolchain for `M05`, model API access/budget
for `T034`/`M06`, owner license decision for `T074`) make the task `BLOCKED` with
a record under `.execution/blockers/`; they never permit simulated evidence.

Record implementation reports in `.execution/reports/Tnnn.md` and preparation
reports in `.execution/reports/PREP-nnnn.md`: task ID, baseline identity, changed
paths, implemented behavior, commands/exit results, fixture families, limitations,
and follow-up.

## Session 2 assurance and release rules

Every task that produces evidence names the obligation scope, enforcing component,
method, normalized snapshot, dependency closure, policy/oracle, toolchain,
adapter, inputs, and status. Changed bound inputs invalidate dependent evidence;
missing, failed, `not_run`, or required `unknown` records block the applicable
task gate. Implementation agents cannot weaken or replace owner policy/oracles to
obtain a pass. Source mutation acceptance, Wolio toolchain release, and financial
application deployment are separate decisions; task completion or a compiler
check never authorizes deployment. These rules extend EVIDENCE_MODEL,
APPROVAL_MATRIX_V1, LOCAL_PROTOCOL_V1, and RELEASE_CRITERIA without adding a
parallel evidence model or mandatory human code review.

## Session 3 financial execution rules

Financial task evidence must identify currency/policy inputs, the production
enforcer for any cross-record ledger invariant, and the resource adapter's
transaction scope. `Decimal` remains unitless fixed-scale 6 with explicit
rounding. Transaction outcomes distinguish rejection, rollback, rollback failure,
commit, and commit unknown; a timeout after a commit attempt is not payment
failure. Direct external effects are rejected inside a transaction unless a
future adapter declares deferred/compensating behavior. Retry claims bind an
operation identity, namespace, and retention interval; actor restart and crash
recovery do not imply cancellation or exactly-once effects. Persisted replay binds
schema ID/version, canonical encoding hash, and an explicit migration rule.
Missing policy, enforcer, adapter capability, or replay evidence is unknown and
blocks the relevant gate. These are documentation rules only until the owning
tasks become ready; no task status changes follow from them.

## Revision 3.0 candidate execution ownership

Additional allocated IDs are `T025` (`M02`), `T035`/`T036` (`M03`), `T046`/`T047`
(`M04`), and optional formal-assurance lane `T075`–`T079` (`M07-F`). All ten are
adopted as `PLANNED` (not `READY`) in `.execution/task-status.md` per `PREP-0039`
and `PREP-0043`. No `T045`, task move, recycled ID, or `READY` promotion is
introduced. Individual contracts and `task-index.md` name exact dependencies;
`REVISION-3-MIGRATION` records old/new lineage and all dispositions. `T001` and
every task still require owner baseline acceptance and actual external
prerequisites. Preparation does not promote `Tnnn` status to `READY`.

One owner per implementation behavior: `T023` semantic identity and typed graph
storage (including `req_`/`root_`/`dec_`/`obl_` storage); `T025` host admission/receipts;
`T035` input validation/local closure; `T036` graph requirement/decision/protected
`obl_` normalization and required-set derivation; `T032` evidence normalization/
aggregation/invalidation/reuse; `T040` transport/negotiation/replay; `T041` typed
plan/diff; `T046` protected authority/adoption/review state; `T042` tier/approval;
`T043` source publication; `T047` business question presentation/transport; `T044`
finalize/MCTS/review consumption; `T050` structural `VerifiedWolioIr`; `T053`
empirical differential parity; `T074` core V1 release packaging; and optional
`M07-F` `T075`–`T079` (`crates/wolio-assurance`) for canonical `CheckedWolioIr`/
`SPO` (`wolio.spo.v1`)/artifact admission (`T075`), independent verifier (`T076`),
bounded model checking (`T077`), deductive proof replay (`T078`), and per-artifact
translation validation (`T079`). Producers cannot self-approve policy/oracle or
replace trusted harnesses. Common Cargo gates validate toolchain implementation
only; no such check is production adapter or application deployment evidence.
Every generated invocation needs `T025` admission; missing host/runtime/service
remains `blocked`/`not_run` and cleanup failure is not pass.

## Session 11 task handoff and evaluation rules

Read each task's cited authority for its semantic details, never infer new semantics
from a benchmark. Self-contained contracts must identify the implementing owner,
scope and excluded owner, bounded crate/service dependencies, diagnostic/response
(or explicitly no new code), compatible consumer/version, evidence output,
positive/negative acceptance, limitations and external readiness prerequisites.
An out-of-scope list is a limitation, not a missing implementation. A later task
extends/consumes the earlier service; repeated integration fixtures do not assign
two implementation owners. Combined headings are allowed; exact heading spelling
is not a completeness test. The task template records these fields for future work.

Common fmt/clippy/test gates check Rust implementation. Documentation links/DAG
checks check documentation. Neither supplies Wolio conformance execution, production
adapter evidence, business oracle, benchmark result or deployment authority. For
non-Rust corpus/report edits run relevant data/document checks; Rust runner changes
still run common gates. Record which checks actually ran and their limitations.

BENCHMARK_PLAN owns paired datasets/arms/budgets, provenance and held-out protocol.
T060 corpus → T061 harness → T062 raw runs → T063 analysis remains M06; T215/T315
consume that harness with their own datasets after their runtime dependencies.
Missing model/tools/host/service/oracle remains blocked/not_run; passing a negative
denial fixture is not evidence for an absent positive integration. No routine
internal generated-code review is introduced; business adoption, POST_REVIEW
disposition, dataset labeling and technical implementation checks remain distinct.

## Session 3 assurance claim handoff (updated Session 6 / PREP-0044)

[ASSURANCE_MODEL](../02-specifications/verification/ASSURANCE_MODEL.md), `ADR-016`,
and `ADR-019` define method-specific assurance, formal status meaning, and proof
admission design. All claims name obligation, enforcer, method, scope, TCB, input
snapshot, and evidence. Existing schema-2 methods/statuses/closed schemas remain
unchanged; unsupported formal requirements cannot be encoded as `static`/`review`
pass. Required `unknown` or `not_run` blocks the affected gate. `T032` keeps sole
aggregation ownership (consuming formal receipts only via shared `crates/wolio-diagnostics`
DTOs after the coordinated Session 9 wire-schema amendment); `T050` remains
structural `VerifiedWolioIr` and `T053` remains empirical differential parity, not
semantic-preservation proof; `T312` remains property fuzzing. Formal implementation
scope is allocated to optional `M07-F` (`T075`–`T079`, `crates/wolio-assurance`);
exact serialized wire schemas (Session 9) and pinned checker/kernel dependencies
remain prerequisites before coding. No `Tnnn` readiness or owner baseline
acceptance follows from this design.

## Session 7 four-plane runtime and financial execution rules (`ADR-021`)

[INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md)
and [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md)
bind every runtime, adapter, and financial task to four non-substitutable planes:
(1) static compiler and optional `M07-F` formal checks, (2) `T025`/`wolio-runtime`
host isolation, quotas, guards, handle fencing, four-clock separation, and
`finally` cleanup (`fail` on error, `unknown` on ambiguity), (3) `A10` adapter/
database enforcement and independent oracles, and (4) `T046`/`T047` human business
authority (zero human code review). Universal claims on `saldo ledger`,
`exactly-once`, `payment success`, `rollback external effect`, `currency policy`,
and `reconciliation` are forbidden; any financial claim requires all six pillars
(`policy`, `adapter`, `durable identity`, `retention rule`, `isolation rule`, and
`independent oracle`) or remains `unknown`/`not_run`/`blocked`. Concrete vendor
payment/database/chain adapters remain external workload prerequisites and must
never be hardcoded into generic compiler/runtime tasks. Newly recorded task-vs-spec
conflicts `C45-01` (`T302`), `C45-02` (`T308`), and `C45-03` (`T306`), alongside
`D12-02` (`T304`), stop only the disputed syntax/registration sub-choices until
coordinated amendment.

## Session 8 agent workflow and human-firewall execution rules (`ADR-022`)

[AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md)
and [ADR-022](../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md)
govern all protocol, dialogue, authority, analyzer, and repair tasks (`T035`,
`T036`, `T040`–`T044`, `T046`, `T047`, `T075`, `T211`, `T212`, `T312`, `T313`):
- **Five-way epistemic discipline:** `fact` (`closed` provenance-bound inputs),
  `policy` (authenticated `H` rules/explicit decisions surviving deletion),
  `assumption` (explicit conditional `SPO`/provider premises), `default`
  (`delegated_candidate` active solely under exact active `T046` delegation;
  forbidden for `explicit_required`/`unsafe_to_default`), and `unresolved decision`
  (`WOLIO-ASSURANCE-001` `decision_unresolved`) are never conflated or replaced
  by hardcoded fallback literals.
- **Human interaction firewall:** Implementations of `T047`, `T046`, `T042`, and
  `T044` must mechanically reject prompts asking `H` to read diffs, inspect
  source, pick code patches, waive failing tests, or judge code safety, admitting
  only the seven Plane-4 categories (`policy`, `business intent`, `jurisdiction`,
  `risk appetite`, `supported capability`, `approval/deployment authority`,
  `business ambiguity resolution`).
- **Context Spine, proof attempts & MCTS repair:** Context Spine schema 2 is
  technical navigation output only; untrusted proof attempts never self-certify
  (requiring `T075`→`T076` after Session 9 wire schemas or returning `unsupported`/
  `not_run`/`unknown`); MCTS branch failures roll back source/Spine/candidate
  evidence atomically under `T025` parent quotas and disclose residual uncertainty
  on `finalize` or budget exhaustion. Newly recorded conflicts `C46-01`
  (`MUTATION_SCHEMA_V1` §7 illustrative `detail_path`) and `C46-02` (MCTS
  `max_exploration_nodes` vs benchmark 3-repair wording) are preserved in
  `.execution/blockers/PREP-0046-agent-protocol-conflicts.md` for Session 10/11.

## Session 9 unified evidence envelope, formal wire DTOs, and five-gate execution rules (`ADR-023`)

[EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md)
and [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
close the Session 6 / Session 8 formal wire-schema prerequisite across all
evidence, formal-assurance, package, and release tasks (`T032`, `T035`, `T036`,
`T040`, `T043`, `T044`, `T046`, `T070`, `T071`, `T074`, `T075`–`T079`, `T216`,
`T309`–`T320`):
- **Single leaf DTO boundary & schema preservation:** All closed wire types for
  `wolio.evidence-envelope` (`schema_version: 3`), 16-group `wolio.assurance-input.v3`,
  `policy: 2` / `contract: 2`, `wolio.checked-ir.v1`, `wolio.spo.v1`,
  `wolio.assurance-artifact.v1`, `wolio.verifier-receipt.v1`, and
  `wolio.release-gate-receipt.v1` reside in leaf crate `crates/wolio-diagnostics`
  (`T035`) while `T032` (`crates/wolio-verify`) remains the sole normalization,
  24-trigger invalidation, and gate-aggregation engine (never importing
  `crates/wolio-assurance`). Closed `policy: 1, contract: 1, evidence: 2`
  compatibility (`S3-13`, `C47-01`) remains unchanged.
- **Five separate industrial gates & six-signal firewall:** Implementations must
  keep `toolchain_release` (`G4-TOOLCHAIN`), `package_release` (`G4-PACKAGE`,
  zero `wolio publish` CLI), `generated_application_acceptance` (`G2`/`G3`),
  `production_adapter_activation` (`G5-ADAPTER`), and `financial_deployment`
  (`G5-FINANCIAL`) strictly non-substitutable; verify `POST_REVIEW` dispositions
  exclusively from the protected `T046` controller (`C47-02`); require non-empty
  `limitations` on every positive envelope; and enforce adversarial acceptance
  cases `S9-01`–`S9-12` without opening any gate merely on `cargo test`, compiler
  pass, fuzz pass, schema pass, Critic agreement, or plausible code.

## Session 10 professional vibe-coding benchmark and anti-gaming rules (`ADR-024`)

[BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md) (`r4`) and
[ADR-024](../01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md)
govern all evaluation tasks (`T034`, `T060`–`T063`, `T215`, `T315`, plus `T044`
MCTS telemetry handoff) with zero new task IDs, crates, wire schemas, or DAG
edges:
- **Seven-arm anti-strawman parity & `C46-02` resolution:** `T034` (`M03`
  descriptive pilot) retains `3` linear CLI repairs before `M04` MCTS exists.
  `M06` (`350`), `M11` (`1,680`), and `M15` (`2,100`) compare 7 primary arms
  (`WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK` [pinned `GNAT`/`GNATprove`], and
  `OAC` [ordinary best-practice agent coding on strict Rust]) plus optional
  non-blocking `formal-r4` (`WF` consuming `M07-F` via `T032`) and `OAC-TS`
  strata under identical `max_candidate_evaluations = 16` (harmonized with
  `T044` `max_exploration_nodes = 16`), `600s` active wall-clock budget, frozen
  numeric `max_tokens`/`max_tool_calls`, and `T025` parent-inclusive quotas.
- **Nineteen metrics & two hard anti-gaming rules:** Measure all `M01`–`M19`
  over pre-frozen independent denominators (`S10-01`–`S10-12`). Raw diagnostic,
  warning, lint, or Critic counts are **strictly forbidden as correctness
  metrics** (`B-RULE-01`). Zero victory or improvement claim is valid before all
  five SHA-256 freeze manifests (`corpus`, `oracle`, `held-out`, `budget`, and
  `evidence provenance`) are verified (`B-RULE-02`), 100% of scheduled cells
  complete, and the conjunctive non-regression + `<= 2×` time/cost + 10,000-
  resample bootstrap threshold (`C48-02`) passes across all predeclared contrasts
  with full publication of baseline wins and negative findings.

## Session 11 12-element task-contract completeness and migration rule (`ADR-025`)

Under [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md)
and [REVISION-3-MIGRATION](../06-project-management/REVISION-3-MIGRATION.md),
every registered standalone task contract (`78/78`: V1 core `T001`–`T074`,
optional `M07-F` `T075`–`T079`, V2 `T201`–`T216`, V3 `T301`–`T320`) must
explicitly state twelve non-optional elements: **(1) objective**,
**(2) implementing owner**, **(3) excluded owner**, **(4) authority**,
**(5) semantic scope**, **(6) diagnostic/response**, **(7) evidence**,
**(8) positive acceptance**, **(9) negative acceptance**, **(10) limitations**,
**(11) external prerequisites**, and **(12) exact dependency (`Depends on` /
`Blocks`)**. Writing or normalizing a task contract never promotes its live
status to `READY` or records owner baseline acceptance. Open V3 semantic
conflicts `D12-02` (`T304`) and `C45-03` (`T306`) stop only their disputed
sub-behaviors until coordinated V3 semantic amendment (`C45-01`, `C45-02`, and
`C46-01` are reconciled at candidate-design level by `ADR-025`).
