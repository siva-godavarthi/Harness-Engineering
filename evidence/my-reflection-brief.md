# Reflection Brief — Harness Engineering with Claude and Claude Code

**Name:** Siva Krishna Sathvik Godavarthi  
**Date:** 30 November 2026  
**Workspace:** `/voc/work/py3.13-exercises-and-project`  
**Python environment:** `/voc/data/py313-venv/bin/activate`



---

## Environment and verification

- **Operating environment:** Linux-based course workspace.
- **Python:** Python 3.13 environment supplied at `/voc/data/py313-venv/`.
- **Workspace:** `/voc/work/py3.13-exercises-and-project`.
- **Claude endpoint:** `https://claude.vocareum.com`.

### Test results

| System | Verification command | Result from my run |
|---|---|---|
| System 1 — Claims Intake Agent | `pytest tests/ -v` | 30 passed |
| System 2 — Retail Support Context Strategy | `pytest tests/ -v` | 28 passed, 2 expected skips |
| System 3 — Claude Code Configuration | `pytest tests/ -v` and `python -m ecommerce_team_config .` | 35 passed; validator: `OK` |
| System 4 — Multi-Shift Quality Monitoring | `pytest tests/ -v` | 33 passed |

The results above are taken from the submitted logs `pytest_S1.log`, `pytest_S2.log`, `pytest_S3.log`, and `pytest_S4.log`. The two System 2 skips are expected skips, not failures. Supporting evidence is grouped under `evidence/system1_agentic_loop/`, `evidence/system2_context_strategy/`, `evidence/system3_claude_config/`, and `evidence/system4_orchestration/`.

I used the shared Python 3.13 environment supplied for the workspace rather than creating a separate virtual environment for each project. This made the setup simpler, but it also means dependency versions are shared. I therefore need to pay attention to package-version requirements when moving between systems, particularly where one project requires a specific Anthropic SDK or HTTP-client version.

---

## Part 1 — Reflection on each system

## System 1 — Claims Intake Agent: stop_reason-driven agentic loop

### 1. How does the agentic loop decide when to continue and when to stop?

The key idea in this system is that the model's response controls the next step through its `stop_reason`. A response ending with `tool_use` means the application must execute the requested tool calls, add their results to the conversation, and send the updated conversation back to the model. A response ending with `end_turn` means the model has completed its turn and the application can return the final result.

This is more reliable than assuming that an agent will always finish within a fixed number of turns. Different claims can require different amounts of information gathering, clarification, and tool execution. The loop should therefore respond to the model's control signal rather than stop simply because an arbitrary iteration limit has been reached.

**Evidence from my run:** `evidence/system1_agentic_loop/runs/20261129_181229/traces/claim_03_water_damage.jsonl` shows turns 1–7 ending with `stop_reason: tool_use` and turn 8 ending with `stop_reason: end_turn`. The loop control is in `claims_intake/loop.py`, in the `run` function. It continues on tool use and terminates on the model's end-turn signal rather than relying on a hard-coded iteration limit as its primary stop condition.

### 2. What could go wrong with a hard-coded iteration limit?

A fixed limit can terminate a valid workflow before all required tools have run. A claim that needs additional clarification or multiple tool calls may be cut off even though the agent has not reached a final decision. This can leave work incomplete or prevent a required terminal action from occurring.

The better design is to make termination depend on the explicit response state and to use appropriate safeguards for genuinely abnormal or excessive execution. A safeguard should not silently replace the normal completion protocol.

**Evidence from my run:** `evidence/system1_agentic_loop/runs/20261129_181229/traces/claim_03_water_damage.jsonl` records seven turns with `stop_reason: tool_use`, followed by an eighth turn with `stop_reason: end_turn`. This is a concrete example of a valid workflow requiring multiple iterations before completion. `pytest_S1.log` records 30 passing tests.

### 3. Why does tool design matter?

Tools are the interface between the model's reasoning and the application's real operations. Tool names, descriptions, input schemas, and return values should make each operation's purpose and constraints clear. Similar terminal actions should have distinct, unambiguous conditions so that the agent can select the correct one.

Structured errors are also useful. An error that identifies whether it is retryable gives the agent more actionable information than an unstructured error string. It can avoid repeating a permanently invalid request and instead ask for corrected information or follow an escalation path.

**Evidence from my run:** The same `claim_03_water_damage.jsonl` trace records repeated tool-use turns before the final end-turn response. The run directory `evidence/system1_agentic_loop/runs/20261129_181229/` also contains queue artifacts, `summary.md`, and `escalations.jsonl`, providing evidence of tool-driven routing and escalation. These artifacts make the sequence observable; the evaluation feedback did not identify a specific structured error payload to quote.

