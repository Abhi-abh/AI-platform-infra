# GitOps Infrastructure Repository — ai-task-platform-infra

This repository contains the declarative infrastructure configuration files and deployment manifests for hosting the MERN task processing application on Kubernetes. This repository is continuously monitored and synchronized by **Argo CD** to maintain consistency between the declared Git state and the actual cluster state.

---

## 🌳 Part 1: Infrastructure Repository Design

### Why GitOps Uses a Separate Infrastructure Repository:
1. **Separation of Concerns**: Decouples the application code lifecycle (features, bugs, tests) from the infrastructure lifecycle (networking configs, secrets, scaling boundaries).
2. **Access Control (RBAC)**: Allows organizations to grant developer teams write access to code repositories, while limiting infrastructure write access to automated CI/CD runners and DevOps teams.
3. **CI/CD Loop Prevention**: If manifests are kept in the same repository as source codes, an infrastructure update (e.g. modifying replica count) triggers the code build pipeline, creating an infinite build loop.
4. **Security & Auditing**: Provides a clear git history audit trail of every cluster infrastructure change, independent of software commit histories.

---

## 🚀 Part 2: Argo CD Installation and Management Guide

Follow these steps to deploy and manage Argo CD in your cluster:

### 1. Installation
Create the namespace and apply the official manifests:
```bash
# Create the standard namespace
kubectl create namespace argocd

# Deploy Argo CD core services
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 2. Install Argo CD CLI
- **macOS (Homebrew)**: `brew install argocd`
- **Linux**:
  ```bash
  curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
  sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
  rm argocd-linux-amd64
  ```
- **Windows (Chocolatey)**: `choco install argocd-cli`

### 3. Expose the UI (Port Forward)
To access the web management console locally:
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
Open a browser and navigate to `https://localhost:8080`.

### 4. Fetch the Default Admin Password
Argo CD creates an initial admin password stored as a secret:
```bash
# Retrieve and decode password (macOS/Linux)
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo

# Retrieve password (Windows PowerShell)
[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String((kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}")))
```

### 5. CLI Login
Authenticate with the server using the retrieved password:
```bash
argocd login localhost:8080 --username admin --password <RETRIEVED_PASSWORD> --insecure
```

---

## ⚙️ Part 3 & 4: GitOps Sync Policy and Application Manifest

The [application.yaml](file:///c:/Users/bijua/OneDrive/Desktop/AI-platform/infrastructure/argocd/application.yaml) manifest configures the synchronization parameters:

- **`automated.prune: true`**: Instructs Argo CD to automatically delete resources in the Kubernetes cluster that are removed from the Git repository.
- **`automated.selfHeal: true`**: If a user manually alters a resource inside the cluster (e.g. changing worker replicas via kubectl), Argo CD detects the divergence and immediately rewrites the state back to the Git source configuration.
- **`CreateNamespace=true`**: Automatically creates the target namespace (`ai-task-platform`) if it does not yet exist.
- **`retry`**: Implements 5 retries with exponential backoff to handle network blips or slow database startups.

---

## 🔄 Part 5 & 6: Image Update Strategy & Deployment Flow

To deploy code updates safely without manual manifest editing, we utilize a GitOps tag replacement workflow:

### Image Tag Deployment Flow
1. **Code Commit**: A developer pushes new application code to the application source repository (`ai-task-platform`).
2. **CI Pipeline (GitHub Actions)**:
   - Triggers tests and lint checks.
   - Compiles and builds the production Docker image.
   - Pushes the new Docker image to **Docker Hub** with a unique tag (e.g. `backend:sha-8f9c1a`).
3. **Manifest Tag Update**:
   - The CI runner checks out the infrastructure repository (`ai-task-platform-infra`).
   - Using tools like `kustomize edit set image` or a simple script, it updates the backend deployment tag inside `kubernetes/deployments/backend-deployment.yaml` to the new tag (`backend:sha-8f9c1a`).
   - The runner commits and pushes this manifest modification back to the infrastructure repository.
4. **GitOps Sync**:
   - **Argo CD** detects the commit change in the infrastructure repository.
   - Argo CD applies the container updates to the Kubernetes cluster using rolling updates.

### Deployment Flow Diagram
```mermaid
graph TD
    Dev[Developer] -->|Git Push Code| GH[GitHub App Repo]
    GH -->|Trigger| GHA[GitHub Actions]
    GHA -->|Build & Push Image| DH[Docker Hub]
    GHA -->|Update Tag & Push Manifest| IR[GitHub Infra Repo]
    IR -->|Pull Manifest Updates| ACD[Argo CD]
    ACD -->|Apply Declarative State| K8s[Kubernetes Cluster]
```

---

## 🛡️ Part 7: Disaster Recovery

Argo CD provides robust disaster recovery mechanisms to ensure service restoration:

- **Immediate Rollback**: If a deployment introduces bugs, rolling back is as simple as reverting the git commit in the Infrastructure Repository. Argo CD detects the revert and applies the old configurations within seconds.
- **Manual & Automated Sync**: If auto-sync is disabled, administrators can review cluster-to-git differences and click "Sync" to manually apply desired changes.
- **Self-Healing**: Mitigates cluster configuration drift. It prevents manual hotfixes directly in the cluster, forcing all edits to go through the declarative git pipeline.
- **Drift Detection**: Argo CD constantly compares live cluster states with Git source codes, rendering diff logs and alerting teams of configuration discrepancies.

---

## 🌳 Part 8: Folder Tree Configuration

```text
ai-task-platform-infra/
├── argocd/
│   └── application.yaml       # Argo CD Application manifest
├── kubernetes/
│   ├── configmaps/
│   │   ├── backend-configmap.yaml
│   │   ├── frontend-configmap.yaml
│   │   └── worker-configmap.yaml
│   ├── deployments/
│   │   ├── backend-deployment.yaml
│   │   ├── frontend-deployment.yaml
│   │   ├── mongodb-deployment.yaml
│   │   ├── redis-deployment.yaml
│   │   └── worker-deployment.yaml
│   ├── hpa/
│   │   ├── backend-hpa.yaml
│   │   ├── frontend-hpa.yaml
│   │   └── worker-scaledobject.yaml
│   ├── ingress/
│   │   └── ingress.yaml
│   ├── namespace/
│   │   └── namespace.yaml
│   ├── secrets/
│   │   └── secrets.yaml
│   ├── services/
│   │   ├── backend-service.yaml
│   │   ├── frontend-service.yaml
│   │   ├── mongodb-service.yaml
│   │   └── redis-service.yaml
│   └── storage/
│       ├── pv.yaml
│       └── pvc.yaml
└── README.md                  # Infrastructure & GitOps Documentation
```
