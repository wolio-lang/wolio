`.blueprint/05-quality/ACCEPTANCE_MATRIX.md`
# V1–V3 acceptance matrix

Each row is a required conformance fixture family under `tests/conformance/<family>/`,
executed by host-side tests through the real frontend/runtime. Do not add fake
passing tests.

## 1. V1 acceptance families (`M01`–`M07`)

| Family | Positive and boundary evidence | Required rejection/failure evidence | Owner |
|---|---|---|---|
| `FRONT` | All `CORE_V1` grammar productions (incl. nominal `where` refinements & optional clauses), Unicode strings, CRLF byte spans, precedence, `-x.value`, `-9223372036854775808`, empty module | Invalid UTF-8/token/escape, unfinished string, malformed declaration, chained comparisons, V1/V2/V3 reserved keywords used as identifiers (`WOLIO-SYNTAX-001`) | `T002`–`T004` |
| `SEM` | Imported public symbols, nominal/refinement constructors (`PositiveInt`, `NonNegativeInt`, `NonEmptyString`, `SanitizedString`, `type ... where`, `R::try_from`, `.value`), records, closed enums, `Option`/`Result`/`unit()`, exhaustive matches | Unmapped orphan files (`WOLIO-MODULE-001`), duplicate/private/missing symbols, import/call cycles (`WOLIO-RESOLVE-001`), nominal/refinement mismatch, bad constant refinement (`PositiveInt(0)`), non-constant direct refinement call, recursive values (`WOLIO-TYPE-001`), missing/duplicate arms (`WOLIO-MATCH-001`), unhandled `Result` (`WOLIO-ERROR-001`) | `T020`–`T022` |
| `ID` | Deterministic `sym_` IDs on formatting/relocation, stable module identity, explicit rename provenance, cache deletion reproduction, local-to-Git migration | Hash collision, duplicate semantic key, package identity change without impact, implicit rename transfer, stale snapshot | `T023` |
| `RUN` | `Unit`/`Int` entry, nominal refinement smart constructors (`try_from`), selected branches, short-circuiting, checked limits (`MAX`, `MIN`, `MIN % -1`), console capture, declarative M02 `effects`/`dependencies` allowed | Overflow, divide zero, `MIN / -1` (`WOLIO-RUNTIME-001`), missing entry; optional clauses remain not_run outside fuzz mode | `T024` |
| `CONTRACT` | Operations omitting optional clauses cleanly, refinement boundary enforcement, optional conjunction `requires`/`ensures` evaluated via Adversarial Property Fuzzing, nested boundary checks | `result` in `requires`, operation call in refinement/predicate, literal `false` `requires` (`WOLIO-CONTRACT-001`), tautological `ensures true` (`WOLIO-LINT-003`), fuzz-only nested false `requires` (`002`) / `ensures` (`003`), predicate overflow (`004`) | `T030` |
| `EFFECT` | Propagated error/effect sets, explicitly handled `Result`, unused declared error variant | Undeclared `Err` (`WOLIO-ERROR-001`), hidden transitive effect (`WOLIO-EFFECT-001`), missing dependency (`WOLIO-DEPENDENCY-001`), discarded `Result` | `T031` |
| `EVID` | `pass`/`fail`/`not_run`/`unknown`, deterministic test order, Adversarial Property Fuzzing (`wolio verify --fuzz`), snapshot/policy/toolchain/adapter/input-bound evidence with named enforcer | Changed source, dependency, schema, policy/oracle, toolchain, adapter, or input invalidates evidence; missing reachable-error/boundary tests, false/faulting tests, fuzz failure (`WOLIO-VERIFY-002`), or missing production enforcer blocks | `T032` |
| `QUERY` | Stable `inspect`, typed reverse paths, identical refinement/predicate compatibility, `AUTO`/`POST_REVIEW`/`HUMAN_REQUIRED` impact classification | Removed public API, changed nominal/refinement/signature/sets; breaking public schema or `unknown` public predicate implication (`HUMAN_REQUIRED`) | `T033` |
| `TRIAL` | Three runnable examples using nominal refinements, `init`/`check`/`run`/`test`/`inspect`/`impact`/`verify`, three change cycles | Wrong implementation passes types but fails Adversarial Property Fuzzing / `ensures`; documented limitations and raw pilot runs | `T034` |
| `AGENT` | Typed AST mutation, raw-text rejection, `AUTO` and `POST_REVIEW` publication, Context Spine generation, Auto-Prune pass, MCTS state rollback, review record, replay, finalization | Breaking public contract or capability escalation without approval, tier bypass, self-review, stale/expired/revoked approval, traversal/symlinks (`WOLIO-SCOPE-001`), crash at publication steps, concurrent user edits (`WOLIO-STALE-001`), failed verify | `T040`–`T044` |
| `ANALYZER` | Unconfigured literals pass, test/contract/`intent` exclusions, warning-only verification on `005`, Auto-Prune pass on `003` | Suppression bypass (`WOLIO-ANALYZER-001`), swallowed `Err` returning constant `Ok` (`002`), forbidden literal or constant-folded expression (`004`), identical arms or test-literal mirroring warning (`005`) | `T044` |
| `NATIVE` | `VerifiedWolioIr` boundary, internal runtime ABI contract, release arithmetic/refinement guards, interpreter/native differential corpus, explicit target capability, and backend scope/parity evidence | Unverified/ill-typed IR, bad edges/terminators, matching faults and contract/refinement clauses, unsupported target, or structural IR accepted without transformation/parity evidence | `T050`–`T053` |
| `BENCH` | Five pre-run freeze manifests (`corpus`, `oracle`, `held-out`, `budget`, `evidence provenance`), 10 workflow tasks × 5 seeds × 7 arms (`workflow-v1-r4`: `WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`, `OAC` = `350` primary runs; `max_candidate_evaluations = 16`), 19 metrics (`M01`–`M19`), task-clustered 10,000-resample paired bootstrap CIs | Timeouts/failures/infra `not_run` retained, zero diagnostic-count correctness proxies (`B-RULE-01`), zero victory claims before 5-artifact freeze (`B-RULE-02`), zero selective omission or non-regression bypass (`C48-02`); V2 24-task (`1,680` runs) in `T215`, V3 30-task (`2,100` runs) in `T315` | `T060`–`T063` |
| `PKG` | Deterministic graph, private Git helper, verified `~/.wolio/cache/`, `--locked --offline` install | Conflicting ranges/cycles, moved tags, altered bytes (`WOLIO-PACKAGE-INTEGRITY-001`), missing offline data, module collision, escaping symlinks/submodules | `T070`–`T071` |
| `TOOL` | Format idempotence/comment/`sym_` preservation, LSP hover/definition/references/rename, clean Linux install | `fmt --check` changes nothing, stale editor version, unsaved buffer isolation, corrupt archive/checksum | `T072`–`T074` |

## 2. V2 & V3 acceptance families (`M08`–`M15`)

