# Kubernetes Storage Demo with NGINX

## 📖 Project Overview

This project demonstrates Kubernetes storage concepts using an NGINX static website running on Minikube.

The project covers:

- Kubernetes Deployment
- Kubernetes Service (NodePort)
- hostPath Volume
- Persistent Volume (PV)
- Persistent Volume Claim (PVC)
- Static Provisioning
- Live HTML Updates
- Data Persistence after Pod Recreation

---

## 📂 Project Structure

```
k8s-volume-demo/
│
├── deployment.yaml
├── service.yaml
├── pv.yaml
├── pvc.yaml
├── deployment-pvc.yaml
├── service-pvc.yaml
├── html/
│   └── index.html
└── README.md
```

---

# Architecture

## hostPath Volume

```
Node (/data/html)
        │
        ▼
hostPath Volume
        │
        ▼
NGINX Deployment
        │
        ▼
NodePort Service
        │
        ▼
Browser
```

---

## Persistent Volume

```
Node (/data/html)
        │
        ▼
Persistent Volume (PV)
        │
        ▼
Persistent Volume Claim (PVC)
        │
        ▼
NGINX Deployment
        │
        ▼
NodePort Service
        │
        ▼
Browser
```

---

# Files Description

## deployment.yaml

Creates an NGINX Deployment using **hostPath**.

---

## service.yaml

Exposes the Deployment using a **NodePort Service**.

---

## pv.yaml

Creates a **Persistent Volume** named `website-pv`.

- Capacity: 1Gi
- Access Mode: ReadWriteOnce
- Reclaim Policy: Retain
- Storage Class: manual

---

## pvc.yaml

Creates a **Persistent Volume Claim** named `website-pvc`.

Requests:

- 500Mi Storage
- ReadWriteOnce

---

## deployment-pvc.yaml

Creates an NGINX Deployment using the Persistent Volume Claim.

The PVC is mounted to:

```
/usr/share/nginx/html
```

---

## service-pvc.yaml

Exposes the PVC-based Deployment using NodePort.

---

## html/index.html

Static webpage served by NGINX.

---

# Commands

## Deploy hostPath Version

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

---

## Deploy Persistent Volume Version

```bash
kubectl apply -f pv.yaml
kubectl apply -f pvc.yaml
kubectl apply -f deployment-pvc.yaml
kubectl apply -f service-pvc.yaml
```

---

## Verify Resources

```bash
kubectl get pv

kubectl get pvc

kubectl get pods

kubectl get svc
```

---

## Access Website

```bash
minikube service nginx-pvc-service
```

---

# Learning Outcomes

Through this project I learned:

- Kubernetes Deployments
- Kubernetes Services
- hostPath Volumes
- Persistent Volumes (PV)
- Persistent Volume Claims (PVC)
- Static Provisioning
- Volume Mounting
- Data Persistence
- NGINX Static Website Deployment
- Minikube

---

# Difference Between hostPath and PV/PVC

| hostPath | Persistent Volume |
|----------|-------------------|
| Direct node directory mount | Kubernetes managed storage |
| Similar to Docker Bind Mount | Production-ready storage abstraction |
| Node dependent | Storage abstraction using PVC |
| Best for development | Recommended for production |

---

# Author

**Aman Kumawat**

DevOps | Docker | Kubernetes | Azure | Jenkins | Linux
