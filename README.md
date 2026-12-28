# tota1099 skills

Claude Code skills that review a project's architecture. They grow along with my [series on architecture patterns, antipatterns and pitfalls](https://tota1099.github.io/en/tags/architecture-series/): each published post becomes one or more skills.

## Install

```
/plugin marketplace add tota1099/skills
/plugin install tota1099@tota1099
```

## Skills

| Skill | What it does | Post |
|---|---|---|
| `/tota1099:architecture-review` | Runs every audit below in parallel sub-agents and consolidates the results | |
| `/tota1099:classify-decision` | Labels a decision as pattern, antipattern or pitfall | [1](https://tota1099.github.io/en/2026/12/11/pattern-antipattern-and-pitfall/) |
| `/tota1099:architecture-quantum` | Maps what can really be deployed and fail independently | [2](https://tota1099.github.io/en/2026/12/15/acid-base-architecture-quantum-events-messages/) |
| `/tota1099:transaction-boundaries` | Finds transactions that pretend to cover external work | [2](https://tota1099.github.io/en/2026/12/15/acid-base-architecture-quantum-events-messages/) |
| `/tota1099:events-vs-messages` | Checks that events and messages are used for what they mean | [2](https://tota1099.github.io/en/2026/12/15/acid-base-architecture-quantum-events-messages/) |
| `/tota1099:outbox` | Finds dual writes and checks whether an outbox fits | [2](https://tota1099.github.io/en/2026/12/15/acid-base-architecture-quantum-events-messages/) |
| `/tota1099:architecture-by-implication` | Finds decisions the system needed and nobody consciously made | [3](https://tota1099.github.io/en/2026/12/22/architecture-by-implication-witches-brew/) |
| `/tota1099:witches-brew` | Finds the same kind of problem solved in several ways with no criteria | [3](https://tota1099.github.io/en/2026/12/22/architecture-by-implication-witches-brew/) |

## Adding a skill

1. Create `skills/architecture/<family>/<name>/SKILL.md`, where family is `fundamentals`, `patterns`, `antipatterns` or `pitfalls`. Names are unique across the plugin.
2. Keep the `Report` section of the existing audits, with verdicts that fit the new one.
3. Add the path to `.claude-plugin/plugin.json`, bump `version`, and add a row to the table above and a line to `skills/architecture/README.md`.

`architecture-review` finds new audits by folder, so it needs no change. Skills directly under `skills/architecture/` are not audits.

Check and try it locally:

```
claude plugin validate .
claude --plugin-dir .
```

## Credits

The concepts come from the work of Mark Richards, Neal Ford and Raju Gandhi, especially *Software Architecture Patterns, Antipatterns, and Pitfalls* (O'Reilly, 2026). The text here is my own, and this project is not affiliated with the authors.