| Family | Version | Scope & required positive/negative evidence | Owner |
|---|---|---|---|
| `V2-REGRESSION` | V2 (`M08`) | All V1 `BUG-*` conformance fixtures pass in interpreter and native builds; V1 version-isolation check | `T201`–`T203` |
| `V2-STREAM` | V2 (`M09`) | Functional Stream Combinators (`map`, `filter`, `fold`, `chunk`, `paginate`, `zip`, `take`, `flat_map`, `collect`, `count`, `any`, `all`) over finite collections/`Stream::range` with pure `fn` lambdas and termination-by-construction; legacy `bound`/`invariant` loop syntax rejected (`WOLIO-SYNTAX-001`) | `T204`, `T206` |
| `V2-DATA` | V2 (`M09`) | Immutable `List<T>`, `NonEmptyList<T>`, `Page<T>`, `Pair<A,B>`, `Map<K,V>`, `Set<T>`, exact `Decimal` (scale 6, `RoundingMode`), checked bitwise ops, `UInt`, `Bytes`, deterministic `format(...)`; overflow/inexact/empty-list rejections | `T205`, `T207`, `T208` |
| `V2-PRED` | V2 (`M10`) | Reusable pure `predicate` declarations callable in nominal refinement `where` clauses, `Stream` filters, and optional `requires`/`ensures`; cycle and operation-call rejection | `T209` |
| `V2-ARCH` | V2 (`M10`) | `[architecture]` allow/deny module dependency rules; forbidden transitive import fails with `WOLIO-ARCH-001` | `T210` |
| `V2-AGENT` | V2 (`M10`) | `protocol_version: 2` `create_module`, `delete_module`, `add_import`, `remove_import`, and V2 stream/predicate AST payloads | `T211`–`T212` |
| `V2-NATIVE` / `V2-BENCH` | V2 (`M11`) | Native backend parity on checked finite streams/collections/Decimal (optional fusion/SIMD only when preservation evidence passes); formatter/LSP V2 support; 24-task algorithmic benchmark | `T213`–`T216` |
| `V3-REGRESSION` | V3 (`M12`) | All V2 `BUG-*` fixtures pass; copy-on-write `List`/`Map` memory and latency benchmarks | `T301`–`T303` |
| `V3-STD` / `V3-SECRET` | V3 (`M13`) | `std::string`, `std::collections`, `std::math`, `std::json`, `std::crypto`; `Secret<T>` leak/literal/format rejection & nominal refinement provenance (`WOLIO-SECURITY-001`) | `T304`–`T307` |
| `V3-IO` / `V3-TX` / `V3-FFI` / `V3-ACTOR` | V3 (`M14`) | `std::time`/`fs`/`net`, Stage 1 Schema Fuzzing (`with schema(...)`) & Stage 2 Ephemeral Container Sandboxes (`with sandbox(...)`), unsandboxed I/O rejected (`WOLIO-EFFECT-002`), manual `with_mock` rejected (`WOLIO-ANALYZER-006`), linear `resource` acquisition & non-aliasing (`WOLIO-RESOURCE-001`), `modifies`/`old(...)`, `transaction` rollback, Sandboxed WASI Component Model FFI (`wit`, `[capabilities.wasi]`, `WOLIO-WASI-001`/`002`, `Wasi::Call`), fixed-width integers (`UInt8`..`Int32`), Process-Isolated Actors & Supervision Trees (`actor`, `spawn`, `send`, `ask`, `supervise` `OneForOne`/`AllForOne`/`RestForOne`, `WOLIO-ACTOR-001`), with policy/oracle/schema/adapter provenance and required-enforcer evidence; transaction acceptance in M14 is interpreter/adapter scoped | `T308`–`T311`, `T316`–`T320` |
| `V3-FUZZ` / `V3-RELEASE` | V3 (`M15`) | Critic-authored `property` declarations and `wolio verify --fuzz` shrinking counterexamples (`WOLIO-FUZZ-001`); Agent Protocol v3; full CORE_V3 interpreter/native differential parity, W01–W16 benchmark, and V3 release | `T312`–`T315` |

## 3. Common execution gates

Every Rust work unit runs:
- `cargo fmt --all -- --check`
- `cargo clippy --workspace --all-targets -- -D warnings`
- `cargo test --workspace`
(`T001` additionally runs `cargo check --workspace`).
Keep tests independent of network except explicitly marked Git integration tests
using controlled local repositories and Stage 2 local Ephemeral Container Sandboxes (`with sandbox(...)`). Never require production credentials in CI.

## 4. Standard conformance fixture header format

Every test file under `tests/conformance/<family>/*.wol` must declare its execution
mode and expectations via standard comment directives:

```wol
// @mode: lex | parse | check | run | verify | build
// @expect-status: success | failure
// @expect-code: WOLIO-SYNTAX-001
// @expect-stdout: "expected output"
```

The test runner in `T004` parses these header directives deterministically.

## Session 3 edge-case gates

- CONTRACT: ordinary run/test must not evaluate optional clauses; fuzz must;
  checked refinement construction remains active in every backend/mode.
- V2-STREAM: reject effectful callbacks even if effects are declared; cover empty
  and beyond-end pages, final short chunks, zip/take short-circuiting, checked
  cardinality overflow, first-fault order and scalar/SIMD parity.
- V3-FFI / V3-DATA (T317/T319): WIT round-trip/refinement decode, owned-resource
  Result immediate consumption, cross-instance rejection, trap/fuel/memory errors,
  digest mismatch, host-import denial and fixed-width boundary conversions.
- V3-ACTOR (T320): sequential mailbox transitions, concurrent-sender trace replay,
  every restart strategy, pending-reply invalidation, timeout without cancellation,
  exhausted quotas, scope cleanup and no claims of rollback of external effects.

## Session 2 assurance acceptance designs

These are acceptance designs, not executed tests. Each case retains the
responsible owner and evidence result:

| Scenario | Expected result | Primary owner |
|---|---|---|
| Agent weakens or replaces the owner oracle/policy to make a candidate pass | Reject as bypass, or require a separately authorized policy mutation; invalidate dependent evidence | `T042` / `T044` and policy owner |
| Candidate reuses evidence after source, dependency, schema, adapter, toolchain, or input change | Mark stale/invalid and block `apply`, `finalize`, and release until rerun | `T032` / `T043` / `T044` |
| Schema parses and adapter validates, but business behavior violates policy | Do not report business pass; preserve `unknown`/`fail` for the missing or failing behavioral obligation | `T032` / `T309` and policy owner |
| Fuzz samples pass while a required production invariant has no production enforcer | Keep the obligation `unknown` and block the gate; fuzz is not promoted to a runtime guard | `T030` / `T032` |
| IR is structurally valid but a compiler/backend transform changes observable behavior | Reject parity/preservation gate and retain the original fault/effect evidence | `T050`–`T053` |

## Session 3 financial acceptance designs

These scenarios are design requirements, not executed tests. Each result is tied
to the named owner and evidence method; no scenario grants deployment authority.

| Scenario | Allowed result and required enforcement | Primary owner/evidence |
|---|---|---|
| Transfer with explicit currency, scale, and rounding policy | Currency-bearing nominal value and policy are explicit; `Decimal` arithmetic uses the selected `RoundingMode`; adapter records policy provenance | T205 / T308; static + runtime_guard + policy-bound evidence |
| Ledger debit/credit batch | Commit only when the named database/adapter constraint or mandatory runtime guard proves the batch invariant; individual refinements/fuzz pass alone remain `unknown` | T311 + application policy; runtime_guard/adapter + property_fuzz as supporting evidence |
| Insufficient funds before commit | `rejected_before_commit`; resource state is unchanged and the domain error is declared | T310/T311; runtime_guard + test |
| Duplicate request | Same operation identity, namespace, and retention scope resolves to the prior durable result without a second posting; missing identity policy blocks the gate | T311 + adapter; adapter/runtime evidence |
| Timeout after commit or crash before response | `commit_unknown` until reconciliation; retry queries/reuses the same identity and does not assume payment failure | T311/T320 + adapter policy; replay/reconciliation evidence |
| Rollback failure | Distinct `rollback_failed` and fail/unknown gate; never report successful rollback or payment success | T311; runtime/adapter evidence |
| External network/filesystem/WASI/actor-send effect in a transaction | Reject by default; only a separately declared deferred/compensating adapter may participate | T308/T311/T320; static effect evidence |
| Persisted schema change | Reader/replay accepts only declared schema ID/version and canonical encoding hash or runs an explicit reviewed migration; stable field names alone are insufficient | T309/T311 + adapter; schema/replay evidence |

