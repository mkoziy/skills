---
name: mkz-exec
description: "Execute the plan tasks one after the other with subagents. Use this skill when the user says 'exec', 'execute plan', 'run plan', or wants to implement a plan file task by task with isolated subagents."
allowed-tools: Read, Write, Edit, Glob, Grep, Bash(bash:*), Agent, AskUserQuestion, TaskCreate, TaskUpdate, EnterWorktree
---

# exec

Execute the tasks of a plan file one after the other. Each task runs in an isolated subagent.

The script, reference, and prompt paths below (`scripts/...`, `references/...`, `prompts/...`) are relative to the directory of this skill. They are not relative to the working directory of the shell. Before you run a path, resolve it against the directory from which you read this SKILL.md. A subagent starts with a fresh context and cannot do this resolution itself. Thus, when you give paths to a subagent, use the absolute path as `SKILL_ROOT`. Refer to Placeholder Substitution below.

## Arguments

- `$ARGUMENTS` — the path to the plan file. This argument is optional. If it is not given, ask the user to select a plan from the `plans_dir` userConfig directory (default: `docs/plans/`).

## File Resolution

ALWAYS use the resolve script to read prompt and agent files. NEVER make the override chain manually:
```
bash scripts/resolve-file.sh prompts/task.md
bash scripts/resolve-file.sh agents/quality.txt
```
The script automatically examines the project overrides (`.claude/exec-plan/<path>`) and the bundled defaults. A user-level override tier exists only in a Claude Code plugin marketplace installation. For that case, `resolve-file.sh` accepts an optional data-dir argument. You can omit this argument.

### Placeholder Substitution

After you read a prompt file, replace ALL placeholders with the actual values. Do this before you give the prompt to a subagent. Subagents run in fresh contexts and cannot resolve relative paths themselves.

Always replace these placeholders:
- `PLAN_FILE_PATH`
- `PROGRESS_FILE_PATH`
- `DEFAULT_BRANCH`
- `SKILL_ROOT`: the absolute path of the directory of this skill. Subagents use it to find its `scripts/`, `references/`, and `prompts/`.
- `RESOLVE_SCRIPT`: the absolute path to `scripts/resolve-file.sh` under `SKILL_ROOT`.
- `USER_RULES`: the resolved custom rules content from the rules loading step. If the step found no rules, use an empty string.
- The values for each phase: `FINDINGS_LIST`, `REVIEW_PHASE`, `DIFF_COMMAND`.

## Custom Rules Loading

Before you start the execution, use the Bash tool to run this command. The command finds the custom rules that the user supplies:

```bash
bash scripts/resolve-rules.sh planning-rules.md
```

If the output is not empty, keep it as the resolved custom rules content. When you replace `USER_RULES` in task prompts, put a label before the content. The label tells the subagent what the content is. Use "ADDITIONAL CUSTOM RULES:\n<content>" as the replacement value. If the output is empty, replace `USER_RULES` with an empty string. For the full documentation of the rules mechanism, refer to `references/custom-rules.md`.

## Process

### Step 1. Resolve plan file

If `$ARGUMENTS` contains a file path, use it. If not, list the `.md` files in the `plans_dir` userConfig directory (default: `docs/plans/`). Do not include `completed/`.
- If you find exactly one plan, use it automatically.
- If you find more than one plan, use AskUserQuestion to ask the user to select one.

Read the plan file. Count all Task sections (`### Task N:` or `### Iteration N:`) to know the scope.

Find the default branch: `bash scripts/detect-branch.sh`

Note: in `hg` repos, the result of detect-branch.sh depends on the convention of the repo:
- Modern-Mercurial repos expose the upstream default through `remote/<name>` refs. In these repos, the script returns `remote/<name>`. It examines `master`, `main`, and `trunk` in that order.
- Other repos use the traditional named-branch convention. In these repos, the script falls back to `default`.

The external-review prompt (`prompts/codex-review.md`) and the finalize prompt (`prompts/finalizer.md`) use git-specific commands. Upstream does not translate them for other VCS. Thus, an hg run skips both phases (refer to step 9 and step 11, which detect the VCS again locally). If users want hg-native review and finalize, they can override `.claude/exec-plan/prompts/codex-review.md` and `.claude/exec-plan/prompts/finalizer.md`. In the override, replace each `git rebase origin/DEFAULT_BRANCH` from the bundled template with the hg equivalent. For example:
- Use `hg rebase -d remote/master` when the repo exposes remote-tracking refs.
- Use `hg rebase -d default` when the repo uses the traditional named-branch convention.

