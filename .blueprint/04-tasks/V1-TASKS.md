`.blueprint/04-tasks/V1-TASKS.md`
# V1 Task Contracts (`M01`–`M07`: core `T001`–`T074`; optional assurance `T075`–`T079`)

Non-normative overview and quick-reference index for [BASELINE-V1.md](../BASELINE-V1.md),
[CORE_V1.md](../02-specifications/language/CORE_V1.md), and
[IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md).
Every V1 core task (`T001`–`T074`) and optional formal-assurance task (`T075`–`T079`)
has its own complete, standalone self-contained contract file linked below:

- **M01 (`T001`–`T004`):** [T001-workspace-skeleton.md](T001-workspace-skeleton.md), [T002-minimal-lexer.md](T002-minimal-lexer.md), [T003-minimal-parser-ast.md](T003-minimal-parser-ast.md), [T004-diagnostics-cli.md](T004-diagnostics-cli.md)
- **M02 (`T020`–`T025`):** [T020-resolver-visibility.md](T020-resolver-visibility.md), [T021-nominal-record-enum-types.md](T021-nominal-record-enum-types.md), [T022-generics-match-result.md](T022-generics-match-result.md), [T023-semantic-identity-graph.md](T023-semantic-identity-graph.md), [T025-host-execution-admission.md](T025-host-execution-admission.md), [T024-interpreter-run.md](T024-interpreter-run.md)
- **M03 (`T030`–`T036`):** [T030-contract-predicates-guards.md](T030-contract-predicates-guards.md), [T031-errors-effects-dependencies.md](T031-errors-effects-dependencies.md), [T035-assurance-input-normalization.md](T035-assurance-input-normalization.md), [T036-requirement-decision-evaluator.md](T036-requirement-decision-evaluator.md), [T032-test-runner-evidence-verify.md](T032-test-runner-evidence-verify.md), [T033-inspect-impact-compatibility.md](T033-inspect-impact-compatibility.md), [T034-trial-examples-pilot.md](T034-trial-examples-pilot.md)
- **M04 (`T040`–`T044`, `T046`/`T047`):** [T040-agent-envelopes-replay.md](T040-agent-envelopes-replay.md), [T041-typed-plans-ast-diffs.md](T041-typed-plans-ast-diffs.md), [T046-protected-authority-controller.md](T046-protected-authority-controller.md), [T042-scope-approval-tiers.md](T042-scope-approval-tiers.md), [T043-transactional-apply-recovery.md](T043-transactional-apply-recovery.md), [T047-assurance-business-dialogue.md](T047-assurance-business-dialogue.md), [T044-repair-finalize-review-analyzer.md](T044-repair-finalize-review-analyzer.md)
- **M05 (`T050`–`T053`):** [T050-typed-ir-verifier.md](T050-typed-ir-verifier.md), [T051-llvm-lowering.md](T051-llvm-lowering.md), [T052-runtime-abi-linking.md](T052-runtime-abi-linking.md), [T053-native-build-parity.md](T053-native-build-parity.md)
- **M06 (`T060`–`T063`):** [T060-benchmark-corpus.md](T060-benchmark-corpus.md), [T061-baseline-runners.md](T061-baseline-runners.md), [T062-paired-benchmark-runs.md](T062-paired-benchmark-runs.md), [T063-benchmark-analysis-report.md](T063-benchmark-analysis-report.md)
- **M07 (`T070`–`T074`):** [T070-git-resolution-lock.md](T070-git-resolution-lock.md), [T071-package-integrity-offline.md](T071-package-integrity-offline.md), [T072-formatter.md](T072-formatter.md), [T073-language-server.md](T073-language-server.md), [T074-release-distribution.md](T074-release-distribution.md)
- **M07-F (optional formal assurance, `T075`–`T079`):** [T075-checked-ir-artifact-admission.md](T075-checked-ir-artifact-admission.md), [T076-independent-trusted-verifier.md](T076-independent-trusted-verifier.md), [T077-bounded-model-checking.md](T077-bounded-model-checking.md), [T078-deductive-proof-replay.md](T078-deductive-proof-replay.md), [T079-translation-validation.md](T079-translation-validation.md)

These tasks become eligible upon owner baseline acceptance recorded in
`.execution/baseline-acceptance.md`.

---

## M01 — Frontend (`T001`–`T004`)

