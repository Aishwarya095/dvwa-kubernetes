# Kubernetes & DVWA Lab Architecture

## 1. High-Level Architecture Diagram

```mermaid
flowchart TB
    Browser["Ubuntu Browser (Firefox)<br/>http://192.168.49.2:30080"]
    subgraph Host["Ubuntu 22.04 VM (VMware Workstation)"]
        subgraph Docker["Docker Engine (29.1.3)"]
            subgraph Minikube["Minikube Node: minikube (192.168.49.2, K8s v1.35.1)"]
                subgraph NS["Namespace: dvwa-lab"]
                    SVC_WEB["Service: dvwa-web-service<br/>Type: NodePort (80:30080)"]
                    POD_WEB["Pod: dvwa-web<br/>Image: ghcr.io/digininja/dvwa:latest<br/>Apache + PHP 8.6.0 (Port 80)"]
                    CM["ConfigMap: dvwa-config<br/>DBMS, DB_SERVER, DB_PORT, DEFAULT_SECURITY_LEVEL"]
                    SEC["Secret: dvwa-db-secret<br/>DB_USER, DB_PASSWORD, MYSQL_ROOT_PASSWORD"]
                    SVC_DB["Service: dvwa-db-service<br/>Type: ClusterIP (3306)"]
                    POD_DB["Pod: dvwa-db<br/>Image: mariadb:10 (Port 3306)"]
                    PVC["PVC: dvwa-db-pvc (2Gi, RWO)<br/>StorageClass: standard"]
                    PV["PV: Dynamically Provisioned<br/>(k8s.io/minikube-hostpath)"]

                    SVC_WEB --> POD_WEB
                    CM -. envFrom .-> POD_WEB
                    SEC -. env .-> POD_WEB
                    POD_WEB -->|MySQL/TCP 3306| SVC_DB
                    SVC_DB --> POD_DB
                    SEC -. env .-> POD_DB
                    POD_DB --> PVC
                    PVC --> PV
                end
            end
        end
    end
    Browser -->|Local Docker Bridge 192.168.49.0/24| SVC_WEB
```

---

## 2. Core Kubernetes Concepts Explained (Beginner-Friendly)

If you are coming from an AI/ML or software background, think of Kubernetes as an **automated orchestrator** that keeps containerized applications running, connected, and resilient—much like an operating system for a cluster of machines.

### 1. Kubernetes Cluster
- **What it is:** The complete system consisting of a **control plane** (the "brain" running `kube-apiserver`, `etcd`, `kube-scheduler`, and `kube-controller-manager`) and one or more **worker nodes** that run your containers.
- **Purpose in this project:** Hosts and manages our two-tier DVWA web + database stack automatically, handling scheduling, DNS discovery, health checks, and self-healing.

### 2. Node
- **What it is:** A single machine (virtual or physical) in the Kubernetes cluster that runs container workloads via `kubelet`, `kube-proxy`, and a container runtime.
- **Purpose in this project:** In Minikube with the Docker driver, the node named `minikube` runs as a Docker container (`gcr.io/k8s-minikube/kicbase:v0.0.50`) with internal IP `192.168.49.2`. It serves as both control plane and worker node.

### 3. Pod
- **What it is:** The smallest deployable unit in Kubernetes. A Pod wraps one (or tightly coupled multiple) containers with shared networking (its own cluster IP) and storage volumes.
- **Purpose in this project:**
  - `dvwa-web-*` runs the Apache + PHP DVWA container (`10.244.1.110`).
  - `dvwa-db-*` runs the MariaDB database container (`10.244.1.111`).

