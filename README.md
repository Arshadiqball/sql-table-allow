# sql-table-allow

People writing SQL against a schema they already have.

Every listed table is in the schema. The query has no SELECT * and no DROP.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/sql-table-allow
```

Manual:

```bash
cp -r skills/sql-table-allow ~/.claude/skills/sql-table-allow
```

## Command

```bash
python skills/sql-table-allow/scripts/check.py check skills/sql-table-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
