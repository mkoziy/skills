---
name: mkz-writing-for-agents
description: Writing documents for agents. Use when you create or edit skills, or change AGENTS.md or CLAUDE.md.
---

This is a reference for the writing of all documents that an agent reads: a skill, an `AGENTS.md` / `CLAUDE.md`, or a doc that the agent gets through a pointer. The packaging is different, but the writing is the same. The same levers make each document predictable: the agent follows the same _process_ on each run, but it does not make the same output.

When the document that you write is a skill, read [`SKILL-MECHANICS.md`](SKILL-MECHANICS.md) for frontmatter, invocation choice, and router skills.

## Context pointers

A **context pointer** is a reference in the context of the agent. It names some material that is not in context, and it contains the condition to get that material. A skill's description is one pointer. A line in `AGENTS.md` that names a doc is the same object. The _wording_ of the pointer, not its target, decides when the agent gets the material and how reliably. A necessary target behind a weakly worded pointer is a variance bug. Make the wording sharper first. Put the material inline only if the sharper wording fails.

A pointer does two jobs. It tells what the material is. It also lists the **branches** that must cause the agent to get the material. A branch is a distinct case that the document handles, so different runs follow different paths through it. Every word of an always-loaded pointer has a cost on every turn. Thus, prune the pointer even more strictly than the body:

- **Put the leading word first**: the pointer is where it does its triggering work.
- **One trigger per branch.** Synonyms that rename one branch are one branch written two times. Make them one, and keep only branches that are really distinct.
- **Remove identity that the body already contains.**

## The two loads

Every document and pointer that you add uses one of two budgets:

- **Context load** is the cost of always-loaded material on the window of the agent: an `AGENTS.md` line, a skill description, or anything that is in context on every turn. It uses tokens and attention, also when it does not trigger.
- **Cognitive load** is the cost on the human: which documents exist and when to use each. The human is the index. Do not try to make this cost minimal: it is the price of human agency. Use it where human judgement is important. Remove it where human judgement is not important.

Material that the agent gets only through a pointer does not add context load, but the line of the pointer has its own cost. Material with no pointer adds only cognitive load.

## Information hierarchy

A document contains two content types: **steps** (the ordered actions that the agent does) and **reference** (definitions, rules, and facts that the agent reads when necessary). You can mix the two freely. A document can be all steps (a recipe), all reference (the rules of a review, or this skill), or both. The core decision is where each piece goes on the **information hierarchy**. This is a ladder, sorted by how quickly the agent needs the material:

1. **In-file step** is the primary tier: what the agent does, in sequence.
2. **In-file reference** is what the agent reads when necessary. It is frequently a correctly flat peer-set (all the rules of a review on one rung). This arrangement is correct, and it is not a smell.
3. **Disclosed reference** is moved into a separate file. The agent gets it through a context pointer, and it loads only when the pointer triggers. It can be a sibling file in the same folder, or it can be fully external reference that is in any location and that any document can point to.

If you move too little down, the top becomes too large. If you move too much down, you hide material that the agent really needs. This tension is the full decision.

**Progressive disclosure** is the move down the ladder (out of the main file and behind a pointer) so that the top stays easy to read. It is not mainly a token optimisation: it is how you protect the hierarchy. Branching is the clearest disclosure test. Put inline what every branch needs. Move behind a pointer what only some branches need. When a document has steps, in-file reference that must be disclosed hides the steps. Then, the agent pays attention to the steps only by chance. This is a variance lever, not only a legibility lever.

**Co-location** is the companion inside the file. The ladder decides _how far down_ a piece goes. After that, co-location decides _what goes next to it_. Keep the definition, rules, and caveats of a concept under one heading, not in many locations. Then, when the agent reads one part, it also reads the parts next to it. The test: the document must read like documentation that somebody wrote for the agent. Grouped material reads that way. Scattered material does not. (This is different from duplication: duplication repeats one meaning in two locations. Scattering breaks one meaning into many locations.)

**Sprawl** is the failure mode here: a document that is too long, even when every line is live and unique. The attention becomes thin across the extra text, and you must keep each extra line relevant. The cure is the ladder. Disclose reference behind pointers. Split by branch or sequence, so that each path contains only what it needs.

## Steps and completion criteria

Every step ends on a **completion criterion**. This is the condition that tells the agent that the work is done. Two properties make it a lever:

- **Clarity**: can the agent tell done from not done? A vague bound ("understanding reached") causes **premature completion**: the agent ends the step before it is really done, because its attention goes to _being done_. The visible steps that come after (the **post-completion steps**) pull the agent forward. The clarity of the criterion resists this pull. Defend in this sequence:
  1. **Make the bound sharper first** (local and cheap).
  2. Only if the bound cannot be less fuzzy _and_ you see the rush, hide the later steps. To do this, split the sequence.

  Hiding works only across a real context boundary (a hand-off or a subagent dispatch). An inline call keeps the later steps in context and removes nothing.
