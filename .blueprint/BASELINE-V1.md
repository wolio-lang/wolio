`.blueprint/BASELINE-V1.md`
# Wolio V1 — Freeze Baseline

**Status:** revision `3.0` documentation candidate, 2026-12-05; owner acceptance pending.

Read [DOCUMENT_AUTHORITY.md](DOCUMENT_AUTHORITY.md) for the complete active-document
register and [PROJECT_COVERAGE.md](00-product/PROJECT_COVERAGE.md) for how V1
(`BASELINE-V1.md`), V2 ([BASELINE-V2.md](BASELINE-V2.md)), and V3
([BASELINE-V3.md](BASELINE-V3.md)) fit together without collision.

This document defines the complete V1 product scope. Implementation is not implied
by design completion. The project owner records the actual freeze in
`.execution/baseline-acceptance.md` after reviewing this revision.

## Product decision

Wolio is an industrial-grade, contract-first programming language built specifically
for **Industrial Vibe Coding**—where the human acts as the system architect/specifier
and humans decide business goals, policy, risk and operating consequences without
reviewing generated source, diffs or implementations; the machine generates and
checks implementations under [ADR-015](01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md). Its primary engineering
goal is to reduce defects and AI reward-hacking ("akal-akalan")—such as swallowed
errors, hardcoded test-passing outputs, undeclared dependencies/effects, and silent
contract weakening—through scoped mechanical checks.

Wolio source enforces a **Zero-Unsafe Policy**: there is no `unsafe` keyword, no
raw pointers, no manual memory management, and no in-source compiler suppression
directives (`#[allow]`, `nolint`). Wolio deliberately trades away manual human coding
brevity and readability in favor of mechanically checkable obligations: verbose explicit
declarations (`dependencies [...]`, `effects [...]`, `errors [...]`, nominal wrappers,
and multi-tiered analyzer constraints) are deliberate machine ratchets. They do not
prove every business rule or guarantee a defect-free program.

### Product and assurance boundary

Banking and fintech applications are the immediate product priority. A release
claim is limited to the obligations, inputs, snapshot, policy, toolchain, and
evidence required by its gate; static checks, runtime guards, tests, and property
fuzzing remain distinct methods. The owner supplies business policy and release
authority, agents implement within that policy, and the compiler/runtime/verifier
enforce only their declared responsibilities. No workflow claim promises zero
defects, universal proof, or an always-correct AI oracle.

Services and infrastructure components running above a supported operating system
are a future expansion direction. Kernel, driver, and bare-metal targets are not
included in the V1–V3 support claim. An application that calls an AI service is
also distinct from compiling tensor/GPU workloads; tensor/GPU compilation is not
part of this baseline and requires a later target and semantic decision.

Every assurance claim is scoped to its obligation, owner policy or oracle, source
and dependency snapshot, toolchain, adapter, inputs, enforcer, method, and result.
Required evidence that is missing, stale, failed, `not_run`, or `unknown` blocks
its gate. The compiler/verifier, runtime, adapters, backend, and policy/oracle are
distinct trusted components with stated responsibilities; structurally valid IR or
schema does not prove semantic or business correctness. Acceptance of a source
mutation, release of the Wolio toolchain, and deployment of a banking or fintech
application are separate decisions. A compiler check or toolchain packaging result
never grants production deployment authorization.

The systems/AI boundary in [ADR-013](01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md)
applies to the native profile: Wolio semantics and `VerifiedWolioIr` are independent
of LLVM/MLIR, unsupported target capabilities fail explicitly, and structural IR
validation is not semantic-preservation proof. Runtime/ABI ownership, lifetime,
release/drop, errors, capabilities, and quotas are explicit adapter obligations.

## Delivery profiles (V1: M01–M07)

