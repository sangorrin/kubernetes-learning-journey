# Lesson 9: Advanced Kubernetes Topics

## 🎯 Goal
Master advanced Kubernetes concepts including multi-tenancy, service mesh, custom resources, operators, and performance optimization.

## 📚 What You'll Learn
- Multi-tenancy with namespaces and resource quotas
- Service mesh architecture with Istio
- Custom Resource Definitions (CRDs)
- Kubernetes Operators
- Advanced scheduling (affinity, taints, tolerations)
- Performance tuning and optimization
- Storage classes and dynamic provisioning
- Init containers and sidecar patterns

## 🛠️ Prerequisites
- Completed Lessons 1-8
- Running minikube cluster
- Strong understanding of core Kubernetes concepts
- Familiarity with YAML and Go (for operators)

## 📝 Learning Objectives

### 1. Multi-Tenancy and Resource Management

#### Resource Quotas

Create `resource-quota.yaml`:
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-quota
  namespace: team-a
spec:
  hard:
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi
    persistentvolumeclaims: "5"
    pods: "20"
    services: "10"
    services.loadbalancers: "2"
    services.nodeports: "0"
```

#### LimitRange

Create `limit-range.yaml`:
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: resource-limits
  namespace: team-a
spec:
  limits:
  # Pod limits
  - max:
      cpu: "4"
      memory: 8Gi
    min:
      cpu: 100m
      memory: 128Mi
    type: Pod
  # Container limits
  - default:
      cpu: 500m
      memory: 512Mi
    defaultRequest:
      cpu: 100m
      memory: 128Mi
    max:
      cpu: "2"
      memory: 4Gi
    min:
      cpu: 50m
      memory: 64Mi
    type: Container
  # PVC limits
  - max:
      storage: 10Gi
    min:
      storage: 1Gi
    type: PersistentVolumeClaim
```

#### Priority Classes

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000000
globalDefault: false
description: "High priority class for critical services"
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: low-priority
value: 100
globalDefault: false
description: "Low priority class for batch jobs"
```

Use in pod:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: critical-app
spec:
  priorityClassName: high-priority
  containers:
  - name: app
    image: myapp:latest
```

#### Multi-Tenant Namespace Setup

```bash
# Create tenant namespaces
kubectl create namespace team-a
kubectl create namespace team-b

# Apply resource quotas
kubectl apply -f resource-quota.yaml -n team-a
kubectl apply -f resource-quota.yaml -n team-b

# Apply limit ranges
kubectl apply -f limit-range.yaml -n team-a
kubectl apply -f limit-range.yaml -n team-b

# Create RBAC for teams
kubectl create serviceaccount team-a-sa -n team-a
kubectl create rolebinding team-a-admin \
  --clusterrole=admin \
  --serviceaccount=team-a:team-a-sa \
  -n team-a

# View resource usage
kubectl describe resourcequota team-quota -n team-a
kubectl describe limits resource-limits -n team-a
```

### 2. Service Mesh with Istio

Install Istio:
```bash
# Download Istio
curl -L https://istio.io/downloadIstio | sh -
cd istio-*
export PATH=$PWD/bin:$PATH

# Install Istio
istioctl install --set profile=demo -y

# Enable sidecar injection for namespace
kubectl label namespace production istio-injection=enabled

# Verify installation
kubectl get pods -n istio-system
```

#### Deploy Application with Istio

```yaml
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
      version: v1
  template:
    metadata:
      labels:
        app: backend
        version: v1
    spec:
      containers:
      - name: backend
        image: myapp-backend:v1
        ports:
        - containerPort: 8080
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
```

#### VirtualService (Routing)

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: backend
  namespace: production
spec:
  hosts:
  - backend
  http:
  # Canary deployment: 90% v1, 10% v2
  - match:
    - headers:
        user-type:
          exact: tester
    route:
    - destination:
        host: backend
        subset: v2
  - route:
    - destination:
        host: backend
        subset: v1
      weight: 90
    - destination:
        host: backend
        subset: v2
      weight: 10
```

#### DestinationRule (Load Balancing)

```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: backend
  namespace: production
spec:
  host: backend
  trafficPolicy:
    loadBalancer:
      simple: LEAST_REQUEST
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
        maxRequestsPerConnection: 5
    outlierDetection:
      consecutiveErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
```

#### Gateway (Ingress)

```yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: myapp-gateway
  namespace: production
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "myapp.example.com"
  - port:
      number: 443
      name: https
      protocol: HTTPS
    tls:
      mode: SIMPLE
      credentialName: myapp-tls
    hosts:
    - "myapp.example.com"
---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: myapp
  namespace: production
