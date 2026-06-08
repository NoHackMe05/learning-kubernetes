# Module 06 - Scheduling & Resource Management

> 🎯 **Objectif** : Contrôler finement le placement des Pods, gérer les ressources au niveau cluster, et configurer l'autoscaling multi-dimensionnel.

---

## 6.1 Taints & Tolerations

### Anatomie d'une Taint

```bash
# Format : key=value:effect
# Effects : NoSchedule | PreferNoSchedule | NoExecute

# Taint un nœud (réserve pour GPU workloads)
kubectl taint node gpu-node-1 nvidia.com/gpu=true:NoSchedule
kubectl taint node gpu-node-1 high-memory=true:NoExecute

# Supprimer une taint
kubectl taint node gpu-node-1 nvidia.com/gpu:NoSchedule-

# Voir les taints d'un nœud
kubectl describe node gpu-node-1 | grep -A 5 Taints:
```

```yaml
# Pod avec toleration pour GPU node
spec:
  tolerations:
    # Tolère exactement la taint nvidia.com/gpu=true:NoSchedule
    - key: nvidia.com/gpu
      operator: Equal      # Equal | Exists
      value: "true"
      effect: NoSchedule
    
    # Tolère TOUTES les taints de type NoSchedule
    - operator: Exists
      effect: NoSchedule
    
    # Tolère une taint NoExecute avec délai
    - key: node.kubernetes.io/not-ready
      operator: Exists
      effect: NoExecute
      tolerationSeconds: 300   # 5min avant éviction
```

### Taints système importantes

| Taint | Signification | Tolération auto |
|-------|---------------|-----------------|
| `node.kubernetes.io/not-ready:NoExecute` | Nœud pas prêt | kubelet, DaemonSets |
| `node.kubernetes.io/unreachable:NoExecute` | Nœud injoignable | kubelet, DaemonSets |
| `node.kubernetes.io/disk-pressure:NoSchedule` | Disque plein | - |
| `node.kubernetes.io/memory-pressure:NoSchedule` | RAM faible | - |
| `node.kubernetes.io/pid-pressure:NoSchedule` | PIDs épuisés | - |
| `node-role.kubernetes.io/control-plane:NoSchedule` | Nœud master | DaemonSets systèmes |

---

## 6.2 Node Affinity & Pod Affinity

### Node Affinity

```yaml
spec:
  affinity:
    nodeAffinity:
      # OBLIGATOIRE : le Pod ne sera pas schedulé autrement
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          # OR entre les termes
          - matchExpressions:
              # AND entre les expressions
              - key: topology.kubernetes.io/zone
                operator: In
                values:
                  - eu-west-1a
                  - eu-west-1b
              - key: node.kubernetes.io/instance-type
                operator: In
                values:
                  - m5.xlarge
                  - m5.2xlarge
          - matchExpressions:
              - key: kubernetes.io/arch
                operator: In
                values: [amd64]
      
      # PRÉFÉRENCE : le scheduler essaie, mais n'est pas bloqué
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100    # 1-100
          preference:
            matchExpressions:
              - key: node-type
                operator: In
                values: [high-performance]
        - weight: 50
          preference:
            matchExpressions:
              - key: storage
                operator: In
                values: [nvme]
```

### Pod Affinity & Anti-Affinity

```yaml
spec:
  affinity:
    # Colocaliser avec les pods du même service (latence)
    podAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchLabels:
                app: cache
            topologyKey: kubernetes.io/hostname  # Même nœud
    
    # Anti-affinité : répartir les répliques
    podAntiAffinity:
      # Dur : jamais deux pods api sur le même nœud
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app: api
          topologyKey: kubernetes.io/hostname
      
      # Souple : préférer des zones différentes
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchLabels:
                app: api
            topologyKey: topology.kubernetes.io/zone
```

---

## 6.3 Resource Requests & Limits

### Modèle de ressources

```yaml
containers:
  - name: api
    resources:
      requests:
        # Réservé sur le nœud (pour le scheduling)
        cpu: "250m"      # 250 millicores = 0.25 CPU
        memory: "256Mi"
        # GPU (resource extended)
        nvidia.com/gpu: "1"
        # Hugepages
        hugepages-2Mi: "100Mi"
      
      limits:
        # Maximum absolu (OOMKill si dépassé pour mémoire)
        cpu: "1000m"     # CPU throttling si dépassé
        memory: "512Mi"  # OOMKill si dépassé → restart du container
        nvidia.com/gpu: "1"
```

