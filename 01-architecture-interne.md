# Module 01 — Architecture Interne & Control Plane

> 🎯 **Objectif** : Comprendre ce qui se passe réellement quand vous exécutez `kubectl apply`, et pourquoi chaque composant existe.

---

## 1.1 Vue d'ensemble de l'architecture

```
┌─────────────────────────── Control Plane ───────────────────────────┐
│                                                                       │
│   ┌───────────┐    ┌─────────────────┐    ┌──────────────────────┐  │
│   │ API Server │◄──►│ Controller Mgr  │    │     Scheduler        │  │
│   │  (kube-   │    │  (kube-ctrl-mgr)│    │  (kube-scheduler)   │  │
│   │  apiserver)│    └─────────────────┘    └──────────────────────┘  │
│   └─────┬─────┘              │                        │               │
│         │                    ▼                        ▼               │
│         │           ┌────────────────┐       Watches API Server       │
│         ▼           │    etcd        │                                │
│   ┌───────────┐     │  (distributed  │                                │
│   │  kubelet  │     │   KV store)    │                                │
│   │  (nodes)  │     └────────────────┘                                │
│   └───────────┘                                                       │
└───────────────────────────────────────────────────────────────────────┘

┌─────────────────────── Worker Nodes ───────────────────────────────┐
│  ┌──────────┐  ┌───────────┐  ┌──────────────┐  ┌─────────────┐  │
│  │ kubelet  │  │ kube-proxy│  │  Container   │  │ CNI Plugin  │  │
│  │          │  │           │  │  Runtime     │  │ (Cilium,    │  │
│  │          │  │           │  │  (containerd)│  │  Calico...) │  │
│  └──────────┘  └───────────┘  └──────────────┘  └─────────────┘  │
└────────────────────────────────────────────────────────────────────┘
```

---

## 1.2 etcd — Le cerveau du cluster

### 🔬 Fonctionnement interne

etcd est une base de données distribuée clé-valeur utilisant le consensus **Raft**. C'est **la seule source de vérité** du cluster.

```bash
# Inspecter etcd directement (nécessite les certificats)
ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  get /registry/pods/default --prefix --keys-only

# Lire un objet brut stocké dans etcd
ETCDCTL_API=3 etcdctl [...] get /registry/deployments/default/nginx -w json | \
  jq -r '.kvs[0].value' | base64 -d | protoc --decode_raw
```

### Algorithme Raft

