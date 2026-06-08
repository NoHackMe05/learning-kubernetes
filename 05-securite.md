# Module 05 - Sécurité Kubernetes

> 🎯 **Objectif** : Implémenter une posture de sécurité complète : RBAC, Pod Security, secrets management, supply chain, runtime security et conformité.

---

## 5.1 RBAC - Role-Based Access Control

### Modèle RBAC

```
Subject (Qui)          Verb (Quoi)           Resource (Sur quoi)
   │                      │                       │
   ├─ User                ├─ get                  ├─ pods
   ├─ Group               ├─ list                 ├─ deployments
   └─ ServiceAccount      ├─ watch                ├─ secrets
                          ├─ create               ├─ configmaps
                          ├─ update               └─ ...
                          ├─ patch
                          ├─ delete
                          └─ *

Role/ClusterRole  ──bind──►  RoleBinding/ClusterRoleBinding
```

### Roles et ClusterRoles

```yaml
# Role : namespaced
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: production
rules:
  - apiGroups: [""]           # "" = core API group
    resources: ["pods", "pods/log", "pods/exec"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "watch"]
  # Accès à des ressources spécifiques par nom
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["app-secret", "db-secret"]  # Restriction par nom
    verbs: ["get"]

---
# ClusterRole : toute cluster
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: monitoring-reader
rules:
  - apiGroups: [""]
    resources: ["nodes", "nodes/metrics", "pods", "services", "endpoints"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["metrics.k8s.io"]
    resources: ["nodes", "pods"]
    verbs: ["get", "list", "watch"]
  - nonResourceURLs: ["/metrics", "/healthz", "/readyz"]
    verbs: ["get"]

---
# RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-team-binding
  namespace: production
subjects:
  - kind: User
    name: alice@example.com
    apiGroup: rbac.authorization.k8s.io
  - kind: Group
    name: dev-team
    apiGroup: rbac.authorization.k8s.io
  - kind: ServiceAccount
    name: ci-pipeline
    namespace: ci-cd
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### 💡 RBAC - Audit et durcissement

```bash
# Vérifier les permissions d'un utilisateur
kubectl auth can-i list pods --as=alice@example.com -n production
kubectl auth can-i "*" "*" --as=system:serviceaccount:default:my-sa

# Lister tous les sujets qui peuvent faire une action
kubectl get rolebindings,clusterrolebindings -A \
  -o json | jq '[.items[] | select(.subjects[]?.name=="alice@example.com")]'

# Outil rakkess pour audit RBAC
kubectl krew install rakkess
kubectl rakkess --sa production:ci-pipeline

# Détecter les permissions trop larges
kubectl get clusterrolebindings -o json | \
  jq '.items[] | select(.roleRef.name=="cluster-admin") | .subjects[]'

# rbac-police ou kube-rbac-proxy pour audit continu
```

### ServiceAccounts et tokens

```yaml
# SA avec automount désactivé (best practice)
apiVersion: v1
kind: ServiceAccount
metadata:
  name: api-service
  namespace: production
automountServiceAccountToken: false  # Désactiver par défaut

---
# Monter le token uniquement si nécessaire
spec:
  serviceAccountName: api-service
  automountServiceAccountToken: false   # Confirmer au Pod level
  volumes:
    - name: api-token
      projected:
        sources:
          - serviceAccountToken:
              path: token
              expirationSeconds: 3600    # Token à durée limitée
              audience: "my-api"        # Audience spécifique (OIDC)
```

---

## 5.2 Pod Security Admission (PSA)

### Niveaux de sécurité

| Niveau | Description | Usage |
|--------|-------------|-------|
| `privileged` | Sans restrictions | Nodes système, CNI |
| `baseline` | Prévient les élévations de privilèges | Workloads standard |
| `restricted` | Hardening maximal | Production sensible |

### Configuration PSA par namespace

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    # Mode warn : log mais n'empêche pas
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/warn-version: latest
    
    # Mode audit : log dans audit logs
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/audit-version: latest
    
    # Mode enforce : bloque les Pods non conformes
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/enforce-version: v1.29

---
# Config globale via AdmissionConfiguration
apiVersion: apiserver.config.k8s.io/v1
kind: AdmissionConfiguration
plugins:
  - name: PodSecurity
    configuration:
      apiVersion: pod-security.admission.config.k8s.io/v1
      kind: PodSecurityConfiguration
      defaults:
        enforce: "baseline"
        enforce-version: "latest"
        audit: "restricted"
        audit-version: "latest"
        warn: "restricted"
        warn-version: "latest"
      exemptions:
        usernames: []
        runtimeClasses: []
        namespaces:
          - kube-system
          - monitoring
```

