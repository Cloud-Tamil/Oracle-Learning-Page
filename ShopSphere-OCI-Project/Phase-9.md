# Phase 9 (Manual) – Deploy ShopSphere to OKE & OCI Native Ingress

Take ShopSphere from "runs on my laptop with Docker Compose" to "runs on the private OKE cluster", packaged with **Helm**, exposed through an **OCI load balancer with TLS**, protected by **Pod Security, quotas and network policies**, and scaled by **HPAs**.

Everything is done **by hand**: you create each file, run each command, and check each result yourself.

> **Builds on Phases 1 to 8.**
> - Cluster `shopsphere-oke-cluster` (Enhanced, private API endpoint) with node pools labelled `shopsphere/pool=app` (Phase 5). `kubectl` and `helm` reach it through your **Bastion tunnel** and `~/.kube/shopsphere-tunnel.config`.
> - Seven images with immutable tags (`v0.1.0`, plus a `git-` tag) in OCIR (Phases 6 and 8). Services listen on **8000**; the frontend (nginx) on **8080**.
> - MySQL HeatWave with per-service schemas and users (Phase 7). Secrets use the keys `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`.
> - Network (Phase 3): LB subnet `10.0.1.0/24`, worker subnet `10.0.2.0/24`, DB subnet `10.0.4.0/24`, NSGs `shopsphere-lb-nsg` and `shopsphere-oke-worker-nsg`.
> - Storage class `shopsphere-block` (Phase 7, section 14.4). Workload identity policy pattern (Phase 4, section 11).
> - Manifests live in the infrastructure repository `~/shopsphere-oci/kubernetes/`.

> **How to use this guide:** Work top to bottom, tick each ✅ **Verify**, and commit manifests to Git as you go. **Never** commit secrets, keys or tokens.

---

## Table of Contents

