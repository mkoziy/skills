# Skill mechanics

This is the skill-specific branch of [`writing-for-agents`](SKILL.md). It tells what changes when the document is a skill: the frontmatter, the invocation choice, and router skills. For all other parts of the writing, use the universal reference in `SKILL.md`.

## Invocation

There are two choices. Each choice trades one of the two loads for the other:

- A **model-invoked** skill keeps a `description`. Thus, the agent can start it autonomously, and other skills can get to it. You can still type its name: model-invocation always _includes_ user reach. A description only adds agent discovery. It never removes the reach of the human. The description is the top-level context pointer of the skill, and it must stay loaded at all times. It is permanent context load that you pay for discoverability. A model-invoked skill whose content is all reference is also one location for shared reference. A different skill can invoke it, so reference that many skills need stays in one location. Mechanics: omit `disable-model-invocation`. Write a model-facing description that contains the trigger branches (all the pointer-writing rules in `SKILL.md` apply).
- A **user-invoked** skill removes the description from the reach of the agent. Only the human who types its name can invoke it, and no other skill can. It has zero context load, but it uses cognitive load: you are the index that must remember that it exists. Mechanics: set `disable-model-invocation: true`. The `description` becomes human-facing: a one-line summary without trigger lists.

Select model-invocation only when the agent must get to the skill by itself, or a different skill must. If only a human starts it, make it user-invoked and pay no context load.

Shared reference that two user-invoked skills both need cannot be in either skill. They have no descriptions, so neither skill can start the other. Move the reference to a plain file outside the skill system: external reference that all skills can point to.

## Splitting by invocation

This is the invocation cut of splitting (the sequence cut is in `SKILL.md`). Split off a model-invoked skill in these conditions:

- You have a distinct leading word that must trigger it alone (a trigger word that you really use in your prompts).
- A different skill must get to it.

You pay context load for the new always-loaded description. Thus, that independent reach must be worth the cost.

## Router skills

User-invoked skills can increase past the number that you can remember. A **router skill** is the cure for that cognitive load. It is one user-invoked skill that names the other skills and tells when to use each. Thus, the human must remember one skill, not many. It can only give hints. It can never start the other skills, because user-invoked skills have no description, so only the human can get to them.
