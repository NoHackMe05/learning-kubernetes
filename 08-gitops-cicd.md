# Module 08 - GitOps & CI/CD

> 🎯 **Objectif** : Maîtriser les outils de templating (Helm, Kustomize), implémenter le GitOps avec ArgoCD/Flux et orchestrer des déploiements progressifs.

---

## 8.1 Helm - Gestion avancée des charts

### Structure d'un chart professionnel

```
mychart/
├── Chart.yaml              # Métadonnées du chart
├── Chart.lock              # Dépendances lockées
├── values.yaml             # Valeurs par défaut
├── values-staging.yaml     # Override staging
├── values-production.yaml  # Override production
├── templates/
│   ├── _helpers.tpl        # Fonctions réutilisables (partials)
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   ├── pdb.yaml
│   ├── serviceaccount.yaml
│   ├── configmap.yaml
│   ├── NOTES.txt           # Affiché après installation
│   └── tests/
│       └── test-connection.yaml
└── charts/                 # Dépendances
    └── postgresql/
```

### Chart.yaml complet

```yaml
apiVersion: v2
name: myapp
description: Production-grade API service
type: application        # application | library
version: 1.4.2           # Version du chart (SemVer)
appVersion: "2.1.0"      # Version de l'application

keywords:
  - api
  - backend

maintainers:
  - name: DevOps Team
    email: devops@example.com

dependencies:
  - name: postgresql
    version: "~13.0"      # Tilde = patch updates seulement
    repository: https://charts.bitnami.com/bitnami
    condition: postgresql.enabled   # Activable via values
  - name: redis
    version: ">=17.0 <18.0"
    repository: https://charts.bitnami.com/bitnami
    condition: redis.enabled
```

### _helpers.tpl - Fonctions avancées

```go
{{/*
Expand the name of the chart - convention standard
*/}}
{{- define "myapp.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Labels communs à toutes les ressources
*/}}
{{- define "myapp.labels" -}}
helm.sh/chart: {{ include "myapp.chart" . }}
{{ include "myapp.selectorLabels" . }}
{{- if .Chart.AppVersion }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
{{- end }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
app.kubernetes.io/part-of: {{ .Values.global.applicationName | default .Chart.Name }}
{{- end }}

{{/*
Selector labels - stables, ne jamais changer après déploiement
*/}}
{{- define "myapp.selectorLabels" -}}
app.kubernetes.io/name: {{ include "myapp.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}

{{/*
Merge des ressources avec les defaults - pattern avancé
*/}}
{{- define "myapp.resources" -}}
{{- $defaults := dict "requests" (dict "cpu" "100m" "memory" "128Mi") "limits" (dict "cpu" "500m" "memory" "512Mi") }}
{{- toYaml (mergeOverwrite $defaults .Values.resources) }}
{{- end }}

{{/*
Génération de checksum pour forcer le rolling update lors d'un changement de ConfigMap
*/}}
{{- define "myapp.configChecksum" -}}
checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
{{- end }}
```

### values.yaml avec validation

```yaml
# values.yaml
global:
  imageRegistry: "registry.internal.com"
  applicationName: "myplatform"

replicaCount: 3

image:
  repository: myapp/api
  tag: ""             # Laissé vide → utilise appVersion
  pullPolicy: IfNotPresent
  pullSecrets: []

serviceAccount:
  create: true
  annotations: {}

podAnnotations:
  prometheus.io/scrape: "true"
  prometheus.io/port: "9090"

podSecurityContext:
  runAsNonRoot: true
  runAsUser: 1000
  fsGroup: 1000

securityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: [ALL]

resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    cpu: 1000m
    memory: 512Mi

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 20
  targetCPUUtilizationPercentage: 70
  targetMemoryUtilizationPercentage: 80

ingress:
  enabled: true
  className: nginx
  annotations: {}
  hosts:
    - host: api.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - hosts: [api.example.com]
      secretName: api-tls

postgresql:
  enabled: true
  auth:
    database: myapp
    existingSecret: postgresql-credentials

# ← Schéma de validation
```

