# Group 1 - Kubernetes Web Application Project

![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=for-the-badge&logo=kubernetes&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![YAML](https://img.shields.io/badge/yaml-%23ffffff.svg?style=for-the-badge&logo=yaml&logoColor=151515)

A Kubernetes-based web application project featuring a fully interactive health status dashboard served via Nginx, deployed using a ConfigMap for custom content injection — no custom Docker image required.

---

## 👥 Group Members

| Name | Role |
|---|---|
| Mariam | Group Member |
| Matilda | Group Member |
| Edmund Blessing | Group Member |
| Hillary | Group Member |

---

## 📁 Project Structure

```
group1-kubernetes-project/
├── configmap.yaml     # Custom HTML dashboard injected into Nginx
├── deployment.yaml    # Kubernetes Deployment (3 replicas, Nginx 1.25)
├── service.yaml       # NodePort Service exposing port 30007
└── README.md          # Project documentation
```

---

## 🚀 Features

- **Interactive Pod Self-Healing Simulator** — Click *Terminate Pod* on any pod card to watch Kubernetes automatically recover it through the `Terminating → ContainerCreating → Running` lifecycle.
- **Live Cluster Telemetry** — Real-time fluctuating CPU and Memory sparkline charts for the simulated cluster.
- **Kubernetes Event Log Console** — A `kubectl`-style terminal that streams live event logs (pod scheduling, container creation, probe results, etc.).
- **Editable Project Metadata** — Group name and member details are editable directly in the dashboard UI and persist via `localStorage`.
- **Dark Glassmorphic Design** — Premium, responsive dark-mode UI using Inter and Fira Code fonts.

---

## 🛠️ Prerequisites

- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed and configured
- A running Kubernetes cluster, e.g.:
  - [Minikube](https://minikube.sigs.k8s.io/docs/start/)
  - [Docker Desktop with Kubernetes enabled](https://docs.docker.com/desktop/kubernetes/)
  - Any cloud-managed cluster (GKE, EKS, AKS)

---

## 📦 Deployment

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/group1-kubernetes-project.git
cd group1-kubernetes-project
```

### 2. Apply all Kubernetes manifests

```bash
kubectl apply -f .
```

Expected output:
```
configmap/sample-app-html created
deployment.apps/sample-app created
service/sample-app-service created
```

### 3. Access the application

**Docker Desktop / Minikube (port-forward):**
```bash
kubectl port-forward service/sample-app-service 8080:80
```
Then open your browser at: [http://localhost:8080](http://localhost:8080)

**NodePort (direct access):**
```
http://<node-ip>:30007
```

---

## ⚙️ Kubernetes Resources

### ConfigMap — `configmap.yaml`
Stores the complete `index.html` dashboard page and mounts it into the Nginx container at `/usr/share/nginx/html`, replacing the default Nginx welcome page. This avoids the need to build or push a custom Docker image.

### Deployment — `deployment.yaml`
| Setting | Value |
|---|---|
| Replicas | 3 |
| Container | `nginx:1.25` |
| Port | 80 |
| Volume Mount | `/usr/share/nginx/html` ← ConfigMap |

### Service — `service.yaml`
| Setting | Value |
|---|---|
| Type | NodePort |
| Port | 80 |
| Target Port | 80 |
| Node Port | 30007 |

---

## 📋 Useful Commands

```bash
# Apply all manifests
kubectl apply -f .

# Validate manifests without deploying (dry run)
kubectl apply --dry-run=client -f .

# Check running pods
kubectl get pods

# Scale deployment
kubectl scale deployment/sample-app --replicas=5

# Check rollout status after a change
kubectl rollout status deployment/sample-app

# Update the Nginx image version
kubectl set image deployment/sample-app nginx=nginx:1.26

# Check Nginx version inside a pod
kubectl exec deployment/sample-app -- nginx -v

# Port-forward to access locally
kubectl port-forward service/sample-app-service 8080:80

# View deployment details
kubectl describe deployment sample-app

# Delete all resources
kubectl delete -f .
```

---

## 🔄 Scaling

To scale the number of running pods up or down:

```bash
# Scale up to 5 replicas
kubectl scale deployment/sample-app --replicas=5

# Scale back down to 3
kubectl scale deployment/sample-app --replicas=3
```

---

## 🐛 Issues & Resolutions

| Issue | Resolution |
|---|---|
| `kubectl apply --dry-run=client` failed with `must specify one of -f and -k` | Added the `-f .` flag to specify the target files directory |
| Concatenated commands like `--replicas=5kubectl get pods` caused parsing errors | Split each command onto its own separate line |
| `nginx --version` failed on local shell — command not found | Used `kubectl exec deployment/sample-app -- nginx -v` to run the command inside the container |

---

## 📄 License

This project is for educational purposes as part of a Kubernetes course assignment.
