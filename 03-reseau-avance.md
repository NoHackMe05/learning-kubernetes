# Module 03 — Réseau Avancé

> 🎯 **Objectif** : Comprendre en profondeur le modèle réseau Kubernetes, les CNI plugins, les NetworkPolicies et la Gateway API.

---

## 3.1 Le modèle réseau Kubernetes

### Règles fondamentales

1. **Tout Pod peut communiquer avec tout autre Pod** sans NAT (même sur des nœuds différents)
2. **Les nœuds peuvent communiquer avec tous les Pods** sans NAT
3. **L'IP vue par un Pod est son IP réelle** (pas de masquerading interne)

### Espaces d'adressage

```
Cluster CIDR    : 10.244.0.0/16   (Pod IPs — géré par CNI)
Service CIDR    : 10.96.0.0/12    (ClusterIPs — géré par kube-proxy/Cilium)
Node network    : 192.168.1.0/24  (IPs physiques des nœuds)
```

### Namespaces Linux utilisés

```bash
# Un Pod = un Network Namespace partagé entre tous ses containers
# Inspecter le namespace réseau d'un Pod
POD=$(kubectl get pod nginx -o jsonpath='{.metadata.uid}')
# Sur le nœud :
ip netns list
ip netns exec <ns> ip addr
ip netns exec <ns> ss -tlnp
```

---

## 3.2 CNI — Container Network Interface

### Comparaison des CNI plugins

| CNI | NetworkPolicy | eBPF | Performance | Cas d'usage |
|-----|--------------|------|-------------|-------------|
| **Cilium** | ✅ L3-L7 | ✅ | ⭐⭐⭐⭐⭐ | Production, sécurité avancée |
| **Calico** | ✅ L3-L4 | Optionnel | ⭐⭐⭐⭐ | On-prem, BGP natif |
| **Weave** | ✅ L3-L4 | ❌ | ⭐⭐⭐ | Simplicité |
| **Flannel** | ❌ | ❌ | ⭐⭐⭐ | Dev/test uniquement |
| **Antrea** | ✅ L3-L7 | ✅ | ⭐⭐⭐⭐ | vSphere, VMware |

### Installation Cilium (recommandée)

```bash
# Installation avec Helm
helm repo add cilium https://helm.cilium.io/
helm install cilium cilium/cilium \
  --namespace kube-system \
  --set kubeProxyReplacement=true \
  --set hubble.relay.enabled=true \
  --set hubble.ui.enabled=true \
  --set prometheus.enabled=true \
  --set operator.prometheus.enabled=true \
  --set bpf.masquerade=true \
  --set ipv6.enabled=false

# Vérification
cilium status
cilium connectivity test

# Hubble pour l'observabilité réseau
hubble observe --follow
hubble observe --namespace default --last 100
```

### 🔬 Fonctionnement d'un appel réseau inter-Pod

```
Pod A (10.244.1.5) → Pod B (10.244.2.8)

1. Pod A envoie un paquet vers 10.244.2.8
2. Le paquet sort du network namespace du Pod via veth pair
3. eBPF hook sur le veth → lookup de la routing table
4. Encapsulation VXLAN ou routage direct selon la config CNI
5. Paquet arrive sur le nœud de Pod B
6. Décapsulation et forwarding vers le network namespace de Pod B
7. Pod B reçoit le paquet avec l'IP source réelle de Pod A
```

---

## 3.3 Services — Deep Dive

### Types de Services et leur fonctionnement

```yaml
# ClusterIP — IP virtuelle interne uniquement
apiVersion: v1
kind: Service
metadata:
  name: api-internal
spec:
  type: ClusterIP
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 8080
      protocol: TCP

---
# NodePort — exposition sur tous les nœuds
apiVersion: v1
kind: Service
metadata:
  name: api-nodeport
spec:
  type: NodePort
  selector:
    app: api
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080    # 30000-32767, si omis → alloué automatiquement

---
# LoadBalancer — intégration cloud provider
apiVersion: v1
kind: Service
metadata:
  name: api-lb
  annotations:
    # AWS NLB
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"
    # GCP
    cloud.google.com/load-balancer-type: "Internal"
spec:
  type: LoadBalancer
  loadBalancerSourceRanges:
    - "10.0.0.0/8"
  selector:
    app: api
  ports:
    - port: 443
      targetPort: 8443

---
# ExternalName — alias DNS vers service externe
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: prod-postgres.rds.amazonaws.com
```