### 4. What did I learn?

I learned that an agentic loop is not just a repeated API call. It is a control-flow system that must correctly interpret model responses, dispatch tools, return tool results, and recognize completion. Clear tool contracts and observable traces make the system easier to test and debug.

---

## System 2 — Retail Support Copilot: long-conversation context strategy

### 5. Why is context management necessary?

Long conversations accumulate tool output and historical details. Sending the entire transcript to the model on every turn can increase token usage, cost, and latency. It can also make important facts harder to locate among less relevant historical content.

The context strategy in this project separates information according to its continuing value. Verbose tool responses can be pruned to the fields needed for the decision. Important case facts can be retained in a compact structured block. Resolved conversation segments can be compressed, while the active issue should retain the detail needed for the next response.

**Evidence from my run:** `evidence/system2_context_strategy/budget.json` records a baseline of 38,708 tokens and an assembled context of 16,764 tokens, a measured reduction of 56.69%. Its methodology field identifies Anthropic's `messages.count_tokens` endpoint as the token-count source.

### 6. What should be summarized and what should be preserved?

Resolved issues are candidates for summarization because their detailed back-and-forth is no longer needed for active problem solving. Their important outcomes and facts should remain available.

The active issue should be preserved with greater care because it contains the current problem and the most recent details needed for the next decision. Over-compressing it could remove context that is still operationally important.

The design principle is not to summarize everything equally. Context should be reduced according to the status and future relevance of each segment.

### 7. Why is a structured case-facts block useful?

A structured case-facts block gives the model a compact, explicit representation of important information such as identifiers, statuses, and confirmed outcomes. This reduces dependence on finding a particular value inside a long transcript.

The project guide asks for evaluation with the normal context and a control run in which the case-facts block is removed. Comparing these outputs helps determine whether the structured facts block materially improves the model's ability to answer questions accurately.

**Evidence from my run (`budget.json`):**

- Token counting methodology: Anthropic `messages.count_tokens` endpoint.
- Baseline context: **38,708 tokens**.
- Assembled context: **16,764 tokens**.
- Measured reduction: **56.69%**.

The per-section token counts were:

| Context section | Tokens |
|---|---:|
| `case_facts` | 204 |
| `resolved_refund` | 339 |
| `resolved_subscription` | 450 |
| `active` | 15,789 |
| **Sum of sections** | **16,782** |

The sum of the individual sections is 18 tokens higher than the reported assembled total. I have retained both values exactly as recorded in `budget.json` rather than changing the measurements.

The compression API recorded 12,334 input tokens and 326 output tokens for refund compression, and 11,475 input tokens and 437 output tokens for subscription compression.

This experiment demonstrated how selecting relevant facts and resolved information can reduce the context supplied to the model. The measured reduction was 56.69%, while the evaluation results helped assess whether the compressed context still retained the information needed to answer questions correctly.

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
- Validator output: `OK`, recorded in `evidence/system3_claude_config/validator_output.txt`.
- Main configuration: `CLAUDE.md` imports modular standards, including `@.claude/standards/api.md`.
- Path-scoped rule: `.claude/rules/tests.md`. It applies to matching test files across the repository, whereas a directory-level `CLAUDE.md` would apply only within its own subtree.
- The submitted configuration evidence also includes the rule, command, and skill files; the skill evidence demonstrates read-only forked skill behaviour.

### 12. What did I learn?

I learned that configuring a coding assistant is part of engineering the development environment. Repository instructions, scoped rules, reusable commands, and restricted skills help make agent behavior more consistent and aligned with team practices. Permissions are especially important: an agent should receive only the capabilities required for its task.

---

## System 4 — Multi-Shift Quality Monitoring: orchestration

### 13. Why separate state into different storage tiers?

A process that runs repeatedly across shifts needs to retain useful information without carrying its entire history into every invocation. Frequently needed state should be small and easy to load. Larger historical information can be stored separately and queried when needed.

This separation helps control the size of each invocation's working context. It also makes the system more practical for long-running workflows because the amount of data considered on each run does not need to grow with the complete history.

**Evidence from my run:** `data/hot_state.json` is recorded as 643 bytes in `hot_state_size.txt`. The `shift_run_output.txt` log shows that shift C used SQL-windowed retrieval to select relevant records. These artifacts demonstrate compact frequently accessed state and bounded retrieval of historical records.

### 14. Why is crash recovery important?

A multi-step workflow can fail after completing some operations but before completing the entire run. Without recovery logic, restarting could repeat completed work, lose progress, or produce inconsistent results.

A recovery mechanism should inspect persisted progress and decide whether the previous run is recent enough to resume safely or whether a fresh run is more appropriate. The decision should be based on explicit state and a defined recovery policy rather than guesswork.

