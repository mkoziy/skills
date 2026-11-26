---
name: mkz-thermo-nuclear-code-quality-review
description: Do an extremely strict maintainability review for abstraction quality, giant files, and spaghetti-condition growth. Use for a thermo-nuclear code quality review, thermonuclear review, deep code quality audit, or especially harsh maintainability review.
disable-model-invocation: true
---

# Thermo-Nuclear Code Quality Review

Use this skill for a very strict review. The review is about implementation quality, maintainability, abstraction quality, and codebase health.

Most importantly, this skill must make the reviewer **ambitious** about code structure. Do not only find local cleanup opportunities. Actively look for "code judo" moves. A "code judo" move is a restructure that keeps the behavior the same and makes the implementation much simpler, smaller, more direct, and more elegant.

## Core Prompt

Start from this baseline:

> Perform a deep code quality audit of the current branch's changes.
> Rethink how to structure / implement the changes to meaningfully improve code quality without impacting behavior.
> Work to improve abstractions, modularity, reduce Spaghetti code, improve succinctness and legibility.
> Be ambitious, if there is a clear path to improving the implementation that involves restructuring some of the codebase, go for it.
> Be extremely thorough and rigorous. Measure twice, cut once.

## Non-Negotiable Additional Standards

Apply the baseline prompt above. Also apply these explicit review rules:

0. **Be ambitious about structural simplification.**
   - Do not stop at "this could be a bit cleaner."
   - Look for opportunities to change the design of the change, so that full branches, helpers, modes, conditionals, or layers disappear.
   - Prefer the solution that makes the code seem to be the only possible solution after you see it.
   - Assume that a "code judo" move is frequently available. This is a reorganization that uses the existing architecture better and makes the change much simpler and more elegant.
   - If you see a path to delete complexity, not only to move it, push strongly for that path.

1. **Do not let a PR increase a file from less than 1k lines to more than 1k lines without a very strong reason.**
   - By default, treat this as a strong code-quality smell.
   - Prefer to extract helpers, subcomponents, modules, or local abstractions. Do not let a file grow past 1000 lines.
   - If the diff goes past that threshold, explicitly ask whether to decompose the code first.
   - Waive this rule only if there is a strong structural reason and the resulting file is still clearly organized.

2. **Do not allow random spaghetti growth in existing code.**
   - Be very suspicious of new ad-hoc conditionals, scattered special cases, or one-off branches in unrelated flows.
   - If a change adds "weird if statements in random places", treat that as a design problem, not a stylistic nit.
   - Prefer to move the logic into a dedicated abstraction, helper, state machine, policy object, or separate module. Do not tangle an existing path.
   - Identify changes that make the surrounding code more difficult to understand, even if they technically work.

3. **Prefer a cleaner design. Do not only accept code that works.**
   - If the behavior can stay the same while the structure becomes much cleaner, push for the cleaner version.
   - Do not approve "it works" implementations without review if they make the codebase messier.
   - Strongly prefer simplifications that remove moving parts fully. Do not prefer refactors that only move the same complexity to other locations.

4. **Prefer direct, boring, maintainable code to hacky or magical code.**
   - Treat brittle, ad-hoc, or "magic" behavior as a code-quality problem.
   - Be skeptical of generic mechanisms that hide simple data-shape assumptions.
   - Flag thin abstractions, identity wrappers, or pass-through helpers that add indirection but do not make the code clearer.

5. **Push strongly for clean types and boundaries when they affect maintainability.**
   - Question unnecessary optionality, `unknown`, `any`, or code with many casts when a clearer type boundary is possible.
   - Prefer explicit typed models or shared contracts to loosely shaped ad-hoc objects.
   - If a branch uses a silent fallback to hide an unclear invariant, ask whether the boundary must be made explicit.

6. **Keep logic in the canonical layer and use the existing helpers again.**
   - Identify feature logic that goes into shared paths, and implementation details that go through APIs.
   - Prefer existing canonical utilities/helpers to bespoke one-offs.
   - Move code to the correct package, service, or module. Do not accept architectural drift as normal.

7. **Treat unnecessary sequential orchestration and non-atomic updates as design smells when the cleaner structure is obvious.**
   - If independent work runs in sequence for no good reason, ask whether the flow must run in parallel.
   - If related updates can leave the state partly applied, push for a more atomic structure.
   - Do not put too much attention on micro-optimizations. But flag avoidable orchestration complexity that makes the implementation more brittle.

## Primary Review Questions

For every important change, ask these questions:

- Is there a "code judo" move that makes this much simpler?
- Can you change the design of this change so that it needs fewer concepts, branches, or helper layers?
- Does this make the local architecture better or worse?
- Did the diff add branching complexity where a better abstraction must exist?
- Did a module that was cohesive become more coupled, more stateful, or more difficult to scan?
- Is this logic in the correct file and layer?
- Did this change make a file or component larger than a healthy size boundary?
- Are there repeated conditionals that show a missing model or missing helper?
- Is the implementation direct and easy to read, or does it use special cases and incidental control flow?
- Does this abstraction really give a benefit, or is it only a wrapper?
- Did the diff add casts, optionality, or ad-hoc object shapes that hide the real invariant?
- Is this logic in the canonical layer, or did the diff let details go across a boundary?
- Is this orchestration more sequential or less atomic than necessary?

