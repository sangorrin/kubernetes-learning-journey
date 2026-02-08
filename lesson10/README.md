# Lesson 10: Capstone Project

## 🎯 Goal
Build a complete, production-ready microservices application that demonstrates all concepts learned throughout the course.

## 📚 Project Overview

Create a comprehensive e-commerce platform with:
- Multiple microservices (catalog, cart, orders, payments, notifications)
- Full observability stack
- CI/CD pipeline with GitOps
- Security hardening
- Disaster recovery plan
- Chaos engineering validation
- Performance optimization
- Multi-environment deployment

## 🏗️ Architecture

```
                         ┌─────────────────┐
                         │   Ingress +     │
                         │   Istio Gateway │
                         └────────┬────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
            ┌───────▼────────┐          ┌──────▼───────┐
            │  Frontend SPA  │          │   GraphQL    │
            │    (Vue.js)    │          │   Gateway    │
            └────────────────┘          └──────┬───────┘
                                               │
                    ┌──────────────────────────┼──────────────────────────┐
                    │                          │                          │
            ┌───────▼────────┐        ┌───────▼────────┐       ┌────────▼────────┐
            │   Catalog      │        │     Cart       │       │     Orders      │
            │   Service      │        │   Service      │       │    Service      │
            └───────┬────────┘        └───────┬────────┘       └────────┬────────┘
                    │                         │                         │
            ┌───────▼────────┐        ┌───────▼────────┐       ┌────────▼────────┐
            │   PostgreSQL   │        │     Redis      │       │   PostgreSQL    │
            └────────────────┘        └────────────────┘       └─────────────────┘

            ┌────────────────┐        ┌────────────────┐       ┌─────────────────┐
            │   Payments     │        │ Notifications  │       │    Analytics    │
            │   Service      │        │   Service      │       │    Service      │
            └───────┬────────┘        └───────┬────────┘       └────────┬────────┘
                    │                         │                         │
            ┌───────▼────────┐        ┌───────▼────────┐       ┌────────▼────────┐
            │ Payment Gateway│        │     RabbitMQ   │       │   TimescaleDB   │
            │   (External)   │        │   (Messages)   │       │   (Time Series) │
            └────────────────┘        └────────────────┘       └─────────────────┘

                           Observability Stack
            ┌──────────────┬──────────────┬──────────────┬──────────────┐
            │  Prometheus  │   Grafana    │     Loki     │    Jaeger    │
            └──────────────┴──────────────┴──────────────┴──────────────┘
```

## 📝 Project Requirements

### 1. Microservices

#### Catalog Service (Python/Django)
```python
# API endpoints
GET    /api/v1/products
GET    /api/v1/products/{id}
POST   /api/v1/products
PUT    /api/v1/products/{id}
DELETE /api/v1/products/{id}
GET    /api/v1/categories
```

#### Cart Service (Node.js)
```javascript
// API endpoints
GET    /api/v1/cart
POST   /api/v1/cart/items
PUT    /api/v1/cart/items/{id}
DELETE /api/v1/cart/items/{id}
DELETE /api/v1/cart
```

#### Orders Service (Go)
```go
// API endpoints
POST   /api/v1/orders
GET    /api/v1/orders
GET    /api/v1/orders/{id}
PUT    /api/v1/orders/{id}/status
GET    /api/v1/orders/user/{userId}
```

#### Payments Service (Python/FastAPI)
```python
# API endpoints
POST   /api/v1/payments
GET    /api/v1/payments/{id}
POST   /api/v1/payments/{id}/refund
GET    /api/v1/payments/order/{orderId}
```

#### Notifications Service (Node.js)
```javascript
// Event-driven via RabbitMQ
- order.created → Send order confirmation email
- order.shipped → Send shipping notification
- payment.completed → Send payment receipt
```

### 2. Kubernetes Manifests Structure

```
k8s/
├── base/
│   ├── namespaces/
│   │   ├── production.yaml
│   │   ├── staging.yaml
│   │   └── development.yaml
│   ├── catalog-service/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── hpa.yaml
│   │   └── servicemonitor.yaml
│   ├── cart-service/
│   ├── orders-service/
│   ├── payments-service/
│   ├── notifications-service/
│   ├── frontend/
│   ├── databases/
│   │   ├── postgres-catalog.yaml
│   │   ├── postgres-orders.yaml
│   │   ├── redis.yaml
│   │   └── rabbitmq.yaml
│   └── infrastructure/
│       ├── ingress.yaml
│       ├── istio-gateway.yaml
│       ├── network-policies.yaml
│       └── certificates.yaml
├── overlays/
│   ├── development/
│   │   └── kustomization.yaml
│   ├── staging/
│   │   └── kustomization.yaml
│   └── production/
│       └── kustomization.yaml
└── helm/
    └── ecommerce-platform/
        ├── Chart.yaml
        ├── values.yaml
        ├── values-dev.yaml
        ├── values-staging.yaml
        ├── values-prod.yaml
        └── templates/
```

