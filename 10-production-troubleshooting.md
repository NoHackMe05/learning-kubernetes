# Module 10 — Production & Troubleshooting

> 🎯 **Objectif** : Opérer un cluster Kubernetes en production avec une haute disponibilité, des procédures de disaster recovery éprouvées et une méthodologie de diagnostic structurée.

---

## 10.1 Haute Disponibilité du Control Plane

### Architecture HA de référence

```
                    ┌─────────────────┐
                    │  Load Balancer  │
                    │  (HAProxy/NLB)  │
                    └────────┬────────┘
                             │ :6443
            ┌────────────────┼────────────────┐
            │                │                │
    ┌───────▼───────┐ ┌──────▼──────┐ ┌───────▼───────┐
    │  Master 1     │ │  Master 2   │ │  Master 3     │
    │  kube-apiserver│ │ kube-apiserver│ │ kube-apiserver│
    │  controller-mgr│ │ controller-mgr│ │ controller-mgr│
    │  scheduler    │ │ scheduler   │ │ scheduler     │
    │  etcd         │ │ etcd        │ │ etcd          │
    └───────────────┘ └─────────────┘ └───────────────┘
           └──────────────────────────────────┘
                    Raft consensus (etcd)
```

### HAProxy pour le Load Balancing

```
# /etc/haproxy/haproxy.cfg
global
    log stdout format raw local0

defaults
    mode tcp
    timeout connect 5s
    timeout client 30s
    timeout server 30s
    option tcplog

frontend k8s-api
    bind *:6443
    default_backend k8s-masters

backend k8s-masters
    balance roundrobin
    option tcp-check
    server master1 10.0.1.10:6443 check fall 3 rise 2
    server master2 10.0.1.11:6443 check fall 3 rise 2
    server master3 10.0.1.12:6443 check fall 3 rise 2

frontend stats
    bind *:9000
    mode http
    default_backend stats

backend stats
    mode http
    stats enable
    stats uri /stats
    stats refresh 30s
```

### Vérification de la santé du Control Plane

```bash
# Santé globale
kubectl get componentstatuses   # Deprecated mais utile
kubectl get --raw /healthz
kubectl get --raw /readyz
kubectl get --raw /livez

# Santé détaillée par composant
kubectl get --raw /livez?verbose
kubectl get --raw /readyz?verbose

# Endpoints etcd
ETCDCTL_API=3 etcdctl endpoint status \
  --endpoints=https://10.0.1.10:2379,https://10.0.1.11:2379,https://10.0.1.12:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/peer.crt \
  --key=/etc/kubernetes/pki/etcd/peer.key \
  --write-out=table

# Vérifier le leader etcd
ETCDCTL_API=3 etcdctl endpoint status [...] | grep -i "true"

# Santé des nœuds
kubectl get nodes -o wide
kubectl describe nodes | grep -E "Conditions:|Ready|Memory|CPU|Disk"

# Certificats (expiration !)
kubeadm certs check-expiration
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -dates
```

---

## 10.2 Disaster Recovery

### Procédure de restauration etcd

```bash
#!/bin/bash
# PROCÉDURE DE RESTAURATION ETCD
# ⚠️ À exécuter sur TOUS les masters, snapshot identique

BACKUP_FILE="/backups/etcd/etcd-20240115_020000.db"
RESTORE_DIR="/var/lib/etcd-restore"

# 1. Arrêter le kube-apiserver (en retirant le manifest)
mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/
mv /etc/kubernetes/manifests/kube-controller-manager.yaml /tmp/
mv /etc/kubernetes/manifests/kube-scheduler.yaml /tmp/
mv /etc/kubernetes/manifests/etcd.yaml /tmp/
sleep 10  # Attendre l'arrêt

# 2. Restaurer le snapshot (paramètres différents par membre)
ETCDCTL_API=3 etcdctl snapshot restore ${BACKUP_FILE} \
  --name master1 \
  --initial-cluster "master1=https://10.0.1.10:2380,master2=https://10.0.1.11:2380,master3=https://10.0.1.12:2380" \
  --initial-cluster-token etcd-cluster-1 \
  --initial-advertise-peer-urls https://10.0.1.10:2380 \
  --data-dir ${RESTORE_DIR}

# 3. Remplacer les données etcd
mv /var/lib/etcd /var/lib/etcd-backup-$(date +%Y%m%d)
mv ${RESTORE_DIR} /var/lib/etcd
chown -R etcd:etcd /var/lib/etcd

# 4. Remettre les manifests (dans l'ordre !)
mv /tmp/etcd.yaml /etc/kubernetes/manifests/
sleep 15  # Attendre démarrage etcd
mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/
sleep 10
mv /tmp/kube-controller-manager.yaml /etc/kubernetes/manifests/
mv /tmp/kube-scheduler.yaml /etc/kubernetes/manifests/

# 5. Vérification
kubectl get nodes
kubectl get pods -A
ETCDCTL_API=3 etcdctl endpoint health [...]
```

