# Lesson 5: Real-World Application Stack

## 🎯 Goal
Deploy a complete production-like full-stack application with Django backend, PostgreSQL database, Redis cache, Vue.js frontend, and Nginx reverse proxy.

## 📚 What You'll Learn
- Deploy Django applications on Kubernetes
- Set up PostgreSQL with persistence
- Configure Redis for caching and sessions
- Deploy Vue.js SPA (Single Page Application)
- Use Nginx as reverse proxy and static file server
- Manage secrets and configurations
- Handle database migrations with init containers
- Implement inter-service communication
- Use PersistentVolumes for stateful data

## 🛠️ Prerequisites
- Completed Lessons 1-4
- Running minikube cluster with Ingress enabled
- Understanding of Helm charts
- Basic knowledge of the tech stack (Django, Vue, Redis)

## 📝 Architecture Overview

```
                    ┌─────────────────┐
                    │  Ingress NGINX  │
                    │  myapp.local    │
                    └────────┬────────┘
                             │
                ┌────────────┴────────────┐
                │                         │
         ┌──────▼──────┐           ┌─────▼──────┐
         │   Vue.js    │           │   Django   │
         │  Frontend   │           │   Backend  │
         │  (Static)   │           │    API     │
         └─────────────┘           └─────┬──────┘
                                         │
                              ┌──────────┴──────────┐
                              │                     │
                       ┌──────▼──────┐       ┌─────▼──────┐
                       │  PostgreSQL  │       │   Redis    │
                       │   Database   │       │   Cache    │
                       └──────────────┘       └────────────┘
```

## 📝 Learning Objectives

### 1. Project Structure

```
fullstack-app/
├── Chart.yaml
├── values.yaml
├── values-dev.yaml
├── values-prod.yaml
├── docker/
│   ├── backend/
│   │   ├── Dockerfile
│   │   └── requirements.txt
│   └── frontend/
│       ├── Dockerfile
│       └── nginx.conf
└── templates/
    ├── namespace.yaml
    ├── postgres-statefulset.yaml
    ├── postgres-service.yaml
    ├── redis-deployment.yaml
    ├── redis-service.yaml
    ├── backend-deployment.yaml
    ├── backend-service.yaml
    ├── backend-configmap.yaml
    ├── backend-secret.yaml
    ├── frontend-deployment.yaml
    ├── frontend-service.yaml
    ├── frontend-configmap.yaml
    ├── ingress.yaml
    ├── persistentvolume.yaml
    └── _helpers.tpl
```

### 2. PostgreSQL StatefulSet

Create `templates/postgres-statefulset.yaml`:
```yaml
{{- if .Values.postgresql.enabled }}
apiVersion: v1
kind: Service
metadata:
  name: {{ include "fullstack-app.fullname" . }}-postgres
  labels:
    {{- include "fullstack-app.labels" . | nindent 4 }}
    app.kubernetes.io/component: database
spec:
  clusterIP: None
  ports:
  - port: 5432
    targetPort: 5432
  selector:
    {{- include "fullstack-app.selectorLabels" . | nindent 4 }}
    app.kubernetes.io/component: database
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: {{ include "fullstack-app.fullname" . }}-postgres
  labels:
    {{- include "fullstack-app.labels" . | nindent 4 }}
    app.kubernetes.io/component: database
spec:
  serviceName: {{ include "fullstack-app.fullname" . }}-postgres
  replicas: 1
  selector:
    matchLabels:
      {{- include "fullstack-app.selectorLabels" . | nindent 6 }}
      app.kubernetes.io/component: database
  template:
    metadata:
      labels:
        {{- include "fullstack-app.selectorLabels" . | nindent 8 }}
        app.kubernetes.io/component: database
    spec:
      containers:
      - name: postgres
        image: {{ .Values.postgresql.image.repository }}:{{ .Values.postgresql.image.tag }}
        ports:
        - containerPort: 5432
          name: postgres
        env:
        - name: POSTGRES_DB
          value: {{ .Values.postgresql.database }}
        - name: POSTGRES_USER
          value: {{ .Values.postgresql.username }}
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: {{ include "fullstack-app.fullname" . }}-postgres-secret
              key: password
        - name: PGDATA
          value: /var/lib/postgresql/data/pgdata
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
        resources:
          {{- toYaml .Values.postgresql.resources | nindent 10 }}
        livenessProbe:
          exec:
            command:
            - /bin/sh
            - -c
            - pg_isready -U {{ .Values.postgresql.username }}
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          exec:
            command:
            - /bin/sh
            - -c
            - pg_isready -U {{ .Values.postgresql.username }}
          initialDelaySeconds: 5
          periodSeconds: 5
  volumeClaimTemplates:
  - metadata:
      name: postgres-storage
    spec:
      accessModes: [ "ReadWriteOnce" ]
      {{- if .Values.postgresql.storageClass }}
      storageClassName: {{ .Values.postgresql.storageClass }}
      {{- end }}
      resources:
        requests:
          storage: {{ .Values.postgresql.persistence.size }}
{{- end }}
```

