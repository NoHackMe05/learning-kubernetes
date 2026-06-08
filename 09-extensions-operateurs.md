# Module 09 - Extensions & Opérateurs

> 🎯 **Objectif** : Étendre Kubernetes avec des CRDs, des Admission Webhooks et des Opérateurs pour automatiser les opérations complexes.

---

## 9.1 Custom Resource Definitions (CRD)

### Anatomie d'une CRD complète

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: databases.myplatform.io    # <plural>.<group>
spec:
  group: myplatform.io
  names:
    kind: Database
    listKind: DatabaseList
    plural: databases
    singular: database
    shortNames: [db]
    categories: [all]              # Apparaît dans `kubectl get all`
  scope: Namespaced                # ou Cluster
  
  versions:
    - name: v1alpha1
      served: true
      storage: false               # Ancienne version, non stockée
      deprecated: true
      deprecationWarning: "v1alpha1 is deprecated, use v1beta1"
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
    
    - name: v1beta1
      served: true
      storage: true                # Version de stockage actuelle
      
      # Colonnes personnalisées dans `kubectl get`
      additionalPrinterColumns:
        - name: Engine
          type: string
          jsonPath: .spec.engine
        - name: Version
          type: string
          jsonPath: .spec.version
        - name: Status
          type: string
          jsonPath: .status.phase
        - name: Age
          type: date
          jsonPath: .metadata.creationTimestamp
      
      subresources:
        status: {}               # Activer le sous-resource /status
        scale:                   # Activer /scale pour HPA
          specReplicasPath: .spec.replicas
          statusReplicasPath: .status.replicas
      
      schema:
        openAPIV3Schema:
          type: object
          required: [spec]
          properties:
            spec:
              type: object
              required: [engine, version, storage]
              properties:
                engine:
                  type: string
                  enum: [postgresql, mysql, mongodb]
                version:
                  type: string
                  pattern: '^[0-9]+\.[0-9]+$'
                replicas:
                  type: integer
                  minimum: 1
                  maximum: 9
                  default: 1
                storage:
                  type: object
                  required: [size]
                  properties:
                    size:
                      type: string
                      pattern: '^[0-9]+(Gi|Mi|Ti)$'
                    storageClass:
                      type: string
                backup:
                  type: object
                  properties:
                    enabled:
                      type: boolean
                      default: false
                    schedule:
                      type: string
                      pattern: '^[0-9\*\/\-\,]+ [0-9\*\/\-\,]+ [0-9\*\/\-\,]+ [0-9\*\/\-\,]+ [0-9\*\/\-\,]+$'
                    retentionDays:
                      type: integer
                      minimum: 1
                      maximum: 365
              x-kubernetes-validations:    # CEL Validation Rules (k8s 1.25+)
                - rule: "!self.backup.enabled || self.backup.schedule != ''"
                  message: "backup.schedule is required when backup is enabled"
            
            status:
              type: object
              properties:
                phase:
                  type: string
                  enum: [Pending, Creating, Running, Failed, Terminating]
                conditions:
                  type: array
                  items:
                    type: object
                    required: [type, status]
                    properties:
                      type:
                        type: string
                      status:
                        type: string
                        enum: ["True", "False", Unknown]
                      reason:
                        type: string
                      message:
                        type: string
                      lastTransitionTime:
                        type: string
                        format: date-time
                connectionString:
                  type: string
  
  # Conversion entre versions (nécessite un webhook)
  conversion:
    strategy: Webhook
    webhook:
      conversionReviewVersions: [v1]
      clientConfig:
        service:
          namespace: myplatform-system
          name: myplatform-webhook
          path: /convert
```

### Utilisation de la CRD

```yaml
apiVersion: myplatform.io/v1beta1
kind: Database
metadata:
  name: users-db
  namespace: production
spec:
  engine: postgresql
  version: "16"
  replicas: 3
  storage:
    size: 100Gi
    storageClass: fast-ssd
  backup:
    enabled: true
    schedule: "0 2 * * *"
    retentionDays: 30