### values.schema.json - Validation des valeurs

```json
{
  "$schema": "http://json-schema.org/draft-07/schema",
  "type": "object",
  "required": ["image", "replicaCount"],
  "properties": {
    "replicaCount": {
      "type": "integer",
      "minimum": 1,
      "maximum": 100
    },
    "image": {
      "type": "object",
      "required": ["repository"],
      "properties": {
        "repository": { "type": "string" },
        "tag": { "type": "string" },
        "pullPolicy": {
          "type": "string",
          "enum": ["Always", "IfNotPresent", "Never"]
        }
      }
    },
    "resources": {
      "type": "object",
      "properties": {
        "requests": {
          "type": "object",
          "required": ["cpu", "memory"]
        }
      }
    }
  }
}
```

### Helm Commands avancées

```bash
# Installation avec override de valeurs multiples
helm install myapp ./mychart \
  -f values.yaml \
  -f values-production.yaml \
  --set image.tag=v2.1.0 \
  --set replicaCount=5 \
  --namespace production \
  --create-namespace \
  --atomic \               # Rollback auto si échec
  --timeout 10m \
  --wait

# Diff avant upgrade (plugin helm-diff)
helm plugin install https://github.com/databus23/helm-diff
helm diff upgrade myapp ./mychart -f values-production.yaml

# Debug du rendu des templates
helm template myapp ./mychart -f values-production.yaml \
  --debug \
  --validate \              # Validation contre l'API Server
  --dry-run server > rendered.yaml

# Rollback
helm history myapp -n production
helm rollback myapp 3 -n production --wait

# Tester après déploiement
helm test myapp -n production --logs

# Packaging et publication
helm package ./mychart --sign --key 'DevOps Team' --keyring ~/.gnupg/pubring.gpg
helm push mychart-1.4.2.tgz oci://registry.internal.com/helm-charts
```

---

## 8.2 Kustomize - Patches déclaratifs

### Structure de répertoires

```
k8s/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   └── configmap.yaml
└── overlays/
    ├── staging/
    │   ├── kustomization.yaml
    │   ├── patch-replicas.yaml
    │   └── patch-resources.yaml
    └── production/
        ├── kustomization.yaml
        ├── patch-replicas.yaml
        ├── patch-hpa.yaml
        └── secret-generator.yaml
```

### base/kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml
  - configmap.yaml
  - hpa.yaml

# Labels ajoutés à toutes les ressources
commonLabels:
  app.kubernetes.io/managed-by: kustomize
  environment: base

# Générateur de ConfigMap avec hash suffix
# → Force le rolling update lors d'un changement
configMapGenerator:
  - name: app-config
    literals:
      - LOG_LEVEL=info
      - METRICS_PORT=9090
    files:
      - config.yaml
    options:
      disableNameSuffixHash: false  # true pour les références statiques

secretGenerator:
  - name: app-secrets
    envs:
      - .env.base
    type: Opaque
```

### overlays/production/kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: production

resources:
  - ../../base
  - pdb.yaml                    # Ressource additionnelle production
  - networkpolicy.yaml

# Remplacer l'image avec le digest précis
images:
  - name: myapp/api
    newName: registry.internal.com/myapp/api
    newTag: v2.1.0@sha256:abc123...

# Patches stratégiques (merge)
patches:
  - path: patch-replicas.yaml
  - path: patch-resources.yaml
  
  # Patch inline
  - patch: |
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: api
      spec:
        template:
          spec:
            containers:
              - name: api
                env:
                  - name: ENVIRONMENT
                    value: production
                  - name: LOG_FORMAT
                    value: json
  
  # Patch JSON6902 (chirurgical)
  - target:
      kind: Deployment
      name: api
    patch: |
      - op: add
        path: /spec/template/spec/topologySpreadConstraints
        value:
          - maxSkew: 1
            topologyKey: topology.kubernetes.io/zone
            whenUnsatisfiable: DoNotSchedule
            labelSelector:
              matchLabels:
                app: api

# Transformers
namePrefix: prod-
nameSuffix: ""

replicas:
  - name: api
    count: 5

# Components (Kustomize 4.1+) - réutilisabilité
components:
  - ../../components/monitoring
  - ../../components/security-hardening
```

