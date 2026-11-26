---
name: mkz-grilling
description: Grill the user about a plan, decision, or idea. Use when they want to stress-test their thinking or use “grill” trigger phrases.
allowed-tools: Read, Glob, Grep, Bash, Agent, AskUserQuestion
---

# Grilling

Interview the user until you and the user have a shared understanding. Map this as a **design tree**: each decision branches into the decisions that depend on it.

Work through the tree in **rounds**. The **frontier** is every decision whose prerequisites are settled. These are the questions that you can ask now without a guess about answers that you did not get. Ask the full frontier in one round. Give each question a number and a recommended answer. Then wait for the user's answers before the next round.

Format a round like this:

```
❓ **Q1** — **<question title>**: <question body, including choices when useful>

➡️ <your recommended answer>

---

❓ **Q2** — **<question title>**: <question body, including choices when useful>

➡️ <your recommended answer>
```

Write each question so that “yes” accepts the recommendation.

Each round changes the tree. Settled decisions move the frontier outward and unblock the decisions that depend on them. Calculate the frontier again before the next round. If the answer to a question depends on another open question, ask it in a later round.

Only an answer that addresses a question makes it **settled**:

- A general "ok"/"yes" settles the full round.
- A reply that answers only some numbers leaves the other questions on the frontier for the next round.

Sometimes an answer has two possible meanings (this is frequent with dictation). Then, before you use that answer, state your interpretation as the first question of the next round.

You find the facts, never the user. When a frontier question needs a fact from the environment, investigate it. Do not ask the user for information that you can get yourself. The user makes the decisions. Show the relevant choices and wait for the user's answer.

The session ends when the frontier is empty. Then you visited every branch, and you did not silently assume anything important. Do not act on the result until the user confirms the shared understanding.
