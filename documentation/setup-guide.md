# Environment Setup Guide (Ubuntu in VMware Workstation)

This guide documents how the local Kubernetes environment was inspected, configured, and verified inside Ubuntu Linux running in VMware Workstation.

---

## 1. Inspected Host Specifications

| Component | Verified Value |
| :--- | :--- |
| **Operating System** | Ubuntu 22.04.5 LTS (`Jammy Jellyfish`), Kernel `6.8.0-149-generic` (`x86_64`) |
| **CPU Cores** | 4 vCPUs |
| **Memory** | 7.7 GiB RAM (6.0 GiB available) + 2.0 GiB Swap |
| **Disk Space** | 59 GB total on `/dev/sda3` (22 GB available) |
| **Docker Engine** | `29.1.3` (`systemd` service `active`, `/var/run/docker.sock` accessible) |
| **Minikube** | `v1.38.1` (`/usr/local/bin/minikube`) |
| **kubectl** | `v1.30.14` (`/usr/bin/kubectl`) |
| **Git** | `2.34.1` (`/usr/bin/git`) |
| **Browser** | Mozilla Firefox (`/usr/bin/firefox`) |

> **Important Note:** Docker Engine runs natively inside the Ubuntu VM (not Windows Docker Desktop). Your user account (`aishwarya`) is already a member of the `docker` group (`uid=1000`, `gid=137(docker)`), so `docker` and `minikube` work without `sudo`.

---

## 2. Installing Required Tools (Reference Only)

In this environment, Docker Engine, `kubectl`, `minikube`, and `git` were already installed, so no reinstallation was performed. For a fresh Ubuntu 22.04 VM, the official installation steps are:

1. **Docker Engine:** Follow [Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/), then add your user to the `docker` group:
   ```bash
   sudo usermod -aG docker $USER && newgrp docker
   ```
2. **kubectl:** Follow [Install kubectl on Linux](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/).
3. **Minikube:** Follow [Minikube Start](https://minikube.sigs.k8s.io/docs/start/):
   ```bash
   curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
   sudo install minikube-linux-amd64 /usr/local/bin/minikube
   ```

---

## 3. Configuring & Starting Minikube with Docker Driver

1. **Set Docker as the default Minikube driver:**
   ```bash
   minikube config set driver docker
   minikube config view
   ```

2. **Start the Minikube cluster:**
   ```bash
   minikube start --driver=docker
   ```

3. **Verify cluster health:**
   ```bash
   minikube status
   kubectl get nodes -o wide
   kubectl cluster-info
   kubectl get pods -n kube-system
   kubectl get storageclass
   ```

   Expected healthy state observed:
   - `minikube` node status: `Ready`, Kubernetes `v1.35.1`, Internal IP `192.168.49.2`, container runtime `docker://29.2.1`.
   - `kube-system` pods (`coredns`, `etcd-minikube`, `kube-apiserver-minikube`, `kube-controller-manager-minikube`, `kube-proxy`, `kube-scheduler-minikube`, `storage-provisioner`): all `1/1 Running`.
   - Default StorageClass: `standard` (`k8s.io/minikube-hostpath`).

4. **Create the isolated lab namespace:**
   ```bash
   kubectl create namespace dvwa-lab
   kubectl get namespaces
   ```
