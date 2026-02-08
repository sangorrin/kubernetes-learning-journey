# Lesson 7: Observability & Production Monitoring

## 🎯 Goal
Implement comprehensive monitoring, logging, and tracing solutions to gain full observability into your Kubernetes applications.

## 📚 What You'll Learn
- Set up Prometheus for metrics collection
- Create Grafana dashboards for visualization
- Implement centralized logging with EFK/Loki
- Configure alerts and notifications
- Use distributed tracing with Jaeger
- Monitor cluster and application health
- Set up custom metrics and exporters
- Implement SLOs and SLIs

## 🛠️ Prerequisites
- Completed Lessons 1-6
- Running minikube cluster
- Applications deployed from previous lessons
- Basic understanding of observability concepts

## 📝 Learning Objectives

### 1. The Three Pillars of Observability

**Metrics** - Numerical measurements over time
- CPU, memory, request rate, error rate
- Business metrics (orders, users, revenue)

**Logs** - Discrete events with timestamps
- Application logs, access logs, error logs
- Structured vs unstructured

**Traces** - Request flow through distributed systems
- Service dependencies
- Performance bottlenecks
- Error propagation

### 2. Prometheus & Grafana Stack

#### Install kube-prometheus-stack

```bash
# Add Prometheus community Helm repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Create monitoring namespace
kubectl create namespace monitoring

# Install kube-prometheus-stack
helm install prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false \
  --set grafana.adminPassword=admin123

# Wait for pods to be ready
kubectl get pods -n monitoring -w

# Check all components
kubectl get all -n monitoring
```

#### Access Grafana

```bash
# Port forward to Grafana
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80

# Or create Ingress
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: grafana
  namespace: monitoring
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
spec:
  ingressClassName: nginx
  rules:
  - host: grafana.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: prometheus-grafana
            port:
              number: 80
EOF

# Add to /etc/hosts
echo "$(minikube ip) grafana.local" | sudo tee -a /etc/hosts

# Access Grafana
open http://grafana.local
# Login: admin / admin123
```

#### Access Prometheus

```bash
# Port forward to Prometheus
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090

# Or create Ingress
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: prometheus
  namespace: monitoring
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
spec:
  ingressClassName: nginx
  rules:
  - host: prometheus.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: prometheus-kube-prometheus-prometheus
            port:
              number: 9090
EOF

echo "$(minikube ip) prometheus.local" | sudo tee -a /etc/hosts
open http://prometheus.local
```

### 3. Key Prometheus Queries (PromQL)

```promql
# CPU usage by pod
rate(container_cpu_usage_seconds_total[5m])

# Memory usage by pod
container_memory_usage_bytes

# Pod restarts
kube_pod_container_status_restarts_total

# Pods not ready
kube_pod_status_phase{phase!="Running"} == 1

# Request rate (with istio/ingress)
rate(http_requests_total[5m])

# Error rate
rate(http_requests_total{status=~"5.."}[5m])

# P95 latency
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))

# Pod CPU throttling
rate(container_cpu_cfs_throttled_seconds_total[5m])

# Disk usage
(node_filesystem_size_bytes - node_filesystem_free_bytes) / node_filesystem_size_bytes

# Network I/O
rate(container_network_receive_bytes_total[5m])
rate(container_network_transmit_bytes_total[5m])
```

### 4. Create Custom Grafana Dashboards

#### Import Pre-built Dashboards

```bash
# In Grafana UI:
# 1. Go to Dashboards → Import
# 2. Enter dashboard ID:
#    - 15759: Kubernetes Views / Pods
#    - 15758: Kubernetes / Views / Global
#    - 315: Kubernetes Cluster Monitoring
#    - 12740: Kubernetes Monitoring
# 3. Select Prometheus data source
# 4. Import
```

#### Create Custom Dashboard

In Grafana UI:
1. Create → Dashboard
2. Add panel
3. Select Prometheus data source
4. Enter PromQL query
5. Configure visualization (Graph, Gauge, Table, etc.)

