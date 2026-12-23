# kubriX — Complete System Architecture (`architecture/antigravity.md`)

> Exhaustive technical architecture of **kubriX** (`v8.0.0`, Apache 2.0), synthesized from a complete file-by-file, line-by-line audit of the entire repository (all root scripts/manifests, all 32 platform Helm charts, `target-chart`, all 104 `backstage-resources/` files, all 12 `team-apps/` files, all 51 `.github/` workflows/scripts/tests, all 18 `.devcontainer/` files, all 31 `e2e-tests/playwright/` files, `.secrets/`, `aws-resources/`, `metalstack-resources/`, `bootstrap/`, `.githooks/`, and all generated inventories/schemas/SBOMs/scan reports).

---

## Table of Contents

1. [Executive Architecture Overview & System Topology](#1-executive-architecture-overview--system-topology)
2. [Repository File Inventory & Root Tooling](#2-repository-file-inventory--root-tooling)
3. [Bootstrap & Installation Lifecycle (`install-platform.sh`)](#3-bootstrap--installation-lifecycle-install-platformsh)
4. [GitOps App-of-Apps & Target Profile Architecture (`platform-apps/target-chart/`)](#4-gitops-app-of-apps--target-profile-architecture-platform-appstarget-chart)
5. [Secrets Management & Identity Architecture (OpenBao + ESO + Crossplane + Keycloak)](#5-secrets-management--identity-architecture-openbao--eso--crossplane--keycloak)
6. [Platform Bricks Reference Architecture (All 32 Charts)](#6-platform-bricks-reference-architecture-all-32-charts)
7. [Observability & FinOps Telemetry Pipeline](#7-observability--finops-telemetry-pipeline)
8. [Security, Policy Enforcement, Runtime Protection & Disaster Recovery](#8-security-policy-enforcement-runtime-protection--disaster-recovery)
9. [Developer Portal, Multi-Tenancy & Multi-Stage Delivery (`backstage-resources/`, `team-onboarding`, `team-apps/`)](#9-developer-portal-multi-tenancy--multi-stage-delivery-backstage-resources-team-onboarding-team-apps)
10. [CI/CD, Supply Chain Security, E2E Testing & Dev Environments (`.github/`, `e2e-tests/`, `.devcontainer/`, IaC)](#10-cicd-supply-chain-security-e2e-testing--dev-environments-github-e2e-tests-devcontainer-iac)
11. [Technical Audit Findings: Architectural Quirks, Edge Cases & Legacy Artifacts](#11-technical-audit-findings-architectural-quirks-edge-cases--legacy-artifacts)

---

## 1. Executive Architecture Overview & System Topology

kubriX is a **Kubernetes-native Internal Developer Platform (IDP) distribution** organized into **seven functional planes**, reconciled continuously by **Argo CD** using an **App-of-Apps** pattern backed by modular, aspect-layered Helm wrapper charts ("bricks"):

1. **Bootstrap & GitOps Control Plane**: `install-platform.sh` (or containerized `ghcr.io/suxess-it/kubrix-installer`), `bootstrap-app-<target>.yaml`, `platform-apps/target-chart`, self-managed `sx-argocd`.
2. **Infrastructure, Edge & Storage Plane**: `metallb`, `traefik` (with `kubernetesIngressNGINX` compatibility), `cert-manager`, `external-dns` (5 DNS providers), `cnpg` (CloudNativePG PostgreSQL operator), `minio` (standalone S3), `crossplane`, `prometheus-operator-crds`.
3. **Secrets & Identity Plane**: `external-secrets` (ESO), `openbao` (Raft HA Vault fork + Crossplane `provider-vault`), `keycloak` (Keycloak Operator + CNPG PG 16 + Crossplane `provider-keycloak`).
4. **Continuous Delivery & Testing Plane**: `argocd`, `argo-rollouts`, `kargo`, `testkube`.
5. **Observability & FinOps Plane**: `k8s-monitoring` (Grafana Alloy), `mimir`, `loki`, `tempo`, `grafana` (dashboards + unified alerting), `prometheus-blackbox-exporter`, `kubecost`.
6. **Security, Policy & Disaster Recovery Plane**: `kyverno`, `falco` (`modern-bpf` + `falco-exporter` + `k8s-metacollector` + `falcosidekick`), `trivy` (`trivy-operator`), `velero`, `velero-ui`.
7. **Developer Portal, Multi-Tenancy & Virtualization Plane**: `backstage` (`ghcr.io/suxess-it/sx-backstage` + CNPG PG 16), `team-onboarding`, `team-apps/onboarding-apps-charts/multi-stage-app-with-kargo-pipeline`, `komoplane`, `kubevirt` (+ CDI), `kubevirt-manager`.

### High-Level System Architecture Diagram

```mermaid
flowchart TB
    subgraph BOOT["Bootstrap Layer (Day-0)"]
        INST["install-platform.sh / kubrix-installer Job"]
        SECGEN[".secrets/createsecret.sh + .envoss.yaml"]
        BSAPP["sx-bootstrap-app (platform-apps/target-chart)"]
    end

    subgraph EDGE["Edge, Networking & Core Infra (Waves -12 to -10)"]
        MLB["MetalLB (Wave -12)"]
        TRF["Traefik + IngressClass nginx (Wave -10)"]
        CM["cert-manager + default-issuer (Wave -10)"]
        EDNS["external-dns: AWS/Azure/CF/IONOS/STACKIT (Wave -10)"]
        PROMCRD["prometheus-operator-crds (Wave -10)"]
        CP["Crossplane v2.4.3 (Wave -10)"]
        ESO["External Secrets Operator v2.15.0 (Wave -10)"]
    end

    subgraph SECID["Secrets & Identity Plane (Waves -8 to 0)"]
        OBAO["OpenBao Raft + kubrix-kv + provider-vault (Wave -8)"]
        CNPG["CloudNativePG Operator (Wave 0)"]
        KC["Keycloak Operator + PG16 + provider-keycloak (Wave 0)"]
    end

    subgraph GITOPS["GitOps & Delivery Plane (Wave 0)"]
        ARGO["Argo CD (Self-Managed, Apps-in-any-NS adn-*)"]
        ROLL["Argo Rollouts"]
        KARGO["Kargo Promotion Engine"]
        TK["Testkube (Playwright & curl TestWorkflows)"]
    end

    subgraph OBS["Observability & FinOps Plane (Waves -8 to 0)"]
        BBX["Blackbox Exporter (Wave -8)"]
        ALLOY["k8s-monitoring / Grafana Alloy"]
        MIMIR["Mimir (Metrics + Embedded MinIO)"]
        LOKI["Loki (Logs + Embedded MinIO)"]
        TEMPO["Tempo (Traces)"]
        GRAF["Grafana (Dashboards + 60 Alert Rules)"]
        KCOST["Kubecost"]
    end

    subgraph SECDR["Security, Policy & DR Plane (Wave 0)"]
        KYV["Kyverno (5 Opt-in ClusterPolicies)"]
        FALCO["Falco modern-bpf + Sidekick UI"]
        TRIVY["Trivy Operator"]
        MINIO["Standalone MinIO (velero & kubecost buckets)"]
        VEL["Velero + Velero UI"]
    end

    subgraph PORTAL["Developer Portal & Multi-Tenancy Plane (Wave 0)"]
        BS["Backstage Portal + PG16 + RBAC"]
        TOB["team-onboarding (adn-team, AppProject, AppSet)"]
        KUBE["KubeVirt + CDI + kubevirt-manager"]
        KOMO["Komoplane (Crossplane UI)"]
    end

    INST --> SECGEN
    INST --> BSAPP
    BSAPP --> ARGO
    ARGO --> EDGE & SECID & GITOPS & OBS & SECDR & PORTAL

    SECGEN -. "PushSecrets (deleted post-install)" .-> OBAO
    ESO -- "ClusterSecretStore/openbao-backend" --> OBAO
    CP -- "provider-vault" --> OBAO
    CP -- "provider-keycloak" --> KC
    KC -- "OIDC AuthBackend" --> OBAO
    KC -- "PG 16" --> CNPG
    BS -- "PG 16" --> CNPG
    BS -- "OIDC + 1m Org Sync" --> KC
    BS -- "ESO + Vault K8s Auth" --> OBAO
    BS -- "API Token" --> ARGO
    BS -- "SA Token Proxy" --> GRAF
    BS -- "Scaffolder PRs" --> TOB
    TOB -- "ApplicationSet -> multi-stage-app chart" --> KARGO
    KARGO -- "argocd-update" --> ARGO
    ALLOY -- "Remote Write" --> MIMIR
    ALLOY -- "Push Logs" --> LOKI
    FALCO -- "Alerts" --> LOKI
    GRAF --> MIMIR & LOKI & TEMPO
    VEL & KCOST --> MINIO
    TRF --> CM & EDNS
    KOMO --> CP
```

---

## 2. Repository File Inventory & Root Tooling

### 2.1 Directory Breakdown (Exact File & Line Counts)

| Directory / Area | Files | Lines | Category | Role |
|---|---:|---:|---|---|
| `(root)` | 26 | 4,629 | Authored | Installer, recovery helper, Dockerfile, Job manifest, 9 bootstrap apps, Argo CD bootstrap values, Renovate, Release Please, docs, D3 `agent-graph.html` |
| `platform-apps/target-chart` | 14 | 764 | Authored | App-of-Apps Helm chart and 9 target profile values files |
| `platform-apps/charts` (32 charts) | 359 | 121,374 | Authored + vendored dashboards/CRDs | 32 platform Helm wrapper charts (includes large vendored dashboards in `grafana`/`argocd`/`cnpg`/`openbao`/`trivy`/`velero`/`minio`, KubeVirt/CDI operators in `kubevirt`, and Grafana Agent CRDs in `loki`) |
| `platform-apps/platform-apps.md` | 1 | 1 | Authored | Directory placeholder |
| `backstage-resources` | 104 | 4,567 | Authored | Catalog Locations/Entities, 6 Scaffolder Software Templates + skeletons, TechDocs, 6 MADR v3 ADR files |
| `team-apps` | 12 | 516 | Authored | `multi-stage-app-with-kargo-pipeline` Helm chart |
| `.github` | 51 | 6,042 | Authored | 19 Actions workflows, 14 shell scripts, 3 Python scripts, 7 CI unit tests, templates/configs |
| `e2e-tests/playwright` | 31 | 2,538 | Authored | Playwright E2E configs, GitHub/Keycloak auth self-healing library, service & portal Golden Path specs |
| `.devcontainer` | 18 | 552 | Authored | 4 Codespaces/VS Code devcontainer profiles, Dockerfile, KinD config, 6 NodePort services |
| `.secrets` | 2 | 336 | Authored | Declarative secret generator (`createsecret.sh`, `.envoss.yaml`) |
| `metalstack-resources` | 4 | 108 | Authored | Terraform IaC for metalstack.cloud cluster |
| `aws-resources` | 1 | 24 | Authored | AWS Route53 least-privilege IAM policy |
| `.githooks` | 1 | 23 | Authored | `reference-transaction` hook forbidding `/` in branch names |
| `bootstrap` | 1 | 4 | Authored | `customer-config.yaml` template context |
| `helm-chart-list` | 1 | 335 | **Generated** | Recursive `helm-cascade` dependency inventory |
| `trivy-scan-reports` | 32 | 25,506 | **Generated** | Daily HIGH/CRITICAL Trivy scan tables per chart |
| `image-list` | 91 | 1,727,607 | **Generated** | `image-list.md`, `image-list.json` (89 unique images), 89 CycloneDX v1.6 SBOMs |
| `kubeconform-schemas` | 781 | 901,644 | **Generated** | OpenAPI JSON schemas across 78 CRD API groups + `master-standalone` (380 files) + 2 raw CRD YAMLs |

### 2.2 Root Files Architecture

- **`Dockerfile` (89 lines)**: Multi-arch (`linux/amd64`, `linux/arm64`) installer image (`ghcr.io/suxess-it/kubrix-installer`) based on `ubuntu:26.04` (BuildKit syntax `docker/dockerfile:1.29`). Bundles `gomplate` (`hairyhenderson/gomplate:stable`), `k8sgpt` (`v0.4.41`), `yq`, `kubectl` (latest stable), `helm`, `curl`, `jq`, `git`, `openssl`, `apache2-utils` (`htpasswd`), `install-platform.sh`, and `openbao-group-recovery.sh`. Embeds BuildKit secrets `KIND_KUBRIX_TLS_CRT_PEM` and `KIND_KUBRIX_TLS_KEY_PEM` into `/etc/tls/kind-kubrix-root-tls.crt` and `/etc/tls/kind-kubrix-tls.key` for KinD self-signed CA issuance. Sets `ENV KUBRIX_INSTALLER=true`, runs as non-root `USER runner`, and launches `/work/install-platform.sh`.
- **`install-manifests.yaml` (65 lines)**: In-cluster Kubernetes installer runner: `Namespace/kubrix-install`, `ServiceAccount/kubrix-installer`, `ClusterRoleBinding/kubrix-installer-admin` (`cluster-admin`), and `batch/v1` `Job/kubrix-install-job` (`backoffLimit: 0`, `runAsNonRoot: true`, UID/GID `1001`, `allowPrivilegeEscalation: false`, `25m/256Mi` req, `250m/512Mi` lim) injecting environment variables from `Secret/kubrix-install-secrets`.
- **`bootstrap-argocd-values.yaml` (54 lines)**: Minimal Helm values for the bootstrap Argo CD installation (`argo-cd` `10.10.2`), setting `application.resourceTrackingMethod: annotation`, Lua health checks for `argoproj.io/Application` (requires `Synced` before reporting healthy) and `apiextensions.crossplane.io/ManagedResourceDefinition` (`Established=True` or `InactiveManagedResource`), excluding `*/ProviderConfigUsage`, and setting `redis.image.repository: docker.io/library/redis`.
- **`bootstrap-app-*.yaml` (9 files)**: Identical Argo CD `Application/sx-bootstrap-app` templates differing only in `source.repoURL` (`suxess-it/kubriX` for `kind*`, `kubriX-demo/kubriX-demo` for `kubrix-oss-stack`/`peak`/`demo-metalstack`) and the middle values file (`values-<target>.yaml`) layered between `values-kubrix-default.yaml` and `values-customer.yaml`. Injects `default.repoURL=$ARGOCD_APP_SOURCE_REPO_URL` and `default.targetRevision=$ARGOCD_APP_SOURCE_TARGET_REVISION`.
- **`agent-graph.html` (482 lines)**: Standalone interactive D3.js v7 force-directed architecture graph visualizing platform bricks by sync-wave swimlanes (`-20`, `-15`, `-12`, `-10`, `-8`, `0`), categories, functional dependency edges, and profile filters (`All`, `Core`, `Observability`, `Delivery`, `Portal`, `Security`).
- **`renovate.json` (131 lines)**: Configured with `branchPrefix: "renovate-"` (no slashes!), Crossplane provider/function manager, Backstage `helm-values` manager, 3 custom regex managers (`nikhilsbhat/helm-images` in `.github/`, `quay.io/openbao/openbao` in `openbao`, and `mcr.microsoft.com/playwright` in `testkube` templates mapped to npm `@playwright/test`), automerge + labels `["automerge", "run-cluster-tests"]` on minor/patch updates, semantic commit typing (`feat`+`BREAKING CHANGE` for major, `feat` for minor, `fix` for patch), and `additionalBranchPrefix: "{{parentDir}}-"` for `cluster` (CNPG) subchart updates across multiple parent charts.
- **`release-please-config.json` & `.release-please-manifest.json`**: Simple release-type versioning at root (`.`), current release `8.0.0`, `commit-search-depth: 1000`, `release-search-depth: 200`.
- **`.githooks/reference-transaction` (24 lines)**: Client-side Git hook rejecting creation/update of local branches under `refs/heads/*/*` (enforcing Backstage-compatible hyphenated branch names).
- **`AGENTS.md`, `CLAUDE.md`, `README.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `CODE_OF_CONDUCT.md`, `LICENSE.md`**: Project governance, agent guidelines (`CLAUDE.md` imports `@AGENTS.md`), contributor/E2E setup, Apache 2.0 license, and release changelog.

---

## 3. Bootstrap & Installation Lifecycle (`install-platform.sh`)

`install-platform.sh` (1,330 lines) and its companion library `openbao-group-recovery.sh` (89 lines) orchestrate the complete Day-0 installation and convergence of kubriX.

### 3.1 End-to-End Bootstrap Sequence

```mermaid
sequenceDiagram
    autonumber
    participant User as Operator / CI Job
    participant Script as install-platform.sh
    participant Git as Upstream & Customer Git
    participant K8s as Kubernetes Cluster
    participant Argo as Argo CD (sx-argocd)
    participant OB as OpenBao + Crossplane
    participant BS as Backstage / Grafana

    User->>Script: Execute with KUBRIX_* env vars
    Script->>Script: check_prereqs() (vars + yq, jq, kubectl, helm, curl, k8sgpt, gomplate)
    opt KUBRIX_BOOTSTRAP == true
        Script->>Git: Verify GitHub repo owner.type == Organization
        Script->>Git: Clone upstream (git_with_credentials), checkout branch/orphan
        Script->>Script: Write bootstrap/customer-config.yaml & run gomplate on *.yaml.tmpl
        Script->>Script: Apply KUBRIX_APP_EXCLUDE to target-chart values
        Script->>Git: Commit & push templated GitOps repo to KUBRIX_REPO
    end
    opt KUBRIX_CLUSTER_TYPE == kind
        Script->>K8s: Patch CoreDNS (*.127-0-0-1.nip.io -> sx-traefik)
        Script->>K8s: Remove kindnet resource limits
        Script->>K8s: Distribute root CA secrets across 10 namespaces + testkube/git-credentials
        Script->>K8s: Helm install metrics-server (--kubelet-insecure-tls)
    end
    Script->>K8s: Helm install sx-argocd (v10.10.2, bootstrap-argocd-values.yaml)
    Script->>Argo: argocd repo add KUBRIX_REPO (--core)
    Script->>Script: Run .secrets/createsecret.sh (.envoss.yaml -> secrets.yaml + pushsecrets.yaml)
    Script->>K8s: kubectl apply secrets.yaml (when KUBRIX_GENERATE_SECRETS=true)
    Script->>K8s: Apply bootstrap-app-${KUBRIX_TARGET_TYPE}.yaml (sx-bootstrap-app)
    Script->>Script: Discover ordered child apps via helm template target-chart (sorted by sync-wave)
    Script->>K8s: Ensure k8s-monitoring namespace exists
    loop wait_until_apps_synced_healthy (every 10s up to KUBRIX_BOOTSTRAP_MAX_WAIT_TIME)
        Script->>Argo: Poll sx-bootstrap-app & all child Applications (+ 30s throttled --refresh)
        opt sx-openbao unhealthy / pending
            Script->>OB: recover_openbao_groups() (Upjet PR #782 adoption)
        end
        opt sx-openbao Synced & Healthy (once)
            Script->>OB: wait_for_openbao_namespace_and_mount (kubrix/ & kubrix-kv/)
            Script->>K8s: kubectl apply pushsecrets.yaml & wait Ready=True (120s)
        end
        opt sx-backstage Synced & ArgoCD/Grafana Healthy (once)
            Script->>Argo: Generate backstage API token
            Script->>BS: Create Grafana backstage Viewer ServiceAccount + token
            Script->>OB: PATCH GITHUB_TOKEN, ARGOCD_AUTH_TOKEN, GRAFANA_TOKEN into kubrix-kv/data/portal/backstage/base
            Script->>K8s: Annotate externalsecret backstage/sx-cnp-secret force-sync=<epoch>
        end
        opt sx-k8s-monitoring Synced & Healthy (once)
            Script->>Argo: Trigger one monitoring-resync
        end
        opt Stuck Running > 300s or Failed/Error
            Script->>Argo: restart_app_sync() (terminate-op -> wait 30s -> async sync)
        end
    end
    opt sx-openbao in stack
        Script->>OB: Create identity/group-alias for every OpenBao group against oidc/ accessor
    end
    Script->>K8s: kubectl delete -f pushsecrets.yaml (OpenBao becomes sole source of truth)
```

### 3.2 Complete Environment Variable Contract

| Variable | Default | Validation / Visibility | Purpose |
|---|---|---|---|
| `KUBRIX_REPO` | *(required)* | Printed | Target downstream GitOps repository URL |
| `KUBRIX_REPO_BRANCH` | `main` | Printed | Branch deployed by `sx-bootstrap-app` |
| `KUBRIX_REPO_USERNAME` | `dummy` | Printed | Git username for downstream repo |
| `KUBRIX_REPO_PASSWORD` | *(required)* | **Secret** | Git PAT/token for downstream repo |
| `KUBRIX_BACKSTAGE_GITHUB_TOKEN` | `${KUBRIX_REPO_PASSWORD}` | **Secret** | Token injected into OpenBao for Backstage GitHub integration |
| `KUBRIX_TARGET_TYPE` | `kubrix-oss-stack` | Printed | Selects `bootstrap-app-${KUBRIX_TARGET_TYPE}.yaml` |
| `KUBRIX_CLUSTER_TYPE` | `k8s` | Printed | `k8s` or `kind` (triggers CoreDNS, CA secrets, `metrics-server`) |
| `KUBRIX_BOOTSTRAP_MAX_WAIT_TIME` | `2400` | Printed | Convergence wait timeout in seconds |
| `KUBRIX_INSTALLER` | `false` | Printed | `true` inside container image: clones `KUBRIX_REPO` to `$HOME/kubriX` |
| `KUBRIX_GENERATE_SECRETS` | `true` | Printed | Applies `.secrets/secrettemp/secrets.yaml` and `pushsecrets.yaml` |
| `KUBRIX_GIT_USER_NAME` | `dummy` | Printed | Rendered into `backstage-resources/entities/kubrix-base/base.yaml` |
| `KUBRIX_METALLB_IP` | `" "` | Printed | Rendered into `metallb/values-provider-peak.yaml` |
| `KUBRIX_APP_EXCLUDE` | *(empty)* | Optional | Space-separated app names (without `sx-`) disabled in target-chart and excluded from wait loop |
| `KUBRIX_BOOTSTRAP` | `false` | Printed | Enables upstream clone → `gomplate` templating → push to `KUBRIX_REPO` |
| `KUBRIX_BOOTSTRAP_KEEP_HISTORY` | `true` | Printed | `false` creates orphan `publish` branch; `true` preserves upstream history |
| `KUBRIX_UPSTREAM_REPO` | `https://github.com/suxess-it/kubriX` | Printed | Source kubriX repository when bootstrapping |
| `KUBRIX_UPSTREAM_BRANCH` | `main` | Printed | Upstream branch to clone |
| `KUBRIX_UPSTREAM_REPO_USERNAME` / `PASSWORD` | `dummy` / `" "` | User / **Secret** | Optional credentials for private upstream (e.g., Prime) |
| `KUBRIX_DOMAIN` | `demo-<sha256[:10]>.kubrix.cloud` | Printed | Base ingress domain rendered into `*.yaml.tmpl` |
| `KUBRIX_DNS_PROVIDER` | `ionos` | `none\|aws\|azure\|cloudflare\|ionos\|stackit` | Selects `external-dns` `values-dns-<provider>.yaml` |
| `KUBRIX_CLOUD_PROVIDER` | `on-prem` | `on-prem\|aks\|peak\|metalstack` | Selects `values-provider-<provider>.yaml` |
| `KUBRIX_TSHIRT_SIZE` | `small` | Printed | Selects `values-size-<size>.yaml` |
| `KUBRIX_SECURITY_STRICT` | `false` | Printed | Includes `values-security-strict.yaml` when `true` |
| `KUBRIX_HA_ENABLED` | `false` | Printed | Includes `values-ha-enabled.yaml` when `true` |
| `KUBRIX_CERT_MANAGER_DNS_PROVIDER` | `none` | `none\|aws` | Written to `bootstrap/customer-config.yaml` |
| `KUBRIX_INSTALL_DEBUG` / `KUBRIX_SYNC_DEBUG` | `false` | Optional | `INSTALL_DEBUG` enables `set -x` + sync logs; `SYNC_DEBUG` enables structured `[sync-debug]` / `[sync-resource]` logs without `set -x` |

### 3.3 Security & Resilience Engineering in `install-platform.sh` and `openbao-group-recovery.sh`

- **Credential-scoped Git (`git_with_credentials`)**: Runs in a subshell with `set +x`, disables `GIT_TERMINAL_PROMPT` / `GIT_ASKPASS`, clears ambient helpers, and injects an inline credential helper that returns credentials **only** when both `protocol` and `host` match the target URL — preventing tokens from leaking into `.git/config`, process arguments, or `set -x` traces.
- **Diagnostic redaction (`observe_resource_diagnostics`, `force_backstage_external_secret_refresh`)**: Never prints `Secret` messages (`[Secret message omitted]`) and strips `Bearer ...`, `password|token|authorization|client_secret|root_token=...`, and `https://user:pass@` patterns via `jq` before logging.
- **OpenBao Group Adoption Recovery (`openbao-group-recovery.sh`)**: Mitigates `crossplane/upjet#782` where `groups.identity.vault.upbound.io` (`admins`, `editors`, `viewers` in `sx-openbao`, or Argo CD-tracked team groups in `sx-team-onboarding`) fails to create because the external group already exists in OpenBao without `crossplane.io/external-name`. The helper parses the UUID from the failed Crossplane condition message, verifies the live group directly via `kubectl exec` `bao read -format=json identity/group/id/$id` (passing token over stdin with `set +x`), and applies a compare-and-swap JSON patch (`test` on `metadata.uid` + `metadata.resourceVersion`) to inject `crossplane.io/external-name`.
- **Serialized Sync Recovery (`restart_app_sync`)**: Prevents concurrent recovery races by checking `operationState.startedAt` against the observed operation, calling `argocd app terminate-op --core` only on `running-over-300s`, polling up to 30s for termination before calling `argocd app sync --async --core`, and deferring cleanly if Argo CD already started an automated operation.
- **Failure Forensics (`analyze_all_unhealthy_apps`)**: On timeout, dumps every unhealthy Application YAML, `argocd app get --show-operation`, namespace events, pod descriptions, all container logs, `k8sgpt analyze`, node descriptions/usage, and `kubectl get managed` / `kubectl get pkg`.

---

## 4. GitOps App-of-Apps & Target Profile Architecture (`platform-apps/target-chart/`)

### 4.1 Template Mechanics (`templates/oss/application.yaml`)

`platform-apps/target-chart` (`platform-apps-chart` v0.2.0) renders one `argoproj.io/v1alpha1` `Application` (`sx-<name>` in namespace `argocd`) per enabled brick when `kubriXPlan == "oss"`:

- **Map Mode (`applicationMap: true`) vs. Legacy List Mode (`applicationMap: false`)**:
  - All current profiles set `applicationMap: true`. The template enforces `kindIs "map" .Values.applications`, filters entries where `.enabled` is truthy, and merges `name: $key` over `deepCopy $application` so customers can selectively toggle or override individual apps in `values-customer.yaml` (e.g., `.applications.falco.enabled = false`) without copying the full list.
- **Values File Composition**:
  - Concatenates `$.Values.default.valueFiles` + optional per-app `.valueFiles` (used by `external-dns` to append `values-dns-<provider>.yaml`), with `ignoreMissingValueFiles: true`.
- **Auto-Injected Helm Parameters**:
  - Every child chart receives `kubriXPlan`, `default.repoURL`, `default.targetRevision`, `global.kubriXPlan`, `global.repoURL`, and `global.targetRevision`.
- **Namespace Ownership & Tracking**:
  - Unless `namespaceResourceTracking: false` (explicitly set on `team-onboarding` because it targets the shared `argocd` namespace via `destinationNamespaceOverwrite: argocd`), every Application stamps `managedNamespaceMetadata.annotations["argocd.argoproj.io/tracking-id"]: sx-<name>:app/Namespace:<name>/<name>` alongside `syncOptions: [CreateNamespace=true]` and automated `{prune: true, selfHeal: true}`.

### 4.2 Sync-Wave Deployment Order (Cross-Chart & Intra-Chart)

```mermaid
flowchart LR
    W12["Wave -12\nmetallb"] --> W10["Wave -10\nprometheus-operator-crds\ntraefik\ncert-manager\ncrossplane\nexternal-secrets\nexternal-dns"]
    W10 --> W8["Wave -8\nopenbao\nprometheus-blackbox-exporter"]
    W8 --> W0["Wave 0\nargocd, k8s-monitoring, cnpg, keycloak,\nminio, loki, mimir, tempo, grafana,\nkyverno, falco, trivy, velero,\nargo-rollouts, kargo, testkube,\nbackstage, team-onboarding, kubecost,\nkubevirt, kubevirt-manager"]
```

**Intra-chart sub-waves** coordinate internal CRD/secret/provider dependencies:
- **`openbao`**: `-10` (`Provider/provider-vault` + `DeploymentRuntimeConfig`) → `-8` (`ProviderConfig`) → `2` (`AuthBackendRole/policy-admin`, `Mount/kubrix-kv`) → `3` (`SecretBackendV2`, 4 `Policy`s) → `6` (`Group/editors`, `Group/viewers`) → `7` (`Group/admins`, `ClusterSecretStore/openbao-backend`).
- **`keycloak`**: `-10` (`Provider/provider-keycloak`) → `-9` (4 `ExternalSecret`s) → `-8` (`ProviderConfig`) → `-2` (3 CNPG DB `ExternalSecret`s) → `-1` (CNPG PG 16 `Cluster`) → `0` (`Keycloak` CR, `Ingress`, `MRAP`, dashboards) → `1` (`Realm`) → `2` (`Client/backstage`, `Client/openbao`, `ClientScope`s, observe `realm-management`, `User`s, OIDC discovery `Job`) → `3` (`Group`s, `ProtocolMapper`, observe 3 `Role`s, OpenBao `AuthBackend/oidc-backend`) → `4` (`ClientDefaultScopes`, user `Memberships`) → `5` (`backstage-admin` `Roles`) → `6` (`service-account-backstage` `Memberships`; optional MFA `Role` & `Flow`) → `7` (OpenBao `AuthBackendRole/oidc-backend-role`; optional MFA `auth-cookie` & group 2FA roles) → `8..12` (optional MFA executions/config/binding).
- **`backstage`**: `-9` (`ExternalSecret/sx-oidc-secret`) → `-3` (Crossplane Vault `Policy/backstage-vault` & `AuthBackendRole/backstage-vault-kubernetes`) → `0` (Backstage Deployment, CNPG PG 16, ESO secrets, PushSecret).
- **`kargo`**: `-9` (`ExternalSecret/kargo-admin-secret`) → `0` (Kargo control plane & API).
- **`grafana`**: `-2` (`ExternalSecret/grafana-admin-secret`) → `0` (Grafana StatefulSet, dashboards, alerts).
- **`kyverno`**: `0` (Kyverno controllers) → `1` (`ClusterPolicy/add-ns-quota`, `ClusterPolicy/kargo-project-name-validation-apps-in-any-ns`).
- **`team-onboarding`**: `-1` (`AppProject`) → `0` (`Namespace/adn-<team>`, `app-of-apps`, cred templates, alerting) → `1` (`ExternalSecret/<team>-secret`) → `2` (`ApplicationSet/<team>-appset`).
- **`kubevirt`**: `0` (`virt-operator`) → `1` (`KubeVirt` CR) → `2` (`cdi-operator`) → `3` (`CDI` CR) → `5` (base OS `DataVolume`s).
- **`multi-stage-app-with-kargo-pipeline`**: `-1` (Kargo `Project`) → `0` (`Warehouse`, `ExternalSecret` git creds, `Stage`s, per-stage Argo CD `Application`s).

### 4.3 Complete Target Profile Matrix (All 9 Profiles × All 32 Charts)

| Chart (`sx-<name>`) | Wave | `default` | `kubrix-oss-stack` (k8s / kind) | `peak` | `demo-metalstack` | `kind-delivery` | `kind-obs` | `kind-portal` | `kind-security` | `kind` | `kind-base` |
|---|---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `metallb` | -12 | — | — | **ON** (PSA) | — | — | — | — | — | — | — |
| `prometheus-operator-crds` | -10 | **ON** (SSA) | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** |
| `traefik` | -10 | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | *OFF* | *OFF* |
| `cert-manager` | -10 | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** |
| `crossplane` | -10 | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** |
| `external-secrets` | -10 | **ON** (SSA) | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** |
| `external-dns` | -10 | — | **ON** / — | — | **ON** (IONOS) | — | — | — | — | — | — |
| `openbao` | -8 | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | *OFF* | **ON** |
| `prometheus-blackbox-exporter` | -8 | — | — | **ON** | **ON** | — | **ON** | — | — | — | — |
| `argocd` | 0 | **ON** (SSA) | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** |
| `k8s-monitoring` | 0 | **ON** (SSD+SSA) | **ON** | **ON** (PSA) | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** |
| `cnpg` | 0 | **ON** (SSD+SSA) | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | *OFF* | **ON** |
| `keycloak` | 0 | **ON** (SSD+SSA) | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** |
| `loki` | 0 | — | **ON** | **ON** | **ON** | — | **ON** | — | — | **ON** | — |
| `mimir` | 0 | — | **ON** | **ON** | **ON** | — | **ON** | — | — | **ON** | — |
| `grafana` | 0 | — | **ON** | **ON** | **ON** | — | **ON** | — | — | **ON** | — |
| `tempo` | 0 | — | — | — | — | — | **ON** | — | — | **ON** | — |
| `argo-rollouts` | 0 | — | **ON** | **ON** | **ON** | **ON** | — | — | — | **ON** | — |
| `kargo` | 0 | — | **ON** | **ON** | **ON** | **ON** | — | **ON** | — | **ON** | — |
| `backstage` | 0 | — | **ON** | **ON** (PSA) | **ON** | **ON** | — | **ON** | — | **ON** | **ON** |
| `team-onboarding` | 0 | — | **ON** | **ON** | **ON** | **ON** | **ON** | **ON** | — | **ON** | — |
| `testkube` | 0 | — | — | — | — | **ON** | **ON** | **ON** | **ON** | — | — |
| `falco` | 0 | — | **ON** / — | **ON** (PSA) | **ON** | — | — | — | — | **ON** | — |
| `kyverno` | 0 | — | **ON** / — | **ON** | **ON** | — | — | — | **ON** | **ON** | — |
| `velero` | 0 | — | **ON** / — | **ON** (PSA) | **ON** | — | — | — | **ON** | — | — |
| `minio` | 0 | — | **ON** / — | **ON** | **ON** | — | — | — | **ON** | — | — |
| `kubecost` | 0 | — | — | — | — | — | — | — | — | **ON** | — |
| `kubevirt` | 0 | — | — | — | **ON** | — | — | — | — | — | — |
| `kubevirt-manager` | 0 | — | — | — | **ON** | — | — | — | — | — | — |
| `trivy` | — | *(not in target-chart)* | — | — | — | — | — | — | — | — | — |
| `velero-ui` | — | *(opt-in via customer values)* | — | — | — | — | — | — | — | — | — |
| `komoplane` | — | *(not in target-chart)* | — | — | — | — | — | — | — | — | — |
| **Total Enabled** | | **10** | **22 / 17** | **23** | **25** | **15** | **17** | **14** | **14** | **18** | **10** |

*Legend: `SSA` = `ServerSideApply=true`, `SSD` = `ServerSideDiff=true`, `PSA` = `managedNamespaceMetadata.labels` setting `pod-security.kubernetes.io/{enforce,audit,warn}: privileged`. Both `loki` and `falco` also set `helmOptions.skipCrds: true` in `values-kubrix-default.yaml`.*

---

## 5. Secrets Management & Identity Architecture (OpenBao + ESO + Crossplane + Keycloak)

### 5.1 Zero-Git-Secrets & OIDC SSO Mesh

```mermaid
flowchart LR
    subgraph SEED["Bootstrap Seeding (Transient)"]
        ENV[".secrets/.envoss.yaml"]
        CS["createsecret.sh\n(openssl rand + htpasswd bcrypt)"]
        PS["13 PushSecrets\n(deleted at end of install)"]
    end

    subgraph OBAO["OpenBao (ns: openbao)"]
        INIT["Sidecars: auto-initializer,\nauto-unsealer, vault-initializer"]
        KV["KV v2: kubrix/kubrix-kv"]
        K8SAUTH["Kubernetes Auth\n(roles: crossplane, policy-admin, backstage-vault)"]
        OIDCAUTH["OIDC Auth Backend\n(role: default -> Keycloak)"]
        GRPS["External Groups + Aliases\n(admins, editors, viewers)"]
    end

    subgraph CP["Crossplane Providers"]
        CPV["provider-vault v4.1.0\n(8 active MRDs)"]
        CPK["provider-keycloak v3.2.4\n(16 active MRDs)"]
    end

    subgraph KC["Keycloak (ns: keycloak)"]
        REALM["Realm: kubrix\n(CNPG PG 16)"]
        CLIENTS["OIDC Clients:\nbackstage, openbao"]
        USERS["Users & Groups\n(admins, editors, viewers, backstage-admin)"]
    end

    ESO["ESO ClusterSecretStore:\nopenbao-backend (15s poll)"]
    APPS["Platform & Team ExternalSecrets\n(Backstage, Keycloak, Grafana, Kargo,\nMinIO, Velero-UI, CNPG, Team AppSets/Kargo)"]

    ENV --> CS --> PS -- "One-time push" --> KV
    INIT --> KV & K8SAUTH
    CPV -- "Mount, Policies, Groups" --> OBAO
    CPK -- "Realm, Clients, Users, Groups, Mappers, 2FA" --> KC
    CPK -- "OIDC AuthBackend" --> OIDCAUTH
    OIDCAUTH <--> CLIENTS
    ESO --> KV
    ESO --> APPS
```

### 5.2 Complete OpenBao Secret Path Catalog (`kubrix` namespace, `kubrix-kv/` KV v2 mount)

| OpenBao Path (`kubrix-kv/data/...`) | Keys Stored | Writer(s) | Consuming ExternalSecret(s) / Service(s) |
|---|---|---|---|
| `argocd/base` | `server.secretkey` | `.envoss.yaml` PushSecret | Initial `argocd/argocd-secret` |
| `keycloak/base` | `admin`, `password`, `credentials` (JSON), URL | `.envoss.yaml` PushSecret | `keycloak/keycloak-admin`, `keycloak/keycloak-credentials` (Keycloak CR + Crossplane `ProviderConfig`) |
| `keycloak/users` | `demoadmin`, `demoeditor`, `demoviewer`, `kubrix*`, `kubrixcontrol*` | `.envoss.yaml` PushSecret | `keycloak/cp-keycloak-users-secret` (Crossplane `User` `initialPassword`) |
| `keycloak/oidc` | `backstage`, `openbao` | `.envoss.yaml` PushSecret | `keycloak/keycloak-client-credentials`, `backstage/sx-oidc-secret` (`OIDC_CLIENTSECRET`), OpenBao `AuthBackend/oidc-backend` |
| `portal/backstage/base` | `BACKEND_SECRET`, `EXTERNAL_ACCESS_TOKEN`, `GITHUB_CLIENTID`, `GITHUB_CLIENTSECRET`, `GITHUB_TOKEN`, `ARGOCD_AUTH_TOKEN`, `GRAFANA_TOKEN`, `K8S_SA_TOKEN` | `.envoss.yaml` PushSecret + `install-platform.sh` (`GITHUB_TOKEN`, `ARGOCD_AUTH_TOKEN`, `GRAFANA_TOKEN`) + `backstage/backstage-locator-token-pushsecret` (`K8S_SA_TOKEN`) | `backstage/sx-cnp-secret` |
| `cnpg/base` | Backstage PG creds/host/port, Keycloak PG creds/host, `pgadminsecret`, `pgadminclientid`, `pgadminclientsecret` | `.envoss.yaml` PushSecret (`cnpg-creds`, `cnpg-creds-kc`) | `backstage/{backstage-db-secrets,cnpg-backstage-secret,cnpg-superuser-secret}`, `keycloak/{cp-keycloak-externaldb-secret,cnpg-keycloak-secret,cnpg-superuser-secret}`, `cnpg/pgadmin-secret` |
| `grafana/base` | `userKey`, `passwordKey` | `.envoss.yaml` PushSecret | `grafana/grafana-admin-secret` |
| `delivery/kargo/base` | `password`, `passwordHash` (bcrypt via `htpasswd`), `tokenSigningKey` | `.envoss.yaml` PushSecret | `kargo/kargo-admin-secret` |
| `minio/base` | `rootUser`, `rootPassword`, `username`, `password` | `.envoss.yaml` PushSecret | `minio/minio-admin-secret`, `kubecost/federated-store`, `velero/velero-cloud-credential` (conditional) |
| `velero/kubernetes` | `repositorypassword` | `.envoss.yaml` PushSecret | `velero/velero-repo-credentials` (conditional) |
| `velero-ui/base` | `username`, `password` | `.envoss.yaml` PushSecret | `velero-ui/velero-ui-credential` |
| `security/falco/base` | Falcosidekick UI user/password | `.envoss.yaml` PushSecret | `falco/falco-ui-creds` |
| `observability/s3` | `ACCESSKEYID`, `SECRETACCESSKEY`, `ENDPOINT`, `BUCKETNAME`, `S3CERT` | Customer-provisioned (external S3 mode) | `loki/{loki-external-secret,loki-s3-cert}`, `mimir/{mimir-external-secret,mimir-s3-cert}` (when `minio.enabled: false`) |
| `<team>/delivery` | `KUBRIX_ARGOCD_APPSET_TOKEN`, `KUBRIX_KARGO_GIT_PASSWORD` | Team/Operator/E2E | `adn-<team>/<team>-appset-github-token`, Argo CD `repo-creds` template secrets, `<kargoProject>/<app>-git-creds` |
| `<team>/observability` | Arbitrary webhook/alerting secret keys | Team/Operator | `grafana/team-onboarding-alerting-secret` (key-prefixed `<TEAM_UPPER>_<KEY>`) |

---

## 6. Platform Bricks Reference Architecture (All 32 Charts)

All wrapper charts live under `platform-apps/charts/<name>/` and follow the 8-layer values precedence model (`values-kubrix-default.yaml` → `values-cluster-*` → `values-provider-*` → `values-ha-enabled` → `values-size-*` → `values-security-strict` → `values-customer-generated.yaml` [from `.tmpl`] → `values-customer.yaml`).

### 6.1 Infrastructure, Edge & Storage Plane (8 Charts)

| Chart | Upstream Dependency & Version | Key Configuration & Custom Templates | Ingress / TLS / Monitoring |
|---|---|---|---|
| **`metallb`** (`sx-metallb`) | `metallb` `0.16.2` (`metallb.github.io/metallb`) | Templates `IPAddressPool/default-pool` (from `IPAddress` rendered in `values-provider-peak.yaml.tmpl` via `.kubriX.metalLbIp`) and `L2Advertisement/default-advert`. | Deployed at wave `-12` with PSA `privileged` namespace labels. |
| **`traefik`** (`sx-traefik`) | `traefik` `42.4.1` (`traefik.github.io/charts`) | Enables `providers.kubernetesIngressNGINX` + custom template `IngressClass/nginx` (`controller: k8s.io/ingress-nginx`) so all platform Ingresses using `ingressClassName: nginx` route through Traefik. JSON access logs enabled. KinD layer binds `hostPort` 80/443 on `ingress-ready=true` control-plane node; AKS adds `/healthz` LB probe; Peak annotates `metallb.io/address-pool: default-pool`. | Edge router for all HTTPS platform services. |
| **`cert-manager`** (`sx-cert-manager`) | `cert-manager` `v1.21.3` (`charts.jetstack.io`) | `installCRDs: true`. Three `ClusterIssuer` templates (`clusterissuer-kind-kubrix.yaml` using `kind-kubrix-ca-key-pair`, `clusterissuer-prod.yaml` ACME HTTP-01 via `nginx` class, `clusterissuer-staging.yaml`). Default creates `default-issuer` (Let's Encrypt Prod on k8s; local CA on KinD). AKS layer excludes `managedby=aks` namespaces from validating webhook. | Issues TLS certificates for every platform Ingress. |
| **`external-dns`** (`sx-external-dns`) | `external-dns` `1.23.0` (`kubernetes-sigs.github.io/external-dns/`) | `policy: upsert-only`, `source: traefik-proxy`, `enable-legacy-annotation-prefix: true` (v8.0.0 transition from `external-dns.alpha.kubernetes.io/` to `external-dns.kubernetes.io/`), extra RBAC for `traefik.io` routes. 5 DNS values layers: `values-dns-aws.yaml` (Route53 + `eu-central-1`), `values-dns-azure.yaml` (Workload Identity), `values-dns-cloudflare.yaml`, `values-dns-ionos.yaml` (`external-dns-ionos-webhook:v0.6.2`), `values-dns-stackit.yaml` (`external-dns-stackit-webhook:v0.3.2`). | Syncs DNS records for Ingresses & Traefik routes. |
| **`prometheus-operator-crds`** (`sx-prometheus-operator-crds`) | `prometheus-operator-crds` `33.0.2` (`prometheus-community.github.io/helm-charts`) | Pure CRD wrapper chart installed at wave `-10` with `ServerSideApply=true`. | Required by all `ServiceMonitor`, `PodMonitor`, `PrometheusRule` resources across kubriX. |
| **`crossplane`** (`sx-crossplane`) | `crossplane` `2.4.3` (`charts.crossplane.io/stable`) | Sets `provider.defaultActivations: []` so providers do not flood the API server with hundreds of unused CRDs; charts selectively activate MRDs via `ManagedResourceActivationPolicy`. | Control plane for `provider-vault` and `provider-keycloak`. |
| **`cnpg`** (`sx-cnpg`) | `cloudnative-pg` `0.29.2` + optional `pgadmin4` `1.72.0` (`enabled: false`) | Operator `replicaCount: 1`, `podMonitorEnabled: true`. Optional templates `pgadminconfiglocal.yaml` (Keycloak OIDC `config_local.py`) and `pgadmin-secret.yaml` (ESO). Provides managed PostgreSQL 16 clusters to `keycloak` and `backstage`. | Dashboard `CloudNativePG` (`uid: cloudnative-pg`, 102 panels, 10 rows). |
| **`minio`** (`sx-minio`) | `minio` `5.4.0` (`charts.min.io`, `condition: minio.enabled`) | Standalone mode using `docker.io/pgsty/silo` + `pgsty/mc`, 5Gi PVC, TLS enabled (`minio-server-tls`), pre-creates public buckets `velero` and `kubecost`. Custom `ExternalSecret/minio-admin-secret` + 3 HTTPS `ServiceMonitor`s (`/cluster`, `/bucket`, `/resource`). | `minio.<domain>` & `minio-console.<domain>`; 2 Grafana dashboards (`13502` 37 panels, `15306` 34 panels). |

### 6.2 Secrets & Identity Plane (3 Charts)

| Chart | Upstream Dependency & Version | Key Configuration & Custom Templates | Ingress / TLS / Monitoring |
|---|---|---|---|
| **`external-secrets`** (`sx-external-secrets`) | `external-secrets` `2.15.0` (`charts.external-secrets.io`) | Pure upstream defaults installed at wave `-10` with `ServerSideApply=true`. | Reconciles all `ExternalSecret`, `PushSecret`, `ClusterSecretStore` resources. |
| **`openbao`** (`sx-openbao`) | `openbao` `0.30.7` (`openbao.github.io/openbao-helm`) | Raft HA (`replicas: 1`, `1Gi` PVC, `tls_disable=1` behind ingress, unauthenticated metrics). Init container `utility-downloader` fetches `kubectl` + `jq 1.8.1`; KinD adds `combine-system-and-keycloak-ca` bundle. 3 sidecars (`auto-initializer`, `auto-unsealer`, `vault-initializer`) bootstrap `openbao-init`, `crossplane-init`, stdout audit, `kubrix` namespace, and `kubernetes` auth. Templates RBAC (`role.yaml`, `binding.yaml`), `sx-openbao-env-vars`, `ClusterSecretStore/openbao-backend` (wave 7), Crossplane `Provider/provider-vault` v4.1.0 (`vault-mrap` activating 8 MRDs), `ProviderConfig`, `Mount/kubrix-kv`, `SecretBackendV2`, `AuthBackendRole/policy-admin`, 4 `Policy`s (`crossplane`, `vault-admin`, `editors`, `viewers`), and 3 external `Group`s (`editors`, `viewers`, `admins`). | `openbao.<domain>` (`openbao-server-tls`); `ServiceMonitor` + `PrometheusRule`; dashboard `GRC/OpenBao` (`uid: vaults`, 45 panels, 9 rows). |
| **`keycloak`** (`sx-keycloak`) | `cluster` (CNPG) `0.9.0` + `keycloak-operator-helm` `26.8.2` (`oci://quay.io/keycloak`) | Namespace-scoped Quarkus operator (`JOSDK_WATCH_CURRENT`), CNPG PG 16 (`sx-keycloak-cluster-rw`, wave `-1`), custom `Keycloak/kubrix-keycloak` CR (`xforwarded`, `authorization`, metrics histograms/SLO buckets) + `Ingress/keycloak-ingress`. Crossplane `Provider/provider-keycloak` v3.2.4 (`keycloak-mrap` activating 16 MRDs) declaratively provisions realm `kubrix`, clients `backstage` & `openbao`, `groups`/`openid` scopes, `oidc-group-membership-mapper`, users/groups/memberships, observe-only `realm-management` roles granted to `service-account-backstage`, OpenBao `AuthBackend/oidc-backend` + `AuthBackendRole/oidc-backend-role` (guarded by `Job/curl-oidc-discovery-url` in ns `openbao`), and optional MFA/2FA flow (`2faflow.yaml`, waves 6–12). | `keycloak.<domain>` (`keycloak-server-tls`); 2 dashboards (`Keycloak capacity planning` 7 panels, `Keycloak troubleshooting` 66 panels / 9 rows). |

### 6.3 Continuous Delivery & Testing Plane (4 Charts)

| Chart | Upstream Dependency & Version | Key Configuration & Custom Templates | Ingress / TLS / Monitoring |
|---|---|---|---|
| **`argocd`** (`argocd`) | `argo-cd` `10.18.0` (`argoproj.github.io/argo-helm`) | Self-managed Argo CD (`server.insecure: true`, `configs.secret.createSecret: false`, `application.resourceTrackingMethod: annotation`). Enables Apps-in-any-Namespace (`application.namespaces: "adn-*"`, `applicationsetcontroller.namespaces: "adn-*"`, `allowAnyNamespace: true`, `allowed.scm.providers: https://github.com/`). Configures `accounts.backstage: apiKey` + RBAC `p, backstage, applications, get, */*, allow`, controller QPS `150`/`300`, `argo-rollouts` UI extension (`v0.3.6`), `docker.io/library/redis`, Lua health checks (`Application`, `ManagedResourceDefinition`), finalizer `ignoreDifferences`, and extensive noisy-resource exclusions. | `argocd.<domain>` (`argocd-server-tls`); `ServiceMonitor` on all 7 components; 4 `tpl`-rendered Grafana dashboards (`19974` 11p, `19975` 2p, `19993` 19p, `original` 44p). |
| **`argo-rollouts`** (`sx-argo-rollouts`) | `argo-rollouts` `2.43.12` (`argoproj.github.io/argo-helm`) | Pure upstream defaults; integrates with Argo CD Rollouts UI extension. | Progressive canary & blue-green controller. |
| **`kargo`** (`sx-kargo`) | `kargo` `1.12.6` (`oci://ghcr.io/akuity/kargo-charts`) | `secretManagementEnabled: false` (GitOps-only secrets), TLS terminated at ingress, links to `argocd.<domain>`. Template `kargo-admin-secret.yaml` (ESO wave `-9`) loads bcrypt hash, password, and signing key from OpenBao. | `kargo.<domain>`. |
| **`testkube`** (`sx-testkube`) | `testkube` `2.15.2` (`kubeshop.github.io/helm-charts`) | `uiIngress` enabled (`cliIngress` disabled); KinD sets `GLIBC_TUNABLES="glibc.pthread.rseq=1"` for MongoDB. Templates 8 `TestWorkflow`s across 4 profiles (`kind-delivery`, `kind-observability`, `kind-portal`, `kind-security`): 4 `curl` TLS smoke tests + 4 Playwright v1.65.1 E2E workflows (`KUBRIX_PLAYWRIGHT_PROFILE=oss`, JUnit + HTML artifacts). | `testkube.127-0-0-1.nip.io`. |

### 6.4 Observability & FinOps Plane (7 Charts)

| Chart | Upstream Dependency & Version | Key Configuration & Custom Templates | Ingress / TLS / Monitoring |
|---|---|---|---|
| **`k8s-monitoring`** (`sx-k8s-monitoring`) | `k8s-monitoring` `4.6.1` (`grafana.github.io/helm-charts`) | Deploys 3 Grafana Alloy collectors: `alloy-metrics` (clustered, pushes to Mimir + runs `mimir.rules.kubernetes` syncing `PrometheusRule`s from `mimir`/`loki` namespaces), `alloy-singleton` (cluster events), `alloy-logs` (DaemonSet filesystem reader pushing to Loki). Enables curated allow-lists for `kubeDNS`, `kubelet`, `cadvisor`, `apiServer`, `kube-state-metrics`, control plane, `node-exporter`, annotation autodiscovery, and `prometheusOperatorObjects` (`crds.deploy: false`). | Feeds Mimir & Loki; self-monitoring enabled. |
| **`mimir`** (`sx-mimir`) | `mimir-distributed` `6.2.2` (`grafana.github.io/helm-charts`) | Classic non-Kafka architecture (`ingest_storage.enabled: false`, `push_grpc_method_enabled: true`), 30d retention, 500k series limit, cardinality analysis enabled, embedded MinIO (`pgsty/silo`, 10Gi PVC; KinD scales down replicas & disables zone-aware replication). Custom templates: `oss/mimir-datasource.yaml` (default Grafana datasource `uid: mimir`), `metamonitoring-datasource.yaml` (`X-Scope-OrgID: metamonitoring`), `cardinality-datasource.yaml` (JSON API), external S3 ESO (`es-mimir.yaml`, `es-na-cert.yaml`), and `PrometheusRule/kubernetes-recording-rules` (15 K8s mixin rule groups, 805 lines). | `metrics-monitoring.<domain>` (`mimir-nginx-tls`); upstream `ServiceMonitor` & dashboards (`kubriX` folder). |
| **`loki`** (`sx-loki`) | `loki` `19.4.0` (`oci://ghcr.io/grafana-community/helm-charts`) | `SimpleScalable` mode (`read=1, write=1, backend=1`), TSDB v13 schema, snappy encoding, 30d retention, embedded MinIO (`pgsty/silo`, `ignoreMinioDeprecation: true`), `chunksCache` disabled, `resultsCache` 512Mi. Custom templates: `create-minio-bucket-job.yaml`, external S3 ESO (`es-loki.yaml`, `es-na-cert.yaml`), `oss/loki-datasource.yaml` (`uid: loki` with `derivedFields` regex `traceI[d\|D]=(\w+)` linking to `tempo`), `loki-kubernetes-logs-dashboard.yaml` (`uid: o6-BGgnnk`, 2 panels), and 5 vendored `monitoring.grafana.com/v1alpha1` CRDs (`GrafanaAgent`, `Integration`, `LogsInstance`, `MetricsInstance`, `PodLogs`). | `logs-monitoring.<domain>` (`loki-gateway-tls`); upstream `ServiceMonitor`, rules, alerts, dashboards. |
| **`tempo`** (`sx-tempo`) | `tempo` `3.2.1` (`oci://ghcr.io/grafana-community/helm-charts`) | Monolithic mode (no Kafka), `24h` retention, `metricsGenerator.enabled: true`, `serviceMonitor.enabled: true`. Template `tempo-datasource.yaml` provisions `uid: tempo` with cross-signal correlation (`tracesToLogsV2 -> loki`, `tracesToMetrics -> mimir`, `serviceMap -> mimir`, `nodeGraph`). | Internal `:3200`; `ServiceMonitor`. |
| **`grafana`** (`sx-grafana`) | `grafana` `14.4.2` (`oci://ghcr.io/grafana-community/helm-charts`) + optional CNPG `cluster` `0.9.0` (`enabled: false`) | StatefulSet with 1Gi RWO PVC, `allow_embedding: true` / `cookie_samesite: none` for Backstage iframes, plugins `marcusolssonz-treemap-panel@2.1.1` & `marcusolsson-json-datasource@1.3.24`. Sidecar auto-discovers dashboards (`ALL`), datasources (`[grafana, mimir, loki, kubecost]`), and alerts (`ALL`). Templates: `ExternalSecret/grafana-admin-secret` (wave `-2`), `ConfigMap/kubernetes-alerts` (10 groups, **60 alert rules**), and 14 bundled dashboards (3 cardinality, 6 Kubernetes modern views, 5 Metalstack dashboards enabled via `values-provider-metalstack.yaml`). | `grafana.<domain>` (`grafana-server-tls`). |
| **`prometheus-blackbox-exporter`** (`sx-blackbox-exporter`) | `prometheus-blackbox-exporter` `11.21.3` (`oci://ghcr.io/prometheus-community/charts`) | `selfMonitor.enabled: true`; defines probe module `https_2xx_insecure` (5s timeout, HTTP/1.1+2.0, IPv4, `insecure_skip_verify: true`). | Deployed at wave `-8`. |
| **`kubecost`** (`sx-kubecost`) | `cost-analyzer` `2.9.7` (`kubecost.github.io/cost-analyzer`) | Embedded Prometheus, EUR custom pricing model, 5Gi PVCs, `grafana.namespace_datasources: kubecost`. Templates `ExternalSecret/federated-store-es` (renders `federated-store.yaml` pointing at MinIO bucket `kubecost`) and `ConfigMap/kubrix` (`CLUSTER_ID: kubrix`). | `kubecost.<domain>` (`kubecost-server-tls`). |

### 6.5 Security, Policy & Disaster Recovery Plane (5 Charts)

| Chart | Upstream Dependency & Version | Key Configuration & Custom Templates | Ingress / TLS / Monitoring |
|---|---|---|---|
| **`kyverno`** (`sx-kyverno`) | `kyverno` `3.10.0` (`kyverno.github.io/kyverno/`) | 1 replica per controller (admission, background, cleanup, reports), 1Gi mem limits, excludes `kyverno` & `kube-system` from webhooks, `ServiceMonitor` on all 4 controllers. 5 opt-in `ClusterPolicy` templates (all `enabled: false` by default; `demo-metalstack` enables KubeVirt RoleBinding): (1) `add-deny-all-allow-coredns-networkpolicy`, (2) `add-labels-to-cm-velero`, (3) `add-ns-quota` (wave 1: 4c/16Gi req, 30c/64Gi lim + LimitRange), (4) `kargo-project-name-validation-apps-in-any-ns` (wave 1: dynamic API-call validation against Argo CD `AppProject`), (5) `policy-kubevirt-rolebinding` (+ `ClusterRoleBinding/kyverno:background-controller:kubevirt`). | Dashboard `Kyverno Metrics` (`uid: Rg8lWBG7k`, 33 panels, 7 rows). |
| **`falco`** (`sx-falco`) | `falco` `8.0.5` + `falco-exporter` `0.12.2` + `k8s-metacollector` `0.3.3` (`falcosecurity.github.io/charts`) | `modern-bpf` eBPF driver, Unix gRPC socket (`/run/falco/falco.sock`), `falcosidekick` pushing events to `http://sx-loki.loki.svc.cluster.local:3100` + WebUI using `falco-ui-creds`. | `falco.<domain>` (`falco-server-tls`); `ServiceMonitor`s, `PrometheusRule`s, and dashboards for all 3 subcharts. |
| **`trivy`** (`sx-trivy`) | `trivy-operator` `0.38.1` (`aquasecurity.github.io/helm-charts/`) | Scans all namespaces, `metricsVulnIdEnabled: true`, `ignoreUnfixed: true`, `timeout: 10m0s`, propagates `backstage.io/kubernetes-id` onto reports. | `ServiceMonitor`; dashboard `GRC/Trivy Operator - Vulnerabilities` (`uid: security_trivy_operator`, 25 panels, 5 rows). |
| **`velero`** (`sx-velero`) | `velero` `12.2.5` (`vmware-tanzu.github.io/helm-charts`) | `fullnameOverride: velero`, init plugins `velero-plugin-for-aws:v1.14.0` + `kubevirt-velero-plugin:v0.8.0`, `EnableCSI`, `deployNodeAgent: true`, FS backup default on k8s/kind vs CSI snapshots on `demo-metalstack`. Templates `BackupStorageLocation/default` + `VolumeSnapshotLocation/default` (pointing to MinIO `velero` bucket) and conditional `external_secret_velero.yaml`. | `ServiceMonitor`, `PodMonitor`, `PrometheusRule`; dashboard `GRC/Velero` (`uid: EbXSjT24k`, 27 panels, 8 rows). |
| **`velero-ui`** (`sx-velero-ui`) | `vui` `1.0.6` (`seriohub.github.io/velero-helm/`) | Targets `veleroNamespace: velero`, `apiEnableDocumentation: true`. Template `ExternalSecret/velero-ui-credential` from OpenBao `velero-ui/base`. | `velero-ui.<domain>` (`velero-ui-tls`). |

### 6.6 Developer Portal, Multi-Tenancy & Virtualization Plane (5 Charts)

| Chart | Upstream Dependency & Version | Key Configuration & Custom Templates | Ingress / TLS / Monitoring |
|---|---|---|---|
| **`backstage`** (`sx-backstage`) | `backstage` `2.10.2` (`backstage.github.io/charts`) + CNPG `cluster` `0.9.0` | Custom image `ghcr.io/suxess-it/sx-backstage:v1.51.2`, PG 16 (`schema` plugin division), GitHub + Keycloak OIDC auth, 1m `keycloakOrg` catalog sync, RBAC CSV (`ConfigMap/rbac-policy`) + DB permissions (`superUsers: phac008, jkleinlercher, admins, kubrixBot`), Grafana proxy, Argo CD `namespacedApps`, local TechDocs, Kargo/Kubernetes/Kubecost/Kyverno/Vault integrations, DORA metrics, Explore cards. 10 custom templates: `backstage-locator` SA/ClusterRole/CRB/Token Secret + `PushSecret` → OpenBao, 5 `ExternalSecret`s (`sx-cnp-secret`, `sx-oidc-secret` wave `-9`, 3 CNPG DB secrets), `ConfigMap/rbac-policy`, and Crossplane Vault `Policy/backstage-vault` + `AuthBackendRole/backstage-vault-kubernetes` (wave `-3`). | `backstage.<domain>` (`backstage-server-tls`); `ServiceMonitor`. |
| **`team-onboarding`** (`team-onboarding`) | *(none — pure kubriX Helm chart)* | Deployed into `argocd` namespace (`namespaceResourceTracking: false`). Helper `team-onboarding.teams` merges `.Values.teams` (+ `teams/*.yaml` on Prime). Templates per team: `Namespace/adn-<team>`, `AppProject/<team>-project` (wave `-1`), `Application/<team>-app-of-apps`, `ExternalSecret/<team>-secret` (wave `1`), Argo CD `repo-creds` `ExternalSecret`s, `ApplicationSet/<team>-appset` (wave `2`, SCM Provider matching `^<team>` + `app-stages.yaml`), Grafana alerting ConfigMaps (`alerting-contact-points`, `alerting-notification-policy`), and `ExternalSecret/team-onboarding-alerting-secret` in `grafana`. | Powers multi-tenant team onboarding & routing. |
| **`komoplane`** (`sx-komoplane`) | `komoplane` `0.1.8` (`helm-charts.komodor.io`) | Hardened non-root read-only container (`1000:2000`, `drop: ALL`) serving Crossplane explorer UI on port 8090 (`mrCacheTTL: 1m`, `mrdCacheTTL: 5m`). | `komoplane.127-0-0-1.nip.io` (not yet in `target-chart`). |
| **`kubevirt`** (`sx-kubevirt`) | *(none — vendored upstream manifests)* | Deploys `virt-operator` `v1.5.0` (wave `0`) → `KubeVirt/kubevirt` CR (wave `1`, `monitorNamespace: k8s-monitoring`) → `cdi-operator` `v1.62.0` (wave `2`) → `CDI/cdi` CR (wave `3`) → `cdi-uploadproxy-lb` + base OS HTTP `DataVolume`s (`ubuntu-jammy-server` 3G, `fedora-cloud-base` 10G, wave `5`) + `ClusterRole/kubevirt-datavolume-permission`. | Dashboard `KubeVirt / Control Plane` (`uid: V1Qq_IBM_za0`, 41 panels, 7 rows). |
| **`kubevirt-manager`** (`sx-kubevirt-manager`) | *(none — vendored upstream manifests)* | Deploys `images.kubevirt-manager.io/v1` CRD, 4 `ClusterRole`/`ClusterRoleBinding` pairs, 2 `PriorityClass`es (`vm-standard`, `vm-preemptible`), hardened non-root Deployment (`1.5.0`), Service `:8080`, and `Ingress`. | `kubevirt-manager.<domain>` (`kubevirt-manager-server-tls`). |

---

## 7. Observability & FinOps Telemetry Pipeline

```mermaid
flowchart LR
    subgraph SOURCES["Cluster & Platform Signal Sources"]
        K8S["Kubelet, cAdvisor, API Server,\nCoreDNS, KSM, Node Exporter"]
        SMS["ServiceMonitors & PodMonitors\n(ArgoCD, OpenBao, Keycloak, CNPG,\nKyverno, Falco, Trivy, Velero, MinIO, Backstage)"]
        LOGS["Container / Pod Logs + K8s Events"]
        FALC["Falco -> Falcosidekick"]
        OTEL["Instrumented Apps (Traces)"]
        BB["Blackbox Exporter\n(https_2xx_insecure)"]
    end

    subgraph COLLECT["Collection Layer (k8s-monitoring)"]
        AM["alloy-metrics (clustered)\n+ mimir.rules.kubernetes"]
        AL["alloy-logs (DaemonSet)"]
        AS["alloy-singleton"]
    end

    subgraph STORE["Storage & Processing Backends"]
        MIM["Mimir Gateway\n(30d, 15 K8s recording rule groups,\nEmbedded MinIO or External S3)"]
        LOK["Loki Gateway\n(30d TSDB v13, SimpleScalable,\nEmbedded MinIO or External S3)"]
        TMP["Tempo\n(24h, metricsGenerator)"]
    end

    subgraph VIZ["Visualization, Alerting & FinOps"]
        GRF["Grafana Unified UI\n(Sidecar Dashboards/Datasources/Alerts,\n60 K8s Alert Rules + Team Routes)"]
        KCST["Kubecost\n(EUR Model + MinIO federated-store)"]
    end

    K8S & SMS & BB --> AM -- "Prometheus Remote Write" --> MIM
    LOGS --> AL -- "Loki Push" --> LOK
    LOGS --> AS -- "K8s Events" --> LOK
    FALC -- "HTTP :3100" --> LOK
    OTEL --> TMP
    TMP -. "tracesToMetrics / serviceMap" .-> MIM
    LOK -. "derivedFields traceID" .-> TMP
    TMP -. "tracesToLogsV2" .-> LOK
    MIM & LOK & TMP --> GRF
    KCST -. "kubecost datasource" .-> GRF
```

### Key Observability Design Details

- **Unified Dashboard Discovery**: Every platform chart stamps `grafana_dashboard: "1"` and `grafana_folder: "kubriX"` (or `"metalstack"`) on its ConfigMaps. Grafana's sidecar watches `searchNamespace: ALL` with `foldersFromFilesStructure: true`, automatically aggregating **28+ custom dashboards** alongside upstream Loki/Mimir/Falco dashboards.
- **Recording Rules & Unified Alerting**:
  - `mimir/recording-rules/kubernetes-recording-rules.yaml` provides 15 Kubernetes mixin rule groups (API server availability/burn rates/histograms, container CPU/memory usage/requests/limits, pod owner relabeling, scheduler/node/kubelet metrics), synced into Mimir by `alloy-metrics`'s `mimir.rules.kubernetes` River block.
  - `grafana/alerting-rules/kubernetes-alerts.yaml` provisions **60 alert rules across 10 groups** querying `datasourceUid: mimir`.
  - `team-onboarding` dynamically generates Grafana `alerting-contact-points` and `alerting-notification-policy` ConfigMaps (`grafana_alert: "1"`) routing alerts matching `namespace =~ "<team>-.*"` to each team's receivers, while merging per-team secrets from OpenBao `kubrix-kv/data/<team>/observability` into `grafana/team-onboarding-alerting-secret`.
- **Cross-Signal Correlation**: Loki's datasource extracts `traceId`/`traceID` via `derivedFields` to jump directly into Tempo; Tempo's datasource links back to Loki (`tracesToLogsV2`) and Mimir (`tracesToMetrics`, `serviceMap`, `nodeGraph`).
- **Cardinality Management**: Mimir enables `cardinality_analysis_enabled: true`; `cardinality-datasource` exposes `/prometheus/api/v1/cardinality/` via `marcusolsson-json-datasource` to 3 treemap/overview dashboards in Grafana.

---

## 8. Security, Policy Enforcement, Runtime Protection & Disaster Recovery

1. **Admission Policy Engine (`kyverno`)**:
   - Runs admission, background, cleanup, and reports controllers with `kyverno` and `kube-system` excluded from webhooks.
   - Ships 5 opt-in `ClusterPolicy` templates:
     - **Multi-Tenant Kargo Project Guard (`kargo-project-name-validation-apps-in-any-ns`)**: Enforces in Apps-in-any-Namespace setups that a `kargo.akuity.io/Project` created by an Argo CD Application can only be named after a namespace permitted in the owning Argo CD `AppProject`'s `spec.destinations[]` (queried live via Kyverno API calls using `argocd.argoproj.io/tracking-id`).
     - **Default-Deny NetworkPolicy (`add-deny-all-allow-coredns-networkpolicy`)**: Generates `default-deny-all-except-dns` in every non-excluded namespace, blocking all ingress/egress except TCP/UDP port 53 to `kube-system` `kube-dns`.
     - **Namespace Quotas (`add-ns-quota`)**: Generates synchronized `ResourceQuota` + `LimitRange` (excluded from Velero backups).
     - **Velero Exclusion (`add-labels-to-cm-velero`)**: Mutates `kube-root-ca.crt` ConfigMaps with `velero.io/exclude-from-backup: "true"`.
     - **KubeVirt DataVolume Access (`policy-kubevirt-rolebinding`)**: Grants namespaces labeled `kubrix.io/kyverno: kubevirt-rolebinding` a `RoleBinding` in namespace `kubevirt` to clone base OS DataVolumes.
2. **Runtime Threat Detection (`falco`)**:
   - Uses kernel-independent `modern-bpf` eBPF probe, enriched with Kubernetes metadata by `k8s-metacollector`, exported to Prometheus by `falco-exporter`, and forwarded via `falcosidekick` to Loki + authenticated WebUI (`falco.<domain>`).
3. **In-Cluster Vulnerability & Config Auditing (`trivy`)**:
   - `trivy-operator` continuously scans all namespaces for container CVEs (`ignoreUnfixed: true`, `metricsVulnIdEnabled: true`), config audits, RBAC assessments, and exposed secrets, propagating `backstage.io/kubernetes-id` so Backstage displays security findings directly on Component pages.
4. **Backup & Disaster Recovery (`velero` + `velero-ui`)**:
   - Combines `velero-plugin-for-aws:v1.14.0` and `kubevirt-velero-plugin:v0.8.0` with `EnableCSI` and `node-agent` for filesystem backup (default on k8s/kind) or CSI snapshots (`demo-metalstack`), storing backups in MinIO bucket `velero` (`s3ForcePathStyle: "true"`, empty `checksumAlgorithm` for NetApp compatibility), managed visually via `velero-ui`.

---

## 9. Developer Portal, Multi-Tenancy & Multi-Stage Delivery (`backstage-resources/`, `team-onboarding`, `team-apps/`)

### 9.1 End-to-End Developer Golden Path

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Team Member (Keycloak / GitHub)
    participant BS as Backstage Scaffolder
    participant GH as GitHub Org
    participant TOB as sx-team-onboarding (Argo CD)
    participant ASet as adn-team / team-appset
    participant Kargo as Kargo Project & Stages
    participant Argo as Argo CD Stage Apps

    Dev->>BS: Run "Team-Onboarding" template
    BS->>GH: Create <org>/<team>-apps repo + Open PR to kubriX team-onboarding/values-customer.yaml
    Note over GH,TOB: Platform team merges PR
    TOB->>TOB: Create Namespace adn-<team>, AppProject <team>-project, app-of-apps, ExternalSecrets, ApplicationSet <team>-appset, Grafana Alert Routes

    Dev->>BS: Run "multi-stage-app-with-kargo-pipeline" (or "kubrix-kubevirt-template")
    BS->>GH: Create <org>/<team>-<app> repo (with app-stages.yaml, Helm chart, catalog-info.yaml)
    BS->>BS: Register catalog-info.yaml (API + test/qa/prod/main Components)
    ASet->>GH: SCM Provider detects ^<team> repo containing app-stages.yaml
    ASet->>Argo: Render multi-stage-app-with-kargo-pipeline chart ($values/app-stages.yaml)
    Argo->>Kargo: Wave -1: Kargo Project; Wave 0: Warehouse, git-creds ExternalSecret, Stages (test -> qa -> prod)
    Argo->>Argo: Wave 0: Create stage Applications (<app>-test, <app>-qa, <app>-prod) in adn-<team>

    Dev->>GH: Push commit to main
    Kargo->>GH: Warehouse discovers new Freight commit
    Kargo->>GH: Promote test (direct push to stages/test) -> argocd-update <app>-test
    Kargo->>GH: Promote qa (direct push to stages/qa) -> argocd-update <app>-qa
    Kargo->>GH: Promote prod (openPr: true -> generated branch -> GitHub PR into stages/prod)
    Dev->>GH: Review & merge prod PR (git-wait-for-pr, 48h timeout)
    Kargo->>Argo: argocd-update <app>-prod to merged commit
    Argo->>Argo: Sync workload into <team>-<app>-prod namespace
```

### 9.2 Multi-Tenant Isolation Model (ADR-0001 & ADR-0002)

kubriX implements **Apps-in-any-Namespace** multi-tenancy:
- Each team owns an **App-Definition Namespace** `adn-<team>` where its Argo CD `Application`s and `ApplicationSet`s live.
- Its Argo CD `AppProject` (`<team>-project`) restricts `sourceNamespaces: [adn-<team>]`, restricts `sourceRepos` to `<org>/<team>-*` (plus the central `multiStageKargoAppSetHelmRepo`), whitelists cluster resources (`Namespace`, `kargo.akuity.io/Project`), and limits `destinations` to `adn-<team>`, `<team>-*-kargo-project`, and `<team>-*` on allowed clusters (`destinationClusters` regex allow/deny lists).
- Per-team secrets live under `kubrix-kv/data/<team>/delivery` (`KUBRIX_ARGOCD_APPSET_TOKEN`, `KUBRIX_KARGO_GIT_PASSWORD`) and `kubrix-kv/data/<team>/observability`.
- Backstage enforces RBAC via `rbac-policy.csv` mapping Keycloak groups (`viewers`, `editors`, `admins`, `kubrix`) to read/create/admin capabilities.

### 9.3 Complete `backstage-resources/` Architecture (104 Files)

1. **Catalog Locations (3 files)**:
   - `entities/kubrix-base.yaml` (`./kubrix-base/*.yaml`): Users (`kubrixBot`, `jkleinlercher`, `phac008`, `guest`, plus templated `{{ .kubriX.gitUser }}`), Groups (`kubrix`, `team-a`), and KubeVirt `datasource` Resources (`fedora-cloud-base`, `ubuntu-jammy-server`).
   - `entities/kubrix-oss.yaml` (`./kubrix-oss/*.yaml`): Showcase Component `kubrix-backstage` (annotated for GitHub, Kubernetes, Argo CD, TechDocs, ADRs, Grafana) + 15 platform Resource entities (`argocd`, `cert-manager`, `cnpg`, `crossplane`, `k8s-monitoring`, `kargo`, `keycloak`, `loki`, `openbao`, plus non-`kind`-guarded `kubecost`, `kubevirt`, `kubevirt-manager`, `kyverno`, `tempo`, `velero`).
   - `templates/scaffolder-templates.yaml` (`./scaffolder-templates/**/template.yaml`): Registers all 6 Scaffolder Templates.

2. **All 6 Software Templates (`templates/scaffolder-templates/`)**:
   - **`docs-template`** (4 files): Creates a public GitHub repo (`<org>/<ownerGroup>-<name>`) with `catalog-info.yaml`, `mkdocs.yml` (`techdocs-core`), and `docs/index.md`, then registers it in Backstage.
   - **`sx-notification`** (1 file): Sends an internal Backstage notification (`low`/`normal`/`high`/`critical`) via `notification:send` as broadcast or targeted to selected Users/Groups.
   - **`sx-template-onboarding`** (2 files): Fetches `platform-apps/charts/team-onboarding/values-customer.yaml`, appends a new team block (with `sourceRepos`, `clusterResourceWhitelist`, `appOfAppsRepo`, `multiStageKargoAppSet`), opens a PR against the kubriX platform repo, and creates/pushes `<org>/<team>-<uid>apps`.
   - **`sx-template-metalstack`** (13 files): Scaffolds a GitOps repo containing a Helm chart wrapping a Crossplane Upbound Terraform `Workspace` (`tf.upbound.io/v1beta1`, inline HCL `metal_cluster`), opens a PR into `<team>-apps` with an Argo CD `Application`, and registers both a `Component` and a `System`.
   - **`sx-virt-template`** (15 files): Scaffolds a KubeVirt `VirtualMachine` Helm chart (`dataVolumeTemplates` cloning selected Backstage `datasource` entity from namespace `kubevirt`, cloud-init `cloud-user`, ClusterIP Service `:8080`), includes `app-stages.yaml` (`test` → `prod`, label `kubrix.io/kyverno: kubevirt-rolebinding`), a GitHub Action creating `stages/test` and `stages/prod` branches, TechDocs, and 4 Backstage entities (API + `test`/`prod`/parent Components).
   - **`sx-kargo-demo-app`** (33 files): Scaffolds CNCF **podtato-head** v0.2.7 (6 microservices: `entry` + `hat`/`left-arm`/`left-leg`/`right-arm`/`right-leg`, ConfigMap service discovery, dynamic `tpl` Ingresses for `test`/`qa`/`prod`/`preview`, HPA, Helm test, Renovate config, TechDocs, 3 OpenAPI APIs + 4 Components) with `app-stages.yaml` (`test` → `qa` → PR-gated `prod`).

3. **TechDocs & ADRs (13 files)**:
   - `mkdocs.yaml` + 6 `docs/` pages (`index.md`, `tools.md`, `platform-building-blocks.md`, `platform-testing.md`, `application-migration/{learning-path,migration-process}.md`).
   - 6 MADR v3 ADR files under `adr/` (`README.md`, `template.md`, `0000-use-madr.md` [accepted], `0001-gitops-onboarding-teams.md` [draft], `0002-gitops-onboarding-apps.md` [draft], `test.md`).

### 9.4 Multi-Stage Pipeline Chart (`team-apps/onboarding-apps-charts/multi-stage-app-with-kargo-pipeline/`, 12 Files)

Rendered by Argo CD multi-source `ApplicationSet` (combining this chart with `$values/app-stages.yaml` from the app repo's `main` branch):
- `templates/kargo-project.yaml` (wave `-1`): Cluster-scoped `kargo.akuity.io/v1alpha1` `Project` (`<team>-<app>-kargo-project`).
- `templates/kargo-warehouse.yaml`: `Warehouse/warehouse-<app>` subscribing to Git commits on `repoUrl`.
- `templates/git-creds-eso.yaml`: `ExternalSecret/<app>-git-creds` syncing `KUBRIX_KARGO_GIT_PASSWORD` from OpenBao `kubrix-kv/data/<team>/delivery` with label `kargo.akuity.io/cred-type: git`.
- `templates/kargo-stages.yaml`: Renders one `Stage` per entry in `.Values.stages` with `requestedFreight` (`direct: true` or upstream `stages`) and a deterministic `promotionTemplate` step machine:
  1. `git-clone` (Freight commit → `./src`; `stages/<stage>` → `./out` with `create: true`)
  2. `git-clear` `./out` → `copy` `./src` to `./out` → `git-commit`
  3. If `.openPr` is false: direct `git-push` to `stages/<stage>`
  4. If `.openPr` is true: `git-push` (`generateTargetBranch: true`) → `git-open-pr` (auto-skipped if empty diff) → `git-wait-for-pr` (48h timeout, skipped if `open-pr` skipped)
  5. `argocd-update` targeting `adn-<team>/<app>-<stage>` at the promoted/merged commit SHA
- `templates/oss/applications.yaml` (`kubriXPlan == "oss"`): Renders one Argo CD `Application` (`<app>-<stage>` in `adn-<team>`) per stage, annotated with `kargo.akuity.io/authorized-stage: <kargoProject>:<stage>`, tracking `stages/<stage>` + `values-<stage>.yaml`, injecting `kubriXTeamName` and `kubriXIngressDomain`, deploying to `<team>-<app>-<stage>`.

---

## 10. CI/CD, Supply Chain Security, E2E Testing & Dev Environments (`.github/`, `e2e-tests/`, `.devcontainer/`, IaC)

### 10.1 GitHub Actions Pipeline Architecture (19 Workflows, 14 Shell Scripts, 3 Python Scripts, 7 Test Suites)

| Category | Workflows | Backing Scripts & Tests | Purpose |
|---|---|---|---|
| **PR Static Validation & Diffing** | `kubeconform.yaml`, `kube-score.yaml`, `gitops-diff.yaml` | `kubeconform.sh` (v0.7.0, K8s 1.31.0, 781 schemas), `kube-score.sh` (v1.20.0, advisory), `create-pr-comment-file.sh`, `pr-diff-template.txt` | Validates rendered manifests against strict K8s + custom CRD schemas, runs static best-practice checks, and posts rendered manifest + subchart default-value diffs as PR comments across `vars.GITOPS_DIFF_TESTCASES`. |
| **Cluster E2E & Gate** | `cluster-test.yml` (`kind`), `request-cluster-tests.yml`, `bootstrap-test.yml` | `install-kubriX-with-job.sh`, `render-target-applications.sh`, `kind-config.yaml`, `wait-for-github-api.sh`, `log-github-rate-limit.sh`, `tests/{installer-sync-diagnostics.sh,target-applications.sh,cluster-test-gate.py,installer-repository-check.py}` | Runs offline unit tests in `changes`, builds multi-arch installer image when needed, spins up KinD + disposable `kubriX-demo` repo via scoped GitHub App tokens (`KUBRIX_CI_REPOS_APP_*`), installs profile via Job, executes Testkube Playwright workflows, uploads encrypted artifacts + JUnit, cleans up repos, and reports required `Cluster Test Gate`. `request-cluster-tests.yml` securely handles `run-cluster-tests` labeling via `pull_request_target` without checking out PR code. |
| **Supply Chain & Vulnerability Scanning** | `trivy-scan-diff.yml`, `trivy-scan-table.yaml`, `trivy-scans.yaml`, `list-images.yaml`, `create-sbom-license.yaml`, `list-helm-charts.yaml` | `create-trivy-scan-diff.sh`, `trivy-scan-diff.py` (+ `test-trivy-scan-diff.py`), `create-trivy-scan-report.sh`, `trivy-scan-markdown.tpl`, `create-image-list.sh`, `create-sbom-license.sh` (Trivy + Snyk Parlay v0.10.1), `create-helm-dependency-list.sh` | Computes semantic PR CVE deltas (ignoring tag/version churn) and manages 4 CVE PR labels; generates daily `trivy-scan-reports/`, SARIF uploads, `image-list.{md,json}`, 89 CycloneDX v1.6 SBOMs, and `helm-chart-list.txt`. |
| **Installer Image & Releases** | `create-kubrix-installer-image.yml`, `release.yaml` | `Dockerfile`, `release-please-config.json` | Publishes multi-arch `ghcr.io/suxess-it/kubrix-installer` on `v*` tags / manual dispatch; automates semver releases via Release Please. |
| **OSS → Prime Sync** | `notify-kubrix-prime.yml`, `sync-upstream.yaml`, `sync-release-tag.yaml` | `tests/upstream-sync.py` | Dispatches `kubrix_upstream_pr_merged` events to `suxess-it/kubriX-prime` on `main` merges; Prime workflows pull upstream `main` / release tags via `KUBRIX_CI_SYNC_APP_*` scoped tokens. |
| **Housekeeping & Utilities** | `cleanup-old-test-repositories.yml`, `monitor-github-rate-limit.yml` | `cleanup-old-test-repositories.py` (+ `tests/test-cleanup-old-test-repositories.py`), `crd-to-openapi2jsonschema.sh`, `crd-extractor.sh`, `openapi2jsonschema.py`, `helm-template-all-apps-from-target-chart.sh` | Strictly allowlisted cleanup of stale `kubriX-demo` test repos (>6h old), GitHub API rate-limit monitoring, and CRD-to-JSONSchema extraction. |

### 10.2 Playwright E2E Test Architecture (`e2e-tests/playwright/`, 31 Files)

- **Profile Routing**: `playwright.config.js` switches between `playwright.oss.config.js` (default) and `playwright.prime.config.js` via `KUBRIX_PLAYWRIGHT_PROFILE`.
- **12 OSS Projects**: 6 auth setup projects (`portal-login`, `argocd-login`, `grafana-login`, `keycloak-login`, `openbao-login`, `kargo-login`) feeding 6 test projects (`retries: 3`, Chromium `1920x1080`, `ignoreHTTPSErrors: true`).
- **Resilient GitHub + Backstage Session Engine (`fixtures/github-auth.ts`, `utils/github-auth-{flow,session,paths}.ts`, `utils/auth-cache.ts`)**: Generates fresh SHA-1 TOTP codes (`otpauth`), applies anti-automation init scripts, coordinates multi-worker logins with atomic `wx` lockfiles + 5m stale-lock reaping, caches health checks (`90s` TTL), classifies 8 GitHub auth states & 4 Backstage states, and throws `AUTH_SESSION_EXPIRED` on unexpected post-test auth redirects so Playwright retries cleanly.
- **Test Coverage**:
  - `argocd-version.spec.ts`: Verifies `/api/version` matches `E2E_ARGOCD_VERSION`.
  - `grafana-test.spec.ts`: Validates Loki/Mimir datasources, live Loki query, CNPG & OpenBao dashboards, 20 panels on `Kubernetes / Views / Global`, and 3 platform alerting contact points + notification policies.
  - `kargo-test.spec.ts`, `keycloak-test.spec.ts` (`openbao` & `backstage` clients in `kubrix` realm), `openbao-test.spec.ts`.
  - `portal-keycloak-{demoadmin,demoeditor,demoviewer}.spec.ts`: Verifies RBAC enforcement across admin (`RBAC` link visible), editor (`Create`/`Choose` visible, `RBAC` hidden), and viewer (read-only).
  - `portal-github-login.spec.ts` (696 lines) + `utils/kargo-production-pr.ts`: Executes the **entire Day-1 and Day-2 Golden Path** — runs Backstage `Team-Onboarding`, writes OpenBao delivery tokens, merges onboarding PR, syncs `sx-team-onboarding`, scaffolds `multi-stage-app-with-kargo-pipeline` (podtato-head), promotes through Kargo `test` → `qa` → PR-merged `prod`, verifies live HTTP 200 across all 3 stages, verifies all 4 Backstage catalog components & 12 UI tabs, commits a Day-2 `values.yaml` change, promotes it through `prod` PR merge, and deletes the disposable test repos.
  - Unit tests (`playwright.unit.config.js`): `github-auth-session.unit.spec.ts` and `kargo-production-pr.unit.spec.ts`.

### 10.3 Devcontainers & Cloud Infrastructure Resources

- **`.devcontainer/` (18 files)**: Provides 4 Docker-in-Docker profiles (`delivery`, `observability`, `portal`, `security`) built from `quay.io/akuity/argo-cd-learning-assets/akuity-devcontainer:0.2.5` + `skopeo`. `install-platform-devcontainer.sh` creates KinD cluster `devcontainer-cluster` (`.devcontainer/kind-config.yaml`), applies NodePort Services (`30688..30693` mapped to host `6688..6693` for Argo CD, Kargo, Grafana, Backstage, Keycloak, Falco), creates `kubrix-install-secrets`, and runs `.github/install-kubriX-with-job.sh`.
- **`aws-resources/route53-iam-policy.json`**: Least-privilege IAM policy (`route53:ChangeResourceRecordSets`, `ListHostedZones`, `ListResourceRecordSets`, `ListTagsForResource`) for `external-dns` / `cert-manager`.
- **`metalstack-resources/tf-project/` (4 files)**: Terraform configuration locked to `metal-stack-cloud/metal` `v0.2.1` provisioning a `metal_cluster` (`eqx-mu4`, K8s `1.33.11`, `n1-medium-x86`, 1–3 nodes) and outputting a 12h `kubeconfig`.

---

## 11. Technical Audit Findings: Architectural Quirks, Edge Cases & Legacy Artifacts

Every finding below was directly observed during the line-by-line audit and is important to keep in mind when maintaining or extending the repository:

1. **`cert-manager` staging ClusterIssuer template typo**: `platform-apps/charts/cert-manager/templates/clusterissuer-staging.yaml` checks `{{- if .Values.letsEncrypStagingClusterIssuer }}` (missing `t` and omitting `.enabled`), whereas `values.yaml` defines `letsEncryptStagingClusterIssuer.enabled`.
2. **`velero` duplicate YAML key & ExternalSecret mismatch**:
   - `platform-apps/charts/velero/values-kubrix-default.yaml` defines top-level `backupStorageLocation:` twice (lines 3–9 with `s3Url`/`bucket`/`region`/`insecureSkipTLSVerify`, and lines 52–54 with `usecaCert: false`), so YAML parsing discards the first block unless later values layers (like `values-cluster-kind.yaml` or `values-customer-generated.yaml`) supply those fields.
   - `templates/external_secret_velero.yaml` checks `.Values.velero.configuration.backupStorageLocation` (empty `[]` by default) rather than top-level `.Values.backupStorageLocation`, and creates Secret `velero-cloud-credential` (singular) while `velero_bsl.yaml` references `velero-cloud-credentials` (plural).
3. **Charts absent from `platform-apps/target-chart/values-kubrix-default.yaml`**: `trivy`, `velero-ui`, and `komoplane` exist as full charts under `platform-apps/charts/`, but are not declared in `target-chart/values-kubrix-default.yaml` (though `velero-ui` is mentioned as customer opt-in). Additionally, `komoplane/values-kubrix-default.yaml` places `cert-manager.io/cluster-issuer: default-issuer` under `serviceAccount.annotations` instead of `ingress.annotations`.
4. **Legacy `values-kind-base.yaml` filename reference**: `platform-apps/target-chart/values-kind-base.yaml` lists `values-kind.yaml` in `default.valueFiles` instead of `values-cluster-kind.yaml`.
5. **Backstage scaffolder template edge cases**:
   - `sx-template-metalstack/template.yaml`: `template-applicationsetup` omits `argocdtarget`, `environments`, `team`, and `application_id` used by `skeleton/applicationsetup/...`; the Argo CD Application points `source.path` to `helm/chart` while the chart lives at `helm/`; `metalstack.yaml` uses `metadata.annotation` (singular).
   - `sx-virt-template/kubevirt-gitops/templates/VirtualMachine.yaml`: line 70 renders literal `- .Values.sshkey` instead of `{{ .Values.sshkey }}`; `catalog-info.yaml` sets `subcomponentOf` on the parent Component to itself; `template.yaml` output references nonexistent step `pull-request-applicationsetup`.
6. **Upstream `kubevirt-manager` RBAC verb typo**: `platform-apps/charts/kubevirt-manager/templates/bundled.yaml` carries upstream `"udate"` (instead of `"update"`) in `kubevirt-manager-cas-workload` and `kubevirt-manager-cas-management` ClusterRoles.
7. **CI workflow & test drift**:
   - `.github/tests/cluster-test-gate.py` asserts an older inline `steps[2]['if']` / `github.run_id` concurrency structure, whereas `cluster-test.yml` now delegates label requests to `request-cluster-tests.yml` + `id: request` `actions/github-script@v9` with `concurrency.group: ${{ github.workflow }}-${{ github.ref }}`.
   - `.github/workflows/trivy-scans.yaml` still watches legacy path `platform-apps/charts/image-list.md` instead of `image-list/image-list.md`.
8. **Retained legacy files**: `.devcontainer/cleanup.sh` (references `k3d cluster delete cnp-local-demo`) and `e2e-tests/playwright/vault/*` (HashiCorp Vault tests superseded by `openbao/`).
