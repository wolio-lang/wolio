# Revision 3.0 candidate — normative tree and migration register

**Status:** candidate output of WOLIO-BLUEPRINT-RESTRUCTURE Session 10,
2026-12-05. It is not an owner acceptance, freeze, implementation plan, task
status update or release claim. Revision 3.0 supersedes the 2.1 documentation candidate only; neither is owner
accepted. T001 remains blocked by the unchanged acceptance record.

## Candidate normative tree

One owner exists for each fact:

| Fact | Candidate owner | Consumers |
|---|---|---|
| Product boundary, assurance and target claims | ADR-011–014; baselines for version scope | coverage, delivery, quality |
| Wolio grammar, types, effects, resources and observable semantics | CORE_V1/V2/V3; CONTRACT_DESIGN | semantic, runtime, IR, tasks |
| Declaration identity, roots, typed edges and Context Spine projection | SEMANTIC_MODEL; LOCAL_PROTOCOL/MUTATION for publication | query, evidence, agent, LSP |
| Policy requirement, decision, applicability, selection and composition meaning | CONTRACT_DESIGN (candidate requirement section) | policy normalizer, contracts, protocol, evidence |
| Input bytes, canonical JSON/hash and compatibility axes | INTERFACE_CONTRACTS; ASSURANCE_INPUTS_V1 for schema-1 payload | CLI, package, protocol, evidence |
| Package attachment, lock/source/API integrity | PACKAGE_MANAGER_SPEC | T070/T071 and consumers |
| Mutation authority, adoption, delegation and review lifecycle | APPROVAL_MATRIX_V1 and LOCAL_PROTOCOL_V1 | T040–T044, T046/T047, release |
| Evidence method/status/provenance, tuple, invalidation and aggregation | EVIDENCE_MODEL | T032, T043/T044, release |
| Diagnostic meaning and presentation | DIAGNOSTIC_SPEC | CLI, AI client, tasks |
| Crate DAG and staging | IMPLEMENTATION_SPECIFICATION_V1–V3 | task bounded areas |
| Milestone order and release gates | DELIVERY_PLAN/POST_V1_PLAN; task files own task scope | task-index, acceptance |

Context Spine remains generated technical output. Decision/policy/contract facts
are referenced by identity and digest; they are not copied into the Spine or a
second business graph. The five gates remain distinct: pre-effect admission,
source mutation acceptance, verify/finalize, toolchain release, and application
deployment.

## Migration matrix

No existing ID is renamed, reused, or silently given a new semantic contract.
`Retained` means the task keeps its behavior; `Revised in place` means its
self-contained contract gains the candidate bindings below. `Proposed addition`
is a new, currently unimplemented task and is not an execution status.

| Existing IDs | Disposition | Candidate change / lineage |
|---|---|---|
| T001–T004 | T001 revised in place; T002–T004 retained | T001 candidate prerequisite names revision-3.0 owner acceptance; no acceptance is recorded. Frontend/CLI semantics unchanged; assurance input is not required for ordinary language checks. |
| T020–T023 | Retained, T023 revised in place | Shared graph gains typed requirement/decision/root edges only when the candidate input consumer is selected; `sym_` identity meaning remains unchanged. |
| T024 | Revised in place | T025 pre-effect admission is a dependency; M02 still supports only the declared console boundary. |
| T025 | Proposed addition | runtime host-admission service: bounded host admission for generated `run`/test command scope; no V3 runtime dependency. |
| T030–T031 | Revised in place | Optional clauses remain fuzz-only; T031 no longer describes M02 rejection of declarations already permitted by CORE_V1/T024. |
| T032–T034 | Revised in place | T035/T036 supply candidate requirement/contract inputs before evidence; T034 adds a workflow fixture without claiming payment runtime. |
| T035–T036 | Proposed additions | T035 validates local input/descriptor bytes and provisioned authority refs; T036 normalizes requirement/decision graph and derives bounded required sets. No arbitrary package executable. |
| T040–T043 | Revised in place | Preserve protocol 1 and mutation authority; consume new receipt/tuple references only through negotiated profile. |
| T044 | Revised in place | Consumes global required-set/evidence aggregate and protected review state; does not implement a second evidence engine. |
| T046–T047 | Proposed additions | Protected authority/adoption controller and business-dialogue transport; no T045 is allocated. |
| T050, T053 | Revised in place | Checked IR/build/parity consume host admission and evidence bindings; no new language/backend semantic scope. |
| T051–T052 | Retained | Textual LLVM/runtime ABI scope remains; host admission is inherited, no unsupported-target fallback. |
| T060–T063 | Revised in place | C11-01/02: workflow-v1-r3 has ten tasks, five seeds and five equivalent-information arms (250 runs). Corpus/harness/run/analysis owners retained; T063 Blocks mirror includes T201. |
| T070–T071 | Revised in place | Preserve `contract_hash`; add explicit assurance attachment/lock migration and old-consumer rejection. |
| T072–T073 | Retained | Formatter/LSP retain behavior. |
| T074 | Revised in place | Consume current schema-2 release tuple and protected review state; release remains separate from application deployment. |
| T201–T203, T206–T207, T209, T212–T214 | Retained | V2 language, finite streams, Decimal and native gates remain at their milestones. |
| T216 | Revised in place | C12-01 consumes existing finite-stream, profile-4, evidence-2 and protected review rules in V2 distribution; rejects legacy loops/forged checkout review. Depends on T215 and blocks T301 unchanged; A12-01. |
| T204, T215 | Revised in place | T204 direct Blocks mirror corrected only; T215 retains 24-task/ten-seed strata and adopts five-arm algorithm-v2-r3 (1,200 runs), pure-policy/Git variants and T061 harness reuse. No dependency moves. |
| T205, T208, T210 | Revised in place | Documentation-only stream ownership and unified semantic submodule corrections, no semantic or dependency change. |
| T211 | Revised in place | Enable language-2 typed bodies under profile4 in addition to unchanged legacy protocol2. |
| T301–T303 | Retained | V3 bug-fix, CoW and profiling gate remains before V3 features. |
| T304–T307 | Revised in place | Unified `wolio-semantic` ownership; crypto remains a library boundary and does not claim chain consensus/custody. C12-02 adds T304's unresolved clamp mode/diagnostic conflict pointer only; no replacement semantics adopted. |
| T308–T311 | Revised in place | Unified semantic paths; named adapter/enforcer and evidence tuple are required. T311 interpreter/adapter scope remains separate from T314. |
| T312, T314 | Retained | Fuzz and full native parity ownership remains. |
| T315 | Revised in place | C11-01/02: industrial-v3-r3 retains 30-task/ten-seed strata, five arms (1,500 runs), real adapter/oracle/runtime prerequisites and T061 harness reuse; W01–W16 coverage and negotiated profile4 release checks explicit. |
| T313 | Revised in place | Enable language-3 typed bodies under profile4 alongside legacy protocol3. |
| T316–T319 | Retained | WASI/WIT ownership remains; unsupported target/import fails explicitly. |
| T320 | Revised in place | Actor schedule/restart evidence consumes host admission and schema-2 bindings; no service lifetime or exactly-once extension. |

There are no proposed task moves, supersessions or deferred existing IDs. The
only additions are T025, T035, T036, T046 and T047; their contracts are
candidate work units with dependencies and acceptance before any consumer claims
readiness. If the owner chooses another roadmap, these additions are revised or
withdrawn with a new ADR; their numbers are never recycled.

## Affected-task and compatibility map

| Area | Tasks | Compatibility and fixture obligation |
|---|---|---|
| Requirement graph and policy survival | T023, T033, T035, T036 | Remove operation/effect/pack while protected requirement remains; exported library without `main`; three-valued applicability; invalid/default/revoked decisions. Language identity and Context Spine 2 remain separate. |
| Attachments and package closure | T035, T036, T070, T071 | Canonical descriptor, lock 1→2 candidate, all transitive attachments, offline missing/tamper and old-reader rejection; API `contract_hash` unchanged. |
| Evidence and invalidation | T032, T035, T036, T043, T044 | One versioned input tuple; identity/trust/result/provenance separate; fail > unknown > not_run > all-pass; exact closure reuse only. |
| Protocol and authority | T040–T044, T046/T047, T211, T313 | Legacy protocol 1/2/3 reject unsupported assurance profile; candidate profile 4 negotiates consumer/features, receipts and scope; no unknown-field upgrade. |
| Execution trust and gates | T024, T025, T043, T046, T047, T074 | Pre-effect denial without sandbox/authority; source acceptance, verify/finalize, release and deployment remain separate. |
| Financial and vertical workload | T205, T306, T308–T311, T320, T034/T060–T063 | Two concurrent transfers need same-snapshot isolation/serialization and durable identity; missing policy/enforcer/oracle remains unknown/not_run; no universal money/outbox/crypto keyword. |
| Systems and AI targets | T050–T053, T316–T319, T320, T060–T063 | AI service is separate from tensor/GPU; OS/bare-metal/driver/kernel need new target/ABI/resource decisions; unsupported target has no fallback. |

Compatibility axes are independent: language, mutation protocol, decision/contract
schema, Context Spine, evidence, runtime ABI, persisted data, and target/backend.
No axis is upgraded by a version string on another axis, and no automatic data
migration or stable ABI promise is introduced.

## Open owner decisions and explicit deferrals

The owner must still choose whether to accept the workflow-first roadmap option,
the production payment workload/policy/oracle and adapter/isolation, delegated
default classes, data classification/retention authority, and any later crypto
chain/provider or systems target. Until then, those obligations are visible and
block only claims that include them. Deferred work includes generic user
interfaces, effectful data-sized stream batches/retry, indefinite service lifetime,
tensor/GPU/native OS/bare-metal/driver/kernel targets, and crypto chain consensus
or custody. Reopen triggers are the concrete workload, target and evidence rows in
PREP-0024 §4–§5; no marketing label is a support claim.

## Owner-review exit criteria

Review can accept, amend or reject this candidate only after checking the linked
ADR entries, exact task contracts, dependency DAG, compatibility axes and fixture
designs. This register intentionally makes no baseline acceptance, task readiness,
compiler/runtime result, release or deployment claim.

## Changed-source migration inventory

This inventory covers each changed/new blueprint source, including non-normative
navigation mirrors. Unlisted CORE_V1/V2/V3, ADR-010–013, V2/V3 summaries and
unchanged task contracts retain their existing definitions; no source deletion is
proposed. Every row's release impact and owner decision is ADR-014's cited entry.

