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
