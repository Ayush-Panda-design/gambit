# Gambit

A [Chainguard Check](https://www.chainguard.dev/docs/chainguard/checks) that makes a pull request prove its tests.

A green test run doesn't show that the tests are any good. A coding agent can delete a failing test, or write one that passes whatever the code does. Gambit looks for both.

> **Status: early setup.** Only a `hello` check exists, which prints tool versions. The three layers below are planned and not built yet.

## What it will do

| Layer | Question it answers |
|---|---|
| Tamper scan | Did this pull request delete, skip or weaken a test? |
| Swap check | Do the new tests fail against the old code, as they should? |
| Proof map | If each changed piece of code is undone, does any test notice? |

Every verdict is **pass**, **fail** or **inconclusive**. When Gambit can't be sure, it says so instead of reporting a pass.

Gambit supports Python projects that use pytest.

## Network access

Gambit reaches only the hosts in this table.

| Host | Why |
|---|---|
| None | The `hello` check needs no network access. |

## Layout

| Path | What it holds |
|---|---|
| `.chainguard/ci/gambit.yaml` | The Check's packages and commands |
| `.chainguard/gambit/` | The engine, in Python, using only the standard library |
| `tests/` | Tests for the engine |
| `fixtures/` | Small sample projects that the tests run against |

## License

[MIT](LICENSE)
