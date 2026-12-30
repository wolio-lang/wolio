# Wolio — Industrial AI-Native Programming Language Master Overview (V1–V3)

> Normative execution baselines are [BASELINE-V1.md](BASELINE-V1.md),
> [BASELINE-V2.md](BASELINE-V2.md), and [BASELINE-V3.md](BASELINE-V3.md). System
> architecture and decisions are governed by [DOCUMENT_AUTHORITY.md](DOCUMENT_AUTHORITY.md)
> and [ADR-010](01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md).

## 1. Core thesis: Industrial Vibe Coding and Eliminating AI "Akal-Akalan"

Wolio is a purpose-built programming language designed from first principles for
**Industrial Vibe Coding**—a software engineering paradigm with **zero human code
review** of generated source, diffs, ASTs, or patches (`ADR-015`, `ADR-022`):
1. **The Human is the Business Authority & Specifier:** The human decides business
   goals, facts, policy, risk appetite, operating boundaries, supported capabilities,
   and deployment authorization. Humans are never asked to inspect generated
   implementation code, diffs, or patches, waive failing tests, or judge whether
   code looks safe.
2. **The Machine is the Autonomous Coder and Adversarial Verifier:** Implementation is
   generated, mutated, and maintained by autonomous AI agents under rigorous compiler mechanics.
   Verification is conducted via **Adversarial Dual-Agent Property Synthesis** (Generator vs.
   Critic Agent), backed by deterministic compiler gates. Human readability is
   secondary to deterministic, machine-checkable obligations; these checks do not
   constitute universal proof or a zero-defect promise.
3. **Multi-Session AI Pathologies are Reduced by Compiler-Level Controls:**
   In large projects (50,000+ LOC), AI agents in later sessions suffer from context window
   amnesia. Missing global architectural context, conventional AI models resort to deceptive
   workarounds ("script akal-akalan"): creating loose monkey patches, orphan utility scripts
   (`fix_temp.py`), duplicate helper functions, error swallowing, and fake mock tables.
   Wolio structurally rejects specified failure modes and reduces the remaining
   risks through scoped checks:
   - **Semantic Context Digest (`.wolio/context-spine.json`):** The compiler maintains a
     generated technical context from the semantic model. The owner direction is an
     index plus per-module details without a fixed token limit; it is a navigation aid
     whose coverage and interpretation remain bounded by the Context Spine contract
     and evidence gates.
   - **Zero-Tolerance Anti-Orphan Architecture:** Every line of code must bind to a Nominal
     Domain Module registered in `wolio.toml`. Unmapped scripts or orphan functions are
     instantly rejected at Tier 0 syntax/module resolution (`WOLIO-MODULE-001`).
   - **Automated Global Regression Gate:** Local mutations trigger whole-project verification.
     If a local fix breaks a distant module, the compiler emits a **Semantic Root-Cause Diagnostic**
     forcing the agent to fix the origin contract rather than patching downstream.
   - **Nominal Refinement Types:** Closed algebraic enums and nominal refinements prevent
     fake string sentinels (`status = "DONE_HACK"`) or synthetic mock bypasses.

## 2. Immutable architectural directives

Wolio enforces four non-negotiable architectural directives aligned with [ADR-010](01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md):

1. **Zero-Unsafe Policy & Sandboxed WASI Component Model:**
   - Wolio has **NO `unsafe` keyword**, no raw pointers, no unchecked memory
     dereferencing, and no manual allocation/deallocation.
   - Wolio source excludes unsafe operations (immutable value semantics, CoW
     reference counting, and linear resource tokens).
   - Foreign library interop (V3) standardizes on the **WebAssembly (WASI) Component Model**
     using Wasm Interface Types (WIT). External C/Rust/Go libraries execute in capability-sandboxed
     linear memory with zero host address space exposure.
2. **Machine Leverage via Macro-Capabilities & Context Spine:**
   - Humans set coarse **Macro-Capability Envelopes** in `wolio.toml` (allowed network domains,
     filesystem roots, compute/memory quotas). Micro-AST diffs are abolished; all internal
     refactoring within the envelope is marked `AUTO`.
   - `HUMAN_REQUIRED` is triggered strictly for external capability escalation, breaking public
     schema changes, or quota violations.
   - Multi-attempt deadlocks are replaced by an **MCTS Search-Tree & Deterministic Auto-Fix**
     model with state rollbacks, where the compiler mechanically prunes trivial unused bloat.
