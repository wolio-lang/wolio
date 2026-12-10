`.blueprint/02-specifications/CONTRACT_DESIGN.md`
# Behavioral contracts V1 (Nominal Refinement Types & Adversarial Property Synthesis)

Normative with `language/CORE_V1.md` and anchored in
[ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
(Pillar 1: Adversarial Dual-Agent Property Synthesis & First-Class Nominal Refinement Types).
A contract belongs to a nominal type or an operation; separate contract files and
interface/implementation inheritance are not V1.

## 1. Paradigm Shift: Type-Level Boundaries Over Manual Boolean Proofs

Prior Wolio drafts relied on manually authored boolean `requires` and `ensures`
predicates as the primary correctness check. Under **ADR-010**, relying on an agent
to write both implementation code and its own self-referential boolean predicates
creates circular verification loopholes (e.g., tautological `ensures true` or
hand-tuned predicates that ignore edge cases).

Wolio V1 establishes a two-layer contract architecture:

1. **Primary Correctness Layer — First-Class Nominal Refinement Types & Closed Algebraic Sums (Static & Boundary-Enforced):**
   Domain invariants are encoded directly into types (`PositiveInt`, `NonNegativeInt`,
   `NonEmptyString`, `SanitizedString`, user-defined `type Name = Base where ...;`,
   and closed `enum` variants). The type checker enforces these invariants mechanically
   at every declaration, construction, and call boundary without relying on manual
   boolean clauses.
2. **Secondary Relational Layer — Optional `requires`/`ensures` Evaluated via Adversarial Property Fuzzing:**
   Explicit `requires` and `ensures` clauses on operations are **strictly optional**.
   When present (for cross-parameter relational invariants such as `lo <= hi` or
   relational postconditions), they are **never** accepted as self-referential proofs.
   Instead, they serve as inputs to **Adversarial Dual-Agent Property Synthesis**
   (independent Critic Agent) and are evaluated mechanically via **Adversarial Property
   Fuzzing** (`wolio verify --fuzz`).

## 2. Obligations

| Component | Obligation | Enforcement |
|---|---|---|
| Signature | Callers and implementation agree on nominal and refinement types | static |
| Nominal Refinement (`where` / builtin refinements) | Value satisfies type refinement invariant at construction and boundary crossing | static on constants; checked `Result<T, RefinementError>` (`try_from`) at runtime boundaries |
| `requires` *(optional)* | Multi-parameter domain filter / boundary assumption on entry | static well-formedness; evaluated via Adversarial Property Fuzzing (`wolio verify --fuzz`) only |
| `ensures` *(optional)* | Relational postcondition oracle over parameters and `result` | static well-formedness; evaluated via Adversarial Property Fuzzing (`wolio verify --fuzz`) |
| `errors` | All possible `Result::Err` variants are declared | static conservative analysis |
| `effects` | Transitive effects are contained in declaration and `[capabilities]` | static |
| `dependencies` | All operation calls are listed (unused entries auto-pruned by compiler) | static + Mechanical Auto-Prune |
| `intent` | High-level human purpose, not executable truth | high-level policy specification & acceptance linkage |

## 3. First-Class Nominal Refinement Types

1. **Builtin V1 Refinement Types:**
   - `PositiveInt`: `Int` strictly satisfying `value > 0`.
   - `NonNegativeInt`: `Int` strictly satisfying `value >= 0`.
   - `NonEmptyString`: `String` strictly satisfying byte length `> 0`.
   - `SanitizedString`: `String` containing no decoded ASCII control characters (`U+0000`..`U+001F`). This is not a SQL, HTML, shell, or other context-specific injection-safety guarantee; those boundaries require their own authoritative schema/refinement.
   *(V2 adds `NonEmptyList<T>` in `CORE_V2.md`.)*
2. **User-Defined Nominal Refinements (`type Name = Base where ...;`):**
   - Syntax: `type OrderAmount = Int where (amt) => amt > 0 && amt <= 1000000;` (and in V2, `type ValidPort = Int where IsValidPort;` referencing pure `predicate`s).
   - Refinement expressions must be pure, side-effect-free `Bool` expressions permitting literals, the bound value identifier, arithmetic/logical operators, `if`, exhaustive `match`, and `.value` field access. Calling any `operation` is forbidden (`WOLIO-CONTRACT-001`).
   - Refinement types are nominal: `type OrderId = PositiveInt;` and `type UserId = PositiveInt;` do not coerce implicitly (`WOLIO-TYPE-001`).
3. **Construction & Boundary Enforcement:**
   - **Compile-Time Constant Construction (`R(const_expr)`):** Constructing a refined nominal type directly with a compile-time constant expression evaluates the refinement statically. Invalid constants (e.g., `PositiveInt(0)`, `PositiveInt(-5)`, `NonEmptyString("")`) are rejected at compile time (`WOLIO-TYPE-001` / `WOLIO-CONTRACT-001`). Passing a non-constant runtime expression directly to `R(expr)` is rejected (`WOLIO-TYPE-001`), forcing explicit boundary validation.
   - **Runtime Smart Constructor (`R::try_from(val) -> Result<R, RefinementError>`):** The mandatory boundary constructor for dynamic/runtime inputs. Evaluates the refinement predicate (and any wrapped base refinement predicates transitively) and returns `Result::Ok(R)` or `Result::Err(RefinementError::ConstraintViolated(...))`. Because `Result` must be handled exhaustively (`WOLIO-ERROR-001`), unvalidated data can never silently enter a refined domain type.
   - **Extraction (`.value`):** Extracts the underlying representation value cleanly (`PositiveInt(42).value == 42`).

## 4. Optional `requires` / `ensures` and Adversarial Dual-Agent Property Synthesis

- **Optional Syntax:** Operations whose invariants are fully captured by their parameter and return refinement types should omit `requires`/`ensures` clauses entirely.
- **No Self-Referential Proof:** The Generator Agent must not author or certify its own verification oracle. An independent Critic derives optional clauses and adversarial tests from the owner policy/schema/intent; implementation similarity is not evidence of correctness. Tautological clauses (`ensures true;`, `x == x`) are rejected as fatal diagnostics (`WOLIO-LINT-003`).
- **Well-Formedness when Present:**
  - Repeated `requires`/`ensures` clauses form conjunctions in source order.
  - `requires` sees parameters; `ensures` sees parameters and `result` (no `result` in `requires`, `WOLIO-CONTRACT-001`).
  - Both must have type `Bool` and contain no `operation` calls (`WOLIO-CONTRACT-001`). Arithmetic faults inside a contract predicate produce `WOLIO-CONTRACT-004`.
  - `requires` containing literal `false` is rejected statically (`WOLIO-CONTRACT-001`).
- **Adversarial Dual-Agent Evaluation (`wolio verify --fuzz`):**
  1. **Generator Agent:** Produces the `implementation` satisfying nominal signatures and `intent`.
  2. **Critic Agent (Adversary):** Synthesizes adversarial property checks, edge-case inputs, and metamorphic relations targeting boundary conditions and invariant corner cases.
  3. **Adversarial Property Fuzzer:** Samples boundary constants (`MIN`, `MAX`, `-1`, `0`, `1`, refinement thresholds, inequality boundaries) and deterministic SplitMix64 PRNG inputs satisfying parameter refinement types and optional `requires`, then asserts optional `ensures` and Critic properties over every call. Any falsification fails verification with a shrunk counterexample (`WOLIO-CONTRACT-003` / `WOLIO-VERIFY-002` in V1; `WOLIO-FUZZ-001` in V3).
- **Evaluation modes:** `check` validates clause syntax, purity, and types. `run`, ordinary `test`, and production native builds do not evaluate optional `requires`/`ensures`; their evidence is `not_run`. Only the adversarial fuzz harness evaluates these clauses, including nested calls: false target `requires` discards a generated candidate, false nested-call `requires` is `WOLIO-CONTRACT-002`, and false `ensures` is `WOLIO-CONTRACT-003`. Refinement construction and boundary validation remain enforced in every execution mode. Fuzzing is finite empirical evidence, never a universal proof.

## 5. Declared Errors, Effects, and Dependencies

- If return type is `Result<T, E>`, `E` must be a declared closed `enum`; `errors` lists its fully qualified variants. The implementation's possible `Err` variants must be a subset. A call returning `E` conservatively contributes all its declared variants unless exhaustive `match` handles them. Unused declared variants in `errors` are allowed; for a non-`Result` return, `errors` must be empty (`WOLIO-ERROR-001`).
- Runtime faults (`WOLIO-RUNTIME-001`) are distinct from business errors and may never be converted to fake success by generated repairs (`WOLIO-ANALYZER-002`).
- `effects` must contain all direct and transitive effects (`WOLIO-EFFECT-001`) and stay within `[capabilities]` in `wolio.toml`.
- `dependencies` must list all called user operations and effectful builtins (`WOLIO-DEPENDENCY-001`). Under ADR-010, unused entries in `dependencies` or unreferenced imports are mechanically removed by the compiler's **Auto-Prune Pass** (`LOCAL_PROTOCOL_V1.md`) rather than stalling the agent.

## 6. Compatibility and Macro-Capability Governance

Compatibility analysis (`wolio impact`) compares old and new semantic graphs across
signatures, nominal/refinement definitions, closed enum variants, and `error`/`effect`/`dependency`
sets, aligned strictly with `APPROVAL_MATRIX_V1.md` (`ADR-010` Pillar 2):

1. **Internal Evolutions (`AUTO`):**
   - Private implementation edits, private declarations, private nominal/refinement additions, internal error variants, and internal effect changes that remain strictly within `wolio.toml` `[capabilities]` require zero human review (`AUTO`).
2. **Non-Breaking Public Additions (`POST_REVIEW`):**
   - Adding new `pub` operations/types/variants (without altering existing public signatures or breaking external exhaustiveness) is classified `POST_REVIEW`; private module moves remain `AUTO`.
3. **Breaking Public Schema & Capability Changes (`HUMAN_REQUIRED`):**
   - Removing `pub` declarations, modifying arity/nominal/refinement types on `pub` operations, weakening a `pub` operation's refinement return bound or `ensures` guarantee, removing an error variant from a `pub enum` (breaks exhaustive client `match`), adding external `effects` beyond `[capabilities]`, or exceeding resource budgets triggers `HUMAN_REQUIRED`.
   - Non-identical edits to optional `requires`/`ensures` on `pub` operations classify predicate implication as `unknown` unless structurally preserved; unknown compatibility at an exported external boundary requires `HUMAN_REQUIRED` under the public-schema trigger. Internal uncertainty alone is not an approval trigger.

## 7. Frame conditions and invariants

V1 immutable values have an implicit empty write frame: operations cannot mutate
caller values. Stateful resource handles (`resource`), `modifies [...]`, `old(...)`
snapshots, atomic `transaction` frames, and process-isolated actors with supervision
trees belong to `CORE_V3.md`. They are not accepted syntax in V1.

## 8. Required conformance cases

Positive: builtin nominal refinements (`PositiveInt`, `NonNegativeInt`, `NonEmptyString`,
`SanitizedString`), user `type Name = Base where (v) => expr;`, `R::try_from` returning
`Result<R, RefinementError>`, operations omitting optional `requires`/`ensures` cleanly,
optional conjunction `requires`/`ensures` evaluated under Adversarial Property Fuzzing,
closed enum error propagation, explicit effects.
Negative: static constant refinement violation (`PositiveInt(0)`), non-constant direct
refinement construction without `try_from`, non-`Bool` or operation-calling refinement
expression, `result` in `requires`, operation call in predicate, tautological `ensures true`,
false `requires`/`ensures` caught by property fuzzing, predicate overflow (`004`),
undeclared `Err` variant, hidden transitive effect, missing dependency. Native and
interpreter must report the same obligation and failure category.

## 9. Construction and verification edge cases

`R::try_from` takes the immediate declared base type; nested nominal wrappers are
not flattened or implicitly coerced. A false or faulting refinement returns
`RefinementError::ConstraintViolated` with a redacted constraint identifier.
Invalid constant construction is `WOLIO-TYPE-001`; malformed/non-pure constraints
are `WOLIO-CONTRACT-001`. `WOLIO-CONTRACT-004` describes faults while evaluating
optional fuzz clauses, not a way to bypass checked constructors.

V1 Critic tests use the existing `test` grammar and independently authored optional
clauses; V3 adds first-class `property` declarations. Record generator/critic
provenance and policy/schema hashes in evidence. Missing independent oracle or
insufficient valid samples is `unknown`, blocking a required evidence gate;
never report success from zero samples. Small finite input domains may be
exhausted completely. Sampling constraints must not silently exclude invalid
refinement-construction tests or required error cases.

## 10. Assurance ownership and policy/oracle integrity (Session 2 amendment)

Each assurance claim is an obligation record, not a property of the implementation
agent. The record names the obligation, scope, enforcer, method, source/dependency
snapshot, policy or oracle identity, relevant toolchain/adapter and input set, and
the result. The owner supplies business policy and release authority; an agent may
implement within those inputs but may not edit, weaken, replace, or derive a new
oracle from its candidate solely to obtain a passing result. A policy or oracle
change is a separately identified input change that invalidates affected evidence.

The independent Critic can expose counterexamples for the properties it was given;
it is not a universal correctness oracle. A schema that parses or validates
structurally is not evidence that business behavior is correct, and implementation
and oracle similarity is not proof of independence.

Production invariants must name a production enforcer: static checking, a mandatory
runtime guard, an adapter/database constraint, or another owner-approved mechanism.
Refinement construction and its boundary check remain mandatory in every mode.
Optional `requires` and `ensures` remain well-formedness plus `property_fuzz`
evidence only; they are not silently promoted to production guards, and no claim
assumes every property is statically provable. A required invariant without a
named enforcer is `unknown` and blocks its gate.

For financial workloads, a per-value refinement (including a currency-bearing
nominal wrapper) does not establish a cross-record ledger invariant. A transfer or
ledger batch that claims debit/credit balance must name a production database or
adapter constraint, or a mandatory runtime guard executed before commit. The
owner/application supplies currency set, jurisdiction, scale, conversion-rate,
rounding, retry, and retention policy; the compiler does not infer a universal
policy. Decimal scale and explicit rounding remain the V2 language rules.

Transaction evidence must distinguish `rejected_before_commit`, `rolled_back`,
`rollback_failed`, `committed`, and `commit_unknown`. Network/filesystem/WASI and
actor-send effects are not rollback obligations of a resource transaction unless
their adapter explicitly declares a deferred or compensating protocol. Retry
claims require an operation identity, namespace, and validity interval; a crash or
actor restart does not imply cancellation or exactly-once external effects.

Acceptance design includes negative cases: an agent weakens an oracle, substitutes
a policy, reuses a snapshot-bound proof after an input changes, or passes fuzz
samples while violating a production invariant. The owning policy or verifier
must reject or block the candidate and preserve original provenance. These are
designed acceptance cases, not claims of executed tests.

## 11. Requirement and Assurance Contract semantics (revision 3.0 candidate)

This section owns requirement/decision/composition meaning. Source contracts above
remain type/operation clauses; metadata is not a new source declaration or
inheritance mechanism. Encoding belongs to [ASSURANCE_INPUTS_V1](ASSURANCE_INPUTS_V1.md).

One protected project policy contains owner requirements, roots, decisions,
adoptions, delegations, providers, oracles and claims. The external authority
anchor survives deletion of its candidate manifest pointer. A new policy needs
an authentic adoption event; intent, a transcript, package pin or `approved:true`
is not authority. Retirement needs reason, lineage and authorized policy revision.

Root analysis unions application entrypoint, package-under-analysis exports,
exposed/claimed adapter and actor boundaries, and protected expected roots.
Dependency exports become consumer roots only when reachable/claimed; analyzing
that library itself includes all its exports. Tests are not the only roots.
Missing implementation does not retire an expected root. No domain is guessed
from an operation name or Net::Http plus retry. Pure interest may need rounding
policy; unrelated Hello World requires no payment decision or package metadata.

For each requirement keep applicability (`applicable`, `not_applicable`,
`undetermined`), selection (`explicit`, `defaulted`, `unresolved`), validity/authority
(`valid`, `invalid`, `undetermined`), enforcer binding/coverage, evidence, gate,
limitation and invalidation separate. An obligation with no choice needs no
fictional decision. An explicit invalid choice remains explicit and invalid.
An unsafe_to_default or explicit_required constraint forbids defaults; delegated
candidate defaults require exact adopted revision/digest, scope/tenant, recipient,
validity and current revocation state. Installation never adopts a default.

Evaluate schema/integrity first, then roots and bounded applicability, then
selection/authority, enforcer coverage, evidence and gate. A valid closed-fact
exclusion omits behavior from the required set with reason; unknown, missing,
stale or opaque facts never establish exclusion. Three-valued operators obey
all(false,unknown)=false, any(true,unknown)=true and not(unknown)=unknown; validate
the entire rule before short-circuit evaluation. Exhausted evaluation budget is
undetermined, not false. Only declarative typed facts/equality/membership/bounded
graph reachability are allowed; no arbitrary host callback, URL fetch or script.

Compose all reachable/adopted contracts deterministically by conjunction. Sort
identities, resolve exact references and deduplicate identical diamond definitions
with all provenance paths. Different namespaces stay distinct; an authorized
mapping may share a decision variable without deleting either requirement.
Intersect choices/constraints, union gates/enforcer/evidence needs. Empty
intersection is conflict; unknown implication stays unknown. Explicit authorized
choice in the intersection may resolve conflicting default candidates; load order
never selects a winner. A contract cannot weaken core/owner constraints, remove
required tests, escalate capability or substitute its own oracle.

Missing authority/oracle/enforcer or undetermined applicability yields unknown;
proven invalid choice/denial/conflict/bypass fails; an unrun or unavailable stage
is not_run. EVIDENCE_MODEL owns aggregation. A role name is insufficient: provider
artifact and installed guard must cover all relevant commit/effect/retry/fallback/
recovery paths and the same state snapshot, with fail-closed unavailable behavior.
Refinement/fuzz/schema validity cannot replace a cross-record production enforcer.

Decisions survive policy-preserving implementation repair and are not repeatedly
asked. Differing answers require authorized supersession, not last-write-wins.
Revocation/expiry is rechecked at admission/apply/finalize/release; it does not undo
already external effects. Business authority is separate from mutation tier; high
risk strengthens enforcement/evidence without routine human code review.

## Session 2 authority clarification

[ADR-015](../01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md)
strengthens “no routine human code review” to no human source/diff/implementation
review in the product acceptance workflow. Business policy/risks/limits and
protected adoption remain human authority; technical acceptance is mechanical.
Requirement retirement is a separately authorized business revision with reason
and lineage, never a consequence of deleting an implementation or manifest.
APPROVAL_MATRIX owns disposition, ASSURANCE_PROTOCOL_V4 owns authentic answer
scope/expiry/revocation, EXECUTION_TRUST owns actors and EVIDENCE_MODEL owns
admission/aggregation. Source-language clauses and production enforcement remain
unchanged; no new proof semantics follow from the trust amendment.

## Session 3 assurance-method boundary

[ASSURANCE_MODEL](verification/ASSURANCE_MODEL.md) and ADR-016 define the new
candidate ladder and formal admission design. Optional source requires/ensures
remain fuzz-only in supported CORE modes; no production guard, SMT meaning or
proof method is inferred from their syntax. Closed enum/refinement membership
does not itself supply a relation between old/new state or a cross-record ledger
enforcer. Required formal behavior with missing semantics/verifier remains
unknown/not_run and blocks its claim. C28-01's older transition overclaim and
D12-02's clamp mode conflict remain recorded for explicit coordinated resolution.
