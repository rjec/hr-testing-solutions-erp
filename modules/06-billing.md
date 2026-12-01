# 🧾 Module 6 · B2B billing

| Customer type | Pays | Book |
|---|---|---|
| Self-pay donor | Up front, online | Stripe only |
| Employer on account | Monthly | One billing workbook per customer |

## Monthly cycle

1. Pull last month's completed orders by customer ID from the back office.
2. Apply the price list (markup or pass-through per service).
3. Write the invoice lines to the customer's workbook.
4. 🙋 A person reviews and sends the invoice.

Pin each billing workbook as its own tab in a staff-only Teams channel.
