# CLAUDE.md

Gambit is a Chainguard Check that makes a pull request prove its tests.
It supports Python projects that use pytest.

Three layers:

1. **Tamper scan**: finds tests that were deleted, skipped or weakened.
2. **Swap check**: runs the pull request's tests against the base code. They must fail there.
3. **Proof map**: reverts each changed source hunk and checks that some test notices.

## Rules

1. **Standard library only.** The engine imports nothing outside Python's standard library.
   It runs inside other people's repositories, so it must not add dependencies to them.
2. **Three verdicts: pass, fail or inconclusive.** Doubt is never reported as proven.
   If Gambit could not run something, or can't explain a result, the verdict is inconclusive.
3. **Findings are actionable.** Each one gives the file, the line and a fix instruction
   that a coding agent can follow without asking a question.
4. **Minimal network.** A check reaches only the hosts listed and explained in README.md.
   A check that needs no network has no `network` key.
5. **Never weaken a test to make it pass.** Fix the code, or explain why the test is wrong.
6. **Small commits.** One idea per commit, with a message that says why.

The code must stay simple enough for its author to explain every line.

## Layout

```
.chainguard/ci/gambit.yaml   the Check: packages, commands, network
.chainguard/gambit/          the engine (Python)
tests/                       tests for the engine
fixtures/                    small sample projects the tests run against
```

- `.chainguard/ci/` may hold only Checks configuration. Any other file there makes the
  configuration invalid, so the engine lives beside it in `.chainguard/gambit/`.
- Don't add `.chainguard/ci.yaml`. A repository uses that file or the `ci/` folder, never both.
- Don't put `.yaml` files in `.chainguard/gambit/`. When Gambit is copied into a repository
  that uses `ci.yaml`, `chainctl checks validate` would read them as checks.

## Facts about Chainguard Checks

- Packages are Wolfi names. Verify each one in the Wolfi index before using it, for both
  x86_64 and aarch64. Checks usually runs on arm64.
- `py3-pytest` doesn't install pytest. Use `py3.13-pytest` and run `python3 -m pytest`.
- `CHAINGUARD_BASE_REVISION` is the base commit. `HEAD` is a test merge that exists only in the run.
- A check that passes and prints nothing special gets no entry of its own on the pull request.
  Print a `::sandbox-summary::` block to get one.
- Checks shows at most 50 annotations per check, and reads them from the last 1 MiB of the log.
- `/tmp` is held in memory. Put large files in `/var/tmp`.

## Commands

```bash
chainctl checks validate .     # check the configuration, offline
chainctl checks failures .     # show why the last run failed
python3 -m pytest tests        # test the engine (not fixtures/, which holds failing samples)
```

Docs: https://www.chainguard.dev/docs/chainguard/checks
