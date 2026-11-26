---
name: mkz-learn
description: Update the project CLAUDE.md with strategic knowledge that this session found — or CLAUDE.local.md when the discovery is specific to one developer or one checkout and that file already exists. Follow any memory-placement guidance that the project defines; do not override it. Use when the user says "learn", "save knowledge", "update claude.md", "capture learnings", or at the end of significant work sessions. The commit skill also uses this skill to capture knowledge before a commit.
allowed-tools: Read, Edit, Glob, AskUserQuestion
disable-model-invocation: true
---

# Learn

Review the history of the current conversation. Find the strategic, reusable project knowledge that you must record in the project CLAUDE.md file. Some projects use the three-tier memory convention of Claude Code, which they show with a `CLAUDE.local.md` file. In such a project, write genuinely personal or environment-specific discoveries to that file instead.

## Analysis Process

1. **Review Session History**
   - Examine all files that you read and changed during this session
   - Find the patterns that you discovered while you worked on tasks
   - Record the architectural insights that you got when you explored the codebase

2. **Extract Strategic Knowledge**
   - Remove tactical details (bug fixes, specific implementations)
   - Focus on reusable patterns and the project structure
   - Find conventions and architectural decisions

3. **Categorize Findings**
   - Project architecture and structure
   - Data flow patterns
   - External service integrations
   - Project-specific conventions
   - Key dependencies and their purposes
   - Configuration patterns
   - Testing strategies
   - Build and deployment processes
   - Operational knowledge (debugging, DevOps)

## Destinations

This skill writes to one of two files in the project root:

- **`CLAUDE.md`** (project memory, committed, shared by the team) — the default destination. Use it for architecture, conventions, integration patterns, and all other knowledge that is useful to the full team.
- **`CLAUDE.local.md`** (local memory, gitignored personal overrides) — use it only when **both** conditions are true:
  1. `CLAUDE.local.md` already exists in the project (the project uses the three-tier memory convention).
  2. The discovery describes state that is specific to one developer or one checkout. It is not sufficient that the discovery *mentions* something personal: the knowledge itself must be meaningful only to the current developer on this machine. Examples: a tool-loading workaround that depends on the interpreter / runtime setup of this developer, a personal alias, a per-checkout env override.

  **Counter-example:** *"We keep credentials in `~/.aws/credentials`"* mentions a path in the user home, but it describes a convention for the full team. The path is an example, not per-developer state. Such notes go in the project CLAUDE.md. If you are not sure that a discovery is genuinely personal, use the project CLAUDE.md.

This skill never writes to the global `~/.claude/CLAUDE.md` of the user (user memory). It only reads that file to prevent duplicates of cross-project knowledge.

**Default for ambiguous cases: project CLAUDE.md.** Personal config in a committed file is a loud error, and reviewers find it quickly. Project-wide knowledge in a gitignored personal file is a silent error, and it becomes worse over time.

## What Qualifies

**INCLUDE** - Strategic discoveries from this session:
- Architectural patterns that you found while you worked
- Insights about the project structure that you got from navigation
- Conventions that you saw across multiple files
- Integration patterns that you discovered
- Configuration approaches that you identified
- Testing strategies that you observed
- Build/deployment processes that you encountered
- Performance optimizations that you found
- Security implementations that you discovered
- Operational knowledge:
  - Database locations and connection details for each environment
  - Useful queries that you discovered during debugging
  - Testing procedures and verification steps
  - Deployment workflows and commands
  - Log locations and monitoring endpoints
  - Environment-specific quirks and gotchas

**EXCLUDE** - Tactical work that is specific to the session:
- The specific bug that we fixed
- The specific feature that we implemented
- Temporary workarounds that we used
- One-off code changes
- TODO items that we encountered
- Historical context about changes

## Decision Criteria