### 3. Helm Chart

`helm/ecommerce-platform/Chart.yaml`:
```yaml
apiVersion: v2
name: ecommerce-platform
description: Complete e-commerce microservices platform
type: application
version: 1.0.0
appVersion: "1.0.0"
dependencies:
  - name: postgresql
    version: "12.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    condition: postgresql.enabled
    tags:
      - database
  - name: redis
    version: "17.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    condition: redis.enabled
    tags:
      - cache
  - name: rabbitmq
    version: "12.x.x"
    repository: "https://charts.bitnami.com/bitnami"
    condition: rabbitmq.enabled
    tags:
      - messaging
```

### 4. CI/CD Pipeline

`.github/workflows/deploy.yaml`:
```yaml
name: Build and Deploy

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_PREFIX: ${{ github.repository }}

jobs:
  # Test all services
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [catalog, cart, orders, payments, notifications]
    steps:
      - uses: actions/checkout@v3

      - name: Run tests for ${{ matrix.service }}
        run: |
          cd services/${{ matrix.service }}
          make test

  # Build Docker images
  build:
    needs: test
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [catalog, cart, orders, payments, notifications, frontend]
    steps:
      - uses: actions/checkout@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Login to GitHub Container Registry
        uses: docker/login-action@v2
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v4
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}/${{ matrix.service }}
          tags: |
            type=ref,event=branch
            type=sha,prefix={{branch}}-

      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: ./services/${{ matrix.service }}
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Scan image with Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ steps.meta.outputs.tags }}
          format: 'sarif'
          output: 'trivy-results.sarif'

      - name: Upload Trivy results
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'

  # Update manifests repository
  update-manifests:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Checkout manifests repo
        uses: actions/checkout@v3
        with:
          repository: ${{ github.repository }}-manifests
          token: ${{ secrets.GIT_TOKEN }}

      - name: Update image tags
        run: |
          cd overlays/production
          kustomize edit set image \
            catalog=${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}/catalog:main-${{ github.sha }} \
            cart=${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}/cart:main-${{ github.sha }} \
            orders=${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}/orders:main-${{ github.sha }} \
            payments=${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}/payments:main-${{ github.sha }} \
            notifications=${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}/notifications:main-${{ github.sha }} \
            frontend=${{ env.REGISTRY }}/${{ env.IMAGE_PREFIX }}/frontend:main-${{ github.sha }}

      - name: Commit and push
        run: |
          git config user.name "GitHub Actions"
          git config user.email "actions@github.com"
          git add .
          git commit -m "Update image tags to ${{ github.sha }}"
          git push

  # Integration tests
  integration-test:
    needs: update-manifests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up Kubernetes
        uses: helm/kind-action@v1

      - name: Install ArgoCD
        run: |
          kubectl create namespace argocd
          kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

      - name: Deploy application
        run: |
          kubectl apply -f argocd/application.yaml
          kubectl wait --for=condition=Synced application/ecommerce-platform -n argocd --timeout=600s

      - name: Run integration tests
        run: |
          kubectl run test-pod --image=curlimages/curl --rm -it -- \
            sh -c "curl http://frontend/health && curl http://catalog-service/health"
```

### 5. ArgoCD Application

`argocd/application.yaml`:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ecommerce-platform-prod
  namespace: argocd
  finalizers:
  - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/yourusername/ecommerce-platform-manifests
    targetRevision: main
    path: overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    syncOptions:
    - CreateNamespace=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
  ignoreDifferences:
  - group: apps
    kind: Deployment
    jsonPointers:
    - /spec/replicas
```

### 6. Observability Configuration

#### Service Monitors

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: ecommerce-services
  namespace: production
spec:
  selector:
    matchLabels:
      monitoring: "true"
  endpoints:
  - port: metrics
    interval: 30s
    path: /metrics
```

#### Prometheus Rules

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: ecommerce-alerts
  namespace: monitoring
spec:
  groups:
  - name: ecommerce.rules
    interval: 30s
    rules:
    # SLO: 99.9% availability
    - record: slo:availability:ratio
      expr: |
        sum(rate(http_requests_total{status!~"5.."}[5m])) /
        sum(rate(http_requests_total[5m]))

    # API latency P99 < 500ms
    - alert: HighAPILatency
      expr: histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m])) > 0.5
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "High API latency"
        description: "P99 latency is {{ $value }}s"

    # Order processing errors
    - alert: OrderProcessingErrors
      expr: rate(orders_failed_total[5m]) > 0.01
      for: 2m
      labels:
        severity: critical
      annotations:
        summary: "High order processing error rate"
        description: "{{ $value }} orders/sec are failing"

    # Payment failures
    - alert: PaymentFailures
      expr: rate(payments_failed_total[5m]) > 0.05
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "High payment failure rate"

    # Low cart conversion
    - alert: LowCartConversion
      expr: |
        rate(orders_created_total[1h]) /
        rate(cart_created_total[1h]) < 0.1
      for: 30m
      labels:
        severity: warning
      annotations:
        summary: "Unusually low cart conversion rate"
