# Module 02 - Workloads Avancés

> 🎯 **Objectif** : Maîtriser tous les types de workloads Kubernetes, leurs cas d'usage, leurs subtilités et leurs patterns de conception avancés.

---

## 2.1 StatefulSets - Workloads avec état

### Différences fondamentales avec Deployment

| Critère | Deployment | StatefulSet |
|---------|-----------|-------------|
| Identité Pod | Aléatoire (`pod-xyz`) | Stable (`pod-0`, `pod-1`) |
| Démarrage | Parallèle | Séquentiel (0→1→2) |
| Arrêt | Parallèle | Inverse (2→1→0) |
| Stockage | Partagé | PVC individuel par Pod |
| DNS | Service unique | `pod-0.svc.ns.svc.cluster.local` |
| Rolling update | Simultané | Séquentiel (partition) |

### Anatomie complète d'un StatefulSet

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgresql
  namespace: databases
spec:
  serviceName: postgresql-headless   # ← Headless Service obligatoire
  replicas: 3
  selector:
    matchLabels:
      app: postgresql
  
  # Politique de gestion des Pods
  podManagementPolicy: OrderedReady  # ou Parallel
  
  # Rolling update avec partition
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 2   # Seuls les pods ≥ 2 sont mis à jour (canary)
  
  template:
    metadata:
      labels:
        app: postgresql
    spec:
      # Termination grace period élevé pour les BDD
      terminationGracePeriodSeconds: 120
      
      # Init container pour la configuration du replica
      initContainers:
        - name: init-permissions
          image: busybox:1.36
          command: ["sh", "-c", "chown -R 999:999 /var/lib/postgresql"]
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql
      
      containers:
        - name: postgresql
          image: postgres:16
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: POD_INDEX
              valueFrom:
                fieldRef:
                  fieldPath: metadata.labels['apps.kubernetes.io/pod-index']
          ports:
            - containerPort: 5432
          
          # Lifecycle hooks
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "pg_ctl stop -m fast"]
          
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            initialDelaySeconds: 10
            periodSeconds: 5
          
          livenessProbe:
            exec:
              command: ["pg_isready", "-U", "postgres"]
            initialDelaySeconds: 30
            periodSeconds: 10
            failureThreshold: 6
          
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
            - name: config
              mountPath: /etc/postgresql
      
      volumes:
        - name: config
          configMap:
            name: postgresql-config
  
  # PVC Template - crée un PVC par Pod
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: fast-ssd
        resources:
          requests:
            storage: 50Gi

---
# Headless Service pour le DNS stable
apiVersion: v1
kind: Service
metadata:
  name: postgresql-headless
  namespace: databases
spec:
  clusterIP: None          # ← Headless = pas de VIP
  selector:
    app: postgresql
  ports:
    - port: 5432
  publishNotReadyAddresses: true  # Important pour le clustering
```

### 💡 Stratégie de mise à jour partitionnée

```bash
# Mise à jour canary : partition=2 → seul pod-2 est mis à jour
kubectl patch statefulset postgresql \
  -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":2}}}}'

kubectl set image statefulset/postgresql postgresql=postgres:16.1

# Vérifier que seul pod-2 a la nouvelle version
kubectl get pods -l app=postgresql -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].image}{"\n"}{end}'

# Étendre la mise à jour (partition=1, puis 0)
kubectl patch statefulset postgresql \
  -p '{"spec":{"updateStrategy":{"rollingUpdate":{"partition":0}}}}'
```

---

## 2.2 DaemonSets - Un Pod par nœud

### Cas d'usage et configuration avancée

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: node-exporter
  
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1   # ou pourcentage: "10%"
  
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      # Accès au système hôte
      hostNetwork: true
      hostPID: true
      
      # Nécessaire pour tourner sur les master nodes
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
        - key: node.kubernetes.io/not-ready
          operator: Exists
          effect: NoExecute
        - key: node.kubernetes.io/unreachable
          operator: Exists
          effect: NoExecute
      
      # Priorité haute pour les agents système
      priorityClassName: system-node-critical
      
      containers:
        - name: node-exporter
          image: prom/node-exporter:v1.8.0
          args:
            - --path.rootfs=/host
          ports:
            - containerPort: 9100
              hostPort: 9100    # Expose sur l'IP du nœud
          
          securityContext:
            privileged: false
            readOnlyRootFilesystem: true
          
          volumeMounts:
            - name: root
              mountPath: /host
              readOnly: true
              mountPropagation: HostToContainer
      
      volumes:
        - name: root
          hostPath:
            path: /
```

### DaemonSet vs Deployment pour les agents

```bash
# Vérifier la couverture du DaemonSet
kubectl get daemonset node-exporter -n monitoring
# DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE
# 5         5         5       5            5

# DaemonSet update - vérifier le rollout
kubectl rollout status daemonset/node-exporter -n monitoring
kubectl rollout history daemonset/node-exporter -n monitoring
kubectl rollout undo daemonset/node-exporter -n monitoring
```

---

## 2.3 Jobs & CronJobs - Tâches batch

