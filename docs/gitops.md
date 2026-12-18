# GitOps (Flux CD & Argo CD)

Upon release, GitHub Actions packages [`deploy/helm/`](../deploy/helm/) (bundling the locked `longhorn` subchart dependency) and publishes it as an OCI artifact to GHCR (`oci://ghcr.io/joeckr/charts/lab-longhorn-pvc`).

---

## Flux CD (`OCIRepository` + `HelmRelease`)

Ensure [`manifests/namespace.yaml`](../manifests/namespace.yaml) is applied (or manage the `Namespace` with the `privileged` PSA labels directly in Flux):

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: longhorn-system
  labels:
    pod-security.kubernetes.io/enforce: privileged
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/audit: privileged
    pod-security.kubernetes.io/audit-version: latest
    pod-security.kubernetes.io/warn: privileged
    pod-security.kubernetes.io/warn-version: latest
---
apiVersion: source.toolkit.fluxcd.io/v1beta2
kind: OCIRepository
metadata:
  name: lab-longhorn-pvc
  namespace: flux-system
spec:
  interval: 1h
  url: oci://ghcr.io/joeckr/charts/lab-longhorn-pvc
  ref:
    semver: ">=0.1.0"
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: longhorn
  namespace: longhorn-system
spec:
  interval: 30m
  targetNamespace: longhorn-system
  chartRef:
    kind: OCIRepository
    name: lab-longhorn-pvc
    namespace: flux-system
  install:
    crds: CreateReplace
  upgrade:
    crds: CreateReplace
```

---

## Argo CD (`Application`)

When deploying with Argo CD:

1. Use `managedNamespaceMetadata` with `CreateNamespace=true` so Argo CD labels `longhorn-system` as `privileged` before syncing workloads.
2. Override `longhorn.preUpgradeChecker.jobEnabled: false` because Argo CD maps Helm `pre-upgrade` hooks to `PreSync`, which would otherwise run on initial install before `longhorn-service-account` exists.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: longhorn
  namespace: argocd
spec:
  project: default
  source:
    repoURL: ghcr.io/joeckr/charts
    chart: lab-longhorn-pvc
    targetRevision: 0.1.0
    helm:
      valuesObject:
        longhorn:
          preUpgradeChecker:
            jobEnabled: false
  destination:
    server: https://kubernetes.default.svc
    namespace: longhorn-system
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    managedNamespaceMetadata:
      labels:
        pod-security.kubernetes.io/enforce: privileged
        pod-security.kubernetes.io/enforce-version: latest
        pod-security.kubernetes.io/audit: privileged
        pod-security.kubernetes.io/audit-version: latest
        pod-security.kubernetes.io/warn: privileged
        pod-security.kubernetes.io/warn-version: latest
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
```
