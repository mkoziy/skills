---
name: mkz-pr
description: Full PR/issue review - analyzes architecture and tests, finds unrelated changes in the PR, and writes a draft review comment or issue comment. Use when the user asks to review a PR, check a PR, look at PR changes, or comment on an issue.
argument-hint: '<pr-or-issue-number>'
allowed-tools: Bash, Read, Grep, Glob, Write, Skill, AskUserQuestion, Task
disable-model-invocation: true
---

# PR Review Skill

This skill does a full pull request review. It analyzes code quality, architecture, and test coverage. It also finds scope creep (unrelated changes in the PR).

## Activation Triggers

- "review pr 123", "check pr 123", "look at pr 123"
- "review the pr", "what do you think about this pr"
- "review draft pr", "check the open pr"
- "comment on issue 42", "look at issue 42", "review issue 42"

## Workflow

```
1. Fetch PR metadata + discussion history + merge status
1.5. Ask review mode: Full (default) or Quick
--- Full path ---
2. Setup worktree, launch subagent for deep analysis (read files, validate, architecture, scope creep, cleanup)
3. Present condensed findings from subagent, ask to proceed
4. Resolve open questions (if any)
5. Draft review comment
--- Quick path ---
Q1. Read diff inline, summarize what/why/size
Q2. Flag obvious issues from diff
Q3. Draft review comment
```

## Phase 0: Detect PR vs Issue

Find out if the target is a PR or an issue. If the user gives a URL, check if it contains `/pull/` or `/issues/`. If the user gives only a number, use this command to find the type:
```bash
gh pr view <number> --json number 2>/dev/null && echo "PR" || echo "ISSUE"
```

- **PR** → do the full PR review workflow (Phase 1 and after)
- **Issue** → use the **Issue Comment Flow** below, and skip all PR-specific phases

### Issue Comment Flow

For issues, skip the worktree/diff/architecture analysis. Focus on the issue, and write a draft of a helpful comment.

1. **Fetch the issue details and discussion**:
```bash
gh issue view <number> --json title,body,author,state,labels,comments,createdAt
```

2. **Read the full discussion** - find out what the reporter said, what other people said, and if there are linked PRs

3. **Investigate the codebase** if the issue refers to specific code, files, or behavior:
   - search for the relevant files and read them
   - learn the reported problem in its context

4. **Write a draft comment** about the issue. The comment can be one of these: an analysis of the root cause, a proposed approach, questions for clarification, or an acknowledgment with the next steps

5. **Post it as a regular comment** (not a review):
```bash
cat > /tmp/issue-comment.md << 'COMMENT_END'
<comment content>
COMMENT_END
gh issue comment <number> --body-file /tmp/issue-comment.md
```

Before you post, use AskUserQuestion:
```
question: "Post this comment to issue #<number>?"
header: "Comment"
options:
  - Post (post as shown above)
  - Edit (tell me what to change)
  - Cancel (discard draft)
```

After you post → the flow is done. Issues do not need a worktree cleanup.

---

## Phase 1: Fetch PR Metadata and Discussion History

Get the PR number from $ARGUMENTS. If there is no number, list the recent PRs and ask the user to select one:

```bash
# if no PR number provided, list recent PRs
gh pr list --limit 5 --state all

# get PR details
gh pr view <number> --json title,body,additions,deletions,changedFiles,files,author,state,headRefName

# get all comments (PR comments and review comments)
gh pr view <number> --json comments,reviews
```

Record:
- **title**: what the PR says it does
- **body**: the detailed description and the linked issues
- **files**: the list of changed files, with additions/deletions per file
- **scope**: the total additions/deletions and the number of files
- **discussion history**: all comments and reviews, with authors and timestamps

### 1.1 Analyze Discussion History

Before you review, find out what people already discussed:

```bash
# get PR comments (general discussion)
gh api repos/{owner}/{repo}/issues/<number>/comments --jq '.[] | "[\(.user.login)] \(.body)"'

# get review comments (inline code comments)
gh api repos/{owner}/{repo}/pulls/<number>/comments --jq '.[] | "[\(.user.login) on \(.path):\(.line)] \(.body)"'

# get reviews with their state (approved, changes_requested, commented)
gh api repos/{owner}/{repo}/pulls/<number>/reviews --jq '.[] | "[\(.user.login) - \(.state)] \(.body)"'
```

