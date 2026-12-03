# budget-line

People stating a cloud budget from the finance note.

The amount is the number in the finance note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/budget-line
```

Manual:

```bash
cp -r skills/budget-line ~/.claude/skills/budget-line
```

## Command

```bash
python skills/budget-line/scripts/check.py check skills/budget-line/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