spec:
  hosts:
  - "myapp.example.com"
  gateways:
  - myapp-gateway
  http:
  - match:
    - uri:
        prefix: /api
    route:
    - destination:
        host: backend
        port:
          number: 8080
  - route:
    - destination:
        host: frontend
        port:
          number: 80
```

#### Mutual TLS

```yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT
```

#### Circuit Breaking

```yaml
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: backend-circuit-breaker
  namespace: production
spec:
  host: backend
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 10
        maxRequestsPerConnection: 2
    outlierDetection:
      consecutiveErrors: 5
      interval: 30s
      baseEjectionTime: 30s
```

### 3. Custom Resource Definitions (CRDs)

Create a custom resource:

`myapp-crd.yaml`:
```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: myapps.example.com
spec:
  group: example.com
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              replicas:
                type: integer
                minimum: 1
                maximum: 10
              image:
                type: string
              environment:
                type: string
                enum: ["dev", "staging", "prod"]
              resources:
                type: object
                properties:
                  cpu:
                    type: string
                  memory:
                    type: string
          status:
            type: object
            properties:
              phase:
                type: string
              message:
                type: string
    subresources:
      status: {}
  scope: Namespaced
  names:
    plural: myapps
    singular: myapp
    kind: MyApp
    shortNames:
    - ma
```

Create custom resource instance:
```yaml
apiVersion: example.com/v1
kind: MyApp
metadata:
  name: demo-app
  namespace: production
spec:
  replicas: 3
  image: myapp:v1.0.0
  environment: prod
  resources:
    cpu: "500m"
    memory: "512Mi"
```

Use:
```bash
# Apply CRD
kubectl apply -f myapp-crd.yaml

# Create instance
kubectl apply -f myapp-instance.yaml

# List custom resources
kubectl get myapps -n production

# Describe
kubectl describe myapp demo-app -n production
```

### 4. Kubernetes Operators

#### Operator Framework

Install Operator SDK:
```bash
# Install Operator SDK
brew install operator-sdk

# Create operator project
operator-sdk init --domain example.com --repo github.com/yourusername/myapp-operator

# Create API
operator-sdk create api --group apps --version v1 --kind MyApp --resource --controller

# Implement reconciliation logic in controllers/myapp_controller.go
```

#### Sample Operator Logic

`controllers/myapp_controller.go`:
```go
func (r *MyAppReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    log := log.FromContext(ctx)

    // Fetch MyApp instance
    myapp := &appsv1.MyApp{}
    err := r.Get(ctx, req.NamespacedName, myapp)
    if err != nil {
        return ctrl.Result{}, client.IgnoreNotFound(err)
    }

    // Create Deployment
    deployment := &appsv1.Deployment{
        ObjectMeta: metav1.ObjectMeta{
            Name:      myapp.Name,
            Namespace: myapp.Namespace,
        },
        Spec: appsv1.DeploymentSpec{
            Replicas: &myapp.Spec.Replicas,
            Selector: &metav1.LabelSelector{
                MatchLabels: map[string]string{
                    "app": myapp.Name,
                },
            },
            Template: corev1.PodTemplateSpec{
                ObjectMeta: metav1.ObjectMeta{
                    Labels: map[string]string{
                        "app": myapp.Name,
                    },
                },
                Spec: corev1.PodSpec{
                    Containers: []corev1.Container{
                        {
                            Name:  "app",
                            Image: myapp.Spec.Image,
                            Resources: corev1.ResourceRequirements{
                                Requests: corev1.ResourceList{
                                    corev1.ResourceCPU:    resource.MustParse(myapp.Spec.Resources.CPU),
                                    corev1.ResourceMemory: resource.MustParse(myapp.Spec.Resources.Memory),
                                },
                            },
                        },
                    },
                },
            },
        },
    }

    // Set owner reference
    ctrl.SetControllerReference(myapp, deployment, r.Scheme)

    // Create or update deployment
    err = r.Create(ctx, deployment)
    if err != nil && !errors.IsAlreadyExists(err) {
        return ctrl.Result{}, err
    }

    // Update status
    myapp.Status.Phase = "Running"
    myapp.Status.Message = "Deployment created successfully"
    err = r.Status().Update(ctx, myapp)

    return ctrl.Result{}, err
}
```

Build and deploy:
```bash
# Build operator
make docker-build docker-push IMG=yourusername/myapp-operator:v0.1.0

# Deploy operator
make deploy IMG=yourusername/myapp-operator:v0.1.0

# Verify
kubectl get deployment -n myapp-operator-system
```

### 5. Advanced Scheduling

#### Node Affinity

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: with-node-affinity
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: kubernetes.io/arch
            operator: In
            values:
            - arm64
            - amd64
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 1
        preference:
          matchExpressions:
          - key: node-type
            operator: In
            values:
            - high-memory
  containers:
  - name: app
    image: myapp:latest
```