### ⚠️ CPU vs Mémoire : comportements différents

| Ressource | Dépassement des requests | Dépassement des limits |
|-----------|--------------------------|------------------------|
| **CPU** | Throttling (ralentissement) | Throttling fort |
| **Mémoire** | Possible (best-effort) | OOMKill → restart |

### Quality of Service (QoS)

```bash
# Guaranteed : requests == limits (pour CPU ET mémoire)
# → Jamais évicté sauf en cas de pression extrême

# Burstable : requests < limits, ou pas de limits
# → Éviction possible sous pression mémoire

# BestEffort : aucune requests ni limits
# → Évicté en premier, limités par le scheduler

kubectl get pod my-pod -o jsonpath='{.status.qosClass}'
```

```yaml
# Guaranteed QoS (recommandé pour prod stateful)
resources:
  requests:
    cpu: "500m"
    memory: "1Gi"
  limits:
    cpu: "500m"    # Identique aux requests
    memory: "1Gi"

# Burstable (acceptable pour API stateless)
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"
  limits:
    cpu: "2000m"   # Burst possible
    memory: "512Mi"
```

---

## 6.4 LimitRange & ResourceQuota

### LimitRange - Valeurs par défaut et contraintes

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: production-limits
  namespace: production
spec:
  limits:
    # Limites par container
    - type: Container
      default:           # Limite par défaut si non spécifiée
        cpu: "500m"
        memory: "256Mi"
      defaultRequest:    # Request par défaut si non spécifiée
        cpu: "100m"
        memory: "128Mi"
      max:               # Maximum autorisé
        cpu: "4"
        memory: "4Gi"
      min:               # Minimum requis
        cpu: "50m"
        memory: "64Mi"
      maxLimitRequestRatio:   # Ratio max limit/request
        cpu: "10"
        memory: "4"
    
    # Limites par Pod
    - type: Pod
      max:
        cpu: "8"
        memory: "8Gi"
    
    # Limites sur les PVC
    - type: PersistentVolumeClaim
      max:
        storage: "50Gi"
      min:
        storage: "1Gi"
```

### ResourceQuota - Budget par namespace

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: production-quota
  namespace: production
spec:
  hard:
    # Ressources de calcul
    requests.cpu: "20"
    requests.memory: "40Gi"
    limits.cpu: "40"
    limits.memory: "80Gi"
    
    # Objets Kubernetes
    pods: "100"
    services: "20"
    services.loadbalancers: "5"
    services.nodeports: "0"       # Interdire NodePort
    persistentvolumeclaims: "30"
    secrets: "50"
    configmaps: "50"
    
    # Stockage par StorageClass
    requests.storage: "500Gi"
    fast-ssd.storageclass.storage.k8s.io/requests.storage: "200Gi"
    
    # Par priorité de Pod
    requests.cpu: "10"
    scopeSelector:
      matchExpressions:
        - operator: In
          scopeName: PriorityClass
          values: [high-priority]
```

```bash
# Voir l'utilisation des quotas
kubectl describe resourcequota production-quota -n production
kubectl get resourcequota -n production -o yaml
```

---

## 6.5 PriorityClass

```yaml
# Classe haute priorité (ne pas toucher aux pods systèmes)
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 100000              # Plus élevé = priorité plus haute
globalDefault: false
preemptionPolicy: PreemptLowerPriority  # ou Never
description: "Pour les workloads critiques production"

---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: batch-low-priority
value: 1000
preemptionPolicy: Never    # Ne peut pas évincer d'autres pods
description: "Tâches batch non urgentes"

---
# Priorités système réservées
# system-cluster-critical : 2000001000 (etcd, coredns...)
# system-node-critical    : 2000000000 (kubelet, cni...)
```

```yaml
spec:
  priorityClassName: high-priority
```

---

## 6.6 HPA - Horizontal Pod Autoscaler

