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
| `BENCH` | Corpus/prompts/hashes/versions, 10 contract-and-protocol tasks across Wolio, Go, Rust, TS (5 seeds/task = 200 runs), paired bootstrap intervals | Timeouts/failures retained, no selective omission, no unsupported improvement claims (24-task algorithmic matrix evaluated in V2 `T215`) | `T060`–`T063` |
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
