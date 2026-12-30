`.blueprint/04-tasks/V2-TASKS.md`
# V2 Task Contracts (`M08`–`M11`: `T201`–`T216`)

Non-normative overview and quick-reference index for [BASELINE-V2.md](../BASELINE-V2.md),
[CORE_V2.md](../02-specifications/language/CORE_V2.md), and
[IMPLEMENTATION_SPECIFICATION_V2.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md).
Every V2 task (`T201`–`T216`) has its own complete, standalone self-contained
contract file linked below:

- **M08 (`T201`–`T203`):** [T201-v1-defect-triage-regressions.md](T201-v1-defect-triage-regressions.md), [T202-v1-defect-remediation.md](T202-v1-defect-remediation.md), [T203-language-version-isolation-gate.md](T203-language-version-isolation-gate.md)
- **M09 (`T204`–`T208`):** [T204-v2-loop-predicate-parser.md](T204-v2-loop-predicate-parser.md), [T205-uint-bytes-decimal-scalars.md](T205-uint-bytes-decimal-scalars.md), [T206-bounded-for-loop-guards.md](T206-bounded-for-loop-guards.md) (Functional Stream Combinators; legacy filename), [T207-immutable-list-canonical-map.md](T207-immutable-list-canonical-map.md), [T208-deterministic-typechecked-format.md](T208-deterministic-typechecked-format.md)
- **M10 (`T209`–`T212`):** [T209-reusable-pure-predicates.md](T209-reusable-pure-predicates.md), [T210-architecture-module-policy.md](T210-architecture-module-policy.md), [T211-agent-protocol-v2-modules.md](T211-agent-protocol-v2-modules.md), [T212-v2-anti-workaround-analyzer.md](T212-v2-anti-workaround-analyzer.md)
- **M11 (`T213`–`T216`):** [T213-v2-ir-llvm-native-lowering.md](T213-v2-ir-llvm-native-lowering.md), [T214-v2-formatter-lsp-parity.md](T214-v2-formatter-lsp-parity.md), [T215-v2-algorithmic-benchmark.md](T215-v2-algorithmic-benchmark.md), [T216-v2-release-distribution.md](T216-v2-release-distribution.md)

These tasks become eligible only after V1 (`M01`–`M07`) completion and owner
acceptance of the V2 execution start.

---

## M08 — V1 Bug-Fix, Regression Hardening & Migration Gate (`T201`–`T203`)

### T201: Triage V1 benchmark/implementation defects and build `BUG-*` regression suite
- **Depends on:** `T063`, `T074` (and owner V2 gate approval) | **Blocks:** `T202`
- **Bounded areas:** `tests/conformance/regressions/`, `.execution/reports/BUG-*.md`
- **Acceptance families:** `V2-REGRESSION`
- **Self-contained contract:**
  - Audit all failure records, escaped defects, and compiler edge cases from V1 (`M01`–`M07`, especially `T034` and `T062`).
  - For every identified defect, create a minimal reproducible conformance fixture under `tests/conformance/regressions/BUG-nnnn/` asserting the exact expected diagnostic or runtime output.
  - Verify that the test runner executes all `BUG-nnnn` fixtures deterministically.

### T202: Fix all V1 compiler, protocol, runtime, and native codegen defects
- **Depends on:** `T201` | **Blocks:** `T203`
- **Bounded areas:** `crates/wolio-*`
- **Acceptance families:** `V2-REGRESSION`, all V1 families (`FRONT`..`TOOL`)
- **Self-contained contract:**
  - Fix every root cause reproduced in `T201` without weakening any V1 contract, analyzer rule, or acceptance case.
  - Ensure both the interpreter (`wolio-runtime`) and LLVM backend (`wolio-codegen`) pass all recorded `tests/conformance/regressions/BUG-*` fixtures.

### T203: Enforce `[language] version = "1" | "2"` isolation gate
- **Depends on:** `T202` | **Blocks:** `T204`
- **Bounded areas:** `crates/wolio-cli`, `crates/wolio-parser`, `crates/wolio-semantic`
- **Acceptance families:** `V2-REGRESSION`
- **Self-contained contract:**
  - Accept `version = "1"` and `version = "2"` in `wolio.toml` `[language]`.
  - Guarantee that projects with `version = "1"` reject any V2 construct with `WOLIO-FEATURE-001` and produce bit-identical `sym_` hashes, snapshot hashes, and diagnostics to V1.

---

## M09 — Functional Stream Combinators, Immutable Collections & Exact Decimal (`T204`–`T208`)