### Velero — Backup applicatif

```bash
# Installation Velero (AWS S3)
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.9.0 \
  --bucket k8s-backups-myorg \
  --backup-location-config region=eu-west-1 \
  --snapshot-location-config region=eu-west-1 \
  --secret-file ./credentials-velero

# Backup complet d'un namespace
velero backup create prod-backup-$(date +%Y%m%d) \
  --include-namespaces production \
  --include-cluster-resources=true \
  --storage-location default \
  --wait

# Backup de ressources spécifiques
velero backup create db-backup \
  --include-namespaces production \
  --selector app=postgresql \
  --snapshot-volumes=true

# Backup planifié
velero schedule create daily-backup \
  --schedule="0 2 * * *" \
  --include-namespaces production,staging \
  --ttl 720h   # Garder 30 jours

# Restauration
velero restore create --from-backup prod-backup-20240115 \
  --namespace-mappings production:production-restored \
  --include-resources deployments,services,configmaps \
  --wait

# Vérifier le statut
velero backup describe prod-backup-20240115 --details
velero restore describe prod-backup-20240115-restore
```

---

## 10.3 Maintenance des Nœuds

### Procédure de drain sécurisé

```bash
# 1. Vérifier l'état avant drain
kubectl get pdb -A   # Vérifier les PDB
kubectl get pods -o wide | grep <node>

# 2. Cordon (empêche nouveaux pods, n'évince pas)
kubectl cordon <node>

# 3. Drain (respecte les PDB et délais)
kubectl drain <node> \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --grace-period=120 \
  --timeout=300s

# Si bloqué par un PDB :
kubectl describe pdb -A | grep "Disruptions Allowed: 0"
# → Attendre ou modifier temporairement le PDB

# 4. Maintenance...

# 5. Uncordon
kubectl uncordon <node>

# Vérification post-maintenance
kubectl get nodes
kubectl get pods -o wide | grep <node>   # Les pods reviennent
```

### Mise à jour d'un cluster kubeadm

```bash
# Mise à jour du control plane (Master 1 en premier)
apt-get update
apt-get install -y kubeadm=1.30.0-00

# Vérifier le plan de mise à jour
kubeadm upgrade plan

# Appliquer la mise à jour
kubeadm upgrade apply v1.30.0

# Mettre à jour kubelet et kubectl
apt-get install -y kubelet=1.30.0-00 kubectl=1.30.0-00
systemctl daemon-reload
systemctl restart kubelet

# Répéter pour les autres masters (upgrade node, pas apply)
kubeadm upgrade node

# Pour les workers
kubectl drain worker-1 --ignore-daemonsets
apt-get install -y kubeadm=1.30.0-00 kubelet=1.30.0-00 kubectl=1.30.0-00
kubeadm upgrade node
systemctl restart kubelet
kubectl uncordon worker-1
```

---

## 10.4 Méthodologie de Troubleshooting

### Framework de diagnostic (5 étapes)

```
1. OBSERVER   → Quel est le symptôme exact ?
2. LOCALISER  → À quel niveau le problème se situe-t-il ?
3. ANALYSER   → Quelle est la cause racine ?
4. CORRIGER   → Quelle est la solution minimale ?
5. PRÉVENIR   → Comment éviter la récidive ?
```

### Arbre de décision — Pod Pending

