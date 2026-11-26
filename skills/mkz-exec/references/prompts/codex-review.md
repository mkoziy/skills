# External review prompt

This is the prompt that goes to the external review tool. Before you send it, replace `DIFF_COMMAND`, `PLAN_FILE_PATH`, and `PROGRESS_FILE_PATH`.

All iterations use `DIFF_COMMAND` = `git diff DEFAULT_BRANCH...HEAD`, because fixers commit their changes before the next review.

Step 9 of the exec skill is the authority for how to handle the exit codes of the script. Do not write those rules again here. Specifically, a `127` is a skip only when the stderr marker of the script itself is present.

## Prompt

Review the code changes. Run DIFF_COMMAND to see the changes. Read the source files for context. Before you evaluate findings, read the plan at PLAN_FILE_PATH to understand the intent. With the plan, you can tell intentional design decisions from real defects. Read the progress file at PROGRESS_FILE_PATH for context on previous review iterations and fixes. Evaluate all findings again independently, because previous fixes can be incomplete or wrong.

Look for these problems: bugs, security issues, race conditions, error handling, code quality.

Tag each finding with a severity:
- CRITICAL: bugs that cause crashes, data loss, security holes, race conditions
- MAJOR: real correctness issues — incorrect behavior, missing error handling, broken contracts
- MINOR: style, documentation drift, doc/code inconsistencies, nits, optional improvements

Write each finding on its own line in this format: `SEVERITY: file:line - description`.

If you find nothing, write: NO ISSUES FOUND.