### T001: Establish Rust workspace and crate skeleton
- **Depends on:** owner acceptance of the baseline | **Blocks:** `T002`
- **Bounded areas:** repository root manifests, toolchain/CI configuration, M01 crate skeletons
- **Acceptance families:** common gates (`ACCEPTANCE_MATRIX`)
- **Self-contained contract:**
  - Create the minimal buildable Rust workspace and crate boundaries for `M01` (`crates/wolio-diagnostics`, `crates/wolio-ast`, `crates/wolio-lexer`, `crates/wolio-parser`, `crates/wolio-cli`) without implementing language behavior.
  - Pin `rust-toolchain.toml`, configure root `Cargo.toml`, and set up Linux x86_64 CI workflow running common format, clippy, and test gates.
  - Initialize the `tests/conformance/` directory structure.

### T002: Implement lexer for minimal source slice and V1–V3 keyword reservation
- **Depends on:** `T001` | **Blocks:** `T003`
- **Bounded areas:** lexer crate (`crates/wolio-lexer`), shared diagnostic values
- **Acceptance families:** `FRONT` (lexical cases)
- **Self-contained contract:**
  - Tokenize complete `CORE_V1` lexical vocabulary and reserve all V1 (23 active), V1 builtins (18), and V2/V3/retired (38 forward-reserved plus 14 future builtin names) keywords with deterministic zero-based UTF-8 byte spans.
  - Parse integers and JSON-escaped strings; reject invalid UTF-8, unescaped control chars, and reserved keywords used as identifiers with `WOLIO-SYNTAX-001`.

### T003: Implement parser and AST for CORE_V1 grammar
- **Depends on:** `T002` | **Blocks:** `T004`
- **Bounded areas:** parser and AST crates (`crates/wolio-parser`, `crates/wolio-ast`)
- **Acceptance families:** `FRONT` (grammar cases)
- **Self-contained contract:**
  - Parse all `CORE_V1` token streams (including nominal `where` refinements and optional `requires`/`ensures` clauses) into a deterministic, spanned AST.
  - Enforce explicit precedence and reject chained comparisons (`a == b == c`, `a < b < c`), out-of-range integer literals, and missing parentheses on `if`/`match` conditions with `WOLIO-SYNTAX-001`.

### T004: Add deterministic diagnostics and CLI `init`/`check`
- **Depends on:** `T003` | **Blocks:** `T020` (M02 entry)
- **Bounded areas:** CLI crate (`crates/wolio-cli`), shared diagnostic values, project discovery
- **Acceptance families:** `FRONT` (CLI cases); completes M01
- **Self-contained contract:**
  - Expose project initialization (`wolio init`) and frontend checking (`wolio check`) with canonical JSON envelopes (`--json`).
  - Classify diagnostics according to the 6-tier hierarchy (`DIAGNOSTIC_SPEC.md`) and emit `not_run` semantic evidence records.

---

## M02 — Executable Core (`T020`–`T025`)

**Candidate additions (adopted `PLANNED`, `PREP-0039`):**

### T025: Implement host admission and isolated execution before generated run
- **Depends on:** `T023` | **Blocks:** `T024`
- **Bounded areas:** `crates/wolio-runtime` (host admission/isolation/janitor), `crates/wolio-diagnostics` (receipt DTOs), `crates/wolio-cli`
- **Acceptance families:** `EXECUTION` (`A10-09`, `S7-09`/`10`/`13`, `S9-07`/`08`/`10`/`11`)
- **Self-contained contract:**
  - Enforce pre-effect Linux host admission (`G1`), opened-root FD confinement, default-deny networking, scrubbed credentials, parent-inclusive positive quotas, isolated trusted collector channel, and `finally` teardown + crash janitor (`fail` on error, `unknown` on ambiguity).
  - Emit immutable admission and cleanup receipts consumed by `T024`, `T032`, and `T076`.

### T020: Resolve modules, imports, visibility and cycle checks
- **Depends on:** `T004` | **Blocks:** `T021`
- **Bounded areas:** `crates/wolio-semantic` (resolver submodule), semantic support
- **Acceptance families:** `SEM` (resolution, visibility, cycles)
- **Self-contained contract:**
  - Resolve every name to exactly one declaration or binding; enforce module uniqueness, qualified import rules, and lexical scope.
  - Detect and reject import cycles and recursive operation call cycles with `WOLIO-RESOLVE-001`. Enforce 1-to-1 `operation` to `implementation` pairing in the same module.

