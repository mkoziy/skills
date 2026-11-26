---
name: mkz-diagnosing-bugs
description: Diagnosis loop for hard bugs and performance regressions. Use when the user says "diagnose"/"debug this", or reports that something is broken, throws, fails, or is slow.
---

# Diagnosing Bugs

This skill is a discipline for hard bugs. Skip a phase only when you have an explicit reason.

When you explore the codebase, read `GLOSSARY.md` (if it exists) to get a clear mental model of the related modules. Also examine the ADRs in the area that you change.

## Redact

This skill tells you to show commands, outputs, and captured artifacts. **Redact every secret first**: write `<REDACTED>` in its place. Build loops that use env vars, so that the credential stays in the environment and not in what you show. Captured artifacts contain auth headers: quote only the lines that contain the signal.

If the redacted output is not sufficient to diagnose the bug, say so and ask the user.

## Phase 1: Build a feedback loop

**This is the skill.** All other steps are mechanical. If you have a **tight** pass/fail signal for the bug (a signal that goes red on _this_ bug), you will find the cause. Bisection, hypothesis tests, and instrumentation all only use that signal. If you do not have a signal, you will not find the cause, however long you look at the code.

Put much more effort into this phase than into the other phases. **Be aggressive. Be creative. Do not stop.**

### Ways to construct one, in roughly this order

1. **Failing test** at a seam that reaches the bug: unit, integration, or e2e.
2. **Curl / HTTP script** against a running dev server.
3. **CLI invocation** with a fixture input. Diff stdout against a known-good snapshot.
4. **Headless browser script** (Playwright / Puppeteer) that drives the UI and asserts on DOM/console/network.
5. **Replay a captured trace.** Save a real network request / payload / event log to disk. Replay it through the code path in isolation.
6. **Throwaway harness.** Start a minimal subset of the system (one service, mocked deps). The harness runs the bug code path with a single function call.
7. **Property / fuzz loop.** If the bug is "sometimes wrong output", run 1000 random inputs and look for the failure mode.
8. **Bisection harness.** If the bug appeared between two known states (commit, dataset, version), automate "boot at state X, check, repeat". Then you can `git bisect run` it.
9. **Differential loop.** Run the same input through the old version and the new version (or through two configs). Diff the outputs.
10. **HITL bash script.** Use this only as the last resort. If a human must click, drive _them_ with `scripts/hitl-loop.template.sh`, so that the loop stays structured. The captured output comes back to you.

When you build the correct feedback loop, the bug is 90% fixed.

### Tighten the loop

Treat the loop as a product. When you have _a_ loop, **tighten** it:

- Can I make it faster? (Cache the setup, skip unrelated init, narrow the test scope.)
- Can I make the signal sharper? (Assert on the specific symptom, not on "didn't crash".)
- Can I make it more deterministic? (Pin time, seed RNG, isolate the filesystem, freeze the network.)

A 30-second flaky loop is only a little better than no loop. A 2-second deterministic loop is tight, and it is a very strong debugging tool.

### Non-deterministic bugs

The goal is not a clean repro. The goal is a **higher reproduction rate**. Loop the trigger 100×, parallelise, add stress, narrow the timing windows, and inject sleeps. You can debug a bug that fails 50% of the time. You cannot debug a bug that fails 1% of the time. Thus, continue to increase the rate until you can debug the bug.

### When you genuinely cannot build a loop

Stop and say so explicitly. List what you tried. Ask the user for:

- (a) access to an environment that reproduces the bug,
- (b) a redacted captured artifact (HAR file, log dump, core dump, screen recording with timestamps), or
- (c) permission to add temporary production instrumentation.

Do **not** continue to hypothesise without a loop.

### Completion criterion: a tight loop that goes red

Phase 1 is complete when the loop is **tight** and **red-capable**. You must be able to name **one command** (a script path, a test invocation, a curl). You must have **already run it at least once** (show the invocation and its output, redacted). The command must be:

- [ ] **Red-capable**: it drives the actual bug code path and asserts the **user's exact symptom**. Thus, it can go red on this bug and green after the fix. "Runs without erroring" is not sufficient; it must be able to _catch this specific bug_.
- [ ] **Deterministic**: it gives the same verdict on every run (for flaky bugs: a pinned, high reproduction rate, as above).
- [ ] **Fast**: seconds, not minutes.
- [ ] **Agent-runnable**: you can run it unattended. A human can be in the loop only through `scripts/hitl-loop.template.sh`.