```

---

## 9.2 Admission Webhooks

### Types de webhooks

```
kubectl apply -f pod.yaml
        │
        ▼
1. Authentication & Authorization
        │
        ▼
2. MutatingAdmissionWebhook    ← Peut modifier les objets
        │
        ▼
3. Schema Validation
        │
        ▼
4. ValidatingAdmissionWebhook  ← Accepte ou refuse (pas de modification)
        │
        ▼
5. etcd persistence
```

### MutatingWebhook - Injection de sidecar

```go
// main.go - Webhook server en Go
package main

import (
    "encoding/json"
    "fmt"
    "net/http"
    admissionv1 "k8s.io/api/admission/v1"
    corev1 "k8s.io/api/core/v1"
)

func mutatePods(w http.ResponseWriter, r *http.Request) {
    // Décoder la AdmissionReview
    var admissionReview admissionv1.AdmissionReview
    json.NewDecoder(r.Body).Decode(&admissionReview)
    
    var pod corev1.Pod
    json.Unmarshal(admissionReview.Request.Object.Raw, &pod)
    
    // Construire les patches JSON
    patches := []map[string]interface{}{}
    
    // Injecter un sidecar si annotation présente
    if _, ok := pod.Annotations["inject-logging"]; ok {
        sidecar := corev1.Container{
            Name:  "log-shipper",
            Image: "fluent/fluent-bit:latest",
            VolumeMounts: []corev1.VolumeMount{
                {Name: "logs", MountPath: "/var/log/app"},
            },
        }
        patches = append(patches, map[string]interface{}{
            "op":    "add",
            "path":  "/spec/containers/-",
            "value": sidecar,
        })
        
        // Ajouter le volume partagé
        patches = append(patches, map[string]interface{}{
            "op":   "add",
            "path": "/spec/volumes/-",
            "value": map[string]interface{}{
                "name":     "logs",
                "emptyDir": map[string]interface{}{},
            },
        })
    }
    
    // Toujours ajouter un label de version du webhook
    patches = append(patches, map[string]interface{}{
        "op":    "add",
        "path":  "/metadata/labels/webhook-version",
        "value": "v1.0",
    })
    
    patchBytes, _ := json.Marshal(patches)
    patchType := admissionv1.PatchTypeJSONPatch
    
    response := &admissionv1.AdmissionReview{
        TypeMeta: admissionReview.TypeMeta,
        Response: &admissionv1.AdmissionResponse{
            UID:       admissionReview.Request.UID,
            Allowed:   true,
            Patch:     patchBytes,
            PatchType: &patchType,
        },
    }
    
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(response)
}

func main() {
    http.HandleFunc("/mutate", mutatePods)
    http.HandleFunc("/validate", validatePods)
    http.HandleFunc("/healthz", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprint(w, "ok")
    })
    http.ListenAndServeTLS(":8443", "/certs/tls.crt", "/certs/tls.key", nil)
}
```

### Enregistrement du Webhook

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: MutatingWebhookConfiguration
metadata:
  name: sidecar-injector
  annotations:
    # cert-manager injecte automatiquement le CA bundle
    cert-manager.io/inject-ca-from: myplatform-system/webhook-cert
webhooks:
  - name: inject-sidecar.myplatform.io
    admissionReviewVersions: [v1]
    sideEffects: None             # None | NoneOnDryRun | Some | Unknown
    
    clientConfig:
      service:
        name: webhook-service
        namespace: myplatform-system
        path: /mutate
      # caBundle injecté par cert-manager
    
    rules:
      - apiGroups: [""]
        apiVersions: [v1]
        operations: [CREATE, UPDATE]
        resources: [pods]
        scope: Namespaced
    
    # N'appliquer que si l'annotation est présente
    objectSelector:
      matchExpressions:
        - key: inject-logging
          operator: Exists
    
    # Ignorer les namespaces systèmes
    namespaceSelector:
      matchExpressions:
        - key: kubernetes.io/metadata.name
          operator: NotIn
          values: [kube-system, kube-public, argocd]
    
    failurePolicy: Fail           # Fail | Ignore
    timeoutSeconds: 5
    reinvocationPolicy: IfNeeded  # Never | IfNeeded

---
# Certificate pour le TLS du webhook
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: webhook-cert
  namespace: myplatform-system
spec:
  secretName: webhook-tls
  dnsNames:
    - webhook-service.myplatform-system.svc
    - webhook-service.myplatform-system.svc.cluster.local
  issuerRef:
    name: cluster-issuer
    kind: ClusterIssuer
```