| Profile | Delivery | Work units | Included | Exit evidence |
|---|---|---|---|---|
| Frontend | M01 | T001–T004 | init, lexer (with V1+V2+V3 reserved keywords), parser, AST, JSON diagnostics | valid/invalid grammar fixtures |
| Executable core | M02 | T020–T025 | resolution, cycle rejection, nominal/refinement/record/enum types, Result/Option, exhaustive match, `sym_` IDs, interpreter, `run` | executable examples and negative type/cycle fixtures |
| Trial | M03 | T030–T036 | nominal refinements and optional fuzz clauses, static error/effect/dependency sets, `test`/`verify`, `inspect`/`impact`, pilot benchmark | contract failures, three change cycles, raw pilot results |
| Agent | M04 | T040–T044, T046/T047 | local JSONL protocol, typed plans, Macro-Capability envelopes, Context Spine, orphan rejection, MCTS rollback, Mechanical Auto-Prune, global regression, `WOLIO-ANALYZER-001`..`005` | stale/rejected/accepted mutation, spine/orphan, root-cause, auto-prune, and global-regression fixtures |
| Native | M05 | T050–T053 | typed IR, `VerifiedWolioIr` verifier, textual LLVM lowering, bounded internal runtime ABI, interpreter/native parity | interpreter/native differential corpus |
| Evaluation | M06 | T060–T063 | 10-task workflow benchmark across 7 arms: Wolio core, Wolio domain-contract, Go, Rust, TypeScript, Ada/SPARK, and ordinary agent coding (350 runs `r4`; 24-task algorithmic benchmark in V2 T215) | reproducible 19-metric bootstrap report after 5-artifact freeze, including negative findings |
| Toolchain | M07 | T070–T074 | Git packages, SHA-256 cache/offline lock, canonical formatter, LSP, Linux x86_64 archive | offline locked build, format idempotence, editor diagnostics |
| Optional assurance lane | M07-F | T075–T079 | checked-IR/artifact admission, independent verifier, bounded model checking, deductive replay, translation validation | method-specific ASSURANCE fixtures; does not change core V1 release gate |

`M03` is a legitimate standalone trial checkpoint. `M04` and `M05` independently
depend on `M03`. `M06` requires `M04`. `M07` depends on `M04` and `M05`. Full V1
ends at `M07`. Finite streams, collections (`List`, `Map`), `Decimal`, pure `predicate`
helpers, and `[architecture]` module policies belong to [BASELINE-V2.md](BASELINE-V2.md);
the standard library (`std::*`), schema-bound I/O verification, `Secret<T>`,
transactions, WASI components, actors, and contract fuzzing belong to [BASELINE-V3.md](BASELINE-V3.md).

## Normative reading map

- Concrete V1 syntax, forward-reserved V2/V3 keywords, and execution semantics:
  [CORE_V1.md](02-specifications/language/CORE_V1.md).
- Behavioral obligations and compatibility:
  [CONTRACT_DESIGN.md](02-specifications/CONTRACT_DESIGN.md).
- Deterministic identity, semantic graph, and provenance:
  [SEMANTIC_MODEL.md](02-specifications/SEMANTIC_MODEL.md).
- Shared project layout, CLI envelopes, canonical hashes, and lexical rules:
  [INTERFACE_CONTRACTS.md](02-specifications/INTERFACE_CONTRACTS.md).
- Diagnostics, anti-workaround analyzer rules (`001`–`005`), unified evidence envelope, and release gates:
  [DIAGNOSTIC_SPEC.md](02-specifications/verification/DIAGNOSTIC_SPEC.md),
  [EVIDENCE_MODEL.md](02-specifications/verification/EVIDENCE_MODEL.md),
  [EVIDENCE_AND_RELEASE_ACCEPTANCE.md](02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md).
- Local agent protocol, mutation schema, risk tiers, and business-only workflow:
  [LOCAL_PROTOCOL_V1.md](02-specifications/protocol/LOCAL_PROTOCOL_V1.md),
  [MUTATION_SCHEMA_V1.md](02-specifications/protocol/MUTATION_SCHEMA_V1.md),
  [APPROVAL_MATRIX_V1.md](02-specifications/protocol/APPROVAL_MATRIX_V1.md),
  [ASSURANCE_PROTOCOL_V4.md](02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md),
  [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md](02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md).
- Package manager:
  [PACKAGE_MANAGER_SPEC.md](02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md).
- Financial semantics and failure boundaries inherited across profiles:
  [ADR-012](01-architecture/decisions/ADR-012-financial-semantics-and-failure-boundaries.md)
  and [ADR-013](01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md).