### Job avec stratégies de parallélisme

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: data-migration
spec:
  # Nombre total de completions souhaitées
  completions: 10
  
  # Pods tournant en parallèle
  parallelism: 3
  
  # Mode de completion
  completionMode: Indexed   # ou NonIndexed
  
  # Durée max d'un Pod avant kill
  activeDeadlineSeconds: 3600
  
  # Tentatives max en cas d'échec
  backoffLimit: 4
  
  # Nettoyage auto après N secondes
  ttlSecondsAfterFinished: 86400
  
  # Politique de remplacement des Pods
  podReplacementPolicy: Failed   # ou TerminatingOrFailed
  
  template:
    spec:
      restartPolicy: OnFailure   # ou Never (Never = backoffLimit géré par Job)
      
      containers:
        - name: migration
          image: myapp/migrator:v2
          env:
            # Disponible uniquement avec completionMode: Indexed
            - name: JOB_COMPLETION_INDEX
              valueFrom:
                fieldRef:
                  fieldPath: metadata.annotations['batch.kubernetes.io/job-completion-index']
          command:
            - /bin/sh
            - -c
            - |
              START=$((JOB_COMPLETION_INDEX * 1000))
              END=$(((JOB_COMPLETION_INDEX + 1) * 1000))
              ./migrate --start=$START --end=$END
```

### CronJob avancé

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: database-backup
spec:
  schedule: "0 2 * * *"    # Chaque nuit à 2h00 UTC
  timezone: "Europe/Paris"  # Timezone (k8s 1.27+)
  
  # Politique si le job précédent tourne encore
  concurrencyPolicy: Forbid  # Allow | Forbid | Replace
  
  # Garder N jobs terminés en historique
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 5
  
  # Déclencher même si le schedule a été manqué
  startingDeadlineSeconds: 300
  
  # Suspendre sans supprimer
  suspend: false
  
  jobTemplate:
    spec:
      activeDeadlineSeconds: 1800
      backoffLimit: 2
      template:
        spec:
          restartPolicy: OnFailure
          serviceAccountName: backup-sa
          containers:
            - name: backup
              image: myapp/backup:latest
              resources:
                requests:
                  cpu: "100m"
                  memory: "256Mi"
                limits:
                  cpu: "500m"
                  memory: "512Mi"
```

```bash
# Déclencher manuellement un CronJob
kubectl create job manual-backup-$(date +%Y%m%d) \
  --from=cronjob/database-backup

# Suspendre un CronJob
kubectl patch cronjob database-backup -p '{"spec":{"suspend":true}}'
```

---

## 2.4 Init Containers

### Patterns avancés

```yaml
spec:
  initContainers:
    # Pattern 1 : Attente de dépendance
    - name: wait-for-db
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          until nc -z postgresql 5432; do
            echo "Waiting for PostgreSQL..."
            sleep 2
          done
          echo "PostgreSQL is ready!"
    
    # Pattern 2 : Migration de base de données
    - name: run-migrations
      image: myapp:latest
      command: ["python", "manage.py", "migrate"]
      env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: database-url
    
    # Pattern 3 : Configuration dynamique
    - name: generate-config
      image: alpine/envsubst:latest
      command:
        - sh
        - -c
        - |
          envsubst < /templates/config.yaml.tmpl > /config/config.yaml
      volumeMounts:
        - name: templates
          mountPath: /templates
        - name: config
          mountPath: /config
  
  containers:
    - name: app
      image: myapp:latest
      volumeMounts:
        - name: config
          mountPath: /etc/app
  
  volumes:
    - name: templates
      configMap:
        name: config-templates
    - name: config
      emptyDir: {}
```

---

## 2.5 Sidecar Containers (feature k8s 1.29+)

### Native Sidecar vs ancien pattern

```yaml
# Ancien pattern (problème : ordre d'arrêt non garanti)
spec:
  containers:
    - name: app
      image: myapp:latest
    - name: log-shipper
      image: fluentbit:latest

---
# Nouveau pattern natif (k8s 1.29+ stable)
spec:
  initContainers:
    # ← Sidecar natif : déclaré en initContainer avec restartPolicy: Always
    - name: log-shipper
      image: fluent/fluent-bit:latest
      restartPolicy: Always    # ← Clé pour le sidecar natif
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
  
  containers:
    - name: app
      image: myapp:latest
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
```

**Avantages du sidecar natif :**
- Démarré AVANT les containers principaux
- Arrêté APRÈS les containers principaux (résout le problème des Jobs)
- Visible dans `kubectl get pods` avec son statut propre

---

## 2.6 Probes avancées

### Stratégies de probe selon le contexte

```yaml
containers:
  - name: api
    image: myapi:latest
    
    # Startup Probe : évite le kill pendant le démarrage lent
    startupProbe:
      httpGet:
        path: /health/startup
        port: 8080
      failureThreshold: 30    # 30 * 10s = 5 minutes max
      periodSeconds: 10
    
    # Readiness : retire du Service si unhealthy
    readinessProbe:
      httpGet:
        path: /health/ready
        port: 8080
        httpHeaders:
          - name: X-Health-Check
            value: "k8s-probe"
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 3
      successThreshold: 1
      timeoutSeconds: 3
    
    # Liveness : redémarre le container si bloqué
    livenessProbe:
      httpGet:
        path: /health/live
        port: 8080
      initialDelaySeconds: 30  # Doit être > startupProbe total
      periodSeconds: 15
      failureThreshold: 3
      timeoutSeconds: 5
    
    # Probe gRPC (k8s 1.24+)
    # livenessProbe:
    #   grpc:
    #     port: 50051
    #     service: "liveness"
```

