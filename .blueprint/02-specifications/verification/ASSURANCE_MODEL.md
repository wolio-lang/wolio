# Wolio Assurance Model — Session 3 candidate

2026-12-10. Normative **design rules within the revision-3.0 documentation
candidate**, under [ADR-016](../../01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md).
This specifies claim meaning, not installed verification support or owner baseline
acceptance. [EVIDENCE_MODEL](EVIDENCE_MODEL.md) retains evidence encoding,
producer admission, invalidation and aggregation ownership. This document owns
the assurance ladder, formal assessment vocabulary and formal admission criteria.

## 1. Assurance is a vector of scoped obligations

Levels A01–A10 distinguish methods, not a total ordering of product correctness.
A08 does not subsume A03 or A10; proving a pure function cannot discharge a
database obligation. An assurance profile is the conjunction of the methods and
coverage required for each anchored obligation, not a maximum achieved number.
No score, AI confidence, count of passing tests or stronger unrelated proof can
compensate for an unmet required child. Existing protected requirements survive
symbol/manifest/test removal. Only authorized requirement revision can retire one.

Each claim MUST name obligation/revision, enforcer, method, scope, trusted base,
input snapshot and admitted evidence. Scope includes domain, language/mode,
target, tenant/root/claim, bounds, assumptions and exclusions where applicable.
An enforcer may be a static rejection mechanism, proof verifier, runtime guard or
production service; its identity and actual coverage must be explicit. Naming a
tool or labeling a file `verified` is insufficient.

## 2. Ten separate assurance levels

All gate entries below mean **may satisfy only that required child** after trusted
admission, current input/authority binding and complete coverage. None alone opens
G4 release or G5 deployment. Required unavailable checks have execution `not_run`,
adequacy `unknown` and gate ineligible; absent prerequisites can additionally make
the assessment `blocked`. These are design outcomes, not existing wire fields.

