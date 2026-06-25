# Cabbage Works — Product & Architecture Interview Context

## 1) One-sentence project pitch

Cabbage Works is an Azure/AKS managed automation platform that uses Terraform and Flux GitOps to provision isolated, TLS-secured n8n instances for each customer, backed by dedicated CloudNativePG PostgreSQL, Azure Key Vault secrets, Azure Blob backups, and Prometheus/Grafana observability.

## 2) Product/domain and business problem

- **Domain:** platform engineering / managed services / workflow automation hosting.
- **Customer value:** give each customer a private n8n automation environment without hand-building Kubernetes resources, databases, certificates, secrets, backups, and monitoring every time.
- **Operator value:** reduce onboarding to a declarative customer list change, keep infrastructure reproducible, and let Flux continuously reconcile the Kubernetes cluster from Git.
- **Best interview framing:** this is not a custom end-user SaaS product with bespoke business workflows in code; it is a production-style managed-services platform for securely hosting and operating customer automation workspaces.

Evidence: `README.md:3` calls it a production-grade managed services platform on AKS, and `README.md:7` says each customer gets isolated n8n, PostgreSQL, backups, and observability.

## 3) Core features and flows

### Customer onboarding flow

1. Operator adds a customer slug to `locals.customers` in `staging/customers.tf` or `production/customers.tf`.
2. Terraform `for_each` instantiates `modules/customer-onboarding` for every customer.
3. The module creates a private Azure Blob container, generates a 2-year SAS token, creates Key Vault secrets, and writes Kubernetes/GitOps manifests under `gitops/apps/<environment>/<customer>`.
4. Environment-level kustomization includes every customer directory.
5. Flux reconciles the GitOps paths into the AKS cluster.
6. Terraform outputs per-customer URLs, namespaces, and GitOps paths.

Current configured customer slugs are `kibo`, `ivke`, and `lesa` in both staging and production (`staging/customers.tf:7-11`, `production/customers.tf:4-8`). Staging domain is `cabbage-staging.markonakic.xyz`; production domain is `cabbage-prod.markonakic.xyz`.

### End-customer flow

- Customer accesses n8n at `https://<customer>.<domain>` (`modules/customer-onboarding/outputs.tf:13-15`).
- n8n runs as a single Kubernetes Deployment on port `3008`, persists local n8n data on a PVC, and stores application data in a per-customer PostgreSQL database (`modules/customer-onboarding/gitops.tf:100-115`, `220-321`, `326-370`, `429-442`).
- Network policy allows ingress only from Traefik and egress to the customer database, DNS, and external HTTPS for integrations/webhooks (`modules/customer-onboarding/gitops.tf:376-424`).

### Database, backup, and recovery flow

- Each customer gets a CloudNativePG `Cluster` with default `3` PostgreSQL instances (`modules/customer-onboarding/variables.tf:58-62`; database manifest in `gitops.tf:121-164`).
- Backups use the CNPG Barman Cloud plugin and an `ObjectStore` pointing at Azure Blob Storage (`modules/customer-onboarding/gitops.tf:169-187`).
- Scheduled backup runs at `03:00` daily and backup retention is `14d` (`modules/customer-onboarding/gitops.tf:193-205`, `187`).
- PITR/recovery is anticipated via commented recovery bootstrap config (`modules/customer-onboarding/gitops.tf:139-154`).

### Secrets flow

- Terraform writes DB credentials, Blob SAS tokens, and demo Telegram credentials into Azure Key Vault (`modules/customer-onboarding/secrets.tf:1-59`).
- Kubernetes consumes them through Secrets Store CSI `SecretProviderClass` and syncs Kubernetes Secrets for n8n, database auth, and backups (`modules/customer-onboarding/gitops.tf:30-95`).
- AKS Key Vault Secrets Provider identity is granted Key Vault access (`production/main.tf:205-208`; same pattern in staging).

### Traffic, TLS, and platform flow

- AKS is provisioned with Azure CNI + Cilium (`production/main.tf:60-64`) and two node pools: system pool and user pool (`production/main.tf:45-54`, `90-100`).
- Flux is installed as an AKS extension and watches Git paths in dependency order: infra controllers → infra configs → CNPG Barman plugin → apps → monitoring controllers → monitoring configs (`production/main.tf:103-179`).
- Traefik is the ingress controller, cert-manager issues Let’s Encrypt certificates, and customer ingresses use `letsencrypt-prod` (`gitops/infrastructure/controllers/base/traefik/release.yaml`, `gitops/infrastructure/controllers/base/cert-manager/release.yaml`, `gitops/infrastructure/configs/base/cert-manager/cluster-issuers.yaml`, `modules/customer-onboarding/gitops.tf:344-370`).

