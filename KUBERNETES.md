# ⎈ Kubernetes — Complete Step-by-Step Roadmap

> A structured, beginner-friendly guide to learning Kubernetes from scratch — covering core concepts, workloads, storage, kubectl, DevOps tooling, and real-world practices.

---

## 🗺️ Learning Path

```
Start → Basics → Setup → Deploy → Advanced → Real World
```

> ⚠️ Don't learn Kubernetes randomly. Most beginners jump directly into pods, deployments, and services — but without the basics, it becomes confusing. Follow this step-by-step path instead.

---

## 📚 Table of Contents

1. [Step 1 — Kubernetes Basics](#step-1--kubernetes-basics)
2. [Step 2 — Setup Kubernetes](#step-2--setup-kubernetes)
3. [Step 3 — Core Kubernetes Concepts](#step-3--core-kubernetes-concepts)
4. [Step 4 — Workloads in Kubernetes](#step-4--workloads-in-kubernetes)
5. [Step 5 — Advanced Kubernetes Topics](#step-5--advanced-kubernetes-topics)
6. [Step 6 — Interacting with the Cluster (kubectl)](#step-6--interacting-with-the-cluster-kubectl)
7. [Step 7 — Persistent Storage in Kubernetes](#step-7--persistent-storage-in-kubernetes)
8. [Step 8 — Real DevOps Tools with Kubernetes](#step-8--real-devops-tools-with-kubernetes)
9. [Step 9 — Wrap Up & What's Next](#step-9--wrap-up--whats-next)

---

## Step 1 — Kubernetes Basics

Before diving in, understand **what Kubernetes is** and **why it exists**:

- Kubernetes (K8s) is an open-source **container orchestration platform**
- It automates deployment, scaling, and management of containerized applications
- Originally developed by Google, now maintained by the CNCF

**Key things to learn first:**
- What are containers and Docker?
- What problems does Kubernetes solve?
- Architecture overview: Master Node, Worker Nodes, API Server, etcd, Scheduler, Controller

---

## Step 2 — Setup Kubernetes

Get a local Kubernetes environment running before going further.

**Popular options for local setup:**

| Tool | Description |
|---|---|
| **Minikube** | Runs a single-node K8s cluster locally |
| **Kind** | Kubernetes in Docker — lightweight and fast |
| **K3s** | Lightweight Kubernetes for edge/local use |
| **Docker Desktop** | Built-in Kubernetes support on Mac/Windows |

**Cloud options:**

| Provider | Service |
|---|---|
| AWS | EKS (Elastic Kubernetes Service) |
| Google Cloud | GKE (Google Kubernetes Engine) |
| Azure | AKS (Azure Kubernetes Service) |

---

## Step 3 — Core Kubernetes Concepts

> Now let's understand the core building blocks you'll use **every day** in Kubernetes.

### 1. Pods

- Pod is the **smallest deployable unit** in Kubernetes
- It can contain one or more containers that share storage & network
- Think of it as a **wrapper around containers**

```
[ Container A | Container B ]  ←— Pod
```

### 2. Deployments

- Deployment helps you **manage Pods and ReplicaSets**
- Ensures the **desired number of Pods** are always running
- Supports **updates, rollbacks, and scaling**

```
Deployment → [ ReplicaSet ] → [ Pod | Pod | Pod ]
```

### 3. Services

- Service provides a **stable IP and DNS name** to access Pods
- Helps in **load balancing traffic** across Pods
- Types: `ClusterIP`, `NodePort`, `LoadBalancer`

```
Service → Pod
       → Pod
       → Pod
```

> 💡 **Remember:** Pods *run* your containers, Deployments *manage* them, Services *expose* them. These 3 are the heart of Kubernetes ❤️

---

## Step 4 — Workloads in Kubernetes

> Now let's learn how to **run and manage applications** in Kubernetes.

### 1. Deployments

- Most common way to run applications
- Manages **ReplicaSets and Pods**
- Supports **updates and rollbacks**

```
Deployment → ReplicaSet → Pods
```

### 2. ReplicaSets

- Ensures the **desired number of Pods** are running
- If a Pod **fails**, it creates a new one automatically
- Maintains stability

```
Desired Replicas: 3  →  ✅ ✅ ✅

Pod failed  →  ✅ ✅ ❌  →  New Pod created  →  ✅ ✅ ✅
```

### 3. DaemonSets

- Runs a Pod on **all (or selected) nodes**
- Useful for **monitoring, logging, and agents**

```
All Nodes:   Node 1    Node 2    Node 3
              ↓         ↓         ↓
DaemonSet:  [Pod]     [Pod]     [Pod]
```

### 4. StatefulSets

- For **stateful applications** (like databases)
- Provides **stable network identity** and **persistent storage**
- Features:
  - ✅ Stable Pod identity
  - ✅ Ordered deployment
  - ✅ Persistent storage

> 💡 **Tip:** Start with Deployments. Others will make more sense then!

---

## Step 5 — Advanced Kubernetes Topics

> Once you are comfortable with the basics, explore these **advanced concepts**.

### 1. Namespaces

- Used to **divide cluster resources virtually**
- Example: `dev`, `prod` namespaces in the same cluster

**Why?** For isolation and better resource management.

### 2. ConfigMaps & Secrets

- **ConfigMaps**: Store configuration data (non-sensitive)
- **Secrets**: Store sensitive information (passwords, tokens, keys)

**Why?** To keep config separate from container images.

### 3. Volumes & Storage

- Manage **data storage for containers**
- Ensures data persists beyond a container's lifecycle

**Why?** To persist data even if pods restart or die.

### 4. Ingress

- Manages **external access to services** (HTTP/HTTPS)
- Routes traffic based on host/path rules

```
www.app.com  →  Ingress Controller  →  Service  →  Pods
```

**Why?** To route traffic to correct services easily.

### 5. Resource Limits & Requests

- Define how much **CPU and memory** a container can use
- `requests`: minimum resources guaranteed
- `limits`: maximum resources allowed

**Why?** To avoid resource starvation and crashes.

### 6. Helm (Package Manager)

- The **package manager** for Kubernetes
- Package, manage, and deploy Kubernetes applications easily

```
Chart  →  helm install / upgrade  →  Kubernetes Cluster
```

**Why?** To reuse, share, and manage complex apps.

> 💡 These topics make your Kubernetes journey more powerful and **production-ready**!

---

## Step 6 — Interacting with the Cluster (kubectl)

> Learn how to communicate with your cluster using **kubectl**.

### What is kubectl?

`kubectl` is the **command line tool** to interact with the Kubernetes API server.

```
kubectl  ←→  Kubernetes API Server  ←→  Cluster
```

### Basic Commands

| Command | Description |
|---|---|
| `kubectl get pods` | List all pods |
| `kubectl get nodes` | List all nodes |
| `kubectl get all` | List all resources |
| `kubectl describe <resource>` | Details of a resource |
| `kubectl logs <pod-name>` | View logs |
| `kubectl exec -it <pod> -- /bin/bash` | Access pod shell |

### Contexts & Config

- Kubernetes config is stored in `~/.kube/config`
- Contexts help you **switch between multiple clusters**

| Command | Description |
|---|---|
| `kubectl config get-contexts` | List all contexts |
| `kubectl config use-context <name>` | Switch context |

> 💡 **Tips:**
> - Use `Tab` for auto-complete
> - Use `--help` to see more options
> - Practice these daily — they'll become natural!

> ❤️ `kubectl` is your remote control for Kubernetes. You can't manage what you can't access.

---

## Step 7 — Persistent Storage in Kubernetes

> By default, data in pods is **ephemeral** (lost when the pod is deleted). **Persistent Storage** solves this problem.

### Key Concepts

| Concept | Description |
|---|---|
| **PersistentVolume (PV)** | A piece of storage in the cluster |
| **PersistentVolumeClaim (PVC)** | A request for storage by a user |
| **StorageClass** | Defines how storage is provisioned (SSD, HDD, cloud disk) |

**How it works:**
```
User  →  PVC  →  PV  →  Storage (Actual Disk)

User creates PVC  →  PVC binds to matching PV  →  PV provides storage
```

### Types of Volumes

| Type | Description |
|---|---|
| `emptyDir` | Temporary storage that exists as long as the pod lives |
| `hostPath` | Mounts a file or directory from the node's filesystem |
| `PersistentVolume` | Cluster storage that outlives pods |
| `PVC` | Claim for persistent storage |
| `StorageClass` | Defines the type of storage to provision |

**Real-world Example:**
> A MySQL pod needs data to survive restarts. We create a PVC which binds to a PV backed by a cloud disk.
```
MySQL Pod  ↔  PVC  ↔  PV  ↔  Cloud Disk
```

### Best Practices

- ✅ Use PVCs instead of directly using PVs
- ✅ Use appropriate StorageClass for your workload
- ✅ Enable backups for important data
- ✅ Always test data recovery

**Where Persistent Storage is used:** Databases, Kafka, Elasticsearch, File Storage, and many more.

> ⭐ **Remember:** Choose the right storage for the right workload!

---

## Step 8 — Real DevOps Tools with Kubernetes

> Kubernetes becomes even more powerful when used with the right **DevOps tools**. These tools help you automate, deploy, manage, and observe your apps.

### 1. Helm

- The **package manager** for Kubernetes
- Helps you define, install, and upgrade even the most complex apps

```
Chart  →  Helm Install / Upgrade  →  Kubernetes Cluster
```

**Why important?** Easy to manage and reuse configurations.

### 2. CI/CD with Jenkins

- **Automate** build, test, and deploy of your applications
- Push code → Jenkins → Build → Test → Deploy to Kubernetes

```
Git Repo  →  Jenkins  →  Build & Test  →  Deploy to Kubernetes
```

**Why important?** Reduces manual work and speeds up delivery.

### 3. GitOps with Argo CD

- **Declarative, Git-based** continuous delivery
- Argo CD keeps your cluster in sync with your Git repo

```
Git Repo (Desired State)  →  Argo CD  →  Kubernetes (Actual State)
```

**Why important?** Audit-friendly, versioned, and easy rollbacks.

### 4. Monitoring & Observability

- Tools: **Prometheus** (metrics) + **Grafana** (dashboards)
- Monitor your cluster, applications, and infrastructure
- Collect metrics, create dashboards, and get alerts

```
Prometheus (Metrics)  →  Grafana (Dashboards)  →  Alerts (Notifications)
```

**Why important?** Know what's happening in your cluster, 24/7.

**Complete DevOps Workflow:**
```
Code → Build → Package → Deploy → Monitor → Improve
```
> Automate. Observe. Iterate. Repeat!

---

## Step 9 — Wrap Up & What's Next

> You've just learned Kubernetes step-by-step! 🎉
> But remember, **learning is just the beginning. Practice is what makes you a PRO!**

```
Consistency + Practice = Mastery ✅
```

### What to Do Next?

| Step | Action | Description |
|---|---|---|
| 1 | **Practice** | Hands-on is the key. Build, break, and fix things. |
| 2 | **Build Projects** | Work on real-world projects to strengthen your skills. |
| 3 | **Deploy** | Deploy your apps on Kubernetes (Minikube, AWS EKS, etc.). |
| 4 | **Keep Learning** | Explore advanced topics and stay curious! |
| 5 | **Join Community** | Engage, ask questions, share knowledge, and grow together. |

### Recommended Next Topics

- 🔒 Security in Kubernetes
- 🌐 Networking (CNI, Ingress)
- 💾 Advanced Storage & Backup
- ⚙️ Operators & CRDs
- ☁️ Serverless on Kubernetes
- ...and much more!

### Remember

- ✅ Start small, think big
- ✅ Break problems into small parts
- ✅ Never stop learning
- ✅ Mistakes are proof that you're trying! 💪

---

## 📋 kubectl Quick Reference

```bash
# Cluster Info
kubectl cluster-info
kubectl get nodes

# Pods
kubectl get pods
kubectl get pods -n <namespace>
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl exec -it <pod-name> -- /bin/bash
kubectl delete pod <pod-name>

# Deployments
kubectl get deployments
kubectl apply -f deployment.yaml
kubectl rollout status deployment/<name>
kubectl rollout undo deployment/<name>
kubectl scale deployment <name> --replicas=3

# Services
kubectl get services
kubectl expose deployment <name> --port=80 --type=LoadBalancer

# Namespaces
kubectl get namespaces
kubectl create namespace <name>
kubectl get pods -n <namespace>

# Config & Context
kubectl config get-contexts
kubectl config use-context <name>

# Helpful flags
kubectl get pods --all-namespaces
kubectl get all
kubectl get pods -o wide
```

---

> 🚀 **Keep Learning. Keep Growing. Keep Deploying!**
>
> *Credits: Infographics by [devopsvibez](https://devopsvibez.com) — compiled into README format for educational use.*