### ValidatingWebhook - Vérification de conformité

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: policy-validator
webhooks:
  - name: validate-database.myplatform.io
    admissionReviewVersions: [v1]
    sideEffects: None
    clientConfig:
      service:
        name: webhook-service
        namespace: myplatform-system
        path: /validate/databases
    rules:
      - apiGroups: [myplatform.io]
        apiVersions: [v1beta1]
        operations: [CREATE, UPDATE]
        resources: [databases]
    failurePolicy: Fail
    timeoutSeconds: 10
```

---

## 9.3 Operator Pattern - Théorie

### Niveaux de maturité d'un Opérateur

```
Level 1 : Basic Install
          └── Installation et configuration basique

Level 2 : Seamless Upgrades
          └── Mises à jour sans interruption

Level 3 : Full Lifecycle
          └── Backup, restore, scaling, tuning

Level 4 : Deep Insights
          └── Métriques, alertes, analyse de logs

Level 5 : Auto Pilot
          └── Auto-tuning, auto-scaling, auto-healing
```

### Controller avec controller-runtime (Go)

```go
// controllers/database_controller.go
package controllers

import (
    "context"
    "fmt"
    
    appsv1 "k8s.io/api/apps/v1"
    corev1 "k8s.io/api/core/v1"
    "k8s.io/apimachinery/pkg/api/errors"
    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
    ctrl "sigs.k8s.io/controller-runtime"
    "sigs.k8s.io/controller-runtime/pkg/client"
    "sigs.k8s.io/controller-runtime/pkg/controller/controllerutil"
    
    myplatformv1beta1 "github.com/myorg/myplatform/api/v1beta1"
)

const databaseFinalizer = "databases.myplatform.io/finalizer"

type DatabaseReconciler struct {
    client.Client
    Scheme *runtime.Scheme
}

// +kubebuilder:rbac:groups=myplatform.io,resources=databases,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups=myplatform.io,resources=databases/status,verbs=get;update;patch
// +kubebuilder:rbac:groups=apps,resources=statefulsets,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups=core,resources=services,verbs=get;list;watch;create;update;patch;delete

func (r *DatabaseReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    log := ctrl.LoggerFrom(ctx)
    
    // Récupérer la ressource
    db := &myplatformv1beta1.Database{}
    if err := r.Get(ctx, req.NamespacedName, db); err != nil {
        if errors.IsNotFound(err) {
            return ctrl.Result{}, nil  // Déjà supprimé
        }
        return ctrl.Result{}, err
    }
    
    // Gérer la suppression (finalizer pattern)
    if !db.DeletionTimestamp.IsZero() {
        return r.handleDeletion(ctx, db)
    }
    
    // Ajouter le finalizer
    if !controllerutil.ContainsFinalizer(db, databaseFinalizer) {
        controllerutil.AddFinalizer(db, databaseFinalizer)
        if err := r.Update(ctx, db); err != nil {
            return ctrl.Result{}, err
        }
    }
    
    // Logique de réconciliation principale
    if err := r.reconcileStatefulSet(ctx, db); err != nil {
        log.Error(err, "Failed to reconcile StatefulSet")
        r.updateStatus(ctx, db, "Failed", err.Error())
        return ctrl.Result{}, err
    }
    
    if err := r.reconcileService(ctx, db); err != nil {
        return ctrl.Result{}, err
    }
    
    // Mettre à jour le status
    r.updateStatus(ctx, db, "Running", "")
    
    // Re-checker dans 5 minutes
    return ctrl.Result{RequeueAfter: 5 * time.Minute}, nil
}