Example panels:
```yaml
# Panel 1: Pod CPU Usage
Query: rate(container_cpu_usage_seconds_total{namespace="production"}[5m])
Visualization: Time series

# Panel 2: Pod Memory Usage
Query: container_memory_usage_bytes{namespace="production"}
Visualization: Time series

# Panel 3: HTTP Request Rate
Query: rate(http_requests_total{namespace="production"}[5m])
Visualization: Graph

# Panel 4: Error Rate
Query: rate(http_requests_total{status=~"5..", namespace="production"}[5m])
Visualization: Graph

# Panel 5: Pod Status
Query: kube_pod_status_phase{namespace="production"}
Visualization: Stat
```

### 5. ServiceMonitor for Custom Metrics

Create `servicemonitor.yaml`:
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: myapp-backend
  namespace: production
  labels:
    app: backend
spec:
  selector:
    matchLabels:
      app: backend
  endpoints:
  - port: metrics
    interval: 30s
    path: /metrics
```

Expose metrics in your application:
```python
# Django with prometheus_client
from prometheus_client import Counter, Histogram, generate_latest
from django.http import HttpResponse

request_count = Counter('http_requests_total', 'Total HTTP requests', ['method', 'endpoint', 'status'])
request_duration = Histogram('http_request_duration_seconds', 'HTTP request duration')

def metrics_view(request):
    return HttpResponse(generate_latest(), content_type='text/plain')
```

### 6. AlertManager Configuration

Create `alertmanager-config.yaml`:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: alertmanager-config
  namespace: monitoring
data:
  alertmanager.yml: |
    global:
      resolve_timeout: 5m
      slack_api_url: 'https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK'

    route:
      group_by: ['alertname', 'cluster', 'service']
      group_wait: 10s
      group_interval: 10s
      repeat_interval: 12h
      receiver: 'slack-notifications'
      routes:
      - match:
          severity: critical
        receiver: 'slack-critical'
        continue: true
      - match:
          severity: warning
        receiver: 'slack-warnings'

    receivers:
    - name: 'slack-notifications'
      slack_configs:
      - channel: '#kubernetes-alerts'
        title: 'Kubernetes Alert'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'

    - name: 'slack-critical'
      slack_configs:
      - channel: '#kubernetes-critical'
        title: 'CRITICAL: {{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'

    - name: 'slack-warnings'
      slack_configs:
      - channel: '#kubernetes-warnings'
        title: 'Warning: {{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
```

Apply:
```bash
kubectl apply -f alertmanager-config.yaml
```

### 7. PrometheusRule for Alerts

Create `prometheus-rules.yaml`:
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: myapp-alerts
  namespace: monitoring
  labels:
    prometheus: kube-prometheus
spec:
  groups:
  - name: myapp.rules
    interval: 30s
    rules:
    # Pod not ready
    - alert: PodNotReady
      expr: kube_pod_status_phase{phase!="Running"} == 1
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Pod {{ $labels.namespace }}/{{ $labels.pod }} not ready"
        description: "Pod has been in non-ready state for more than 5 minutes"

    # High CPU usage
    - alert: HighCPUUsage
      expr: rate(container_cpu_usage_seconds_total{namespace="production"}[5m]) > 0.8
      for: 10m
      labels:
        severity: warning
      annotations:
        summary: "High CPU usage on {{ $labels.pod }}"
        description: "CPU usage is above 80% for 10 minutes"

    # High memory usage
    - alert: HighMemoryUsage
      expr: container_memory_usage_bytes{namespace="production"} / container_spec_memory_limit_bytes{namespace="production"} > 0.9
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "High memory usage on {{ $labels.pod }}"
        description: "Memory usage is above 90%"

    # Pod restarts
    - alert: PodRestarting
      expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Pod {{ $labels.namespace }}/{{ $labels.pod }} restarting"
        description: "Pod has restarted {{ $value }} times in the last 15 minutes"

    # High error rate
    - alert: HighErrorRate
      expr: rate(http_requests_total{status=~"5..", namespace="production"}[5m]) > 0.05
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "High error rate on {{ $labels.service }}"
        description: "Error rate is above 5%"

    # Deployment replica mismatch
    - alert: DeploymentReplicaMismatch
      expr: kube_deployment_spec_replicas != kube_deployment_status_replicas_available
      for: 10m
      labels:
        severity: warning
      annotations:
        summary: "Deployment {{ $labels.namespace }}/{{ $labels.deployment }} replica mismatch"
        description: "Deployment has {{ $value }} replicas available but expects {{ $labels.spec_replicas }}"