| Source | Disposition / owning change and migration |
|---|---|
| [00-product/PROJECT_COVERAGE.md](../00-product/PROJECT_COVERAGE.md) | C10-06/08; version/workflow coverage, not domain runtime support |
| [01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md) | C10-01–08; old/new decisions and owner-review boundary |
| [02-specifications/ASSURANCE_INPUTS_V1.md](../02-specifications/ASSURANCE_INPUTS_V1.md) | C10-01/02/05; new delegated encoding owner, input migration/fixture vectors |
| [02-specifications/CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md) | C10-01/02; semantic owner; source clauses retained |
| [02-specifications/EXTENSION_BOUNDARIES.md](../02-specifications/EXTENSION_BOUNDARIES.md) | C10-08; deferred X9/target owners/acceptance/reopen, no new support |
| [02-specifications/INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md) | C10-02/03/05; delegated input/command compatibility; legacy meanings retained |
| [02-specifications/SEMANTIC_MODEL.md](../02-specifications/SEMANTIC_MODEL.md) | C10-01/05; identity/graph owner; sym_ and Spine2 retained |
| [02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md](../02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md) | C10-02; lock1→2 explicit, API hash retained |
| [02-specifications/protocol/APPROVAL_MATRIX_V1.md](../02-specifications/protocol/APPROVAL_MATRIX_V1.md) | C10-04; authority separate from three mutation triggers |
| [02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md) | C10-03/04; new additional profile owner, legacy rejection and replay/activation fixtures |
| [02-specifications/protocol/LOCAL_PROTOCOL_V1.md](../02-specifications/protocol/LOCAL_PROTOCOL_V1.md) | C10-03/04; delegate new profile, retain legacy/Spine |
| [02-specifications/protocol/MUTATION_SCHEMA_V1.md](../02-specifications/protocol/MUTATION_SCHEMA_V1.md) | C10-03; delegate mutation4, retain closed legacy/Spine |
| [02-specifications/verification/DIAGNOSTIC_SPEC.md](../02-specifications/verification/DIAGNOSTIC_SPEC.md) | C10-03/05; diagnostic2 presentation/reasons; legacy codes retained |
| [02-specifications/verification/EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md) | C10-05; schema2 tuple/results/reuse; allocation ASSURANCE001–003 |
| [03-implementation/DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md) | C10-04/06; execution and release/deployment separation |
| [03-implementation/EXECUTION_TRUST_V1.md](../03-implementation/EXECUTION_TRUST_V1.md) | C10-04/06; host admission/producer/principal boundary, no installed runtime claim |
| [03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md) | C10-06/07; same DAG with exact service ownership and staging |
| [03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md) | C10-06/07; same DAG with exact service ownership and staging |
| [03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md) | C10-06/07; same DAG with exact service ownership and staging |
| [04-tasks/EXECUTION_CONTRACTS.md](../04-tasks/EXECUTION_CONTRACTS.md) | C10-06; legal ID allocation/readiness and one implementation owner |
| [04-tasks/V1-TASKS.md](../04-tasks/V1-TASKS.md) | C10-06/07; non-normative milestone/dependency/layout mirror |
| [04-tasks/V2-TASKS.md](../04-tasks/V2-TASKS.md) | C12-01; five-arm benchmark and protected V2 release navigation mirror; task contracts retain authority |
| [04-tasks/task-index.md](../04-tasks/task-index.md) | C10-06; task allocation/path/dependency mirror, not status |
| [05-quality/ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) | C10-01–08; A10 fixture families/completion/release evidence, not executed results |
| [05-quality/DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md) | C10-01–08; A10 fixture families/completion/release evidence, not executed results |
| [05-quality/RELEASE_CRITERIA.md](../05-quality/RELEASE_CRITERIA.md) | C10-01–08; A10 fixture families/completion/release evidence, not executed results |
| [06-project-management/DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md) | C10-06; new task ordering, retained version/milestone boundaries |
| [06-project-management/POST_V1_PLAN.md](../06-project-management/POST_V1_PLAN.md) | C10-08; scoped historic exclusions and deferred extension lineage |
| [06-project-management/REVISION-3-MIGRATION.md](../06-project-management/REVISION-3-MIGRATION.md) | C10-06; this candidate authority/task disposition owner, no execution status |
| [BASELINE-V1.md](../BASELINE-V1.md) | C10-06/08; revision3 candidate version coverage, owner acceptance pending |
| [BASELINE-V2.md](../BASELINE-V2.md) | C10-06/08; revision3 candidate version coverage, owner acceptance pending |
| [BASELINE-V3.md](../BASELINE-V3.md) | C10-06/08; revision3 candidate version coverage, owner acceptance pending |
| [DOCUMENT_AUTHORITY.md](../DOCUMENT_AUTHORITY.md) | C10-01–08; authority delegation and exact supersession register |
| [GLOSSARY.md](../GLOSSARY.md) | C10-01–05; non-normative navigation to sole semantic owners |

The affected-task set is every task row marked revised above plus five additions.
Task contracts own objectives/dependencies/acceptance; this map owns disposition
only. Documentation-only crate corrections include T208/T210 discovered by the
same exact-path scan as C10-07. `.execution/blockers/` retains historical conflict
text plus resolution addenda, current-state records preparation, and PREP-0025
records actual checks. `.execution/task-status.md` and baseline-acceptance are
unchanged predecessor execution records: no new row, readiness, acceptance or
old dependency mirror is silently promoted to a revision-3 execution decision.
Session 11 must retain that separation while auditing the candidate.

## Session 11 delivery/evaluation migration addendum

ADR-014 C11-01/02 amends delivery details, not any source-language/protocol/input/
evidence/Spine/ABI/persisted-data/target schema. Task IDs, Depends-on edges and
milestones are unchanged. Corpus versions replace prior experiment designs; past
PREP/changelog counts remain historical, with no fabricated past run migration.

| Changed source set | C11 disposition / sole purpose |
|---|---|
| [BENCHMARK_PLAN.md](BENCHMARK_PLAN.md) | New delegated normative experiment owner: datasets, five arms, information parity, held-out provenance, run/scoring metrics and prerequisites |
| ADR-014, DOCUMENT_AUTHORITY, DELIVERY_PLAN | Coordinate supersession/delegation; baseline acceptance remains owner-controlled |
| BASELINE-V1, BASELINE-V2, PROJECT_COVERAGE, V1-TASKS | Current count/scope mirrors; V1 historical 200-run paragraph retained and labeled superseded |
| EXECUTION_CONTRACTS, [TASK_TEMPLATE](../04-tasks/TASK_TEMPLATE.md), task-index | Self-contained handoff substance, evidence/check separation, immediate DAG mirror; no new crate/task or readiness |
| T001, T025, T034, T035, T036, T046, T047 | Acceptance identity, producer/consumer handoffs, diagnostics/limits and stage boundaries; T034 pilot unchanged, stale T060 24-task pointer corrected |
| T060, T061, T062, T063, T215, T315 | Corpus/harness/run/analysis and stage-specific dataset ownership corrected in place; old incompatible counts superseded |
| T074, T204, T205 | Immediate Blocks mirrors corrected; no Depends-on edge or implementation scope change |
| [ACCEPTANCE_MATRIX](../05-quality/ACCEPTANCE_MATRIX.md) | BENCH current count and A11-01–12 fixture ownership/limitations |

All earlier changed-authority inventory entries remain in force. BASELINE-V3 and
implementation specs require no Session-11 edit: existing task/runtime ownership
and DAG are retained. RELEASE_CRITERIA already distinguishes negative performance
from missing required evidence and G4 from G5; BENCHMARK_PLAN applies that rule.
Execution preparation adds PREP-0026, its resolved documentation-conflict record,
current-state and preparation-only status rows (including the missing PREP-0025
history row). All 68 Tnnn status states and baseline-acceptance bytes are unchanged;
only T001's dependency note now names the revision-3.0 candidate and explicitly
retains the pending revision-2.1 acceptance record. Five candidate additions still
have no live status row and are never inferred READY.
Session 12 still audits adversarial readiness; no freeze or implementation follows.

## Session 12 final audit disposition

ADR-014 C12-01 repairs stale release/navigation prose against existing owners;
C12-02 records an unresolved semantic conflict rather than choosing behavior.
The [final audit](../../.execution/reports/PREP-0027.md) covers twenty scenarios and
B01–B30 with expected fixtures, limitations and actual checks. It is not a new
normative registry. The Session-11 handoff above is retained as dated history.

| Changed authority / task | Disposition / compatibility / acceptance |
|---|---|
| ADR-014, DOCUMENT_AUTHORITY | C12-01/02 and audit outcome; preparation complete, D12-02 unresolved, no owner acceptance |
| T216 | Revised in place, existing CORE_V2 stream/legacy rejection, T025 admission/T032 evidence/T046 protected disposition/T211 profile4 reused; A12-01; no dependency/ID change |
| T304 | Open-items pointer to D12-02; unqualified clamp fault remains disputed, no silent semantic/code change; V3-STD/native mode amendment still required |
| BASELINE-V1, APPROVAL_MATRIX_V1, LOCAL_PROTOCOL_V1, RELEASE_CRITERIA | Remove undefined release-command examples; G4 packaging remains T074/T216/T315, G5 separate; no new CLI/schema |
| V1-TASKS, V2-TASKS | Non-normative mirrors: T063/T074→T201, five paired seeds/five arms, V2 pure/Git versus V3 live I/O, lock1→2 and protected V2 distribution |
| ACCEPTANCE_MATRIX, DEFINITION_OF_DONE | A12-01 release regression design and explicit unresolved audit outcome, no test result or completeness claim |
| REVISION-3-MIGRATION | Covers these source/task dispositions and retains earlier lineage; inventory is not task status |

All compatibility axes and the 73-task/77-edge DAG remain unchanged. Existing
PREP-0017/0020/0023/0026 textual conflicts have candidate resolution addenda.
[D12-02](../../.execution/blockers/PREP-0027-final-audit-conflicts.md) is still an
active documentation conflict affecting T304 and dependent V3 completion; it is
not an optional target deferral or permission to bypass the task. The technical
contract owner must settle ordinary/fuzz invalid-range behavior, diagnostic and
compatibility in one coordinated amendment before closing it.

Owner review still decides roadmap/baseline adoption, workload/policy/oracle,
production adapter/enforcer/isolation, default/delegation and data authority.
Concrete financial or future-target support is incomplete without those inputs;
X9/target deferrals retain EXTENSION_BOUNDARIES reopen criteria and do not gate
unrelated supported scope. PREP-0027/current-state and one preparation row record
this audit; all Tnnn live rows and the pending revision-2.1 acceptance record are
preserved byte-for-byte. No freeze, implementation, release or deployment follows.

## Session 2 trust-model migration (ADR-015, 2026-12-09)

This is an explicit candidate amendment after the Session-1 audit, not a silent
reinterpretation of prior PREP history or acceptance. Existing inventory entries
remain historical migration lineage. S2-01–12 in ACCEPTANCE_MATRIX are new expected
trust fixtures only. No task IDs/crates/Depends-on edges/milestones or live states
change. T072 remains retained; T073 is now narrowly clarified in place.

