---
name: mkz-tdd
description: Test-driven development. Use when the user wants to build a feature or fix a bug test-first, mentions "red-green-refactor", or wants integration tests.
allowed-tools: Read, Glob, Grep, Bash, Edit, Write, Skill, AskUserQuestion
---

# Test-Driven Development

TDD is the red → green loop. This skill defines what a good test is, where tests go, the anti-patterns, and the rules of the loop. Read all sections before the first cycle. Apply them in every cycle.

Read `GLOSSARY.md` (if it exists), so that test names use the domain terms. Obey the ADRs in the area that you change.

## What a good test is

A good test verifies behavior through a public interface. It does not verify implementation details. The code can change completely, and the test stays valid.

A good test reads like a specification: "user can checkout with valid cart". It has these properties:

- It describes WHAT the code does, not HOW.
- It uses the public interface only.
- It survives a refactor.
- It has one logical assertion.

```typescript
test("user can checkout with valid cart", async () => {
  const cart = createCart();
  cart.add(product);
  const result = await checkout(cart, paymentMethod);
  expect(result.status).toBe("confirmed");
});
```

## Seams: where tests go

A **seam** is the public boundary where you observe behavior without access to the internals. Tests live at seams only.

Before you write a test, do these steps:

1. Write down the seams under test. For each seam, add one line: what it catches and what it misses.
2. Ask the user to confirm the seams with `AskUserQuestion`: "What is the public interface, and which seams do we test?"
3. Write tests at the confirmed seams only.

This step is complete when the user has confirmed every seam. The seams put the test effort on the critical paths and on the complex logic, not on each edge case.

If the shape of the interface is in question, invoke `codebase-design` for the vocabulary (module, interface, depth, seam, adapter, leverage, locality). It is a reference, not a session to run. If it is not available, stop and report the missing dependency.

## Anti-patterns

- **Implementation-coupled**: the test mocks internal collaborators, tests private methods, or asserts on call counts and call order. The test also verifies through a side channel, for example a database query instead of the interface. The tell: the test breaks in a refactor with no change in behavior.
- **Tautological**: the expected value is computed in the same way as the code. The test passes by construction and never disagrees with the code. Take expected values from an independent source: a literal, a worked example, or the spec.
- **Horizontal slicing**: all tests first, then all code. Bulk tests verify imagined behavior and commit you to a test structure before you understand the implementation. Work in **vertical slices**: one test, one implementation, then repeat. Each test is a **tracer bullet** that uses what the last cycle taught you.

```typescript
// Implementation-coupled: bypasses the interface
const row = await db.query("SELECT * FROM users WHERE name = ?", ["Alice"]);
expect(row).toBeDefined();

// Through the interface
const user = await createUser({ name: "Alice" });
expect((await getUser(user.id)).name).toBe("Alice");

// Tautological: the expected value restates the code
expect(calculateTotal(items)).toBe(items.reduce((s, i) => s + i.price, 0));

// Independent literal
expect(calculateTotal([{ price: 10 }, { price: 5 }])).toBe(15);
```

## Mocking

Mock only at system boundaries:

- External APIs (payment, email)
- Databases (prefer a test database)
- Time and randomness
- The file system (sometimes)

Do not mock your own classes, your own modules, or any collaborator that you control.

Design a boundary so that it is easy to mock:

- **Inject the dependency.** Use `processPayment(order, paymentClient)`, not `new StripeClient(...)` inside the function.
- **Use SDK-style functions.** Give each external operation its own function (`getUser`, `getOrders`). Do not use one generic `fetch(endpoint, options)`. Then each mock returns one shape, and the mock has no conditional logic.

## Rules of the loop

- **Red before green.** Write the failing test first. Then write only the code that passes it. Do not add code for future tests.
- **One slice at a time.** Each cycle has one seam, one test, and one minimal implementation.
- **Run the test.** The red step is complete when you have seen the test fail for the right reason. The green step is complete when the test passes.
- **Refactor outside the loop.** Refactoring belongs to the review stage, not to the red → green cycle.
