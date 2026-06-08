# Module 04 — Stockage Avancé

> 🎯 **Objectif** : Maîtriser le cycle de vie complet du stockage Kubernetes, les drivers CSI, les snapshots et les patterns de données pour les workloads stateful.

---

## 4.1 Architecture du stockage Kubernetes

```
┌─────────────────────────────────────────────────────────────────┐
│                    Application (Pod)                             │
│                          │                                       │
│                    VolumeMount                                   │
└─────────────────────────────────────────────────────────────────┘
                           │
              ┌────────────▼───────────┐
              │   PersistentVolumeClaim │  (demande du dev)
              └────────────┬───────────┘
                           │  Binding
              ┌────────────▼───────────┐
              │   PersistentVolume      │  (ressource concrète)
              └────────────┬───────────┘
                           │  Provisionning
              ┌────────────▼───────────┐
              │      StorageClass       │  (template de volume)
              └────────────┬───────────┘
                           │
              ┌────────────▼───────────┐
              │      CSI Driver         │  (interface infra)
              └────────────┬───────────┘
                           │
              ┌────────────▼───────────┐
              │   Backend de stockage   │
              │  (Ceph, NFS, EBS, NVMe)│
              └────────────────────────┘
```

---

## 4.2 PersistentVolumes — Cycle de vie

### Phases d'un PV

```
Available → Bound → Released → (Retained|Recycled|Deleted)
```

### PV statique (provisionné manuellement)

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nfs-data
  labels:
    type: nfs
    tier: fast
spec:
  capacity:
    storage: 100Gi
  
  accessModes:
    - ReadWriteMany      # RWX — NFS
  
  # Ce qui arrive au PV quand le PVC est supprimé
  persistentVolumeReclaimPolicy: Retain  # Retain | Recycle | Delete
  
  # Classe de stockage (optionnel pour PV statique)
  storageClassName: nfs-storage
  
  # Empêcher le binding automatique à un mauvais PVC
  claimRef:
    namespace: production
    name: app-data-pvc
  
  # Modes d'accès aux nœuds (CSI spec)
  volumeMode: Filesystem  # ou Block (raw device)
  
  # Backend spécifique : NFS
  nfs:
    path: /exports/app-data
    server: nfs.internal.com
    readOnly: false
  
  # Topologie de disponibilité
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: topology.kubernetes.io/zone
              operator: In
              values:
                - eu-west-1a
```

### AccessModes en détail

| Mode | Abbrev | Description |
|------|--------|-------------|
| `ReadWriteOnce` | RWO | Un seul nœud en lecture/écriture |
| `ReadOnlyMany` | ROX | Plusieurs nœuds en lecture seule |
| `ReadWriteMany` | RWX | Plusieurs nœuds en lecture/écriture |
| `ReadWriteOncePod` | RWOP | Un seul **Pod** en lecture/écriture (k8s 1.22+) |

---

## 4.3 StorageClass & Provisionning dynamique

### StorageClass de référence

```yaml
# StorageClass AWS EBS (gp3)
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
  encrypted: "true"
  kmsKeyId: "arn:aws:kms:eu-west-1:123456789:key/abcd-1234"
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer  # ← Important pour les zones
mountOptions:
  - debug
allowedTopologies:
  - matchLabelExpressions:
      - key: topology.ebs.csi.aws.com/zone
        values:
          - eu-west-1a
          - eu-west-1b

---
# StorageClass Ceph RBD via Rook
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ceph-rbd
provisioner: rook-ceph.rbd.csi.ceph.com
parameters:
  clusterID: rook-ceph
  pool: replicapool
  imageFormat: "2"
  imageFeatures: layering,fast-diff,object-map,deep-flatten,exclusive-lock
  csi.storage.k8s.io/provisioner-secret-name: rook-csi-rbd-provisioner
  csi.storage.k8s.io/provisioner-secret-namespace: rook-ceph
  csi.storage.k8s.io/controller-expand-secret-name: rook-csi-rbd-provisioner
  csi.storage.k8s.io/controller-expand-secret-namespace: rook-ceph
  csi.storage.k8s.io/node-stage-secret-name: rook-csi-rbd-node
  csi.storage.k8s.io/node-stage-secret-namespace: rook-ceph
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: Immediate
```

### ⚠️ WaitForFirstConsumer vs Immediate

```bash
# Problème avec Immediate : PVC créé en zone A, Pod schedulé en zone B → mount fail
# Solution : WaitForFirstConsumer → scheduling Pod d'abord, PUIS provisionnement

