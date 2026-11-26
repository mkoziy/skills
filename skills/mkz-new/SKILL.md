---
name: mkz-new
description: Use when the user asks to create a release, cut a release, or publish a version. The skill automatically detects GitHub vs GitLab vs Gitea, calculates the semantic version, generates release notes from PRs/MRs or commits, and shows a preview for confirmation before it publishes.
allowed-tools: Bash, AskUserQuestion
disable-model-invocation: true
---

# Release Workflow

This skill creates GitHub, GitLab, or Gitea releases. It sets the version automatically and generates the release notes.

## Activation Triggers

- "create release", "cut release", "new release"
- "publish version", "bump version", "new version"
- "tag and release"

## Scripts

The helper scripts are in the `scripts/` directory of this skill. The paths below are relative to the directory of this SKILL.md, not to the working directory of the shell. Before you run a script, resolve its path against the location from which you read this file:
- `detect-platform.sh` - outputs `github`, `gitlab`, or `gitea`
- `calc-version.sh <type>` - outputs the new version (e.g., `v1.2.3`)
- `get-notes.sh <platform>` - outputs the release notes (PRs/MRs or commits)

Each helper exits non-zero and prints the reason on stderr when it fails. If one of Steps 2, 5, or 6 fails, report that text to the user and **abort the workflow**. Do not continue with an empty value. `get-notes.sh` specifically fails when the forge CLI is missing, unauthenticated, or rate-limited. If you continue after that failure, you publish a release whose notes list none of its PRs.

On Gitea, `get-notes.sh` collects no PRs. It returns notes from the commits, with a warning on stderr. The reason is that `tea pr list` does not show a merged flag or a merge timestamp. That warning is not a failure. Show it to the user with the preview in Step 8, and continue.

## Workflow

### Step 1: Ask Release Type

Use the AskUserQuestion tool to get the release type:

```json
{
  "questions": [{
    "question": "What type of release is this?",
    "header": "Version",
    "options": [
      {"label": "Hotfix", "description": "Bug fixes (1.2.3 → 1.2.4)"},
      {"label": "Minor", "description": "New features (1.2.3 → 1.3.0)"},
      {"label": "Major", "description": "Breaking changes (1.2.3 → 2.0.0)"}
    ],
    "multiSelect": false
  }]
}
```

### Step 2: Detect Platform

```bash
platform=$(bash scripts/detect-platform.sh)
```

### Step 3: Validate Prerequisites

```bash
# working tree must be clean
if [ -n "$(git status --porcelain)" ]; then
    echo "error: uncommitted changes - commit or stash first"
fi

# sync with remote (--tags ensures all remote tags are fetched)
git fetch origin --tags
```

### Step 4: Get Current Version

```bash
last_tag=$(git describe --tags --abbrev=0 --match "v*" 2>/dev/null || echo "none")
```

### Step 5: Calculate New Version

```bash
new_version=$(bash scripts/calc-version.sh <release_type>)
```

Make sure that the tag does not already exist:
```bash
if git rev-parse "$new_version" &>/dev/null; then
    echo "error: tag $new_version already exists"
fi
```

### Step 6: Generate Release Notes

```bash
notes=$(bash scripts/get-notes.sh "$platform")
```

The script does these steps:
1. It collects the PRs/MRs that were merged after the last tag (with the author)
2. It collects the commits since the last tag (with the hash)
3. It sorts them into categories by the conventional commit prefix (feat/fix/refactor/etc.)
4. It groups them into: New Features, Improvements, Bug Fixes, Other
5. It removes the prefix from the description, so that the output is cleaner

