# T078: Replay deductive proof obligations and certificates

| Field | Value |
|---|---|
| Milestone | `M07` |
| Priority | `P1` |
| Depends on | T075, T076 |
| Blocks | none |
| Owner | `wolio-assurance` proof service |
| Acceptance families | `ASSURANCE` |
| Bounded areas | proof obligations, certificate/term codec, kernel replay |
| Report | `.execution/reports/T078.md` |

## Objective and boundaries

Derive explicit proof obligations from the obligation graph and replay proof terms
or solver traces through T076. Each claim names assumptions, proposition, method,
TCB, scope, and limitations. This task does not invent semantics, turn tests into
proof, or claim database, adapter, business-policy, or deployment correctness.

## Acceptance and evidence

Positive fixtures replay valid arithmetic, pure relational, refinement, and state
obligations. Negative fixtures use tautological, stale, weakened-assumption,
wrong-obligation, and malformed certificates; each is rejected or `unknown`.
Non-replayable proof is never `proven`.

## Prerequisites and verification

T075/T076, versioned obligation semantics, pinned proof kernel/solver, and accepted
baseline are required. Unsupported proof method remains blocked.