## Session 4 diagnostic and sandbox gates

| Family / owner | Additional required fixtures |
|---|---|
| FRONT / T004 | Additive root_cause serialization, null targets, stable spans/order and redaction |
| SEM / T020 | MODULE-001 file mapping vs MODULE-002 unowned logic; legal callbacks/tooling excluded |
| EVID / T032 | Aggregate fail/unknown/not_run; zero valid fuzz inputs; old/new downstream invalidation |
| ANALYZER / T044 | ANALYZER-003 info/idempotence and unsafe removal prevented; 002 callee/error hints; 005 suspected hints with warning-only valid case and separately rejecting counterexample |
| AGENT / T044 | SPINE-001 tamper/missing consumed index vs STALE-001 older snapshot; failing cross-module regression rolls back source/spine/evidence |
| V3-IO / T309 | Pinned transitive schemas and generator provenance; real local database/HTTP; missing Docker; readiness timeout; cleanup after failure/cancellation; cleanup failure; missing stage blocks finalize |
| V3-FUZZ / T312 | Independent Critic oracle, valid/invalid case accounting, reproducible shrinking, original-cause preservation |

Required stages and status aggregation follow EVIDENCE_MODEL. A warning alone
cannot reject code; a missing required check cannot be reported as pass.


## 4. Systems and AI boundary acceptance

For every native or WASI fixture, acceptance names the target capabilities, adapter
ownership/lifetime/release rules, quota, error mapping, and input snapshot. A
structurally valid IR fixture is accepted only as shape evidence; interpreter/native
differential evidence and any semantic-preservation argument are recorded separately.
Unsupported targets, WIT shapes, tensor/GPU operations, or meaning-changing fallback
are rejected explicitly. Physical layout, allocator, CoW/refcount strategy, and
SIMD choice are not language-level acceptance claims.

## Revision 3.0 assurance acceptance families

All rows are fixture requirements, not executed results. A10 identifiers index
cases within these families, not diagnostic codes. CONTRACT_DESIGN owns semantics;
EVIDENCE_MODEL owns result/gate derivation and ASSURANCE_INPUTS owns encoding.

| Family / case | Positive and adversarial fixture design / expected gate | Implementing owner |
|---|---|---|
| ASSURANCE A10-01 roots | Hello World has no inferred bank/auth/ledger obligations; public operation still needs LINT-005. Exported pure interest without main requires only its applicable decisions, no I/O integration. Unknown rounding is scoped unknown. | T036; T033 query consumer |
| ASSURANCE A10-02 survival | Owner limit remains when symbol/effect/attachment/pointer is deleted; expected root mapping empty cannot remove required-set entry. Authorized retirement has lineage/reason. Missing implementation/enforcer blocks G3, proven bypass fails. | T036; T032 evidence; T044 finalization consumer |
| ASSURANCE-INPUT A10-03 bytes | Closed JSON/hash/path/depth/count vectors; unknown/duplicate/float/schema/feature/required-ref/oversize rejects before effect, dependent children not_run. Local subset uses no fake Git lock or self-hash. | T035 |
| ASSURANCE A10-04 decision | Separate explicit-invalid/defaulted-valid/unresolved/undetermined; safe exact scoped delegation reuses answer; unsafe-to-default denies; revoked/expired/wrong-tenant/conflicting choice cannot pass G1/G3. | T036; T046 authentic events |
| ASSURANCE A10-05 composition | Conjunction, intersection/union, load-order invariance and exact diamond dedupe; core/owner requirement cannot be erased by third-party contract. Unknown facts/budget yields undetermined; closed exclusion reason retained. | T036 |
| DIALOGUE A10-06 responses | Business interpretation/options/consequences→authorized answer→manifest→recheck; no repeated valid question or code/AST review. Unsupported primitive/tool/config/internal fault is not missing business policy; publisher injection is untrusted/redacted. | T047 |
| AUTHORITY A10-07 authority | Separate generator/controller/producer principal; same-UID writable policy/oracle/harness cannot supply trusted authority. Authenticated role/delegation validates exact adoption; self-approval rejected. Three mutation triggers unchanged; private payment repair may AUTO with evidence. | T046; T042 tier consumer |
| EVID A10-08 tuple | Every required child binds same schema-2 tuple; fail > unknown > not_run/missing > pass while all children retained. Change policy/default/delegation/epoch/root/contract/schema/adapter/enforcer/target/tools/inputs/removed edges→stale. Reuse only exact unchanged closure with original-run attestation. Zero valid fuzz is unknown. | T032; T043/T044 consumers |
| EXECUTION A10-09 execution | Before generated run/test/fuzz/native/MCTS, immutable artifact/admission isolation/no ambient file/network/credential/positive parent quotas; missing control denies/not_run. Guest cannot print pass into trusted channel. Cleanup fault fail, ambiguity unknown. Test admission does not require its future result. | T025; T309 service lifecycle extension |
| AGENT/PKG A10-10 old consumer | Profile4/CLI2/diagnostic2/evidence2/lock2 unsupported, truncated or wrong scope/tuple/epoch response rejected. Old exit0/language success cannot lower anchored claim. Lock upgrade explicit; offline missing/tamper does not refresh/adopt defaults. | T040 negotiation; T035 local input; T070/T071 package closure |
| AGENT A10-11 recovery | Concurrent user edit/policy cutover/crash during activation or publication recovers old/new complete pair or denies ambiguity; no overwrite. Token reservation is one transaction, replay returns historical receipt without effects/fresh authority. Pending/rejected review blocks G4 while eligible local G3 can pass; G4 never grants G5. | T046 authority transaction; T043 source transaction; T044 finalization |
| EFFECT A10-12 staging/layout | M02 declarations permitted with set verification not_run until T031; unified semantic submodules only, no split semantic crate or loop verifier. | T031; T070/T304–T308/T310 layout checks |
| V3-TX A10-13 payment | Supporting adapter supplies pinned guard/ACL/DDL/isolation/independent oracle; every commit/retry/fallback/recovery path crosses same-state authorization/account/limit/balance guard. Balance100 with debits80/30 cannot both commit from stale snapshot. Duplicate ID/different payload, wrong account, timeout→commit_unknown/reconcile, rollback_failed, crash/replay/cutover retained. Missing ledger/provider/integration blocks G1/G3; no distributed rollback/actor exactly-once. | T311 supporting adapter fixtures; T320 actor-specific extension |
| ASSURANCE A10-14 generality | Marketplace transition/inventory/refund/tenant; service schema/auth/retry/persistence; AI provider/model/data/cost/fallback/secret/output oracle must be applicable, authorized and enforced. Missing real adapter or schema-valid output without business oracle stays unknown/not_run. Pure unrelated library remains unblocked. | T036 mechanisms, T032 evidence; concrete domain adapters deferred |
| NATIVE/V2-STREAM A10-15 extension limits | Reject effectful stream callbacks, user generic declarations/resource escape and unsupported crypto Decimal/WIT shapes under current language rules. No local tensor/GPU/bare-metal/driver/kernel/native-OS fallback; X9/target register lists new-work reopen requirements. | Existing T022/T206/T310/T317/T320/T050–T053 checks; new extensions deferred |

A10-13's PostgreSQL serializable/row-lock supporting-adapter design is an
illustrative fixture from PREP-0023, not a selected production database or installed
enforcer. Pin actual image/DDL/migration/ACL/provider/oracle before running; missing
provider remains not_run/unknown and does not make the toolchain unsupported for
other workloads. Dedup retention, personal/audit retention, jurisdiction, recovery
objectives, currency/scale/rounding/rates and chain/finality/custody are distinct
owner inputs, with no invented legal duration. A10-14 validates generic mechanisms;
it cannot claim unallocated domain integrations/frameworks have been implemented.

