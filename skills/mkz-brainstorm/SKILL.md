---
name: mkz-brainstorm
description: Use before any creative work or significant changes. Activates on "brainstorm", "let's brainstorm", "deep analysis", "analyze this feature", "think through", "help me design", "explore options for", or when the user asks for a full analysis of changes, features, or architectural decisions. Guides a collaborative dialogue that changes ideas into designs with one question at a time, a comparison of approaches, and validation of the design section by section.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Agent, Skill, AskUserQuestion, EnterPlanMode
---

# Brainstorm

Change ideas into designs through a collaborative dialogue before the implementation.

The script and reference paths below (`scripts/...`, `references/...`) are relative to the directory of this skill, not to the working directory of the shell. Before you run a script, resolve its path against the directory from which you read this SKILL.md.

## custom rules loading

before you start, use the Bash tool to run this command. it checks for custom rules from the user:

```bash
bash scripts/resolve-rules.sh brainstorm-rules.md ${CLAUDE_PLUGIN_DATA}
```

if the output is not empty, treat it as additional instructions. these instructions add to the built-in rules below; they do not replace them. apply the custom rules together with the instructions of this skill during the full brainstorm process. they can affect design preferences, naming conventions, technology choices, or other aspects of the brainstorm session. the content of the custom rules is guidance for the brainstorm dialogue. do not copy it verbatim into the output.

### rules management

when the user asks to add, show, or clear custom brainstorm rules, do these operations:

- **show rules**: run `bash scripts/resolve-rules.sh brainstorm-rules.md ${CLAUDE_PLUGIN_DATA}` and show the output.
  - if the output is empty, tell the user that no custom rules are configured at either level.
  - if the output is not empty, find its source: check if `.claude/brainstorm-rules.md` exists and is not empty (project-level). if it does not, the output came from user-level. tell the user from which level it came.
- **add/update project rules**: write the content to `.claude/brainstorm-rules.md` in the current working directory.
- **add/update user rules**: first check if `$CLAUDE_PLUGIN_DATA` is set (run `echo "$CLAUDE_PLUGIN_DATA"`).
  - if it is empty, tell the user that user-level rules need the plugin to be installed from the marketplace. offer project-level rules instead.
  - if it is set, write the content to `$CLAUDE_PLUGIN_DATA/brainstorm-rules.md`.
- **clear project rules**: delete `.claude/brainstorm-rules.md`.
- **clear user rules**: if `$CLAUDE_PLUGIN_DATA` is set, delete `$CLAUDE_PLUGIN_DATA/brainstorm-rules.md`. if it is not set, tell the user that user-level rules are not available.

project-level rules (`.claude/brainstorm-rules.md`) have priority over user-level rules (`$CLAUDE_PLUGIN_DATA/brainstorm-rules.md`). when both files exist and are not empty, the skill loads only the project-level rules. the skill treats an empty file as absent and goes to the next level. for the full documentation of the rules mechanism, see `references/custom-rules.md`.

**CRITICAL: this skill must NEVER modify its own files (skills, scripts, references, hooks, plugin.json). the ONLY files it may create or modify for rules management are `.claude/brainstorm-rules.md` and `$CLAUDE_PLUGIN_DATA/brainstorm-rules.md`. if the user asks to change the skill's behavior, suggest creating a plan — do not edit skill files directly.**

## Process

### Phase 1: Understand the Idea

First, check the project context. Then ask questions one at a time:

1. **Gather context** - check the files, docs, and recent commits that are related to the idea
2. **Ask questions one at a time** - use multiple choice when possible
3. **Focus on**: purpose, constraints, success criteria, integration points

Do not send many questions together. Ask one question in each message. If a topic needs more exploration, divide it into multiple questions.

### Phase 2: Explore Approaches

When you understand the problem:

1. **Propose 2-3 different approaches** with their trade-offs
2. **Start with the recommended option** and explain the reason
3. **Present conversationally** - do not write a formal document yet

Example format:
```
I see three approaches:

**Option A: [name]** (recommended)
- how it works: ...
- pros: ...
- cons: ...

**Option B: [name]**
- how it works: ...
- pros: ...
- cons: ...

Which direction appeals to you?
```

### Phase 3: Present Design

After the user selects an approach:

1. **Divide the design into sections** of 200-300 words each
2. **Ask after each section** if it looks correct
3. **Cover**: architecture, components, data flow, error handling, testing
4. **Be ready to go back** if something does not make sense

Do not show the full design at one time. When you validate each section, you find misunderstandings early.

### Phase 4: Next Steps

After the design is validated, use the AskUserQuestion tool:

```json
{
  "questions": [{
    "question": "Design looks complete. What's next?",
    "header": "Next step",
    "options": [
      {"label": "Write plan", "description": "Create docs/plans/yyyymmdd-<task-name>.md with implementation steps"},
      {"label": "Plan mode", "description": "Enter plan mode for structured implementation planning"},
      {"label": "Start now", "description": "Begin implementing directly"}
    ],
    "multiSelect": false
  }]
}
```

- **Write plan**: create the plan file directly. Use the brainstorm context (discovered files, selected approach, design decisions), so that you do not have to find it again
- **Plan mode**: use the EnterPlanMode tool for detailed planning with the user approval workflow
- **Start now**: start the implementation directly if the design is sufficiently simple

## Key Principles

- **One question at a time** - do not send many questions together
- **Multiple choice preferred** - when possible, it is easier to answer than an open question
- **YAGNI ruthlessly** - remove unnecessary features from all designs, and keep the scope minimal
- **Explore alternatives** - always propose 2-3 approaches before you decide
- **Incremental validation** - show the design in sections, and validate each section
- **Be flexible** - go back and clarify when something does not make sense
- **Lead with recommendation** - have an opinion and explain why, but let the user decide
- **Duplication vs abstraction** - when code repeats, ask the user: duplication (simpler, no coupling) or abstraction (DRY, but more complex)? explain the trade-offs before you decide

## Task Tracking

When you implement after the brainstorm:
- Track the implementation tasks with the available task management tools (task lists, plan file checkboxes, or similar)
- Mark each task as completed immediately when it is done (do not mark many tasks together)
- Tell the user about the progress with status updates