| Changed source | Disposition / compatibility / consumers |
|---|---|
| ADR-015 (new), DOCUMENT_AUTHORITY | Explicit strict no-code-review/business-only resolution of C28-03; delegate actor trust to EXECUTION_TRUST; ADR-014 history retained |
| EXECUTION_TRUST_V1 | Fourteen actor register, isolation/non-bypass rules and human dialogue; existing host controls retained, no installed component claim |
| APPROVAL_MATRIX_V1, LOCAL_PROTOCOL_V1 | POST_REVIEW/HUMAN_REQUIRED business consequences only; exact hashes, three triggers and existing G3/G4 timing retained |
| ASSURANCE_PROTOCOL_V4 | New required negotiated feature business-authority-only-v1 for strict workflow; protected answer scope/lifetime/revocation lifecycle behind existing Refs; old consumer explicitly rejects, no downgrade |
| EVIDENCE_MODEL | Admitted producer versus proposal/authority distinction; preserve method/status/child history; no testing-to-proof promotion, no future proof method hidden in static/review |
| CONTRACT_DESIGN, BASELINE-V1 | Strict product authority clarification; source clause/refinement/transaction semantics unchanged; no adoption of full constitution |
| T040/T044/T046/T047 | Narrow feature/controller/disposition/dialogue handoffs and S2 acceptance mapped to existing owners, no duplicated evidence or controller engine |
| T073 | “Reviewed” workspace edits become mechanically validated; source/diff review excluded, version and identity checks retained |
| ACCEPTANCE_MATRIX, RELEASE_CRITERIA | S2-01–12 expected positive/negative trust fixtures; accepted business disposition cannot override technical failure; G4 never grants G5 |
| REVISION-3-MIGRATION | This coordinated disposition record; all prior history retained |

All wire/schema axes remain unchanged: policy/contract/evaluator 1, profile/mutation
4 closed shapes, evidence 2, CLI/diagnostic 2, Spine 2, lock 2, languages and runtime
ABI/persisted data/targets. The added negotiation feature prevents older consumers
claiming strict trust semantics without support; no automatic event interchange
or schema migration is defined. Proof verifier is allocated to T076; execution remains prerequisite-gated;
T050 remains structural, T312 remains fuzzing. T032 and T074/T216/T315 consume their
amended evidence/release authorities without new task implementation scope.

C28-03 resolution applies only to review meaning, not C28-01/02 or D12-02. Session 3
must design formal methods/status/artifacts and technical checker trust before a
bounded proof roadmap can be proposed. Production policy/oracle/enforcer, delegated
classes/lifetimes, operating risk and baseline acceptance remain business inputs.
PREP-0029 records actual document checks; it supplies no executable assurance.

## Session 3 assurance-ladder migration (ADR-016, 2026-12-10)

| Changed source | Disposition / compatibility / consumer |
|---|---|
| ADR-016 (new), DOCUMENT_AUTHORITY | Explicit S3-01–06 decisions; register assurance design separately from encoded evidence; no wholesale constitution adoption |
| verification/ASSURANCE_MODEL (new) | A01–A10, nine logical statuses, proof-obligation/artifact/verifier admission, TCB/soundness and method-specific gate vector; formal support was unallocated in the pre-Session-6 state; ADR-019/PREP-0039 now allocate T075–T079 |
| EVIDENCE_MODEL | Preserve schema-2 execution enums; distinguish logical assessment, exact proof binding, invalid-certificate versus disproven and unsupported proof behavior |
| CONTRACT_DESIGN | Existing optional clauses stay fuzz-only; no new production guard, transition relation or SMT meaning |
| ASSURANCE_PROTOCOL_V4 | Closed keys/versions unchanged; formal results cannot masquerade as legacy pass; no weaker-claim retry or new feature string |
| EXECUTION_CONTRACTS, T032/T050 | Narrow claim/non-promotion handoffs; same single evidence engine and structural IR verifier, no formal solver/kernel implementation scope |
| ACCEPTANCE_MATRIX, RELEASE_CRITERIA | S3-01–16 expected scenarios and complete method-compatible gate vector; explicit future positive formal prerequisites, no simulated evidence |
| REVISION-3-MIGRATION | This source/task disposition record; prior migration history retained |

Policy/contract/evaluator 1, evidence 2, profile/mutation 4, CLI/diagnostic 2,
Spine 2, lock 2, language/ABI/persisted-data/target axes retain their meanings.
The new statuses are a logical design vocabulary, not admitted enum extensions.
C30-01's compatibility tension is explicitly resolved by separating dimensions;
exact future method/artifact formats, schema migration/negotiation, semantics,
trusted checker/kernel selection and implementation allocation remain prerequisites.
Current required formal claims stay not_run/unknown and gate ineligible.

No task IDs/Depends-on edges/milestones move. T053 differential parity, T309 real
integration, T311 transaction enforcement, T312 fuzzing and T320 actor traces
retain existing ownership. S3 designs do not allocate formal implementation through
those tasks. Session 4 owns detailed semantic categories. C28-01/02 and D12-02
remain open; no candidate freeze, owner acceptance or Tnnn status update follows.
[PREP-0030](../../.execution/reports/PREP-0030.md) records changed paths, checks
and limitations; the conflict record preserves exact compatibility sources.


## Session 4 semantic obligation migration (ADR-017, 2026-12-11)

| Changed source | Disposition / compatibility / consumer |
|---|---|
| ADR-017, DOCUMENT_AUTHORITY | Registers protected semantic obligation model and Session 4 handoff; candidate only |
| SEMANTIC_OBLIGATION_MODEL (new) | Thirteen categories, `obl_` revisions, checked-IR/enforcer boundaries, traceability and invalidation; no schema or syntax allocation |
| SEMANTIC_MODEL | Links obligation graph to existing requirement/root graph; declaration identity and Context Spine remain unchanged |
| ASSURANCE_MODEL | Delegates category semantics while preserving A01–A10 and formal-admission boundaries |
| PREP-0031/current-state/task-status | Records documentation checks and handoff; all Tnnn rows, baseline acceptance and prior history preserved |

No task ID, dependency, milestone, wire key, status value, proof format, compiler,
runtime, adapter or database behavior is allocated. Formal correspondence, exact
encoding, business policy/oracle/enforcer, and disputed C28-01/02/D12-02 decisions
remain open for coordinated owner review.

## Session 5 language-assurance addendum (2026-12-12)

ADR-018 and LANGUAGE_ASSURANCE_MODEL add a candidate language/assurance boundary:
existing V1–V3 constructs emit semantic structured proof obligations, while no
new general proof or loop-invariant syntax is introduced. SEMANTIC_MODEL and the
three baselines record the projection and version allocation. The pre-Session-6
allocation deferral below is superseded by the Session 6 addendum (`ADR-019`,
`PREP-0039`, `PREP-0044`); exact wire encoding, pinned tools, and implementation
remain open prerequisites.

## Session 6 checked-IR, proof architecture, and pre-Session-7 reconciliation addendum (ADR-019/ADR-020, PREP-0039–0044)