| Level / obligations handled | Cannot establish | Method | Trusted base (additional to shared base below) | Required evidence | Tool unavailable | Gate eligibility |
|---|---|---|---|---|---|---|
| A01 Parsing / well-formedness: token, grammar, declaration and contract shape | Type safety, behavior, intent, transition legality | Pinned lexer/parser and well-formedness checks (`static`) | Grammar, parser and diagnostic rules/implementation | Exact source/grammar/tool snapshot, accepted/rejected constructs and diagnostics | not_run; unknown adequacy | Syntax child only; never behavioral acceptance |
| A02 Type/refinement/error/effect/capability safety: nominal membership, constant refinement, exhaustive errors and conservative transitive sets | Dynamic refinement truth without checks; relational business correctness; cross-record ledger balance | Static type/set analysis; dynamic refinement handed to A03 | CORE version, type/refinement rules, resolver/analyzer and capability configuration | Typed declarations/graph, boundary coverage, rule/tool versions, static results and A03 dependencies | not_run; unknown adequacy | Covered static children only; runtime or external children remain required |
| A03 Mandatory runtime guard: dynamic nominal construction, checked arithmetic, resource/capability boundaries in supported modes | All executions succeed, liveness, external atomicity, optional requires/ensures in production | Installed fail-closed checks (`runtime_guard`) before the protected transition/effect | Runtime, guard placement, backend preservation, broker/adapter where invoked | Guard/artifact/config identity, all-path installation evidence, rejection/fault fixtures, mode/target and active deployment binding when claimed | not_run if install/check not executed; unknown coverage | runtime_enforced for named guarded paths only; cannot replace required proof or A10 |
| A04 Property testing / adversarial fuzzing: sampled input-output relations, errors, boundaries and independent expectations | Universal proof, unsampled schedules or production enforcement | `test` / `property_fuzz`, pinned generators, independent oracles, shrink/replay | Harness, generator/PRNG, interpreter/runtime, oracle lineage and assertions | Actual inputs/seeds/budgets, attempted/valid/rejected/completed counts, expectations, trace/counterexample and cleanup | not_run; unknown adequacy; zero valid samples is unknown | tested may satisfy empirical children only, never a proof requirement |
| A05 Bounded exhaustive checking: all values or executions in an explicit finite domain/bound | Unbounded domain/time/queues or omitted schedules; abstraction adequacy | Complete enumeration or bounded symbolic exploration with checked coverage | Domain encoding, explorer/solver, coverage/completion checker and execution/model semantics | Exact bound/domain/initial states, exhaustive completion record, assumptions and counterexamples; cutoff distinguished from completion | not_run; timeout/partial coverage unknown | tested for executable enumeration or model_checked for explicit model; bounded child only; no automatic proven promotion |
| A06 Model checking state / actor / transaction: reachability, invariants, temporal properties within a defined model | Correct model-to-production correspondence, unmodeled failures, database isolation, infinite-state completeness from finite exploration | Transition-system exploration, temporal checking; explicit abstraction/fairness | Model/property semantics, abstraction mapping, checker, reductions and fairness rules | Initial/transition relation, state/schedule/failure bounds, model/property digests, completion/counterexample/lasso, reduction justification | not_run; timeout/unsupported theory/state explosion unknown | model_checked for exact model and completeness scope; live actor/adapter children remain separate |
| A07 Deductive proof with proof obligations: relational arithmetic, preservation, frames and termination when formally specified | Correctness of unstated premises, policy intent or unmodeled external service | VC generation and checked derivation under named logic/semantics; solver generation alone is insufficient | Semantic encoding, VC generator, approved proof verifier; solver included if its decision is trusted without independently checked certificate | Obligation/dependency graph, assumptions, VCs/derivation, exact semantics and verifier outcome; total correctness includes termination | not_run if no verifier; solver unknown/timeout is unknown | proven only for a fully checked derivation with discharged or explicit admissible premises; raw solver success is unknown for proof admission |
| A08 Proof-certificate verification by trusted kernel: replay a derivation for the exact A07 theorem or another stated formal obligation | Correct spec/encoding, every translator, OS/hardware or external premises | Independent proof-object checking by pinned minimal kernel with exact theorem comparison | Kernel logic/rules, implementation/runtime and theorem/semantics binding; generator/prover excluded only when all their output is checked | Digest-addressed certificate, theorem and premise closure, kernel/config digest, actual replay receipt and binding checks | not_run without kernel; malformed/invalid certificate rejected, adequacy unknown unless separate counterexample | proven for checked theorem only; certificate presence/signature alone never satisfies a child |
| A09 Translation validation or verified lowering: preservation of declared source-to-target observations | Compiler flag/IR shape as equivalence; machine code behavior beyond checked boundary; application policy | Per-artifact relational validation, or checked compiler-correctness theorem instantiated for exact pass/config/artifacts | Source/IR/target semantics, validator/kernel, linking/runtime/ABI assumptions and any unchecked downstream compiler | Exact before/after digests, observable relation, pass/config chain, assumptions and validation/proof receipts for every claimed lowering boundary | not_run; unsupported instructions/semantics/timeouts unknown | proven only with admitted formal derivation; tested differential parity cannot satisfy translation-proof child |
| A10 External adapter / database / oracle enforcement: installed ledger/authorization/transaction constraints over real effect paths | Universal external correctness from schema/test/pure proof; distributed rollback or exactly-once from actor restart | Named fail-closed production constraint/guard plus independent expectations and real isolated integration checks | Adapter, service/database engine/version, DDL/ACL/isolation/commit paths, oracle, deployment config and operator controls | Enforcer installation/path coverage, concurrent/retry/recovery/commit_unknown traces, real service/schema/config digests, independent assertions and current environment binding | not_run for unexecuted integration/inspection; missing enforcer/oracle unknown; affected deployment blocked | runtime_enforced plus tested children where required; all must match actual environment; G5 additionally requires operator authority |

Shared TCB: protected policy/requirement and oracle provenance, installed producer
allowlist, collector/aggregator/release controller, identity/keys/clock, host/OS,
artifact/hash implementation and relevant hardware. Each record lists the subset
actually relied on. A signature authenticates origin/binding under key assumptions;
it does not prove truth. A second AI model is not automatically independent.

Model-checker success may cover an entire finite model but remains `model_checked`
for that model; a universal source claim needs a checked correspondence argument
and the required proof admission. For liveness, record fairness, progress and
infinite-trace treatment; finite trace absence is not a liveness proof.

## 3. Formal assessment statuses

These statuses describe obligation assessments, not the existing evidence `status`
enum. Keep execution result, assessment, applicability, authority and gate separate.
An obligation can require several assessment records (for example runtime guard,
empirical tests and a proof); never reduce the vector to a single strongest label.