### T204: Parse `CORE_V2` Functional Stream Combinators, pure `fn` lambdas, `NonEmptyList`, and `predicate` declarations
- **Depends on:** `T203` | **Blocks:** `T205`
- **Bounded areas:** `crates/wolio-lexer`, `crates/wolio-ast`, `crates/wolio-parser`
- **Acceptance families:** `V2-STREAM` (syntax)
- **Self-contained contract:**
  - Promote reserved V2 tokens (`stream`, `Stream`, `NonEmptyList`, `Page`, `Pair`, `predicate`, `List`, `Map`, `Set`, `Decimal`, `UInt`, `Bytes`, `format`, `fn`) to active grammar terminals when `[language] version = "2"`.
  - Parse `predicate Name(fields) -> Bool { expr }`, inline pure `fn` lambdas, fluent postfix `Stream` combinator calls, and turbofish constructor calls (`List::empty::<T>()`, `Map::empty::<K, V>()`, `Set::empty::<T>()`, `Stream::empty::<T>()`) into spanned AST nodes.
  - Reject legacy pre-ADR-010 `bound`/`invariant` loop syntax with `WOLIO-SYNTAX-001`.

### T205: Implement `UInt`, `Bytes`, exact 128-bit fixed-scale `Decimal` with explicit rounding, and checked bitwise operations
- **Depends on:** `T204` | **Blocks:** `T206`
- **Bounded areas:** `crates/wolio-semantic` (submodules `resolver`, `types`), `crates/wolio-runtime`
- **Acceptance families:** `V2-DATA` (scalars, exact math, bitwise)
- **Self-contained contract:**
  - Implement 64-bit unsigned `UInt` (checked `+ - * / %`, underflow/overflow faults with `WOLIO-RUNTIME-001`).
  - Implement immutable `Bytes` value representation and structural equality.
  - Implement exact signed 128-bit fixed-point `Decimal` (scale `10^6`): constructors `Decimal::of(Int)` and `Decimal::from_scaled(Int, Int)`, checked arithmetic, exact comparison, and runtime fault (`WOLIO-RUNTIME-001`) on overflow or division by zero. Standard `*` and `/` trap if a non-zero fractional remainder remains beyond scale `10^-6`. Explicit `Decimal::mul_round` and `Decimal::div_round` builtins require explicit `RoundingMode` (`HalfEven`, `HalfUp`, `Floor`, `Ceil`, `Truncate`).
  - Implement checked functional bitwise operations for `Int` and `UInt`: `bit_and`, `bit_or`, `bit_xor`, `bit_not`, `bit_shl`, `bit_shr`. Shift amounts are checked (`0 <= n < 64`) and fault with `WOLIO-RUNTIME-001` if invalid. No binary float (`f32`/`f64`) is used anywhere.

### T206: Type-check and execute Functional Stream Combinators with termination-by-construction
- **Depends on:** `T205` | **Blocks:** `T207`
- **Bounded areas:** `crates/wolio-semantic` (submodules `resolver`, `types`, `effects`), `crates/wolio-verify`, `crates/wolio-runtime`
- **Acceptance families:** `V2-STREAM`
- **Self-contained contract:**
  - Enforce bi-directional lambda typing, non-shadowing (`WOLIO-RESOLVE-001`), and pure callback enforcement and dependency checks across `fn` lambdas (`WOLIO-CONTRACT-001`/`WOLIO-DEPENDENCY-001`).
  - Type-check and evaluate `Stream::empty`, `Stream::range`, `map`, `filter`, `fold`, `chunk` (using `PositiveInt`), `paginate` (using `PositiveInt`, `NonNegativeInt` -> `Page<T>`), `zip` (`-> Pair<A, B>`), `take`, `flat_map`, `collect`, `collect_non_empty`, `count`, `any`, and `all` with termination-by-construction on finite sequences.

### T207: Implement immutable `List<T>`, `NonEmptyList<T>`, canonical-order `Map<K, V>`, and canonical `Set<T>`
- **Depends on:** `T206` | **Blocks:** `T208`
- **Bounded areas:** `crates/wolio-semantic` (submodules `resolver`, `types`), `crates/wolio-runtime`
- **Acceptance families:** `V2-DATA` (collections) and `V2-STREAM` (collection streams)
- **Self-contained contract:**
  - Type-check `List<T>`, `NonEmptyList<T>`, `Map<K, V>`, and `Set<T>` (`K` and `T` for sets restricted to `Int`, `UInt`, `String`, `Bool`, or nominal types over them; other key/element types fail with `WOLIO-TYPE-001`).
  - Implement pure value-semantic operations with turbofish constructors, `NonEmptyList::try_from`/`head`/`tail`/`singleton`, `Map::keys`/`Set::items` canonical ordering, and `Stream::from_list`/`from_non_empty`/`from_set`/`from_map` finite stream adapters.

