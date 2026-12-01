# AWS DevOps End-to-End CI/CD

End-to-end DevOps implementation using **AWS, Jenkins, Docker, Kubernetes (EKS) and Argo CD**, following a **GitOps** workflow with separate source and deployment repositories.

![AWS](https://img.shields.io/badge/AWS-EKS-orange)
![Jenkins](https://img.shields.io/badge/CI-Jenkins-red)
![Docker](https://img.shields.io/badge/Container-Docker-blue)
![ArgoCD](https://img.shields.io/badge/CD-Argo%20CD-green)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326ce5)

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Tech Stack](#tech-stack)
4. [Prerequisites](#prerequisites)
5. [Infrastructure Setup (AWS)](#infrastructure-setup-aws)
6. [CI Pipeline (Jenkins)](#ci-pipeline-jenkins)
7. [CD with Argo CD (GitOps)](#cd-with-argo-cd-gitops)
8. [Deploying a Microservice](#deploying-a-microservice)
9. [Verification](#verification)
10. [Troubleshooting](#troubleshooting)
11. [Cleanup](#cleanup)
12. [Key Learnings](#key-learnings)
13. [Author](#author)

---

## Overview

This repository demonstrates a complete CI/CD pipeline for building, containerizing and deploying microservices to an Amazon EKS cluster.

- **CI:** Jenkins builds the code, creates Docker images on every commit and pushes them to a container registry (Docker Hub / Amazon ECR).
- **GitOps:** The pipeline updates the image tag in a separate deployment repository.
- **CD:** Argo CD watches the deployment repository and automatically syncs changes to the EKS cluster.

---

## Architecture

```
Developer ──push──▶ GitHub (Source Repo)
                         │ webhook
                         ▼
                  Jenkins Pipeline
        (Checkout → Build → Test → Docker Build → Push)
                         │
                         ▼
              Container Registry (ECR / Docker Hub)
                         │
          Jenkins updates image tag in Deployment Repo
                         │
                         ▼
              GitHub (Deployment / Manifests Repo)
                         │ watched by
                         ▼
                      Argo CD
                         │ auto-sync
                         ▼
                Amazon EKS Cluster
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
  Microservice 1  Microservice 2  Microservice 3
```

> Replace this block with your final architecture diagram image, e.g. `![Architecture](docs/architecture.png)`.

---

## Tech Stack

| Category | Tools |
|---|---|
| Cloud | AWS (EC2, EKS, VPC, IAM, ECR, S3) |
| CI | Jenkins |
| Containerization | Docker, Docker Compose |
| Orchestration | Kubernetes (Amazon EKS, Auto Mode) |
| GitOps / CD | Argo CD |
| Package Manager | Helm (used to install Argo CD) |
| Source Control | Git, GitHub |
| Backend | Spring Boot (Java), MySQL |
| Frontend | HTML/JS served via nginx |
| Web Server | nginx |

---
## Prerequisites

- AWS account with IAM permissions for EC2, EKS, ECR and VPC
- AWS CLI configured (`aws configure`)
- `kubectl`, `eksctl`, `helm`, `docker`, `git` installed
- Jenkins server (EC2) with Docker and required plugins (Git, Pipeline, Docker Pipeline)
- Docker Hub or ECR credentials stored in Jenkins
- GitHub personal access token (for Jenkins to update the deployment repo)

---

## Infrastructure Setup (AWS)

### 1. Launch EC2 for Jenkins / tooling
```bash
# Install Docker, Java, Jenkins, kubectl, eksctl, helm on the instance
sudo apt update && sudo apt install -y docker.io openjdk-17-jdk git
```

### 2. Create the EKS cluster
```bash
eksctl create cluster --name <cluster-name> --region ap-south-1 --auto-mode
```

### 3. Connect kubectl to the cluster
```bash
aws eks update-kubeconfig --name <cluster-name> --region ap-south-1
kubectl get nodes
```

---

## CI Pipeline (Jenkins)

Each microservice has a `Jenkinsfile` with these stages:

| Stage | Action |
|---|---|
| Checkout | Pull source code from GitHub |
| Build | Compile / package the application (e.g. `mvn clean package`) |
| Test | Run unit tests |
| Docker Build | `docker build -t <registry>/<image>:<build-number> .` |
| Docker Push | Push image to registry |
| Update Manifest | Update image tag in the deployment repo and push |

Configure a GitHub webhook to trigger the pipeline on every commit.

---

## CD with Argo CD (GitOps)

### Install Argo CD with Helm
```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argocd argo/argo-cd -n argocd --create-namespace
```

### Access the UI
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
# Initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

### Example Argo CD Application
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: <app-name>
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/Naziya-2910/<deployment-repo>.git
    targetRevision: main
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: <app-namespace>
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

---

## Deploying a Microservice

```bash
# Apply the Argo CD application definition
kubectl apply -f argocd/<app-name>.yaml

# Watch the sync
kubectl get applications -n argocd
kubectl get pods -n <app-namespace>
```

Repeat for each microservice.

---

## Verification

```bash
kubectl get pods -A
kubectl get svc -A
kubectl get ingress -A
```

Open the Argo CD UI and confirm every application shows **Healthy** and **Synced**.

---

## Troubleshooting

| Issue | Fix |
|---|---|
| Pod in `ImagePullBackOff` | Check image name/tag and registry credentials |
| Pod in `CrashLoopBackOff` | Run `kubectl logs <pod>`; verify DB host and env variables |
| Argo CD `OutOfSync` | Check the repo path/branch and click **Sync** |
| LoadBalancer stuck in `Pending` | Verify subnet tags and IAM permissions for the load balancer |
| Backend cannot reach database | Verify service name, port and credentials in Secrets / ConfigMap |

---

## Cleanup

```bash
kubectl delete -f argocd/
helm uninstall argocd -n argocd
eksctl delete cluster --name <cluster-name> --region ap-south-1
```

> Always delete the cluster and EC2 instances after practice to avoid AWS charges.

---

## Key Learnings

- Designing CI/CD pipelines with Jenkins and Docker
- Implementing GitOps with separate source and deployment repositories
- Deploying and managing workloads on Amazon EKS
- Automating deployments and self-healing with Argo CD
- Troubleshooting Kubernetes and pipeline issues

---

## Author

**Naziya Unnisa Begum**
GitHub: [Naziya-2910](https://github.com/Naziya-2910)
