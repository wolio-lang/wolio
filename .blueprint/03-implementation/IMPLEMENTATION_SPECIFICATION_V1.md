`.blueprint/03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md`
# Wolio implementation specification V1 (`M01`–`M07`)

Status: revision 3.0 documentation candidate. This document is the authoritative
reference for workspace crate boundaries, dependency direction, and compiler
pipeline staging for Wolio V1 (`[language] version = "1"`, milestones `M01`–`M07`,
core tasks `T001`–`T074`; optional formal-assurance tasks `T075`–`T079`). For V2 (`M08`–`M11`, `T201`–`T216`) and V3 (`M12`–`M15`,
`T301`–`T320`) crate extensions, data representations, and runtime ABI additions,
see [IMPLEMENTATION_SPECIFICATION_V2.md](IMPLEMENTATION_SPECIFICATION_V2.md) and
[IMPLEMENTATION_SPECIFICATION_V3.md](IMPLEMENTATION_SPECIFICATION_V3.md).
All earlier historical crate and milestone sketch files have been removed.

## 1. Compiler and tooling pipeline

```text
source (.wol)
  -> wolio-lexer (tokens + zero-based UTF-8 byte spans; V1+V2+V3 reserved keywords)
  -> wolio-parser / wolio-ast (concrete syntax -> spanned AST)
  -> wolio-semantic (unified compiler middle-end: resolver, types, contracts, effects, analyzer, sym_ graph)
  -> wolio-verify (test runner, evidence aggregation, scalar boundary/property fuzzing, inspect/impact)
  -> wolio-runtime (interpreter execution, checked math, refinement boundaries and fuzz-only optional clauses, native C ABI)
  -> wolio-ir (typed SSA-like IR + structural verifier -> opaque VerifiedWolioIr)
  -> wolio-codegen (verified textual LLVM IR .ll emission + pinned clang compilation)

Optional formal-assurance lane (`M07-F`, `T075`–`T079`, not on core `T070`→`T074` release chain):
  wolio-semantic + wolio-ir (+ read-only target/lowering metadata from wolio-codegen for T079)
  -> wolio-assurance (canonical ObligationGraph/SPO projection, CheckedWolioIr admission, independent verifier boundary, bounded model checking, deductive proof replay, per-artifact translation validation)
  -> shared typed receipt DTO boundary in wolio-diagnostics -> consumed by wolio-verify (T032) after coordinated wire-schema amendment
```

Tooling consumers of the shared semantic model:
- `wolio-agent`: local JSONL transport, canonical Wolio code snippet parser & typed AST diffs, Macro-Capability/tier approvals, schema-versioned Context Spine root/detail generation, Auto-Prune pass, MCTS state rollback, CAS/journal recovery.
- `wolio-package`: Git tag/commit resolution, `wolio.lock`, SHA-256 cache (`~/.wolio/cache/`), `--locked --offline`.
- `wolio-format`: canonical 4-space LF comment-preserving formatter verifying `sym_` ID preservation.
- `wolio-lsp`: stdio JSON-RPC server with in-memory unsaved-buffer overlay and version-checked rename.
- `wolio-cli`: thin command-line composition layer (never implements language semantics).

## 2. Canonical crate boundaries and milestone creation schedule

To eliminate crate fragmentation and inverted dependency hazards between type checking
and semantic graph construction, the middle-end is unified within `crates/wolio-semantic`
with isolated submodules (`resolver`, `types`, `graph`, `contracts`, `effects`, `analyzer`).
Create crates only when their milestone begins (`T001` creates only the `M01` crates):

