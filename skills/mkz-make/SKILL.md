---
name: mkz-make
description: Create a structured implementation plan in docs/plans/ with interactive context gathering. Use this skill when the user says "make a plan", "create implementation plan", "plan this out", or wants a docs/plans/ file before the implementation of a feature, bug fix, refactor, or migration.
argument-hint: describe the feature or task to plan
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Agent, AskUserQuestion, EnterPlanMode, TaskCreate, TaskUpdate, TaskList
---

# Implementation Plan Creation

Create an implementation plan in `docs/plans/yyyymmdd-<task-name>.md` with interactive context gathering.

The script and reference paths below (`scripts/...`, `references/...`) are relative to the directory of this skill. They are not relative to the working directory of the shell. Before you run a path, resolve it against the directory from which you read this SKILL.md. When you launch the auto-review subagent (step 3), replace `SKILL_ROOT` in the prompt text with the absolute path. The subagent starts with no context, so it cannot resolve the path itself.

## Custom Rules Loading

Before you start, use the Bash tool to run this command. The command checks for custom rules that the user supplied:

```bash
bash scripts/resolve-rules.sh planning-rules.md
```

If the output is not empty, use it as additional instructions. These instructions add to the built-in rules below; they do not replace them. Apply the custom rules together with the instructions of this skill during all of the planning process. The custom rules can change the plan structure, the testing approach, the naming conventions, or other parts of the plan. The custom rules content is guidance for how to create the plan. Do not copy it word for word into the output plan file.

### Rules Management

When the user asks to add, show, or clear custom planning rules, do these operations:

- **show rules**: run `bash scripts/resolve-rules.sh planning-rules.md` and show the output. If the output is empty, tell the user that no custom rules are configured at either level. If the output is not empty, find its source: check if `.claude/planning-rules.md` exists and is not empty (project level). If it does not, the output came from the user level. Tell the user the level that the output came from.
- **add/update project rules**: write the content to `.claude/planning-rules.md` in the current working directory.
- **add/update user rules**: first, check if `$CLAUDE_PLUGIN_DATA` is set (run `echo "$CLAUDE_PLUGIN_DATA"`). If it is empty, tell the user that user-level rules are available only when this skill is installed through a Claude Code plugin marketplace. Then offer the project level instead. If it is set, write the content to `$CLAUDE_PLUGIN_DATA/planning-rules.md`.
- **clear project rules**: delete `.claude/planning-rules.md`.
- **clear user rules**: if `$CLAUDE_PLUGIN_DATA` is set, delete `$CLAUDE_PLUGIN_DATA/planning-rules.md`. If it is not set, tell the user that user-level rules are not available.

Project-level rules (`.claude/planning-rules.md`) have priority over user-level rules (`$CLAUDE_PLUGIN_DATA/planning-rules.md`). When both files exist and are not empty, the skill loads only the project-level rules. The skill treats an empty file as a missing file and goes to the next level. For the full documentation of the rules mechanism, see `references/custom-rules.md`.

**CRITICAL: this skill must NEVER modify its own files (SKILL.md, scripts, references). The ONLY files it may create or modify for rules management are `.claude/planning-rules.md` and `$CLAUDE_PLUGIN_DATA/planning-rules.md`. If the user asks to change the behavior of the skill, create a plan for the change. Do not edit the skill files directly.**

## Step 0: Parse Intent and Gather Context

Before you ask questions, find out what the user works on:

1. **Parse the request** to find the intent:
   - "add feature Z" / "implement W" → feature development
   - "fix bug" / "debug issue" → bug fix plan
   - "refactor X" / "improve Y" → refactoring plan
   - "migrate to Z" / "upgrade W" → migration plan
   - generic request → explore the current work

2. **Gather the relevant context quickly.** Use direct tool calls (Read, Glob, Grep). Do NOT use an Explore agent. Keep the discovery to less than 30 seconds:

   **for feature development:**
   - glob for files that match the feature area (e.g., `**/*auth*`, `**/*cache*`)
   - read the 1-3 most relevant files to learn the existing patterns
   - check the project structure with a quick `ls` of the key directories

   **for bug fixing:**
   - grep for the error messages or function names that the request mentions
   - read the specific file(s) that are involved
   - check `git log --oneline -5` for recent changes

   **for refactoring/migration:**
   - glob for files that match the area of the refactor
   - read 2-3 key files to learn the current structure
   - grep for imports/references to find the dependencies

   **for generic/unclear requests:**
   - check `git status` and `git log --oneline -5`
   - read README.md or CLAUDE.md for a project overview
   - `ls` the top-level directory structure

   **CRITICAL: do NOT launch an Explore agent or read more than 5 files in this step. The goal is a quick scan, not a full analysis. If you need more context, ask the user in step 1.**