1. [Objective and Design](#1-objective-and-design)
2. [Pre-flight Checks](#2-pre-flight-checks)
3. [Helm, Namespaces and Pod Security](#3-helm-namespaces-and-pod-security)
4. [Create the Secrets](#4-create-the-secrets)
5. [Platform Chart: Quota, Limits, Network Policies](#5-platform-chart-quota-limits-network-policies)
6. [RabbitMQ Chart](#6-rabbitmq-chart)
7. [The Reusable Service Chart](#7-the-reusable-service-chart)
8. [Values Files for the Seven Releases](#8-values-files-for-the-seven-releases)
9. [Deploy with Helm](#9-deploy-with-helm)
10. [Validate Inside the Cluster](#10-validate-inside-the-cluster)
11. [Autoscaling and Measured Resources](#11-autoscaling-and-measured-resources)
12. [Ingress with the OCI Native Ingress Controller](#12-ingress-with-the-oci-native-ingress-controller)
13. [End-to-End Test Through the Load Balancer](#13-end-to-end-test-through-the-load-balancer)
14. [Network Policies: Verify, then Enforce](#14-network-policies-verify-then-enforce)
15. [Day-2 Operations: Upgrade, Rollback, Zero Downtime](#15-day-2-operations-upgrade-rollback-zero-downtime)
16. [Validation Checklist](#16-validation-checklist)
17. [Troubleshooting](#17-troubleshooting)
18. [Pitfalls and Hardening Checklist](#18-pitfalls-and-hardening-checklist)
19. [Clean Up and Next Steps](#19-clean-up-and-next-steps)

---

## 1. Objective and Design

### 1.1 What gets deployed

```text
Internet ─► OCI Load Balancer (shopsphere-lb-subnet, TLS on 443, NSG: shopsphere-lb-nsg)
              │   created and managed by the OCI Native Ingress Controller
              ▼   NodePort on the worker nodes (flannel overlay)
   /api/users ► user-service        /api/products ► product-service
   /api/cart ─► cart-service        /api/orders ──► order-service
   /api/payments ► payment-service  /api/notifications ► notification-service
   /          ► frontend (nginx)

order-service ─► product-service   (/internal)       payment-service ─► order-service (/internal)
order-service, notification-service ─► rabbitmq (StatefulSet + 50Gi PVC)
all services ─► MySQL HeatWave (10.0.4.0/24, TLS)
```

### 1.2 Helm layout (three charts, many releases)

| Chart | Releases | Purpose |
|---|---|---|
| `shopsphere-service` | 7 (`frontend` plus six services) | **One** reusable chart, one release per component. No seven near-identical charts to keep in sync |
| `rabbitmq` | 1 | Single-node RabbitMQ StatefulSet with a persistent volume |
| `shopsphere-platform` | 1 | Namespace guard rails: ResourceQuota, LimitRange, NetworkPolicies |

Per-component settings live in `values/<name>.yaml`. The **release name equals the service name** (`user-service`, `product-service`, …), so Kubernetes Service names match the hostnames the code already uses (`http://product-service:8000`, the nginx proxy blocks).

### 1.3 Corrections to common explanations

| Common statement | What this guide does instead, and why |
|---|---|
| "Install NGINX Ingress" | **ingress-nginx was retired in March 2026**: no more releases or security fixes. This guide uses the **OCI Native Ingress Controller**, an OKE cluster add-on that builds an OCI load balancer from `Ingress` objects |
| `nginx.ingress.kubernetes.io/rewrite-target: /` | It would strip `/api/products` to `/`, but the services serve `/api/...`. **No rewrite** is used |
| Frontend `Service` port 80 → target 80 | The frontend image listens on **8080**. Service port 80, target port 8080 |
| Per-service `LoadBalancer` or an in-cluster NGINX | One OCI load balancer fronts everything. With flannel networking the native controller requires **`NodePort`** services (VCN-native pod networking allows `ClusterIP`) |
| Readiness and liveness both on `/health` | Liveness = **`/health`** (process alive). Readiness = **`/ready`** (database reachable). A database outage removes pods from traffic but does **not** restart them |
| `runAsUser: 1000` | The Phase 8 images run as **UID 10001** (frontend: **101**) |
| `readOnlyRootFilesystem: true` with no writable paths | Used, with `emptyDir` volumes for `/tmp` (and nginx's cache) |
| Quota `pods=30` | The HPAs can scale seven services to 5 replicas each (35 pods) plus RabbitMQ. Quota is set to 60 |
| CPU limits on every pod | Only **memory limits** are set. CPU limits throttle latency-sensitive services, and requests already guide scheduling and HPA |
| `--create-namespace` on every deploy | The namespace is created **once**, with its Pod Security labels. Auto-creating it skips those labels |
| `curl … \| ./get_helm.sh` | Helm is already installed from a package (Phase 5). If you must use the script, download it, read it, then run it |
| "Use workload identity so pods pull images without a secret" | Workload identity is for **API calls from your app**. The kubelet still needs the **`ocir-secret`** to pull from a private OCIR repo (Phase 6) |
| Rate-limit via NGINX annotations | Not available with the native controller. Rate limiting is applied with an **OCI WAF policy** attached to the load balancer (section 12.10) |
| RabbitMQ from a Bitnami chart | Chart and image availability from that vendor changed recently. This guide uses a **small chart of its own** around the official image, mirrored into OCIR |
| `kubectl autoscale` | Imperative and not in Git. The HPA is part of the chart |
| `argocd` namespace now | Created when GitOps is introduced, not before |
| `curl -k` for testing | Use `--cacert` with your test CA and `--resolve` so TLS is actually verified |

---

## 2. Pre-flight Checks

| Check | How |
|---|---|
| Connected to **`shopsphere-bastion-vm`** via **PuTTY** (Phase 2 & 5) | Direct `kubectl` access to private OKE API (`10.0.3.x:6443`) — no tunnel needed! *(Or local tunnel kubeconfig if using OCI Managed Bastion)* |
| `kubectl` configured on `shopsphere-bastion-vm` | `kubectl config current-context` *(or `export KUBECONFIG=~/.kube/shopsphere-tunnel.config` if on laptop)* |
| Cluster reachable and nodes Ready | `kubectl get nodes -o wide` |
| At least 2 worker nodes in the app pool | `kubectl get nodes -L shopsphere/pool` |
| Pod networking type known | Flannel overlay (assumed here) or VCN-native, from your Phase 5 ADR |
| Images exist in OCIR | `docker buildx imagetools inspect <OCIR_HOST>/<NS>/shopsphere-user-service:v0.1.0` |
| `ocir-secret` exists in `shopsphere` | `kubectl -n shopsphere get secret ocir-secret` |
| Per-service DB secrets exist | `kubectl -n shopsphere get secret | grep -- -db` shows six |
| Phase 8 `V2` migrations are applied to HeatWave | Phase 8, section 4.8 |
| First admin user exists in HeatWave (optional) | Promote by hand from `shopsphere-bastion-vm` via `mysql` (Phase 8, section 14.7 step 2) |
| Budget alerts active | A load balancer and 50 GB volume add cost |
| Tools on `shopsphere-bastion-vm` | `kubectl`, `helm`, `openssl`, `jq`, `curl` |

```bash
# Run directly inside PuTTY on shopsphere-bastion-vm:
kubectl config current-context
kubectl cluster-info
kubectl get nodes -L shopsphere/pool,kubernetes.io/arch
helm version
```

Record these non-secret values in your notes file:

```bash
export OCIR_HOST="<region-key>.ocir.io"
export OCIR_NS="<tenancy-namespace>"
export SHOP_HOST="shop.example.test"      # your real domain later
```

✅ **Verify:** `kubectl get nodes` lists your workers (Ready), and you know whether the architecture is `amd64` or `arm64`.

---

## 3. Helm, Namespaces and Pod Security

### 3.1 Helm

```bash
helm version --short
```

Expect Helm 3 (v3.x). If it is missing, install it from your package manager (Phase 5, section 5), or download the official install script, **read it**, then run it.

### 3.2 Create the namespaces

`shopsphere` already exists if you created it in earlier phases.

```bash
kubectl get ns shopsphere || kubectl create namespace shopsphere
kubectl get ns monitoring || kubectl create namespace monitoring
kubectl get ns
```

> **Not yet:** the `argocd` namespace is created in the GitOps phase.

### 3.3 Label the namespaces

Pod Security Admission **warns and audits first**, then **enforces** after a clean deployment (section 9.5):

```bash
kubectl label namespace shopsphere \
  app.kubernetes.io/part-of=shopsphere \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted \
  --overwrite

kubectl label namespace monitoring \
  app.kubernetes.io/part-of=shopsphere-platform \
  --overwrite
```

> If Phase 5 or 7 already labelled `shopsphere`, `--overwrite` keeps this consistent.

### 3.4 Create the chart folders

```bash
cd ~/shopsphere-oci/kubernetes
mkdir -p helm-charts/shopsphere-service/templates \
         helm-charts/rabbitmq/templates \
         helm-charts/shopsphere-platform/templates \
         values ingress
ls
```

✅ **Verify:** Namespaces `shopsphere` and `monitoring` exist, and `shopsphere` shows the `warn` and `audit` labels (`kubectl get ns shopsphere --show-labels`).

---

## 4. Create the Secrets

Secrets are created **by hand**, never from files in Git. This section uses a temporary RAM-backed directory so values never reach your shell history, the process list or the disk.

### 4.1 Inventory

| Secret | Keys | Used by | Source |
|---|---|---|---|
| `ocir-secret` | docker config | all pods (image pull) | Phase 6 |
| `user-db`, `product-db`, `cart-db`, `order-db`, `payment-db`, `notification-db` | `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | each service | Phase 7, section 9 |
| `internal-auth` | `INTERNAL_TOKEN` | all six services | this section |
| `jwt-private` | `jwt_private.pem` | **user-service only** | this section |
| `jwt-public` | `jwt_public.pem` | all six services | this section |
| `rabbitmq-auth` | `RABBITMQ_DEFAULT_USER`, `RABBITMQ_DEFAULT_PASS` | rabbitmq | this section |
| `rabbitmq-client` | `RABBITMQ_URL` | order-service, notification-service | this section |
| `shopsphere-tls` | `tls.crt`, `tls.key`, `ca.crt` | load balancer | section 12.6 |

### 4.2 A scratch directory in memory

```bash
umask 077
SECDIR="$(mktemp -d -p /dev/shm shopsphere-sec.XXXXXX)"
echo "$SECDIR"
```

### 4.3 Internal token and RabbitMQ credentials

```bash
printf '%s' "$(openssl rand -hex 32)" > "$SECDIR/INTERNAL_TOKEN"
kubectl -n shopsphere create secret generic internal-auth \
  --from-file=INTERNAL_TOKEN="$SECDIR/INTERNAL_TOKEN"

RMQ_PASS="$(openssl rand -hex 24)"
printf '%s' "shopsphere"  > "$SECDIR/RABBITMQ_DEFAULT_USER"
printf '%s' "$RMQ_PASS"   > "$SECDIR/RABBITMQ_DEFAULT_PASS"
printf 'amqp://shopsphere:%s@rabbitmq:5672/' "$RMQ_PASS" > "$SECDIR/RABBITMQ_URL"
unset RMQ_PASS

kubectl -n shopsphere create secret generic rabbitmq-auth \
  --from-file=RABBITMQ_DEFAULT_USER="$SECDIR/RABBITMQ_DEFAULT_USER" \
  --from-file=RABBITMQ_DEFAULT_PASS="$SECDIR/RABBITMQ_DEFAULT_PASS"

kubectl -n shopsphere create secret generic rabbitmq-client \
  --from-file=RABBITMQ_URL="$SECDIR/RABBITMQ_URL"
```

> `openssl rand -hex` produces characters that need no URL-encoding in the AMQP URL.

### 4.4 Production JWT keys (new keys, not the Phase 8 dev keys)

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -out "$SECDIR/jwt_private.pem"
openssl rsa -pubout -in "$SECDIR/jwt_private.pem" -out "$SECDIR/jwt_public.pem"

kubectl -n shopsphere create secret generic jwt-private \
  --from-file=jwt_private.pem="$SECDIR/jwt_private.pem"
kubectl -n shopsphere create secret generic jwt-public \
  --from-file=jwt_public.pem="$SECDIR/jwt_public.pem"
```

**Before you delete the scratch directory:** store an **encrypted backup** of `jwt_private.pem` and the other values in your password manager. Rebuilding the user secret later with a different key would invalidate every issued token.

### 4.5 Remove the scratch files

```bash
shred -u "$SECDIR"/* 2>/dev/null
rm -rf "$SECDIR"
unset SECDIR
```

### 4.6 Check

```bash
kubectl -n shopsphere get secrets
kubectl -n shopsphere get secret user-db -o jsonpath='{.data}' | jq 'keys'
```

Expected keys for the DB secrets: `DB_HOST`, `DB_NAME`, `DB_PASSWORD`, `DB_PORT`, `DB_USER`.

> **Kubernetes secrets are base64, not encryption.** Restrict who may read them with RBAC (Phase 5, section 11.2). Encryption at rest with a Vault key and Vault-backed secrets are planned for the security phase.

✅ **Verify:** All secrets in the inventory exist except `shopsphere-tls`, and no key material remains in `/dev/shm`.

---

## 5. Platform Chart: Quota, Limits, Network Policies

### 5.1 `helm-charts/shopsphere-platform/Chart.yaml`

```yaml
apiVersion: v2
name: shopsphere-platform
description: Namespace guard rails for ShopSphere (quota, limits, network policies)
type: application
version: 0.1.0
appVersion: "0.1.0"
```

### 5.2 `helm-charts/shopsphere-platform/values.yaml`

```yaml
quota:
  requestsCpu: "6"
  requestsMemory: 8Gi
  limitsMemory: 16Gi
  pods: "60"
  persistentVolumeClaims: "5"
  requestsStorage: 200Gi

limitRange:
  defaultRequestCpu: 50m
  defaultRequestMemory: 64Mi
  defaultLimitMemory: 256Mi
  maxMemory: 2Gi

# Network policies are objects Kubernetes always accepts, but they only take effect when the
# cluster's CNI enforces them. Keep this false until section 14 proves enforcement.
networkPolicy:
  enabled: false
  dbCidr: 10.0.4.0/24                       # shopsphere-db-subnet
  dbPort: 3306
  externalSourceCidrs:                      # NodePort traffic arrives from the LB or a worker node
    - 10.0.1.0/24                           # shopsphere-lb-subnet
    - 10.0.2.0/24                           # shopsphere-oke-worker-subnet
  apps:
    - { name: user-service,         port: 8000, from: [frontend, notification-service],  db: true,  rabbit: false, to: [] }
    - { name: product-service,      port: 8000, from: [frontend, order-service],         db: true,  rabbit: false, to: [] }
    - { name: cart-service,         port: 8000, from: [frontend],                        db: true,  rabbit: false, to: [] }
    - { name: order-service,        port: 8000, from: [frontend, payment-service],       db: true,  rabbit: true,  to: [product-service] }
    - { name: payment-service,      port: 8000, from: [frontend],                        db: true,  rabbit: false, to: [order-service] }
    - { name: notification-service, port: 8000, from: [frontend],                        db: true,  rabbit: true,  to: [user-service] }
```

> **Why the quota is sized this way.** The base footprint with two replicas each is about 1.9 vCPU and 2.4 GiB of requests. The HPAs can grow that by roughly two and a half times. Adjust these numbers to **your node sizes**: a quota larger than the cluster only protects against a runaway.

### 5.3 `templates/resourcequota.yaml`

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: shopsphere-quota
spec:
  hard:
    requests.cpu: {{ .Values.quota.requestsCpu | quote }}
    requests.memory: {{ .Values.quota.requestsMemory | quote }}
    limits.memory: {{ .Values.quota.limitsMemory | quote }}
    pods: {{ .Values.quota.pods | quote }}
    persistentvolumeclaims: {{ .Values.quota.persistentVolumeClaims | quote }}
    requests.storage: {{ .Values.quota.requestsStorage | quote }}
```

### 5.4 `templates/limitrange.yaml`

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: shopsphere-defaults
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: {{ .Values.limitRange.defaultRequestCpu }}
        memory: {{ .Values.limitRange.defaultRequestMemory }}
      default:
        memory: {{ .Values.limitRange.defaultLimitMemory }}
      max:
        memory: {{ .Values.limitRange.maxMemory }}
```

> Only a **memory** default limit is set. A container that forgets its resources still gets sane values, and nothing can request more than 2 GiB.

### 5.5 `templates/networkpolicies.yaml`

```yaml
{{- if .Values.networkPolicy.enabled }}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
---
{{- range .Values.networkPolicy.apps }}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ .name }}
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: {{ .name }}
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        {{- range $.Values.networkPolicy.externalSourceCidrs }}
        - ipBlock:
            cidr: {{ . }}
        {{- end }}
        {{- range .from }}
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: {{ . }}
        {{- end }}
      ports:
        - { protocol: TCP, port: {{ .port }} }
  egress:
    {{- if .db }}
    - to:
        - ipBlock:
            cidr: {{ $.Values.networkPolicy.dbCidr }}
      ports:
        - { protocol: TCP, port: {{ $.Values.networkPolicy.dbPort }} }
    {{- end }}
    {{- if .rabbit }}
    - to:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: rabbitmq
      ports:
        - { protocol: TCP, port: 5672 }
    {{- end }}
    {{- range .to }}
    - to:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: {{ . }}
      ports:
        - { protocol: TCP, port: 8000 }
    {{- end }}
---
{{- end }}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: rabbitmq
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: rabbitmq
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: order-service
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: notification-service
      ports:
        - { protocol: TCP, port: 5672 }
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: frontend
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: frontend
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        {{- range .Values.networkPolicy.externalSourceCidrs }}
        - ipBlock:
            cidr: {{ . }}
        {{- end }}
      ports:
        - { protocol: TCP, port: 8080 }
  egress:
    - to:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: user-service
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: product-service
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: cart-service
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: order-service
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: payment-service
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: notification-service
      ports:
        - { protocol: TCP, port: 8000 }
{{- end }}
```

> **What the policies express:** everything is denied by default; DNS is allowed; each service accepts traffic only from the load balancer and worker subnets (NodePort traffic) and from its named callers; it may talk only to the database, RabbitMQ and its named peers. The frontend can proxy to the six services (used by the Phase 8 nginx configuration for port-forward tests).
>
> The `/internal` routes are protected twice: they are **not routed** by the load balancer, and a token is required.

### 5.6 Install the platform chart (guard rails first, policies off)

```bash
cd ~/shopsphere-oci/kubernetes
helm lint helm-charts/shopsphere-platform
helm template shopsphere-platform helm-charts/shopsphere-platform -n shopsphere | head -40

helm upgrade --install shopsphere-platform helm-charts/shopsphere-platform \
  -n shopsphere --atomic --timeout 2m
kubectl -n shopsphere describe resourcequota shopsphere-quota
kubectl -n shopsphere describe limitrange shopsphere-defaults
```

✅ **Verify:** The quota and limit range exist; no NetworkPolicy objects exist yet (policies are disabled until section 14).

---

## 6. RabbitMQ Chart

A single RabbitMQ node with durable storage. This is the right size for a learning project. A production cluster would use three nodes and quorum queues, or a managed broker.

### 6.1 Mirror the image into OCIR

Pulling from a public registry through the shared NAT address can hit anonymous rate limits, and you want a **digest you control**. Create an eighth OCIR repository first:

1. Console → Developer Services → Container Registry → compartment `shopsphere-platform` → **Create repository**: `shopsphere-rabbitmq`, **Private**, **Immutable artifacts** on, Phase 1 tags.

Then, on your workstation (logged in to OCIR as in Phase 6):

```bash
docker buildx imagetools inspect rabbitmq:3.13-alpine | head -12     # note the exact version and digest

docker buildx imagetools create \
  -t "$OCIR_HOST/$OCIR_NS/shopsphere-rabbitmq:3.13-alpine-r1" \
  rabbitmq:3.13-alpine

docker buildx imagetools inspect "$OCIR_HOST/$OCIR_NS/shopsphere-rabbitmq:3.13-alpine-r1" | head -8
```

Record the digest. Use `-r2`, `-r3` when you mirror a newer build (the repository is immutable).

### 6.2 `helm-charts/rabbitmq/Chart.yaml`

```yaml
apiVersion: v2
name: rabbitmq
description: Single-node RabbitMQ for ShopSphere
type: application
version: 0.1.0
appVersion: "3.13"
```

### 6.3 `helm-charts/rabbitmq/values.yaml`

```yaml
global:
  registry: ""                    # <region-key>.ocir.io/<namespace>
image:
  name: shopsphere-rabbitmq
  tag: "3.13-alpine-r1"
  pullPolicy: IfNotPresent
imagePullSecrets:
  - name: ocir-secret
authSecret: rabbitmq-auth         # RABBITMQ_DEFAULT_USER / RABBITMQ_DEFAULT_PASS
storage:
  className: shopsphere-block
  size: 50Gi                      # OCI block volumes start at 50 GB
resources:
  requests: { cpu: 250m, memory: 512Mi }
  limits:   { memory: 1Gi }
nodeSelector:
  shopsphere/pool: app
```

### 6.4 `templates/statefulset.yaml`

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: rabbitmq
  labels:
    app.kubernetes.io/name: rabbitmq
    app.kubernetes.io/part-of: shopsphere
spec:
  serviceName: rabbitmq-headless
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: rabbitmq
  template:
    metadata:
      labels:
        app.kubernetes.io/name: rabbitmq
        app.kubernetes.io/part-of: shopsphere
    spec:
      terminationGracePeriodSeconds: 60
      {{- with .Values.imagePullSecrets }}
      imagePullSecrets:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.nodeSelector }}
      nodeSelector:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      securityContext:
        runAsNonRoot: true
        runAsUser: 999
        runAsGroup: 999
        fsGroup: 999
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: rabbitmq
          image: "{{ required "global.registry is required" .Values.global.registry }}/{{ .Values.image.name }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - { name: amqp, containerPort: 5672 }
          envFrom:
            - secretRef:
                name: {{ .Values.authSecret }}
          livenessProbe:
            exec:
              command: ["rabbitmq-diagnostics", "-q", "ping"]
            initialDelaySeconds: 60
            periodSeconds: 30
            timeoutSeconds: 15
            failureThreshold: 3
          readinessProbe:
            exec:
              command: ["rabbitmq-diagnostics", "-q", "check_port_connectivity"]
            initialDelaySeconds: 20
            periodSeconds: 15
            timeoutSeconds: 15
            failureThreshold: 3
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: data
              mountPath: /var/lib/rabbitmq
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: {{ .Values.storage.className }}
        resources:
          requests:
            storage: {{ .Values.storage.size }}
```

> The root filesystem is **not** read-only here, because RabbitMQ writes configuration at start-up. The container still runs non-root with all capabilities dropped. If a start-up error mentions a read-only path after an image upgrade, check the image documentation for the supported run-as-non-root settings before changing anything.

### 6.5 `templates/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: rabbitmq
  labels:
    app.kubernetes.io/name: rabbitmq
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: rabbitmq
  ports:
    - { name: amqp, port: 5672, targetPort: amqp }
---
apiVersion: v1
kind: Service
metadata:
  name: rabbitmq-headless
  labels:
    app.kubernetes.io/name: rabbitmq
spec:
  clusterIP: None
  selector:
    app.kubernetes.io/name: rabbitmq
  ports:
    - { name: amqp, port: 5672, targetPort: amqp }
```

### 6.6 Install and check

```bash
cd ~/shopsphere-oci/kubernetes
helm lint helm-charts/rabbitmq --set global.registry="$OCIR_HOST/$OCIR_NS"

helm upgrade --install rabbitmq helm-charts/rabbitmq \
  -n shopsphere \
  --set global.registry="$OCIR_HOST/$OCIR_NS" \
  --atomic --timeout 8m

kubectl -n shopsphere get pods,pvc -l app.kubernetes.io/name=rabbitmq
kubectl -n shopsphere logs statefulset/rabbitmq --tail=20
kubectl -n shopsphere exec rabbitmq-0 -- rabbitmq-diagnostics -q check_running
```

> **Cost note:** the claim creates a **50 GB block volume**. The `shopsphere-block` class uses `Retain`, so deleting the StatefulSet and claim later leaves the volume behind. Section 19 shows the cleanup.

✅ **Verify:** `rabbitmq-0` is `1/1 Running`, the PVC is `Bound` to a 50Gi volume, and the diagnostics command succeeds.

---

## 7. The Reusable Service Chart

One chart renders every ShopSphere component: Deployment, Service, ServiceAccount, HPA and PDB.

### 7.1 `helm-charts/shopsphere-service/Chart.yaml`

```yaml
apiVersion: v2
name: shopsphere-service
description: Reusable chart for ShopSphere services and the frontend
type: application
version: 0.1.0          # bump on every chart change
appVersion: "0.1.0"     # informational; the image tag is set per release
```

### 7.2 `helm-charts/shopsphere-service/values.yaml`

```yaml
global:
  registry: ""                       # <region-key>.ocir.io/<tenancy-namespace> (set in values/common.yaml)

image:
  name: ""                           # repository name, e.g. shopsphere-user-service
  tag: ""                            # required, immutable tag (never "latest")
  digest: ""                         # optional sha256:...; wins over tag when set
  pullPolicy: IfNotPresent           # safe because tags are immutable

imagePullSecrets:
  - name: ocir-secret

runAsUser: 10001                     # numeric non-root user baked into the image
containerPort: 8000

service:
  type: NodePort                     # flannel overlay needs NodePort for the OCI native ingress
  port: 8000

env: {}                              # plain, non-secret environment variables

secrets:
  db: ""                             # name of the per-service DB secret (DB_* keys)
  internalAuth: true                 # mounts INTERNAL_TOKEN from the internal-auth secret
  jwtPublic: true                    # mounts jwt-public at /run/secrets/jwt-public
  jwtPrivate: false                  # user-service only
  rabbitmqClient: false              # order-service and notification-service

replicaCount: 2                      # used only when autoscaling is disabled

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 5
  targetCPUUtilizationPercentage: 70
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
        - { type: Pods, value: 2, periodSeconds: 60 }
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - { type: Pods, value: 1, periodSeconds: 60 }

pdb:
  enabled: true
  minAvailable: 1

# Illustrative starting values. Measure with `kubectl top pod` under load (section 11) and tune.
resources:
  requests: { cpu: 100m, memory: 128Mi }
  limits:   { memory: 256Mi }        # memory limit only; no CPU limit

probes:
  startup:   { path: /health, periodSeconds: 2,  failureThreshold: 30, timeoutSeconds: 2 }
  liveness:  { path: /health, periodSeconds: 20, failureThreshold: 3,  timeoutSeconds: 2 }
  readiness: { path: /ready,  periodSeconds: 10, failureThreshold: 3,  timeoutSeconds: 3 }

tmpDirs:
  - /tmp                             # writable emptyDir; the root filesystem is read-only

nodeSelector:
  shopsphere/pool: app

spread: true                         # spread replicas across nodes
terminationGracePeriodSeconds: 30
preStopSleepSeconds: 5               # lets endpoint removal propagate before shutdown

serviceAccount:
  create: true
  name: ""
  automount: false                   # no Kubernetes API token inside the pods

podAnnotations: {}
```

### 7.3 `templates/_helpers.tpl`

```yaml
{{/* The image reference: digest wins; otherwise an immutable tag */}}
{{- define "svc.image" -}}
{{- $reg := required "global.registry is required" .Values.global.registry -}}
{{- $name := required "image.name is required" .Values.image.name -}}
{{- if .Values.image.digest -}}
{{ $reg }}/{{ $name }}@{{ .Values.image.digest }}
{{- else -}}
{{- $tag := required "image.tag is required (use an immutable tag)" .Values.image.tag -}}
{{- if eq $tag "latest" -}}{{- fail "the 'latest' tag is not allowed" -}}{{- end -}}
{{ $reg }}/{{ $name }}:{{ $tag }}
{{- end -}}
{{- end -}}

{{- define "svc.selectorLabels" -}}
app.kubernetes.io/name: {{ .Release.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end -}}

{{- define "svc.labels" -}}
{{ include "svc.selectorLabels" . }}
app.kubernetes.io/part-of: shopsphere
app.kubernetes.io/managed-by: {{ .Release.Service }}
helm.sh/chart: {{ printf "%s-%s" .Chart.Name .Chart.Version | replace "+" "_" }}
{{- if .Values.image.tag }}
app.kubernetes.io/version: {{ .Values.image.tag | quote }}
{{- end }}
{{- end -}}

{{- define "svc.serviceAccountName" -}}
{{- if .Values.serviceAccount.create -}}
{{ default .Release.Name .Values.serviceAccount.name }}
{{- else -}}
{{ default "default" .Values.serviceAccount.name }}
{{- end -}}
{{- end -}}
```

### 7.4 `templates/serviceaccount.yaml`

```yaml
{{- if .Values.serviceAccount.create }}
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {{ include "svc.serviceAccountName" . }}
  labels:
    {{- include "svc.labels" . | nindent 4 }}
automountServiceAccountToken: {{ .Values.serviceAccount.automount }}
{{- end }}
```

### 7.5 `templates/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
  labels:
    {{- include "svc.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      {{- include "svc.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "svc.labels" . | nindent 8 }}
      {{- with .Values.podAnnotations }}
      annotations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
    spec:
      serviceAccountName: {{ include "svc.serviceAccountName" . }}
      automountServiceAccountToken: {{ .Values.serviceAccount.automount }}
      terminationGracePeriodSeconds: {{ .Values.terminationGracePeriodSeconds }}
      {{- with .Values.imagePullSecrets }}
      imagePullSecrets:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      securityContext:
        runAsNonRoot: true
        runAsUser: {{ .Values.runAsUser }}
        runAsGroup: {{ .Values.runAsUser }}
        fsGroup: {{ .Values.runAsUser }}
        seccompProfile:
          type: RuntimeDefault
      {{- with .Values.nodeSelector }}
      nodeSelector:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- if .Values.spread }}
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              {{- include "svc.selectorLabels" . | nindent 14 }}
      {{- end }}
      containers:
        - name: app
          image: {{ include "svc.image" . | quote }}
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: {{ .Values.containerPort }}
          env:
            - name: SERVICE_NAME
              value: {{ .Release.Name | quote }}
            {{- if .Values.secrets.jwtPublic }}
            - name: JWT_PUBLIC_KEY_PATH
              value: /run/secrets/jwt-public/jwt_public.pem
            {{- end }}
            {{- if .Values.secrets.jwtPrivate }}
            - name: JWT_PRIVATE_KEY_PATH
              value: /run/secrets/jwt-private/jwt_private.pem
            {{- end }}
            {{- range $key, $value := .Values.env }}
            - name: {{ $key }}
              value: {{ $value | quote }}
            {{- end }}
          envFrom:
            {{- if .Values.secrets.db }}
            - secretRef:
                name: {{ .Values.secrets.db | quote }}
            {{- end }}
            {{- if .Values.secrets.internalAuth }}
            - secretRef:
                name: internal-auth
            {{- end }}
            {{- if .Values.secrets.rabbitmqClient }}
            - secretRef:
                name: rabbitmq-client
            {{- end }}
          startupProbe:
            httpGet:
              path: {{ .Values.probes.startup.path }}
              port: http
            periodSeconds: {{ .Values.probes.startup.periodSeconds }}
            failureThreshold: {{ .Values.probes.startup.failureThreshold }}
            timeoutSeconds: {{ .Values.probes.startup.timeoutSeconds }}
          livenessProbe:
            httpGet:
              path: {{ .Values.probes.liveness.path }}
              port: http
            periodSeconds: {{ .Values.probes.liveness.periodSeconds }}
            failureThreshold: {{ .Values.probes.liveness.failureThreshold }}
            timeoutSeconds: {{ .Values.probes.liveness.timeoutSeconds }}
          readinessProbe:
            httpGet:
              path: {{ .Values.probes.readiness.path }}
              port: http
            periodSeconds: {{ .Values.probes.readiness.periodSeconds }}
            failureThreshold: {{ .Values.probes.readiness.failureThreshold }}
            timeoutSeconds: {{ .Values.probes.readiness.timeoutSeconds }}
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep {{ .Values.preStopSleepSeconds }}"]
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            {{- range $i, $dir := .Values.tmpDirs }}
            - name: tmp-{{ $i }}
              mountPath: {{ $dir }}
            {{- end }}
            {{- if .Values.secrets.jwtPublic }}
            - name: jwt-public
              mountPath: /run/secrets/jwt-public
              readOnly: true
            {{- end }}
            {{- if .Values.secrets.jwtPrivate }}
            - name: jwt-private
              mountPath: /run/secrets/jwt-private
              readOnly: true
            {{- end }}
      volumes:
        {{- range $i, $dir := .Values.tmpDirs }}
        - name: tmp-{{ $i }}
          emptyDir: {}
        {{- end }}
        {{- if .Values.secrets.jwtPublic }}
        - name: jwt-public
          secret:
            secretName: jwt-public
            defaultMode: 0440
        {{- end }}
        {{- if .Values.secrets.jwtPrivate }}
        - name: jwt-private
          secret:
            secretName: jwt-private
            defaultMode: 0440
        {{- end }}
```

Why each piece matters:

| Piece | Reason |
|---|---|
| `replicas` omitted when the HPA is on | Otherwise every `helm upgrade` resets the replica count the HPA chose |
| `maxSurge: 1`, `maxUnavailable: 0` | A new pod must be ready before an old one is removed: zero-downtime rollouts |
| Startup probe | Gives slow starts up to about 60 s without liveness killing them |
| Liveness vs readiness | Process health vs dependency health (see section 1.3) |
| `preStop` sleep and 30 s grace | The pod keeps serving while endpoints and the load balancer drop it |
| Numeric `runAsUser`, `seccompProfile`, dropped capabilities | Satisfies the **restricted** Pod Security level |
| Read-only root plus `emptyDir` | A compromised process cannot persist changes to the image filesystem |
| `automountServiceAccountToken: false` | The app never needs the Kubernetes API token |
| `fsGroup` plus secret mode `0440` | The non-root user can read the mounted JWT key files |

### 7.6 `templates/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}
  labels:
    {{- include "svc.labels" . | nindent 4 }}
spec:
  type: {{ .Values.service.type }}
  selector:
    {{- include "svc.selectorLabels" . | nindent 4 }}
  ports:
    - name: http
      port: {{ .Values.service.port }}
      targetPort: http
```

> **NodePort exposure.** A `NodePort` opens a port (30000 to 32767) on every worker node. The **worker NSG** (Phase 3) accepts that range only from the load balancer, so nothing else can reach it. If your cluster uses **VCN-native** pod networking, set `service.type: ClusterIP`.

### 7.7 `templates/hpa.yaml`

```yaml
{{- if .Values.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ .Release.Name }}
  labels:
    {{- include "svc.labels" . | nindent 4 }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ .Release.Name }}
  minReplicas: {{ .Values.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetCPUUtilizationPercentage }}
  {{- with .Values.autoscaling.behavior }}
  behavior:
    {{- toYaml . | nindent 4 }}
  {{- end }}
{{- end }}
```

### 7.8 `templates/pdb.yaml`

```yaml
{{- if .Values.pdb.enabled }}
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: {{ .Release.Name }}
  labels:
    {{- include "svc.labels" . | nindent 4 }}
spec:
  minAvailable: {{ .Values.pdb.minAvailable }}
  selector:
    matchLabels:
      {{- include "svc.selectorLabels" . | nindent 6 }}
{{- end }}
```

### 7.9 Lint and render the chart before using it

```bash
cd ~/shopsphere-oci/kubernetes
helm lint helm-charts/shopsphere-service \
  --set global.registry="$OCIR_HOST/$OCIR_NS" --set image.name=shopsphere-user-service --set image.tag=v0.1.0

helm template user-service helm-charts/shopsphere-service -n shopsphere \
  --set global.registry="$OCIR_HOST/$OCIR_NS" --set image.name=shopsphere-user-service --set image.tag=v0.1.0 \
  | less
```

Read the rendered output. Check the image line, the probes, and the volume mounts. Then test that the safety checks work:

```bash
helm template x helm-charts/shopsphere-service --set global.registry=r --set image.name=n --set image.tag=latest
```

Expected: the render **fails** with "the 'latest' tag is not allowed".

✅ **Verify:** `helm lint` reports no errors, the rendered Deployment looks right, and `latest` is rejected.

---

## 8. Values Files for the Seven Releases

### 8.1 `values/common.yaml` (shared by every release)

```yaml
global:
  registry: "<region-key>.ocir.io/<tenancy-namespace>"   # edit once; for example bom.ocir.io/mytenancyns

env:
  ENVIRONMENT: production            # disables API docs and test-only payment outcomes
  STORE_CURRENCY: INR                # your currency policy (Phase 7, section 7)
```

### 8.2 One file per component

`values/user-service.yaml` (argon2 uses about 64 MiB per concurrent login, so it needs more memory and CPU headroom):

```yaml
image:
  name: shopsphere-user-service
secrets:
  db: user-db
  jwtPrivate: true                   # the only workload that signs tokens
resources:
  requests: { cpu: 250m, memory: 256Mi }
  limits:   { memory: 768Mi }
autoscaling:
  maxReplicas: 6
```

`values/product-service.yaml`:

```yaml
image:
  name: shopsphere-product-service
secrets:
  db: product-db
serviceAccount:
  name: product-sa                   # matches the Phase 4 workload identity policy template
```

`values/cart-service.yaml`:

```yaml
image:
  name: shopsphere-cart-service
secrets:
  db: cart-db
```

`values/order-service.yaml` (runs the outbox publisher thread):

```yaml
image:
  name: shopsphere-order-service
secrets:
  db: order-db
  rabbitmqClient: true
resources:
  requests: { cpu: 100m, memory: 192Mi }
  limits:   { memory: 384Mi }
```

`values/payment-service.yaml`:

```yaml
image:
  name: shopsphere-payment-service
secrets:
  db: payment-db
```

`values/notification-service.yaml` (runs the consumer thread):

```yaml
image:
  name: shopsphere-notification-service
secrets:
  db: notification-db
  rabbitmqClient: true
resources:
  requests: { cpu: 100m, memory: 192Mi }
  limits:   { memory: 384Mi }
```

`values/frontend.yaml` (nginx, UID 101, port 8080, no secrets):

```yaml
image:
  name: shopsphere-frontend
runAsUser: 101
containerPort: 8080
service:
  port: 80                           # the Service listens on 80, the container on 8080
secrets:
  db: ""
  internalAuth: false
  jwtPublic: false
tmpDirs:
  - /tmp
  - /var/cache/nginx
probes:
  startup:   { path: /, periodSeconds: 2,  failureThreshold: 30, timeoutSeconds: 2 }
  liveness:  { path: /, periodSeconds: 20, failureThreshold: 3,  timeoutSeconds: 2 }
  readiness: { path: /, periodSeconds: 10, failureThreshold: 3,  timeoutSeconds: 2 }
resources:
  requests: { cpu: 50m, memory: 32Mi }
  limits:   { memory: 128Mi }
```

> **Per-environment overlays.** If you later run a second environment, add `values/env/dev.yaml` (for example `ENVIRONMENT: dev`, `replicaCount: 1`, `autoscaling.enabled: false`) and pass it **last** with `-f`. Later files override earlier ones, and maps merge key by key, but **lists are replaced whole**.

### 8.3 Pin images by digest for production (recommended)

Add the digest you recorded in Phase 8 section 16.2 to each file:

```yaml
image:
  name: shopsphere-user-service
  tag: v0.1.0                        # kept for humans
  digest: sha256:<digest-from-imagetools-inspect>
```

The chart prefers the digest when it is set.

✅ **Verify:** Seven values files plus `common.yaml` exist, and the registry in `common.yaml` matches your OCIR host and namespace.

---

## 9. Deploy with Helm

### 9.1 Dry-run everything first

For each release name `<svc>`, render and validate against the live cluster API without changing anything:

```bash
cd ~/shopsphere-oci/kubernetes
helm upgrade --install user-service helm-charts/shopsphere-service -n shopsphere \
  -f values/common.yaml -f values/user-service.yaml \
  --set image.tag=v0.1.0 \
  --dry-run=server
```

Repeat for the other six. Fix any error before moving on.

### 9.2 Deploy order

Dependencies first. Services that start without their callees are fine (readiness handles it), but this order makes the first rollout clean:

| # | Release | Notes |
|---|---|---|
| 1 | `product-service` | called by order-service |
| 2 | `user-service` | called by notification-service; signs tokens |
| 3 | `cart-service` | independent |
| 4 | `order-service` | needs product-service and RabbitMQ |
| 5 | `payment-service` | needs order-service |
| 6 | `notification-service` | needs RabbitMQ and user-service |
| 7 | `frontend` | **last**: its nginx resolves the six service names at start-up |

### 9.3 Deploy one release

```bash
helm upgrade --install product-service helm-charts/shopsphere-service -n shopsphere \
  -f values/common.yaml -f values/product-service.yaml \
  --set image.tag=v0.1.0 \
  --atomic --timeout 5m --history-max 10
```

| Flag | Meaning |
|---|---|
| `upgrade --install` | Idempotent: installs if missing, upgrades otherwise |
| `-f common.yaml -f <svc>.yaml` | Shared settings, then component settings |
| `--set image.tag=…` | The tag is chosen at deploy time (in CI later: the git SHA or version) |
| `--atomic` | Wait until ready; **roll back automatically** if the rollout fails. Implies `--wait` |
| `--timeout 5m` | How long to wait |
| `--history-max 10` | Keeps ten revisions for rollbacks |

Repeat for each release in the order above (`user-service`, `cart-service`, `order-service`, `payment-service`, `notification-service`, then `frontend`).

### 9.4 Watch the rollout

```bash
kubectl -n shopsphere get pods -o wide -w
```

Stop with `Ctrl+C` when everything is `Running` and `READY 1/1`.

### 9.5 Enforce Pod Security

When no warnings were printed during the deployment, enforce:

```bash
kubectl label namespace shopsphere pod-security.kubernetes.io/enforce=restricted --overwrite
```

Prove it works: try a deliberately non-compliant pod and expect a rejection.

```bash
kubectl -n shopsphere run psa-test --image=busybox:1.36 --restart=Never -- sleep 5
```

Expected: an error saying the pod violates PodSecurity `restricted`. If a pod was created, enforcement is not active; check the label.

```bash
kubectl -n shopsphere delete pod psa-test --ignore-not-found
```

### 9.6 Verify the releases

```bash
helm list -n shopsphere
helm status product-service -n shopsphere
helm history product-service -n shopsphere
kubectl -n shopsphere get deploy,svc,hpa,pdb
```

✅ **Verify:** Eight releases are `deployed` (seven app releases plus `rabbitmq`, plus `shopsphere-platform`), every Deployment is fully available, and the `psa-test` pod was rejected.

---

## 10. Validate Inside the Cluster

### 10.1 Healthy baseline

```bash
kubectl -n shopsphere get pods
kubectl -n shopsphere get endpointslices
kubectl -n shopsphere top pods
```

| What to look for | Healthy | If not |
|---|---|---|
| `READY` | `1/1` on every pod | `0/1`: readiness failing; `kubectl describe pod` and `logs` |
| `STATUS` | `Running` | `ImagePullBackOff`: secret or image path; `CrashLoopBackOff`: logs; `Pending`: capacity or quota |
| `RESTARTS` | 0, or very few | Many: probes too strict, memory limit too low (OOMKilled), or a crashing app |
| Endpoints | Every Service shows pod IPs | Empty: labels or readiness |
| `top pods` | Numbers appear | `Metrics API not available`: section 11.1 |

### 10.2 Typical failure reasons

```bash
kubectl -n shopsphere describe pod <pod-name> | sed -n '/Events/,$p'
kubectl -n shopsphere logs <pod-name> --tail=50
kubectl -n shopsphere logs <pod-name> --previous        # the last crashed container
kubectl -n shopsphere get events --sort-by=.lastTimestamp | tail -20
```

### 10.3 Check the database path from a pod

The logs of a ready service already prove it, but check explicitly:

```bash
kubectl -n shopsphere exec deploy/product-service -- python -c \
  "import urllib.request;print(urllib.request.urlopen('http://127.0.0.1:8000/ready').read())"
```

Expected: `{"status":"ready"}`. A `503` means the database is not reachable (check the DB NSG and security list for the worker subnet, the user's host pattern, and the secret values).

### 10.4 Full smoke test through a port-forward (no ingress yet)

The Phase 8 nginx configuration proxies `/api/...` to the services, so one port-forward exercises the whole stack:

```bash
kubectl -n shopsphere port-forward svc/frontend 8080:80
```

In a second terminal, run the Phase 8 smoke tests (section 14.7) with:

```bash
BASE=http://127.0.0.1:8080
curl -s $BASE/api/products | jq .
```

Run these: register, login, create a product as admin (promote an admin through the DB tunnel first), place an order twice with the same key, over-order, pay, check notifications. Also confirm that `curl -s -o /dev/null -w "%{http_code}\n" $BASE/internal/users/1` returns `404`.

> This test uses a plain HTTP port-forward to **your machine only**. It is not an exposure of the application.

### 10.5 Check RabbitMQ delivery

```bash
kubectl -n shopsphere exec rabbitmq-0 -- rabbitmqctl list_queues name messages consumers
```

Expected: `notification.orders` has `0` waiting messages and `1` consumer per notification replica, and `notification.orders.dlq` has `0`.

✅ **Verify:** The full Phase 8 flow works through the port-forward on the cluster, events reach the notification service, and `/internal` is not reachable from outside.

---

## 11. Autoscaling and Measured Resources

### 11.1 Metrics source

The HPAs need the Metrics API.

```bash
kubectl top nodes
kubectl get hpa -n shopsphere
```

If `top` returns "Metrics API not available", or the HPA shows `<unknown>`:

1. Console → your cluster → **Add-ons** → enable the **Kubernetes Metrics Server** add-on if it is listed (preferred: Oracle maintains it).
2. If no add-on is offered, install the upstream chart into `kube-system`:

```bash
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
helm repo update
helm upgrade --install metrics-server metrics-server/metrics-server -n kube-system --atomic --timeout 3m
```

3. Wait a minute, then re-run `kubectl top nodes`.

> Do not disable TLS verification of the kubelet (`--kubelet-insecure-tls`) as a quick fix on a real cluster. If the chart cannot reach the kubelets, check the worker NSG rules for the metrics port (10250 from the node network) first.

### 11.2 A load generator that satisfies Pod Security

```yaml
# load-gen.yaml
apiVersion: v1
kind: Pod
metadata:
  name: load-gen
  namespace: shopsphere
  labels:
    app.kubernetes.io/name: load-gen
spec:
  restartPolicy: Never
  nodeSelector:
    shopsphere/pool: app
  securityContext:
    runAsNonRoot: true
    runAsUser: 65534
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: load
      image: busybox:1.36
      command: ["sh", "-c"]
      args:
        - |
          for i in $(seq 1 20); do
            ( while true; do wget -q -O /dev/null http://product-service:8000/api/products; done ) &
          done
          sleep 300
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
      resources:
        requests: { cpu: 100m, memory: 32Mi }
        limits:   { memory: 64Mi }
```

Run it **before** you enable network policies (section 14), or the pod needs its own allow rule.

```bash
kubectl apply -f load-gen.yaml
kubectl -n shopsphere get hpa product-service -w
```

In another terminal:

```bash
kubectl -n shopsphere top pods -l app.kubernetes.io/name=product-service
kubectl -n shopsphere get pods -l app.kubernetes.io/name=product-service -w
```

Expected: CPU utilisation rises above 70%, the HPA adds replicas (up to 5, two at a time), and after the load stops (about five minutes) it scales back down slowly, one pod a minute after the stabilisation window.

```bash
kubectl -n shopsphere delete pod load-gen
```

### 11.3 Tune from data, not guesses

During and after the test, record in `docs/adr/0008-kubernetes-deployment.md`:

| Service | Observed CPU (typical / peak) | Observed memory | Requests set | Memory limit set |
|---|---|---|---|---|
| user-service (login burst) | | | | |
| product-service | | | | |
| order-service | | | | |
| … | | | | |

Rules of thumb:

- **CPU request:** around the typical observed usage. The HPA percentage is relative to it.
- **Memory request:** typical observed usage; **memory limit:** peak plus 30 to 50 percent. A pod exceeding its memory limit is OOM-killed (`kubectl describe pod` shows `OOMKilled`).
- **CPU is a weak signal** for services that mostly wait on the database or RabbitMQ. If the HPA never triggers under real load, scale on request rate or queue depth instead (KEDA with the RabbitMQ queue length is a natural fit for the notification service). That is a later optimisation.

Update the values files and redeploy (`helm upgrade …`), then repeat the test.

### 11.4 Cluster autoscaler interaction

The HPA adds **pods**, not nodes. If new pods stay `Pending` for lack of capacity, enable and configure the **cluster autoscaler** on the app node pool (Phase 5, section 12.2).

✅ **Verify:** `kubectl top` works, the HPA scaled up under load and back down afterwards, and the ADR records the observed numbers.

---

## 12. Ingress with the OCI Native Ingress Controller

### 12.1 Why this controller

| Option | Verdict |
|---|---|
| **ingress-nginx** | **Retired in March 2026.** No more releases, bug fixes or security fixes. Do not start new deployments on it |
| **OCI Native Ingress Controller** | An OKE **cluster add-on** (Enhanced clusters). It builds and manages an **OCI flexible load balancer** from standard `Ingress` objects. TLS terminates on the load balancer (not inside your nodes). Used here |
| A Gateway API implementation (Envoy Gateway, NGINX Gateway Fabric, …) | A good alternative if you need in-cluster features such as per-path rate limiting. Not used in this guide |

How it behaves, from Oracle's documentation:

- With **flannel overlay** networking the load balancer's backends are **worker nodes**, and backend Services must be **`type: NodePort`**. With VCN-native pod networking the backends are pods.
- It needs **cert-manager** (for its webhook certificates) and **IAM permissions** to manage load balancers, certificates and network resources.
- You create three resource kinds: `IngressClassParameters`, `IngressClass`, `Ingress`.
- By default the load balancer to backend connection uses TLS ("end-to-end TLS"). Our pods speak plain HTTP, so every `Ingress` sets `backend-tls-enabled: "false"`.
- Pod readiness gates are not available with flannel.

### 12.2 Pre-requisites checklist

| Requirement | Where |
|---|---|
| Cluster type Enhanced, flannel overlay or VCN-native | Phase 5 |
| Backend Services are `NodePort` (flannel) | Section 7 (`service.type: NodePort`) |
| LB subnet and NSG exist | Phase 3: `shopsphere-lb-subnet`, `shopsphere-lb-nsg` |
| Worker NSG accepts NodePorts from the LB NSG | Phase 3: `shopsphere-oke-worker-nsg`, TCP 30000-32767 |
| IAM policy for the controller | Section 12.3 |
| cert-manager | Section 12.4 |

### 12.3 IAM policy (workload identity, scoped to the project)

Get your cluster OCID (`CLUSTER_OCID`). The controller runs as service account `oci-native-ingress-controller` in namespace `native-ingress-controller-system`.

Console → Identity & Security → **Policies** (root compartment) → **Create policy**: name `shopsphere-ingress-policies`. Statements (each one is a separate line; replace `<CLUSTER_OCID>`):

```text
Allow any-user to manage load-balancers in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to use virtual-network-family in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to manage cabundles in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to manage cabundle-associations in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to manage leaf-certificates in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to read leaf-certificate-bundles in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to manage leaf-certificate-versions in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to manage certificate-associations in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to read certificate-authorities in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to manage certificate-authority-associations in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to read certificate-authority-bundles in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to read public-ips in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to manage floating-ips in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to manage waf-family in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to read cluster-family in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
Allow any-user to use tag-namespaces in compartment Shopsphere where all {request.principal.type = 'workload', request.principal.namespace = 'native-ingress-controller-system', request.principal.service_account = 'oci-native-ingress-controller', request.principal.cluster_id = '<CLUSTER_OCID>'}
```

> Oracle's page **Prerequisites for deploying the OCI Native Ingress Controller** lists these statements; compare it with the current text before you save, since the list can change between controller versions. `use tag-namespaces` is needed only if the controller applies defined tags to the load balancer (section 12.7). The compartment `Shopsphere` covers your app and network compartments through inheritance; use a narrower location if you prefer.

### 12.4 Install cert-manager (cluster add-on)

Console → your cluster → **Add-ons** → **Manage add-ons** → **Cert Manager** → enable → save. Then:

```bash
kubectl get pods -n cert-manager
```

Expected: `cert-manager`, `cert-manager-cainjector` and `cert-manager-webhook` pods `Running`.

> You can also install the upstream project, but the add-on is maintained for you.

### 12.5 Install the Native Ingress Controller (cluster add-on)

Console → your cluster → **Add-ons** → **Manage add-ons** → **Native Ingress Controller** → enable. In its configuration, add this key and value:

| Key | Value |
|---|---|
| `authType` | `workloadIdentity` |

Save, wait for the work request to finish, then:

```bash
kubectl get pods -n native-ingress-controller-system
kubectl get crd | grep -i ingressclassparameters
```

Expected: the controller pod `Running` and the `ingressclassparameters` CRD present.

> **Do not** also install the controller as a standalone Helm program: Oracle warns that running both on one cluster is unsupported.

### 12.6 TLS certificate

The load balancer terminates TLS, so it needs a certificate. The controller reads a Kubernetes **TLS secret** (`tls.crt`, `tls.key`, and a CA or full chain) and imports it into the OCI **Certificates** service.

**Path A: self-signed test certificate (no domain yet).** Keep key files in a git-ignored folder and delete them afterwards:

```bash
umask 077
mkdir -p ~/shopsphere-oci/.tls && cd ~/shopsphere-oci/.tls

openssl genrsa -out rootCA.key 4096
openssl req -x509 -addext basicConstraints=critical,CA:TRUE -new -nodes -key rootCA.key \
  -sha256 -days 365 -out rootCA.crt -subj "/CN=ShopSphere Test CA"

openssl genrsa -out server.key 2048
openssl req -new -sha256 -key server.key -subj "/CN=$SHOP_HOST" -out server.csr
printf "subjectAltName=DNS:%s\n" "$SHOP_HOST" > san.ext
openssl x509 -req -in server.csr -CA rootCA.crt -CAkey rootCA.key -CAcreateserial \
  -out server.crt -days 90 -sha256 -extfile san.ext

kubectl -n shopsphere create secret generic shopsphere-tls \
  --type=kubernetes.io/tls \
  --from-file=ca.crt=rootCA.crt \
  --from-file=tls.crt=server.crt \
  --from-file=tls.key=server.key
```

Keep `rootCA.crt` for testing (section 13), then remove the private keys:

```bash
shred -u rootCA.key server.key
```

**Path B: a real domain and certificate.** Obtain a certificate for your host from a certificate authority you trust. Create the same secret from the certificate **chain** in `tls.crt` (leaf first, then intermediates), the private key, and optionally `ca.crt`. Imported certificates **do not rotate automatically**. To renew, update the Kubernetes secret with the new certificate and the controller refreshes the OCI certificate. Put a renewal date in your calendar. (The OCI Certificates service can also issue certificates from an internal CA with automatic rotation, which browsers do not trust.)

> Certificates the controller creates in the OCI Certificates service are **not deleted** when you delete the Ingress. Remove them yourself in cleanup.

### 12.7 Load balancer network rules

The controller creates the load balancer in `shopsphere-lb-subnet` and attaches the NSG you name. Check the rules from Phase 3:

| NSG | Rule | Needed |
|---|---|---|
| `shopsphere-lb-nsg` | Ingress TCP **443** from `0.0.0.0/0` | Public HTTPS (port 80 is not used) |
| `shopsphere-lb-nsg` | Egress TCP **30000-32767** to `shopsphere-oke-worker-nsg` | NodePorts and health checks |
| `shopsphere-oke-worker-nsg` | Ingress TCP **30000-32767** from `shopsphere-lb-nsg` | Same |

> **While testing:** edit the `443` ingress rule so its source is **`<ADMIN_IP>/32`** instead of `0.0.0.0/0`. Open it to the internet only after TLS, rate limiting and a smoke test pass.

### 12.8 `kubernetes/ingress/ingressclassparameters.yaml`

```yaml
apiVersion: "ingress.oraclecloud.com/v1beta1"
kind: IngressClassParameters
metadata:
  name: shopsphere-lb-params
  namespace: shopsphere
spec:
  compartmentId: "<SHOPSPHERE_APP_COMPARTMENT_OCID>"     # where the load balancer is created
  subnetId: "<SHOPSPHERE_LB_SUBNET_OCID>"
  loadBalancerName: "shopsphere-lb"
  isPrivate: false
  minBandwidthMbps: 10
  maxBandwidthMbps: 10
  # reservedPublicAddressId: "<RESERVED_PUBLIC_IP_OCID>"  # optional: a stable address for DNS
```

> A flexible load balancer with 10 Mbps is small and may fall under the Always Free allowance. **Check current limits and pricing** before you choose larger values. A reserved public IP keeps the address stable if the load balancer is ever recreated.

### 12.9 `kubernetes/ingress/ingressclass.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: shopsphere-oci
  annotations:
    ingressclass.kubernetes.io/is-default-class: "false"
    oci-native-ingress.oraclecloud.com/network-security-group-ids: "<SHOPSPHERE_LB_NSG_OCID>"
    oci-native-ingress.oraclecloud.com/delete-protection-enabled: "true"
    oci-native-ingress.oraclecloud.com/freeform-tags: '{"project":"shopsphere"}'
    # optional defined tags (needs the use tag-namespaces statement):
    # oci-native-ingress.oraclecloud.com/defined-tags: '{"shopsphere":{"environment":"production","owner":"<you>","cost-center":"learning"}}'
    # optional WAF (section 12.11):
    # oci-native-ingress.oraclecloud.com/waf-policy-ocid: "<WAF_POLICY_OCID>"
spec:
  controller: oci.oraclecloud.com/native-ingress-controller
  parameters:
    scope: Namespace
    namespace: shopsphere
    apiGroup: ingress.oraclecloud.com
    kind: ingressclassparameters
    name: shopsphere-lb-params
```

Apply both and watch the controller create the load balancer:

```bash
cd ~/shopsphere-oci/kubernetes/ingress
kubectl apply -f ingressclassparameters.yaml
kubectl apply -f ingressclass.yaml
kubectl get ingressclass shopsphere-oci -o yaml | grep -E 'oci-native-ingress.oraclecloud.com/id|controller'
```

After a minute or two the `IngressClass` gets an `oci-native-ingress.oraclecloud.com/id` annotation with the load balancer OCID. In the Console, **Networking → Load balancers** shows `shopsphere-lb` in your LB subnet with the NSG attached.

### 12.10 `kubernetes/ingress/ingress.yaml`

Replace `shop.example.test` with your host (the same value as `$SHOP_HOST`).

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: shopsphere
  namespace: shopsphere
  annotations:
    oci-native-ingress.oraclecloud.com/backend-tls-enabled: "false"     # pods speak plain HTTP
    oci-native-ingress.oraclecloud.com/https-listener-port: "443"       # one HTTPS listener for every route
    oci-native-ingress.oraclecloud.com/listener-ssl-config: '{"protocols":["TLSv1.2","TLSv1.3"]}'
    oci-native-ingress.oraclecloud.com/healthcheck-protocol: "HTTP"
    oci-native-ingress.oraclecloud.com/healthcheck-path: "/health"
    oci-native-ingress.oraclecloud.com/healthcheck-return-code: "200"
    oci-native-ingress.oraclecloud.com/healthcheck-interval-milliseconds: "10000"
    oci-native-ingress.oraclecloud.com/healthcheck-timeout-milliseconds: "3000"
    oci-native-ingress.oraclecloud.com/healthcheck-retries: "3"
spec:
  ingressClassName: shopsphere-oci
  tls:
    - hosts:
        - shop.example.test
      secretName: shopsphere-tls
  rules:
    - host: shop.example.test
      http:
        paths:
          - { path: /api/users,         pathType: Prefix, backend: { service: { name: user-service,         port: { number: 8000 } } } }
          - { path: /api/products,      pathType: Prefix, backend: { service: { name: product-service,      port: { number: 8000 } } } }
          - { path: /api/cart,          pathType: Prefix, backend: { service: { name: cart-service,         port: { number: 8000 } } } }
          - { path: /api/orders,        pathType: Prefix, backend: { service: { name: order-service,        port: { number: 8000 } } } }
          - { path: /api/payments,      pathType: Prefix, backend: { service: { name: payment-service,      port: { number: 8000 } } } }
          - { path: /api/notifications, pathType: Prefix, backend: { service: { name: notification-service, port: { number: 8000 } } } }
          - { path: /,                  pathType: Prefix, backend: { service: { name: frontend,             port: { number: 80   } } } }
```

```bash
kubectl apply -f ingress.yaml
kubectl -n shopsphere describe ingress shopsphere
```

Notes:

- Only `/api/<service>` prefixes and `/` are routed. `/internal/*`, `/health`, `/ready` and `/docs` are **not** reachable through the load balancer.
- There is **no URL rewrite**. The services already serve `/api/...`.
- Health checks go to the backends' NodePorts at `/health`. The frontend answers `200` for any path through its SPA fallback. A dedicated `/health` location in `nginx.conf` is a clean follow-up for the next frontend release.
- The `Events` section of `describe ingress` shows validation errors (for example a conflicting annotation).

### 12.11 Optional: WAF and rate limiting (recommended before opening to the internet)

The native controller has no per-path rate limiter. Use an **OCI Web Application Firewall** policy instead:

1. Console → Identity & Security → **Web Application Firewall** → **Policies** → create a policy in `shopsphere-network` or `shopsphere-security`.
2. Add a **rate limiting** rule for the login path (for example `/api/users/login`), blocking an address that exceeds a small number of requests per minute, and a more generous general rule for `/api/`.
3. Add the managed protections you want (common web attacks).
4. Put the policy OCID into the `waf-policy-ocid` annotation on the **IngressClass** (section 12.9) and re-apply.

> The controller's policy already includes `manage waf-family`. Review WAF pricing before enabling it. Check Oracle's WAF documentation for the current rule types and limits.

### 12.12 DNS

1. Console → Networking → Load balancers → `shopsphere-lb` → copy the public IP (or a **reserved public IP** you attached).
2. Create an **A record** for your host in your DNS provider (or OCI DNS) pointing at that IP.
3. Until DNS exists, use `--resolve` in curl (section 13).

✅ **Verify:** The load balancer exists in `shopsphere-lb-subnet` with the NSG attached, its backend sets show worker nodes on NodePorts, and the `Ingress` has no warning events.

---

## 13. End-to-End Test Through the Load Balancer

### 13.1 Find the Load Balancer Public IP (OCI Console — Manual)

1. Open **Menu (☰) → Networking → Load Balancers** (check compartments `shopsphere-network` or `shopsphere-app`).
2. Click your provisioned load balancer and copy its **IP Address** (Public).
3. Or read it straight from Kubernetes and export it in your terminal:

```bash
kubectl get ingress -n shopsphere
export LB_IP="<PASTE_PUBLIC_LB_IP_FROM_CONSOLE>"
echo "$LB_IP"
```

### 13.2 TLS and routing

For the self-signed test certificate (Path A), use your test CA and force the name resolution so verification stays on:

```bash
CURL_TLS=(--cacert ~/shopsphere-oci/.tls/rootCA.crt --resolve "$SHOP_HOST:443:$LB_IP")
BASE="https://$SHOP_HOST"

curl -sS "${CURL_TLS[@]}" -o /dev/null -w "frontend  -> %{http_code} %{content_type}\n" $BASE/
curl -sS "${CURL_TLS[@]}" -o /dev/null -w "products  -> %{http_code} %{content_type}\n" $BASE/api/products
curl -sS "${CURL_TLS[@]}" -o /dev/null -w "internal  -> %{http_code}\n" $BASE/internal/users/1
curl -sS "${CURL_TLS[@]}" -o /dev/null -w "health    -> %{http_code}\n" $BASE/ready
```

Expected: the frontend returns `200 text/html`, `/api/products` returns `200 application/json` (**not** HTML), and `/internal/...` and `/ready` do **not** reach a service (a `404` from the frontend's SPA fallback or another non-service response is acceptable; they must not return service data).

> **If `/api/products` returns HTML**, the `/` rule is winning over the API prefixes. Move the frontend to `spec.defaultBackend` in `ingress.yaml` (and remove the `/` rule), re-apply, and re-test.

Check TLS details:

```bash
openssl s_client -connect "$LB_IP:443" -servername "$SHOP_HOST" -CAfile ~/shopsphere-oci/.tls/rootCA.crt </dev/null 2>/dev/null | grep -E 'Verify return|Protocol|Cipher'
```

Confirm TLS 1.2 or 1.3 and `Verify return code: 0 (ok)`. A plain HTTP request to port 80 must fail (no listener).

### 13.3 The Phase 8 smoke test, through the load balancer

Repeat the Phase 8 section 14.7 flow with `BASE=https://$SHOP_HOST` and `"${CURL_TLS[@]}"` added to each `curl`:

1. Register a customer and log in.
2. Promote an admin (through the DB tunnel), log in again, create a product.
3. Place an order twice with the same `Idempotency-Key` (one order; stock drops once).
4. Over-order (409 with no stock change).
5. Pay (CAPTURED, order PAID), card fields rejected (422).
6. Read notifications.
7. Security negatives: no token (401), customer on admin route (403), role in signup body (422).

### 13.4 The browser

Add `"$LB_IP $SHOP_HOST"` to `/etc/hosts` on your workstation and import `rootCA.crt` into your browser (test only). Open `https://$SHOP_HOST`, register, browse, add to cart and check out.

### 13.5 Zero-downtime rollout test

In one terminal, poll the API:

```bash
while true; do
  curl -s "${CURL_TLS[@]}" -o /dev/null -w "%{http_code} " $BASE/api/products; sleep 0.5
done
```

In another, trigger a rolling restart:

```bash
kubectl -n shopsphere rollout restart deployment/product-service
kubectl -n shopsphere rollout status deployment/product-service
```

Expected: a continuous stream of `200` with no `502` or `503`. Stop the loop with `Ctrl+C`.

✅ **Verify:** TLS verifies, routes reach the right services, the full smoke flow passes, `/internal` is unreachable, and a rolling restart causes no errors.

---

## 14. Network Policies: Verify, then Enforce

### 14.1 Know what your CNI does

`NetworkPolicy` objects are always accepted, but **only enforced** if the cluster's networking plugin supports them. A default flannel overlay does **not** enforce them out of the box. Oracle documents how to add a policy-enforcing plugin for OKE; follow the current version of that guide. If you choose VCN-native pod networking, check which policy engines Oracle supports for it.

### 14.2 Test whether policies are enforced (on a scratch namespace)

```bash
kubectl create namespace np-test
kubectl label namespace np-test pod-security.kubernetes.io/enforce=baseline --overwrite
```

```yaml
# np-test.yaml
apiVersion: v1
kind: Pod
metadata: { name: web, namespace: np-test, labels: { app: web } }
spec:
  containers:
    - name: web
      image: nginxinc/nginx-unprivileged:stable
      ports: [{ containerPort: 8080 }]
---
apiVersion: v1
kind: Pod
metadata: { name: client, namespace: np-test, labels: { app: client } }
spec:
  containers:
    - name: client
      image: busybox:1.36
      command: ["sleep", "3600"]
---
apiVersion: v1
kind: Service
metadata: { name: web, namespace: np-test }
spec:
  selector: { app: web }
  ports: [{ port: 80, targetPort: 8080 }]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: deny-all-ingress, namespace: np-test }
spec:
  podSelector: { matchLabels: { app: web } }
  policyTypes: [Ingress]
```

```bash
kubectl apply -f np-test.yaml
kubectl -n np-test wait --for=condition=Ready pod/web pod/client --timeout=120s
kubectl -n np-test exec client -- wget -qO- -T 3 http://web
```

| Result | Meaning |
|---|---|
| The request **times out** | Policies **are enforced**: continue to 14.3 |
| An HTML page is returned | Policies are **not** enforced. Install an enforcing plugin first (14.1). Enabling the chart policies now would give a false sense of security |

```bash
kubectl delete namespace np-test
```

### 14.3 Enable the ShopSphere policies

Only after enforcement is proven:

```bash
cd ~/shopsphere-oci/kubernetes
helm upgrade --install shopsphere-platform helm-charts/shopsphere-platform \
  -n shopsphere --set networkPolicy.enabled=true --atomic --timeout 2m
kubectl -n shopsphere get networkpolicy
```

### 14.4 Re-test everything

| Test | Expected |
|---|---|
| Section 13 smoke test through the load balancer | Still passes |
| Order placement (order → product call) | Works |
| Payment (payment → order call) | Works |
| Notification arrives (order → RabbitMQ → notification → user lookup) | Works |
| A pod in the namespace reaching a service it should not (for example `cart-service` calling `payment-service`) | **Blocked** |
| Any pod reaching RabbitMQ except order and notification | **Blocked** |
| A service reaching a database host outside `10.0.4.0/24` | **Blocked** |

Test a blocked call from a service pod:

```bash
kubectl -n shopsphere exec deploy/cart-service -- python -c \
  "import urllib.request;print(urllib.request.urlopen('http://payment-service:8000/health',timeout=3).read())"
```

Expected: a timeout.

> If something legitimate breaks, read the pod logs for the failing destination, add the minimum rule to the `apps` list in `values.yaml`, and re-deploy. Do not delete `default-deny-all`.

### 14.5 Monitoring and load generators

If you add Prometheus in the `monitoring` namespace, add an ingress rule that lets it scrape the services (metrics port and source namespace). The `load-gen` pod from section 11 needs its own rule if you repeat that test with policies on.

✅ **Verify:** Enforcement was proven on a scratch namespace, the ShopSphere policies are active, the full flow still works, and the forbidden calls are blocked.

---

## 15. Day-2 Operations: Upgrade, Rollback, Zero Downtime

### 15.1 Release a new image

1. Build and push a new immutable tag (Phase 8, section 16).
2. Deploy it:

```bash
cd ~/shopsphere-oci/kubernetes
helm upgrade --install order-service helm-charts/shopsphere-service -n shopsphere \
  -f values/common.yaml -f values/order-service.yaml \
  --set image.tag=v0.1.1 \
  --atomic --timeout 5m --history-max 10
```

3. Watch it (`kubectl -n shopsphere rollout status deployment/order-service`), run the smoke test, update `values/order-service.yaml` with the new tag or digest, and commit.

### 15.2 Prove automatic rollback

```bash
helm upgrade order-service helm-charts/shopsphere-service -n shopsphere \
  -f values/common.yaml -f values/order-service.yaml \
  --set image.tag=v9.9.9-does-not-exist \
  --atomic --timeout 2m
```

Expected: the new pod cannot pull its image, the release fails after the timeout, and Helm **rolls back** automatically. `kubectl get pods` shows the old pods still serving.

```bash
helm history order-service -n shopsphere
```

### 15.3 Manual rollback

```bash
helm history order-service -n shopsphere
helm rollback order-service <REVISION> -n shopsphere --wait --timeout 5m
```

### 15.4 Changing configuration or secrets

- **A plain environment variable:** change it in the values file and `helm upgrade`.
- **A secret value (for example a rotated DB password):** update the Kubernetes secret, then restart the deployment (environment variables are read at start-up):

```bash
kubectl -n shopsphere rollout restart deployment/order-service
```

- **JWT keys:** rotating them invalidates all issued access tokens (they last 15 minutes). Replace `jwt-private` and `jwt-public` together, then restart **all six** services.

### 15.5 Node maintenance

Pod disruption budgets keep one replica running during a drain. Practice on one node when RabbitMQ downtime is acceptable (it is a single replica):

```bash
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data --dry-run=server
```

Read the output before doing a real drain. Remember that RabbitMQ's volume is in one availability domain.

### 15.6 Kubernetes upgrades

Upgrade the control plane first, then the node pools (Phase 5, section 12.3). Before an upgrade, run `helm template` for each chart against the target version, check for removed APIs, and confirm every `Deployment` has a PDB so drains stay safe.

✅ **Verify:** A bad release rolled back by itself, a manual rollback works, and the secret-rotation and restart steps are in your runbook.

---

## 16. Validation Checklist

| # | Check | Done |
|---|---|---|
| 1 | Bastion tunnel and kubeconfig work; correct cluster context confirmed | ☐ |
| 2 | Namespaces `shopsphere` and `monitoring` created (no `argocd` yet) | ☐ |
| 3 | Pod Security `enforce=restricted` on `shopsphere`; a non-compliant pod was rejected | ☐ |
| 4 | ResourceQuota and LimitRange present | ☐ |
| 5 | All secrets created by hand from RAM-backed files; no secrets in Git or shell history | ☐ |
| 6 | RabbitMQ `1/1 Running` with a bound 50Gi PVC | ☐ |
| 7 | One reusable chart; seven releases with immutable tags (or digests) | ☐ |
| 8 | `helm lint` clean; `latest` tag rejected by the chart | ☐ |
| 9 | Every Deployment fully available; no restarts; HPAs and PDBs present | ☐ |
| 10 | Pods run non-root, read-only root filesystem, dropped capabilities | ☐ |
| 11 | `/health` liveness and `/ready` readiness probes in use | ☐ |
| 12 | Phase 8 smoke flow passes through a port-forward | ☐ |
| 13 | Metrics work; HPA scaled up under load and back down | ☐ |
| 14 | Requests and limits tuned from measured data and recorded in the ADR | ☐ |
| 15 | IAM policy, cert-manager and Native Ingress Controller installed | ☐ |
| 16 | Load balancer created in the LB subnet with the NSG; 443 source restricted while testing | ☐ |
| 17 | HTTPS works with a verified certificate; TLS 1.2 or 1.3 only; port 80 closed | ☐ |
| 18 | API routes return JSON; `/` returns the frontend; `/internal` unreachable | ☐ |
| 19 | Smoke flow passes through the load balancer and in a browser | ☐ |
| 20 | Rolling restart causes zero errors | ☐ |
| 21 | Network policy enforcement proven, then enabled; forbidden paths blocked | ☐ |
| 22 | Bad release rolled back automatically; manual rollback tested | ☐ |
| 23 | Certificate renewal date, secret rotation steps and cost review recorded | ☐ |
| 24 | ADR `0008-kubernetes-deployment.md` committed | ☐ |

---

## 17. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Unable to connect to the server` | Bastion session expired or tunnel closed | Create a new session, reopen the tunnel, check `KUBECONFIG` |
| `helm` error: `Kubernetes cluster unreachable` | Same as above | Same |
| `Error: INSTALLATION FAILED: ... image.tag is required` | No tag set | Add `--set image.tag=<tag>` |
| `the 'latest' tag is not allowed` | Intended guard | Use an immutable tag |
| `ImagePullBackOff` | Wrong registry in `common.yaml`, missing `ocir-secret`, wrong tag, or no path to OCIR | `kubectl describe pod`; check the image string, secret and the service gateway route |
| `exec format error` | Image architecture does not match the node | Use the multi-arch image (Phase 8) |
| `CrashLoopBackOff` | Missing environment or secret key, bad DB credentials | `kubectl logs --previous`; compare secret keys with the Settings fields |
| `0/1 Ready` with `/ready` = 503 | Database unreachable | Check the DB NSG or security list for the worker subnet, the user's host pattern, and the secret values |
| `OOMKilled` | Memory limit too low | Raise the limit based on measurements |
| `Pending` with `exceeded quota` | Namespace quota too small | Raise the quota deliberately in the platform values |
| Pod rejected: violates PodSecurity | Missing security context in a custom manifest | Add `runAsNonRoot`, seccomp, dropped capabilities |
| `FailedMount` for a secret | Secret missing or misnamed | Check the names in section 4 |
| JWT file `permission denied` | `fsGroup` or file mode changed | Keep `runAsUser`, `fsGroup` and `defaultMode: 0440` aligned |
| HPA `<unknown>` | No metrics, or no CPU requests | Section 11.1; keep requests set |
| New pods `Pending` during HPA growth | No node capacity | Enable the cluster autoscaler or add nodes |
| RabbitMQ `0/1` | PVC `Pending` (class or quota) or a start-up failure | `kubectl describe pvc` and pod; check the `shopsphere-block` class and the CSI policy (Phase 7, section 14.3) |
| IngressClass has no `.../id` annotation | Controller not running, or missing IAM permission | `kubectl logs -n native-ingress-controller-system deploy/...`; compare the policy with Oracle's list |
| Load balancer backends unhealthy | Worker NSG or node ports blocked; wrong health path | Check the LB NSG egress and worker NSG ingress on 30000-32767, and `/health` |
| Ingress events: protocol or annotation conflict | Annotations disagree between Ingress objects | `kubectl describe ingress`; align them |
| HTTPS handshake error | Wrong host or certificate | Use `--resolve` with the exact host; check `tls.hosts` and the certificate's SAN |
| `502 Bad Gateway` from the load balancer | Backend TLS still enabled, or backend unhealthy | Confirm `backend-tls-enabled: "false"`; check backend health |
| `/api/...` returns the frontend HTML | Route precedence | Make the frontend the `defaultBackend` (section 13.2) |
| Services work in the cluster but not via the LB | NodePort type missing (flannel) | Set `service.type: NodePort` and re-deploy |
| Everything breaks after enabling network policies | A needed path is missing | Read logs for the blocked destination; add the minimum rule |
| `helm upgrade` shows `another operation is in progress` | An earlier failed operation | `helm history`; `helm rollback` to the last good revision |
| `Metrics API not available` | Metrics server missing or unhealthy | Section 11.1 |

---

## 18. Pitfalls and Hardening Checklist

### Pitfalls

1. **Choosing a retired ingress controller** (ingress-nginx) for new work.
2. **Rewriting paths** so `/api/products` becomes `/`.
3. **Mutable tags** (`latest`) in manifests.
4. **Readiness and liveness both on a dependency check**, causing restart storms when the database blips.
5. **No requests**, which breaks scheduling, HPA and the autoscaler.
6. **CPU limits that throttle** services under load.
7. **Setting `replicas` in a Deployment that has an HPA**, which resets scaling on every upgrade.
8. **Secrets in Git, in shell history, or created with `--from-literal`** of real values.
9. **Network policies that look active but are not enforced.**
10. **Exposing the application before TLS, rate limits and testing** (a wide-open `0.0.0.0/0` rule on 443).
11. **Forgetting that imported certificates do not rotate.**
12. **Leaving a 50 GB `Retain` volume and a billable load balancer** after experiments.
13. **Giving every pod an API token** it never uses.
14. **Rotating JWT keys without restarting every service.**
15. **Deploying the frontend before the backends**, so nginx cannot resolve the service names.

### Hardening checklist

- [ ] Pod Security `restricted` enforced; every workload non-root, read-only root filesystem, no privilege escalation, capabilities dropped, seccomp default
- [ ] Namespace quota and limit range in place; sized from measurements
- [ ] Images pinned by tag **and** digest; sources are your private OCIR repositories
- [ ] Probes split: liveness `/health`, readiness `/ready`, plus a startup probe
- [ ] PDBs and topology spread on every multi-replica workload; HPAs with scale-down stabilisation
- [ ] `automountServiceAccountToken: false` everywhere except where workload identity needs it
- [ ] Secrets created from RAM-backed files, restricted by RBAC; encryption at rest and Vault-backed secrets planned
- [ ] Only `/api/*` and `/` routed publicly; `/internal` never routed; internal token required
- [ ] TLS 1.2 and 1.3 only at the load balancer; certificate renewal scheduled
- [ ] Load balancer NSG rule for 443 restricted until launch; WAF with rate limiting for login before opening wide
- [ ] Network policies enforced (proven), default-deny plus explicit allows
- [ ] `--atomic` on every release; rollback tested; history kept
- [ ] Cluster autoscaler configured; upgrade plan documented
- [ ] Budget alerts cover the load balancer, volumes and nodes
- [ ] ADR `0008-kubernetes-deployment.md` records decisions, measured sizes and open risks

---

## 19. Clean Up and Next Steps

### 19.1 Temporary items

```bash
kubectl -n shopsphere delete pod load-gen --ignore-not-found
kubectl delete namespace np-test --ignore-not-found
rm -f ~/shopsphere-oci/.tls/*.key ~/shopsphere-oci/.tls/*.csr ~/shopsphere-oci/.tls/*.srl
```

Close and delete the Bastion session when you finish, and make sure `.tls/`, `.keys/` and your notes file are git-ignored.

### 19.2 Keep these

Releases, secrets, the load balancer, the IngressClass, the policies and the platform chart stay. Commit `kubernetes/helm-charts`, `kubernetes/values` and `kubernetes/ingress` (without secrets).

### 19.3 If you tear things down later (cost control)

1. Delete the `Ingress`, then the `IngressClass` (delete protection keeps the load balancer unless you remove that annotation).
2. Delete certificates the controller created in the OCI **Certificates** service.
3. `helm uninstall` the releases.
4. For RabbitMQ: delete the PVC, then the leftover **PV** and the **block volume** (the class retains it).
5. Review **Cost Analysis** for the load balancer and volumes.

### 19.4 What the next phase needs from this one

| Item | Source |
|---|---|
| A running, observable application on OKE | Sections 9 to 13 |
| `monitoring` namespace | Section 3.2 |
| Release names, labels and Service names | Sections 7 and 8 |
| Prometheus scrape rules in the network policies | Section 14.5 |
| A Git repository of charts and values for GitOps (Argo CD creates its own namespace then) | `kubernetes/` |

---

## Phase 9 Completion Target

✅ Helm is installed and pointed at the right cluster; namespaces are in place with **Pod Security enforced**, a **quota** and **limit range**.

✅ **One reusable Helm chart** deploys the frontend and six services as seven releases, with immutable image references, split liveness and readiness probes, non-root read-only containers, PDBs and HPAs. RabbitMQ runs from a small chart with a persistent volume.

✅ The application is served through an **OCI load balancer with TLS** created by the **OCI Native Ingress Controller**, routing only `/api/*` and `/`, with the load balancer NSG restricted while testing and a WAF plan for rate limiting.

✅ **Network policies** were proven to be enforced before they were enabled.

✅ The whole ShopSphere stack passes the Phase 8 smoke tests on OKE, survives a rolling restart with no errors, and rolls back automatically from a bad release.

*End of Phase 9 (Manual). Next: **[Phase 10](./Phase-10.md)** – CI/CD (GitHub Actions) & GitOps (Argo CD).*
