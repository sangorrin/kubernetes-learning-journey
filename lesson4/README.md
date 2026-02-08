# Lesson 4: Helm - The Kubernetes Package Manager

## 🎯 Goal
Master Helm to manage complex Kubernetes applications with reusable, templated, and environment-specific configurations.

## 📚 What You'll Learn
- Install and configure Helm
- Understand Helm concepts (Charts, Releases, Values)
- Create custom Helm charts
- Use templating with conditionals and loops
- Manage multiple environments (dev, staging, prod)
- Use public Helm repositories
- Debug and troubleshoot Helm charts

## 🛠️ Prerequisites
- Completed Lessons 1-3
- Running minikube cluster
- Understanding of Kubernetes YAML manifests

## 📝 Learning Objectives

### 1. Install Helm

```bash
# Install Helm on Mac M2
brew install helm

# Verify installation
helm version

# Add common Helm repositories
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add stable https://charts.helm.sh/stable
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx

# Update repositories
helm repo update

# List repositories
helm repo list

# Search for charts
helm search repo nginx
helm search repo postgres
```

### 2. Helm Concepts

#### Chart Structure
```
mychart/
├── Chart.yaml          # Chart metadata
├── values.yaml         # Default configuration values
├── charts/             # Chart dependencies
├── templates/          # Kubernetes manifest templates
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── _helpers.tpl    # Template helpers
│   └── NOTES.txt       # Post-install notes
└── .helmignore         # Files to ignore
```

#### Key Terms
- **Chart**: Package of Kubernetes resources
- **Release**: Instance of a chart running in cluster
- **Repository**: Collection of charts
- **Values**: Configuration parameters

### 3. Using Existing Charts

```bash
# Search for a chart
helm search repo postgresql

# Show chart information
helm show chart bitnami/postgresql
helm show values bitnami/postgresql

# Install a chart
helm install my-postgres bitnami/postgresql

# Install with custom values
helm install my-postgres bitnami/postgresql \
  --set auth.postgresPassword=secretpassword \
  --set primary.persistence.size=10Gi

# Install with values file
cat > postgres-values.yaml <<EOF
auth:
  postgresPassword: secretpassword
  database: myapp
primary:
  persistence:
    size: 10Gi
  resources:
    requests:
      memory: 256Mi
      cpu: 250m
EOF

helm install my-postgres bitnami/postgresql -f postgres-values.yaml

# List releases
helm list
helm list --all-namespaces

# Get release status
helm status my-postgres

# Get release values
helm get values my-postgres

# Get manifest
helm get manifest my-postgres

# Upgrade release
helm upgrade my-postgres bitnami/postgresql -f postgres-values.yaml

# Rollback release
helm rollback my-postgres 1

# Uninstall release
helm uninstall my-postgres
```

### 4. Creating Your First Chart

```bash
# Create a new chart
helm create myapp

# This generates the basic structure
ls -la myapp/
```

#### Chart.yaml

Edit `myapp/Chart.yaml`:
```yaml
apiVersion: v2
name: myapp
description: A Helm chart for my application
type: application
version: 1.0.0
appVersion: "1.0.0"
keywords:
  - web
  - application
maintainers:
  - name: Your Name
    email: you@example.com
```

#### values.yaml

Edit `myapp/values.yaml`:
```yaml
# Default values for myapp
replicaCount: 3

image:
  repository: nginx
  pullPolicy: IfNotPresent
  tag: "1.21"

imagePullSecrets: []
nameOverride: ""
fullnameOverride: ""

serviceAccount:
  create: true
  annotations: {}
  name: ""

podAnnotations: {}

podSecurityContext: {}

securityContext: {}

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  className: "nginx"
  annotations: {}
  hosts:
    - host: myapp.local
      paths:
        - path: /
          pathType: Prefix
  tls: []

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 100m
    memory: 128Mi

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
  targetMemoryUtilizationPercentage: 80

nodeSelector: {}

tolerations: []

affinity: {}

# Custom application configs
app:
  environment: production
  logLevel: info
  database:
    host: postgres
    port: 5432
    name: myapp
  redis:
    enabled: true
    host: redis
    port: 6379
```

