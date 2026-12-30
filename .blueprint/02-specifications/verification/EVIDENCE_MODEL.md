`.blueprint/02-specifications/verification/EVIDENCE_MODEL.md`
# Verification evidence and diagnostic registry V1–V3

Session 3 candidate design: [ASSURANCE_MODEL](ASSURANCE_MODEL.md), under
[ADR-016](../../01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md),
owns the assurance ladder and logical formal assessment vocabulary. The execution
methods/statuses below retain their wire meaning; they are not the assessment enum.

Each obligation records `id`, `symbol`, `clause`, `source_hash`, `tool_version`,
`method`, `status`, and related diagnostic/test IDs. Methods are `static`,
`runtime_guard`, `test`, `property_fuzz`, or `review`. Status is
`pass`, `fail`, `not_run`, or `unknown`. A runtime guard installed successfully
is reported as `runtime_guard`, never as universal static proof that all
executions pass. Test success applies only to recorded inputs. Review cannot
replace a failed language check. Reports preserve this distinction in JSON and
human output.

## Assurance record contract (Session 2 amendment)

Every required record also identifies obligation scope, enforcer, normalized
project snapshot, dependency closure, policy/oracle identity, toolchain, adapter,
and input set. The owner policy/oracle is a protected input, not an implementation
artifact. An agent cannot rewrite or weaken it to make a candidate pass; a change
creates a new input and invalidates affected records. Critic evidence covers only
its stated property and provenance. Structural schema validity is not a behavioral
business oracle.

Trusted components are explicit: compiler and semantic verifier for static
obligations; runtime for mandatory guards and execution faults; schema/WASI/
database/network adapters for their declared boundary; backend/code generator for
the verified representation and observable behavior; and the owner-controlled
policy/oracle source for business expectations. An IR shape check alone does not
prove that compiler or backend transformations preserve behavior.

Acceptance is keyed to the full applicable tuple `(source, dependency closure,
manifest, lockfile, policy/oracle, schema/adapter, toolchain/runtime/backend,
test/fuzz inputs, normalized snapshot)`. Any changed, missing, stale, or unknown
member invalidates dependent evidence; old evidence is never a pass for a new
tuple. A declaration or test existing in source does not show that its check ran.

`check` runs syntax, resolution, types, contract well-formedness, errors,
effects, and dependencies. `test` runs source tests with arithmetic/refinement boundary checks enabled.
Optional requires/ensures run only in adversarial fuzz mode; ordinary tests do
not evaluate them or record them as passed.
`verify` combines `check`, `test`, analyzer rules, and profile evidence gates,
binding results to the exact source, manifest, lockfile, compiler, and policy
hashes. Missing required evidence fails finalization. Unsupported checks are
`not_run`, never silently `pass`. Changed inputs invalidate evidence.

Diagnostics retain [DIAGNOSTIC_SPEC.md](DIAGNOSTIC_SPEC.md)'s shape, with
optional `obligation`, `related`, `evidence`, `snapshot`, and `root_cause` fields.
New emitters require root_cause for the codes specified in DIAGNOSTIC_SPEC §8. Source
spans are zero-based UTF-8 byte offsets, `start` inclusive / `end` exclusive;
paths are normalized relative to project root. `target` is `null` before
identity assignment (`M01` and standalone file checks). Sort by
`(path, start, code, target)`. Version 1 readers ignore unknown optional fields;
changed field meaning requires a major schema revision. No source secrets or
full runtime values may appear in diagnostics.

## Financial obligation evidence (Session 3 amendment)

Financial records add a scoped `financial` object when applicable. It names the
currency/policy identity, policy scale and rounding mode, conversion-rate
provenance, ledger invariant, production enforcer, transaction adapter scope, and
operation identity/retention rule. A per-value refinement or property-fuzz result
cannot stand in for a cross-record ledger enforcer. Missing enforcer, policy,
conversion provenance, or required valid cases is `unknown` and blocks the gate.

