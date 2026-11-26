---
name: mkz-backlog
description: Read, work, and maintain the deferred-work items of a Git repo in docs/backlog/, one file for each item. Use when the user says "backlog", "check backlog", "what's on my backlog", "work the backlog", "address the backlog", "add to backlog", "clean up backlog", or when a review or task found items that are real but that you do not fix now. This skill owns the item format and the create-then-delete lifecycle.
allowed-tools: Read, Edit, Write, Bash, Grep, Glob, AskUserQuestion
---

# Backlog

`docs/backlog/` at a repo root holds work that is real but that nobody does now. Examples:

- A defect that a change did not introduce.
- Drift that has no user-visible symptom.
- A fix whose blast radius is larger than its value.
- An idea that is worth keeping.

Each item has one file. The backlog is the maintainer's own list. It never gates anything, and it never
goes to a contributor.

The directory path is fixed. Thus, every invocation in a repo reads and writes one predictable store.

**Git only.** The lifecycle uses Git: `git rm` closes an item, branch detection occurs before you write,
and you stage and commit the file. Outside a Git repository, tell the user this clearly and stop. Do not
make an equivalent process in a different VCS.

## Item format

`docs/backlog/<slug>.md`. The slug names the defect, not the file that contains the defect
(`reopen-fallback-ignores-frontmost.md`). Thus, a commit can cite the slug, and dedupe is a filename check.

```markdown
---
worth: later
where: internal/window/library.go:537
added: 2026-08-05
---
# reopen fallback ignores the last-frontmost window

`reopen`'s fallback ignores which window was last frontmost once `frontmost` is nil, so a multi-window
user's last-window capture replays only when the exited window happened to be `windows.first`. Surfaced
reviewing PR #370; the fix touches restore ordering, which is why it was deferred rather than done inline.
```

There are three frontmatter fields. Write them one time. Rewrite them only as **Appending** below permits:

- **`worth: yes | no | later`** — the triage decision. The list is sorted by this field:
  - **`yes`** — all agree on the value, and the item must be fixed. It does not give a schedule. An item
    that waits for an upstream release is still `yes` if nobody disputes that it is worth the work.
  - **`later`** — the value decision itself is not resolved, not the work. The body must name the unknown
    or the condition that will settle it. Without this, the item is really a `yes` or a `no`.
  - **`no`** — a decision not to fix. Keep it so that the next review of the file does not find the same
    problem and argue it again. Keep a `no` only while its rationale is still useful. When the rationale
    is not useful, delete the file. Do not keep it.
- **`where: path:line`** — omit this field when the item does not refer to one location. Its path, together
  with the slug, makes the dedupe search smaller. The line is a navigation hint, and it moves. Compare paths
  only when both items have `where`. Two items that both have no `where` are not the same item for that
  reason.
- **`added: YYYY-MM-DD`** — never update it, so it shows the age of the item. A year-old item gives
  information by its age. Use leading zeros so that the values sort lexically.

The H1 is the title. The body below the H1 has no required sections. It can contain a repro, the attempted
solutions, the review that found the item, links, or a snippet, in any shape that is applicable. A two-line
item stays two lines. A difficult item can have a page. Two types of item must each have one sentence, and a
two-line body can contain it:

- A `later` item names the unknown that will settle its value decision.
- A `no` item records why the fix was rejected. Without this sentence, it cannot prevent the rediscovery,
  which is the reason to keep it.

## Lifecycle

Create the file. When the work is complete, `git rm` the file in the commit that contains the fix. Do not
use a separate cleanup commit. There is no checkbox and no in-progress marker: the staged deletion is the
state. To drop an item that you decided not to do, use the same operation for a different reason.

## Briefing an item

Both argument forms below show the same four things on the screen before you ask about an item. Show them
as usual output, not inside the `AskUserQuestion`. The widget covers approximately five lines above itself.
Thus, the question text must also name the item and give the one-line reason for its recommendation.

- **Summary** — what the item is and why somebody filed it, in your own words, in one or two sentences. Do
  not repeat the H1, and do not copy the body.