### 3. Redis Deployment

Create `templates/redis-deployment.yaml`:
```yaml
{{- if .Values.redis.enabled }}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "fullstack-app.fullname" . }}-redis
  labels:
    {{- include "fullstack-app.labels" . | nindent 4 }}
    app.kubernetes.io/component: cache
spec:
  replicas: {{ .Values.redis.replicaCount }}
  selector:
    matchLabels:
      {{- include "fullstack-app.selectorLabels" . | nindent 6 }}
      app.kubernetes.io/component: cache
  template:
    metadata:
      labels:
        {{- include "fullstack-app.selectorLabels" . | nindent 8 }}
        app.kubernetes.io/component: cache
    spec:
      containers:
      - name: redis
        image: {{ .Values.redis.image.repository }}:{{ .Values.redis.image.tag }}
        ports:
        - containerPort: 6379
          name: redis
        {{- if .Values.redis.password }}
        env:
        - name: REDIS_PASSWORD
          valueFrom:
            secretKeyRef:
              name: {{ include "fullstack-app.fullname" . }}-redis-secret
              key: password
        command:
        - redis-server
        - --requirepass
        - $(REDIS_PASSWORD)
        {{- end }}
        resources:
          {{- toYaml .Values.redis.resources | nindent 10 }}
        livenessProbe:
          tcpSocket:
            port: 6379
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          exec:
            command:
            - redis-cli
            - ping
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: {{ include "fullstack-app.fullname" . }}-redis
  labels:
    {{- include "fullstack-app.labels" . | nindent 4 }}
    app.kubernetes.io/component: cache
spec:
  ports:
  - port: 6379
    targetPort: 6379
  selector:
    {{- include "fullstack-app.selectorLabels" . | nindent 4 }}
    app.kubernetes.io/component: cache
{{- end }}
```

### 4. Django Backend

Create `templates/backend-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "fullstack-app.fullname" . }}-backend
  labels:
    {{- include "fullstack-app.labels" . | nindent 4 }}
    app.kubernetes.io/component: backend
spec:
  replicas: {{ .Values.backend.replicaCount }}
  selector:
    matchLabels:
      {{- include "fullstack-app.selectorLabels" . | nindent 6 }}
      app.kubernetes.io/component: backend
  template:
    metadata:
      labels:
        {{- include "fullstack-app.selectorLabels" . | nindent 8 }}
        app.kubernetes.io/component: backend
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/backend-configmap.yaml") . | sha256sum }}
        checksum/secret: {{ include (print $.Template.BasePath "/backend-secret.yaml") . | sha256sum }}
    spec:
      initContainers:
      - name: migrate
        image: {{ .Values.backend.image.repository }}:{{ .Values.backend.image.tag }}
        command:
        - python
        - manage.py
        - migrate
        - --noinput
        envFrom:
        - configMapRef:
            name: {{ include "fullstack-app.fullname" . }}-backend-config
        - secretRef:
            name: {{ include "fullstack-app.fullname" . }}-backend-secret
      - name: collectstatic
        image: {{ .Values.backend.image.repository }}:{{ .Values.backend.image.tag }}
        command:
        - python
        - manage.py
        - collectstatic
        - --noinput
        envFrom:
        - configMapRef:
            name: {{ include "fullstack-app.fullname" . }}-backend-config
        - secretRef:
            name: {{ include "fullstack-app.fullname" . }}-backend-secret
        volumeMounts:
        - name: static-files
          mountPath: /app/staticfiles
      containers:
      - name: django
        image: {{ .Values.backend.image.repository }}:{{ .Values.backend.image.tag }}
        ports:
        - containerPort: 8000
          name: http
        envFrom:
        - configMapRef:
            name: {{ include "fullstack-app.fullname" . }}-backend-config
        - secretRef:
            name: {{ include "fullstack-app.fullname" . }}-backend-secret
        volumeMounts:
        - name: static-files
          mountPath: /app/staticfiles
        resources:
          {{- toYaml .Values.backend.resources | nindent 10 }}
        livenessProbe:
          httpGet:
            path: /health/
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health/
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5
      volumes:
      - name: static-files
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: {{ include "fullstack-app.fullname" . }}-backend
  labels:
    {{- include "fullstack-app.labels" . | nindent 4 }}
    app.kubernetes.io/component: backend
spec:
  ports:
  - port: 8000
    targetPort: 8000
  selector:
    {{- include "fullstack-app.selectorLabels" . | nindent 4 }}
    app.kubernetes.io/component: backend
```

