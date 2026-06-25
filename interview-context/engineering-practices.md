# Engineering practices interview context

Scope: read-only inspection of `/Users/marko/Projects/cabbage-works` focused on tests, scripts, CI/deployment/configuration, dependency choices, quality risks, and likely interview probes. I did not install dependencies or run Terraform/Kubernetes/Flux commands; findings are from repository files plus non-mutating `find`/`grep`/`git status --ignored` inspection.

## Repository shape

- This is primarily an infrastructure/GitOps repository, not an application-code repo. README frames it as an AKS managed services platform provisioned by Terraform and reconciled through FluxCD (`README.md:1-17`).
- Main technologies present:
  - Terraform for Azure infrastructure and customer onboarding (`staging/main.tf`, `production/main.tf`, `modules/customer-onboarding/*`).
  - Kustomize/Flux HelmRelease manifests under `gitops/`.
  - External n8n container image for the workload; no first-party app source code was found.
- Non-git file inventory observed: 14 `.tf` files, 73 `.yaml` files, 2 Terraform lock files, 1 README, 1 dev setup script, 1 `mise.toml`, and devcontainer files.
- Important repo hygiene note: `.gitignore` ignores `.devcontainer/`, `scripts/`, `mise.toml`, and every `main.tf` (`.gitignore:1-8`). `git status --short --ignored` shows core files are ignored: `.devcontainer/`, `mise.toml`, `modules/customer-onboarding/main.tf`, `production/main.tf`, `scripts/`, and `staging/main.tf`. This means a clean checkout from Git may be missing key Terraform definitions unless those ignored files are supplied separately.

## Tests and validation posture

- No formal tests found. Non-mutating search for test/spec/check/lint/CI files found no test files; only Grafana `notification-policies.yaml` matched the substring `ci`.
- No CI provider files found: no `.github/`, `.gitlab-ci.yml`, `azure-pipelines.yml`, or `Jenkinsfile`.
- No policy-as-code or infra quality tooling configs found for tools such as `tflint`, `tfsec`, `checkov`, `conftest`/OPA, `kubeconform`, `kube-score`, Trivy, or Renovate.
- No explicit validation scripts found beyond local dev setup. This leaves formatting, Terraform validation/plan, Kustomize rendering, HelmRelease sanity, Kubernetes schema validation, and security policy checks as manual practices unless they exist outside this repository.

## Commands and scripts found

- `scripts/setup` is the only custom script found. It trusts and installs mise tools: `/usr/local/bin/mise trust /workspaces/$DEVPOD_WORKSPACE_ID/mise.toml && /usr/local/bin/mise install` (`scripts/setup:1-3`). The script itself is ignored by Git (`.gitignore:1-4`).
- `mise.toml` declares local tools as `latest`: `flux2`, `gh`, `helm`, `k9s`, `kubectl`, `kubectx`, `kubens`, `python`, and `terraform` (`mise.toml:1-10`). This is convenient but not reproducible because versions are not pinned.
- Devcontainer:
  - `.devcontainer/Dockerfile` uses `mcr.microsoft.com/devcontainers/base:ubuntu-24.04` and copies `mise` from `jdxcode/mise` (`.devcontainer/Dockerfile:1-7`).
  - `.devcontainer/devcontainer.json` builds from the Dockerfile (`.devcontainer/devcontainer.json:1-6`).
  - `.devcontainer/.devcontainer.json` also exists with a simple base image config (`.devcontainer/.devcontainer.json:1`). This duplicate/hidden config looks accidental.
- Terraform comment documents a required Azure provider registration: `az provider register --namespace Microsoft.KubernetesConfiguration` (`staging/main.tf:110-111`). No automated script enforces it.

## Deployment and configuration model

### Terraform / Azure

- Staging and production both provision AKS, Key Vault, storage, Flux configuration, Grafana secrets, and customers (`staging/main.tf:1-281`, `production/main.tf:1-272`, `staging/customers.tf:1-68`, `production/customers.tf:1-55`).
- AKS choices:
  - Kubernetes version pinned to `1.32.1` (`staging/main.tf:32-37`, `production/main.tf:31-36`). Patch and node image auto-upgrades are enabled (`staging/main.tf:43-47`, `production/main.tf:42-43`).
  - System node pool has `only_critical_addons_enabled = true`; separate user node pool has 4 `Standard_D2s_v3` nodes (`staging/main.tf:49-108`, `production/main.tf:45-100`).
  - Cilium is configured as network policy and data plane (`staging/main.tf:66-70`, `production/main.tf:60-64`).
  - Weekly maintenance windows are defined (`staging/main.tf:76-94`, `production/main.tf:70-87`).