# Vérifier la StorageClass utilisée par un PVC
kubectl get pvc my-pvc -o jsonpath='{.spec.storageClassName}'

# Forcer le provisionning d'un PVC (debug)
kubectl get pvc my-pvc  # STATUS: Pending
kubectl describe pvc my-pvc  # Voir pourquoi Pending
```

---

## 4.4 PersistentVolumeClaims avancées

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: database-data
  namespace: production
  labels:
    app: postgresql
spec:
  accessModes:
    - ReadWriteOnce
  
  storageClassName: fast-ssd
  
  resources:
    requests:
      storage: 50Gi
  
  # Sélecteur pour binding vers un PV spécifique
  selector:
    matchLabels:
      tier: fast
    matchExpressions:
      - key: environment
        operator: In
        values: [production]
  
  # Cloner depuis un PVC existant (CSI)
  dataSource:
    name: database-backup-pvc
    kind: PersistentVolumeClaim
  
  # Ou depuis un snapshot
  # dataSource:
  #   name: daily-snapshot-20240115
  #   kind: VolumeSnapshot
  #   apiGroup: snapshot.storage.k8s.io
  
  volumeMode: Filesystem
```

### Expansion de volume

```bash
# 1. Vérifier que la StorageClass supporte l'expansion
kubectl get sc fast-ssd -o jsonpath='{.allowVolumeExpansion}'

# 2. Patch du PVC (sans downtime avec CSI modern)
kubectl patch pvc database-data -p '{"spec":{"resources":{"requests":{"storage":"100Gi"}}}}'

# 3. Surveiller l'expansion
kubectl get pvc database-data -w

# Si expansion online non supportée : redémarrer le Pod
kubectl rollout restart statefulset/postgresql
```

---

## 4.5 CSI — Container Storage Interface

### Architecture d'un driver CSI

```
┌──────────────────────────────────────────────────────┐
│                  CSI Driver                           │
│                                                       │
│  ┌─────────────────┐     ┌────────────────────────┐  │
│  │  Controller      │     │  Node Plugin           │  │
│  │  Plugin          │     │  (DaemonSet)           │  │
│  │  (Deployment)    │     │                        │  │
│  │                  │     │  - NodeStageVolume     │  │
│  │  - CreateVolume  │     │  - NodePublishVolume   │  │
│  │  - DeleteVolume  │     │  - NodeUnpublishVolume │  │
│  │  - CreateSnapshot│     │  - NodeUnstageVolume   │  │
│  │  - ExpandVolume  │     │                        │  │
│  └─────────────────┘     └────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

### Drivers CSI importants

| Backend | Driver | Fonctionnalités |
|---------|--------|-----------------|
| AWS EBS | `ebs.csi.aws.com` | RWO, snapshots, encryption |
| AWS EFS | `efs.csi.aws.com` | RWX, serverless |
| GCE PD | `pd.csi.storage.gke.io` | RWO, RWX avec filestore |
| Azure Disk | `disk.csi.azure.com` | RWO, RWOP |
| Ceph RBD | `rook-ceph.rbd.csi.ceph.com` | RWO, RWX (CephFS) |
| NFS | `nfs.csi.k8s.io` | RWX natif |
| Local | `local.csi.k8s.io` | RWO, hautes performances |

### CSI Driver - Vérification

```bash
# Lister les CSI drivers installés
kubectl get csidrivers

