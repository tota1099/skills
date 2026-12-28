---
name: architecture-quantum
description: Map which parts of the system can really be deployed, scaled and fail independently.
disable-model-invocation: true
---

# Architecture quantum

A **quantum** is a part of the system that deploys on its own with everything it needs (database included), has high functional cohesion, and is held together by static coupling and synchronous calls. Architecture characteristics such as scalability and availability apply per quantum.

Audit the path the user gave, or the whole project.

## Applies when

The project deploys at least one running process. For a library or a tool with nothing deployed, the verdict is `not applicable`.

## Steps

1. **List the deployables**: processes with their own release, from deploy manifests, compose files, Procfiles, CI and infrastructure code. A web process and its workers from the same codebase and database count as one. Done when every deploy artifact maps to a deployable.
2. **Trace static coupling**: the datastores each deployable connects to, and the shared libraries that carry domain code. Deployables sharing a database are one quantum.
3. **Trace dynamic coupling**: calls between deployables, marked synchronous (the caller waits) or asynchronous (through a broker). A synchronous call joins both sides for the duration of that call, so report it per flow.
4. **Compare declared with actual**: what the docs, ADRs and names promise against the quanta you found.

## What counts as a finding

- Services presented as independent that share a database.
- A critical flow that goes down with a non-critical dependency because it calls it synchronously.
- Parts with visibly different needs (checkout and reporting, for example) tied into one quantum, with evidence that this hurts.

A monolith with one database is one quantum, and that is a legitimate choice. When an ADR accepts the coupling, report it as accepted.

Other deployables may live in repositories you cannot see. List the clients and URLs that point outward and ask about them.

## Report

Write in the user's language, under 400 words:

- **Verdict**: `matches the intent`, `coupled beyond the intent`, or `not applicable`. Include a table of the quanta: deployables, datastores, synchronous dependencies.
- **Evidence**: each finding as `file:line`, what happens there, and the concrete failure it allows.
- **Confidence**: high, medium or low, with what was sampled and what was left unread.
- **Way out**: the smallest change that resolves each finding, and what that change costs.
- **Questions for the team**: whatever the code cannot answer.

This is a read-only audit: leave the project's files as they are.

Background: https://tota1099.github.io/en/2026/12/15/acid-base-architecture-quantum-events-messages/
