# K3s Kubernetes Manifests – GitOps Project

A centralized Kubernetes GitOps repository for managing application deployments and infrastructure on a standalone K3s cluster running on Ubuntu.

This repository is designed for learning and implementing Kubernetes, Kustomize, Argo CD, and GitOps-based deployment workflows across Development, Staging, and Production environments.

---

## 1. Project Overview

**Project Name:** K3s Kubernetes GitOps

**Repository:** `k8s-kubernetes-manifests`

**Kubernetes Distribution:** K3s

**Operating System:** Ubuntu 22.04 / 24.04 LTS

**GitOps Tool:** Argo CD

**Configuration Management:** Kustomize

**Source Control:** GitHub

### Objectives

- Manage Kubernetes resources through YAML manifests.
- Maintain separate Dev, Staging, and Production environments.
- Implement GitOps using Argo CD.
- Manage application deployments through GitHub.
- Reuse common Kubernetes configurations using Kustomize.
- Implement Kubernetes RBAC and network security.
- Configure monitoring using Prometheus and Grafana.
- Maintain version-controlled infrastructure configurations.

---

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Ubuntu | Operating system |
| K3s | Lightweight Kubernetes distribution |
| Kubernetes | Container orchestration |
| GitHub | Source code and manifest management |
| Argo CD | GitOps continuous delivery |
| Kustomize | Environment-specific configurations |
| Docker / Containerd | Container images and runtime |
| Nginx | Initial test application |
| Prometheus | Metrics collection |
| Grafana | Monitoring dashboards |

---

## 3. Environment Strategy

This repository maintains three environment branches.

| Branch | Environment | Purpose |
|---|---|---|
| `dev` | Development | Application development and testing |
| `staging` | Staging | Pre-production validation |
| `prod` | Production | Production application deployment |

### Deployment Flow

```text
Developer
    |
    v
GitHub - dev
    |
    v
Development Testing
    |
    v
Pull Request / Approval
    |
    v
GitHub - staging
    |
    v
Staging Validation
    |
    v
Production Approval
    |
    v
GitHub - prod
    |
    v
Production Deployment
```

Production deployments will use controlled synchronization and approval.

---

## 4. Repository Directory Structure

```text
k8s-kubernetes-manifests/
│
├── README.md
├── .gitignore
│
├── apps/
│   └── nginx/
│       ├── base/
│       │   ├── deployment.yaml
│       │   ├── service.yaml
│       │   └── kustomization.yaml
│       │
│       └── overlays/
│           ├── dev/
│           │   └── kustomization.yaml
│           ├── staging/
│           │   └── kustomization.yaml
│           └── prod/
│               └── kustomization.yaml
│
├── infrastructure/
│   ├── namespaces/
│   ├── ingress/
│   ├── storage/
│   └── monitoring/
│
├── argocd/
│   ├── projects/
│   └── applications/
│
├── bootstrap/
│   └── argocd/
│
├── rbac/
│
├── network-policies/
│
└── docs/
```

---

## 5. Directory Explanation

### apps/

Contains application-specific Kubernetes manifests.

Examples:
- Deployments
- Services
- ConfigMaps
- Application configurations

### apps/nginx/base/

Contains common Nginx Kubernetes configurations.

| File | Description |
|---|---|
| deployment.yaml | Nginx deployment configuration |
| service.yaml | Nginx networking configuration |
| kustomization.yaml | Base manifest resource definition |

### apps/nginx/overlays/

Contains environment-specific configurations.

| Directory | Description |
|---|---|
| dev/ | Development configuration |
| staging/ | Staging configuration |
| prod/ | Production configuration |

Kustomize overlays allow us to reuse common manifests while customizing replicas, namespaces, images, and other settings.

### infrastructure/

Contains shared Kubernetes infrastructure configurations.

| Directory | Description |
|---|---|
| namespaces/ | Kubernetes namespace definitions |
| ingress/ | External application routing |
| storage/ | Persistent storage configurations |
| monitoring/ | Prometheus and Grafana configurations |

### argocd/

Contains Argo CD configuration.

| Directory | Description |
|---|---|
| projects/ | Argo CD project definitions |
| applications/ | Argo CD Application resources |

### bootstrap/

Contains initial Argo CD bootstrap configurations, including the App of Apps pattern.

### rbac/

Contains Kubernetes access control configurations.

Examples:
- Roles
- RoleBindings
- ServiceAccounts
- ClusterRoles