Create `templates/backend-configmap.yaml`:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "fullstack-app.fullname" . }}-backend-config
  labels:
    {{- include "fullstack-app.labels" . | nindent 4 }}
data:
  DJANGO_SETTINGS_MODULE: "myapp.settings"
  DEBUG: {{ .Values.backend.debug | quote }}
  ALLOWED_HOSTS: {{ .Values.backend.allowedHosts | quote }}
  DATABASE_HOST: {{ include "fullstack-app.fullname" . }}-postgres
  DATABASE_PORT: "5432"
  DATABASE_NAME: {{ .Values.postgresql.database }}
  DATABASE_USER: {{ .Values.postgresql.username }}
  {{- if .Values.redis.enabled }}
  REDIS_HOST: {{ include "fullstack-app.fullname" . }}-redis
  REDIS_PORT: "6379"
  CACHE_BACKEND: "django.core.cache.backends.redis.RedisCache"
  CACHE_LOCATION: "redis://{{ include "fullstack-app.fullname" . }}-redis:6379/1"
  {{- end }}
  STATIC_URL: "/static/"
  STATIC_ROOT: "/app/staticfiles"
  MEDIA_URL: "/media/"
  MEDIA_ROOT: "/app/media"
```

Create `templates/backend-secret.yaml`:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: {{ include "fullstack-app.fullname" . }}-backend-secret
  labels:
    {{- include "fullstack-app.labels" . | nindent 4 }}
type: Opaque
stringData:
  SECRET_KEY: {{ .Values.backend.secretKey | quote }}
  DATABASE_PASSWORD: {{ .Values.postgresql.password | quote }}
  {{- if .Values.redis.password }}
  REDIS_PASSWORD: {{ .Values.redis.password | quote }}
  {{- end }}
```

### 5. Vue.js Frontend

Create `templates/frontend-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "fullstack-app.fullname" . }}-frontend
  labels:
    {{- include "fullstack-app.labels" . | nindent 4 }}
    app.kubernetes.io/component: frontend
spec:
  replicas: {{ .Values.frontend.replicaCount }}
  selector:
    matchLabels:
      {{- include "fullstack-app.selectorLabels" . | nindent 6 }}
      app.kubernetes.io/component: frontend
  template:
    metadata:
      labels:
        {{- include "fullstack-app.selectorLabels" . | nindent 8 }}
        app.kubernetes.io/component: frontend
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/frontend-configmap.yaml") . | sha256sum }}
    spec:
      containers:
      - name: nginx
        image: {{ .Values.frontend.image.repository }}:{{ .Values.frontend.image.tag }}
        ports:
        - containerPort: 80
          name: http
        volumeMounts:
        - name: nginx-config
          mountPath: /etc/nginx/conf.d
        resources:
          {{- toYaml .Values.frontend.resources | nindent 10 }}
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
      volumes:
      - name: nginx-config
        configMap:
          name: {{ include "fullstack-app.fullname" . }}-frontend-config
---
apiVersion: v1
kind: Service
metadata:
  name: {{ include "fullstack-app.fullname" . }}-frontend
  labels:
    {{- include "fullstack-app.labels" . | nindent 4 }}
    app.kubernetes.io/component: frontend
spec:
  ports:
  - port: 80
    targetPort: 80
  selector:
    {{- include "fullstack-app.selectorLabels" . | nindent 4 }}
    app.kubernetes.io/component: frontend
```

