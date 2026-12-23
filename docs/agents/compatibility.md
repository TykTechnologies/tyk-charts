---
description: What must keep working when users upgrade a chart, and how chart versions and pins fit together. Read before adding or changing a value, a default, a resource name or selector, a version or a dependency.
paths: ["**/values.yaml", "**/templates/**", "**/Chart.yaml", "**/Chart.lock"]
---

# Compatibility

## Values

- **Read a new value as if it were missing.** With `helm upgrade --reuse-values` the old release's values are used, so a key you just added does not exist. Use `| default dict` before reading inside a map, and test with the key unset.
- **A missing key must keep the old behaviour.** The Gateway's `setup-directories` init container takes its user id from the main container when its own is not set, so both match after an upgrade.
- **Use `hasKey` when `0` or `false` is a valid choice.** `default` treats both as unset. `maxSurge` in `components/tyk-gateway/templates/deployment-gw-repset.yaml` and `backoffLimit` in the bootstrap jobs do this.
- **`{}` does not clear a map.** Helm merges the component's defaults back in. That is why each security context has an `enabled` switch: missing means on, `false` leaves the block out.
- **Do not rename, move or remove a value.** Add the new one and keep reading the old one.
- **A changed default reaches every user who did not set it.** Treat it as a behaviour change and say so in the pull request.

## Kubernetes objects

- A Deployment's or StatefulSet's `selector.matchLabels` cannot change after install: an upgrade that changes it fails. The same goes for a StatefulSet's volume claim templates.
- Resource names come from each chart's `fullname` helper. A new name makes Helm delete the old object and create another.
- Helm installs the files in a chart's `crds/` folder once and never upgrades them. Users apply Operator CRD updates themselves, from `tyk-operator-crds/`.

## Versions and pins

- The umbrella charts and every component except the Operator share one version, and are bumped together: each `Chart.yaml`, the umbrella charts' `dependencies` and their `Chart.lock`.
- The Operator chart has its own version, set in the Operator's repository.
- Pins are exact. If a component's version changes and a pin does not, `helm dependency update` fails with "can't get a valid version" in every umbrella chart that uses it.
- Image tags are values too, set in both the component and the umbrella charts. When you change one, check the others.