**Post-processing (Claude must do this before it shows the notes):**
- Remove duplicate entries that have the same description (PRs and their commits are often duplicates)
- When there are duplicates, keep the PR entry and not the commit entry (the PR has #number and @author)
- Compare the descriptions after you remove the conventional prefix

Output format:
```
**New Features**
- add user authentication #45 @username
- implement caching d41d3ad

**Improvements**
- refactor auth module abc1234
- update dependencies #47 @contributor

**Bug Fixes**
- resolve login timeout #46 @username
- handle nil pointer def5678
```

### Step 7: Check and Update CHANGELOG

```bash
# detect actual changelog filename (case-sensitive filesystem!)
changelog=""
for f in CHANGELOG.md changelog.md CHANGELOG; do
    [ -f "$f" ] && changelog="$f" && break
done
```

If a changelog exists:
1. **CRITICAL**: Use the exact detected filename (`$changelog`) for all operations - do not hardcode "CHANGELOG.md"
2. Read the file to understand its format (Keep a Changelog, simple list, etc.)
3. Add a new version section at the top (after the header/intro, if there is one)
4. Use the generated release notes
5. Use the same format and style as the existing content
6. Commit the changelog update with the detected filename:
```bash
git add "$changelog"
git commit -m "docs: update changelog for $new_version"
```

Common formats to detect:
- **Keep a Changelog**: Has a `## [Unreleased]` section, and versions as `## [X.Y.Z] - YYYY-MM-DD`
- **Simple list**: Only version headers like `## X.Y.Z` or `# X.Y.Z`
- **Date-based**: Versions with dates in different formats

### Step 8: Preview and Confirm

Show the release preview to the user:

```
=== Release Preview ===
Platform: GitHub/GitLab
Current version: v1.2.3
New version: v1.3.0
Title: Version 1.3.0
CHANGELOG: <detected filename> will be updated (or "none found")

Release Notes:
--------------
**New Features**
- add user authentication #45 @username

**Improvements**
- refactor auth module abc1234

**Bug Fixes**
- resolve login timeout #46 @contributor
--------------
```

Use the AskUserQuestion tool to get confirmation:

```json
{
  "questions": [{
    "question": "Proceed with creating this release?",
    "header": "Release",
    "options": [
      {"label": "Yes, publish", "description": "Create tag and publish release"},
      {"label": "Cancel", "description": "Abort release"}
    ],
    "multiSelect": false
  }]
}
```

**Wait for the user confirmation before you create the release.**

### Step 9: Create Release

Do this step only after the user confirms.

Create an annotated tag locally and push it before you call the forge. The reason:
- When the tag is absent, the forge release commands create lightweight tags.
- A lightweight tag has no release time of its own.
- Thus, the next release uses the older committer date of the target commit as its PR cutoff, and it lists already released PRs again.

```bash
git tag -a "$new_version" -m "Version ${new_version#v}"
git push origin "$new_version"
```

If one of these commands fails, report the error and abort before you create the release.

If the forge release command below fails after the push:
- Report that the annotated tag already exists on the remote.
- After the problem is resolved, try only that release command again.
- Do not create the tag again or delete it.

**GitHub:**
```bash
gh release create "$new_version" \
    --title "Version ${new_version#v}" \
    --notes "$notes"
```

**GitLab:**
```bash
glab release create "$new_version" \
    --name "Version ${new_version#v}" \
    --notes "$notes"
```

**Gitea:**
```bash
tea release create \
    --tag "$new_version" \
    --title "Version ${new_version#v}" \
    --note "$notes"
```

### Step 10: Report Result

After the release is created:
- Show the new version
- Show the release URL
- Confirm that the release was published

## Edge Cases

| Case | Handling |
|------|----------|
| No previous tags | Default version from the type |
| Pre-release tag (v1.2.3-rc1) | Remove the suffix, use the base version |
| No PRs/MRs found | Show only commits (still with hashes) |
| Tag already exists | Error and abort |
| No CHANGELOG file | Skip the changelog update |
| Unknown CHANGELOG format | Ask the user, or use the simple `## vX.Y.Z` format |

## Notes

- Tag format: `vX.Y.Z`
- Title format: `Version X.Y.Z`
- Entry format: `- description #123 @author` (PRs) or `- description abc1234` (commits)
- PRs use `#123` (GitHub/Gitea) or `!123` (GitLab)
- Grouped by type: New Features (feat), Improvements (refactor/perf/chore/docs), Bug Fixes (fix), Other
- The conventional commit prefix is removed from the description, so that the output is cleaner
- Always show the preview and get confirmation before you publish
