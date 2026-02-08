# Lesson 8: Disaster Recovery & Security

## 🎯 Goal
Implement comprehensive security measures and disaster recovery strategies to protect your Kubernetes cluster and applications.

## 📚 What You'll Learn
- Kubernetes security best practices
- Role-Based Access Control (RBAC)
- Pod Security Standards
- Network security with NetworkPolicies
- Secrets management with external providers
- Backup and restore with Velero
- Certificate management
- Image scanning and vulnerability detection
- Chaos engineering to test resilience

## 🛠️ Prerequisites
- Completed Lessons 1-7
- Running minikube cluster
- Applications deployed from previous lessons
- Understanding of security concepts

## 📝 Learning Objectives

### 1. Kubernetes Security Layers

```
┌─────────────────────────────────────┐
│   Code Security                     │ ← Secure code, dependencies
├─────────────────────────────────────┤
│   Container Security                │ ← Image scanning, minimal images
├─────────────────────────────────────┤
│   Pod Security                      │ ← Pod Security Standards
├─────────────────────────────────────┤
│   Network Security                  │ ← NetworkPolicies, mTLS
├─────────────────────────────────────┤
│   Authentication & Authorization    │ ← RBAC, ServiceAccounts
├─────────────────────────────────────┤
│   Cluster Security                  │ ← API server, etcd encryption
└─────────────────────────────────────┘
```

### 2. Role-Based Access Control (RBAC)

#### Create ServiceAccount

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-serviceaccount
  namespace: production
```

#### Create Role (namespace-scoped)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: production
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list"]
```

#### Create ClusterRole (cluster-wide)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: secret-reader
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get", "list"]
  # Limit to specific resources
  resourceNames: ["allowed-secret-1", "allowed-secret-2"]
```

#### RoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: production
subjects:
- kind: ServiceAccount
  name: app-serviceaccount
  namespace: production
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

#### ClusterRoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: read-secrets-global
subjects:
- kind: ServiceAccount
  name: app-serviceaccount
  namespace: production
roleRef:
  kind: ClusterRole
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io
```

#### Common RBAC Patterns

```bash
# Check RBAC permissions
kubectl auth can-i list pods --as=system:serviceaccount:production:app-serviceaccount -n production

# List all roles
kubectl get roles -A

# List all rolebindings
kubectl get rolebindings -A

# Describe role
kubectl describe role pod-reader -n production

# Create read-only user
kubectl create serviceaccount readonly-user -n production
kubectl create rolebinding readonly-binding \
  --clusterrole=view \
  --serviceaccount=production:readonly-user \
  -n production
```

### 3. Pod Security Standards

#### Pod Security Admission

Create `pss-namespace.yaml`:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

#### Secure Pod Definition

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
  namespace: production
spec:
  serviceAccountName: app-serviceaccount
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 2000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: app
    image: myapp:latest
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      runAsNonRoot: true
      runAsUser: 1000
      capabilities:
        drop:
        - ALL
    resources:
      limits:
        cpu: 500m
        memory: 512Mi
      requests:
        cpu: 100m
        memory: 128Mi
    volumeMounts:
    - name: tmp
      mountPath: /tmp
    - name: cache
      mountPath: /app/cache
  volumes:
  - name: tmp
    emptyDir: {}
  - name: cache
    emptyDir: {}
```

### 4. Network Security

#### Default Deny All Policy

```yaml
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
```

#### Allow Specific Traffic

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # Allow from frontend
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
  # Allow from ingress
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
    ports:
    - protocol: TCP
      port: 8080
  egress:
  # Allow to database
  - to:
    - podSelector:
        matchLabels:
          app: postgres
    ports:
    - protocol: TCP
      port: 5432
  # Allow to Redis
  - to:
    - podSelector:
        matchLabels:
          app: redis
    ports:
    - protocol: TCP
      port: 6379
  # Allow DNS
  - to:
    - namespaceSelector: {}
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
  # Allow HTTPS to external services
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 443
```

### 5. Secrets Management

#### HashiCorp Vault Integration

Install Vault:
```bash
helm repo add hashicorp https://helm.releases.hashicorp.com
helm install vault hashicorp/vault \
  -n vault \
  --create-namespace \
  --set server.dev.enabled=true
```

Configure Vault for Kubernetes:
```bash
# Enable Kubernetes auth
kubectl exec -it vault-0 -n vault -- vault auth enable kubernetes

# Configure Kubernetes auth
kubectl exec -it vault-0 -n vault -- vault write auth/kubernetes/config \
  kubernetes_host="https://kubernetes.default.svc:443"

# Create policy
kubectl exec -it vault-0 -n vault -- vault policy write myapp-policy - <<EOF
path "secret/data/myapp/*" {
  capabilities = ["read"]
}
EOF

# Create role
kubectl exec -it vault-0 -n vault -- vault write auth/kubernetes/role/myapp \
  bound_service_account_names=app-serviceaccount \
  bound_service_account_namespaces=production \
  policies=myapp-policy \
  ttl=24h
```

