# Reflection Brief — Harness Engineering with Claude and Claude Code

**Name:** Siva Krishna Sathvik Godavarthi  
**Date:** 30 November 2026  
**Workspace:** `/voc/work/py3.13-exercises-and-project`  
**Python environment:** `/voc/data/py313-venv/bin/activate`

> **Submission note:** This reflection is written around the four systems and execution workflow in the project guide. Before submitting, replace every item in square brackets with the result from your own run. Do not report an expected test count, token figure, model, or cost as an observed result unless it appears in your own logs or generated artifacts.

---

## Environment and verification

- **Operating environment:** Linux-based course workspace.
- **Python:** Python 3.13 environment supplied at `/voc/data/py313-venv/`.
- **Workspace:** `/voc/work/py3.13-exercises-and-project`.
- **Claude endpoint:** `https://claude.vocareum.com`.
- **Model used:** [Enter the model name shown in your run output, or write “Not recorded”.]
- **API usage/cost:** [Enter the value from your run artifacts if available. Otherwise write “Not recorded”.]

### Test results

| System | Verification command | Result from my run |
|---|---|---|
| System 1 — Claims Intake Agent | `pytest tests/ -v` | [Enter passed / failed / skipped counts] |
| System 2 — Retail Support Context Strategy | `pytest tests/ -v` | [Enter passed / failed / skipped counts] |
| System 3 — Claude Code Configuration | `pytest tests/ -v` and `python -m ecommerce_team_config .` | [Enter test counts and validator output] |
| System 4 — Multi-Shift Quality Monitoring | `pytest tests/ -v` | [Enter passed / failed / skipped counts] |

I used the shared Python 3.13 environment supplied for the workspace rather than creating a separate virtual environment for each project. This made the setup simpler, but it also means dependency versions are shared. I therefore need to pay attention to package-version requirements when moving between systems, particularly where one project requires a specific Anthropic SDK or HTTP-client version.

---

## Part 1 — Reflection on each system

## System 1 — Claims Intake Agent: stop_reason-driven agentic loop

### 1. How does the agentic loop decide when to continue and when to stop?

The key idea in this system is that the model's response controls the next step through its `stop_reason`. A response ending with `tool_use` means the application must execute the requested tool calls, add their results to the conversation, and send the updated conversation back to the model. A response ending with `end_turn` means the model has completed its turn and the application can return the final result.

This is more reliable than assuming that an agent will always finish within a fixed number of turns. Different claims can require different amounts of information gathering, clarification, and tool execution. The loop should therefore respond to the model's control signal rather than stop simply because an arbitrary iteration limit has been reached.

**Evidence from my run:** [Name one trace file and describe the sequence of `stop_reason` values shown in it. For example: `tool_use` followed by `end_turn`.]

### 2. What could go wrong with a hard-coded iteration limit?

A fixed limit can terminate a valid workflow before all required tools have run. A claim that needs additional clarification or multiple tool calls may be cut off even though the agent has not reached a final decision. This can leave work incomplete or prevent a required terminal action from occurring.

The better design is to make termination depend on the explicit response state and to use appropriate safeguards for genuinely abnormal or excessive execution. A safeguard should not silently replace the normal completion protocol.

### 3. Why does tool design matter?

Tools are the interface between the model's reasoning and the application's real operations. Tool names, descriptions, input schemas, and return values should make each operation's purpose and constraints clear. Similar terminal actions should have distinct, unambiguous conditions so that the agent can select the correct one.

Structured errors are also useful. An error that identifies whether it is retryable gives the agent more actionable information than an unstructured error string. It can avoid repeating a permanently invalid request and instead ask for corrected information or follow an escalation path.

**Evidence from my run:** [Mention one tool schema or trace observation, and one example of a structured tool result or error if present.]

### 4. What did I learn?

I learned that an agentic loop is not just a repeated API call. It is a control-flow system that must correctly interpret model responses, dispatch tools, return tool results, and recognize completion. Clear tool contracts and observable traces make the system easier to test and debug.

---

## System 2 — Retail Support Copilot: long-conversation context strategy

### 5. Why is context management necessary?

Long conversations accumulate tool output and historical details. Sending the entire transcript to the model on every turn can increase token usage, cost, and latency. It can also make important facts harder to locate among less relevant historical content.

The context strategy in this project separates information according to its continuing value. Verbose tool responses can be pruned to the fields needed for the decision. Important case facts can be retained in a compact structured block. Resolved conversation segments can be compressed, while the active issue should retain the detail needed for the next response.

### 6. What should be summarized and what should be preserved?

Resolved issues are candidates for summarization because their detailed back-and-forth is no longer needed for active problem solving. Their important outcomes and facts should remain available.

The active issue should be preserved with greater care because it contains the current problem and the most recent details needed for the next decision. Over-compressing it could remove context that is still operationally important.

