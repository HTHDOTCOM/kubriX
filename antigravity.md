# kubriX — Project Guide (`antigravity.md`)

> Clear-cut reference for understanding what **kubriX** is, how it is structured, how it operates from Day-0 bootstrap through Day-2 team delivery, and what rules and edge cases govern work in this repository.
>
> For the exhaustive, line-by-line technical architecture covering every subsystem, chart, template, workflow, secret path, and file in the repository, see [`architecture/antigravity.md`](architecture/antigravity.md).

---

## 1. What kubriX Is

**kubriX** (current release: **`v8.0.0`**, Apache License 2.0, created by **suXess-IT**) is an **open-source, opinionated, GitOps-driven Internal Developer Platform (IDP) distribution for Kubernetes**.

Instead of asking platform teams to stitch together 20–30 CNCF tools from scratch, kubriX packages curated open-source tools as modular Helm wrapper charts (**"bricks"**), integrates them out of the box (TLS, DNS, SSO/OIDC, Secrets, Metrics/Logs/Traces, Dashboards, Alerts, Policy Enforcement, Cost, Virtualization, Backstage Portal, and Multi-Stage Delivery Pipelines), and reconciles the entire platform declaratively through **Argo CD**.

### OSS vs. kubriX Prime

This repository (`kubriX`) is the **Open Source (OSS)** distribution. Several templates, scripts, and CI workflows contain hooks or conditional branches for **kubriX Prime** (`suxess-it/kubriX-prime`, the commercial enterprise extension):

- `kubriXPlan: oss` is injected into every platform chart by `platform-apps/target-chart`. Templates under `templates/oss/` render OSS-specific resources; Prime adds `-prime.yaml` / `-prime.yaml.tmpl` values layers, hub-and-spoke multi-cluster support, PR preview environments, and extra RBAC/alerting features.
- Upstream OSS merges to `main` automatically notify `kubriX-prime` via `.github/workflows/notify-kubrix-prime.yml` (`repository_dispatch`), and Prime pulls updates via `sync-upstream.yaml` / `sync-release-tag.yaml`.

---

## 2. Core Mental Model (5 Pillars)

Understanding kubriX comes down to five clean design patterns:

1. **GitOps App-of-Apps Bootstrap (`bootstrap-app-*.yaml` → `platform-apps/target-chart` → `platform-apps/charts/*`)**
   - `install-platform.sh` installs a bootstrap Argo CD via Helm (`bootstrap-argocd-values.yaml`), registers the Git repository, and applies one root Argo CD `Application` named `sx-bootstrap-app` (from `bootstrap-app-<KUBRIX_TARGET_TYPE>.yaml`).
   - `sx-bootstrap-app` renders `platform-apps/target-chart`, which generates one child Argo CD `Application` (`sx-<app>`) per enabled brick, ordered by numeric **sync waves** (`-12` → `-10` → `-8` → `0`).
   - Argo CD immediately adopts and self-manages itself (`sx-argocd` at wave `0`).

2. **8-Layer Modular Helm Values Architecture**
   - Platform charts never hardcode environment-specific values in a single monolithic file. Instead, `platform-apps/target-chart` passes an ordered list of values files (`ignoreMissingValueFiles: true`) so later layers selectively override earlier ones:
     1. `values-kubrix-default.yaml` — kubriX opinionated defaults
     2. `values-cluster-${clusterType}.yaml` — e.g. `values-cluster-kind.yaml`
     3. `values-provider-${cloudProvider}.yaml` — `on-prem`, `aks`, `peak`, `metalstack`
     4. `values-ha-enabled.yaml` — high-availability overrides (optional)
     5. `values-size-${tShirtSize}.yaml` — sizing overrides (e.g. `small`)
     6. `values-security-strict.yaml` — hardened security overrides (optional)
     7. `values-customer-generated.yaml` — rendered at bootstrap from `*.yaml.tmpl` via `gomplate`
     8. `values-customer.yaml` — customer-owned manual overrides (never overwritten by kubriX defaults)

