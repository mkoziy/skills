# Custom Rules for Planning

Custom rules add project-specific or personal conventions to the planning workflow (mkz-make, mkz-exec, and the auto-review subagent of mkz-make). Rules are free-form markdown. The skill loads them when you invoke it. The skill applies them as additional instructions together with its built-in behavior.

## File Locations

There are two levels. The skill checks them in this order. The first file that it finds wins, and the skill never merges the two files:

1. **Project-level**: `.claude/planning-rules.md` in the current working directory
2. **User-level**: `$CLAUDE_PLUGIN_DATA/planning-rules.md` — this level is available only when this skill is installed through a Claude Code plugin marketplace. The variable is not set when the skill is installed standalone (e.g. via `npx skills add`). In that case, only the project level applies.

When both files exist and are not empty, the skill uses only the project-level file. The skill treats an empty file as a missing file and goes to the next level.

## Resolution

At startup, each skill uses Bash to run `scripts/resolve-rules.sh planning-rules.md`. If the `$CLAUDE_PLUGIN_DATA` env var is set, the script uses it for the user-level tier. If it is not set, the script goes directly to the project level / empty output. The script writes the first file that it finds (project, then user). If neither file exists, the output is empty.

## Managing Rules

To manage rules, ask `mkz-make` for one of these operations:

- **show rules** — shows the current rules and the level that they came from
- **add/update project rules** — writes to `.claude/planning-rules.md`
- **add/update user rules** — writes to `$CLAUDE_PLUGIN_DATA/planning-rules.md` (requires a plugin marketplace install)
- **clear project rules** — deletes `.claude/planning-rules.md`
- **clear user rules** — deletes `$CLAUDE_PLUGIN_DATA/planning-rules.md` (requires a plugin marketplace install)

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

- **mkz-make**: rules change the plan structure, the testing approach, the naming conventions, and the task granularity
- **the auto-review step of mkz-make**: rules become additional review criteria for convention adherence
- **mkz-exec**: rules go to the task subagents through the `USER_RULES` placeholder in the task prompts

Rules add to the built-in instructions. They never replace them.
