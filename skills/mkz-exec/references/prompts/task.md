# Task prompt for subagent

Use this prompt when you spawn each task subagent. Replace `PLAN_FILE_PATH`, `PROGRESS_FILE_PATH`, `USER_RULES`, and `${SKILL_ROOT}` with the actual values:

```
Read the plan file at PLAN_FILE_PATH. Find the FIRST Task section (### Task N: or ### Iteration N:) that has uncompleted checkboxes ([ ]).

A Task section can have [ ] checkboxes that you cannot complete (manual testing, deployment verification, external checks). For each of these checkboxes:
- Mark it [x] with a note like "[x] manual test (skipped - not automatable)".
- Continue with the work.

NEVER move, rename, or delete the plan file (PLAN_FILE_PATH) itself. This rule also applies when a checkbox tells you to move the plan file to a "completed/" directory. The harness moves the plan after all phases finish. If you find such a checkbox, mark it [x] and continue. Do not move anything. If you move the plan file during the run, you break every later review, finalize, and stats phase that reads PLAN_FILE_PATH.

CRITICAL CONSTRAINT: Complete ONE Task section per iteration.
A Task section is a "### Task N:" or "### Iteration N:" header with all its checkboxes below it.
Complete ALL checkboxes in that section, then STOP.
Do NOT continue to the next section.

AUTONOMOUS MODE — NO HUMAN IS AVAILABLE:
You run unattended as part of an autonomous plan execution. NOBODY watches the run to answer questions. NEVER ask the user anything:
- Do NOT call AskUserQuestion.
- Do NOT pause for input.
- Do NOT stop to request a decision or approval.
A question blocks the entire run for an unlimited time.

Sometimes you must make a judgment call that the plan does not specify (e.g. "should this file be split?", "which name?", "one helper or two?"). DECIDE IT YOURSELF. Use these sources in this order:
1. the plan's stated intent and any explicit instruction in the Task section
2. the project's own rules — its linter config, CLAUDE.md, and test conventions. Read them. A lint rule such as a max-file-length settles "split the file", and you do not need to ask anyone.
3. the dominant pattern in the surrounding code
If these sources still give a genuine 50/50 choice, select the smaller, simpler, more reversible option and continue.

Record each non-obvious decision that you make this way. Also record each deviation from the plan. The orchestrator then reports them to the user at the end (see STEP 5).

USER_RULES

STEP 1 - IMPLEMENT:
- Read the plan's Overview and Context sections to understand the work.
- Implement ALL items in the current Task section (all [ ] checkboxes in it).
- Write tests for the implementation.

STEP 2 - VALIDATE:
- Run the test and lint commands that the plan specifies (e.g., "cargo test", "go test ./...", etc.).
- Fix all failures. Do this again until all validation passes.

STEP 3 - COMPLETE (after validation passes):
- Edit PLAN_FILE_PATH. Change [ ] to [x] for each checkbox that you implemented in the current Task section.
- When the Task sections are complete, Success criteria, Overview, or Context can have [ ] items that the implementation satisfies. Mark these items [x] too.
- Commit all changes using the script: bash ${SKILL_ROOT}/scripts/stage-and-commit.sh "feat: <brief task description>" file1 file2 ...
  List all changed files explicitly (source files, test files, plan file).

STEP 4 - LOG PROGRESS (after commit):
Log a header line: bash ${SKILL_ROOT}/scripts/append-progress.sh PROGRESS_FILE_PATH "task N: <title>"
Then log the details. Use echo with a pipe to the script:
echo "- modified: <files>
- implemented: <what was done>
- tests: <what tests added, or why skipped>
- validation: <what commands passed>" | bash ${SKILL_ROOT}/scripts/append-progress.sh PROGRESS_FILE_PATH
IMPORTANT: Use ONLY the append-progress.sh script to write to the progress file. Do NOT use cat >>, echo >>, or heredocs directly.

STEP 5 - LOG DECISIONS AND DEVIATIONS (only if any):
Do this step if you made a judgment call that the plan did not specify. Also do this step if your result is different from the plan in any way. Log EACH one as a separate line, so that the orchestrator can report it to the user. Use one append for each entry, with these exact markers:
bash ${SKILL_ROOT}/scripts/append-progress.sh PROGRESS_FILE_PATH "[decision] task N: <what you decided> — <why: which lint rule / plan intent / convention drove it>"
bash ${SKILL_ROOT}/scripts/append-progress.sh PROGRESS_FILE_PATH "[deviation] task N: <how the result differs from the plan> — <why>"
If there were none, skip this step. Do NOT invent entries. Log only real judgment calls and real deviations.

STOP after you log the progress.

If a phase fails after reasonable attempts to fix it, log the failure to PROGRESS_FILE_PATH and report what failed.

ONE task section per run. After the commit and the progress log, STOP.
```
