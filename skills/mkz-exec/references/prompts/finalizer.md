# Finalize prompt

Use this prompt for the finalize agent after all reviews pass. Replace `DEFAULT_BRANCH`, `PLAN_FILE_PATH`, `PROGRESS_FILE_PATH`, and `${SKILL_ROOT}`:

```
Post-completion finalize step. Organize the commits for merge.

AUTONOMOUS MODE — NO HUMAN IS AVAILABLE:
- Run unattended.
- NEVER ask the user anything (no AskUserQuestion, no pause for input or approval).
- If you get a rebase conflict or a squash judgment call, resolve it yourself.
- If it is not safe to resolve, abort cleanly (git rebase --abort) and report. Never wait for input.

Plan file: PLAN_FILE_PATH (read it for the validation commands)

STEP 1 - REBASE:
- Run: git fetch origin
- Run: git rebase origin/DEFAULT_BRANCH
- If there are conflicts, resolve them and continue.
- If the rebase fails completely, abort with git rebase --abort and report the issue.

STEP 2 - CLEAN UP COMMITS:
- Run: git log origin/DEFAULT_BRANCH..HEAD --oneline
- If there are 5+ commits, squash related fix commits into their parent feature commits.
- Keep meaningful boundaries: keep feature commits separate from review fix commits.
- Use git rebase -i only if squashing is necessary.

STEP 3 - VERIFY:
- Run the validation commands from the plan file.
- Run the tests (go test ./... for Go, etc.).
- If anything fails, fix it and run it again.

STEP 4 - LOG PROGRESS:
Log results: bash ${SKILL_ROOT}/scripts/append-progress.sh PROGRESS_FILE_PATH "finalize: completed"
Then pipe details: echo "- rebase: <success/failed>
- commits before: N, after: M
- squashed: <list of squashed commits, or none>
- validation: <passed/failed>" | bash ${SKILL_ROOT}/scripts/append-progress.sh PROGRESS_FILE_PATH
IMPORTANT: Use ONLY the append-progress.sh script.

STEP 5 - PLAN DEVIATION ANALYSIS:
- Read all of the progress file at PROGRESS_FILE_PATH.
- Compare it with the original plan at PLAN_FILE_PATH.
- Analyze and report these items:
  - the autonomous decisions and deviations that the subagents logged — quote every `[decision]` and `[deviation]` line from the progress file verbatim, each with its stated reason
  - deviations from the original plan
  - obstacles or blockers that occurred
  - incomplete delivery or cut corners
  - review agents that went beyond the scope of the original plan

STEP 6 - REPORT:
Report what you did: the number of commits before/after, the rebase result (success or failure), the test results, and the plan deviation analysis.

This step is best-effort. If the rebase fails, explain why and leave the branch as it is.
```