```bash
# Build et appliquer
kubectl kustomize overlays/production | kubectl apply -f -
# ou
kubectl apply -k overlays/production

# Diff
kubectl diff -k overlays/production

# Voir le rendu
kubectl kustomize overlays/production
```

---

## 8.3 ArgoCD - GitOps Pull

### Architecture ArgoCD

```
Git Repository
     │
     │ poll / webhook
     ▼
┌──────────────────────────────────────────────┐
│               ArgoCD                          │
│                                               │
│  ┌─────────────┐    ┌──────────────────────┐  │
│  │  API Server │    │  Application         │  │
│  │  (UI/CLI)   │    │  Controller          │  │
│  └─────────────┘    │  (Reconciliation)    │  │
│                     └──────────────────────┘  │
│  ┌─────────────┐    ┌──────────────────────┐  │
│  │  Repo Server│    │  Dex (SSO/OIDC)      │  │
│  │  (render)   │    └──────────────────────┘  │
│  └─────────────┘                              │
└──────────────────────────────────────────────┘
     │
     │ apply
     ▼
Target Cluster(s)
```

### Installation ArgoCD

```bash
helm install argocd argo/argo-cd \
  --namespace argocd --create-namespace \
  --set server.extraArgs[0]="--insecure" \
  --set configs.params."server\.insecure"=true \
  --set server.ingress.enabled=true \
  --set server.ingress.hostname=argocd.internal.com
```

### Application ArgoCD

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp-production
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io   # Cleanup à la suppression
spec:
  project: production      # ArgoCD Project pour RBAC
  
  source:
    repoURL: https://github.com/myorg/k8s-configs.git
    targetRevision: main
    path: apps/myapp/overlays/production
    
    # Pour Helm
    # helm:
    #   chart: myapp
    #   version: "1.4.2"
    #   valueFiles:
    #     - values.yaml
    #     - values-production.yaml
    #   parameters:
    #     - name: image.tag
    #       value: v2.1.0
    
    # Multi-sources (ArgoCD 2.6+)
    # sources:
    #   - repoURL: https://charts.myorg.com
    #     chart: myapp
    #     targetRevision: "1.4.2"
    #   - repoURL: https://github.com/myorg/k8s-configs.git
    #     targetRevision: main
    #     path: values/production
    #     ref: values
  
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  
  syncPolicy:
    automated:
      prune: true          # Supprimer les ressources orphelines
      selfHeal: true       # Re-synchroniser si quelqu'un modifie manuellement
      allowEmpty: false    # Refuser un état vide
    
    syncOptions:
      - Validate=true
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
      - PruneLast=true     # Pruner après apply (safe)
      - ApplyOutOfSyncOnly=true  # N'appliquer que ce qui a changé
      - RespectIgnoreDifferences=true
      - ServerSideApply=true    # SSA pour éviter les conflits de champs
    
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
  
  # Ignorer certaines différences (ex: champs gérés par d'autres controllers)
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas   # Ignoré si HPA est actif
    - group: ""
      kind: ServiceAccount
      jsonPointers:
        - /secrets
```

### AppProject - Multi-tenancy

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: production
  namespace: argocd
spec:
  description: Production workloads
  
  sourceRepos:
    - "https://github.com/myorg/*"
    - "https://charts.myorg.com"
  
  destinations:
    - namespace: production
      server: https://kubernetes.default.svc
    - namespace: monitoring
      server: https://kubernetes.default.svc
  
  clusterResourceWhitelist:
    - group: ""
      kind: Namespace
    - group: rbac.authorization.k8s.io
      kind: ClusterRole
  
  namespaceResourceBlacklist:
    - group: ""
      kind: LimitRange   # L'équipe appli ne peut pas modifier les LimitRange
  
  roles:
    - name: developer
      policies:
        - p, proj:production:developer, applications, get, production/*, allow
        - p, proj:production:developer, applications, sync, production/*, allow
      groups:
        - myorg:developers
```