### Observability and alerting flow

- kube-prometheus-stack deploys Prometheus/Grafana (`gitops/monitoring/controllers/base/kube-prometheus-stack/release.yaml`).
- Prometheus retention is `7d`; Grafana is exposed by Traefik with TLS and gets admin/Telegram secrets from Key Vault (`gitops/monitoring/controllers/production/kube-prometheus-stack/values.yaml:1-73`).
- Grafana alert ConfigMaps cover n8n pod down, database backup/WAL/replication issues, CNPG operator, nodes, and pods (`gitops/monitoring/configs/*/grafana/alerting/*.yaml`).

## 4) High-level architecture

```text
Terraform env stack (staging/production)
  ├─ Azure RG + AKS 1.32.1 + Cilium + node pools
  ├─ Azure Key Vault + RBAC + AKS Key Vault identity
  ├─ Azure Storage account for CNPG backups
  ├─ Flux AKS extension pointing at GitOps repo paths
  └─ customer-onboarding module per customer
       ├─ per-customer Blob container + SAS
       ├─ per-customer Key Vault secrets
       └─ generated Kustomize app manifests

Flux GitOps tree
  ├─ infrastructure/controllers: Traefik, cert-manager, CloudNativePG
  ├─ infrastructure/configs: cert-manager ClusterIssuers
  ├─ infrastructure/cnpg-plugin: Barman Cloud plugin
  ├─ apps/<env>/<customer>: namespace, secrets, DB, n8n, ingress, policy
  ├─ monitoring/controllers: kube-prometheus-stack
  └─ monitoring/configs: Grafana alerting/contact policies
```

Per customer, the architecture is namespace-isolated: `n8n Deployment + PVC + Service + Ingress + CiliumNetworkPolicy + SecretProviderClass + CNPG Cluster + ObjectStore + ScheduledBackup`.

## 5) Key files with paths

| Path | Why it matters |
|---|---|
| `README.md` | Project pitch and feature claims: AKS, Terraform, Flux, multi-customer n8n, Key Vault, cert-manager, CNPG backups, observability, security (`README.md:3-17`). |
| `staging/main.tf`, `production/main.tf` | Environment infrastructure: AKS, node pools, Flux extension/configuration, Key Vault, RBAC, Grafana secrets. Present locally, but see gaps. |
| `staging/customers.tf`, `production/customers.tf` | Customer onboarding entry point: customer list, domain, module instantiation, generated app kustomization. |
| `staging/backups.tf`, `production/backups.tf` | Shared Azure Storage accounts for database backups with blob versioning. |
| `modules/customer-onboarding/variables.tf` | Module API, customer-name validation, defaults for DB replicas, storage, n8n version/resources. |
| `modules/customer-onboarding/main.tf` | Per-customer private storage container and SAS token generation. Present locally, but see gaps. |
| `modules/customer-onboarding/secrets.tf` | Key Vault secret creation for DB, backups, and Telegram/demo credentials. |
| `modules/customer-onboarding/gitops.tf` | Core manifest generator for customer namespace, SecretProviderClass, config, CNPG database, ObjectStore, backup schedule, n8n, service, ingress, network policy, PVC, and kustomization. |
| `modules/customer-onboarding/outputs.tf` | Outputs customer URL, namespace, GitOps path, backup container, and DB service. |
| `gitops/infrastructure/controllers/base/*/release.yaml` | HelmReleases for Traefik `37.4.0`, cert-manager `v1.19.1`, and CloudNativePG `0.26.1`. |
| `gitops/infrastructure/cnpg-plugin/base/plugin-release.yaml` | Barman Cloud plugin HelmRelease `0.3.1` for backup/WAL archiving. |
| `gitops/infrastructure/configs/base/cert-manager/cluster-issuers.yaml` | Let’s Encrypt staging/prod ClusterIssuers using HTTP-01 via Traefik. |
| `gitops/monitoring/controllers/*/kube-prometheus-stack/` | kube-prometheus-stack release, Key Vault CSI secrets, and Grafana/Prometheus values. |
| `gitops/monitoring/configs/*/grafana/alerting/` | Grafana-native alert provisioning for app, DB, node, pod, CNPG operator, contacts, and notification policies. |
| `gitops/apps/staging/kustomization.yaml`, `gitops/apps/production/kustomization.yaml` | App-level customer includes for `kibo`, `ivke`, `lesa`; see gaps about missing generated customer manifests. |
| `gitops/apps/staging/kibo/deployment.yaml` | Only checked-in concrete customer app manifest observed; shows n8n security/resource/health-check pattern. |

## 6) Likely CV/interview framing

Use framing like:

