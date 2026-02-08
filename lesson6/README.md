# Lesson 6: CI/CD & GitOps

## 🎯 Goal
Automate Kubernetes deployments using GitOps principles with ArgoCD, and integrate with CI/CD pipelines for continuous delivery.

## 📚 What You'll Learn
- GitOps principles and benefits
- Install and configure ArgoCD
- Automate deployments from Git repositories
- Implement CI/CD pipelines
- Build and push Docker images for M2 architecture
- Manage secrets in GitOps workflows
- Implement canary and blue-green deployments
- Set up automated rollbacks

## 🛠️ Prerequisites
- Completed Lessons 1-5
- Running minikube cluster
- Git repository (GitHub, GitLab, or Bitbucket)
- Basic understanding of CI/CD concepts

## 📝 Learning Objectives

### 1. GitOps Principles

**What is GitOps?**
- Git as single source of truth
- Declarative infrastructure
- Automatic synchronization
- Version control for everything
- Easy rollbacks via Git history

**Benefits:**
- Audit trail of all changes
- Pull requests for reviews
- Disaster recovery (git clone)
- Consistent environments
- Developer-friendly workflows

### 2. Install ArgoCD

```bash
# Create ArgoCD namespace
kubectl create namespace argocd

# Install ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for pods to be ready
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=300s

# Check ArgoCD pods
kubectl get pods -n argocd

# Access ArgoCD UI via port-forward
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Or expose via Ingress
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-server
  namespace: argocd
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
    nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
spec:
  ingressClassName: nginx
  rules:
  - host: argocd.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: argocd-server
            port:
              number: 443
EOF

# Add to /etc/hosts
echo "$(minikube ip) argocd.local" | sudo tee -a /etc/hosts

# Get initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo

# Login via CLI
brew install argocd
argocd login argocd.local --username admin --password <password> --insecure

# Change admin password
argocd account update-password

# Access UI
open http://argocd.local
```

### 3. Create Git Repository Structure

```
my-k8s-apps/
├── apps/
│   ├── dev/
│   │   ├── backend/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   └── kustomization.yaml
│   │   └── frontend/
│   │       ├── deployment.yaml
│   │       ├── service.yaml
│   │       └── kustomization.yaml
│   ├── staging/
│   │   └── ...
│   └── prod/
│       └── ...
├── helm-charts/
│   └── myapp/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── values-dev.yaml
│       ├── values-staging.yaml
│       ├── values-prod.yaml
│       └── templates/
└── argocd-apps/
    ├── dev-apps.yaml
    ├── staging-apps.yaml
    └── prod-apps.yaml
```

### 4. Create ArgoCD Application

#### Method 1: Using kubectl

Create `argocd-apps/myapp-dev.yaml`:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/yourusername/my-k8s-apps
    targetRevision: main
    path: apps/dev
  destination:
    server: https://kubernetes.default.svc
    namespace: development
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
```

Apply:
```bash
kubectl apply -f argocd-apps/myapp-dev.yaml
```

#### Method 2: Using ArgoCD CLI

```bash
argocd app create myapp-dev \
  --repo https://github.com/yourusername/my-k8s-apps \
  --path apps/dev \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace development \
  --sync-policy automated \
  --auto-prune \
  --self-heal
```

#### Method 3: Using Helm Chart

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/yourusername/my-k8s-apps
    targetRevision: main
    path: helm-charts/myapp
    helm:
      releaseName: myapp
      valueFiles:
      - values-prod.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
```

### 5. ArgoCD Application Management

```bash
# List applications
argocd app list

# Get application details
argocd app get myapp-dev

# Watch application sync
argocd app wait myapp-dev --health

# Sync application manually
argocd app sync myapp-dev

# View sync history
argocd app history myapp-dev

# Rollback to previous version
argocd app rollback myapp-dev

# Rollback to specific revision
argocd app rollback myapp-dev 5

# Delete application
argocd app delete myapp-dev

# Refresh (compare Git vs cluster)
argocd app get myapp-dev --refresh

# View differences
argocd app diff myapp-dev

# View resources
argocd app resources myapp-dev
```