| Status | Exact meaning / prerequisites | Gate consequence |
|---|---|---|
| proven | Approved verifier checked a derivation of the exact obligation under pinned semantics, assumptions, domain and snapshot; A07/A08/A09 admission applies | May satisfy only a matching proof child; conditional assumptions cannot disappear |
| disproven | Valid in-scope counterexample or checked refutation of the actual obligation, independently admitted | Blocks matching required child; preserve trace and scope |
| tested | Actual test/fuzz/executable exhaustive cases met pinned expectations; nonempty required coverage and actual results retained | Empirical child only; never proof |
| runtime_enforced | Required fail-closed guard/constraint is installed and its applicable path/mode/environment coverage established | Guard child only, conditional on continued installation and trust |
| model_checked | Named property checked over exact model, abstraction, bounds/fairness and completed exploration or declared complete algorithm | Model child only; no silent promotion to source/unbounded proof |
| unknown | Insufficient semantics/oracle/coverage, solver unknown/timeout, unresolved assumption or conflicting admitted results | Required child blocks; uncertainty is retained |
| not_run | Required examination did not execute, including unavailable tool, unrequested integration or rejected admission | Required child blocks; no invented result |
| blocked | Assessment/action cannot proceed because a named prerequisite, authority, safety condition or required child is unmet | Ineligible; retain causal child statuses, rather than replacing them |
| not_applicable | Trusted applicability derivation establishes exclusion for exact protected scope, with reason and derivation | No positive evidence; omit child only via authorized required-set derivation |

An invalid proof certificate is a failed **certificate-validation** child, not
`disproven` for the theorem. A solver SAT model becomes `disproven` only after its
counterexample is validated against the obligation's semantics; a spurious
abstraction trace leaves concrete adequacy `unknown`. Test assertion failure
disproves the tested property only when oracle, inputs and failure are validated;
infrastructure/cleanup failure does not refute a business theorem but blocks the
run. Apparent positive and negative evidence for the same exact scope is a trust
or semantics conflict: block, retain both, investigate; never prefer the positive.

No in-place transition from failed/unknown to success is allowed. A new checked
run creates a separate immutable record; obsolete/stale results retain history.
Termination is separate from partial correctness, and proof under contradictory
or unreachable preconditions is not evidence of meaningful valid-input coverage.
Record assumption consistency/witness checks; undecidable consistency stays unknown
where required. Runtime faults cannot be modeled away as successful returns.

## 4. Obligation and artifact admission design

The following is a **logical design contract**, not a JSON/wire schema or a new
source syntax. Each record needs these bound, immutable references and facts:

| Record | Required content |
|---|---|
| Obligation | Stable protected requirement/revision and obligation identity; source/graph/root bindings; precise proposition and semantics revision; scope/domain/quantifiers; mode/target; assumptions/dependencies; required methods/coverage/gates; enforcer; explicit exclusions |
| Formal examination input | Exact obligation/formula/VC digest, source/IR/model/target correspondence, language/numeric/fault/termination semantics, all axioms/lemmas and premise closure, bounds/fairness, prover/checker/kernel/config identities, budgets and normalized EVIDENCE_MODEL input tuple |
| Proof artifact | Theorem and assumption digests; logic/format revision; derivation or certificate bytes/ref/digest; dependency DAG; producer/tool origin; source-to-formula/VC provenance and exact input snapshot; intended verifier identity |
| Examination result | Actual installed verifier invocation receipt, completed/partial outcome, checked theorem identity, assessment status, counterexample/replay or certificate receipt, coverage and limitations; no generator-authored pass |
| Claim assessment | Complete required-set digest, all evidence and formal results, trusted base and soundness boundary, applicability/exclusion derivations, current authority/expiry/revocation, invalidation lineage and gate reasons |

Admission sequence: resolve protected obligation and current inputs; validate
semantics/method/format support and producer identity; validate bounded artifact
encoding/references; execute the approved verifier under host admission; compare
the actual checked proposition and full premise closure with the required
obligation; validate source/model/IR correspondence and all assumption dependencies;
collect immutable results; then aggregate against the complete protected required
set. Every step can reject, remain unknown or not_run. Self-reported solver stdout,
certificate filename or hash cannot bypass a step.

An assumed external service property needs its own A10 evidence or stays an
explicit conditional premise. Circular lemma/assumption dependencies cannot
discharge themselves. Proof generation may be untrusted; certificate checking
does not remove the VC generator or source-to-formula translation from the TCB
unless those are independently verified. Kernel acceptance proves a formal
judgment, not that the judgment captures the business requirement.

Minimal semantic admission boundaries (full category semantics are Session 4):

