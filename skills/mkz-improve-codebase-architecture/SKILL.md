---
name: mkz-improve-codebase-architecture
description: Scan a codebase for deepening opportunities, report them as ranked candidates, then grill the user through the chosen one.
disable-model-invocation: true
allowed-tools: Read, Glob, Grep, Bash, Skill, Agent, AskUserQuestion
---

# Improve Codebase Architecture

Find **deepening opportunities**: places where a shallow module can become a deep module. This skill is a survey. It never changes code.

This skill uses two external skills. Both must be installed:

- `codebase-design` gives the vocabulary: **module**, **interface**, **depth**, **seam**, **adapter**, **leverage**, **locality**. Use these terms exactly in every candidate.
- `domain-modeling` gives the rules for `GLOSSARY.md` and ADRs.

If one skill is not available, stop and report the missing dependency.

Read `GLOSSARY.md` and the ADRs in `docs/adr/` for the area in scope. Name the modules with the glossary terms.

## Process

### 1. Scope

Deepening pays back only in code that changes. Decide where to look before you look.

- If the user named a direction (a module, a subsystem, a pain point), use it.
- If the user gave no direction, read `git log --oneline` for a long period. The paths that change most often are the hot spots.
- If the changes have no clear hot spot, widen the scope.

This step is complete when you can name the paths in scope and the reason for each path.

### 2. Explore

Spawn a subagent with a fresh context. Give it the scope and the glossary. Tell it to walk the code and to record the friction. Look for:

- A concept that needs many small modules to understand.
- A shallow module: its interface is nearly as complex as its implementation.
- A pure function that exists only for tests, while the real bugs are in the callers (no **locality**).
- Tightly coupled modules that leak across their seams.
- Code that is untested, or hard to test through its interface.

Apply the **deletion test** to each suspect module. Delete it in your head.

- The complexity moves behind a smaller interface: keep the candidate.
- The complexity spreads across the callers: keep the candidate.
- The complexity disappears: the module is a pass-through. Do not keep it as a deepening candidate.

This step is complete when each candidate has passed the deletion test and has files, friction, and evidence.

### 3. Report

Write the report in the conversation. Rank the candidates by strength.

For each candidate, write one card:

- **Files**: the modules in the candidate.
- **Problem**: the friction, with evidence from the code.
- **Solution**: what changes, in plain words. Do not propose an interface.
- **Benefit**: the gain in **locality** and **leverage**, and the tests that become simpler.
- **Before / After**: one Mermaid diagram for each state.
- **Strength**: `Strong`, `Worth exploring`, or `Speculative`.

Use the glossary terms for the domain and the `codebase-design` terms for the structure.

A candidate can contradict an ADR. Show it only when the friction is large enough to reopen the ADR. Mark it: `contradicts ADR-NNNN, but worth reopening because ...`.

If all candidates are `Speculative`, say that the codebase has no real finding.

End with a **Top recommendation**: the first candidate to do, and the reason.

This step is complete when every candidate has all six card fields. Then ask: "Which candidate do you want to explore?" Stop. Wait for the answer.

### 4. Decide

When the user picks a candidate, invoke `mkz-grill-with-docs` on it. Cover the constraints, the dependencies, the shape of the deepened module, what sits behind the seam, and which tests survive.

Let the session record these changes as the decisions settle:

- A deepened module named after a concept that is not in `GLOSSARY.md`: add the term.
- A fuzzy term that the session sharpens: update `GLOSSARY.md`.
- A rejection with a lasting reason: offer an ADR. Ask: "Do you want an ADR, so that future reviews do not suggest this again?" Skip short-lived reasons.
- A request for alternative interfaces: invoke `codebase-design` and use its design-it-twice pattern.

The output of this step is a decision, not a diff. Tell the user to take the decision to a plan (`mkz-make`) in a new session. Use one candidate for each session.