Summarize the discussion:
- Which issues did the reviewers raise?
- What was the response of the PR author?
- Are there unresolved threads or pending questions?
- Which items are already addressed, and which items are still open?

**Check automated reviews (Copilot, etc.)**: Read all automated review comments, because they can contain valuable findings. If Copilot or other bots flagged real issues, verify them. If they are valid, include them in your review. Do not dismiss automated feedback only because it is automated.

**CRITICAL - Check for inline suggestions:**
```bash
# get inline review comments (where actual suggestions live)
gh api repos/{owner}/{repo}/pulls/<number>/comments --jq '.[] | "[\(.user.login) on \(.path):\(.line // .original_line)]\n\(.body)\n---"'
```

Look specifically for:
- **Suggested changes** - code blocks with `suggestion` tags that contain proposed fixes
- **Inline comments** - specific line-by-line feedback
- **Security/bug warnings** - automated tools frequently find real issues

The review body is frequently only a summary. The real feedback is in the **inline comments**.

**Important**: Do not raise again the issues that people already discussed and resolved. Focus on new findings or concerns that nobody addressed.

### 1.2 Check Merge Status

Check if the PR is mergeable, and check the CI status:

```bash
gh pr view <number> --json mergeable,mergeStateStatus,statusCheckRollup
```

Report:
- **mergeable**: MERGEABLE (no conflicts) or CONFLICTING (needs rebase)
- **mergeStateStatus**: CLEAN (ready), BLOCKED (checks failing), BEHIND (needs update)
- **statusCheckRollup**: CI check results (build, tests, lint)

If the PR has conflicts or is behind, write this early. It can explain "deletions" in the diff that are only commits from the base branch that the PR does not have.

Print a summary:
```
PR #<number>: <title>
Author: <author> | State: <state>
+<additions>/-<deletions> across <changedFiles> files
Merge status: <mergeable> | <mergeStateStatus>
CI: <pass/fail summary>

Discussion: <N> comments, <M> reviews
- Resolved: <list of addressed issues>
- Open: <list of unresolved questions>
```

## Phase 1.5: Select Review Mode

After you show the Phase 1 summary, ask the user to select the review depth:

```
question: "Review mode for PR #<number>?"
header: "Mode"
options:
  - Full review (Recommended) — clone, run tests/linter, architecture analysis, scope creep detection
  - Quick review — diff-only, summarize what/why/size, flag obvious issues
```

- **Full review** → continue to Phase 2 (the existing deep analysis)
- **Quick review** → go to the Quick Review path below

## Quick Review Path

This is a light review that uses only the diff and the metadata. It uses no worktree and no subagent, and it does not run tests or the linter.

### Q1. Read and Summarize Diff

```bash
gh pr diff <number>
```

From the diff and the Phase 1 metadata, show:

- **What**: a 2-3 sentence summary of what the PR does
- **Why**: the purpose/motivation (from the PR body, the linked issues, or what you infer from the changes)
- **Size**: +additions/-deletions across N files - an assessment of small/medium/large
- **Files changed**: a grouped list (code, tests, config, docs)

### Q2. Flag Obvious Issues

Examine the diff for issues that you can find without the full file context:

- Obvious bugs (nil dereference, unchecked errors, off-by-one)
- Missing error handling in new code
- Hardcoded values that must be configurable
- Added TODO/FIXME/HACK comments
- Missing test files for new code files
- Large added functions (50+ lines)
- Unrelated changes in the PR (files that do not match the PR purpose)

If you find nothing, say so explicitly.

### Q3. Proceed to Draft

After you show the summary and the flagged issues, go directly to Phase 5 (Draft Review Comment). All Phase 5 rules apply:
- check the previous comments
- use the mkz-writing-style skill
- do not restate what the PR does

**No worktree cleanup needed**, because the quick review never creates a worktree.

## Phase 2: Deep Analysis via Subagent

**CRITICAL: Give all file reading, validation, and architecture analysis to a subagent.** This protects the context window of the main conversation. The subagent does the heavy work and returns a condensed report.

### 2.1 Setup Worktree (in main conversation)

Create the worktree before you launch the subagent:

