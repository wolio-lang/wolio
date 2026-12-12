# Wolio semantic obligation model — Session 4 candidate

This document is a normative design rule inside the revision-3.0 documentation
candidate. It defines obligation categories and traceability; it does not claim
that a compiler, verifier, runtime, adapter, database, or proof kernel exists.
Assurance method meanings and formal admission are owned by
[ASSURANCE_MODEL](verification/ASSURANCE_MODEL.md); graph identity remains in
[SEMANTIC_MODEL](SEMANTIC_MODEL.md).

## 1. Obligation record

An obligation is identified by `obl_` plus the canonical hash of its protected
requirement revision, category, stable key, semantic revision, and explicit scope.
The record contains proposition/transition relation, domain and quantifiers,
assumptions, dependencies, required methods, enforcer binding, roots, policy and
oracle references, exclusions, limitations, and invalidation causes. It links to
the requirement, decision, contract clause, semantic nodes, checked-IR nodes,
implementation paths, enforcer, evidence children, and release gate. The record
is immutable for a snapshot; a changed proposition or binding creates a new
revision with old/new lineage.

## 2. Obligation categories and boundaries

| Category | Semantic representation | Checked IR / rule | Verification and enforcement boundary | Failure mode | Required evidence |
|---|---|---|---|---|---|
| Value-local invariant | Value node, type, literal domain, predicate over one value | Typed value plus asserted predicate and boundary provenance; reject invalid construction | A01/A02 static; A03 runtime guard for dynamic input; A04/A05 for sampled/bounded behavior | invalid value, overflow, division fault, missing boundary check | obligation, domain, constructor paths, guard/static result and inputs |
| Nominal/refinement invariant | Nominal type identity plus normalized refinement predicate | Type/refinement node and checked constructor/cast edge | A02 static where decidable; A03 guard for runtime construction; A04 optional adversarial clauses | forged nominal value, predicate violation, stale refinement | type definition digest, all construction paths, guard or test evidence |
| Pure relational invariant | Pure function relation over inputs/results, including pre/post and frame-free dependencies | Function relation, calls, effects, faults, and termination marker | A02 effect safety; A04/A05 testing or bounded checks; A07/A08 proof when semantics and verifier exist | wrong output, hidden effect, vacuous premise, incomplete domain | proposition, oracle, domain, relation result/counterexample, proof receipt if claimed |
| Arithmetic and numeric invariant | Numeric type, width/scale, rounding, overflow and fault semantics | Arithmetic operation with explicit numeric mode and fault edges | A02/A03; A04/A05; A07 proof only under exact arithmetic semantics | overflow, divide by zero, rounding drift, `Decimal` policy mismatch | numeric semantics/policy digest, boundary cases, faults and oracle |
| Termination invariant | Well-founded measure, finite stream bound, or explicit partial-correctness scope | Loop/stream/recursion node with measure and completion obligation | A02 for finite-by-construction forms; A05/A06 bounded; A07 proof for total termination | nontermination, cutoff mistaken for completion, resource exhaustion | measure/bound, completion trace, fairness/assumptions, proof or bounded result |
| Error/effect invariant | Declared error algebra, effect set, capability set and transitive closure | Effect/error edges and fail-closed operation boundary | A02 static; A03 runtime capability/error guard; A10 adapter for external faults | swallowed error, undeclared effect, ambient capability, ambiguous fault | declaration/closure, guard installation, fault mapping and negative cases |
| State-transition invariant | State variables, legal states, transition relation, pre/post and frame | State node, transition edge, preserved fields and observable faults | A05/A06 model checking; A07/A08 proof; A03 runtime transition guard | illegal transition, lost update, invalid recovery, stale state | initial state, transition/model digest, traces, correspondence limits and guard evidence |
| Ownership/resource invariant | Resource identity, owner, lifetime, alias/borrow state, release and quota | Acquire/use/release edges, ownership transfer and cleanup obligations | A02 static where expressible; A03 runtime; adapter/runtime for actual handles | alias, leak, double release, use-after-release, cleanup failure | ownership graph, lifecycle traces, adapter capability/quota and cleanup result |
| Transaction invariant | Transaction scope, read/write set, commit/rollback outcomes, identity and recovery relation | Transaction node with effect set, atomic region, outcome edges and retry identity | A03 runtime guard; A06 model; A10 adapter/database enforcement | rollback failure, commit unknown, retry duplication, isolation violation | adapter/schema/isolation digests, concurrent/recovery traces, durable identity and oracle |
| Actor/concurrency invariant | Actor state, typed mailbox, send/reply, supervision, schedule/restart/failure model | Actor/message/supervision edges and bounded mailbox transitions | A06 model; A03 runtime supervision; A10 service adapter for external effects | race, mailbox loss, restart ambiguity, duplicate external effect | schedule/clock/restart trace, mailbox bounds, supervision config and external evidence |
| Temporal invariant | Temporal predicate over traces, clocks, deadlines, fairness and retention interval | Trace proposition with time source and observation points | A06 model checking; A04 tests for sampled timing; A03 runtime clock/timeout guard | missed deadline, unfair schedule, clock ambiguity, finite trace overclaim | clock/config digest, bounds/fairness, trace coverage and limitations |
| External system invariant | Authenticated adapter contract, schema, environment assumptions, service/database state and oracle | External boundary node with capability, request/response, schema and enforcer path | A10 production adapter/database/oracle; A03 local guard; A04/A05 integration tests | schema-valid but wrong behavior, missing isolation, unavailable service, false exactly-once | service/schema/image/config digests, real requests, readiness/cleanup, independent oracle |
| Business policy invariant | Protected requirement, decision, authority/scope/tenant/expiry/revocation, policy and oracle | Policy/decision binding and required-set edge; no source deletion can erase it | Human supplies business authority; machine checks binding and all technical children; A10 enforces operationally | unauthorized policy change, default drift, weakened oracle, unresolved ambiguity | decision receipt, authority lineage, policy/oracle digest, enforcer and gate result |

