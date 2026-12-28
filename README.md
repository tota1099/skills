# tota1099 skills

My agent skills for Claude Code: the ones I write for my own work, grouped by category. Many of them start as a post on [my blog](https://tota1099.github.io/en/).

## Install

```
/plugin marketplace add tota1099/skills
/plugin install tota1099@tota1099
```

## Skills

### [Architecture](./skills/architecture/README.md)

Review a project's architecture. They grow along with my [series on architecture patterns, antipatterns and pitfalls](https://tota1099.github.io/en/tags/architecture-series/).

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

1. Create `skills/<category>/<name>/SKILL.md`. Names are unique across the plugin, whatever the category.
2. Add the path to `.claude-plugin/plugin.json` and bump `version`.
3. Add it to the table above and to `skills/<category>/README.md`. A new category gets its own section here and its own README.

Architecture audits have [extra rules](./skills/architecture/README.md#adding-an-audit).

Check and try it locally:

```
claude plugin validate .
claude --plugin-dir .
```

## Credits

The architecture concepts come from the work of Mark Richards, Neal Ford and Raju Gandhi, especially *Software Architecture Patterns, Antipatterns, and Pitfalls* (O'Reilly, 2026). The text here is my own, and this project is not affiliated with the authors.
