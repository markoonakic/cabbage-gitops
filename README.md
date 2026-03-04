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