### ApplicationSet - Génération dynamique

```yaml
# Déployer sur plusieurs clusters depuis un seul manifest
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: myapp-all-clusters
  namespace: argocd
spec:
  goTemplate: true
  generators:
    # Liste statique de clusters
    - list:
        elements:
          - cluster: staging
            url: https://staging.k8s.internal
            env: staging
            replicas: "2"
          - cluster: production-eu
            url: https://prod-eu.k8s.internal
            env: production
            replicas: "10"
          - cluster: production-us
            url: https://prod-us.k8s.internal
            env: production
            replicas: "10"
    
    # Ou : depuis les clusters enregistrés dans ArgoCD
    # - clusters:
    #     selector:
    #       matchLabels:
    #         environment: production
    
    # Ou : depuis les branches Git
    # - git:
    #     repoURL: https://github.com/myorg/k8s-configs
    #     revision: HEAD
    #     directories:
    #       - path: clusters/*
  
  template:
    metadata:
      name: "myapp-{{.cluster}}"
    spec:
      project: production
      source:
        repoURL: https://github.com/myorg/k8s-configs
        targetRevision: main
        path: "apps/myapp/overlays/{{.env}}"
        kustomize:
          patches:
            - target:
                kind: Deployment
                name: api
              patch: |
                - op: replace
                  path: /spec/replicas
                  value: {{.replicas}}
      destination:
        server: "{{.url}}"
        namespace: myapp
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

---

## 8.4 Flux - Alternative GitOps

```bash
# Bootstrap Flux sur un cluster
flux bootstrap github \
  --owner=myorg \
  --repository=fleet-infra \
  --branch=main \
  --path=./clusters/production \
  --personal
```

```yaml
# GitRepository - source
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: myapp
  namespace: flux-system
spec:
  interval: 1m
  url: https://github.com/myorg/k8s-configs
  ref:
    branch: main
  secretRef:
    name: github-credentials

---
# Kustomization Flux
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: myapp-production
  namespace: flux-system
spec:
  interval: 10m
  path: ./apps/myapp/overlays/production
  prune: true
  sourceRef:
    kind: GitRepository
    name: myapp
  healthChecks:
    - apiVersion: apps/v1
      kind: Deployment
      name: api
      namespace: production
  postBuild:
    substitute:
      IMAGE_TAG: v2.1.0
    substituteFrom:
      - kind: ConfigMap
        name: cluster-vars

---
# ImageRepository + ImagePolicy - mise à jour auto des images
apiVersion: image.toolkit.fluxcd.io/v1beta2
kind: ImageRepository
metadata:
  name: myapp-api
spec:
  image: registry.internal.com/myapp/api
  interval: 5m
  secretRef:
    name: registry-credentials

---
apiVersion: image.toolkit.fluxcd.io/v1beta2
kind: ImagePolicy
metadata:
  name: myapp-api
spec:
  imageRepositoryRef:
    name: myapp-api
  policy:
    semver:
      range: ">=2.0.0 <3.0.0"

---
# ImageUpdateAutomation - commit automatique dans Git
apiVersion: image.toolkit.fluxcd.io/v1beta2
kind: ImageUpdateAutomation
metadata:
  name: myapp
spec:
  interval: 30m
  sourceRef:
    kind: GitRepository
    name: fleet-infra
  git:
    checkout:
      ref:
        branch: main
    commit:
      author:
        name: Flux Bot
        email: flux@myorg.com
      messageTemplate: "chore: update {{.AutomationObject.Name}} to {{.NewValue}}"
    push:
      branch: main
  update:
    strategy: Setters
    path: ./apps
```

---

## 8.5 Progressive Delivery - Argo Rollouts

```bash
# Installation
helm install argo-rollouts argo/argo-rollouts \
  --namespace argo-rollouts --create-namespace \
  --set dashboard.enabled=true
