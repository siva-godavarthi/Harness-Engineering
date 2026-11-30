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

**Evidence from my run:** The `escalations.jsonl` artifact records that `claim_01_kitchen_fire` was escalated because the model ended its turn without a terminal action. Its `reason` is `model ended its turn without a terminal action (deterministic backstop)`, and its `root_cause` is `no terminal tool called before end_turn`. The artifact also preserves the case facts and recommends human review of the full transcript. This demonstrates why terminal tool requirements and deterministic fallback behavior are important: the system can detect incomplete model actions and preserve the information needed for human review.

### 4. What did I learn?

I learned that an agentic loop is not just a repeated API call. It is a control-flow system that must correctly interpret model responses, dispatch tools, return tool results, and recognize completion. Clear tool contracts and observable traces make the system easier to test and debug.

**Evidence from my run:** The System 1 `summary.md` for run `20261129_181229` records that 8 claim fixtures were processed using `claude-haiku-4-5-20251001`. Four claims were routed and four were escalated. The estimated total run cost was $0.1306. For example, `claim_03_water_damage` was routed as a high-severity property-damage claim after 8 turns and 2 clarification questions, while `claim_01_kitchen_fire` was escalated after 2 turns because no terminal action was called. This shows that the agentic loop must support both successful routing and safe escalation.

---

## System 2 — Retail Support Copilot: long-conversation context strategy

### 5. Why is context management necessary?

Long conversations accumulate tool output and historical details. Sending the entire transcript to the model on every turn can increase token usage, cost, and latency. It can also make important facts harder to locate among less relevant historical content.

The context strategy in this project separates information according to its continuing value. Verbose tool responses can be pruned to the fields needed for the decision. Important case facts can be retained in a compact structured block. Resolved conversation segments can be compressed, while the active issue should retain the detail needed for the next response.

**Evidence from my run:** `evidence/system2_context_strategy/budget.json` records a baseline of 38,708 tokens and an assembled context of 16,831 tokens, a measured reduction of 56.52%. Its methodology field identifies Anthropic's `messages.count_tokens` endpoint as the token-count source.

### 6. What should be summarized and what should be preserved?

Resolved issues are candidates for summarization because their detailed back-and-forth is no longer needed for active problem solving. Their important outcomes and facts should remain available.

The active issue should be preserved with greater care because it contains the current problem and the most recent details needed for the next decision. Over-compressing it could remove context that is still operationally important.

The design principle is not to summarize everything equally. Context should be reduced according to the status and future relevance of each segment.

**Evidence from my run:** The System 2 `budget.json` records 204 tokens for `case_facts`, 388 for `resolved_refund`, 468 for `resolved_subscription`, and 15,789 for `active`. The resolved refund and subscription segments were compressed, while the active segment was kept verbatim. The section counts total 16,849, which is 18 tokens higher than the recorded assembled total of 16,831. I retain both recorded values rather than silently reconciling the discrepancy.

### 7. Why is a structured case-facts block useful?

A structured case-facts block gives the model a compact, explicit representation of important information such as identifiers, statuses, and confirmed outcomes. This reduces dependence on finding a particular value inside a long transcript.

The project guide asks for evaluation with the normal context and a control run in which the case-facts block is removed. Comparing these outputs helps determine whether the structured facts block materially improves the model's ability to answer questions accurately.

**Evidence from my run (`budget.json`):**

- Token counting methodology: Anthropic `messages.count_tokens` endpoint.
- Baseline context: **38,708 tokens**.
- Assembled context: **16,831 tokens**.
- Measured reduction: **56.52%**.

The per-section token counts were:

| Context section | Tokens |
|---|---:|
| `case_facts` | 204 |
| `resolved_refund` | 388 |
| `resolved_subscription` | 468 |
| `active` | 15,789 |
| **Sum of sections** | **16,849** |

The sum of the individual sections is 18 tokens higher than the reported assembled total of 16,831. I have retained both values exactly as recorded in `budget.json` rather than changing the measurements.

