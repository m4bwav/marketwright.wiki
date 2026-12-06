New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. The plugin, as in [Install](#install) below. Nothing else is needed.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

In Claude Code:

```sh
claude plugin marketplace add m4bwav/marketwright
claude plugin install marketwright@marketwright
```

Other agents that read Agent Skills: copy `skills/marketwright/` into the agent's skills folder. The release page has the same files as `marketwright.zip`.

The command-line tool needs Python 3.9 or later and nothing else. CI runs it on Windows, macOS and Linux with Python 3.9 and 3.14 (Linux on 3.14 only).

## First requests

Ask in plain words. The skill routes the request to one of four procedures:

| You ask | It does |
|---|---|
| "Plan the marketing for my colony sim, out next September, I have 5 hours a week" | launch plan with a dated timeline |
| "Review my Steam page" (paste it, or save it as JSON) | store page review, every finding with Valve's rule |
| "Plan a trailer from these clips" | hook, beat list and cut list |
| "Where should I post my roguelike?" | communities with self-promotion rules, press and creator lists, a post calendar |

Plans are written to files in your project, and each one is scanned with `mkw.py ethics` before it is handed over.

## Check the CLI

```sh
python skills/marketwright/scripts/mkw.py --version
```

```text
mkw.py 0.4.0
```

Next: [Commands](Commands).