- Pure function: fixed input domain and evaluation/fault rules; pre/post relation,
  numeric overflow/rounding semantics and termination when totality is claimed.
- State/resource: initial and next-state relation, legal transitions, frame,
  ownership/lifetime and observable error/fault outcomes.
- Transaction/actor: commit/rollback/commit_unknown, isolation, durable identity,
  schedule/mailbox/failure/restart rules, fairness and recovery observations.
- External system: environment assumptions and authenticated adapter/service
  mapping, real all-path enforcer coverage and independent behavioral oracle.

Absent such semantics, a formal assertion is a proposal with unknown adequacy,
not an admitted proof. This session introduces no universal theorem, SMT encoding,
new production optional-clause guard or guarantee of transition legality.

## 4A. Semantic obligation categories

The thirteen categories, their semantic relations, checked-IR representation,
static/runtime/adapter boundaries, and invalidation rules are defined by
[SEMANTIC_OBLIGATION_MODEL](../SEMANTIC_OBLIGATION_MODEL.md). The assurance
ladder applies per category and per required child; no category is discharged by
a stronger-looking result from another category. In particular, pure/refinement
proof does not discharge state, transaction, actor, temporal, external-system,
or business-policy obligations.

## 5. Machine gate and soundness rules

For each G1–G5 role derive required children from protected policy and actual scope.
Each child has a required method, predicate/coverage, current input binding and
authority. Eligibility is a conjunction: every required applicable child must
have a method-compatible admitted successful result, all premises/production
enforcers must be current, and authority must be valid. An exclusion needs the
trusted `not_applicable` derivation. A proven pure child plus unknown ledger
child yields an ineligible financial claim. Required missing/not_run/unknown or
blocked child prevents eligibility. Valid refutation/failed checks block it too.
No human code review, business approval, compiler exit 0 or AI Critic can waive
the conjunction. Failure of a negative-control fixture is not a successful
production case; a passing rejection fixture proves only that rejection behavior.

G1 checks prerequisites before effects, not future test/proof results. G2 source
acceptance and G3 claim/finalize consume post-run evidence; G4 additionally checks
distribution/artifacts/business disposition; G5 additionally checks real target
environment/operational controls and operator authority. Receipt lookup never
executes or refreshes evidence. Guard removal, authority revocation, model/domain/
axiom/kernel/VC-generator/compiler/runtime/adapter/database/config change invalidates
dependent claims; exact-closure reuse needs a trusted attestation, not a timestamp.

Soundness is conditional on the named logic, semantic adequacy, assumption closure,
correct checker/TCB and environment mapping. Solver incompleteness, timeouts and
state explosion are unknown outcomes, not disproof or success. OS/key/kernel
compromise, unsound axioms and unchecked translations remain explicit trust risks;
aggregation does not recursively prove its own TCB. Neither universal absence of
defects nor business correctness outside the scoped proposition is claimed.

## 6. Claim language and prohibited substitutions

Public and machine-readable claims MUST carry the seven mandatory dimensions
from §1, plus result/limitations. An unqualified “verified”, “formally verified”,
“proved safe”, “certified” or equivalent translated wording is rejected. Existing
command `verify` and opaque type `VerifiedWolioIr` are retained API names, not
universal assurance labels; reports must explain their scoped method and result.

Acceptable wording: “Checked IR structure for obligation O/revision R with
verifier I using static rules S, scope Q, trusted base T, snapshot H and evidence
E; no semantic-preservation claim.” A proof claim additionally names the theorem,
logic/semantics, assumptions and actual trusted verifier receipt. These letters
are explanatory placeholders, not invented execution records.

The following substitutions are forbidden:

- Fuzzing/test success for deductive proof or kernel-checked certificate.
- Schema validity for behavioral correctness, or AI Critic for a universal oracle.
- Compiler exit code for release/deployment authority.
- Pure function proof for database behavior or adapter enforcement.
- Refinement/enum membership for cross-record ledger invariants or legal transitions.
- Structural LLVM/Wolio IR checks or differential tests for translation proof.

## 7. Compatibility and implementation boundary

Legacy evidence methods remain `static`, `runtime_guard`, `test`, `property_fuzz`,
`review`; evidence statuses remain `pass`, `fail`, `not_run`, `unknown` in schema 2.
Assessment vocabulary above is distinct: no `proven` in legacy status, no new
proof method disguised as `static`/`review`, and no `not_applicable` pass. Existing
input-group `not_applicable` and policy applicability retain their own meanings.
Legacy static pass remains a scoped rule check, never automatically `proven`.
Guard/test results support their corresponding assessment only with full coverage
and provenance, not by renaming a status. Unknown scope/coverage stays unknown.