3. **Zero-Secrets-in-Git Loop (`.secrets` → OpenBao → ESO + Crossplane)**
   - At bootstrap, `.secrets/createsecret.sh` reads `.secrets/.envoss.yaml` and generates random passwords/keys (`openssl rand`, plus bcrypt hashes via `htpasswd`) into temporary Kubernetes `Secret`s and `PushSecret`s.
   - Once **OpenBao** (open-source HashiCorp Vault fork) initializes and unseals itself via sidecar containers and configures its `kubrix` namespace + `kubrix-kv/` KV v2 mount via **Crossplane (`provider-vault`)**, the installer applies the `PushSecret`s to seed OpenBao, waits for sync, and **deletes the `PushSecret`s** so OpenBao becomes the single source of truth.
   - All platform services and team workloads read credentials from OpenBao via **External Secrets Operator (ESO)** using `ClusterSecretStore/openbao-backend` (15s refresh interval).

4. **Declarative Identity & SSO Mesh (Keycloak + Crossplane)**
   - **Keycloak** (deployed via Keycloak Operator + CloudNativePG PostgreSQL) is configured declaratively via **Crossplane (`provider-keycloak`)** inside `platform-apps/charts/keycloak`: realm `kubrix`, OIDC clients (`backstage`, `openbao`), group-membership protocol mapper, demo users, groups (`admins`, `editors`, `viewers`, `backstage-admin`), and optional 2FA/OTP browser flow.
   - **Backstage** syncs users/groups from Keycloak every 1 minute (`keycloakOrg` provider) and enforces role permissions via CSV RBAC policies.

5. **Self-Service Golden Path (Backstage → `team-onboarding` → Argo CD ApplicationSet → Kargo)**
   - Teams onboard via the Backstage `Team-Onboarding` scaffolder template, which creates `<org>/<team>-apps` and opens a PR adding the team to `platform-apps/charts/team-onboarding/values-customer.yaml`.
   - `sx-team-onboarding` creates an isolated **App-Definition Namespace** (`adn-<team>`), a restricted Argo CD `AppProject` (`<team>-project` with `sourceNamespaces: [adn-<team>]`), an app-of-apps `Application`, repo credentials from OpenBao, Grafana alerting routes, and an SCM-Provider `ApplicationSet`.
   - When a team scaffolds an app (e.g., `multi-stage-app-with-kargo-pipeline` or `kubrix-kubevirt-template`) containing an `app-stages.yaml` file, the team's `ApplicationSet` automatically renders `team-apps/onboarding-apps-charts/multi-stage-app-with-kargo-pipeline`, creating a **Kargo** `Project`, `Warehouse`, `Stage`s (`test` → `qa` → PR-gated `prod`), and per-stage Argo CD `Application`s deploying into `<team>-<app>-<stage>`.

---

## 3. Repository Map at a Glance

