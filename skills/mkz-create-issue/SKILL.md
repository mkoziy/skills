---
name: mkz-create-issue
description: Create a GitHub issue in a fixed format - TL;DR first, problem-focused body, verifiable acceptance criteria. Use when the user asks to create, open, or file an issue.
argument-hint: "[repo owner/name]"
allowed-tools: Read, Bash, AskUserQuestion
---

# create-issue

This skill creates one GitHub issue with a fixed body format. The format is a contract: keep the headings and the order.

For the writing style of the text, use `mkz-writing-style`.

## Steps

1. **Resolve the repo.**
   - Use the repo that the user names.
   - If the user names no repo, run `gh repo view --json nameWithOwner`.
   - Run `gh auth status`.
   - If one of these commands fails, tell the user and stop.
2. **Collect.** From the conversation, find the area, the type (bug or enhancement), the known file paths, and the acceptance criteria. If you cannot fill TL;DR, Problem, or Acceptance criteria, ask the user with AskUserQuestion.
3. **Verify.** Read the code behind every claim in Problem and in the fix section. Cite `file:line` for each claim.
   - For each case that the issue cites, trace the actual flow: callers, state, config. Confirm that the case really fails.
   - Fix each defect at its source. A general rule that catches many cases is a fallback: ask the owner before you put it in the issue.
   - Mark a claim that you cannot check in the code as a hypothesis.
   - This step is complete when every claim is cited or marked as a hypothesis. This includes claims that come from an audit or from another agent.
4. **Dedupe.** Run `gh issue list --repo <repo> --state open --search "<key words>"`. If an open issue covers the same problem, tell the user and ask: comment on it or create a new issue.
5. **Draft.** Write the body to a temp file with the template below. Write the TL;DR first.
6. **Label.** Run `gh label list --repo <repo>`. Pick the labels that fit from this list. Use at least one type label if the repo has one. Never create a label.
7. **Confirm.** Show the title, the labels, and the full body. Revise until the user confirms.
8. **Create.** Run `gh issue create --repo <repo> --title "<title>" --label "<labels>" --body-file <tmpfile>`. Report the URL.

## Template

Use these headings in this order. A heading in brackets is optional.

```markdown
## TL;DR
One or two sentences. What is broken or missing, and why it matters.

## Problem
The detailed description. Add file paths and line numbers where relevant.

## [Scope | Best fix | Root cause]
What must change and why. Choose the heading that fits. Add this section only if the fix is not obvious from the Problem.

## Acceptance criteria
- A verifiable outcome.

## [Repro]
Numbered steps to reproduce. Bugs only. Add the device, network, and version where relevant.

## [Out of scope]
What this issue does not cover. Add a pointer to where that work is tracked.

## [Cross-links]
- Refs #N - the relationship in one line.
```

## Rules

- **TL;DR** is the first section in every issue. A human who skims the list reads it. Write it in plain words, with no code, no file paths, and no unexplained acronyms.
- **Body** describes the problem, not the plan. Pseudocode, data-flow diagrams, and design decisions go in the PR description or a plan file.
- **Acceptance criteria** are testable. "Returns 403 for unauthorized requests" is testable. "Works correctly" is not.
- **Self-contained**: the issue defines every label and term that it uses. Rename option names from a source report, such as `A1`, to words.
- **Title** has the format `Area: short description`, in sentence case, with no period. Take the area names from the repo (for example the top-level packages or the existing issue titles).

## Example (bug)

```markdown
## TL;DR
On mobile networks, the player shows a raw internal error string instead of a friendly message.

## Problem
`packages/extractor/src/streams/extractor.ts:169` throws `new Error(`MWEB: ${reason}`)`. This leaks the internal client name. `mobile/src/screens/player.tsx` shows `streamsError?.message` as it is.

## Scope
- Remove the `MWEB:` prefix in the extractor.
- Show a localized message with Retry and Back in the player.

## Acceptance criteria
- The player never shows a raw upstream string to the user.
- A bot-check failure shows: "YouTube is temporarily blocking playback on this network."
- Unknown errors show a localized "Couldn't load this video."
```
