# Security & Pod Security Standards (PSS)

Hardened Kubernetes clusters enforce the **Pod Security Admission (PSA)** `restricted` profile across user namespaces by default. While application workloads run rootless with all Linux capabilities dropped, **Longhorn** is a kernel-integrated distributed block storage and CSI system that requires elevated host privileges inside its isolated `longhorn-system` namespace—without weakening the `restricted` posture of application namespaces consuming Longhorn PVCs.

---

## Architecture

```mermaid
flowchart TB
    subgraph Nodes["Kubernetes Cluster Nodes"]
        Deps["Host Prerequisites: open-iscsi + mount utilities"]
        Data["Host Storage Path: /var/lib/longhorn"]
    end

    subgraph PrivilegedNS["Namespace: longhorn-system (PSS: privileged)"]
        Mgr["longhorn-manager & global-manager"]
        IM["instance-manager & engine-image"]
        CSI["longhorn-csi-plugin & CSI sidecars"]
        SC["StorageClass: longhorn (2 replicas, best-effort)"]
    end

    subgraph RestrictedNS["Application Namespaces (PSS: restricted)"]
        Pod["Unprivileged App Pod (runAsNonRoot: true, fsGroup: 1031)"]
        PVC["PersistentVolumeClaim (storageClassName: longhorn)"]
    end

    Nodes --> PrivilegedNS
    Mgr --> IM
    Mgr --> CSI
    CSI --> SC
    PVC --> SC
    Pod --> PVC
```

---

## Why `longhorn-system` Requires `privileged` Pod Security

A `baseline` or `restricted` PSS profile blocks Longhorn pods at admission time because Longhorn's control and data plane components perform host-level storage operations:

| Component | Required Privileges | Reason |
|---|---|---|
| `longhorn-manager` (`DaemonSet`) | `privileged: true`, `hostPath` (`/dev`, `/proc`, `/boot`, `/etc`, `/var/lib/longhorn`), `mountPropagation: Bidirectional` | Discovers host disks, manages node block devices, and coordinates volume mounts with host propagation. |
| `instance-manager` & `engine-image` | `privileged: true`, `hostPath` | Manages block replicas, iSCSI targets (`iscsid`/`iscsiadm`), and data engines per node. |
| `longhorn-csi-plugin` (`DaemonSet`) | `privileged: true`, `hostNetwork: true`, `hostPID: true`, `mountPropagation: Bidirectional` | Attaches iSCSI block devices on the host, formats filesystems (`ext4`/`xfs`), and bind-mounts volumes into `/var/lib/kubelet/pods`. |
| `longhorn-driver-deployer` & Upgrade Jobs | `runAsUser: 0` / `privileged: true` | Bootstraps CSI deployments and performs pre-upgrade host kernel/environment checks. |
| **Consumer Workloads (Other Namespaces)** | **None (`restricted` PSS compliant)** | **Run with `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `seccompProfile: RuntimeDefault`, and `fsGroup` for PVC write access.** |

---

## Consuming Longhorn PVCs in `restricted` PSS Namespaces

Application namespaces remain strictly under `pod-security.kubernetes.io/enforce=restricted`. Because newly formatted `ext4`/`xfs` block volumes are owned by `root:root` (`0755`) by default, non-root containers (`runAsNonRoot: true`) **must** set `spec.securityContext.fsGroup` (for example `fsGroup: 1031` with `fsGroupChangePolicy: OnRootMismatch`) so `kubelet` automatically grants group write access on the mounted volume without requiring root `initContainers`.

See [Testing & Validation](testing.md) for a complete self-contained `PersistentVolumeClaim` + `restricted` `Pod` verification manifest.