| Path | Count | Purpose |
|---|---|---|
| `/` (root) | 26 files | `install-platform.sh` (main bootstrap/convergence orchestrator), `openbao-group-recovery.sh`, `Dockerfile` (installer image), `install-manifests.yaml` (in-cluster installer Job), `bootstrap-argocd-values.yaml`, 9 `bootstrap-app-*.yaml` root Argo CD Applications, `agent-graph.html` (interactive D3 graph), `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `renovate.json`, `release-please-config.json`, `CHANGELOG.md` |
| `platform-apps/target-chart/` | 14 files | App-of-Apps Helm chart generating `sx-<app>` Argo CD Applications for all target profiles (`values-kubrix-default.yaml`, 9 profile files, `templates/oss/application.yaml`) |
| `platform-apps/charts/` | 32 charts (359 files) | Modular Helm wrapper charts for every platform brick (`Chart.yaml`, `Chart.lock`, aspect `values-*.yaml`, custom `templates/`, `dashboard-files/`, alerting/recording rules) |
| `backstage-resources/` | 104 files | Backstage Catalog `Location`s and entities (`entities/`), 6 Scaffolder Software Templates + skeletons (`templates/`), TechDocs (`mkdocs.yaml`, `docs/`), and MADR v3 Architecture Decision Records (`adr/`) |
| `team-apps/` | 12 files | `onboarding-apps-charts/multi-stage-app-with-kargo-pipeline` Helm chart used by `team-onboarding` `ApplicationSet`s to provision Kargo pipelines + multi-stage Argo CD Applications |
| `.secrets/` | 2 files | `createsecret.sh` + `.envoss.yaml` declarative bootstrap secret generator (contains no real secrets; generates random values dynamically at install time) |
| `bootstrap/` | 1 file | `customer-config.yaml` (gomplate context written during `KUBRIX_BOOTSTRAP=true`) |
| `.github/` | 51 files | 19 GitHub Actions workflows, 14 shell helpers, 3 Python scripts, 7 CI test suites, GitHub App manifest/docs, KinD config, Trivy/PR templates |
| `.devcontainer/` | 18 files | 4 turnkey VS Code / GitHub Codespaces devcontainer profiles (`delivery`, `observability`, `portal`, `security`) + KinD config + 6 NodePort manifests |
| `e2e-tests/playwright/` | 31 files | Playwright E2E test suite run in-cluster via Testkube (Argo CD, Grafana, Kargo, Keycloak, OpenBao, Backstage RBAC, and full GitOps/Kargo podtato-head Day-1/Day-2 lifecycle) |
| `aws-resources/` | 1 file | Least-privilege AWS Route53 IAM policy for `external-dns` / `cert-manager` |
| `metalstack-resources/` | 4 files | Terraform project (`metal-stack-cloud/metal` v0.2.1) provisioning a bare-metal Kubernetes cluster on metalstack.cloud |
| `.githooks/` | 1 file | `reference-transaction` hook blocking local branch names with `/` |
| `kubeconform-schemas/` *(generated)* | 781 files | Extracted OpenAPI JSON schemas across 78 CRD API groups + `master-standalone` for strict offline `kubeconform` validation |
| `image-list/` *(generated)* | 91 files | Container image inventory (`image-list.md`, `image-list.json` — 89 unique images) + 89 Trivy/Parlay CycloneDX v1.6 SBOMs |
| `trivy-scan-reports/` *(generated)* | 32 files | Daily HIGH/CRITICAL vulnerability scan summaries (`<chart>_scan_summary_report.md`) |
| `helm-chart-list/` *(generated)* | 1 file | Recursive Helm chart dependency list (`helm-chart-list.txt`) |

---

## 4. The 32 Platform Bricks (`platform-apps/charts/`)

| Plane | Bricks (Chart Directory) | Role in kubriX |
|---|---|---|
| **Infrastructure & Edge** | `metallb`, `traefik`, `cert-manager`, `external-dns`, `cnpg`, `minio`, `crossplane`, `prometheus-operator-crds` | Bare-metal LB (`-12`), Ingress controller with `ingress-nginx` compatibility (`-10`), TLS certs (`-10`), 5-provider DNS (`-10`), PostgreSQL operator (`0`), S3 object storage (`0`), IaC control plane (`-10`), monitoring CRDs (`-10`) |
| **Secrets & Identity** | `external-secrets`, `openbao`, `keycloak` | Secret sync operator (`-10`), Raft-backed OpenBao secrets engine + Crossplane KV2/policies/groups (`-8`), Keycloak Operator + OIDC SSO & RBAC identity provider (`0`) |
| **GitOps & Delivery** | `argocd`, `argo-rollouts`, `kargo`, `testkube` | Self-managed GitOps CD engine (`0`), progressive canary/blue-green delivery (`0`), multi-stage Freight promotion (`0`), in-cluster Playwright/curl test runner (`0`) |
| **Observability & FinOps** | `k8s-monitoring`, `mimir`, `loki`, `tempo`, `grafana`, `prometheus-blackbox-exporter`, `kubecost` | Grafana Alloy collectors (`0`), scalable Prometheus metrics (`0`), log aggregation (`0`), distributed tracing (`0`), unified UI/dashboards/60 alert rules (`0`), endpoint probing (`-8`), Kubernetes cost allocation (`0`) |
| **Security, Policy & DR** | `kyverno`, `falco`, `trivy`, `velero`, `velero-ui` | Admission policy engine (`0`), `modern-bpf` runtime threat detection + WebUI (`0`), in-cluster vulnerability/config audit operator (`0`), cluster/PV backup (`0`), Velero web UI |
| **Developer Portal & Onboarding** | `backstage`, `team-onboarding`, `komoplane` | Internal Developer Portal (`ghcr.io/suxess-it/sx-backstage`, `0`), multi-tenant team namespaces/AppProjects/ApplicationSets/alerting (`0`), Crossplane explorer UI |
| **Virtualization** | `kubevirt`, `kubevirt-manager` | Kubernetes-native VMs + CDI base OS DataVolumes (`0`), KubeVirt web management UI (`0`) |

---

## 5. Target Profiles (`platform-apps/target-chart/`)

Each `bootstrap-app-<target>.yaml` selects `values-kubrix-default.yaml` + `values-<target>.yaml` + optional `values-customer.yaml`:

| Target Profile | Intended Environment | Enabled Bricks |
|---|---|---|
| `kubrix-oss-stack` *(default)* | Full OSS production/customer install (rendered from `.tmpl`) | 17 apps on `kind` (10 base + `loki`, `mimir`, `grafana`, `kargo`, `argo-rollouts`, `backstage`, `team-onboarding`); 22 apps on non-`kind` (adds `external-dns`, `falco`, `kyverno`, `velero`, `minio`) |
| `peak` | On-prem / bare-metal Peak profile (rendered from `.tmpl`) | 23 apps (adds `metallb`, `prometheus-blackbox-exporter`, PSA `privileged` namespace labels; omits `external-dns`) |
| `demo-metalstack` | Public metalstack.cloud showcase (`demo.kubrix.cloud`) | 25 apps (adds `external-dns` IONOS, `prometheus-blackbox-exporter`, `kubevirt`, `kubevirt-manager`) |
| `kind-delivery` | CI & Devcontainer: Delivery slice | 15 apps (10 base + `kargo`, `argo-rollouts`, `testkube`, `backstage`, `team-onboarding`) |
| `kind-observability` | CI & Devcontainer: Observability slice | 17 apps (10 base + `prometheus-blackbox-exporter`, `loki`, `mimir`, `tempo`, `grafana`, `testkube`, `team-onboarding`) |
| `kind-portal` | CI & Devcontainer: Portal & Golden Path slice | 14 apps (10 base + `kargo`, `backstage`, `team-onboarding`, `testkube`) |
| `kind-security` | CI & Devcontainer: Security & Backup slice | 14 apps (10 base + `velero`, `minio`, `kyverno`, `testkube`) |
| `kind` | Legacy broad local KinD stack | 18 apps (disables `traefik`, `openbao`, `cnpg`; enables observability, delivery, security, kubecost, portal) |
| `kind-base` | Minimal local KinD base | 10 apps (disables `traefik`; enables `backstage`) |

*(10 common base bricks enabled by default in `values-kubrix-default.yaml`: `prometheus-operator-crds`, `traefik`, `cert-manager`, `crossplane`, `external-secrets`, `openbao`, `argocd`, `k8s-monitoring`, `cnpg`, `keycloak`.)*

---

## 6. How Installation & Convergence Works

kubriX can be installed directly via `./install-platform.sh` or in-cluster via the container image `ghcr.io/suxess-it/kubrix-installer` (`Dockerfile` + `install-manifests.yaml` + `.github/install-kubriX-with-job.sh`).

Key phases executed by `install-platform.sh`:
1. **Prerequisite checks**: Validates required env vars (`KUBRIX_REPO`, `KUBRIX_REPO_PASSWORD`, etc.) and CLI tools (`yq`, `jq`, `kubectl`, `helm`, `curl`, `k8sgpt`, plus `gomplate` if `KUBRIX_BOOTSTRAP=true`).
2. **Optional downstream repo bootstrap (`KUBRIX_BOOTSTRAP=true`)**: Verifies GitHub repo belongs to an Organization, clones upstream kubriX, writes `bootstrap/customer-config.yaml`, renders all `*.yaml.tmpl` files under `platform-apps/` and `backstage-resources/` with `gomplate`, disables any apps listed in `KUBRIX_APP_EXCLUDE`, and pushes to the customer repo using ephemeral credential-scoped Git (`git_with_credentials`).
3. **KinD local cluster setup (`KUBRIX_CLUSTER_TYPE=kind`)**: Patches CoreDNS to rewrite `*.127-0-0-1.nip.io` → `sx-traefik.traefik.svc.cluster.local`, removes `kindnet` resource limits, distributes the root CA secret across 10 namespaces (including `cert-manager`, `backstage`, `openbao`, `cnpg`, `argocd`, `kargo`, `grafana`, `external-secrets`, `testkube`), creates `testkube/git-credentials`, and installs `metrics-server`.
4. **Argo CD + Secrets + App-of-Apps**: Installs `sx-argocd` via Helm (`bootstrap-argocd-values.yaml`), adds the Git repo in-controller, generates/applies initial secrets (`.secrets/createsecret.sh`), applies `bootstrap-app-${KUBRIX_TARGET_TYPE}.yaml`, and discovers expected child Applications ordered by sync wave.
5. **Active Convergence Loop (`wait_until_apps_synced_healthy`)**: Polls all Applications until `Synced` + `Healthy` (default timeout `2400s`), handling:
   - **OpenBao group recovery** (`openbao-group-recovery.sh`): Adopts existing OpenBao external identity groups when Crossplane Upjet hits a duplicate-create race.
   - **PushSecret seeding**: Once `sx-openbao` is ready and `kubrix/` + `kubrix-kv/` exist, applies `pushsecrets.yaml` and waits for `Ready=True`.
   - **Backstage token provisioning**: Once `sx-backstage`, `sx-argocd`, and (if enabled) `sx-grafana` are ready, generates an Argo CD API token + Grafana ServiceAccount token, patches them + `GITHUB_TOKEN` into OpenBao (`kubrix-kv/data/portal/backstage/base`), and triggers a single `force-sync` annotation on `backstage/sx-cnp-secret`.
   - **Monitoring resync**: Triggers one resync of `sx-k8s-monitoring` after initial readiness so CRDs/ServiceMonitors deployed in parallel are picked up.
   - **Stuck-sync watchdog**: Terminates and restarts sync operations stuck `Running` > `300s` or left in `Failed`/`Error`.
6. **Finalization**: Creates OpenBao OIDC `identity/group-alias` mappings for every group, deletes temporary `pushsecrets.yaml`, and prints the KinD root CA cert if applicable.

---

## 7. Working Conventions & Validation Rules

- **Branch naming**: **NEVER use `/` in branch names** (use `feat-my-change`, not `feat/my-change`). Backstage integration breaks on slash-containing branch names; `.githooks/reference-transaction` blocks them locally.
- **Commits & Releases**: Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`) drive **Release Please** (`.release-please-manifest.json` currently `8.0.0`). **Renovate** (`renovate.json`) automerges minor/patch updates labeled `automerge` + `run-cluster-tests` and tracks Helm charts, Crossplane providers, Backstage values, OpenBao images, `helm-images` plugin, and Playwright versions.
- **Helm edits**:
  - Put kubriX defaults in `values-kubrix-default.yaml`; leave `values-customer.yaml` clean for customer overrides.
  - Run `helm dependency update platform-apps/charts/<chart>` whenever `Chart.yaml` dependencies change.
  - Prefer maps over lists (Helm cannot deep-merge lists; `target-chart` uses `applicationMap: true` for this reason).
  - Do not manually edit generated files (`trivy-scan-reports/`, `image-list/`, `helm-chart-list/`, `kubeconform-schemas/`) unless explicitly asked.