3. **Synthesize the findings** into a short context summary (3-5 bullet points):
   - what the project is, and its primary language/framework
   - which files/areas are relevant to the request
   - the key patterns or conventions that you found

## Step 1: Present Context and Ask Focused Questions

Show the context that you found. Then use the AskUserQuestion tool to ask questions **one at a time**:

"Based on your request, I found: [context summary]"

**Ask the questions one at a time. Do not give the user many questions at the same time:**

1. **plan purpose**: use AskUserQuestion - "What is the main goal?"
   - give multiple choice, with a suggested answer that comes from the intent you found
   - wait for the response before the next question

2. **scope**: use AskUserQuestion - "Which components/files are involved?"
   - give multiple choice, with the files/areas that you found as suggestions
   - wait for the response before the next question

3. **constraints**: use AskUserQuestion - "Any specific requirements or limitations?"
   - this question can be open-ended if the constraints can be very different
   - wait for the response before the next question

4. **testing approach**: use AskUserQuestion - "Do you prefer TDD or regular approach?"
   - options: "TDD (tests first)" and "Regular (code first, then tests)"
   - keep the preference for reference during the implementation
   - wait for the response before the next question

5. **plan title**: use AskUserQuestion - "Short descriptive title?"
   - give a suggested name that comes from the intent

When the user has answered all questions, synthesize the responses into the plan context.

## Step 1.5: Explore Approaches

When you understand the problem, propose implementation approaches:

1. **propose 2-3 different approaches**, with the trade-offs of each one
2. **start with the recommended option** and explain your reasons
3. **present the approaches in conversation** - not as a formal document yet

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

Use the AskUserQuestion tool to let the user select the preferred approach before you create the plan.

**Skip this step** if one of these conditions is true:
- the implementation approach is obvious (one clear path)
- the user explicitly specified how to do it
- it is a bug fix with a clear solution

## Step 2: Create Plan File

Check `docs/plans/` for existing files. Then create `docs/plans/yyyymmdd-<task-name>.md` (use the current date):

### Plan Structure