```bash
# Pod reste en Pending ?

kubectl describe pod <pod>
# → Regarder la section "Events:" en bas

# Cas 1 : "Insufficient cpu/memory"
kubectl top nodes
kubectl describe node <node> | grep -E "Allocatable|Requests|Limits"
kubectl get pods -A -o json | jq '[.items[] | 
  {pod: .metadata.name, ns: .metadata.namespace, 
   cpu: .spec.containers[].resources.requests.cpu,
   mem: .spec.containers[].resources.requests.memory}]'
# Solution : ajouter des nœuds, réduire les requests, ou utiliser VPA

# Cas 2 : "0/5 nodes are available: 5 node(s) had taint..."
kubectl get nodes -o json | jq '.items[].spec.taints'
kubectl describe pod <pod> | grep -A 5 Tolerations
# Solution : ajouter la toleration appropriée

# Cas 3 : "0/5 nodes are available: 5 node(s) didn't match Pod's node affinity"
kubectl describe pod <pod> | grep -A 10 "Node-Selectors\|Affinity"
kubectl get nodes --show-labels
# Solution : corriger les labels ou les affinités

# Cas 4 : "persistentvolumeclaim not bound"
kubectl get pvc
kubectl describe pvc <pvc>
kubectl get sc   # StorageClass existe ?
kubectl get pv   # PV disponible ?
# Solution : créer le PV ou vérifier la StorageClass

# Cas 5 : Scheduler off
kubectl get pods -n kube-system | grep scheduler
```

### Arbre de décision — Pod CrashLoopBackOff

```bash
# Pod en CrashLoopBackOff

# Voir les logs du container qui crash
kubectl logs <pod> --previous    # Logs de l'instance précédente
kubectl logs <pod> -c <container> --previous

# Si les logs sont vides (crash immédiat)
kubectl describe pod <pod> | grep -A 5 "Last State"
# → Regarder Exit Code

# Exit Codes courants :
# 0   → Succès (mauvais restartPolicy ?)
# 1   → Erreur application générique
# 137 → OOMKill (SIGKILL) → augmenter memory limit
# 139 → Segfault
# 143 → SIGTERM ignoré (graceful shutdown trop long)

# Tester interactivement
kubectl run debug-pod \
  --image=<same-image> \
  --rm -it \
  --restart=Never \
  -- /bin/sh

# Overrider l'entrypoint pour examiner
kubectl run debug-pod \
  --image=<problematic-image> \
  --rm -it \
  --restart=Never \
  --command -- sleep 3600
# Puis dans un autre terminal :
kubectl exec -it debug-pod -- /bin/sh
```

### Arbre de décision — Service inaccessible

```bash
# Service ne répond pas

# 1. Vérifier que le Service existe et a des endpoints
kubectl get svc <service>
kubectl get endpoints <service>   # Doit avoir des IPs !
# → Si vide : le selector ne matche rien

# 2. Vérifier les labels des Pods
kubectl get pods --show-labels
kubectl describe svc <service> | grep Selector

# 3. Tester depuis l'intérieur du cluster
kubectl run curl-test --image=curlimages/curl --rm -it --restart=Never \
  -- curl http://<service>.<namespace>.svc.cluster.local:<port>/health

# 4. Tester la résolution DNS
kubectl run nslookup-test --image=busybox --rm -it --restart=Never \
  -- nslookup <service>.<namespace>.svc.cluster.local

# 5. Vérifier les NetworkPolicies
kubectl get networkpolicies -n <namespace>
# Test avec un pod dans le même namespace

# 6. Vérifier kube-proxy / iptables
# Sur le nœud :
iptables -t nat -L | grep <service-cluster-ip>
ipvsadm -Ln | grep <service-cluster-ip>

# 7. Tester directement le Pod (bypass service)
kubectl port-forward pod/<pod> 8080:8080
curl http://localhost:8080/health
```

### Arbre de décision — Nœud NotReady

```bash
# Nœud en NotReady

kubectl describe node <node>
# → Section "Conditions:", chercher la raison

# Sur le nœud lui-même :
systemctl status kubelet
journalctl -u kubelet -n 100 --no-pager

# Cas courants :
# "container runtime network not ready" → problème CNI
systemctl status containerd
ls /etc/cni/net.d/

# "DiskPressure" → disque plein
df -h
du -sh /var/lib/kubelet/pods/*   # Pods qui utilisent beaucoup
crictl images   # Images à nettoyer
crictl rmi --prune

# "MemoryPressure" → RAM faible
free -m
kubectl top pods -A --sort-by=memory | head -20

# "PIDPressure" → trop de processus
cat /proc/sys/kernel/pid_max
ps aux | wc -l

# Kubelet qui ne démarre pas (cert expiré !)
openssl x509 -in /var/lib/kubelet/pki/kubelet-client-current.pem -noout -dates
kubeadm certs renew all
systemctl restart kubelet
```

---

## 10.5 Outils de Debug avancés

### kubectl debug

