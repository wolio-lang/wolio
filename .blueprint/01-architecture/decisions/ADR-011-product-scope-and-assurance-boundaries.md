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

---

## Revision 4.0 Session 1 amendment (`ADR-026`, 2027-01-02)

Historical Revision 1.7–3.0 scope statements above are preserved as audit
history and **amended in part** by
[PRODUCT_CONSTITUTION.md](../../00-product/PRODUCT_CONSTITUTION.md) (Product
Constitution v2) and
[ADR-026](ADR-026-four-generation-deductive-and-baremetal-architecture.md):

1. **Revocation of bare-metal, kernel/driver, and verified-cryptography exclusions:**
   Decision 3's exclusion of kernel, driver, and bare-metal programming is
   superseded for **Wolio V4 (`M16`–`M19`, `[language] version = "4"`)**, which
   normatively targets freestanding bare-metal systems, verified OS
   microkernels/drivers, and constant-time / post-quantum cryptography under
   `#[profile(freestanding, no_alloc, no_panic)]` and formal `riscv64` +
   `x86_64` ISA binary verification (`crates/wolio-isa-model`), while `V1`–`V3`
   (`#[profile(managed)]`) retain enterprise/fintech and userspace priority.
2. **Core deductive assurance from V1:** Deductive proof (`crates/wolio-kernel`
   + untrusted SMT certificate replay + Proof-Driven Runtime Guard Erasure)
   becomes a core foundation starting in `V1` under 0% human code, math, proof,
   or assembly review, while preserving strict scoped-obligation claims and
   4-plane non-substitution (`A08` pure proof never replaces `A03`/`A10`).
3. **Preserved post-V4 exclusion:** Decision 4's separation of external AI
   service adapters (`V3`) from local AI tensor/GPU/autodiff compilation
   (`X9-06`) remains fully in force across `V1`–`V4`. See
   [EXTENSION_BOUNDARIES.md](../../02-specifications/EXTENSION_BOUNDARIES.md).