Create `templates/frontend-configmap.yaml`:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "fullstack-app.fullname" . }}-frontend-config
  labels:
    {{- include "fullstack-app.labels" . | nindent 4 }}
data:
  default.conf: |
    server {
        listen 80;
        server_name {{ .Values.ingress.host }};
        root /usr/share/nginx/html;
        index index.html;

        # Gzip compression
        gzip on;
        gzip_vary on;
        gzip_min_length 1024;
        gzip_types text/plain text/css text/xml text/javascript application/x-javascript application/xml+rss application/javascript application/json;

        # Security headers
        add_header X-Frame-Options "SAMEORIGIN" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header X-XSS-Protection "1; mode=block" always;

        # Vue.js routing (SPA)
        location / {
            try_files $uri $uri/ /index.html;
        }

        # Cache static assets
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }

        # Health check
        location /health {
            access_log off;
            return 200 "healthy\n";
            add_header Content-Type text/plain;
        }
    }
```

### 6. Ingress Configuration

Create `templates/ingress.yaml`:
```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "fullstack-app.fullname" . }}
  labels:
    {{- include "fullstack-app.labels" . | nindent 4 }}
  annotations:
    {{- with .Values.ingress.annotations }}
    {{- toYaml . | nindent 4 }}
    {{- end }}
spec:
  ingressClassName: {{ .Values.ingress.className }}
  {{- if .Values.ingress.tls }}
  tls:
  {{- range .Values.ingress.tls }}
  - hosts:
    {{- range .hosts }}
    - {{ . | quote }}
    {{- end }}
    secretName: {{ .secretName }}
  {{- end }}
  {{- end }}
  rules:
  - host: {{ .Values.ingress.host }}
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: {{ include "fullstack-app.fullname" . }}-backend
            port:
              number: 8000
      - path: /admin
        pathType: Prefix
        backend:
          service:
            name: {{ include "fullstack-app.fullname" . }}-backend
            port:
              number: 8000
      - path: /static
        pathType: Prefix
        backend:
          service:
            name: {{ include "fullstack-app.fullname" . }}-backend
            port:
              number: 8000
      - path: /
        pathType: Prefix
        backend:
          service:
            name: {{ include "fullstack-app.fullname" . }}-frontend
            port:
              number: 80
{{- end }}
```

### 7. Values Configuration

Create `values.yaml`:
```yaml
# PostgreSQL
postgresql:
  enabled: true
  image:
    repository: postgres
    tag: "14-alpine"
  database: myapp
  username: admin
  password: changeme  # Override in production!
  persistence:
    size: 10Gi
  storageClass: ""
  resources:
    requests:
      memory: 256Mi
      cpu: 250m
    limits:
      memory: 512Mi
      cpu: 500m

# Redis
redis:
  enabled: true
  replicaCount: 1
  image:
    repository: redis
    tag: "7-alpine"
  password: ""  # Set for production
  resources:
    requests:
      memory: 128Mi
      cpu: 100m
    limits:
      memory: 256Mi
      cpu: 200m

# Django Backend
backend:
  replicaCount: 3
  image:
    repository: your-registry/myapp-backend
    tag: "latest"
  secretKey: "your-secret-key-here-change-in-production"
  debug: "False"
  allowedHosts: "*"
  resources:
    requests:
      memory: 256Mi
      cpu: 200m
    limits:
      memory: 512Mi
      cpu: 1000m
  autoscaling:
    enabled: true
    minReplicas: 3
    maxReplicas: 10
    targetCPUUtilizationPercentage: 70

# Vue.js Frontend
frontend:
  replicaCount: 2
  image:
    repository: your-registry/myapp-frontend
    tag: "latest"
  resources:
    requests:
      memory: 64Mi
      cpu: 50m
    limits:
      memory: 128Mi
      cpu: 200m

# Ingress
ingress:
  enabled: true
  className: nginx
  host: myapp.local
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
  tls: []
```

### 8. Docker Images

#### Backend Dockerfile

`docker/backend/Dockerfile`:
```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Create static files directory
RUN mkdir -p /app/staticfiles

# Expose port
EXPOSE 8000

# Run gunicorn
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "4", "myapp.wsgi:application"]
```

`docker/backend/requirements.txt`:
```
Django==4.2.0
djangorestframework==3.14.0
psycopg2-binary==2.9.6
redis==4.5.5
django-redis==5.2.0
gunicorn==20.1.0
python-decouple==3.8
django-cors-headers==4.0.0
```

#### Frontend Dockerfile

`docker/frontend/Dockerfile`:
```dockerfile
# Build stage
FROM node:18-alpine as build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### 9. Deploy the Stack