- Flux is installed through the Azure AKS extension and points at `ssh://git@github.com/markoonakic/cabbage-gitops` on `main` (`staging/main.tf:113-134`, `production/main.tf:105-124`). The SSH private key is read from `~/.ssh/cabbage`, which means private key material can land in Terraform state (`staging/main.tf:128-134`, `production/main.tf:118-124`).
- Flux kustomization order is explicit:
  - infra controllers -> infra configs -> CNPG plugin -> apps -> monitoring controllers -> monitoring configs (`staging/main.tf:136-183`, `production/main.tf:127-174`).
  - Watch-out: monitoring depends on apps (`staging/main.tf:161-175`, `production/main.tf:152-165`), so a broken app Kustomize tree can block monitoring deployment.
- Key Vault uses RBAC, but purge protection is disabled even in production (`staging/main.tf:194-205`, `production/main.tf:185-196`). AKS Key Vault CSI secret rotation is disabled (`staging/main.tf:72-74`, `production/main.tf:66-68`).
- Terraform has lock files pinning provider resolutions: AzureRM `4.55.0`, local `2.6.1`, random `3.7.2` (`staging/.terraform.lock.hcl:4-46`, `production/.terraform.lock.hcl:4-46`). No Terraform backend block was found, so state appears local unless injected externally.

### Customer onboarding module

- Customer names are validated as lowercase alphanumeric/hyphen, 2-21 chars (`modules/customer-onboarding/variables.tf:3-10`). Environment is validated to staging/production (`modules/customer-onboarding/variables.tf:13-20`).
- Defaults: 3 DB instances, 1Gi DB storage, 1Gi n8n PVC, n8n image `1.123.3`, and n8n requests/limits of 100m/256Mi to 1000m/1Gi (`modules/customer-onboarding/variables.tf:58-105`).
- The module creates a private Azure Blob container per customer and a 2-year SAS token with broad permissions including read/write/delete/list/add/create (`modules/customer-onboarding/main.tf:4-27`). The SAS token is stored in Key Vault and `ignore_changes` prevents churn on subsequent runs (`modules/customer-onboarding/secrets.tf:28-36`).
- Customer DB password is generated with `random_password` but `special = false`; lifecycle ignores all changes (`modules/customer-onboarding/secrets.tf:4-11`).
- Dummy Telegram secrets are written to Key Vault with `ignore_changes` for manual replacement (`modules/customer-onboarding/secrets.tf:39-58`).
- Customer manifests are generated into the GitOps repo with Terraform `local_file` resources (`modules/customer-onboarding/gitops.tf:1-13`). Generated resources include namespace, SecretProviderClass, ConfigMap, CNPG Cluster, Barman ObjectStore, ScheduledBackup, n8n Deployment, Service, Ingress, CiliumNetworkPolicy, PVC, and per-customer Kustomization (`modules/customer-onboarding/gitops.tf:15-470`).
- Generated pod spec has several good defaults: restricted pod security context, non-root UID/GID, runtime default seccomp, no privilege escalation, read-only root filesystem, dropped capabilities, resource requests/limits, liveness/readiness probes, and writable `emptyDir` mounts for `/tmp` and cache (`modules/customer-onboarding/gitops.tf:211-323`).
- Generated network policy restricts ingress to Traefik, egress to CNPG DB, DNS, and external HTTPS (`modules/customer-onboarding/gitops.tf:376-427`).

### GitOps manifests

- App kustomizations include `kibo`, `ivke`, and `lesa` for both staging and production (`gitops/apps/staging/kustomization.yaml:1-6`, `gitops/apps/production/kustomization.yaml:1-6`).
- Current checked-out app tree is incomplete: `find gitops/apps -maxdepth 4 -type f` showed only:
  - `gitops/apps/production/kustomization.yaml`
  - `gitops/apps/staging/kustomization.yaml`
  - `gitops/apps/staging/kibo/deployment.yaml`
- None of the referenced customer directories currently contains `kustomization.yaml`; staging/kibo contains only a Deployment. That likely makes the `apps` Flux kustomization fail to build/reconcile.
- The lone checked-in/generated deployment for staging kibo uses n8n `1.123.4`, while the module default is `1.123.3` (`gitops/apps/staging/kibo/deployment.yaml:28-31`, `modules/customer-onboarding/variables.tf:76-80`). This is a drift signal between generated output and module default.
- Infrastructure Helm chart versions are pinned in Flux HelmRelease manifests:
  - cert-manager `v1.19.1` (`gitops/infrastructure/controllers/base/cert-manager/release.yaml:9-22`)
  - CloudNativePG `0.26.1` (`gitops/infrastructure/controllers/base/cnpg/release.yaml:9-19`)
  - Traefik `37.4.0` (`gitops/infrastructure/controllers/base/traefik/release.yaml:9-23`)
  - CNPG Barman plugin `0.3.1` (`gitops/infrastructure/cnpg-plugin/base/plugin-release.yaml:10-18`)
  - kube-prometheus-stack `80.2.0` (`gitops/monitoring/controllers/staging/kube-prometheus-stack/release.yaml:9-33` and production equivalent).