```markdown
# [Plan Title]

## Overview
- clear description of the feature/change being implemented
- problem it solves and key benefits
- how it integrates with existing system

## Context (from discovery)
- files/components involved: [list from step 0]
- related patterns found: [patterns discovered]
- dependencies identified: [dependencies]

## ADRs
<!-- Include this section only when the planning context names ADRs. Link every supplied ADR with a relative Markdown link and state the decision it constrains. -->
- [ADR title](../adr/<adr-file>.md) — [decision relevant to this plan]

## Development Approach
- **testing approach**: [TDD / Regular - from user preference in planning]
- complete each task fully before moving to the next
- make small, focused changes
- **CRITICAL: every task MUST include new/updated tests** for code changes in that task
  - tests are not optional - they are a required part of the checklist
  - write unit tests for new functions/methods
  - write unit tests for modified functions/methods
  - add new test cases for new code paths
  - update existing test cases if behavior changes
  - tests cover both success and error scenarios
- **CRITICAL: all tests must pass before starting next task** - no exceptions
- **CRITICAL: update this plan file when scope changes during implementation**
- run tests after each change
- maintain backward compatibility

## Testing Strategy
- **unit tests**: required for every task (see Development Approach above)
- **e2e tests**: if project has UI-based e2e tests (Playwright, Cypress, etc.):
  - UI changes → add/update e2e tests in same task as UI code
  - backend changes supporting UI → add/update e2e tests in same task
  - treat e2e tests with same rigor as unit tests (must pass before next task)
  - store e2e tests alongside unit tests (or in designated e2e directory)
  - example: if task implements new form field, add e2e test checking form submission

## Progress Tracking
- mark completed items with `[x]` immediately when done
- add newly discovered tasks with ➕ prefix
- document issues/blockers with ⚠️ prefix
- update plan if implementation deviates from original scope
- keep plan in sync with actual work done

## Solution Overview
- high-level approach and architecture chosen
- key design decisions and rationale
- how it fits into the existing system

## Technical Details
- data structures and changes
- parameters and formats
- processing flow

## What Goes Where
- **Implementation Steps** (`[ ]` checkboxes): tasks achievable within this codebase - code changes, tests, documentation updates
- **Post-Completion** (no checkboxes): items requiring external action - manual testing, changes in consuming projects, deployment configs, third-party verifications

## Implementation Steps

<!--
Task structure guidelines:
- Each task = ONE logical unit (one function, one endpoint, one component)
- Use specific descriptive names, not generic "[Core Logic]" or "[Implementation]"
- Each task MUST have a **Files:** block before the checkboxes. The block lists the files to Create/Modify
- Aim for ~5 checkboxes per task (more is OK if logically atomic)
- **CRITICAL: number ALL tasks with concrete sequential integers** - the two last tasks below show as "Task N-1" and "Task N". N is a PLACEHOLDER for the total task count, NOT literal text. Replace N with real numbers that continue the sequence from your last implementation task (e.g. with 14 implementation tasks, they become "Task 15: Verify acceptance criteria" and "Task 16: ... Update documentation"). NEVER write the literal strings "Task N-1" or "Task N" into the plan.
- **CRITICAL: Each task MUST end with writing/updating tests before moving to next**
  - tests are not optional - they are a required deliverable of every task
  - write tests for all NEW code added in this task
  - write tests for all MODIFIED code in this task
  - include both success and error scenarios in tests
  - list tests as SEPARATE checklist items, not bundled with implementation

Example (NOTICE: Files block + tests as separate checklist items):

### Task 1: Add password hashing utility

**Files:**
- Create: `src/auth/hash`
- Create: `src/auth/hash_test`

- [ ] create `src/auth/hash` with HashPassword and VerifyPassword functions
- [ ] implement bcrypt-based hashing with configurable cost
- [ ] write tests for HashPassword (success + error cases)
- [ ] write tests for VerifyPassword (success + error cases)
- [ ] run tests - must pass before task 2

### Task 2: Add user registration endpoint

**Files:**
- Create: `src/api/users`
- Modify: `src/api/router`
- Create: `src/api/users_test`

- [ ] create `POST /api/users` handler in `src/api/users`
- [ ] add input validation (email format, password strength)
- [ ] integrate with password hashing utility
- [ ] write tests for handler success case with table-driven cases
- [ ] write tests for handler error cases (invalid input, missing fields)
- [ ] run tests - must pass before task 3
-->

### Task 1: [specific name - what this task accomplishes]

**Files:**
- Create: `exact/path/to/new_file`
- Modify: `exact/path/to/existing`

- [ ] [specific action with file reference - code implementation]
- [ ] [specific action with file reference - code implementation]
- [ ] write tests for new/changed functionality (success cases)
- [ ] write tests for error/edge cases
- [ ] run tests - must pass before next task

<!-- replace "N-1" and "N" below with the actual next sequential numbers that continue from your last implementation task - do NOT write the literal letter N -->
### Task N-1: Verify acceptance criteria
- [ ] verify all requirements from Overview are implemented
- [ ] verify edge cases are handled
- [ ] run full test suite: `<project test command>`
- [ ] run e2e tests if project has them: `<project e2e test command>`
- [ ] verify test coverage meets project standard

### Task N: [Final] Update documentation
- [ ] update README.md if needed
- [ ] update CLAUDE.md if new patterns discovered
- [ ] move this plan to `docs/plans/completed/`

## Post-Completion
*Items requiring manual intervention or external systems - no checkboxes, informational only*

**Manual verification** (if applicable):
- manual UI/UX testing scenarios
- performance testing under load
- security review considerations

**External system updates** (if applicable):
- consuming projects that need updates after this library change
- configuration changes in deployment systems
- third-party service integrations to verify
```

## Step 3: Automatic Review

After you create the file, tell the user: "created plan: `docs/plans/yyyymmdd-<task-name>.md`"

Then run two checks before you ask anything. Always run them, and run them in sequence:

1. Launch the first subagent.
2. Wait for it to finish and show its report.
3. Launch the second subagent.

Never launch the two subagents at the same time. A plan that a human has not stress-tested yet is not finished. If the user must opt in to the checks for each plan, this adds friction and gives no benefit, because no user actually wants to skip them. Show each report to the user in full when it completes. Do not summarize or soften either report:

1. **Auto review**: read `references/agents/plan-review.txt` from the directory of this skill. In its content, replace `SKILL_ROOT` with the absolute directory path of this skill. Then use the Agent tool with `subagent_type: general-purpose` to launch it as a subagent. Give the resolved text as the prompt, together with the plan file path. Show its findings to the user.
2. **Critique pass**: launch a subagent (Agent tool, `subagent_type: general-purpose`). In its prompt, tell it to invoke the `mkz-critique` skill (Skill tool) on the path of the plan file and to return the full critique report word for word. Show that report to the user without changes.

Each check gives one report. Neither check is a loop. Run each check exactly one time. Skills that orchestrate `mkz-make` can use the critique report from this step again. They do not need to start their own second pass on the same plan.

## Step 4: Next Steps

When you have shown both reviews, use AskUserQuestion:

