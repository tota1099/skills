---
name: transaction-boundaries
description: Find database transactions that pretend to cover work done outside the database.
disable-model-invocation: true
---

# Transaction boundaries

ACID ends at the edge of one database. Work beyond that edge follows BASE: the parts disagree for a while, and the system has to converge or compensate on its own.

Audit the path the user gave, or the whole project.

## Applies when

The code writes to a database and also calls something outside that database: an HTTP API, a payment provider, a second database, e-mail. Otherwise the verdict is `not applicable`.

Publishing to a broker or job queue belongs to the `outbox` skill; here, only note where it happens.

## Steps

1. **Find every transaction**, explicit and implicit. ORM lifecycle callbacks that run before commit (`after_create`, `after_save` in Rails) are inside one.
2. **Follow each transaction down** to everything it reaches, through services and clients. Done when every transaction is marked `local only` or `crosses the edge`, or is listed as unread. Also list the flows that write locally and call outside before or after the transaction: moving the call out does not close the gap. Mark those `crosses the edge` too.
3. **For each crossing, play three failures**: the external call succeeds and the transaction rolls back; the call times out with an unknown result; the process dies between the two.
4. **Look for the handling**: idempotency keys, an intermediate state (`pending`), compensation, reconciliation.

## What counts as a finding

- An external side effect inside a transaction whose rollback cannot undo it, with no handling for the three failures.
- A timeout treated as a failure when the remote side may have succeeded.
- A multi-service flow with no intermediate state and no compensation or reconciliation.
- A strict rule, such as an account balance, that depends on eventually consistent data.

An external read inside a transaction is a smaller issue: it holds the connection and locks while waiting. Report it separately. A crossing with handling for all three failures is well applied, so say so.

## Report

Write in the user's language, under 400 words:

- **Verdict**: `sound`, `at risk`, or `not applicable`. Rank findings by what goes wrong for the business (a customer charged twice outranks a repeated e-mail).
- **Evidence**: each finding as `file:line`, what happens there, and the concrete failure it allows.
- **Confidence**: high, medium or low, with what was sampled and what was left unread.
- **Way out**: the smallest change that resolves each finding, and what that change costs.
- **Questions for the team**: whatever the code cannot answer.

This is a read-only audit: leave the project's files as they are.

Background: https://tota1099.github.io/en/2026/12/15/acid-base-architecture-quantum-events-messages/