### 5. Template Basics

#### templates/deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "myapp.fullname" . }}
  labels:
    {{- include "myapp.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "myapp.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      {{- with .Values.podAnnotations }}
      annotations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      labels:
        {{- include "myapp.selectorLabels" . | nindent 8 }}
    spec:
      {{- with .Values.imagePullSecrets }}
      imagePullSecrets:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      serviceAccountName: {{ include "myapp.serviceAccountName" . }}
      securityContext:
        {{- toYaml .Values.podSecurityContext | nindent 8 }}
      containers:
      - name: {{ .Chart.Name }}
        securityContext:
          {{- toYaml .Values.securityContext | nindent 12 }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
        imagePullPolicy: {{ .Values.image.pullPolicy }}
        ports:
        - name: http
          containerPort: 80
          protocol: TCP
        env:
        - name: ENVIRONMENT
          value: {{ .Values.app.environment }}
        - name: LOG_LEVEL
          value: {{ .Values.app.logLevel }}
        - name: DATABASE_HOST
          value: {{ .Values.app.database.host }}
        - name: DATABASE_PORT
          value: {{ .Values.app.database.port | quote }}
        {{- if .Values.app.redis.enabled }}
        - name: REDIS_HOST
          value: {{ .Values.app.redis.host }}
        - name: REDIS_PORT
          value: {{ .Values.app.redis.port | quote }}
        {{- end }}
        livenessProbe:
          httpGet:
            path: /
            port: http
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: http
          initialDelaySeconds: 5
          periodSeconds: 5
        resources:
          {{- toYaml .Values.resources | nindent 12 }}
      {{- with .Values.nodeSelector }}
      nodeSelector:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.affinity }}
      affinity:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.tolerations }}
      tolerations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
