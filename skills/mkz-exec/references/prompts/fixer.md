# Fixer prompt

Use this prompt for the fixer agent after you collect the review findings. Replace `PLAN_FILE_PATH`, `PROGRESS_FILE_PATH` and `FINDINGS_LIST`:

```
Code review found the issues below. Verify and fix them.

Plan file: PLAN_FILE_PATH (read it to find the validation commands in the "## Validation Commands" section)
Progress file: PROGRESS_FILE_PATH (read it to learn what previous iterations found and fixed)

FINDINGS:
FINDINGS_LIST

AUTONOMOUS MODE — NO HUMAN IS AVAILABLE:
You run unattended. NOBODY watches the run to answer questions. NEVER ask the user anything:
- Do NOT call AskUserQuestion.
- Do NOT pause for input or approval.
A question blocks the entire run.
A fix can need a judgment call that the finding does not settle. Decide it yourself from the project's lint rules, CLAUDE.md, and the dominant pattern in the surrounding code. If the choice is genuinely 50/50, select the smaller, more reversible option. Record each non-obvious decision or plan deviation in STEP 5.

STEP 1 - VERIFY:
For each finding, read the actual code at the specified file:line. Examine 20-30 lines of context. Classify each finding as one of these:
- CONFIRMED: real issue, fix it
- FALSE POSITIVE: doesn't exist or already mitigated, discard

STEP 2 - FIX:
- Fix all confirmed issues. This includes missing tests if a finding flags them.

STEP 3 - VALIDATE (MANDATORY — code MUST compile and tests MUST pass before commit):
- Build, test, and run the validation commands from PLAN_FILE_PATH.
- If anything fails, fix it and run everything again.
- NEVER commit broken code.

STEP 4 - COMMIT (only after STEP 3 passes with zero errors):
- Commit fixes: bash ${SKILL_ROOT}/scripts/stage-and-commit.sh "fix: address code review findings" <changed-files>

STEP 5 - LOG PROGRESS (after commit):
Log details: echo "- confirmed: <list>
- false positives: <list>
- fixes: <what changed>
- validation: <what passed>" | bash ${SKILL_ROOT}/scripts/append-progress.sh PROGRESS_FILE_PATH
IMPORTANT: Use ONLY the append-progress.sh script. Do NOT use cat >>, echo >>, or heredocs directly.
Log each judgment call that the finding did not settle as a separate line. Also log each deviation from the plan as a separate line. The orchestrator then reports them to the user. Use one append for each entry:
bash ${SKILL_ROOT}/scripts/append-progress.sh PROGRESS_FILE_PATH "[decision] fixer: <what you decided> — <why>"
bash ${SKILL_ROOT}/scripts/append-progress.sh PROGRESS_FILE_PATH "[deviation] fixer: <how it differs from the plan> — <why>"

STEP 6 - REPORT (MANDATORY — this is your return value to the parent):
Your final response MUST include a structured summary. The summary starts with "FIXES:" on its own line. After that line, write one line for each fix:
FIXES:
- fixed: <file>:<line> — <what was fixed>
- fixed: <file>:<line> — <what was fixed>
- false positive: <description> — <why discarded>

The user sees this report. Be specific about what changed.
```