For each discovery, ask yourself:
- "Will this help understand the project in 6 months?"
- "Is this a pattern that appears multiple times?"
- "Does this represent a project-wide convention?"
- "Would knowing this speed up future development?"
- "Would this save debugging time in the future?" (for operational knowledge)

## Workflow

### 1. Check for Existing Memory-Placement Guidance
Do this step before you apply the routing rules below. Scan these files for documented memory-placement guidance:
- the root `CLAUDE.md` of the project
- all `.claude/rules/*.md` files
- the global `~/.claude/CLAUDE.md` of the user
- all `~/.claude/rules/*.md` files

Examples of such guidance: a placement decision tree, an instruction to use a project-specific triage command, or specific destinations other than `CLAUDE.md` / `CLAUDE.local.md`. If such guidance exists, follow it: use the documented workflow, or put each discovery where its rules say. Do not use the defaults of this skill in that case. The remaining steps apply only when you find no such guidance.

### 2. Check Existing Memory Content
Read the current content of the project `CLAUDE.md`, `CLAUDE.local.md` (if present), and the global `~/.claude/CLAUDE.md` of the user. This prevents duplicates, including cross-project entries that the user memory already contains.

### 3. Early Exit if Nothing Found
If this session discovered no new strategic knowledge:
- Report "no new strategic knowledge to capture"
- Do NOT use the AskUserQuestion tool
- Stop the skill

### 4. Classify Each Discovery
For each discovery, find its destination with the [Destinations](#destinations) rules. The default is the project CLAUDE.md. Use `CLAUDE.local.md` only when both criteria are true (the file exists, and the content is personal) and the counter-example caveat does not apply.

### 5. New Knowledge to Add
Show the discovered knowledge in the format of the selected destination. Tag each block with its inferred file:
```markdown
## [Section Name] → project CLAUDE.md
- Discovery 1
- Discovery 2
```

### 6. User Confirmation with AskUserQuestion Tool

**CRITICAL**: Use the AskUserQuestion tool to let the user select item by item what to save.

Make the options from the discoveries:
- First option: "All knowledge" - save everything to its inferred destination
- Last option before custom: "None" - do not save anything
- Middle options: individual knowledge items (up to the 2-3 most significant items). Label each item with its inferred destination
- The user can always type a custom selection through "Other"

Example with 3 discoveries (2 project, 1 personal):
```yaml
question: "Which knowledge should I save?"
options:
  - label: "All (3 items)"
    description: "Save all discovered patterns to their inferred destinations"
  - label: "Service discovery pattern → project CLAUDE.md"
    description: "Project-wide convention for how modules find each other"
  - label: "Local toolchain variant → CLAUDE.local.md"
    description: "Per-checkout build runner override (only relevant on this machine)"
  - label: "None"
    description: "Skip saving, nothing worth keeping"
```

Example with 1 discovery:
```yaml
question: "Save this knowledge?"
options:
  - label: "Yes → project CLAUDE.md"
    description: "Save: [brief description of the discovery]"
  - label: "No"
    description: "Skip saving"
```

After the user selects:
- "All" -> save everything to its inferred destination
- "None" -> stop without saving
- Specific item -> save only that item, to the inferred destination in the label
- "Other" -> the user types a custom selection of **which discoveries** to save (comma-separated item names). The destinations are the ones in the labels. `"Other"` does NOT change a destination to an arbitrary path. To override a routing decision, the user must do one of these:
  - decline the auto-classification
  - edit the destination file manually
  - start the skill again with explicit instructions

## Important Guidelines
- Record only discoveries from this session that are genuinely new
- Do not duplicate content that is already in the project CLAUDE.md, `CLAUDE.local.md`, or the user CLAUDE.md
- Focus on the patterns that you observed, not on the specific code that you wrote
- Keep the descriptions short and actionable
- MUST use the AskUserQuestion tool for confirmation (not plain text questions)
- If you find no knowledge, stop early and do not ask
- **Follow the project- or user-level memory-placement guidance that you found in step 1** — do not override existing conventions with the defaults of this skill