### 6. App of Apps Pattern

Create `argocd-apps/root-app.yaml`:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/yourusername/my-k8s-apps
    targetRevision: main
    path: argocd-apps
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

This allows ArgoCD to manage all applications from a single root.

### 7. CI/CD Pipeline with GitHub Actions

Create `.github/workflows/build-and-deploy.yaml`:
```yaml
name: Build and Deploy

on:
  push:
    branches:
      - main
      - develop
  pull_request:
    branches:
      - main

env:
  DOCKER_REGISTRY: docker.io
  IMAGE_NAME: yourusername/myapp

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v4
        with:
          images: ${{ env.DOCKER_REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=sha,prefix={{branch}}-
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}

      - name: Build and push backend
        uses: docker/build-push-action@v4
        with:
          context: ./backend
          file: ./backend/Dockerfile
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=registry,ref=${{ env.DOCKER_REGISTRY }}/${{ env.IMAGE_NAME }}:buildcache
          cache-to: type=registry,ref=${{ env.DOCKER_REGISTRY }}/${{ env.IMAGE_NAME }}:buildcache,mode=max

      - name: Build and push frontend
        uses: docker/build-push-action@v4
        with:
          context: ./frontend
          file: ./frontend/Dockerfile
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ env.DOCKER_REGISTRY }}/${{ env.IMAGE_NAME }}-frontend:${{ steps.meta.outputs.version }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  update-manifests:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Checkout manifest repo
        uses: actions/checkout@v3
        with:
          repository: yourusername/my-k8s-apps
          token: ${{ secrets.GIT_TOKEN }}

      - name: Update image tag
        run: |
          cd apps/dev/backend
          sed -i 's|image:.*|image: ${{ env.DOCKER_REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}|' deployment.yaml
          git config user.name "GitHub Actions"
          git config user.email "actions@github.com"
          git add .
          git commit -m "Update image to ${{ github.sha }}"
          git push

  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Run tests
        run: |
          # Add your test commands here
          echo "Running tests..."

      - name: Lint
        run: |
          # Add linting commands
          echo "Running linters..."
```

### 8. Building Multi-Architecture Images for M2

```dockerfile
# Use buildx for multi-platform builds
FROM --platform=$BUILDPLATFORM python:3.11-slim AS builder

ARG TARGETPLATFORM
ARG BUILDPLATFORM

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

FROM python:3.11-slim

WORKDIR /app

COPY --from=builder /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages
COPY . .

EXPOSE 8000

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "myapp.wsgi:application"]
```

Build locally for M2:
```bash
# Create buildx builder
docker buildx create --name mybuilder --use

# Build for multiple platforms
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t yourusername/myapp:latest \
  --push \
  .
```

### 9. Secret Management with Sealed Secrets

```bash
# Install Sealed Secrets controller
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.18.0/controller.yaml

# Install kubeseal CLI
brew install kubeseal

# Create a secret
kubectl create secret generic db-credentials \
  --from-literal=username=admin \
  --from-literal=password=secretpassword \
  --dry-run=client \
  -o yaml > secret.yaml

# Seal the secret
kubeseal --format yaml < secret.yaml > sealed-secret.yaml

# Commit sealed secret to Git (safe!)
git add sealed-secret.yaml
git commit -m "Add sealed database credentials"
git push

# Apply sealed secret
kubectl apply -f sealed-secret.yaml

# The controller will decrypt it automatically
kubectl get secrets db-credentials
```

### 10. Canary Deployments with Argo Rollouts

Install Argo Rollouts:
```bash
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

# Install kubectl plugin
brew install argoproj/tap/kubectl-argo-rollouts
```