If you find that you read code to build a theory before this command exists, **stop: a jump directly to a hypothesis is the exact failure that this skill prevents.** If you have no red-capable command, do not start Phase 2.

## Phase 2: Reproduce + minimise

Run the loop. Make sure that it goes red when the bug appears.

Confirm:

- [ ] The loop produces the failure mode that the **user** described, not a different failure that is near it. The wrong bug gives the wrong fix.
- [ ] The failure is reproducible across multiple runs (or, for non-deterministic bugs, reproducible at a rate that is sufficiently high to debug against).
- [ ] You captured the exact symptom (error message, wrong output, slow timing), so that later phases can verify that the fix actually addresses it.

### Minimise

When the loop is red, shrink the repro to the **smallest scenario that still goes red**. Cut inputs, callers, config, data, and steps **one at a time**. Run the loop again after each cut. Keep only the elements that are load-bearing for the failure.

The reason: a minimal repro makes the hypothesis space smaller in Phase 3 (fewer moving parts remain to suspect). It also becomes the clean regression test in Phase 5.

This step is complete when **every remaining element is load-bearing**: if you remove any one of them, the loop goes green.

Do not continue until you have reproduced **and** minimised the bug.

## Phase 3: Hypothesise

Make **3–5 ranked hypotheses** before you test any of them. If you make only one hypothesis, you anchor on the first plausible idea.

Each hypothesis must be **falsifiable**: state the prediction that it makes.

> Format: "If <X> is the cause, then <changing Y> will make the bug disappear / <changing Z> will make it worse."

If you cannot state the prediction, the hypothesis is only a feeling: discard it or make it sharper.

**Show the ranked list to the user before you test.** The user often has domain knowledge that changes the rank immediately ("we just deployed a change to #3"). The user can also know hypotheses that they already ruled out. This checkpoint costs little and saves much time. Do not wait for it: if the user is AFK, continue with your ranking.

## Phase 4: Instrument

Each probe must map to a specific prediction from Phase 3. **Change one variable at a time.**

Tool preference:

1. **Debugger / REPL inspection** if the env supports it. One breakpoint is better than ten logs.
2. **Targeted logs** at the boundaries that distinguish the hypotheses.
3. Never "log everything and grep".

**Tag every debug log** with a unique prefix, e.g. `[DEBUG-a4f2]`. Then the cleanup at the end is a single grep. Untagged logs stay in the code; tagged logs get removed.

**Perf branch.** For performance regressions, logs are usually the wrong tool. Do this instead:

1. Make a baseline measurement (timing harness, `performance.now()`, profiler, query plan).
2. Bisect.

Measure first, fix second.

## Phase 5: Fix + regression test

Write the regression test **before the fix**, but only if a **correct seam** for it exists.

At a correct seam, the test runs the **real bug pattern** as it occurs at the call site. Sometimes the only available seam is too shallow. Examples: a single-caller test when the bug needs multiple callers, or a unit test that cannot replicate the chain that triggered the bug. A regression test at such a seam gives false confidence.

**If no correct seam exists, that fact is the finding.** Record it. The codebase architecture prevents a test that locks down the bug. Flag this for the next phase.

If a correct seam exists:

1. Change the minimised repro into a failing test at that seam.
2. Make sure that it fails. If you forced the red with a change to code or to a fixture, `diff` against a pristine copy. This proves that the change is present before you trust the red.
3. Apply the fix.
4. Make sure that it passes.
5. Run the Phase 1 feedback loop again against the original (un-minimised) scenario.

## Phase 6: Cleanup

Do these before you declare the work done:

- [ ] The original repro does not reproduce anymore (run the Phase 1 loop again)
- [ ] The regression test passes (or the absence of a seam is documented)
- [ ] All `[DEBUG-...]` instrumentation is removed (`grep` the prefix)
- [ ] Throwaway prototypes are deleted (or moved to a clearly marked debug location)
- [ ] The commit / PR message states the hypothesis that was correct, so that the next debugger learns from it