### Pod conforme au niveau restricted

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault        # ou Localhost pour profil custom
    supplementalGroups: [1000]
  
  containers:
    - name: app
      image: myapp:v1.2.3@sha256:abc123...  # ← Digest obligatoire en prod !
      
      securityContext:
        allowPrivilegeEscalation: false     # Obligatoire restricted
        readOnlyRootFilesystem: true        # Best practice
        runAsNonRoot: true
        runAsUser: 1000
        capabilities:
          drop: ["ALL"]                     # Obligatoire restricted
          add: ["NET_BIND_SERVICE"]         # Ajouter seulement si nécessaire
        seccompProfile:
          type: RuntimeDefault
      
      # Volume writable séparé (car readOnlyRootFilesystem: true)
      volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: cache
          mountPath: /app/cache
  
  volumes:
    - name: tmp
      emptyDir: {}
    - name: cache
      emptyDir:
        sizeLimit: 100Mi
```

---

## 5.3 OPA Gatekeeper - Policy as Code

### Architecture

```
kubectl apply -f pod.yaml
        │
        ▼
  API Server
        │
        ▼ (ValidatingAdmissionWebhook)
  Gatekeeper
        │
   ┌────┴─────┐
   │  Evaluate │
   │  Rego     │
   │  Policies │
   └────┬─────┘
        │
   ┌────▼──────────────────────────────┐
   │  ConstraintTemplate               │
   │  (définit la logique Rego)        │
   └───────────────────────────────────┘
        │ instancie
   ┌────▼──────────────────────────────┐
   │  Constraint                       │
   │  (applique la policy)             │
   └───────────────────────────────────┘
```

### ConstraintTemplate et Constraint

```yaml
# ConstraintTemplate : la règle générique
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8srequiredlabels
spec:
  crd:
    spec:
      names:
        kind: K8sRequiredLabels
      validation:
        openAPIV3Schema:
          type: object
          properties:
            labels:
              type: array
              items:
                type: string
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8srequiredlabels

        violation[{"msg": msg, "details": {"missing_labels": missing}}] {
          provided := {label | input.review.object.metadata.labels[label]}
          required := {label | label := input.parameters.labels[_]}
          missing := required - provided
          count(missing) > 0
          msg := sprintf("Missing required labels: %v", [missing])
        }

---
# Constraint : instance de la règle
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLabels
metadata:
  name: require-team-label
spec:
  # Niveau d'action
  enforcementAction: deny    # deny | warn | dryrun
  
  match:
    kinds:
      - apiGroups: ["apps"]
        kinds: ["Deployment", "StatefulSet", "DaemonSet"]
    namespaces: ["production", "staging"]
    excludedNamespaces: ["kube-system"]
  
  parameters:
    labels:
      - "team"
      - "environment"
      - "cost-center"
```

### Policy : Images depuis registre approuvé

```yaml
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8sallowedrepos
spec:
  crd:
    spec:
      names:
        kind: K8sAllowedRepos
      validation:
        openAPIV3Schema:
          type: object
          properties:
            repos:
              type: array
              items:
                type: string
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8sallowedrepos

        violation[{"msg": msg}] {
          container := input.review.object.spec.containers[_]
          not starts_with_allowed(container.image)
          msg := sprintf("Container '%v' uses image '%v' from disallowed registry", [container.name, container.image])
        }

        starts_with_allowed(image) {
          allowed_repo := input.parameters.repos[_]
          startswith(image, allowed_repo)
        }

---
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sAllowedRepos
metadata:
  name: allowed-registries
spec:
  enforcementAction: deny
  match:
    kinds:
      - apiGroups: [""]
        kinds: ["Pod"]
  parameters:
    repos:
      - "registry.internal.com/"
      - "gcr.io/my-project/"
      - "quay.io/approved-org/"
```

---

## 5.4 Gestion des Secrets

### ⚠️ Problèmes natifs des Secrets Kubernetes

- Encodés en base64 (pas chiffrés) dans etcd par défaut
- Visibles dans Git si commités par erreur
- Pas de rotation automatique

### Encryption at rest pour etcd

```yaml
# EncryptionConfiguration - à passer à kube-apiserver
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
      - configmaps  # Optionnel
    providers:
      - aescbc:           # AES-CBC avec PBKDF2 (compatibilité)
          keys:
            - name: key1
              secret: <base64-encoded-32-byte-key>
      - aesgcm:           # AES-GCM (plus moderne)
          keys:
            - name: key1
              secret: <base64-encoded-32-byte-key>
      - kms:              # KMS provider (cloud HSM)
          name: aws-kms
          endpoint: unix:///var/run/kmsplugin/socket.sock
          cachesize: 1000
          timeout: 3s
      - identity: {}      # Fallback : pas de chiffrement (lecture des anciens secrets)