### T021: Check nominal, refinement, record and enum types
- **Depends on:** `T020` | **Blocks:** `T022`
- **Bounded areas:** `crates/wolio-semantic` (types submodule), semantic support
- **Acceptance families:** `SEM` (constructors, types)
- **Self-contained contract:**
  - Statically type `CORE_V1` declarations: nominal types (`CustomerId(1)`, `.value`), First-Class Nominal Refinement Types (`PositiveInt`, `NonNegativeInt`, `NonEmptyString`, `SanitizedString`, `RefinementError`, `type Name = Base where (v) => expr;`, `R::try_from`, static constant validation), records, closed enums (`E::V`, `E::V(x)`), operators, lets, blocks, and branches.
  - Reject recursive value types, invalid constant refinements, and non-`Unit` statement expression discards (`WOLIO-TYPE-001` / `WOLIO-LINT-006`).

### T022: Type builtin generics, exhaustive match and Result handling
- **Depends on:** `T021` | **Blocks:** `T023`
- **Bounded areas:** `crates/wolio-semantic` (types submodule)
- **Acceptance families:** `SEM` (builtin generics, matches, Result)
- **Self-contained contract:**
  - Type `Option<T>`, `Result<T, E>`, and `unit()`; reject all other builtin generic applications.
  - Enforce exhaustive pattern matching without wildcards/guards and enforce the Result-handling obligation (must match or forward).

### T023: Compute deterministic identities, snapshot graph and provenance model
- **Depends on:** `T022` | **Blocks:** `T025`, `T075`
- **Bounded areas:** `crates/wolio-semantic` (graph submodule), CLI (diagnostic targets)
- **Acceptance families:** `ID`
- **Self-contained contract:**
  - Assign deterministic `sym_` SHA-256 declaration and clause IDs over length-prefixed domain fields (`wolio.symbol.v1`).
  - Build the topologically sorted typed semantic graph and snapshot hash; define the change provenance model without external UUID registers.

### T024: Implement the interpreter, runtime and `run` command
- **Depends on:** `T025` | **Blocks:** `T030` (M03 entry)
- **Acceptance families:** `RUN`; completes M02
- **Bounded areas:** runtime/interpreter (`crates/wolio-runtime`), CLI (`crates/wolio-cli`)
- **Self-contained contract:**
  - Execute checked `CORE_V1` programs (including `R::try_from` nominal refinements) from the manifest entrypoint with checked 64-bit integer arithmetic (overflow faults with `WOLIO-RUNTIME-001`).
  - Support `console::print` as sole host adapter; leave optional requires/ensures as not_run in ordinary execution.

---

## M03 — Trial (`T030`–`T036`)

**Candidate additions (adopted `PLANNED`, `PREP-0039`):**

### T035: Normalize local policy and declarative contract input
- **Depends on:** `T031` | **Blocks:** `T036`
- **Bounded areas:** `crates/wolio-diagnostics` (leaf DTOs/canonical codecs), `crates/wolio-semantic` (validated input service), `crates/wolio-cli`
- **Acceptance families:** `ASSURANCE-INPUT` (`A10-03`, `A11-05`, `S3-13`, `S8-04`/`14`, `S9-01`/`04`/`08`)
- **Self-contained contract:**
  - Validate closed `ASSURANCE_INPUTS_V1` (schema 1) and coordinated schema 2 / leaf `evidence: 3` & `M07-F` wire DTOs in `crates/wolio-diagnostics`, canonical 64-bit length-prefixed hashes, local closure limits, and provisioned anchors (`WOLIO-ASSURANCE-003`).

### T036: Evaluate requirement roots, decisions, composition and required coverage
- **Depends on:** `T035` | **Blocks:** `T032`, `T046`, `T075`
- **Bounded areas:** `crates/wolio-semantic` (`graph`/`contracts`), `crates/wolio-diagnostics`, `crates/wolio-cli`
- **Acceptance families:** `ASSURANCE` (`A10-01`/`02`/`04`/`05`, `S2-01`/`03`, `S3-12`, `S8-01`/`02`/`04`/`14`, `S9-04`/`05`/`12`)
- **Self-contained contract:**
  - Normalize protected `req_`/`root_`/`dec_`/`obl_` identities surviving deletion over `T023` graph storage, enforce the 5-way epistemic partition and bounded 3-valued applicability, and derive required coverage (`WOLIO-ASSURANCE-001`/`002`).

### T030: Enforce nominal refinement boundaries and optional contract evaluation
- **Depends on:** `T024` | **Blocks:** `T031`
- **Bounded areas:** `crates/wolio-semantic` (contracts submodule), runtime (`crates/wolio-runtime`)
- **Acceptance families:** `CONTRACT`
- **Self-contained contract:**
  - Validate nominal refinement `where` purity and optional `requires`/`ensures` predicates (type `Bool`, rejecting tautological `ensures true` via `WOLIO-LINT-003`).
  - Enforce refinement boundaries and optional contract evaluation across calls and Adversarial Property Fuzzing without treating agent-authored boolean predicates as self-referential proofs.