### T208: Implement type-checked deterministic `format(template, ...)`
- **Depends on:** `T207` | **Blocks:** `T209`
- **Bounded areas:** `crates/wolio-semantic` (submodules `types`, `contracts`), `crates/wolio-runtime`
- **Acceptance families:** `V2-DATA` (`format`)
- **Self-contained contract:**
  - Validate at compile time that the first argument to `format(...)` is a string literal whose `{}` placeholder count equals the remaining argument count (`WOLIO-TYPE-001`).
  - Accept only `Int`, `UInt`, `Decimal`, `Bool`, or `String` arguments; reject unextracted nominal types (requiring `.value`), records, enums, or collections (`WOLIO-TYPE-001`).

---

## M10 — Pure Predicates, Architecture Policy & Agent Protocol v2 (`T209`–`T212`)

### T209: Implement reusable pure `predicate` declarations for nominal refinements, streams, and contracts
- **Depends on:** `T208` | **Blocks:** `T210`
- **Bounded areas:** `crates/wolio-semantic` (submodules `resolver`, `types`, `graph`, `contracts`), `crates/wolio-runtime`
- **Acceptance families:** `V2-PRED`
- **Self-contained contract:**
  - Assign deterministic `sym_` IDs with kind `"predicate"` (`wolio.symbol.v1`).
  - Enforce that `predicate` bodies have type `Bool`, call only other `predicate`s, pure `Stream` combinators, and builtin pure constructors/collection accessors, and form a strict DAG (rejecting predicate call cycles with `WOLIO-RESOLVE-001` and operation calls with `WOLIO-CONTRACT-001`).
  - Allow nominal refinement `where` clauses, `Stream` filters, and optional `requires`/`ensures` clauses to call visible `predicate`s.

### T210: Enforce `[architecture]` module dependency allow/deny rules (`WOLIO-ARCH-001`)
- **Depends on:** `T209` | **Blocks:** `T211`
- **Bounded areas:** `crates/wolio-semantic` (submodules `effects`, `graph`), `crates/wolio-verify`
- **Acceptance families:** `V2-ARCH`
- **Self-contained contract:**
  - Parse `[architecture]` `allow_imports` and `deny_imports` rules in `wolio.toml` and include them in the project policy snapshot hash.
  - Check both direct `import` declarations and transitive module dependency paths; any denied edge or edge omitted from an active allowlist fails with `WOLIO-ARCH-001`.

### T211: Upgrade Agent Protocol to v2 (`create_module`, `delete_module`, `add_import`, `remove_import`)
- **Depends on:** `T210` | **Blocks:** `T212`
- **Bounded areas:** `crates/wolio-agent`
- **Acceptance families:** `V2-AGENT`
- **Self-contained contract:**
  - Support `protocol_version: 2` alongside `protocol_version: 1`.
  - Add canonical Wolio code snippet strings (`code: string`) parsed server-side into verified AST diffs, and typed AST payloads for `lambda`, `method_call` (`Stream` combinators), `predicate` declarations, `NonEmptyList`/`List`/`Map`/`Set`/`Decimal`/`UInt`/`Bytes`, and `format`.
  - Add `create_module`, `delete_module`, `add_import`, and `remove_import` plan operations, enforcing `AUTO`/`POST_REVIEW`/`HUMAN_REQUIRED` tiers per `APPROVAL_MATRIX_V1.md` and `[architecture]` policy.

### T212: Extend anti-workaround analyzer for V2 predicates, refinements, streams, and constants
- **Depends on:** `T211` | **Blocks:** `T213`
- **Bounded areas:** `crates/wolio-semantic` (submodule `analyzer`), `crates/wolio-verify`
- **Acceptance families:** `V2-AGENT`, `ANALYZER`
- **Self-contained contract:**
  - Reject vacuous `predicate` bodies or tautological refinement `where` clauses (`true`, `1 == 1`, or ignoring parameters) with `WOLIO-ANALYZER-001`.
  - Extend `WOLIO-ANALYZER-004` constant-folding and `WOLIO-ANALYZER-005` test-literal mirroring to `Decimal`, `UInt`, `Stream`, and `format(...)` expressions.

---

## M11 — V2 Native Parity, Tooling & Algorithmic Benchmark (`T213`–`T216`)

### T213: Lower V2 Functional Streams, collections, predicates, bitwise, and `Decimal` to `VerifiedWolioIr` and LLVM
- **Depends on:** `T212` | **Blocks:** `T214`
- **Bounded areas:** `crates/wolio-ir`, `crates/wolio-codegen`, `crates/wolio-runtime`
- **Acceptance families:** `V2-NATIVE`
- **Self-contained contract:**
  - Extend `VerifiedWolioIr` with `StructuredStreamRegion` (finite ordered stream recipe; optional fusion/SIMD only when preservation evidence passes), 128-bit `Decimal` ops with rounding modes, checked bitwise ops, `NonEmptyList`/`Stream` runtime ABI calls, and pure `predicate` calls.
  - Emit verified textual LLVM IR (`.ll`) and invoke pinned `clang` toolchain (pure Rust codegen, zero `llvm-sys` / `inkwell` C++ build risk).
  - Record differential parity between the interpreter and release-optimized native builds across the snapshot-bound `V2-*` conformance fixtures.

