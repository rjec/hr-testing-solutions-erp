# HR Testing Solutions ERP

An open-source ERP blueprint for drug testing and background screening companies (TPAs, collection sites, HR teams).

It runs on tools you already pay for: **Excel as the hub, Teams as the screen, your screening vendor and Stripe as the systems of record.** No new database, no new logins.

> 🚦 **Like a traffic light that can't see the cars.** This repo holds the rules and the pipes, never the data that flows through them.

## Strict rules

1. 🚫 **No data in this repo.** No donor names, SSNs, dates of birth, results, card numbers, or customer lists.
2. 🚫 **No logins, passwords, keys, or email addresses** in this repo, ever. Sign-in is SSO only, and secrets live in a vault the pipes read at run time.
3. 📚 **Systems of record keep the data.** The hub holds IDs and status only.
4. 🙋 **People move money.** Bots flag and prepare; an authorized human refunds or charges.
5. 🧪 **Test records use Disney character names.**

## The shape

```mermaid
flowchart LR
  subgraph SOR["📚 Systems of record"]
    V[Screening vendor<br/>orders, profiles]
    C[Collection system<br/>barcodes, lab status]
    S[Stripe<br/>money]
    M[Shared mailbox<br/>notices]
  end
  subgraph HUB["🧩 Hub: Excel"]
    R[Test register]
    RF[Refund log]
    B[Billing books]
  end
  subgraph SEE["👀 Screens"]
    T[Teams tabs and cards]
    A[AI agent tiles + HITL]
  end
  V --> R
  C --> R
  M --> R
  S --> RF
  S --> B
  R --> T
  RF --> T
  B --> T
  T --> A
```

## Modules

| # | Module | What it covers |
|---|---|---|
| 1 | [🛒 Orders](modules/01-orders.md) | Storefront → back office → profile |
| 2 | [🧪 Collections and labs](modules/02-collections-and-labs.md) | Barcodes, lab networks, status |
| 3 | [🧩 The Excel hub](modules/03-excel-hub.md) | Tables, tiles, refresh rules |
| 4 | [💳 Payments](modules/04-payments.md) | Stripe charges linked to orders |
| 5 | [💸 Refunds](modules/05-refunds.md) | When a refund is valid, the human step, auto-close |
| 6 | [🧾 B2B billing](modules/06-billing.md) | Monthly accounts and invoices |
| 7 | [👥 Customers](modules/07-customers.md) | Per-customer status views |
| 8 | [🛡️ Compliance and loss control](modules/08-compliance.md) | Privacy, leaks, and controls |
| 9 | [🤖 Agents](modules/09-agents.md) | AI output style: tiles, cards, HITL |

Templates: [Excel hub tables](templates/excel-hub-tables.md) · [Teams cards](templates/teams-cards.md)

## Who made this

Built and run in production by an independent US testing TPA, then generalized so others can copy it. Contributions welcome: see [CONTRIBUTING](CONTRIBUTING.md).

## License

[MIT](LICENSE). Use it, change it, sell your services on top of it.