```bash
# Déboguer un pod en cours sans modifier son image
kubectl debug -it <pod> --image=nicolaka/netshoot --share-processes --copy-to=debug-pod

# Debug d'un nœud (nécessite des privilèges)
kubectl debug node/<node> -it --image=nicolaka/netshoot
# → Accès au système hôte dans /host

# Ephemeral container (sans copier le pod)
kubectl debug -it <pod> --image=busybox --target=<container>

# Modifier l'entrypoint d'un pod qui crashe
kubectl debug <pod> -it \
  --copy-to=debug-pod \
  --container=<container> \
  --image=<same-image> \
  -- /bin/sh
```

### Outils réseau avancés (nicolaka/netshoot)

```bash
# Dans le container netshoot :
# Capture réseau
tcpdump -i eth0 -w /tmp/capture.pcap port 8080
# Sur le nœud : kubectl cp <pod>:/tmp/capture.pcap ./capture.pcap

# Tracer les connexions TCP
ss -tlnp
ss -tnp state established

# Diagnostique DNS
dig @10.96.0.10 kubernetes.default.svc.cluster.local
drill kubernetes.default.svc.cluster.local

# Test de latence réseau
ping -c 5 <pod-ip>
traceroute <pod-ip>
mtr <pod-ip>

# Test de bande passante
iperf3 -s   # Serveur dans un pod
iperf3 -c <server-pod-ip>  # Client dans un autre pod

# Vérifier les règles iptables
iptables -t nat -L -n -v | grep <service-ip>
conntrack -L | grep <pod-ip>
```

### Analyse de performances

```bash
# CPU profiling d'un process Go
kubectl exec -it <pod> -- curl http://localhost:6060/debug/pprof/profile?seconds=30 -o cpu.pprof
go tool pprof cpu.pprof

# Heap profiling
kubectl exec -it <pod> -- curl http://localhost:6060/debug/pprof/heap -o heap.pprof

# Analyse de latence avec hey
hey -n 10000 -c 100 -t 30 http://api-service/endpoint

# Benchmark avec wrk
wrk -t12 -c400 -d30s http://api-service/endpoint

# Perf sur le nœud (pour les problèmes système)
kubectl debug node/<node> -it --image=ubuntu
# Dans le container :
apt-get install linux-tools-common linux-tools-$(uname -r)
perf top   # Profil CPU system-wide
perf record -g -p <pid> sleep 30
perf report
```

---

## 10.6 Performance Tuning

### Tuning du kernel pour Kubernetes

```bash
# /etc/sysctl.d/99-kubernetes.conf
# Réseau
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1

# Connexions
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 65535
net.core.netdev_max_backlog = 65535

# File descriptors
fs.file-max = 2097152
fs.inotify.max_user_watches = 524288
fs.inotify.max_user_instances = 512

# Pour les workloads à haute connexion
net.ipv4.ip_local_port_range = 1024 65535
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_keepalive_time = 300
net.ipv4.tcp_keepalive_probes = 5
net.ipv4.tcp_keepalive_intvl = 15

# Pour etcd
net.core.rmem_max = 8388608
net.core.wmem_max = 8388608

# Appliquer
sysctl --system
```

### Tuning kubelet

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration

# Augmenter les limites de pods par nœud (défaut 110)
maxPods: 250

# Réserver des ressources pour le système
systemReserved:
  cpu: "500m"
  memory: "1Gi"
  ephemeral-storage: "5Gi"
kubeReserved:
  cpu: "500m"
  memory: "1Gi"
  ephemeral-storage: "5Gi"
reservedSystemCPUs: "0-1"   # CPUs dédiés au système

# Garbage collection des containers
containerLogMaxSize: "50Mi"
containerLogMaxFiles: 5
imageMinimumGCAge: "2m"
imageGCHighThresholdPercent: 85
imageGCLowThresholdPercent: 80

# cgroups v2
cgroupDriver: systemd
cgroupsPerQOS: true

# Topologie NUMA (pour les workloads HPC)
topologyManagerPolicy: best-effort
cpuManagerPolicy: static   # Pour les pods Guaranteed
memoryManagerPolicy: Static
```

### Réduire la consommation mémoire de l'API Server

```bash
# Activer la compression des réponses
kube-apiserver \
  --max-requests-inflight=400 \
  --max-mutating-requests-inflight=200 \
  --request-timeout=60s \
  --watch-cache-sizes=pods#1000,nodes#500

# Audit les watchers qui saturent l'API
kubectl get --raw /metrics | grep apiserver_longrunning_requests
```

---

## 10.7 Runbooks — Scénarios fréquents

### Runbook : OOMKill en cascade

```bash
# Symptôme : plusieurs pods OOMKilled en même temps

