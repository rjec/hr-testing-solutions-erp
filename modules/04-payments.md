# 💳 Module 4 · Payments

Stripe is the system of record for money. Put the profile # in the charge metadata so every charge maps to an order.

## Two event pipes

| Pipe | Stripe events | Writes to |
|---|---|---|
| 1 · Register | charge.succeeded, charge.refunded, charge.dispute.created | Test register (charge link) |
| 2 · Refunds | charge.refunded | Refund log: row closes itself |

Pipe 2 can run through your cloud's event service (for example Azure Event Grid partner events) into a small workflow that updates the Excel row by profile #.

## Rules

- Store the charge ID and status, never card data.
- Disputes raise a 🔴 flag on the register row.