- **Effort** — the cost of the fix. Give the files and call sites that it changes. Tell whether a test
  already covers the path. Tell whether the fix is mechanical or needs a design decision.
- **Blast radius** — what else the change can affect. Give callers, generated files, and all code that
  uses the same code path. Tell whether the change reverts cleanly. "Contained" is a claim about the code
  that depends on this code, so check before you make the claim.
- **Materiality** — who is affected now, how much, and the cost of no action. Most items have no
  user-visible symptom. If so, say it. Do not make the symptom seem larger.

Each of the last three is ONE line. The line gives a word and the fact that supports the word. The word
alone asks the user to trust the decision. The fact lets him disagree with it. The short length keeps the
briefing easy to read above its question. Judge all four against the repo as it is now, not against the
item's own text. The reasoning in a file becomes stale in the same way that its `where` does.

## Every item as the argument

`/backlog --all` takes every current item to a disposition. Check for this mode before you do slug
handling. An argument that starts with `-` is option syntax. Thus, you cannot get a file whose name starts
with `-` as a slug. `all.md` is still a usual slug, and this rule does not affect it.

1. Glob `docs/backlog/*.md` from the repo root and read all of each file. Keep the `worth: no` items in the
   walk. The worth affects the recommendation. It does not filter the list.
2. Before you ask a question, verify every `where`. Analyze the value, complexity, and blockers of each
   item.
   - Identify explicit blockers and the relationships between items.
   - Ask about real prerequisites before you ask about their dependents.
   - Put each relationship into the briefing of EVERY affected item. The materiality of a prerequisite
     increases because its fix unblocks another item, so the context goes in the two directions.
   - The serial flow decides one item at a time. Thus, a relationship is context for a question, not a
     joint decision.
   - For a blocker outside the backlog, recommend that the user leaves the item, and name the blocker.
3. Do the items ONE AT A TIME:
   1. Show the briefing of that item.
   2. Ask about that item alone with **AskUserQuestion**, with the recommended disposition first.
   3. Do what the answer tells you.
   4. Only then, go to the next item.

   Never show the briefings of many items and ask after that. A group of briefings is a wall of text with
   no decision for any part of it. Also, the answer for one item frequently changes the next item. Give
   each item a number, `item N of M`, so that the length of the walk is visible from the first question.
   Use the specific actions from the list flow below. Do not use one action for the full list.
4. Do what each answer tells you before you ask about the next item. An accepted fix and an accepted drop
   both make changes, and a leave does not. Immediately before a fix or a drop, read the item again and
   verify its `where` again, because an earlier fix possibly moved or changed it. If this changes the
   recommendation or a part of the briefing materially, show the updated briefing and ask about that item
   again. Do not act on an answer that the user gave for a briefing that you now know is stale.
   Use the usual tests, formatters, and linters. `git rm` a fixed or dropped item as the lifecycle rule
   above tells you.
5. Continue until every item has a disposition. Never commit automatically. If the user later permits
   commits, the default is one commit for each independent fix, with its item deletion. Drops that have no
   fix can share one cleanup commit that changes only the backlog.

## A slug as the argument

`/backlog <slug>` names one item: `docs/backlog/<slug>.md`, the file name without its extension.

1. Read only that file.
2. If it has a `where`, verify it in the same way that step 2 below does.
3. Show the briefing above for it.
4. Go directly to the fix-or-drop question. Do not show the list, because the user did not ask for it.

A slug that matches no file is a mistake, and you must say so clearly. Report it and list the items that
exist. Do not guess the nearest name.

## Reading and working the list

1. Glob `docs/backlog/*.md` from the repo root and read the frontmatter and H1 of each file. If the
   directory does not exist, say so clearly and offer to start one. Do not create it empty.
2. **Verify before reporting.** A `where` becomes stale when somebody renames a file or a line moves. For
   each item that has a `where`, check that the location still exists and still contains what the item
   says. Report a stale item as stale, not as work. An item without `where` has nothing to verify. Keep
   it as it is.
