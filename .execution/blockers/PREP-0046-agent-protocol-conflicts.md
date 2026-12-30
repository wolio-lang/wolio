# PREP-0046 — Session 8 agent-protocol and repair-budget documentation conflicts

Discovered 2026-12-28 during Session 8 (`Agent protocol dan business-only human
interaction`). Per global rule 4, `.blueprint/DOCUMENT_AUTHORITY.md` §3, and
`.blueprint/04-tasks/EXECUTION_CONTRACTS.md` §2, these conflicts are recorded
with exact sources and explicit resolution proposals without silently picking a
replacement rule or erasing historical prose.

---

## C46-01 — `MUTATION_SCHEMA_V1.md` §7 Context Spine `detail_path` JSON illustration versus normative `m-<sha256>.json` filename rule

### Exact conflicting sources

| Source | Active text |
|---|---|
| [MUTATION_SCHEMA_V1.md §7 (`Published layout and schema`)](../../.blueprint/02-specifications/protocol/MUTATION_SCHEMA_V1.md) | Introduces the root index JSON with `A root index has this shape (fields shown are normative; generated fact arrays are sorted):` and shows `"detail_path": ".wolio/context/modules/local%3Aecommerce_core--orders--<hash>.json"`. |
| [MUTATION_SCHEMA_V1.md §7 (`Deterministic safe paths and publication`)](../../.blueprint/02-specifications/protocol/MUTATION_SCHEMA_V1.md) and [LOCAL_PROTOCOL_V1.md §3](../../.blueprint/02-specifications/protocol/LOCAL_PROTOCOL_V1.md) | States: `The detail filename is exactly m- plus lowercase SHA-256 hex of length_prefix("wolio.context.module.v2") || length_prefix(package_id) || length_prefix(module_id) plus .json; it is therefore collision-resistant, path-safe, and independent of source location. No identity byte is interpreted as a path separator`. |

### Impact and proposed explicit resolution

- **Impact:** The illustrative JSON string (`local%3Aecommerce_core--orders--<hash>.json`)
  is a leftover draft string from before the `m-<64-lowercase-hex-sha256>.json`
  formula was adopted right below it in the same section. Because the header line
  says `(fields shown are normative)`, an implementer of `T044` (Context Spine
  generator) or `T040` (`inspect(context_spine)`) could be uncertain whether
  `detail_path` embeds URL-encoded package/module names or uses `m-<sha256>.json`.
- **Explicit resolution proposal (for Session 11 migration or owner-approved
  cleanup):** Preserve the collision-resistant `m-<64-lowercase-hex-sha256>.json`
  formula in `LOCAL_PROTOCOL_V1.md` §3 and `MUTATION_SCHEMA_V1.md` §7 as the sole
  filename rule, and update the illustrative JSON example value in
  `MUTATION_SCHEMA_V1.md` §7 line 199 to
  `".wolio/context/modules/m-<64-lowercase-hex-sha256>.json"` with an explicit
  revision note.

### Session 11 candidate resolution addendum (`ADR-025`, `PREP-0049`, 2026-12-29)

Resolved at candidate-design level by
[ADR-025](../../.blueprint/01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md)
(`S11-02`): `MUTATION_SCHEMA_V1.md` §7 line 199 now matches the sole normative
formula `".wolio/context/modules/m-<64-lowercase-hex-sha256>.json"` already
defined in `LOCAL_PROTOCOL_V1.md` §3 and `MUTATION_SCHEMA_V1.md` §7, with
synchronized Session 11 contract summaries on `T040` and `T044`. Original
discovery text above is preserved as audit history.

---

## C46-02 — MCTS `max_exploration_nodes` (default 16) in `LOCAL_PROTOCOL_V1` / `T044` versus `"maximum three repair attempts"` in `BENCHMARK_PLAN` / `T060` / `T061` / `T215` / `T315`

### Exact conflicting sources

| Source | Active text |
|---|---|
| [ADR-010 Pillar 3](../../.blueprint/01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md), [LOCAL_PROTOCOL_V1.md §5](../../.blueprint/02-specifications/protocol/LOCAL_PROTOCOL_V1.md), and [T044-repair-finalize-review-analyzer.md](../../.blueprint/04-tasks/T044-repair-finalize-review-analyzer.md) | States: `The legacy "3-attempt bounded linear abort" policy is permanently eliminated. Rigid attempt counters back agents into corners, forcing deceptive workarounds... Search exploration is bounded by a configurable node exploration budget (max_exploration_nodes, default 16 nodes; or search depth ceiling) rather than a linear 3-attempt crash counter.` |
| [BENCHMARK_PLAN.md §2](../../.blueprint/06-project-management/BENCHMARK_PLAN.md), [T060](../../.blueprint/04-tasks/T060-benchmark-corpus.md), [T061](../../.blueprint/04-tasks/T061-baseline-runners.md), [T215](../../.blueprint/04-tasks/T215-v2-algorithmic-benchmark.md), and [T315](../../.blueprint/04-tasks/T315-v3-industrial-benchmark-release.md) | States: `Use the same exact model ID/settings, token ceiling, maximum three repair attempts, ten-minute active run budget, tool-call allowance, oracle access and docs allowance per paired case` and `Freeze numeric token/tool ceilings, three repairs and ten-minute active budget`. (`T034` M03 pilot also uses `3 repair attempts`, which predates `M04` MCTS.) |