# Vérifier la topologie CSI d'un nœud
kubectl get csinode <node-name> -o yaml

# Debug d'un volume qui ne monte pas
kubectl describe pod <pod-name> | grep -A 20 "Events:"
kubectl get events --field-selector reason=FailedAttachVolume -A
```

---

## 4.6 Volume Snapshots

### Workflow complet de snapshot

```yaml
# 1. VolumeSnapshotClass
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshotClass
metadata:
  name: csi-aws-vsc
  annotations:
    snapshot.storage.kubernetes.io/is-default-class: "true"
driver: ebs.csi.aws.com
deletionPolicy: Delete   # ou Retain
parameters:
  tagSpecification_1: "key=Environment,value=production"

---
# 2. Créer un snapshot
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: db-snapshot-20240115
  namespace: production
spec:
  volumeSnapshotClassName: csi-aws-vsc
  source:
    persistentVolumeClaimName: database-data

---
# 3. Restaurer depuis le snapshot
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: database-restored
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 50Gi
  dataSource:
    name: db-snapshot-20240115
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
```

```bash
# Script de backup automatique avec snapshots
#!/bin/bash
NAMESPACE="production"
PVC_NAME="database-data"
SNAPSHOT_NAME="db-snapshot-$(date +%Y%m%d-%H%M%S)"

# Créer le snapshot
kubectl apply -f - <<EOF
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: ${SNAPSHOT_NAME}
  namespace: ${NAMESPACE}
spec:
  volumeSnapshotClassName: csi-aws-vsc
  source:
    persistentVolumeClaimName: ${PVC_NAME}
EOF

# Attendre que le snapshot soit prêt
kubectl wait volumesnapshot/${SNAPSHOT_NAME} \
  --namespace=${NAMESPACE} \
  --for=jsonpath='{.status.readyToUse}=true' \
  --timeout=300s

# Nettoyer les anciens snapshots (garder les 7 derniers)
kubectl get volumesnapshots -n ${NAMESPACE} \
  --sort-by='.metadata.creationTimestamp' \
  -o name | head -n -7 | xargs kubectl delete -n ${NAMESPACE}
```

---

## 4.7 Types de volumes avancés

### emptyDir avec médium mémoire

```yaml
volumes:
  # tmpfs — stockage en RAM (ultra rapide, perdu à la mort du Pod)
  - name: cache
    emptyDir:
      medium: Memory
      sizeLimit: 512Mi   # Limite la consommation RAM

  # emptyDir standard (sur disque)
  - name: temp
    emptyDir:
      sizeLimit: 1Gi
```

### hostPath — Accès au système hôte

```yaml
volumes:
  - name: docker-sock
    hostPath:
      path: /var/run/docker.sock
      type: Socket    # File | Directory | Socket | BlockDevice | CharDevice
  
  - name: host-logs
    hostPath:
      path: /var/log
      type: DirectoryOrCreate   # Crée si n'existe pas
```

### Projected volumes — Combinaison de sources

```yaml
volumes:
  - name: combined-secrets
    projected:
      defaultMode: 0444
      sources:
        - serviceAccountToken:
            path: token
            expirationSeconds: 3600
            audience: "api-server"
        - configMap:
            name: app-config
            items:
              - key: config.yaml
                path: config.yaml
        - secret:
            name: tls-certs
            items:
              - key: tls.crt
                path: tls.crt
              - key: tls.key
                path: tls.key
                mode: 0400
        - downwardAPI:
            items:
              - path: namespace
                fieldRef:
                  fieldPath: metadata.namespace
```

---

## 4.8 Local Volumes — Performance maximale

```yaml
# StorageClass pour volumes locaux
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-nvme
provisioner: kubernetes.io/no-provisioner  # Manuel
volumeBindingMode: WaitForFirstConsumer     # Obligatoire pour local
reclaimPolicy: Delete

---
# PV local sur NVMe
apiVersion: v1
kind: PersistentVolume
metadata:
  name: local-nvme-node1