### HPA avancé (multi-métriques)

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  
  minReplicas: 3
  maxReplicas: 50
  
  metrics:
    # Métrique CPU standard
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70   # % des requests
    
    # Métrique mémoire
    - type: Resource
      resource:
        name: memory
        target:
          type: AverageValue
          averageValue: 400Mi
    
    # Métrique custom (via custom.metrics.k8s.io)
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: "1000"
    
    # Métrique externe (queue length, etc.)
    - type: External
      external:
        metric:
          name: sqs_queue_length
          selector:
            matchLabels:
              queue: api-requests
        target:
          type: Value
          value: "100"
  
  # Comportement de scaling
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60    # Attendre 60s avant autre scale up
      policies:
        - type: Pods
          value: 5                      # Max 5 pods par période
          periodSeconds: 60
        - type: Percent
          value: 100                    # Ou doubler
          periodSeconds: 60
      selectPolicy: Max                 # Prendre la politique la plus agressive
    
    scaleDown:
      stabilizationWindowSeconds: 300   # 5min avant de scale down
      policies:
        - type: Pods
          value: 2
          periodSeconds: 60
        - type: Percent
          value: 10
          periodSeconds: 60
      selectPolicy: Min                 # Politique la plus conservatrice
```

```bash
# Surveiller le HPA
kubectl get hpa -w
kubectl describe hpa api-hpa

# Voir les métriques actuelles
kubectl get hpa api-hpa -o jsonpath='{.status.currentMetrics}'
```

---

## 6.7 VPA - Vertical Pod Autoscaler

```bash
# Installation VPA
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler/
./hack/vpa-install.sh
```

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: api-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  
  updatePolicy:
    updateMode: "Auto"    # Off | Initial | Recreate | Auto
    # Off      : recommendations seulement (read-only)
    # Initial  : applique au démarrage du Pod seulement
    # Recreate : evict et recréé (avec PDB respecté)
    # Auto     : même que Recreate actuellement
  
  resourcePolicy:
    containerPolicies:
      - containerName: api
        minAllowed:
          cpu: "100m"
          memory: "128Mi"
        maxAllowed:
          cpu: "4"
          memory: "8Gi"
        controlledResources: ["cpu", "memory"]
        controlledValues: RequestsAndLimits  # ou RequestsOnly

---
# Voir les recommandations VPA
# kubectl describe vpa api-vpa
# Recommendation:
#   Container Recommendations:
#     Container Name:  api
#     Lower Bound:     cpu: 500m, memory: 256Mi
#     Target:          cpu: 800m, memory: 400Mi
#     Upper Bound:     cpu: 2, memory: 1Gi
```

### ⚠️ HPA + VPA : attention aux conflits

- Ne pas contrôler CPU avec VPA si HPA est basé sur CPU
- VPA en mode `RequestsOnly` + HPA sur métriques custom = compatible
- Recommandé : VPA en mode `Off` (recommendations) + HPA sur métriques business

---

## 6.8 KEDA - Kubernetes Event-Driven Autoscaling

```bash
# Installation KEDA
helm repo add kedacore https://kedacore.github.io/charts
helm install keda kedacore/keda --namespace keda --create-namespace
```

```yaml
# Scale depuis 0 basé sur une file SQS
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: worker-scaledobject
  namespace: production
spec:
  scaleTargetRef:
    name: worker-deployment
  
  pollingInterval: 15        # Vérifier toutes les 15 secondes
  cooldownPeriod: 300        # Attendre 5min avant scale-to-zero
  idleReplicaCount: 0        # Permet de scaler à ZÉRO
  minReplicaCount: 0
  maxReplicaCount: 100
  
  triggers:
    # SQS Queue
    - type: aws-sqs-queue
      metadata:
        queueURL: https://sqs.eu-west-1.amazonaws.com/123456789/my-queue
        queueLength: "5"      # 1 pod par 5 messages
        awsRegion: eu-west-1
      authenticationRef:
        name: keda-aws-credentials
    
    # Kafka topic lag
    - type: kafka
      metadata:
        bootstrapServers: kafka:9092
        consumerGroup: my-consumer-group
        topic: events
        lagThreshold: "50"
    
    # Prometheus metric
    - type: prometheus
      metadata:
        serverAddress: http://prometheus:9090
        metricName: http_requests_total
        query: sum(rate(http_requests_total{job="api"}[2m]))
        threshold: "100"
    
    # Cron (scale préventif)
    - type: cron
      metadata:
        timezone: Europe/Paris
        start: 30 8 * * 1-5    # 8h30 du lundi au vendredi
        end: 0 19 * * 1-5      # 19h00
        desiredReplicas: "10"

---
# ScaledJob pour les workloads batch
apiVersion: keda.sh/v1alpha1
kind: ScaledJob
metadata:
  name: batch-processor
spec:
  jobTargetRef:
    template:
      spec:
        containers:
          - name: processor
            image: myapp/processor:latest
        restartPolicy: Never
  pollingInterval: 30
  maxReplicaCount: 20
  triggers:
    - type: aws-sqs-queue
      metadata:
        queueURL: https://sqs.eu-west-1.amazonaws.com/.../batch-queue
        queueLength: "1"      # 1 job par message
```

