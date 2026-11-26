# Custom Rules for mkz-exec

Custom rules let you add project-specific or personal conventions to the exec workflow. Rules are free-form markdown. The skill loads them when it starts, and applies them as additional instructions together with its built-in behavior.

## File Locations

There are two levels. The skill examines them in this order (the first file found wins, and the files are never merged):

1. **Project-level**: `.claude/planning-rules.md` in the current working directory
2. **User-level**: `$CLAUDE_PLUGIN_DATA/planning-rules.md` — this level is available only when you install this skill through a Claude Code plugin marketplace. A standalone installation (e.g. via `npx skills add`) does not set it. In that case, only the project level applies

When both files exist and are not empty, the skill uses only the project-level file. The skill treats an empty file as absent and goes to the next level.

## Resolution

At startup, `mkz-exec` uses Bash to run `scripts/resolve-rules.sh planning-rules.md`. If the `$CLAUDE_PLUGIN_DATA` env var is set, the script uses it for the user-level tier. If it is not set, the script uses only the project level, or gives empty output. The script outputs the first file that it finds (project, then user). If neither file exists, the output is empty.

## Managing Rules

To manage rules, give one of these requests to mkz-exec:

- **show rules** — shows the current rules and the level that they came from
- **add/update project rules** — writes to `.claude/planning-rules.md`
- **add/update user rules** — writes to `$CLAUDE_PLUGIN_DATA/planning-rules.md` (this requires a plugin marketplace installation)
- **clear project rules** — deletes `.claude/planning-rules.md`
- **clear user rules** — deletes `$CLAUDE_PLUGIN_DATA/planning-rules.md` (this requires a plugin marketplace installation)

## Example Content

```markdown
## testing conventions
- use table-driven tests with testify
- mock external dependencies with moq
- aim for 80% coverage minimum

## naming
- use camelCase for local variables
- keep function names under 30 characters

## plan structure preferences
- max 5 checkboxes per task
- always include rollback steps for migrations
```

## How Rules Apply

- **mkz-exec**: the rules go to the task subagents through the `USER_RULES` placeholder in task prompts

Rules add to the built-in instructions. They never replace them.