- **Leader election** : quorum = `(n/2) + 1` → toujours un nombre impair de membres
- **3 membres** → tolère 1 panne
- **5 membres** → tolère 2 pannes (recommandé en production)
- **7 membres** → tolère 3 pannes (mais latence d'écriture accrue)

### ⚠️ Points critiques production

```yaml
# Surveiller ces métriques etcd en priorité
etcd_server_leader_changes_seen_total    # Instabilité du leader
etcd_disk_wal_fsync_duration_seconds     # Latence disque (SSD obligatoire)
etcd_network_peer_round_trip_time_seconds # Latence réseau inter-membres
etcd_mvcc_db_total_size_in_bytes         # Taille DB (compaction !)
```

```bash
# Compaction manuelle (défragmentation)
ETCDCTL_API=3 etcdctl compaction $(etcdctl endpoint status --write-out="json" | \
  jq '.[0].Status.header.revision')
ETCDCTL_API=3 etcdctl defrag --endpoints=https://127.0.0.1:2379
```

### Backup etcd

```bash
#!/bin/bash
# Script de backup etcd - à exécuter depuis le control plane
BACKUP_DIR="/backups/etcd"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

ETCDCTL_API=3 etcdctl snapshot save "${BACKUP_DIR}/etcd-${TIMESTAMP}.db" \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/peer.crt \
  --key=/etc/kubernetes/pki/etcd/peer.key

# Vérification
ETCDCTL_API=3 etcdctl snapshot status "${BACKUP_DIR}/etcd-${TIMESTAMP}.db" \
  --write-out=table
```

---

## 1.3 kube-apiserver — La porte d'entrée

### Flux d'une requête API

```
kubectl apply -f pod.yaml
        │
        ▼
1. Authentication  ──► X.509, Bearer Token, OIDC, Webhook
        │
        ▼
2. Authorization   ──► RBAC, ABAC, Node, Webhook
        │
        ▼
3. Admission Control ──► MutatingWebhooks → ValidatingWebhooks
        │
        ▼
4. Validation Schema ──► OpenAPI v3 / CRD validation
        │
        ▼
5. Persistence etcd ──► Sérialisation protobuf
        │
        ▼
6. Response + Events ──► Watch notifications aux controllers
```

### Admission Controllers importants

```bash
# Lister les admission controllers actifs
kube-apiserver --help | grep enable-admission-plugins

# Plugins critiques en production
--enable-admission-plugins=\
  NodeRestriction,\          # Limite ce que kubelet peut modifier
  PodSecurity,\              # Remplace PodSecurityPolicy
  ResourceQuota,\            # Enforce les quotas
  LimitRanger,\              # Applique les LimitRange
  ServiceAccount,\           # Auto-mount SA tokens
  DefaultStorageClass,\      # SC par défaut sur PVC
  MutatingAdmissionWebhook,\ # Webhooks mutants
  ValidatingAdmissionWebhook # Webhooks validants
```

### API Aggregation Layer

```yaml
# Enregistrer une API externe (ex: metrics-server)
apiVersion: apiregistration.k8s.io/v1
kind: APIService
metadata:
  name: v1beta1.metrics.k8s.io
spec:
  service:
    name: metrics-server
    namespace: kube-system
  group: metrics.k8s.io
  version: v1beta1
  insecureSkipTLSVerify: true
  groupPriorityMinimum: 100
  versionPriority: 100
```

---

## 1.4 kube-scheduler — L'algorithme de placement

### Phases du scheduling

```
Pod créé (Pending)
     │
     ▼
┌─────────────────────────────────────────────────────┐
│ Phase 1 : FILTERING (Predicates)                    │
│  - NodeResourcesFit (CPU/MEM disponibles)           │
│  - NodeAffinity                                     │
│  - TaintToleration                                  │
│  - PodTopologySpread                                │
│  - VolumeBinding (zone du PVC)                      │
└─────────────────┬───────────────────────────────────┘
                  │ Nodes éligibles
                  ▼
┌─────────────────────────────────────────────────────┐
│ Phase 2 : SCORING (Priorities)                      │
│  - LeastAllocated (spread des resources)            │
│  - NodeAffinityPriority                             │
│  - InterPodAffinityPriority                         │
│  - ImageLocality (image déjà présente ?)            │
└─────────────────┬───────────────────────────────────┘
                  │ Node sélectionné (score max)
                  ▼
              BINDING : Pod → Node
```

### Scheduler extender & Profiles

```yaml
# Profil de scheduling personnalisé
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
  - schedulerName: high-priority-scheduler
    plugins:
      score:
        disabled:
          - name: NodeResourcesLeastAllocated
        enabled:
          - name: NodeResourcesMostAllocated  # Pack les pods (économie de nœuds)
  - schedulerName: default-scheduler
    plugins:
      score:
        enabled:
          - name: NodeResourcesBalancedAllocation
```

### 💡 Diagnostiquer un Pod Pending

```bash
# Raison du non-scheduling
kubectl describe pod <pod> | grep -A 10 "Events:"

# Events du scheduler
kubectl get events --field-selector reason=FailedScheduling -A

# Simuler le scheduling (dry-run)
kubectl debug node/<node> -it --image=busybox
```

---

## 1.5 Controller Manager — Les boucles de réconciliation

### Pattern Controller (Reconciliation Loop)

```
         ┌─────────────────────────────────────────┐
         │           Reconciliation Loop            │
         │                                          │
         │  1. Watch API Server (Informer)          │
         │         │                                │
         │         ▼                                │
         │  2. Desired State (Spec)                 │
         │     vs                                   │
         │     Current State (Status)               │
         │         │                                │
         │         ▼                                │
         │  3. Compute Delta                        │
         │         │                                │
         │         ▼                                │
         │  4. Act (create/update/delete)           │
         │         │                                │
         │         └──────────────────────────────► │
         └─────────────────────────────────────────┘
```

### Controllers natifs importants

| Controller | Rôle |
|-----------|------|
| `ReplicaSet` | Maintient le nombre de répliques |
| `Deployment` | Gère les rolling updates |
| `StatefulSet` | Pods avec identité stable |
| `Job` | Completion de tâches |
| `EndpointSlice` | Maintient la liste des endpoints |
| `ServiceAccount` | Création des tokens |
| `Namespace` | Finalizers et lifecycle |
| `Node` | Lifecycle des nœuds |
| `PVC/PV` | Binding et provisionning |

---

## 1.6 kubelet — L'agent sur les nœuds

### Responsabilités

```bash
# kubelet fait tourner ces boucles en continu :
# 1. Sync des PodSpecs depuis API Server (ou fichiers statiques)
# 2. Gestion du lifecycle des containers (via CRI)
# 3. Rapport du status des Pods
# 4. Liveness/Readiness/Startup probes
# 5. Gestion des volumes (CSI)
# 6. Gestion des resources (cgroups v2)

# Voir la config kubelet active
kubectl proxy &
curl http://localhost:8001/api/v1/nodes/<node>/proxy/configz | jq
```

### Static Pods

```bash
# Les composants control plane tournent comme Static Pods
ls /etc/kubernetes/manifests/
# etcd.yaml
# kube-apiserver.yaml
# kube-controller-manager.yaml
# kube-scheduler.yaml

# kubelet les surveille directement (sans API Server)
# → Utilisé pour bootstrapper le control plane
```

### CRI (Container Runtime Interface)

```bash
# Inspecter via crictl (bypass kubectl)
crictl ps                          # Containers en cours
crictl pods                        # Pods
crictl inspect <container-id>      # Inspect complet
crictl logs <container-id>         # Logs directs
crictl stats                       # Stats ressources
crictl images                      # Images locales

# Pull manuel d'une image
crictl pull nginx:latest
```

### ⚠️ Éviction et Pressure

```yaml
# Configuration kubelet pour l'éviction
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
evictionHard:
  memory.available: "200Mi"        # Seuil dur mémoire
  nodefs.available: "10%"          # Disque root
  nodefs.inodesFree: "5%"          # Inodes
  imagefs.available: "15%"         # Disque images
evictionSoft:
  memory.available: "500Mi"        # Seuil soft
evictionSoftGracePeriod:
  memory.available: "1m30s"        # Délai avant éviction soft
evictionMinimumReclaim:
  memory.available: "0Mi"
  nodefs.available: "500Mi"
```

---

## 1.7 kube-proxy & iptables/IPVS

### Modes de kube-proxy

```bash
# Vérifier le mode actif
kubectl get cm kube-proxy -n kube-system -o yaml | grep mode

# IPVS est préférable en production (O(1) vs O(n) pour iptables)
kubectl edit cm kube-proxy -n kube-system
# mode: "ipvs"

# Inspecter les règles IPVS
ipvsadm -Ln
# TCP  10.96.0.1:443 rr
#   -> 192.168.1.100:6443    Masq    1      0          0
```

### ⚠️ Avec Cilium : désactiver kube-proxy

```bash
# Installation Cilium en mode remplacement kube-proxy
helm install cilium cilium/cilium \
  --namespace kube-system \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=<API_SERVER_IP> \
  --set k8sServicePort=6443
```

---

## 1.8 Lab — Introspection du cluster

```bash
# Lab complet d'exploration de l'architecture

# 1. Observer les composants control plane
kubectl get pods -n kube-system
kubectl describe pod kube-apiserver-<node> -n kube-system

# 2. Tracer une requête kubectl
kubectl get pods -v=9 2>&1 | grep -E "GET|POST|PATCH"

# 3. Suivre le cycle de vie d'un Pod
kubectl run debug-pod --image=nginx &
kubectl get events --watch --field-selector involvedObject.name=debug-pod

# 4. Introspection etcd (dans un cluster kubeadm)
kubectl exec -n kube-system etcd-<master> -- \
  etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
  member list

# 5. Voir les metrics des composants
kubectl get --raw /metrics | grep apiserver_request_total

# 6. Audit logs (si activés)
tail -f /var/log/kubernetes/audit.log | jq '. | select(.verb=="delete")'
```

---

## 📝 Résumé du module

| Composant | Rôle | Point d'attention |
|----------|------|-------------------|
| **etcd** | Source de vérité | Backup, latence disque, nombre impair |
| **API Server** | Point d'entrée unique | Admission controllers, rate limiting |
| **Scheduler** | Placement des Pods | Filtering → Scoring → Binding |
| **Controller Manager** | Réconciliation | Boucles event-driven |
| **kubelet** | Agent nœud | CRI, probes, éviction |
| **kube-proxy** | Service routing | IPVS > iptables, ou Cilium |

---

*[← Index](./00-INDEX.md) | [Module 02 : Workloads avancés →](./02-workloads-avances.md)*