func (r *DatabaseReconciler) reconcileStatefulSet(ctx context.Context, db *myplatformv1beta1.Database) error {
    desired := r.buildStatefulSet(db)
    
    // Set owner reference pour garbage collection
    if err := controllerutil.SetControllerReference(db, desired, r.Scheme); err != nil {
        return err
    }
    
    existing := &appsv1.StatefulSet{}
    err := r.Get(ctx, client.ObjectKeyFromObject(desired), existing)
    
    if errors.IsNotFound(err) {
        return r.Create(ctx, desired)
    }
    if err != nil {
        return err
    }
    
    // Merge et mettre à jour si nécessaire
    existing.Spec.Replicas = desired.Spec.Replicas
    existing.Spec.Template = desired.Spec.Template
    return r.Update(ctx, existing)
}

func (r *DatabaseReconciler) handleDeletion(ctx context.Context, db *myplatformv1beta1.Database) (ctrl.Result, error) {
    if controllerutil.ContainsFinalizer(db, databaseFinalizer) {
        // Nettoyer les ressources externes (ex: snapshots cloud)
        if err := r.cleanupExternalResources(ctx, db); err != nil {
            return ctrl.Result{}, err
        }
        
        controllerutil.RemoveFinalizer(db, databaseFinalizer)
        if err := r.Update(ctx, db); err != nil {
            return ctrl.Result{}, err
        }
    }
    return ctrl.Result{}, nil
}

func (r *DatabaseReconciler) SetupWithManager(mgr ctrl.Manager) error {
    return ctrl.NewControllerManagedBy(mgr).
        For(&myplatformv1beta1.Database{}).
        Owns(&appsv1.StatefulSet{}).    // Watch les StatefulSets owned
        Owns(&corev1.Service{}).
        // Watch des ressources non-owned
        Watches(
            &corev1.ConfigMap{},
            handler.EnqueueRequestsFromMapFunc(r.findDatabasesForConfigMap),
        ).
        WithOptions(controller.Options{
            MaxConcurrentReconciles: 5,   // Parallélisme
        }).
        Complete(r)
}
```

---

## 9.4 Operator SDK & Kubebuilder

```bash
# Créer un opérateur avec Kubebuilder
kubebuilder init --domain myplatform.io --repo github.com/myorg/myplatform
kubebuilder create api --group myplatform --version v1beta1 --kind Database

# Générer les manifests
make manifests    # CRD, RBAC, Webhook configs
make generate     # DeepCopy, ClientSets

# Tests
make test         # Unit tests avec envtest
make test-e2e     # E2E tests contre un vrai cluster

# Build et déploiement
make docker-build IMG=registry.internal.com/myplatform-operator:v0.1.0
make docker-push IMG=registry.internal.com/myplatform-operator:v0.1.0
make deploy IMG=registry.internal.com/myplatform-operator:v0.1.0

# Ou via OLM (Operator Lifecycle Manager)
make bundle
make bundle-build BUNDLE_IMG=registry.internal.com/myplatform-bundle:v0.1.0
operator-sdk run bundle registry.internal.com/myplatform-bundle:v0.1.0
```

### Controller avec Python (kopf)

```python
# operator.py - Opérateur Python avec kopf
import kopf
import kubernetes
import logging