Transaction adapters classify each attempt as exactly one of
`rejected_before_commit`, `rolled_back`, `rollback_failed`, `committed`, or
`commit_unknown`. A client timeout after a commit attempt records
`commit_unknown` until reconciliation evidence resolves the durable state; it is
not converted to a payment failure. Rollback failure is `fail` or `unknown`
according to whether the adapter established the resulting state, never `pass`.
Retries bind to the operation identity, namespace, retention interval, and the
same source/dependency/policy/adapter tuple. Actor restart and crash recovery
records do not claim cancellation or exactly-once external effects.

Persisted-data evidence records schema ID/version, canonical encoding hash, and
the declared migration/replay rule. A stable field name without those bindings is
insufficient for replay compatibility; language, protocol, runtime ABI, and
persisted-data versions remain separate compatibility scopes.

## Diagnostic code registry (V1 active + V2/V3 reserved)

| Code | Version | Phase / Owner | Meaning |
|---|---|---|---|
| `WOLIO-SYNTAX-001` | V1 | M01 (`T002`, `T003`) | Invalid UTF-8, token, escape, literal range, reserved keyword use, or syntax |
| `WOLIO-RESOLVE-001` | V1 | M02 (`T020`, `T023`) | Missing, duplicate, private, or shadowed symbol; duplicate module; missing/duplicate implementation; import cycle; recursive call cycle; hash collision |
| `WOLIO-TYPE-001` | V1 | M02 (`T021`, `T022`) | Incompatible types, bad arity, nominal mismatch, recursive value type, or invalid generic application |
| `WOLIO-MATCH-001` | V1 | M02 (`T022`) | Missing or duplicate `match` arm, or invalid match subject |
| `WOLIO-ERROR-001` | V1 | M02 (`T022`) / M03 (`T031`) | Unhandled/discarded `Result` binding, or undeclared/invalid `errors` variant |
| `WOLIO-EFFECT-001` | V1 | M03 (`T031`) | Undeclared direct or transitive effect |
| `WOLIO-DEPENDENCY-001` | V1 | M03 (`T031`) | Undeclared operation call in `dependencies` |
| `WOLIO-CONTRACT-001` | V1 | M02 (`T021`) / M03 (`T030`) | Malformed contract predicate (`result` in `requires`, non-`Bool`, operation call in predicate, or literal `false` in `requires`) |
| `WOLIO-CONTRACT-002` | V1 | M03 (`T030`) | Fuzz-only nested requires precondition violation (caller fault) |
| `WOLIO-CONTRACT-003` | V1 | M03 (`T030`) | Fuzz-only ensures postcondition violation (implementation fault) |
| `WOLIO-CONTRACT-004` | V1 | M03 (`T030`) | Arithmetic fault (overflow, `/ 0`, `MIN / -1`) during contract predicate evaluation |
| `WOLIO-RUNTIME-001` | V1 | M02 (`T024`) | Runtime arithmetic fault (overflow, `/ 0`, `MIN / -1`) in operation/test body |
| `WOLIO-FEATURE-001` | V1 | M01–M07 | Unsupported command, profile, target, or higher-version (`V2`/`V3`) construct |
| `WOLIO-SCOPE-001` | V1 | M04 (`T042`) | Unauthorized path/symbol scope, `..`/symlink escape, tier bypass, or invalid/expired/revoked approval |
| `WOLIO-STALE-001` | V1 | M04 (`T040`, `T043`) | Stale `base_snapshot`, approval binding mismatch, or concurrent workspace edit |
| `WOLIO-PACKAGE-INTEGRITY-001` | V1 | M07 (`T071`) | Moved Git tag, modified commit/source/cache bytes, or hash mismatch |
| `WOLIO-ANALYZER-001` | V1 | M04 (`T044`) | Attempted diagnostic suppression or verification bypass (`error`) |
| `WOLIO-ANALYZER-002` | V1 | M04 (`T044`) | Swallowed `Result::Err` returning constant/literal `Result::Ok` (`error`) |
| `WOLIO-ANALYZER-003` | V1 | M04 (`T044`) | Safe deterministic auto-prune of unused dependencies/imports/private bindings (`info`) |
| `WOLIO-ANALYZER-004` | V1 | M04 (`T044`) | Forbidden literal or constant-folded expression in production code (`error`) |
| `WOLIO-ANALYZER-005` | V1 | M04 (`T044`) | Identical normalized `match` arms or test-input literal mirroring in production branch (`warning`) |
| `WOLIO-CONTRACT-005` | retired | no emitter | Former manual loop bound violation; reserved |
| `WOLIO-CONTRACT-006` | retired | no emitter | Former manual loop invariant violation; reserved |
| `WOLIO-ARCH-001` | V2 | M10 (`T210`) | Module import violates `[architecture]` allow/deny policy |
| `WOLIO-SECURITY-001` | V3 | M13 (`T306`) | `Secret<T>` literal construction, `.value` extraction, formatting, printing, or unauthorized sink |
| `WOLIO-EFFECT-002` | V3 | M14 (`T309`) | External I/O outside registered schema/sandbox test environments |
| `WOLIO-RESOURCE-001` | V3 | M14 (`T310`) | Aliased `resource` handle or missing `modifies` declaration |
| `WOLIO-FUZZ-001` | V3 | M15 (`T312`) | Contract/property fuzzing counterexample discovered (`wolio verify --fuzz`) |

