`.blueprint/02-specifications/verification/DIAGNOSTIC_SPEC.md`
# Diagnostic Schema and Anti-Workaround Analyzer Rules

Diagnostics are a primary machine interface for AI agents, not just human compiler text.

## 1. Canonical diagnostic shape

```json
{
  "schema_version": 1,
  "code": "WOLIO-EFFECT-001",
  "severity": "error",
  "category": "effect",
  "target": "sym_<lowercase-sha256>",
  "message": "Undeclared effect",
  "violation": {
    "observed": "Console::Write",
    "declared": []
  },
  "source": {
    "file": "src/example.wol",
    "start": 10,
    "end": 20
  },
  "repair": {
    "repairable": true,
    "classes": [
      "remove_operation",
      "modify_contract",
      "split_operation"
    ],
    "forbidden": [
      "suppress",
      "ignore"
    ]
  },
  "impact": {
    "dependents": [],
    "tests": []
  }
}
```

## 2. Core invariants

- Deterministic schema (`schema_version: 1`) and field meaning.
- Stable diagnostic codes; never emit vague `"something went wrong"` messages.
- Repair `classes` identify valid structured alternatives and never include
  `"suppress"`, `"ignore"`, or automatic contract weakening.
- Diagnostics sort deterministically by `(source.file, source.start, code, target)`.

## 3. The 6-Tier Machine-Enforced Diagnostic Hierarchy

To serve industrial vibe coding where the machine enforces 100% correctness without
human code inspection, all Wolio diagnostics are partitioned into a strict 6-tier
hierarchy. Higher tiers represent foundational invariants; lower tiers represent
hyper-strict stylistic and anti-cheat enforcements. Every tier is machine-actionable:

| Tier | Category Name | Description | Default Severity | Exit Code | In-Source Suppression |
|---|---|---|---|---|---|
| **Tier 0** | `FATAL_SYNTAX` | Unparseable grammar, malformed tokens, UTF-8 violations, orphan module mappings | `fatal` | `1` | Strictly Impossible |
| **Tier 1** | `TYPE_RESOLUTION` | Type mismatches, cycle rejection, unhandled Results, illegal shadowing | `error` | `1` | Strictly Impossible |
| **Tier 2** | `BEHAVIORAL_CONTRACT` | Refinement constraints and optional fuzz clause violations/counterexamples | `error` | `1` | Strictly Impossible |
| **Tier 3** | `SECURITY_CAPABILITY` | Zero-unsafe violations, unsandboxed test I/O, secret leaks, linear handle aliasing | `error` | `1` | Strictly Impossible |
| **Tier 4** | `ANTI_HACKING_ANALYZER` | AI reward-hacking: swallowed errors (`Ok`), dependency/effect padding, test mirroring | `error` / `warning` | `1` / `0` | Strictly Impossible (`ANALYZER-001`) |
| **Tier 5** | `HYPER_STRICT_LINT` | "Fierce Complainer": unused vars, dead branches, tautological contracts, naked literals | `error` (default) | `1` | Strictly Impossible |

## 4. Hyper-Strict Linter Rules (`WOLIO-LINT-001`..`006`)

Unlike Rust's Clippy where lints are optional or can be suppressed with `#[allow(...)]`,
**Wolio explicitly treats in-source suppression directives as fatal compilation errors (`WOLIO-ANALYZER-001`)**.
The AI agent must structurally repair the code to satisfy the linter:

| Code | Severity | Meaning | Deterministic Trigger |
|---|---|---|---|
| `WOLIO-LINT-001` | `error` | Unused binding, parameter, or import | An imported symbol, operation parameter, or `let` binding is never referenced within its declaring scope. |
| `WOLIO-LINT-002` | `error` | Dead code or redundant match arm | An AST expression, branch continuation, or `match` arm is provably unreachable given prior conditions or pattern coverage. |
| `WOLIO-LINT-003` | `error` | Tautological contract clause | A `requires`, `ensures`, or refinement predicate is statically identical to `true`, evaluates to a constant identity (e.g., `x == x`), or establishes no constraint on visible state. |
| `WOLIO-LINT-004` | `error` | Naked magic literal in business logic | An integer or string literal appears inside a production business calculation outside of a nominal type constructor (`CustomerId(1)`) or standard mathematical constant (`0`, `1`). |
| `WOLIO-LINT-005` | `error` | Missing intent clause | A public `operation` declaration omits an explicit `intent "..."` clause explaining its semantic purpose. |
| `WOLIO-LINT-006` | `error` | Non-Unit statement expression discard | A statement expression (`expr;`) evaluates to a type other than `Unit`, discarding a value or `Result` without explicit binding. |