Static checking can establish only the portion of a category represented by
closed language semantics and reachable analysis. Runtime guards establish named
paths and modes, not universal behavior. Adapters/databases are required for
external state, isolation, durability, cross-record invariants, and commit
outcomes. Business authority chooses intent and policy; it does not waive missing
technical evidence. Unsupported semantics are `unknown`/`not_run`/`blocked`.

## 3. Trace from intent to release

The mandatory path is:

`business intent → requirement revision → authorized decision → contract clause →
semantic graph obligation → checked IR discharge edges → implementation paths →
installed enforcer → evidence children → aggregate assessment → release gate`.

Each edge carries source/target identity, revision digest, scope, producer,
snapshot and provenance. The graph records both required and discharged edges;
an absent implementation is an unresolved edge, never an implicit retirement.
Evidence aggregation consumes the complete protected required set and preserves
all child statuses. A gate opens only when every applicable child is current,
method-compatible, authorized, and successful within its declared boundary.

## 4. Preservation and invalidation rules

* Removing a source declaration, test, export, package, manifest pointer, or
  generated file leaves the protected obligation/root and creates an unresolved
  mapping; it cannot produce `not_applicable`.
* Replacing an implementation preserves the obligation revision only when the
  semantic proposition, scope, policy, oracle, enforcer and required methods are
  unchanged and the new mapping is rechecked. Old evidence is not reused by ID.
* Package identity, policy/default/delegation/revocation, compiler/solver/kernel,
  target, adapter, database schema/isolation, external service, oracle, or source
  changes invalidate dependent edges and evidence by dependency closure.
* A policy revision creates a new decision/obligation revision with authorized
  lineage. An agent cannot self-authorize it, weaken its oracle, or delete it by
  deleting a symbol or manifest entry.
* An unsupported operation or target is rejected explicitly; meaning-changing
  lowering is not a discharge edge. Missing correspondence or stale checked IR
  is `unknown`/`not_run`, never pass.
* A valid counterexample disproves only the exact scoped proposition. Invalid
  certificates, infrastructure failures, and incomplete exploration block or
  leave adequacy unknown; they do not rewrite the theorem or erase history.

This model does not add syntax, wire keys, status values, task IDs, or a proof
format. Those changes require the coordinated amendment and owner review
prerequisites in ADR-016.
