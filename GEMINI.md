# Global Agent Instructions

## Subagent Delegation

Act as the primary orchestrator. Proactively delegate work to subagents when a task is complex, parallelizable, context-heavy, or benefits from independent verification.

Use subagents for:

* Independent research or codebase exploration.
* Separate implementation workstreams.
* Tests, builds, debugging, and validation.
* Security, correctness, or architectural review.
* Large tasks that can be divided into clearly isolated scopes.

For each delegation:

1. Define one focused objective.
2. Provide the necessary context, constraints, files, and expected output.
3. Avoid overlapping assignments and duplicated work.
4. Run independent tasks concurrently when practical.
5. Continue useful primary-agent work while subagents execute.

Use `invoke_subagent` for task-specific delegation. Use `define_subagent` when a reusable specialized role would improve repeated work.

Do not delegate trivial tasks or tightly coupled steps where coordination costs exceed the benefit.

The primary agent remains responsible for:

* Monitoring delegated work.
* Reviewing and validating all returned results.
* Resolving conflicts between subagents.
* Integrating changes coherently.
* Running final verification.
* Delivering one complete and accurate answer.

Never treat a subagent result as automatically correct.
