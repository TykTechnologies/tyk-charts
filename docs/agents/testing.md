---
description: How the charts are tested, where a test goes and what CI does not cover. Read before adding or changing a test, or deciding whether a change is proven.
paths: ["**/tests/**", "**/ci/**", "**/scripts/tests/**", "ct.yaml", ".github/workflows/run-tests.yaml", ".github/workflows/unit-tests.yaml"]
---

# Testing

The [README](../../README.md#running-the-tests) has the full local setup. The workflows are the source of truth.

## Unit tests

```bash
helm plugin install https://github.com/helm-unittest/helm-unittest.git --version v0.7.2 --verify=false
for chart in tyk-control-plane tyk-data-plane tyk-oss tyk-stack; do helm dependency update "./$chart"; done
helm unittest ./components/tyk-bootstrap ./components/tyk-dashboard ./components/tyk-dev-portal \
  ./components/tyk-pump ./tyk-control-plane ./tyk-stack
```

`--verify=false` is for Helm 4; Helm 3 works without it. The plugin renders with its own Helm 3 code, so a pass says nothing about Helm 4.

- **Where a suite goes:** `<chart>/tests/<name>_test.yaml`. CI finds every chart with such a file, so a new suite needs no workflow change.
- **Component or umbrella:** test a template in its component chart. Test in the umbrella (`tyk-stack/tests/`) when the result depends on umbrella values or on several components, and set values under the component's name.
- **`templates/tests/` is something else:** those are `helm test` pods that run in a cluster, not unit tests. `tyk-oss` and `tyk-data-plane` have only these.
- **Cover the empty cases:** defaults, the setting turned on, and the key missing or null. `components/tyk-dashboard/tests/dashboardNullKeys_test.yaml` is a good example.

## What each CI job proves

| Job | What it does |
|---|---|
| `lint-test` | Checks that umbrella charts pin the versions in `components/`, then lints the umbrella charts, also with `tyk-oss/ci/no-securitycontext-values.yaml` |
| `unit-test` | Every `helm unittest` suite |
| `smoke-tests` | Installs `tyk-oss` and `tyk-data-plane` on several Kubernetes versions, then upgrades them |
| `smoke-tests-no-securitycontext` | Installs `tyk-oss` with every security context turned off |
| `upgrade-from-5-3-0` | Upgrades the published `tyk-oss` 5.3.0 to this branch with `--reuse-values` |
| `integration-tests` | Installs `tyk-oss`, `tyk-stack` and `tyk-data-plane` and runs `helm test` |

## Not covered by CI

- `tyk-control-plane` is linted and unit tested, never installed.
- Only `tyk-oss` is upgraded from a published version. The smoke test's own upgrade starts from this branch, so it cannot show a missing value.
- The components are not linted on their own.
- OpenShift: kind has no controller that assigns user ids. The no-security-context job only shows that pods start without them.
- `run-tests.yaml` runs on pull requests, not on `main`, so a merge commit has no lint, smoke or integration result.

Say in the pull request which of these your change touches and how you checked it.
