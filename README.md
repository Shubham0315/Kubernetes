# ☸️ Kubernetes: From Pods to Production, Learned by Doing

A hands-on, concept-by-concept guide to **Kubernetes (K8S)**, covering the architecture, every core workload and networking object, storage, configuration, autoscaling, security (RBAC), and extending the API with Custom Resources. It closes with a production-focused set of interview and troubleshooting scenarios.

Every topic has its own folder with working YAML manifests, a step-by-step walkthrough with screenshots, and the *why* behind each concept. The goal is that anyone reading the repo understands both **what** I built and **why** Kubernetes works the way it does.

![Kubernetes](https://img.shields.io/badge/Kubernetes-Container%20Orchestration-326CE5?logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?logo=docker&logoColor=white)
![Minikube](https://img.shields.io/badge/Minikube-Local%20Cluster-F7B93E)
![Status](https://img.shields.io/badge/Status-Actively%20Updated-brightgreen)

---

## 📑 Table of Contents

- [Why Kubernetes?](#-why-kubernetes)
- [Kubernetes Architecture](#-kubernetes-architecture)
- [Learning Path at a Glance](#-learning-path-at-a-glance)
- [Repository Structure](#-repository-structure)
- [Topics Covered](#-topics-covered)
  - [1. Cluster Setup: Minikube & KOPS](#1-cluster-setup--minikube--kops)
  - [2. Pods](#2-pods)
  - [3. Namespaces](#3-namespaces)
  - [4. Deployments & ReplicaSets](#4-deployments--replicasets)
  - [5. Services](#5-services)
  - [6. Ingress & Ingress Controllers](#6-ingress--ingress-controllers)
  - [7. ConfigMaps & Secrets](#7-configmaps--secrets)
  - [8. Storage: PV & PVC](#8-storage--persistent-volumes--claims)
  - [9. StatefulSets](#9-statefulsets)
  - [10. DaemonSets, Jobs & CronJobs](#10-daemonsets-jobs--cronjobs)
  - [11. Probes](#11-probes-liveness-readiness-startup)
  - [12. Horizontal Pod Autoscaler](#12-horizontal-pod-autoscaler-hpa)
  - [13. Vertical Pod Autoscaler](#13-vertical-pod-autoscaler-vpa)
  - [14. RBAC](#14-rbac-role-based-access-control)
  - [15. Custom Resources, CRDs & Controllers](#15-custom-resources-crds--custom-controllers)
  - [16. Monolith vs. Microservices](#16-monolith-vs-microservices)
  - [17. Interview & Troubleshooting](#17-interview--troubleshooting)
- [kubectl Cheat Sheet](#-kubectl-cheat-sheet)
- [Getting Started](#-getting-started)
- [Best Practices Highlighted](#-best-practices-highlighted)
- [Tech Stack](#-tech-stack)
- [Author](#-author)

---

## 🤔 Why Kubernetes?

Docker makes the container journey easy, but on its own it has limits that matter in production:

| Problem with Docker alone | How Kubernetes solves it |
|---------------------------|--------------------------|
| **Single host:** containers share one machine, so one greedy container can starve the others | **Multi-node cluster:** if a container fails, K8S reschedules the pod on another node |
| **No auto-healing:** a killed container stays dead until someone restarts it | **Auto-healing:** ReplicaSets and probes keep the desired number of healthy pods running |
| **No auto-scaling:** scaling is manual and per host | **Auto-scaling:** replicas are scaled manually or automatically with HPA |
| **Minimalistic:** no built-in load balancing, API gateway or enterprise features | **Enterprise-ready:** services, ingress, RBAC, storage, secrets, and extensibility |

> **In short:** Docker is a *container platform*; Kubernetes is a *container orchestration platform*.

---

## 🏗️ Kubernetes Architecture

A Kubernetes **cluster** is a group of machines split into a **control plane** (the brain) and a **data plane** of worker nodes (where apps run). Applications never run on the master.

```text
                    ┌───────────────────── CONTROL PLANE (Master) ─────────────────────┐
  kubectl  ───────► │  API Server  ◄──►  etcd (cluster state)                          │
                    │      │                                                            │
                    │      ├──► Scheduler (decides which node runs a pod)               │
                    │      ├──► Controller Manager (keeps desired = actual state)       │
                    │      └──► Cloud Controller Manager (talks to AWS / Azure / GCP)   │
                    └───────────────────────────────┬───────────────────────────────────┘
                                                    │
                    ┌──────────────── DATA PLANE (Worker Nodes) ───────────────────────┐
                    │  Kubelet            Kube-proxy              Container Runtime     │
                    │  (runs & watches    (pod IPs, networking,   (actually runs the    │
                    │   pods)              load balancing)         containers)          │
                    │                  ┌──────┐ ┌──────┐ ┌──────┐                       │
                    │                  │ Pod  │ │ Pod  │ │ Pod  │                       │
                    │                  └──────┘ └──────┘ └──────┘                       │
                    └───────────────────────────────────────────────────────────────────┘
```

**Control plane components**

| Component | Role |
|-----------|------|
| **API Server** | The front door of the cluster; every request goes through it |
| **Scheduler** | Decides which worker node a new pod should run on |
| **etcd** | Key-value store holding the entire cluster state |
| **Controller Manager** | Runs controllers (e.g. ReplicaSet) that keep actual state equal to desired state |
| **Cloud Controller Manager** | Translates K8S requests (e.g. "create a load balancer") into cloud-provider API calls; not needed on-prem |

**Worker node components**

| Component | Role |
|-----------|------|
| **Kubelet** | Creates and maintains pods on the node, and reports problems to the control plane |
| **Kube-proxy** | Provides pod networking (IPs, iptables rules) and load balancing |
| **Container runtime** | Runs the containers (containerd, CRI-O, etc.; Docker isn't mandatory) |

Components communicate over the **Container Network Interface (CNI)**, and you talk to the cluster using **`kubectl`**.

**Production vs. local clusters.** Minikube, k3s and kind are for learning and development. Production uses managed distributions (**EKS, AKS, GKE**, OpenShift, Rancher) or self-managed clusters built with tools like **KOPS**, where you own upgrades and support.

---

## 🗺️ Learning Path at a Glance

| # | Topic | Core Question It Answers |
|:-:|-------|--------------------------|
| 1 | [Cluster Setup](#1-cluster-setup--minikube--kops) | How do I get a cluster running? |
| 2 | [Pods](#2-pods) | What is the smallest thing I can deploy? |
| 3 | [Namespaces](#3-namespaces) | How do I isolate apps and teams in one cluster? |
| 4 | [Deployments & ReplicaSets](#4-deployments--replicasets) | How do I get auto-healing, scaling and zero-downtime updates? |
| 5 | [Services](#5-services) | How do users reach pods whose IPs keep changing? |
| 6 | [Ingress](#6-ingress--ingress-controllers) | How do I route traffic for hundreds of services through one IP? |
| 7 | [ConfigMaps & Secrets](#7-configmaps--secrets) | How do I keep configuration and credentials out of images? |
| 8 | [Storage](#8-storage--persistent-volumes--claims) | How does data survive a pod being deleted? |
| 9 | [StatefulSets](#9-statefulsets) | How do I run databases with stable identity? |
| 10 | [DaemonSets, Jobs, CronJobs](#10-daemonsets-jobs--cronjobs) | How do I run per-node agents and one-off or scheduled tasks? |
| 11 | [Probes](#11-probes-liveness-readiness-startup) | How does K8S know my app is healthy and ready? |
| 12 | [HPA](#12-horizontal-pod-autoscaler-hpa) | How do I scale pod count with load? |
| 13 | [VPA](#13-vertical-pod-autoscaler-vpa) | How do I right-size CPU and memory? |
| 14 | [RBAC](#14-rbac-role-based-access-control) | Who can do what in my cluster? |
| 15 | [CRDs & Controllers](#15-custom-resources-crds--custom-controllers) | How do tools like Istio and Argo CD extend Kubernetes? |

---

## 📂 Repository Structure

```text
Kubernetes/
├── PODS/                           # Pod manifests, kubectl basics
├── Namespaces/                     # Isolating resources with namespaces
├── Deployments and ReplicaSets/    # Auto-healing, scaling, rolling updates
├── Services/                       # ClusterIP / NodePort / LoadBalancer, service discovery
├── Ingress/                        # Ingress resource + NGINX controller, path & host routing
├── SVC, Ingress and Controllers/   # Service types recap, wildcard ingress, TLS strategies
├── ConfigMaps & Secrets/           # Env vars, volume mounts, secrets
├── Storage/                        # PersistentVolume and PersistentVolumeClaim
├── StatefulSets/                   # MySQL StatefulSet with headless service
├── DaemonSets/                     # DaemonSet, Job and CronJob manifests
├── DaemonSets, Jobs & CronJobs/    # Notes for the DaemonSets / Jobs / CronJobs manifests
├── Probes/                         # Liveness, readiness and startup probes
├── HPA/                            # Horizontal Pod Autoscaler
├── VPA/                            # Vertical Pod Autoscaler
├── RBAC/                           # Roles, bindings, service accounts
├── CustomResources/                # CRD, custom resources, custom controllers (Istio demo)
├── Monolithic-Microservices.md     # Architecture comparison
├── Install_K8S.txt                 # Minikube + kubectl installation on Windows
├── Interview_Scenario.txt          # Scenario-based & theory interview answers
├── InterviewShorts.md              # Quick commands
├── K8S Interview and Troubleshooting.pdf
└── README.md
```

---

## 📚 Topics Covered

### 1. Cluster Setup · Minikube & KOPS
📄 [`Install_K8S.txt`](./Install_K8S.txt) · [`README.md` (KOPS notes)](./README.md)

**Local (Minikube).** Prerequisites: 2 CPUs, 2 GB free RAM, 20 GB disk, internet and a hypervisor or container driver. Install `minikube` and `kubectl`, then:

```bash
minikube start
kubectl get nodes     # node "minikube" → Ready (acts as both control plane and worker)
```

**Production-style (KOPS).** Kubernetes Operations is a widely used tool to install and manage clusters on AWS. It needs an IAM user (EC2, S3, IAM, VPC access), an **S3 bucket** to store cluster state, and a domain configured in Route 53 for real clusters (`.k8s.local` for demos).

```bash
kops create cluster --name=demok8scluster.k8s.local --state=s3://<bucket> --zones=us-east-1a ...
kops update cluster demok8scluster.k8s.local --yes     # ⚠️ creates billable AWS resources
```

---

### 2. Pods
📁 [`PODS`](./PODS)

**What it's about:** the smallest deployable unit in Kubernetes.

- A pod is a **wrapper around one or more containers**: it captures in YAML the options you'd pass to `docker run` (`-d -p -v`)
- Containers in one pod **share networking and storage**, can talk over `localhost`, and share files
- Each pod gets its own cluster IP (provisioned via kube-proxy)
- Compare `docker run -d -p 80:80 nginx:1.14.2` with the pod spec below; a pod is just the specification of your container

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
```

**Hands-on:** `kubectl run`, `kubectl create -f pod.yml`, `get pods -o wide`, `logs`, `describe`, `exec -it`, `minikube ssh`, and creating pods in a specific namespace. The `describe` events show the full flow: *scheduler assigns node → kubelet pulls image → container starts → state saved in etcd*.

---

### 3. Namespaces
📁 [`Namespaces`](./Namespaces)

**What it's about:** logical isolation so multiple apps and teams can share one cluster without stepping on each other.

- Default namespaces: `default`, `kube-system` (system components), `kube-public`, `kube-node-lease`
- Create via CLI (`kubectl create ns <name>`) or YAML (`kind: Namespace`)
- Request flow to remember: **Container → Pod → Deployment → Service → User access**

---

### 4. Deployments & ReplicaSets
📁 [`Deployments and ReplicaSets`](./Deployments%20and%20ReplicaSets)

**What it's about:** pods alone have no healing or scaling. Deployments add them.

```text
Deployment  ──creates──►  ReplicaSet  ──creates──►  Pods (N replicas)
```

- A **ReplicaSet** is a controller that ensures the *desired* state equals the *actual* state. Delete a pod and it comes right back (**auto-healing**)
- **Deployments** add **rolling updates**: pods are replaced one by one so users see zero downtime
- Labels and selectors tie the deployment to its pods

```bash
kubectl apply -f deployment.yml
kubectl scale deployment/nginx-deployment -n nginx --replicas=5
kubectl set image deployment/nginx-deployment nginx=nginx:1.27.3 -n nginx   # rolling update
kubectl get all -A
```

> 💡 Rule of thumb: **never deploy bare pods in production. Deploy a Deployment.**

---

### 5. Services
📁 [`Services`](./Services)

**What it's about:** giving users a stable way to reach pods whose IPs change every time they restart.

**The problem:** a replacement pod gets a new IP, so anyone using the old IP loses access.
**The solution:** a Service sits in front of the pods and finds them through **labels and selectors** (service discovery) instead of IPs. It also provides **load balancing** (via kube-proxy) and **exposure** of the app.

| Type | Reachable from | Typical use |
|------|----------------|-------------|
| **ClusterIP** (default) | Inside the cluster only | Service-to-service communication |
| **NodePort** | Anyone who can reach the node IP (e.g. 30007) | Internal org / VPC access |
| **LoadBalancer** | The internet, via a cloud load balancer (cloud only) | Public apps on EKS / AKS / GKE |

```yaml
apiVersion: v1
kind: Service
metadata:
  name: python-django-app-service
spec:
  type: NodePort
  selector:
    app: sample-python-app      # must match the pod labels
  ports:
  - port: 80                    # port the service exposes
    targetPort: 80              # port the app listens on inside the pod
    nodePort: 30007
```

**Demos:** exposing a Dockerised Django app, breaking and fixing a selector to prove service discovery, observing load balancing across pod IPs, and `kubectl port-forward`. `-v=7` or `-v=9` on kubectl shows the underlying API calls.

---

### 6. Ingress & Ingress Controllers
📁 [`Ingress`](./Ingress) · 📁 [`SVC, Ingress and Controllers`](./SVC%2C%20Ingress%20and%20Controllers)

**What it's about:** the two things Services alone couldn't do.

1. **Enterprise load balancing** features (path- and host-based routing, sticky sessions, ratio-based balancing, allow/deny lists, TLS). A plain Service only does round-robin.
2. **Cost:** one `LoadBalancer` Service per app means one paid public IP per app. Ingress lets hundreds of services share **a single IP**.

**How it works:** you create an **Ingress resource** (routing rules) *and* deploy an **Ingress Controller** (the actual load balancer, such as NGINX, F5 or HAProxy) that watches those resources and updates its configuration. An Ingress without a controller does nothing.

```bash
minikube addons enable ingress                         # installs the NGINX ingress controller
kubectl apply -f ingress.yml
curl <ingress-ip> -H 'Host: foo.bar.com'               # host-based routing
curl <ingress-ip>/first -H 'Host: foo.bar.com'         # path-based routing
```

**Covered in depth:**
- Host-based and path-based routing (`/nginx` → one service, `/app` → another)
- **Wildcard ingress** (`*.example.com`) and basic-auth annotation
- Inspecting the generated `nginx.conf` inside the controller pod
- **TLS strategies:**

| Strategy | What happens | Trade-off |
|----------|--------------|-----------|
| **SSL Passthrough** | Encrypted traffic passes through the LB untouched | End-to-end encryption, but no LB inspection and the backend does all the decryption |
| **SSL Offloading** | LB decrypts and forwards plain HTTP | Fast, but the LB-to-app leg is unencrypted |
| **SSL Bridging (re-encrypt)** | LB decrypts, inspects, then re-encrypts to the backend | Secure and inspectable, but the most work for both sides |

---

### 7. ConfigMaps & Secrets
📁 [`ConfigMaps & Secrets`](./ConfigMaps%20%26%20Secrets)

**What it's about:** keeping configuration and credentials out of container images.

- **ConfigMap:** stores non-sensitive config (e.g. `db-port: "3306"`), consumed by pods in two ways:
  - **Environment variables:** simple, but changing a value means recreating the container
  - **Volume mounts:** config appears as files (e.g. under `/opt`) and **updates without a pod restart**, which is why mounts suit values that change
- **Secret:** for sensitive data (DB user/password). Created with `kubectl create secret generic ...` or YAML

```yaml
env:
- name: DB_PORT
  valueFrom:
    configMapKeyRef:
      name: test-cm
      key: db-port
```

> 🔐 **Security note:** Secret values are **base64-encoded, not encrypted**, by default (the demo decodes one with `base64 --decode`). To really protect them: enable **encryption at rest for etcd**, apply **least-privilege RBAC** (developers rarely need access to Secrets), keep them out of Git, and consider an external manager like HashiCorp Vault.

---

### 8. Storage · Persistent Volumes & Claims
📁 [`Storage`](./Storage)

**What it's about:** pod storage is ephemeral; delete the pod and the data is gone. PV and PVC decouple storage from pods.

```text
PersistentVolume (the storage)  ◄──bound──  PersistentVolumeClaim (the request)  ◄──mounted──  Pod
```

- **PV:** a piece of storage (e.g. 1 Gi from the host) with capacity, access mode, reclaim policy, storage class and host path
- **PVC:** a pod's claim on that storage; once matched, the PV shows as *Bound*
- The deployment mounts the claim into the container (e.g. NGINX `/var/www/html` → PVC), so data survives pod restarts and rescheduling

---

### 9. StatefulSets
📁 [`StatefulSets`](./StatefulSets)

**What it's about:** running stateful apps (MySQL, MongoDB) that need identity and persistent data, where Deployments are for stateless apps (Flask, Django).

- **Stable, ordered pod names** (`mysql-0`, `mysql-1`, ...); a deleted pod returns with the *same name*, unlike a Deployment's random names
- **`volumeClaimTemplates`:** each replica automatically gets its **own PVC**
- A **headless Service** (`clusterIP: None`) gives each pod a stable DNS identity without load balancing, which suits internal-only databases
- Demo: a 3-replica MySQL StatefulSet with a pre-created `devops` database

> ⚠️ Scaling down a StatefulSet doesn't delete its PVCs; remove them manually if the data is no longer needed.

---

### 10. DaemonSets, Jobs & CronJobs
📁 [`DaemonSets`](./DaemonSets) (manifests) · 📁 [`DaemonSets, Jobs & CronJobs`](./DaemonSets%2C%20Jobs%20%26%20CronJobs) (notes)

| Object | Purpose | Key points |
|--------|---------|------------|
| **DaemonSet** | Run **one pod on every node** | No `replicas` field; ideal for log collectors and monitoring agents |
| **Job** (`batch/v1`) | Run a task **to completion** once | `completions`, `parallelism`, `restartPolicy: Never`; pod ends as *Completed* |
| **CronJob** | Run a Job **on a schedule** | Cron syntax `* * * * *`; the demo backs up a folder every minute using volume mounts |

Cron cheat sheet: `*/2 * * * *` is every 2 minutes, and `*/2 */2 * * *` is every 2nd minute of every 2nd hour. The notes also walk through the **pod lifecycle**: *ContainerCreating → Running → Terminating → Completed*.

---

### 11. Probes (Liveness, Readiness, Startup)
📁 [`Probes`](./Probes)

**What it's about:** letting Kubernetes check the *health* of the app, not just whether the container process exists.

| Probe | Question it answers |
|-------|---------------------|
| **Liveness** | Is the app alive? If not, restart it |
| **Readiness** | Is the app ready to receive traffic? If not, hold traffic back |
| **Startup** | Has a slow-starting app finished booting? |

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 80
  initialDelaySeconds: 5     # wait before the first probe
  periodSeconds: 10          # how often to probe
  failureThreshold: 3        # failures before the container is considered failed
```

Verify with `kubectl describe pod <name>`.

---

### 12. Horizontal Pod Autoscaler (HPA)
📁 [`HPA`](./HPA)

**What it's about:** automatically adding or removing **pods** as load changes. It requires the **metrics-server**.

- Demo target: scale an NGINX deployment between **1 and 10 replicas**, holding **average CPU at 50%**
- Load is simulated with Apache Bench or a stress tool; watch with `kubectl get hpa`
- Can be extended with custom or external metrics (e.g. via Prometheus)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: nginx-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
```

---

### 13. Vertical Pod Autoscaler (VPA)
📁 [`VPA`](./VPA)

**What it's about:** automatically right-sizing a pod's **CPU and memory requests/limits**, where HPA changes the *number* of pods.

- Best for workloads that can't scale horizontally or need fine-tuned resources
- `updateMode`: **Auto** (adjust and restart pods), **Initial** (apply only at creation), **Off** (recommend only)
- Can complement HPA for a fuller autoscaling strategy

---

### 14. RBAC (Role-Based Access Control)
📁 [`RBAC`](./RBAC)

**What it's about:** controlling **who can do what, on which resources, in which namespaces**.

| Object | Scope | Purpose |
|--------|-------|---------|
| **Role** | Namespace | Defines permissions (verbs on resources) |
| **ClusterRole** | Cluster-wide | Same, across all namespaces or for cluster-level resources |
| **RoleBinding** | Namespace | Grants a Role to a user, group or service account |
| **ClusterRoleBinding** | Cluster-wide | Grants a ClusterRole cluster-wide |
| **ServiceAccount** | Namespace | Identity for processes running in pods |

- Verbs: read (`get`, `list`, `watch`), write (`create`, `update`, `patch`, `delete`), special (`exec`, `impersonate`, `bind`, `escalate`)
- Users are **not** managed by Kubernetes; identity is delegated to providers (IAM on EKS, OAuth, Keycloak, etc.), while service accounts live inside the cluster
- Flow: **create ServiceAccount → create Role → bind them with a RoleBinding**

| Use case | Objects |
|----------|---------|
| An app reads pods in one namespace | Role + RoleBinding |
| An admin monitors all nodes | ClusterRole + ClusterRoleBinding |
| A CI/CD job deploys to prod | Role / ClusterRole scoped to deployments and pods |

---

### 15. Custom Resources, CRDs & Custom Controllers
📁 [`CustomResources`](./CustomResources)

**What it's about:** how Kubernetes is **extended** without changing its core, the pattern behind Istio, Argo CD, Keycloak and many other tools.

| Piece | Role |
|-------|------|
| **CRD** (Custom Resource Definition) | Registers a *new API type* and validates what users may submit |
| **CR** (Custom Resource) | An instance of that type (e.g. Istio's `VirtualService`) |
| **Custom Controller** | Watches CRs and acts on them. Without one, nothing happens |

- DevOps engineers deploy the CRD and controller; users (or DevOps) create CRs
- Controllers are commonly written in **Go** with `client-go` and `controller-runtime` (Python and Java also work); see `kubernetes/sample-controller` on GitHub
- Demo: installing Istio with Helm and observing the CRDs it registers

---

### 16. Monolith vs. Microservices
📄 [`Monolithic-Microservices.md`](./Monolithic-Microservices.md)

| | Monolith | Microservices |
|---|----------|---------------|
| **Structure** | One unified, tightly coupled codebase | Small, independent services talking over the network |
| **Deployment** | Everything deployed together | Each service deployed independently |
| **Scaling** | Scale the whole system | Scale individual services |
| **Pros** | Simple, easy communication | Scalable, flexible, faster releases |
| **Cons** | Hard to scale and change, risky deploys | Operational complexity, latency, data consistency |
| **Best for** | Small teams, simple apps | Large, complex, fast-moving systems |

This is the "why" behind Kubernetes: it's the platform that makes running many small services practical.

---

### 17. Interview & Troubleshooting
📄 [`Interview_Scenario.txt`](./Interview_Scenario.txt) · 📄 [`InterviewShorts.md`](./InterviewShorts.md) · 📄 [`K8S Interview and Troubleshooting.pdf`](./K8S%20Interview%20and%20Troubleshooting.pdf)

**Scenario-based**
- Achieving **high availability** (Deployments/StatefulSets, Services, probes, multi-zone nodes, HPA)
- **Zero-downtime deployments** (rolling updates, `maxSurge` / `maxUnavailable`, readiness probes)
- **Resource optimisation** (requests/limits, HPA, VPA, Prometheus + Grafana)
- **Multi-cloud cluster management** (Rancher, Anthos, OpenShift, Terraform, GitOps)
- **Securing sensitive data** (RBAC, Secrets, etcd encryption, Vault)
- **Backups and disaster recovery** (Velero, scheduled backups, restore tests)
- **Diagnosing performance issues** (`kubectl top`, metrics, logs)
- **Migrating a monolith to microservices**
- **Blue/green deployments** (switch the Service selector between two deployments)

**Theory & troubleshooting**
- Ingress vs. LoadBalancer, the Kubernetes networking model, headless services, `port` vs. `targetPort`
- RBAC and service accounts, `ClusterRoleBinding` use cases, kubeconfig, etcd
- Pod lifecycle, init containers, `volumeClaimTemplates`, multi-cluster setups
- Debugging **Pending** pods, **CrashLoopBackOff / OOMKilled** restarts, services with **no endpoints**, apps **unreachable from outside**, **volume write failures**, node CPU pressure, cross-namespace DB access, and TLS certificate management (cert-manager)

---

## ⌨️ kubectl Cheat Sheet

| Command | Purpose |
|---------|---------|
| `kubectl get nodes` | Check the cluster is up |
| `kubectl get pods -o wide` / `-A` / `-n <ns>` | List pods (with IPs / all namespaces / one namespace) |
| `kubectl get all -n <ns>` | List all common resources in a namespace |
| `kubectl apply -f file.yml` | Create or update resources declaratively |
| `kubectl create -f file.yml` | Create resources from a manifest |
| `kubectl describe pod <name>` | Detailed state and events (first stop for debugging) |
| `kubectl logs <pod>` | View container logs |
| `kubectl exec -it <pod> -- bash` | Open a shell inside a pod |
| `kubectl delete pod <name>` | Delete a pod |
| `kubectl scale deployment/<name> --replicas=5` | Scale manually |
| `kubectl set image deployment/<name> <container>=<image>:<tag>` | Trigger a rolling update |
| `kubectl rollout status / undo deployment/<name>` | Track or roll back a rollout |
| `kubectl port-forward svc/<name> 80:80` | Reach a service from your machine |
| `kubectl edit svc <name>` | Edit a live resource |
| `kubectl get hpa` / `kubectl top pods` / `kubectl top nodes` | Autoscaler status and resource usage |
| `kubectl get events` | Cluster events (great for Pending pods) |
| `kubectl get pods -v=7` | Show the API calls kubectl makes |
| `minikube start / status / ssh` | Manage the local cluster |

---

## 🚀 Getting Started

**Prerequisites**
- [Docker](https://docs.docker.com/get-docker/) or a hypervisor
- [Minikube](https://minikube.sigs.k8s.io/docs/start/) (or kind / k3s)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

```bash
# 1. Clone the repo
git clone https://github.com/Shubham0315/Kubernetes.git
cd Kubernetes

# 2. Start a local cluster
minikube start

# 3. Try any topic, e.g. Deployments
kubectl create namespace nginx
kubectl apply -f "Deployments and ReplicaSets/deployment.yml"
kubectl get all -n nginx

# 4. Clean up
kubectl delete -f "Deployments and ReplicaSets/deployment.yml"
minikube stop
```

> ⚠️ **Heads up:** image names, namespaces, domains (`foo.bar.com`) and IPs in the examples come from my local setup. Adjust them for yours. Cloud demos (KOPS, LoadBalancer services) create **billable** resources, so always clean up.

---

## ✅ Best Practices Highlighted

- **Deploy Deployments, not bare Pods**, to get auto-healing, scaling and rolling updates
- **Match labels and selectors carefully**; a one-character mismatch silently breaks a Service
- **Use Ingress** instead of one LoadBalancer per service to cut cost and gain routing features
- **Add readiness and liveness probes** so traffic only reaches healthy pods
- **Set resource requests and limits**, and use HPA and VPA to right-size workloads
- **Keep config out of images** with ConfigMaps; mount as volumes when values change at runtime
- **Treat Secrets seriously:** least-privilege RBAC, etcd encryption at rest, never commit them to Git
- **Use StatefulSets + PVCs** for databases, and Deployments for stateless apps
- **Isolate with namespaces** and control access with RBAC
- **Don't use Minikube in production**; use a managed or properly operated cluster
- **Back up** cluster state and volumes (e.g. Velero) and test the restores

---

## 🛠️ Tech Stack

`Kubernetes` · `Docker` · `Minikube` · `kubectl` · `KOPS` · `AWS (EC2, S3, EKS)` · `NGINX Ingress Controller` · `Helm` · `Istio (CRD demo)` · `Python / Django (demo app)` · `MySQL`

---

## 👤 Author

**Shubham**
📌 GitHub: [@Shubham0315](https://github.com/Shubham0315)

If this repo helped you, consider giving it a ⭐. Feedback and suggestions are always welcome!