# 1. Identifier les pods et leur consommation
kubectl get pods -A | grep OOMKilled
kubectl top pods -A --sort-by=memory | head -20

# 2. Voir l'historique des redémarrages
kubectl get pods -A -o json | jq '[.items[] | 
  select(.status.containerStatuses[].restartCount > 5) |
  {pod: .metadata.name, ns: .metadata.namespace,
   restarts: .status.containerStatuses[].restartCount}]'

# 3. Analyser les events OOM du nœud
dmesg | grep -i "oom killer"
cat /var/log/syslog | grep oom

# 4. Court-terme : augmenter les limits
kubectl set resources deployment <name> -c <container> \
  --limits=memory=1Gi

# 5. Long-terme : activer VPA en mode recommendation
kubectl apply -f vpa-recommendation.yaml
# Attendre 24h puis consulter les recommendations
kubectl describe vpa <name>
```

### Runbook : etcd slow (latence élevée)

```bash
# Symptôme : API Server lent, timeouts

# 1. Mesurer la latence etcd
ETCDCTL_API=3 etcdctl check perf [...]

# 2. Identifier la taille de la DB
ETCDCTL_API=3 etcdctl endpoint status [...] --write-out=table
# → DB SIZE > 2GB → compaction nécessaire

# 3. Compaction
rev=$(ETCDCTL_API=3 etcdctl endpoint status [...] \
  --write-out="json" | python3 -c "import json,sys; \
  print(json.load(sys.stdin)[0]['Status']['header']['revision'])")
ETCDCTL_API=3 etcdctl compaction $rev [...]
ETCDCTL_API=3 etcdctl defrag [...] --cluster

# 4. Vérifier l'IOPS du disque
iostat -x 1 10
# fio pour tester le disque etcd
fio --rw=write --ioengine=sync --fdatasync=1 \
  --directory=/var/lib/etcd --size=22m --bs=2300 --name=etcd-test

# 5. Vérifier la fragmentation réseau entre membres
ETCDCTL_API=3 etcdctl [...] endpoint status --write-out=table
# → Comparer les révisions entre membres
```

### Runbook : ImagePullBackOff

```bash
# Symptôme : Pod en ImagePullBackOff

kubectl describe pod <pod> | grep -A 10 Events

# Cas 1 : Image n'existe pas
docker pull <image>  # Test depuis hors cluster
# → Vérifier le tag, le nom du repo

# Cas 2 : Problème d'authentification
kubectl get secret -n <namespace> | grep registry
kubectl create secret docker-registry regcred \
  --docker-server=registry.internal.com \
  --docker-username=<user> \
  --docker-password=<password>

# Référencer le secret dans le pod
spec:
  imagePullSecrets:
    - name: regcred

# Cas 3 : Réseau - le nœud ne peut pas atteindre le registry
# Sur le nœud :
curl -v https://registry.internal.com/v2/
# Vérifier proxy, NetworkPolicy, route réseau

# Cas 4 : Rate limiting (Docker Hub)
kubectl create secret docker-registry dockerhub-creds \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=<user> \
  --docker-password=<token>
```

---

## 10.8 GitOps pour les Runbooks

```yaml
# Runbook as Code — versionné dans Git
# runbooks/oomkill.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: runbook-oomkill
  namespace: monitoring
  labels:
    runbook: "true"
  annotations:
    runbook-version: "2.1"
    last-tested: "2024-01-15"
data:
  steps.md: |
    # OOMKill Runbook
    
    ## Triage (2 min)
    ```bash
    kubectl get pods -A | grep OOMKilled
    kubectl top pods -A --sort-by=memory | head -20
    ```
    
    ## Mitigation immédiate (5 min)
    ...
    
    ## Root Cause Analysis (30 min)
    ...
```

---

## 10.9 Checklist Production

### Avant de passer en production

```markdown
## Sécurité
- [ ] RBAC configuré avec principe du moindre privilège
- [ ] Pod Security Admission en mode `restricted` sur les namespaces app
- [ ] NetworkPolicies en place (default-deny + règles spécifiques)
- [ ] Secrets chiffrés at rest (EncryptionConfiguration ou KMS)
- [ ] Images signées et scannées (Cosign + Grype dans CI)
- [ ] Audit logging activé et centralisé
- [ ] Falco déployé pour la détection runtime

