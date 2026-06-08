# Module 07 — Observabilité

> 🎯 **Objectif** : Construire un stack d'observabilité complet — métriques, logs, traces — et définir des SLOs actionnables pour les workloads Kubernetes.

---

## 7.1 Les 3 piliers de l'observabilité

```
┌──────────────────────────────────────────────────────────────────────┐
│                    Observabilité Kubernetes                           │
│                                                                        │
│  MÉTRIQUES              LOGS                    TRACES                │
│  (What is broken?)      (Why is it broken?)     (Where is slow?)      │
│                                                                        │
│  Prometheus             Loki                    Tempo/Jaeger           │
│  + Grafana              + Promtail/FluentBit     + OpenTelemetry       │
│                                                                        │
│  ← Alerting →           ← Debugging →           ← Profiling →         │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 7.2 Prometheus — Stack complète

### Installation kube-prometheus-stack

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.storageClassName=fast-ssd \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=100Gi \
  --set alertmanager.alertmanagerSpec.storage.volumeClaimTemplate.spec.resources.requests.storage=10Gi \
  --set grafana.persistence.enabled=true \
  --set grafana.persistence.size=10Gi
```

### ServiceMonitor — Scraping applicatif

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: api-monitor
  namespace: monitoring
  labels:
    release: kube-prometheus-stack   # ← Doit matcher le selector du Prometheus CR
spec:
  namespaceSelector:
    matchNames:
      - production
  selector:
    matchLabels:
      app: api
      monitoring: "true"
  endpoints:
    - port: metrics          # Nom du port dans le Service
      path: /metrics
      interval: 15s
      scrapeTimeout: 10s
      scheme: https
      tlsConfig:
        caFile: /etc/prometheus/certs/ca.crt
        insecureSkipVerify: false
      # Relabeling pour enrichir les métriques
      relabelings:
        - sourceLabels: [__meta_kubernetes_pod_node_name]
          targetLabel: node
        - sourceLabels: [__meta_kubernetes_namespace]
          targetLabel: namespace
      metricRelabelings:
        # Supprimer les métriques à haute cardinalité
        - sourceLabels: [__name__]
          regex: "go_.*"
          action: drop

---
# PodMonitor — pour les pods sans Service
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: workers-monitor
  namespace: monitoring
spec:
  namespaceSelector:
    matchNames: [production]
  selector:
    matchLabels:
      app: worker
  podMetricsEndpoints:
    - port: metrics
      interval: 30s
```

### PrometheusRule — Alertes

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: api-alerts
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  groups:
    - name: api.rules
      interval: 30s
      rules:
        # Alerte sur le taux d'erreurs (SLO-based)
        - alert: APIHighErrorRate
          expr: |
            (
              sum(rate(http_requests_total{job="api",status=~"5.."}[5m]))
              /
              sum(rate(http_requests_total{job="api"}[5m]))
            ) > 0.01
          for: 5m
          labels:
            severity: warning
            team: backend
          annotations:
            summary: "API error rate above 1%"
            description: "Error rate is {{ $value | humanizePercentage }} for the last 5 minutes"
            runbook_url: "https://wiki.internal.com/runbooks/api-errors"
        
        # Alerte latence P99
        - alert: APIHighLatency
          expr: |
            histogram_quantile(0.99,
              sum(rate(http_request_duration_seconds_bucket{job="api"}[5m])) by (le)
            ) > 2
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "API P99 latency above 2s"
        
        # Règle d'enregistrement (recording rule) pour optimiser les requêtes
        - record: job:http_requests:rate5m
          expr: sum(rate(http_requests_total[5m])) by (job, status)
        
        # Burn rate SLO (alerting avancé)
        - alert: SLOBudgetBurnRateHigh
          expr: |
            (
              sum(rate(http_requests_total{job="api",status=~"5.."}[1h]))
              /
              sum(rate(http_requests_total{job="api"}[1h]))
            ) > (14.4 * 0.001)   # 14.4x le budget d'erreur sur 1h
          for: 2m
          labels:
            severity: critical
            slo: availability
          annotations:
            summary: "Burn rate is too high — SLO at risk"
```

### PromQL avancé

