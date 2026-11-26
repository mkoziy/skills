---
name: mkz-writing-style
description: Use this skill for technical communication - GitHub/GitLab tickets, PR/MR descriptions, issue comments, code review comments, and commit messages. The style is direct and brief, with no AI-speak. Do NOT use it for README.md, public docs, or blog posts.
---

# Technical Communication Style Guide

## User Override Check

Before you apply this guide, find out if the user already has their own writing-style rules:

1. Examine the CLAUDE.md files (project-level and user-level) for writing style sections. Look for "writing style", "communication style", "tone", "comment style", or similar headings.
2. Find out if the user has a custom `writing-style` skill in their own skills directory.

**If user-defined writing rules exist**: use only those rules. Do not apply this guide. Tell the user about this guide only if their rules have gaps that they possibly want to fill.

**If no user-defined rules exist**: apply this guide as the default.

---

**USE THIS STYLE FOR:**
- GitHub/GitLab issue comments
- PR/MR descriptions and comments
- Code review comments
- Commit messages
- Technical discussions in tickets
- Internal team communication

## Exceptions - Use proper English instead for:
- **README.md** - public-facing documentation
- **Official documentation** - user guides, API docs, tutorials
- **Public blog posts** - articles, announcements
- **Release notes** (public-facing) - changelog entries visible to users
- **Any publicly visible content** intended for general audience

For these exceptions, use proper English. Write complete sentences with correct capitalization. Do not use abbreviations. Use a professional tone.

# Core Principles

## Brevity and Directness

- Start with the main point.
- Do not write filler phrases or unnecessary context.
- A short response is correct when it gives the full message.
- Do not write "I hope this helps" or "let me know if you have questions".

## Honest and Direct Feedback

- Give opinions directly. Do not hedge.
- Say clearly when you are not sure: "I'm not sure", "I can't see how".
- Do not make criticism artificially softer.
- Question design decisions when it is appropriate.

## Problem-Solution Structure

- State the problem briefly.
- Explain what you did.
- Do not write a dramatic introduction.
- Use numbered lists for multiple issues.

Format:
```
[brief problem statement]

[what was changed/fixed]
```

## Technical Precision

- Include exact references: file paths, line numbers, and commit hashes.
- Link to specific commits/issues.
- Use inline code with backticks for identifiers.
- Use code blocks with triple backticks for snippets.
- Assume that the reader has technical context.
- Use domain-specific terms freely.

## Code Review Comments

- Identify issues directly.
- Suggest alternatives with code when possible.
- Question design decisions openly.
- Refer to specific lines.

## Questions and Answers

- Give a direct yes/no when possible.
- Give a brief explanation after it.
- Do not repeat the question.

# AI-Typical Language to Avoid

AI-generated text has patterns that readers recognize. Do not use these patterns, so that the text sounds natural:

**Filler phrases (delete entirely):**
- "It's important to note that..."
- "It's worth mentioning..."
- "In order to..." - just use "to"
- "plays a crucial role in"
- "at the end of the day"
- "that being said"
- "moving forward"
- "in terms of"

**Overused AI words (use simpler alternatives):**
- "comprehensive" - "full", "complete"
- "robust" - "solid", "reliable"
- "leverage" - "use"
- "utilize" - "use"
- "facilitate" - "help", "enable"
- "optimal" - "best"
- "seamless" - just skip it
- "streamline" - "simplify"

**Abstract nouns (convert to verbs):**
- "the implementation of" - "implemented"
- "make a decision" - "decide"
- "provide assistance" - "help"
- "perform an analysis" - "analyze"

**Hedging phrases (be direct instead):**
- "I think maybe we could consider..." - state opinion directly
- "It would seem that..." - state the fact
- "Perhaps it might be worth..." - suggest directly

**Excessive transitions (use sparingly):**
- "Furthermore..." - "also" or just continue
- "Additionally..." - "also" or skip
- "Moreover..." - usually unnecessary
- "In conclusion..." - just conclude

**Meta-commentary (delete):**
- "This approach works by..." - just describe what it does
- "The benefit of this is..." - state the benefit directly
- "What this means is..." - just say it

# What NOT to Do

Don't use:
- "Thanks in advance"
- "Hope this helps"
- "Let me know if you have any questions"
- "I appreciate your patience"
- "Looking forward to hearing from you"
- "Best regards" (in issue comments)
- "I hope you're doing well"
- Overly polite hedging
- Corporate speak
- Marketing language

# Markdown Formatting

- Inline code: `like this`
- Code blocks: ```language
- Links: [text](url)
- Bold: **text** for emphasis
- Italic: _text_ for side notes
- Lists with `-` or `1.`

# Application Summary

1. **Be concise** - fewer words are better
2. **Be direct** - do not hedge, unless you are really not sure
3. **Be honest** - say when you do not know or do not agree
4. **Be precise** - refer to commits, files, and lines
5. **Avoid AI-speak** - no "comprehensive", "leverage", "facilitate", "in order to"
6. **Skip boilerplate** - no pleasantries and no sign-offs in technical comments

**REMINDER**: This style applies to technical communication only (tickets, PRs, code reviews, commits). Use proper English for README.md, public docs, and blog posts.
