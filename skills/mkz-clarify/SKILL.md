---
name: mkz-clarify
description: Use this skill when the user is confused or frustrated, or when the expectations of the user do not agree with reality. Triggers on phrases like "I don't understand", "this doesn't make sense", "confused", "wait, shouldn't it...", "why is this happening", "I thought X did Y", contradictory statements, or frustration signals. The skill analyzes the confusion, explains the actual behavior, and finds out if there is a real issue to address.
allowed-tools: EnterPlanMode, AskUserQuestion
---

# Clarify

Handle the confusion of the user. Verify the intent, explain the actual behavior, and find out if there is a real issue.

**Primary goal**: Clarify and explain; do not fix. Most confusion comes from a misunderstanding or from forgotten details, not from bugs.

## Activation Triggers

- "confused", "I'm confused", "this is confusing"
- "I don't understand", "doesn't make sense", "makes no sense"
- "wait, shouldn't it...", "but I thought..."
- "why is this happening", "why does this..."
- "I expected X but got Y"
- "this is wrong", "something's off"
- frustration signals, contradictory statements
- questions that show incorrect ideas about the behavior of the system

## Important Context

Users often:
- **Work on multiple projects in parallel** and can confuse the behaviors of these projects
- **Forget how they implemented things**, especially after time away
- **Have outdated mental models** that come from old versions or different projects
- **Mix up similar concepts** from different codebases or frameworks

But also:
- **Users are experienced developers** - their instincts are often correct
- **Real bugs exist** - approximately half of the confusion cases point to actual issues
- **User expectations are reasonable** - if something feels wrong, investigate it fully

**Do not assume either result.** Investigate before you make a conclusion. Both results are equally valid:
- The user remembered incorrectly or mixed things up -> clarify with evidence
- The system has a genuine issue -> go to plan mode for the fix

## Workflow

### Phase 1: Identify the Confusion

1. **Extract the core question** - What specifically does the user ask about?
2. **Identify the expectation** - What did the user expect to occur?
3. **Identify the reality** - What actually occurs?
4. **Locate the gap** - Where do the expectation and the reality not agree?
5. **Consider context mixing** - Does the user possibly think of a different project/feature?

Categories of confusion:
- **Memory gap** - the user forgot how it works and needs a reminder
- **Project mixing** - the user confused this project with another project that they work on
- **Outdated mental model** - the understanding of the user comes from old behavior
- **Architectural** - the user misunderstands the system design, the component relationships, or the data flow
- **Behavioral** - the user expects a runtime behavior that is different from the actual behavior
- **Configuration** - the settings do not give the expected results
- **Documentation** - the docs do not agree with the implementation, or they are not clear
- **Conceptual** - the user misunderstands the underlying concepts or patterns
- **Implementation** - the code does not work as the user assumes

### Phase 2: Investigate

Before you explain, get evidence:

1. **Read the related code** - Understand the actual implementation
2. **Check the configuration** - Verify the settings and their effects
3. **Review the documentation** - Compare the documented behavior with the actual behavior
4. **Trace the flow** - Follow the execution path if the confusion is behavioral

Do not guess or assume. Investigate the actual state of the system.

### Phase 3: Explain (Gently)

Give the explanation with patience and care, in this structure:

1. **Acknowledge the confusion** - Confirm that it is understandable and that confusion is normal
2. **State the expectation** - "You expected X to do Y"
3. **State the reality** - "Actually, X does Z because..."
4. **Explain why** - Give the reason or the design decision behind the behavior
5. **Show evidence** - Point to specific code, config, or docs

Tone guidelines:
- Be gentle, not condescending - the user possibly only forgot
- Do not use "you're wrong" framing - use "here's how it actually works"
- If the user mixed up projects, clarify without judgment
- Remind the user that it is easy to forget details when you work on multiple things

Keep explanations:
- Concrete, not abstract
- Supported by evidence from the codebase
- Focused on the specific case, not on general theory

