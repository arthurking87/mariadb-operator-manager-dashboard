# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a Helm values management repository for deploying the [mariadb-operator](https://github.com/mariadb-operator/mariadb-operator) (chart version 26.3.0) across multiple Kubernetes clusters and environments.

## Repository Structure

```
operator/stable/{cluster}/{environment}/
  Chart.yaml    # Helm chart reference (same across all envs)
  values.yaml   # Environment-specific Helm values overrides
```

- **Clusters**: `cluster-A`, `cluster-B`
- **Environments**: `TEST`, `STG` (staging), `PROD`
- `cluster-A` has all three environments; `cluster-B` has all three as well

## Helm Deployment

To install or upgrade the operator for a specific cluster/environment:

```bash
helm upgrade --install mariadb-operator mariadb-operator/mariadb-operator \
  --version 26.3.0 \
  -f operator/stable/cluster-A/PROD/values.yaml \
  --namespace mariadb-operator
```

To validate a `values.yaml` against the chart:

```bash
helm template mariadb-operator mariadb-operator/mariadb-operator \
  --version 26.3.0 \
  -f operator/stable/cluster-A/PROD/values.yaml
```

To diff pending changes before applying:

```bash
helm diff upgrade mariadb-operator mariadb-operator/mariadb-operator \
  --version 26.3.0 \
  -f operator/stable/cluster-A/PROD/values.yaml \
  --namespace mariadb-operator
```

(Requires [helm-diff](https://github.com/databus23/helm-diff) plugin.)

## Architecture Notes

Each `values.yaml` configures three operator components:

- **controller** — main reconciliation loop; top-level keys (e.g. `ha`, `logLevel`, `resources`)
- **webhook** — admission webhook; under `webhook:` key; manages its own cert via `cert:` sub-key
- **certController** — manages TLS certs for the webhook; under `certController:` key; enabled by default as an alternative to cert-manager

**CRD management**: `crds.enabled` is `false` in all environments, meaning CRDs must be installed separately via the `mariadb-operator-crds` chart. Do not set `crds.enabled: true` on an existing deployment — uninstalling the chart would delete all MariaDB instances.

**HA**: disabled by default across all environments. When enabling HA, also set `affinity` (pod anti-affinity) and `pdb` for the relevant component.

**Image registries**:
- Operator image: `docker-registry3.mariadb.com/mariadb-operator/mariadb-operator`
- MariaDB image: `docker-registry1.mariadb.com/library/mariadb`
- MaxScale image: `docker-registry2.mariadb.com/mariadb/maxscale`

To pin a specific operator image digest instead of a tag, uncomment the `# digest:` line in the relevant `image:` block.

## Adding a New Cluster or Environment

1. Create the directory: `operator/stable/{cluster}/{env}/`
2. Copy `Chart.yaml` from an existing environment (it is identical across all)
3. Copy the nearest `values.yaml` and customize for the new target