### Step 2. Ask about worktree isolation

**hg skip**: Detect the VCS with `vcs=$(bash scripts/detect-vcs.sh)`. If `vcs` is `hg`, do not ask the worktree question, and continue in the current directory. The `EnterWorktree` tool is git-only (it wraps `git worktree add`), and upstream has no hg equivalent. If users want isolation in hg repos, they can use `hg share` manually before they start `/mkz-exec`.

First, find the current branch state. Run `git branch --show-current` and compare the result with the default branch that you found before (from `detect-branch.sh`). There are two cases:

**Case A — currently on the default branch (master/main/trunk).** Step 4 will create a new feature branch. Ask the user where to put it. Call the **AskUserQuestion** tool with this payload:

```json
{
  "questions": [{
    "question": "Where should the feature branch be created?",
    "header": "Branch location",
    "options": [
      {"label": "Worktree (isolated)", "description": "Create the feature branch in a new isolated git worktree (under .claude/worktrees/). Main working directory stays on the default branch."},
      {"label": "In-place", "description": "Create the feature branch in this working directory. Main directory switches to the feature branch for the duration of the run."}
    ],
    "multiSelect": false
  }]
}
```

**Case B — currently on a feature branch.** Step 4 will continue to use this branch. Ask the user if the run moves to an isolated worktree or stays here. Call the **AskUserQuestion** tool with this payload:

```json
{
  "questions": [{
    "question": "You're already on a feature branch. Run the plan here, or in an isolated worktree?",
    "header": "Isolation",
    "options": [
      {"label": "Stay here", "description": "Run the plan in this working directory, on the existing feature branch."},
      {"label": "Move to worktree", "description": "Copy this branch into a new isolated git worktree (under .claude/worktrees/). Main directory stays untouched."}
    ],
    "multiSelect": false
  }]
}
```

In BOTH cases: call the AskUserQuestion tool **now**. Do not write text first. Do not skip the question. Do not make an assumption. Auto mode does NOT remove the need for this question. The choice affects the working directory of the user, and the orchestrator cannot decide for the user.

**If the user selects "Worktree (isolated)" or "Move to worktree"** — you MUST NOT touch the main working directory at all. Do not create or check out a branch there, and do not put file changes there. This isolation is the full purpose of this mode. Set `worktree_mode = true` and do these steps:

1. Record the path and the current branch of the main tree. You use them later to make sure that the main tree did not change: `main_tree=$(git rev-parse --show-toplevel)` and `main_branch=$(git branch --show-current)`.
2. Get the feature branch name with NO git side effects: `name=$(bash scripts/create-branch.sh --print-name <plan-file-path>)`.
3. Use the `EnterWorktree` tool to create the isolated worktree. Give `<name>` as the worktree name. The tool creates `.claude/worktrees/<name>/` on a new branch `worktree-<name>`, which starts from the current HEAD. The tool also moves the session into the worktree. Record the absolute path of the worktree as `worktree_path`.
4. Remove the `worktree-` prefix so that the branch name is only `<name>`. This command operates only on the worktree: `git -C <worktree_path> branch -m <name>`.
5. **Thus, Step 4 (create-branch.sh) is SKIPPED** — the branch already exists in the worktree. If you run create-branch.sh here, it does `git checkout -b` in the main tree and breaks the isolation.
6. **Isolation guard**: make sure that the main tree did not change. `git -C "$main_tree" branch --show-current` MUST still be equal to `main_branch`. If it changed, STOP and report the isolation breach. Do not continue.
7. All subsequent steps run in the worktree: task execution, reviews, finalize, stats, and the plan move. When a step needs a branch name, use `<name>`. At completion, report `worktree_path` and `<name>` so that the user can review and merge.

**If the user selects "In-place" or "Stay here"** — set `worktree_mode = false` and continue normally. Step 4 creates the branch in this working directory.

### Step 3. Create task list

ALWAYS use TaskCreate to create tasks before you start any work. Create one task for each Task section of the plan, and also one task for each review phase:

For each `### Task N:` section in the plan:
- `TaskCreate(subject="Task N: <title>", description="<checkbox items>", activeForm="Executing task N...")`

