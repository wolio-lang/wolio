`.blueprint/06-project-management/DELIVERY_PLAN.md`
# Complete V1–V3 delivery plan

Task status is execution data in `.execution/task-status.md`. Below is the
revision-3.0 candidate multi-generation work breakdown across V1 (`M01`–`M07`), V2 (`M08`–`M11`),
and V3 (`M12`–`M15`).

## 1. V1 Delivery (`M01`–`M07`, `[language] version = "1"`)

| Milestone | Ordered work units | Acceptance and verification |
|---|---|---|
| `M01` — Frontend | `T001` workspace/toolchain; `T002` lexer (with V1+V2+V3 reserved keywords); `T003` grammar/AST (incl. nominal `where`); `T004` JSON CLI/`init`/`check` | `cargo fmt --check`; `cargo clippy --workspace -- -D warnings`; `cargo test --workspace`; `FRONT` valid/invalid fixtures |
| `M02` — Executable Core | `T020` resolver/cycles/anti-orphan (`WOLIO-MODULE-001`); `T021` nominal & refinement types (`PositiveInt`..`SanitizedString`, `try_from`); `T022` `Result`/`Option`/`match`; `T023` `sym_` identities/graph; `T025` isolated host admission; `T024` interpreter/`run` | Execute pure examples; reject bad types/cycles/orphans; delete cache and reproduce graph; boundary arithmetic faults |
| `M03` — Trial | `T030` nominal refinement boundaries & optional `requires`/`ensures` via Adversarial Property Fuzzing; `T031` errors/effects/dependencies; `T035` local assurance input; `T036` required-set evaluator; `T032` `test`/`verify` runner & Critic property fuzzing; `T033` compatibility/`impact`; `T034` trial examples & pilot | All contract/refinement conformance cases; success/error/boundary tests; raw 6-task pilot; three sequential change cycles |
| `M04` — Agent | `T040` envelopes/query/replay/spine; `T041` plans/diffs; `T046` protected authority controller; `T042` scope/macro-capability tiers; `T043` transactional `apply`/journal; `T047` business dialogue; `T044` MCTS repair/`finalize`/analyzer/auto-prune | Complete `LOCAL_PROTOCOL_V1` and `ANALYZER` acceptance suites, including Context Spine, auto-prune, and MCTS state rollback |
| `M05` — Native | `T050` typed IR/`VerifiedWolioIr` verifier; `T051` LLVM lowering; `T052` C/runtime ABI; `T053` parity/`build` | Native and interpreter agree on outputs, fault categories, and violated refinement/contract clause IDs across all conformance fixtures |
| `M06` — Evaluation | `T060` 10-task workflow corpus; `T061` baseline runners; `T062` 5 paired seeds/task across five arms (250 runs); `T063` bootstrap analysis/report | Published prompts, hashes, model/tool versions, raw runs, and 10,000-resample 95% intervals; no selective omission (24-task algorithmic benchmark scheduled for V2 M11 `T215`) |
| `M07` — Toolchain and optional assurance | `T070` Git resolution/lock; `T071` SHA-256 integrity/cache/offline; `T072` formatter; `T073` LSP; `T074` Linux x86_64 archive; optional `T075` checked-IR/artifact admission, `T076` independent verifier, `T077` bounded model checking, `T078` deductive replay, `T079` translation validation | Core toolchain gates remain unchanged. Optional assurance lane has its own fixtures and method-specific prerequisites; it does not block V1 release unless a named policy requires that method. |

## 2. V2 Delivery (`M08`–`M11`, `[language] version = "2"`)

| Milestone | Ordered work units | Acceptance and verification |
|---|---|---|
| `M08` — V1 Bug-Fix Gate | `T201` triage & `BUG-*` regression suite; `T202` compiler/protocol/LLVM bug fixes; `T203` version-1 isolation lock | Zero open V1 P0/P1 defects; all `tests/conformance/regressions/BUG-*` pass; V1 snapshot hashes unchanged |
| `M09` — Streams & Data | `T204` V2 parser (`Stream` combinators, `fn` lambdas, `predicate`, `NonEmptyList`, rejecting legacy `bound`/`invariant`); `T205` `UInt`/`Decimal`/`Bytes`/bitwise; `T206` Functional Stream Combinators (`map`, `filter`, `fold`, `chunk`, `paginate`, `zip`, `take`, `flat_map`) with termination-by-construction; `T207` `List<T>`/`NonEmptyList<T>`/`Map<K,V>`/`Set<T>`; `T208` `format(...)` | `V2-STREAM` and `V2-DATA` suites; finite stream termination and pagination/chunking refinement checks; exact `Decimal` math |
| `M10` — Predicates & Architecture | `T209` reusable pure `predicate` (callable in nominal `where` refinements & stream filters); `T210` `[architecture]` module allow/deny (`WOLIO-ARCH-001`); `T211` Agent Protocol v2 (`create_module`, `add_import`); `T212` V2 analyzer rules | `V2-PRED`, `V2-ARCH`, `V2-AGENT` suites; forbidden architecture imports rejected; multi-module agent refactor passes |
| `M11` — V2 Native & Benchmark | `T213` IR/LLVM lowering for fused vectorized streams/collections/Decimal; `T214` V2 formatter & LSP; `T215` 24-task algorithmic benchmark (`W04`/`W07`/`W08`); `T216` V2 release | Interpreter/native parity on all V2 fixtures; published V2 paired benchmark report and Linux x86_64 release |