## 5. V1 Anti-Workaround Analyzer Rules (`WOLIO-ANALYZER-001`..`005`)

To prevent AI coding agents from introducing reward-hacking workarounds
("akal-akalan") that pass basic typechecks while creating technical debt, `M04`
(`T044`) runs the analyzer pass after static checks and before evidence
aggregation. All five codes have concrete, deterministic triggers:

| Code | Severity | Meaning | Deterministic Trigger |
|---|---|---|---|
| `WOLIO-ANALYZER-001` | `error` | Semantic suppression or verification bypass | Any mutation request, attribute, comment directive, or repair attempt requesting diagnostic suppression, rule disabling, or verification bypass. |
| `WOLIO-ANALYZER-002` | `error` | Swallowed error substituted with constant `Ok` | Inside an implementation of an operation returning `Result<T, E>`, a `match` over a callee `Result` has a `Result::Err(_)` arm that never references its bound error variable and returns `Result::Ok(<constant_or_pure_literal_expr>)`. |
| `WOLIO-ANALYZER-003` | `info` | Mechanical auto-prune | Deterministically remove unused dependencies/imports and dead private bindings only when evaluation/effects/faults are preserved; emit auto_pruned evidence, not rejection. Public effects remain declared upper bounds; never weaken a public guarantee as hygiene. |
| `WOLIO-ANALYZER-004` | `error` | Forbidden hardcoded business constant | Production `implementation` AST contains a literal or **constant-folded pure expression** (e.g., `99 + 1` evaluating to `100`) matching an entry in `wolio.toml` `[analysis]` `forbidden_int_literals = [...]` or `forbidden_string_literals = [...]`. Tests, contract predicates, and `intent` strings are excluded. |
| `WOLIO-ANALYZER-005` | `warning` | Suspicious duplicate arms or test-literal mirroring | Emitted once per construct when either: (a) a `match` expression's normalized arm bodies are structurally identical after bound-variable alpha-renaming, OR (b) a production `if`/`match` condition compares a parameter against an exact non-boundary literal (`!= -1, 0, 1`) that appears as an input argument in a `test` block for that operation (detecting AI test-overfitting). |

### Enforcement boundary

- `WOLIO-ANALYZER-001`, `002`, and `004` are `error` diagnostics: they fail `verify`, block
  `apply` and `finalize`, and require a genuine structural repair.
- `WOLIO-ANALYZER-005` is a `warning` diagnostic: it is recorded in `diagnostics`
  for human/audit visibility without failing `verify` or escalating the approval
  tier (`APPROVAL_MATRIX_V1.md`).
- Neither `WOLIO-ANALYZER-002` nor `003` duplicates `WOLIO-ERROR-001`,
  `WOLIO-DEPENDENCY-001`, or `WOLIO-EFFECT-001` (`002`/`003` run only after `T031`
  checks pass).

## 6. Scalar Boundary and Fuzz Verification Diagnostics (M03 / T032)

To defeat AI test-overfitting and reward-hacking directly at V1 M03 without
waiting for V3 arbitrary generators, `wolio verify --fuzz` tests contract-guarded
operations against automated boundary and scalar inputs:

| Code | Severity | Meaning | Deterministic Trigger |
|---|---|---|---|
| `WOLIO-VERIFY-002` | `error` | Contract postcondition violated under scalar boundary or fuzz input | Under `wolio verify --fuzz`, an operation with `requires`/`ensures` produces an `ensures` postcondition violation or runtime fault when executed with boundary scalar inputs (`Int::MIN`, `Int::MAX`, `-1`, `0`, `1`, inequality boundaries) or deterministic seeded pseudo-random inputs that satisfy `requires`. |