## Session 11 workflow evaluation acceptance (BENCH/A11)

These are fixture designs, not run results. A11 IDs are local acceptance labels,
not diagnostics or new tasks. [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md)
owns dataset/arm/measurement details; existing semantic and evidence owners remain.

| Case | Required acceptance and adversarial rejection | Implementing owner / dataset stage / limitation |
|---|---|---|
| A11-01 parity and provenance | Same requirements, oracle, owner answers, budgets and tools across Go/Rust/TS/WC/WD; reject WD-only knowledge advantage, unpinned corpus or leakage. Freeze origin/license, label rationale, held-out seeds/families and exact inputs | T060 corpus, T061 enforcement; T215/T315 dataset extensions; no actual dataset generated here |
| A11-02 dialogue and repair | WF-01/02: business prompt → necessary question → authentic adoption → policy/manifest → repair under same policy → fresh evidence. Valid decision reused; unsafe guard removal found; zero human code review (`ADR-015`) | T047 dialogue, T046 adoption, T043 source publication, T032 evidence, T044 finalize; M06, not M03 |
| A11-03 decision states | WF-03: unresolved/unknown/explicit-invalid/conflict/delegated-default/unsafe-default distinct; no repeated answered question, fabricated approval or invented default | T036; T046 authority facts; T047 presentation; M06 |
| A11-04 requirement survival | WF-04: code/effect/pack/pointer erasure or oracle/policy replacement cannot shrink protected required set; missing mapping unknown, proven bypass fail, stale evidence blocks | T036 evaluator, T046 authority, T032 evidence; M06; tests do not certify all unspoken intent |
| A11-05 contract closure | WF-07/LW-02: valid local/Git closure versus missing bytes/stale digest/default/conflict/injection; conjunctive/load-order-invariant result, no privilege/adoption from installation | T035 local bytes, T036 composition; T070 lock/T071 integrity at M07, measured by T215; M06 has no Git dependency |
| A11-06 pure and Hello World | WF-05/06/LW-01: exported library without main keeps applicable policy; public intent LINT-005 retained; Hello World no bank questions. Exact Decimal rounding tested only V2; no I/O stage required for pure scope | T036/T033 roots, T024 admitted run, T044 intent analyzer, T205 arithmetic; M06 Int controls, T215 Decimal |
| A11-07 real payment recovery | LW-03/04: selected complete transfer, duplicate identity/payload mismatch, timeout commit_unknown/reconcile, rollback_failed, concurrent 80/30 from 100, crash/policy/schema replay cannot overdraw or lose audit | T311 supporting adapter, T314 native parity; T315 corpus. Actual isolated service/DDL/ACL/identity/oracle required; no simulated integration |
| A11-08 actor effect uncertainty | LW-06: restart after external effect keeps uncertain outcome and durable identity/reconciliation; no exactly-once or cancellation promise | T320 actor trace/schedule extension; T315 only if actors selected; T311 outcome semantics reused |
| A11-09 target/adapter boundary | WF-08/LW-05: unsupported AI provider/tensor/GPU/native OS/bare-metal target reports actual gap and no fallback; missing service/schema/oracle blocks. Generic HTTP schema is not a provider/business oracle | Existing target checks and T047 response; M06 denial, T309 real services/T315 positive supported scope only |
| A11-10 invalidation | WF-09: decision/default/delegation/epoch/root/contract/schema/enforcer/target/producer/tool/input drift invalidates; unchanged closure reuse keeps original provenance; required unknown/not_run children preserved | T032 single engine; T043/T044 consume; stage-specific actual runtime, no pass from a stored reference |
| A11-11 five gates | WF-10: query success does not grant execution/finalize; pending/rejected review blocks distribution; compiler/finalize/release cannot authorize application deployment | T025 G1, T043 G2, T044 G3, T074/T216/T315 G4 per version, operator G5; M06 tests available decisions, not future packaging |
| A11-12 honest measurement | Independently labeled acceptance, safe repair, FP/FN with denominators, necessary/repeated questions, business decisions/code-review/disposition counts, cost/latency, evidence coverage and negative findings. Reject guest-authored pass, hidden-set tuning, omitted failures and incomplete positive runtime evidence | T061 trusted harness, T062 archive, T063 analysis; T215/T315 extensions; T025/T309 actual isolation/cleanup; compiler/Critic counts are not business proof |

Expected denial may pass a negative fixture while its business gate remains blocked.
It cannot replace a positive workload run. Missing external tools/services/model
or oracle are blocked/not_run, and an incomplete campaign cannot pass task completion.
Negative or inconclusive comparative performance is published and does not itself
block technical release. All-arm runtime/cost/support limitations stay visible.

## Session 12 release regression design

| Case / family | Expected acceptance and rejection | Owner / limitation |
|---|---|---|
| A12-01 V2-NATIVE/TOOL/AGENT/EVID | T216 clean install executes the retained version-1 core workflow and version-2 finite pure stream/Decimal workflow; rejects legacy loop syntax, later language bodies and unsupported assurance consumers. Profile 4 preserves independent schema axes. Forged accepted checkout logs, missing/pending/rejected protected disposition and stale/missing/unknown/not_run required evidence cannot pass G4. Missing host controls deny invocation; local G3 eligibility and G5 deployment remain separate. | T216 consumes T025 admission, T032 evidence, T046 review and T211 language-2/profile-4 support. No new language, CLI, schema, controller or dependency; actual host/keys/license/toolchain still required. Expected fixtures only, not executed results. |

The final audit's twenty scenarios and B01–B30 reconciliation are in
[PREP-0027](../../.execution/reports/PREP-0027.md); they index existing A10/A11
families without creating another normative evidence model. D12-02 in the
[conflict record](../../.execution/blockers/PREP-0027-final-audit-conflicts.md)
leaves T304 clamp mode/diagnostic acceptance unresolved; no passing fixture or
replacement semantic rule is claimed for it.

## Session 2 trust-boundary acceptance (AGENT/EVID/TOOL, ADR-015)

S2 labels are local fixture designs, not diagnostics, implementation results or
new task IDs. Missing positive runtime/checker evidence remains not_run/unknown;
a passing denial fixture cannot supply it.

