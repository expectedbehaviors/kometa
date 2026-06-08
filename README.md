# Kometa Helm Chart

Baseline Helm chart for [Kometa](https://github.com/Kometa-Team/Kometa) (Plex metadata and collections automation). Uses the [bjw-s app-template](https://github.com/bjw-s/helm-charts).

## Subcharts

| Subchart | Source | Values prefix | Description |
|----------|--------|---------------|-------------|
| **kometa** (app-template) | [bjw-s helm-charts](https://github.com/bjw-s/helm-charts) | `kometa.*` | Deployment, config mount, probes. |
| **onepassworditem** | [OnePasswordItem-helm](https://github.com/expectedbehaviors/OnePasswordItem-helm) | `onepassworditem.*` | Sync config Secret from 1Password. |

## Configuration

Provide `kometa-config` Secret (via `onepassworditem.items` or out-of-band). Kometa has no ingress by default (`service.main.enabled: false`).

## Install

```bash
helm dependency update .
helm template release . -f values.yaml
```
