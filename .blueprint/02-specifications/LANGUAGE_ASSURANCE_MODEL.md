# Language assurance model — candidate revision 3.0

This document owns the Session 5 boundary between Wolio source constructs and
machine-generated structured proof obligations (SPOs). It is a candidate
specification, not an implementation or a proof result.

## 1. Feature rules by version

V1 provides nominal/refinement types, checked constructors, explicit `Result`,
effects, dependencies, checked arithmetic, immutable values, and optional
`requires`/`ensures`. Refinement and safety obligations are statically checked
where possible and runtime checked at dynamic boundaries. Optional relational
clauses are only well-formedness plus adversarial property-fuzz evidence.

V2 adds named pure predicates and finite stream combinators. Predicate calls are
acyclic and side-effect-free. Stream sources and combinators terminate by
construction; order, short-circuiting, effects, faults, and refinements remain
part of the obligation through lowering. No manual loop-bound or loop-invariant
syntax is introduced.

V3 adds capability-gated I/O, opaque `Secret<T>` provenance, schema sandboxes,
linear resources, `modifies`, `old`, transactions, WASI/WIT components,
fixed-width integers, actors, supervision, and first-class property fuzzing.
These features produce obligations whose discharge generally combines static
checks with runtime or adapter evidence.

Typestate, general dependent types, arbitrary solver scripts, proof terms in
source, and unconstrained effectful streams are deferred. Cross-record ledger
invariants, database isolation, payment success, external rollback, and
business policy remain adapter/database/runtime or owner-policy obligations.

## 2. Structured proof obligation

For each protected assurance claim, semantic analysis emits a canonical record:

```text
spo_id = H("wolio.spo.v1", obligation_revision, category,
           proposition_digest, scope_digest, semantic_snapshot)
{
  obligation, category, proposition, assumptions, scope,
  source_snapshot, semantic_snapshot, required_methods,
  enforcer { kind, boundary, provider_ref, on_failure },
  discharge_candidates [{ method, artifact_kind, verifier_ref }],
  evidence_requirements, failure_modes, limitations, provenance
}
```

The exact wire encoding is deferred to the assurance-input and protocol owners.
`spo_id` is not a replacement for `obl_` identity. A changed proposition,
scope, assumption, policy, compiler/toolchain, target, adapter, schema, or
oracle creates a new revision or invalidates the dependent record. Deleting a
source declaration leaves the protected obligation unresolved.

An SPO may be discharged only by an admitted method compatible with its category.
A structurally valid SPO, parsed proof artifact, or generated test is not itself
a discharge. Missing verifier, unavailable tool, zero valid samples, stale
snapshot, or unsupported target yields `unknown`, `not_run`, or `blocked` under
the existing assurance/evidence rules.

## 3. Category mapping

| Category | Typical language source | Primary discharge | Required boundary |
|---|---|---|---|
| Value-local | expressions, records, enums | static/type check | compiler |
| Nominal/refinement | `type ... where`, `try_from` | static + boundary guard | compiler/runtime |
| Pure relational | predicate, `requires`/`ensures` | fuzz, bounded check, or future proof | independent oracle |
| Arithmetic/numeric | checked `Int`, `Decimal`, fixed-width | static/runtime fault + numeric fixtures | runtime/adapter for policy |
| Termination | finite streams | structural analysis | compiler |
| Error/effect | `errors`, `effects`, capabilities | static closure + runtime fault evidence | compiler/runtime |
| State transition | resource/actor state | model/runtime evidence | runtime/adapter |
| Ownership/resource | `modifies`, linear resource | static ownership + cleanup evidence | runtime/adapter |
| Transaction | `transaction`, `old` | adapter savepoint/commit evidence | resource adapter |
| Actor/concurrency | typed messages, supervision | bounded schedule/runtime evidence | actor runtime |
| Temporal | policy/contract metadata | model/runtime monitoring | named monitor/enforcer |
| External system | WIT, fs/net/time/database | adapter contract and integration evidence | adapter/database |
| Business policy | protected requirement/decision | owner authority + production enforcer | policy authority |

## 4. Agent generation and repair

The generator may emit source and an SPO request, but cannot certify its own
artifact. An independent compiler/verifier or trusted runtime/adapter produces
the result. Repair responses are typed as `satisfy_obligation`, `bind_enforcer`,
`supply_input`, `resolve_authority`, `provide_counterexample`, or `unsupported`.
Each response carries the protected obligation, snapshot, and limitation.
Removing a clause, changing an oracle, weakening a refinement, or silently
changing policy is a rejected repair.

For common cases the agent need not author an invariant: refinements, finite
streams, ownership, and transaction structure generate the relevant SPO. When
an algorithm needs a relational invariant, the agent may propose a pure
predicate/contract and a proof or checking method, but the result remains
unknown until that method has an admitted verifier and evidence.

## 5. Acceptance design (not executed)

Fixture families cover invalid refinement construction; impure or cyclic
predicate; non-finite stream; arithmetic overflow; missing effect/error;
resource alias or unbalanced cleanup; transaction rollback/commit-unknown;
actor mailbox or restart violation; stale SPO after policy/adapter/schema
change; deleted declaration with surviving obligation; weakened oracle; and
unsupported target. Positive fixtures identify the enforcer and evidence;
negative fixtures preserve the original obligation and diagnostic.