---

## 6.9 Cluster Autoscaler

```yaml
# Deployment Cluster Autoscaler (AWS)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cluster-autoscaler
  namespace: kube-system
spec:
  template:
    spec:
      containers:
        - name: cluster-autoscaler
          image: registry.k8s.io/autoscaling/cluster-autoscaler:v1.29.0
          command:
            - ./cluster-autoscaler
            - --v=4
            - --stderrthreshold=info
            - --cloud-provider=aws
            - --skip-nodes-with-local-storage=false
            - --expander=least-waste    # least-waste | random | priority
            - --scale-down-enabled=true
            - --scale-down-delay-after-add=5m
            - --scale-down-unneeded-time=10m
            - --scale-down-utilization-threshold=0.5
            - --balance-similar-node-groups=true
            - --nodes=1:20:eks-workers-group
```

### Karpenter - Alternative moderne (AWS)

```yaml
# NodePool Karpenter
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: default
spec:
  template:
    metadata:
      labels:
        node-type: general
    spec:
      nodeClassRef:
        name: default
      requirements:
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: [c, m, r]         # Famille d'instances
        - key: karpenter.k8s.aws/instance-size
          operator: NotIn
          values: [nano, micro]     # Pas trop petites
        - key: kubernetes.io/arch
          operator: In
          values: [amd64]
        - key: karpenter.sh/capacity-type
          operator: In
          values: [spot, on-demand] # Spot en premier
  
  limits:
    cpu: "1000"
    memory: 5000Gi
  
  disruption:
    consolidationPolicy: WhenUnderutilized
    consolidateAfter: 30s
    expireAfter: 720h   # Forcer la rotation des nœuds

---
apiVersion: karpenter.k8s.aws/v1beta1
kind: EC2NodeClass
metadata:
  name: default
spec:
  amiFamily: Bottlerocket
  role: "KarpenterNodeRole"
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: my-cluster
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: my-cluster
  blockDeviceMappings:
    - deviceName: /dev/xvda
      ebs:
        volumeSize: 50Gi
        volumeType: gp3
        encrypted: true
```

---

## 6.10 Lab - Scheduling avancé

```bash
# Lab 1 : Tester les priorités et préemption
kubectl apply -f high-priority-class.yaml
kubectl apply -f low-priority-deployment.yaml  # Remplir le cluster
kubectl apply -f high-priority-pod.yaml        # Observer la préemption

# Lab 2 : HPA sur métrique custom
# Installer KEDA + Prometheus adapter
kubectl run load-generator --image=busybox \
  -- sh -c "while true; do wget -qO- http://api-service/; done"
kubectl get hpa api-hpa -w   # Observer le scaling

# Lab 3 : VPA en mode recommendation
kubectl apply -f api-vpa.yaml
sleep 300  # Attendre les recommandations
kubectl describe vpa api-vpa | grep -A 20 Recommendation

# Lab 4 : KEDA scale-to-zero
kubectl apply -f keda-scaledobject.yaml
# Vider la queue → observer le scale down à 0
# Envoyer des messages → observer le scale up
```

---

## 📝 Résumé du module

| Mécanisme | Quand l'utiliser | Clé de succès |
|-----------|-----------------|---------------|
| **Taints/Tolerations** | Isolation de nœuds dédiés | Effects adaptés aux cas |
| **Node Affinity** | Contraintes topologiques | required vs preferred |
| **Pod Anti-Affinity** | HA multi-nœuds/zones | topologyKey approprié |
| **QoS Classes** | Priorisation éviction | Guaranteed pour stateful |
| **ResourceQuota** | Multi-tenant clusters | Par namespace + priorité |
| **HPA** | Scaling horizontal | Stabilization windows |
| **VPA** | Right-sizing resources | Mode Off + HPA custom |
| **KEDA** | Event-driven, scale-to-0 | Triggers multiples |
| **Karpenter** | Node provisioning AWS | Spot + consolidation |

---

*[← Module 05](./05-securite.md) | [Module 07 : Observabilité →](./07-observabilite.md)*