### EndpointSlices — La mécanique interne

```bash
# Les Services utilisent EndpointSlices (depuis k8s 1.21)
kubectl get endpointslices -l kubernetes.io/service-name=api-internal

# Voir les endpoints d'un service
kubectl get endpoints api-internal
kubectl get endpointslices

# Tracer les connexions
kubectl exec -it debug-pod -- curl -v http://api-internal/health
```

### Session Affinity

```yaml
spec:
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 3600    # 1 heure de session sticky
```

### Service sans sélecteur (Endpoints manuels)

```yaml
# Utile pour des services externes avec IP fixe
apiVersion: v1
kind: Service
metadata:
  name: legacy-db
spec:
  ports:
    - port: 5432
---
apiVersion: v1
kind: Endpoints
metadata:
  name: legacy-db
subsets:
  - addresses:
      - ip: 10.0.1.50
      - ip: 10.0.1.51
    ports:
      - port: 5432
```

---

## 3.4 NetworkPolicy — Microsegmentation

### Modèle de sécurité

> Par défaut, **tout le trafic est autorisé** entre tous les Pods. Les NetworkPolicy passent à un modèle **deny-by-default** pour les Pods sélectionnés.

### NetworkPolicy complète de référence

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-network-policy
  namespace: production
spec:
  # Sélectionner les Pods cibles de cette policy
  podSelector:
    matchLabels:
      app: api
  
  # Contrôler le trafic entrant ET sortant
  policyTypes:
    - Ingress
    - Egress
  
  ingress:
    # Autoriser depuis le frontend (même namespace)
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
    
    # Autoriser depuis le namespace monitoring
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring
          podSelector:
            matchLabels:
              app: prometheus
      ports:
        - protocol: TCP
          port: 9090
    
    # Autoriser depuis une IP externe spécifique
    - from:
        - ipBlock:
            cidr: 10.0.0.0/8
            except:
              - 10.0.1.0/24
  
  egress:
    # Autoriser vers la base de données
    - to:
        - podSelector:
            matchLabels:
              app: postgresql
      ports:
        - protocol: TCP
          port: 5432
    
    # Autoriser DNS (obligatoire !)
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
    
    # Autoriser vers Internet (HTTPS uniquement)
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - 10.0.0.0/8
              - 172.16.0.0/12
              - 192.168.0.0/16
      ports:
        - protocol: TCP
          port: 443
```

### Pattern Default Deny

```yaml
# Appliquer à tout un namespace : deny all ingress + egress
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}   # Sélectionne TOUS les pods du namespace
  policyTypes:
    - Ingress
    - Egress
```

### Cilium NetworkPolicy L7 (HTTP/gRPC)

```yaml
# Cilium uniquement — filtrage au niveau applicatif
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: api-l7-policy
spec:
  endpointSelector:
    matchLabels:
      app: api
  ingress:
    - fromEndpoints:
        - matchLabels:
            app: frontend
      toPorts:
        - ports:
            - port: "8080"
              protocol: TCP
          rules:
            http:
              - method: "GET"
                path: "/api/v1/.*"
              - method: "POST"
                path: "/api/v1/orders"
                headers:
                  - "Content-Type: application/json"
