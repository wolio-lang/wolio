# T076: Implement the independent trusted verifier boundary

| Field | Value |
|---|---|
| Milestone | `M07` |
| Priority | `P1` |
| Depends on | T075 |
| Blocks | T077, T078, T079 |
| Owner | `wolio-assurance` verifier service |
| Acceptance families | `ASSURANCE` |
| Bounded areas | artifact replay, verifier API, TCB manifest |
| Report | `.execution/reports/T076.md` |

## Objective and boundaries

Replay and validate admitted artifacts in an independent verifier boundary. Declare
the method-specific trusted computing base and distinguish `proven`, `disproven`,
`model_checked`, `tested`, `unknown`, `not_run`, and `blocked`. The agent,
compiler, critic, evidence aggregator, and release controller cannot certify their
own output. T076 does not claim a sound or complete kernel without an argument.

## Acceptance and evidence

Replay success binds the exact artifact, semantic snapshot, verifier version,
solver/kernel digest, target, and policy/oracle inputs. Corrupt, stale,
non-replayable, or mismatched artifacts are rejected or become `unknown`; no
fallback changes meaning. Independent-process fixtures demonstrate producer and
verifier separation, TCB manifest completeness, and invalidation on each bound
input change.

## Prerequisites and verification

T075, pinned verifier/toolchain, reproducible replay environment, and accepted
baseline are required. Missing solver or kernel is `not_run`/`blocked`.