| Crate | Created in | Responsibility | Allowed workspace dependencies |
|---|---|---|---|
| `crates/wolio-diagnostics` | `M01` (`T001`) | Shared `Span`, `Diagnostic`, `EvidenceRecord`, code registry, canonical JSON helpers | none (leaf data crate) |
| `crates/wolio-ast` | `M01` (`T001`) | Spanned AST nodes for declarations (including nominal `where` refinements), optional contracts, expressions, types, patterns | `wolio-diagnostics` |
| `crates/wolio-lexer` | `M01` (`T001`/`T002`) | UTF-8 validation, tokenization, V1 active (23) + V2/V3/retired forward-reserved keywords (35 active V2/V3 + 3 retired = 38 per `CORE_V1.md`), string escape validation | `wolio-diagnostics` |
| `crates/wolio-parser` | `M01` (`T001`/`T003`) | Recursive-descent/Pratt parser for `CORE_V1` (and `CORE_V2`/`CORE_V3` by version) | `wolio-lexer`, `wolio-ast`, `wolio-diagnostics` |
| `crates/wolio-semantic` | `M02` (`T020`–`T023`; later `T030`/`T031`/`T035`/`T036`/`T044`) | Unified compiler middle-end: `resolver` (`T020`, anti-orphan `WOLIO-MODULE-001`), `types` (`T021`–`T022`, First-Class Nominal Refinement Types `PositiveInt`/`NonNegativeInt`/`NonEmptyString`/`SanitizedString` & `where` bounds), `graph` (`T023`), `contracts` (`T030`), `effects` (`T031`), and `analyzer` (`T044`) | `wolio-parser`, `wolio-ast`, `wolio-diagnostics` |
| `crates/wolio-runtime` | `M02` (`T025` host admission before `T024` interpreter) | Interpreter evaluator, checked arithmetic, nominal refinement smart constructors (`try_from`), optional contract evaluators (`T030`), native C ABI (`T052`) | `wolio-ast`, `wolio-semantic`, `wolio-diagnostics` (NEVER `wolio-codegen` or LLVM) |
| `crates/wolio-verify` | `M03` (`T032`) | Test discovery/runner, obligation evidence binding, `verify` gates, Adversarial Dual-Agent Property Fuzzing (`wolio verify --fuzz`, Critic property & boundary fuzzing) | `wolio-semantic`, `wolio-runtime`, `wolio-diagnostics` |
| `crates/wolio-agent` | `M04` (`T040`–`T044`, `T046`/`T047`) | Local JSONL server, canonical code parsing, `MUTATION_SCHEMA` validation, schema-versioned Context Spine root/detail generation, Auto-Prune pass, MCTS state rollback, AST diffs, scope/approvals, CAS journal | `wolio-parser`, `wolio-semantic`, `wolio-verify`, `wolio-diagnostics` |
| `crates/wolio-ir` | `M05` (`T050`) | Typed SSA-like IR lowering and structural verifier producing opaque `VerifiedWolioIr` | `wolio-semantic`, `wolio-diagnostics` (NEVER LLVM) |
| `crates/wolio-codegen` | `M05` (`T051`) | Emits verified textual LLVM IR (`.ll`) from `VerifiedWolioIr` and invokes pinned `clang` toolchain with runtime linking (pure Rust, zero `llvm-sys` FFI build risk) | `wolio-ir`, `wolio-runtime`, `wolio-diagnostics` |
| `crates/wolio-package` | `M07` (`T070`–`T071`) | Git SemVer resolver, `wolio.lock`, SHA-256 content-addressed `~/.wolio/cache/`, offline install | `wolio-semantic`, `wolio-diagnostics` |
| `crates/wolio-format` | `M07` (`T072`) | Comment-preserving 4-space LF canonical formatter with post-format `sym_` ID check | `wolio-lexer`, `wolio-parser`, `wolio-ast`, `wolio-semantic`, `wolio-diagnostics` |
| `crates/wolio-lsp` | `M07` (`T073`) | Incremental stdio LSP server with in-memory buffer isolation and safe workspace rename | `wolio-parser`, `wolio-semantic`, `wolio-verify`, `wolio-format`, `wolio-diagnostics` |
| `crates/wolio-assurance` *(optional `M07-F`)* | `M07-F` (`T075`–`T079`) | Optional formal-assurance lane: canonical `CheckedWolioIr` / `ObligationGraph` (`obl_`) / `SPO` (`wolio.spo.v1`) admission (`T075`), independent verifier & TCB manifest (`T076`), bounded model checking (`T077`), deductive proof replay (`T078`), per-artifact translation validation (`T079`) | `wolio-semantic`, `wolio-ir`, `wolio-diagnostics` (plus read-only target/lowering capability metadata from `wolio-codegen` strictly for `T079`; NEVER `wolio-agent`, `wolio-verify`, or C++ LLVM FFI) |
| `crates/wolio-cli` | `M01` (`T001`/`T004`) | CLI entrypoint composing active milestone crates and emitting human / `--json` envelopes | All active milestone service crates (optional `wolio-assurance` only when `M07-F` is built) |

## 3. Hard architectural invariants

1. **No dependency cycles:** Cargo crate graph is a strict DAG.
2. **LLVM isolation:** `wolio-runtime`, `wolio-ir`, `wolio-semantic`, and
   `wolio-cli` (in M01–M04 builds) never depend on LLVM.
3. **Pure Rust codegen:** `wolio-codegen` emits textual LLVM IR (`.ll`) and
   invokes `clang`; it does not bind C++ LLVM headers via `llvm-sys` or `inkwell`.
4. **Verified IR gate:** `VerifiedWolioIr` has private fields inside `wolio-ir`
   and can only be constructed by `wolio_ir::verify_ir(...)`.
5. **Single semantic model:** CLI, interpreter, IR lowering, agent protocol,
   formatter, and LSP all consume the same `wolio-semantic` graph.

## 4. Semantic/backend boundary

`wolio-semantic` defines program meaning independently of LLVM, MLIR, and the
physical runtime representation. `VerifiedWolioIr` is a checked interchange
boundary; only codegen consumes it, and codegen must not repair or reinterpret
unsupported operations. Target capability checks fail explicitly. Structural IR
validity proves shape/type obligations only. Differential/equivalence execution
and semantic-preservation proofs are separate evidence methods. Transformations
must preserve effects, faults, refinements, evaluation order, and observables.
Runtime/ABI adapters own ownership, lifetime, release/drop, error mapping, target
capabilities, and quotas. Unsupported target capabilities reject before codegen;
no meaning-changing fallback is permitted.