### network-policies/

Contains Kubernetes network security policies.

### docs/

Contains project documentation, installation instructions, architecture notes, and troubleshooting guides.

---

## 6. GitOps Architecture

```text
              GitHub Repository
                      |
          +-----------+-----------+
          |           |           |
         dev       staging       prod
          |           |           |
          +-----------+-----------+
                      |
                      v
                   Argo CD
                      |
              Git Repository Sync
                      |
                      v
              Standalone K3s
                      |
          +-----------+-----------+
          |           |           |
        Dev NS     Staging NS    Prod NS
          |           |           |
       App Pods    App Pods     App Pods
```

Argo CD continuously monitors the configured Git repository and compares the desired configuration with the actual Kubernetes cluster state.

When synchronization is configured, Argo CD applies the required changes.

---

## 7. Deployment Workflow

1. Developer creates or modifies Kubernetes manifests.
2. Changes are committed and pushed to the Dev branch.
3. Argo CD detects the changes.
4. Argo CD synchronizes the Dev environment.
5. Application functionality is validated.
6. Changes are promoted to Staging through a Pull Request.
7. Staging deployment is validated.
8. Approved changes are promoted to Production.
9. Argo CD synchronizes Production according to its approval and synchronization policy.

---

## 8. Useful Kubernetes Commands

### Cluster Information

```bash
kubectl get nodes -o wide
kubectl cluster-info
kubectl get namespaces
```

### Pods and Deployments

```bash
kubectl get pods -A
kubectl get deployments -A
kubectl get services -A
```

### Namespace-specific Resources

```bash
kubectl get all -n dev
kubectl get all -n staging
kubectl get all -n prod
```

### Apply Kubernetes Manifests

```bash
kubectl apply -k apps/nginx/overlays/dev
kubectl apply -k apps/nginx/overlays/staging
kubectl apply -k apps/nginx/overlays/prod
```

### Validate Kustomize Configuration

```bash
kubectl kustomize apps/nginx/overlays/dev
kubectl kustomize apps/nginx/overlays/staging
kubectl kustomize apps/nginx/overlays/prod
```

---

## 9. Argo CD Management Commands

### Check Argo CD Pods

```bash
kubectl get pods -n argocd
```

### Check Applications

```bash
kubectl get applications -n argocd
```

### Check Application Status

```bash
kubectl describe application nginx-dev -n argocd
```

### Access Argo CD UI

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open:

```text
https://localhost:8080
```

---

## 10. Security Guidelines

- Never commit Kubernetes kubeconfig files.
- Never commit passwords, private keys, or actual credentials.
- Use Kubernetes Secrets or an external secret-management solution.
- Apply least-privilege RBAC.
- Restrict access to the Production branch.
- Require Pull Request reviews for Production changes.
- Restrict Argo CD project permissions.
- Review resource changes before production synchronization.
- Use TLS for application and administrative access.

---

## 11. Implementation Roadmap

| Phase | Task | Status |
|---|---|---|
| 1 | Create GitHub repository | Completed |
| 2 | Create Dev, Staging, Prod branches | Completed |
| 3 | Create repository directory structure | In Progress |
| 4 | Create Nginx Kubernetes manifests | Pending |
| 5 | Configure Kustomize overlays | Pending |
| 6 | Create Kubernetes namespaces | Pending |
| 7 | Install standalone K3s | Pending |
| 8 | Install Argo CD | Pending |
| 9 | Connect GitHub repository to Argo CD | Pending |
| 10 | Configure environment-specific applications | Pending |
| 11 | Configure GitOps synchronization | Pending |
| 12 | Configure RBAC and network policies | Pending |
| 13 | Configure Prometheus and Grafana | Pending |

---

## 12. Learning Resources

- K3s: https://docs.k3s.io/
- Kubernetes: https://kubernetes.io/docs/
- Argo CD: https://argo-cd.readthedocs.io/
- Kustomize: https://kubectl.docs.kubernetes.io/references/kustomize/
- GitHub: https://docs.github.com/

---

## 13. Project Goal

Build a practical GitOps-based Kubernetes environment using a standalone K3s cluster, GitHub, Kustomize, and Argo CD.

The objective is to understand and implement the complete application deployment lifecycle from Git commit to Kubernetes deployment across Development, Staging, and Production environments.

**Repository:** `k8s-kubernetes-manifests`

**Maintained as a practical Kubernetes and DevOps learning project.**

