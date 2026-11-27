# AGENTS.md

This repo is a collection of agent skills in `skills/`. Each skill has the prefix `mkz-`.

## Style for skills

- Before you create or edit a skill, load `mkz-writing-for-agents`.
- Write all text in ASD-STE100 Simplified Technical English. This includes the skill body, the description, comments, and commit messages.
- Use one term for one thing. Use one word with one meaning.
- Keep a procedure sentence to 20 words or fewer. Keep a descriptive sentence to 25 words or fewer. Keep a paragraph to 6 sentences or fewer.
- Write one instruction in each sentence. Use the imperative.
- Use the active voice and the simple tenses: present, past, future.
- Use simple, common verbs. Do not use idioms or slang.
- Do not omit articles, verbs, or connectors to make the text shorter.
- Use a vertical list for steps and for several conditions.
- In a warning, write the command first, then the reason.
- Keep code, commands, identifiers, paths, and quotes verbatim.
- Write the positive target behaviour. Use a prohibition only as a hard guardrail.

## Skill rules

- Name a skill `mkz-<name>`. The folder name and the `name` field are the same.
- Write a `description` that says what the skill does and when to use it.
- Add a row for each new skill to the table in `README.md`, with its portability mark.
- Write commit messages in the format `type(scope): subject`, for example `feat(skills): add mkz-create-issue`.