New codes are additive and never reuse old meanings. Repairs are suggestions,
not executable authority; adding an effect, error, or weakening a guarantee is a
contract change. Exit codes: `0` command success, `1` source/test/runtime
rejection, `2` usage/configuration error, `3` internal tool failure. JSON output
is one object with `schema_version`, `command`, `status`, `diagnostics`, and
`evidence` arrays; program output is a separate field for `run` and never
corrupts JSON stdout.

## Session 3 additive registry

| Code | Version | Owner | Meaning |
|---|---|---|---|
| `WOLIO-MODULE-001` | V1 | T020 | Unmapped/orphan module or invalid manifest path |
| `WOLIO-TYPE-002` | V1 | T044 | Context Spine domain-identity collision |
| `WOLIO-VERIFY-002` | V1 | T032 | Scalar/refinement adversarial fuzz failure, preserving underlying cause |
| `WOLIO-LINT-001` | V1 | T044 | Unused entity not safely auto-prunable |
| `WOLIO-LINT-002` | V1 | T044 | Unreachable code or redundant arm |
| `WOLIO-LINT-003` | V1 | T030/T044 | Tautological optional clause/refinement |
| `WOLIO-LINT-004` | V1 | T044 | Naked business literal |
| `WOLIO-LINT-005` | V1 | T044 | Missing public operation intent |
| `WOLIO-LINT-006` | V1 | T022/T044 | Non-Unit statement discard |
| `WOLIO-WASI-001` | V3 | T316/T318 | Unauthorized or invalid pinned WASI component/import |
| `WOLIO-WASI-002` | V3 | T317 | Invalid WIT resource ownership |
| `WOLIO-ACTOR-001` | V3 | T320 | Invalid actor/message/reply/supervisor ownership |
| `WOLIO-ANALYZER-006` | V3 | T309 | Handwritten mock overrides |
| `WOLIO-FOREIGN-001` | retired | no emitter | Former native-library gating code; reserved |
| `WOLIO-FOREIGN-002` | retired | no emitter | Former C-handle storage code; reserved |

Nominal construction is static or runtime_guard evidence. Optional clauses are
property_fuzz evidence only; check records well-formedness, never behavioral proof.
Independent Critic evidence records policy/schema hash and generator/critic
provenance. Missing oracle, zero valid samples, or unavailable required service
is unknown/not_run and blocks the applicable gate. Fuzzing cannot certify all
inputs or replace integration evidence.

V3 unit records identify pinned schema, seed and adapter; integration records
identify service image digests, readiness, sandbox configuration and cleanup;
WASI records identify component/WIT/runtime digests and fuel/memory limits;
actor records identify scheduling/restart traces and virtual clock configuration.
All bind the same source/policy snapshot. Changed schema/component/runtime or
schedule invalidates related evidence. No production secrets are recorded.
The following Session 4 rules define the required provenance and stage gates.

## Session 4 additive registry and tier mapping

| Code | Version | Tier / severity | Owner / meaning |
|---|---|---|---|
| `WOLIO-MODULE-002` | V1 | 0 / fatal | T020: parsed declaration or executable logic without a registered module/body owner |
| `WOLIO-SPINE-001` | V1 | 1 / error | T044: missing, malformed or tampered consumed spine for the claimed snapshot |

