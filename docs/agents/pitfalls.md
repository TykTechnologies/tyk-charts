---
description: CI and release traps in the charts repository. Read when a check fails for no clear reason, before a release, or before changing a workflow.
paths: [".github/workflows/**", "**/Chart.yaml", "components/tyk-operator/**", "tyk-operator-crds/**"]
---

# Pitfalls

How to write tests is in [testing.md](testing.md).

## CI

- **`unit-test` can fail before any test runs.** With Helm 4 on the runner, installing the plugin stops with "plugin source does not support verification". Read the log: if that is the error, no suite ran, so run them locally and report the result. Any other failure is real.
- **"can't get a valid version for ... subchart" is a version pin.** A component's version and an umbrella chart's pin differ, and lint, unit, smoke and integration jobs all fail together. Fix the pin and `Chart.lock`, not the jobs.
- **Visor's lenses fail when they post findings.** A red lens is review feedback, not a broken build.
- **`validate` fails on the Operator's sync pull requests**, which carry no ticket key. On any other pull request it is real.
- **A draft skips `validate`.** Read the checks again after marking the pull request ready.
- **A change to Markdown files only skips `run-tests.yaml`**, so lint and install jobs do not appear.

## Operator sync

- **The sync overwrites.** It copies the Operator's whole chart over `components/tyk-operator/`. Compare its pull request with `main` for lost templates, values and an older image tag before approving.
- **Do not count on changes flowing back.** `move_crd_values_to_operator.yaml` should send a change of `components/tyk-operator/templates/all.yaml` to the Operator's repository, but it looks for the last merge commit, and this repository squashes. Its second job was skipped on each of the 30 merges before this guide was written. Open the Operator pull request yourself.

## Release

- **`release.yaml` looks only at the last commit's `Chart.yaml` files.** A chart whose version did not change in that merge is not published.
- **Release jobs use other Helm versions than the tests:** 3.5.3 for a release, 3.16.0 for an alpha. Avoid template functions newer than those.
- **`release-charts` red means a chart was not published.** Look at it after every release merge; nothing on the pull request shows it.