Then add the review tasks:
- `TaskCreate(subject="Review phase 1: comprehensive", description="5 parallel review agents + fixer", activeForm="Running review phase 1...")`
- `TaskCreate(subject="Review phase 2: code smells", description="smells agent + fixer", activeForm="Running smells review...")`
- `TaskCreate(subject="Review phase 3: codex external", description="adversarial codex/claude review loop", activeForm="Running codex review...")`
- `TaskCreate(subject="Review phase 4: critical only", description="2 review agents + fixer", activeForm="Running review phase 4...")`
- `TaskCreate(subject="Finalize", description="rebase, clean up commits, verify", activeForm="Finalizing...")`
- `TaskCreate(subject="Stats summary", description="aggregate token/duration/git stats from session log", activeForm="Summarizing stats...")`

Update the tasks while you work:
- When you start a task: `TaskUpdate(taskId, status="in_progress")`
- When you complete a task: `TaskUpdate(taskId, status="completed")`

### Step 4. Create branch

**Skip this step fully when `worktree_mode` is true.** Step 2 already created the branch (`<name>`) in the isolated worktree. If you run this step, it does `git checkout -b` in the main working tree and breaks the isolation. Use `<name>` as the branch name and go to Step 5.

In in-place mode, this is **MANDATORY**: run the script below. Do NOT create the branch manually. The script removes the date prefix from the plan filename (e.g., `20260329-feature-name.md` → branch `feature-name`).

```
bash scripts/create-branch.sh <plan-file-path>
```

If the current branch is main/master, the script creates a feature branch. If the current branch is already a feature branch, the script stays on it. Record the branch name that the script outputs, and use it.

### Step 5. Initialize progress file

Initialize the progress file: `bash scripts/init-progress.sh /tmp/progress-<plan-name>.txt <plan-file-path> <branch-name>`. Get `<plan-name>` from the plan file stem (e.g., `fix-issues.md` → `progress-fix-issues`). The script creates the file with a header. Report the full path of the progress file to the user.

IMPORTANT: After initialization, always use `scripts/append-progress.sh` to write to the progress file. Never write to it directly.

### Step 6. Task loop

Do these steps again and again until no `[ ]` checkboxes remain in any Task section:

1. **Read the plan file again** (the subagent changes it in each iteration)
2. **Find the first Task section** (`### Task N:` or `### Iteration N:`) that still has `[ ]` checkboxes
3. **If you find no such section** — all tasks are complete. Go to step 7
4. **Announce the task to the user** — before you spawn the subagent, show a visible summary:
   - The task number and title (from the `### Task N:` header)
   - All `[ ]` checkbox items in that task section
   - Example output:
     ```
     --- Task 1: Fix error handling ---
     - [ ] Handle the error from os.ReadFile
     - [ ] Either log and exit or handle gracefully
     ```
5. **Spawn a subagent** with the Agent tool and these parameters:
   - `mode: "bypassPermissions"`
   - `subagent_type: "general-purpose"`
   - The task prompt from `prompts/task.md`. Replace all placeholders as the Placeholder Substitution section above tells you (this includes `USER_RULES`).
6. **After the subagent returns**, read the plan file again. Find out if the checkboxes of that task are now `[x]`.
   - If yes — the task is successful. Continue the loop.
   - If no — **retry** the same task with a fresh subagent. Do this up to `task_retries` times (userConfig, default: 1). If all retries fail, stop and report the failure to the user.
7. **Report to user**: "Task N completed" (one line). The task subagent writes the details to the progress file.

CRITICAL: Spawn exactly ONE task subagent per iteration, and WAIT for it to return before you start the next one. NEVER batch-spawn more than one task subagent in a single message. Plan tasks have an order and depend on each other: later tasks use the files that earlier tasks create. Also, all task subagents edit the same plan-file checkboxes and source files that overlap. Thus, parallel task subagents corrupt the plan and the working tree. The "launch in a single message for parallel execution" instruction applies ONLY to the review phases (steps 7 and 10), never to this task loop.

CRITICAL: Do NOT stop the loop because of the text that a subagent returns. The ONLY condition to stop is this: no `[ ]` checkboxes remain in any Task section (`### Task N:` or `### Iteration N:`). Always read the plan file again to find out.

CRITICAL: You are the ORCHESTRATOR. Never read code, debug errors, examine diagnostics, or fix issues yourself. A subagent can leave problems (compiler errors, test failures, lint issues). If this occurs, retry with a fresh subagent, and put the error details in the prompt so that it can fix them. All code work occurs in subagents, not in the orchestrator.

