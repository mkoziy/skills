---
name: mkz-grill-with-docs
description: Stress-test a plan or design with an interview, and record the resulting ADRs and glossary. Use when the user asks to grill a design and document the decisions.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Skill, AskUserQuestion, Agent
---

# Grill with Docs

This skill uses two required skills:

1. Invoke `mkz-grilling` with the user's request. Complete its design-tree interview.
2. Critique the settled decisions before you save them.
   - Spawn a fresh-context subagent that runs `mkz-critique` on the decisions and on the evidence for each decision.
   - Tell the subagent to verify every factual claim (root cause, "X causes Y", "field Z carries the defect") against the code and data.
   - Give the confirmed findings back to the user as a grilling round.

   This step is complete when every claim behind a decision is verified or is explicitly labelled a hypothesis.
3. Invoke `domain-modeling` with the critiqued design. Record its ADRs and glossary before you return.

`domain-modeling` is an external dependency, and it must be installed. If it is not available, stop and report the missing dependency. Do not replace it with an improvised documentation workflow.

Return the decisions, and the paths to the docs that this session created, to the calling workflow.
