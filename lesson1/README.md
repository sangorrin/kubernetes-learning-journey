# Lesson 1: Kubernetes Basics & First Deployment

## 🎯 Goal
Get hands-on with Kubernetes fundamentals by setting up your environment and deploying your first application.

## 📚 What You'll Learn
- Install kubectl and minikube on Mac M2
- Understand core Kubernetes concepts
- Create and deploy YAML manifests
- Use kubectl commands to manage resources
- Access and cleanup deployments

## 🛠️ Prerequisites
- Mac M2 with Homebrew installed
- Basic understanding of Docker containers
- Terminal/command line familiarity

## 📝 Learning Objectives

### 1. Environment Setup

#### Install Required Tools
```bash
# Install kubectl
brew install kubectl

# Install minikube
brew install minikube

# Install Docker Desktop (if not already installed)
brew install --cask docker

# Verify installations
kubectl version --client
minikube version
```

#### Start Minikube
```bash
# Start minikube with Docker driver (optimized for M2)
minikube start --driver=docker

# Verify cluster is running
minikube status
kubectl cluster-info
kubectl get nodes
```

### 2. Core Kubernetes Concepts

#### Pod
- Smallest deployable unit in Kubernetes
- One or more containers that share network and storage
- Ephemeral by nature

#### Deployment
- Manages ReplicaSets and Pods
- Ensures desired number of replicas are running
- Handles rolling updates and rollbacks

#### Service
- Stable endpoint to access Pods
- Load balances traffic across multiple Pods
- Types: ClusterIP, NodePort, LoadBalancer

#### Namespace
- Virtual clusters within a physical cluster
- Provides isolation and resource organization

### 3. Create Your First Application

#### Simple Nginx Deployment

Create `nginx-deployment.yaml`:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```

Create `nginx-service.yaml`:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  type: NodePort
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
    nodePort: 30080
```

### 4. Deploy and Manage

#### Deploy Resources
```bash
# Apply the deployment
kubectl apply -f nginx-deployment.yaml

# Apply the service
kubectl apply -f nginx-service.yaml

# Or deploy both at once
kubectl apply -f .
```

#### View Resources
```bash
# Get all resources
kubectl get all

# Get deployments
kubectl get deployments
kubectl get deploy

# Get pods with more details
kubectl get pods -o wide

# Get services
kubectl get services
kubectl get svc

# Describe a specific resource (detailed info)
kubectl describe deployment nginx-deployment
kubectl describe pod <pod-name>
kubectl describe service nginx-service
```

#### Check Pod Details
```bash
# Get pod logs
kubectl logs <pod-name>

# Follow logs in real-time
kubectl logs -f <pod-name>

# Get logs from previous container (if crashed)
kubectl logs <pod-name> --previous

# Execute command in a pod
kubectl exec -it <pod-name> -- /bin/bash
kubectl exec -it <pod-name> -- nginx -v
```

### 5. Access Your Application

#### Method 1: Port Forwarding
```bash
# Forward local port 8080 to pod port 80
kubectl port-forward deployment/nginx-deployment 8080:80

# Access in browser: http://localhost:8080
```

#### Method 2: NodePort Service
```bash
# Get the minikube IP
minikube ip

# Access via: http://<minikube-ip>:30080
# Or use minikube service command
minikube service nginx-service
```

#### Method 3: Minikube Tunnel (for LoadBalancer)
```bash
# In a separate terminal
minikube tunnel

# Access via the EXTERNAL-IP shown
kubectl get svc nginx-service
```

### 6. Essential kubectl Commands

#### Viewing Resources
```bash
# Get resources in current namespace
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get all

# Get resources in all namespaces
kubectl get pods --all-namespaces
kubectl get pods -A

# Watch resources in real-time
kubectl get pods -w

# Output in different formats
kubectl get pods -o yaml
kubectl get pods -o json
kubectl get pods -o wide
```

#### Resource Details
```bash
# Describe (detailed information + events)
kubectl describe pod <pod-name>
kubectl describe deployment <deployment-name>

# Get YAML definition
kubectl get pod <pod-name> -o yaml

# Get specific field
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
```

#### Modifying Resources
```bash
# Scale deployment
kubectl scale deployment nginx-deployment --replicas=5

# Edit resource (opens in editor)
kubectl edit deployment nginx-deployment

# Set image (update deployment)
kubectl set image deployment/nginx-deployment nginx=nginx:1.21

# Rollout status
kubectl rollout status deployment/nginx-deployment

# Rollout history
kubectl rollout history deployment/nginx-deployment

# Rollback to previous version
kubectl rollout undo deployment/nginx-deployment
```

#### Debugging
```bash
# View events
kubectl get events --sort-by=.metadata.creationTimestamp

# Execute commands in pod
kubectl exec -it <pod-name> -- bash
kubectl exec <pod-name> -- env
kubectl exec <pod-name> -- ls /usr/share/nginx/html

# Copy files to/from pod
kubectl cp <pod-name>:/path/to/file ./local-file
kubectl cp ./local-file <pod-name>:/path/to/file
```

### 7. Cleanup

```bash
# Delete specific resources
kubectl delete service nginx-service
kubectl delete deployment nginx-deployment

# Delete by file
kubectl delete -f nginx-deployment.yaml
kubectl delete -f nginx-service.yaml

# Delete all resources in current namespace
kubectl delete all --all

# Stop minikube
minikube stop

# Delete minikube cluster
minikube delete
```

## 🎯 Hands-On Exercise

1. **Deploy a custom app**: Modify the nginx deployment to use a different image (e.g., httpd)
2. **Update the deployment**: Change the number of replicas to 5
3. **Verify scaling**: Confirm all 5 pods are running
4. **Access the app**: Use port-forwarding to access the application
5. **View logs**: Check logs from multiple pods
6. **Cleanup**: Delete all resources

## 🔍 Key Takeaways

- Minikube provides a local Kubernetes cluster for learning
- Deployments manage the desired state of your application
- Services provide stable networking to access Pods
- kubectl is your primary tool for interacting with Kubernetes
- YAML manifests define your infrastructure as code
- Kubernetes is declarative: you specify what you want, not how

## 📖 Additional Resources

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)

## ➡️ Next Steps

Move on to [Lesson 2](../lesson2/README.md) to learn debugging and monitoring techniques!