The design principle is not to summarize everything equally. Context should be reduced according to the status and future relevance of each segment.

### 7. Why is a structured case-facts block useful?

A structured case-facts block gives the model a compact, explicit representation of important information such as identifiers, statuses, and confirmed outcomes. This reduces dependence on finding a particular value inside a long transcript.

The project guide asks for evaluation with the normal context and a control run in which the case-facts block is removed. Comparing these outputs helps determine whether the structured facts block materially improves the model's ability to answer questions accurately.

**Evidence from my run:**
- Baseline token count: [Enter value from `budget.json`.]
- Assembled token count: [Enter value from `budget.json`.]
- Reduction: [Enter percentage from `budget.json`.]
- Evaluation result: [Summarize the difference between `eval.jsonl` and `eval_control.jsonl`.]

### 8. What did I learn?

I learned that context engineering is about deciding what information should remain available, in what form, and at what point in the prompt. A smaller context is not automatically a better context. The goal is to reduce unnecessary information without losing facts needed for correct answers.

---

## System 3 — Claude Code Configuration: multi-surface monorepo

### 9. Why use path-scoped rules instead of putting every instruction in one file?

A monorepo can contain different surfaces, such as frontend components, API code, database code, and tests. Some conventions apply only to particular file types or parts of the repository.

Path-scoped rules allow instructions to be activated for matching files instead of loading every specialized instruction for every task. This keeps the configuration more modular and makes it easier for a team to maintain conventions without repeating the same rules across multiple directories.

### 10. What is the purpose of the main configuration, rules, commands, and skills?

- **`CLAUDE.md`:** Provides the project's shared instructions and context.
- **`.claude/rules/`:** Holds focused instructions that can apply to particular paths or file types.
- **`.claude/commands/`:** Provides reusable, project-specific workflows such as a review command.
- **`.claude/skills/`:** Packages a repeatable procedure, such as a deployment check, with its instructions and tool permissions.

Separating these responsibilities makes the configuration easier to understand and maintain than placing every instruction in one large file.

### 11. Why should a deployment-check skill have restricted tools?

A verification workflow should not have more authority than it needs. If a deployment check is intended only to inspect repository state, diffs, logs, and pull-request checks, its allowed tools should reflect that read-only purpose.

Restricting tools reduces the chance that a verification step can unexpectedly modify files, push commits, or deploy changes. Running the skill in a forked context can also keep verbose intermediate output separate from the main working conversation, returning only the useful result.

**Evidence from my run:**
- Validator output: [Enter the exact output; the guide shows `OK` as the expected result.]
- Rule files present: [List the files shown by `find .claude -type f | sort`.]
- Review command and skill: [Confirm the paths that exist in your `.claude` directory.]

### 12. What did I learn?

I learned that configuring a coding assistant is part of engineering the development environment. Repository instructions, scoped rules, reusable commands, and restricted skills help make agent behavior more consistent and aligned with team practices. Permissions are especially important: an agent should receive only the capabilities required for its task.

---

## System 4 — Multi-Shift Quality Monitoring: orchestration

### 13. Why separate state into different storage tiers?

A process that runs repeatedly across shifts needs to retain useful information without carrying its entire history into every invocation. Frequently needed state should be small and easy to load. Larger historical information can be stored separately and queried when needed.

This separation helps control the size of each invocation's working context. It also makes the system more practical for long-running workflows because the amount of data considered on each run does not need to grow with the complete history.

### 14. Why is crash recovery important?

A multi-step workflow can fail after completing some operations but before completing the entire run. Without recovery logic, restarting could repeat completed work, lose progress, or produce inconsistent results.

A recovery mechanism should inspect persisted progress and decide whether the previous run is recent enough to resume safely or whether a fresh run is more appropriate. The decision should be based on explicit state and a defined recovery policy rather than guesswork.

### 15. Why use a scratchpad or forked work area?

A scratchpad gives a subtask or delegated worker a separate place to record intermediate findings. This helps keep independent work organized and reduces the risk of one task overwriting another task's notes. A merge step can bring the useful findings back into the main workflow.

**Evidence from my run:**
- Shift identifier: [Enter the shift used.]
- Shift-run result: [Summarize the actual output in `shift_run_output.txt`.]
- Hot-state file size: [Enter the size shown in `hot_state_size.txt`.]
- Scratchpad evidence: [Describe the entry captured in `scratchpad_line.jsonl`.]
- Recorded response used: [Enter the fixture filename used.]

### 16. What did I learn?

I learned that orchestration addresses problems beyond a single model call. It includes persistent state, repeatable invocations, recovery after failure, and coordination of independent work. Keeping the state compact and making progress explicit are important for reliable long-running systems.

---

## Part 2 — Cross-system synthesis