### T031: Enforce declared errors, transitive effects and operation dependencies
- **Depends on:** `T030` | **Blocks:** `T035`
- **Bounded areas:** `crates/wolio-semantic` (effects submodule)
- **Acceptance families:** `EFFECT`
- **Self-contained contract:**
  - Statically check conservative `Result::Err` variants against declared `errors [...]`.
  - Statically enforce transitive `effects [...]` upper bounds and explicit `dependencies [...]` declarations for all operation calls (`WOLIO-DEPENDENCY-001`).

### T032: Implement test discovery, runner, evidence model and `verify` CLI
- **Depends on:** `T036` | **Blocks:** `T033`
- **Bounded areas:** verification (`crates/wolio-verify`), CLI (`crates/wolio-cli`)
- **Acceptance families:** `EVID`
- **Self-contained contract:**
  - Discover and execute `test` declarations deterministically with nominal refinement checks active.
  - Implement obligation evidence records bound to snapshot/declaration hashes; expose `wolio test` and `wolio verify` (including `--fuzz` scalar boundary mode).

### T033: Implement `inspect`, `impact` and contract compatibility analysis
- **Depends on:** `T032` | **Blocks:** `T034`
- **Bounded areas:** semantic/query (`crates/wolio-semantic`), CLI (`crates/wolio-cli`)
- **Acceptance families:** `QUERY`
- **Self-contained contract:**
  - Expose read-only `wolio inspect` (symbol or full package graph) and `wolio impact --before <p1> --after <p2>`.
  - Classify contract compatibility between snapshots and perform reverse-reachability graph traversal.

### T034: Deliver M03 trial examples, user documentation and pilot benchmark
- **Depends on:** `T033` | **Blocks:** `T040`, `T050`
- **Bounded areas:** examples, user documentation, `benchmarks/pilot`
- **Acceptance families:** `TRIAL`; completes M03
- **Self-contained contract:**
  - Ship three runnable examples (discount, nominal ID lookup, order total), a deliberate contract-failing fixture, and three change cycles.
  - Publish trial user documentation and execute the 6-task pilot benchmark with raw archived run results.

---

## M04 — Agent (`T040`–`T044`, `T046`/`T047`)

**Candidate additions (adopted `PLANNED`, `PREP-0039`):**

### T046: Implement protected adoption, delegation and review controller
- **Depends on:** `T041`, `T036` | **Blocks:** `T042`, `T047`
- **Bounded areas:** `crates/wolio-agent` (protected authority controller), `crates/wolio-diagnostics` (event/anchor DTOs)
- **Acceptance families:** `AUTHORITY` (`A10-07`/`11`, `S2-01`/`03`/`07`/`09`, `S7-11`, `S8-03`–`08`, `S9-03`–`05`/`10`–`12`)
- **Self-contained contract:**
  - Serve as sole principal-separated Plane-4 authority controller for policy/provider/oracle adoption, exact delegation, revocation, monotonic `authority_epoch`, Ed25519 single-use `<=24h` `wolio.mutation-approval.v4`, external anchor survival, and authoritative business-only `POST_REVIEW` dispositions (`C47-02`, zero human code review).

### T047: Connect assurance assessments to business questions and adoption receipts
- **Depends on:** `T043`, `T046` | **Blocks:** `T044`
- **Bounded areas:** `crates/wolio-agent` (dialogue presenter & 8-class `Response.class` router), `crates/wolio-cli`, `crates/wolio-diagnostics`
- **Acceptance families:** `DIALOGUE` (`A10-06`, `A11-02`/`03`, `S2-06`/`08`/`10`, `S3-14`, `S8-01`/`03`/`05`/`07`/`08`/`11`/`13`/`14`)
- **Self-contained contract:**
  - Present deduplicated bounded typed `Scalar` business questions and consequences strictly for the 7 permitted Plane-4 categories, mechanically reject the 5 forbidden code-review/test-waiver prompts, enforce 8-class `Response.class` routing, and disclose residual uncertainty.

### T040: Implement local agent JSONL transport, query methods and replay log
- **Depends on:** `T034` | **Blocks:** `T041`
- **Bounded areas:** agent (`crates/wolio-agent`), CLI (`crates/wolio-cli`)
- **Acceptance families:** `AGENT` (versions, query, replay)
- **Self-contained contract:**
  - Implement local stdin/stdout JSON-lines server (`wolio agent`, protocol version 1, 1 MiB line limit).
  - Expose snapshot-checked `inspect` (including Context Spine queries), `impact`, and `verify` query methods; maintain append-only idempotent `.wolio-log/` request/response replay ledger.

