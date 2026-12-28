---
name: architecture-by-implication
description: Find architecture decisions the system needed and nobody consciously made.
disable-model-invocation: true
---

# Architecture by Implication

Every system has an architecture. Here **nobody chose it**: it emerged from isolated changes, framework defaults and the taste of whoever was coding. It ships fast and works for small systems, then fails when the system needs characteristics (availability, consistency, scalability) nobody considered.

Audit the path the user gave, or the whole project.

## Applies when

The system shows a need that defaults do not cover: payments, strict consistency, high load, sensitive data, or several teams in the same code. For a small, simple system, not thinking about architecture is the right call, and the verdict is `not applicable`.

## Steps

1. **List the needs the code reveals**, each with a `file:line`: money moved, heavy reports beside critical flows, scaling settings, code ownership per team.
2. **Find what answers each need**: the code, setting or boundary that handles it, or the default left in its place. Done when every need has an answer or is marked `unanswered`, with where you searched.
3. **Look for signs of a choice**: ADRs, docs, comments that give a reason, commit messages that weigh options, tests or lint rules that protect a boundary, a rule followed consistently. In a shallow clone, say that history was unavailable.
4. **Classify each answer**: *decided* (a reason is recorded), *undocumented* (signs of a choice, but no recorded reason), or *undecided* (a default or an accumulation, with no sign of a choice and a need it does not meet). When the signs are thin, make it a question for the team.

## What counts as a finding

- A need left unanswered, or answered by a default that does not fit it.
- A module that gathers unrelated responsibilities, added in separate changes, because nothing says where each one belongs.
- A big decision, such as a new queue or database, that first appears in the code with no reason given anywhere.
- An undocumented decision that is expensive to reverse. This is a smaller issue: the way out is to record it.

A missing ADR alone is not a finding, and neither is a framework default that meets the need. Several competing solutions to the same problem belong to the `witches-brew` skill: here, only note where they are. The test: no fitting answer is this skill, too many answers is that one.

## Report

Write in the user's language, under 400 words:

- **Verdict**: `explicit`, `undocumented`, `implicit`, or `not applicable`. Use `implicit` only when at least one undecided answer has a real cost, which you name. Include a table: need, current answer, classification.
- **Evidence**: each finding as `file:line`, what happens there, and the concrete failure it allows. For something absent, cite the line that reveals the need.
- **Confidence**: high, medium or low, with what was sampled and what was left unread.
- **Way out**: the smallest change that resolves each finding, and what that change costs: list the characteristics the system needs, record the decision in a short ADR, protect it with a test. Never a big document.
- **Questions for the team**: whatever the code cannot answer, starting with "why is it like this?" for the undecided ones.

This is a read-only audit: leave the project's files as they are.

Background: https://tota1099.github.io/en/2026/12/22/architecture-by-implication-witches-brew/