spec:
  capacity:
    storage: 500Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Delete
  storageClassName: local-nvme
  volumeMode: Block   # ou Filesystem
  local:
    path: /dev/nvme0n1p1
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - node-with-nvme
```

### ⚠️ Risques des volumes locaux

- Pas de réplication → perte de données si le nœud tombe
- Utilisé pour des caches, des BDD avec réplication applicative (Cassandra, MongoDB RS)
- Toujours combiner avec `nodeAffinity` strict

---

## 4.9 Rook-Ceph — Stockage distribué

```bash
# Installation Rook-Ceph
helm repo add rook-release https://charts.rook.io/release
helm install rook-ceph rook-release/rook-ceph \
  --namespace rook-ceph --create-namespace

# Cluster Ceph minimal (3 nœuds avec disques dédiés)
cat <<EOF | kubectl apply -f -
apiVersion: ceph.rook.io/v1
kind: CephCluster
metadata:
  name: rook-ceph
  namespace: rook-ceph
spec:
  cephVersion:
    image: quay.io/ceph/ceph:v18
  dataDirHostPath: /var/lib/rook
  mon:
    count: 3
    allowMultiplePerNode: false
  storage:
    useAllNodes: false
    nodes:
      - name: "node1"
        devices:
          - name: "sdb"
      - name: "node2"
        devices:
          - name: "sdb"
      - name: "node3"
        devices:
          - name: "sdb"
EOF

# Vérifier l'état du cluster Ceph
kubectl exec -n rook-ceph deploy/rook-ceph-tools -- ceph status
kubectl exec -n rook-ceph deploy/rook-ceph-tools -- ceph osd status
kubectl exec -n rook-ceph deploy/rook-ceph-tools -- ceph df
```

---

## 4.10 Lab — Scénarios stockage

```bash
# Lab 1 : Créer un StatefulSet avec expansion de volume
kubectl apply -f postgresql-statefulset.yaml
# Après déploiement, expanser le PVC
kubectl patch pvc data-postgresql-0 \
  -p '{"spec":{"resources":{"requests":{"storage":"100Gi"}}}}'

# Lab 2 : Snapshot et restauration
SNAPSHOT="pre-migration-$(date +%Y%m%d)"
kubectl apply -f - <<EOF
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: ${SNAPSHOT}
spec:
  source:
    persistentVolumeClaimName: database-data
EOF
kubectl wait volumesnapshot/${SNAPSHOT} \
  --for=jsonpath='{.status.readyToUse}=true' --timeout=120s

# Lab 3 : Benchmark stockage
kubectl run fio-test --image=nixery.dev/shell/fio --rm -it \
  --overrides='{"spec":{"volumes":[{"name":"data","persistentVolumeClaim":{"claimName":"test-pvc"}}],"containers":[{"name":"fio","image":"nixery.dev/shell/fio","command":["fio"],"args":["--name=randwrite","--ioengine=libaio","--iodepth=32","--rw=randwrite","--bs=4k","--direct=1","--size=1G","--filename=/data/test"],"volumeMounts":[{"name":"data","mountPath":"/data"}]}]}}'

# Lab 4 : Vérifier les StorageClasses disponibles
kubectl get sc
kubectl describe sc fast-ssd
```

---

## 📝 Résumé du module

| Ressource | Rôle | Point clé |
|----------|------|-----------|
| **PV** | Volume concret | Cycle de vie, reclaimPolicy |
| **PVC** | Demande de stockage | Binding dynamique via SC |
| **StorageClass** | Template de volume | WaitForFirstConsumer, expansion |
| **VolumeSnapshot** | Point de restauration | Backup, clonage PVC |
| **CSI Driver** | Interface avec le backend | Controller + Node DaemonSet |
| **Local Volume** | NVMe, haute perf | nodeAffinity obligatoire |
| **Rook-Ceph** | Stockage distribué | RWX, snapshots, self-healing |

---

*[← Module 03](./03-reseau-avance.md) | [Module 05 : Sécurité →](./05-securite.md)*
