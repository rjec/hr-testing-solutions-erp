# 🧩 Module 3 · The Excel hub

Excel is where people and machines meet. Pipes write rows; people read tiles; agents read tables.

```mermaid
flowchart TB
  P[Pipes<br/>hourly or on event] --> T[(Tables)]
  T --> D[Dashboard sheet<br/>tiles + open list]
  D --> TT[Teams tab]
  T --> AG[Agent knowledge<br/>read only]
```

## Workbook pattern

| Sheet | Holds |
|---|---|
| Dashboard | Tiles (COUNTIFS), open list (FILTER/SORT), last update time |
| Log or Register | One table, one row per item, IDs and status only |
| Hidden working sheets | Raw events, never shown to customers |

## Rules

- One table per subject. Name it `tbl<Subject>`.
- No spaces in file names (`HR_Refund_Desk.xlsx`).
- Pipes add or update rows by ID column. Nobody types over pipe columns.
- Per-customer copies are filtered views, never full copies.
- Columns from [templates/excel-hub-tables.md](../templates/excel-hub-tables.md).