### T041: Implement typed mutation plans, canonical AST diffs and identity links
- **Depends on:** `T040` | **Blocks:** `T046`
- **Bounded areas:** agent (`crates/wolio-agent`), semantic
- **Acceptance families:** `AGENT` (plan, raw-text rejection, old/new ID mapping)
- **Self-contained contract:**
  - Validate typed AST mutation plans under `MUTATION_SCHEMA_V1` (`create_declaration`, `replace_implementation`, `replace_contract`, `rename_symbol`, `move_symbol`, `add_test`, `delete_symbol`).
  - Reject raw-text source edits; compute plan hash and canonical AST diff; maintain atomic reference updates and old/new `sym_` provenance mappings.

### T042: Enforce path/symbol scope, capability policy and risk-tier approvals
- **Depends on:** `T046` | **Blocks:** `T043`
- **Bounded areas:** agent (`crates/wolio-agent`)
- **Acceptance families:** `AGENT` (deny, traversal, tier, expiry, revocation)
- **Self-contained contract:**
  - Enforce deny-by-default path/symbol scope and macro-capability envelopes; reject path traversal (`..`) and symlink escapes with `WOLIO-SCOPE-001`.
  - Calculate risk tiers (`AUTO` for all internal evolutions within capability envelopes, `POST_REVIEW` for non-breaking additions, `HUMAN_REQUIRED` strictly for capability escalation, breaking public API changes, or resource budget breaches); validate owner approval records (<= 24h UTC expiry, single-use).

### T043: Implement staged verification, CAS publication and journal crash recovery
- **Depends on:** `T042` | **Blocks:** `T044`, `T047`
- **Bounded areas:** agent (`crates/wolio-agent`), filesystem transaction/journal adapter
- **Acceptance families:** `AGENT` (crash recovery, concurrent-edit preservation)
- **Self-contained contract:**
  - Stage changes in an isolated temporary workspace and execute pre-publication verification.
  - Publish atomically via exclusive mutation lock, compare-and-swap snapshot verification, and write-ahead journal recovery that never discards concurrent user edits.

### T044: Implement MCTS state rollback repair, Context Spine generator, `finalize`, review disposition and anti-workaround analyzer
- **Depends on:** `T043`, `T047` | **Blocks:** `T060`, `T070`
- **Bounded areas:** agent (`crates/wolio-agent`), `crates/wolio-semantic` (analyzer submodule), verification (`crates/wolio-verify`)
- **Acceptance families:** `AGENT` (repair, finalize, review, spine, auto-prune); `ANALYZER`; completes M04
- **Self-contained contract:**
  - Enforce V1 analyzer rules (`WOLIO-ANALYZER-001`..`005`, including Zero-Unsafe Invariant, swallowed error rejection, Mechanical Auto-Prune pass for unused dependencies/imports, constant folding, and test-literal mirroring) and 6 hyper-strict lint rules (`WOLIO-LINT-001`..`006`).
  - Implement `finalize` evidence binding and consume T046 protected `POST_REVIEW` disposition, Context Spine schema-versioned root plus per-module detail generator (no fixed token budget), and MCTS search-tree exploration with transactional state rollback.

---

## M05 — Native (`T050`–`T053`)

### T050: Implement typed IR lowering and the `VerifiedWolioIr` structural verifier
- **Depends on:** `T034` | **Blocks:** `T051`, `T075`, `T079`
- **Bounded areas:** IR (`crates/wolio-ir`)
- **Acceptance families:** `NATIVE` (invalid IR and verified boundary)
- **Self-contained contract:**
  - Lower checked semantic expressions into typed SSA-like IR with explicit basic blocks, calls, variant tags, and arithmetic/refinement checks and fuzz-only optional clause checks.
  - Implement structural IR verifier that validates types, control-flow edges, and guard invariants, emitting the opaque `VerifiedWolioIr` token.

### T051: Pin LLVM toolchain and lower `VerifiedWolioIr` arithmetic and branches
- **Depends on:** `T050` | **Blocks:** `T052`
- **Bounded areas:** codegen (`crates/wolio-codegen`), toolchain/CI configuration
- **Acceptance families:** `NATIVE` (arithmetic, branches, target check)
- **Self-contained contract:**
  - Pin exact LLVM major version and build digest; accept only `VerifiedWolioIr` into `wolio-codegen`.
  - Emit verified textual LLVM IR (`.ll`) and invoke pinned `clang` to produce Linux x86_64 object code for scalars, control flow, and checked arithmetic (pure Rust codegen, zero `llvm-sys` / `inkwell` C++ build risk).

