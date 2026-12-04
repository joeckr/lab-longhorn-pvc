# Testing & Validation

---

## 1. Local Chart & Security Validation

Before deploying to a cluster, validate the Helm umbrella chart, templates, and IaC configuration locally:

```sh
# Build upstream Longhorn subchart dependency
mise run helm-d

# Lint Helm umbrella chart
mise run helm-l

# Render manifests into rendered.yaml for inspection
mise run helm-t

# Run Trivy IaC misconfiguration scan across deploy/
mise run trivy-config

# Run all repository hook checks (yamllint, actionlint, zizmor, betterleaks, helm-lint, trivy-config, etc.)
mise run check
```

---

## 2. Cluster Rollout Verification

After deploying with `mise run helm-i` (see [Deployment Guide](deployment.md)), confirm namespace labels, pods, nodes, and StorageClasses:

```sh
kubectl get ns longhorn-system --show-labels
kubectl -n longhorn-system get pods
kubectl -n longhorn-system get nodes.longhorn.io
kubectl get storageclass
```

---

## 3. End-to-End Verification in a `restricted` PSS Namespace

Verify dynamic PVC provisioning inside a `restricted` namespace (such as `default`) with the following self-contained test:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: longhorn-restricted-test
  namespace: default
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: longhorn
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: longhorn-restricted-test
  namespace: default
spec:
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 1031
    runAsGroup: 1031
    fsGroup: 1031
    fsGroupChangePolicy: OnRootMismatch
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: writer
      image: busybox:1.37
      command:
        - sh
        - -c
        - "echo 'hello from restricted pod' > /data/test.txt && cat /data/test.txt && sleep 3600"
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: longhorn-restricted-test
```

Verify output and clean up:

```sh
kubectl logs longhorn-restricted-test -n default
kubectl delete pod/longhorn-restricted-test pvc/longhorn-restricted-test -n default
```
