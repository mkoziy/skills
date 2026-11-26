---
name: mkz-retro
description: "Do a retrospective on a coding session."
disable-model-invocation: true
---

The user asked for a **retrospective**. You suggest improvements to the **environment** of the coding agent, so that future runs are better.

## Steps

1. Call the Skill tool with `mkz-writing-for-agents` to get the writing style guide.

2. Read the primary sources for the session that the user specifies. To do this, you possibly must search through the session logs on this machine. If the user does not specify a session, use the current session.

3. Look for candidates for improvement in these categories.

- **Navigation**: Was it easy for the agent to find the correct files? Are there hidden dependencies between files? Will a **navigation pointer** make it easier? _Use when_ the session used a long time to find a piece of information.
- **Automated checks**: Are there automated checks that can catch the errors that the agent made? For example, linting, typing, tests, or filesystem linters. First, read the repo's own check command (its `package.json`/build-tool `lint`/`check` scripts and its CI workflow). If a check already exists but is not connected or is silently broken, that is the finding. Do not make a new check that does the same thing. A repo with no **guardrail** (no pre-commit hook and no CI job that runs its lint/typecheck/test command) is also a finding. A repo without linting is a permanent missed opportunity, not a neutral default. _Use when_ the agent made a mistake that an automated check could catch, or the repo has no guardrail.
- **Coding standards**: Must the **reviewer agent** get a new rule to enforce? Must you remove or clarify an existing rule? First, classify the violation:
  - A **mechanical** violation (a fixed syntactic pattern, a banned API, an import shape, or a file-location rule) always gets a deterministic check. Use a custom rule in the repo's own linter, a new pre-commit hook, or a new CI job. Choose the one that costs the least for the repo's language and existing guardrail.
  - By default, build the check instead of writing the rule.
  - Use `CODING_STANDARDS.md` only for real **judgement calls**: cross-file consistency, "matches the surrounding style," and anything that no guardrail can ever replace.

  _Use when_ the reviewer agent did not catch a mistake.
- **Global AGENTS.md**: Are there steering instructions that you must move to coding standards (or automated checks)? _Use when_ the AGENTS.md file is very large - in the repo OR in the user's global scope.
- **Tool economy**: Did the agent make expensive tool calls that you can make more efficient? Is some custom tooling (CLI's, MCP's) very token-inefficient? _Use when_ the agent made an expensive tool call.
- **No-ops**: Look for instructions in steering files that do not change the behavior of the agent. _Use when_ the steering files are large and difficult to use.
- **Information access**: Look for opportunities to give the agent access to more information. For example, tee the dev server logs, or give readonly access to third-party services. _Use when_ a crucial piece of information was not available to the agent.

4. Show these candidates to the user, in order of severity.

## Reference

### Implementation vs Review

All work goes through two stages: implementation and review. The implementation agent has the most **context pressure**. It is responsible for exploration, writing code, and debugging failures.

The review agent has the least context pressure. It receives a diff, so it does not need exploration. Frequently, it does not need to write code or debug.

Thus, the review agent must be responsible for coding standards, not the implementation agent.

### Files

You have access to several files in the repo:

- `CLAUDE.md`/`AGENTS.md`: The system pushes these files into the context window of every agent that works in this repo. Use them very little, usually only for **navigation pointers** to other files.
- `CODING_STANDARDS.md`: The agent reads this file during review, not during implementation. If the standards file becomes longer than 1,000 lines, add **navigation pointers** to docs folders.
- Docs: Use docs as reference files that other files point to. Look for existing docs before you write new ones.
- Skills: Use skills for docs (because their description goes into the context window of the agent), or for user-invoked commands. Follow the advice in the `mkz-writing-for-agents` skill.
