# gym-cancel-facts

Members cancelling on the terms they signed.

The member id and the notice date are copied from the contract or the account page.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/gym-cancel-facts
```

Manual:

```bash
cp -r skills/gym-cancel-facts ~/.claude/skills/gym-cancel-facts
```

## Command

```bash
python skills/gym-cancel-facts/scripts/check.py check skills/gym-cancel-facts/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
