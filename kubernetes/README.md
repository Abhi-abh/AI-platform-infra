# Kubernetes Foundation, Deployments, Services, Ingress & Autoscaling

This directory houses the foundational infrastructure components, deployment specifications, networking services, ingress routing definitions, and horizontal autoscaling rules (HPA & KEDA) for hosting the MERN application on Kubernetes.

---

## 📁 Folder Structure Explained

- **`namespace/`**: Defines the virtual workspace boundary (`ai-task-platform`) in the cluster to logically isolate resources.
- **`configmaps/`**: Stores non-sensitive application environment configurations (such as application environments, ports, log levels, and API URLs).
- **`secrets/`**: Stores base64-encoded sensitive keys (such as JWT passwords, database URIs, and Redis hosts) which are injected as container environment variables.
- **`storage/`**: Configures persistent volume storage layers to sustain database data across container lifecycles.
- **`deployments/`**: Contains the Kubernetes Deployment resource manifests for backend, frontend, worker, mongodb, and redis.
- **`services/`**: Contains the Kubernetes Service manifests (ClusterIP) for exposing internal pods.
- **`ingress/`**: Contains the Ingress manifests for routing external HTTP requests to internal ClusterIP Services.
- **`hpa/`**: Contains the HorizontalPodAutoscaler (HPA) manifests and KEDA ScaledObject specifications.

---

## 💾 Storage Decisions

For persisting MongoDB database storage:
1. **Access Mode**: set to `ReadWriteOnce` (RWO) because MongoDB runs as a single-node stateful database service in our architecture. It does not support concurrent write operations across multiple cluster nodes.
2. **Reclaim Policy**: set to `Retain` rather than `Delete` so that if the persistent volume claim is accidentally deleted, the physical database data remains preserved on the underlying node.
3. **Volume Type**: Utilizes a `HostPath` configuration pointing to `/mnt/data/mongodb`. 
   - *Rationale*: This is a standard and highly compatible choice for local developer environments (like Minikube, kind, or Docker Desktop). 
   - *Cloud Note*: For production setups on AWS (EKS), GCP (GKE), or Azure (AKS), you should replace static PVs with dynamic provisioning utilizing cloud-specific `StorageClass` configurations (e.g. AWS EBS CSI drivers or GKE Persistent Disk provisioners).

---

## 🐋 Image Pull Policy Recommendation

For production deployments, the recommended policy is:
```yaml
imagePullPolicy: IfNotPresent
```

### Rationale:
- **Bandwidth and Performance**: If the container image with a specific version tag (e.g. `v1.2.3`) is already present on the host node, `IfNotPresent` prevents the kubelet from querying the registry and downloading the image again. This significantly speeds up pod startup and scaling operations.
- **Network Resilience**: It ensures that if the container registry is temporarily offline or experiencing latency, new pods can still start up using cached images on the node.
- **Avoid Using `Always` for Specific Tags**: `Always` is only recommended for `latest` developer tags, which should be avoided in production to maintain deterministic deployments.

---

## ⚙️ Worker Service Analysis

### Why the Python Worker DOES NOT require a Kubernetes Service:
- **Background Consumer Nature**: The worker is a pure downstream subscriber. It polls tasks from Redis, executes computations, and persists logs directly to MongoDB.
- **No Inbound Connection**: It does not listen on any incoming port, nor does it host an HTTP or gRPC server.
- **No Dependent Services**: No other pod in the cluster needs to initiate a network call *to* the worker.
- **Best Practice**: Eliminating unnecessary Service resources reduces Kube-DNS resource allocation and minimizes the cluster's internal network attack surface.

---

## 🌐 Kubernetes DNS Resolution & Pod Communication

Kubernetes utilizes CoreDNS to provide service discovery inside the cluster. Every Service receives a stable DNS A-record.

### DNS Mappings (within the `ai-task-platform` namespace):
1. **`backend`**: Resolves to the ClusterIP of the Express API. Resolves internally as `backend` or fully qualified as `backend.ai-task-platform.svc.cluster.local:5000`.
2. **`mongodb`**: Resolves to the stable ClusterIP of the database. Resolves internally as `mongodb` or fully qualified as `mongodb.ai-task-platform.svc.cluster.local:27017`.
3. **`redis`**: Resolves to the stable ClusterIP of the cache store. Resolves internally as `redis` or fully qualified as `redis.ai-task-platform.svc.cluster.local:6379`.
4. **`frontend`**: Resolves to the ClusterIP hosting Nginx. Resolves internally as `frontend` or fully qualified as `frontend.ai-task-platform.svc.cluster.local:80`.
5. **`worker`**: **Has no DNS resolution**. Because it does not run a Service, there is no cluster DNS record generated for it.