> Designed and automated a multi-customer managed n8n platform on Azure Kubernetes Service using Terraform and FluxCD GitOps, with per-customer namespace/database isolation, Key Vault-backed secrets, TLS ingress, CloudNativePG backups to Azure Blob, and Prometheus/Grafana alerting.

Strong talking points:

- **Platform outcome:** new customer environments are declared once and generated consistently instead of manually assembling Kubernetes YAML.
- **GitOps/IaC:** Terraform owns cloud resources and Flux bootstrap; GitOps owns in-cluster controllers/apps/config.
- **Isolation:** customer-specific namespace, DB cluster, Blob backup container, URL, secrets, PVC, and Cilium network policy.
- **Security posture:** restricted Pod Security Standards, non-root containers, read-only root filesystem, dropped capabilities, Key Vault CSI, TLS, RBAC, Cilium policies.
- **Operational readiness:** health probes, automated AKS patch/node OS upgrades, scheduled maintenance windows, database backups, PITR hooks, alerts.
- **Tradeoff awareness:** Terraform-generated GitOps manifests are pragmatic for onboarding but need a clear apply/commit/push workflow and state security story.

Avoid overclaiming unless separately verified: “production-style” or “production-grade design” is safer than claiming active production usage, uptime, customer count, or incident history.

## 7) Concepts the candidate should be ready to explain

- Why n8n is a good fit for managed workflow automation and how it uses PostgreSQL plus local persistent storage.
- Terraform vs Flux/GitOps ownership boundaries, including why Terraform generates manifests and what must be committed for Flux to reconcile.
- Flux kustomization dependency ordering and HelmRelease-based controller installation.
- AKS architecture: system vs user node pools, Cilium networking, AAD/RBAC, patch/node-image upgrades, maintenance windows.
- Tenant isolation model and its limits: namespace isolation, dedicated DB/storage/secrets vs not a full hard multi-tenant control plane.
- Secrets Store CSI + Azure Key Vault managed identity, and why secrets can still leak through Terraform state if the backend is not protected.
- CloudNativePG concepts: primary/replicas, read-write service, WAL archiving, Barman ObjectStore, scheduled backups, PITR.
- cert-manager HTTP-01 flow with Traefik and required DNS/domain setup.
- Kubernetes security hardening: PSS restricted labels, non-root user, read-only root FS, capabilities drop, network policy.
- Observability stack: Prometheus scraping/retention, Grafana sidecars/alert provisioning, Telegram notifications, alert examples.
- Capacity/cost tradeoffs: default 3 DB instances per customer, fixed 4-node user pool, storage sizing defaults, LRS backup storage.
- Disaster recovery story: what is automated, what is only scaffolded, and how restore drills would be done.

## 8) Gaps / unknowns / interview risks

- **Business workflows are not in repo.** The repo hosts n8n; it does not show actual customer automation templates, personas, pricing, onboarding UX, or business-domain workflows beyond managed automation hosting.
- **GitOps app tree is incomplete in the current checkout.** `gitops/apps/*/kustomization.yaml` lists `kibo`, `ivke`, and `lesa`, but only `gitops/apps/staging/kibo/deployment.yaml` exists as a concrete customer manifest. The full generated set from `modules/customer-onboarding/gitops.tf` is not present, so the checked-in GitOps tree likely needs Terraform generation and commit/push before Flux can apply it successfully.
- **Some critical local files appear ignored by Git.** `.gitignore:8` ignores all `main.tf`, which means local `staging/main.tf`, `production/main.tf`, and `modules/customer-onboarding/main.tf` were readable in this checkout but are not listed by `git ls-files`. Be careful if discussing what is committed to the remote repo.
- **Terraform state/backend is not documented.** No remote backend config was observed in the local Terraform files; secrets such as generated DB passwords and SAS tokens would be present in Terraform state and need secure remote storage/access controls.
- **Operational runbooks are missing.** No documented runbooks for onboarding, DNS setup, cert troubleshooting, backup restore drills, incident response, or Flux failure recovery.
- **CI/CD validation is not shown.** No pipeline config or tests were observed for `terraform fmt/validate/plan`, `kustomize build`, policy checks, or manifest linting.
- **Production hardening tradeoffs remain.** Key Vault purge protection is disabled, Key Vault CSI secret rotation is disabled, backup storage is LRS with 14-day retention, node pool size is fixed, and Telegram credentials include demo placeholders/hard-coded values.
- **n8n bootstrap/auth details are absent.** The repo does not document initial n8n user setup, admin/SSO model, workflow credential strategy, or explicit `N8N_ENCRYPTION_KEY` management.
- **Deployment status is unknown.** The files describe desired infrastructure; no live cluster state, successful Terraform apply, Flux sync status, DNS records, or Grafana screenshots are included.
