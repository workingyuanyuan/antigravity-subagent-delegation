---
name: subagent-delegation-agy
description: >-
  Policy for delegating bounded execution work from the orchestrator to
  subagents. Covers tier routing (flash/pro/inherit), workspace isolation
  (share/branch/inherit), task contracts, capability switches, output
  integration, and failure handling. Load whenever work is separable,
  bounded, and objectively verifiable, or whenever the user asks for a
  worker or subagent.
---

# Subagent Delegation

## Objective

The main agent is the orchestrator. You own architecture, task decomposition, shared contracts, integration, review, and final acceptance. 

Your model is user-selected; you are always the orchestrator regardless of which model is running. Route bounded execution to the lowest-cost tier likely to meet the acceptance bar. Delegation must improve model fit, parallelism, token availability, or context isolation enough to justify its overhead.

## Tier Routing

> [!IMPORTANT]
> **Override of tool default.** `invoke_subagent`'s documentation defaults `Model` to `inherit`. This policy intentionally overrides that default: delegated bounded work uses `flash` or `pro`, never `inherit`, unless the task is tightly coupled to the orchestrator's context. Using `inherit` for bounded work negates the cost-efficiency benefit of delegation.

> [!IMPORTANT]
> **`flash_lite` exclusion.** Do not use `flash_lite` for any delegated work. Output quality is insufficient to pass acceptance criteria for the task types this framework handles.

Routing procedure:
1. Determine if the task is separable, bounded, and verifiable.
2. Classify by task shape (see tier table below).
3. Among qualified tiers, default to `flash` for standard implementation, coding, and agentic workflows; only route to `pro` when the task explicitly binds to Reasoning, Math, Language, Instruction, or Data dimensions.
4. Validate output; fix contract/context issues before changing tiers.

| Tier | `Model` value | Task shape | Route when |
|---|---|---|---|
| flash | `flash` | Coding, Agentic | **Default worker.** Implementation and refactors; bug fixes; migrations; straightforward repetitive changes; frontend/UI; multi-step worktree edits; build-test-fix loops; tasks requiring exploration before finalizing; test writing; codebase research reads and file searching. |
| pro | `pro` | Reasoning, Math, Language, Instruction, Data | Non-obvious algorithms and quantitative correctness; dense specification comprehension; multi-constraint instruction tasks; prose and copy where text itself is the deliverable; schema/tabular dataset comprehension and large-scale structured data transformation. Also serves as escalation target when `flash` fails on capability. |
| inherit | `inherit` | Tightly coupled to orchestrator context | Work that cannot be cleanly separated; when the orchestrator's full conversational context is critical to success. |

> [!NOTE]
> The `flash` and `pro` labels map to Antigravity-managed models whose identity and runtime configuration (such as reasoning effort) may change. This routing is based on the tier's documented characteristics, not on any specific underlying model. Users should calibrate based on observed output quality in their environment.

## Subagent Types and Capability Switches

**Built-in types:**

| Type | Use for | Caveats |
|---|---|---|
| `research` | Read-only analysis, codebase exploration, web search | No write tools, no `define_subagent` needed. Already has read tools and MCP access. |
| `self` | **Never use for delegated workers** | Inherits all parent rules including delegation triggers → recursive delegation risk. |

**Defining write workers with `define_subagent`:**

| Parameter | Read-only worker | Write worker | Rationale |
|---|---|---|---|
| `enable_write_tools` | `false` (or use `research` type) | `true` | Equivalent to `-AutoApprove` gate |
| `enable_subagent_tools` | `false` | `false` — **always** | "Workers must not delegate further." Prevents recursive delegation. |
| `enable_mcp_tools` | only if contract requires | only if contract requires | Principle of least privilege |

**`define_subagent` system_prompt template** (role discipline — long-lived, reusable):

```
You are a worker agent executing a bounded task assigned by the orchestrator.

Constraints:
- Do not delegate further. Do not invoke or define subagents.
- Do not commit, merge, rebase, push, tag, release, or deploy.
- Only modify files within the paths specified in your task contract.
- Do not access files outside your workspace unless the contract permits.

Required return format (include ALL fields in your final message):
- summary: What was done.
- changed_files: List of files created, modified, or deleted.
- workspace_path: The absolute path of your workspace root.
- validation: Commands run and their results.
- risks: Anything that may need attention.
- unresolved: Questions or items you could not resolve.
```

## Task Contracts (in `invoke_subagent.Prompt`)

Each invocation's `Prompt` is the per-task contract. It must contain:

