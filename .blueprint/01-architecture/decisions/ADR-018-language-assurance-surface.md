# ADR-018 — Language assurance surface for agent-generated proof obligations

**Status:** revision 3.0 candidate; documentation preparation only (2026-12-12).
Owner baseline acceptance is pending. This ADR does not authorize compiler,
runtime, verifier, adapter, or task execution.

## Context

Session 5 evaluates whether the existing V1–V3 language is expressive enough for
agent-generated assurance without turning every claim into handwritten proof
syntax. Existing contracts already reserve the relevant constructs: V1 nominal
refinements and optional relational clauses, V2 pure predicates and finite
streams, and V3 resources, transactions, actors, capabilities, and provenance.
The missing boundary is a machine-readable obligation produced from those
constructs and checked independently of the generator.

## Decision

1. The language surface remains deliberately small. Existing constructs carry
   their semantic meaning; no general `proof`, `invariant`, `frame`, or solver
   language is added in this candidate.
2. The compiler derives a **structured proof obligation (SPO)** for each
   assurance-relevant construct. An SPO is semantic output, not source syntax,
   and is admitted only when linked to a protected `obl_` identity from
   `SEMANTIC_OBLIGATION_MODEL`.
3. An SPO contains obligation and revision IDs, category, proposition or
   predicate reference, scope and assumptions, source/semantic snapshot,
   required method, enforcer boundary, discharge candidates, failure mode,
   evidence requirements, and limitations. A generated SPO never asserts that
   its candidate passed.
4. Agent repair consumes a typed counterexample or missing-discharge reason. It
   may change implementation within the protected obligation and policy scope.
   It may not weaken the proposition, remove the obligation, replace an oracle,
   or convert `unknown`, `not_run`, `failed`, or `blocked` into pass.
5. Static checking, runtime enforcement, adapter/database enforcement, and
   business authority remain separate. Typing, fuzzing, or a compiler exit code
   cannot discharge an external-system or business-policy obligation.

## Version allocation

| Capability | Allocation | Boundary |
|---|---|---|
| Nominal/refinement values and checked construction | V1 | Static constants plus mandatory runtime smart constructor |
| Pure predicates | V2 | Acyclic, side-effect-free declarations; property use remains empirical |
| Preconditions/postconditions | V1 | Well-formedness plus adversarial fuzz evidence; not universal proof |
| Frame conditions and immutable state | V1 | Empty write frame is implicit; explicit frames are deferred |
| Typestate | Deferred | Requires a separate state-machine/ABI decision |
| Resource ownership and `modifies`/`old` | V3 | Static ownership plus runtime/adapter scope |
| Transactions and rollback outcomes | V3 | Supporting resource adapter; external effects remain outside rollback by default |
| State machines and actor protocols | V3 | Typed actor/message graph and supervised runtime |
| Bounded iteration and termination | V2 | Finite stream combinators and structural termination; no loop-invariant syntax |
| Explicit termination evidence | V2/V3 | V2 structural evidence; later proof methods need coordinated allocation |
| Effect capabilities and explicit errors | V1 | Static declaration/coverage and typed runtime faults |
| Numeric semantics | V1/V2/V3 | Checked `Int`; fixed-scale `Decimal`; V3 fixed-width/WASI types |
| Provenance-carrying values | V3 | `Secret<T>` and validated external-input provenance |
| Cross-record, external, and business invariants | Adapter/runtime/database | Named production enforcer and independent evidence |

## Consequences and open choices

The current roadmap can express common cases without manual loop invariants.
Algorithms that genuinely need a relational invariant can use existing pure
predicates and contracts as input to a future proof method; they are not treated
as proven. Exact SPO encoding, proof artifacts, trusted-kernel integration, and
model-to-program correspondence remain open and need a coordinated amendment.

The unresolved T304 clamp execution-mode/diagnostic conflict (D12-02) is not
resolved here. C28-01/02 and owner choices about policy, adapters, oracles, and
targets remain open.