## 3. V3 Delivery (`M12`–`M15`, `[language] version = "3"`)

| Milestone | Ordered work units | Acceptance and verification |
|---|---|---|
| `M12` — V2 Bug-Fix & Perf Gate | `T301` V2 `BUG-*` regression fixes; `T302` CoW reference-counting optimization for `List`/`Map`; `T303` large-workspace LSP/formatter profiling | Zero open V2 P0/P1 defects; zero memory leaks; CoW collection benchmark passes |
| `M13` — Standard Library & Secrets | `T304` `std::string` & `std::math`; `T305` `std::collections` & `std::json`; `T306` opaque `Secret<T>` & nominal refinement provenance (`WOLIO-SECURITY-001`); `T307` `std::crypto` | `V3-STD` and `V3-SECRET` suites; any attempt to print, format, serialize, or extract `.value` from `Secret<T>` fails |
| `M14` — Capability I/O, Sandboxes, Transactions, WASI & Actors | `T308` `std::time`/`fs`/`net` & `[capabilities]`; `T309` Stage 1 Schema-Driven Fuzzing (`with schema(...)`) & Stage 2 Ephemeral Container Sandboxes (`with sandbox(...)`, `WOLIO-EFFECT-002`, `WOLIO-ANALYZER-006`); `T310` linear `resource` acquisition & non-aliasing (`WOLIO-RESOURCE-001`), `modifies`/`old(...)`; `T311` `transaction` rollback; `T316` WASI WIT declarations & `[capabilities.wasi]` (`WOLIO-WASI-001`); `T317` WIT linear resource checking (`WOLIO-WASI-002`) & fixed-width integers; `T318` WIT Canonical ABI marshalling & Wasm trap-to-`WitError`; `T319` embedded WASI runtime, LLVM lowering & sandbox parity; `T320` Process-Isolated Actor Model & Supervision Trees (`actor`, `spawn`, `send`, `ask`, `supervise`, `OneForOne`/`AllForOne`/`RestForOne`, `WOLIO-ACTOR-001`) | `V3-IO`, `V3-TX`, `V3-FFI`, and `V3-ACTOR` suites; manual `with_mock` & unsandboxed live I/O rejected; fault-injected transaction rollback, WASI sandbox traps, and actor supervision restarts verified |
| `M15` — Adversarial Fuzzing & V3 Release | `T312` Critic `property` & `wolio verify --fuzz` shrinking counterexamples (`WOLIO-FUZZ-001`); `T313` Agent Protocol v3; `T314` V3 native/LSP/fmt parity; `T315` full W01–W16 benchmark & V3 release | AI test-hardcoding defeated by schema/adversarial fuzz inputs; full W01–W16 evaluation report and V3 distribution |

## 4. Trial stop point and benchmark protocol

`M03` ships three runnable examples (bounded discount calculation with nominal refinements,
nominal-ID lookup returning typed errors, and multi-operation order total), a deliberately
wrong implementation that passes type checking but fails Adversarial Property Fuzzing /
`ensures`, and three contract change cycles.

The normative [BENCHMARK_PLAN](BENCHMARK_PLAN.md), adopted by ADR-014 C11-01/02,
owns experiment design for M03/M06/M11/M15. M03 retains its six-task descriptive
pilot. The later five-arm matrices are M06 250, M11 1,200 and M15 1,500 primary
runs. It requires equal semantic requirements/oracle/budgets/tools, independent
labels, held-out provenance, retained failures, task-clustered 10,000-resample
95% paired intervals and the existing improvement cost/time thresholds. Task
contracts own corpus/harness/run/analysis delivery; no runtime is moved earlier.

## Revision 3.0 candidate delivery and prerequisites

Option B is the technical candidate for owner review: preserve milestone and
language order, add local requirement/contract workflow before M03 evidence,
interactive business dialogue in M04, numeric policy in V2 and adapter-backed
transaction evidence in V3. It is not a live-payment acceleration or release date.
New dependency chain: T023→T025→T024→T030→T031→T035→T036→T032;
T041→T046→T042→T043→T047→T044, with T046 also depending on T036 and
T047 on T046. Task contracts own exact dependencies; task-index mirrors them.
Host principal/isolation/producer controls are prerequisites before generated
execution, never a dependency on future T309. Local provisioned anchor validation
at T035 needs no interactive T046 controller or Git package manager.

T032 owns the one evidence engine; T043 consumes it and does not depend on T044.
M05 stays independent of M04 through T034; native invocation consumes T025 admission.
V2/V3 bug-fix gates and T311 interpreter/adapter versus T314 native split remain.
Live payment additionally requires selected real provider/schema/ACL/oracle/isolation
and recovery policy. Missing external prerequisites are blocked/not_run, no fake
runtime or hashes. Workload-specific adapter implementation remains unallocated
until its workload is selected; it cannot be hidden in an existing compiler task.

Session 11's BENCHMARK_PLAN defines the candidate corpus/measurement design;
actual dataset construction/labels, services, runs and results remain future work.
T060/T061/T062/T063 retain corpus/harness/run/analysis ownership. T215/T315 reuse
the harness at their own runtime gates. Decision/erasure/authority/unknown/default/
old-consumer cases are acceptance requirements, not measured results or an assumed
Wolio advantage. See REVISION-3-MIGRATION for dispositions and task-index for the
derived DAG. No deadline, cost result or release command is introduced.
