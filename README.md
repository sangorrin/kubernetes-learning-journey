# Kubernetes Learning Journey with Minikube on Mac M2

Welcome to your comprehensive Kubernetes learning path! This course will take you from beginner to expert, covering everything you need to know to confidently manage Kubernetes clusters in production.

## 🎯 Course Overview

This hands-on course consists of 10 progressive lessons designed specifically for Mac M2 users running Minikube. You'll learn not just the commands, but also the workflows, best practices, and production-ready patterns used by professionals.

## 📚 Course Structure

### [Lesson 1: Kubernetes Basics & First Deployment](lesson1/README.md)
**Duration:** 2-3 hours
**Focus:** Setup and fundamentals
- Install kubectl and minikube on Mac M2
- Create basic YAML manifests
- Deploy your first application
- Learn essential kubectl commands
- Access and cleanup deployments

**Key Skills:** Environment setup, Pods, Deployments, Services, kubectl basics

---

### [Lesson 2: Debugging & Monitoring](lesson2/README.md)
**Duration:** 3-4 hours
**Focus:** Troubleshooting like a pro
- Understand common Pod failure states
- Debug CrashLoopBackOff, ImagePullBackOff, etc.
- Use kubectl logs, describe, events effectively
- Monitor resource usage with metrics-server
- Identify and fix typical Kubernetes problems

**Key Skills:** Debugging workflows, problem-solving, monitoring basics, common pitfalls

---

### [Lesson 3: Production-Ready Architecture](lesson3/README.md)
**Duration:** 4-5 hours
**Focus:** Scalable, resilient systems
- Implement Ingress for HTTP routing
- Set up Network Policies for security
- Deploy highly available applications
- Configure auto-scaling (HPA)
- Implement health checks and rolling updates
- Use StatefulSets, DaemonSets, Jobs

**Key Skills:** Networking, load balancing, auto-scaling, high availability, workload types

---

### [Lesson 4: Helm - The Package Manager](lesson4/README.md)
**Duration:** 3-4 hours
**Focus:** Template management and reusability
- Master Helm chart structure
- Create custom Helm charts
- Use templating with conditionals and loops
- Manage multiple environments (dev/staging/prod)
- Work with chart dependencies
- Use Helmfile for complex deployments

**Key Skills:** Helm charts, templating, environment management, package management

---

### [Lesson 5: Real-World Application Stack](lesson5/README.md)
**Duration:** 4-6 hours
**Focus:** Full-stack deployment
- Deploy Django backend with PostgreSQL
- Set up Redis for caching
- Deploy Vue.js frontend
- Configure Nginx reverse proxy
- Manage ConfigMaps and Secrets
- Handle database migrations
- Implement inter-service communication

**Key Skills:** Full-stack deployment, service integration, database management, real-world patterns

---

### [Lesson 6: CI/CD & GitOps](lesson6/README.md)
**Duration:** 4-5 hours
**Focus:** Automated deployments
- Understand GitOps principles
- Install and configure ArgoCD
- Build CI/CD pipelines with GitHub Actions
- Create multi-architecture Docker images for M2
- Manage secrets in GitOps workflows
- Implement canary and blue-green deployments
- Set up automated rollbacks

**Key Skills:** GitOps, ArgoCD, CI/CD pipelines, automated deployments, deployment strategies

---

### [Lesson 7: Observability & Production Monitoring](lesson7/README.md)
**Duration:** 5-6 hours
**Focus:** Complete observability
- Set up Prometheus and Grafana
- Create custom dashboards
- Implement centralized logging with Loki/EFK
- Configure alerts and notifications
- Use distributed tracing with Jaeger
- Define and monitor SLOs
- Implement custom metrics

**Key Skills:** Metrics, logging, tracing, alerting, dashboards, observability stack

---

### [Lesson 8: Disaster Recovery & Security](lesson8/README.md)
**Duration:** 4-5 hours
**Focus:** Production readiness
- Implement RBAC for access control
- Apply Pod Security Standards
- Create Network Policies
- Manage secrets with Vault
- Set up backups with Velero
- Automate certificate management
- Scan images for vulnerabilities
- Run chaos engineering experiments

**Key Skills:** Security hardening, RBAC, backup/restore, disaster recovery, chaos engineering

---

### [Lesson 9: Advanced Kubernetes Topics](lesson9/README.md)
**Duration:** 5-6 hours
**Focus:** Advanced patterns
- Implement multi-tenancy with quotas
- Deploy service mesh with Istio
- Create Custom Resource Definitions (CRDs)
- Build Kubernetes Operators
- Use advanced scheduling (affinity, taints)
- Configure storage classes
- Optimize performance
- Implement sidecar patterns