### 4. Deployment
- **What it is:** A declarative controller that manages stateless or single-replica Pods via a `ReplicaSet`. It ensures the desired number of Pods are running, replaces crashed Pods, and handles rolling updates.
- **Purpose in this project:**
  - `dvwa-web` Deployment ([dvwa-deployment.yaml](file:///home/aishwarya/accuknox-dvwa-kubernetes/kubernetes/dvwa-deployment.yaml)) keeps 1 healthy DVWA Pod running with HTTP readiness/liveness probes and CPU/memory limits.
  - `dvwa-db` Deployment ([database-deployment.yaml](file:///home/aishwarya/accuknox-dvwa-kubernetes/kubernetes/database-deployment.yaml)) manages the MariaDB Pod using `strategy: Recreate` so only one Pod mounts the `ReadWriteOnce` volume at a time.

### 5. Service
- **What it is:** A stable virtual IP and DNS name in front of a dynamic set of Pods (selected by labels). Even if a Pod restarts and gets a new Pod IP, the Service address stays constant.
- **Purpose in this project:**
  - `dvwa-db-service` ([database-service.yaml](file:///home/aishwarya/accuknox-dvwa-kubernetes/kubernetes/database-service.yaml)) uses `type: ClusterIP`—reachable **only inside the cluster** on `dvwa-db-service:3306`.
  - `dvwa-web-service` ([dvwa-service.yaml](file:///home/aishwarya/accuknox-dvwa-kubernetes/kubernetes/dvwa-service.yaml)) uses `type: NodePort`—exposes port `80` on the Minikube node port `30080` (`http://192.168.49.2:30080`) for local browser access inside Ubuntu.

### 6. Namespace
- **What it is:** A virtual partition inside a single Kubernetes cluster that isolates resource names, quotas, and access policies between teams or projects.
- **Purpose in this project:** `dvwa-lab` ([namespace.yaml](file:///home/aishwarya/accuknox-dvwa-kubernetes/kubernetes/namespace.yaml)) isolates all DVWA resources from your existing workloads in `default`, `knative-serving`, `kourier-system`, and `monitoring`.

### 7. ConfigMap
- **What it is:** A Kubernetes object that stores **non-sensitive** key-value configuration separately from container images.
- **Purpose in this project:** `dvwa-config` ([configmap.yaml](file:///home/aishwarya/accuknox-dvwa-kubernetes/kubernetes/configmap.yaml)) injects `DBMS=MySQL`, `DB_SERVER=dvwa-db-service`, `DB_PORT=3306`, `DB_DATABASE=dvwa`, `DEFAULT_SECURITY_LEVEL=impossible`, `DEFAULT_LOCALE=en`, and `SQLI_DB=mysql` as environment variables into the DVWA container.

### 8. Secret
- **What it is:** Similar to a ConfigMap, but specifically intended for **sensitive data** (passwords, tokens, keys) so credentials are not hardcoded into YAML Deployments or container images.
- **Purpose in this project:** `dvwa-db-secret` ([secrets.example.yaml](file:///home/aishwarya/accuknox-dvwa-kubernetes/kubernetes/secrets.example.yaml)) supplies `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD`, `DB_USER`, and `DB_PASSWORD` to MariaDB and DVWA. The real `kubernetes/secrets.yaml` is excluded via `.gitignore`.

### 9. PersistentVolume (PV)
- **What it is:** A cluster-level piece of storage provisioned by an administrator or dynamically by a `StorageClass` that outlives individual Pods.
- **Purpose in this project:** Minikube's `storage-provisioner` (`k8s.io/minikube-hostpath`) automatically creates a `2Gi` PersistentVolume backed by storage on the Minikube node.

### 10. PersistentVolumeClaim (PVC)
- **What it is:** A namespace-scoped **request for storage** made by a workload (specifying size and access mode like `ReadWriteOnce`). Kubernetes binds the PVC to a matching PV.
- **Purpose in this project:** `dvwa-db-pvc` ([persistent-volume.yaml](file:///home/aishwarya/accuknox-dvwa-kubernetes/kubernetes/persistent-volume.yaml)) claims `2Gi` (`ReadWriteOnce`, `standard` StorageClass) and mounts it at `/var/lib/mysql` inside `dvwa-db`, ensuring DVWA users and lab tables persist across Pod restarts.
