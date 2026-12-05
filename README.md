# lab-longhorn-pvc

Source of truth, documentation, and Helm umbrella chart extending the official [Longhorn](https://longhorn.io/) Helm chart (`v1.13.0`) for deployment into Kubernetes clusters enforcing `restricted` **Pod Security Standards (PSS)** by default.

---

## Features

- **Helm Umbrella Chart (`deploy/helm/`)**:
  - Wraps and locks the upstream `longhorn/longhorn` (`v1.13.0`) Helm chart.
  - Pins all Longhorn workloads and RBAC subjects to `longhorn-system` (`namespaceOverride: "longhorn-system"`).
  - Pre-configured defaults for compact clusters: `2` replicas, `best-effort` data locality, and control-plane node tolerations across both Helm-managed and Longhorn-spawned pods.
  - Optional declarative `Namespace` template (`deploy/helm/templates/namespace.yaml`) and extra `StorageClass` definitions (`deploy/helm/templates/storageclass.yaml`).
- **Privileged Namespace Manifest (`manifests/namespace.yaml`)**:
  - Standalone `Namespace` manifest configuring `pod-security.kubernetes.io/{enforce,audit,warn}: privileged` specifically for `longhorn-system` before Helm installation.
- **Structured Documentation (`docs/`)**:
  - Dedicated documentation directory for deployment prerequisites, GitOps (Flux CD & Argo CD), PSS security architecture, and PVC verification workflows.
- **Environment & Tooling (`mise` & `hk`)**:
  - `mise.toml`: Tool version management (`helm`, `betterleaks`, `addlicense`, `trivy`, `actionlint`, `shellcheck`, `zizmor`, `hk`, `pkl`, `tombi`, `yamllint`) and deployment task aliases.
  - `hk.pkl`: Git hooks and checks enforcing Conventional Commits, branch protection, secret scanning (`betterleaks`), Helm linting, IaC misconfiguration scanning (`trivy config`), workflow linting (`actionlint`), security audits (`zizmor`), YAML/TOML linting, shell checking (`shellcheck`), and license checks (`addlicense`).
- **GitHub Actions CI (`.github/workflows/`)**:
  - Reusable workflows powered by [`joeckr/ci-templates`](https://github.com/joeckr/ci-templates) (`v1.25.0`):
    - `lint.yml`: Lints GitHub Actions workflows (`actionlint`), Conventional Commits (`commitlint`), and shell scripts (`shellcheck`).
    - `security.yml`: Scans commits and PRs for secret leaks (`betterleaks`), IaC misconfigurations (`trivy-config` across `deploy/`), and workflow security audits (`zizmor`).
    - `release.yml`: Automated Semantic Versioning, git tagging, release notes, `deploy/helm/Chart.yaml` version syncing, and publishing the Helm chart to GHCR as an OCI artifact.
    - `test_release.yml`: PR dry-run preview for Semantic Versioning and Helm chart packaging.

---

## Documentation

Extended guides live under [`docs/`](docs/README.md):

- [Deployment Guide](docs/deployment.md) — Cluster prerequisites (standard Linux & Talos Linux), chart defaults & customizations, Helm CLI deployment, UI access, and safe uninstallation.
- [GitOps (Flux CD & Argo CD)](docs/gitops.md) — Reconciling the published GHCR OCI chart with Flux CD and Argo CD.
- [Security & Pod Security Standards](docs/security.md) — Architecture diagram, `privileged` `longhorn-system` isolation, and `restricted` PSS consumer guidance (`fsGroup`).
- [Testing & Validation](docs/testing.md) — Local validation checks and end-to-end PVC test in a `restricted` namespace.

---

## Directory Structure

```text
.
├── .github/
│   ├── dependabot.yml
│   └── workflows/
│       ├── dependabot-auto-merge.yml
│       ├── lint.yml                 # Lints workflows, commits, and shell scripts
│       ├── security.yml             # Scans for secrets, IaC misconfigs, and workflow security
│       ├── release.yml              # Semantic release and Helm chart publishing to GHCR
│       └── test_release.yml         # PR dry-run test for releases and chart packaging
├── deploy/
│   └── helm/
│       ├── Chart.yaml               # Umbrella Helm chart definition extending longhorn/longhorn
│       ├── Chart.lock               # Locked upstream Longhorn chart digest
│       ├── values.yaml              # Default configuration values and upstream overrides
│       ├── .helmignore              # Ignore rules for chart packaging
│       └── templates/
│           ├── _helpers.tpl         # Chart label and naming helpers
│           ├── namespace.yaml       # Optional privileged Namespace resource for GitOps/rendering
│           ├── storageclass.yaml    # Optional additional Longhorn StorageClasses
│           └── NOTES.txt            # Post-install verification instructions
├── docs/
│   ├── README.md                    # Documentation index
│   ├── deployment.md                # Prerequisites, defaults, and Helm deployment guide
│   ├── gitops.md                    # Flux CD and Argo CD deployment guides
│   ├── security.md                  # Pod Security Standards architecture and compliance
│   └── testing.md                   # Validation and restricted-namespace PVC test
├── manifests/
│   └── namespace.yaml               # Declarative `longhorn-system` Namespace with `privileged` PSA labels
├── hk.pkl                           # hk git hooks and checks configuration
├── mise.toml                        # Mise tools and operational tasks
└── README.md
```

---

## Quick Start & Tasks

### Setup

```sh
# Install tools and git hooks
mise run install
```

### Available Tasks

Run tasks with `mise run <task>`:

| Task | Description | Command |
|---|---|---|
| `install` | Install tools, set up git hooks, and apply GitHub repo settings | `hk install --mise` (depends on `repo-settings`) |
| `repo-settings` | Enable delete-branch-on-merge, security alerts, and branch ruleset via `gh` | `gh repo edit ...` |
| `hk` (or `check`) | Run all linters and hook checks | `hk check --all` |
| `helm-d` | Add Longhorn Helm repo and build chart dependencies | `helm dependency build deploy/helm/` |
| `helm-up` | Update upstream Longhorn dependency and `Chart.lock` | `helm dependency update deploy/helm/` |
| `helm-l` | Lint Helm umbrella chart | `helm lint deploy/helm/` |
| `helm-t` | Render Helm chart templates to `rendered.yaml` | `helm template longhorn deploy/helm/ --namespace longhorn-system > rendered.yaml` |
| `helm-ns` | Apply `privileged` PSS `longhorn-system` namespace | `kubectl apply -f manifests/namespace.yaml` |
| `helm-i` | Apply privileged namespace and install/upgrade Longhorn | `helm upgrade --install longhorn deploy/helm/ --namespace longhorn-system` |
| `helm-u` | Confirm deletion flag and uninstall Longhorn from `longhorn-system` | `helm uninstall longhorn --namespace longhorn-system` |
| `ui` | Port-forward Longhorn UI to `http://localhost:8080` | `kubectl -n longhorn-system port-forward svc/longhorn-frontend 8080:80` |
| `trivy-config` | Scan `deploy/` for IaC misconfigurations | `trivy config --severity CRITICAL,HIGH --exit-code 1 --skip-dirs deploy/helm/charts deploy` |
| `trivy-fs` | Scan repository filesystem for security vulnerabilities | `trivy fs .` |

---

## Conventional Commits & Releases

Commits must follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:
- `feat: add new feature` -> Triggers a **minor** release (e.g., `v0.1.0` -> `v0.2.0`).
- `fix: resolve issue` -> Triggers a **patch** release (e.g., `v0.1.0` -> `v0.1.1`).
- `feat!: breaking change` -> Triggers a **major** release.
- `chore:`, `docs:`, `ci:`, `test:`, `refactor:` -> Maintenance changes (no release bump).

Upon merging to `main`, the `release.yml` workflow automatically computes the next version, updates `version` and `appVersion` in `deploy/helm/Chart.yaml`, creates a Git tag, publishes a GitHub Release, and packages and pushes the Helm chart to GHCR.

## Support

If you find this project useful, consider supporting my work on [Ko-fi](https://ko-fi.com/joeckr):

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/joeckr)

## License

Please refer to the `LICENSE` file for details.