```

#### Grafana Dashboards

Create dashboards for:
- Business metrics (orders/min, revenue, conversion rate)
- Service health (availability, latency, error rate)
- Infrastructure (CPU, memory, network)
- Database performance (queries/sec, connection pool)

### 7. Security Implementation

#### Network Policies

```yaml
# Deny all by default
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
# Allow frontend to API Gateway
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend-to-gateway
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: frontend
  policyTypes:
  - Egress
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: api-gateway
    ports:
    - protocol: TCP
      port: 8080
  - to:
    - namespaceSelector:
        matchLabels:
          name: kube-system
    ports:
    - protocol: UDP
      port: 53
---
# Service-to-service communication
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: microservices-mesh
  namespace: production
spec:
  podSelector:
    matchLabels:
      tier: backend
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          tier: backend
    - podSelector:
        matchLabels:
          app: api-gateway
  egress:
  - to:
    - podSelector:
        matchLabels:
          tier: backend
  - to:
    - podSelector:
        matchLabels:
          tier: database
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: UDP
      port: 53
```

#### RBAC

```yaml
# Service accounts for each service
apiVersion: v1
kind: ServiceAccount
metadata:
  name: catalog-service
  namespace: production
---
# Role with minimal permissions
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: service-role
  namespace: production
rules:
- apiGroups: [""]
  resources: ["configmaps", "secrets"]
  verbs: ["get", "list"]
  resourceNames: ["catalog-config", "catalog-secrets"]
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]
---
# Bind role to service account
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: catalog-service-binding
  namespace: production
subjects:
- kind: ServiceAccount
  name: catalog-service
roleRef:
  kind: Role
  name: service-role
  apiGroup: rbac.authorization.k8s.io
```

### 8. Disaster Recovery

#### Backup Schedule

```bash
# Daily full backup
velero schedule create ecommerce-daily \
  --schedule="0 2 * * *" \
  --include-namespaces production \
  --ttl 720h

# Hourly database backup
velero schedule create database-hourly \
  --schedule="0 * * * *" \
  --include-resources persistentvolumeclaims,persistentvolumes \
  --selector app=postgres \
  --ttl 168h
```

#### Disaster Recovery Runbook

`docs/disaster-recovery.md`:
```markdown
# Disaster Recovery Procedures

## Scenario 1: Complete Cluster Failure

### Steps:
1. Provision new cluster
   ```bash
   minikube start --cpus=4 --memory=8192
   ```

2. Install core infrastructure
   ```bash
   kubectl apply -f infrastructure/
   ```

3. Install Velero
   ```bash
   velero install --provider aws ...
   ```

4. Restore from backup
   ```bash
   velero restore create --from-backup ecommerce-daily-latest
   ```

5. Verify services
   ```bash
   kubectl get pods -n production
   kubectl get svc -n production
   ```

### RTO: 30 minutes
### RPO: 1 hour

## Scenario 2: Database Corruption

### Steps:
1. Scale down application
2. Restore PVC from snapshot
3. Verify data integrity
4. Scale up application

### RTO: 15 minutes
### RPO: 1 hour
```

### 9. Chaos Engineering Tests

```yaml
# Test 1: Random pod failures
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: pod-failure-test
  namespace: production
spec:
  action: pod-failure
  mode: fixed-percent
  value: "10"
  duration: "2m"
  selector:
    namespaces:
      - production
    labelSelectors:
      tier: backend
---
# Test 2: Network latency
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: network-latency-test
  namespace: production
spec:
  action: delay
  mode: all
  selector:
    namespaces:
      - production
    labelSelectors:
      app: orders-service
  delay:
    latency: "200ms"
    correlation: "100"
    jitter: "50ms"
  duration: "5m"
---
# Test 3: Database connection failure
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: db-connection-failure
  namespace: production
spec:
  action: partition
  mode: all
  selector:
    namespaces:
      - production
    labelSelectors:
      app: catalog-service
  direction: to
  target:
    selector:
      namespaces:
        - production
      labelSelectors:
        app: postgres
    mode: all
  duration: "1m"