The compression API recorded 12,334 input tokens and 375 output tokens for refund compression, and 11,475 input tokens and 455 output tokens for subscription compression.

This experiment demonstrated how selecting relevant facts and resolved information can reduce the context supplied to the model. The measured reduction was 56.52%, while the evaluation results helped assess whether the compressed context still retained the information needed to answer questions correctly.

### 8. What did I learn?

I learned that context engineering is about deciding what information should remain available, in what form, and at what point in the prompt. A smaller context is not automatically a better context. The goal is to reduce unnecessary information without losing facts needed for correct answers.

**Evidence from my run:** `evidence/system2_context_strategy/eval.jsonl` records six successful full-context evaluation answers. These include retrieving the $22.14 refund amount, the `AVS_MISMATCH` failure code, the new card's last four digits (`7782`), and the exact `in_progress` status token. The control evaluation in `eval_control.jsonl` also marks Q6 as passed because the answer contains the expected substring `in_progress`. However, that answer incorrectly claims that no structured status token was recorded. This demonstrates that a substring-based evaluation can report a pass even when the answer is semantically incorrect.

---

## System 3 — Claude Code Configuration: multi-surface monorepo

### 9. Why use path-scoped rules instead of putting every instruction in one file?

A monorepo can contain different surfaces, such as frontend components, API code, database code, and tests. Some conventions apply only to particular file types or parts of the repository.

Path-scoped rules allow instructions to be activated for matching files instead of loading every specialized instruction for every task. This keeps the configuration more modular and makes it easier for a team to maintain conventions without repeating the same rules across multiple directories.

**Evidence from my run:** `.claude/rules/tests.md` defines the path patterns `**/*.test.tsx` and `**/*.test.ts`. This allows its testing conventions to apply to matching test files anywhere in the repository rather than only within one directory subtree. The rule includes requirements for test structure, assertions, test data factories, time-sensitive tests, and coverage expectations. `pytest_S3.log` confirms that the path-scoping checks passed, including `test_ac_02_03_tests_rule_has_test_globs` and `test_ac_02_06_test_file_matches_react_and_tests`. The latter verifies that a test file can match both the React rule and the testing rule.

### 10. What is the purpose of the main configuration, rules, commands, and skills?

- **`CLAUDE.md`:** Provides the project's shared instructions and context.
- **`.claude/rules/`:** Holds focused instructions that can apply to particular paths or file types.
- **`.claude/commands/`:** Provides reusable, project-specific workflows such as a review command.
- **`.claude/skills/`:** Packages a repeatable procedure, such as a deployment check, with its instructions and tool permissions.

Separating these responsibilities makes the configuration easier to understand and maintain than placing every instruction in one large file.

**Evidence from my run:** The submitted `CLAUDE.md` imports shared standards such as `@.claude/standards/api.md`, `@.claude/standards/database.md`, `@.claude/standards/frontend.md`, and `@.claude/standards/testing.md`. The `claude_dir_structure.txt` artifact lists the project configuration files, including `.claude/commands/review.md`, `.claude/rules/`, `.claude/skills/deploy-check/SKILL.md`, and `.claude/standards/`.

### 11. Why should a deployment-check skill have restricted tools?

A verification workflow should not have more authority than it needs. If a deployment check is intended only to inspect repository state, diffs, logs, and pull-request checks, its allowed tools should reflect that read-only purpose.

Restricting tools reduces the chance that a verification step can unexpectedly modify files, push commits, or deploy changes. Running the skill in a forked context can also keep verbose intermediate output separate from the main working conversation, returning only the useful result.

**Evidence from my run:**

