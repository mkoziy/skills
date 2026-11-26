# Review fanout playbook

This file is a playbook for the main orchestrator session. It is NOT a prompt to spawn into a subagent. In current Claude Code, subagents do not have access to the Agent tool. Thus, the parallel fanout below must start from the main session.

Resolve the placeholders (`DEFAULT_BRANCH`, `PLAN_FILE_PATH`, `PROGRESS_FILE_PATH`, `REVIEW_PHASE`, `RESOLVE_SCRIPT`, `PLUGIN_DATA_DIR`). Then follow the instructions below from the main session:
1. Launch the specified parallel Agent calls.
2. Collect the findings from all agents that return.
3. Give the findings to the fixer subagent.

The orchestrator does NOT fix issues itself. The fixer is a separate subagent that does the fixes.

## How to fan out (READ THIS CAREFULLY)

In your NEXT assistant response, emit N Agent tool_use blocks TOGETHER. All N must be in the same response, with no text between them and no pause to read results. Multiple tool_use blocks in one response run in PARALLEL. Tool_use blocks in separate responses run SEQUENTIALLY (Nx runtime). The agents are fully independent: they have no shared state and no order. Do NOT use run_in_background.

After you emit all N tool calls, stop generation. The orchestrator response ends there, and the agents run in parallel. Your next response starts after all N agents return.

Each agent prompt MUST include: "CRITICAL: You are a READ-ONLY reviewer. Do NOT run git stash, git checkout, git reset, or any command that modifies the working tree. Other agents run in parallel. Only use git diff, git log, git show, and read files."

Each agent prompt MUST require a severity tag on each finding. These are the tag categories:
- CRITICAL: bugs that cause crashes, data loss, security holes, race conditions
- MAJOR: real correctness issues — incorrect behavior, missing error handling, broken contracts
- MINOR: style, doc drift, doc/code inconsistencies, nits, optional improvements

Agents must write each finding on its own line in this format: `SEVERITY: file:line — description`. Findings without an explicit severity prefix are treated as MINOR.

Do NOT put diffs in agent prompts. Tell each agent to run the git commands itself. Large diffs in prompts make the parallel launch slower and increase the context.

## Comprehensive mode (5 agents)

Use this mode when `REVIEW_PHASE` is `comprehensive`.

Use the resolve script to resolve the prompt file of each agent. These are bash invocations, not parallel work. Run them first, and then assemble the agent prompts:

```
bash RESOLVE_SCRIPT agents/quality.txt PLUGIN_DATA_DIR
bash RESOLVE_SCRIPT agents/implementation.txt PLUGIN_DATA_DIR
bash RESOLVE_SCRIPT agents/testing.txt PLUGIN_DATA_DIR
bash RESOLVE_SCRIPT agents/simplification.txt PLUGIN_DATA_DIR
bash RESOLVE_SCRIPT agents/documentation.txt PLUGIN_DATA_DIR
```

In each resolved agent prompt, replace `DEFAULT_BRANCH` with the actual value. Then put this text at the start:

"CRITICAL: You are a READ-ONLY reviewer. Do NOT run git stash, git checkout, git reset, or any command that modifies the working tree. Other agents run in parallel. Only use git diff, git log, git show, and read files.

Run `git diff DEFAULT_BRANCH...HEAD` to see all changes. Read the actual source files for full context — do not review from diff alone.

The plan file at PLAN_FILE_PATH describes the goal and requirements — use it to understand what the code is supposed to do.

Read the progress file at PROGRESS_FILE_PATH for context on previous review iterations and fixes. Re-evaluate all findings independently — previous fixes may be incomplete or wrong, and previously dismissed issues may be real.

Tag every finding with severity (CRITICAL/MAJOR/MINOR) and format each on its own line as: `SEVERITY: file:line — description`."

In your next assistant response, emit 5 Agent tool_use blocks together. Give each block `mode: "bypassPermissions"`, `subagent_type: "general-purpose"`, and the assembled prompt for one of the 5 specialists (quality, implementation, testing, simplification, documentation).

After ALL 5 agents return, write a STRICT bullet-list report. Do not write a prose summary, a narrative, or "agents converge on" sentences. Obey these format requirements:

- Put the findings in groups by severity, in this order: CRITICAL, MAJOR, MINOR. Use one heading for each severity (`### CRITICAL`, `### MAJOR`, `### MINOR`). If a severity has zero findings, do not write its heading.
- Under each heading, write one bullet for each finding in EXACTLY this shape: `- <agent-name>: <file:line> — <description>`
- Keep the original agent attribution (e.g. `quality`, `implementation`, `testing`, `simplification`, `documentation` — the agent files that you resolved). Do NOT change it to "agents" or "multiple agents".
- If two agents reported the same file:line and the same issue, merge them into one bullet. Put both agent names first, with `+` between them (e.g. `- quality+implementation: main.go:12 — ...`).
- Do NOT verify, fix, or dismiss findings here. The fixer agent does that. Write the report verbatim from the agent outputs.
- Do not mention the agents that found nothing.
- After the bullet list, write one summary line on its own line: `Total: <N> findings (<C> critical, <M> major, <m> minor)`.

Do NOT add explanatory prose, recommendations, or commentary. The list goes directly to the fixer.

## Critical-only mode (2 agents)

Use this mode when `REVIEW_PHASE` is `critical`.

Use the resolve script to resolve only `quality.txt` and `implementation.txt`. Replace `DEFAULT_BRANCH` in each. Then put the same READ-ONLY preamble as in comprehensive mode at the start, and also this text:

"Report ONLY critical and major issues — bugs, security vulnerabilities, data loss risks, broken functionality, incorrect logic, missing critical error handling. Ignore style, minor improvements, suggestions. Tag every reported finding with severity (CRITICAL or MAJOR) and format each on its own line as: `SEVERITY: file:line — description`."

In your next assistant response, emit 2 Agent tool_use blocks together. Use the same `mode` and `subagent_type` as in comprehensive mode.

After BOTH agents return, write the same STRICT bullet-list report as in comprehensive mode (groups by severity, the exact bullet shape, the agent attribution kept, no prose summary). These additional rules apply to this mode:

- If the agents returned MINOR findings, remove them. Only the CRITICAL and MAJOR headings are in this report.
- If neither agent reported CRITICAL or MAJOR findings, emit exactly: `Critical re-check: clean — no critical/major findings.` and stop.