### T052: Document C/runtime ABI and link records, enums, strings, console and guards
- **Depends on:** `T051` | **Blocks:** `T053`
- **Bounded areas:** runtime (`crates/wolio-runtime`), codegen (`crates/wolio-codegen`)
- **Acceptance families:** `NATIVE` (records, enums, strings, console, guards)
- **Self-contained contract:**
  - Define the V1 native C/runtime ABI for nominal wrappers, records, tagged enums, and reference-counted UTF-8 strings.
  - Implement native runtime adapter for `console::print` and structured abort handlers (`WOLIO-RUNTIME-001`, `WOLIO-CONTRACT-002`..`004`); link runnable Linux x86_64 binaries.

### T053: Expose `wolio build` and pass interpreter/native release parity
- **Depends on:** `T052` | **Blocks:** `T070`, `T079`
- **Bounded areas:** CLI (`crates/wolio-cli`), `tests/native`
- **Acceptance families:** `NATIVE` (all); completes M05
- **Self-contained contract:**
  - Expose `wolio build` CLI command in human and `--json` modes.
  - Build automated differential test harness (`tests/native`) recording output, fault category, and contract parity between interpreter and release-optimized native builds for the recorded conformance snapshot.

---

## M06 — Evaluation (`T060`–`T063`)

### T060: Freeze 10-task contract & protocol benchmark corpus, prompts and hidden tests
- **Depends on:** `T044` | **Blocks:** `T061`
- **Bounded areas:** `benchmarks/corpus`
- **Acceptance families:** `BENCH` (corpus and 10-task eligibility)
- **Self-contained contract:**
  - Freeze the 10-task `workflow-v1-r4` corpus, prompts, starter workspaces, and independent hidden acceptance tests across 7 primary arms (Wolio core, Wolio domain-contract, Go, Rust, TypeScript, Ada/SPARK, and ordinary agent coding `OAC`), plus optional `formal-r4` and `OAC-TS` mappings.
  - Record pre-run SHA-256 freeze manifests (`corpus`, `oracle`, `held-out`, `budget` with `max_candidate_evaluations = 16` resolving `C46-02`) and independent `M01`–`M19` labels; finite stream/Decimal/Git variants belong to V2 T215 and real external I/O/transaction variants to V3 T315 under BENCHMARK_PLAN.

### T061: Implement isolated 7-arm benchmark runners (legacy title: Wolio, Go, Rust and TypeScript)
- **Depends on:** `T060` | **Blocks:** `T062`
- **Bounded areas:** `benchmarks/runners`
- **Acceptance families:** `BENCH` (equivalent capabilities and budgets)
- **Self-contained contract:**
  - Build reproducible isolated runner harness across all 7 primary arms (`WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK` [pinned `GNAT`/`GNATprove`], and `OAC` [strict Rust]) plus optional `formal-r4` and `OAC-TS` under strictly equivalent constraints.
  - Enforce frozen model settings, `max_candidate_evaluations = 16` (`C46-02` resolved), `600s` active timeout, frozen token/tool ceilings, `T025` parent-inclusive quotas, randomized order, hidden-test isolation, `M01`–`M19` telemetry, and zero diagnostic-count correctness scoring (`B-RULE-01`).

### T062: Execute five paired seeds per task across 7 primary arms and archive raw records (legacy title: five arms)
- **Depends on:** `T061` | **Blocks:** `T063`
- **Bounded areas:** `benchmarks/results`
- **Acceptance families:** `BENCH` (complete runs including failures)
- **Self-contained contract:**
  - Execute 10 workflow tasks × 5 paired seeds across 7 primary arms (`workflow-v1-r4`: 350 primary runs; legacy task title retained) in randomized order, verifying pre-run freeze manifests and emitting `evidence_provenance_sha256` (`B-RULE-02`).
  - Archive all raw JSONL records without selective omission; separate candidate failures/timeouts from infrastructure `not_run`/`blocked`.

### T063: Compute paired bootstrap intervals and publish the M06 evaluation report
- **Depends on:** `T062` | **Blocks:** `T201` (with T074 and owner V2 gate acceptance)
- **Bounded areas:** `benchmarks/analysis`, evaluation documentation
- **Acceptance families:** `BENCH` (intervals, negative findings); completes M06
- **Self-contained contract:**
  - Compute all 19 professional vibe-coding metrics (`M01`–`M19`) across all 7 primary arms and all predeclared pairwise contrasts using 10,000-resample task-clustered paired bootstrap 95% confidence intervals.
  - Enforce `B-RULE-01` (no diagnostic-count proxy), `B-RULE-02` (Five-Artifact Pre-Claim Freeze Gate), and `C48-02` conjunctive non-regression + `<= 2×` time/cost thresholds; publish raw data links, baseline wins (including `SPARK` V1 pure-proof wins), and negative/inconclusive findings.