```

Apply:
```bash
kubectl apply -f prometheus-rules.yaml
```

### 8. Logging Stack - Loki

#### Install Loki Stack

```bash
# Add Grafana Loki repo
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

# Install Loki stack (Loki + Promtail + Grafana)
helm install loki grafana/loki-stack \
  -n monitoring \
  --set grafana.enabled=false \
  --set promtail.enabled=true \
  --set loki.persistence.enabled=true \
  --set loki.persistence.size=10Gi

# Check pods
kubectl get pods -n monitoring -l app=loki
kubectl get pods -n monitoring -l app=promtail
```

#### Configure Loki as Grafana Data Source

In Grafana UI:
1. Configuration → Data Sources → Add data source
2. Select Loki
3. URL: `http://loki:3100`
4. Save & test

#### Query Logs in Grafana

```logql
# All logs from namespace
{namespace="production"}

# Logs from specific pod
{namespace="production", pod="backend-xyz"}

# Filter by log level
{namespace="production"} |= "ERROR"

# Count errors
count_over_time({namespace="production"} |= "ERROR" [5m])

# Parse JSON logs
{namespace="production"} | json | level="error"

# Regex filter
{namespace="production"} |~ "error|exception"
```

### 9. Alternative: EFK Stack (Elasticsearch, Fluentd, Kibana)

```bash
# Install Elasticsearch
helm repo add elastic https://helm.elastic.co
helm install elasticsearch elastic/elasticsearch \
  -n logging \
  --create-namespace \
  --set replicas=1 \
  --set minimumMasterNodes=1 \
  --set resources.requests.memory=2Gi

# Install Kibana
helm install kibana elastic/kibana \
  -n logging \
  --set elasticsearchHosts=http://elasticsearch-master:9200

# Install Fluentd
kubectl apply -f https://raw.githubusercontent.com/fluent/fluentd-kubernetes-daemonset/master/fluentd-daemonset-elasticsearch.yaml

# Access Kibana
kubectl port-forward -n logging svc/kibana-kibana 5601:5601
open http://localhost:5601
```

### 10. Distributed Tracing with Jaeger

```bash
# Install Jaeger operator
kubectl create namespace observability
kubectl apply -f https://github.com/jaegertracing/jaeger-operator/releases/download/v1.42.0/jaeger-operator.yaml -n observability

# Create Jaeger instance
kubectl apply -f - <<EOF
apiVersion: jaegertracing.io/v1
kind: Jaeger
metadata:
  name: jaeger
  namespace: observability
spec:
  strategy: allInOne
  allInOne:
    image: jaegertracing/all-in-one:latest
    options:
      log-level: debug
  storage:
    type: memory
  ingress:
    enabled: true
  ui:
    options:
      dependencies:
        menuEnabled: true
EOF

# Check Jaeger
kubectl get jaeger -n observability
kubectl get pods -n observability

# Access Jaeger UI
kubectl port-forward -n observability svc/jaeger-query 16686:16686
open http://localhost:16686
```

#### Instrument Application for Tracing

```python
# Python with OpenTelemetry
from opentelemetry import trace
from opentelemetry.exporter.jaeger.thrift import JaegerExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

# Configure tracer
trace.set_tracer_provider(TracerProvider())
jaeger_exporter = JaegerExporter(
    agent_host_name="jaeger-agent.observability.svc.cluster.local",
    agent_port=6831,
)
trace.get_tracer_provider().add_span_processor(
    BatchSpanProcessor(jaeger_exporter)
)

# Use tracer
tracer = trace.get_tracer(__name__)

def my_function():
    with tracer.start_as_current_span("my_operation"):
        # Your code here
        pass
```

### 11. Application Performance Monitoring (APM)

#### Install Elastic APM

