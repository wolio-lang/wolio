# ADR-020 — Task amendment and session reconciliation rule

- **Status:** Revision 3.0 documentation candidate; owner acceptance pending
- **Date:** 2026-12-15
- **Scope:** Blueprint governance for session-driven amendments

## Decision

A session changes an existing task contract in place whenever the new decision
clarifies, narrows, extends, or hands off behavior already owned by that task.
A new task is permitted only when the behavior has a distinct implementation
owner, boundary, dependency, acceptance family, or lifecycle that cannot be
expressed by an existing contract without violating its scope.

Every amended task must contain a `Revision` section that states the prior
boundary, new boundary, owner, excluded owner, dependency, diagnostic/response,
evidence, acceptance impact, prerequisites, and compatibility rule. The same
change must be reflected in the authority register, baseline or milestone plan,
task index, and the next PREP reconciliation report. An ADR or session report
cannot silently expand a task.

## Session 6 application

T075–T079 remain separate because they own five distinct formal-assurance
services: assurance-artifact admission, independent verification, bounded model
checking, deductive replay, and translation validation. T032, T050, T053, and
T074 were also amended in place with explicit handoffs and exclusions. Thus the
new lane adds owners for genuinely new behavior while preserving the old task
owners and their acceptance boundaries.

## Non-decisions

This rule does not accept a baseline, promote a task, change language semantics,
make formal evidence mandatory, or authorize release or deployment. A missing
owner, unresolved semantic conflict, or unavailable prerequisite remains
`UNALLOCATED`, `BLOCKED`, `unknown`, or `not_run` as applicable.