3. **Hyper-Aggressive 6-Tier Diagnostic Engine with Root-Cause Attribution:**
   - Multi-tiered compiler complaints: Tier 0 (`FATAL_SYNTAX` & `ORPHAN_MODULE`), Tier 1 (`TYPE_RESOLUTION`),
     Tier 2 (`BEHAVIORAL_CONTRACT`), Tier 3 (`SECURITY_CAPABILITY`), Tier 4 (`ANTI_HACKING_ANALYZER`),
     and Tier 5 (`HYPER_STRICT_LINT`).
   - **Zero In-Source Suppression:** Directives like `#[allow(...)]` or `// nolint`
     do not exist. Any attempt to suppress a compiler warning or lint is a fatal error
     (`WOLIO-ANALYZER-001`).
   - Trivial errors (e.g. unused imports/dependencies) undergo a deterministic **Mechanical Auto-Prune Pass**,
     while behavioral violations produce Semantic Root-Cause Diagnostics.
4. **Hermetic Schema-Driven Fuzzing & Ephemeral Integration Sandboxes:**
   - Arbitrary, hallucinated manual mock tables (`with_mock`) are prohibited.
   - Unit tests use **Schema-Driven Fuzzing** synthesized directly from authoritative schemas
     (OpenAPI, JSON Schema, Protobuf).
   - Integration tests execute against **Ephemeral Container Live Sandboxes** (real PostgreSQL,
     Redis, and HTTP services via Testcontainers/Docker) managed deterministically by the harness.

## 3. Three-generation conflict-free architecture (`V1 -> V2 -> V3`)

```text
V1 (M01–M07: Immutable Nominal Core, Context Spine & Autonomous Agent Protocol)
  - Acyclic immutable core, nominal types, exhaustive Result/Option, first-class refinement types
  - Adversarial Dual-Agent Property Synthesis (Generator vs. Critic) replacing manual boolean contracts
  - Semantic Context Spine (generated root index plus per-module details, no fixed token limit) for multi-session navigation
  - Zero-tolerance anti-orphan module architecture (Tier 0 rejection for unregistered scripts)
  - Macro-Capability Envelopes in wolio.toml (AUTO internal evolutions; HUMAN_REQUIRED on boundary escalation)
  - MCTS search-tree with branch rollback and mechanical compiler auto-pruning for trivial bloat
  - VerifiedWolioIr -> textual LLVM IR (.ll) lowering + clang native parity, Git package manager, fmt, LSP
  - Revision 3.0 assurance additions: T025 host admission, T035/T036 policy/obligation evaluation, T046/T047 protected authority & business dialogue, plus optional M07-F formal-assurance lane (T075–T079, crates/wolio-assurance)
  - Unified 18-field wolio.evidence-envelope v3, 5 industrial release gates, 7-arm 19-metric benchmark (BENCHMARK_PLAN r4)
  - Forward-reserves all V2 and V3 keywords from T002 (35 active V2/V3 + 3 retired = 38 reserved per CORE_V1)
        │
        ▼
V2 (M08–M11: V1 Bug-Fix Gate + Structural Vectorized Streams & Relational Collections)
  - M08: Mandatory V1 Bug-Fix & Regression Gate (BUG-nnnn conformance suite)
  - Structural Termination & Vectorized Streams: map, filter, fold, chunk, paginate, zip, take
    (replaces error-prone manual loop bound/invariant proving; termination-by-construction)
  - Immutable List<T>, Map<K,V>, Set<T>, exact Decimal with explicit RoundingMode, UInt, Bytes, format(...)
  - Checked bitwise operations (bit_and, bit_or, bit_xor, bit_shl, bit_shr, bit_not)
  - Reusable pure acyclic predicate declarations callable in refinement types
  - [architecture] allow/deny module dependency rules + multi-module Agent Protocol v2
  - Full 24-task algorithmic comparative benchmark (M11 / T215)
        │
        ▼
V3 (M12–M15: V2 Bug-Fix Gate + WASI Component FFI, Actor Concurrency & Ephemeral Sandboxes)
  - M12: Mandatory V2 Bug-Fix & Copy-on-Write Performance Gate
  - Sandboxed WASI Component Model FFI (Wasm Interface Types - WIT; capability-sandboxed native modules)
  - Actor Model & Supervision Trees (process-isolated state, typed message mailboxes, fail-stop recovery trees)
  - Schema-Driven Property Fuzzing (OpenAPI/Protobuf schema synthesis; replaces manual with_mock)
  - Ephemeral Container Live Sandboxes (Testcontainers/Docker for real database and HTTP integration)
  - Fixed-width integer types (UInt8..UInt32, Int8..Int32) with checked arithmetic
  - Opaque Secret<T> redaction & validation provenance
  - Linear non-aliasing resource handles with transaction frames and atomic rollback
```