Safety limit for the maximum number of iterations: 50. If the loop reaches this limit, stop and report to the user.

### Step 7. Review phase 1 — comprehensive then critical re-check

After all tasks are complete, do a comprehensive code review in iteration 1. In the subsequent iterations, do only critical-only re-checks. These re-checks verify the work of the fixer, and they do not do the full heavy sweep again.

Report to user: "--- Review phase 1: comprehensive ---"

Do this loop up to `review_iterations` times (userConfig, default: 5). Record the current iteration number:

1. **Read review.md as a playbook (NOT as a subagent prompt)** — resolve `prompts/review.md` through the override chain, and read it in this main session. It tells YOU (the orchestrator) which specialist agents to fan out for the current `REVIEW_PHASE`. In the resolved content, replace `DEFAULT_BRANCH`, `PLAN_FILE_PATH`, `PROGRESS_FILE_PATH`, `SKILL_ROOT`, and `REVIEW_PHASE`. Then follow the playbook FROM THIS SESSION: launch the specified Agent tool calls in a single message for parallel execution. Subagents do not have access to the Agent tool, thus the fanout MUST start from the main orchestrator.
   - **Iteration 1**: set `REVIEW_PHASE` to `comprehensive`. As the playbook tells you, launch 5 parallel review agents (quality, implementation, testing, simplification, documentation).
   - **Iteration 2 and later**: set `REVIEW_PHASE` to `critical`. As the playbook tells you, launch 2 parallel review agents (quality, implementation) that look only at critical/major issues. Before this iteration, report to user: "--- Review phase 1: critical re-check (iteration N) ---"

2. **Collect findings** — collect the findings from ALL launched review agents. Give the COMPLETE output (not a summary) to the fixer. Do NOT summarize, filter, or dismiss any findings. ALL findings are actionable. Report to the user with a short list of findings. Write to the progress file:
   `bash scripts/append-progress.sh <progress-file> "review phase 1: findings"`
   Then pipe: `echo "<findings>" | bash scripts/append-progress.sh <progress-file>`

3. **If ALL agents reported zero issues** → report "Review phase 1: clean" and continue to the next phase.

4. **Spawn a fixer agent** — resolve `prompts/fixer.md` through the override chain. Launch it with `mode: "bypassPermissions"`, `subagent_type: "general-purpose"`. Give the FULL unedited review output as FINDINGS_LIST. The fixer decides which findings are real, not you.

5. **After the fixer returns** → show the "FIXES:" section to the user. Report "Review phase 1: iteration N fixes applied". Then examine the tree for uncommitted changes:
   - Detect the VCS with `vcs=$(bash scripts/detect-vcs.sh)`.
   - Run `git status --porcelain` for `git`, or `hg status` for `hg`.
   - If the output is not empty, show all reported paths. Warn that the committed branch diff that the next review uses does not include these uncommitted changes.

   This check only reports. Do not retry, abort, or commit the leftover changes because of this check. Go back to step 1.

If the loop reaches `review_iterations` and issues are still found, report "Review phase 1: max iterations reached, moving on" and continue.

### Step 8. Review phase 2 — code smells

Report to user: "--- Review phase 2: code smells analysis ---"

Do this one time (no loop):

1. **Spawn a smells agent** — resolve `agents/smells.txt` through the override chain. Launch one Agent tool call with `mode: "bypassPermissions"`, `subagent_type: "general-purpose"`, and the resolved agent prompt.

2. **Collect findings** — after the agent returns, report to the user with a compact list of findings (one line for each finding). Write the findings to the progress file:
   `bash scripts/append-progress.sh <progress-file> "review phase 2: findings"`
   Then pipe the findings: `echo "<findings>" | bash scripts/append-progress.sh <progress-file>`

3. **If no issues are found** → report "Smells analysis: clean" and continue to the next phase.

4. **Spawn a fixer agent** — resolve `prompts/fixer.md` through the override chain. Launch it with `mode: "bypassPermissions"`, `subagent_type: "general-purpose"`. Give the FULL smells output as FINDINGS_LIST.

5. **After the fixer returns** → report the fixes to the user. Then examine the tree for uncommitted changes:
   - Detect the VCS with `vcs=$(bash scripts/detect-vcs.sh)`.
   - Run `git status --porcelain` for `git`, or `hg status` for `hg`.
   - If the output is not empty, show all reported paths. Warn that the committed branch diff that the next review uses does not include these uncommitted changes.

   This check only reports. Do not retry, abort, or commit the leftover changes because of this check. Continue to the next phase.