- **Demand**: how much the criterion requires. "Every modified model accounted for" forces thorough work, but "produce a change list" does not. Demand causes **legwork**: the investigation that the agent does inside the work. Legwork is in the wording, not written as a separate step. Demand is not limited to steps: "every rule applied" controls a body of flat reference in the same way that "every step done" controls a sequence. This is how a document with only reference still has a bar for completeness.

The strongest criteria are both checkable and exhaustive.

## When to split

When you split one document into two, you use one of the two loads. Thus, split only when the cut is worth the cost:

- **By sequence**: split a series of steps where the post-completion steps make the agent rush the current step. When you keep them out of view, the agent does more legwork on the current task. Be careful of the opposite: when you merge sequences, each step can see the later steps, and this causes premature completion.
- **By invocation**, specific to skills: see [`SKILL-MECHANICS.md`](SKILL-MECHANICS.md).

## Leading words

A **leading word** is a compact concept that is already in the pretraining of the model. The agent thinks with it while it runs the document (_lesson_, _fog of war_, _tracer bullets_). Repeat it as a token, never as a sentence. Then, it collects a distributed definition and controls a large area of behaviour with the fewest tokens, because it uses priors that the model already has. You can make your own word if you define it clearly. But a new word uses no priors: you pay in definition tokens for what a pretrained word gives free. Try an existing word first.

It has two effects. In the body, it controls _execution_: the agent uses the same behaviour each time that the word occurs. Inside flat reference, it focuses attention on a class of thing to look for. In a pointer, it controls _invocation_: when the same word is in your prompts, your docs, and your codebase, the agent connects that shared language to the material and gets it more reliably.

Look for opportunities to refactor with leading words. Examples are a triad that is written in full at three locations, or a pointer that uses a sentence to suggest one idea. Each of these is a passage that you can make into one token:

- "fast, deterministic, low-overhead" → _tight_ (a _tight_ loop).
- "a loop you believe in" → _red_, turning a fuzzy gate into a binary observable state (the loop goes _red_ on the bug, or it doesn't).

You get two benefits: fewer tokens, and a sharper hook for the thinking of the agent. Assume that every document contains restatements that leading words can replace. Find them.

**Negation** is the failure mode next to this lever. A prohibition puts the prohibited behaviour into context and makes it _more_ available, not less. _Don't think of an elephant_, and the elephant is all there is. The negation is a weak modifier, and the strongly activated concept overrules it. Thus, the agent reads the prohibition partly as an instruction to do the thing. Write the **positive**: state the target behaviour ("write one-line comments"), so that you never write the prohibited behaviour. Use a prohibition only as a hard guardrail that you cannot write as a positive. Even then, put the positive target with it, so that attention goes to what to do.

## Pruning

- Keep each meaning in a **single source of truth**: one authoritative location, so that a change to the behaviour is an edit in one location. **Duplication** (the same meaning in more than one location) costs maintenance and tokens. It also makes a meaning more prominent on the ladder than its real rank. (It is the accidental opposite of a leading word, which repeats a token on purpose, never the meaning.)
- The **environment** is also a source of truth (`package.json` scripts, config files, the directory layout, `--help` output). A document that repeats it is a **cache**: a copy of a lookup. A cache is worth its load only when the lookup is expensive. Cache what the agent cannot find when it looks: the unwritten convention, the reason for a choice, the gotcha that no config shows. Leave the one-file and one-command lookups to the environment, where they cannot become stale.
- Check every line for **relevance**: is it still related to what the document does? A line loses relevance in two ways. It is never related to the task (only exposition, or a branch that you must disclose). Or, it becomes stale when the behaviour or world that it describes changes. Shorter documents are easier to keep relevant. Without a pruning discipline, the usual result is **sediment**: stale layers collect because an addition seems safe and a removal seems dangerous. Then, you must dig through them to find what is still live.
- Look for **no-ops** in each sentence: an instruction that the model already obeys by default has a load cost and says nothing. The test (does it change behaviour compared to the default?) is relative to the model, not to the reader. When two people disagree about a no-op, they disagree about the default. Settle it when you run the document, not by debate. When a sentence fails, delete the full sentence. Do not remove words from it. The test also grades leading words. A word that is too weak to overrule the default (_be thorough_ when the agent is already approximately thorough) is a no-op. The fix is a stronger word (_relentless_), not a different technique.