- Validator output: `OK`, recorded in `evidence/system3_claude_config/validator_output.txt`.
- Main configuration: `CLAUDE.md` imports modular standards, including `@.claude/standards/api.md`.
- Path-scoped rule: `.claude/rules/tests.md`. It applies to matching test files across the repository, whereas a directory-level `CLAUDE.md` would apply only within its own subtree.
- The submitted configuration evidence also includes the rule, command, and skill files. The `/deploy-check` skill uses `context: fork` and a restricted read-only tool allowlist. Its instructions explicitly state that it does not modify files, push changes, or deploy.

### 12. What did I learn?

I learned that configuring a coding assistant is part of engineering the development environment. Repository instructions, scoped rules, reusable commands, and restricted skills help make agent behavior more consistent and aligned with team practices. Permissions are especially important: an agent should receive only the capabilities required for its task.

**Evidence from my run:** The System 3 `validator_output.txt` contains `OK`, confirming that the configuration validator succeeded. The `pytest_S3.log` records **35 passed in 1.38 seconds**. These tests cover the CLAUDE.md hierarchy, path-scoped rules, review command, deploy-check skill, and plan-mode documentation. This provides evidence that the configuration was not only written but also checked against the project's requirements.

---

## System 4 — Multi-Shift Quality Monitoring: orchestration

### 13. Why separate state into different storage tiers?

A process that runs repeatedly across shifts needs to retain useful information without carrying its entire history into every invocation. Frequently needed state should be small and easy to load. Larger historical information can be stored separately and queried when needed.

This separation helps control the size of each invocation's working context. It also makes the system more practical for long-running workflows because the amount of data considered on each run does not need to grow with the complete history.

**Evidence from my run:** `data/hot_state.json` is recorded as 643 bytes in `hot_state_size.txt`. The `shift_run_output.txt` log shows that shift C used SQL-windowed retrieval to select relevant records. These artifacts demonstrate compact frequently accessed state and bounded retrieval of historical records.

### 14. Why is crash recovery important?

A multi-step workflow can fail after completing some operations but before completing the entire run. Without recovery logic, restarting could repeat completed work, lose progress, or produce inconsistent results.

A recovery mechanism should inspect persisted progress and decide whether the previous run is recent enough to resume safely or whether a fresh run is more appropriate. The decision should be based on explicit state and a defined recovery policy rather than guesswork.

**Evidence from my run:** `evidence/system4_orchestration/pytest_S4.log` records a passing test named `test_threshold_constant_is_30_minutes`, which verifies the configured 30-minute staleness threshold. The recovery decision tests also cover the 29-, 30-, and 31-minute boundaries. The tests confirm resume behavior at 29 and 30 minutes and fresh-run behavior at 31 minutes. This demonstrates that recovery decisions are based on an explicit, testable threshold.

### 15. Why use a scratchpad or forked work area?

A scratchpad gives a subtask or delegated worker a separate place to record intermediate findings. This helps keep independent work organized and reduces the risk of one task overwriting another task's notes. A merge step can bring the useful findings back into the main workflow.

**Evidence from my run:**

- Shift identifier: `C`.
- Shift-run result: `shift_run_output.txt` shows that shift C processed 0 new defects during the invocation.
- Scratchpad record: `scratchpad_line.jsonl` contains a `shift-C` hypothesis with the evidence `0 new defects analyzed since 2026-11-29T10:23:15Z`.
- The recorded conclusion preserves historical findings: 3 high-severity and 2 medium-severity defects on `capacitor-bank-C-7`, all from lot `2026-0430-B`, with DAR 0.39 and ESR approximately 19 mOhm. It also records 1 repeated low-severity VP-4 vent squeal and recommends lot quarantine.
- The System 4 test log includes `test_fork_for_hypothesis_copies_state_without_mutating_base`, `test_two_forks_produce_independent_scratchpads`, and `test_merge_findings_appends_without_rewriting_existing`, all of which passed.

This shows how a scratchpad can preserve a hypothesis and its supporting evidence independently of the main workflow.

### 16. What did I learn?

I learned that orchestration addresses problems beyond a single model call. It includes persistent state, repeatable invocations, recovery after failure, and coordination of independent work. Keeping the state compact and making progress explicit are important for reliable long-running systems.