## Résilience
- [ ] Minimum 3 répliques pour les services critiques
- [ ] PodDisruptionBudget configuré
- [ ] TopologySpreadConstraints sur ≥2 zones
- [ ] Liveness et Readiness probes configurées
- [ ] terminationGracePeriodSeconds adapté
- [ ] Resources requests ET limits définis sur tous les containers
- [ ] HPA configuré avec stabilization windows appropriées

## Stockage
- [ ] PVC avec StorageClass de production (WaitForFirstConsumer)
- [ ] Backup etcd automatisé et testé (restauration simulée !)
- [ ] VolumeSnapshots pour les données applicatives
- [ ] Velero configuré pour le DR namespace-level

## Observabilité
- [ ] Prometheus avec rétention 30 jours minimum
- [ ] Alertes configurées pour toutes les ressources critiques
- [ ] SLOs définis et burn-rate alerting actif
- [ ] Logs centralisés dans Loki avec retention policy
- [ ] Traces OpenTelemetry pour les services critiques
- [ ] Dashboard Grafana pour le capacity planning

## CI/CD
- [ ] ArgoCD/Flux configuré avec sync automatique
- [ ] Images taguées avec commit SHA (pas latest !)
- [ ] Rolling update configuré (maxSurge/maxUnavailable)
- [ ] Tests de smoke après déploiement (helm test / ArgoCD hooks)
- [ ] Procédure de rollback documentée et testée

## Maintenance
- [ ] Rotation des certificats automatisée (cert-manager)
- [ ] Procédure de drain de nœud documentée
- [ ] Procédure de mise à jour cluster documentée et testée
- [ ] Runbooks pour les incidents courants
- [ ] Accès emergency break-glass documenté
```

---

## 10.10 Lab Final — Simulation d'incident

```bash
# Lab : Incident Production - Investigation complète

# SETUP : Créer un scénario cassé
kubectl apply -f scenario-broken-app.yaml

# OBJECTIF : Diagnostiquer et corriger en < 30 minutes

# --- INVESTIGATION ---

# Étape 1 : Vue d'ensemble
kubectl get pods -A | grep -v Running
kubectl get events -A --sort-by='.lastTimestamp' | tail -30
kubectl top nodes
kubectl top pods -A | sort -k3 -rn | head -10

# Étape 2 : Suivre les alertes Prometheus
# http://alertmanager:9093 → voir les alertes actives

# Étape 3 : Corréler avec les logs
# Grafana → Explore → Loki → {namespace="production"} |= "ERROR"

# Étape 4 : Traces pour les timeouts
# Grafana → Explore → Tempo → rechercher les traces lentes

# Étape 5 : Corriger et vérifier
kubectl rollout status deployment/api -n production --timeout=5m

# Post-incident
kubectl get events -n production --sort-by='.lastTimestamp'
# → Rédiger le postmortem
```

---

## 📝 Résumé du module

| Domaine | Outils clés | Fréquence |
|---------|------------|-----------|
| **HA Control Plane** | HAProxy, etcd cluster | Setup initial |
| **Backup etcd** | etcdctl snapshot, Velero | Quotidien |
| **Drain de nœud** | kubectl drain, PDB | Maintenance |
| **Debug Pod** | kubectl debug, netshoot | Incident |
| **Debug réseau** | tcpdump, iptables, cilium | Incident |
| **Performance** | pprof, hey, wrk, perf | Capacity planning |
| **Runbooks** | Documentés, versionnés | Incident response |

---

## 🎓 Conclusion de la formation

Vous maîtrisez maintenant :

1. **L'architecture interne** de Kubernetes et ses composants
2. **Les workloads avancés** et leurs patterns de conception
3. **Le réseau** de la CNI aux Service Mesh
4. **Le stockage** CSI, snapshots et volumes distribués
5. **La sécurité** en profondeur (RBAC, PSA, OPA, supply chain)
6. **Le scheduling** et l'autoscaling multi-dimensionnel
7. **L'observabilité** complète (métriques, logs, traces, SLOs)
8. **Le GitOps** avec Helm, Kustomize, ArgoCD et Flux
9. **Les extensions** CRD, Webhooks et Opérateurs
10. **La production** HA, DR et troubleshooting structuré

**Prochaines étapes recommandées :**
- Certifications : **CKA** (admin), **CKAD** (développeur), **CKS** (sécurité)
- Pratique : déployer un cluster bare-metal avec Talos ou k0s
- Spécialisation : Platform Engineering avec Crossplane et Backstage

---

*[← Module 09](./09-extensions-operateurs.md) | [↑ Index général](./00-INDEX.md)*
