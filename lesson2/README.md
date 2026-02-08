# Lesson 2: Debugging & Monitoring

## 🎯 Goal
Master debugging workflows and monitoring techniques to troubleshoot Kubernetes applications like a pro.

## 📚 What You'll Learn
- Understand common Pod failure states
- Use kubectl debugging commands effectively
- Monitor resource usage
- Identify and fix typical Kubernetes problems
- Implement best practices for observability

## 🛠️ Prerequisites
- Completed Lesson 1
- Running minikube cluster
- Basic understanding of Pods and Deployments

## 📝 Learning Objectives

### 1. Understanding Pod States

#### Pod Lifecycle Phases
```bash
# Pod phases you'll encounter
Pending       # Pod accepted but not yet running
Running       # Pod is running on a node
Succeeded     # All containers terminated successfully
Failed        # All containers terminated, at least one failed
Unknown       # State cannot be determined
```

#### Common Problem States

**ImagePullBackOff / ErrImagePull**
- Cannot pull the container image
- Wrong image name or tag
- Private registry without credentials
- Network issues

**CrashLoopBackOff**
- Container starts but crashes immediately
- Application error or misconfiguration
- Missing dependencies or environment variables
- Insufficient resources

**Pending**
- No node available with enough resources
- Waiting for PersistentVolume to be bound
- Node selector/affinity not matching any node
- Untolerated taints on nodes

**CreateContainerConfigError**
- Missing ConfigMap or Secret
- Invalid volume mounts
- Configuration errors

### 2. Enable Monitoring Tools

#### Install Metrics Server
```bash
# Enable metrics-server addon in minikube
minikube addons enable metrics-server

# Verify metrics-server is running
kubectl get deployment metrics-server -n kube-system

# Wait a minute for metrics to be collected
# Then check node metrics
kubectl top nodes

# Check pod metrics
kubectl top pods
kubectl top pods -A
kubectl top pods --sort-by=memory
kubectl top pods --sort-by=cpu
```

### 3. Debugging Workflows

#### Workflow 1: Pod Won't Start

```bash
# Step 1: Check pod status
kubectl get pods

# Step 2: Describe the pod for events
kubectl describe pod <pod-name>

# Look for:
# - Events section at the bottom
# - Container states
# - Image pull status
# - Resource constraints

# Step 3: Check pod logs (if container started)
kubectl logs <pod-name>

# Step 4: Check previous logs if crashed
kubectl logs <pod-name> --previous

# Step 5: Check events across cluster
kubectl get events --sort-by='.lastTimestamp'
```

#### Workflow 2: Application Not Responding

```bash
# Step 1: Verify pod is running
kubectl get pods -l app=<your-app>

# Step 2: Check service endpoints
kubectl get endpoints <service-name>
kubectl describe service <service-name>

# Step 3: Test connectivity from another pod
kubectl run debug-pod --image=busybox -it --rm -- sh
# Inside the pod:
wget -O- http://<service-name>
nslookup <service-name>

# Step 4: Check application logs
kubectl logs <pod-name> --tail=50 -f

# Step 5: Execute commands in the pod
kubectl exec -it <pod-name> -- sh
# Test if app is listening
curl localhost:8080
netstat -tulpn
ps aux
```

#### Workflow 3: High Resource Usage

```bash
# Step 1: Check resource usage
kubectl top pods
kubectl top nodes

# Step 2: Describe pod for resource limits
kubectl describe pod <pod-name>

# Step 3: Check for OOMKilled (Out of Memory)
kubectl get pods
kubectl describe pod <pod-name> | grep -A 10 "Last State"

# Step 4: View resource requests/limits
kubectl get pods -o custom-columns=NAME:.metadata.name,CPU_REQ:.spec.containers[*].resources.requests.cpu,MEM_REQ:.spec.containers[*].resources.requests.memory,CPU_LIM:.spec.containers[*].resources.limits.cpu,MEM_LIM:.spec.containers[*].resources.limits.memory

# Step 5: Review historical metrics
kubectl describe node minikube
```

### 4. Essential Debugging Commands

#### Logs
```bash
# Basic logs
kubectl logs <pod-name>

# Logs from specific container (multi-container pods)
kubectl logs <pod-name> -c <container-name>

# Previous container logs (after crash)
kubectl logs <pod-name> --previous

# Follow logs (real-time)
kubectl logs -f <pod-name>

# Last N lines
kubectl logs <pod-name> --tail=100

# Logs since time
kubectl logs <pod-name> --since=1h
kubectl logs <pod-name> --since=10m

# Logs from all pods with label
kubectl logs -l app=nginx --all-containers=true

# Logs with timestamps
kubectl logs <pod-name> --timestamps
```

#### Inspection
```bash
# Detailed pod information
kubectl describe pod <pod-name>

# Get pod YAML
kubectl get pod <pod-name> -o yaml

# Get pod JSON
kubectl get pod <pod-name> -o json

# Get specific field
kubectl get pod <pod-name> -o jsonpath='{.status.phase}'

# Check pod conditions
kubectl get pod <pod-name> -o jsonpath='{.status.conditions[*].type}'

# List container statuses
kubectl get pod <pod-name> -o jsonpath='{.status.containerStatuses[*].state}'
```

