# Documentation

Detailed documentation for `lab-longhorn-pvc` lives in this directory, keeping the root [`README.md`](../README.md) focused on a high-level overview and quick start.

## Contents

- [Deployment Guide](deployment.md) — Cluster prerequisites (standard Linux & Talos Linux), chart defaults & customizations (`deploy/helm/values.yaml`), Helm CLI deployment, UI access, and safe uninstallation.
- [GitOps (Flux CD & Argo CD)](gitops.md) — Deploying the published GHCR OCI chart via Flux CD (`OCIRepository` + `HelmRelease`) and Argo CD (`Application`) with privileged namespace management.
- [Security & Pod Security Standards](security.md) — Architecture diagram, why `longhorn-system` requires `privileged` PSA while application namespaces stay `restricted`, and `fsGroup` configuration for non-root consumers.
- [Testing & Validation](testing.md) — Local chart linting, template rendering, Trivy config scanning, and end-to-end PVC verification in a `restricted` PSS namespace.
