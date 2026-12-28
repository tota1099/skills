---
name: architecture-review
description: Run every architecture audit in this plugin against the project, in parallel, and consolidate the results.
argument-hint: "[path or area to review]"
disable-model-invocation: true
---

# Architecture review

Runs the individual audits as **parallel sub-agents**, so each judges the project with a clean context, then consolidates. Scope: the path the user gave, or the whole project.

The audits are the files matching `${CLAUDE_SKILL_DIR}/../*/*/SKILL.md`. Their parent folder is their family (`fundamentals`, `patterns`, `antipatterns`, `pitfalls`).

## Steps

### 1. Recon

Write a factual brief of at most 30 lines: stack, deployables, datastores, brokers and queues, external integrations, layers, main flows, and the paths of ADRs and architecture docs. Give paths, and leave judgement to the audits.

### 2. Triage

List the audit files and read each one. Skip an audit only when the brief proves that its "Applies when" fails, and keep the reason. Done when every file is either selected or skipped with a reason.

### 3. Audit

Start one sub-agent per selected audit, all in the same message, and wait for all of them. With more than eight selected, start one per family instead and have it run its audits one by one.

Each prompt carries:

- the absolute path of the audit's SKILL.md, with the instruction to read it and follow it as written;
- the scope, the brief and the language of the report;
- "Also list, in one line each with `file:line`, what you found sound or accepted in an ADR.";
- "Read-only: change nothing in the project."

### 4. Verify

Open the cited `file:line` of every finding you intend to put in the summary. Drop the ones the code does not support, and count them.

### 5. Consolidate

Report in the user's language:

1. **Summary**: a table with audit, verdict and confidence, including skipped audits with their reason.
2. **Findings by root cause**: merge findings that share a cause and name the audits that saw it. Order by impact on the business. Give evidence, the failure it allows, the way out and its cost.
3. **What is well done**: decisions the audits found sound, or accepted in an ADR.
4. **Questions for the team**: merged and without repetition.
5. **Where to start**: at most three actions.

Recommend a pattern only as the way out of a finding in this report. A project with no findings gets a short report.
