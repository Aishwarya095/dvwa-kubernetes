# Kubernetes Security Architecture & Cloud-Native Protection (AccuKnox Context)

## Important Reality Check: Kubernetes Does NOT Automatically Secure Applications

Deploying DVWA inside Kubernetes **does not make DVWA secure**. As demonstrated in our File Upload lab, an application vulnerability inside a container still grants code execution inside that Pod (`dvwa-web-66d96d8f94-nb8bp`). Kubernetes manages **orchestration and infrastructure isolation**, while true defense-in-depth requires securing **code, containers, cluster configuration, network traffic, and runtime behavior**.

---

## 1. Security Layers in Our DVWA Kubernetes Lab

### 1. Container Isolation
- Docker/containerd isolates `dvwa-web` and `dvwa-db` using Linux **namespaces** (PID, network, mount, UTS, IPC) and **cgroups** (CPU/memory quotas), plus default **AppArmor** and **seccomp** profiles (confirmed via `docker info`).
- If `dvwa-web` is compromised via PHP upload, the attacker lands inside the `dvwa-web` container filesystem and network namespace rather than directly on the Ubuntu VMware host.

### 2. Pod Security (`securityContext`)
In [dvwa-deployment.yaml](file:///home/aishwarya/accuknox-dvwa-kubernetes/kubernetes/dvwa-deployment.yaml), we hardened the container with:
```yaml
securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
    add:
      - CHOWN
      - DAC_OVERRIDE
      - NET_BIND_SERVICE
      - SETGID
      - SETUID
```
- `allowPrivilegeEscalation: false` prevents gaining additional privileges via `setuid` binaries.
- Dropping `ALL` Linux capabilities removes dangerous kernel capabilities such as `NET_RAW`, `SYS_ADMIN`, `SYS_PTRACE`, and `MKNOD`, retaining only the minimal capabilities Apache needs to bind port `80` and switch to `www-data`.
- Production improvement: Enforce Kubernetes **Pod Security Standards (Restricted)** and run Apache on an unprivileged port (`8080`) as non-root `www-data` with a `readOnlyRootFilesystem: true` (mounting only `/tmp` and `/var/run/apache2` as writable `emptyDir`s).

### 3. Kubernetes RBAC (Role-Based Access Control)
- Neither `dvwa-web` nor `dvwa-db` needs access to the Kubernetes API server.
- In production, workloads should use dedicated `ServiceAccount`s with `automountServiceAccountToken: false` and zero cluster roles, so an attacker who compromises the PHP container cannot query `kubectl`/API server endpoints using a mounted token.

### 4. Network Policies & Lab Isolation
- **Current Lab Isolation:**
  - `dvwa-db-service` is `ClusterIP` (`10.105.169.69:3306`), unreachable outside the cluster.
  - `dvwa-web-service` (`NodePort 30080`) binds to the private Minikube Docker bridge (`192.168.49.2`), not the host's public interfaces or internet.
- **Kubernetes `NetworkPolicy` Limitation in Default Minikube:**
  - Standard Minikube without a policy-enforcing CNI (such as **Calico** or **Cilium**) does not enforce `NetworkPolicy` objects.
  - In production (or Minikube started with `--cni=calico` / `--cni=cilium`), a **Zero-Trust `NetworkPolicy`** would enforce default-deny ingress/egress and allow **only** `dvwa-web` Pods to reach `dvwa-db` on TCP `3306`, while blocking `dvwa-web` from making arbitrary outbound internet connections (preventing reverse shells or data exfiltration).

### 5. Secrets Management
- Sensitive credentials are separated from [configmap.yaml](file:///home/aishwarya/accuknox-dvwa-kubernetes/kubernetes/configmap.yaml) and placed in `Secret` `dvwa-db-secret`, with [secrets.example.yaml](file:///home/aishwarya/accuknox-dvwa-kubernetes/kubernetes/secrets.example.yaml) tracked in Git and `kubernetes/secrets.yaml` excluded via `.gitignore`.
- **Important Caveat:** Kubernetes `Secret` values are base64-encoded by default in `etcd`, not encrypted unless **Encryption at Rest** (`EncryptionConfiguration`) is enabled on `kube-apiserver`. Production clusters integrate **HashiCorp Vault**, **AWS/GCP KMS**, or **External Secrets Operator**.

### 6. Resource Limits
- Both Deployments define CPU/memory `requests` and `limits` (`100m`–`500m` CPU, `128Mi`/`256Mi`–`512Mi` memory) to mitigate denial-of-service / resource exhaustion attacks against the `minikube` node.

### 7. Container Image Security
- We pull official upstream images (`ghcr.io/digininja/dvwa:latest`, `docker.io/library/mariadb:10`).
- Best practices for production: pin immutable SHA256 image digests, scan images in CI/CD (e.g., Trivy / Grype), use minimal distroless/Alpine base images, and sign images with Cosign.

### 8. Runtime Security & 9. Application Security
- Application security fixes (prepared statements, `htmlspecialchars()`, strict upload allowlists) address vulnerabilities at the source.
- **Runtime security** acts as the critical safety net when zero-days or unpatched app flaws (like DVWA `low` mode) exist in production.

---

## 2. How AccuKnox Secures Kubernetes Workloads

**AccuKnox** provides a **Zero Trust Cloud-Native Application Protection Platform (CNAPP)** built around **KubeArmor** (a CNCF sandbox project powered by **eBPF** and Linux Security Modules like **AppArmor / SELinux / BPF-LSM**).

### How AccuKnox Relates Directly to Our DVWA Lab:
1. **Zero Trust Security (Deny-by-Default):**
   - Instead of relying purely on perimeter firewalls or post-breach alerts, AccuKnox enforces **least-privilege policies** at the kernel level: only approved processes, file paths, and network connections are allowed.
2. **Runtime Threat Detection & Inline Prevention:**
   - Recall **Attack Surface 3 (File Upload)**: even when DVWA had an unrestricted upload flaw, Apache/PHP wrote `dvwa_lab_probe.php` into `/var/www/html/hackable/uploads/` and executed it.
   - With **KubeArmor / AccuKnox**, a runtime policy can:
     - **Block or audit** writes to webroot directories (`/var/www/html/**`) at runtime (preventing webshell drops).
     - **Block** unexpected process execution (`sh`, `bash`, `curl`, `wget`, `nc`, `python`) spawned by `apache2` / `www-data`.
     - **Block** reads of sensitive files such as Kubernetes ServiceAccount tokens (`/var/run/secrets/kubernetes.io/serviceaccount/**`) or `/etc/shadow`.
3. **Kubernetes Security Policies & Auto-Discovery:**
   - AccuKnox observes normal pod behavior (e.g., `apache2` reading `/var/www/html` and connecting only to `dvwa-db-service:3306`) and auto-generates least-privilege **NetworkPolicies** (Cilium/eBPF) and **KubeArmorPolicies**.
4. **Full CNAPP Coverage (Shift-Left to Runtime):**
   - **IaC & KSPM:** Flags misconfigurations in YAML manifests (missing `securityContext`, privileged pods, missing resource limits, overly broad RBAC).
   - **Container Image Scanning:** Identifies CVEs in `php:8-apache` or `mariadb:10` before deployment.
   - **Workload Protection:** Enforces inline runtime blocking across pods, VMs, and bare-metal workloads.
