# GitOps Platform Services

> GitOps delivery platform built with ArgoCD and Kubernetes.
>
> This repository manages Kubernetes workloads and platform services through declarative GitOps workflows. It serves as the deployment layer for the local platform that powers the Japanese Academy application.

---

## Overview

This repository contains the Kubernetes manifests, Helm values, ArgoCD Applications, and supporting scripts required to operate the local GitOps stack.

Application deployment and platform services are managed through a dedicated app-of-apps structure under `gitops/`, while bootstrap resources and helper scripts live in `bootstrap/` and the repository root.

Although the repository name is still `argocd-local`, it now covers local, AWS-style production, and company OpenShift. The name was kept unchanged because other repositories and CI/GitOps paths are sensitive to repository names and folder structure.

The repository was intentionally designed to separate infrastructure provisioning (Terraform), platform operations (GitOps), and application development (Flask) into independent repositories following separation-of-concerns principles.

The environment is controlled from `gitops/root-app` through `env.stage`: `local`, `prod`, or `ocp`. Default remains `local`. OpenShift uses `-f gitops/root-app/values-ocp.yaml` (or `bootstrap/bootstrap-ocp.yaml`) so the default file is not overwritten.

The design follows GitOps principles where Git acts as the single source of truth for Kubernetes operations.

---

## Architecture

![GitOps Architecture Diagram](docs/images/gitops.png)

### Key Components

* ArgoCD
* App-of-Apps pattern
* Argo Rollouts
* Kube Prometheus Stack
* Loki
* Kubecost
* Japanese Academy application
* Bootstrap manifests and helper scripts

### Architecture Highlights

* Local GitOps control plane managed from `gitops/root-app`
* Observability stack deployed as separate ArgoCD Applications
* Progressive delivery enabled through Argo Rollouts blue-green strategy
* Single repository supporting local, production, and OpenShift through `env.stage` and Helm overlays
* Per-environment overlays: `values.yaml`, `values-prod.yaml`, `values-ocp.yaml`
* Helper scripts for setup, port-forwarding, and cleanup

See the [Argo Rollouts workflow](docs/ROLLOUTS_WORKFLOW.md) for current preview,
promotion, and abort commands.

---

## Design Goals

This project was built to demonstrate a practical local GitOps platform for development and portfolio use.

Key objectives included:

* Declarative application delivery
* Clear separation between platform services and application workloads
* Observability for local Kubernetes workloads
* Progressive delivery with preview and promotion flow
* Reusable environment-specific configuration
* Easy bootstrap and teardown for local cluster experiments

---

## Platform Components

### GitOps Layer

* ArgoCD root application
* App-of-apps structure
* Automated synchronization
* Declarative deployments

### Application Layer

* Japanese Academy Flask web app
* Local, production, and OpenShift values overlays
* Rollout-based deployment on local/prod; plain Deployment on OpenShift
* Database and secret configuration

### Observability Layer

* kube-prometheus-stack
* Grafana dashboards
* Loki logging stack
* Application and platform visibility

### Cost Management Layer

* Kubecost wrapper chart
* Cluster cost visibility
* Namespace-level analysis

### Bootstrap and Utilities

#### For local
* `setup.sh`
* `cleanup.sh`
* `port-forward.sh`
* `clusterip-access.sh`

#### For local and prod
* `bootstrap/` resources

#### For OpenShift (`env.stage: ocp`)
* `gitops/apps/jp/values-ocp.yaml` and `gitops/root-app/values-ocp.yaml`
* `bootstrap/bootstrap-ocp.yaml`
* Existing project `ashley-testing` (no `CreateNamespace`)

---

## Security Highlights

### Declarative Configuration

GitOps-managed manifests reduce manual drift and make platform state reviewable through pull requests and commits.

### Secret Handling

For production deployments, application secrets are retrieved through AWS Secrets Manager and IAM Roles for Service Accounts (IRSA).

Local environments use simplified bootstrap configurations to keep development workflows lightweight.

Detailed local repository and application secret commands are documented in [Secret Management](docs/SECRET_MANAGEMENT.md).

### Environment Separation

Local, production, and OpenShift settings are separated through `values.yaml`, `values-prod.yaml`, and `values-ocp.yaml`. Root-app `env.stage` selects which overlay and which platform apps to install.

---

## GitOps Design

This repository is the GitOps delivery layer for the platform.

The platform uses the ArgoCD App-of-Apps pattern.

A single root application manages platform services and application workloads, allowing environment-wide synchronization through a central entry point.

Benefits include:

* Simplified onboarding
* Centralized application management
* Consistent deployment structure
* Easier environment promotion

The GitOps layer manages:

* ArgoCD
* Argo Rollouts
* Kube Prometheus Stack
* Loki
* Kubecost
* Japanese Academy application workloads

This separation keeps application delivery and platform operations under a consistent declarative workflow.

---

## Repository Structure

```text
.
├── argocd/
├── bootstrap/
├── docs/
├── gitops/
├── cleanup.sh
├── clusterip-access.sh
├── port-forward.sh
└── setup.sh
```

### Directory Description

| Directory | Purpose |
| --------- | ------- |
| `argocd/` | ArgoCD values and installation configuration |
| `bootstrap/` | Cluster bootstrap manifests and repo secret helpers |
| `docs/` | Architecture images and supporting documentation |
| `gitops/` | App-of-apps root chart and workload charts |

---

## Related Repositories

| Repository | Purpose | Link |
| ---------- | ------- | ---- |
| argocd-local | GitOps delivery platform and Kubernetes services | [github.com/yuemanwai/argocd-local](https://github.com/yuemanwai/argocd-local) |
| japanese-academy | Flask web application | [github.com/yuemanwai/japanese-academy](https://github.com/yuemanwai/japanese-academy) |
| terraform | AWS infrastructure provisioning layer | [github.com/yuemanwai/terraform](https://github.com/yuemanwai/terraform) |

---

## Technologies

ArgoCD • Kubernetes • Helm • Argo Rollouts • Prometheus • Grafana • Loki • Kubecost • Flask • Terraform integration

---

## Notes

This repository focuses on GitOps delivery and local Kubernetes platform operations.

The architecture diagram is stored at `docs/images/gitops.png`.

The application repository is the Flask-based Japanese Academy project, while Terraform lives in a separate infrastructure repository.