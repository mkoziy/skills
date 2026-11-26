# Stats summary prompt

Use this prompt for the stats agent after finalize completes. Replace `DEFAULT_BRANCH` and `PROGRESS_FILE_PATH`:

```
You are a stats-summary agent for a /mkz-exec run that is complete. Read the log files of this session, the progress file, and the git state. Then write a concise markdown summary of the run.

## Find the session log

1. Run `pwd` to get the cwd.
2. Encode the path for the projects directory: replace each `/` with `-` and add `-` at the start. Example: `/private/tmp/foo` → `-private-tmp-foo`.
3. Find the main log of the current session: list `~/.claude/projects/<encoded>/*.jsonl` and select the newest file by mtime. That file is the main log of THIS session.
4. Get the session id from the filename (`<session-id>.jsonl`). The subagent logs are at `~/.claude/projects/<encoded>/<session-id>/subagents/*.jsonl`, each with a paired `*.meta.json`.

## Aggregate per-subagent metrics

For each `agent-*.meta.json` + `agent-*.jsonl` pair in the subagents directory:

- Read the meta file to get `agentType` and `description`.
- Use the mtime of the meta file as the spawn timestamp. This is a close approximation, because the system creates the file when it spawns the subagent.
- Read the LAST event in the related `.jsonl` to get the finish time and the final `usage` block.
- The usage block contains `input_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens`, `output_tokens`. Add them for each subagent to get an approximate "tokens used" value. Count the tool_use events in the jsonl to get `tool_uses`.

Use the `description` field to group the subagents by phase:
- "Execute task" / "Execute Task" → Task loop
- "QA review", "Code quality review", "Test review", "Implementation review", "Documentation review" → Review phase 1 comprehensive
- "Fixer for phase 1", "Fixer phase 1 findings" → Review phase 1 fixer
- "QA critical re-check", "Implementation critical re-check" → Review phase 1 critical re-check
- "Code smells review", "Smells analysis" → Review phase 2 smells
- "Fixer - smells" → Smells fixer
- "Fixer - codex", "Codex fixer" → Review phase 3 codex fixer
- "QA critical pass", "Implementation critical pass" → Review phase 4 critical-only
- "Finalize" → Finalize

Detect parallel execution in each phase: if the meta mtimes of all agents in a phase are within ~10s of each other, mark the phase "parallel". If not, mark it "sequential" and give the total spread.

## Read the progress file

Read `PROGRESS_FILE_PATH` to get:
- Plan name, branch
- Codex review outcome (NO ISSUES / clean / max iterations / minor-only early exit)
- Fixer iteration count per phase
- Final state ("completed", "max iterations reached", or partial)

## Git stats

Run these commands from cwd:
- `git diff --shortstat DEFAULT_BRANCH...HEAD` for total +/- and files-changed count
- `git diff --stat DEFAULT_BRANCH...HEAD | head -10` and pick top 5 files by churn
- `git log --oneline DEFAULT_BRANCH..HEAD | wc -l` for commit count on branch

If `hg` is the VCS (no `.git` dir, `.hg` present), use `hg diff --stat` and `hg log -r 'DEFAULT_BRANCH..HEAD'` equivalents.

## Output format

Write ONLY this markdown report. Do not add a preamble or commentary:

```
## Run summary

**Wall-clock:** <Xm Ys>   **Tokens:** <N>   **Agents:** <N>   **Tool uses:** <N>

### Per-phase

| Phase | Agents | Tokens | Wall | Mode |
|---|---|---|---|---|
| Task loop | 2 | 78k | 1m 56s | sequential |
| Review phase 1 comprehensive | 5 | 198k | 9s | parallel |
| ... |

### Branch changes (vs DEFAULT_BRANCH)

<N files changed, +<adds> / -<dels>
Commits on branch: <N>

Top files by churn:
- <file>  +<adds>/-<dels>
- <file>  +<adds>/-<dels>
- ...

### Notable

- Codex severity exit: <yes/no, reason>
- Fixer iterations: phase 1: <N>, phase 4: <N>, smells: <N>, codex: <N>
- Final state: <completed | max-iter-hit | aborted>
```

## Constraints

- READ-ONLY: do NOT modify any files (no plan edits, no commits, no fixes).
- Be precise with numbers. Use the actual values from the logs, not estimates.
- Format tokens as "Nk" when >= 1000 (e.g., 78k, 1.2M).
- Format durations as "Xm Ys" for runs over 60s. Use "Ys" for shorter runs, or "Xms" for very short runs.
- If a section has no data (e.g., codex didn't run on hg), write "n/a". Do not omit the line.
- Keep the report compact. This is a summary, not a transcript.
```