@kopf.on.create('myplatform.io', 'v1beta1', 'databases')
async def create_database(spec, name, namespace, logger, **kwargs):
    """Crée les ressources Kubernetes pour la base de données."""
    
    engine = spec.get('engine', 'postgresql')
    version = spec.get('version', '16')
    replicas = spec.get('replicas', 1)
    storage_size = spec['storage']['size']
    
    # Créer le StatefulSet
    apps_v1 = kubernetes.client.AppsV1Api()
    
    statefulset = {
        'apiVersion': 'apps/v1',
        'kind': 'StatefulSet',
        'metadata': {
            'name': f'{name}-{engine}',
            'namespace': namespace,
            'labels': {'app': name, 'managed-by': 'myplatform-operator'},
        },
        'spec': {
            'serviceName': f'{name}-headless',
            'replicas': replicas,
            'selector': {'matchLabels': {'app': name}},
            'template': {
                'metadata': {'labels': {'app': name}},
                'spec': {
                    'containers': [{
                        'name': engine,
                        'image': f'{engine}:{version}',
                        'resources': {
                            'requests': {'cpu': '500m', 'memory': '1Gi'},
                            'limits': {'cpu': '2', 'memory': '4Gi'},
                        },
                    }]
                }
            },
            'volumeClaimTemplates': [{
                'metadata': {'name': 'data'},
                'spec': {
                    'accessModes': ['ReadWriteOnce'],
                    'resources': {'requests': {'storage': storage_size}},
                }
            }]
        }
    }
    
    kopf.adopt(statefulset)   # Ajouter l'owner reference
    
    try:
        apps_v1.create_namespaced_stateful_set(namespace, statefulset)
        logger.info(f"StatefulSet {name} created successfully")
    except kubernetes.client.ApiException as e:
        if e.status == 409:
            logger.info("StatefulSet already exists")
        else:
            raise kopf.PermanentError(f"Failed to create StatefulSet: {e}")
    
    return {'phase': 'Creating', 'engine': engine, 'version': version}


@kopf.on.update('myplatform.io', 'v1beta1', 'databases')
async def update_database(spec, name, namespace, old, new, diff, logger, **kwargs):
    """Gère les mises à jour de la base de données."""
    for operation, field_path, old_value, new_value in diff:
        if field_path == ('spec', 'replicas'):
            logger.info(f"Scaling from {old_value} to {new_value}")
            apps_v1 = kubernetes.client.AppsV1Api()
            apps_v1.patch_namespaced_stateful_set_scale(
                f'{name}-postgresql', namespace,
                {'spec': {'replicas': new_value}}
            )


@kopf.on.delete('myplatform.io', 'v1beta1', 'databases')
async def delete_database(spec, name, namespace, logger, **kwargs):
    """Nettoyage avant suppression."""
    logger.info(f"Database {name} is being deleted, taking final backup...")
    # Logique de backup...
    logger.info("Final backup completed")


@kopf.timer('myplatform.io', 'v1beta1', 'databases', interval=300)
async def health_check(spec, name, namespace, status, logger, **kwargs):
    """Vérification périodique de la santé de la base."""
    # Implémenter les health checks
    pass
```

```bash
# Lancer l'opérateur Python
pip install kopf kubernetes
kopf run operator.py --namespace=production -A

# Ou en container
docker build -t myplatform-operator-python:latest .
kubectl apply -f deploy/operator-deployment.yaml
```

---

## 9.5 Opérateurs populaires à connaître

| Opérateur | Ce qu'il gère | Maturité |
|-----------|--------------|----------|
| **cert-manager** | Certificats TLS automatiques | ⭐⭐⭐⭐⭐ |
| **External Secrets** | Synchronisation de secrets | ⭐⭐⭐⭐⭐ |
| **Prometheus Operator** | Stack monitoring | ⭐⭐⭐⭐⭐ |
| **Rook-Ceph** | Stockage distribué | ⭐⭐⭐⭐ |
| **Zalando Postgres** | PostgreSQL HA | ⭐⭐⭐⭐ |
| **Strimzi** | Apache Kafka | ⭐⭐⭐⭐ |
| **Argo Rollouts** | Progressive delivery | ⭐⭐⭐⭐ |
| **Velero** | Backup cluster | ⭐⭐⭐⭐ |
| **Crossplane** | IaC depuis K8s | ⭐⭐⭐ |

---

## 9.6 CEL - Common Expression Language

```yaml
# Validation CEL dans les CRDs (k8s 1.25+)
x-kubernetes-validations:
  - rule: "self.spec.replicas <= self.spec.maxReplicas"
    message: "replicas must not exceed maxReplicas"
  
  - rule: "self.spec.backup.enabled ? self.spec.backup.schedule != '' : true"
    message: "backup schedule required when backup is enabled"
  
  - rule: "oldSelf.spec.engine == self.spec.engine"
    message: "engine is immutable after creation"
    fieldPath: spec.engine