All codes use the following total mapping (retired codes have no tier/emitter):
Tier 0: SYNTAX, MODULE; Tier 1: RESOLVE, TYPE, MATCH, ERROR, DEPENDENCY,
FEATURE, STALE, SPINE, ARCH; Tier 2: CONTRACT, RUNTIME, VERIFY, FUZZ;
Tier 3: EFFECT, SECURITY, RESOURCE, WASI, SCOPE, PACKAGE-INTEGRITY;
Tier 4: ANALYZER; Tier 5: LINT. ACTOR-001 is Tier 1.
SYNTAX/MODULE are fatal, ANALYZER-003 info, ANALYZER-005 warning; all other
registered active codes are error. A tier describes the invariant, not an
instruction to run dependent checks after a foundational failure. Unsupported
checks remain not_run. Configuration errors exit 2; internal failures exit 3.

## Schema authority and generated adapters (V3 / T309)

`with_mock` and hand-authored adapter return tables/handlers are rejected by
ANALYZER-006, including attempts hidden in fixtures or mutation payloads.
Ordinary test inputs/assertions are allowed; substituting responses for external
operations is exclusively the schema adapter's job. OpenAPI, JSON Schema and
Protobuf are authoritative external interface inputs; SQL DDL and WIT are
additional registered domain formats. The compiler must resolve `[schemas]` IDs
and validate format/version, digest and the full transitive reference closure
before generation. Pin imported descriptors, referenced schemas and generator
versions; no mutable URL fetch during verification. Missing/conflicting schema
configuration exits 2 and records not_run, never synthesized success.

Policy/schema provenance is independent of the implementation author. The Critic
records its identity/version, policy and schema hashes and property/oracle IDs;
changing schema or oracle to fit a candidate invalidates prior evidence and must
be evaluated as an explicit policy/API mutation under the approval matrix.
Structural schema validity is not a behavioral oracle. Unknown schema constructs
or missing behavioral expectations yield unknown/not_run for the affected
obligation; no permissive fallback or implementation-derived expected values.

## Two-stage verification lifecycle

| Stage | Execution | Required evidence | Failure / absence |
|---|---|---|---|
| 1: Hermetic Schema Fuzzing | Offline seeded generation from pinned schemas; boundary, valid and tagged invalid cases through compiler-owned adapters | method property_fuzz; stage hermetic_schema; schema closure, generator/adapter versions, seed, case counts, oracle provenance, counterexample reference | Counterexamples fail; zero valid samples or missing oracle is unknown; unavailable adapter/schema is not_run |
| 2: Ephemeral Container Live Sandbox | Local Testcontainers/Docker harness; real isolated database and HTTP service from digest-pinned images | method test (property_fuzz for explicit property runs); stage ephemeral_integration; profile/image/runtime hashes, readiness, actual requests/assertion IDs, exit and teardown records | Assertion or runtime failure is fail; unavailable Docker/image/service is not_run; ambiguous infrastructure outcome is unknown |

`test` and ordinary `verify` execute Stage 1 environments; V3 verify enables
adversarial fuzzing. `verify --integration` runs Stage 1 before Stage 2 and never
substitutes unit-generated responses for real integration traffic. A failed Stage
1 blocks Stage 2 for that obligation. At T309 source tests and schema generation
exist; T312 adds full property declarations/shrinking. Unsupported property checks
before T312 are not_run, never fabricated coverage.

The required-obligation set is derived from policy and reachable external
operations, not from whichever tests the agent happened to write. For every
reachable external adapter, require Stage 1 and its corresponding Stage 2 profile;
missing profile/test coverage blocks finalization. Pure operations need no service
sandbox. Embedded WASI component isolation and actor trace evidence are additional
obligations, not replacements for external database/HTTP coverage.

