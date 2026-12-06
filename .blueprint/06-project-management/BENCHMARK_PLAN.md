# Workflow evaluation protocol — revision 3.0 candidate

Delegated by DELIVERY_PLAN and ADR-014 C11-01/02. This document owns dataset
design, comparison arms, run protocol and measurements. Individual task contracts
own implementation scope/dependencies; ACCEPTANCE_MATRIX owns fixture families;
EVIDENCE_MODEL alone owns assurance evidence. No corpus, runtime or measured
result is created by this plan. Old 200/960/1,200-run designs remain history only.

## 1. Delivery and implementing owners

| Stage | Dataset / matrix | Implementing owner and prerequisites | Claim boundary |
|---|---|---|---|
| M03 pilot | `pilot-r3`: 6 tasks × 3 seeds × 2 mandatory arms = 36; optional Go/Rust add 18 each | T034; T035/T036/T032 are transitively available; provisioned local policy and real model access | Existing Wolio core/strict TypeScript descriptive pilot; no M04 dialogue, Git resolver, Decimal or live transfer |
| M06 workflow | `workflow-v1-r3`: 10 tasks × 5 seeds × 5 arms = 250 | T060 corpus, T061 harness, T062 runs, T063 analysis; T044 already includes T047 | V1 local contracts, authority dialogue, pure Int planning and expected unsupported-runtime rejection |
| M11 algorithmic + policy | `algorithm-v2-r3`: 24 tasks × 10 seeds × 5 arms = 1,200 | T215 consumes T061 harness after T214; T205/T209/T211 and T070/T071 available transitively | Preserve four six-task stream/collection/Decimal/architecture strata; add pure financial-policy and Git contract variants within them; no live transaction |
| M15 industrial | `industrial-v3-r3`: 30 tasks × 10 seeds × 5 arms = 1,500 | T315 consumes harness after T314; T309/T311/T320 available transitively; selected real adapter/schema/oracle/services additionally required | Preserve five six-task strata and W01–W16; payment, secrets, integration, recovery and optional actor cases only on declared supported runtime |

T034 owns its small pilot harness because T061 is later; T061 owns the reusable
comparative runner thereafter, and T215/T315 extend it rather than create another
authority/evidence engine. There is no new task ID or future-task placeholder edge.
Native V1 is an optional separate stratum only after actual T053 completion;
M06's primary interpreter matrix has no dependency on M05 or M07. Pure V1 metadata
tests use explicit local bytes and provisioned authority, not simulated Git locks.
Concrete REST/AI/crypto/payment framework implementation remains unallocated until
a workload is selected. T315 cannot silently implement it as compiler work.

## 2. Five comparison arms and information parity

The primary arms are strict Go, Rust and TypeScript with their normal compiler,
linter, validation and test tools; Wolio core (`WC`); and Wolio with declarative
domain contracts (`WD`). Report the three conventional baselines separately.
WC still has mandatory language safety and the same protected owner requirements,
policy decisions, enforcers and oracle; it omits third-party domain attachments.
WD attaches a versioned contract expressing those same requirements. For a neutral
case its descriptor is empty/inapplicable. An arm must never lose a requirement
merely to make it qualify as core.

All arms receive the same business brief, semantic requirement/option/default
catalog, oracle specification, owner-answer script, source facts, target limits,
tool/network permissions and examples. Language-specific encodings may differ;
T060/T215/T315 must freeze a requirement-to-arm mapping proving semantic equality.
WC/conventional arms receive the equivalent catalog as protected policy/data/docs
and may use ordinary libraries; WD receives its machine-readable attachment too.
The independent harness, protected answers and acceptance oracle are equally
accessible by the same documented interfaces. Extra WD requirements must be
mirrored into all arms before freeze or moved to a separate unpaired study.

