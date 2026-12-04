# ADR-011 — Product scope and assurance boundaries

**Status:** Proposed for owner acceptance with the next baseline review  
**Date:** 2026-12-03

## Context

The Revision 1.7 baseline describes Wolio as an industrial vibe-coding language
but also makes universal-sounding claims about correctness, memory safety,
architectural awareness, and defect prevention. The current roadmap defines
specific static checks, runtime guards, tests, fuzzing, adapters, and backend
parity; none proves every business rule or excludes every defect. The scope also
needs to distinguish the current fintech priority from future systems and AI
workloads.

## Decision proposed

1. Wolio's product target is industrial vibe coding: implementation agents
   generate and change application code while routine manual review of generated
   code is not part of the intended workflow. The owner/operator remains the
   source of business policy, domain decisions, capability boundaries, and release
   authorization. Agents implement those inputs; compiler/runtime/test verifiers
   check only their defined obligations; the release mechanism accepts only the
   evidence required by the applicable gate. This workflow reduces review work
   but does not promise zero defects, universal proof, or a correct AI oracle.
2. Claims about assurance must name the checked property and evidence scope.
   Static checks, production runtime guards, tests, and property fuzzing remain
   distinct evidence methods. Passing a gate means its required obligations
   passed for the recorded inputs and snapshot; it does not establish that the
   business policy is complete or correct.
3. The immediate product priority is banking and fintech applications. Services
   and infrastructure components running above a supported operating system are
   a direction for later expansion. Kernel, driver, and bare-metal programming
   are outside the supported claim until target, memory, execution, and hardware
   contracts receive a separate decision.
4. Applications that call AI services are distinct from compiling tensor/GPU
   computations. The former may use ordinary I/O and adapters within the
   applicable capability model. Tensor/GPU execution is not in V1–V3 and needs
   explicit numeric, representation, determinism, runtime, and interop decisions
   before it can be claimed.
5. Current restrictions and representations are versioned scope, not universal
   prohibitions on future design. Extensions require a concrete workload and
   target, a defined semantic boundary and conversion behavior, enforcement and
   evidence ownership, and an explicit compatibility/roadmap decision. Avoid
   adding a framework or backend before a real second use case justifies it.

## Consequences and compatibility

This proposal changes product claims and extension boundaries only. It does not
change V1/V2/V3 source semantics, Decimal scale, transaction behavior, collection
representation, runtime ABI, backend, or task allocation. The V1–V3 language and
protocol version numbers remain unchanged. Owner acceptance remains separate
from this documentation amendment and from implementation readiness.

## Audit notes for later amendments

- IEEE-754 float rejection and fixed-scale Decimal support exact fixed-scale
  arithmetic useful for financial amounts, but they do not by themselves define
  currency identity, policy-specific scale, rounding, or accounting invariants.
  General scientific/tensor workloads may need other numeric types and explicit
  conversions. These are not added here.
- WASI Component Model interop provides a sandboxed component boundary, not
  arbitrary native OS API access. It can suit isolated services and portable
  components; native system services and high-throughput buffers may require
  separately designed adapters and ownership/lifetime rules. Tensor/GPU access
  is not implied by WIT.
- Fixed collection value semantics and canonical Map/Set order help reproducible
  application behavior. They do not prescribe or guarantee one physical layout,
  allocator, locality profile, or hard real-time bound.
- Optional contract clauses evaluated only by fuzzing are useful adversarial
  evidence, not production invariants. Required financial invariants need an
  enforcing production mechanism; their selection is audited in the financial
  amendment session.
- Resource bounds and CoW/reference counting need explicit limits and cleanup
  behavior for the target. They do not by themselves establish bounded latency,
  hard real-time behavior, or suitability for bare metal.

## Authority

The proposed product boundary is reflected in [BASELINE-V1](../../BASELINE-V1.md),
[PROJECT_COVERAGE](../../00-product/PROJECT_COVERAGE.md), and the master
[blueprint overview](../../blueprint.md). This ADR does not replace the detailed
language, evidence, interop, or transaction specifications.
