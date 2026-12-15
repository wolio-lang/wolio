# ADR-019 — Checked IR, proof artifacts, and trusted assurance kernel

- **Status:** Revision 3.0 owner amendment recorded 2026-12-15; implementation pending
- **Scope:** Session 6 compiler/assurance architecture
- **Owners:** T075–T079 (`wolio-assurance` with existing semantic/codegen consumers)

## Decision

Wolio introduces a checked semantic boundary between source compilation and any
assurance claim. Source AST is resolved into a typed semantic graph and protected
obligation graph. A deterministic `CheckedWolioIr` is then produced only after
well-formedness, typing, effects, capabilities, and obligation links are checked.
Target lowerings consume this representation and must reject unsupported
operations; no meaning-changing fallback is permitted.

Proof and assurance records use a layered envelope. The envelope binds obligation,
semantic snapshot, policy/oracle digest, producer, method, target, toolchain,
artifact digest, trusted-base declaration, and limitations. It may contain one or
more method-specific payloads: replayable certificate/solver trace, proof term,
model-check result, or translation-validation relation. A payload without a
matching independent verifier is `unknown`, never `proven`.

The verifier is a separate process/library boundary from the agent and compiler
producer. Its trusted computing base is explicitly declared per method. Source,
policy, semantic graph, IR, compiler, solver, target, adapter, or oracle changes
invalidate only the claims whose bound inputs changed, and stale or non-replayable
artifacts cannot open a required gate.

## Non-decisions and limits

This ADR does not claim a verified compiler, sound proof kernel, complete model
checker, or verified lowering. Runtime, database, adapter, and business-policy
correctness remain outside language proof scope and require their named enforcer.
Existing T032, T050, T053, T309, T312, and T320 retain their bounded contracts.

## Allocation

T075 owns canonical checked-IR/obligation and artifact admission. T076 owns the
independent verifier and TCB declaration. T077 owns bounded model-check artifacts.
T078 owns deductive proof obligations and certificate replay. T079 owns per-lowering
translation validation. These tasks are optional claim producers and do not alter
existing release/deployment authority.
