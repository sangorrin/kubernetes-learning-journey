# Lesson 3: Production-Ready Architecture

## 🎯 Goal
Build scalable, resilient, and production-grade Kubernetes architectures with proper networking, load balancing, and auto-scaling.

## 📚 What You'll Learn
- Implement production-grade networking with Ingress
- Set up Network Policies (firewall rules)
- Deploy highly available applications with replicas
- Configure auto-scaling (HPA)
- Use different workload types (StatefulSet, DaemonSet, Job)
- Implement health checks and rolling updates
- Scale and debug complex multi-tier applications

## 🛠️ Prerequisites
- Completed Lessons 1 and 2
- Running minikube cluster
- Understanding of Services and Deployments

## 📝 Learning Objectives

### 1. Advanced Networking

#### Service Types

**ClusterIP (Default)**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
  - port: 8080
    targetPort: 8080
```

**NodePort**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-nodeport
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080  # Optional: 30000-32767
```

**LoadBalancer**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: app-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
```

#### Ingress Controller

Enable Ingress in Minikube:
```bash
# Enable Ingress addon
minikube addons enable ingress

# Verify Ingress controller is running
kubectl get pods -n ingress-nginx

# Wait for it to be ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

Create `ingress-example.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: myapp.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: backend-service
            port:
              number: 8080
```

Test Ingress:
```bash
# Apply ingress
kubectl apply -f ingress-example.yaml

# Get ingress info
kubectl get ingress
kubectl describe ingress app-ingress

# Add to /etc/hosts
echo "$(minikube ip) myapp.local" | sudo tee -a /etc/hosts

# Test (might take a minute for Ingress to be ready)
curl http://myapp.local
```

#### Network Policies (Firewall)

Enable network policy in Minikube:
```bash
minikube start --cni=calico
# Or if already running:
minikube delete && minikube start --cni=calico
```

Create `network-policy.yaml`:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-network-policy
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
          tier: frontend
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to:
    - podSelector:
        matchLabels:
          tier: database
    ports:
    - protocol: TCP
      port: 5432
  - to:  # Allow DNS
    - namespaceSelector: {}
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
```

Deny all traffic by default:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

### 2. High Availability & Replicas

#### Multi-Replica Deployment

Create `ha-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  labels:
    app: web
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
        version: v1
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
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
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels:
                  app: web
              topologyKey: kubernetes.io/hostname
```

#### Pod Disruption Budget

Create `pdb.yaml`:
```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-app-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
```

### 3. Health Checks

#### Liveness Probe (Restart unhealthy pods)

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
    httpHeaders:
    - name: Custom-Header
      value: Awesome
  initialDelaySeconds: 15
  periodSeconds: 10
  timeoutSeconds: 5
  failureThreshold: 3
```

#### Readiness Probe (Remove from load balancer when not ready)

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
  successThreshold: 1
  failureThreshold: 3
```

#### Startup Probe (For slow-starting applications)

```yaml
startupProbe:
  httpGet:
    path: /startup
    port: 8080
  initialDelaySeconds: 0
  periodSeconds: 10
  failureThreshold: 30  # 30 * 10 = 300s (5 minutes)
```

#### Different Probe Types

```yaml
# TCP Socket
livenessProbe:
  tcpSocket:
    port: 8080
  initialDelaySeconds: 15
  periodSeconds: 20

# Exec Command
livenessProbe:
  exec:
    command:
    - cat
    - /tmp/healthy
  initialDelaySeconds: 5
  periodSeconds: 5
```

### 4. Auto-Scaling

#### Horizontal Pod Autoscaler (HPA)

Enable metrics-server:
```bash
minikube addons enable metrics-server
kubectl get deployment metrics-server -n kube-system
```

Create `hpa.yaml`:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-app
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 50
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 30
      - type: Pods
        value: 2
        periodSeconds: 60
      selectPolicy: Max
```

Create deployment with HPA:
```bash
kubectl apply -f ha-deployment.yaml
kubectl apply -f hpa.yaml

# Check HPA status
kubectl get hpa
kubectl describe hpa web-app-hpa

# Watch HPA in action
kubectl get hpa -w
```

Load test to trigger scaling:
```bash
# Install hey (HTTP load generator)
brew install hey

# Generate load
kubectl run load-generator --image=busybox --restart=Never -- /bin/sh -c "while true; do wget -q -O- http://web-app-service; done"

# Watch pods scale
kubectl get pods -w

# Check HPA
kubectl get hpa -w
```

Manual scaling:
```bash
# Scale manually
kubectl scale deployment web-app --replicas=5

# Check status
kubectl get deployment web-app
kubectl get pods -l app=web
```

### 5. Different Workload Types

#### StatefulSet (For Stateful Applications)

Create `statefulset-example.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-headless
spec:
  clusterIP: None
  selector:
    app: nginx-stateful
  ports:
  - port: 80
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: nginx-stateful
spec:
  serviceName: nginx-headless
  replicas: 3
  selector:
    matchLabels:
      app: nginx-stateful
  template:
    metadata:
      labels:
        app: nginx-stateful
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
        volumeMounts:
        - name: www
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 1Gi
```

Commands:
```bash
kubectl apply -f statefulset-example.yaml

# Notice ordered naming: nginx-stateful-0, nginx-stateful-1, nginx-stateful-2
kubectl get pods -l app=nginx-stateful -w

# Each pod gets its own PVC
kubectl get pvc

# StatefulSet DNS: <pod-name>.<service-name>.<namespace>.svc.cluster.local
kubectl run debug --image=busybox -it --rm -- nslookup nginx-stateful-0.nginx-headless
```