### Impact and proposed explicit resolution

- **Impact:** In `M04` (`T044`), the agent repair engine uses MCTS search-tree
  branching with `max_exploration_nodes` (default `16`) rather than a 3-attempt
  linear counter. In `M06` (`T060`–`T063`), `M11` (`T215`), and `M15` (`T315`),
  enforcing `"maximum three repair attempts"` without defining its relationship
  to MCTS node evaluations creates an ambiguity:
  - If `"3 repair attempts"` caps MCTS to 3 nodes, it overrides `ADR-010` Pillar 3's
    abolition of the 3-attempt cornered-agent trap;
  - Conversely, if Wolio runs 3 outer episodes × 16 MCTS nodes (= 48 candidate
    verifications) while Go/Rust/TypeScript baselines are capped at 3 compiler/test
    invocations, it would violate `BENCHMARK_PLAN` §2's strict arm-parity rule!
- **Explicit resolution proposal (for Session 10 benchmark redesign and Session 11
  task migration):**
  1. Keep `T034` (`M03` descriptive pilot, which runs before `M04` `wolio-agent`
     exists) at its existing 3 linear CLI repair iterations.
  2. For comparative workflow benchmarks (`M06` `T060`–`T063`, `M11` `T215`, `M15`
     `T315`), define arm parity in `BENCHMARK_PLAN.md` and `T060`/`T061`/`T215`/`T315`
     by **equal total candidate-evaluation / tool-invocation, token, and active
     wall-clock ceilings across all five arms** (e.g., identical `max_candidate_evaluations = 16`
     matching `max_exploration_nodes = 16`, identical total token/tool-call budget,
     and identical 10-minute active wall-clock budget, where conventional arms may
     freely use the same 16 candidate evaluations / branching script budget). Do
     not silently alter `BENCHMARK_PLAN.md` or `T060`/`T061`/`T215`/`T315` until
     Session 10 / Session 11 coordinated amendment.

### Session 10 candidate resolution addendum (`ADR-024`, `PREP-0048`, 2026-12-29)

Resolved at candidate-design level by
[ADR-024](../../.blueprint/01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md)
(`S10-03`), [BENCHMARK_PLAN.md](../../.blueprint/06-project-management/BENCHMARK_PLAN.md)
(`r4` §2.3), [PREP-0048-benchmark-conflicts.md](PREP-0048-benchmark-conflicts.md),
and coordinated 10-element `ADR-020` `Revision` sections on `T034`, `T044`,
`T060`–`T063`, `T215`, and `T315`: `T034` (`M03` pre-MCTS descriptive pilot)
stays at `3` linear CLI repairs; `M06`/`M11`/`M15` comparative `r4` benchmarks
enforce arm-equivalent `max_candidate_evaluations = 16` (matching `T044` MCTS
`max_exploration_nodes = 16`), `600s` active wall-clock ceiling, frozen numeric
`max_tokens`/`max_tool_calls`, and `T025` parent-inclusive quotas across all 7
primary arms. Original `C46-02` prose above is preserved as audit history;
`C46-01` remains `OPEN` for Session 11 cleanup.

---

## Inherited open conflicts preserved

- **[PREP-0027 D12-02](PREP-0027-final-audit-conflicts.md):** `T304` `std::math::clamp`
  ordinary-mode invalid-range fault versus fuzz-only `WOLIO-CONTRACT-002` remains
  explicitly `OPEN`.
- **[PREP-0045 C45-01, C45-02, C45-03](PREP-0045-runtime-boundary-conflicts.md):**
  `C45-01` (`T302` stale `bounded for loop` prose vs `CORE_V2` finite streams),
  `C45-02` (`T308` 9-effect list vs `CORE_V3` 11 effects including `Actor::Spawn`/`Actor::Send`),
  and `C45-03` (`T306` `std::secret::to_bytes` vs `CORE_V3` §3 module inventory)
  remain explicitly `OPEN`. Session 8 does not invent replacement syntax or module
  names for any of these four items.
