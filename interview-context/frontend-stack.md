# Frontend / Client-Facing Stack Context

## Bottom line

This repository is **not a custom frontend application**. I found no `package.json`, JS/TS source, React/Next/Vite config, CSS, or HTML assets in the working tree; the file mix is Terraform, Kubernetes YAML, Helm/Flux/Kustomize config, and repo/dev tooling. The client-facing product surfaces are packaged upstream UIs: **n8n per customer** and **Grafana for monitoring**, deployed on AKS via Terraform + Flux GitOps.

Evidence: README frames the project as an AKS managed-services platform (`README.md:1-7`) with n8n, PostgreSQL, backups, Prometheus/Grafana, and security controls (`README.md:11-17`). The important root `main.tf` files are present in this cwd but gitignored (`.gitignore:6-8`), so treat them as local infrastructure context rather than tracked app source.

## Architecture surfaces

### Client-facing apps
- **n8n tenant UI**: Terraform module generates a Kubernetes Deployment per customer using the upstream image `docker.n8n.io/n8nio/n8n:${var.n8n_version}` (`modules/customer-onboarding/gitops.tf:211-245`). Defaults are `n8n_version = "1.123.3"`, 256Mi/100m requests, 1Gi/1000m limits (`modules/customer-onboarding/variables.tf:76-105`). Current checked-in staging/kibo deployment uses `n8n:1.123.4` (`gitops/apps/staging/kibo/deployment.yaml:28-47`).
- **Grafana UI**: Deployed via `kube-prometheus-stack` HelmRelease version `80.2.0` (`gitops/monitoring/controllers/staging/kube-prometheus-stack/release.yaml:9-21`) with environment-specific values generated into a ConfigMap (`gitops/monitoring/controllers/staging/kube-prometheus-stack/kustomization.yaml:21-28`).

### State management
There is no client-side state layer (no Redux/Zustand/React Query/etc.). State is platform/application state:
- n8n app database is PostgreSQL via CloudNativePG: `DB_TYPE=postgresdb`, DB host points to the customer CNPG RW service, database `app` (`modules/customer-onboarding/gitops.tf:100-116`).
- CNPG cluster is generated per customer, default 3 instances, with bootstrap DB/user, storage, WAL archiver plugin, and Barman ObjectStore backups (`modules/customer-onboarding/gitops.tf:121-187`; defaults at `modules/customer-onboarding/variables.tf:58-67`).
- n8n also gets a PVC mounted at `/home/node/.n8n` plus writable `emptyDir` mounts for `/tmp` and cache to support a read-only root filesystem (`modules/customer-onboarding/gitops.tf:292-320`, `430-442`).
- Secrets/stateful config is injected from Azure Key Vault through Secrets Store CSI into Kubernetes Secrets for DB creds, n8n env, backup creds, and Telegram creds (`modules/customer-onboarding/gitops.tf:30-95`; Terraform creates those Key Vault secrets at `modules/customer-onboarding/secrets.tf:4-59`).

### Routing and TLS
- Per-customer routing is host-based: `https://{customer}.{domain}/` -> Kubernetes Service `{customer}-n8n` port 3008, via Traefik IngressClass and cert-manager TLS (`modules/customer-onboarding/gitops.tf:326-370`).
- Domains are environment-specific: production uses `cabbage-prod.markonakic.xyz`, staging uses `cabbage-staging.markonakic.xyz` (`production/customers.tf:10-12`, `staging/customers.tf:13-16`).
- n8n is configured to listen on port `3008` and the Service exposes port `3008` (`modules/customer-onboarding/gitops.tf:109-115`, `326-339`).
- Grafana is exposed through the same Traefik/cert-manager path: production host `grafana.cabbage-prod.markonakic.xyz`, staging host `grafana2.cabbage-staging.markonakic.xyz` (`gitops/monitoring/controllers/production/kube-prometheus-stack/values.yaml:35-46`, `gitops/monitoring/controllers/staging/kube-prometheus-stack/values.yaml:35-46`).
- Traefik chart `37.4.0` is installed with IngressClass name normalized to `traefik` (`gitops/infrastructure/controllers/base/traefik/release.yaml:9-23`). Cert-manager chart `v1.19.1` installs CRDs (`gitops/infrastructure/controllers/base/cert-manager/release.yaml:9-22`); ClusterIssuers define staging and prod ACME HTTP-01 via Traefik (`gitops/infrastructure/configs/base/cert-manager/cluster-issuers.yaml:1-29`).