- Standalone V1 core task contracts (`T001`–`T074`) plus optional formal-assurance
  contracts (`T075`–`T079`):
  [task-index.md](04-tasks/task-index.md) and [V1-TASKS.md](04-tasks/V1-TASKS.md).
- Toolchain, architecture edges, and delivery gates:
  [IMPLEMENTATION_SPECIFICATION_V1.md](03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md),
  [DELIVERY_POLICY.md](03-implementation/DELIVERY_POLICY.md),
  [DELIVERY_PLAN.md](06-project-management/DELIVERY_PLAN.md),
  [ACCEPTANCE_MATRIX.md](05-quality/ACCEPTANCE_MATRIX.md).

## Revision 1.5 decisions

**Amendment 2026-12-02:** Historical language decisions below are superseded
where specified by ADR-010 and CORE_V1/V2/V3: refinement boundaries plus fuzz-only
optional clauses, finite streams, WASI/WIT, actors, schema-bound test environments.
Old loops, C-glue FFI and manual mocks are not executable roadmap requirements.
Canonical reservation/diagnostic tables and individual amended tasks control
these details. No baseline acceptance or implementation is asserted.

Historical benchmark counts below are also superseded by ADR-014 C11-01 and
[BENCHMARK_PLAN](06-project-management/BENCHMARK_PLAN.md); retain them as history.


Revision 1.5 incorporates critical architecture and vibe-coding optimizations
to ensure Wolio serves as a robust systems language for large-scale enterprise
construction without scope bloat, guided by [ADR-009](01-architecture/decisions/ADR-009-unconventional-paradigm-unification.md),
[ADR-008](01-architecture/decisions/ADR-008-multi-version-anti-workaround-roadmap.md),
and [ADR-007](01-architecture/decisions/ADR-007-deterministic-identity-and-gated-automation.md):
1. **Keyword Forward-Reservation:** Expanded Set 3 forward-reserved keywords to
   24 words by adding `Set`, `with_mock`, `where`, `fn`, and `foreign` (for Systems FFI),
   guaranteeing zero source collisions across V1, V2, and V3.
2. **LLM Mutation Ergonomics:** Solved the JSON-AST verbosity paradox in
   `MUTATION_SCHEMA_V1` and `LOCAL_PROTOCOL_V1` by permitting canonical Wolio
   source code strings (`code: string`) in mutation payloads, parsed server-side
   into verified AST diffs while preserving the declared semantic bounds.
3. **Early Anti-Hardcoding Defense:** Added automated scalar boundary and property
   fuzzing (`wolio verify --fuzz`) with `WOLIO-VERIFY-002` in M03 (`T032`),
   defeating AI test-overfitting on scalar types directly in V1.
4. **Rescoped V1 Benchmark:** Refined M06 from a 960-run matrix into a 10-task
   Contract & Protocol Benchmark (200 runs) evaluating contract verification,
   error handling, and agent repair vs Go, Rust, TS; the 24-task algorithmic
   benchmark matrix is formally scheduled for V2 M11 (`T215`).
5. **Crate Consolidation:** Consolidated the compiler middle-end into
   `crates/wolio-semantic` (submodules `resolver`, `types`, `graph`, `contracts`,
   `effects`, `analyzer`), reducing workspace crate count from 19 to 14 and
   eliminating cyclic dependency hazards.
6. **Hermetic Native Lowering:** Pinned native codegen in `wolio-codegen` to
   verified textual LLVM IR (`.ll`) emission and `clang` compilation, eliminating
   brittle Cargo C++ FFI build risks (`llvm-sys`/`inkwell`).
7. **Conformance Fixture Header Standard:** Specified the standard machine-readable
   test header format (`// @mode:`, `// @expect-status:`, `// @expect-code:`) across
   `tests/conformance/`.
8. **Compacted Systems Roadmap:** Aligned the full systems capabilities across V1
   (scalar & IR foundation), V2 (bitwise ops, exact math), and V3 (capability-gated
   FFI & fixed-width integers), strictly avoiding a separate V4.

## Freeze and amendment