#### External Secrets Operator

```bash
# Install External Secrets Operator
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets \
  -n external-secrets \
  --create-namespace

# Create SecretStore
kubectl apply -f - <<EOF
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: vault-backend
  namespace: production
spec:
  provider:
    vault:
      server: "http://vault.vault.svc.cluster.local:8200"
      path: "secret"
      version: "v2"
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "myapp"
          serviceAccountRef:
            name: "app-serviceaccount"
EOF

# Create ExternalSecret
kubectl apply -f - <<EOF
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-secrets
  namespace: production
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: SecretStore
  target:
    name: app-secrets
    creationPolicy: Owner
  data:
  - secretKey: db-password
    remoteRef:
      key: myapp/database
      property: password
  - secretKey: api-key
    remoteRef:
      key: myapp/api
      property: key
EOF
```

### 6. Backup and Restore with Velero

Install Velero:
```bash
# Install Velero CLI
brew install velero

# For minikube, use local storage
kubectl create namespace velero

# Install Velero server
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.7.0 \
  --bucket velero-backup \
  --secret-file ./credentials-velero \
  --use-volume-snapshots=false \
  --backup-location-config region=minio,s3ForcePathStyle="true",s3Url=http://minio.velero.svc:9000

# Or for local testing with filesystem
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.7.0 \
  --bucket velero \
  --secret-file ./credentials-velero \
  --use-volume-snapshots=false \
  --backup-location-config region=minio,s3ForcePathStyle="true",s3Url=http://minio.velero.svc:9000 \
  --snapshot-location-config region=minio
```

Create backups:
```bash
# Backup entire namespace
velero backup create production-backup --include-namespaces production

# Backup specific resources
velero backup create app-backup \
  --include-namespaces production \
  --include-resources deployments,services,configmaps,secrets

# Backup with label selector
velero backup create app-backup --selector app=backend

# Schedule automatic backups
velero schedule create daily-backup \
  --schedule="0 2 * * *" \
  --include-namespaces production

# List backups
velero backup get

# Describe backup
velero backup describe production-backup

# Check backup logs
velero backup logs production-backup
```

Restore from backup:
```bash
# Restore entire backup
velero restore create --from-backup production-backup

# Restore to different namespace
velero restore create --from-backup production-backup \
  --namespace-mappings production:production-new

# Restore specific resources
velero restore create --from-backup production-backup \
  --include-resources deployments,services

# List restores
velero restore get

# Describe restore
velero restore describe production-backup-20231201
```

### 7. Certificate Management

Install cert-manager:
```bash
# Install cert-manager
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.yaml

# Verify installation
kubectl get pods -n cert-manager
```

Create ClusterIssuer:
```yaml
# Self-signed issuer (for testing)
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: selfsigned-issuer
spec:
  selfSigned: {}
---
# Let's Encrypt issuer (for production)
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: your-email@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
    - http01:
        ingress:
          class: nginx
```

Request certificate:
```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: myapp-tls
  namespace: production
spec:
  secretName: myapp-tls-secret
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
  - myapp.example.com
  - www.myapp.example.com
```

Use certificate in Ingress:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  namespace: production
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - myapp.example.com
    secretName: myapp-tls-secret
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 80
```

### 8. Image Scanning

#### Trivy for Vulnerability Scanning

```bash
# Install Trivy
brew install trivy

# Scan image
trivy image nginx:latest

# Scan with severity filter
trivy image --severity HIGH,CRITICAL nginx:latest

# Scan Kubernetes cluster
trivy k8s --report summary cluster

# Scan specific namespace
trivy k8s --report summary -n production all

# Generate HTML report
trivy image --format template --template "@contrib/html.tpl" -o report.html nginx:latest
```

#### Integrate with CI/CD

`.github/workflows/scan.yaml`:
```yaml
name: Container Scan

on:
  push:
    branches: [main]
  pull_request:

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Build image
        run: docker build -t myapp:${{ github.sha }} .

      - name: Run Trivy scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:${{ github.sha }}
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'CRITICAL,HIGH'

      - name: Upload results
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'

      - name: Fail on high vulnerabilities
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:${{ github.sha }}
          exit-code: '1'
          severity: 'CRITICAL,HIGH'
```

### 9. Admission Controllers

#### OPA Gatekeeper

Install Gatekeeper:
```bash
kubectl apply -f https://raw.githubusercontent.com/open-policy-agent/gatekeeper/master/deploy/gatekeeper.yaml
```

Create constraint template:
```yaml
apiVersion: templates.gatekeeper.sh/v1beta1
kind: ConstraintTemplate
metadata:
  name: k8srequiredlabels