**Evidence from my run:** `hot_state_size.txt` records `data/hot_state.json` at exactly **643 bytes**. The System 4 `pytest_S4.log` records **33 passed in 0.86 seconds**, including tests for hot-state size limits, SQL-backed retrieval, crash recovery, and independent forked scratchpads. These results demonstrate that the orchestration system's state-management and recovery behavior is covered by automated tests.

---

## Part 2 — Cross-system synthesis

### 17. How do the model, harness, and orchestration layers differ?

- **Model layer:** The language model interprets context, reasons about the task, and selects among the tools and actions made available to it.
- **Harness layer:** The application manages prompts, tool schemas, tool execution, response handling, control flow, and validation for an individual agent run.
- **Orchestration layer:** The system coordinates work across multiple runs or sessions, including persistent state, recovery, invocation boundaries, and combining results.

**Source-file mapping:**

- **Model/API layer:** `claims_intake/client.py` constructs the Anthropic client and sets the default model. It provides the client configuration used by the application.
- **Harness layer:** `claims_intake/loop.py` contains the `run` function, where the actual `messages.create` call is made. It processes model responses, dispatches tools, and manages stop-reason control flow.
- **Orchestration layer:** System 4 uses `shift_monitor/pipeline.py` to coordinate shift processing, `shift_monitor/recovery.py` to handle interrupted workflows, and `shift_monitor/fork.py` to support isolated hypothesis exploration and scratchpad workflows. These files are under `Build a Multi-Shift Quality Monitoring System with Claude Orchestration/04-fork-scratchpad/solution/shift_monitor/`.

A capable model does not remove the need for a correct harness, and a correct single-run harness does not by itself solve persistence and recovery across multiple invocations. The System 4 evidence includes `shift_run_output.txt`, `hot_state_size.txt`, and `scratchpad_line.jsonl`, which demonstrate the results of the orchestration workflow.

### 18. Which constraints should be deterministic, and which can be prompt-guided?

Constraints that protect system integrity should be enforced deterministically wherever possible. Prompt guidance is useful for decisions requiring contextual judgment, but should not be the only protection for high-impact operations.

**Deterministic enforcement example:** System 4 uses a 30-minute staleness threshold. The test `test_threshold_constant_is_30_minutes` checks that configured value, while the recovery tests verify behavior around the threshold. `pytest_S4.log` records these tests as passing. This is a code-level boundary that can be verified without relying on the model to follow an instruction.

**Prompt-guided example:** System 3 uses `CLAUDE.md` and imported standards such as `@.claude/standards/api.md` to guide Claude Code. The path-scoped `.claude/rules/tests.md` adds guidance for matching test files. For example, `.claude/rules/api.md` instructs Claude to throw `ApiError` for validation failures instead of returning a `{ status: 400 }` response. These instructions guide the assistant's behavior, but the instructions themselves are not a substitute for runtime enforcement.

My general rule is to enforce critical boundaries in code and use model judgment within those boundaries.

### 19. How are the context strategies in Systems 2 and 4 different?

System 2 manages context within a continuing conversation. It uses pruning and compression: resolved segments are compressed, important case facts are retained in a structured block, and the active issue remains detailed.

System 4 manages information across separate invocations. It persists compact state and retrieves relevant historical records when a new shift runs, rather than carrying the entire history forward.

System 2's `budget.json` measures a reduction from **38,708** to **16,831 tokens** (**56.52%**). Its section counts are `case_facts` 204, `resolved_refund` 388, `resolved_subscription` 468, and `active` 15,789 tokens. These section counts sum to 16,849, which is 18 tokens higher than the recorded assembled total; I retain the values as recorded rather than silently reconciling them.

System 4's `shift_run_output.txt` shows SQL-windowed retrieval for `shift=C`. Its `hot_state_size.txt` records `data/hot_state.json` at **643 bytes**, while `scratchpad_line.jsonl` preserves a separate hypothesis and its historical defect evidence.