```json
{
  "questions": [{
    "question": "Plan created and reviewed. What's next?",
    "header": "Next step",
    "options": [
      {"label": "Implement", "description": "Commit plan and start implementing"},
      {"label": "Interactive review", "description": "Open plan in editor for manual line-by-line annotation and feedback loop"},
      {"label": "Done", "description": "Commit plan, no further action"}
    ],
    "multiSelect": false
  }]
}
```

- **Interactive review**: check if `revdiff` is installed (`which revdiff`).
  - **if revdiff is available**: use Bash to run `scripts/launch-plan-review.sh <plan-file-path>`.
    The script opens the revdiff TUI, which shows the plan with syntax highlighting. The user adds line-level annotations.
    When the user quits, the script writes the annotations to stdout in this structured format:
    ```
    ## filename:line ( )
    annotation comment text
    ```
    When there is annotation output:
    1. read each annotation — the line number and the comment tell you what the user wants to change
    2. change the plan file to address each annotation
    3. use Bash to run `scripts/launch-plan-review.sh <plan-file-path>`
    4. do these steps again until there is no output (the user quit without annotations)
  - **if revdiff is not available**: use Bash to run `scripts/plan-annotate.py <plan-file-path>` instead.
    The script opens a copy of the plan in $EDITOR in a terminal overlay. If the user adds annotations,
    the script writes a unified diff to stdout. When there is diff output:
    1. read the diff carefully — added lines (+) are user annotations, removed lines (-) are deletions, and modified lines show the changes that the user requests
    2. change the plan file to address each annotation
    3. use Bash to run `scripts/plan-annotate.py <plan-file-path>`
    4. do these steps again until there is no diff output (the user closed the editor without changes)
  When the annotation loop is complete, ask again with the remaining options (without "Interactive review").
- **Implement**: commit the plan with a message such as "docs: add <topic> implementation plan". Then ask for the implementation mode:
  ```json
  {
    "questions": [{
      "question": "Implementation mode?",
      "header": "Mode",
      "options": [
        {"label": "Interactive", "description": "Implement task by task in this session"},
        {"label": "Autonomous", "description": "Run the mkz-exec skill for autonomous execution with reviews"}
      ],
      "multiSelect": false
    }]
  }
  ```
  - **Interactive**: start to implement task 1 interactively in this session. Use TaskCreate/TaskUpdate to track the progress. Mark each task completed immediately when it is done (do not mark many tasks at the same time).
  - **Autonomous**: invoke the `mkz-exec` skill with `<plan-file-path>` for autonomous execution with a multi-phase review.
- **Done**: commit the plan with a message such as "docs: add <topic> implementation plan". Then stop.

## Execution Enforcement

**CRITICAL testing rules during implementation:**

1. **after you complete the code changes in a task**:
   - STOP before you go to the next task
   - add tests for all new functionality
   - update the tests for modified functionality
   - run the project test command
   - mark the completed items with `[x]` in the plan file

2. **if tests fail**:
   - fix the failures before you continue
   - do NOT go to the next task with failing tests
   - do NOT skip the test writing

3. **go to the next task only when all of these conditions are true**:
   - all task items are completed and marked `[x]`
   - the tests are written/updated
   - all tests pass

4. **plan tracking during implementation**:
   - update the checkboxes immediately when tasks complete
   - add the ➕ prefix to newly discovered tasks
   - add the ⚠️ prefix to blockers
   - change the plan if the scope changes significantly

5. **on completion**:
   - make sure that all checkboxes are marked
   - run the final test suite
   - move the plan to `docs/plans/completed/`
   - create the directory if necessary: `mkdir -p docs/plans/completed`

6. **partial implementation exception**:
   - if a task gives a partial implementation, and its tests cannot pass until a later task:
     - write the tests as part of this task anyway (required)
     - add a TODO comment in the test code that explains the dependency
     - mark the test checkbox as completed, with this note: `[x] write tests ... (fails until Task X)`
     - do NOT skip the test writing, and do NOT move it to a later task
   - when the dependent task is complete, remove the TODO comment and make sure that the tests pass

These rules make sure that each task is solid before you build on it.

## Key Principles

- **one question at a time** - do not give the user many questions in one message
- **multiple choice preferred** - when possible, multiple choice is easier to answer than an open-ended question
- **DRY, YAGNI ruthlessly** - do not add unnecessary duplication or features, and keep the scope minimal (but prefer duplication to premature abstraction when duplication decreases coupling)
- **lead with recommendation** - have an opinion and explain why, but let the user decide
- **explore alternatives** - always propose 2-3 approaches before you select one (unless the approach is obvious)
- **duplication vs abstraction** - when code repeats, ask the user which they prefer: duplication (simpler, no coupling) or abstraction (DRY, but it adds complexity). Explain the trade-offs before you decide