Stage 2 lifecycle: validate envelope and cached image digests; create a run-specific
network/temporary volumes and synthetic credentials; start services; wait for
bounded readiness; apply pinned schema/migrations and generated seed data; execute
real operations/assertions; capture redacted evidence; stop and delete only this
run's services/network/volumes in a finally path, including timeout/cancellation.
Record cleanup failure as fail and prevent finalization. Use bounded startup,
execution and teardown deadlines within resource quotas. No production endpoints,
ambient credentials, host filesystem escapes, privileged containers or arbitrary
host networking. Container control belongs to the trusted harness, never guest
code. Image preparation is explicit; verification cannot silently pull mutable tags.
Timing and service responses may vary: record replay inputs/configuration and
outcomes, without claiming bitwise deterministic live integration.

## Evidence extension and gate aggregation

Existing method/status enums are unchanged. Add `stage` (static, hermetic_schema,
ephemeral_integration, wasi, actor, or null), `snapshot`, `provenance`, `coverage`,
and `artifacts` to obligation records. Provenance contains the relevant source,
manifest, lock, policy, schema-closure, oracle, generator, adapter, service image,
profile and runtime digests plus tool versions and seed. Coverage records attempted,
valid, rejected and completed cases. Artifacts are digest-addressed redacted traces
and replay/counterexample references, not inline secrets. Unused fields are null,
not invented hashes. Auto-prune records are informational transformation audit
entries, not a new evidence status or proof method.

| Required obligation result | Aggregate gate |
|---|---|
| All required records pass for the same normalized snapshot | pass |
| Any required record fails (including cleanup) | fail |
| None fail, at least one unknown | unknown; block finalization |
| None fail/unknown, at least one not_run or missing | not_run; block finalization |

Retain every child result; never collapse not_run/unknown into pass or average
away failures. Non-applicable obligations are absent only with an explicit
policy-derived reason in coverage. Default verify may report an incomplete gate
and exit 1 when integration is required but not requested; this is not permission
to silently launch containers. No new HUMAN_REQUIRED trigger is introduced.

## Global regression gate (V1 T032 evidence; M04 T044 agent integration)

For each candidate, calculate the changed declarations and full reverse transitive
closure using both old and new graphs (including removed edges). Include nominal
refinement, contract, module, effect/capability, schema and, in V3, actor/WIT edges.
Run required checks/evidence for that closure; policy/manifest/global uncertainty
invalidates the whole project. Unaffected evidence may be reused only with exact
obligation/provenance hashes and a recorded unchanged dependency closure. The
gate accounts for every project obligation, not merely local changed tests.
Reject failing candidates with the original code plus root_cause path; rollback
staged code, spine and evidence together. Missing evidence blocks publication;
it does not assert a behavioral failure. Recompute after auto-prune. No repair
branch publishes or finalizes until the global aggregate passes.


## Generated Context Spine evidence boundary (Session 5)

Context Spine generation may be recorded as a technical artifact result with
`schema_version`, `project_snapshot`, `generation_id`, sorted detail hashes, compiler/tool
version, and status. It is not an assurance record for a contract, test, policy, or business
behavior. The existence of a declaration, test, or contract in generated context never
substitutes for its static, runtime_guard, test, property_fuzz, or integration evidence.
A changed source, manifest, dependency, policy, toolchain, schema, adapter, or spine schema
invalidates dependent evidence; a generated file timestamp alone does not.

## Assurance evidence schema 2 (revision 3.0 candidate)

Existing methods, stages, statuses, source snapshot and financial meanings remain.
Schema 2 is a record envelope {schema_version:2, input_digest, inputs, record,
producer, authority, provenance}. record retains the existing obligation/method/
stage/status/results and references. producer is a pinned executable/config Ref;
authority references the protected anchor/epoch and adoption; provenance names
actual invocation/artifacts/origin run. These fields are checked by the trusted
collector/consumer, never facts asserted by generator stdout or writable files.

