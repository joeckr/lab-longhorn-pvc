# Deployment Guide

This repository maintains [`deploy/helm/`](../deploy/helm/) as the Helm umbrella chart wrapping the official upstream `longhorn/longhorn` (`v1.13.0`) chart alongside a standalone privileged namespace manifest in [`manifests/namespace.yaml`](../manifests/namespace.yaml).

---

## Cluster Prerequisites

Before deploying this chart, ensure your Kubernetes cluster meets the following requirements:

1. **Node Storage Utilities**:
   - **Standard Linux distributions**: `open-iscsi` (`iscsid` running and enabled), `util-linux` (`findmnt`, `grep`, `awk`, `blkid`, `lsblk`), and `curl` installed on each storage node. (Install `nfs-common` / `nfs-utils` if using `ReadWriteMany` volumes, or `cryptsetup` / `dmsetup` if using encrypted volumes.)
   - **Immutable OS distributions (e.g., Talos Linux)**: Ensure system extensions providing `iscsi-tools` and `util-linux-tools` are installed on participating nodes.
2. **Privileged `longhorn-system` Namespace**:
   - In clusters enforcing `restricted` or `baseline` PSA cluster-wide, the `longhorn-system` namespace must carry `pod-security.kubernetes.io/enforce: privileged` (provided in [`manifests/namespace.yaml`](../manifests/namespace.yaml)) and, if your API server admission configuration restricts privileged namespaces, be listed in the `PodSecurity` admission controller's `exemptions.namespaces`.

---

## Chart Defaults & Customizations

[`deploy/helm/values.yaml`](../deploy/helm/values.yaml) extends the upstream `longhorn/longhorn` (`1.13.0`) chart with defaults tuned for compact clusters:

| Setting | Default in `deploy/helm/values.yaml` | Purpose |
|---|---|---|
| `longhorn.namespaceOverride` | `"longhorn-system"` | Pins all Longhorn resources and RBAC `ClusterRoleBinding` subjects to `longhorn-system` when rendered as a subchart. |
| `longhorn.global.tolerations` | `control-plane` & `master` (`Exists`, `NoSchedule`) | Allows Helm-managed workloads (`longhorn-manager`, `longhorn-global-manager`, `longhorn-driver-deployer`, `longhorn-ui`, hook Jobs) to schedule on tainted control-plane nodes. |
| `longhorn.defaultSettings.taintToleration` | `node-role.kubernetes.io/control-plane:NoSchedule;...` | Allows Longhorn's dynamically spawned system pods (`instance-manager`, `engine-image`, `longhorn-csi-plugin`, CSI sidecars) to schedule on control-plane nodes. |
| `longhorn.csi.kubeletRootDir` | `"/var/lib/kubelet"` | Standard kubelet root directory for the CSI plugin. |
| `longhorn.defaultSettings.defaultDataPath` | `"/var/lib/longhorn"` | Host directory on cluster nodes where Longhorn stores volume replicas. |
| `longhorn.persistence.defaultClassReplicaCount` | `2` | Default replica count for PVCs using the default `longhorn` `StorageClass`. |
| `longhorn.defaultSettings.defaultReplicaCount` | `{ v1: "2", v2: "2" }` | Matches UI/API volume creation replica defaults to the `StorageClass` replica count. |
| `longhorn.persistence.defaultDataLocality` | `best-effort` | Prefers keeping a local replica on the same node as the consuming pod to reduce network I/O without blocking scheduling. |
| `longhorn.csi.*ReplicaCount` & `longhornGlobalManager.replicas` | `2` | Right-sizes CSI sidecar controllers and Global Manager replicas for compact clusters while retaining HA failover. |
| `namespace.create` | `false` | Optional declarative `Namespace` template (`deploy/helm/templates/namespace.yaml`) for standalone template rendering or GitOps workflows. |
| `additionalStorageClasses` | `[]` | Optional list (`deploy/helm/templates/storageclass.yaml`) to declaratively create extra `StorageClass` presets (e.g., `longhorn-retain` with `reclaimPolicy: Retain`). |

---

## Deploying via Helm CLI (`mise`)

> [!IMPORTANT]
> Do **not** rely on `helm install --create-namespace` alone on a cluster enforcing `restricted` PSA by default. Helm's `--create-namespace` creates an **unlabeled** namespace, causing PSA to reject Longhorn's privileged DaemonSets and hook Jobs. Always apply [`manifests/namespace.yaml`](../manifests/namespace.yaml) first—`mise run helm-i` automates this dependency automatically.

```sh
# 1. Lint and preview rendered manifests locally
mise run helm-l
mise run helm-t

# 2. Apply privileged `longhorn-system` namespace and install/upgrade Longhorn
mise run helm-i

# 3. Verify pods, storage nodes, and StorageClass
kubectl -n longhorn-system get pods
kubectl -n longhorn-system get nodes.longhorn.io
kubectl get storageclass

# 4. Access the Longhorn UI locally at http://localhost:8080
mise run ui
```

For GitOps deployments using the published GHCR OCI artifact, see [GitOps (Flux CD & Argo CD)](gitops.md).

---

## Uninstalling Longhorn

To protect persistent data against accidental deletion, Longhorn blocks uninstallation until the `deleting-confirmation-flag` setting is explicitly set to `"true"`. The `mise run helm-u` task patches this setting automatically before uninstalling:

```sh
# 1. Patch deleting-confirmation-flag and uninstall the Helm release
mise run helm-u

# 2. Optionally remove the namespace once cleanup finishes
kubectl delete -f manifests/namespace.yaml
```