Create `rollout.yaml`:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: myapp-backend
spec:
  replicas: 5
  strategy:
    canary:
      steps:
      - setWeight: 20
      - pause: {duration: 1m}
      - setWeight: 40
      - pause: {duration: 1m}
      - setWeight: 60
      - pause: {duration: 1m}
      - setWeight: 80
      - pause: {duration: 1m}
  revisionHistoryLimit: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: yourusername/myapp:latest
        ports:
        - containerPort: 8000
```

Manage rollouts:
```bash
# Watch rollout
kubectl argo rollouts get rollout myapp-backend --watch

# Promote canary to stable
kubectl argo rollouts promote myapp-backend

# Abort rollout
kubectl argo rollouts abort myapp-backend

# Retry rollout
kubectl argo rollouts retry myapp-backend

# View history
kubectl argo rollouts history myapp-backend

# Rollback
kubectl argo rollouts undo myapp-backend
```

### 11. Blue-Green Deployment

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: myapp-backend
spec:
  replicas: 3
  strategy:
    blueGreen:
      activeService: myapp-backend-active
      previewService: myapp-backend-preview
      autoPromotionEnabled: false
      scaleDownDelaySeconds: 30
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: yourusername/myapp:latest
        ports:
        - containerPort: 8000
---
apiVersion: v1
kind: Service
metadata:
  name: myapp-backend-active
spec:
  selector:
    app: backend
  ports:
  - port: 8000
---
apiVersion: v1
kind: Service
metadata:
  name: myapp-backend-preview
spec:
  selector:
    app: backend
  ports:
  - port: 8000
```

### 12. Monitoring ArgoCD

```bash
# Check sync status
argocd app list

# View application health
kubectl get applications -n argocd

# Check ArgoCD controller logs
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-application-controller

# Check ArgoCD server logs
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-server

# View sync operations
kubectl get appprojects -n argocd
```

### 13. Complete GitOps Workflow

1. **Developer pushes code** to Git
2. **CI pipeline triggers** (GitHub Actions, GitLab CI, etc.)
3. **Tests run** (unit, integration, e2e)
4. **Docker images built** and pushed to registry
5. **Manifest repository updated** with new image tags
6. **ArgoCD detects changes** in Git
7. **ArgoCD syncs** changes to cluster
8. **Progressive rollout** (canary/blue-green)
9. **Automatic rollback** on failure

### 14. Best Practices

```yaml
# Use separate repos for code and manifests
code-repo/          # Application code
manifests-repo/     # Kubernetes manifests

# Or monorepo with clear structure
monorepo/
├── apps/           # Application code
├── manifests/      # K8s manifests
└── helm-charts/    # Helm charts

# Environment promotion
main branch → dev environment
release branch → staging environment
tags → production environment

# Use Kustomize for overlays
base/              # Base manifests
overlays/
├── dev/
├── staging/
└── prod/
```

## 🎯 Hands-On Exercise

1. **Install ArgoCD** in your minikube cluster
2. **Create a Git repository** with your Kubernetes manifests
3. **Deploy an application** using ArgoCD
4. **Make a change** to the manifest and push to Git
5. **Watch ArgoCD sync** the changes automatically
6. **Implement a CI pipeline** to build Docker images
7. **Set up Argo Rollouts** for canary deployments
8. **Test rollback** functionality

## 🔍 Key Takeaways

- GitOps uses Git as the single source of truth
- ArgoCD automates deployment from Git repositories
- Sealed Secrets allow safe storage of secrets in Git
- Argo Rollouts enable sophisticated deployment strategies
- Multi-architecture builds support M2 and x86 platforms
- CI/CD pipelines automate the entire delivery process
- Automated rollbacks improve reliability

## 📖 Additional Resources

- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
- [Argo Rollouts](https://argoproj.github.io/argo-rollouts/)
- [GitOps Principles](https://www.gitops.tech/)
- [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets)

## ➡️ Next Steps

Move on to [Lesson 7](../lesson7/README.md) to learn observability and monitoring!
