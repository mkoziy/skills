# Custom Rules for Brainstorm

With custom rules, you can add project-specific or personal conventions to the brainstorm workflow. Rules are free-form markdown. The skill loads them when it starts, and applies them as additional instructions together with its built-in behavior.

## File Locations

There are two levels. The skill checks them in this order (the first file found is used; the files are never merged):

1. **Project-level**: `.claude/brainstorm-rules.md` in the current working directory
2. **User-level**: `$CLAUDE_PLUGIN_DATA/brainstorm-rules.md` (persistent storage for each plugin)

When both files exist and are not empty, the skill uses only the project-level file. The skill treats an empty file as absent and goes to the next level.

## Resolution

When the skill starts, it uses Bash to run `resolve-rules.sh brainstorm-rules.md <data-dir>`. `<data-dir>` is the path of the plugin data directory, which the skill content gives (by text substitution of `${CLAUDE_PLUGIN_DATA}`). If there is no argument, the script uses the `$CLAUDE_PLUGIN_DATA` env var. The script outputs the first file found (project, then user). If neither file exists, the output is empty.

## Managing Rules

Ask the mkz-brainstorm skill to manage the rules:

- **show rules** — shows the current rules and the level from which they came
- **add/update project rules** — writes to `.claude/brainstorm-rules.md`
- **add/update user rules** — writes to `$CLAUDE_PLUGIN_DATA/brainstorm-rules.md`
- **clear project rules** — deletes `.claude/brainstorm-rules.md`
- **clear user rules** — deletes `$CLAUDE_PLUGIN_DATA/brainstorm-rules.md`

## Example Content

```markdown
## design preferences
- prefer simple solutions over clever abstractions
- always consider backward compatibility
- propose at most 3 approaches

## technology constraints
- backend must be Go with standard library where possible
- frontend uses HTMX, avoid JavaScript frameworks
- database is SQLite via sqlx

## naming conventions
- use camelCase for variables
- use PascalCase for exported types
```

## How Rules Apply

Rules affect design preferences, naming conventions, technology choices, and other aspects of the brainstorm dialogue. They add to the built-in instructions — they never replace them.
