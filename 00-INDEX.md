# 🚀 Formation Kubernetes Avancée - Index Général

> **Public cible** : Ingénieurs DevOps / SRE ayant déjà une bonne maîtrise de Linux, Docker, et des concepts de base Kubernetes (Pods, Services, Deployments).
> **Objectif** : Maîtriser Kubernetes en production, de l'architecture interne au GitOps en passant par la sécurité, l'observabilité et les workloads avancés.

---

## 📚 Structure de la formation

| # | Module | Thèmes clés |
|---|--------|-------------|
| [01](./01-architecture-interne.md) | **Architecture interne & Control Plane** | etcd, API Server, Scheduler, Controller Manager, kubelet |
| [02](./02-workloads-avances.md) | **Workloads avancés** | StatefulSets, DaemonSets, Jobs, CronJobs, Init Containers, Sidecars |
| [03](./03-reseau-avance.md) | **Réseau avancé** | CNI, NetworkPolicy, Services deep-dive, Ingress, Gateway API, eBPF/Cilium |
| [04](./04-stockage-avance.md) | **Stockage avancé** | CSI, PV/PVC lifecycle, StorageClass, Snapshots, ReadWriteMany |
| [05](./05-securite.md) | **Sécurité** | RBAC, PSA, OPA/Gatekeeper, Secrets management, mTLS, Falco |
| [06](./06-scheduling-avance.md) | **Scheduling & Resource Management** | Taints/Tolerations, Affinity, QoS, LimitRange, ResourceQuota, VPA/HPA/KEDA |
| [07](./07-observabilite.md) | **Observabilité** | Prometheus, Grafana, Loki, Tempo, OpenTelemetry, SLO/SLI/SLA |
| [08](./08-gitops-cicd.md) | **GitOps & CI/CD** | Helm avancé, Kustomize, ArgoCD, Flux, Progressive Delivery |
| [09](./09-extensions-operateurs.md) | **Extensions & Opérateurs** | CRD, Admission Webhooks, Operators pattern, Controller Runtime |
| [10](./10-production-troubleshooting.md) | **Production & Troubleshooting** | Haute disponibilité, Disaster Recovery, debugging avancé, performance tuning |

---

## 🎯 Prérequis

- Maîtrise de `kubectl` et des ressources de base (Pod, Deployment, Service, ConfigMap, Secret)
- Connaissances Docker / OCI
- Notions de réseau TCP/IP, DNS, TLS
- Linux intermédiaire (systemd, namespaces, cgroups)

---

## 🛠 Environnement recommandé

```bash
# Cluster local
kind create cluster --config kind-ha-config.yaml   # HA locale
# ou
k3d cluster create training --agents 3

# Outils indispensables
brew install kubectl helm kubectx kubens k9s stern
brew install kustomize argocd flux
```

---

## 📖 Conventions utilisées

- `# concept` - définition théorique
- `## lab` - exercice pratique
- `⚠️` - point d'attention critique production
- `💡` - best practice
- `🔬` - deep dive interne

---

*Durée estimée : 40–50 heures de formation + labs*
