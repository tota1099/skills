---
name: outbox
description: Check whether database writes and published events or jobs can get out of step, and whether an outbox fits.
disable-model-invocation: true
---

# Outbox

The problem is the **dual write**: state is saved in the database and an event or job goes to a broker, with no transaction covering both. The outbox pattern writes the event to a table in the same database and transaction, and a separate worker publishes it.

Audit the path the user gave, or the whole project.

## Applies when

Some flow writes to a database and publishes to a broker or enqueues a job. Otherwise the verdict is `not applicable`.

## Steps

1. **Find where jobs and events are stored.** A queue in the application's own database, enqueued on the same connection and transaction, already works as an outbox. A separate database or Redis does not. Neither does an enqueue deferred until after the commit (`after_commit`, or `enqueue_after_transaction_commit` in Rails), even with a same-database queue. Read the configuration to settle it.
2. **List every dual write** and its order. Done when each publish or enqueue call in scope is classified:
   - *Published before or inside the transaction*: a rollback leaves an event about something that never happened, and a consumer may run before the commit.
   - *Published after the commit*: a crash in between loses the event.
   - *Covered*: outbox, same-database queue enqueued in the same transaction, change data capture, or a reconciliation job that finds the gap.
3. **If an outbox exists, check it**: the event row is written in the same transaction; the publisher retries and marks a row only after the broker confirms; stuck rows are visible to someone; old rows are cleaned up.
4. **Check the consumers.** Delivery is at least once, so processing the same event twice has to be harmless.

## What counts as a finding

Weigh each uncovered dual write by what a lost or false event costs. A lost payment event justifies an outbox; a lost analytics ping rarely does. The verdict follows the way out you recommend: `missing` when a dual write has a real cost, which you name, and an outbox is the right fix; `exposed` when it needs fixing but something cheaper is enough, such as enqueuing after the commit; `misapplied` when an outbox exists but fails step 3 or 4; `well applied` when every costly dual write is covered and the checks pass; `not needed` when no uncovered dual write has a real cost. If flows differ, give the worst verdict, in the order `missing`, `misapplied`, `exposed`, and list the others.

The pattern costs a table, a worker to operate, publishing delay and idempotent consumers. State that cost whenever you recommend it, and prefer the cheaper way out when the project already has one (a same-database queue, for example).

## Report

Write in the user's language, under 400 words:

- **Verdict**: `well applied`, `misapplied`, `missing`, `exposed`, `not needed`, or `not applicable`.
- **Evidence**: each finding as `file:line`, what happens there, and the concrete failure it allows.
- **Confidence**: high, medium or low, with what was sampled and what was left unread.
- **Way out**: the smallest change that resolves each finding, and what that change costs.
- **Questions for the team**: whatever the code cannot answer.

This is a read-only audit: leave the project's files as they are.

Background: https://tota1099.github.io/en/2026/12/15/acid-base-architecture-quantum-events-messages/