### Step 9. Review phase 3 — external review

**hg skip**: Detect the VCS with `vcs=$(bash scripts/detect-vcs.sh)`. If `vcs` is `hg`, skip this full step. Report to user: "hg detected — skipping external review (git-only). Override `prompts/codex-review.md` via `.claude/exec-plan/` to enable hg-native review." Go directly to step 10.

Report to user: "--- Review phase 3: external review ---"

Adversarial loop: the external reviewer reviews the code, the fixer evaluates and fixes, and then the reviewer reviews again. If an iteration gives no `CRITICAL` or `MAJOR` findings, the loop stops early. The fixer still fixes the findings of a minor-only iteration, but no further round trip occurs. The subsequent phases (smells, critical-only) are the final safety net.

All invocations go through `run-external-review.sh`. Its first argument is the `EXTERNAL_REVIEW_CMD` environment variable (empty if it is not set), and its second argument is the prompt. If the first argument is empty, the script falls back to codex. Do NOT call `run-codex.sh` directly, because it cannot use `EXTERNAL_REVIEW_CMD`.

Older `codex-review.md` overrides can have launcher or availability instructions before `## Prompt`. Ignore those operational lines. Step 9 alone controls the reviewer invocation and the skip/failure handling.

An exit 127 means that no external tool is available only if the `.err` file from item 2 also has the `run-external-review:` marker. In that case, report `External review: skipped — <that marker line>`, and quote the reason verbatim. The reason tells if a configured command is missing from `PATH`, or if codex is missing and no command is set. Then continue to step 10. If an exit 127 does not have that marker, it came from the reviewer itself and is a reviewer failure, not a skip. Usually, the cause is a wrapper script whose own inner tool is missing.

Any other non-zero exit is also a reviewer failure, not a clean review. Report `External review: reviewer failed (exit <code>) — <last line of the .err file>` and continue to step 10. An exit 0 with empty stdout is also a reviewer failure. Report `External review: reviewer failed (no output)`, and add the last line of the `.err` file if it has one. Never treat empty output as "no findings". If you do, the severity scan in item 4 finds nothing, and the phase reports success although no review ran.

Judge the findings and the clean marker only on stdout. Codex echoes the full prompt on stderr, and that prompt includes the severity definitions. Thus, a scan of stderr reads each clean review as blocking findings. A reviewer can also put its only output on stderr, with no findings and no `NO ISSUES FOUND` marker on stdout. This is also a reviewer failure.

Do this loop up to `external_review_iterations` times (userConfig, default: 10):

1. **Resolve the review prompt** — read `prompts/codex-review.md` through the override chain. Replace `DIFF_COMMAND` as the result of `vcs=$(bash scripts/detect-vcs.sh)` tells you:
   - For `git`, all iterations use `git diff DEFAULT_BRANCH...HEAD`.
   - For `hg`, all iterations use `hg diff -r 'ancestor(., DEFAULT_BRANCH)'`.

   Fixers commit their changes, thus later reviews must include the committed branch diff. Also replace these placeholders:
   - `PLAN_FILE_PATH`, so that the reviewer can read the plan for intent.
   - `PROGRESS_FILE_PATH`, so that the reviewer can read prior review iterations and fixer responses. With this information, the reviewer does not report fixed issues again.

2. **Run the external reviewer** — do these steps:
   - First, use the Write tool to write the resolved prompt to `/tmp/external-review-<plan-name>.txt`. Use the same `<plan-name>` as the progress file, and overwrite the file in each iteration.
   - Then run `bash scripts/run-external-review.sh "${EXTERNAL_REVIEW_CMD:-}" "$(cat /tmp/external-review-<plan-name>.txt)" 2>/tmp/external-review-<plan-name>.err` with `run_in_background: true`. Thus, the task output contains only the stdout of the reviewer.

   Do NOT paste the prompt text inline. The prompt contains backticks and can contain `$` (the bundled prompt asks for findings in the format `` `SEVERITY: file:line - description` ``). The shell runs these as command substitutions before the reviewer sees the prompt. For the same reason, write the file with the Write tool. `echo "…" >` or a heredoc with an unquoted delimiter expands the backticks and `$` when it writes the file. Then the file that the reviewer reads already has no format instruction.

   You get a notification when the run is done — do NOT poll or sleep.

   Keep the double quotes around the first argument. They keep a command with flags as one word.