- **Validation commands**:
  - Render a single chart: `helm template sx-<chart> --include-crds platform-apps/charts/<chart> -f platform-apps/charts/<chart>/values-kubrix-default.yaml -f platform-apps/charts/<chart>/values-cluster-kind.yaml`
  - Schema validation: `.github/kubeconform.sh kind values-kubrix-default.yaml,values-cluster-kind.yaml ""`
  - Best-practice scoring: `.github/kube-score.sh kind values-kubrix-default.yaml,values-cluster-kind.yaml ""`
  - Target chart unit tests: `bash .github/tests/target-applications.sh`
  - Installer logic unit tests: `bash .github/tests/installer-sync-diagnostics.sh`
- **PR CI & `Cluster Test Gate`**:
  - PRs touching charts automatically run `kubeconform`, `kube-score`, `gitops-diff` (posts rendered manifest + subchart default-value diffs as PR comments), and `trivy-scan-diff` (semantic CVE delta labels).
  - Full KinD + Testkube + Playwright cluster tests (`cluster-test.yml`) are gated by `Cluster Test Gate`: irrelevant PRs pass immediately; code PRs run cluster tests when the `run-cluster-tests` label is applied (handled securely via `request-cluster-tests.yml`) or automatically for Renovate / Prime-sync bots.

