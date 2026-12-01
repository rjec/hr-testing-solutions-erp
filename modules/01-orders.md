# 🛒 Module 1 · Orders

```mermaid
flowchart LR
  D[Donor or employer] --> SF[Storefront<br/>pays with Stripe]
  SF --> BO[Back office<br/>creates a profile]
  BO --> CS[Collection system<br/>issues a barcode]
  CS --> E[Order email + barcode email<br/>seconds apart]
```

## The ID chain

| ID | Owned by | Use |
|---|---|---|
| Stripe charge | Stripe | Money |
| Profile # | Back office | The order |
| Barcode # | Collection system | The specimen |
| Customer ID | Back office | Who pays |

Match order and barcode emails for the same customer within 60 seconds. Dedupe by email ID.

## Rules

- The storefront is the front door, not the CRM.
- Results stay in the back office. The hub shows status only.