---

## M07 — Toolchain core (`T070`–`T074`)

### T070: Implement Git package resolution, `wolio.lock` and package CLI
- **Depends on:** `T044`, `T053` | **Blocks:** `T071`
- **Bounded areas:** package (`crates/wolio-package`), resolver (`crates/wolio-semantic`, resolver submodule), CLI (`crates/wolio-cli`)
- **Acceptance families:** `PKG` (graph, conflicts, imports)
- **Self-contained contract:**
  - Resolve Git repository package dependencies deterministically; retain legacy lock schema 1 and explicitly migrate adopted assurance scope to schema 2 per PACKAGE_MANAGER_SPEC.
  - Enforce flat module imports across locked closure with collision rejection; expose `wolio add`, `remove`, `list`, `info`, and `graph`.

### T071: Enforce Git package integrity, content-addressed cache and offline install
- **Depends on:** `T070` | **Blocks:** `T072`
- **Bounded areas:** package (`crates/wolio-package`), CLI (`crates/wolio-cli`)
- **Acceptance families:** `PKG` (tamper, offline); completes all PKG
- **Self-contained contract:**
  - Enforce HTTPS/SSH Git transports and credential delegation; compute SHA-256 source, contract, and dependency hashes.
  - Implement content-addressed cache under `~/.wolio/cache/`; expose `wolio install` (with `--locked` and `--offline`) and `wolio update`.

### T072: Implement canonical comment-preserving formatter and `wolio fmt`
- **Depends on:** `T071` | **Blocks:** `T073`
- **Bounded areas:** formatter (`crates/wolio-format`), parser, CLI (`crates/wolio-cli`)
- **Acceptance families:** `TOOL` (formatting)
- **Self-contained contract:**
  - Implement canonical, idempotent, comment-preserving source formatter using 4-space indentation and LF line endings.
  - Ensure formatting preserves semantic AST structure, `sym_` IDs, and clause identities; expose `wolio fmt` and read-only `wolio fmt --check`.

### T073: Implement incremental Language Server Protocol (`wolio lsp`) and safe rename
- **Depends on:** `T072` | **Blocks:** `T074`
- **Bounded areas:** LSP (`crates/wolio-lsp`), semantic/query, CLI (`crates/wolio-cli`)
- **Acceptance families:** `TOOL` (editor)
- **Self-contained contract:**
  - Implement stdio `wolio lsp` supporting incremental document sync, diagnostics, hover, definition, and references.
  - Implement workspace rename emitting versioned edits with explicit old/new `sym_` identity mappings, rejecting stale document versions.

### T074: Package Linux x86_64 release artifacts, checksums and clean-install verification
- **Depends on:** `T073` | **Blocks:** `T201` (with T063 and owner V2 gate acceptance)
- **Bounded areas:** release packaging, user/install documentation, CI workflows
- **Acceptance families:** `TOOL` (clean install); completes M07 and full V1
- **Self-contained contract:**
  - Build reproducible Linux x86_64 `.tar.gz` distribution archive with SHA-256 checksums, toolchain/lock metadata, license, and release notes.
  - Enforce release eligibility gate (zero failing checks, zero pending/rejected `POST_REVIEW` records) and verify clean-machine installation.

### M07-F — Optional formal assurance (`T075`–`T079`)

Optional workspace crate `crates/wolio-assurance` outside the core 14-crate
`T070`→`T074` release chain. Each method is independently gated; a required
formal method blocks only the obligation/release gate that names it.

- **[T075](T075-checked-ir-artifact-admission.md):** Depends on `T023`, `T036`, `T050` | Blocks `T076`, `T077`, `T078` — canonical `CheckedWolioIr`, `ObligationGraph` (`obl_`), `SPO` (`wolio.spo.v1`), and assurance artifact admission (V1 constructs + version-gated V2/V3 extension slots).
- **[T076](T076-independent-trusted-verifier.md):** Depends on `T075` | Blocks `T077`, `T078`, `T079` — independent trusted verifier boundary, replay receipts, and method-specific TCB manifests.
- **[T077](T077-bounded-model-checking.md):** Depends on `T075`, `T076` | Blocks none — bounded finite state-transition model checking (V1 state transitions + version-gated V3 actor/transaction model extensions).
- **[T078](T078-deductive-proof-replay.md):** Depends on `T075`, `T076` | Blocks none — deductive proof obligations and certificate/term replay through `T076`.
- **[T079](T079-translation-validation.md):** Depends on `T050`, `T053`, `T076` | Blocks none — per-artifact `CheckedWolioIr` ↔ lowering translation validation with explicit unchecked downstream TCB boundaries.

