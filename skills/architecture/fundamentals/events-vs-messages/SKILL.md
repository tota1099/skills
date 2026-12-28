---
name: events-vs-messages
description: Check whether asynchronous communication uses events and messages for what each one means.
disable-model-invocation: true
---

# Events vs. messages

A **message** asks for something: "do this", one known recipient, imperative name (`ChargePayment`). An **event** states a fact: "this happened", any number of unknown recipients, past-tense name (`PaymentAuthorized`). The difference is intent, and intent decides the coupling.

Audit the path the user gave, or the whole project.

## Applies when

The project publishes to or consumes from a broker, a job queue or an in-process pub/sub. Otherwise the verdict is `not applicable`.

## Steps

1. **Inventory** every topic, queue, job and published name, with its producers and the consumers you can see. Done when each publish call in scope is in the inventory.
2. **Classify by intent**: does the producer need one specific party to act, or is it only announcing? Judge by behaviour first, then check whether the name agrees.
3. **Compare** intent with name and with channel. Queue for a message and topic for an event is only the typical structure: a mismatch is a clue to check, never a finding by itself.

## What counts as a finding

- **Command disguised as an event**: published as a fact, but the producer breaks if one specific consumer does not act.
- **Producer that knows its listeners**: it enqueues one job per interested party after something happens, so each new interested party changes the producer. An event fits better once this list keeps growing; one or two jobs are fine.
- **Name that lies**: a past-tense name for a request, or an imperative name for a fact.

A background job is a message with a known recipient, which is correct for asking that one thing be done.
Consumers in other repositories are invisible here: ask about them before calling an event unused.

## Report

Write in the user's language, under 400 words:

- **Verdict**: `clear`, `mixed`, or `not applicable`. Include the inventory as a table: name, intent, channel, producers, consumers.
- **Evidence**: each finding as `file:line`, what happens there, and the concrete failure it allows.
- **Confidence**: high, medium or low, with what was sampled and what was left unread.
- **Way out**: the smallest change that resolves each finding, and what that change costs.
- **Questions for the team**: whatever the code cannot answer.

This is a read-only audit: leave the project's files as they are.

Background: https://tota1099.github.io/en/2026/12/15/acid-base-architecture-quantum-events-messages/