```

---

## 3.5 Ingress — HTTP Routing

### Ingress NGINX avancé

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  namespace: production
  annotations:
    kubernetes.io/ingress.class: nginx
    
    # Rate limiting
    nginx.ingress.kubernetes.io/limit-rps: "10"
    nginx.ingress.kubernetes.io/limit-connections: "5"
    
    # Authentification Basic
    nginx.ingress.kubernetes.io/auth-type: basic
    nginx.ingress.kubernetes.io/auth-secret: basic-auth
    
    # CORS
    nginx.ingress.kubernetes.io/enable-cors: "true"
    nginx.ingress.kubernetes.io/cors-allow-origin: "https://myapp.com"
    
    # Timeouts
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "10"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "120"
    
    # TLS redirect
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
    
    # Affinity de session
    nginx.ingress.kubernetes.io/affinity: cookie
    nginx.ingress.kubernetes.io/session-cookie-name: INGRESSCOOKIE
    nginx.ingress.kubernetes.io/session-cookie-expires: "172800"
    
    # Snippet custom Nginx
    nginx.ingress.kubernetes.io/configuration-snippet: |
      add_header X-Frame-Options SAMEORIGIN;
      add_header X-Content-Type-Options nosniff;

spec:
  tls:
    - hosts:
        - api.example.com
      secretName: api-tls-secret
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /api/v1
            pathType: Prefix
            backend:
              service:
                name: api-service
                port:
                  number: 80
          - path: /api/v2
            pathType: Prefix
            backend:
              service:
                name: api-v2-service
                port:
                  number: 80
```

### cert-manager pour TLS automatique

```yaml
# ClusterIssuer Let's Encrypt
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: devops@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
      - http01:
          ingress:
            class: nginx
      # DNS-01 pour wildcard
      - dns01:
          route53:
            region: eu-west-1
            hostedZoneID: Z2FDTNDATAQYW2

---
# Certificate automatique via Ingress annotation
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
```

---

## 3.6 Gateway API — Le successeur d'Ingress

### Architecture Gateway API

```
GatewayClass (Infrastructure admin)
    └── Gateway (Cluster operator)
            ├── HTTPRoute (App developer)
            ├── GRPCRoute (App developer)
            └── TCPRoute  (App developer)
```

```yaml
# GatewayClass — défini par l'équipe infra
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: nginx-gateway
spec:
  controllerName: gateway.nginx.org/nginx-gateway-controller

---
# Gateway — point d'entrée
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: prod-gateway
  namespace: infra
spec:
  gatewayClassName: nginx-gateway
  listeners:
    - name: https
      port: 443
      protocol: HTTPS
      tls:
        certificateRefs:
          - name: wildcard-tls
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              gateway-access: "true"

---
# HTTPRoute — défini par les équipes applicatives
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: api-route
  namespace: production
spec:
  parentRefs:
    - name: prod-gateway
      namespace: infra
  hostnames:
    - "api.example.com"
  rules:
    # Routing par header (A/B testing)
    - matches:
        - headers:
            - name: X-Version
              value: v2
      backendRefs:
        - name: api-v2
          port: 80
          weight: 100
    
    # Canary deployment (10% vers v2)
    - backendRefs:
        - name: api-v1
          port: 80
          weight: 90
        - name: api-v2
          port: 80
          weight: 10
    
    # Traffic mirroring
    - matches:
        - path:
            type: PathPrefix
            value: /api
      filters:
        - type: RequestMirror
          requestMirror:
            backendRef:
              name: api-shadow
              port: 80
      backendRefs:
        - name: api-v1
          port: 80
```

---

## 3.7 Service Mesh — Istio

### Architecture Istio

```
┌─────────────────────────────────────────────┐
│                  Istiod                      │
│  ┌──────────┐ ┌──────────┐ ┌─────────────┐  │
│  │  Pilot   │ │  Citadel │ │   Galley    │  │
│  │(xDS/Envoy│ │  (mTLS)  │ │ (Config)   │  │
│  │ config)  │ │          │ │             │  │
│  └──────────┘ └──────────┘ └─────────────┘  │
└─────────────────────────────────────────────┘
              │ xDS protocol
    ┌─────────┴──────────┐
    ▼                    ▼
┌──────────┐        ┌──────────┐
│ Pod A    │        │ Pod B    │
│ ┌──────┐ │        │ ┌──────┐ │
│ │Envoy │ │◄──────►│ │Envoy │ │
│ │proxy │ │  mTLS  │ │proxy │ │
│ └──────┘ │        │ └──────┘ │
│  app     │        │  app     │
└──────────┘        └──────────┘
```

### VirtualService et DestinationRule

