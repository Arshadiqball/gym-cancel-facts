---
name: gym-cancel-facts
description: "Checks a gym cancellation against the contract. Use when cancelling a gym membership."
license: MIT
---

# Gym cancellation

The member id and the notice date are copied from the contract or the account page.

This is for Members cancelling on the terms they signed. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Member 220. Membership cancel notice on 2026-04-01. Monthly 49.",
  "anchor": "membership cancel",
  "fact": "member 220",
  "draft": "Please cancel membership for member 220. Notice is 2026-04-01. The monthly fee is 49."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
