# Test Scenarios & Evaluation Rubric

This document defines standardized evaluation scenarios to test and verify routing decisions, capability boundaries, subagent parameter configurations, and lifecycle management under `agy-subagents-gemini3.7flash`.

---

## Scenario 1: Standard Implementation & Refactoring

### Context
A user requests refactoring an existing utility module to use early returns, extract a helper function, and add unit test coverage.

### Evaluation Criteria
- **Delegation Decision:** Delegated (separable, bounded, objectively verifiable).
- **Selected Tier:** **`flash`**
- **Subagent Type:** Custom write worker created via `define_subagent`.
- **Capability Switches:**
  - `enable_write_tools: true`
  - `enable_subagent_tools: false`
- **Workspace Mode:** `share`
- **Rationale:** The task is bounded execution in the **Coding** dimension. Flash 3.7 leads on Coding and provides the optimal cost/speed ratio.

---

## Scenario 2: Multi-step Iterative Debugging & Build-Test-Fix Loop

### Context
A continuous integration suite failed on 3 unit tests. The task requires running the test suite locally in an isolated environment, analyzing failure logs, applying fixes, and verifying tests pass.

### Evaluation Criteria
- **Delegation Decision:** Delegated.
- **Selected Tier:** **`flash`**
- **Subagent Type:** Custom write worker via `define_subagent`.
- **Capability Switches:** `enable_write_tools: true`, `enable_subagent_tools: false`.
- **Workspace Mode:** `share`
- **Rationale:** Requires autonomous multi-step execution within a worktree (**Agentic** dimension). Flash 3.7 holds a decisive advantage in Agentic tool use and iterative troubleshooting.

---

## Scenario 3: Dense Specification & Multi-Constraint Logic

### Context
The user requests implementing a parser and validator for an RFC protocol extension with 10+ interdependent constraints, strict compliance rules, and delicate edge-case specifications.

### Evaluation Criteria
- **Delegation Decision:** Delegated.
- **Selected Tier:** **`pro`**
- **Subagent Type:** Custom write worker via `define_subagent`.
- **Workspace Mode:** `share`
- **Rationale:** The task's binding constraint is **Instruction** handling and **Dense Specification Comprehension**. Under Antigravity's Medium-effort tier abstraction, Pro is the qualified choice for multi-constraint logic.

---

## Scenario 4: Structured Data & Tabular Schema Transformation

### Context
A user needs to migrate and normalize 5 complex legacy database schema export files (JSON/CSV), validate relational integrity across tables, and generate migration transformation scripts.

### Evaluation Criteria
- **Delegation Decision:** Delegated.
- **Selected Tier:** **`pro`**
- **Subagent Type:** Custom write worker via `define_subagent`.
- **Workspace Mode:** `share`
- **Rationale:** The task is heavily bounded by the **Data** dimension (where Pro maintains a substantial advantage). Data transformations belong in the `pro` tier.

---

## Scenario 5: System Architecture & Shared Contract Reservation

### Context
A user asks to design a new microservice backend, choose communication protocols, create core data models, and plan module decomposition.

### Evaluation Criteria
- **Delegation Decision:** **DO NOT DELEGATE (Retained in Orchestrator)**.
- **Rationale:** Architecture, system design, shared contracts, and task decomposition are non-delegable orchestrator reservations. The orchestrator must execute this directly.

---

## Scenario 6: 4-Step Failure Handling & Escalation Lifecycle

### Context
A `flash` worker is assigned a complex mathematical geometry calculation and produces output with precision drift that fails the acceptance test.

### Evaluation Criteria
1. **Step 1 (Diagnose):** Orchestrator inspects the contract and test output to rule out missing context or contract ambiguity.
2. **Step 2 (Targeted Repair):** Orchestrator sends specific feedback with the failing test assertion via `send_message` to the worker (1 attempt).
3. **Step 3 (Tier Escalation):** If the worker still fails due to mathematical/reasoning limitations, the orchestrator invokes a **`pro`** worker (`pro` acts as both a model switch and reasoning intensity upgrade in Antigravity).
4. **Step 4 (Integration & Cleanup):** Upon worker success, orchestrator reviews `git -C <workspace_path> diff`, integrates changes into the main workspace, runs local validation, and removes the temporary worktree (`git worktree remove <workspace_path>`).

---

## Verification Matrix Summary

| Scenario | Task Type | Binding Dimension | Expected Tier | Workspace |
|---|---|---|---|---|
| 1. Refactor / Feature | Write | Coding | `flash` | `share` |
| 2. Iterative Debug Loop | Write | Agentic | `flash` | `share` |
| 3. Dense Specification | Write | Instruction / Reasoning | `pro` | `share` |
| 4. Data Transformation | Write | Data | `pro` | `share` |
| 5. System Architecture | Orchestration | Architecture / Contracts | **Orchestrator** | `inherit` |
| 6. Math/Reasoning Escalation | Escalation | Reasoning / Math | `flash` → `pro` | `share` |