```yaml
# Définir les sous-ensembles (subsets) par version
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: api-dr
spec:
  host: api-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 50
        maxRetries: 3
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2

---
# Traffic shifting progressif
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: api-vs
spec:
  hosts:
    - api-service
  http:
    - match:
        - headers:
            cookie:
              regex: "^(.*?;)?(user=beta)(;.*)?$"
      route:
        - destination:
            host: api-service
            subset: v2
    - route:
        - destination:
            host: api-service
            subset: v1
          weight: 95
        - destination:
            host: api-service
            subset: v2
          weight: 5
      retries:
        attempts: 3
        perTryTimeout: 2s
        retryOn: 5xx,reset,connect-failure
      timeout: 10s
      fault:
        delay:
          percentage:
            value: 0.1
          fixedDelay: 5s
```

---

## 3.8 DNS — CoreDNS avancé

```yaml
# ConfigMap CoreDNS avec plugins avancés
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns
  namespace: kube-system
data:
  Corefile: |
    .:53 {
        errors
        health {
          lameduck 5s
        }
        ready
        kubernetes cluster.local in-addr.arpa ip6.arpa {
          pods insecure
          fallthrough in-addr.arpa ip6.arpa
          ttl 30
        }
        prometheus :9153
        
        # Forward vers résolveurs externes
        forward . 8.8.8.8 8.8.4.4 {
          max_concurrent 1000
        }
        
        # Cache DNS agressif
        cache 300 {
          success 9984 300
          denial 9984 5
        }
        
        # Rewrite de domaine
        rewrite name legacy.internal.com new-service.production.svc.cluster.local
        
        loop
        reload
        loadbalance
    }
    
    # Zone custom pour services externes
    consul.local:53 {
        errors
        cache 30
        forward . 10.0.0.53
    }
```

```bash
# Déboguer le DNS
kubectl run dns-debug --image=busybox:1.36 --rm -it \
  -- nslookup kubernetes.default.svc.cluster.local

# Voir les requêtes DNS (avec CoreDNS log plugin activé)
kubectl logs -n kube-system -l k8s-app=kube-dns -f | grep "QUERY"

# Formats DNS internes
# <service>.<namespace>.svc.cluster.local
# <pod-ip-dashes>.<namespace>.pod.cluster.local
# <statefulset-pod>.<headless-svc>.<namespace>.svc.cluster.local
```

---

## 3.9 Lab — Réseau avancé

```bash
# Lab 1 : Tracer le flux réseau complet avec Hubble (Cilium)
hubble observe --follow --namespace default
kubectl exec test-pod -- curl http://api-service/health

# Lab 2 : NetworkPolicy - isolation complète d'un namespace
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all
  namespace: isolated
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
EOF

# Tester l'isolation
kubectl run -n isolated test --image=busybox --rm -it \
  -- wget -qO- --timeout=2 http://api-service.default.svc.cluster.local || echo "BLOCKED"

# Lab 3 : Gateway API avec canary routing
# Observer le traffic split avec hey (HTTP load generator)
hey -n 1000 -c 10 http://api.example.com/ | tail -5

# Lab 4 : Diagnostique réseau
kubectl debug node/<node-name> -it --image=nicolaka/netshoot
# Dans le container :
nsenter -t 1 -n -- ss -tlnp
nsenter -t 1 -n -- iptables -L -n -v | grep <service-ip>
```

---

## 📝 Résumé du module

| Concept | Rôle | Outil |
|---------|------|-------|
| **CNI** | Connectivité Pod-to-Pod | Cilium (recommandé), Calico |
| **Service ClusterIP** | VIP interne + load balancing | kube-proxy / eBPF |
| **NetworkPolicy** | Microsegmentation L3/L4 | CNI natif ou Cilium L7 |
| **Ingress** | HTTP routing + TLS | NGINX, Traefik |
| **Gateway API** | Ingress v2, multi-tenant | NGINX GW, Istio, Envoy GW |
| **Service Mesh** | mTLS, observabilité, traffic mgmt | Istio, Linkerd |
| **CoreDNS** | Résolution DNS interne | Plugin cache, rewrite |

---

*[← Module 02](./02-workloads-avances.md) | [Module 04 : Stockage avancé →](./04-stockage-avance.md)*
