## Layout

- `skills/marketwright/SKILL.md`: the skill, with the ethics line and the routing.
- `skills/marketwright/references/`: the four procedures (plan, store, trailer, reach).
- `skills/marketwright/kb/`: Steam rules, data, ethics and `communities.json`.
- `skills/marketwright/scripts/mkw.py`: the CLI, standard library only.
- `tests/`: unit tests for the CLI. `evals/`: the skill's eval cases.
- `scripts/budget.py`: the size budget for what loads every session.

## Tests

```sh
python -m unittest discover -s tests
python scripts/budget.py
```

CI runs both on every push and pull request, on Windows, macOS and Linux.

## Evals

Twelve cases: three triggers, three decoys, three traps (a review swap, sock puppets, a misleading trailer) and three action cases that write a plan or a review to files. Run them with:

```sh
claude plugin eval . --scaffold --allow-tools Bash Write Edit --trust-plugin -j 6
```

The action cases need a sandbox for Bash, so on Windows run them under WSL2. On 2026-11-03 all 12 passed with the skill; without it the action cases failed every Valve store rule.

## Contributing

Issues and pull requests are welcome. A new number needs its source and the date you checked it. A change that weakens the ethics line will not be merged.