Freeze fixes product behavior, feature boundaries, acceptance cases, and schema
versions. An amendment after owner freeze requires an ADR containing old/new
rules, rationale, compatibility, affected fixtures/tasks, and owner decision.

## Session 5 reconciliation

## Session 5 Context Spine and compatibility amendment

Context Spine schema version 2 is a generated root index plus deterministic per-module detail files with no fixed token budget. Each generation shares one project snapshot and generation ID; publication is atomic and partial or mixed generations are rejected. Generated context is rebuildable output, excluded from its own source hash, and does not assert that a declaration, contract, or test was executed or passed. Unsupported spine schemas fail explicitly. Language, JSONL protocol, spine schema, runtime ABI, and persisted-data schema remain separate compatibility axes; no stable ABI or automatic data migration is promised.

The active diagnostic/evidence rules are
[DIAGNOSTIC_SPEC](02-specifications/verification/DIAGNOSTIC_SPEC.md) and
[EVIDENCE_MODEL](02-specifications/verification/EVIDENCE_MODEL.md). V1 T020 owns
MODULE-002 orphan logic; T044 owns SPINE-001 integrity, root-cause analyzer hints,
safe informational auto-prune and global regression integration. V2 inherits
these rules. V3 T309 owns authoritative schema adapters and real local sandbox
lifecycle; T312 adds full property fuzzing. Missing required evidence blocks the
gate. This reconciliation is documentation preparation only; no owner acceptance
or implementation execution is asserted.

Approval and mutation protocol work is allocated to T040–T044; there is no T045
allocation in the task registry. Any T045 reference resolves to T042 (scope and
approval tiers) or T044 (repair, finalize, and analyzer).

## Revision 3.0 candidate workflow scope

[ADR-014](01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md)
and [migration register](06-project-management/REVISION-3-MIGRATION.md) integrate
the requirement/decision/contract workflow without changing CORE_V1 semantics.
V1 adds T025 host admission before run, T035/T036 local policy/contract normalization
and required-set derivation before evidence, and T046/T047 authority/dialogue before
M04 finalize. M03 remains a provisioned local workflow; interactive dialogue is
M04, Decimal remains V2 and real transaction/adapter work remains V3. No workflow
claim implies live banking, chain consensus, generic effectful stream/retry/server
support, tensor/GPU or bare-metal support. Deferred scope has explicit reopen
triggers in EXTENSION_BOUNDARIES and is not a hidden gate on unrelated programs.

Required policy/default/enforcer/contract authority and evidence remain scoped;
missing/unknown/not_run blocks only the affected gate. Candidate schema axes are
policy/contract/evaluator 1, CLI/diagnostic 2, evidence 2, lock 2 and additional
protocol/mutation 4; source snapshot/API hash/Context Spine 2 meanings are retained.
All registered task identities persist. Owner review of roadmap option B and
production workload/policy/delegation/target remains open; no acceptance, status,
implementation evidence or deployment authority is recorded here.

## Session 5 language assurance handoff

The candidate [LANGUAGE_ASSURANCE_MODEL](02-specifications/LANGUAGE_ASSURANCE_MODEL.md)
maps existing V1–V3 constructs to compiler-derived structured proof obligations
(`SPO`, `wolio.spo.v1`) without adding general proof or loop-invariant syntax. V1
owns refinement, checked arithmetic, explicit errors, effects, immutable state,
and fuzz-only optional relational clauses. V2 owns pure predicates and finite-stream
termination; V3 owns resource/transaction, capability/WASI, actor, property, and
provenance boundaries. Cross-record and external business correctness remain named
adapter/database/runtime or owner-policy obligations. Per `ADR-019`, `PREP-0039`,
and `PREP-0044`, `SPO` derivation and formal-assurance admission are allocated to
optional lane `M07-F` (`T075`–`T079`, `crates/wolio-assurance`), while exact
serialized wire schemas (Session 9), pinned verifier/kernel selection, baseline
acceptance, and implementation remain open prerequisites.

## Session 6 checked-IR and assurance-kernel allocation

