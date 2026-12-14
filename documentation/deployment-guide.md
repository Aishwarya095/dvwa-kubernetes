# DVWA Deployment Guide on Minikube

This guide walks through deploying Damn Vulnerable Web Application (DVWA) and its MariaDB database into the `dvwa-lab` Kubernetes namespace using official container images and declarative YAML manifests.

---

## 1. Images & Configuration Used

- **DVWA Application Image:** `ghcr.io/digininja/dvwa:latest` (official image from `https://github.com/digininja/DVWA`, PHP `8.6.0` on Apache `2.4.71`).
- **Database Image:** `docker.io/library/mariadb:10` (`10.11.20-MariaDB`).
  - As documented in DVWA's official `config/config.inc.php.dist`, MariaDB requires a dedicated non-root database user (`dvwa`) rather than `root`.

---

## 2. Step-by-Step Deployment

### Step 1: Prepare the Kubernetes Secret
Never commit real credentials to Git. Copy the example secret template and customize the passwords:

```bash
cd ~/accuknox-dvwa-kubernetes
cp kubernetes/secrets.example.yaml kubernetes/secrets.yaml
# Edit kubernetes/secrets.yaml to set strong local lab passwords for MYSQL_ROOT_PASSWORD, MYSQL_PASSWORD, and DB_PASSWORD
```

(`kubernetes/secrets.yaml` is listed in `.gitignore`.)

### Step 2: Validate Manifests (Dry Run)
```bash
kubectl apply --dry-run=client \
  -f kubernetes/namespace.yaml \
  -f kubernetes/configmap.yaml \
  -f kubernetes/secrets.yaml \
  -f kubernetes/persistent-volume.yaml \
  -f kubernetes/database-deployment.yaml \
  -f kubernetes/database-service.yaml \
  -f kubernetes/dvwa-deployment.yaml \
  -f kubernetes/dvwa-service.yaml
```

### Step 3: Apply Manifests to Minikube
```bash
kubectl apply -f kubernetes/namespace.yaml
kubectl apply -f kubernetes/configmap.yaml
kubectl apply -f kubernetes/secrets.yaml
kubectl apply -f kubernetes/persistent-volume.yaml
kubectl apply -f kubernetes/database-deployment.yaml
kubectl apply -f kubernetes/database-service.yaml
kubectl apply -f kubernetes/dvwa-deployment.yaml
kubectl apply -f kubernetes/dvwa-service.yaml
```

### Step 4: Verify Pods, Services, and Storage
```bash
kubectl wait --for=condition=Ready pod -l app=dvwa-db -n dvwa-lab --timeout=90s
kubectl wait --for=condition=Ready pod -l app=dvwa-web -n dvwa-lab --timeout=90s
kubectl get all,pvc,cm,secret -n dvwa-lab -o wide
```

Expected output:
- `pod/dvwa-db-*`: `1/1 Running` (`0` restarts)
- `pod/dvwa-web-*`: `1/1 Running` (`0` restarts)
- `persistentvolumeclaim/dvwa-db-pvc`: `Bound` (`2Gi`, `RWO`, `standard`)
- `service/dvwa-db-service`: `ClusterIP` on port `3306`
- `service/dvwa-web-service`: `NodePort` mapping `80:30080/TCP`

---

## 3. Accessing DVWA & Initializing the Database

1. **Retrieve the local URL:**
   ```bash
   minikube service dvwa-web-service -n dvwa-lab --url
   ```
   This returns:
   `http://192.168.49.2:30080`

   *(Alternative if needed: `kubectl port-forward --address 127.0.0.1 svc/dvwa-web-service 8080:80 -n dvwa-lab` and open `http://127.0.0.1:8080`.)*

2. **Initialize the DVWA Database:**
   - Open `http://192.168.49.2:30080/setup.php` in Firefox inside Ubuntu.
   - Verify **Setup Check** shows `Database host: dvwa-db-service`, `Database port: 3306`, `Database username: dvwa`, and writable `hackable/uploads/` (`Yes`).
   - Click **Create / Reset Database**.
   - Confirm `"Setup successful!"` appears at the bottom of the page.

3. **Log In:**
   - Navigate to `http://192.168.49.2:30080/login.php`.
   - Use DVWA's default lab credentials:
     - **Username:** `admin`
     - **Password:** `password`

---

## 4. Network Isolation Verification

To ensure DVWA is **not** exposed to the public internet:
- `dvwa-db-service` is `ClusterIP` (cluster-internal only).
- `dvwa-web-service` (`NodePort 30080`) is only reachable on Minikube's private Docker bridge (`192.168.49.2` on `192.168.49.0/24`) inside the Ubuntu VM.
- Checking host listeners with `ss -tlnp` confirms port `30080` is not bound on `0.0.0.0` of the Ubuntu host.