## Revision 3.0 candidate additions

M02 adds [T025](T025-host-execution-admission.md) before T024. M03 adds
[T035](T035-assurance-input-normalization.md) and
[T036](T036-requirement-decision-evaluator.md) before T032. M04 adds
[T046](T046-protected-authority-controller.md) before T042 and
[T047](T047-assurance-business-dialogue.md) after T043/before T044. Exact task
contracts/task-index own scope/allocation; no status, T045 or version-feature move
is asserted by this non-normative summary.

## Session 6 formal-assurance allocation (owner amendment)

T075–T079 provide bounded assurance services and do not silently expand T032,
T050, T053, T309, T312, or T320. They are optional claim producers; missing tools
remain `unknown`/`not_run` and do not change release or deployment authority.
The existing T032, T050, T053, and T074 contracts carry the explicit handoff and
exclusion text for this lane. This is why the lane adds distinct contracts while
also amending the affected existing contracts in place.

## Session 9 unified evidence envelope, formal wire schemas, and V1 release gates (`ADR-023`)

[EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md)
closes the Session 6 / Session 8 formal wire-schema prerequisite in place across
V1 (`T025`, `T032`, `T035`, `T036`, `T040`, `T043`, `T044`, `T046`, `T053`,
`T070`, `T071`, `T074`, and optional `T075`–`T079`): `T035` hosts the closed
leaf DTOs in `crates/wolio-diagnostics` (`wolio.evidence-envelope` v3,
`wolio.checked-ir.v1`, `wolio.spo.v1`, `wolio.assurance-artifact.v1`,
`wolio.verifier-receipt.v1`, `wolio.release-gate-receipt.v1`, and coordinated
`policy: 2`/`contract: 2`), `T040` negotiates `evidence: 3` / `"formal-assurance-v1"`
alongside retained `evidence: 2`, `T032` remains sole 24-trigger invalidation and
aggregation engine, `T043`/`T044` enforce `generated_application_acceptance`
(`G2`/`G3`), `T070`/`T071` + `T044`/`T046` enforce Git-native `package_release`
(`G4-PACKAGE`, zero `wolio publish` CLI), and `T074` enforces V1
`toolchain_release` (`G4-TOOLCHAIN`, emitting `RELEASE_EVIDENCE.json` and
checking `POST_REVIEW` strictly in `T046`). Individual `Tnnn-*.md` files remain
sole normative task contracts.

## Session 10 professional vibe-coding benchmark (`BENCHMARK_PLAN` `r4`, `ADR-024`)

Under [ADR-024](../01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md)
and [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md) (`r4`), V1
contracts [T034](T034-trial-examples-pilot.md), [T044](T044-repair-finalize-review-analyzer.md),
and [T060](T060-benchmark-corpus.md)–[T063](T063-benchmark-analysis-report.md)
are amended in place per `ADR-020`: `T034` keeps 3 linear pre-MCTS pilot
repairs, `T044` harmonizes MCTS `max_exploration_nodes = 16` with `r4`
`max_candidate_evaluations = 16` (`C46-02` resolved), and `M06` expands to 7
primary arms (`350` runs: `WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`, `OAC`) plus
optional `formal-r4` (`WF`) and `OAC-TS` strata measuring all 19 metrics
(`M01`–`M19`) under `B-RULE-01`, `B-RULE-02`, `C48-02`, and `S10-01`–`S10-12`.
Individual `Tnnn-*.md` files remain sole normative task contracts.

## Session 11 consolidated migration and 12-element V1 contract completeness (`ADR-025`)

Under [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md)
and [REVISION-3-MIGRATION](../06-project-management/REVISION-3-MIGRATION.md),
all 42 V1 task contracts (`T001`–`T074` core + optional `M07-F` `T075`–`T079`)
explicitly declare all twelve mandatory contract elements; `C46-01`
(`MUTATION_SCHEMA_V1` §7 `m-<sha256>.json`) and `C49-01` summary mirrors above
are reconciled without changing live `Tnnn` statuses or owner baseline
acceptance. Individual `Tnnn-*.md` files remain sole normative task contracts.