```

### 10. Load Testing

`loadtest/k6-script.js`:
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
  stages: [
    { duration: '2m', target: 100 },  // Ramp up
    { duration: '5m', target: 100 },  // Stay at 100 users
    { duration: '2m', target: 200 },  // Ramp to 200 users
    { duration: '5m', target: 200 },  // Stay at 200 users
    { duration: '2m', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'], // 95% of requests must complete below 500ms
    http_req_failed: ['rate<0.01'],   // Error rate must be less than 1%
  },
};

const BASE_URL = 'http://myapp.local';

export default function () {
  // Browse products
  let products = http.get(`${BASE_URL}/api/v1/products`);
  check(products, { 'products loaded': (r) => r.status === 200 });
  sleep(1);

  // View product details
  let product = http.get(`${BASE_URL}/api/v1/products/1`);
  check(product, { 'product details': (r) => r.status === 200 });
  sleep(1);

  // Add to cart
  let cart = http.post(
    `${BASE_URL}/api/v1/cart/items`,
    JSON.stringify({ productId: 1, quantity: 1 }),
    { headers: { 'Content-Type': 'application/json' } }
  );
  check(cart, { 'added to cart': (r) => r.status === 201 });
  sleep(2);

  // Create order (10% of users)
  if (Math.random() < 0.1) {
    let order = http.post(`${BASE_URL}/api/v1/orders`);
    check(order, { 'order created': (r) => r.status === 201 });
  }
}
```

Run load test:
```bash
# Install k6
brew install k6

# Run test
k6 run loadtest/k6-script.js

# Run with metrics to Prometheus
k6 run --out experimental-prometheus-rw loadtest/k6-script.js
```

## 📋 Deliverables Checklist

- [ ] All microservices implemented and containerized
- [ ] Helm chart with multi-environment support
- [ ] Complete CI/CD pipeline
- [ ] ArgoCD GitOps deployment
- [ ] Prometheus metrics and Grafana dashboards
- [ ] Centralized logging with Loki
- [ ] Distributed tracing with Jaeger
- [ ] Network policies implemented
- [ ] RBAC configured for all services
- [ ] Pod Security Standards enforced
- [ ] Secrets managed with external provider
- [ ] TLS certificates automated with cert-manager
- [ ] Automated backups with Velero
- [ ] Disaster recovery procedures documented
- [ ] Chaos engineering tests passed
- [ ] Load testing completed
- [ ] Horizontal autoscaling configured
- [ ] Istio service mesh deployed (optional)
- [ ] SLOs defined and monitored
- [ ] Documentation complete

## 🎯 Success Criteria

1. **Availability**: 99.9% uptime over 7 days
2. **Performance**: P95 latency < 500ms
3. **Scalability**: Handle 10x traffic spike
4. **Recovery**: RTO < 30min, RPO < 1hour
5. **Security**: Zero high/critical vulnerabilities
6. **Observability**: Full tracing, logs, and metrics
7. **Automation**: Zero-touch deployments

## 🚀 Deployment Steps

```bash
# 1. Set up cluster
minikube start --cpus=4 --memory=8192 --disk-size=50g

# 2. Install infrastructure
kubectl apply -f infrastructure/

# 3. Install monitoring stack
helm install prometheus prometheus-community/kube-prometheus-stack -n monitoring
helm install loki grafana/loki-stack -n monitoring

# 4. Install Istio (optional)
istioctl install --set profile=demo -y

# 5. Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# 6. Deploy application via ArgoCD
kubectl apply -f argocd/application.yaml

# 7. Verify deployment
kubectl get pods -n production
kubectl get svc -n production

# 8. Run tests
make test-integration
make test-load
make test-chaos

# 9. Access application
minikube service frontend -n production
```

## 📚 Documentation

Create comprehensive documentation:

1. **Architecture diagram**
2. **API documentation** (OpenAPI/Swagger)
3. **Deployment guide**
4. **Operations runbook**
5. **Disaster recovery procedures**
6. **Troubleshooting guide**
7. **Performance tuning guide**

## 🏆 Congratulations!

You've completed a production-ready Kubernetes deployment demonstrating:
- Microservices architecture
- Container orchestration
- CI/CD automation
- GitOps practices
- Full observability
- Security hardening
- Disaster recovery
- Chaos engineering
- Performance optimization

This capstone project showcases enterprise-level Kubernetes skills!

## 📖 Additional Resources

- [Kubernetes Production Best Practices](https://kubernetes.io/docs/setup/best-practices/)
- [Microservices Patterns](https://microservices.io/patterns/)
- [The Twelve-Factor App](https://12factor.net/)
- [Site Reliability Engineering](https://sre.google/)

## 🎓 Next Steps

- Share your project on GitHub
- Write blog posts about your learnings
- Contribute to open-source Kubernetes projects
- Pursue CKA/CKAD/CKS certifications
- Build more complex projects

**You are now a Kubernetes expert! 🚀**
