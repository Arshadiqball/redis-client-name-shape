# redis-client-name-shape

People naming a Redis client.

The name is lowercase words and hyphens.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/redis-client-name-shape
```

Manual:

```bash
cp -r skills/redis-client-name-shape ~/.claude/skills/redis-client-name-shape
```

## Command

```bash
python skills/redis-client-name-shape/scripts/check.py check skills/redis-client-name-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