A05–A09 formal methods/artifacts have no admitted encoding in current schema-2
records, closed schema-1 evidence requirements or profile-4 messages. Required
formal claims therefore remain unsupported/not_run with unknown adequacy and
ineligible gates today. The logical model is not a transport extension. Before
implementation, a coordinated versioned evidence/input/CLI/protocol negotiation
amendment must specify exact method IDs, formats, canonical hashing, migration,
limits, diagnostic behavior, installed producer support and old-consumer rejection.
Do not choose a new version number, silently drop a requirement or invent keys.
No proof task, solver dependency, kernel or new feature string is allocated here.

T032 remains the existing evidence engine, T050 structural IR, T053 differential
parity and T312 property fuzzing. Session 4 owns detailed semantic categories;
later coordinated roadmap/contracts must allocate formal support before it can
open any real gate. Existing C28-01/02 and D12-02 conflicts remain open per the
execution blocker register. This model limits claims; it does not silently settle
the disputed transition, reserved-word or clamp semantics.

## 8. Session 7 runtime, financial, and external-world claim limits (ADR-021)

*(Note: `PREP-0039`/`PREP-0044` allocated optional formal support to `T075`–`T079`
and resolved `C28-01`/`C28-02` at candidate level; `D12-02` and `C45-01`–`03`
remain open.)*

Per [ADR-021](../../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md)
and [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md):

- **Cross-plane non-substitution:** Plane 1 static/formal results (`A01`, `A02`,
  `A05`–`A09`, including `T077` bounded actor/transaction model checks and `T078`
  pure deductive proofs) never discharge Plane 2 mandatory runtime enforcement
  (`A03`: host admission, quotas, dynamic `try_from`/WIT decode guards, handle
  fencing, monotonic supervision windows, `finally` cleanup) or Plane 3 external
  enforcement (`A10`: real database isolation, all-path ledger constraints, durable
  operation identity, session fencing, schema-versioned migration, reconciliation).
- **Prohibited universal financial claims:** Unqualified claims of ledger balance,
  `exactly-once`, payment success, rollback of external effects, universal currency
  policy, or automatic reconciliation are invalid under §6 and rejected. An
  admissible financial claim must name all seven §1 claim dimensions plus all six
  financial pillars (`policy`, `adapter`, `durable identity`, `retention rule`,
  `isolation rule`, `independent oracle`), or remain `unknown`/`not_run`/`blocked`.

## 9. Session 9 coordinated formal wire serialization and status ceiling (ADR-023)

[ADR-023](../../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
and [EVIDENCE_AND_RELEASE_ACCEPTANCE](EVIDENCE_AND_RELEASE_ACCEPTANCE.md) fulfill
the §7 prerequisite for a coordinated versioned wire amendment:

- **Closed leaf DTOs (`crates/wolio-diagnostics`):** `wolio.checked-ir.v1`,
  `wolio.spo.v1`, `wolio.assurance-artifact.v1`, `wolio.verifier-receipt.v1`,
  `wolio.evidence-envelope.v3`, and `wolio.release-gate-receipt.v1` serialize
  `A01`–`A10` levels and the nine §3 assessment statuses under negotiated
  `evidence: 3` (`policy: 2, contract: 2, evaluator: 2`, features
  `"evidence-envelope-v3"` and `"formal-assurance-v1"`), while keeping `evidence: 2`
  (`policy: 1, contract: 1, evaluator: 1`) untouched (`S3-13`).
- **Non-promotion status ceiling:** In `wolio.evidence-envelope.v3`, `A01`/`A02`
  static checks and `attributed_review` set `status.static_check = "checked"` and
  `status.assessment = null` (never `"proven"`); `A03` caps at `"runtime_enforced"`;
  `A04` caps at `"tested"`; `A05` caps at `"tested"` or `"model_checked"`; `A06`
  caps at `"model_checked"`; only `A07`/`A08`/`A09` carrying a matching isolated
  `T076` `wolio.verifier-receipt.v1` may emit `"proven"`. Corrupt/unreplayable
  certificates fail certificate validation while leaving theorem adequacy `"unknown"`
  (`S3-08`, `S9-01`). Pinned proof-kernel/solver/validator binary selection and
  soundness arguments for `T076`–`T079` remain explicit readiness prerequisites.