3. Report every item on one line each. Put `yes` first, then `later`, then `no`. In each group, put the
   oldest `added` first. Include `where` for the items that have one. Do not add your opinion, because the
   item already contains its reasoning.
4. Offer specific actions with **AskUserQuestion**, never in prose. Put a recommendation first:
   - **fix a named item now** — name the specific item in the option label, not "fix something";
   - **drop a named item** — a `no` whose rationale is not useful now;
   - **leave it** — report only, nothing changes.

   If there are more than four items, put them into groups across many questions. Do not cut the list.
5. On "fix it now": do the work with the usual gates — tests, formatters, linters. `git rm` the file in the
   same commit. Never commit automatically.

## Appending

When a run finds deferred items, offer to append them. Never write them without telling the user.

**Never add a backlog item to an unrelated work branch.** If you put repo-wide notes into the in-progress
branch of a different person, they go into the diff of that branch, or they disappear with it. Check the
branch before you create the directory or write a file:

1. Find the default branch of the repository:
   1. Read `git symbolic-ref refs/remotes/origin/HEAD` and remove the `refs/remotes/origin/` prefix.
   2. If that command fails or returns nothing, use two ordered passes with `git rev-parse --verify`. The
      command exits non-zero when the ref is not symbolic, which is the usual signal.
   3. Do the remote pass first, and complete it before the local pass: `refs/remotes/origin/master`, then
      `refs/remotes/origin/main`, then `refs/remotes/origin/trunk`.
   4. Only if none of these three resolves, try `refs/heads/master`, then `refs/heads/main`, then
      `refs/heads/trunk`.

   Never mix the two passes for each candidate. A repo that moved to `main` can keep a stale local
   `master`. If you check local `master` before remote `main`, you select the dead branch as the default.
   Probe the full ref paths, so that a tag with the same name cannot answer for a branch.
2. Compare it with `git branch --show-current`. If you found no default branch, say so and use the
   "anywhere else" case below. There is nothing to compare with, so the answer must come from the user,
   not from a guess.
   - **On the default branch** — write in place.
   - **Anywhere else** — report the current branch by name, or `detached HEAD at <sha>` when the command
     returns nothing. Ask whether to write in this checkout anyway. If the answer is yes, write here. If the
     answer is no, change nothing:
     - Do not create a branch, a worktree, or a temp checkout.
     - Do not switch the current checkout.
     - Do not select a destination that the user did not name.

**Dedupe before writing.** The `where` path and the slug find the candidates. The defect that each
candidate describes gives the decision. A shared path alone does not make a duplicate, because one file
contains many unrelated defects. Also, the line number moves with each edit above it. A pre-existing defect
appears in every review that changes its file, so the same item comes many times. If the item already
exists, say so and do not change it. If the new sighting makes the description better or changes the
`worth` decision, edit that file in place. Do not add a second file.

Create `docs/backlog/` if it does not exist. Do this after the branch check above, never before it.

When you have written the files, read `git diff --cached --name-only` before you offer anything. At that
point, nothing is staged yet, so all that it lists is pre-existing. This includes a different backlog file
from an earlier run. If it lists anything, do not commit. Report what is staged and let the user resolve
it, because a plain `git commit` adds it together with the item. If the index is empty, offer the next
step with **AskUserQuestion**. Stage the exact paths that this invocation created or edited, not the
directory. An item together with the other changes of the run breaks the rule below. Never commit without
that answer. Offer the commit and the push together. A backlog item is notes with no code. If you do not
push it, it is not visible from other machines. Thus, the push is a part of the filing, not an upsell.

## Rules

- **Never post a backlog item to a PR, MR, or issue thread** unless the user explicitly asks. These are the
  cleanup notes of the maintainer. On the change of a contributor, they seem to be scope pressure.
- **Never auto-commit** an item file. Never commit it together with unrelated work.
- **Do not fix an item without being asked.** Permission to read the backlog is not permission to work it.
- **Prefer deleting to demoting** for an item that nobody will ever do and whose reasoning nobody needs.
  Say so and offer to drop it. This rule does not apply to a `no` that still prevents a rediscovery. Keep
  that item.