## 5. Standard Conformance Fixture Header Format

Every test file under `tests/conformance/<family>/*.wol` must declare its execution
mode and expectations via standard comment directives:

```wol
// @mode: lex | parse | check | run | verify | build
// @expect-status: success | failure
// @expect-code: WOLIO-SYNTAX-001
// @expect-stdout: "expected output"
```

The test runner reads these headers to ensure reproducible, hermetic testing across
all developer and AI coding environments.

## 6. Session 4 verification integration

Use the canonical DIAGNOSTIC_SPEC root_cause payload and EVIDENCE_MODEL gate;
do not implement a parallel diagnostic/evidence model. `wolio-semantic` owns orphan resolution, analyzer hints and safe
normalization; `wolio-verify` owns evidence aggregation and affected-closure checks;
`wolio-agent` binds normalized snapshots and rollback. T044 owns spine integrity.
V2 extends these existing passes. V3 T309 adds pinned schema adapters and local
Testcontainers/Docker lifecycle; T312 adds independent property generation and
shrinking. Missing runtime/oracle/stage evidence never becomes pass. Detailed
ownership and required fixtures are embedded in the amended individual tasks.

## Revision 3.0 candidate services (14 core crates + 1 optional `M07-F` crate)

Core V1 (`M01`–`M07`, `T001`–`T074`) introduces no new crate beyond the 14-crate
DAG above. T025 adds host admission/collector service in
wolio-runtime before T024 (AST/semantic/diagnostics dependencies only), shared
receipt DTO in diagnostics, and thin CLI composition. Runtime has no dependency
on verify/agent. T035 adds closed input DTO/canonical codec to diagnostics and
validated input service to semantic, with CLI supplying local bytes; T036 owns
requirement/obligation graph normalization (`req_`/`root_`/`dec_`/`obl_`),
applicability/composition, and required-set derivation in semantic contracts/graph
submodules. Semantic never imports package/agent or runs executable descriptors.
T023 graph storage is reused, not reimplemented.
T032 consumes this data and trusted invocation receipts, owning schema-2 evidence
aggregation/invalidation/reuse. T046 protected controller and T047 dialogue live
in wolio-agent with existing allowed dependencies; no reverse dependency is added.

Optional formal-assurance lane (`M07-F`, `T075`–`T079`, allocated by `ADR-019`
and `PREP-0039`) adds one optional workspace crate, `crates/wolio-assurance`,
keeping the Cargo crate graph a strict acyclic DAG. `wolio-verify` (`T032`)
never imports `wolio-assurance` and never links a solver or proof kernel; formal
receipts cross the independent verifier/collector boundary via typed DTOs in
`crates/wolio-diagnostics` once the coordinated formal wire-schema amendment
(Session 9) is adopted. `T050` (`crates/wolio-ir`) retains structural
`VerifiedWolioIr` for core `T051`–`T053` native builds; `T075` constructs the
canonical assurance `CheckedWolioIr` projection from `T023` + `T036` + `T050`
snapshots without altering core V1 lowering or creating a `wolio-ir -> wolio-assurance`
cycle. M01–M07 core builds remain 14 crates with zero solver/kernel dependencies.

T040 owns profile-4 negotiation/transport, T041 mutation-4 language-1 bodies,
T042 approval/tier, T043 CAS publication/recovery, T044 finalize/MCTS/review
consumption. The external controller process uses protected operator-provisioned
state/keys and EXECUTION_TRUST_V1; writing a checkout file does not implement
principal separation. T046 controls policy activation; T043 consumes its token/
epoch/recovery primitives without T043→T044 cycle. Git descriptors are loaded by
package after T070/T071 and handed as validated data to the same consumer.
M02 console admission cannot claim M03 assurance evaluator is already available.

## Session 9 leaf formal and unified-envelope wire DTOs (`ADR-023`)

[EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md)
and [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
adopt the coordinated Session 9 wire-schema specification without altering any
crate edge above:
- Leaf crate `crates/wolio-diagnostics` (`T035`, zero workspace dependencies and
  zero solver/kernel dependencies) hosts the closed wire structs, closed JSON
  validators, and canonical 64-bit length-prefixed hash encoders for
  `wolio.evidence-envelope` (`schema_version: 3`), 16-group
  `wolio.assurance-input.v3`, coordinated `policy: 2` / `contract: 2`,
  `wolio.checked-ir.v1`, `wolio.spo.v1`, `wolio.assurance-artifact.v1`,
  `wolio.verifier-receipt.v1`, and `wolio.release-gate-receipt.v1` alongside
  unchanged Schema 1 and Schema 2 (`evidence: 2`).
- `crates/wolio-verify` (`T032`) ingests `T076` `wolio.verifier-receipt.v1`
  records strictly through `crates/wolio-diagnostics` DTOs over the `T025`
  trusted collector channel, preserving zero `wolio-verify -> wolio-assurance`
  dependency and keeping core `M01`–`M07` a 14-crate build.