---
# ValidatingAdmissionPolicy (k8s 1.26+ stable en 1.30)
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: require-resources
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["apps"]
        apiVersions: ["v1"]
        operations: [CREATE, UPDATE]
        resources: [deployments]
  validations:
    - expression: "object.spec.template.spec.containers.all(c, has(c.resources) && has(c.resources.requests))"
      message: "All containers must define resource requests"
    - expression: "object.spec.template.spec.containers.all(c, has(c.resources) && has(c.resources.limits))"
      message: "All containers must define resource limits"
    - expression: >
        object.spec.template.spec.containers.all(c,
          !has(c.securityContext) ||
          !has(c.securityContext.privileged) ||
          c.securityContext.privileged == false
        )
      message: "Privileged containers are not allowed"

---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: require-resources-binding
spec:
  policyName: require-resources
  validationActions: [Deny, Audit]
  matchResources:
    namespaceSelector:
      matchLabels:
        environment: production
```

---

## 9.7 Lab - Créer un opérateur simple

```bash
# Lab 1 : CRD + RBAC minimal
kubectl apply -f - <<'EOF'
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: applications.demo.io
spec:
  group: demo.io
  names:
    kind: Application
    plural: applications
    singular: application
    shortNames: [app]
  scope: Namespaced
  versions:
    - name: v1
      served: true
      storage: true
      additionalPrinterColumns:
        - name: Image
          type: string
          jsonPath: .spec.image
        - name: Replicas
          type: integer
          jsonPath: .spec.replicas
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: [image]
              properties:
                image:
                  type: string
                replicas:
                  type: integer
                  minimum: 1
                  default: 1
EOF

# Créer une ressource custom
kubectl apply -f - <<EOF
apiVersion: demo.io/v1
kind: Application
metadata:
  name: my-app
  namespace: default
spec:
  image: nginx:latest
  replicas: 3
EOF

kubectl get applications
kubectl describe application my-app

# Lab 2 : Opérateur kopf minimaliste
cat > simple_operator.py << 'EOF'
import kopf
import kubernetes

@kopf.on.create('demo.io', 'v1', 'applications')
def create_fn(spec, name, namespace, **kwargs):
    apps_v1 = kubernetes.client.AppsV1Api()
    deployment = {
        'apiVersion': 'apps/v1',
        'kind': 'Deployment',
        'metadata': {'name': name, 'namespace': namespace},
        'spec': {
            'replicas': spec.get('replicas', 1),
            'selector': {'matchLabels': {'app': name}},
            'template': {
                'metadata': {'labels': {'app': name}},
                'spec': {'containers': [{'name': 'app', 'image': spec['image']}]}
            }
        }
    }
    kopf.adopt(deployment)
    apps_v1.create_namespaced_deployment(namespace, deployment)
    return {'state': 'created'}
EOF

pip install kopf kubernetes
kopf run simple_operator.py --dev  # Mode dev : pas besoin de déployer

# Lab 3 : ValidatingAdmissionPolicy sans webhook
kubectl apply -f validating-policy.yaml
kubectl create deployment test --image=nginx  # Sans resources → doit échouer
```

---

## 📝 Résumé du module

| Concept | Rôle | Implémentation |
|---------|------|----------------|
| **CRD** | Étendre l'API Kubernetes | OpenAPI v3 Schema + CEL |
| **MutatingWebhook** | Modifier les objets à l'admission | Go/Python HTTPS server |
| **ValidatingWebhook** | Valider sans modifier | Go/Python HTTPS server |
| **ValidatingAdmissionPolicy** | Politiques CEL natives (sans webhook) | k8s 1.26+ |
| **Operator Pattern** | Automatiser les opérations complexes | controller-runtime, kopf |
| **Kubebuilder** | Framework opérateur Go | Scaffolding + envtest |
| **Finalizers** | Garantir le nettoyage des ressources | Pattern obligatoire |

---

*[← Module 08](./08-gitops-cicd.md) | [Module 10 : Production & Troubleshooting →](./10-production-troubleshooting.md)*