```bash
# fetch the PR ref directly (does NOT affect current checkout)
git fetch origin pull/<number>/head:pr-<number>

# create worktree from the fetched ref
git worktree add "/tmp/pr-review-<number>" pr-<number>
```

**Do NOT use `gh pr checkout`.** It changes the branch of the main repo, and this disturbs the work during a review.

### 2.2 Launch Analysis Subagent

Use the **Task tool** with `subagent_type: "general-purpose"` to run the full analysis. Put all the context that the subagent needs in the prompt:

```
prompt: |
  You review PR #<number> for <repo>.

  **PR metadata:**
  - Title: <title>
  - Description: <body>
  - Files: <file list from Phase 1>
  - Discussion summary: <from Phase 1.1>

  **Worktree location:** /tmp/pr-review-<number>
  **Repo location:** <repo_path>

  **Your tasks (do all of these):**

  1. **Read changed files** - read each changed file in full from the worktree.
     Do not read only the diff, because you must understand the context.
     Focus on what the code actually does, and compare it with what the PR description claims.

  2. **Run validation** - do these steps from the worktree directory:
     - Run project test suite (e.g., `npm test`, `pytest`, `go test ./...`, etc.)
     - Run project linter (e.g., `eslint .`, `ruff check`, `golangci-lint run`, etc.)
     - Run race/concurrency checks if applicable (e.g., thread sanitizer, `-race` flag, etc.)
     Use the files that are present (package.json, pyproject.toml, go.mod, Cargo.toml, etc.) to detect the project type.
     Record all failures.

  3. **Architecture analysis** - look for these issues:
     - Over-engineering (unnecessary abstractions, premature generalization)
     - Pattern violations (inconsistent with existing codebase)
     - Error handling issues
     - Concurrency issues
     - Security concerns
     - Test quality (fake tests, missing coverage)

  4. **Scope creep detection** - put each file in one of these categories:
     - Core (implements PR purpose)
     - Supporting (tests, config for core changes)
     - Related cleanup (minor fixes in touched files)
     - Unrelated (doesn't connect to PR purpose)

  **IMPORTANT: Do NOT clean up the worktree.** The main conversation does the cleanup after all review phases are complete.

  **Return a structured report with these sections:**
  - **Functionality**: 3-5 sentence explanation of what the PR does
  - **Key decisions**: notable implementation choices
  - **Validation results**: test pass/fail, linter issues, race conditions
  - **Architecture issues**: list with file:line references
  - **Over-engineering**: specific instances with simpler alternatives
  - **Scope creep**: unrelated files with explanation
  - **Positives**: what's done well
  - **Open questions**: design decisions that need user input

  Be specific: use file:line references. Skip the sections that have no findings.
```

### 2.3 Receive Report

The subagent returns a condensed report. Only this report goes into the context of the main conversation. The raw file contents and the diff do not.

## Phase 3: Present Findings, Ask to Proceed

Show the report of the subagent to the user.

Use AskUserQuestion to confirm the next step:

```
question: "How would you like to proceed?"
header: "Continue?"
options:
  - Draft review comment (proceed to Phase 5)
  - Investigate specific finding (ask subagent for details)
  - Done (end review without posting)
```

If the user selects "Investigate specific finding", launch one more subagent that examines only that specific area. Then ask again.

## Phase 4: Resolve Open Questions

If the subagent report contains open questions (design decisions that need user input), ask about EACH one specifically before you continue:

```
question: "Section type change: Logger.PrintSection(string) → Logger.PrintSection(Section). Accept typed approach for compile-time safety?"
header: "Decision"
options:
  - Accept (keep typed Section approach)
  - Reject (revert to string-based)
  - Need more context
```

Wait for the user response to each open question. When the user selects:
- **Accept**: record it for the review comment
- **Reject**: record the objection for the review comment
- **Need more context**: launch a subagent that examines only this question, then ask again
- **Other** (custom input): include the feedback of the user

Do this for all open questions before you continue.

## Phase 5: Draft Review Comment

Continue only when the user explicitly asks you to write a draft of the review or to post it.

### 5.1 Check Previous Comments (Critical)

**NEVER duplicate what the user already said in their previous comments.**

