---
name: sql-table-allow
description: "Checks that every table a query lists is in the schema, and the SQL has no SELECT * or DROP. Use when writing a query, a view, or a report."
license: MIT
---

# SQL tables

Every listed table is in the schema. The query has no SELECT * and no DROP.

This is for People writing SQL against a schema they already have. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "invoices",
    "lines"
  ],
  "used": [
    "invoices",
    "lines"
  ],
  "query": "select id from invoices join lines using (id)"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
