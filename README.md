# Cabbage Works - Managed Services Platform

Production-grade managed services platform running on Microsoft Azure Kubernetes Service (AKS), provisioned with Terraform and deployed via GitOps with FluxCD.

## Overview

This project demonstrates a complete infrastructure-as-code pipeline with GitOps-driven deployment. Each customer gets isolated n8n workflow automation instances with dedicated PostgreSQL databases, automated backups, and full observability. The entire system is managed declaratively, infrastructure changes flow through Git and Flux reconciles the cluster automatically.

## Features

- Terraform-provisioned AKS cluster with GitOps-driven deployment lifecycle
- Multi-customer onboarding system - add a customer name and Terraform handles the rest
- Azure Key Vault integration for secure secret management
- Automated TLS certificates via Cert-Manager with Let's Encrypt
- PostgreSQL databases via CloudNativePG operator with automated backup to Azure Blob Storage
- Full observability stack: Prometheus for metrics, Grafana for visualization, with alerts for cluster, database, and application health
- Production-hardened security: pod security standards, network policies, RBAC

## Architecture

```mermaid
flowchart TD
    subgraph azure["Microsoft Azure"]
        aks[AKS Cluster]
        kv[Key Vault]
        sa[Storage Account]
    end

    subgraph gitops["GitOps (FluxCD)"]
        flux[Flux]
        traefik[Traefik Ingress]
        certmgr[Cert-Manager]
    end

    subgraph databases["Data Layer"]
        cnpg[CloudNativePG]
        postgres[(PostgreSQL)]
    end

    subgraph monitoring["Observability"]
        prom[Prometheus]
        grafana[Grafana]
    end

    subgraph customers["Customers"]
        n8n1[n8n - Customer 1]
        n8n2[n8n - Customer 2]
        n8n3[n8n - Customer 3]
    end

    git --> flux
    flux --> traefik
    flux --> certmgr
    flux --> cnpg
    flux --> n8n1
    flux --> n8n2
    flux --> n8n3
    flux --> prom
    flux --> grafana

    certmgr -->|TLS| traefik
    traefik --> n8n1
    traefik --> n8n2
    traefik --> n8n3

    cnpg --> postgres
    n8n1 --> postgres
    n8n2 --> postgres
    n8n3 --> postgres

    prom --> grafana
    n8n1 --> prom
    n8n2 --> prom
    n8n3 --> prom
    postgres --> prom
```