Before you write the draft, examine the discussion history from Phase 1.1:
- What did the USER (not other reviewers) already write on this PR?
- Which issues did the USER already raise?
- Which recommendations did the USER already make?

**Exclude from draft**:
- Architecture assessments that the user already posted
- Issues that the user already pointed out
- Questions that the user already asked
- All points that the user already made, also when the words are different

**Include in draft only**:
- NEW findings that the user did not mention before
- Updates on issues (e.g., "tests still failing after fix attempt")
- Responses to the questions that the contributor asked the user
- The decision of the user on the open questions from Phase 4
- Valid issues from automated reviews (Copilot, etc.) that nobody addressed

If the user already covered everything and there is nothing new → say "no new findings to add" and do not write a draft.

### 5.2 Draft Comment

Activate the mkz-writing-style skill for the correct tone:

```
/mkz-writing-style
```

**CRITICAL: Don't restate what the PR does.** The author knows what they built. Focus only on these items:
- Issues that need fixes
- Questions about unclear decisions
- LGTM if everything is fine

**Keep it casual and short.** Examples of good review comments:

```markdown
LGTM
```

```markdown
lgtm. one minor thing - `loadPatterns` could filter in a single pass instead of two, but not a blocker
```

```markdown
couple issues:

1. test failure in `TestFoo` - looks like missing mock setup
2. linter complains about unused param on line 42

otherwise looks good
```

```markdown
I don't get why we need the Factory pattern here - there's only one implementation. could simplify to just `NewNotifier()` directly?
```

**Add sections only if there are actual issues:**

- **Issues** - test failures, linter errors, bugs (numbered list)
- **Questions** - unclear design decisions, missing context
- **Complexity concerns** - if the code is over-engineered, suggest a simpler alternative

**Omit sections with no findings.** For clean PRs, only "LGTM" is sufficient.

**Code examples**: when you suggest fixes, always show correct error handling. Never ignore errors, also in snippets.

## Output

### Display Draft First

Before you ask, always show the full draft review as a text block:

```
--- Draft Review Comment ---
**Overall impression**

<actual review content here>

**Issues to address**
...
--- End Draft ---
```

### Ask User via AskUserQuestion

Use the AskUserQuestion tool with these options:

```
question: "Post this review to PR #<number>?"
header: "Review"
options:
  - Approve (post review and approve)
  - Comment (post as review comment, no approval)
  - Request changes (post review requesting changes)
  - Edit (tell me what to change)
  - Cancel (discard draft)
```

### Handle Response

**Approve / Comment / Request changes**: Write the review to a temp file and post it as a formal PR review (not a regular comment). Then GitHub marks the review as done, and the review shows in `latestReviews`:
```bash
# write to temp file to avoid escaping issues
cat > /tmp/pr-review.md << 'REVIEW_END'
<review content>
REVIEW_END
# use --approve, --comment, or --request-changes based on user's choice
gh pr review <number> --body-file /tmp/pr-review.md --comment
```

**After Approve - offer to merge**:

When the user selected "Approve" and the approval posted successfully, analyze the PR commits to recommend a merge strategy:

```bash
# check commit history for the PR
gh pr view <number> --json commits --jq '.commits[] | "\(.oid[:8]) \(.messageHeadline)"'
```

**Strategy recommendation logic:**
- **Rebase and merge (recommended)** when: the commits are clean and well-structured, each commit has a meaningful message, and there is no "fix typo" / "wip" / "fixup" noise
- **Squash and merge (recommended)** when: there are many messy commits (wip, fixup, typo fixes, "address review"), or one logical change is spread across noisy commits
- **Merge commit** when: the branch has a meaningful merge history that is worth keeping (rare)

Show the recommendation with your reasons:

```
# example for clean commits:
question: "PR #<number> approved. Merge strategy? (3 clean commits: 'add auth middleware', 'add auth tests', 'update docs')"
header: "Merge"
options:
  - Rebase and merge (Recommended) — preserves clean commit history
  - Squash and merge — collapse into single commit
  - Merge commit — creates merge commit
  - Skip — don't merge

# example for messy commits:
question: "PR #<number> approved. Merge strategy? (5 commits including 'wip', 'fix lint', 'address review')"
header: "Merge"
options:
  - Squash and merge (Recommended) — cleans up noisy commit history
  - Rebase and merge — preserves all commits as-is
  - Merge commit — creates merge commit
  - Skip — don't merge
```