spec:
  crd:
    spec:
      names:
        kind: K8sRequiredLabels
      validation:
        openAPIV3Schema:
          properties:
            labels:
              type: array
              items:
                type: string
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8srequiredlabels
        violation[{"msg": msg, "details": {"missing_labels": missing}}] {
          provided := {label | input.review.object.metadata.labels[label]}
          required := {label | label := input.parameters.labels[_]}
          missing := required - provided
          count(missing) > 0
          msg := sprintf("You must provide labels: %v", [missing])
        }
```

Create constraint:
```yaml
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLabels
metadata:
  name: must-have-owner
spec:
  match:
    kinds:
      - apiGroups: ["apps"]
        kinds: ["Deployment"]
    namespaces:
      - "production"
  parameters:
    labels: ["owner", "environment"]
```

### 10. Chaos Engineering

Install Chaos Mesh:
```bash
# Install Chaos Mesh
curl -sSL https://mirrors.chaos-mesh.org/v2.6.0/install.sh | bash

# Access Chaos Dashboard
kubectl port-forward -n chaos-mesh svc/chaos-dashboard 2333:2333
open http://localhost:2333
```

Pod Failure Chaos:
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: pod-failure
  namespace: production
spec:
  action: pod-failure
  mode: one
  duration: "30s"
  selector:
    namespaces:
      - production
    labelSelectors:
      app: backend
```

Network Chaos:
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: network-delay
  namespace: production
spec:
  action: delay
  mode: one
  selector:
    namespaces:
      - production
    labelSelectors:
      app: backend
  delay:
    latency: "100ms"
    correlation: "100"
    jitter: "0ms"
  duration: "1m"
```

Stress Chaos:
```yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: StressChaos
metadata:
  name: memory-stress
  namespace: production
spec:
  mode: one
  selector:
    namespaces:
      - production
    labelSelectors:
      app: backend
  stressors:
    memory:
      workers: 1
      size: "256MB"
  duration: "1m"
```

Run chaos experiments:
```bash
# Apply chaos
kubectl apply -f pod-failure.yaml

# Watch chaos
kubectl get podchaos -n production -w

# Check affected pods
kubectl get pods -n production -l app=backend

# Delete chaos (stop experiment)
kubectl delete podchaos pod-failure -n production
```

### 11. Security Best Practices Checklist

```yaml
✓ Use RBAC with principle of least privilege
✓ Enable Pod Security Standards (restricted profile)
✓ Never run containers as root
✓ Use read-only root filesystem
✓ Drop all capabilities, add only required ones
✓ Set resource limits and requests
✓ Use NetworkPolicies (default deny)
✓ Scan images for vulnerabilities
✓ Use minimal base images (distroless, alpine)
✓ Rotate secrets regularly
✓ Use external secret management
✓ Enable audit logging
✓ Encrypt etcd at rest
✓ Use TLS for all communications
✓ Keep Kubernetes updated
✓ Regular backups with Velero
✓ Implement admission controllers
✓ Monitor security events
✓ Regular chaos engineering tests
✓ Document disaster recovery procedures
```

### 12. Disaster Recovery Plan

Create `disaster-recovery.md`:
```markdown
# Disaster Recovery Plan

## Backup Schedule
- Full backup: Daily at 2 AM
- Incremental: Every 6 hours
- Retention: 30 days

## Recovery Procedures

### Scenario 1: Complete Cluster Failure
1. Provision new cluster
2. Install Velero
3. Restore from backup
4. Verify all services

### Scenario 2: Namespace Deletion
1. velero restore create --from-backup latest
2. Verify resources
3. Check application health

### Scenario 3: Data Corruption
1. Scale down affected services
2. Restore PVCs from snapshots
3. Restart services
4. Verify data integrity

## RTO/RPO
- RTO (Recovery Time Objective): 1 hour
- RPO (Recovery Point Objective): 6 hours

## Contacts
- On-call engineer: ...
- Backup admin: ...
```

## 🎯 Hands-On Exercise

1. **Implement RBAC** with ServiceAccounts and Roles
2. **Apply Pod Security Standards** to production namespace
3. **Create NetworkPolicies** to restrict traffic
4. **Set up Velero** and create backup schedule
5. **Install cert-manager** and request certificates
6. **Scan images** for vulnerabilities with Trivy
7. **Run chaos experiments** to test resilience
8. **Document** disaster recovery procedures

## 🔍 Key Takeaways

- Security must be implemented at every layer
- RBAC provides fine-grained access control
- Pod Security Standards enforce security baselines
- NetworkPolicies act as firewall rules
- Regular backups are essential for disaster recovery
- Chaos engineering validates resilience
- Vulnerability scanning prevents security issues
- Automation improves security consistency

## 📖 Additional Resources

- [Kubernetes Security Best Practices](https://kubernetes.io/docs/concepts/security/)
- [RBAC Documentation](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Velero Documentation](https://velero.io/docs/)
- [Chaos Mesh](https://chaos-mesh.org/)

## ➡️ Next Steps

Move on to [Lesson 9](../lesson9/README.md) to learn advanced Kubernetes topics!
