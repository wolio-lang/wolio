# Checked IR and proof architecture

## Pipeline

`Source AST → TypedSemanticGraph → ObligationGraph → CheckedWolioIr →
AssuranceArtifact → IndependentVerifier → EvidenceEnvelope → ReleaseGate`

The source AST preserves source spans and declaration identity. The typed semantic
graph records nominal/refinement types, pure relations, effects, capabilities,
errors, resources, state transitions, transactions, actors, and external-boundary
references. The obligation graph gives each obligation a protected `obl_` identity,
revision, assumptions, enforcer, required method, and discharge edges.

`CheckedWolioIr` is canonical and deterministic. It contains explicit values,
control/state transitions, resource and transaction boundaries, actor messages,
external calls, capability requirements, and observable error/fault behavior
according to the active language version (`V1` constructs in `M07-F`; `V2` pure
predicates/finite streams and `V3` resources/transactions/actors/WIT as versioned
extensions once their semantic tasks exist). It contains no unresolved policy,
implicit effect, unsupported target operation, or unbound external invariant.

### Relationship to `VerifiedWolioIr` (`T050`) and lowering (`T051`–`T053`, `T079`)

`T050` (`crates/wolio-ir`) continues to own the structural `VerifiedWolioIr`
consumed directly by core V1 native codegen (`T051`–`T053`) for empirical parity
without requiring `M07-F`. `T075` (`crates/wolio-assurance`) constructs
`CheckedWolioIr` as the canonical assurance projection bound to the exact `T023`
semantic graph, `T036` protected obligation graph (`obl_`), compiler-derived
`SPO` records (`wolio.spo.v1`), and `T050` `VerifiedWolioIr` snapshot digest.
Core lowering (`T051`–`T053`) never self-certifies semantic preservation; when a
formal lowering claim is required, `T079` independently validates the exact
`CheckedWolioIr` snapshot against the `T053` target artifact and rejects any
unsupported or meaning-changing lowering.

## Artifact and evidence formats

An assurance artifact is a versioned envelope with:

- obligation/requirement/decision/contract identities;
- semantic snapshot, source/IR digests, policy/oracle digest;
- producer, method, toolchain, target and adapter identity;
- trusted-base declaration and dependency closure;
- method payload: certificate, replayable solver trace, proof term, model trace,
  or source/target relation;
- status, limitations, and invalidation causes.

Multiple payloads are allowed only when each is independently typed and verified.
A solver trace is evidence of replay under its declared kernel; it is not a proof
claim without the trusted checker. A proof term is accepted only by the independent
kernel. A model trace can establish `model_checked` within its finite bounds. A
translation relation is accepted only for the exact source/target artifact pair.

## Admission and invalidation

Agents and compilers may propose artifacts but cannot self-certify them. T075
rejects missing bindings and unsupported methods. T076 replays and validates the
artifact against the exact semantic snapshot. Any changed source, policy, compiler,
solver, target, adapter, schema, or oracle invalidates dependent artifacts. Failed,
missing, stale, or non-replayable artifacts yield `failed`, `unknown`, `not_run`, or
`blocked` according to the failure, and never `proven`.

## Trusted computing base

The TCB is method-specific and includes the canonicalizer, obligation/IR checker,
verifier or proof kernel, relevant parser/decoder, and declared solver/kernel. It
excludes the agent, source generator, critic, evidence aggregator, and release
controller. Runtime, database, adapter, host isolation, and business authority are
separate enforcers. No verified-compiler claim is admitted without a soundness
argument or per-artifact translation validation.