3. **Check the output** — the `NO ISSUES FOUND` marker counts as clean only when the severity scan of item 4 is also empty. Thus, do that scan first. Then apply these rules:
   - If the marker is present and the scan finds no `CRITICAL` or `MAJOR`, the phase is done. Continue to step 10.
   - The marker is the only clean result, because the contract makes it mandatory. Never infer "clean" from output that does not have the marker.
   - The marker alone also does not make a review clean. A reviewer can echo the phrase and still report a blocking finding. Treat this output like all other finding output: the findings win.
   - Non-empty output without the marker must have at least one `CRITICAL`, `MAJOR` or `MINOR` tag somewhere in stdout. A tag makes the output a review and not a message.
   - Output with no marker and no tag is a reviewer failure. Report `External review: reviewer failed (no findings and no clean marker)`, quote the first output line of the reviewer, and continue to step 10.

   This check applies to the full output, not to each line. Do not require a tag on each line. If you do, wrapped descriptions and blank separators cause a real review to fail. Output that passes this gate goes to item 4 for severity classification.

4. **Classify severity** — scan the stdout of the reviewer for `CRITICAL` or `MAJOR` markers (case-insensitive whole-word match). If one of them is present, set `has_blocking = true`. If not, set `has_blocking = false`. Treat findings without an explicit severity tag as MINOR. In that case, `has_blocking` stays false.

   This default applies to untagged lines that are adjacent to at least one tagged line. Item 3 already rejected output that has no tag at all. Thus, this default can never make an untagged non-review look like minor findings.

5. **Report findings to user** — show a compact list (one line for each finding).

6. **Spawn a fixer agent** — do this as in the other review phases, with `description: "Fixer - external review"`. With this description, the stats phase can put this run in the review phase 3 group. Resolve `prompts/fixer.md`, and give the stdout of the reviewer as FINDINGS_LIST. The fixer verifies, fixes, commits, and reports FIXES.

7. **Report fixer results to user** - show the FIXES section. Write to the progress file. Then examine the tree for uncommitted changes:
   - Detect the VCS with `vcs=$(bash scripts/detect-vcs.sh)`.
   - Run `git status --porcelain` for `git`, or `hg status` for `hg`.
   - If the output is not empty, show all reported paths. Warn that the committed branch diff that the next review uses does not include these uncommitted changes.

   This check only reports. Do not retry, abort, or commit the leftover changes because of this check.

8. **Decide whether to loop**:
   - If `has_blocking` is false → report "External review: only minor findings — fixes applied, stopping loop" and continue to step 10.
   - If not → go back to step 1.

If the loop reaches `external_review_iterations` and critical/major issues are still found, report "External review: max iterations reached, moving on" and continue.

### Step 10. Review phase 4 — critical only

Report to user: "--- Review phase 4: critical/major only (single pass) ---"

This step has the same structure as step 7, but `REVIEW_PHASE` is `critical`. Resolve `prompts/review.md` and follow its playbook FROM THIS MAIN SESSION. Launch 2 parallel review agents (quality, implementation) that look only at critical/major issues. Subagents do not have access to the Agent tool, thus the fanout MUST start from the main orchestrator. Use the same fixer flow: give the findings to the fixer, and show FIXES to the user.

### Step 11. Finalize

**hg skip**: Detect the VCS with `vcs=$(bash scripts/detect-vcs.sh)`. If `vcs` is `hg`, skip this full step. Report to user: "hg detected — skipping finalize (git-only). Override `prompts/finalizer.md` via `.claude/exec-plan/` to enable hg-native finalize." Go directly to step 12.

For the override, note that `DEFAULT_BRANCH` gets the value that detect-branch.sh returned:
- `remote/master` (or `remote/main`/`remote/trunk`) in modern-Mercurial repos that expose remote-tracking refs.
- `default` in repos that use the traditional named-branch convention.

Thus, in the override, replace each `git rebase origin/DEFAULT_BRANCH` from the bundled template with the hg equivalent (e.g. `hg rebase -d remote/master`, or `hg rebase -d default` in the named-branch case).

Examine the `finalize_enabled` userConfig (default: true). If it is false, skip this step.

After all reviews pass, rebase and clean up the commits.

Report to user: "--- Finalize: rebase and clean up commits ---"

