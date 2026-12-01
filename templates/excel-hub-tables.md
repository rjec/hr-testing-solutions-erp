# Excel hub tables

## tblRegister (one row per test)

| Column | Example |
|---|---|
| Received | 12/1/2026 9:05 AM |
| Source | Order / Barcode / Status |
| Barcode | Q00000000 |
| Profile # | 20261201000000 |
| Customer ID | CUST_0001 |
| Status | At lab |
| Light | 🟢 / 🟡 / 🔴 |
| Event ID | dedupe key |

## tblRefunds (one row per request)

| Column | Example |
|---|---|
| Request ID | FORM-0001 |
| Received | 12/1/2026 9:05 AM |
| Source | Form |
| Barcode | Q00000000 |
| Profile # | 20261201000000 |
| Verdict | REFUND OK / ASSESS / NO REFUND |
| Stripe | Found / Not found |
| Status | Open / Refunded / Denied |
| Decided | time |
| Note | short, no names |

## Dashboard tiles

```
=COUNTIFS(tblRefunds[Status],"Open",tblRefunds[Verdict],"REFUND OK")
=COUNTIFS(tblRefunds[Status],"Open",tblRefunds[Received],"<"&NOW()-2)
```

Open list:

```
=IFERROR(SORT(FILTER(CHOOSECOLS(tblRefunds,2,4,5,6,7,1),tblRefunds[Status]="Open"),1,1),"Nothing open")
```
