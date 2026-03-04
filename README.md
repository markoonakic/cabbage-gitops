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
    subgraph external["External Services"]
        github[GitHub]
        letsencrypt[Let's Encrypt]
    end

    subgraph azure["Microsoft Azure"]
        kv[Key Vault]
        sa[Storage Account]
        
        subgraph aks["AKS Cluster"]
            flux[Flux]
            traefik[Traefik]
            certmgr[Cert-Manager]
            prom[Prometheus]
            grafana[Grafana]
            
            subgraph customer1["Customer 1"]
                n8n1[n8n]
                db1[(PostgreSQL)]
            end
            
            subgraph customer2["Customer 2"]
                n8n2[n8n]
                db2[(PostgreSQL)]
            end
            
            subgraph customer3["Customer 3"]
                n8n3[n8n]
                db3[(PostgreSQL)]
            end
        end
    end

    github -->|sync| flux
    letsencrypt -->|TLS certs| certmgr
    flux -->|deploys| traefik
    flux -->|deploys| certmgr
    flux -->|deploys| prom
    flux -->|deploys| grafana
    flux -->|deploys| n8n1
    flux -->|deploys| n8n2
    flux -->|deploys| n8n3
    flux -->|deploys| db1
    flux -->|deploys| db2
    flux -->|deploys| db3
    
    certmgr -->|TLS| traefik
    traefik --> n8n1
    traefik --> n8n2
    traefik --> n8n3
    
    n8n1 --> db1
    n8n2 --> db2
    n8n3 --> db3
    
    prom --> grafana
    n8n1 --> prom
    n8n2 --> prom
    n8n3 --> prom
    db1 --> prom
    db2 --> prom
    db3 --> prom
```
