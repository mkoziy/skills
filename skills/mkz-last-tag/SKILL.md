---
name: mkz-last-tag
description: Show the commits since the last tag in a formatted table. Use when the user asks "what changed since last release", "commits since last tag", "last-tag", "what's new", or wants to see recent changes that are not released.
allowed-tools: Bash, AskUserQuestion
disable-model-invocation: true
---

# Last Tag - Commits Since Last Release

Show the commits since the last tag in a formatted table. Optionally, show details.

## Activation Triggers

- "last tag", "last-tag", "since last tag"
- "what changed since last release"
- "commits since last tag"
- "what's new", "unreleased changes"

## Workflow

**Important**: Do not use `$()` command substitution in the Bash tool. Use sequential steps.

1. Fetch the tags from the remote and get the last tag:
```bash
git fetch origin --tags
```
Then get the last tag:
```bash
git describe --tags --abbrev=0
```
Keep this value (e.g., `v1.2.3`) for the subsequent commands.

2. Get the commits since that tag in the format `date|author|hash|subject`. Replace TAG with the actual value:
```bash
git log TAG..HEAD --format="%ad|%an|%h|%s" --date=short
```

3. Find out if all commits have the same author. Extract the unique authors from the step 2 output.
If only one unique author name is in all rows, there is a single author.

4. Format the output:

**If single author** (count = 1):
```
Last tag: v1.2.3
Author: John Doe

| Date       | Commit  | Description                    |
|------------|---------|--------------------------------|
| 2025-12-20 | abc1234 | fix: resolve null pointer      |
| 2025-12-19 | def5678 | feat: add user authentication  |
```

**If multiple authors** (count > 1):
```
Last tag: v1.2.3

| Date       | Author   | Commit  | Description                    |
|------------|----------|---------|--------------------------------|
| 2025-12-20 | John Doe | abc1234 | fix: resolve null pointer      |
| 2025-12-19 | Jane Doe | def5678 | feat: add user authentication  |
```

**If no tag exists**:
```
No tags found in repository
```

**If no commits since tag**:
```
Last tag: v1.2.3
No commits since this tag
```

## Interactive Details

After you show the table, use AskUserQuestion:

```
question: "Show commit details?"
header: "Details"
options:
  - label: "All commits"
    description: "Show full details for each commit"
  - label: "None"
    description: "Skip details"
  - label: "Specific commit"
    description: "Enter commit hash to inspect"
```

**If "All commits"**: For each commit, run:
```bash
git show --stat --format="Commit: %h%nAuthor: %an <%ae>%nDate: %ad%n%n%s%n%n%b" --date=short HASH
```
This shows the commit hash, the author with email, the date, the subject, the body, and the file change stats.

**If "None"**: End.

**If "Specific commit"**, or if the user enters a hash through "Other": Run the same `git show` command for that commit only.