#### DaemonSet (One pod per node)

Create `daemonset-example.yaml`:
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: logging-agent
  labels:
    app: logging
spec:
  selector:
    matchLabels:
      app: logging
  template:
    metadata:
      labels:
        app: logging
    spec:
      containers:
      - name: fluentd
        image: fluentd:latest
        resources:
          limits:
            memory: 200Mi
          requests:
            cpu: 100m
            memory: 200Mi
        volumeMounts:
        - name: varlog
          mountPath: /var/log
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
```

#### Job (Run to completion)

Create `job-example.yaml`:
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: batch-job
spec:
  completions: 5
  parallelism: 2
  backoffLimit: 4
  template:
    spec:
      containers:
      - name: processor
        image: perl:5.34
        command: ["perl", "-Mbignum=bpi", "-wle", "print bpi(2000)"]
      restartPolicy: Never
```

#### CronJob (Scheduled jobs)

Create `cronjob-example.yaml`:
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup-job
spec:
  schedule: "0 2 * * *"  # Every day at 2 AM
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: busybox
            command:
            - /bin/sh
            - -c
            - echo "Running backup at $(date)"
          restartPolicy: OnFailure
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
```

### 6. Complete Multi-Tier Architecture

Create `production-app.yaml`:
```yaml
# Namespace
apiVersion: v1
kind: Namespace
metadata:
  name: production
---
# PostgreSQL StatefulSet
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: production
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
  - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: production
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
        tier: database
    spec:
      containers:
      - name: postgres
        image: postgres:14
        ports:
        - containerPort: 5432
        env:
        - name: POSTGRES_DB
          value: myapp
        - name: POSTGRES_USER
          value: admin
        - name: POSTGRES_PASSWORD
          value: password123  # Use Secrets in real production!
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: postgres-storage
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 5Gi
---
# Backend API
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
        tier: backend
    spec:
      containers:
      - name: api
        image: your-backend-image:latest
        ports:
        - containerPort: 8080
        env:
        - name: DATABASE_HOST
          value: postgres.production.svc.cluster.local
        - name: DATABASE_PORT
          value: "5432"
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 1000m
            memory: 512Mi
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: production
spec:
  selector:
    app: backend
  ports:
  - port: 8080
    targetPort: 8080
---
# Frontend
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: production
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
        tier: frontend
    spec:
      containers:
      - name: web
        image: your-frontend-image:latest
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
  namespace: production
spec:
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 80
---
# Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: myapp.local
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: backend
            port:
              number: 8080
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 80
---
# Network Policy - Backend
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-policy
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
          tier: frontend
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to:
    - podSelector:
        matchLabels:
          tier: database
    ports:
    - protocol: TCP
      port: 5432
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: UDP
      port: 53
---
# HPA for Backend
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: backend
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

Deploy:
```bash
kubectl apply -f production-app.yaml

# Monitor deployment
kubectl get all -n production
kubectl get hpa -n production -w
```

### 7. Scaling Operations

```bash
# Manual scaling
kubectl scale deployment backend --replicas=5 -n production

# Check rollout status
kubectl rollout status deployment/backend -n production

# Update image (rolling update)
kubectl set image deployment/backend api=your-backend-image:v2 -n production

# Watch rollout
kubectl rollout status deployment/backend -n production

# Check rollout history
kubectl rollout history deployment/backend -n production

# Rollback to previous version
kubectl rollout undo deployment/backend -n production

# Rollback to specific revision
kubectl rollout undo deployment/backend --to-revision=2 -n production

# Pause rollout
kubectl rollout pause deployment/backend -n production

# Resume rollout
kubectl rollout resume deployment/backend -n production
```

### 8. Debugging Production Architecture

```bash
# Check all resources
kubectl get all -n production

# Check endpoints (ensure service is routing correctly)
kubectl get endpoints -n production

# Test internal connectivity
kubectl run debug -it --rm --image=busybox -n production -- sh
# Inside pod:
wget -O- http://backend:8080/health
nslookup backend

# Check ingress
kubectl describe ingress app-ingress -n production

# View network policies
kubectl get networkpolicies -n production
kubectl describe networkpolicy backend-policy -n production

# Test network policy (should fail if policy is working)
kubectl run unauthorized-pod -it --rm --image=busybox -n production -- wget -O- http://backend:8080

# Check HPA metrics
kubectl get hpa -n production
kubectl describe hpa backend-hpa -n production

# Top pods by resource usage
kubectl top pods -n production --sort-by=memory
kubectl top pods -n production --sort-by=cpu
```

## 🎯 Hands-On Exercise

1. **Deploy the complete production architecture**
2. **Configure Ingress** with custom domain
3. **Apply Network Policies** and test restrictions
4. **Set up HPA** and trigger auto-scaling with load
5. **Perform rolling update** with zero downtime
6. **Simulate pod failure** and verify HA works
7. **Scale manually** and observe behavior
8. **Debug connectivity** between tiers

## 🔍 Key Takeaways

- Ingress provides layer 7 load balancing and routing
- Network Policies act as a firewall at the pod level
- Multiple replicas ensure high availability
- HPA automatically scales based on metrics
- Health checks prevent traffic to unhealthy pods
- StatefulSets provide stable network identity and storage
- Rolling updates enable zero-downtime deployments
- Resource requests/limits are crucial for stability

## 📖 Additional Resources

- [Kubernetes Networking](https://kubernetes.io/docs/concepts/services-networking/)
- [Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Horizontal Pod Autoscaler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)

## ➡️ Next Steps

Move on to [Lesson 4](../lesson4/README.md) to learn Helm and template management!
