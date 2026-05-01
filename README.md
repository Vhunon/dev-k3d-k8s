# k3d + Rancher Local Lab (Windows) — Reproducible Setup

This repository documents and automates a local Kubernetes + Rancher lab using Docker Desktop and k3d on Windows.

It captures the architecture, installation steps, and repeatable scripts so the environment can be recreated from scratch.

---

# 1. Architecture Overview

Your local stack:

```
Windows Host
└── Docker Desktop
    └── k3d (Kubernetes clusters in Docker)
        └── K3s Kubernetes Cluster
            ├── Control Plane Node
            ├── Worker Nodes
            ├── Load Balancer (Ingress)
            ├── cert-manager
            └── Rancher (management UI)
```

## Key Concepts

* Kubernetes runs inside Docker containers (k3d)
* Rancher runs *inside Kubernetes* as an application
* cert-manager manages internal TLS certificates
* Ingress exposes HTTP/HTTPS services to Windows host

---

# 2. Components

## Core Tools

* Docker Desktop
* k3d (K3s in Docker)
* kubectl
* Helm

## Kubernetes Add-ons

* cert-manager (TLS automation)
* Rancher (cluster management UI)

---

# 3. Prerequisites

Install:

```powershell
winget install Docker.DockerDesktop
winget install Kubernetes.kubectl
winget install Helm.Helm
winget install k3d.k3d
```

Enable in Docker Desktop:

* Kubernetes (optional if using k3d only)

---

# 4. Cluster Creation Script

## create-cluster.ps1

```powershell
# Delete if exists
k3d cluster delete rancher-lab

# Create cluster with exposed ingress ports
k3d cluster create rancher-lab `
  --agents 2 `
  -p "80:80@loadbalancer" `
  -p "443:443@loadbalancer"
```

---

# 5. Install cert-manager

## install-cert-manager.ps1

```powershell
kubectl create namespace cert-manager

helm repo add jetstack https://charts.jetstack.io
helm repo update

helm install cert-manager jetstack/cert-manager `
  --namespace cert-manager `
  --set crds.enabled=true
```

Check:

```powershell
kubectl get pods -n cert-manager
```

---

# 6. Install Rancher

## install-rancher.ps1

```powershell
kubectl create namespace cattle-system

helm repo add rancher-latest https://releases.rancher.com/server-charts/latest
helm repo update

helm install rancher rancher-latest/rancher `
  --namespace cattle-system `
  --set hostname=rancher.localhost `
  --set bootstrapPassword=admin
```

Check:

```powershell
kubectl get pods -n cattle-system
```

---

# 7. Access Rancher

Open in browser:

```
https://rancher.localhost
```

or fallback:

```
https://localhost
```

Login:

```
Username: admin
Password: admin (or bootstrap password if overridden)
```

Then change password.

---

# 8. Troubleshooting

## Rancher not accessible

Check Docker port mapping:

```powershell
docker ps
```

Must include:

```
0.0.0.0:80->80/tcp
0.0.0.0:443->443/tcp
```

If missing → recreate cluster with `-p 80` and `-p 443`.

---

## cert-manager issues

```powershell
kubectl get pods -n cert-manager
kubectl describe pod <pod>
```

---

## Rancher stuck in ContainerCreating

Check:

```powershell
kubectl describe pod -n cattle-system <pod>
kubectl get events -A
```

Common cause: insufficient Docker memory (recommend 8GB+).

---

# 9. Rebuild Everything (Clean Reset)

```powershell
k3d cluster delete rancher-lab

k3d cluster create rancher-lab `
  --agents 2 `
  -p "80:80@loadbalancer" `
  -p "443:443@loadbalancer"
```

Then reinstall cert-manager and Rancher.

---

# 10. Mental Model

```
Rancher = Kubernetes management UI
Kubernetes = container orchestration layer
k3d = Kubernetes running inside Docker
Docker Desktop = runtime foundation
Windows = host OS
```

---

# 11. Next Steps (Learning Path)

1. Deploy a sample app (nginx)
2. Expose via Ingress
3. Scale replicas
4. Use Helm charts
5. Add second cluster to Rancher
6. Explore RBAC + Projects

---

# 12. Goal of this Repo

This repo is designed so that:

> You can delete everything and rebuild the entire Rancher lab in <30 minutes

---