- Cert-manager ClusterIssuers define staging and production Let's Encrypt ACME issuers with HTTP-01 via Traefik (`gitops/infrastructure/configs/base/cert-manager/cluster-issuers.yaml:1-29`).

### Monitoring / alerts

- kube-prometheus-stack disables Alertmanager and uses Grafana-native alerting (`gitops/monitoring/controllers/staging/kube-prometheus-stack/values.yaml:1-3`, production equivalent).
- Prometheus retention is 7 days with a 10Gi PVC and broad namespace selection for PodMonitors/ServiceMonitors/Rules (`gitops/monitoring/controllers/staging/kube-prometheus-stack/values.yaml:5-21`).
- Grafana credentials are sourced from Key Vault via CSI-synced Kubernetes secrets (`gitops/monitoring/controllers/staging/kube-prometheus-stack/secrets.yaml:1-42`, `gitops/monitoring/controllers/staging/kube-prometheus-stack/values.yaml:23-57`).
- Grafana ingress is enabled for staging and production domains with cert-manager TLS (`gitops/monitoring/controllers/staging/kube-prometheus-stack/values.yaml:35-47`, `gitops/monitoring/controllers/production/kube-prometheus-stack/values.yaml:35-47`).
- Alert ConfigMaps cover:
  - n8n pod down (`gitops/monitoring/configs/staging/grafana/alerting/n8n-alerts.yaml:17-47`)
  - database backup/WAL/replication/long transaction/fencing (`gitops/monitoring/configs/staging/grafana/alerting/database-alerts.yaml:17-223`)
  - CNPG operator and Barman plugin down, fencing, switchover required, collection errors (`gitops/monitoring/configs/staging/grafana/alerting/cnpg-operator-alerts.yaml:17-166`)
  - node not ready and low disk (`gitops/monitoring/configs/staging/grafana/alerting/node-alerts.yaml:17-86`)
  - pod pending/unknown (`gitops/monitoring/configs/staging/grafana/alerting/pod-alerts.yaml:17-57`).
- Alert contact points use `$TELEGRAM_BOT_TOKEN`, but the chat ID is hard-coded in the ConfigMap rather than using the synced `TELEGRAM_CHAT_ID` secret (`gitops/monitoring/configs/staging/grafana/alerting/contact-points.yaml:18-19`, `gitops/monitoring/configs/production/grafana/alerting/contact-points.yaml:18-19`).

## Strengths to highlight

- Clear IaC/GitOps story: Terraform provisions AKS/Azure resources and Flux reconciles declarative manifests (`README.md:3-17`).
- Environment separation exists for staging and production with explicit Flux paths and dependency ordering (`staging/main.tf:136-183`, `production/main.tf:127-174`).
- Uses managed identities/Key Vault CSI rather than committing raw app credentials into Kubernetes manifests (`modules/customer-onboarding/gitops.tf:30-98`, monitoring SecretProviderClasses).
- Good workload hardening in generated n8n manifests: non-root, restricted pod security, read-only root filesystem, resource limits, health probes, Cilium network policies (`modules/customer-onboarding/gitops.tf:211-427`).
- PostgreSQL managed by CloudNativePG with WAL archiving plugin, scheduled backups, and object-store retention (`modules/customer-onboarding/gitops.tf:121-208`).
- Observability is more than “installed Prometheus”: there are concrete Grafana alert rules for app, database, operator, node, and pod health.
- Dependencies are pinned for Terraform providers and Helm charts, reducing some deployment drift.

## Weaknesses / quality risks

1. **No tests or CI gates.** There is no checked-in pipeline to run Terraform fmt/validate/plan, render Kustomize, lint HelmRelease values, validate Kubernetes schemas, or run security/policy checks before merge.
2. **App GitOps tree appears broken in the current checkout.** Top-level app kustomizations reference customer directories, but those directories lack per-customer `kustomization.yaml` files and most generated manifests. This likely breaks Flux `apps` reconciliation.
3. **Core Terraform files are ignored by Git.** `.gitignore` ignores all `main.tf`, and `git status --ignored` confirms `staging/main.tf`, `production/main.tf`, and module `main.tf` are ignored. This undermines reproducibility and reviewability.
4. **Terraform state/secret handling is risky.** No backend block was found; state likely contains Key Vault secret values, random passwords, SAS tokens, and Flux SSH key material read from `~/.ssh/cabbage`.
5. **Local-file GitOps generation is a fragile workflow.** Terraform writes manifests into `../gitops`; humans or automation must then commit exactly those outputs. Drift is already visible in the checked-in staging kibo n8n tag vs module default.
6. **Secret rotation and recovery posture need explanation.** AKS Key Vault CSI rotation is disabled; production Key Vault purge protection is disabled; customer SAS tokens last two years with broad permissions and are ignored after creation.
7. **Monitoring depends on app success.** Because monitoring Flux kustomizations depend on `apps`, a bad app render can prevent observability from deploying.
8. **Tool versions are partly non-reproducible.** `mise.toml` uses `latest` for critical CLI tools; container image tags are not pinned by digest.
9. **Operational docs are thin.** README gives a feature overview but no runbook for onboarding, plan/apply, rollback, Flux debugging, backup restore, alert testing, or disaster recovery.
10. **Security policy is implemented but not automatically verified.** No policy-as-code validates PSS, network policy, image provenance, secret handling, RBAC, or Terraform cloud controls.