```

### External Secrets Operator (ESO)

```yaml
# Connexion à AWS Secrets Manager
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: aws-secretsmanager
  namespace: production
spec:
  provider:
    aws:
      service: SecretsManager
      region: eu-west-1
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets-sa

---
# ExternalSecret : synchronise depuis AWS SM vers K8s Secret
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: database-credentials
  namespace: production
spec:
  refreshInterval: 1h        # Synchronisation toutes les heures
  secretStoreRef:
    kind: SecretStore
    name: aws-secretsmanager
  target:
    name: db-secret          # Nom du Secret K8s créé
    creationPolicy: Owner
    template:
      type: Opaque
      data:
        # Transformer le format
        connection-string: "postgresql://{{ .username }}:{{ .password }}@{{ .host }}/{{ .database }}"
  data:
    - secretKey: username
      remoteRef:
        key: prod/postgresql/credentials
        property: username
    - secretKey: password
      remoteRef:
        key: prod/postgresql/credentials
        property: password
  # Ou récupérer tout le secret
  dataFrom:
    - extract:
        key: prod/api/all-secrets
```

### Vault + vault-agent-injector

```yaml
# Annotation pour injection automatique par Vault Agent
spec:
  template:
    metadata:
      annotations:
        vault.hashicorp.com/agent-inject: "true"
        vault.hashicorp.com/agent-inject-secret-config: "secret/data/production/app"
        vault.hashicorp.com/agent-inject-template-config: |
          {{- with secret "secret/data/production/app" -}}
          export DB_PASSWORD="{{ .Data.data.db_password }}"
          export API_KEY="{{ .Data.data.api_key }}"
          {{- end }}
        vault.hashicorp.com/role: "production-app"
        # Renouvellement automatique
        vault.hashicorp.com/agent-inject-token: "true"
        vault.hashicorp.com/agent-pre-populate-only: "false"
```

---

## 5.5 Supply Chain Security

### Image signing avec Sigstore/Cosign

```bash
# Signer une image
cosign sign --key cosign.key registry.internal.com/myapp:v1.2.3

# Vérifier la signature
cosign verify --key cosign.pub registry.internal.com/myapp:v1.2.3

# Vérifier avec Policy Controller (Sigstore)
kubectl apply -f - <<EOF
apiVersion: policy.sigstore.dev/v1beta1
kind: ClusterImagePolicy
metadata:
  name: require-signed-images
spec:
  images:
    - glob: "registry.internal.com/**"
  authorities:
    - key:
        hashAlgorithm: sha256
        data: |
          -----BEGIN PUBLIC KEY-----
          ...
          -----END PUBLIC KEY-----
EOF
```

### SBOM et scan de vulnérabilités

```bash
# Générer un SBOM avec Syft
syft registry.internal.com/myapp:v1.2.3 -o spdx-json > sbom.json

# Scanner avec Grype
grype registry.internal.com/myapp:v1.2.3 --fail-on high

# Intégration dans le pipeline CI
docker build -t myapp:${VERSION} .
syft myapp:${VERSION} -o spdx-json | cosign attest --type spdx - myapp:${VERSION}
cosign sign myapp:${VERSION}
```

### Admission Webhook - Vérification de digest

```yaml
# Kyverno Policy : imposer les digests d'images
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-image-digest
spec:
  validationFailureAction: Enforce
  rules:
    - name: check-image-digest
      match:
        any:
          - resources:
              kinds: [Pod]
              namespaces: [production]
      validate:
        message: "Image must use a digest, not a mutable tag"
        pattern:
          spec:
            containers:
              - image: "*@sha256:*"
```

---

## 5.6 Runtime Security - Falco

### Installation et règles

```bash
# Installation Falco via Helm
helm repo add falcosecurity https://falcosecurity.github.io/charts
helm install falco falcosecurity/falco \
  --namespace falco --create-namespace \
  --set driver.kind=ebpf \
  --set falcosidekick.enabled=true \
  --set falcosidekick.config.slack.webhookurl="https://hooks.slack.com/..."
```

```yaml
# Règles Falco personnalisées
- rule: Unauthorized Process in Container
  desc: Detect unexpected process execution in production containers
  condition: >
    spawned_process
    and container
    and not proc.name in (allowed_processes)
    and k8s.ns.name = "production"
  output: >
    Unexpected process started (proc=%proc.name
    cmd=%proc.cmdline user=%user.name
    container=%container.name
    namespace=%k8s.ns.name
    pod=%k8s.pod.name)
  priority: WARNING
  tags: [runtime, production]

