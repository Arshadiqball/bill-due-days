---
name: bill-due-days
description: "Each bill has a due day from 1 to 28, payees are unique, and the total equals the sum. Use when listing bills or a monthly payment calendar."
license: MIT
---

# Bill due days

Due days are 1 to 28 so short months still work. Payees are unique. The total matches.

This is for People listing monthly bills. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

List the payee, the day, and the amount.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "total": 90,
  "bills": [
    {
      "payee": "Rent",
      "due_day": 1,
      "amount": 80
    },
    {
      "payee": "Phone",
      "due_day": 14,
      "amount": 10
    }
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the bills and the total.

Ask: Ship it, or change it?