### T214: Update `wolio fmt` and `wolio lsp` for all `CORE_V2` constructs
- **Depends on:** `T213` | **Blocks:** `T215`
- **Bounded areas:** `crates/wolio-format`, `crates/wolio-lsp`
- **Acceptance families:** `V2-NATIVE`, `TOOL`
- **Self-contained contract:**
  - Format `predicate`, `Stream` combinator pipelines, `fn` lambdas, `NonEmptyList`, and turbofish calls canonically with idempotence and `sym_` preservation.
  - Support hover, go-to-definition, references, and rename for `predicate` declarations, lambda bindings, and V2 types in `wolio lsp`.

### T215: Execute 24-task V2 algorithmic, collection, and architecture benchmark (`W04`, `W07`, `W08`)
- **Depends on:** `T214` | **Blocks:** `T216`
- **Bounded areas:** `benchmarks/`
- **Acceptance families:** `V2-BENCH`, `BENCH`
- **Self-contained contract:**
  - Freeze and run 24 algorithmic, stream-processing, exact-financial (`Decimal`), and multi-module architecture tasks × 10 paired seeds across 7 primary arms (`algorithm-v2-r4`: `WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`, `OAC` = `1,680` primary runs under `BENCHMARK_PLAN` `r4`, `max_candidate_evaluations = 16`, plus optional `formal-r4` and `OAC-TS`).
  - Compute 10,000-resample task-clustered paired bootstrap 95% confidence intervals across all 19 metrics (`M01`–`M19`) under `B-RULE-01`, `B-RULE-02`, and `C48-02`, publishing raw records and negative findings.

### T216: Package and verify Wolio V2 Linux x86_64 release distribution
- **Depends on:** `T215` | **Blocks:** `T301` (V3 entry)
- **Bounded areas:** release packaging, CI
- **Acceptance families:** `V2-NATIVE`, `TOOL`
- **Self-contained contract:**
  - Package the V2 Linux x86_64 `.tar.gz` release archive with SHA-256 checksums, verify clean-machine installation, and confirm both `version = "1"` and `version = "2"` sample workflows pass.
  - Consume protected T046 review state and current schema-2 evidence; verify finite streams, legacy-loop rejection and negotiated profile 4 on a provisioned host (ADR-014 C12-01/A12-01). Checkout logs cannot authorize release.

## Session 9 V2 evidence envelope v3 and `G4-TOOLCHAIN` release receipt (`ADR-023`)

Under [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md),
[T216-v2-release-distribution.md](T216-v2-release-distribution.md) is amended in
place per `ADR-020` to emit `RELEASE_EVIDENCE.json` (`wolio.release-gate-receipt.v1`,
`gate_role: "toolchain_release"`), verify clean-machine `evidence: 2` (`policy: 1`)
and coordinated `evidence: 3` (`policy: 2`) workflows for language versions `"1"`
and `"2"`, enforce the six-signal non-sufficiency firewall, and maintain strict
separation from `G4-PACKAGE`, `G5-ADAPTER`, and `G5-FINANCIAL`. Individual
`T2nn-*.md` files remain sole normative task contracts.

## Session 10 V2 benchmark redesign (`algorithm-v2-r4`, `ADR-024`)

Under [ADR-024](../01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md)
and [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md) (`r4`),
[T215-v2-algorithmic-benchmark.md](T215-v2-algorithmic-benchmark.md) is amended
in place per `ADR-020` to execute 7 primary arms (`1,680` runs, `WC`/`WD`/`GO`/
`RUST`/`TS`/`SPARK`/`OAC`, `max_candidate_evaluations = 16` resolving `C46-02`)
across all 19 metrics (`M01`–`M19`) under `B-RULE-01`, `B-RULE-02`, `C48-02`,
and `S10-01`–`S10-12`. Individual `T2nn-*.md` files remain sole normative task
contracts.

## Session 11 consolidated migration and 12-element V2 contract completeness (`ADR-025`)

Under [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md)
and [REVISION-3-MIGRATION](../06-project-management/REVISION-3-MIGRATION.md),
all 16 V2 task contracts (`T201`–`T216`) explicitly declare all twelve mandatory
contract elements and the stale non-immediate `Blocks` mirrors on `T204`/`T205`
above are reconciled (`C49-01`) with zero dependency, milestone, or live-status
changes. Individual `T2nn-*.md` files remain sole normative task contracts.