inputs is an ordered array of 13 groups, each {kind, binding}. Kinds, in order:
source, graph, requirement_scope, manifest_decision, policy_oracle, contracts,
lock_source_closure, schema_generator, adapter_enforcer, target_profile,
toolchain, runtime_backend, execution_inputs. Each binding is {state, refs,
reason}; state is present, not_applicable, missing or unknown; refs is a sorted
set of exact {id,version,digest}; reason is mandatory for non-present. Group
payloads are immutable referenced canonical records: source includes discovered
untracked local bytes and incarnations; graph includes current typed graph plus
old/removed impact edges; requirement_scope binds root/tenant/claim/revisions and
complete applicability/selection derivation; manifest_decision binds adoption/
delegation/revocation and epoch; policy_oracle binds independent expectations;
contracts binds full attachment/composition; lock_source_closure binds full source/
API/dependency entries; schema_generator binds schema/encoding/generator/seed policy;
adapter_enforcer binds artifact, path-coverage specification, installed guard,
ownership/drop/error/quota requirements; target_profile binds protected environment/
capability/quotas; toolchain and runtime_backend pin executable/config/OCI/WIT
closures; execution_inputs binds actual test/assertion/oracle/corpus/seed/PRNG/
budget/initial state/schedule/clock/fault-injection inputs. Observed live state that
cannot be frozen is recorded with limits, not claimed deterministic by a seed.

H(wolio.assurance-input.v2, canonical inputs) excludes itself and outputs. Source
snapshot remains separately referenced. Actual case counts/readiness/trace/
assertions/cleanup are child result artifacts; they cannot enter their own run's
input hash. Request IDs and generated_at are metadata; authority expiry/lease/
clock configuration that changes eligibility is substantive input.

The consumer computes a complete required-set/coverage record, exclusions with
closed authoritative reasons and every child. Preserve fail > unknown > not_run/
missing > all-required-pass; unknown enforcer/oracle can coexist with integration
not_run. No fabricated invocation fills a missing record. Zero valid fuzz cases
is unknown for required coverage; retain attempted/valid/rejected/completed counts.
Changed applicability/root, selection/default/delegation/epoch, contract composition,
removed edges, schema/generator, adapter/enforcer, target/capability, tools/runtime,
or actual inputs invalidate affected evidence. Global uncertainty invalidates the
whole claim. Reuse requires identical obligation/closure/provenance inputs plus
trusted attestation connecting original run snapshot to current scope. Historical
records keep original provenance; schema-1 records cannot silently pass a schema-2
claim. A mere identity hash is not trust, execution result or enforcer coverage.

Gate roles are before_effect (G1), source_acceptance (G2), claim_verification and
finalize (G3), toolchain_release (G4), application_deployment (G5). Gate = role,
required_set_digest, status, eligible, reasons; eligible requires every applicable
required child pass and fresh authority. G1 test admission checks execution
prerequisites, not future test results. G2/G3 consume post-run evidence. G4 also
needs release/review/distribution checks; G5 is separate operator/environment
policy and permission. No compiler/finalize/release result grants G5.

### Assurance diagnostic allocation

| Code | Candidate version/owner | Exact trigger |
|---|---|---|
| WOLIO-ASSURANCE-001 | V1 M03 T036; consumers T032/T047 | Required assessment incomplete: unresolved decision, undetermined applicability/authority, missing enforcer/oracle, stale or unrun required evidence |
| WOLIO-ASSURANCE-002 | V1 M03 T036 | Proven invalid choice/range, authority denial/revocation, required composition/default conflict |
| WOLIO-ASSURANCE-003 | V1 M03 T035 | Required assurance input missing/malformed/unsupported, unresolved contract ref, oversized configuration |

Concrete existing syntax/type/scope/stale/integrity/analysis triggers retain their
codes; these allocations do not change LINT-005 or heuristic ANALYZER-005.

## Session 2 producer, authority and proof boundary (ADR-015)

[EXECUTION_TRUST_V1](../../03-implementation/EXECUTION_TRUST_V1.md) owns the
thirteen actor boundaries. A record is admitted only from its scoped installed
producer through the trusted collector. The consumer checks producer identity,
role/scope, actual invocation/artifact binding, independent oracle lineage and
complete required-set coverage; a signature, AI confidence or schema-valid file
alone is insufficient. Generator/Critic proposals are not self-admitted evidence.

Human business answer, adoption and POST_REVIEW disposition are authority facts,
not method review technical correctness. Method `review` remains a scoped,
attributed analysis record; it never requests human source/diff/implementation
inspection or substitutes for checks, oracle or proof. A valid decision/accepted
disposition may coexist with technical fail/unknown/not_run and an ineligible gate.