### How Pods Communicate:
- **Frontend** (Client browser) ➡️ **Backend**: The React frontend compiles static JavaScript assets, which execute on the user's host browser. The browser initiates external connections to the backend API via the host port mapping (or via Ingress controller route) at `http://localhost:5000/api/v1` or `http://api.ai-task-platform.local/api/v1`.
- **Backend** ➡️ **MongoDB**: The Express server connects to the database utilizing the internal DNS name: `mongodb://mongodb:27017/ai-task-platform`.
- **Backend** ➡️ **Redis**: The Express server pushes tasks to the BullMQ redis queue utilizing the DNS host name: `redis` on port `6379`.
- **Worker** ➡️ **Redis**: The Python worker queries redis for tasks using connection host: `redis` on port `6379`.
- **Worker** ➡️ **MongoDB**: The Python worker connects to the database using connection URI: `mongodb://mongodb:27017/ai-task-platform`.

---

## 🚦 Ingress Routing, SSL & Security Config

The Ingress Controller intercepts external client requests at host `ai-task-platform.local` and routes them:
- `/api/...` requests route to the internal **`backend`** service on port `5000`.
- All other requests (e.g. `/`, `/tasks`, static files) route to the internal **`frontend`** service on port `80`.

### Annotations and Rewriting Strategy:
1. **`nginx.ingress.kubernetes.io/use-regex: "true"`**: Enables regular expressions in host paths.
2. **`nginx.ingress.kubernetes.io/rewrite-target`**: We split the configurations into two resources in `ingress.yaml` to configure distinct rewrite behaviors:
   - For backend: `rewrite-target: /api/$1` combined with path `/api/?(.*)` preserves the `/api` prefix on incoming calls so the Express router can match the endpoints.
   - For frontend: `rewrite-target: /$1` combined with path `/(.*)` routes assets cleanly to the React SPA index target.
3. **`nginx.ingress.kubernetes.io/ssl-redirect: "false"`**: Disabled to allow HTTP routing in local minikube clusters. In production, this should be set to `"true"`.
4. **`nginx.ingress.kubernetes.io/proxy-body-size`**: Capped at `10m` for frontend uploads and `50m` for backend endpoints to handle large processing payloads while protecting against buffer overflow attacks.

### Recommended Security Annotations:
- **`hsts: "true"`**: Activates HTTP Strict Transport Security, directing client browsers to connect via HTTPS only.
- **`x-content-type-options: "nosniff"`**: Instructs the browser to strictly follow the MIME-types returned, preventing code injection via malicious image files.
- **`x-frame-options: "DENY"`**: Restricts framing behavior, mitigating Clickjacking threats.
- **`x-xss-protection: "1; mode=block"`**: Tells the browser to block page rendering if an XSS attack is discovered.
- **`cors-...`**: Implements standardized Cross-Origin Resource Sharing directly at the proxy gateway layer rather than within application codes.