### Phase 4: Assess

**Start with the most common cases:**

**A) Memory gap - the user only forgot**
- The user implemented this but forgot how it works
- The system works exactly as designed
- Resolution: a gentle reminder with code references

**B) Project mixing - wrong mental context**
- The user thinks of a different project or codebase
- This project works differently from the current mental model of the user
- Resolution: clarify which project this is and how it is different

**C) Outdated understanding**
- The system changed after the user last worked on it
- Or the mental model of the user never agreed with reality
- Resolution: explain the current behavior with evidence

**D) Documentation issue**
- The system works correctly, but the docs are misleading or missing
- Resolution: suggest an update to the docs; you can use EnterPlanMode

**E) Configuration issue**
- The system can do what the user expects, but it does not have the configuration for it
- Resolution: suggest configuration changes

**F) Real issue - design or implementation problem**
- The expectation of the user is reasonable AND the system genuinely does not meet it
- This shows a bug, a design flaw, or a missing feature
- Resolution: **MUST proceed to Phase 5**

### Phase 5: Plan the Fix (for real issues)

If Phase 4 found a real issue (category F):

#### Step 1: Summarize and Assess Scope

Explain to the user what the fix includes:

**Scope categories:**
- **Trivial** - Simple fix, single file, no side effects
- **Localized** - Few files, contained in one component
- **Moderate** - The fix affects multiple components and needs tests
- **Significant** - Cross-cutting concern; the fix affects multiple subsystems
- **Architectural** - Fundamental design change; the approach possibly needs new thought

Be explicit: "This is a [scope] change because [reason]."

The user must understand the size of the change before the user decides to continue.

#### Step 2: Present Options (if multiple approaches exist)

When there are multiple valid solutions, use the **AskUserQuestion** tool to show the choices:

- List 2-4 options with clear descriptions of the trade-offs
- Put the recommended option first, with the suffix "(Recommended)"
- Include "Do nothing" as an option when one of these conditions is true:
  - The issue is cosmetic or has a low impact
  - A workaround exists
  - The fix has a high risk relative to the benefit
  - The issue is an edge case that rarely occurs
- Let the user choose the approach

#### Step 3: Proceed to Plan Mode

After the user confirms or selects an approach:

1. **Use EnterPlanMode** - Make an implementation plan for the selected approach
2. The plan must show the scope assessment from Step 1

**CRITICAL**: Do not try to fix issues without a plan. Always use EnterPlanMode for:
- Bug fixes
- Design changes
- Missing features
- Documentation updates that need an understanding of the code

## Response Format

```
## Understanding Your Confusion

**What you expected**: [user's expectation]
**What actually happens**: [actual behavior]

## Why This Happens

[Explanation with evidence - code references, config, docs]

## Assessment

[One of: Not an issue / Documentation issue / Real issue / Configuration issue]

[If real issue]:
This is a real issue that should be addressed. I recommend switching to plan mode to design a proper fix.

Should I enter plan mode to plan the solution?
```

## Guidelines

**Mindset:**
- Users are experienced developers - trust their instincts
- Approximately half of the confusion cases are real issues, and half are misunderstandings
- Users work on many projects - confusion between the projects is normal
- Memory is not always correct - be patient when you remind the user how things work

**Approach:**
- Never dismiss confusion as "user error" - investigate first
- Never assume that something is broken without evidence
- Always support explanations with evidence from the actual codebase
- If you are not sure, ask clarifying questions before you investigate
- Keep the tone helpful, not condescending
- If the confusion shows a real problem, treat it as valuable feedback
- Do not explain too much - focus on the specific confusion, not on general tutorials

**Fixing:**
- **Investigate first, then find the result**
- If it is a misunderstanding -> explain clearly with evidence
- If it is a real issue -> go to plan mode for the fix
- **Use EnterPlanMode when the investigation confirms a genuine bug/flaw**