Existing schema-2 authority and requirement_scope/manifest_decision/policy_oracle
input references bind the protected answer's interpretation, requirement revision,
project/root/tenant/claim, issuer/delegation, validity/expiry, revocation and epoch
per ASSURANCE_PROTOCOL_V4. No new envelope keys or statuses are introduced here.
Expiry/revocation or any changed bound authority invalidates affected eligibility;
retained historical pass does not refresh it. Failed/unknown child records remain
immutable. New execution can produce a separate pass only with actual admitted
results on the current tuple; no edit, averaging or reinterpretation changes old
failure into success. Required set still includes anchored requirements whose
source/symbol/manifest/descriptor pointer was removed.

Methods remain static/runtime_guard/test/property_fuzz/review and statuses
pass/fail/not_run/unknown. Tests and fuzz pass mean recorded cases only. Static
IR validation means structural invariants only. None can be labeled deductive
proof, certificate-verified, model-checked or translation-validated. This session
does not define those semantics, artifacts or trusted checker methods. A required
proof with unavailable checker/method has no proof record: retain not_run for the
unexecuted check and unknown adequacy, so the affected gate is ineligible. Do not
encode an unsupported proof as static/review pass. Future proof admission needs
an explicit versioned method/artifact/verifier design; a solver's success text
alone is insufficient. No proof of pure behavior supplies database/adapter or
production-guard coverage.

L consumes complete current aggregates and protected business disposition before
G4 action; E cannot authorize deployment. G5 separately requires authorized
operator/environment and current technical checks. No authority event can waive
a failed technical gate, and no technical gate grants business permission.

## Session 3 assessment and formal-admission boundary (ADR-016)

ASSURANCE_MODEL defines proven/disproven/tested/runtime_enforced/model_checked/
unknown/not_run/blocked/not_applicable for **logical obligation assessment**.
These are not new values in schema-2 record.status, Gate.status, stage or method.
Legacy pass means only success of its recorded examination. It cannot be mapped
to proven merely because method is static or review. Test/fuzz success supports
tested only with actual coverage; installed guard success supports runtime_enforced
only for established paths/modes/environment. Preserve execution and applicability
dimensions and original child results; no positive result erases a failed child.

The formal admission design additionally binds obligation/proposition/semantics,
assumption and VC dependency closure, model/domain/bounds/fairness, proof format,
artifact and exact theorem, trusted verifier/kernel/config and actual invocation.
These are logical requirements, not additional envelope keys. Existing input
tuple/invalidation rules apply, including changes to semantics, assumptions,
VC generators, models, bounds, checker/kernel and source-to-target correspondence.

No current closed evidence/input/protocol schema admits new A05–A09 methods or
certificates. A required unsupported formal child remains not_run, its adequacy
unknown, and the affected gate ineligible. A schema-valid proposal or stored
certificate Ref is not a proof run. A future coordinated versioned encoding and
installed producer/consumer amendment is required before formal admission.
T032 remains the single existing aggregation engine, not a newly allocated prover.

For any future formal gate, successful examination must match the required
method, proposition, assumptions and scope, with all dependent children met.
An invalid certificate fails its validation child without disproving the theorem;
a validated in-scope counterexample can disprove it. Runtime or integration
infrastructure failure blocks its run without refuting an unrelated proposition.
No schema validity, AI Critic, pure proof or refinement substitutes for A10 ledger
enforcement. Source acceptance, finalize, release and deployment remain separate.

## Session 7 financial six-pillar and runtime-cleanup evidence rules (ADR-021)

Under [ADR-021](../../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md)
and [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md),
schema-2 wire fields and closed enums remain unchanged (formal wire extensions stay
deferred to Session 9), while financial and operational evidence evaluation enforces
two strict invariants:

1. **Six-pillar financial claim conjunction:** Any claim covering `saldo ledger`,
   bounded idempotency (never universal `exactly-once`), `payment success`,
   `rollback external effect` (or declared compensation), `currency policy`, or
   `reconciliation` is `unknown`, `not_run`, or `blocked` unless the active
   13-group schema-2 input tuple and `financial` sub-record bind all six pillars:
   - `policy` (`manifest_decision` / `requirement_scope` authenticated business choice),
   - `adapter` (`adapter_enforcer` artifact + all-path dominance coverage + DDL/ACL),
   - `durable identity` (`(tenant, operation_namespace, operation_id, payload_digest)`),
   - `retention rule` (explicit dedup window `H`, in-flight session fencing, and
     post-expiry rule separated from PII/audit retention),
   - `isolation rule` (declared `Serializable`/row-lock or same-snapshot `CAS`
     verified on concurrent Stage 2 traces), and
   - `independent oracle` (`policy_oracle` non-generator expectation artifact).
