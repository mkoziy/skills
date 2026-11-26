---
name: mkz-dialectic
description: Prove and counter-prove a statement with parallel agents to remove confirmation bias. Use when someone says "dialectic", "prove/disprove", "stress test this claim", "is this really true", "argue both sides", or when a statement needs objective analysis from opposing viewpoints.
argument-hint: '<statement to analyze>'
allowed-tools: Bash, Read, Grep, Glob, Task, AskUserQuestion
disable-model-invocation: true
---

# Dialectic Analysis

Objective analysis of a statement. Run two agents with opposite goals in parallel, then synthesize their findings.

## Process

### Step 1: Launch Parallel Agents

**CRITICAL: Both Task tool calls MUST be in a single message, so that they run in true parallel.** Do NOT use run_in_background. Do NOT launch them one after the other. Foreground agents in the same message run in parallel and block until both are complete.

**Agent 1 (Thesis)** — find all POSITIVE evidence:
- what works well, improvements, correct patterns
- supporting facts, proof that the statement is TRUE
- benefits, strengths, successful outcomes

**Agent 2 (Antithesis)** — find all NEGATIVE evidence:
- what is problematic, issues, risks, anti-patterns
- edge cases, proof that the statement is FALSE
- weaknesses, failure modes, hidden costs

When the agents analyze code, both agents must give specific file paths and line numbers.

### Step 2: Synthesize

After both agents are complete, synthesize their findings into an objective conclusion:
- compare the evidence from the two sides
- identify where thesis and antithesis agree (this is the strongest signal)
- record the conflicts that are not resolved

### Step 3: Verify

**CRITICAL** — after you show the synthesis, verify it against the actual implementation:
- read the specific files and line numbers that the two agents refer to
- make sure that the evidence they cite actually exists in the codebase
- make sure that the implementation flow agrees with their claims
- make sure that the synthesis correctly shows the actual code context
- identify incorrect interpretations or missing context in the agent reports
- if the verification shows errors, change the synthesis

## Use Cases

**Architecture decisions:**
```
/dialectic this microservice split improves maintainability
```

**Bug analysis:**
```
/dialectic the connection pool fixes the timeout issue
```

**Performance claims:**
```
/dialectic caching reduced database load by 80%
```

**Refactoring safety:**
```
/dialectic extracting this interface simplifies testing
```

**Code review:**
```
/dialectic this implementation is thread-safe
```

**Review changes:**
```
/dialectic review the changes in server.go
```

## Key Principles

- **Eliminate confirmation bias** — when you examine the two sides at the same time, you do not fix on the first conclusion
- **Evidence-based** — the agents must cite specific files, lines, and facts, not general claims
- **Verification required** — verify the synthesis against the actual code before you show it
- **Objective conclusion** — the goal is the truth, not a win for one side