## Interviewer may probe

- How does customer onboarding work end-to-end? What exactly happens when adding a customer to `locals.customers`, and how are generated GitOps manifests reviewed/committed?
- What prevents a broken Kustomize tree from reaching Flux? Why is the current app tree missing generated files?
- Why use Terraform `local_file` for Kubernetes manifests instead of Helm/Kustomize source files, Terraform Kubernetes provider, or a PR-generating pipeline?
- How is Terraform state stored, encrypted, locked, and access-controlled? What secrets land in state?
- How are Flux credentials rotated, and why is the SSH key loaded from a local file?
- Why does monitoring depend on apps? What happens if the apps kustomization fails?
- How would you validate backup/restore and PITR? What is the expected RPO/RTO?
- Why is Key Vault purge protection disabled in production and CSI secret rotation disabled?
- What is the upgrade story for AKS minor versions, Helm chart versions, n8n image versions, and CLI tools?
- How do Cilium policies interact with n8n integrations that need outbound HTTP/HTTPS, DNS, or non-443 targets?
- What is the HA story for n8n itself: single replica, Recreate strategy, PVC, and database failover?
- How would you test and tune Grafana alert rules, routing, silences, and noise levels?
- How are costs/capacity modeled for fixed 4-node user pools, CNPG replicas, and storage sizing?
- How would you add automated guardrails: CI, policy-as-code, dependency update automation, image scanning, and Kubernetes schema validation?

## Prep checklist

- Be ready to acknowledge current gaps directly: no tests/CI, incomplete app GitOps tree, ignored `main.tf` files, local-state risk, and thin runbooks.
- Prepare a concise “next improvements” plan:
  1. Stop ignoring core Terraform and commit source-of-truth files.
  2. Add a remote encrypted Terraform backend with locking and strict state access.
  3. Add CI for `terraform fmt -check`, `terraform validate`, `terraform plan`, Kustomize render, schema validation, and policy/security scans.
  4. Fix/commit generated customer app manifests or replace local generation with a deterministic PR workflow.
  5. Add backup restore tests and operational runbooks.
  6. Enable/justify Key Vault purge protection and secret rotation choices.
- Know the likely validation commands to discuss or run in a safe environment:
  - `terraform -chdir=staging fmt -check -recursive` and production equivalent.
  - `terraform -chdir=staging init` / `validate` / `plan` with a remote backend and read-only credentials.
  - `kustomize build gitops/infrastructure/controllers/staging`, `gitops/infrastructure/configs/staging`, `gitops/infrastructure/cnpg-plugin/staging`, `gitops/apps/staging`, and monitoring paths.
  - `kubectl apply --dry-run=server -f <rendered.yaml>` after CRDs exist, or `kubeconform` with CRD schemas for offline validation.
  - `flux get kustomizations -A`, `flux get helmreleases -A`, `flux logs`, and `flux reconcile kustomization <name>` for live debugging.
  - `kubectl get certificates,clusterissuers,helmreleases,kustomizations -A` plus CNPG resources such as clusters/backups/scheduledbackups.
  - `checkov`/`tfsec`/`tflint` for Terraform, `conftest`/OPA or Kyverno policies for Kubernetes, and Trivy for image/IaC scanning.
- Have evidence paths ready:
  - No tests/CI: repository search; no `.github/` or equivalent CI files.
  - Ignored core files: `.gitignore:1-8` plus `git status --short --ignored` observation.
  - Flux dependency graph: `staging/main.tf:136-183`, `production/main.tf:127-174`.
  - Generated customer manifests: `modules/customer-onboarding/gitops.tf:1-470`.
  - Incomplete app tree: `gitops/apps/*/kustomization.yaml:1-6` plus `find gitops/apps -maxdepth 4 -type f` observation.
  - Security posture: `modules/customer-onboarding/gitops.tf:211-427`, `staging/main.tf:66-74`, `production/main.tf:60-68`.
  - Backup/DR: `modules/customer-onboarding/main.tf:11-27`, `modules/customer-onboarding/gitops.tf:121-208`.
