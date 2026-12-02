# bill-due-days

People listing monthly bills.

Due days are 1 to 28 so short months still work. Payees are unique. The total matches.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/bill-due-days
```

Manual:

```bash
cp -r skills/bill-due-days ~/.claude/skills/bill-due-days
```

## Command

```bash
python skills/bill-due-days/scripts/check.py check skills/bill-due-days/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