#### Interactive Debugging
```bash
# Execute shell in running container
kubectl exec -it <pod-name> -- /bin/sh
kubectl exec -it <pod-name> -- /bin/bash

# Execute specific command
kubectl exec <pod-name> -- env
kubectl exec <pod-name> -- ps aux
kubectl exec <pod-name> -- ls -la
kubectl exec <pod-name> -- cat /etc/hosts

# Debug with ephemeral container (K8s 1.23+)
kubectl debug <pod-name> -it --image=busybox --target=<container-name>

# Create debug pod with node's filesystem
kubectl debug node/minikube -it --image=busybox
```

#### Port Forwarding for Testing
```bash
# Forward to pod
kubectl port-forward pod/<pod-name> 8080:80

# Forward to deployment
kubectl port-forward deployment/<deployment-name> 8080:80

# Forward to service
kubectl port-forward service/<service-name> 8080:80

# Forward multiple ports
kubectl port-forward pod/<pod-name> 8080:80 9090:9090
```

### 5. Common Problems and Solutions

#### Problem 1: ImagePullBackOff

Create `broken-image.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: broken-image-pod
spec:
  containers:
  - name: app
    image: nonexistent/image:latest
```

**Diagnosis:**
```bash
kubectl apply -f broken-image.yaml
kubectl get pods
kubectl describe pod broken-image-pod
```

**Solution:** Fix the image name in the YAML and reapply.

#### Problem 2: CrashLoopBackOff

Create `crashloop-pod.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crashloop-pod
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "echo 'Starting...' && exit 1"]
```

**Diagnosis:**
```bash
kubectl apply -f crashloop-pod.yaml
kubectl get pods
kubectl logs crashloop-pod
kubectl logs crashloop-pod --previous
```

**Solution:** Fix the application code or command.

#### Problem 3: Missing ConfigMap

Create `missing-configmap-pod.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: missing-configmap-pod
spec:
  containers:
  - name: app
    image: nginx
    envFrom:
    - configMapRef:
        name: nonexistent-config
```

**Diagnosis:**
```bash
kubectl apply -f missing-configmap-pod.yaml
kubectl get pods
kubectl describe pod missing-configmap-pod
```

**Solution:** Create the ConfigMap or fix the reference.

#### Problem 4: Service Not Routing Traffic

Create `mismatch-service.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: wrong-label  # Intentional mismatch!
  ports:
  - port: 80
    targetPort: 80
```

**Diagnosis:**
```bash
kubectl apply -f mismatch-service.yaml
kubectl get endpoints web-service  # Should show no endpoints
kubectl describe service web-service
```

**Solution:** Fix selector labels to match pod labels.

#### Problem 5: Resource Limits

Create `oom-pod.yaml`:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: memory-hog
spec:
  containers:
  - name: app
    image: polinux/stress
    resources:
      limits:
        memory: "50Mi"
      requests:
        memory: "50Mi"
    command: ["stress"]
    args: ["--vm", "1", "--vm-bytes", "100M"]
```

**Diagnosis:**
```bash
kubectl apply -f oom-pod.yaml
kubectl get pods -w
kubectl describe pod memory-hog | grep -A 5 "Last State"
```

**Solution:** Increase memory limits or reduce application memory usage.

### 6. Monitoring Best Practices

#### Resource Requests and Limits

Always define resource requests and limits:
```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi
```

#### Health Checks

Implement liveness and readiness probes:
```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

#### Useful Labels

Add meaningful labels for better filtering:
```yaml
metadata:
  labels:
    app: myapp
    version: v1.0.0
    environment: production
    component: backend
```

### 7. Advanced Debugging Tools

#### Install k9s (Terminal UI)
```bash
brew install k9s
k9s

# Navigate with:
# :pods, :deployments, :services
# / to filter
# l to view logs
# d to describe
# e to edit
# Ctrl-C to exit
```

#### Install stern (Multi-pod logs)
```bash
brew install stern

# Tail logs from all pods with label
stern -l app=nginx

# Tail from specific namespace
stern . -n kube-system

# With timestamps
stern -l app=nginx -t
```

## 🎯 Hands-On Exercise

Create a broken deployment and fix it:

1. **Deploy broken app**: Use the provided broken examples
2. **Identify the problem**: Use describe, logs, and events
3. **Fix the issue**: Update YAML and redeploy
4. **Verify the fix**: Ensure pods are running and healthy
5. **Add health checks**: Implement liveness and readiness probes
6. **Monitor resources**: Check CPU and memory usage

## 🐛 Common Kubernetes Pitfalls

1. **Not setting resource limits** → Pods consuming all node resources
2. **Selector mismatch** → Services not routing to pods
3. **Missing health checks** → Kubernetes sending traffic to unhealthy pods
4. **Ignoring events** → Missing critical error messages
5. **Wrong image tags** → Using `latest` in production
6. **Not checking logs** → Debugging blindly without looking at application logs
7. **Forgetting namespaces** → Looking for resources in wrong namespace
8. **Hardcoded configurations** → Not using ConfigMaps/Secrets

## 🔍 Key Takeaways

- Always start debugging with `kubectl describe` and `kubectl logs`
- Events provide crucial information about what went wrong
- Resource limits prevent one application from affecting others
- Health checks ensure only ready pods receive traffic
- Labels and selectors must match exactly
- Monitoring tools like metrics-server are essential

## 📖 Additional Resources

- [Kubernetes Debugging Guide](https://kubernetes.io/docs/tasks/debug/)
- [kubectl Debug Reference](https://kubernetes.io/docs/reference/kubectl/cheatsheet/#debugging)
- [Common Pod Errors](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)

## ➡️ Next Steps

Move on to [Lesson 3](../lesson3/README.md) to build production-ready architectures!