```

```yaml
# Canary deployment avec analyse automatisée
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: api
  namespace: production
spec:
  replicas: 10
  selector:
    matchLabels:
      app: api
  
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: registry.internal.com/myapp/api:v2.1.0
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
  
  strategy:
    canary:
      # Référence au Service stable et canary
      stableService: api-stable
      canaryService: api-canary
      
      # Intégration Ingress pour le traffic splitting
      trafficRouting:
        nginx:
          stableIngress: api-ingress
      
      # Étapes de déploiement progressif
      steps:
        - setWeight: 5         # 5% du trafic → canary
        - pause: {duration: 5m}
        - analysis:            # Analyse automatique
            templates:
              - templateName: success-rate
            args:
              - name: service-name
                value: api-canary
        - setWeight: 20
        - pause: {duration: 10m}
        - analysis:
            templates:
              - templateName: success-rate
              - templateName: latency-p99
        - setWeight: 50
        - pause: {duration: 10m}
        - setWeight: 100       # Promotion complète
      
      # Rollback automatique si KO
      antiAffinity:
        requiredDuringSchedulingIgnoredDuringExecution: {}
      
      # Durée maximale avant rollback forcé
      progressDeadlineSeconds: 3600

---
# AnalysisTemplate - critères de succès
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
spec:
  args:
    - name: service-name
  metrics:
    - name: success-rate
      interval: 2m
      count: 5             # 5 mesures consécutives
      successCondition: result[0] >= 0.99   # 99% de succès
      failureCondition: result[0] < 0.95    # Rollback si < 95%
      provider:
        prometheus:
          address: http://prometheus:9090
          query: |
            sum(irate(http_requests_total{
              service="{{args.service-name}}",
              status!~"5.."
            }[2m]))
            /
            sum(irate(http_requests_total{
              service="{{args.service-name}}"
            }[2m]))

---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: latency-p99
spec:
  metrics:
    - name: p99-latency
      interval: 2m
      count: 3
      successCondition: result[0] < 0.5    # < 500ms
      provider:
        prometheus:
          address: http://prometheus:9090
          query: |
            histogram_quantile(0.99,
              sum(rate(http_request_duration_seconds_bucket{
                service="{{args.service-name}}"
              }[2m])) by (le)
            )
```

```bash
# Commandes kubectl-argo-rollouts
kubectl argo rollouts get rollout api --watch
kubectl argo rollouts promote api          # Passer à l'étape suivante
kubectl argo rollouts abort api            # Rollback immédiat
kubectl argo rollouts set image api api=registry.internal.com/myapp/api:v2.2.0
```

---

## 8.6 Lab - Pipeline GitOps complet

```bash
# Lab 1 : Helm chart avec tests
helm create myapp-chart
# Remplir les templates...
helm lint myapp-chart/
helm template myapp-chart/ --validate
helm install myapp-test myapp-chart/ --dry-run
helm install myapp myapp-chart/ -n test --wait
helm test myapp -n test

# Lab 2 : ArgoCD App of Apps pattern
# Créer un "root" Application qui gère toutes les autres
kubectl apply -f - <<EOF
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/argocd-apps
    targetRevision: HEAD
    path: apps
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF

# Lab 3 : Canary avec Argo Rollouts
kubectl apply -f rollout.yaml
kubectl argo rollouts get rollout api --watch
# Promouvoir manuellement
kubectl argo rollouts promote api --full
```

---

## 📝 Résumé du module

| Outil | Rôle | Pattern |
|-------|------|---------|
| **Helm** | Packaging et templating | Chart + Values par env |
| **Kustomize** | Patches sans fork | Base + Overlays |
| **ArgoCD** | GitOps Pull, multi-cluster | App of Apps, ApplicationSet |
| **Flux** | GitOps Pull, image automation | Kustomization + ImagePolicy |
| **Argo Rollouts** | Progressive delivery | Canary + Analysis |

---

*[← Module 07](./07-observabilite.md) | [Module 09 : Extensions & Opérateurs →](./09-extensions-operateurs.md)*