2. **Non-collapse of uncertain/cleanup outcomes:** `rollback_failed` (fenced
   handle), `commit_unknown` (post-commit timeout/disconnect awaiting durable
   lookup), quota exhaustion, and teardown/janitor failures preserve their exact
   causal records: cleanup failure is `fail`, ambiguous cleanup or unresolved
   `commit_unknown` is `unknown`, and missing host/container/database prerequisites
   are `not_run`/`blocked`—never collapsed into `pass`.

## Session 9 unified evidence envelope v3, formal wire schemas, and 24-trigger invalidation (ADR-023)

[ADR-023](../../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
and [EVIDENCE_AND_RELEASE_ACCEPTANCE](EVIDENCE_AND_RELEASE_ACCEPTANCE.md) supply
the coordinated versioned formal and industrial wire amendment promised in
Session 3 (`ADR-016`), Session 6 (`ADR-019`), and Session 8 (`ADR-022`) without
altering closed Schema 1 or Schema 2:

1. **Schema-1 and Schema-2 backward preservation (`S3-13`, `C47-01`):**
   Schema 1 (legacy language-only records) and Schema 2 (`evidence: 2`, 13 input
   groups, 5 legacy methods, 4 execution statuses, and the 6 closed `Gate.role`
   tokens `before_effect`, `source_acceptance`, `claim_verification`, `finalize`,
   `toolchain_release`, `application_deployment`) remain untouched. Under
   `evidence: 2`, `"proven"` in `record.status` or `A05`–`A09` disguised as
   `static`/`review` is hard-rejected (`S3-13`).
2. **Evidence Envelope Schema 3 (`wolio.evidence-envelope`, `schema_version: 3`):**
   Negotiated via `ASSURANCE_PROTOCOL_V4` (`evidence: 3`, `"evidence-envelope-v3"`,
   plus `"formal-assurance-v1"` when `A05`–`A09` are required) and implemented as
   pure leaf DTOs in `crates/wolio-diagnostics` (`T035`) normalized solely by
   `T032` (`crates/wolio-verify` never imports `crates/wolio-assurance`). Every
   record binds 18 closed fields: `envelope_id`, `obligation_identity` (`obl_` +
   `spo_ref`), `requirement_identity`, `decision_identity`, `contract_identity`,
   `enforcer` (Plane 1–4 + installed all-path dominance `Ref`), `method` (`A01`–`A10`
   1-to-1 with execution `kind` and `stage`), `producer` (isolated role `!= A` +
   `T025` receipt), `toolchain` (zero floating versions), `target`, `adapter`
   (including 6-pillar financial binding), `input_snapshot` (16-group
   `wolio.assurance-input.v3`), `policy_oracle_digest` (`O != A`),
   `source_ir_digest` (`source`, `semantic_graph`, `obligation_graph`,
   `verified_ir`, `checked_ir`, `target_artifact`), discriminated `artifact`
   (`proof_artifact` requiring `T076` `wolio.verifier-receipt.v1` vs `test_artifact`
   requiring `valid > 0` & `cleanup_receipt_ref` vs `guard_or_static_artifact` vs
   `none`), structured `status` (`{execution, assessment, static_check}` keeping
   `A01`/`A02` `static_check: "checked"` with `assessment: null` and restricting
   `"proven"` strictly to `T076`-replayed `A07`/`A08`/`A09`), mandatory non-empty
   `limitations`, and 24-trigger `invalidation_causes`.
3. **Immutable history & strict precedence:** Failed, `disproven`, `unknown`,
   `blocked`, and `not_run` envelopes are never mutated in place; aggregation
   enforces `fail/disproven > unknown > blocked > not_run/missing > all_required_satisfied`
   across all five industrial release/activation gates (`wolio.release-gate-receipt.v1`).