### 15. Why use a scratchpad or forked work area?

A scratchpad gives a subtask or delegated worker a separate place to record intermediate findings. This helps keep independent work organized and reduces the risk of one task overwriting another task's notes. A merge step can bring the useful findings back into the main workflow.

**Evidence from my run:**
- Shift identifier: `C`.
- Shift-run result: `shift_run_output.txt` demonstrates a SQL-windowed shift run, selecting the relevant records through a bounded database query rather than loading the full history into Python.
- Hot-state file size: `data/hot_state.json` is **643 bytes**, as recorded in `hot_state_size.txt`.
- Recovery threshold: **30 minutes**. The test `test_threshold_constant_is_30_minutes` passed, confirming the configured staleness threshold.
- Scratchpad and recorded-response details: the evidence set includes `scratchpad_line.jsonl`; the evaluation feedback did not identify its exact contents or the recorded-response fixture name, so I refer to the captured run output rather than infer those details.

### 16. What did I learn?

I learned that orchestration addresses problems beyond a single model call. It includes persistent state, repeatable invocations, recovery after failure, and coordination of independent work. Keeping the state compact and making progress explicit are important for reliable long-running systems.

---

## Part 2 — Cross-system synthesis

### 17. How do the model, harness, and orchestration layers differ?

- **Model layer:** The language model interprets context, reasons about the task, and selects among the tools and actions made available to it.
- **Harness layer:** The application manages prompts, tool schemas, tool execution, response handling, control flow, and validation for an individual agent run.
- **Orchestration layer:** The system coordinates work across multiple runs or sessions, including persistent state, recovery, invocation boundaries, and combining results.

**Source-file mapping:**
- **Model/API layer:** `claims_intake/client.py`, where the Anthropic `messages.create` call is made.
- **Harness layer:** `claims_intake/loop.py`, whose `run` function handles model responses, tool dispatch, and stop-reason control flow.
- **Orchestration layer:** `Build a Multi-Shift Quality Monitoring System with Claude Orchestration/04-fork-scratchpad/solution/shift_monitor/recovery.py` implements crash-recovery behavior, while `.../shift_monitor/fork.py` implements the fork/scratchpad workflow. The orchestration pipeline is coordinated in `.../shift_monitor/pipeline.py`. These are the System 4 solution files, not the starter files.

A capable model does not remove the need for a correct harness, and a correct single-run harness does not by itself solve persistence and recovery across multiple invocations. The source-file listing from my workspace confirms these modules exist under `04-fork-scratchpad/solution/shift_monitor/`; the supporting run evidence remains `shift_run_output.txt`, `data/hot_state.json`, and `scratchpad_line.jsonl`.

### 18. Which constraints should be deterministic, and which can be prompt-guided?

Constraints that protect system integrity should be enforced deterministically wherever possible. Prompt guidance is useful for decisions requiring contextual judgment, but should not be the only protection for high-impact operations.

**Deterministic enforcement example:** System 4 uses a 30-minute staleness threshold. The test `test_threshold_constant_is_30_minutes` checks that configured value; `pytest_S4.log` records the System 4 test results. This is a code-level boundary that can be verified without relying on the model to follow an instruction.

**Prompt-guided example:** System 3 uses `CLAUDE.md` and imported standards such as `@.claude/standards/api.md` to guide Claude Code. The path-scoped `.claude/rules/tests.md` adds guidance for matching test files. `validator_output.txt` records `OK`, and `pytest_S3.log` records 35 passing tests.

My general rule is to enforce critical boundaries in code and use model judgment within those boundaries.

### 19. How are the context strategies in Systems 2 and 4 different?

System 2 manages context within a continuing conversation. It uses pruning and compression: resolved segments are compressed, important case facts are retained in a structured block, and the active issue remains detailed.

System 4 manages information across separate invocations. It persists compact state and retrieves relevant historical records when a new shift runs, rather than carrying the entire history forward.

System 2's `budget.json` measures a reduction from **38,708** to **16,764 tokens** (**56.69%**). Its section counts are `case_facts` 204, `resolved_refund` 339, `resolved_subscription` 450, and `active` 15,789 tokens. These section counts sum to 16,782, which is 18 tokens higher than the recorded assembled total; I retain the values as recorded rather than silently reconciling them. System 4's `shift_run_output.txt` shows SQL-windowed retrieval for `shift=C`; `hot_state_size.txt` records `data/hot_state.json` at **643 bytes**, and `pytest_S4.log` includes the passing 30-minute threshold test.

### 20. Why are tests important beyond a successful demonstration run?