### TLS and `cert-manager` integration:
- We have configured a placeholder TLS configuration linking `ai-task-platform.local` to the secret `platform-tls-secret`.
- To automate this in production, you can install **`cert-manager`** and create a **ClusterIssuer** (such as Let's Encrypt). You then append the following annotation to your Ingress resource metadata:
  ```yaml
  cert-manager.io/cluster-issuer: "letsencrypt-prod"
  ```
  `cert-manager` will monitor this annotation, automatically request a certificate, handle ACME verification challenges, create the `platform-tls-secret` secret, and renew the TLS certificates.

---

## 📈 Autoscaling Strategy (HPA & KEDA)

To handle varying traffic loads and processing pipelines, we utilize two distinct autoscaling systems.

### 1. Why HPA Alone is Not Enough
Standard Kubernetes Horizontal Pod Autoscaling (HPA) scales pods based on **resource utilization** metrics (CPU and Memory) polled from the Metrics Server.
- **The Worker Problem**: The Python worker is an event consumer. If 1,000 tasks are pushed to the queue, the worker immediately picks one up and processes it. While it processes, its CPU usage might remain low (e.g., if it's waiting on I/O or database calls), or it might spikes briefly. HPA would not know that 999 tasks are waiting in the queue because CPU/Memory utilization does not reflect queue depth.
- **Scale to Zero**: HPA cannot scale a deployment down to 0 replicas when the queue is completely empty.

### 2. Why KEDA is the Best Solution
Kubernetes Event-driven Autoscaling (KEDA) is a single-purpose operator that extends HPA by integrating custom **scalers** that poll external event sources (like Redis, Kafka, RabbitMQ, Prometheus).
- **Queue-Depth Scaling**: KEDA queries the length of the Redis list directly. If the list length increases, KEDA tells HPA to scale up the worker pods proportionally.
- **Scale to Zero/One**: KEDA can scale deployments down to `0` or `1` replica when the queue is empty, and automatically scale them up to `1` (or more) when the first message arrives.

### 3. How Redis Queue Scaling Works
The `worker-scaler` KEDA ScaledObject polls the Redis list `bull:ai-tasks-queue:wait` (where BullMQ holds waiting jobs) every 30 seconds:
- If queue length $\ge$ 1, it activates the scaling cycle (starts scaling up from `minReplicas` if it was at zero, or keeps it at `1`).
- For every 5 jobs in the queue (`listLength: "5"`), KEDA provisions an additional worker pod, up to a maximum of 10 pods.
- If the queue empties, KEDA waits for the cooldown period (60 seconds) before scaling worker pods back down to the minimum limit of 1.

---

## 🖥️ Kubernetes Metrics Server

### Why it is Required:
The Metrics Server is a cluster-wide aggregator of resource usage data. It collects CPU and memory utilization metrics from the `kubelet` summary API on each node and exposes them via the Kubernetes API (`metrics.k8s.io`).

### When it is Used:
- **HPA Autoscaling**: The HPA controller queries the Metrics Server API every 15 seconds to determine if a pod's current CPU/Memory usage matches the targets specified (e.g. CPU 70% in `backend-hpa.yaml`).
- **Developer Inspection**: Enabling CLI commands like `kubectl top nodes` and `kubectl top pods` to display real-time resource usage statistics.

---

## 🔑 TriggerAuthentication for Redis

### Why TriggerAuthentication is NOT Necessary in this setup:
- **No Password Authentication**: In our current local-focused configuration, Redis is deployed internally on port `6379` within the private `platform-network` without password credentials.
- **Internal Cluster Security**: Because other pods connect to Redis internally and the port is not exposed externally via Ingress, omitting password authentication is common in basic or development deployments.

### How to configure TriggerAuthentication in production:
If Redis is secured with a password, you define a KEDA `TriggerAuthentication` linking to your secrets, and bind it to the ScaledObject:
```yaml
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata:
  name: keda-redis-auth
  namespace: ai-task-platform
spec:
  secretTargetRef:
    - parameter: password
      name: platform-secrets
      key: REDIS_PASSWORD
```
Then, inside `worker-scaledobject.yaml`, reference it in the trigger rules:
```yaml
  triggers:
    - type: redis
      metadata:
        host: redis.ai-task-platform.svc.cluster.local
        port: "6379"
        listName: bull:ai-tasks-queue:wait
        listLength: "5"
      authenticationRef:
        name: keda-redis-auth
```

---

## 📊 Resource Recommendations

| Component | Target Role | CPU Requests | CPU Limits | Memory Requests | Memory Limits | Scaling Strategy |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Frontend** | Static HTTP Serve | `100m` | `200m` | `128Mi` | `256Mi` | HPA: CPU $\ge$ 80% (Replicas: 2-4) |
| **Backend** | API Route/Queue | `250m` | `500m` | `256Mi` | `512Mi` | HPA: CPU $\ge$ 70%, Mem $\ge$ 80% (Replicas: 2-5) |
| **Worker** | Background Process| `200m` | `500m` | `256Mi` | `512Mi` | KEDA: Redis Queue Length (Replicas: 1-10) |
| **MongoDB** | Database Engine | `250m` | `500m` | `512Mi` | `1Gi` | Vertical scale / Replica Sets (Static: 1) |
| **Redis** | In-Memory Queue | `100m` | `200m` | `128Mi` | `256Mi` | Vertical scale / Cluster mode (Static: 1) |

---

## ⚡ Load Test Strategy (Processing 100,000 tasks/day)

### 1. Throughput Math:
- 100,000 tasks/day $\approx$ 1.16 tasks/second average.
- Assuming processing workload spikes during business hours (e.g. 80% of tasks occur within a concentrated 4-hour window), peak throughput:
  $$\text{Peak Rate} = \frac{80,000 \text{ tasks}}{4 \text{ hours} \times 3600 \text{ seconds}} \approx 5.56 \text{ tasks/second}$$

### 2. Scaling Capability:
- **Average Task Latency**: If a single python worker pod takes **1 second** to process one task, 1 replica can process 1 task/second.
- **Spike Resolution**: During peak loads (5.56 tasks/sec), a single worker will accumulate a backlog.
- **KEDA Autoscaling**:
  - As backlog grows, the Redis wait-list length increases.
  - When the list hits 5 items, KEDA provisions a second pod. When it hits 25, KEDA provisions a 6th pod.
  - Under peak throughput, KEDA scales the worker deployment up to **6-10 pods**.
  - Total processing capacity of 10 pods = 10 tasks/second, easily resolving the peak load (5.56 tasks/second) and clearing the queue.
  - Once the queue is fully cleared, KEDA scales the worker pods back down to `1` replica to preserve cluster resources.

---

## 🌳 Infrastructure Directory Tree

```text
infrastructure/
└── kubernetes/
    ├── configmaps/
    │   ├── backend-configmap.yaml
    │   ├── frontend-configmap.yaml
    │   └── worker-configmap.yaml
    ├── deployments/
    │   ├── backend-deployment.yaml
    │   ├── frontend-deployment.yaml
    │   ├── mongodb-deployment.yaml
    │   ├── redis-deployment.yaml
    │   └── worker-deployment.yaml
    ├── hpa/
    │   ├── backend-hpa.yaml
    │   ├── frontend-hpa.yaml
    │   └── worker-scaledobject.yaml
    ├── ingress/
    │   └── ingress.yaml
    ├── namespace/
    │   └── namespace.yaml
    ├── secrets/
    │   └── secrets.yaml
    ├── services/
    │   ├── backend-service.yaml
    │   ├── frontend-service.yaml
    │   ├── mongodb-service.yaml
    │   └── redis-service.yaml
    ├── storage/
    │   ├── pv.yaml
    │   └── pvc.yaml
    └── README.md
```