### ⚠️ Anti-patterns des probes

```yaml
# ❌ MAUVAIS : Liveness qui teste les dépendances externes
livenessProbe:
  exec:
    command: ["curl", "http://database:5432"]  # → Loop de redémarrages !

# ✅ BON : Liveness teste uniquement l'état interne du process
livenessProbe:
  exec:
    command: ["pgrep", "-x", "myapp"]

# ❌ MAUVAIS : Pas de startupProbe pour une app lente
livenessProbe:
  initialDelaySeconds: 0  # → Kill immédiat si l'app met 30s à démarrer

# ✅ BON : startupProbe pour découpler le démarrage
startupProbe:
  failureThreshold: 30
  periodSeconds: 10
```

---

## 2.7 Topology Spread Constraints

```yaml
# Répartir les Pods sur les zones de disponibilité ET les nœuds
spec:
  topologySpreadConstraints:
    # Contrainte 1 : répartition par zone
    - maxSkew: 1                              # Déséquilibre max toléré
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule        # ou ScheduleAnyway
      labelSelector:
        matchLabels:
          app: api
      matchLabelKeys:                         # k8s 1.27+
        - pod-template-hash                   # Isole par ReplicaSet (déploiements)
    
    # Contrainte 2 : répartition par nœud
    - maxSkew: 1
      topologyKey: kubernetes.io/hostname
      whenUnsatisfiable: ScheduleAnyway
      labelSelector:
        matchLabels:
          app: api
      minDomains: 3   # Nombre minimum de domaines requis (k8s 1.25+)
```

```bash
# Vérifier la distribution
kubectl get pods -l app=api -o wide | awk '{print $7}' | sort | uniq -c
```

---

## 2.8 PodDisruptionBudget (PDB)

```yaml
# Garantir la disponibilité lors des maintenances
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-pdb
spec:
  # Utiliser UNE SEULE des deux options :
  minAvailable: "80%"     # Minimum de pods disponibles
  # maxUnavailable: 1     # Maximum de pods indisponibles simultanément
  
  selector:
    matchLabels:
      app: api

---
# PDB pour un StatefulSet avec quorum Raft
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: etcd-pdb
spec:
  minAvailable: 2    # Sur 3 membres : toujours garder le quorum
  selector:
    matchLabels:
      app: etcd
```

```bash
# Vérifier l'état des PDB avant une opération de maintenance
kubectl get pdb -A
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data

# Si le drain est bloqué par un PDB
kubectl describe pdb api-pdb
```

---

## 2.9 Lab - Scénarios avancés

```bash
# Lab 1 : StatefulSet PostgreSQL HA
kubectl apply -f https://raw.githubusercontent.com/bitnami/charts/main/bitnami/postgresql-ha/...
# Observer le démarrage séquentiel
kubectl get pods -w -l app=postgresql

# Lab 2 : Job indexé avec traitement parallèle
cat <<EOF | kubectl apply -f -
apiVersion: batch/v1
kind: Job
metadata:
  name: parallel-processor
spec:
  completions: 5
  parallelism: 2
  completionMode: Indexed
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: worker
          image: busybox
          command: ["sh", "-c", "echo Processing chunk $JOB_COMPLETION_INDEX; sleep 5"]
EOF
kubectl get jobs parallel-processor -w

# Lab 3 : Tester les Topology Spread Constraints
kubectl run test-spread --image=nginx --replicas=6 \
  --overrides='{"spec":{"topologySpreadConstraints":[{"maxSkew":1,"topologyKey":"kubernetes.io/hostname","whenUnsatisfiable":"DoNotSchedule","labelSelector":{"matchLabels":{"run":"test-spread"}}}]}}'
kubectl get pods -l run=test-spread -o wide

# Lab 4 : PDB en action
kubectl apply -f pdb.yaml
kubectl drain <node> --ignore-daemonsets  # Observez le comportement
```

---

## 📝 Résumé du module

| Workload | Usage | Points clés |
|---------|-------|-------------|
| **StatefulSet** | BDD, queues, services stateful | PVC template, DNS stable, update partition |
| **DaemonSet** | Agents système, monitoring | Tolerations masters, hostNetwork |
| **Job** | Tâches ponctuelles | backoffLimit, parallelism, TTL |
| **CronJob** | Tâches planifiées | concurrencyPolicy, timezone |
| **Init Container** | Bootstrap, deps | Exécution séquentielle garantie |
| **Sidecar natif** | Logging, proxies | restartPolicy: Always en initContainer |
| **PDB** | SLO maintenance | minAvailable ou maxUnavailable |

---

*[← Module 01](./01-architecture-interne.md) | [Module 03 : Réseau avancé →](./03-reseau-avance.md)*