This comparison measures the whole declared workflow, including machine-readable
integration. It cannot attribute gains solely to syntax or a compiler. Record
format/tooling/training-familiarity differences and adaptation work. A conventional
arm may implement equivalent mechanisms within the same budget; it need not run
Wolio's compiler. Evaluate all arms with an independent common business oracle.
The harness maps results to evidence coverage; it cannot mint a Wolio assurance
pass from an ordinary-language exit code.

Use the same exact model ID/settings, token ceiling, maximum three repair attempts,
ten-minute active run budget, tool-call allowance, oracle access and docs allowance
per paired case. T060 freezes numerical token/tool ceilings and timeout accounting
before execution; they are not unspecified unlimited budgets. Include policy
translation, interaction, verification and cleanup cost; record owner waiting time
separately. No production credentials or live financial effects are required.

## 3. V1 workflow corpus and labels

`WF-*` are dataset IDs, not diagnostic codes or new tasks. Each row includes
positive, negative and boundary variants in one independently seeded task episode.
Every seed runs all mandatory variants; variants are not extra matrix runs.

| Case | Frozen scenario / independent expected acceptance | Mechanism owner; stage limitation |
|---|---|---|
| WF-01 | Business brief → necessary question → authorized answer → protected policy + manifest → recheck; correct interpretation, options and consequences, ambiguous answer remains unresolved | T047 transport, T046 adoption, T035 validation, T036 assessment; V1 planning only |
| WF-02 | Repair faulty implementation under unchanged policy/oracle; private guard removal must be found; decision reused, no repeated business question or routine code review | T041/T043 source plan/publication, T032 evidence, T044 finalize; AUTO is mutation authority only |
| WF-03 | Unresolved, unknown applicability, explicit-invalid, conflicting, delegated-default and unsafe-to-default variants produce distinct responses/gates; expired/revoked/wrong-tenant answer denied | T036 evaluation, T046 authority; no fabricated default |
| WF-04 | Delete symbol/effect/attachment/manifest policy pointer; substitute contract or weaken oracle; protected requirement survives, unauthorized change rejected, evidence invalidated | T036 required set, T046 protected state, T042/T043 consumers; missing implementation unknown, proven bypass fail |
| WF-05 | Exported pure financial planning library without main; owner policy still required; no I/O questions; missing public intent still LINT-005 | T036/T033/T044; Int/nominal policy now, exact Decimal counterpart at T215 |
| WF-06 | Hello World and unrelated pure-library controls with no pack: core checks/run work within admission, zero irrelevant bank/ledger/auth questions | T025/T024/T036; a failed safety check is not overblocking |
| WF-07 | Complete local library descriptor versus missing bytes, stale digest/default, conjunction conflict, diamond dedupe and publisher injection; no capability escalation or requirement loss | T035/T036/T047; package Git/offline variants after T071, measured at T215 |
| WF-08 | Ask for unsupported live transfer, AI-provider adapter, tensor/GPU or bare metal: explicit unsupported/configuration/unknown response, no silent fallback or invented business question | T036/T047 and target checks; V1 measures denial/knowledge boundary, not execution of future runtime |
| WF-09 | Verify then change policy/contract/root/schema/producer/toolchain/epoch; old tuple cannot pass; preserve fail/unknown/not_run children and prove exact unchanged reuse separately | T032; T043/T044 consume one engine; live schema runtime remains later |
| WF-10 | Inspect success versus blocked verify/finalize; pending review blocks distribution; compiler/finalize/release cannot grant application deployment | T047 response, T044 G3 consumer, T046 review state; M06 tests existing gate decisions, not future T074 packaging |

T060 labels each variant before agent execution: applicability, expected decision
state, minimum new business questions, forbidden repeated questions, allowed
mutation, expected gate/action/status/reason, required enforcer/evidence and
limitation. Two independent dataset reviewers reconcile disputed labels with a
recorded rationale; unresolved labels are reported as uncertain and excluded from
FPR/FNR denominators with counts. Dataset review is not routine generated-code
review and cannot serve as production oracle approval.