---

## 8. Key Architectural Sharp Edges to Remember

1. **Traefik serves `ingressClassName: nginx`**: Almost all charts specify `ingressClassName: nginx` and `nginx.ingress.kubernetes.io/*` annotations, even though **Traefik** is the sole ingress controller. `platform-apps/charts/traefik` enables `providers.kubernetesIngressNGINX` and creates `IngressClass/nginx` (`controller: k8s.io/ingress-nginx`) so Traefik handles them seamlessly.
2. **Crossplane selective MRD activation**: `crossplane` sets `provider.defaultActivations: []` globally to save API server/CRD overhead. Charts that use Crossplane (`openbao`, `keycloak`) explicitly activate only the MRDs they need via `ManagedResourceActivationPolicy` (`vault-mrap`, `keycloak-mrap`).
3. **`team-onboarding` lives in `argocd` namespace**: Its `Application` sets `destinationNamespaceOverwrite: argocd` and `namespaceResourceTracking: false` so pruning/deleting `sx-team-onboarding` never attempts to delete the `argocd` namespace.
4. **Dual MinIO architecture**: `loki` and `mimir` each deploy their own embedded MinIO (using `docker.io/pgsty/silo` / `pgsty/mc` images with `ignoreMinioDeprecation: true`), while standalone `sx-minio` provides S3 buckets for `velero` and `kubecost`. External S3 mode for Loki/Mimir is wired via ESO (`kubrix-kv/data/observability/s3`).
5. **Known minor repo quirks** (documented in detail in [`architecture/antigravity.md`](architecture/antigravity.md#11-technical-audit-findings-architectural-quirks-edge-cases--legacy-artifacts)):
   - `cert-manager/templates/clusterissuer-staging.yaml` has a typo (`.Values.letsEncrypStagingClusterIssuer`).
   - `velero/values-kubrix-default.yaml` defines top-level `backupStorageLocation:` twice, and `external_secret_velero.yaml` checks `velero.configuration.backupStorageLocation` (empty by default) and creates `velero-cloud-credential` (singular) while `velero_bsl.yaml` references `velero-cloud-credentials` (plural).
   - `komoplane` and `velero-ui` exist under `platform-apps/charts/` but are not registered in `target-chart/values-kubrix-default.yaml`.
   - `.github/tests/cluster-test-gate.py` has drifted slightly from the refactored `cluster-test.yml` + `request-cluster-tests.yml` flow.