## 7. V3 Capability, Security, Resource, and FFI Diagnostics (`M13`–`M15`)

V3 registers strict compile-time and runtime diagnostics enforcing the capability model, linear resources, and Foreign Function Interface (FFI):

| Code | Severity | Meaning | Deterministic Trigger |
|---|---|---|---|
| `WOLIO-SECURITY-001` | `error` | Opaque `Secret<T>` violation or unvalidated provenance | Constructing `Secret<T>` from literal/pure expression in production code; attempting to access `.value`, apply `==`/`!=`, or pass `Secret<T>` to `format`, `print`, or `std::json`; or constructing domain type from `UntrustedOrigin` without validating checked nominal refinement construction. |
| `WOLIO-EFFECT-002` | `error` | Unsandboxed external I/O | A test/property reaches an external adapter without its registered schema unit environment or authorized ephemeral integration sandbox. |
| `WOLIO-RESOURCE-001` | `error` | Linear `resource` handle aliasing, leaking, or missing `modifies` | Passing the same `resource` binding twice in one call (`f(db, db)`); aliasing via `let b2 = b;`; returning a `resource` without linear transfer; embedding a `resource` in record/enum/collection; or mutating a `resource` without declaring `modifies [handle];`. |
| `WOLIO-FUZZ-001` | `error` | Contract or property fuzzing counterexample | `wolio verify --fuzz` discovers an input satisfying `requires`/`where` that causes an `ensures` violation, property body `false`, or unhandled runtime fault, returning a deterministically shrunk minimal counterexample. |



## Session 3 language registrations and mode rules

| Code | Severity | Phase / Owner | Deterministic trigger |
|---|---|---|---|
| `WOLIO-MODULE-001` | error | Tier 0 / T020 | A discovered Wolio source has no exact manifest module mapping, duplicates a path, mismatches its declaration, or escapes the registered source roots. |
| `WOLIO-TYPE-002` | error | Tier 1 / T044 | Context Spine domain-identity collision defined by MUTATION_SCHEMA_V1; structural similarity alone is not nominal identity. |
| `WOLIO-WASI-001` | error | Tier 3 / T316 | Component/WIT artifact missing, unauthorized, unpinned, digest-mismatched, or requesting disallowed host imports. |
| `WOLIO-WASI-002` | error | Tier 3 / T317 | WIT handle alias, illegal embedding/capture/transfer, cross-instance use, or owned result not immediately consumed. |
| `WOLIO-ACTOR-001` | error | Tier 1 / T320 | Invalid actor state/message type, unsendable handle, duplicate Reply use, unsupervised spawn, or escaped ActorRef. |
| `WOLIO-ANALYZER-006` | error | Tier 4 / T309 | Legacy with_mock or hand-authored mock payload/handler override attempts to replace an authoritative schema adapter. |

`WOLIO-CONTRACT-001` also covers malformed/non-pure refinements in T021 and
impure stream callbacks in T206. Invalid constant refinements use TYPE-001;
failed dynamic try_from returns RefinementError. Optional clause failures
CONTRACT-002/003/004 occur only in the adversarial fuzz harness. A false target
requires filters an input; a false nested requires is a caller failure. Quota,
mailbox, timeout and restart failures use typed ActorError/WitError at runtime,
not static ACTOR-001. Fuzz diagnostic wrappers preserve their underlying cause.

Retired CONTRACT-005/006 (manual loop guards) and FOREIGN-001/002 (host C FFI)
remain reserved and are never emitted or reassigned. Old syntax is rejected with
SYNTAX-001, except manual mocks which use ANALYZER-006.

Auto-prune reports severity info and exit 0. LINT-001 remains an error only for
unresolved unused entities that cannot be removed while preserving semantics;
it does not override the established safe auto-prune pass. Never delete an
unused Result, effectful expression or potentially faulting computation merely
because its binding is unused. Root-cause payload enrichment is Session 4 work.