The owner amendment (`ADR-019`, `PREP-0039`, reconciled by `PREP-0041`–`PREP-0044`)
allocates an optional formal-assurance lane, `M07-F` (`T075`–`T079`), inside one
optional crate (`crates/wolio-assurance`, outside the core 14-crate `M01`–`M07`
build) without changing `CORE_V1` language semantics or existing core `T070`→`T074`
release dependencies. `T075` projects canonical `CheckedWolioIr`, `ObligationGraph`
(`obl_`), and `SPO` (`wolio.spo.v1`) from `T023`/`T036`/`T050` snapshots and admits
bound artifacts (covering V1 constructs in `M07-F` with version-gated V2/V3
extension slots); `T076` verifies them through an independent method-specific TCB;
`T077` handles bounded finite state-transition model checking (with version-gated
V3 actor/transaction model extensions); `T078` handles deductive proof replay;
`T079` handles per-artifact translation validation against `T050`/`T053` outputs.
These tasks do not claim a verified compiler, do not replace runtime/adapter/
database enforcers, and do not authorize deployment. Baseline acceptance and
coordinated wire schemas (Session 9) remain independent prerequisites.

## Session 7 runtime and external boundary handoff

[ADR-021](01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md)
and [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md)
bind V1's host execution (`T025`) and native runtime ABI (`T052`) into the
four-plane partition (Compiler/Language vs Runtime/Host vs Adapter/Database vs
Human Business Authority). In V1, `T025` enforces pre-effect OS isolation,
opened-root filesystem confinement, default-deny networking, scrubbed credentials,
positive parent-inclusive quotas (including MCTS branches), and bounded `finally`
cleanup with a durable recovery janitor (`fail` on cleanup error, `unknown` on
ambiguous cleanup); `T052` enforces deterministic reference-count drop, checked
arithmetic traps (`WOLIO-RUNTIME-001`), and mandatory dynamic nominal refinement
guards without claiming hard-real-time latency, external database isolation, or
six-pillar financial guarantees (which require V2 `Decimal` and V3 supporting
adapters, policies, durable identities, retention/isolation rules, and independent
oracles).

## Session 8 agent protocol and business-only human interaction handoff

[ADR-022](01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md)
and [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md)
consolidate V1's `M03` input/evaluator feeds (`T035`–`T036`), `M04` agent protocol,
authority controller, dialogue, and MCTS repair loop (`T040`–`T044`, `T046`–`T047`),
and optional `M07-F` proof-attempt handoff (`T075`–`T079`) into one machine-enforced
zero-code-review state machine:
- Enforces the five-way epistemic partition (`fact`, `policy`, `assumption`,
  `default` active solely under exact `T046` delegation, and `unresolved decision`),
  zero domain guessing on briefs, and bounded typed-`Scalar` business questions
  with explicit operational consequences (`T035`, `T036`, `T046`, `T047`).
- Mechanically rejects all five forbidden human asks (reading diffs, inspecting
  source, choosing code patches, approving/waiving failing tests, judging whether
  code looks safe) while restricting `ask_owner`, `assurance.adopt`,
  `HUMAN_REQUIRED`, and `POST_REVIEW` strictly to the seven Plane-4 business
  categories (`T042`, `T044`, `T046`, `T047`).
- Keeps Context Spine schema 2 strictly as technical compiler navigation output
  (`T040`/`T043`/`T044`, `WOLIO-SPINE-001` on tamper, `WOLIO-STALE-001` on older
  snapshots; open example conflict `C46-01` recorded in
  `.execution/blockers/PREP-0046-agent-protocol-conflicts.md`), routes untrusted
  formal proof attempts either to `T075`→`T076` (after Session 9 formal wire
  schemas and pinned kernels exist) or to `not_run`/`unknown` (`unsupported`),
  runs counterexample- and `root_cause`-driven MCTS repair under `T025` parent
  quotas (`max_exploration_nodes` default 16; open benchmark-budget alignment
  conflict `C46-02` recorded for Session 10/11), and mandates residual-uncertainty
  disclosure and fail-closed `unsupported` rejection.

## Session 9 unified evidence envelope, formal wire schemas, and V1 release gates

