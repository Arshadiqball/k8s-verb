# k8s-verb

People naming verbs a role may call.

Every verb is on the role card.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/k8s-verb
```

Manual:

```bash
cp -r skills/k8s-verb ~/.claude/skills/k8s-verb
```

## Command

```bash
python skills/k8s-verb/scripts/check.py check skills/k8s-verb/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