#### Pod Affinity/Anti-Affinity

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cache
spec:
  replicas: 3
  selector:
    matchLabels:
      app: cache
  template:
    metadata:
      labels:
        app: cache
    spec:
      affinity:
        # Co-locate with backend pods
        podAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - backend
              topologyKey: kubernetes.io/hostname
        # Spread across nodes
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - cache
            topologyKey: kubernetes.io/hostname
      containers:
      - name: redis
        image: redis:latest
```

#### Taints and Tolerations

```bash
# Add taint to node
kubectl taint nodes node1 dedicated=gpu:NoSchedule

# Remove taint
kubectl taint nodes node1 dedicated:NoSchedule-
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-pod
spec:
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "gpu"
    effect: "NoSchedule"
  containers:
  - name: app
    image: gpu-app:latest
```

### 6. Advanced Storage

#### Storage Classes

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
  encrypted: "true"
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Delete
---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: slow-hdd
provisioner: kubernetes.io/aws-ebs
parameters:
  type: st1
volumeBindingMode: Immediate
allowVolumeExpansion: true
reclaimPolicy: Retain
```

#### Dynamic Provisioning

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: database-pvc
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 100Gi
```

#### Volume Snapshots

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: db-snapshot
spec:
  volumeSnapshotClassName: csi-snapshot-class
  source:
    persistentVolumeClaimName: database-pvc
```

Restore from snapshot:
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: restored-pvc
spec:
  dataSource:
    name: db-snapshot
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
  accessModes:
  - ReadWriteOnce
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 100Gi
```

### 7. Init Containers and Sidecar Patterns

#### Init Container

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
spec:
  initContainers:
  # Wait for database
  - name: wait-for-db
    image: busybox:latest
    command: ['sh', '-c', 'until nslookup postgres; do echo waiting for postgres; sleep 2; done']
  # Run migrations
  - name: migrate
    image: myapp:latest
    command: ['python', 'manage.py', 'migrate']
    env:
    - name: DATABASE_URL
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: url
  containers:
  - name: app
    image: myapp:latest
```

#### Sidecar Pattern

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-sidecar
spec:
  containers:
  # Main application
  - name: app
    image: myapp:latest
    ports:
    - containerPort: 8080
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
  # Log shipper sidecar
  - name: log-shipper
    image: fluent/fluentd:latest
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
      readOnly: true
  volumes:
  - name: logs
    emptyDir: {}
```

### 8. Performance Optimization

#### Horizontal Autoscaling (HPA)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: backend
  minReplicas: 3
  maxReplicas: 20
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
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "1000"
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
        periodSeconds: 15
      - type: Pods
        value: 4
        periodSeconds: 15
      selectPolicy: Max
```

#### Vertical Pod Autoscaler (VPA)

```bash
# Install VPA
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler
./hack/vpa-up.sh
```

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: backend-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: backend
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
    - containerName: backend
      minAllowed:
        cpu: 100m
        memory: 128Mi
      maxAllowed:
        cpu: 2000m
        memory: 2Gi
```

#### Cluster Autoscaler

For minikube with limited use, but important for production:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-autoscaler-config
  namespace: kube-system
data:
  min-nodes: "3"
  max-nodes: "10"
  scale-down-enabled: "true"
  scale-down-delay-after-add: "10m"
```

## 🎯 Hands-On Exercise

1. **Set up multi-tenancy** with resource quotas for two teams
2. **Install Istio** and deploy an application with traffic splitting
3. **Create a CRD** for your application type
4. **Build a simple operator** that manages deployments
5. **Configure advanced scheduling** with affinity rules
6. **Test storage classes** and volume snapshots
7. **Implement sidecar pattern** for logging
8. **Optimize performance** with HPA and VPA

## 🔍 Key Takeaways

- Multi-tenancy requires resource quotas and RBAC
- Service meshes provide advanced traffic management
- CRDs extend Kubernetes API with custom resources
- Operators automate complex application management
- Advanced scheduling optimizes resource utilization
- Storage classes enable dynamic provisioning
- Init containers prepare environment before app starts
- Auto-scaling handles variable workloads

## 📖 Additional Resources

- [Istio Documentation](https://istio.io/latest/docs/)
- [Operator SDK](https://sdk.operatorframework.io/)
- [Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)
- [Advanced Scheduling](https://kubernetes.io/docs/concepts/scheduling-eviction/)

## ➡️ Next Steps

Move on to [Lesson 10](../lesson10/README.md) for the capstone project!
