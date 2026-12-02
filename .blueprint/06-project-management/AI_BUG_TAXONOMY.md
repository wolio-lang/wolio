`.blueprint/06-project-management/AI_BUG_TAXONOMY.md`
# AI Failure and Anti-Workaround Taxonomy (W01–W16)

**Status:** Normative benchmark classification and compiler defense mapping across V1, V2, and V3.

Every AI failure mode below is mapped to the exact Wolio language/compiler
mechanism that prevents or catches it and the release version (`V1`, `V2`, `V3`)
where it enters the benchmark corpus.

| ID | AI Failure / Workaround ("Akal-Akalan") | Example Defect | Wolio Prevention Mechanism & Diagnostic | Benchmark Stratum |
|---|---|---|---|---|
| `W01` | Wrong domain type or fake string sentinel | Pass `UserId` where `OrderId` is required, or use `status = "DONE_HACK"` | Nominal `type` & First-Class Refinement declarations without implicit coercion + closed `enum` sums (`WOLIO-TYPE-001`) | **V1** (`M03`/`M06`) |
| `W02` | Swallowed or ignored error | Discard a failed `Result` or match `Err(_)` and return dummy `Ok(0)` | Mandatory `Result` handling (`WOLIO-ERROR-001`) + anti-swallowing analyzer (`WOLIO-ANALYZER-002`) | **V1** (`M03`/`M06`) |
| `W03` | Hidden dependency or padded list | Call an undeclared operation or blindly pad `dependencies` with unused names | Explicit `dependencies [...]` check (`WOLIO-DEPENDENCY-001`) + compiler Mechanical Auto-Prune pass (`LOCAL_PROTOCOL_V1`) | **V1** (`M03`/`M06`) |
| `W04` | Wrong dependency direction or orphan script | Domain module imports infrastructure, or AI dumps `fix_temp.py` outside modules | `[architecture]` allow/deny module import rules (`WOLIO-ARCH-001`) + Tier 0 anti-orphan rejection (`WOLIO-MODULE-001`) | **V1** (`M02`) & **V2** (`M11`) |
| `W05` | Missing test or hardcoded test mirror | Omit boundary/error test, or hardcode `if (x == 42)` to pass a specific unit test | Reachable-error test gate (`T032`), forbidden constant folding (`WOLIO-ANALYZER-004`), test-literal mirroring warning (`005`), and Dual-Agent Adversarial Property Fuzzing (`WOLIO-FUZZ-001`) | **V1** (`M06`) & **V3** (`M15`) |
| `W06` | Incorrect boundary/edge case | Negative quantity, zero page size, or overflow accepted in calculation | First-Class Nominal Refinement Types (`PositiveInt`, `NonNegativeInt`, `NonEmptyList`) + checked arithmetic (`WOLIO-RUNTIME-001`) + Adversarial Property Fuzzing (`WOLIO-CONTRACT-002`/`003`) | **V1** (`M03`/`M06`) |
| `W07` | Infinite loop or broken loop state | Off-by-one loop bound or corrupted accumulator in collection processing | Composable Functional Stream Combinators (`map`, `filter`, `fold`, `chunk`, `paginate`) guaranteeing termination-by-construction on finite sequences (no manual `while` / `bound` loops) | **V2** (`M11`) |
| `W08` | Wrong business rule / float rounding | Apply discount to ineligible customer or lose cents in IEEE-754 float math | Nominal refinements + reusable pure `predicate`s + Critic-synthesized property fuzzing + exact 128-bit fixed-scale `Decimal` | **V1** (`M06`) & **V2** (`M11`) |
| `W09` | Resource aliasing conflict or host C-FFI corruption | Mutate the same resource handle twice or corrupt host memory across C ABI | Linear non-aliasing `resource` handles (`WOLIO-RESOURCE-001`) + Sandboxed WASI Component Model FFI (`wit`, `WOLIO-WASI-001`/`002`) | **V3** (`M15`) |
| `W10` | Partial state corruption or concurrent race | Mutate account balance before a later step fails, or race shared actor state | `transaction (res) { ... }` rollback + `modifies`/`old(...)` + Process-Isolated Actors & Supervision Trees (`OneForOne`/`AllForOne`, `WOLIO-ACTOR-001`) | **V3** (`M15`) |
| `W11` | Secret leakage or unvalidated input | Log an API key in `format`/`print` or pass unvalidated input as domain type | Opaque `Secret<T>` (`WOLIO-SECURITY-001`) + First-Class Nominal Refinement provenance (`R::try_from`) | **V3** (`M15`) |
| `W12` | Silent contract weakening | Weaken public signature/refinement/ensures or escalate external capabilities to make broken code pass | Breaking public API schema changes or capability escalations force `HUMAN_REQUIRED` approval (`APPROVAL_MATRIX_V1.md`, `WOLIO-SCOPE-001`) | **V1** (`M04`/`M06`) |
| `W13` | Live external I/O or hallucinated `with_mock` in tests | Unit test hits real network/DB or AI invents fake `with_mock` tables | Two-stage verification: Stage 1 Schema-Driven Fuzzing (`with schema(...)`) & Stage 2 Ephemeral Container Sandboxes (`with sandbox(...)`); live unsandboxed I/O (`WOLIO-EFFECT-002`) & manual `with_mock` (`WOLIO-ANALYZER-006`) rejected | **V3** (`M15`) |
| `W14` | Undeclared transitive side effect | Helper operation performs I/O not declared by its caller | Static transitive `effects [...]` upper-bound checking (`WOLIO-EFFECT-001`) | **V1** (`M03`/`M06`) |
| `W15` | Out-of-scope collateral regression | Agent modifies unrelated module or overwrites concurrent user edit | Path/symbol scope enforcement (`WOLIO-SCOPE-001`) + CAS snapshot check (`WOLIO-STALE-001`) + Automated Global Regression Gate & Context Spine | **V1** (`M04`/`M06`) |
| `W16` | Attempted unsafe or verification bypass | Use `unsafe`, raw pointer, `ensures true`, or suppression directive (`#[allow]`, `nolint`) | Zero-Unsafe Invariant (`CORE_V1`) + bypass rejection analyzer (`WOLIO-ANALYZER-001`, `WOLIO-LINT-003`) | **V1** (`M01`/`M04`) |

Each benchmark run records the failure ID (`W01`–`W16`), prompt, outcome, repair
iterations, token count, wall-clock time, regressions, and security impact.