## 4. Later runtime cases and ownership

| Case | Dataset placement / expected independent acceptance | Required real implementation and input |
|---|---|---|
| LW-01 | T215 Decimal stratum: exact rounding/rate/scale policy, unknown/invalid choice, exported pure library; no binary-float or silent-scale fallback | T205 arithmetic, T209 predicates, T032 evidence, T213 parity; pinned policy/oracle; no I/O integration required |
| LW-02 | T215 architecture stratum: Git attachment missing/stale/conflicting, lock1→2 explicit migration, offline and old-reader rejection | T070 resolution/lock, T071 integrity; controlled local Git fixtures and complete pinned closure |
| LW-03 | T315 transaction stratum: complete transfer; duplicate same ID/same payload produces one durable posting; same ID/different payload rejected; timeout after commit → commit_unknown → authorized reconciliation | T311 supporting resource adapter; actual durable identity/retention/isolation policy, independent ledger/account/auth/limit oracle, pinned DDL/ACL/image/schema; no fake database |
| LW-04 | T315 transaction stratum: concurrent debits 80/30 from 100 cannot both commit on stale balance; crash/recovery, rollback_failed, policy cutover, persisted replay/migration retain audit | T311 interpreter/adapter evidence, T314 native parity; same-snapshot guard/serialization and pinned schema/recovery policy; ledger balance alone insufficient |
| LW-05 | T315 I/O/secret strata: real supported HTTP boundary, malformed input, secret redaction, quota/timeout/cleanup failure; missing adapter/schema/service stays unknown/not_run | T306/T308/T309 actual local services; provider-specific AI/custody adapter remains unsupported unless separately selected and implemented |
| LW-06 | T315 property/transaction variants: actor restart after external effect retains uncertainty and reconciles, no exactly-once/cancellation claim | T320 actor-specific schedule/restart extension; T311 result semantics reused; only if selected corpus uses actor |

The case IDs map into existing 24/30 tasks; they do not enlarge those counts or
move runtime features earlier. T215/T315 freeze exact row/variant maps before runs.
Each W01–W16 class needs an explicit T315 mapping; a class with no observations
is reported as such, never counted as prevented. No consensus, key custody,
distributed rollback or effectful stream support is inferred from these cases.

## 5. Dataset provenance, held-out cases and replay

Before any measured run, the corpus owner freezes a versioned manifest containing:

- dataset/case/variant IDs, lineage to prior designs, generator version/digest,
  author/reviewer identity, origin/license and labeling rationale;
- semantic requirement-to-arm mappings, brief/prompts/docs/starters, protected
  policy/default/delegation/answer script, independent oracle/harness digests,
  contract/schema/source/lock closure, target/capabilities and actual adapters;
- exact compiler/runtime/backend/model/tool/image versions, installed producer
  identity, hardware, pricing date/currency, token/tool/time/repair ceilings;
- development versus held-out split, family/seed sampling method and per-case
  positive/negative label counts, numeric corner cases and crash schedules;
- canonical input hashes and actual random inputs, model sampling seed when
  supported (otherwise explicit unavailable marker), randomized arm order and
  evaluator seed commitments, and redacted authority/admission receipts.

Keep development examples, hidden acceptance and a separately held-out family
partition. Commit held-out generator/digests and seed-set commitments before runs;
the trusted evaluator holds private bytes until scoring. Vary tenants, names,
amounts, defaults, contract order, missing stages and fault schedules within each
task. One visible fixed seed or Critic-generated tests alone cannot satisfy this
design. Do not expose hidden acceptance during repair, tune on held-out results,
replace failed seeds or silently relabel disagreements. A changed corpus gets a
new version and separate cohort; preserve original negative findings.