```bash
helm install apm-server elastic/apm-server \
  -n monitoring \
  --set apmConfig.apm-server.yml.output.elasticsearch.hosts=["http://elasticsearch-master:9200"]
```

#### Use in Django

```python
# Install elastic-apm
pip install elastic-apm

# settings.py
INSTALLED_APPS = [
    'elasticapm.contrib.django',
    # ...
]

ELASTIC_APM = {
    'SERVICE_NAME': 'myapp-backend',
    'SERVER_URL': 'http://apm-server:8200',
    'ENVIRONMENT': 'production',
}

MIDDLEWARE = [
    'elasticapm.contrib.django.middleware.TracingMiddleware',
    # ...
]
```

### 12. SLIs and SLOs

Define Service Level Indicators and Objectives:

```yaml
# SLI: API Availability
# SLO: 99.9% uptime

apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: slo-availability
  namespace: monitoring
spec:
  groups:
  - name: slos
    interval: 30s
    rules:
    # Total requests
    - record: slo:http_requests:total
      expr: sum(rate(http_requests_total[5m]))

    # Successful requests
    - record: slo:http_requests:success
      expr: sum(rate(http_requests_total{status!~"5.."}[5m]))

    # Availability percentage
    - record: slo:availability:ratio
      expr: slo:http_requests:success / slo:http_requests:total

    # SLO violation alert
    - alert: SLOViolation
      expr: slo:availability:ratio < 0.999
      for: 5m
      labels:
        severity: critical
      annotations:
        summary: "API availability below SLO"
        description: "Availability is {{ $value | humanizePercentage }}, target is 99.9%"
```

### 13. Dashboard as Code

Export and version control dashboards:

```bash
# Export dashboard JSON from Grafana
# Dashboard → Share → Export → Save to file

# Store in Git
git add grafana-dashboards/app-overview.json
git commit -m "Add app overview dashboard"

# Import via ConfigMap
kubectl create configmap grafana-dashboard-app \
  --from-file=app-overview.json \
  -n monitoring

# Or use Grafana dashboard provisioning
# See: https://grafana.com/docs/grafana/latest/administration/provisioning/
```

### 14. Monitoring Best Practices

```yaml
# Always set resource requests/limits for monitoring
resources:
  requests:
    cpu: 500m
    memory: 1Gi
  limits:
    cpu: 2000m
    memory: 4Gi

# Use persistent storage for metrics
persistence:
  enabled: true
  size: 50Gi
  storageClass: standard

# Configure retention
prometheus:
  retention: 30d
  retentionSize: 45GB

# Set up alerting rules early
# Tailor to your application's needs

# Use labels consistently
labels:
  environment: production
  team: backend
  service: api
```

### 15. Useful Grafana Plugins

```bash
# Install plugins in Grafana
kubectl set env deployment/prometheus-grafana \
  -n monitoring \
  GF_INSTALL_PLUGINS=grafana-piechart-panel,grafana-worldmap-panel

# Restart Grafana
kubectl rollout restart deployment/prometheus-grafana -n monitoring
```

## 🎯 Hands-On Exercise

1. **Install Prometheus and Grafana** using helm
2. **Import pre-built dashboards** for Kubernetes monitoring
3. **Create custom dashboard** for your application
4. **Set up alerts** for high CPU, memory, and error rates
5. **Configure Slack notifications** for alerts
6. **Install Loki** and query application logs
7. **Implement distributed tracing** with Jaeger
8. **Define SLOs** and create SLO dashboards

## 🔍 Key Takeaways

- Observability requires metrics, logs, and traces
- Prometheus collects metrics from Kubernetes and apps
- Grafana visualizes metrics with customizable dashboards
- AlertManager sends notifications based on alert rules
- Loki provides lightweight log aggregation
- Jaeger enables distributed tracing
- SLOs help measure service reliability
- Dashboard as code enables version control

## 📖 Additional Resources

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [PromQL Tutorial](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Loki Documentation](https://grafana.com/docs/loki/)
- [Jaeger Documentation](https://www.jaegertracing.io/docs/)

## ➡️ Next Steps

Move on to [Lesson 8](../lesson8/README.md) to learn disaster recovery and security!