| Changed / new source | Disposition / compatibility / consumers |
|---|---|
| [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [CHECKED_IR_PROOF_ARCHITECTURE](../02-specifications/verification/CHECKED_IR_PROOF_ARCHITECTURE.md) | New checked-IR, assurance artifact envelope, independent verifier, TCB, and lowering-rejection architecture; clarifies `VerifiedWolioIr` (`T050`) vs `CheckedWolioIr` (`T075`) and V1-vs-V2/V3 staging |
| [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md) | Governs in-place task amendment (10-element `Revision` section) vs genuinely new task allocation |
| [T025](../04-tasks/T025-host-execution-admission.md), [T035](../04-tasks/T035-assurance-input-normalization.md), [T036](../04-tasks/T036-requirement-decision-evaluator.md), [T046](../04-tasks/T046-protected-authority-controller.md), [T047](../04-tasks/T047-assurance-business-dialogue.md) | Adopted from unallocated candidate contracts into `.execution/task-status.md` as `PLANNED` (not `READY`) per `PREP-0039`/`PREP-0043`; `T036` additionally maps protected `obl_` identities/revisions and hands off to `T075`; `T046`/`T047` remove remaining weaker "routine code review" phrasing |
| [T075](../04-tasks/T075-checked-ir-artifact-admission.md)–[T079](../04-tasks/T079-translation-validation.md) | New optional `M07-F` formal-assurance lane (`PLANNED`, not `READY`) in optional crate `crates/wolio-assurance`; upgraded to full self-contained `TASK_TEMPLATE` contracts (`PREP-0044`) with explicit V1-core vs version-gated V2/V3 staging and Session 9 wire-schema prerequisite |
| [T023](../04-tasks/T023-semantic-identity-graph.md), [T032](../04-tasks/T032-test-runner-evidence-verify.md), [T050](../04-tasks/T050-typed-ir-verifier.md), [T053](../04-tasks/T053-native-build-parity.md), [T074](../04-tasks/T074-release-distribution.md) | Amended in place per `ADR-020` with explicit boundaries, excluded owners, `Blocks` mirrors, and `M07-F` handoffs; `T032` retains sole schema-2 aggregation ownership without importing `wolio-assurance` |
| [T060](../04-tasks/T060-benchmark-corpus.md)–[T063](../04-tasks/T063-benchmark-analysis-report.md), [DIAGNOSTIC_SPEC](../02-specifications/verification/DIAGNOSTIC_SPEC.md), [EXTENSION_BOUNDARIES](../02-specifications/EXTENSION_BOUNDARIES.md), [PROJECT_COVERAGE](../00-product/PROJECT_COVERAGE.md) | Aligned to `ADR-015` strict zero human source/diff/implementation review; `PROJECT_COVERAGE` maps optional `M07-F` |
| [IMPLEMENTATION_SPECIFICATION_V1](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md) (plus V2/V3) | Registers optional 15th crate `crates/wolio-assurance` (`M07-F`, strict acyclic DAG; core `M01`–`M07` stays 14 crates); resolves `C28-02` (`35 active + 3 retired = 38` reserved keywords per `CORE_V1`) |
| [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md) | Resolves `C28-01` via explicit scope clarification narrowing closed-variant `WOLIO-TYPE-001` to variant/type membership, separate from domain state-transition legality |
| [DOCUMENT_AUTHORITY](../DOCUMENT_AUTHORITY.md), [BASELINE-V1](../BASELINE-V1.md), [EXECUTION_CONTRACTS](../04-tasks/EXECUTION_CONTRACTS.md), [task-index](../04-tasks/task-index.md), [V1-TASKS](../04-tasks/V1-TASKS.md), [README](../README.md), [MAP](../MAP.md) | Reconciled pre-Session-6 stale prose, 5 missing Mermaid edges, `V1-TASKS` links, and revision headers; `.execution/task-status.md` repaired to valid 3-column rows and `T044` dependency mirror without changing any `Tnnn` status |

Live candidate totals are now **78 registered tasks** (core V1 `T001`–`T074` including
`T025`/`T035`/`T036`/`T046`/`T047`, optional V1 `M07-F` `T075`–`T079`, V2 `T201`–`T216`,
V3 `T301`–`T320`; no `T045`). `C28-01`, `C28-02`, and `C28-03` are resolved at
candidate-design level; `D12-02` (`T304` `std::math::clamp`) remains explicitly `OPEN`.
Formal wire schemas (Session 9), pinned formal tools, and owner baseline acceptance
remain open prerequisites; no `Tnnn` status promotion or implementation is asserted.

## Session 7 industrial runtime, financial semantics, and external-world addendum (ADR-021, PREP-0045)

| Changed / new source | Disposition / compatibility / consumers |
|---|---|
| [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md) | New normative four-plane boundary (Language/Compiler vs Runtime/Host vs Adapter/Database/Oracle vs Human Business Policy), twenty-one industrial runtime contracts, and six-pillar financial anti-overclaim specification; zero new syntax, closed wire keys, crates, or task IDs |
| [T025](../04-tasks/T025-host-execution-admission.md), [T052](../04-tasks/T052-runtime-abi-linking.md), [T205](../04-tasks/T205-uint-bytes-decimal-scalars.md), [T302](../04-tasks/T302-cow-refcount-collections.md), [T306](../04-tasks/T306-opaque-secret-validation-provenance.md), [T308](../04-tasks/T308-capability-gated-time-fs-net.md), [T309](../04-tasks/T309-hermetic-test-with-mock-sandbox.md), [T310](../04-tasks/T310-linear-resource-modifies-old-snapshots.md), [T311](../04-tasks/T311-atomic-transaction-rollback.md), [T318](../04-tasks/T318-foreign-contract-boundary-marshalling.md), [T320](../04-tasks/T320-actor-runtime-supervision.md) | Amended in place per `ADR-020` (10-element `Revision` sections) with exact Plane 1–4 boundaries, handle fencing on `rollback_failed`, `commit_unknown` identity preservation, four-clock separation, quota/cleanup rules, six-pillar financial exclusions, and explicit open-conflict pointers `C45-01` (`T302`), `C45-02` (`T308`), and `C45-03` (`T306`); zero `Depends on` or `Blocks` edge changes |
| [DOCUMENT_AUTHORITY](../DOCUMENT_AUTHORITY.md), [BASELINE-V1](../BASELINE-V1.md)–[V3](../BASELINE-V3.md), [EXECUTION_TRUST_V1](../03-implementation/EXECUTION_TRUST_V1.md), [IMPLEMENTATION_SPECIFICATION_V3](../03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md), [EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md), [ASSURANCE_MODEL](../02-specifications/verification/ASSURANCE_MODEL.md), [EXECUTION_CONTRACTS](../04-tasks/EXECUTION_CONTRACTS.md), [ACCEPTANCE_MATRIX](../05-quality/ACCEPTANCE_MATRIX.md), [RELEASE_CRITERIA](../05-quality/RELEASE_CRITERIA.md) | Synchronized four-plane non-substitution, six-pillar financial conjunction, `S7-01`–`S7-14` expected acceptance designs, and cleanup/quota release gating while keeping closed schema-1/schema-2/profile-4 wire formats untouched |
| [PREP-0045-runtime-boundary-conflicts](../../.execution/blockers/PREP-0045-runtime-boundary-conflicts.md) | Records `C45-01` (`T302` stale `bounded for loop` vs `CORE_V2` streams), `C45-02` (`T308` vs `CORE_V3` `Actor::Spawn`/`Actor::Send` in `allowed_effects`), and `C45-03` (`T306` `std::secret::to_bytes` vs `CORE_V3` §3 table) with explicit resolution proposals alongside open `D12-02` |

The 78-task / 88-edge DAG, all live `Tnnn` statuses (`T001` `BLOCKED`, 77 `PLANNED`),
and pending owner baseline acceptance remain unchanged. Concrete production
banking, database, payment, and cryptocurrency adapters remain external workload
prerequisites pending owner selection.

## Session 8 agent protocol and business-only human interaction addendum (ADR-022, PREP-0046)

| Changed / new source | Disposition / compatibility / consumers |
|---|---|
| [ADR-022](../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md), [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md) | New normative end-to-end zero-code-review agent workflow state machine, ten mandatory agent capabilities, five-way epistemic partition (`fact`, `policy`, `assumption`, `default`, `unresolved decision`), human interaction firewall (5 forbidden vs 7 permitted categories), Context Spine non-authority boundary, untrusted proof-attempt handoff, counterexample MCTS repair loop, residual uncertainty disclosure, and `S8-01`–`S8-14` fixture designs; zero new syntax, closed wire keys, crates, or task IDs |
| [T035](../04-tasks/T035-assurance-input-normalization.md), [T036](../04-tasks/T036-requirement-decision-evaluator.md), [T040](../04-tasks/T040-agent-envelopes-replay.md), [T041](../04-tasks/T041-typed-plans-ast-diffs.md), [T042](../04-tasks/T042-scope-approval-tiers.md), [T043](../04-tasks/T043-transactional-apply-recovery.md), [T044](../04-tasks/T044-repair-finalize-review-analyzer.md), [T046](../04-tasks/T046-protected-authority-controller.md), [T047](../04-tasks/T047-assurance-business-dialogue.md), [T075](../04-tasks/T075-checked-ir-artifact-admission.md), [T211](../04-tasks/T211-agent-protocol-v2-modules.md), [T313](../04-tasks/T313-agent-protocol-v3-mutations.md) | Amended in place per `ADR-020` (10-element `Revision` sections) binding epistemic separation, human interaction firewall, deterministic 8-class `Response` routing, post-Auto-Prune `assurance_binding`, Context Spine technical-only authority (`C46-01` pointer), counterexample/`root_cause` MCTS repair (`C46-02` pointer), untrusted proof-attempt non-self-certification, residual uncertainty disclosure, and explicit `unsupported` rejection; zero `Depends on` or `Blocks` edge changes |
| [DOCUMENT_AUTHORITY](../DOCUMENT_AUTHORITY.md), [BASELINE-V1](../BASELINE-V1.md)–[V3](../BASELINE-V3.md), [LOCAL_PROTOCOL_V1](../02-specifications/protocol/LOCAL_PROTOCOL_V1.md), [MUTATION_SCHEMA_V1](../02-specifications/protocol/MUTATION_SCHEMA_V1.md), [APPROVAL_MATRIX_V1](../02-specifications/protocol/APPROVAL_MATRIX_V1.md), [ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md), [DIAGNOSTIC_SPEC](../02-specifications/verification/DIAGNOSTIC_SPEC.md), [EXECUTION_TRUST_V1](../03-implementation/EXECUTION_TRUST_V1.md), [EXECUTION_CONTRACTS](../04-tasks/EXECUTION_CONTRACTS.md), [ACCEPTANCE_MATRIX](../05-quality/ACCEPTANCE_MATRIX.md) | Synchronized Session 8 state machine, firewall, epistemic model, and `S8-01`–`S8-14` acceptance designs while keeping closed schema-1/schema-2/profile-4 wire formats untouched |
| [PREP-0046-agent-protocol-conflicts](../../.execution/blockers/PREP-0046-agent-protocol-conflicts.md) | Records `C46-01` (`MUTATION_SCHEMA_V1` §7 illustrative `detail_path` string vs normative `m-<sha256>.json` formula) and `C46-02` (`LOCAL_PROTOCOL_V1`/`T044` MCTS `max_exploration_nodes` default 16 vs `BENCHMARK_PLAN`/`T060`/`T061`/`T215`/`T315` `"maximum three repair attempts"` ceiling) with explicit resolution proposals alongside open `D12-02` and `C45-01`–`C45-03` |

The 78-task / 88-edge DAG, all live `Tnnn` statuses (`T001` `BLOCKED`, 77 `PLANNED`),
and pending owner baseline acceptance remain unchanged.

## Session 9 unified evidence envelope, formal wire schemas, and five industrial release gates addendum (ADR-023, PREP-0047)

| Changed / new source | Disposition / compatibility / consumers |
|---|---|
| [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md) | New normative 18-field `wolio.evidence-envelope` (`schema_version: 3`), 16-group `wolio.assurance-input.v3`, coordinated `policy: 2` / `contract: 2` / `evaluator: 2`, closed `M07-F` wire schemas (`wolio.checked-ir.v1`, `wolio.spo.v1`, `wolio.assurance-artifact.v1`, `wolio.verifier-receipt.v1`), `wolio.release-gate-receipt.v1`, 24-cause `InvalidationCause` closure, five industrial release/activation gates (`G4-TOOLCHAIN`, `G4-PACKAGE`, `G2`/`G3`, `G5-ADAPTER`, `G5-FINANCIAL`), six-signal non-sufficiency firewall, and `S9-01`–`S9-12` adversarial acceptance designs; zero new syntax, crates, task IDs, CLI subcommands, or DAG edges |
| [T025](../04-tasks/T025-host-execution-admission.md), [T032](../04-tasks/T032-test-runner-evidence-verify.md), [T035](../04-tasks/T035-assurance-input-normalization.md), [T036](../04-tasks/T036-requirement-decision-evaluator.md), [T040](../04-tasks/T040-agent-envelopes-replay.md), [T043](../04-tasks/T043-transactional-apply-recovery.md), [T044](../04-tasks/T044-repair-finalize-review-analyzer.md), [T046](../04-tasks/T046-protected-authority-controller.md), [T053](../04-tasks/T053-native-build-parity.md), [T070](../04-tasks/T070-git-resolution-lock.md), [T071](../04-tasks/T071-package-integrity-offline.md), [T074](../04-tasks/T074-release-distribution.md), [T075](../04-tasks/T075-checked-ir-artifact-admission.md)–[T079](../04-tasks/T079-translation-validation.md), [T216](../04-tasks/T216-v2-release-distribution.md), [T309](../04-tasks/T309-hermetic-test-with-mock-sandbox.md), [T311](../04-tasks/T311-atomic-transaction-rollback.md), [T312](../04-tasks/T312-property-fuzz-shrinking-verifier.md), [T315](../04-tasks/T315-v3-industrial-benchmark-release.md), [T318](../04-tasks/T318-foreign-contract-boundary-marshalling.md), [T320](../04-tasks/T320-actor-runtime-supervision.md) | Amended in place per `ADR-020` (24 complete 10-element `Revision` sections) closing the Session 9 formal wire-schema deferral on `T032` and `T075`–`T079` via `crates/wolio-diagnostics` leaf DTOs (`T035`), binding `T025`/`T053`/`T309`/`T311`/`T312`/`T318`/`T320` producer envelopes, profile-4 `evidence: 3` negotiation (`T040`), `G2` (`T043`) and `G3` (`T044`), `G4-PACKAGE` (`T070`/`T071` + `T044`/`T046`), `G4-TOOLCHAIN` (`T074`/`T216`/`T315` + `T046`, including `C47-02` protected `T046` `POST_REVIEW` and `M05` independence clarification on `T315` and `T053`), `G5-ADAPTER` / `G5-FINANCIAL` toolchain criteria, and `S9-01`–`S9-12`; zero `Depends on` or `Blocks` edge changes |
| [DOCUMENT_AUTHORITY](../DOCUMENT_AUTHORITY.md), [BASELINE-V1](../BASELINE-V1.md)–[V3](../BASELINE-V3.md), [PROJECT_COVERAGE](../00-product/PROJECT_COVERAGE.md), [EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md), [ASSURANCE_MODEL](../02-specifications/verification/ASSURANCE_MODEL.md), [CHECKED_IR_PROOF_ARCHITECTURE](../02-specifications/verification/CHECKED_IR_PROOF_ARCHITECTURE.md), [ASSURANCE_INPUTS_V1](../02-specifications/ASSURANCE_INPUTS_V1.md), [INTERFACE_CONTRACTS](../02-specifications/INTERFACE_CONTRACTS.md), [ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md), [PACKAGE_MANAGER_SPEC](../02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md), [IMPLEMENTATION_SPECIFICATION_V1](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md), [DELIVERY_POLICY](../03-implementation/DELIVERY_POLICY.md), [EXECUTION_TRUST_V1](../03-implementation/EXECUTION_TRUST_V1.md), [EXECUTION_CONTRACTS](../04-tasks/EXECUTION_CONTRACTS.md), [task-index](../04-tasks/task-index.md), [V1-TASKS](../04-tasks/V1-TASKS.md)–[V3-TASKS](../04-tasks/V3-TASKS.md), [RELEASE_CRITERIA](../05-quality/RELEASE_CRITERIA.md), [ACCEPTANCE_MATRIX](../05-quality/ACCEPTANCE_MATRIX.md), [DEFINITION_OF_DONE](../05-quality/DEFINITION_OF_DONE.md), [DELIVERY_PLAN](../06-project-management/DELIVERY_PLAN.md) | Synchronized coordinated `evidence: 3` / `policy: 2` upgrade, leaf DTO crate boundary, five industrial release gates, and milestone indexes while keeping closed `evidence: 2` / `policy: 1` (`S3-13`, `A10-03`) untouched |
| [PREP-0047-evidence-release-conflicts](../../.execution/blockers/PREP-0047-evidence-release-conflicts.md) | Records `C47-01` (`ASSURANCE_INPUTS_V1` schema-1 3-value `Requirement.gates` & 5-method limit vs `EVIDENCE_MODEL` `G1`–`G5` prose & Session 9 gates, resolved via coordinated `policy: 2 / contract: 2 / evidence: 3`) and `C47-02` (`T315` unqualified `POST_REVIEW` wording and `T053` `M05` release-artifact prose vs `ADR-014 C12-01` protected `T046` controller disposition and `M05` independence, reconciled via `ADR-020` on `T315` and `T053`) alongside open `D12-02`, `C45-01`–`C45-03`, and `C46-01`–`C46-02` |

The 78-task / 88-edge DAG, all live `Tnnn` statuses (`T001` `BLOCKED`, 77 `PLANNED`),
and pending owner baseline acceptance remain unchanged.

## Session 10 professional vibe-coding benchmark and success-metrics addendum (ADR-024, PREP-0048)

| Changed / new source | Disposition / compatibility / consumers |
|---|---|
| [ADR-024](../01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md), [BENCHMARK_PLAN](BENCHMARK_PLAN.md) (`r4`) | New normative 19-metric professional vibe-coding benchmark (`M01`–`M19`), 7-arm anti-strawman comparison (`WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`, `OAC`: `M06` `350`, `M11` `1,680`, `M15` `2,100` primary runs) plus optional non-blocking `formal-r4` (`WF` consuming `M07-F` via `T032`) and `OAC-TS` strata, explicit resolution of `C46-02` (`max_candidate_evaluations = 16` across comparative arms; `T034` pre-MCTS pilot retained at `3` linear CLI repairs), `B-RULE-01` anti-diagnostic-proxy ban, `B-RULE-02` Five-Artifact Pre-Claim Freeze Gate, `C48-02` conjunctive non-regression threshold, and `S10-01`–`S10-12` fixture designs; zero new syntax, diagnostic codes, wire schemas, crates, task IDs, or DAG edges |
| [T034](../04-tasks/T034-trial-examples-pilot.md), [T044](../04-tasks/T044-repair-finalize-review-analyzer.md), [T060](../04-tasks/T060-benchmark-corpus.md), [T061](../04-tasks/T061-baseline-runners.md), [T062](../04-tasks/T062-paired-benchmark-runs.md), [T063](../04-tasks/T063-benchmark-analysis-report.md), [T215](../04-tasks/T215-v2-algorithmic-benchmark.md), [T315](../04-tasks/T315-v3-industrial-benchmark-release.md) | Amended in place per `ADR-020` (8 complete 10-element `Revision` sections) upgrading `M06`/`M11`/`M15` to 7-arm `r4`, harmonizing `T044` `max_exploration_nodes = 16` with `max_candidate_evaluations = 16` (`C46-02`), keeping `T034` at 3 pre-MCTS linear pilot repairs, adding `SPARK`/`OAC` runner & anti-strawman rules, and binding `M01`–`M19`, `B-RULE-01`, `B-RULE-02`, `C48-02`, and `S10-01`–`S10-12`; zero `Depends on` or `Blocks` edge changes |
| [DOCUMENT_AUTHORITY](../DOCUMENT_AUTHORITY.md), [BASELINE-V1](../BASELINE-V1.md)–[V3](../BASELINE-V3.md), [PROJECT_COVERAGE](../00-product/PROJECT_COVERAGE.md), [EXECUTION_CONTRACTS](../04-tasks/EXECUTION_CONTRACTS.md), [task-index](../04-tasks/task-index.md), [V1-TASKS](../04-tasks/V1-TASKS.md)–[V3-TASKS](../04-tasks/V3-TASKS.md), [ACCEPTANCE_MATRIX](../05-quality/ACCEPTANCE_MATRIX.md), [RELEASE_CRITERIA](../05-quality/RELEASE_CRITERIA.md), [DELIVERY_PLAN](DELIVERY_PLAN.md) | Synchronized 7-arm `r4` counts (`350`/`1,680`/`2,100`), `M01`–`M19`, `B-RULE-01`, `B-RULE-02`, `C46-02`/`C48-01`/`C48-02` resolutions, and `S10-01`–`S10-12` acceptance designs while preserving historical `r3` (5-arm) and 4-arm lineage |
| [PREP-0048-benchmark-conflicts](../../.execution/blockers/PREP-0048-benchmark-conflicts.md) & [PREP-0046-agent-protocol-conflicts](../../.execution/blockers/PREP-0046-agent-protocol-conflicts.md) | Records candidate resolutions of `C46-02` (16-evaluation budget parity), `C48-01` (5-arm `r3` vs 7-arm `r4` with `SPARK` & `OAC` + budget/toolchain prerequisites), and `C48-02` (conjunctive 19-metric non-regression & Five-Artifact Freeze Gate) while explicitly preserving open `D12-02`, `C45-01`–`C45-03`, and `C46-01` |

The 78-task / 88-edge DAG, all live `Tnnn` statuses (`T001` `BLOCKED`, 77 `PLANNED`),
and pending owner baseline acceptance remain unchanged.

---

## Session 11 Consolidated Roadmap, Task-Contract, and Architecture Migration (ADR-025, PREP-0049)

This consolidated migration register synthesizes Sessions 1–10 (`PREP-0028`–`PREP-0048`,
`ADR-014`–`ADR-024`) into the single authoritative disposition map from the
predecessor Revision 2.1 baseline (68 tasks / 69 edges) to the Revision 3.0
zero-code-review industrial assurance architecture (78 tasks / 88 edges),
preserving 100% of dated migration history above. It is documentation
preparation only—not a live status ledger, baseline acceptance, or `READY`
promotion.

### 1. Ten-Category Master Migration Disposition (`ADR-025` `S11-01`)

| # | Migration category | Consolidated Revision 3.0 disposition |
|---|---|---|
| **1** | **Features retained** | Acyclic V1 core (`CORE_V1`: UTF-8, 23 V1 + 18 builtin + 38 reserved + 14 future builtin keywords, nominal/refinement types `where`/`try_from`, records, closed enums, `Option`/`Result`, exhaustive `match`, checked 64-bit `Int`, explicit `effects`/`errors`/`dependencies`, `sym_` IDs, zero-`unsafe` policy); `VerifiedWolioIr` → textual LLVM IR (`.ll`) + pinned `clang` (`T050`–`T053`); Git-native packages & SHA-256 cache/offline lock (`T070`–`T071`); canonical formatter (`T072`) & incremental LSP (`T073`); V2 finite pure `Stream` combinators, `List`/`NonEmptyList`/`Map`/`Set`, unitless 128-bit scale-6 `Decimal` + explicit `RoundingMode`, checked bitwise ops, `format`, pure acyclic `predicate`s, `[architecture]` allow/deny (`T201`–`T216`); V3 `std::*`, opaque `Secret<T>` & `UntrustedOrigin` provenance, Stage 1 schema fuzzing / Stage 2 ephemeral containers, linear `resource`/`modifies`/`old`/`transaction`, sandboxed WASI Component Model / WIT + fixed-width integers, isolated actors & supervision trees, independent Critic `property` fuzzing (`T301`–`T320`); Context Spine schema 2 root + `m-<sha256>.json` details; MCTS rollback & Mechanical Auto-Prune; 14-crate core workspace DAG. |
| **2** | **Features rewritten / superseded in place** | **(a) Review & trust model:** `"no routine human code review"` & ambiguous `POST_REVIEW` / LSP `"reviewed"` rename rewritten to **strict zero human source/diff/AST/patch/failing-test/code-safety review**, 13-actor trust boundaries (`H, A, C, P, K, I, V, R, D, X, O, E, L`), business-only Plane-4 `POST_REVIEW` disposition, and 5-forbidden / 7-permitted human interaction firewall (`ADR-015`, `ADR-022`, `T040`–`T047`, `T073`). **(b) Assurance & formal verification:** legacy 5-method-only model superseded by the **10-level Assurance Ladder (`A01`–`A10`)**, 9 logical assessment statuses, 13 protected `obl_` categories surviving deletion, compiler-derived `SPO` (`wolio.spo.v1`), `CheckedWolioIr`, and independent verifier boundary (`ADR-016`–`ADR-019`, `T023`/`T032`/`T036`/`T050`/`T053`/`T074` handoffs + `M07-F` `T075`–`T079`). **(c) Runtime, external world & financial boundary:** generalized prose rewritten into the **4-plane non-substitution boundary**, 21 operational runtime domain contracts (including `rollback_failed` fencing, `commit_unknown` ID preservation, in-flight idempotency fencing, 4-clock separation, parent-inclusive positive quotas, `fail`/`unknown` janitor cleanup), and **6-pillar financial anti-overclaim rules** (`ADR-021`, `T025`/`T052`/`T205`/`T302`/`T306`/`T308`–`T311`/`T318`/`T320`). **(d) Evidence & release gates:** Schema-1/2-only evidence & informal release prose extended (preserving closed Schema 1/2 untouched) with **18-field `wolio.evidence-envelope` v3**, coordinated `policy: 2`/`contract: 2`, `M07-F` leaf wire DTOs in `crates/wolio-diagnostics`, 24-cause invalidation, **5 non-substitutable industrial release/activation gates** (`G4-TOOLCHAIN`, `G4-PACKAGE`, `G2`/`G3`, `G5-ADAPTER`, `G5-FINANCIAL`), and 6-signal non-sufficiency firewall (`ADR-023`). **(e) Benchmark protocol:** 4-arm (`200`/`960`) and 5-arm `r3` (`250`/`1,200`/`1,500`, `"3 repair attempts"`) superseded by **7-arm `r4`** (`WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`, `OAC` = `350`/`1,680`/`2,100` primary runs + optional `formal-r4`/`OAC-TS`), 19 metrics (`M01`–`M19`), `max_candidate_evaluations = 16` (`C46-02`), `B-RULE-01`, `B-RULE-02`, and `C48-02` (`ADR-024`). **(f) Inherited `ADR-010` rewrites preserved with stable filenames:** manual `for`/`bound`/`invariant` loops → V2 finite streams (`T204`/`T206`, plus `C45-01` cleanup on `T302`); manual `with_mock` → Stage 1/2 schema & ephemeral sandboxes (`T309`); C-glue `foreign` FFI → WASI/WIT (`T316`–`T319`); single-file 2,000-token Spine → Schema-2 root+module detail files (`T043`/`T044`, plus `C46-01` example cleanup). |
| **3** | **Features moved milestone** | **Zero existing V1, V2, or V3 language features changed milestone or version.** V1 stays `M01`–`M07`, V2 stays `M08`–`M11` (`Decimal`, finite streams, collections, `predicate`, `[architecture]`), V3 stays `M12`–`M15` (`std::*`, `Secret<T>`, I/O, sandboxes, `resource`/`transaction`, WASI/WIT, actors, `property` fuzzing). New workflow tasks sit inside their natural V1 milestones (`T025` `M02`, `T035`/`T036` `M03`, `T046`/`T047` `M04`); formal assurance sits in optional V1 lane `M07-F` (`T075`–`T079`) with version-gated V2/V3 extraction slots. Deferred post-V3 extensions (`X9-01`–`X9-06` effectful batches/retry/generics/pools/crypto-custody, tensor/GPU, native OS/bare-metal/driver/kernel, `E04` distributed actors, `E09` remote multi-tenant server) stay deferred in `EXTENSION_BOUNDARIES.md` / `POST_V1_PLAN.md` with explicit reopen triggers. |
| **4** | **Invalid tasks audit** | **Zero tasks invalidated, deleted, renumbered, or recycled** across all 78 IDs (no `T045` exists). Seven historical filenames remain stable navigation keys with rewritten in-place contracts: `T204-v2-loop-predicate-parser.md`, `T206-bounded-for-loop-guards.md`, `T309-hermetic-test-with-mock-sandbox.md`, `T316-foreign-declarations-manifest-validation.md`, `T317-foreign-type-check-fixed-width-integers.md`, `T318-foreign-contract-boundary-marshalling.md`, `T319-foreign-llvm-lowering-with-mock.md`. Stale task prose `C45-01` (`T302` `for` loop wording) and `C45-02` (`T308` 9-effect list) are reconciled by `ADR-025`; genuine open V3 semantic conflicts `D12-02` (`T304` `clamp`) and `C45-03` (`T306` `std::secret::to_bytes`) are quarantined `OPEN` without invalidating those tasks. |
| **5** | **New tasks required** | **Exactly 10 additions over the 68-task Revision 2.1 baseline (`68 + 10 = 78` total; zero additional tasks required beyond 78):** five adopted V1 core workflow tasks (`T025` host admission, `T035` assurance input & leaf wire DTOs, `T036` requirement/decision/`obl_` evaluator, `T046` protected authority controller, `T047` business dialogue) and five optional `M07-F` formal-assurance tasks (`T075` `CheckedWolioIr`/`SPO`/artifact admission, `T076` independent trusted verifier, `T077` bounded model checking, `T078` deductive proof replay, `T079` per-artifact translation validation) housed in optional 15th crate `crates/wolio-assurance`. Per `ADR-020`, Sessions 7–10 require zero further task IDs because every behavior belongs to an existing single owner. Concrete vendor banking, database, payment, and cryptocurrency adapters remain **intentionally unallocated external workload tasks** (`EXTERNAL / BLOCKED` per workload, never hidden in compiler crates). |
| **6** | **New dependencies** | **Exact edge delta (`69 → 77 → 88` immediate edges, 0 cycles, 0 `Blocks` mismatches):** *(a) Predecessor 68-task/69-edge → 73-task/77-edge (`ADR-014`, net `+8` edges):* replaced `T023→T024` with `T023→T025→T024` (`+1`); replaced `T031→T032` with `T031→T035→T036→T032` (`+2`); replaced `T041→T042` with `T041→T046→T042` (`+1`); added `T036→T046`, `T043→T047`, `T046→T047`, `T047→T044` alongside retained `T043→T044` (`+4`). *(b) 73-task/77-edge → 78-task/88-edge (`ADR-019`, `+11` edges):* added `T023→T075`, `T036→T075`, `T050→T075`, `T075→T076`, `T075→T077`, `T076→T077`, `T075→T078`, `T076→T078`, `T050→T079`, `T053→T079`, `T076→T079`. Core `T070`→`T074`, `M06`, `V2`, and `V3` have zero dependency on `M07-F`; `crates/wolio-verify` never imports `crates/wolio-assurance`; `crates/wolio-codegen` never imports `crates/wolio-assurance`. |
| **7** | **New acceptance families & fixture designs** | **5 new Revision 3.0 acceptance families** (`EXECUTION` [`T025`], `ASSURANCE-INPUT` [`T035`], `ASSURANCE` [`T036`, `T075`–`T079`], `AUTHORITY` [`T046`], `DIALOGUE` [`T047`]) + **27 retained V1–V3 families** (`FRONT`..`TOOL`, `V2-*`, `V3-*`) = **32 registered families** in `ACCEPTANCE_MATRIX.md`, backed by **108 expected adversarial/conformance fixture designs** across 9 named series: `A10-01`–`15` (15), `A11-01`–`12` (12), `A12-01` (1), `S2-01`–`12` (12), `S3-01`–`16` (16), `S7-01`–`14` (14), `S8-01`–`14` (14), `S9-01`–`12` (12), and `S10-01`–`12` (12). Zero fixture designs are executed test results. |
| **8** | **New diagnostics & structured response codes** | **Complete 47-code `WOLIO-*` registry** (`43 active + 4 retired` in `EVIDENCE_MODEL.md` / `DIAGNOSTIC_SPEC.md`): Revision 3.0 / `ADR-010` additions are `WOLIO-ASSURANCE-001` (`T036`), `WOLIO-ASSURANCE-002` (`T036`), `WOLIO-ASSURANCE-003` (`T035`), `WOLIO-MODULE-001`/`002` (`T020`), `WOLIO-SPINE-001` (`T044`), `WOLIO-TYPE-002` (`T044`), `WOLIO-VERIFY-002` (`T032`), `WOLIO-LINT-001`..`006` (`T022`/`T030`/`T044`), `WOLIO-WASI-001` (`T316`/`T318`), `WOLIO-WASI-002` (`T317`), `WOLIO-ACTOR-001` (`T320`), and `WOLIO-ANALYZER-006` (`T309`), plus 4 permanently retired codes (`WOLIO-CONTRACT-005`/`006`, `WOLIO-FOREIGN-001`/`002`). Structured schema-2 additions: 20 closed `WOLIO-ASSURANCE-001..003` `reason` tokens, 8 closed `Response.class` values (`continue`, `ask_owner`, `safe_default`, `repair`, `verification_failure`, `unsupported`, `configuration_failure`, `internal_failure`), and 24 closed `InvalidationCause` triggers (`EVIDENCE_AND_RELEASE_ACCEPTANCE` §4). Zero new `WOLIO-*` codes added in Sessions 7–11. |
| **9** | **New evidence schemas & release artifacts** | Multi-axis versioned schemas (preserving closed `evidence: 1` and `evidence: 2` / `policy: 1` untouched): **(a) `evidence: 2`** (13-group `wolio.assurance-input.v2`, 5 legacy methods, 4 statuses, 6 `Gate.role`s); **(b) `wolio.evidence-envelope` (`schema_version: 3`)** (18 closed fields, 16-group `wolio.assurance-input.v3`, 12 `MethodKind`s mapped 1-to-1 to `A01`–`A10`, 9 logical assessment statuses, 9 `GateRole`s, discriminated `proof_artifact`/`test_artifact`/`guard_or_static_artifact`/`none`, mandatory non-empty `limitations`, 24 `InvalidationCause`s); **(c) coordinated `policy: 2`/`contract: 2`/`evaluator: 2`**; **(d) `M07-F` leaf wire DTOs in `crates/wolio-diagnostics`** (`wolio.checked-ir.v1`, `wolio.spo.v1`, `wolio.assurance-artifact.v1`, `wolio.verifier-receipt.v1`); **(e) `wolio.release-gate-receipt.v1`** (`RELEASE_EVIDENCE.json` across `G4-TOOLCHAIN`, `G4-PACKAGE`, `G2`/`G3`, `G5-ADAPTER`, `G5-FINANCIAL`); **(f) 6-pillar financial evidence bindings** (`policy`, `adapter`, `durable identity`, `retention rule`, `isolation rule`, `independent oracle`); and **(g) 5 pre-claim benchmark SHA-256 freeze manifests** (`corpus`, `oracle`, `held-out`, `budget`, `evidence provenance` per `B-RULE-02`). |
| **10** | **External prerequisites** | **(a) Owner Governance & Business Decisions:** Owner acceptance of Revision 3.0 in `.execution/baseline-acceptance.md` (gates `T001`), V2/V3 milestone gate acceptances (`T201`/`T301`), owner distribution license (`T074`/`T216`/`T315`), owner approval of 7-arm `r4` compute/LLM API budget & `OAC-TS` cohort choice (`T060`–`T063`/`T215`/`T315`), coordinated V3 semantic resolution of open `D12-02` (`T304`) and `C45-03` (`T306`), workload-specific financial/legal/retention/isolation/RPO/RTO policies & independent oracles, and external operator `G5-ADAPTER`/`G5-FINANCIAL` live environments. **(b) Core Toolchain & Host Controls:** Pinned stable Rust + `rustfmt`/`clippy` (`T001`), Linux x86_64 namespaces/cgroups/principal separation/Ed25519 keys/trusted freshness clock (`T025`/`T046`), pinned LLVM/`clang`/linker (`M05`/`M11`/`M15`), local Git repos (`M07`), local OCI/Docker + digest-pinned DB/HTTP images (`T309`/`T311`), pinned embedded WASI Component Model runtime (`T316`–`T319`). **(c) Optional `M07-F` Formal Tools:** Pinned independent proof kernel, SMT solver, finite model checker, LLVM-relation translation validator, and explicit soundness/correspondence arguments (`T076`–`T079`). **(d) Benchmark `r4` Provisions:** Pinned `Go`/`Rust`/`TypeScript`/`GNAT`+`GNATprove` toolchains, frozen dated API+compute pricing tables, independent dual corpus reviewers & hidden oracle authoring, and pinned LLM API access (`T034`/`T060`–`T063`/`T215`/`T315`). |

### 2. Complete 78-Task Disposition & 12-Element Compliance Index (`ADR-025` `S11-04`)

Every standalone task contract (`78/78`) explicitly declares all twelve mandatory
Session 11 elements (`objective`, `implementing owner`, `excluded owner`,
`authority`, `semantic scope`, `diagnostic/response`, `evidence`, `positive
acceptance`, `negative acceptance`, `limitations`, `external prerequisites`, and
exact `dependency`). All live task states remain solely in `.execution/task-status.md`
(`T001` `BLOCKED`; `T002`–`T320` `PLANNED`; zero `READY` promotions).

| ID | Ms | Disposition | Implementing owner (crates/areas) | Immediate `Depends on` | Open conflict / key external prereq |
|---|---|---|---|---|---|
| `T001` | `M01` | Revised in place | Root workspace, CI, M01 crate skeletons | Owner baseline acceptance | Pending Rev 3.0 acceptance; pinned Rust |
| `T002` | `M01` | Retained + S11 normalized | `wolio-lexer`, `wolio-diagnostics` | `T001` | `C28-02` resolved (38 reserved); accepted baseline |
| `T003` | `M01` | Retained + S11 normalized | `wolio-parser`, `wolio-ast` | `T002` | Accepted baseline |
| `T004` | `M01` | Revised in place | `wolio-cli`, `wolio-diagnostics` | `T003` | Accepted baseline |
| `T020` | `M02` | Revised in place | `wolio-semantic::resolver` | `T004` | Accepted baseline |
| `T021` | `M02` | Revised in place | `wolio-semantic::types` | `T020` | `C28-01` resolved (membership != transition legality) |
| `T022` | `M02` | Retained + S11 normalized | `wolio-semantic::types` | `T021` | Accepted baseline |
| `T023` | `M02` | Revised in place | `wolio-semantic::graph`, `wolio-cli` | `T022` | Accepted baseline (stores `sym_`/`req_`/`root_`/`dec_`/`obl_`) |
| `T025` | `M02` | **Adopted addition** | `wolio-runtime`, `wolio-diagnostics`, `wolio-cli` | `T023` | Provisioned Linux namespaces/cgroups/principals |
| `T024` | `M02` | Revised in place | `wolio-runtime`, `wolio-cli` | `T025` | `T025` host isolation |
| `T030` | `M03` | Revised in place | `wolio-semantic::contracts`, `wolio-runtime` | `T024` | Accepted baseline |
| `T031` | `M03` | Revised in place | `wolio-semantic::effects` | `T030` | Accepted baseline |
| `T035` | `M03` | **Adopted addition** | `wolio-diagnostics` (leaf DTOs), `wolio-semantic`, `wolio-cli` | `T031` | Provisioned local policy/anchor fixtures (`C47-01` resolved) |
| `T036` | `M03` | **Adopted addition** | `wolio-semantic::{graph,contracts}`, `wolio-diagnostics`, `wolio-cli` | `T035` | Provisioned protected anchor/policy fixtures |
| `T032` | `M03` | Revised in place | `wolio-verify` (sole aggregator), `wolio-cli` | `T036` | `T025` collector; never imports `wolio-assurance` |
| `T033` | `M03` | Revised in place | `wolio-semantic`, `wolio-cli` | `T032` | Accepted baseline |
| `T034` | `M03` | Revised in place | `examples/`, docs, `benchmarks/pilot` | `T033` | Model API/budget for 36-run pilot (`C46-02`: 3 linear repairs) |
| `T040` | `M04` | Revised in place | `wolio-agent`, `wolio-cli` | `T034` | Accepted baseline (`C46-01` resolved) |
| `T041` | `M04` | Revised in place | `wolio-agent`, `wolio-semantic` | `T040` | Accepted baseline |
| `T046` | `M04` | **Adopted addition** | `wolio-agent` (controller), `wolio-diagnostics` | `T041`, `T036` | Provisioned principal separation, Ed25519 keys, freshness clock |
| `T042` | `M04` | Revised in place | `wolio-agent` | `T046` | `T046` Ed25519 authority store |
| `T043` | `M04` | Revised in place | `wolio-agent` (CAS/journal) | `T042` | Accepted baseline |
| `T047` | `M04` | **Adopted addition** | `wolio-agent` (dialogue), `wolio-cli`, `wolio-diagnostics` | `T043`, `T046` | `T046` controller; zero human code review |
| `T044` | `M04` | Revised in place | `wolio-agent`, `wolio-semantic::analyzer`, `wolio-verify` | `T043`, `T047` | `T025`/`T046`; `C46-01`/`C46-02` resolved (`max_exploration_nodes=16`) |
| `T050` | `M05` | Revised in place | `wolio-ir` (`VerifiedWolioIr`) | `T034` | Accepted baseline (structural IR, not proof) |
| `T051` | `M05` | Retained + S11 normalized | `wolio-codegen`, CI | `T050` | Pinned LLVM/`clang` toolchain (Linux x86_64) |
| `T052` | `M05` | Revised in place | `wolio-runtime`, `wolio-codegen` | `T051` | Pinned LLVM + Linux x86_64 linker |
| `T053` | `M05` | Revised in place | `wolio-cli`, `tests/native` | `T052` | Pinned LLVM/linker; `C47-02` reconciled (`M05` independent of `M04`) |
| `T060` | `M06` | Revised in place | `benchmarks/corpus` | `T044` | Owner 7-arm `r4` budget/`OAC-TS` decision; dual reviewers; pinned `GNATprove` |
| `T061` | `M06` | Revised in place | `benchmarks/runners` | `T060` | Pinned Go/Rust/TS/`GNAT`+`GNATprove`; `T025` isolation |
| `T062` | `M06` | Revised in place | `benchmarks/results` | `T061` | Frozen pre-run manifests; LLM API/compute budget (`350` runs) |
| `T063` | `M06` | Revised in place | `benchmarks/analysis`, eval docs | `T062` | 100% scheduled cells + 5-artifact freeze (`B-RULE-02`) |
| `T070` | `M07` | Revised in place | `wolio-package`, `wolio-semantic::resolver`, `wolio-cli` | `T044`, `T053` | Controlled local Git fixture repos |
| `T071` | `M07` | Revised in place | `wolio-package`, `wolio-cli` | `T070` | Controlled local Git fixture repos |
| `T072` | `M07` | Retained + S11 normalized | `wolio-format`, `wolio-parser`, `wolio-cli` | `T071` | Accepted baseline |
| `T073` | `M07` | Revised in place | `wolio-lsp`, `wolio-semantic`, `wolio-cli` | `T072` | `C28-03` resolved (mechanical rename validation) |
| `T074` | `M07` | Revised in place | Release packaging, docs, CI | `T073` | Owner license decision; clean Linux x86_64 host; `T046` `POST_REVIEW` |
| `T075` | `M07-F` | **Optional addition** | `crates/wolio-assurance`, `wolio-diagnostics` | `T023`, `T036`, `T050` | Accepted baseline; S9 wire DTOs (`T035`) |
| `T076` | `M07-F` | **Optional addition** | `crates/wolio-assurance`, `wolio-diagnostics` | `T075` | Pinned independent verifier/kernel + `T025` isolation; soundness arg open |
| `T077` | `M07-F` | **Optional addition** | `crates/wolio-assurance` | `T075`, `T076` | Pinned finite model checker/solver; V3 slots gated on `T310`/`T311`/`T320` |
| `T078` | `M07-F` | **Optional addition** | `crates/wolio-assurance` | `T075`, `T076` | Pinned proof kernel/solver + versioned VC semantics |
| `T079` | `M07-F` | **Optional addition** | `crates/wolio-assurance`, read-only `wolio-codegen` | `T050`, `T053`, `T076` | Pinned LLVM-relation translation validator + backend assumptions |
| `T201` | `M08` | Retained + S11 normalized | `tests/conformance/regressions/`, `wolio-verify` | `T063`, `T074` | Owner V2 gate acceptance; V1 `BUG-*` triage |
| `T202` | `M08` | Retained + S11 normalized | `crates/wolio-*`, `tests/conformance/regressions/` | `T201` | Pinned Rust/LLVM |
| `T203` | `M08` | Retained + S11 normalized | `wolio-cli`, `wolio-parser`, `wolio-semantic`, `wolio-diagnostics` | `T202` | Accepted V2 baseline |
| `T204` | `M09` | Rewritten in place (legacy filename) | `wolio-lexer`, `wolio-ast`, `wolio-parser` | `T203` | Accepted V2 baseline (`Blocks: T205` mirror synced) |
| `T205` | `M09` | Revised in place | `wolio-semantic::{resolver,types}`, `wolio-runtime` | `T204` | Unitless `Decimal` (`Blocks: T206` mirror synced); policy external |
| `T206` | `M09` | Rewritten in place (legacy filename) | `wolio-semantic::{resolver,types,effects}`, `wolio-verify`, `wolio-runtime` | `T205` | Finite streams (termination-by-construction) |
| `T207` | `M09` | Retained + S11 normalized | `wolio-semantic::{resolver,types}`, `wolio-runtime` | `T206` | Accepted V2 baseline |
| `T208` | `M09` | Revised in place | `wolio-semantic::{types,contracts}`, `wolio-runtime` | `T207` | Accepted V2 baseline |
| `T209` | `M10` | Retained + S11 normalized | `wolio-semantic::{resolver,types,graph,contracts}`, `wolio-runtime` | `T208` | Accepted V2 baseline |
| `T210` | `M10` | Revised in place | `wolio-semantic::{effects,graph}`, `wolio-verify` | `T209` | Accepted V2 baseline |
| `T211` | `M10` | Revised in place | `wolio-agent` | `T210` | Accepted V2 baseline |
| `T212` | `M10` | Retained + S11 normalized | `wolio-semantic::analyzer`, `wolio-verify` | `T211` | Accepted V2 baseline |
| `T213` | `M11` | Retained + S11 normalized | `wolio-ir`, `wolio-codegen`, `wolio-runtime` | `T212` | Pinned LLVM/`clang` toolchain |
| `T214` | `M11` | Retained + S11 normalized | `wolio-format`, `wolio-lsp` | `T213` | Accepted V2 baseline |
| `T215` | `M11` | Revised in place | `benchmarks/v2/`, `.execution/reports/T215.md` | `T214` | Owner 7-arm `r4` budget (`1,680` runs); pinned `GNATprove` & LLM API |
| `T216` | `M11` | Revised in place | Release packaging, docs, CI | `T215` | Owner license; clean Linux x86_64 host; `T046` `POST_REVIEW` |
| `T301` | `M12` | Retained + S11 normalized | `tests/conformance/regressions/`, `crates/wolio-*` | `T216` | Owner V3 gate acceptance; V2 `BUG-*` triage |
| `T302` | `M12` | Revised in place | `wolio-runtime`, `wolio-ir`, `wolio-codegen` | `T301` | **`C45-01` resolved** (`Stream::fold` replaces stale `for` prose); pinned LLVM |
| `T303` | `M12` | Retained + S11 normalized | `wolio-diagnostics`, `wolio-ast`, `wolio-parser`, `wolio-semantic`, `wolio-lsp`, `wolio-cli` | `T302` | Accepted V3 baseline |
| `T304` | `M13` | Revised in place (**`D12-02` OPEN**) | `wolio-semantic::{resolver,types,effects}`, `wolio-runtime`, `wolio-codegen` | `T303` | **`D12-02` OPEN** (`std::math::clamp` ordinary-mode vs `CONTRACT-002`) |
| `T305` | `M13` | Revised in place | `wolio-semantic::{resolver,types}`, `wolio-runtime`, `wolio-codegen` | `T304` | Accepted V3 baseline |
| `T306` | `M13` | Revised in place (**`C45-03` OPEN**) | `wolio-diagnostics`, `wolio-semantic::{types,effects,analyzer}`, `wolio-runtime` | `T305` | **`C45-03` OPEN** (`std::secret::to_bytes` vs `CORE_V3` §3 module table) |
| `T307` | `M13` | Revised in place | `wolio-semantic::{resolver,types,effects}`, `wolio-runtime`, `wolio-codegen` | `T306` | NIST/RFC test vectors; crypto custody/HSM external |
| `T308` | `M14` | Revised in place | `wolio-semantic::{resolver,types,effects,graph}`, `wolio-runtime`, `wolio-codegen` | `T307` | **`C45-02` resolved** (recognizes all 11 `CORE_V3` §5 effects); `T025` confinement |
| `T309` | `M14` | Rewritten in place (legacy filename) | `wolio-ast`, `wolio-parser`, `wolio-semantic`, `wolio-verify`, `wolio-runtime` | `T308` | Local Docker/OCI + digest-pinned DB/HTTP images |
| `T310` | `M14` | Revised in place | `wolio-ast`, `wolio-parser`, `wolio-semantic`, `wolio-runtime` | `T309` | Supporting resource adapter fixtures |
| `T311` | `M14` | Revised in place | `wolio-ast`, `wolio-parser`, `wolio-semantic::{types,effects}`, `wolio-runtime`, `wolio-verify` | `T310` | Supporting durable DB sandbox + business policy/oracle for 6-pillar claims |
| `T316` | `M14` | Rewritten in place (legacy filename) | `wolio-ast`, `wolio-parser`, `wolio-semantic`, `wolio-package`, `wolio-diagnostics` | `T311` | Pinned `.wasm`/`.wit` test components |
| `T317` | `M14` | Rewritten in place (legacy filename) | `wolio-semantic`, `wolio-runtime` | `T316` | Accepted V3 baseline |
| `T318` | `M14` | Rewritten in place (legacy filename) | `wolio-semantic`, `wolio-runtime`, `wolio-verify` | `T317` | Pinned embedded WASI Component Model runtime |
| `T319` | `M14` | Rewritten in place (legacy filename) | `wolio-ir`, `wolio-codegen`, `wolio-verify` | `T318` | Pinned LLVM/`clang` + embedded WASI runtime |
| `T320` | `M14` | Revised in place | `wolio-ast`, `wolio-parser`, `wolio-semantic`, `wolio-runtime`, `wolio-ir`, `wolio-codegen`, `wolio-verify`, `wolio-diagnostics` | `T319` | **`C45-02` resolved** (actor AST/runtime/supervision); pinned LLVM |
| `T312` | `M15` | Revised in place | `wolio-ast`, `wolio-parser`, `wolio-semantic`, `wolio-verify`, `wolio-cli` | `T320` | Independent Critic oracle provenance + `T309` sandboxes |
| `T313` | `M15` | Revised in place | `wolio-agent`, `wolio-semantic::analyzer` | `T312` | Local OCI/WASI controls for V3 staged mutations |
| `T314` | `M15` | Retained + S11 normalized | `wolio-ir`, `wolio-codegen`, `wolio-runtime`, `wolio-format`, `wolio-lsp` | `T313` | Pinned LLVM/`clang` + embedded WASI runtime |
| `T315` | `M15` | Revised in place | `benchmarks/v3/`, release packaging, `.execution/reports/T315.md` | `T314` | Owner 7-arm `r4` budget (`2,100` runs), license, pinned `GNATprove`/OCI/WASI, selected live V3 payment/DB adapter for positive financial cells |

### 3. Complete Conflict Ledger (12 Candidate-Resolved + `C49-01`; 2 Explicitly `OPEN`)

- **Candidate-resolved (`12` + `C49-01`):** `C28-01` (`PREP-0044`), `C28-02` (`PREP-0044`), `C28-03` (`ADR-015`), `C30-01` (`ADR-016`), `C45-01` (`ADR-025`, `T302` `Stream::fold`), `C45-02` (`ADR-025`, `T308` 11 `CORE_V3` §5 effects), `C46-01` (`ADR-025`, `MUTATION_SCHEMA_V1` §7 `m-<sha256>.json`), `C46-02` (`ADR-024`, `max_candidate_evaluations = 16`), `C47-01` (`ADR-023`, `policy: 2 / evidence: 3`), `C47-02` (`ADR-023`, `T315`/`T053` `POST_REVIEW` & `M05` independence), `C48-01` (`ADR-024`, 7-arm `r4`), `C48-02` (`ADR-024`, conjunctive 19-metric gate), plus non-semantic mirror cleanup `C49-01` (`ADR-025`). *(Historical `PREP-0017`/`0020`/`0023`/`0026`/`D12-01` also retain their candidate resolutions.)*
- **Explicitly `OPEN` (`2` genuine V3 language/std-library semantic choices — zero silent invention):**
  1. **`D12-02` (`T304`):** `std::math::clamp(x, lo, hi)` ordinary-mode invalid-range fault vs fuzz-only `WOLIO-CONTRACT-002` ([PREP-0027-final-audit-conflicts.md](../../.execution/blockers/PREP-0027-final-audit-conflicts.md)).
  2. **`C45-03` (`T306`):** `std::secret::to_bytes(Secret<String>) -> Secret<Bytes>` vs `CORE_V3` §3 and `IMPLEMENTATION_SPECIFICATION_V3` §3.2 9-module `std::*` inventory ([PREP-0045-runtime-boundary-conflicts.md](../../.execution/blockers/PREP-0045-runtime-boundary-conflicts.md)).

No live `Tnnn` status, `.execution/baseline-acceptance.md` record, or implementation
authorization is changed by this migration register.

---

## Session 12 Final Adversarial Audit & Draft Owner Review Package Addendum (PREP-0050, 2026-12-30)

[PREP-0050](../../.execution/reports/PREP-0050.md) independently re-verified the
78-task / 88-edge DAG (`0` cycles, `0` mismatches, `0` `UNALLOCATED` toolchain
tasks, `78/78` 12-element compliance), simulated all fourteen mandatory
adversarial threat scenarios (`A12R-01`–`A12R-14`), and assembled the 13-section
[Draft Owner Review Package](../../.execution/proposals/OWNER_REVIEW_PACKAGE_REV3.md).

In addition to inherited open V3 semantic conflicts `D12-02` (`T304`) and
`C45-03` (`T306`), Session 12 recorded three newly uncovered open items in
[PREP-0050-session12-adversarial-audit-conflicts.md](../../.execution/blockers/PREP-0050-session12-adversarial-audit-conflicts.md):

1. **`C50-01` (`OPEN` — `T312`):** Internal contradiction between `T312` line 55
   (`4096` attempts -> `unknown`; *"Sampling failure does not prove
   unsatisfiability"*) and line 80 expecting static `WOLIO-CONTRACT-001` on
   `x > 10 && x < 5` (`Open:` pointer added to `T312` without mutating either line).
2. **`C50-02` (`OPEN` — `T035`/`T032`/`T076`/`T078`/`T311`):** Underspecified
   mapping from `S9-01` invalid proof certificates and `S9-09`/`S9-10`
   `commit_unknown`/cleanup uncertainty onto `DIAGNOSTIC_SPEC`'s closed 20-token
   `reason` enum, plus explicit quantifier-free scoping for
   `wolio.verifier-receipt.v1` `non_vacuous_domain: "not_required"`.
3. **`C50-03` (`OPEN` — Governance):** Owner decision on normative adoption of
   the 12-principle Product Constitution draft (`PREP-0028`) and updating
   `.execution/baseline-acceptance.md` from Revision 2.1 pending to Revision 3.0.

Because these four technical conflicts, one governance item, and open owner
choices (license, 7-arm `r4` budget, `M07-F` tools, workload adapters) remain
unresolved, the Draft Owner Review Package is explicitly **NOT complete, NOT
frozen, and NOT implementation-ready**. Zero task IDs, crates, DAG edges, or
live `Tnnn` statuses changed.