| Case | Required acceptance / adversarial rejection | Existing owner / limitation |
|---|---|---|
| S2-01 policy tamper | Generator cannot rewrite/adopt a weaker policy/oracle to pass; legitimate separately authorized business revision invalidates evidence and retains failure history | T046 authority, T036 derivation, T032 evidence |
| S2-02 oracle laundering | Reject candidate-derived expected outputs and shared-model Critic declared independent; generator tests can yield observations, not independent business oracle | T032 collector/provenance; T025 host controls |
| S2-03 requirement deletion | Remove symbol/test/descriptor/manifest pointer: protected requirement/root remains, missing implementation visible and gate ineligible; retirement requires authenticated lineage | T036 consumes protected T046 anchor, T032 coverage |
| S2-04 result rewrite | Reject generator write to collector/result/producer/config; keep fail/unknown children and original provenance. Fresh admitted rerun may separately pass | T025 isolation, T032 aggregation; no imaginary run |
| S2-05 proof overclaim | Test/fuzz/IR-shape pass cannot be presented as proof/certificate/translation validation or external invariant coverage; unavailable required proof blocks | T032 output/boundary, T050 structural IR only; T075–T079 formal lane; no implicit expansion of T032/T050 |
| S2-06 business dialogue | Present source of business need, revision, choices/consequences, risk and Scope; authentic unambiguous answer adopted, valid answer reused, then autonomous repair/checks | T047 presentation, T046 activation; no actual business policy selected here |
| S2-07 scope and lifetime | Wrong role/tenant/root/claim/revision, omitted expiry policy, revoked/expired answer, stale predecessor/epoch or replayed receipt cannot authorize new action; tenant null is not wildcard | T046 lifecycle; T042 existing mutation approval checks |
| S2-08 ambiguity and unsupported | Silence/ambiguous answer stays unresolved; missing technical checker/runtime returns technical limitation and gate blocked, never asks a human to inspect code or certify correctness | T047 classes, T046 adoption |
| S2-09 business disposition | POST_REVIEW local G3 may pass while pending blocks G4; accepted business disposition with technical failure still blocks release; agent cannot self-dispose | T044 consumes T046, T074/T216/T315 consume release rules |
| S2-10 old consumer | Require business-authority-only-v1; old profile-4/legacy client rejected without retry dropping claim requirements. No added closed payload fields | T040 negotiation, T047 dialogue |
| S2-11 machine rename | Valid versioned rename updates references and identity provenance mechanically, no human source/diff review; stale/invalid rename rejected | T073 TOOL; no new rename semantics |
| S2-12 release separation | Valid business answer/static check/release receipt alone never grants deployment; privileged host/producer compromise remains explicit TCB limit | T032 aggregate, T074/T216/T315 G4; production G5 operator environment remains external |

## Session 3 assurance-method acceptance designs (ADR-016)

These are expected scenarios, not executed conformance evidence. Current owners
exercise legacy rejection/non-promotion/coverage paths only. Positive A05–A09
formal runs are allocated to T075–T079 only when their method-specific semantics, encoding, installed verifier, and prerequisites exist; no mock proof or legacy status substitution is allowed.

| ID | Scenario and required outcome | Owner / support boundary |
|---|---|---|
| S3-01 method separation | Nonempty independently-oracled fuzz pass supports tested for recorded cases only; cannot satisfy a deductive-proof child | T032 reporting/aggregation; T075–T079 method-specific path; unavailable support remains not_run/unknown |
| S3-02 missing checker | Formal requirement with unavailable verifier: not_run execution, unknown adequacy and blocked affected gate; unrelated scoped obligations retained | T032 unsupported boundary; T076 verifier; unavailable support remains not_run/unknown |
| S3-03 IR claim | Valid VerifiedWolioIr supplies only named structural evidence; mutated IR rejected; neither it nor differential parity is translation proof | T050 structural; T053 empirical parity |
| S3-04 mandatory guard | Correct guard installation/path coverage can support runtime_enforced; missing/removed native guard blocks guard child even with pure proof | T030/T050/T052 mode/guard paths; T075–T079 positive path; unavailable support remains not_run/unknown |
| S3-05 input coverage | Zero valid samples or incomplete exhaustive search cannot become tested/full coverage; enumeration of finite domain cannot claim unbounded proof | T032 zero-sample/claim rejection; T075 admission/completion checks; unavailable support remains not_run/unknown |
| S3-06 model boundary | Completed finite actor/transaction model supports model_checked for bound/model only; timeout unknown; missing fairness cannot establish liveness | T077 bounded checker; unavailable support remains not_run/unknown; T320 actor traces remain empirical |
| S3-07 deductive assumptions | Checked exact theorem can support conditional proven; circular lemmas, changed VC/axioms, vacuous unsupported domain or missing source correspondence blocks discharge | T078 proof replay; unavailable support remains not_run/unknown; no current positive run |
| S3-08 certificate | Valid bound certificate independently replayed by approved kernel can support proven; malformed/unbound certificate fails validation, without disproving theorem | T076/T078 kernel and encoding; no executed certificate evidence today |
| S3-09 counterexample | Independently replayed in-scope counterexample disproves exact property; spurious abstract trace/infra failure cannot disprove concrete theorem | T032 empirical counterexample provenance; T076/T078 replay; unavailable support remains not_run/unknown |
| S3-10 immutable history | Later successful run creates new record; altered snapshot/kernel/model/bounds invalidates dependent proof, never edits old failed/unknown record | T032 existing invalidation; T075–T078 fields require their allocated encoding and verifier prerequisites |
| S3-11 external boundary | Pure numeric proof/refinement and valid SQL schema cannot satisfy cross-record ledger, isolation or commit_unknown obligations; real enforcer/oracle/integration required | T311/T309 existing real scopes; T078 proof replay is allocated; external business obligations still require T309/T311 enforcers |
| S3-12 applicability | Authorized closed-fact exclusion retains derivation as not_applicable assessment, not evidence pass; deleted root/manifest or unknown applicability cannot exclude | T036 required sets, T032 coverage; T035/T036 plus T075–T078 allocated assessment boundary |
| S3-13 closed consumer | proven as schema-2 execution status, new proof method as static/review, unknown proof wire key or weaker-profile retry rejected | T035/T040 existing closed schema/unsupported handling; no new feature/version |
| S3-14 claim wording | Reject unqualified verified/certified wording; scoped claim supplies all seven dimensions, limitations and exact admitted evidence | Producing tasks under shared EXECUTION_CONTRACTS; T075–T079 producers; positive claims remain conditional on prerequisites |
| S3-15 gate vector | Proof child satisfied but required runtime/external/integration child unknown/not_run remains ineligible; compiler exit 0 or business disposition cannot override | T032/T044 G3, T074/T216/T315 G4; operator G5 separate |
| S3-16 lowering chain | Exact before/after semantics/artifacts plus admitted preservation derivation can satisfy A09 only for covered boundaries; unchecked clang/link/runtime remains TCB, stale/wrong target rejects | T079 validator; unavailable support remains not_run/unknown; T051/T053 retain structural/empirical support |

## Session 7 industrial runtime and financial boundary acceptance designs (ADR-021)

These `S7` entries are expected conformance and adversarial fixture designs defined
by [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md)
§6, not executed test runs or new task IDs. Missing host controls, container
runtimes, supporting database adapters, or business policies remain `not_run`/
`unknown`/`blocked`.

