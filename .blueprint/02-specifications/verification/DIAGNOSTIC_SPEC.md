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

To serve industrial vibe coding where human inspection of generated source, diffs,
or implementations is excluded from the product acceptance workflow (`ADR-015`), all Wolio diagnostics are partitioned into a strict 6-tier
hierarchy. Higher tiers represent foundational invariants; lower tiers represent
hyper-strict stylistic and anti-cheat enforcements. Every tier is machine-actionable:

| Tier | Category Name | Description | Default Severity | Exit Code | In-Source Suppression |
|---|---|---|---|---|---|
| **Tier 0** | `FATAL_SYNTAX` | Unparseable grammar, malformed tokens, UTF-8 violations, orphan module mappings | `fatal` | `1` | Strictly Impossible |
| **Tier 1** | `TYPE_RESOLUTION` | Type mismatches, cycle rejection, unhandled Results, illegal shadowing | `error` | `1` | Strictly Impossible |
| **Tier 2** | `BEHAVIORAL_CONTRACT` | Refinement constraints and optional fuzz clause violations/counterexamples | `error` | `1` | Strictly Impossible |
| **Tier 3** | `SECURITY_CAPABILITY` | Zero-unsafe violations, unsandboxed test I/O, secret leaks, linear handle aliasing | `error` | `1` | Strictly Impossible |
| **Tier 4** | `ANTI_HACKING_ANALYZER` | AI reward-hacking: swallowed errors (`Ok`), unsafe bypasses and test mirroring; safe hygiene is an informational compiler pass | `error` / `warning` / `info` | `1` / `0` | Strictly Impossible (`ANALYZER-001`) |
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
| `WOLIO-MODULE-001` | fatal | Tier 0 / T020 | A discovered Wolio source has no exact manifest module mapping, duplicates a path, mismatches its declaration, or escapes the registered source roots. |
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
because its binding is unused. The Session 4 rules below define root-cause payloads.

## 8. Semantic root-cause payload (Session 4)

Schema version remains 1: `root_cause` is additive, optional for old readers,
mandatory for new emitters of ANALYZER-002/005, MODULE-001/002, SPINE-001,
TYPE-002 and regression failures. Its fields are:

| Field | Type / meaning |
|---|---|
| `kind` | `error_swallowing`, `test_mirroring`, `duplicate_arms`, `orphan_logic`, `spine_integrity`, `domain_collision`, or `regression` |
| `certainty` | `proven` for a deterministic structural violation or reproduced counterexample; `suspected` for heuristic intent claims |
| `origin` | `{target, source}` identifying the offending declaration/edit; target may be null before resolution |
| `obligation` | Stable obligation ID, or null when none exists |
| `path` | Ordered array of `{from, to, relation}` graph edges from origin to failing consumer; empty for local failures |
| `related` | Array of `{target, source, role}` for callee, discarded error arm, matching test, or existing domain owner |
| `expected` / `observed` | Redacted structural summaries; never secret/runtime payload dumps |
| `hints` | Ordered array of `{action, target, reason}` using the enclosing diagnostic's allowed repair classes |
| `evidence_ids` | Sorted IDs of recorded counterexamples/checks; empty means no behavioral evidence |

Use the canonical diagnostic source span and sort rules. Sort related locations
by `(source.file, source.start, role, target)`; choose the shortest dependency
path, breaking ties lexicographically by symbol IDs. Do not label an edit as a
proven behavioral cause unless replay against the same baseline/candidate and
input isolates it; otherwise report `suspected` and retain the failing obligation.
Hints never authorize suppression, downstream blanket catches, fabricated data,
weakened schemas, or capability escalation.

- **ANALYZER-002:** include the callee Result contract, discarded Err arm, constant
  Ok substitution, and the enclosing result obligation. Suggest propagating the
  typed error or implementing policy-defined typed recovery at its owning operation.
  Merely referencing/logging the error is not evidence of correct recovery; the
  independent behavioral gate still applies. This code is a structural error.
- **ANALYZER-005:** include both matching production/test locations (or duplicate
  arms), normalized comparison and independent Critic obligation. A heuristic
  remains `warning`, certainty `suspected`, and cannot by itself reject valid code.
  Generate independent boundary/property cases; a reproduced behavioral failure
  rejects with VERIFY-002 in V1/V2 or FUZZ-001 in V3, preserving the underlying
  diagnostic and linking the warning. Missing required oracle/evidence blocks
  finalization; never upgrade suspicion into a fabricated counterexample.
- **Regression:** preserve the original failing code and obligation, identify the
  changed producer and downstream contract path, and offer repairs at the owning
  declaration. Never replace a concrete cause with a generic regression error.

## 9. Orphan logic and Context Spine integrity

| Code | Version / owner | Tier / severity | Deterministic trigger and repair |
|---|---|---|---|
| `WOLIO-MODULE-002` | V1 / T020 | 0 / fatal | A parsed Wolio declaration/body has no registered owning module, or an executable AST node is outside a legal declaration/test body. Attach it to its existing domain operation/module; do not invent a patch module to evade resolution. |
| `WOLIO-SPINE-001` | V1 / T044 | 1 / error | The consumed compiler index is missing, malformed, or differs from regeneration for its declared snapshot (omitted symbols/edges, modified identities/refinements, unsupported spine version). Regenerate through the compiler and replan; never edit the index by hand. |

MODULE-001 remains the Tier 0 fatal diagnostic for file-to-manifest mapping;
MODULE-002 covers validly parsed but unowned logic, while malformed grammar uses
SYNTAX-001. Host tooling/documentation is not Wolio source and cannot become an
executable Wolio dependency. Anonymous callbacks belong to their containing
operation; they are not orphan functions. Registered but unused private bindings
use safe auto-prune, not orphan rejection.