```bash
# Ensure minikube is running with Ingress
minikube start
minikube addons enable ingress
minikube addons enable metrics-server

# Build and load Docker images (for local development)
# Backend
docker build -t myapp-backend:latest docker/backend/
minikube image load myapp-backend:latest

# Frontend
docker build -t myapp-frontend:latest docker/frontend/
minikube image load myapp-frontend:latest

# Update your values.yaml with local image names
# Then install the chart
helm install myapp . -f values.yaml --create-namespace -n myapp

# Watch the deployment
kubectl get pods -n myapp -w

# Check all resources
kubectl get all -n myapp

# Get ingress address
kubectl get ingress -n myapp

# Add to /etc/hosts
echo "$(minikube ip) myapp.local" | sudo tee -a /etc/hosts

# Access the application
open http://myapp.local
```

### 10. Verify and Test

```bash
# Check PostgreSQL
kubectl exec -it -n myapp myapp-postgres-0 -- psql -U admin -d myapp -c "SELECT version();"

# Check Redis
kubectl exec -it -n myapp $(kubectl get pod -n myapp -l app.kubernetes.io/component=cache -o jsonpath='{.items[0].metadata.name}') -- redis-cli ping

# Check backend
kubectl logs -n myapp -l app.kubernetes.io/component=backend --tail=50

# Test backend API
curl http://myapp.local/api/health/

# Test frontend
curl http://myapp.local/

# Access Django admin
open http://myapp.local/admin

# View all logs
kubectl logs -n myapp -l app.kubernetes.io/name=fullstack-app --all-containers=true
```

### 11. Manage Secrets Properly

For production, use external secret management:

```bash
# Create Kubernetes secrets from files
kubectl create secret generic backend-secret \
  --from-literal=SECRET_KEY='your-production-secret' \
  --from-literal=DATABASE_PASSWORD='strong-password' \
  -n myapp

# Or use sealed secrets
helm install sealed-secrets sealed-secrets/sealed-secrets -n kube-system

# Or use external secrets operator
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets -n external-secrets --create-namespace
```

### 12. Monitoring and Maintenance

```bash
# Check resource usage
kubectl top pods -n myapp

# Scale components
kubectl scale deployment myapp-backend --replicas=5 -n myapp

# Update backend image
helm upgrade myapp . --set backend.image.tag=v2.0.0 -n myapp

# Check rollout status
kubectl rollout status deployment/myapp-backend -n myapp

# Rollback if needed
helm rollback myapp -n myapp

# View logs from all backend pods
kubectl logs -n myapp -l app.kubernetes.io/component=backend --all-containers=true -f

# Execute Django management commands
kubectl exec -it -n myapp $(kubectl get pod -n myapp -l app.kubernetes.io/component=backend -o jsonpath='{.items[0].metadata.name}') -- python manage.py createsuperuser
```

## 🎯 Hands-On Exercise

1. **Deploy the full stack** using the provided Helm chart
2. **Create a Django superuser** using kubectl exec
3. **Access the Django admin** panel via Ingress
4. **Test the API** endpoints from the frontend
5. **Scale the backend** to handle more load
6. **Perform a rolling update** of the backend
7. **Simulate database issues** and observe behavior
8. **Monitor resource usage** with kubectl top

## 🔍 Key Takeaways

- StatefulSets provide stable network IDs for databases
- Init containers handle setup tasks like migrations
- ConfigMaps separate configuration from code
- Secrets should never be committed to version control
- PersistentVolumes ensure data survives pod restarts
- Ingress routes traffic to appropriate services
- Health checks ensure only ready pods receive traffic

## 📖 Additional Resources

- [Django on Kubernetes](https://kubernetes.io/blog/2020/06/25/django-deploy-kubernetes/)
- [PostgreSQL StatefulSets](https://kubernetes.io/docs/tutorials/stateful-application/basic-stateful-set/)
- [Redis on Kubernetes](https://redis.io/docs/getting-started/install-stack/kubernetes/)

## ➡️ Next Steps

Move on to [Lesson 6](../lesson6/README.md) to learn CI/CD and GitOps!