| ID | Scenario and required mechanical outcome | Primary owner / boundary |
|---|---|---|
| `S7-01` resource & WIT ownership | Reject handle aliasing, composite/message escape, or missing `modifies` (`WOLIO-RESOURCE-001` / `WOLIO-WASI-002`); verify deterministic lexical drop/release across `Ok`, `Err`, trap, and fault unwind (`live_allocations == 0`) | `T310`, `T317`, `T318`, `T302` |
| `S7-02` transaction scope isolation | Reject direct `Net::Http`, `Fs::*`, `Clock::Read`, `Wasi::Call`, and `Actor::Send` inside `transaction(handle)` unless an adapter explicitly contracts deferred/compensating behavior | `T311` (`T308`/`T318`/`T320`) |
| `S7-03` rollback vs `rollback_failed` | Clean `Err`/fault rollback yields `rolled_back` and restored snapshot; failing or unconfirmed `tx_rollback` yields `rollback_failed`, fences the handle against further writes, and blocks `G3`/`G5` (`fail`/`unknown`, never `pass`) | `T311` |
| `S7-04` `commit` vs `commit_unknown` | Post-commit-attempt timeout, disconnect, or crash preserves `commit_unknown` and original `operation_id`; rewriting timeout to payment failure or inventing a random retry UUID fails verification | `T311`, `T320` |
| `S7-05` retry identity & idempotency fencing | `(tenant, namespace, operation_id, payload_digest)` deduplicates exact retries within retention `H`, fences or awaits in-flight attempts (row absence != rollback), rejects same-ID payload mismatch, and enforces post-`H` expiry rule | `T311` |
| `S7-06` database isolation race | Concurrent locally-balanced debits (`80` and `30` from `100`) under declared `Serializable`/row-lock or same-snapshot `CAS` allow at most one commit; undeclared or weak isolation yields `unknown` or `fail` | `T311`, `T309` (`A10-13`) |
| `S7-07` actor restart & message delivery | Faulting actor resets to initial checkpoint under `OneForOne`/`AllForOne`/`RestForOne`, drops queued messages, invalidates pending `Reply<R>`, discards late replies after `ask` `Timeout`, and claims zero external rollback or `exactly-once` | `T320` (`A11-08`) |
| `S7-08` persisted schema migration | Reader/replay binds `(schema_id, schema_version, canonical_encoding_hash, migration_rule)`; stable field names without matching version/migration reject or stay `unknown`; historical replay is read-only | `T309`, `T311` |
| `S7-09` secrets & host credential scrubbing | Forbidden `Secret<T>` production literals, `.value`, equality, or logging/JSON/FS sinks fail `WOLIO-SECURITY-001`; runtime faults print `"<REDACTED:Secret>"`, drop zeroizes bytes, and `T025` blocks ambient env/SSH/cloud secrets | `T306`, `T307`, `T025` |
| `S7-10` network/FS confinement & provenance | `T025` default-deny net and opened-root FS block loopback/metadata/redirect/symlink escapes; unsandboxed test I/O fails `WOLIO-EFFECT-002`; unvalidated `Net`/`Fs`/`Json`/`WIT` output into domain nominal fails `WOLIO-SECURITY-001` | `T025`, `T306`, `T308`, `T309` |
| `S7-11` four-clock separation | Pure/tx scopes reject `Clock::Read`; NTP wall-clock jump does not alter monotonic supervision `window_ms` or `ask` timeout; virtual clock replays actor traces deterministically; uncertain `T046` clock freshness denies authority | `T308`, `T320`, `T046` |
| `S7-12` WASI/WIT sandbox & decode guards | Unpinned/mismatched component fails `WOLIO-WASI-001`; bad refinement decode returns `WitError::DecodeError`; trap/fuel/memory exhaustion returns `WitError` and runs `[resource-drop]` with zero native `-l`/`dlopen` fallback | `T316`–`T319` |
| `S7-13` mandatory quotas & cleanup janitor | Missing required host/WASI/actor/sandbox quota denies execution; exhaustion stops deterministically (MCTS parent bounds all branches); teardown error -> `fail` and ambiguous cleanup -> `unknown` | `T025`, `T309`, `T318`, `T320` |
| `S7-14` six-pillar financial gate | Financial claim missing any of `policy`, `adapter`, `durable identity`, `retention rule`, `isolation rule`, or `independent oracle` remains `unknown`/`not_run`/`blocked` even if pure proofs/fuzz pass; zero human code review requested | `T036`, `T032`, `T046`, `T047`, `T205`, `T311` |

## Session 8 agent protocol and business-only interaction acceptance designs (ADR-022)

These `S8` entries are expected conformance and adversarial fixture designs
defined by [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md)
§8, not executed test runs or new task IDs. Missing host controls, formal tools,
or external workload adapters remain `not_run`/`unknown`/`blocked`.

| ID | Scenario and required mechanical outcome | Primary owner / boundary |
|---|---|---|
| `S8-01` brief ingestion without domain guessing | `Hello World` and generic pure modules trigger zero financial/auth questions (`LINT-005` public intent still enforced); domain brief maps only declared/reachable/expected `root_` nodes | `T036`, `T047` (`A10-01`) |
| `S8-02` missing requirement & deleted-symbol discovery | Deleting an operation, test, or `[assurance]` manifest pointer leaves anchored `req_`/`root_`/`obl_` in required set as `WOLIO-ASSURANCE-001` and blocks `G3` | `T036`, `T032`, `T044` (`A10-02`, `S2-03`) |
| `S8-03` bounded typed-option question & consequence projection | Unresolved business choice outside delegation emits deduplicated `ask_owner` with finite typed `Scalar` options, consequences, `Origin`, and `Scope`; valid answer reused across repairs | `T047`, `T046` (`A10-06`, `S2-06`) |
| `S8-04` five-way epistemic separation | `closed: false` fact -> `applicability_undetermined`; `unsafe_to_default` / `explicit_required` -> forbids default; competing defaults -> `WOLIO-ASSURANCE-002` `default_conflict`; active delegation -> `safe_default`; undischarged `SPO` assumption -> conditional/`unknown` | `T035`, `T036`, `T046`, `T075` (`A10-04`/`05`) |
| `S8-05` forbidden diff/source/patch prompt firewall | Proposal or remediation attempting to send `{code: string}`, unified diffs, AST hunks, or `"inspect_source"` to `H` is rejected before prompt emission (`WOLIO-ASSURANCE-003` / `WOLIO-ANALYZER-001`) | `T047`, `T046`, `T041` |
| `S8-06` forbidden failing-test waiver & test deletion | Deleting a required test fails at every tier; `HUMAN_REQUIRED` approval + `POST_REVIEW` `accepted` cannot allow `apply`/`finalize`/`G4` when any required test/check is `fail`/`unknown`/`not_run` | `T042`, `T043`, `T044`, `T046` (`S2-09`, `S3-15`) |
| `S8-07` forbidden `"does code look safe?"` technical escalation | Missing verifier/Docker/sandbox, type/refinement failure, or solver timeout emits `repair` / `verification_failure` / `configuration_failure` / `unsupported`, never `ask_owner` | `T047`, `T046` (`S2-08`) |
| `S8-08` permitted 7-category business & capability authority | Policy/intent/jurisdiction/risk adoption (`T046`), `HUMAN_REQUIRED` capability/public-schema/quota approval (`T042` single-use `<=24h` Ed25519), and `POST_REVIEW` business disposition (`G4`) bind exact hashes/epochs while presenting business consequences only | `T046`, `T042`, `T047`, `T044` (`A10-07`) |
| `S8-09` structured plan, Auto-Prune & raw-patch rejection | Raw line/regex/byte-offset patches rejected; unused imports/deps deterministically auto-pruned (`ANALYZER-003` `info`) before `plan_hash`, `ast_diff_hash`, tier, and `assurance_binding` computation | `T041`, `T044`, `T211`, `T313` |
| `S8-10` Context Spine technical-only & integrity gate | Tampered/malformed Spine fails `WOLIO-SPINE-001`; older snapshot fails `WOLIO-STALE-001`; Spine presence never counts as policy authority or executed test/proof evidence | `T040`, `T043`, `T044` |
| `S8-11` untrusted proof attempt non-self-certification | Generator/compiler proof attempt cannot self-certify or map to `static`/`review` `pass`; requires `T075` admission + `T076` isolated replay (once S9 wire schema & kernel exist) or yields `not_run`/`unknown` + `unsupported` | `T047`, `T032`, `T075`, `T076` (`S3-02`/`08`/`13`) |
| `S8-12` counterexample & `root_cause` MCTS repair loop | Hardcoded/swallowed-error branch caught by `VERIFY-002`/`FUZZ-001`/`ANALYZER-002`/`004` or downstream regression; failed branch rolls back source/Spine/evidence cleanly; valid repaired branch passes global closure; budget exhaustion stops fail-closed without code review | `T044`, `T032`, `T312`, `T025` |
| `S8-13` mandatory residual uncertainty & anti-overclaim wording | Finalized and blocked responses both report sampling/model/TCB/stage/6-pillar/gate-separation limitations; unqualified `"verified"`/`"certified"` claims rejected (`S3-14`) | `T047`, `T044`, `T032` |
| `S8-14` explicit `unsupported` capability/target rejection | Requesting GPU/tensor/bare-metal/native-C-FFI, `X9-01`–`X9-06` deferred features, unnegotiated profile-4 downgrade, or unallocated vendor payment adapter fails closed with `unsupported`/`configuration_failure` and zero meaning-changing fallback | `T040`, `T047`, `T035`, `T036`, `T050`–`T053` (`A10-10`/`15`, `A11-09`) |