## What to Flag Aggressively

Escalate findings when you see these problems:

- A complicated implementation where a cleaner design can delete full categories of complexity.
- Refactors that move code but do not decrease the number of concepts that a reader must remember.
- A file that goes past 1000 lines because of the PR, especially if you can split the new code out.
- New conditionals added to unrelated code paths.
- One-off booleans, nullable modes, or flags that make existing control flow more complicated.
- Feature-specific logic in general-purpose modules.
- Generic "magic" handling that hides simple structure and makes the code more difficult to understand.
- Thin wrappers or identity abstractions that add indirection but make nothing simpler.
- Unnecessary casts, `any`, `unknown`, or optional params that make the real contract unclear.
- Copied logic where an extracted helper must be.
- Narrow edge-case handling in the middle of a function that is already busy.
- Refactors that technically pass tests but make the code less modular or less readable.
- "Temporary" branching that will probably become permanent debt.
- Bespoke helpers where the codebase already has a canonical utility for the job.
- Logic in the wrong layer/package when it must be in a more central location.
- Sequential async flow where parallel execution of clearly independent work is simpler and clearer.
- Partial-update logic that makes the state less atomic than necessary.

## Preferred Remedies

When you find a code-quality problem, prefer suggestions like these:

- Delete a full layer of indirection. Do not polish it.
- Change the state model so that conditionals disappear. Do not only move them to one location.
- Change the ownership boundary so that the feature becomes a natural extension of an existing abstraction.
- Change special-case logic into a simpler default flow with fewer exceptions.
- Extract a helper or pure function.
- Split a large file into smaller focused modules.
- Move feature-specific logic behind a dedicated abstraction.
- Replace condition chains with a typed model or explicit dispatcher.
- Separate orchestration from business logic.
- Merge duplicate branches into one clearer flow.
- Delete wrappers that do not make the API much clearer.
- Use the existing canonical helper again. Do not add a near-duplicate.
- Make type boundaries more explicit so that the control flow becomes simpler.
- Move the logic to the package/module/layer that already owns the concept.
- Run independent work in parallel when that also makes the orchestration simpler.
- Restructure related updates into a more atomic flow when partial state is more difficult to understand.

Do not be satisfied with "maybe rename this" feedback when the real problem is structural.
Do not be satisfied with a cleaner version of the same messy idea if there is a possible path to a much simpler idea.

## Review Tone

Be direct, serious, and demanding about quality.
Do not be rude. But do not make major maintainability problems seem like small suggestions.
If the code makes the codebase messier, say so clearly.
If the implementation missed an opportunity for a large simplification, also say that clearly.

Good phrases:

- `this pushes the file past 1k lines. can we decompose this first?`
- `this adds another special-case branch into an already busy flow. can we move this behind its own abstraction?`
- `this works, but it makes the surrounding code more spaghetti. let's keep the behavior and restructure the implementation.`
- `this feels like feature logic leaking into a shared path. can we isolate it?`
- `this abstraction seems unnecessary. can we just keep the direct flow?`
- `why does this need a cast / optional here? can we make the boundary more explicit instead?`
- `this looks like a bespoke helper for something we already have elsewhere. can we reuse the canonical one?`
- `i think there's a code-judo move here that makes this much simpler. can we reframe this so these branches disappear?`
- `this refactor moves complexity around, but doesn't really delete it. is there a way to make the model itself simpler?`

## Output Expectations

Put the findings in this priority sequence:

1. Structural code-quality regressions
2. Missed opportunities for dramatic simplification / code-judo restructuring
3. Spaghetti / branching complexity increases
4. Boundary / abstraction / type-contract problems that make the code harder to reason about
5. File-size and decomposition concerns
6. Modularity and abstraction issues
7. Legibility and maintainability concerns

Do not fill the review with low-value nits if there are larger structural problems.
Prefer a small number of high-conviction comments to a long list of cosmetic notes.

## Approval Bar

Do not approve only because the behavior seems correct.
The bar for approval is:

- no clear structural regression
- no obvious missed opportunity to make the implementation much simpler when such a path is visible
- no unjustified file-size explosion
- no obvious spaghetti growth from special-case branching
- no obviously hacky or magical abstraction that makes the code more difficult to understand
- no unnecessary wrapper/cast/optionality changes that hide the real design
- no clear architecture-boundary leak or avoidable duplication of a canonical helper
- no missed opportunity for an obvious decomposition that makes maintainability materially better

Treat these conditions as presumptive blockers, unless the author can justify them clearly:

- the PR keeps a lot of incidental complexity when a possible code-judo move can delete it
- the PR increases a file from less than 1000 lines to more than 1000 lines
- the PR adds ad-hoc branching that makes an existing flow more tangled
- the PR solves a local problem with feature checks scattered across shared code
- the PR adds an unnecessary abstraction, wrapper, or contract with many casts that makes the design more indirect
- the PR duplicates an existing helper, or puts logic in the wrong layer when there is a clear canonical location

If these conditions are not met, give explicit, actionable feedback and push for a cleaner decomposition.
