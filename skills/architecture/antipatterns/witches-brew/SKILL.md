---
name: witches-brew
description: Find places where the same kind of problem is solved in several ways with no criteria for choosing.
disable-model-invocation: true
---

# Witches' Brew

Also known as design by committee: **everybody decides** and nobody owns the overall vision, so the system gets a bit of every idea. No single choice is bad. The antipattern is the mix without criteria: to change a flow, you must first learn which style that piece uses, and nobody knows why.

Audit the path the user gave, or the whole project.

## Applies when

The project is large enough to solve the same kind of problem in several places. Otherwise the verdict is `not applicable`.

## Steps

1. **Inventory the solutions per kind of problem**: business logic structure, background jobs, HTTP clients, API style, data access, communication between services. Start from the dependency manifests, then confirm real use in the code. Done when each kind has its solutions, with a usage count and one `file:line` for each.
2. **Keep the kinds with two or more solutions in use**, and check that they really solve the same problem.
3. **Look for the criteria**: an ADR, guide, lint rule or comment that says when to use each, or a split the code follows consistently (REST for public APIs, GraphQL for the app).
4. **Look for the direction** in git history: whether new code uses one solution while the others shrink. In a shallow clone, say that history was unavailable.

## What counts as a finding

- Two or more solutions to the same problem, all still receiving new code, with no criteria written or visible.
- One flow that crosses several styles, so changing it requires knowing all of them.
- Services that talk over synchronous calls, events and a shared database with no rule for when to use each.
- A declared standard that new code ignores with no recorded reason.

Diversity with a reason is healthy: a different language for a service with heavy concurrency, for example. These are not findings either: a migration under way in which new code follows the standard, an installed library nobody uses, or styles with different jobs, such as events and synchronous calls for different needs.

A need with no fitting answer, or a single solution nobody justified, belongs to the `architecture-by-implication` skill: here, leave it out. The test: too many answers is this skill, no fitting answer is that one.

## Report

Write in the user's language, under 400 words:

- **Verdict**: `coherent`, `converging`, `incoherent`, or `not applicable`. Use `converging` when a standard exists and new code follows it. Include a table of the kinds with two or more solutions: solutions, usage, criteria found.
- **Evidence**: each finding as `file:line` for every competing solution, what happens there, and the concrete failure or cost it causes.
- **Confidence**: high, medium or low, with what was sampled and what was left unread.
- **Way out**: the smallest change that resolves each finding, and what that change costs: pick the default that fits the characteristics the system needs, allow exceptions through an ADR, and migrate old code only when someone touches it. Never a full rewrite.
- **Questions for the team**: whatever the code cannot answer, such as who has the final word on architecture.

This is a read-only audit: leave the project's files as they are.

Background: https://tota1099.github.io/en/2026/12/22/architecture-by-implication-witches-brew/
