# Kubernetes + DVWA Security Lab (AccuKnox Technical Assignment)

**Company:** AccuKnox India Private Limited  
**Role:** Solution Engineer Trainee – Technical Assignment  
**Problem Statement 2:** Deploy a local Kubernetes cluster (using Minikube) and deploy the DVWA application. Showcase/demonstrate 3 attack surfaces as mentioned in its documentation.

---

## 1. Objectives

1. Set up and verify a local Kubernetes cluster inside **Ubuntu 22.04.5 LTS** (VMware Workstation) using **Minikube** with the **Docker Engine** driver.
2. Deploy **Damn Vulnerable Web Application (DVWA)** and its **MariaDB** database declaratively inside an isolated Kubernetes namespace (`dvwa-lab`) using ConfigMaps, Secrets, Services, Deployments, and Persistent Storage.
3. Demonstrate **three documented DVWA attack surfaces** safely in the isolated local lab:
   - **SQL Injection (SQLi)**
   - **Cross-Site Scripting (XSS) – Reflected**
   - **File Upload Vulnerability**
4. Document technical root causes, code-level mitigations (verified on DVWA `Impossible` mode), Kubernetes security controls, and how **AccuKnox** protects cloud-native workloads at runtime.

---

## 2. Technologies Used

| Layer | Technology / Version |
| :--- | :--- |
| **Host OS** | Ubuntu 22.04.5 LTS (VMware Workstation, 4 vCPUs, 7.7 GiB RAM) |
| **Container Runtime** | Docker Engine `29.1.3` |
| **Kubernetes Cluster** | Minikube `v1.38.1` (`docker` driver, Kubernetes `v1.35.1`) |
| **Kubernetes CLI** | `kubectl` `v1.30.14` |
| **Web Application** | DVWA (`ghcr.io/digininja/dvwa:latest`, Apache `2.4.71`, PHP `8.6.0`) |
| **Database** | MariaDB (`docker.io/library/mariadb:10` / `10.11.20-MariaDB`) |
| **Browser & Testing** | Ubuntu Firefox + Chromium (Playwright automated verification) |

---

## 3. Architecture Diagram

```mermaid
flowchart LR
    User["Ubuntu Browser<br/>http://192.168.49.2:30080"] -->|Local Docker Bridge| WebSvc["Service: dvwa-web-service<br/>NodePort (80:30080)"]
    subgraph Cluster["Minikube Cluster (dvwa-lab namespace)"]
        WebSvc --> WebPod["Deployment/Pod: dvwa-web<br/>ghcr.io/digininja/dvwa:latest"]
        CM["ConfigMap: dvwa-config"] -. envFrom .-> WebPod
        Sec["Secret: dvwa-db-secret"] -. env .-> WebPod
        WebPod -->|TCP 3306| DBSvc["Service: dvwa-db-service<br/>ClusterIP (3306)"]
        DBSvc --> DBPod["Deployment/Pod: dvwa-db<br/>mariadb:10"]
        Sec -. env .-> DBPod
        DBPod --> PVC["PVC: dvwa-db-pvc (2Gi, RWO)"]
        PVC --> PV["PV (standard / minikube-hostpath)"]
    end
```

See [documentation/architecture.md](documentation/architecture.md) for beginner-friendly explanations of every Kubernetes component.

---

## 4. Project Structure

```text
accuknox-dvwa-kubernetes/
├── README.md
├── .gitignore
├── kubernetes/
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── secrets.example.yaml
│   ├── persistent-volume.yaml
│   ├── database-deployment.yaml
│   ├── database-service.yaml
│   ├── dvwa-deployment.yaml
│   └── dvwa-service.yaml
├── documentation/
│   ├── architecture.md
│   ├── setup-guide.md
│   ├── deployment-guide.md
│   ├── attack-demonstrations.md
│   ├── mitigation-strategies.md
│   └── kubernetes-security.md
├── screenshots/
│   ├── cluster-status/
│   ├── dvwa-deployment/
│   ├── sql-injection/
│   ├── xss/
│   └── file-upload/
```

---

## 5. Kubernetes Configuration & Deployment Instructions

Full instructions are in [documentation/setup-guide.md](documentation/setup-guide.md) and [documentation/deployment-guide.md](documentation/deployment-guide.md).

### Quick Deploy
```bash
# 1. Start Minikube with Docker driver
minikube start --driver=docker

# 2. Create local secret from template (secrets.yaml is gitignored)
cd ~/accuknox-dvwa-kubernetes
cp kubernetes/secrets.example.yaml kubernetes/secrets.yaml
# Edit kubernetes/secrets.yaml with your chosen local passwords

# 3. Apply all manifests
kubectl apply -f kubernetes/namespace.yaml
kubectl apply -f kubernetes/configmap.yaml
kubectl apply -f kubernetes/secrets.yaml
kubectl apply -f kubernetes/persistent-volume.yaml
kubectl apply -f kubernetes/database-deployment.yaml
kubectl apply -f kubernetes/database-service.yaml
kubectl apply -f kubernetes/dvwa-deployment.yaml
kubectl apply -f kubernetes/dvwa-service.yaml

# 4. Wait for pods and get URL
kubectl wait --for=condition=Ready pod --all -n dvwa-lab --timeout=90s
minikube service dvwa-web-service -n dvwa-lab --url
```

### Initialize DVWA
1. Open `http://192.168.49.2:30080/setup.php` in Firefox.
2. Click **Create / Reset Database** and confirm `Setup successful!`.
3. Log in at `/login.php` using `admin` / `password`.

---

## 6. Attack Demonstrations & Screenshots

