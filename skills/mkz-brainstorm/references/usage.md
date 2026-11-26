# Brainstorm Usage

## Triggers

The brainstorm skill activates on:
- "brainstorm", "let's brainstorm"
- "deep analysis", "analyze this feature"
- "think through", "help me design"
- "explore options for"
- any request for a full analysis of changes, features, or architectural decisions

Start it directly with `/mkz-brainstorm`, or let it activate when it matches the intent.

## Workflow Phases

### Phase 1: Understand
- gets the project context (files, docs, recent commits)
- asks questions one at a time, and uses multiple choice when possible
- focuses on purpose, constraints, success criteria, integration points

### Phase 2: Explore Approaches
- proposes 2-3 different approaches with their trade-offs
- starts with the recommended option and the reason for it
- the user selects an approach before the skill continues

### Phase 3: Present Design
- divides the design into sections of 200-300 words
- validates each section with the user, one section at a time
- covers architecture, components, data flow, error handling, testing

### Phase 4: Next Steps
- **Write plan** — starts `/mkz-make` and gives it the brainstorm context
- **Plan mode** — goes into structured plan mode for detailed planning
- **Start now** — starts the implementation directly

## Examples

```
User: "let's brainstorm how to add caching to the API"
→ Phase 1: asks about cache scope, invalidation needs, performance goals
→ Phase 2: proposes in-memory LRU, Redis, HTTP cache headers
→ Phase 3: details selected approach section by section
→ Phase 4: user picks "Write plan" → /mkz-make runs with full context

User: "brainstorm a better error handling strategy"
→ Phase 1: examines current error patterns, asks about requirements
→ Phase 2: proposes error wrapping, custom types, sentinel errors
→ Phase 3: designs the selected approach incrementally
→ Phase 4: user picks "Start now" → implementation begins

User: "/mkz-brainstorm add my Go rules to user-level brainstorm rules"
→ asks what rules to add, writes to $CLAUDE_PLUGIN_DATA/brainstorm-rules.md
```

## Key Principles

- one question at a time — never send many questions together
- use multiple choice, not open questions, when possible
- YAGNI ruthlessly — remove unnecessary features from designs
- always examine 2-3 alternatives before you decide
- start with a recommendation, explain why, and let the user decide
- when you validate each section, you find misunderstandings early