If the user selects a merge strategy:
```bash
# --rebase, --squash, or --merge based on user's choice
gh pr merge <number> --rebase --delete-branch
```

If the merge fails (CI does not pass, conflicts, branch protection), report the error and go to the cleanup.

**Edit**: Ask the user for the specific changes, update the draft, and show it again. Then ask again.

**Cancel**: Acknowledge and stop.

### Cleanup Worktree

**After the review is fully complete** (the comment is posted, the user cancelled, or the user said "Done"), clean up:

```bash
cd <repo_path>
git worktree remove "/tmp/pr-review-<number>" --force 2>/dev/null || true
git branch -D pr-<number> 2>/dev/null || true
```

Do this AFTER all phases are done, because the follow-up investigations in Phases 3-4 need the worktree.

## Examples

### Simple review (no issues)
```
User: "review pr 42"
→ Phase 1: fetch metadata, +150/-30, 5 files
→ Phase 2: launch subagent → reads files, tests pass, lint clean, no issues
→ Phase 3: present condensed report - adds retry logic with exponential backoff
→ User: "post the review"
→ Phase 5: draft and post "LGTM"
```

### Review with scope creep and questions
```
User: "review pr 58"
→ Phase 1: fetch metadata, +2k/-100, 25 files
→ Phase 2: launch subagent → reads 25 files, 1 test timeout, CacheFactory unnecessary,
    unrelated changes in config.yaml and Logger interface
→ Phase 3: present condensed report
→ User: "why does it use interface instead of concrete client?"
  → launch targeted subagent to investigate → interface allows mocking
→ User: "draft the review"
→ Phase 5: draft review highlighting issues, post to PR
```

### Review with over-engineering
```
User: "review pr 73"
→ Phase 1: fetch metadata, +800/-50, 12 files
→ Phase 2: launch subagent → reads files, tests pass, OVER-ENGINEERING:
    NotifierFactory, NotifierBuilder, NotifierRegistry for single email sender
→ Phase 3: present condensed report - suggest simplifying to EmailNotifier
→ User: "yeah, way too complex. draft the review"
→ Phase 5: draft review with specific simplification suggestions
```

### Quick review (trusted contributor)
```
User: "review pr 95"
→ Phase 1: fetch metadata, +200/-30, 6 files
→ Phase 1.5: [AskUserQuestion] "Review mode?" → user selects Quick
→ Q1: read diff, summarize: adds configurable tenant for auth
→ Q2: no obvious issues, tests included
→ Q3: draft and post "lgtm"
```

### Review with open questions
```
User: "review pr 89"
→ Phase 1: fetch metadata, +400/-50, 8 files
→ Phase 2: launch subagent → reads files, 2 test failures, open question
    about Section type change
→ Phase 3: present condensed report
→ Phase 4: [AskUserQuestion] "Section type change: Accept typed approach?"
  → User: "Accept"
→ User: "draft the review"
→ Phase 5: draft review noting test failures, user's acceptance of Section approach
```

## Notes

- **NEVER duplicate user's previous comments** - check what the user already said in the discussion history, and exclude it from the draft
- **proper error handling in code suggestions** - never ignore errors, also in example snippets; always show correct error checks
- **subagent for heavy lifting** - a subagent does all file reading, validation, and architecture analysis, to protect the main context window. Only the condensed report goes into the main conversation
- **interactive by design** - stop for questions after you show the findings (Phase 3) and after you resolve the open questions (Phase 4)
- **explain non-obvious patterns** - do not assume that the user understands clever implementations
- **simplicity bias** - always ask "could this be simpler?" and suggest concrete alternatives
- **project patterns matter** - the code must look like it belongs in the existing codebase
- **over-engineering is a bug** - unnecessary abstraction is as bad as missing abstraction
- never change the branch of the main repo during a review - use `git fetch` + worktree
- use the mkz-writing-style skill for review comments
- give the specific file:line when you write about issues
- keep "unrelated but acceptable" (linter fixes) separate from "unrelated and problematic" (refactoring)
- write the draft locally first, and get confirmation before you post to the PR
- let the user decide when to continue and when to discuss more