All demonstrations were executed exclusively against the local `dvwa-lab` deployment using harmless inputs. See [documentation/attack-demonstrations.md](documentation/attack-demonstrations.md) for complete walkthroughs and source-code analysis.

| Attack Surface | Security Level | Harmless Test Input | Observed Result | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **1. SQL Injection** | `low` | `' OR '1'='1` and `' UNION SELECT user, password FROM users#` | Dumped all 5 user records and password hashes from `users` table | [All Users](screenshots/sql-injection/02-sqli-auth-bypass-all-users.png), [UNION](screenshots/sql-injection/03-sqli-union-extract.png) |
| **2. Reflected XSS** | `low` | `<script>alert('XSS Demo - AccuKnox DVWA Lab')</script>` & `<img src=x onerror=...>` | Triggered JS alert dialog and injected DOM banner with `document.domain` (`192.168.49.2`) | [Alert](screenshots/xss/02-xss-script-alert-triggered.png), [DOM](screenshots/xss/03-xss-dom-execution.png) |
| **3. File Upload** | `low` | `dvwa_lab_probe.php` (prints `phpversion()` and `gethostname()`) | Uploaded to `hackable/uploads/` and executed inside Pod `dvwa-web-66d96d8f94-nb8bp` (`PHP 8.6.0`) | [Upload](screenshots/file-upload/01-upload-php-success.png), [Execution](screenshots/file-upload/02-uploaded-php-executed.png) |

---

## 7. Security Mitigations Summary

- **Application Code (`Impossible` mode verified):**
  - **SQLi:** `PDO::prepare` parameterized queries + `is_numeric`/`intval` validation + Anti-CSRF tokens ([Blocked Screenshot](screenshots/sql-injection/04-sqli-impossible-mitigated.png)).
  - **Reflected XSS:** `htmlspecialchars()` output encoding + CSP + `HttpOnly`/`SameSite=Strict` cookies ([Blocked Screenshot](screenshots/xss/04-xss-impossible-mitigated.png)).
  - **File Upload:** Extension allowlist (`jpg`/`jpeg`/`png`), size check, `getimagesize()`, GD image re-encoding, and `random_bytes()` filenames ([Blocked Screenshot](screenshots/file-upload/03-upload-impossible-mitigated.png)).
- **Kubernetes & AccuKnox Security:** Pod `securityContext` (`allowPrivilegeEscalation: false`, `capabilities: drop: ["ALL"]` with minimal Apache capabilities), `ClusterIP` DB isolation, resource limits, and AccuKnox/KubeArmor eBPF runtime policy context—detailed in [documentation/mitigation-strategies.md](documentation/mitigation-strategies.md) and [documentation/kubernetes-security.md](documentation/kubernetes-security.md).

---

## 8. Observed Validation & Testing Results

| Check | Status | Observed Evidence |
| :--- | :--- | :--- |
| 1. Minikube cluster running | PASS | `minikube status`: host, kubelet, apiserver `Running` |
| 2. Kubernetes node ready | PASS | `minikube`: `Ready`, `v1.35.1`, `192.168.49.2` |
| 3. DVWA Pod running | PASS | `pod/dvwa-web-66d96d8f94-nb8bp`: `1/1 Running` (`0` restarts) |
| 4. Database Pod running | PASS | `pod/dvwa-db-758f95bf89-ssgdm`: `1/1 Running` (`0` restarts), PVC `Bound` |
| 5. Services accessible | PASS | `dvwa-db-service` (`ClusterIP:3306`), `dvwa-web-service` (`http://192.168.49.2:30080` -> `200 OK`) |
| 6. Database initialization | PASS | `/setup.php` created `dvwa` schema and tables (`Setup successful!`) |
| 7. DVWA login works | PASS | `admin` / `password` login redirected to DVWA Home |
| 8. Three attack demos work | PASS | SQLi, Reflected XSS, and PHP File Upload all verified end-to-end |
| 9. Mitigations verified | PASS | All 3 payloads blocked on DVWA `Impossible` security level |
| 10. Lab remains isolated | PASS | `NodePort` only on local Docker bridge `192.168.49.2`; no `0.0.0.0` host binding |

See raw cluster verification output in [screenshots/cluster-status/cluster-verification.txt](screenshots/cluster-status/cluster-verification.txt).

---

## 9. Start, Stop, and Cleanup Commands

### Start / Resume the Lab
```bash
minikube start --driver=docker
kubectl get pods -n dvwa-lab
minikube service dvwa-web-service -n dvwa-lab --url
```

### Stop the Lab (Preserve Cluster & Data)
```bash
kubectl scale deployment dvwa-web dvwa-db -n dvwa-lab --replicas=0
# Or pause/stop the entire Minikube node:
minikube stop
```

### Clean Up Only the DVWA Lab Namespace
```bash
kubectl delete namespace dvwa-lab
```

---

## 10. Limitations

1. **Single-Node Local Cluster:** Minikube runs a single node (`minikube`), so high-availability multi-node scheduling and pod anti-affinity are not exercised.
2. **Default Minikube CNI:** Standard Minikube without Calico or Cilium installed does not enforce Kubernetes `NetworkPolicy` objects; enabling `--cni=calico` or `--cni=cilium` is required for active L3/L4 pod micro-segmentation.
3. **HTTP Only in Local Lab:** `dvwa-web-service` serves plain HTTP on `192.168.49.2:30080` for local testing; production services require TLS termination via Ingress/Gateway.
4. **Upstream Apache Root Startup:** The official `ghcr.io/digininja/dvwa:latest` image starts Apache as `root` to bind port `80` before dropping workers to `www-data`.
