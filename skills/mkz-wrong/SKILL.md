---
name: mkz-wrong
description: Reset and evaluate again when the current approach does not work. Use when the user says "wrong", "this isn't working", "wrong approach", "start over", "try again", "bad direction", or when the current solution path has no way forward and needs a new perspective.
allowed-tools: Read, Grep, Glob, EnterPlanMode, AskUserQuestion
---

# Wrong — Reset and Re-evaluate

The current approach does not work as expected. Stop and examine the problem again from the beginning.

## Workflow

### Step 1: Re-analyze the Core Problem

State the problem in clear, simple words. What exactly do we try to solve?

### Step 2: Identify Missing Context

Find out what more information is necessary about:
- The existing codebase and its patterns
- Performance requirements or constraints
- Integration points with other systems
- Expected usage patterns or scale
- Any domain-specific requirements not yet mentioned

### Step 3: Propose Fresh Approaches

Suggest 2-3 alternative solutions that:
- Follow the project's best practices and idioms
- Agree with the style and architecture patterns of the existing code
- Are maintainable and testable
- Solve the exact problem without over-engineering
- Do not use shortcuts or hacks

### Step 4: Explain Trade-offs

For each proposed approach, briefly explain:
- Why this approach is correct for the problem
- What the main benefits and disadvantages are
- How it connects with the existing codebase

### Step 5: Recommend the Best Path Forward

Which approach is the most appropriate, and why?

## Requirements

- The solution must be ready for production, not a proof of concept
- The code must be idiomatic and follow the established patterns
- Include full tests with edge cases
- Give complete code that runs, with no placeholders
- Make sure that the solution is maintainable

**Ask clarifying questions before you continue.**
