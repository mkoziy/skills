---
name: mkz-git-review
description: Interactive git diff annotation review. It makes a cleaned-up diff, opens it in an editor for user annotations, and fixes the feedback in a loop. Activates on "git review", "review changes", "review my changes", "annotate changes", "interactive review".
allowed-tools: Bash, Read, Edit, Write, Grep, Glob
disable-model-invocation: true
---

# Git Review

Interactive code review with annotations in editor overlays.

The script paths below (`scripts/...`) are relative to the directory of this skill, not to the working directory of the shell. Before you run a script, resolve its path against the directory that you read this SKILL.md from.

## Activation Triggers

- "git review", "review changes", "review my changes"
- "annotate changes", "interactive review"
- "review diff", "annotate diff"

## How It Works

1. The script makes a cleaned-up diff file (friendly headers, no technical noise).
2. The script opens the file in `$EDITOR` through an agterm overlay, tmux popup, kitty overlay, or wezterm split-pane.
3. The user adds annotations (comments, change requests) directly in the file.
4. The script returns the user's annotations as a git diff.
5. Claude reads the annotations and fixes the code in the real repo.
6. The script makes a new diff (that shows the fixes) and opens it again.
7. The loop continues until the user closes the editor without changes.

## Workflow

### Step 1: Run the script

```bash
scripts/git-review.py [base_ref]
```

- No arguments: the script auto-detects uncommitted changes, or diffs the branch against the default branch.
- With an argument: the script diffs against the specified ref (branch, tag, commit, `HEAD~3`).

### Step 2: Process annotations

If the script gives output (stdout), the user made annotations. The output is a
git diff that shows what the user added/changed in the review file.

Read the diff carefully:
- **Added lines (+)**: the user's annotations, comments, or change requests
- **Removed lines (-)**: the user wants you to remove or change something
- **Modified lines (- then +)**: the user replaced text to show the necessary change

Each annotation has context. The `===` file headers and the diff content around it
show which file and code area the annotation refers to.

### Step 3: Plan changes

Enter plan mode (EnterPlanMode) to analyze the annotations and design the fix approach:
- list each annotation and the file/code area that it refers to
- describe the planned changes for each annotation
- get user approval before you change any code

### Step 4: Address annotations

After the user approves the plan, fix the actual source code in the real repository.
Each annotation is an instruction. Treat it as a code review comment that you must fix.

### Step 5: Loop

After you fix the code, run the script again. It makes a new diff that shows
the fixes and opens the editor. The user can:
- Add more annotations → go back to step 2 (plan + fix again)
- Close without changes → the review is complete (no stdout output)

### Step 6: Done

When the script gives no output, the review is complete. Tell the user.

## Script Arguments

| Argument | Description |
|----------|-------------|
| (none) | auto-detect: uncommitted changes if present, otherwise branch vs default branch |
| `<ref>` | diff against specific ref: `master`, `main`, `HEAD~5`, `v1.2.0`, etc. |
| `--clean` | remove the review tracking repo from /tmp |
| `--test` | run embedded unit tests |

## Example Session

```
User: "review my changes"
→ run: git-review.py
→ editor opens with cleaned diff
→ user adds "this should validate input" next to a handler
→ user closes editor
→ stdout shows the annotation
→ enter plan mode: "annotation requests input validation in handler.go, plan: add validate() call"
→ user approves plan
→ Claude adds input validation to the handler
→ run: git-review.py (again)
→ editor opens with updated diff (validation now visible)
→ user closes without changes
→ no stdout → review complete
→ "review complete, all annotations addressed"
```

## Requirements

- agterm, tmux, kitty, or wezterm terminal (for editor overlay)
- `$EDITOR` set (defaults to vi)
- git
- agterm users: `agtermctl` must be on PATH (it comes with agterm). No extra config is necessary. Pane-scoped overlays need agterm 0.20.0+.
- kitty users: kitty.conf must have `allow_remote_control yes` and `listen_on unix:/tmp/kitty-$KITTY_PID`