```bash
# Taux d'erreurs par endpoint
sum(rate(http_requests_total{status=~"5.."}[5m])) by (path)
/
sum(rate(http_requests_total[5m])) by (path)

# Latence P50/P95/P99 par service
histogram_quantile(0.99,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service)
)

# Saturation CPU par namespace
sum(
  rate(container_cpu_usage_seconds_total{container!=""}[5m])
) by (namespace)
/
sum(
  kube_pod_container_resource_requests{resource="cpu"}
) by (namespace)

# Pods en état CrashLoopBackOff
kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"} == 1

# Memory working set vs requests (rightsizing)
sum(container_memory_working_set_bytes{container!=""}) by (pod, container, namespace)
/
sum(kube_pod_container_resource_requests{resource="memory", container!=""}) by (pod, container, namespace)

# Top 10 pods par consommation CPU
topk(10,
  sum(rate(container_cpu_usage_seconds_total{container!=""}[5m])) by (pod, namespace)
)

# Disponibilité SLO (% de requêtes réussies sur 30 jours)
1 - (
  sum(increase(http_requests_total{status=~"5.."}[30d]))
  /
  sum(increase(http_requests_total[30d]))
)
```

---

## 7.3 Alertmanager — Routage des alertes

```yaml
# alertmanager.yaml
global:
  resolve_timeout: 5m
  slack_api_url: 'https://hooks.slack.com/services/...'

route:
  group_by: [alertname, cluster, namespace]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 12h
  receiver: default
  
  routes:
    # Alertes critiques → PagerDuty
    - match:
        severity: critical
      receiver: pagerduty
      repeat_interval: 1h
    
    # Alertes SLO → canal dédié
    - match:
        slo: availability
      receiver: slo-slack
    
    # Silence les alertes watchdog
    - match:
        alertname: Watchdog
      receiver: null

receivers:
  - name: default
    slack_configs:
      - channel: '#alerts'
        title: '{{ .GroupLabels.alertname }}'
        text: >-
          {{ range .Alerts }}
            *Alert:* {{ .Annotations.summary }}
            *Details:* {{ .Annotations.description }}
            *Namespace:* {{ .Labels.namespace }}
          {{ end }}
  
  - name: pagerduty
    pagerduty_configs:
      - routing_key: '<PD_INTEGRATION_KEY>'
        description: '{{ .GroupLabels.alertname }}: {{ .CommonAnnotations.summary }}'
        severity: '{{ if eq .Labels.severity "critical" }}critical{{ else }}warning{{ end }}'
  
  - name: slo-slack
    slack_configs:
      - channel: '#slo-alerts'
        title: '🔥 SLO Alert: {{ .GroupLabels.alertname }}'

inhibit_rules:
  # Inhiber les alertes warning si critical présent pour le même service
  - source_match:
      severity: critical
    target_match:
      severity: warning
    equal: [alertname, namespace]
```

---

## 7.4 Loki — Centralisation des logs

### Architecture Loki

```bash
# Installation Loki Stack
helm install loki grafana/loki-stack \
  --namespace monitoring \
  --set loki.persistence.enabled=true \
  --set loki.persistence.size=50Gi \
  --set promtail.enabled=true \
  --set grafana.enabled=false    # Déjà installé
```

### Configuration Promtail

```yaml
# DaemonSet Promtail — collecte tous les logs des nœuds
apiVersion: v1
kind: ConfigMap
metadata:
  name: promtail-config
data:
  promtail.yaml: |
    server:
      http_listen_port: 9080
    
    clients:
      - url: http://loki:3100/loki/api/v1/push
    
    scrape_configs:
      - job_name: kubernetes-pods
        kubernetes_sd_configs:
          - role: pod
        
        pipeline_stages:
          # Parser JSON si l'app log en JSON
          - json:
              expressions:
                level: level
                msg: message
                timestamp: time
          
          # Extraire des labels depuis le log
          - labels:
              level:
          
          # Filtrer les logs de santé (trop verbeux)
          - drop:
              expression: '.*health.*'
              drop_counter_reason: health_check_noise
          
          # Parser les logs d'accès Nginx
          - regex:
              expression: >-
                (?P<remote_addr>\S+) - (?P<remote_user>\S+) \[(?P<time_local>.+)\]
                "(?P<method>\S+) (?P<request>\S+) (?P<protocol>\S+)"
                (?P<status>\d+) (?P<body_bytes_sent>\d+)
          
          - labels:
              method:
              status:
        
        relabel_configs:
          - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
            action: keep
            regex: true
          - source_labels: [__meta_kubernetes_namespace]
            target_label: namespace
          - source_labels: [__meta_kubernetes_pod_name]
            target_label: pod
          - source_labels: [__meta_kubernetes_container_name]
            target_label: container
          - source_labels: [__meta_kubernetes_pod_label_app]
            target_label: app
```

### LogQL — Requêtes Loki

