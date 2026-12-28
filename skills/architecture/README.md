# Architecture

Skills that review a project's architecture. All of them are user-invoked: they run only when you type them (`disable-model-invocation: true`).

## Entry points

- **[architecture-review](./architecture-review/SKILL.md)**: Run every audit below in parallel sub-agents and consolidate the results.
- **[classify-decision](./classify-decision/SKILL.md)**: Label a decision as pattern, antipattern or pitfall in its context.

## Fundamentals

- **[architecture-quantum](./fundamentals/architecture-quantum/SKILL.md)**: Map what can really be deployed, scaled and fail independently.
- **[transaction-boundaries](./fundamentals/transaction-boundaries/SKILL.md)**: Find transactions that pretend to cover work done outside the database.
- **[events-vs-messages](./fundamentals/events-vs-messages/SKILL.md)**: Check that events and messages are used for what they mean.

## Patterns

- **[outbox](./patterns/outbox/SKILL.md)**: Find dual writes and check whether an outbox fits.

## Antipatterns

- **[architecture-by-implication](./antipatterns/architecture-by-implication/SKILL.md)**: Find decisions the system needed and nobody consciously made.
- **[witches-brew](./antipatterns/witches-brew/SKILL.md)**: Find the same kind of problem solved in several ways with no criteria.

## Adding an audit

1. Create `skills/architecture/<family>/<name>/SKILL.md`, where family is `fundamentals`, `patterns`, `antipatterns` or `pitfalls`.
2. Keep the `Applies when` and `Report` sections of the existing audits, with verdicts that fit the new one.

`architecture-review` finds new audits by folder, so it needs no change. Skills directly under `skills/architecture/` are not audits.