### 17. How do the model, harness, and orchestration layers differ?

- **Model layer:** The language model interprets the supplied context, reasons about the task, and selects among the tools and actions made available to it.
- **Harness layer:** The application around the model manages prompts, tool schemas, tool execution, response handling, control flow, and validation for an individual agent run.
- **Orchestration layer:** The system coordinates work across multiple runs or sessions. It manages persistent state, scheduling or invocation boundaries, recovery, and the combination of results.

These layers solve different problems. A capable model does not remove the need for a correct harness, and a correct single-run harness does not by itself solve persistence and recovery across multiple invocations.

### 18. Which constraints should be deterministic, and which can be prompt-guided?

Constraints that protect system integrity should be enforced deterministically wherever possible. Examples include validating input schemas, restricting tool permissions, enforcing file or state-size limits, and checking whether required workflow steps have completed.

Prompt guidance is useful for decisions that require contextual judgment, such as interpreting ambiguous information or choosing an appropriate response based on case details. However, a prompt should not be the only protection for an operation where an incorrect decision could cause serious or irreversible consequences.

My general rule is to enforce critical boundaries in code and use model judgment within those boundaries.

### 19. How are the context strategies in Systems 2 and 4 different?

System 2 manages context within a continuing conversation. It reduces the amount of historical conversation that must be supplied while preserving the active issue and important facts.

System 4 manages information across separate invocations. Instead of carrying a complete conversation forward, it persists compact state and retrieves relevant historical records when a new shift runs.

Both systems aim to provide the model with only the information needed for the current task. The difference is where the information comes from and how continuity is maintained.

### 20. Why are tests important beyond a successful demonstration run?

A successful run shows that one particular execution completed. It does not prove that the system handles boundary conditions, malformed inputs, unexpected failures, or recovery scenarios correctly.

Tests can deliberately exercise conditions that may not occur in a normal demonstration, such as invalid tool inputs, missing state, interrupted workflows, permission boundaries, and size limits. These tests provide evidence that the safeguards work even when the system is not following the ideal path.

### 21. What is the blast radius of an agent, and how can it be reduced?

Blast radius is the potential scope of damage if an agent makes an incorrect decision or misuses a capability. It can be reduced by limiting tool permissions, validating inputs and outputs, separating read-only checks from write operations, requiring human approval for sensitive actions, and keeping persistent state controlled.

The safest design is not to rely only on asking the model to behave carefully. The application should make unauthorized or unintended actions difficult or impossible through explicit technical boundaries.

### 22. What would I improve before using these systems in a production environment?

1. **Dependency management:** Pin compatible dependency versions and maintain a lockfile so that installing or updating one package does not unexpectedly break another system.
2. **Observability:** Keep structured logs and traces for model responses, tool calls, failures, retries, and final outcomes.
3. **Failure handling:** Define clear behavior for timeouts, rate limits, malformed tool arguments, and non-retryable errors.
4. **Evaluation:** Maintain representative test cases and compare normal runs against control runs when a context or prompt strategy changes.
5. **Security:** Apply least-privilege tool permissions and require approval for high-impact operations.
6. **State management:** Validate persisted state, make writes safe against partial failure, and test recovery boundaries.
7. **Documentation:** Keep architecture decisions, setup instructions, and operational procedures close to the code.

---

## Final reflection

This project helped me understand that building a dependable AI application involves much more than sending a prompt to a language model. The surrounding engineering determines how the model receives information, what actions it can take, how its actions are checked, and how the system behaves when a task becomes long-running or fails partway through.

The four systems demonstrate complementary parts of this work: control flow and tool use, context management, repository-level coding-agent configuration, and orchestration across repeated runs. Together, they show why reliability requires explicit interfaces, bounded permissions, persistent but compact state, observable execution, and tests for edge cases.

The most important lesson I take from this project is that model capability and system reliability are not the same thing. A useful model must operate inside a carefully designed environment that makes correct behavior easier to achieve and unsafe behavior harder to perform.

---

## Evidence checklist

Before submitting, confirm that the evidence folder contains the artifacts required by the project guide:

- [ ] **System 1:** `pytest_S1.log`, `summary.md`, and one trace file.
- [ ] **System 2:** `pytest_S2.log`, `budget.json`, `eval.jsonl`, and `eval_control.jsonl`.
- [ ] **System 3:** `pytest_S3.log`, validator output, `.claude` directory listing, and the requested configuration/rule/skill files.
- [ ] **System 4:** `pytest_S4.log`, `shift_run_output.txt`, `hot_state_size.txt`, and `scratchpad_line.jsonl`.
- [ ] The complete `evidence/` directory is zipped as `evidence.zip`.
- [ ] All bracketed placeholders in this reflection have been replaced with verified information from my own run.
- [ ] No API keys, access tokens, or other secrets are included in the evidence or repository.
