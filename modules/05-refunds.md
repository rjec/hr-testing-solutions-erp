# 💸 Module 5 · Refunds

## When a refund is valid

| Situation | Refund? |
|---|---|
| Barcode never used | ✅ |
| Barcode expired | ✅ |
| Donor went to the wrong lab network, barcode unused | ✅ |
| Your staff gave wrong advice | ✅ Full refund |
| Specimen collected or scanned | ❌ |

## Flow

```mermaid
flowchart LR
  F[Refund form<br/>profile #, card last 4] --> CK[Bot checks<br/>Stripe charge + barcode used?]
  CK --> V{Verdict}
  V -->|🟩 REFUND OK| L[Row in refund log]
  V -->|🟨 ASSESS| L
  V -->|🟥 NO REFUND| L
  L --> H[🙋 Card to the refunder<br/>private chat]
  H --> S[Refund in Stripe]
  S --> A[Stripe event closes the row]
```

## Rules

- Only a person with payment authority refunds. Bots never do.
- Approval cards go to the refunder's private chat. The channel gets one daily summary, only when something is open.
- Set your own repeat-refund policy and keep it internal.
