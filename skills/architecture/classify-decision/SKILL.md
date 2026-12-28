---
name: classify-decision
description: Decide whether an architecture decision is a pattern, an antipattern or a pitfall in its context.
argument-hint: "[the decision to classify]"
disable-model-invocation: true
---

# Classify a decision

The label belongs to **a decision in a context**, never to a technology. The same Rails monolith is a pattern for a small team and an antipattern for ten teams with no domain boundaries.

- **Pattern**: a proven solution to a recurring problem in this context, with known trade-offs.
- **Antipattern**: looked like a good idea at the start, went bad with dose, time or a changed context, and has a known way out.
- **Pitfall**: was never a good idea in this context, shows up early, and is often too costly to undo.

## Steps

1. **State the decision** in one sentence: what was chosen, over what, to solve what. If the user named only a technology, ask which decision about it.
2. **Gather both contexts**, then and now: team size, load, domains, requirements. Use ADRs, docs and git history first, and ask the user for what is missing. Mark each fact as found or assumed.
3. **Ask three questions, in order**:
   1. Did it make sense when it was decided? If not, it is a pitfall.
   2. Does it still fit today's context? If so, it is a pattern.
   3. Did dose, time or a changed context turn it bad, with a known alternative and a way back? If so, it is an antipattern. If there is no way back, it is probably a pitfall: say what makes it irreversible.
4. **Give the answer** in the user's language: the label, the answers that led to it, what the decision improves and degrades, the way out if there is one, and which change of context would change the label.

An antipattern can be accepted on purpose when the benefit outweighs the cost. In that case, suggest recording it in an ADR.

Background: https://tota1099.github.io/en/2026/12/11/pattern-antipattern-and-pitfall/
