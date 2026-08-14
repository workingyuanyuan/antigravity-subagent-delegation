# Routing Policy Reference

## 1. Scope and Precedence

- The `subagent-delegation-agy` skill (`versions/agy-subagents-gemini3.7flash/skills/subagent-delegation-agy/SKILL.md`) is the single authoritative source of truth for routing, delegation, capability boundaries, and workspace isolation policy.
- `GEMINI.md` holds only the trigger rule that instructs the orchestrator when to load that skill. It deliberately contains no policy detail.
- This document expands the skill into operator-facing notes and architectural rationale. It must never contradict the skill; in any conflict, the skill governs.

## 2. Decision Procedure

1. **Determine delegation warrant.** The task must be separable, bounded, and objectively verifiable, and delegation must improve model fit, parallelism, token availability, or context isolation. Keep work in the orchestrator when it is trivial, tightly coupled, cheaper to finish directly, or falls under an orchestrator reservation (Section 3).
2. **Verify preconditions.** Ensure Antigravity's workspace is initialized properly. For write tasks requiring `share` or `branch` workspace isolation, the project must be a local Git repository recognized at session start.
3. **Evaluate capability fit.** Classify the task by its binding capability dimensions:
   - If the task is primarily bounded by **Coding** or **Agentic** execution (implementation, refactoring, bug fixing, test authoring, multi-step workspace edits, build-test-fix loops), route to the **`flash`** tier (default).
   - If the task is primarily bounded by **Reasoning, Math, Language, Instruction, or Data** (non-obvious algorithms, quantitative calculations, dense specifications, multi-constraint instructions, deliverable copywriting, or structured schema/data transformations), route to the **`pro`** tier.
4. **Select by cost and speed efficiency among qualified tiers.** Default to `flash` unless the task explicitly demands `pro`'s capability dimensions.
5. **Choose the isolation mode.** Read-only tasks take `inherit` workspace using the built-in `research` type. Bounded write tasks use `share` workspace with a worker created via `define_subagent`.

## 3. Orchestrator Reservations and Disqualifiers

The orchestrator retains:
- System architecture and high-level design
- Task decomposition and shared contract definitions
- Review, integration, and final acceptance
- Resolving open-ended or ambiguous requirements

**Rationale:** The orchestrator owns the full conversational context and direction. Bounded execution that a worker can fulfill should be delegated to preserve orchestrator context and improve speed. However, work that is trivial (where delegation overhead exceeds task effort) or tightly coupled (cannot be isolated into a clean contract) must stay in the orchestrator.

## 4. Model Capabilities and Runtime Characteristics

Antigravity abstracts model selection behind tier names (`flash`, `pro`, `inherit`). Model capabilities and personal routing scores are tracked locally in `Model Profiles.md` (unversioned).

### 4.1 The Medium Reasoning Effort Reality in Antigravity

Antigravity's `Model: flash` tier operates at **Medium reasoning effort** (no runtime effort parameter is exposed).

When evaluating model capabilities under Medium reasoning effort:
- **Coding and Agentic** capabilities remain fully realized with zero degradation compared to High effort. Flash maintains a substantial and reliable advantage over Pro in multi-step tool use, code modification, and autonomous execution.
- **Reasoning, Math, Language, Instruction, and Data** dimensions scale with reasoning effort; under Medium effort, Pro matches or exceeds Flash across these five dimensions.

Therefore, the routing boundary is clearly delineated:
- **`flash` Tier (Default Worker)**: Specialized in Coding and Agentic dimensions.
- **`pro` Tier (Specialist & Escalation Target)**: Specialized in Reasoning, Math, Language, Instruction, and Data dimensions.

### 4.2 Tier Specifications

#### `flash` Tier (`Model: flash`)
- **Role:** Default worker for bounded execution.
- **Routed work:** Implementation, code refactoring, bug fixes, migration tasks, repetitive edits, frontend/UI development, multi-step worktree edits, build-test-fix loops, exploratory coding, unit test creation, and codebase research reads.
- **Move off when:** The task's binding constraint is complex multi-constraint instructions or dense specifications (prefer `pro`), non-obvious mathematical/algorithmic verification (prefer `pro`), deliverable prose/copy (prefer `pro`), or tabular dataset / schema transformation (prefer `pro`).

#### `pro` Tier (`Model: pro`)
- **Role:** Specialized worker and escalation target.
- **Routed work:** Non-obvious algorithms and quantitative correctness; dense specification comprehension; tasks with multiple simultaneous constraints; copywriting and documentation where prose is the end deliverable; large-scale structured data transformations, tabular parsing, and schema mapping.
- **Escalation role:** Because Antigravity does not expose a high-effort Flash tier, `pro` serves both as a model switch and as an upgrade in reasoning intensity when a `flash` worker fails on capability.

#### `inherit` Tier (`Model: inherit`)
- **Role:** Fallback for tightly coupled context.
- **Routed work:** Tasks requiring direct access to the orchestrator's full conversational history.

## 5. Conflict Resolution

1. Meeting the capability threshold beats cost efficiency; cost is compared only among qualified tiers.
2. Shared-contract safety beats parallel throughput — serialize, or keep in the orchestrator.
3. Stopping at the acceptance bar beats an extra review pass.
4. Keeping trivial or tightly coupled work in the orchestrator beats delegation convenience.
5. Workspace isolation for write tasks beats execution speed.

## 6. Failure Handling

1. **Diagnose contract, context, and environment first.** Inspect whether instructions were ambiguous or missing context. Fix and retry on the same tier using `send_message`.
2. **One targeted repair attempt.** Supply specific failure feedback and error logs via `send_message` to the existing worker. Exactly one attempt.
3. **Upgrade tier when capability is exceeded:**
   - If `flash` fails due to Reasoning, Math, Language, Instruction, or Data capacity shortfall: escalate to `pro`.
   - If the task is architecturally unbounded: escalate to the orchestrator.
4. **Return to orchestrator.** Execute directly, clean up temporary workspaces, and perform final verification.

## 7. Workspace Isolation Summary

| Task type | Subagent Type | `Workspace` | Permissions |
|---|---|---|---|
| Read-only analysis | `research` (built-in) | `inherit` | Read-only tools |
| Bounded write | Custom via `define_subagent` | `share` | Write tools enabled, subagent tools disabled |
| Shared contracts / config | Orchestrator (or serialized custom) | `inherit` or serialized `share` | Strict serialization |