```bash
# Logs d'un namespace avec filtrage
{namespace="production"} |= "ERROR"

# Parser JSON et filtrer sur un champ
{app="api"} | json | level="error" | line_format "{{.msg}}"

# Compter les erreurs par pod (métriques depuis les logs)
sum by (pod) (
  count_over_time({namespace="production"} |= "ERROR" [5m])
)

# Taux d'erreurs depuis les logs d'accès
sum(rate({app="nginx"} | logfmt | status=~"5.." [5m]))
/
sum(rate({app="nginx"} | logfmt [5m]))

# Logs lents (> 1s) dans les requêtes
{app="api"} | json | duration > 1s

# Corrélation avec les traces (si TraceID loggé)
{namespace="production"} | json | traceID="abc123def456"
```

---

## 7.5 OpenTelemetry & Tracing

### OpenTelemetry Operator

```bash
# Installation OTel Operator
helm install opentelemetry-operator open-telemetry/opentelemetry-operator \
  --namespace monitoring \
  --set manager.collectorImage.repository=otel/opentelemetry-collector-contrib
```

```yaml
# Collector OTel — pipeline de télémétrie
apiVersion: opentelemetry.io/v1alpha1
kind: OpenTelemetryCollector
metadata:
  name: otel-collector
  namespace: monitoring
spec:
  mode: DaemonSet   # ou Deployment, Sidecar, StatefulSet
  
  config: |
    receivers:
      otlp:
        protocols:
          grpc:
            endpoint: 0.0.0.0:4317
          http:
            endpoint: 0.0.0.0:4318
      
      # Auto-instrumentation Kubernetes
      k8s_events:
      kubeletstats:
        collection_interval: 15s
        auth_type: serviceAccount
        endpoint: "https://${K8S_NODE_NAME}:10250"
        insecure_skip_verify: true
    
    processors:
      batch:
        timeout: 1s
        send_batch_size: 1024
      
      memory_limiter:
        limit_mib: 512
        spike_limit_mib: 128
      
      # Enrichir avec les metadata K8s
      k8sattributes:
        auth_type: serviceAccount
        extract:
          metadata:
            - k8s.pod.name
            - k8s.namespace.name
            - k8s.deployment.name
            - k8s.node.name
    
    exporters:
      otlp/tempo:
        endpoint: tempo:4317
        tls:
          insecure: true
      
      prometheus:
        endpoint: "0.0.0.0:8889"
      
      loki:
        endpoint: http://loki:3100/loki/api/v1/push
    
    service:
      pipelines:
        traces:
          receivers: [otlp]
          processors: [memory_limiter, k8sattributes, batch]
          exporters: [otlp/tempo]
        metrics:
          receivers: [otlp, kubeletstats]
          processors: [batch]
          exporters: [prometheus]
        logs:
          receivers: [otlp, k8s_events]
          processors: [batch]
          exporters: [loki]

---
# Auto-instrumentation (injection automatique dans les Pods)
apiVersion: opentelemetry.io/v1alpha1
kind: Instrumentation
metadata:
  name: auto-instrumentation
  namespace: production
spec:
  exporter:
    endpoint: http://otel-collector:4318
  propagators:
    - tracecontext
    - baggage
    - b3multi
  sampler:
    type: parentbased_traceidratio
    argument: "0.1"    # 10% de sampling
  python:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-python:latest
  java:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-java:latest
  nodejs:
    image: ghcr.io/open-telemetry/opentelemetry-operator/autoinstrumentation-nodejs:latest
```

```yaml
# Activer l'auto-instrumentation par annotation
metadata:
  annotations:
    instrumentation.opentelemetry.io/inject-python: "true"
    # ou java, nodejs, dotnet, go
```

---

## 7.6 SLOs — Service Level Objectives

### Définition et calcul

```yaml
# SLO avec Prometheus Recording Rules
# Objectif : 99.9% de disponibilité sur 30 jours

# Étape 1 : Définir le "bon événement" (successful request)
# Étape 2 : Calculer l'error budget
# Étape 3 : Multi-window burn rate alerting

# Error budget = 1 - SLO = 0.1% sur 30 jours = 43.2 minutes

---
# Implémentation avec Pyrra ou Sloth
apiVersion: pyrra.dev/v1alpha1
kind: ServiceLevelObjective
metadata:
  name: api-availability
  namespace: monitoring
spec:
  target: "99.9"           # 99.9% de disponibilité
  window: 30d              # Fenêtre de calcul
  description: "API doit répondre avec succès 99.9% du temps"
  
  indicator:
    ratio:
      errors:
        metric: http_requests_total{job="api",status=~"5.."}
      total:
        metric: http_requests_total{job="api"}
```