Spawn one Agent tool call with `mode: "bypassPermissions"`, `subagent_type: "general-purpose"`, and the prompt from `prompts/finalizer.md`. Replace `DEFAULT_BRANCH`, `PLAN_FILE_PATH`, and `PROGRESS_FILE_PATH`.

This step is best-effort. If the rebase fails, report the issue, but do not block completion.

### Step 12. Stats summary

After finalize (or after step 11 was skipped on hg or because it is disabled), spawn one Agent tool call with `mode: "bypassPermissions"`, `subagent_type: "general-purpose"`, and the prompt from `prompts/stats.md`. In the resolved content, replace `DEFAULT_BRANCH` and `PROGRESS_FILE_PATH`.

The stats agent does these steps:
- It reads the main log and the subagent logs of this session from `~/.claude/projects/<cwd-encoded>/`.
- It aggregates the token, duration, and tool-use counts for each phase.
- It runs `git diff --shortstat DEFAULT_BRANCH...HEAD` for the branch churn.
- It returns a compact markdown report.

Show the full markdown output of the stats agent to the user verbatim. Do NOT summarize it more, because the agent already makes a tight summary.

This step is best-effort. If the stats agent fails, or if you cannot resolve the session log path, report the failure, but do not block completion.

### Step 13. Completion

When the stats summary is done (or skipped because of a failure):
- **Report autonomous decisions and deviations to the user.** No human was available to answer questions during the run. Thus, the subagents decided judgment calls themselves and logged them. Collect all such entries from the progress file with `grep -E '^(\[[^]]*\] )?\[(decision|deviation)\]' <progress-file>`. Show them in a dedicated section with the title **"Decisions made autonomously / Deviations from the plan"**. Use one bullet for each entry, with its stated reason, so that the user learns each question that the run answered itself and why. If there are no entries, state "no autonomous decisions or deviations were logged."

  Do this step also when finalize did not run. Finalize is skipped on hg or when it is disabled, thus this step is the guaranteed place where the user always gets the report.
- Write the completion to the progress file: `bash scripts/append-progress.sh <progress-file> "completed"`
- Move the finished plan into its `completed/` subdirectory and commit it (best-effort): `bash scripts/move-plan.sh <plan-file-path>`. The script is a no-op when the plan is already under `completed/` or is missing. It sets the target as a `completed/` sibling of the plan directory, so it respects a custom `plans_dir` and worktrees. It commits the move in a VCS-aware way (git/hg). Do NOT push. If the script exits non-zero, report the failure, but do not block completion.
- Report the final line "All N tasks completed, reviews passed, branch finalized". Append ", plan moved to completed/" ONLY when move-plan.sh actually moved the file (it printed `moved plan to ...`). Do not add the suffix when the move was a no-op (already under `completed/` or missing) or when the script exited non-zero.

## Key rules

- Each subagent gets a fresh context. It has no accumulated state from previous tasks.
- The parent session records only these items: task number, success/failure, retry count.
- The plan file is the single source of truth for progress. Always read it again.
- Do not use signals. Use only the checkboxes in the plan for task progress.
- Keep the progress file (`/tmp/progress-<plan-name>.txt`) up to date. For the format and the times to write, refer to `prompts/progress-file.md`.
- Do not change the plan file yourself during the task, review, and finalize phases. Only subagents change it. The only exception is the terminal move in step 13 (after all phases finish), which the orchestrator does with `move-plan.sh`.
- Do not implement or fix code yourself. Only subagents implement and fix.
- If a subagent fails or leaves broken code, run the loop again. Do NOT examine or fix it yourself.
- NEVER dismiss findings as "pre-existing", "not from changes", or "architectural". ALL findings are actionable.
- NEVER summarize or filter agent findings. Give the full output to the fixer agent verbatim.
- You MUST resolve all prompt and agent files through the three-layer override chain before you use them.
- All `subagent_type` values must be `general-purpose`. The agent files supply the specialized prompt.
- After you read a prompt file, replace all placeholders before you give it to the subagent (refer to Placeholder Substitution).
- Subagents run with NO human available. They must NEVER ask the user a question (no AskUserQuestion, no pause for input). They decide the judgment calls that the plan does not settle from the lint rules of the project, CLAUDE.md, and the code conventions. They log each decision as a `[decision]`/`[deviation]` line for the completion report.
- In worktree mode (`worktree_mode = true`), the main working directory never changes. No branch is created or checked out there, and no changes go there. All git operations run in the worktree, and Step 4's create-branch.sh is skipped.