### UI patterns and styling
- No custom components, design system, theme files, CSS, or frontend styling are present. UI/UX is inherited from upstream n8n and Grafana.
- Grafana is configured declaratively: sidecars watch ConfigMaps labeled `grafana_dashboard=1` and `grafana_alert=1`; alerting is enabled and `allowUiUpdates` is true for dashboards (`gitops/monitoring/controllers/staging/kube-prometheus-stack/values.yaml:58-73`).
- Alert definitions are stored as Kubernetes ConfigMaps, e.g. n8n pod-down alert (`gitops/monitoring/configs/staging/grafana/alerting/n8n-alerts.yaml:1-47`) and Telegram contact point using env-injected bot token (`gitops/monitoring/configs/staging/grafana/alerting/contact-points.yaml:11-18`).

## Build/deploy tooling

- **No Node/frontend build pipeline**: no `package.json`, lockfile, Vite/Next/Webpack config, JS/TS/CSS/HTML source found.
- **Terraform** provisions Azure/AKS and writes GitOps manifests. Required providers: `azurerm ~> 4.0`, `random ~> 3.0`, `local ~> 2.0` (`staging/main.tf:1-17`, same pattern in production). Lockfile pins observed versions: azurerm `4.55.0`, local `2.6.1`, random `3.7.2` (`staging/.terraform.lock.hcl:4-46`).
- **Flux GitOps** is installed as an AKS extension and reconciles kustomizations in order: infra controllers -> infra configs -> CNPG plugin -> apps -> monitoring controllers -> monitoring configs (`staging/main.tf:110-187`, `production/main.tf:103-178`).
- **Kustomize + HelmRelease** install platform dependencies: Traefik, cert-manager, CloudNativePG, CNPG Barman plugin, kube-prometheus-stack (`gitops/infrastructure/controllers/staging/kustomization.yaml:1-6`; chart versions in `gitops/infrastructure/controllers/base/*/release.yaml` and `gitops/infrastructure/cnpg-plugin/base/plugin-release.yaml:10-18`).
- Dev tooling is `mise` + devcontainer, with CLI tools `flux2`, `gh`, `helm`, `k9s`, `kubectl`, `kubectx`, `kubens`, `python`, `terraform` (`mise.toml:1-10`; `.devcontainer/Dockerfile:1-7`; `scripts/setup:1-3`).

## Notable implementation choices / risks

- **Multi-tenant onboarding**: adding names to `customers` drives per-customer Azure resources, Key Vault secrets, storage containers, and GitOps manifests (`staging/customers.tf:1-25`, `production/customers.tf:1-19`). Customer URLs are output as `https://{customer}.{domain}` (`modules/customer-onboarding/outputs.tf:13-15`).
- **Isolation/security**: generated namespaces enforce restricted Pod Security Standards (`modules/customer-onboarding/gitops.tf:15-25`), n8n runs non-root with `readOnlyRootFilesystem`, all Linux capabilities dropped (`modules/customer-onboarding/gitops.tf:232-252`), and CiliumNetworkPolicy only permits Traefik ingress plus DB/DNS/HTTPS egress (`modules/customer-onboarding/gitops.tf:376-423`).
- **Declarative operations**: Grafana alerting uses Git-tracked ConfigMaps and Grafana-native alerting; Alertmanager is disabled (`gitops/monitoring/controllers/staging/kube-prometheus-stack/values.yaml:1-3`).
- **Source-of-truth caveat**: the Terraform module can generate full customer manifests (`modules/customer-onboarding/gitops.tf:448-467`), but the tracked `gitops/apps` tree currently contains only `production/kustomization.yaml`, `staging/kustomization.yaml`, and `staging/kibo/deployment.yaml`; most per-customer Service/Ingress/Secret/DB manifests are not present in the checkout. If discussing production readiness, call out that generated manifests and GitOps repo state should be verified.
- **Drift tradeoffs**: Grafana dashboard sidecar allows UI updates (`allowUiUpdates: true`), and secrets/SAS values are intentionally set to ignore some changes (`modules/customer-onboarding/secrets.tf:34-57`); useful operationally, but worth mentioning as possible Git-vs-runtime drift.

## Interview talking points

- “This repo doesn’t implement a frontend in React/Next/etc.; it delivers client-facing upstream UIs as a managed platform.”
- “Routing is platform-level: customer subdomain -> Traefik Ingress -> n8n Service on 3008, with cert-manager TLS.”
- “State is deliberately server-side: n8n uses CNPG Postgres and a PVC; config/secrets come from ConfigMaps and Azure Key Vault CSI.”
- “The strongest architecture story is GitOps + tenant isolation: add a customer name, Terraform creates Azure resources and GitOps manifests, Flux reconciles the cluster.”
- “Security choices are visible at the workload edge: restricted namespaces, non-root/read-only containers, Cilium policy, and Key Vault-backed secrets.”
- “A good improvement area is tightening source of truth around generated customer manifests and deciding whether Terraform-local-file generation or a templating/CI flow should own app manifests.”