**Key Skills:** Service mesh, CRDs, operators, advanced scheduling, performance tuning

---

### [Lesson 10: Capstone Project](lesson10/README.md)
**Duration:** 10-15 hours
**Focus:** Complete production system
- Build a full e-commerce microservices platform
- Implement all lessons learned
- Deploy with complete CI/CD pipeline
- Set up comprehensive observability
- Implement security best practices
- Document disaster recovery procedures
- Run chaos engineering tests
- Perform load testing

**Key Skills:** Integration of all concepts, production deployment, documentation

---

## 🛠️ Prerequisites

- **Hardware:** Mac M2 (or M1/M3 compatible)
- **Software:**
  - macOS 12.0 or later
  - Homebrew installed
  - Terminal familiarity
  - Basic understanding of Docker containers
  - Git installed

## 📦 Initial Setup

Before starting Lesson 1, ensure you have Homebrew:

```bash
# Check if Homebrew is installed
brew --version

# If not installed:
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## 🎓 Learning Path

### Beginner Track (Weeks 1-2)
- **Week 1:** Lessons 1-2
- **Week 2:** Lessons 3-4

### Intermediate Track (Weeks 3-4)
- **Week 3:** Lessons 5-6
- **Week 4:** Lesson 7

### Advanced Track (Weeks 5-6)
- **Week 5:** Lessons 8-9
- **Week 6:** Lesson 10 (Capstone)

## 📖 How to Use This Course

1. **Follow sequentially** - Each lesson builds on previous knowledge
2. **Hands-on practice** - Type every command, don't just read
3. **Experiment** - Break things and learn from errors
4. **Take notes** - Document your learnings
5. **Complete exercises** - Practice reinforces learning
6. **Build the capstone** - Apply everything you've learned

## 🎯 Learning Outcomes

After completing this course, you will be able to:

✅ Deploy and manage Kubernetes applications confidently
✅ Debug production issues efficiently
✅ Implement production-ready architectures
✅ Use Helm for managing complex deployments
✅ Set up CI/CD pipelines with GitOps
✅ Monitor applications with full observability
✅ Secure clusters and implement disaster recovery
✅ Build and deploy microservices architectures
✅ Optimize performance and handle scale
✅ Pass CKA/CKAD certification exams (with additional study)

## 🚀 Quick Start

```bash
# Navigate to lesson 1
cd lesson1

# Open the README
open README.md

# Follow the instructions and start learning!
```

## 📚 Additional Resources

### Official Documentation
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)
- [Helm Documentation](https://helm.sh/docs/)

### Useful Tools to Install
```bash
# Install helpful Kubernetes tools
brew install kubectl
brew install minikube
brew install helm
brew install k9s           # Terminal UI for K8s
brew install kubectx       # Switch between contexts
brew install stern         # Multi-pod log tailing
brew install kustomize     # K8s config management
```

### Community
- [Kubernetes Slack](https://slack.k8s.io/)
- [r/kubernetes](https://reddit.com/r/kubernetes)
- [CNCF Slack](https://cloud-native.slack.com/)

### Certifications to Consider
- **CKA** (Certified Kubernetes Administrator)
- **CKAD** (Certified Kubernetes Application Developer)
- **CKS** (Certified Kubernetes Security Specialist)

## 🤝 Contributing

Found an error or have suggestions? Feel free to:
1. Create an issue
2. Submit a pull request
3. Share your improvements

## ⚠️ Important Notes

- **Cost:** This course uses Minikube (free) on your local machine
- **Time commitment:** Plan 40-60 hours for complete course
- **Practice:** The more you experiment, the more you learn
- **Mistakes:** Breaking things is part of learning - don't worry!
- **Production:** Always test thoroughly before applying to production

## 🏆 Course Completion

When you finish Lesson 10 and deploy the capstone project, you'll have:
- A portfolio-worthy project on GitHub
- Skills matching junior to mid-level DevOps/SRE roles
- Confidence to manage production Kubernetes clusters
- Foundation for advanced certifications

## 📝 Tips for Success

1. **Set aside dedicated time** - 1-2 hours per day works well
2. **Join a community** - Learn with others
3. **Document everything** - Keep a learning journal
4. **Build projects** - Apply knowledge immediately
5. **Ask questions** - No question is too basic
6. **Review regularly** - Revisit previous lessons
7. **Stay curious** - Explore beyond the curriculum

## 🎊 Let's Begin!

Ready to become a Kubernetes expert? Start with [Lesson 1](lesson1/README.md) and begin your journey!

**Happy Learning! 🚀**

---

*Last Updated: February 2026*
*Course Version: 1.0*
*Optimized for: Mac M2, Minikube, Kubernetes 1.28+*