System 2 reduces the amount of information placed in the model's context. System 4 limits persistent working state and retrieves historical information selectively across invocations. Both approaches control context growth, but they operate at different stages of the workflow.

### 20. Why are tests important beyond a successful demonstration run?

A successful run shows that one execution completed. It does not prove that the system handles boundary conditions, malformed inputs, unexpected failures, or recovery scenarios correctly. Tests deliberately exercise conditions that may not occur in a normal demonstration.

**Evidence from my runs:** `pytest_S1.log` records 30 passed; `pytest_S2.log` records 28 passed and 2 expected skips; `pytest_S3.log` records 35 passed; and `pytest_S4.log` records 33 passed. In particular, System 4's `test_threshold_constant_is_30_minutes` checks a recovery boundary that a normal successful shift run alone would not prove.

### 21. What is the blast radius of an agent, and how can it be reduced?

Blast radius is the potential scope of damage if an agent makes an incorrect decision or misuses a capability. It can be reduced by limiting tool permissions, validating inputs and outputs, separating read-only checks from write operations, requiring human approval for sensitive actions, and keeping persistent state controlled.

**Evidence from my project:** System 3's `CLAUDE.md`, `.claude/rules/tests.md`, and deployment-check skill definition show where repository guidance and tool permissions are configured. The skill uses a restricted read-only verification approach, and `validator_output.txt` records `OK`. The skill's allowed-tools list is limited to read-oriented operations such as `Read`, `Grep`, `Glob`, and selected read-only Git and GitHub commands. This is a practical example of reducing blast radius through scoped instructions and limited capabilities rather than relying only on a prompt asking the agent to be careful.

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

The most important lesson I take from this project is that model capability and system reliability are not the same thing. A useful model must operate inside a carefully designed environment that makes correct behavior easier to achieve and unsafe behavior harder to perform. My own run evidence makes this concrete: the System 1 run processed 8 claim fixtures, routing 4 and escalating 4; System 2 reduced the prompt budget from 38,708 to 16,831 tokens (56.52%); System 3 validated its modular configuration with `OK` and recorded 35 passing tests; and System 4 processed shift C using SQL-windowed retrieval while retaining only 643 bytes of hot state and recording 33 passing tests.

---

## Evidence-based synthesis of the four systems

The four systems address different forms of unbounded complexity using explicit boundaries. System 1's `claims_intake/loop.py` follows model control signals, with `claim_03_water_damage.jsonl` showing seven `tool_use` turns and a final `end_turn`. The System 1 `summary.md` records 8 processed fixtures, with 4 routed and 4 escalated. Its `escalations.jsonl` records the deterministic-backstop reason `model ended its turn without a terminal action` and the root cause `no terminal tool called before end_turn`.

System 2's `budget.json` records a reduction from 38,708 to 16,831 tokens (56.52%), with section counts of 204, 388, 468, and 15,789. These sum to 16,849, which is 18 more than the recorded assembled total. `eval.jsonl` records six successful full-context answers, while the Q6 control result demonstrates that a substring pass can miss a semantically incorrect answer that claims no structured status token exists.

System 3's `CLAUDE.md` imports shared standards, and `.claude/rules/tests.md` applies test conventions by matching paths across the repository rather than only within one directory subtree. Its validator output is `OK`, and `pytest_S3.log` records 35 passing tests.

System 4's `shift_run_output.txt` shows SQL-windowed processing for `shift=C`; the 30-minute stale threshold is covered by a passing test, and `hot_state_size.txt` records a 643-byte hot-state file. Its `scratchpad_line.jsonl` preserves a hypothesis with historical defect evidence, while `pytest_S4.log` records 33 passing tests.

Together, these artifacts show that reliability depends on controlled loops, measured context, scoped instructions, bounded database access, compact state, and tests that verify both behaviour and output structure.