A valid spine for an older snapshot or concurrent workspace edit uses STALE-001,
not SPINE-001. TYPE-002 remains the exact nominal identity/provenance collision
code; structurally similar wrappers/helpers alone are not proven duplicates.
Check integrity against the complete semantic graph, including V3 actor state
and supervision edges. Initial generation with no prior index is normal; absence
is an error only when consuming an index asserted to exist. No diagnostic proves
that an agent actually read a file. New codes reject the candidate, trigger normal
rollback/replanning and do not create a HUMAN_REQUIRED category.

## 10. Compiler auto-fix ordering

After resolution and T031's missing-dependency/effect/error checks, calculate safe
unused dependency/import/private-binding removals in canonical symbol order.
Run to a fixed point before analyzer/lint evidence. Emit ANALYZER-003 at `info`
and an `auto_pruned` record per removal, then recheck the normalized candidate.
Do not remove public effect upper bounds, observable initialization, potential
faults, resource finalization, Result handling, or code whose safety is unknown.
Unresolved unused entities use LINT-001; no fatal ANALYZER-003 fallback exists.
`check`/`verify` normalize compiler-owned ASTs without silently editing source;
agent publication includes the normalized diff under the existing CAS journal.
Evidence, impact, approvals and spine bind the post-prune candidate snapshot.
A second pass produces no removals. Info/warnings alone exit 0; any other failed
check retains its own error and exit status.

## Assurance diagnostic schema 2 (revision 3.0 candidate)

EVIDENCE_MODEL owns the three new ASSURANCE registry allocations. ASSURANCE-001/
002 are tier 2 error/category assurance; 003 is tier 2 error/category assurance_input
with configuration exit 2. 001 means a gap, not a proven behavioral failure.
Retain unknown/not_run children; no invented counterexample. Existing concrete
codes take precedence for their exact triggers. LINT-005 remains public intent;
ANALYZER-005 remains a suspected warning, never universal business proof.

Schema 2 retains the existing diagnostic shape, allows source:null when genuinely
unlocated, and adds required reason, affects_command, assessment, response,
ai_question and redaction. Existing diagnostics without an assurance assessment
use null assessment/question/response and their original source/trigger. assessment
contains requirement/root/scope/claim/revision, decision_id or null, origins with
path/pointer/digest, applicability state/rule/facts/bounds/reason, selection/value/
choices/default/delegation refs, authority validity/event/epoch/reason, enforcer
provider/artifact/boundary/coverage/failure refs, evidence required children/status/
limitations, input_digest and gates. No requirement ID is put in a sym_ target.
These are views of owned records, not alternate definitions or agent inputs.

Closed reasons: 001 decision_unresolved, applicability_undetermined,
authority_missing, enforcer_missing, oracle_missing, evidence_stale, stage_not_run,
evidence_missing, analysis_budget_exhausted; 002 choice_invalid, authority_denied,
authority_revoked, choice_conflict, default_conflict; 003 input_missing,
input_malformed, schema_unsupported, feature_unsupported, reference_unresolved,
configuration_limit. Versioned additions require review, not package-defined codes.

INTERFACE owns affects_command/exit relevance. Located diagnostics sort first,
then file/start/code/non-null-target-first/target/requirement/root/decision/reason;
source-null last, absent comparator strings empty only for ordering. Related paths
retain existing shortest-path/lexicographic ordering. Original UTF-8 spans are
unchanged. Escape/untrust publisher prose; redact secrets/PII/runtime payloads.
Typed remediation forbids suppression, required-boundary/test removal, policy/oracle
weakening and capability escalation as repair shortcuts. Ask grouped/deduplicated
business questions only outside valid policy/delegation; unsupported tools/features
are technical responses. Schema 1 keeps legacy meaning; old consumers cannot
approve schema-2 claims from diagnostics-empty output.

## Session 8 counterexample repair, epistemic views, and zero-code-review firewall (ADR-022)

Under [ADR-022](../../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md)
and [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md),
diagnostic schema 1 and schema 2 keep their closed shapes while enforcing three
machine-repair and human-firewall invariants:

1. **Machine-only source coordinates and repair hints:** `source` byte spans,
   `root_cause` dependency paths, `repair.classes`, and shrunk counterexamples
   (`WOLIO-VERIFY-002`, `WOLIO-FUZZ-001`, and optional `M07-F` refutations) are
   machine inputs for autonomous MCTS repair (`T044`) and editor navigation
   (`T073`). `ai_question` is non-null strictly when `response.class == "ask_owner"`
   for an unresolved Plane-4 business choice (`WOLIO-ASSURANCE-001`), never for
   syntax, type, refinement, fuzz, proof, sandbox, quota, or tool-availability
   errors, and never carries diffs, patches, or code-safety sign-off prompts.
2. **Epistemic transparency in schema-2 `assessment`:** Schema-2 `assessment`
   views keep `fact` (`applicability.facts` + `closed` status), `policy`
   (`selection: "explicit"` + `authority`), `assumption` (conditional premises and
   provider coverage bounds), `default` (`selection: "defaulted"` + `default`/
   `delegation` refs), and `unresolved` (`selection: "unresolved"`) distinct so
   agents never invent magic fallback literals (`WOLIO-LINT-004` / `WOLIO-ANALYZER-004`).
3. **Mandatory residual uncertainty & redaction:** `assessment.evidence.limitations`
   and `response.limitation` state explicit sampling, model, TCB, unrun-stage,
   and Session 7 six-pillar financial limits without leaking `Secret<T>`, PII, or
   untrusted publisher injection text.