### Multi-window burn rate alerting

```yaml
# Google SRE book - alerting sur le burn rate
# 4 alertes couvrent différentes fenêtres temporelles

rules:
  # 1. Critique - burn rapide (1h/5min)
  - alert: SLOBurnRateFast
    expr: |
      (
        job:slo:error_rate1h > (14.4 * 0.001)  # 14.4x budget
        and
        job:slo:error_rate5m > (14.4 * 0.001)
      )
    labels:
      severity: critical
      page: "true"
  
  # 2. Critique - burn modéré (6h/30min)
  - alert: SLOBurnRateSlow
    expr: |
      (
        job:slo:error_rate6h > (6 * 0.001)     # 6x budget
        and
        job:slo:error_rate30m > (6 * 0.001)
      )
    labels:
      severity: critical
      page: "true"
  
  # 3. Warning - burn sur 24h
  - alert: SLOBurnRateWarning24h
    expr: |
      job:slo:error_rate24h > (3 * 0.001)      # 3x budget
    labels:
      severity: warning
  
  # 4. Info - burn sur 3 jours (trend)
  - alert: SLOBurnRateTrend3d
    expr: |
      job:slo:error_rate3d > (1 * 0.001)       # Budget nominal
    labels:
      severity: info
```

---

## 7.7 Grafana — Dashboards

### Dashboard as Code

```json
{
  "dashboard": {
    "title": "API Service - SLO Dashboard",
    "panels": [
      {
        "title": "Error Budget Remaining",
        "type": "gauge",
        "targets": [{
          "expr": "1 - (sum(increase(http_requests_total{status=~'5..'}[30d])) / sum(increase(http_requests_total[30d]))) - 0.999"
        }],
        "fieldConfig": {
          "defaults": {
            "thresholds": {
              "steps": [
                {"value": 0, "color": "red"},
                {"value": 0.25, "color": "orange"},
                {"value": 0.5, "color": "green"}
              ]
            },
            "unit": "percentunit",
            "min": 0,
            "max": 0.001
          }
        }
      }
    ]
  }
}
```

```bash
# Importer un dashboard via la CLI Grafana
grafana-cli dashboards import dashboard.json

# Ou via l'API
curl -X POST \
  -H "Content-Type: application/json" \
  -d @dashboard.json \
  http://admin:password@grafana:3000/api/dashboards/import

# Grafana as code avec Grafonnet (Jsonnet)
# grr apply dashboards/
```

---

## 7.8 Lab — Stack d'observabilité complète

```bash
# Lab 1 : Déployer la stack complète
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack -n monitoring
helm install loki-stack grafana/loki-stack -n monitoring
helm install tempo grafana/tempo -n monitoring

# Accéder à Grafana
kubectl port-forward svc/kube-prometheus-stack-grafana 3000:80 -n monitoring
# user: admin / pass: prom-operator

# Lab 2 : Créer une alerte SLO
kubectl apply -f - <<EOF
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: slo-alert-test
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  groups:
    - name: slo.test
      rules:
        - alert: TestSLOAlert
          expr: vector(1)  # Toujours vrai pour tester
          for: 1m
          labels:
            severity: warning
          annotations:
            summary: "Test SLO alert"
EOF

# Lab 3 : Corréler logs, traces et métriques
# 1. Générer des erreurs
kubectl exec -it test-pod -- curl http://api/error
# 2. Chercher dans Grafana : Explore → Loki → {app="api"} |= "error"
# 3. Cliquer sur un TraceID → voir la trace dans Tempo
# 4. Voir les métriques corrélées dans Prometheus

# Lab 4 : Capacity planning
kubectl top nodes
kubectl top pods -A --sort-by=memory
```

---

## 📝 Résumé du module

| Outil | Rôle | Format |
|-------|------|--------|
| **Prometheus** | Métriques time-series | PromQL |
| **Alertmanager** | Routage et déduplication alertes | YAML config |
| **Grafana** | Visualisation | Dashboards JSON/Jsonnet |
| **Loki** | Logs agrégés | LogQL |
| **Promtail** | Collecte logs nœuds | DaemonSet |
| **OpenTelemetry** | Traces + corrélation | OTLP |
| **Tempo** | Backend traces | TraceQL |
| **SLOs** | Objectifs de service | Burn rate alerting |

---

*[← Module 06](./06-scheduling-avance.md) | [Module 08 : GitOps & CI/CD →](./08-gitops-cicd.md)*