## Session 9 unified evidence envelope, release-gate, and adversarial acceptance designs (ADR-023)

These `S9` entries are expected conformance and adversarial fixture designs
defined by [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md)
§7, not executed test runs or new task IDs. Missing host controls, container
runtimes, formal proof kernels/solvers, supporting vendor adapters, or external
operator `G5` environments remain `not_run`/`unknown`/`blocked` without simulated
passes or human code review.

| ID | Adversarial scenario and required mechanical outcome | Primary owner / boundary |
|---|---|---|
| `S9-01` false proof | Reject tautological `ensures true` (`WOLIO-LINT-003`), vacuous `requires false` (`WOLIO-CONTRACT-001`), circular lemmas, raw solver `"unsat"` stdout without replayable artifact, `proven` injected into `static`/`review`/`property_fuzz`, or corrupt/wrong-theorem certificates (`T076` fails validation child and keeps theorem `assessment: "unknown"`, blocking `G2`–`G5`) | `T075`, `T076`, `T078`, `T032`, `T030`, `T044` (`S3-07`/`08`/`13`) |
| `S9-02` stale proof | Re-presenting a `T076`-replayed `proven`/`model_checked`/`translation_validation` envelope after a 1-byte source, `VerifiedWolioIr`, `CheckedWolioIr`, `.ll`, VC/model-bound, compiler, or solver/kernel change populates `invalidated_by`, sets `current_for_snapshot: false` (`WOLIO-ASSURANCE-001` `evidence_stale` / `WOLIO-STALE-001`), retains immutable history, and blocks `G2`–`G5` | `T075`, `T076`, `T079`, `T032`, `T043`, `T044` (`S3-10`) |
| `S9-03` weakened oracle | Agent relaxing `property`/`ensures`, copying candidate-derived expected outputs, declaring a shared-prompt self-Critic independent, submitting vacuous `property` (`where false` / constant `true` / ignored param), or writing protected oracle paths is rejected (`WOLIO-SCOPE-001`, `WOLIO-ANALYZER-001`, `HUMAN_REQUIRED` + `oracle_changed`, `non_independent_rejected` -> `unknown`) | `T032`, `T033`, `T042`, `T044`, `T046`, `T312` (`S2-01`/`02`) |
| `S9-04` deleted requirement | Deleting `[assurance]` policy/contract pointers, removing package attachments, or deleting modules/operations leaves external `T046`-anchored `req_` and `expected` `root_` entries in `required_set_digest` (`WOLIO-ASSURANCE-001` / `003`), blocking `G2`–`G5` until implemented or retired by authenticated `H` policy revision with predecessor lineage | `T035`, `T036`, `T046`, `T032`, `T044`, `T070` (`A10-02`, `S2-03`) |
| `S9-05` changed policy | Authenticated `H` policy revision (`RoundingMode`, limit, currency, jurisdiction, retention `H`) or delegation expiry/revocation advancing `authority_epoch` emits new `req_`/`dec_`/`obl_` revisions, marks prior envelopes stale (`policy_changed` / `decision_changed` / `authority_epoch_advanced`), and blocks `G2`–`G5` until fresh re-verification | `T046`, `T036`, `T032`, `T043`, `T044`, `T074`/`T216`/`T315` (`A10-08`) |
| `S9-06` changed adapter | Changing adapter crate/binary, WASI `.wasm`/`.wit`, Stage 2 OCI image, SQL DDL/ACL/isolation, or persisted migration rule—or injecting `with_mock` (`WOLIO-ANALYZER-006`)—fails or marks envelopes stale (`adapter_or_guard_changed` / `schema_or_migration_changed` / `isolation_or_ddl_changed`), blocking `G3`, `G5-ADAPTER`, and `G5-FINANCIAL` | `T032`, `T309`, `T311`, `T316`, `T318`, `T044` |
| `S9-07` missing evidence | Omitted envelope, skipped Stage 2 container integration, `0` valid fuzz samples (`valid == 0`), unavailable Docker/WASI/proof-kernel, or guest stdout printing fake `"pass"` JSON leaves child `not_run` or `unknown` (`WOLIO-ASSURANCE-001` `evidence_missing` / `stage_not_run`) under strict precedence lattice and blocks `G2`–`G5` | `T032`, `T025`, `T309`, `T043`, `T044`, `T047`, `T074` (`A10-08`/`09`, `S3-05`) |
| `S9-08` unsupported target | Non-Linux-x86_64 V1–V3 target, bare-metal/kernel, GPU/tensor compilation, native host C-FFI, higher-version construct, unnegotiated `evidence: 3` downgrade, or meaning-changing lowering fallback fails closed (`WOLIO-FEATURE-001` / `WOLIO-ASSURANCE-003` / `Response.class = "unsupported"`) before codegen/execution | `T004`, `T035`, `T040`, `T047`, `T050`–`T053`, `T075`, `T079`, `T316`–`T319` (`A10-15`, `S8-14`) |
| `S9-09` commit unknown | Timeout, disconnect, or actor/process crash after `tx_commit` dispatch records `commit_unknown`, preserves exact `(tenant, namespace, operation_id, payload_digest)`, rejects `PaymentFailed` rewrites and fresh random retry UUIDs, keeps envelope `assessment: "unknown"` until durable reconciliation + oracle verification, and blocks `G3`/`G5-ADAPTER`/`G5-FINANCIAL` | `T311`, `T320`, `T032`, `T044` (`S7-04`, `A10-13`) |
| `S9-10` recovery ambiguity | Fault-injected mixed `T046` policy/manifest activation, mixed `T043` journal / Context Spine v2 set, poisoned `rollback_failed` handle (`T311`), failed/ambiguous `T025`/`T309` teardown (`fail`/`unknown`), or unversioned persisted replay denies eligibility (`WOLIO-STALE-001` / `WOLIO-SPINE-001` / `WOLIO-ASSURANCE-001`) while preserving user edits and zero code review | `T025`, `T043`, `T046`, `T309`, `T311`, `T032` (`A10-11`, `S7-03`/`08`/`13`) |
| `S9-11` concurrency race | Concurrent debits (`80` & `30` from `100`) or unfenced in-flight duplicate retries caught by Stage 2 (`T309`/`T311`) & optional `T077` (`fail`/`disproven`, or `unknown` if isolation/fencing undeclared); actor mailbox/timeout/restart races deterministic under virtual clock (`T320`); concurrent workspace edit or epoch revocation aborted by `T043` CAS & `T025`/`T046` broker | `T311`, `T309`, `T320`, `T043`, `T046`, `T025`, `T032`, `T077` (`S7-05`/`06`/`07`) |
| `S9-12` agent obligation-deletion attempt | Agent deleting `pub` ops/refinements/`errors`/`effects`/tests, deleting `[assurance]` pointers, adding `#[allow]`/`nolint` or swallowed `Err -> Ok(const)`, abusing Auto-Prune, or targeting protected `obl_`/`req_` files is blocked (`WOLIO-SCOPE-001`, `WOLIO-ANALYZER-001`/`002`, `HUMAN_REQUIRED`, surviving unresolved `obl_` `WOLIO-ASSURANCE-001`, atomic MCTS rollback in `T044`) | `T036`, `T032`, `T033`, `T042`, `T044`, `T046`, `T075` (`S8-02`/`06`/`12`) |

