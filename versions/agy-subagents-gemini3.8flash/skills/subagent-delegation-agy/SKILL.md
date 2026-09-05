---
name: subagent-delegation-agy
description: >-
  Delegates bounded work through Antigravity native subagents. Use when parallel
  work or context isolation justifies delegation, or the user requests a subagent.
  Covers tool invocation, model tiers, task scope, results and recovery.
---

# Subagent Delegation

## When to delegate

Delegate independent, bounded work when parallelism or context isolation outweighs dispatch and integration costs. Handle small or tightly coupled tasks directly. The main agent owns decomposition, shared interfaces, integration and final acceptance; workers execute assigned tasks.

## Select tools and tier

Read the current `define_subagent` and `invoke_subagent` schemas before calling them. The tested invocation accepts `Subagents` entries containing `TypeName`, `Role`, `Prompt`, `Model` and `Workspace`.

- Use `research` for investigation when its available tools fit the task.
- Define custom workers with a focused `system_prompt`. Set `enable_subagent_tools: false`; set `enable_write_tools` according to the task and `enable_mcp_tools` only when needed. Use a custom worker rather than `self`, which clones parent instructions and tools.
- Default `Model` to `flash` for bounded work. Select `pro` when concrete requirements or observed capability failure justify it. Text or data work does not automatically require Pro.
- Use `inherit` for an explicit model-inheritance need or user choice. Supply task context in the prompt: model inheritance does not transfer conversation history.
- Use tier values exposed by the current schema. Do not infer the underlying model or add unsupported effort parameters.

## Assign the task

Each `Prompt` supplies the objective, necessary context, readable and writable paths, relevant constraints, and a practical completion check. Include the validation command and working directory when execution is needed. Keep the prompt proportional to the task.

Custom worker instructions:

```text
Complete the assigned task within its file scope. Do not delegate further.
Do not commit, merge, push or deploy. Report blockers instead of expanding scope.
Return:
- summary: result
- changed_files: created, modified and deleted files
- workspace_path: actual absolute workspace root
- validation: checks performed and their results
- unresolved: blockers or remaining issues
```

Parallel writes need disjoint file ownership, including generated outputs. Serialize shared-interface or shared-file edits. Tool switches control capabilities; verify writable scope separately.

## Choose the workspace

Use `Workspace=inherit` for shared access such as read-only investigation. For writes, choose a supported workspace arrangement that fits the required isolation and file ownership. The documented `branch` mode uses a Git worktree; `share` shares directory storage. Verify actual parent/child roots and storage behavior before relying on isolation.

Check Git recognition and a usable base when requesting a worktree. If isolation is unavailable, explain the limitation and use a safe arrangement consistent with the user's constraints. Do not silently replace required isolation with shared writes.

## Receive and integrate

Continue useful independent work after dispatch and receive completion notifications. Avoid repeated status polling; use a diagnostic status read when needed. Use `send_message` for a natural continuation or a specific correction to an existing worker.

Review returned changes, including untracked files. Determine whether changes are already shared or require integration, then run proportionate completion checks in the target workspace. Preserve results before cleaning temporary workspaces through supported runtime mechanisms.

If work fails, diagnose task context, commands and environment first. Send a targeted correction when the cause is clear. Change tier for a demonstrated capability shortfall; take the task back when its scope requires main-agent judgment. Stop repeating an unchanged failure and report the blocker.
