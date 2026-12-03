---
name: parking-lot
description: "Every parked topic has an owner on the roster and a date on or after today. Use when parking a topic, a meeting leftover, or a side question."
license: MIT
---

# Parking lot

Every parked topic has an owner on the roster and a date on or after today.

This is for People parking a topic with an owner instead of losing it. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Name who will bring it back.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "roster": [
    "Sam",
    "Nia"
  ],
  "today": "2026-04-01",
  "items": [
    {
      "task": "Decide the export format",
      "owner": "Sam",
      "due": "2026-04-03"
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

Show the topic.

Ask: Ship it, or change it?
