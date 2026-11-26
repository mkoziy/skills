# Progress file

The parent keeps a progress file at `/tmp/progress-<plan-name>.txt`. The name comes from the plan file stem (e.g., `fix-issues.md` → `/tmp/progress-fix-issues.txt`). This file collects the context from all phases, so that review agents and the fixer can see what occurred before them.

## When to write

At these points, the parent uses `append-progress.sh` to append to the progress file. Do not use `cat >>` or direct writes. Always append through the script:

**At start:**
```
# progress
Plan: <plan-file-path>
Branch: <branch-name>
Started: <timestamp>
---
```

**After each task completes:**
```
[task] Task N: <title> — completed
```

**After each task fails:**
```
[task] Task N: <title> — FAILED (retry N)
```

**Before review phase:**
```
--- review phase N: <type> ---
```

**After review agents return (before fixer):**
```
[review] iteration N findings:
<full agent output pasted here>
```

**After fixer completes:**
```
[fixer] iteration N: <fixer's report of what was fixed/discarded>
```

**Each time a subagent makes an autonomous judgment call or deviates from the plan** (the task and fixer subagents write these lines directly, one line for each entry, because no human is available to ask):
```
[decision] task N: <what was decided> — <why: lint rule / plan intent / convention>
[deviation] task N: <how the result differs from the plan> — <why>
```
At completion, the orchestrator greps these markers and reports them to the user (refer to the completion step of the exec SKILL). Thus, the user learns each question that the run answered itself and why. The completion collector matches a marker only at the start of a line, optionally after the timestamp prefix that `append-progress.sh` adds. Thus, the collector does not include markers that are quoted in review findings or fixer reports.

**At completion:**
```
---
Completed: <timestamp>
```

## How to pass it

- Give the progress file path to the fixer agent prompt. Put it after the plan file reference
- Review agents do NOT need the progress file (they look at the repository state)
- The fixer uses it to understand what the previous iterations found and fixed