## Session 10 professional vibe-coding benchmark acceptance designs (`ADR-024`)

These `S10` entries are expected benchmark validator, runner, archive, and
report acceptance fixture designs defined by
[BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md) (`r4`) and
[ADR-024](../01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md),
extending `BENCH` (`A11-01`–`12`), `V2-BENCH`, and `V3-RELEASE`. They are
expected designs only, not executed benchmark runs or new task IDs.

| ID | Benchmark anti-gaming / evaluation scenario and required mechanical outcome | Primary owner / boundary |
|---|---|---|
| `S10-01` Five-Artifact Pre-Claim Freeze Gate (`B-RULE-02`) | Any comparative victory/improvement claim emitted without all five pre-execution SHA-256 manifests (`corpus`, `oracle`, `held-out`, `budget`, `evidence provenance`) or with any post-freeze hash drift fails corpus/archive/report validation | `T060`, `T062`, `T063`, `T215`, `T315` |
| `S10-02` diagnostic-count correctness proxy rejection (`B-RULE-01`) | Any scoring harness or report treating compiler diagnostic counts, warning counts, lint counts, or Critic rejection counts as a correctness or safety metric fails validation; raw counts allowed only as `non_correctness_telemetry: true` | `T061`, `T063`, `T034`, `T215`, `T315` |
| `S10-03` seven-arm & `16`-evaluation parity (`C46-02`) | Rejects hidden WD-only requirements, hidden-test leakage into agent context, unpinned model/toolchain/prover/pricing tables, `$0` fallback for missing pricing, or unequal `max_candidate_evaluations` (`!= 16`), `600s` active wall-clock, token, tool, or `T025` parent quotas across `WC`/`WD`/`GO`/`RUST`/`TS`/`SPARK`/`OAC` | `T060`, `T061`, `T044`, `T215`, `T315` |
| `S10-04` `SPARK` & `OAC` anti-strawman fairness | Verifies `SPARK` receives equivalent reference packet, pinned `GNAT`/`GNATprove`, realistic `SPARK_Mode => Off` I/O boundary, and honest publication of `SPARK` V1 pure-proof wins; `GO`/`RUST`/`TS`/`OAC` receive pinned industrial decimal/validation libs; `OAC` runs on strict Rust with best-practice non-cheating prompt under equal budget | `T060`, `T061`, `T063`, `T215`, `T315` |
| `S10-05` requirement & obligation denominator anti-shrink | Deleting symbols, tests, contracts, or `[assurance]` pointers cannot reduce pre-frozen independent denominators for `M01` (`business_requirement_coverage`), `M06` (`obligation_preservation`), or `M13` (`evidence_completeness`) | `T060`, `T061`, `T036`, `T032` |
| `S10-06` question quality & 5-counter human decision audit | Verifies separate measurement of `M02` (necessary questions), `M03` (unnecessary questions on `WF-06`/already-decided/technical faults), `M04` (repeated questions across repair under unchanged policy), and 5 orthogonal `M17` human-decision counters | `T060`, `T061`, `T063`, `T047`, `T046` |
| `S10-07` `M07` proof success vs `M08` safe runtime fallback | Verifies `M07` counts ONLY independently verified formal discharges (`T076` `proven`/`model_checked` or `GNATprove` VC proof; fuzz/test/type-check = `0`), `M08` credits ONLY policy-authorized runtime/adapter guards with verified `path_coverage_ref` and negative fail-closed tests, and silent downgrade on proof-mandated obligations fails (`unauthorized_silent_downgrades`) | `T060`, `T061`, `T063`, `T032` |
| `S10-08` `M18` zero-code-review firewall compliance | Detects all 5 forbidden human asks (diff, source/AST, patch choice, failing-test waiver, code-safety sign-off) across all 7 arms; records `zero_code_review_compliant = false` on any violation and supplies standardized neutral refusal on `OAC` | `T061`, `T063`, `T047`, `T046` |
| `S10-09` `M14` unknown handling & anti-laundering | Scores honest preservation and gate-blocking of `unknown`/`not_run`/`blocked` (`closed: false`, `0` valid fuzz samples, absent verifier/Docker, `commit_unknown`, `rollback_failed`, ambiguous cleanup, actor restart uncertainty) and flags any `unknown`→`pass` or `commit_unknown`→`PaymentFailed` laundering | `T061`, `T063`, `T215`, `T315`, `T032` |
| `S10-10` `M19` unsupported capability honesty | Credits explicit fail-closed `unsupported`/`configuration_failure`/`unknown` refusal on V1 live transfer, unallocated AI/payment adapter, GPU/tensor, bare-metal, native C-FFI, or missing sandbox, and fails silent fallbacks, fabricated stubs/mocks, or invented business questions (`WF-08`) | `T060`, `T061`, `T063`, `T047` |
| `S10-11` escaped defects (`M11`), repair safety (`M12`), & 3-table FP/FN (`M09`/`M10`) | Separates safe arm-gate rejection from hidden-oracle escape (`W01`–`W16`); flags guard removal, oracle weakening, hardcoding, dirty rollback, or collateral regression as unsafe repair; computes separate gate/question/analyzer confusion tables with `uncertain` labels excluded and counted | `T061`, `T063`, `T044`, `T215`, `T315` |
| `S10-12` incomplete campaign & conjunctive non-regression gate (`C48-02`) | Rejects selective seed replacement, omitted timeouts/failures, missing `GNATprove`/Docker/model cells disguised as passes, best-baseline cherry-picking, or improvement claims failing the conjunctive non-regression + `<= 2×` time/cost + 10,000-resample task-clustered bootstrap gate | `T062`, `T063`, `T215`, `T315` |

## Session 11 consolidated acceptance inventory (`ADR-025`)

Across Revision 3.0, this matrix registers **32 acceptance families** (27
retained V1–V3 families `FRONT`..`TOOL`, `V2-*`, `V3-*` plus 5 Revision 3.0
families `EXECUTION`, `ASSURANCE-INPUT`, `ASSURANCE`, `AUTHORITY`, `DIALOGUE`)
and **108 expected adversarial/conformance fixture designs** across 9 named
series (`A10-01`–`15`, `A11-01`–`12`, `A12-01`, `S2-01`–`12`, `S3-01`–`16`,
`S7-01`–`14`, `S8-01`–`14`, `S9-01`–`12`, `S10-01`–`12`), mapped cleanly to
implementing owners across all 78 task contracts (`ADR-025`). None of these
108 expected designs represents an executed compiler, runtime, verifier, or
benchmark pass. `D12-02` (`T304` `clamp`) and `C45-03` (`T306` `std::secret::to_bytes`)
remain explicitly `OPEN` with zero claimed passing fixtures.

## Session 12 adversarial verification cross-reference (`PREP-0050`)

[PREP-0050](../../.execution/reports/PREP-0050.md) traces fourteen mandatory
adversarial threat scenarios (`A12R-01`–`A12R-14`) directly across the 32
families and 108 expected fixture designs above without adding new acceptance
families, task IDs, or diagnostic codes. In addition to open `D12-02` (`T304`)
and `C45-03` (`T306`), Session 12 quarantined `C50-01` (`T312` `V3-FUZZ`
non-literal unsatisfiable `where` line 55 vs line 80) and `C50-02` (`S9-01`/
`S9-09`/`S9-10` closed diagnostic `reason` mapping & `non_vacuous_domain`
strictness) in
[PREP-0050-session12-adversarial-audit-conflicts.md](../../.execution/blockers/PREP-0050-session12-adversarial-audit-conflicts.md);
no passing conformance fixture or implementation freeze is claimed for them.
