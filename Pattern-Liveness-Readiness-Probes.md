# Pattern Name: Liveness and Readiness Probes

## 🏷️ Category
Reliability / Observability / Kubernetes Patterns

## 🎯 Intent
- Ensure that Kubernetes can **detect unhealthy pods** and respond appropriately.
- Allow the cluster to **restart failing containers** (liveness) and **control traffic routing** to ready services (readiness).

## 📖 Motivation / Problem
- Applications may **hang, crash, or fail to initialize properly**.
- Without health probes:
  - Failing pods may remain running indefinitely
  - Services may receive traffic before fully initialized
  - System reliability and availability suffer

## 🧩 Applicability
- Containerized microservices deployed on Kubernetes
- Any service where startup time, runtime failures, or temporary unavailability may occur
- Critical for **auto-healing and rolling updates** in production

## 💡 Solution
- **Liveness Probe**: Checks if the container is alive. If it fails, Kubernetes restarts the pod.
- **Readiness Probe**: Checks if the container is ready to serve traffic. If it fails, Kubernetes removes the pod from service endpoints.

### Example (Deployment YAML)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: app
        image: my-app:latest
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
