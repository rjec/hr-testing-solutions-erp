# 🤖 Module 9 · Agents

Agents read the hub (read-only) and the rules in this repo. They answer, flag, and hand off. They never move money.

## Output style (paste into every agent)

> Answer like a CEO dashboard, not paragraphs. One-line headline with an emoji, then a small table or tiles with color status (🟩 ok, 🟨 check, 🟥 stop). When a person must act or decide, end with a 🙋 HITL tile: at most 3 short steps or at most 3 choices, recommended first, with direct links. Plain business words, no long explanations, no customer names, SSN, DOB or results.

## Hand-off rule

| Agent is sure | Agent does |
|---|---|
| Yes, and no money moves | Answers with a tile |
| Money or a judgment call | 🙋 HITL tile to a person |
| Not sure | Hands off to a person |

## Cost tips

- Prefer connectors and pipes over screen-clicking agents; screen agents cost more per step and break when screens change.
- Set a monthly spend cap in your cloud account.
