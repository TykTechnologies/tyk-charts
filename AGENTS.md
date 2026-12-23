# Tyk Helm Charts

## What this repo is

The Helm charts that install Tyk on Kubernetes. Four umbrella charts are what users install; each one pulls in component charts from `components/`.

This repository is public, and so are its pull requests. Never put customer names, support tickets, internal URLs, credentials or undisclosed vulnerability details in charts, tests, commits or these files.

| Folder | What it holds |
|---|---|
| `tyk-oss/` | Umbrella: Gateway, Pump, Operator |
| `tyk-stack/` | Umbrella: Self Managed (Gateway, Dashboard, Pump, Portal, Operator, bootstrap jobs) |
| `tyk-control-plane/` | Umbrella: `tyk-stack`'s components plus MDCB |
| `tyk-data-plane/` | Umbrella: Gateway and Pump connected to a remote control plane |
| `components/` | One chart per component; `tyk-bootstrap` holds the install and delete hook jobs |
| `components/tyk-operator/`, `tyk-operator-crds/` | Written by the Operator's release workflow ([Operator chart](#operator-chart)) |
| `scripts/` | kind cluster configuration for local runs |

## Build

Umbrella charts depend on the components by path (`file://../components/<name>`) and exact version, so nothing renders until the dependencies are copied into `charts/`, which git ignores:

- `helm dependency update ./tyk-oss`: once per umbrella chart, and again after every change under `components/`. Without it, you render the old copy.
- `helm template t ./tyk-oss`: render with the default values. Add `--set` or `-f` for the case you changed.

## Tests

- `helm unittest ./components/tyk-pump`: one chart's suites. They need no cluster.
- `helm lint ./tyk-oss`: a quick check. CI runs `ct lint --config ct.yaml --all`, which covers the umbrella charts only.
- Install, upgrade and `helm test` runs need a cluster.

Setup, where to put a test and what CI does not cover: [docs/agents/testing.md](docs/agents/testing.md).

## Branches

Everything lands on `main` by squash merge; there are no release branches. Name the Jira key in both the branch and the pull request title, for example `TT-1234-short-name` and `[TT-1234] Short title`; the `validate` check needs it.

**Merging publishes.** When a merge to `main` changes the `version` in a `Chart.yaml`, `release.yaml` packages that chart and pushes it to the public Helm repository. A tag such as `v5.5.0-alpha.1` publishes a pre-release of every chart except the Operator's. Change a version, or push a tag, only when the task is a release.

## Conventions

- **A component value usually lives in two places:** `components/<name>/values.yaml`, and the umbrella charts' `values.yaml` under the component's name (`tyk-gateway:`, `tyk-pump:`). The umbrella's value wins. When you add or change one, update every umbrella that ships the component, and the comments, which are the users' reference.
- **`global:` is shared** by every component of an umbrella chart. A new global must work in each umbrella that has it.
- **Upgrades must not break existing installs.** Users upgrade with values written for an older chart: never rename or remove a value, and read a new one so that a missing key still renders. Details: [docs/agents/compatibility.md](docs/agents/compatibility.md).
- **Render no empty keys.** Wrap the key together with its contents, so an unset value leaves nothing behind instead of `null`.
- **Keep the same block the same everywhere.** Security context, probes and autoscaling follow one pattern across components; copy it from a sibling chart, and check whether the siblings need your change too.
- A template change comes with a `helm unittest` case for both the default values and the new setting.

## Operator chart

`components/tyk-operator/` and `tyk-operator-crds/` come from `helm/` in `TykTechnologies/tyk-operator-internal`. Each Operator tag opens a pull request here (`operator-release-vX.Y.Z`) that copies that folder over this one.

- Never edit `crds/crds.yaml` or `tyk-operator-crds/` by hand.
- Make a template or values change in the Operator's repository. One made only here is lost at the next sync; this has happened twice.
- The sync changes the Operator chart's version but not the umbrella charts' pin on it. Until `tyk-oss`, `tyk-stack` and `tyk-control-plane` pin the new version, every job that updates dependencies fails.

## Outside this repo

- Images: `TykTechnologies/tyk`, `TykTechnologies/tyk-analytics`, `TykTechnologies/tyk-pump`, `TykTechnologies/tyk-sink` and `TykTechnologies/portal` build what the component charts run. Environment variable names in the templates come from those repositories: check them there.
- `TykTechnologies/tyk-k8s-bootstrap` builds the three bootstrap job images.
- `TykTechnologies/tyk-operator-internal` runs this repository's unit tests against its own chart before it syncs.
- `TykTechnologies/tyk-docs` documents the umbrella charts under `product-stack/tyk-charts/`.

## Profile

`.agents/profile.yaml` holds the facts Tyk's engineering tooling reads: Jira project and component, branches, linked repositories, where the docs are, review lenses and how to read CI checks. It follows the schema copy in `.agents/`. Rules stay in Markdown: this file and `docs/agents/`.

## Limits

- Commit, push or open a pull request only when the user asks or the task grants write access.
- Never commit licence keys, passwords or a values file that holds them, nor the generated `charts/` folders.
- Do not install into, upgrade or delete anything in a cluster you did not create.
- Add no `Chart.yaml` outside a real chart: the release and unit test workflows find charts by that file name.

## Read when

| File | Read when |
|---|---|
| [docs/agents/testing.md](docs/agents/testing.md) | Adding or changing a test, or deciding whether a change is proven |
| [docs/agents/compatibility.md](docs/agents/compatibility.md) | Adding or changing a value, a default, a resource name or selector, a chart version or a dependency |
| [docs/agents/pitfalls.md](docs/agents/pitfalls.md) | A CI check fails for no clear reason, preparing a release, or changing a workflow |