[ADR-023](01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
and [EVIDENCE_AND_RELEASE_ACCEPTANCE](02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md)
close the Session 6 / Session 8 formal wire-schema deferral without altering
core V1's 14-crate `M01`–`M07` DAG or closed Schema-1 / Schema-2 compatibility:
- Defines pure leaf DTOs in `crates/wolio-diagnostics` (`T035`) for
  `wolio.evidence-envelope` (`schema_version: 3`, 18 closed fields with mandatory
  non-empty `limitations` and 24-trigger `invalidation_causes`), 16-group
  `wolio.assurance-input.v3`, `policy: 2` / `contract: 2`, `wolio.checked-ir.v1`,
  `wolio.spo.v1`, `wolio.assurance-artifact.v1`, `wolio.verifier-receipt.v1`,
  and `wolio.release-gate-receipt.v1`, negotiated via `ASSURANCE_PROTOCOL_V4`
  (`T040`) and aggregated solely by `T032`.
- Separates V1 `generated_application_acceptance` (`G2` `T043` / `G3` `T044`),
  Git-native `package_release` (`G4-PACKAGE`, `T035`/`T036`/`T032`/`T044`/`T046` +
  `T070`/`T071`, zero `wolio publish` CLI), and V1 Linux x86_64
  `toolchain_release` (`G4-TOOLCHAIN`, `T074`) from V3/external
  `production_adapter_activation` (`G5-ADAPTER`) and `financial_deployment`
  (`G5-FINANCIAL`), enforcing the six-signal non-sufficiency firewall and
  adversarial fixtures `S9-01`–`S9-12`. Pinned `M07-F` formal verifier/solver
  tools, owner distribution license, and owner baseline acceptance remain open
  readiness prerequisites.

## Session 10 professional vibe-coding benchmark (`workflow-v1-r4`)

[ADR-024](01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md)
and [BENCHMARK_PLAN](06-project-management/BENCHMARK_PLAN.md) (`r4`) upgrade
V1 evaluation (`T060`–`T063`, preserving `T034` M03's 36-run 3-repair descriptive
pilot and historical 4-arm / 5-arm `r3` counts) without adding crates, task IDs,
or DAG edges:
- Expands `M06` to **7 primary arms** (`WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`
  [pinned `GNAT`/`GNATprove`], and `OAC` [ordinary best-practice agent coding on
  strict Rust]: `10 × 5 × 7 = 350` primary runs) plus optional non-blocking
  `formal-r4` (`WF` using `M07-F` `T075`–`T079` via `T032` once pinned kernels
  exist) and `OAC-TS` sensitivity strata.
- Resolves `C46-02` via identical `max_candidate_evaluations = 16` (matching
  `T044` `max_exploration_nodes = 16`), `600s` active wall-clock budget, frozen
  numeric `max_tokens`/`max_tool_calls`, and `T025` parent-inclusive quotas.
- Measures all **19 metrics (`M01`–`M19`)** across `WF-01`–`WF-10`, strictly
  forbids raw diagnostic counts as correctness (`B-RULE-01`), gates any victory
  or improvement claim behind the **Five-Artifact Pre-Claim Freeze Gate**
  (`B-RULE-02`: `corpus`, `oracle`, `held-out`, `budget`, `evidence provenance`)
  and conjunctive non-regression (`C48-02`), publishes `SPARK` V1 pure-proof
  wins honestly before `M07-F`, and adds acceptance fixtures `S10-01`–`S10-12`.

## Session 11 roadmap migration and 12-element V1 contract completeness (`ADR-025`)

Under [ADR-025](01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md)
and [REVISION-3-MIGRATION](06-project-management/REVISION-3-MIGRATION.md), all
42 V1 task contracts (`T001`–`T074` core + optional `M07-F` `T075`–`T079`) carry
all twelve mandatory contract elements (objective, implementing owner, excluded
owner, authority, semantic scope, diagnostic/response, evidence, positive and
negative acceptance, limitations, external prerequisites, and exact dependency),
with `C46-01` (`MUTATION_SCHEMA_V1` §7 `m-<sha256>.json`) resolved cleanly. Zero
V1 tasks are invalidated or moved milestone, zero live `Tnnn` statuses are
promoted to `READY`, and owner baseline acceptance in
`.execution/baseline-acceptance.md` remains strictly separate from preparation.