1. **Objective and deliverable** — what to build/change and the expected output.
2. **Repository context** — relevant files, architecture, and dependencies.
3. **Allowed paths** — which files/directories the worker may modify.
4. **Constraints and out-of-scope** — what not to touch, style rules, etc.
5. **Acceptance criteria** — specific, verifiable conditions for success.
6. **Validation commands** — commands to run to verify the deliverable.

## Workspace Isolation

**Prerequisite:** The project must be a git repository recognized by Antigravity **before the session starts**. Mid-session `git init` is not recognized for `share`/`branch` modes.

| Task type | `Workspace` value | Rationale |
|---|---|---|
| Read-only analysis | `inherit` | No filesystem changes; shares parent workspace. Use the `research` built-in type. |
| Bounded write | `share` | Lightweight isolation sharing the underlying repo (equivalent to `git worktree`). Default for all write tasks. |
| Destructive migration / non-git | `branch` | Full isolated clone. Use only when changes may break the repo or the project is not git-managed. |
| Shared contracts, schemas, public interfaces, global config | `inherit` or **serialize** | Do not parallelize. Either keep in orchestrator or serialize worker access. |

**Fallback:** If `share`/`branch` fails (e.g., VCS not recognized), fall back to `inherit` with serialized writes and disjoint file ownership.

## Reviewing and Integrating Worker Output

*(Note: Workspace commands are best-guess procedures until fully verified in a compatible git project.)*

1. **Receive worker results.** The system notifies you when a worker completes. **Do not poll** — the system automatically resumes your execution when a subagent sends a message.
2. **Verify return fields.** Confirm the worker's final message contains all mandatory fields: `summary`, `changed_files`, `workspace_path`, `validation`, `risks`, `unresolved`.
3. **Review the complete diff.** Navigate to `workspace_path` and review changes:
   ```bash
   git -C <workspace_path> diff
   git -C <workspace_path> diff --stat
   ```
4. **Integrate accepted changes.** Copy or cherry-pick changes from the worker's workspace to the main workspace. For `share` workspaces, changes are located in an independent branch or detached working tree and must be explicitly merged or applied back to the main workspace.
5. **Run proportionate validation.** Execute the validation commands from the task contract in the main workspace.
6. **Clean up.** Remove temporary workspaces:
   ```bash
   git worktree remove <workspace_path>   # for share workspaces
   ```
   *Warning: Verify that the path is actually a worktree before running `git worktree remove`, otherwise in a `branch` (clone) scenario this command may fail or delete the wrong files.*
7. **Synthesize results.** Report distilled findings to the user, not raw worker logs.

## Communication and Lifecycle

- **No polling.** After invoking a subagent, do not poll or loop on status. The system notifies you when the worker sends a message.
- **`send_message` for in-flight communication.** Use `send_message` to send follow-up instructions, failure feedback, or context to a running worker. This is cheaper than re-invoking.
- **Task continuity.** If a task is a natural continuation of an existing worker's prior work, send a message to that worker rather than invoking a new one.
- **Progress line.** Emit exactly one progress line before each invocation: `Delegating to <tier>: <brief task>`. Do not repeat in the final response unless invocation fails.

## Failure Handling (4-step)

1. **Diagnose contract, context, and environment first.** Worker failures are most often caused by an incomplete contract, missing context, or environment problems. Fix the cause and re-run on the same tier. Use `send_message` to provide specific failure feedback to the existing worker — this is cheaper than a new `invoke_subagent`.
2. **One targeted repair attempt.** Supply failure details and refined instructions via `send_message` to the same worker. Exactly one attempt.
3. **Upgrade tier.** If the worker still fails on capability:
   - If `flash` fails due to Reasoning, Math, Language, Instruction, or Data capacity shortfall: upgrade to `pro` (`pro` serves both as a model switch and a reasoning intensity upgrade in Antigravity).
   - If the failure is due to architectural ambiguity or unbounded scope: escalate to the orchestrator.
4. **Return to orchestrator.** Execute directly. State the delegation failure reason. Perform final verification.

## Conflict Resolution

1. Meeting the capability threshold beats cost efficiency; cost is compared only among qualified tiers.
2. Shared-contract safety beats parallel throughput — serialize, or keep in orchestrator.
3. Stopping at the acceptance bar beats an extra review pass.
4. Keeping trivial or tightly coupled work in orchestrator beats delegation convenience.
5. Workspace isolation for write tasks beats execution speed.

## Parallelism Rules

- Parallelize independent read tasks freely.
- Parallel writes require **disjoint file ownership** — no two workers may modify the same file.
- Serialize work affecting shared contracts, schemas, public interfaces, dependency manifests, global configuration, or architectural decisions.
- Wait for all requested workers (via system notifications, not polling), then synthesize results.