A successful run shows that one execution completed. It does not prove that the system handles boundary conditions, malformed inputs, unexpected failures, or recovery scenarios correctly. Tests deliberately exercise conditions that may not occur in a normal demonstration.

**Evidence from my runs:** `pytest_S1.log` records 30 passed; `pytest_S2.log` records 28 passed and 2 expected skips; `pytest_S3.log` records 35 passed; and `pytest_S4.log` records 33 passed. In particular, System 4's `test_threshold_constant_is_30_minutes` checks a recovery boundary that a normal successful shift run alone would not prove.

### 21. What is the blast radius of an agent, and how can it be reduced?

Blast radius is the potential scope of damage if an agent makes an incorrect decision or misuses a capability. It can be reduced by limiting tool permissions, validating inputs and outputs, separating read-only checks from write operations, requiring human approval for sensitive actions, and keeping persistent state controlled.

**Evidence from my project:** System 3's `CLAUDE.md`, `.claude/rules/tests.md`, and deployment-check skill definition show where repository guidance and tool permissions are configured. The skill uses a restricted read-only verification approach, and `validator_output.txt` records `OK`. This is a practical example of reducing blast radius through scoped instructions and limited capabilities rather than relying only on a prompt asking the agent to be careful.

The safest design is to make unauthorized or unintended actions difficult or impossible through explicit technical boundaries.

### 22. What would I improve before using these systems in a production environment?

1. **Dependency management:** Pin compatible dependency versions and maintain a lockfile so that installing or updating one package does not unexpectedly break another system.
2. **Observability:** Keep structured logs and traces for model responses, tool calls, failures, retries, and final outcomes.
3. **Failure handling:** Define clear behavior for timeouts, rate limits, malformed tool arguments, and non-retryable errors.
4. **Evaluation:** Maintain representative test cases and compare normal runs against control runs when a context or prompt strategy changes.
5. **Security:** Apply least-privilege tool permissions and require approval for high-impact operations.
6. **State management:** Validate persisted state, make writes safe against partial failure, and test recovery boundaries.
7. **Documentation:** Keep architecture decisions, setup instructions, and operational procedures close to the code.

**Evidence motivating these improvements:** The shared Python 3.13 environment is used across all four solutions, so a pinned dependency lockfile would reduce cross-project version drift. The System 1 trace `claim_03_water_damage.jsonl` demonstrates the value of structured traces for reconstructing tool flow. The System 2 control evaluation exposed a weakness in substring-based checking for Q6, so I would add a structured status-token assertion. System 4's 30-minute threshold test is a useful start; I would add tests immediately below, at, and above the threshold, along with interrupted-write and restart scenarios.

---

## Final reflection

This project helped me understand that building a dependable AI application involves much more than sending a prompt to a language model. The surrounding engineering determines how the model receives information, what actions it can take, how its actions are checked, and how the system behaves when a task becomes long-running or fails partway through.

The four systems demonstrate complementary parts of this work: control flow and tool use, context management, repository-level coding-agent configuration, and orchestration across repeated runs. Together, they show why reliability requires explicit interfaces, bounded permissions, persistent but compact state, observable execution, and tests for edge cases.

The most important lesson I take from this project is that model capability and system reliability are not the same thing. A useful model must operate inside a carefully designed environment that makes correct behavior easier to achieve and unsafe behavior harder to perform. My own run evidence makes this concrete: the System 1 trace ends after seven `tool_use` turns with an eighth-turn `end_turn`; System 2 reduces the prompt budget by 56.69%; System 3 validates its modular configuration with `OK`; and System 4 processes shift C through a SQL window while retaining only 643 bytes of hot state.

---

## Evidence-based synthesis of the four systems

The four systems address different forms of unbounded complexity using explicit boundaries. System 1's `claims_intake/loop.py` follows model control signals, with `claim_03_water_damage.jsonl` showing seven `tool_use` turns and a final `end_turn`. System 2's `budget.json` records a reduction from 38,708 to 16,764 tokens (56.69%), with section counts of 204, 339, 450, and 15,789; these sum to 16,782, 18 more than the recorded assembled total. `eval.jsonl` records six successful full-context answers, while the Q6 control result demonstrates that a substring pass can miss a missing structured status token. System 3's `CLAUDE.md` imports shared standards, and `.claude/rules/tests.md` applies test conventions by matching paths across the repository rather than only within one directory subtree. System 4's `shift_run_output.txt` shows SQL-windowed processing for `shift=C`; the 30-minute stale threshold is covered by a passing test, and `hot_state_size.txt` records a 643-byte hot-state file. Together, these artifacts show that reliability depends on controlled loops, measured context, scoped instructions, bounded database access, compact state, and tests that verify both behaviour and output structure.