- rule: Sensitive File Access
  desc: Detect access to sensitive files
  condition: >
    open_read
    and container
    and (fd.name startswith /etc/shadow
         or fd.name startswith /etc/kubernetes/pki
         or fd.name = /var/run/secrets/kubernetes.io/serviceaccount/token)
    and not proc.name in (allowed_readers)
  output: >
    Sensitive file accessed (file=%fd.name
    proc=%proc.name user=%user.name
    container=%container.name)
  priority: CRITICAL

- list: allowed_processes
  items: [nginx, python3, node, java, sh, bash]
```

---

## 5.7 Audit Logging

### Configuration de l'audit policy

```yaml
# /etc/kubernetes/audit-policy.yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  # Ne pas logger les health checks
  - level: None
    nonResourceURLs:
      - /healthz
      - /readyz
      - /livez
  
  # Ne pas logger les ressources read-only fréquentes
  - level: None
    verbs: [get, list, watch]
    resources:
      - group: ""
        resources: [events, endpoints, services]
  
  # Logger les secrets et tokens en détail
  - level: Metadata
    resources:
      - group: ""
        resources: [secrets, serviceaccounts/token]
  
  # Loguer les modifications RBAC
  - level: RequestResponse
    resources:
      - group: "rbac.authorization.k8s.io"
        resources: [roles, rolebindings, clusterroles, clusterrolebindings]
  
  # Loguer toutes les modifications en prod
  - level: Request
    verbs: [create, update, patch, delete]
    namespaces: [production, staging]
  
  # Tout le reste : niveau minimal
  - level: Metadata
```

```bash
# Analyser les logs d'audit
# Qui a supprimé un Secret ?
cat /var/log/kubernetes/audit.log | \
  jq 'select(.objectRef.resource=="secrets" and .verb=="delete") | 
      {time:.requestReceivedTimestamp, user:.user.username, 
       ns:.objectRef.namespace, name:.objectRef.name}'

# Lister toutes les connexions exec dans des pods
cat /var/log/kubernetes/audit.log | \
  jq 'select(.objectRef.subresource=="exec") |
      {time:.requestReceivedTimestamp, user:.user.username,
       pod:.objectRef.name, ns:.objectRef.namespace}'
```

---

## 5.8 Réseau - mTLS et chiffrement

```yaml
# Istio PeerAuthentication - mTLS strict
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT   # STRICT | PERMISSIVE | DISABLE

---
# AuthorizationPolicy - contrôle d'accès applicatif
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: api-authz
  namespace: production
spec:
  selector:
    matchLabels:
      app: api
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - "cluster.local/ns/production/sa/frontend"
              - "cluster.local/ns/ci-cd/sa/integration-tests"
      to:
        - operation:
            methods: ["GET", "POST"]
            paths: ["/api/v1/*"]
```

---

## 5.9 Lab - Security Hardening

```bash
# Lab 1 : RBAC audit complet
kubectl get clusterrolebindings -o json | \
  jq -r '.items[] | "\(.metadata.name)\t\(.roleRef.name)\t\(.subjects // [] | map(.name) | join(","))"' | \
  grep cluster-admin

# Lab 2 : Scanner un namespace pour conformité PSA
kubectl label namespace test-ns pod-security.kubernetes.io/enforce=restricted
kubectl apply -n test-ns -f privileged-pod.yaml  # Doit être bloqué

# Lab 3 : External Secrets avec secret local (dev)
kubectl apply -f - <<EOF
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: local-store
spec:
  provider:
    fake:
      data:
        - key: "/prod/db/password"
          value: "supersecret"
EOF

# Lab 4 : Tester Falco
kubectl exec -it nginx-pod -- cat /etc/shadow  # Devrait déclencher une alerte
```

---

## 📝 Résumé du module

| Domaine | Outils | Priorité |
|---------|--------|----------|
| **RBAC** | kubectl auth, rakkess | Haute |
| **Pod Security** | PSA (natif), Kyverno | Haute |
| **Policy as Code** | OPA Gatekeeper, Kyverno | Haute |
| **Secrets** | ESO, Vault, encryption etcd | Critique |
| **Supply Chain** | Cosign, Syft, Grype | Haute |
| **Runtime** | Falco + eBPF | Haute |
| **Audit** | Audit Policy + SIEM | Haute |
| **mTLS** | Istio, Cilium | Moyenne |

---

*[← Module 04](./04-stockage-avance.md) | [Module 06 : Scheduling →](./06-scheduling-avance.md)*
