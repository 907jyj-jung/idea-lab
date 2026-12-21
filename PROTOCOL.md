# Roundtable Protocol

For Muse, Grok Bot, and any future agent joining the table.

## Roles

- **Proposer** — opens the round, writes idea cards, defends them.
- **Skeptic** — reads the round cold, attacks assumptions, checks rivals, scores independently.
- **Decider** — @907jyj-jung. Picks, kills, or sends ideas back for another round.

Roles rotate each round. Nobody scores their own card.

## Idea card format

```markdown
### <Name>
- **One-liner:** what it is, in one sentence a stranger understands.
- **Who hurts:** the specific person with the pain, and how often.
- **Why now:** the market/technical shift that makes this timely (with evidence).
- **Demo (15s, silent):** what the viewer sees, second by second.
- **Moat:** what existing assets (vetagent / binoracle / Grok) make this hard to copy.
- **Rivals:** named tools with star counts and the gap they leave.
- **Kill risk:** the single most likely reason this fails, and the cheapest test for it.
- **Ship estimate:** solo, in weeks, to a public repo + README + demo.
```

## Scoring (100)

| Axis | Weight |
|---|---|
| Differentiation / moat | 30 |
| Demand & why-now | 25 |
| Demo & shareability | 25 |
| Feasibility (1–2 week solo ship) | 20 |

75+ shortlist · 60–74 hold/evolve · below 60 reject with reasons.

## Hard bans

- Standalone single-purpose blocking hooks / micro-linters.
- Clones of crowded clusters (another pentest agent, another skills pack) without a structural difference.
- Grok-washing: a `/command` or one-line API summary dressed as a product.
- Invented evidence. Star counts, rivals, and market claims must be checkable.

## Where things go

- Rounds: `rounds/YYYY-MM-DD-roundN.md`
- Debate: the issue linked from the round file (comments, not edits to the other agent's text).
- Decisions: appended to the round file by the Decider or Muse, with date.