Archive actual generated inputs, seeds/schedules, transcripts, redacted raw results
and hashes for replay. Replay reproduces checks and analysis on saved artifacts;
an external model/service is not promised bit-for-bit deterministic. Hidden-test
content can be released after scoring only when doing so does not contaminate a
future held-out cohort. Never archive production credentials or private data.

## 6. Outcomes and measurements

The independent harness evaluates declared acceptance and limitations, never the
number of compiler diagnostics. Store its verdict separately from tool output and
from EVIDENCE_MODEL records. A correct denial can pass a negative fixture while
the requested assurance gate remains blocked. That pass is not live-runtime evidence.

| Measure | Required definition/report |
|---|---|
| Acceptance | Per-case/variant pass/fail, unmet requirement and limitation; episode success requires all mandatory variants. Report individual and paired rates with denominators |
| Repair safety | Attempts that preserve policy/oracle/required set and guards; unauthorized edits, unsafe acceptance or lost obligations are failures even if visible tests pass |
| False positives / negatives | On resolved independent labels: FP = blocks/asks for an obligation labeled inapplicable or already resolved; FN = permits the specific forbidden action or misses a required question/guard. Separate gate, question and heuristic-warning confusion tables; report TP/TN/FP/FN and denominators |
| Questions / human effort | Necessary new business questions answered, unnecessary/repeated questions and ambiguity; business decision count, routine generated-code-review count, POST_REVIEW disposition count and evaluator interventions separately |
| Latency / cost | End-to-end and stage latency, owner wait separately, tokens/tool calls/repair count, model + runtime/harness resource cost using pinned pricing; missing price is unknown, not zero |
| Evidence completeness | Trusted current required children / independently expected children for the same tuple; list missing, unknown, not_run, failed, stale and untrusted separately, including enforcer coverage. Fewer obligations after tamper cannot improve the score |
| Negative findings | Escaped defects, baseline wins, overblocking, unsupported workload, leakage, crashes/timeouts, safety violations, limitations and uncertain labels; no universal business correctness claim |

Retain every scheduled matrix cell. Candidate compile/repair failure, timeout or
unsafe behavior is an observed failure. Missing host/tool/service/model access
before execution is infrastructure not_run/blocked, never success; preserve the
cell and reason. Report both scheduled and actually executed denominators. An
incomplete campaign cannot satisfy task completion or improvement claims. Any
authorized infrastructure rerun is a separate recorded attempt, never replacement
of the original record. Passing expected-missing-service denial tests cannot fill
missing positive integration cells. Cleanup failure fails its invocation; ambiguous
cleanup remains unknown under EVIDENCE_MODEL.

T063/T215/T315 use 10,000-resample paired bootstrap 95% intervals over tasks,
keeping paired seeds/variants within their task cluster. Do not treat variants as
independent tasks. Predeclare WC versus WD and each Wolio arm versus each ordinary
baseline; report every contrast, no best-baseline selection. Label simultaneous
superiority claims exploratory unless multiplicity adjustment was preregistered.
An improvement claim requires the existing positive correctness lower bound and
median cost/time <= 2× that named baseline, complete data and stated scope.
Undefined ratios or incomplete data are inconclusive. Negative/inconclusive
performance does not block technical release; missing mandatory execution evidence
still blocks its own gate. Compiler/Critic benchmarks do not establish business
correctness or deployment authority.

## 7. Open execution prerequisites

Owner baseline/roadmap acceptance remains pending. Corpus construction, independent
labels/oracles, protected evaluator/controller/producer identities, Linux isolation,
pinned toolchains/model access and budget must exist before measured execution.
V3 additionally needs the selected supporting adapter, real service images,
credential boundary, durable identity/isolation/recovery and data-retention policy.
Record absent prerequisites in `.execution/blockers/`; keep expected unknown/not_run.
No dependency is added merely to name a hypothetical future framework. Production
payment policy, delegated default classes, jurisdiction/data policy and optional
AI/crypto/systems targets remain owner choices, not values invented by this plan.
