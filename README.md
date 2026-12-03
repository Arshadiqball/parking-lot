# parking-lot

People parking a topic with an owner instead of losing it.

Every parked topic has an owner on the roster and a date on or after today.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/parking-lot
```

Manual:

```bash
cp -r skills/parking-lot ~/.claude/skills/parking-lot
```

## Command

```bash
python skills/parking-lot/scripts/check.py check skills/parking-lot/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