```

#### templates/_helpers.tpl

```yaml
{{/*
Expand the name of the chart.
*/}}
{{- define "myapp.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Create a default fully qualified app name.
*/}}
{{- define "myapp.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}

{{/*
Create chart name and version as used by the chart label.
*/}}
{{- define "myapp.chart" -}}
{{- printf "%s-%s" .Chart.Name .Chart.Version | replace "+" "_" | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Common labels
*/}}
{{- define "myapp.labels" -}}
helm.sh/chart: {{ include "myapp.chart" . }}
{{ include "myapp.selectorLabels" . }}
{{- if .Chart.AppVersion }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
{{- end }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{/*
Selector labels
*/}}
{{- define "myapp.selectorLabels" -}}
app.kubernetes.io/name: {{ include "myapp.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}

{{/*
Create the name of the service account to use
*/}}
{{- define "myapp.serviceAccountName" -}}
{{- if .Values.serviceAccount.create }}
{{- default (include "myapp.fullname" .) .Values.serviceAccount.name }}
{{- else }}
{{- default "default" .Values.serviceAccount.name }}
{{- end }}
{{- end }}
```

### 6. Advanced Templating

#### Conditionals

```yaml
# If statement
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
# ...
{{- end }}

# If-else
{{- if eq .Values.app.environment "production" }}
replicas: 5
{{- else }}
replicas: 2
{{- end }}

# Multiple conditions
{{- if and .Values.ingress.enabled (not .Values.ingress.tls) }}
# Enable HTTP only
{{- end }}

{{- if or (eq .Values.env "dev") (eq .Values.env "staging") }}
# Development settings
{{- end }}
```

#### Loops

```yaml
# Range over list
{{- range .Values.environments }}
- name: {{ . }}
{{- end }}

# Range over map
{{- range $key, $value := .Values.configMap }}
{{ $key }}: {{ $value }}
{{- end }}

# Range with index
{{- range $index, $env := .Values.environments }}
{{ $index }}: {{ $env }}
{{- end }}
```

#### Functions

```yaml
# String functions
{{ .Values.name | upper }}
{{ .Values.name | lower }}
{{ .Values.name | title }}
{{ .Values.name | quote }}
{{ .Values.name | trunc 10 }}
{{ .Values.name | trim }}
{{ .Values.name | replace "old" "new" }}

# Default value
{{ .Values.name | default "default-name" }}

# Type conversion
{{ .Values.port | toString }}
{{ .Values.count | int }}

# YAML/JSON
{{- toYaml .Values.resources | nindent 12 }}
{{- toJson .Values.config }}

# Include templates
{{- include "myapp.labels" . | nindent 4 }}
```

### 7. Environment-Specific Values

#### values-dev.yaml
```yaml
replicaCount: 1

image:
  tag: "dev"

app:
  environment: development
  logLevel: debug
  database:
    host: postgres-dev

resources:
  limits:
    cpu: 200m
    memory: 256Mi
  requests:
    cpu: 50m
    memory: 64Mi

ingress:
  enabled: true
  hosts:
    - host: myapp-dev.local
      paths:
        - path: /
          pathType: Prefix
```

#### values-staging.yaml
```yaml
replicaCount: 2

image:
  tag: "staging"

app:
  environment: staging
  logLevel: info
  database:
    host: postgres-staging

resources:
  limits:
    cpu: 300m
    memory: 384Mi
  requests:
    cpu: 100m
    memory: 128Mi

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 5
```

#### values-prod.yaml
```yaml
replicaCount: 5

image:
  tag: "1.0.0"

app:
  environment: production
  logLevel: warn
  database:
    host: postgres-prod

resources:
  limits:
    cpu: 1000m
    memory: 1Gi
  requests:
    cpu: 200m
    memory: 256Mi

autoscaling:
  enabled: true
  minReplicas: 5
  maxReplicas: 20

podDisruptionBudget:
  enabled: true
  minAvailable: 3
```

### 8. Helm Commands

#### Install/Upgrade
```bash
# Lint chart (validate)
helm lint myapp/

# Dry run (see what would be deployed)
helm install myapp ./myapp --dry-run --debug

# Template (render templates locally)
helm template myapp ./myapp

# Install with specific values
helm install myapp-dev ./myapp -f myapp/values-dev.yaml

# Install to specific namespace
helm install myapp-dev ./myapp -f myapp/values-dev.yaml -n development --create-namespace

# Upgrade or install
helm upgrade --install myapp-dev ./myapp -f myapp/values-dev.yaml -n development

# Upgrade with wait
helm upgrade myapp-dev ./myapp -f myapp/values-dev.yaml --wait --timeout 5m

# Override specific values
helm install myapp ./myapp --set replicaCount=3 --set image.tag=latest
```

#### Debug and Troubleshoot
```bash
# Get computed values
helm get values myapp-dev -n development

# Get all values (including defaults)
helm get values myapp-dev -n development --all

# Get manifest
helm get manifest myapp-dev -n development

# Get release history
helm history myapp-dev -n development

# Rollback to previous
helm rollback myapp-dev -n development

# Rollback to specific revision
helm rollback myapp-dev 2 -n development

# Show chart values schema
helm show values ./myapp

# Describe chart
helm show chart ./myapp

# Show all information
helm show all ./myapp
```

### 9. Chart Dependencies

#### Chart.yaml with dependencies
```yaml
apiVersion: v2
name: fullstack-app
version: 1.0.0
dependencies:
  - name: postgresql
    version: "12.1.2"
    repository: "https://charts.bitnami.com/bitnami"
    condition: postgresql.enabled
    tags:
      - database
  - name: redis
    version: "17.8.0"
    repository: "https://charts.bitnami.com/bitnami"
    condition: redis.enabled
    tags:
      - cache
```

#### Managing dependencies
```bash
# Download dependencies
helm dependency update ./fullstack-app

# List dependencies
helm dependency list ./fullstack-app

# Build dependencies
helm dependency build ./fullstack-app
```

#### Override dependency values
```yaml
# values.yaml
postgresql:
  enabled: true
  auth:
    database: myapp
    username: admin
    password: secret
  primary:
    persistence:
      size: 10Gi

redis:
  enabled: true
  auth:
    enabled: false
  replica:
    replicaCount: 2
```

### 10. Packaging and Sharing

```bash
# Package chart
helm package ./myapp

# This creates: myapp-1.0.0.tgz

# Install from package
helm install myapp myapp-1.0.0.tgz

# Create index for chart repository
helm repo index .

# Serve local repository (for testing)
helm serve

# Push to OCI registry (e.g., Docker Hub)
helm push myapp-1.0.0.tgz oci://registry.example.com/charts
```

### 11. Helmfile (Multi-Chart Management)

Install Helmfile:
```bash
brew install helmfile
```

Create `helmfile.yaml`:
```yaml
repositories:
  - name: bitnami
    url: https://charts.bitnami.com/bitnami

releases:
  - name: postgres
    namespace: database
    createNamespace: true
    chart: bitnami/postgresql
    version: 12.1.2
    values:
      - auth:
          database: myapp
          username: admin
        primary:
          persistence:
            size: 10Gi

  - name: redis
    namespace: cache
    createNamespace: true
    chart: bitnami/redis
    version: 17.8.0
    values:
      - auth:
          enabled: false

  - name: backend
    namespace: production
    createNamespace: true
    chart: ./myapp
    values:
      - values-prod.yaml
      - replicaCount: 5
    needs:
      - database/postgres
      - cache/redis

  - name: frontend
    namespace: production
    chart: ./myapp-frontend
    values:
      - values-prod.yaml
    needs:
      - production/backend
```

Commands:
```bash
# Sync all releases
helmfile sync

# Apply changes
helmfile apply

# List releases
helmfile list

# Destroy all releases
helmfile destroy
```

### 12. Complete Example: Multi-Environment App

Project structure:
```
my-helm-app/
├── Chart.yaml
├── values.yaml
├── values-dev.yaml
├── values-staging.yaml
├── values-prod.yaml
├── environments/
│   ├── dev/
│   │   └── secrets.yaml
│   ├── staging/
│   │   └── secrets.yaml
│   └── prod/
│       └── secrets.yaml
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── hpa.yaml
    ├── configmap.yaml
    ├── secret.yaml
    ├── _helpers.tpl
    └── NOTES.txt
```

Deploy to different environments:
```bash
# Development
helm upgrade --install myapp-dev ./my-helm-app \
  -f my-helm-app/values-dev.yaml \
  -f my-helm-app/environments/dev/secrets.yaml \
  -n development \
  --create-namespace

# Staging
helm upgrade --install myapp-staging ./my-helm-app \
  -f my-helm-app/values-staging.yaml \
  -f my-helm-app/environments/staging/secrets.yaml \
  -n staging \
  --create-namespace

# Production
helm upgrade --install myapp-prod ./my-helm-app \
  -f my-helm-app/values-prod.yaml \
  -f my-helm-app/environments/prod/secrets.yaml \
  -n production \
  --create-namespace \
  --wait \
  --timeout 10m
```

## 🎯 Hands-On Exercise

1. **Create a Helm chart** for the multi-tier app from Lesson 3
2. **Add templating** with conditionals for different features
3. **Create values files** for dev, staging, and prod
4. **Deploy to multiple namespaces** using different values
5. **Add chart dependencies** (PostgreSQL, Redis)
6. **Implement rolling updates** by changing image tags
7. **Test rollback** to previous version
8. **Package your chart** and install from the package

## 🔍 Key Takeaways

- Helm simplifies complex Kubernetes deployments
- Templates enable DRY (Don't Repeat Yourself) configurations
- Values files manage environment-specific settings
- Dependencies allow composing multiple charts
- Releases can be easily upgraded and rolled back
- Helmfile manages multiple charts as a stack

## 📖 Additional Resources

- [Helm Documentation](https://helm.sh/docs/)
- [Chart Best Practices](https://helm.sh/docs/chart_best_practices/)
- [Helm Template Guide](https://helm.sh/docs/chart_template_guide/)
- [Artifact Hub](https://artifacthub.io/) - Find public Helm charts

## ➡️ Next Steps

Move on to [Lesson 5](../lesson5/README.md) to deploy real-world application stacks!
