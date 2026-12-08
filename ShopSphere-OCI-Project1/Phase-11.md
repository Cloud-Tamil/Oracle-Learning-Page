# Phase 11 (Manual) – Production Security Hardening (Vault, ESO & WAF)

Phases 1–10 built a working, automated ShopSphere platform. Phase 11 hardens every layer for real traffic and real data: **least-privilege OCI IAM** (human groups + machine dynamic groups & workload identity), **OCI Vault** so secrets never touch Git or shell history, **External Secrets Operator (ESO)** with automated rotation, **end-to-end TLS**, **OCI WAF**, **restricted container security**, **Kubernetes RBAC**, and **CNI-verified NetworkPolicies** — followed by an auditable validation checklist.

> **Builds on Phases 1 to 10.**
> - Compartments (Phase 1): `Shopsphere` parent → `shopsphere-network`, `shopsphere-security` (Vault, KMS keys, notifications), `shopsphere-platform` (OKE, OCIR), `shopsphere-app` (LB, workloads), `shopsphere-data` (HeatWave, buckets).
> - Network (Phase 3 & 7): VCN `10.0.0.0/16`, LB subnet `10.0.1.0/24` (`shopsphere-lb-nsg`), OKE worker subnet `10.0.2.0/24` (`shopsphere-oke-worker-nsg`), OKE API subnet `10.0.3.0/24`, DB subnet `10.0.4.0/24` (`shopsphere-database-nsg`), Bastion subnet `10.0.5.0/24`.
> - Cluster & Ingress (Phase 5 & 9): Enhanced OKE cluster `shopsphere-oke-cluster`, **OCI Native Ingress Controller** (`ingressClassName: shopsphere-oci`, `cert-manager` add-on), pod labels `app.kubernetes.io/name: <service>`.
> - Secrets inventory (Phase 9): `user-db`, `product-db`, `cart-db`, `order-db`, `payment-db`, `notification-db`, `internal-auth`, `jwt-private`, `jwt-public`, `rabbitmq-auth`, `rabbitmq-client`, `ocir-secret`, `shopsphere-tls`.
> - GitOps (Phase 10): `shopsphere-gitops` and Argo CD reconciling `shopsphere`.

> **How to use this guide:** Work top to bottom, tick each ✅ **Verify**, and keep secret values exclusively inside OCI Vault (never in Git, Helm `values.yaml`, or container images).

---

## Table of Contents

1. [Objective and Layered Defense Design](#1-objective-and-layered-defense-design)
2. [Pre-flight Checks](#2-pre-flight-checks)
3. [Harden OCI IAM Policies and Dynamic Groups](#3-harden-oci-iam-policies-and-dynamic-groups)
4. [Configure OCI Vault, Master Key and Application Secrets](#4-configure-oci-vault-master-key-and-application-secrets)
5. [Integrate Kubernetes with OCI Vault (External Secrets Operator and Workload Identity)](#5-integrate-kubernetes-with-oci-vault-external-secrets-operator-and-workload-identity)
6. [Harden End-to-End TLS (Edge and Internal)](#6-harden-end-to-end-tls-edge-and-internal)
7. [Configure OCI Web Application Firewall (WAF)](#7-configure-oci-web-application-firewall-waf)
8. [Enforce Container Security and Pod Security Standards](#8-enforce-container-security-and-pod-security-standards)
9. [Audit and Lock Down Kubernetes RBAC](#9-audit-and-lock-down-kubernetes-rbac)
10. [Verify and Harden Network Policies](#10-verify-and-harden-network-policies)
11. [Security Validation and Evidence Commands](#11-security-validation-and-evidence-commands)
12. [Validation Checklist](#12-validation-checklist)
13. [Troubleshooting](#13-troubleshooting)
14. [Pitfalls and Hardening Checklist](#14-pitfalls-and-hardening-checklist)

---

## 1. Objective and Layered Defense Design

### 1.1 Defense-in-Depth Architecture

| Layer | Control | Section |
|---|---|---|
| **Cloud Identity (IAM)** | Compartment-scoped human roles + dynamic groups / OKE Workload Identity; no shared admin credentials | Section 3 |
| **Secrets at Rest** | OCI Vault (`shopsphere-vault` in `shopsphere-security`), HSM AES-256 master key, versioned secrets | Section 4 |
| **Secrets in Cluster** | External Secrets Operator (ESO) authenticating via OKE Workload Identity + Stakater Reloader on rotation | Section 5 |
| **Transport (TLS)** | HTTPS only on OCI LB + OCI Native Ingress (`TLSv1.2`/`TLSv1.3`), cert-manager / OCI Certificates, MySQL TLS | Section 6 |
| **Edge Protection (WAF)** | OCI WAF policy attached to `shopsphere-lb` via `IngressClass`, OWASP CRS + login/payment rate limiting | Section 7 |
| **Container & Supply Chain** | Non-root (`10001`/`101`), `readOnlyRootFilesystem: true`, `drop: ["ALL"]`, `RuntimeDefault` seccomp, `restricted` PSS, Trivy + Cosign + digest pinning | Section 8 |
| **Kubernetes Workload Identity** | Dedicated ServiceAccount per service, `automountServiceAccountToken: false`, zero unnecessary RoleBindings | Section 9 |
| **Network Segmentation** | Default-deny Ingress + Egress, explicit service/DNS/DB (`10.0.4.0/24`) allows, CNI enforcement verified + VCN NSGs + Service Gateway | Section 10 |
| **Detection & Verification** | Audit logs, VCN Flow Logs, `gitleaks`, `kubectl auth can-i`, PSS/DB/TLS proof commands | Section 11 |

### 1.2 Corrections to Common Explanations

| Common statement | What this guide does instead, and why |
|---|---|
| "Store all secrets in one `shopsphere-db-password` Vault secret" | Phase 7 created **per-service MySQL users and schemas** (`user-db`..`notification-db`) so a compromise in `product-service` cannot read `payment-service` tables. Store per-service DB credentials, `INTERNAL_TOKEN`, RSA JWT keys (`jwt-private`/`jwt-public`), and RabbitMQ credentials separately in OCI Vault |
| "Add `nginx.ingress.kubernetes.io/force-ssl-redirect` annotations" | `ingress-nginx` was retired in March 2026 and Phase 9 uses the **OCI Native Ingress Controller** (`shopsphere-oci`). Configure TLS protocols on `Ingress` (`oci-native-ingress.oraclecloud.com/listener-ssl-config`), keep port 80 closed in `shopsphere-lb-nsg` (or add an LB HTTP→HTTPS redirect rule), and attach OCI WAF via `IngressClass` |
| "Allow egress to DB CIDR `10.0.2.0/24`" | In Phase 3, `10.0.2.0/24` is the **OKE worker subnet**. MySQL HeatWave lives in **`10.0.4.0/24`** (`shopsphere-db-subnet`). NetworkPolicies must target `10.0.4.0/24:3306` |
| "Match pods with `app: product-service` and allow `app: api-gateway`" | Phase 9 labels pods with `app.kubernetes.io/name: <service>` and routes directly from the OCI LB/frontend to services per the `shopsphere-platform` matrix. Keep selectors consistent or explicitly deploy an API gateway first |
| "Use Workload Identity so you can delete `ocir-secret`" | OKE Workload Identity authenticates **application/operator OCI API calls** (like ESO reading Vault). The **kubelet** still requires `ocir-secret` to pull private OCIR images |
| "Turn on WAF in blocking mode on day one" | Always start WAF rules in **Detect/Log** mode, exercise login/catalog/checkout to clear false positives, then switch to **Block** |
| "Put everything in one `shopsphere` compartment policy" | Phase 1 created 5 child compartments (`network`, `security`, `platform`, `app`, `data`) specifically to minimize blast radius. Scope every IAM statement to the narrowest child compartment |

---

## 2. Pre-flight Checks

| Check | How |
|---|---|
| Connected to **`shopsphere-bastion-vm`** via **PuTTY** (Phase 2) & `kubectl` connected | `kubectl get nodes` directly inside `shopsphere-bastion-vm` *(or local tunnel kubeconfig)* |
| OCI Console admin access | Signed into OCI Console (home region) with `shopsphere-security`, `shopsphere-platform`, and `shopsphere-data` accessible |
| Phase 1 compartment OCIDs recorded | `SHOPSPHERE_SECURITY_COMPARTMENT_OCID`, `SHOPSPHERE_PLATFORM_COMPARTMENT_OCID`, `SHOPSPHERE_DATA_COMPARTMENT_OCID`, `CLUSTER_OCID` |
| Phase 9 & 10 workloads healthy | `kubectl get pods -n shopsphere` and `kubectl get applications -n argocd` |
| `helm` and `gitleaks` (optional) available | `helm version --short` |

✅ **Verify:** OCI Console access, `kubectl`, and `helm` all respond cleanly without auth errors.

---

## 3. Harden OCI IAM Policies and Dynamic Groups

Principle: nobody gets more access than their role needs, and no credential is ever shared across humans, CI, and workloads.

### 3.1 Review and tighten human role groups

Phase 1 created `shopsphere-admins`, `shopsphere-network-admins`, `shopsphere-developers`, `shopsphere-dba`, and `shopsphere-readonly`, and Phase 10 added `shopsphere-ci`. Add a dedicated **`shopsphere-k8s-admins`** group if you want cluster lifecycle separated from full infrastructure administration, and refine your policies by compartment:

| Role / Group | Scope | Least-Privilege Policy |
|---|---|---|
| `shopsphere-admins` (infra admins) | `Shopsphere` | `manage all-resources in compartment Shopsphere` (never tenancy-wide; keep tenancy `Administrators` break-glass only with MFA) |
| `shopsphere-k8s-admins` | `shopsphere-platform`, `shopsphere-network` | `manage cluster-family in compartment shopsphere-platform`, `use virtual-network-family in compartment shopsphere-network`, `read repos in compartment shopsphere-platform` |
| `shopsphere-developers` | `shopsphere-app`, `shopsphere-platform` | `read clusters`, `read repos` in `shopsphere-platform`; **no** DB admin, **no** backup bucket read (Phase 7 amendment), **no** production Vault secret writes |
| `shopsphere-ci` | `shopsphere-platform` | `manage repos in compartment shopsphere-platform` (push + pull images only) |
| `shopsphere-dba` | `shopsphere-data`, `shopsphere-network` | `manage mysql-family` and `manage object-family` in `shopsphere-data`; `use virtual-network-family` in `shopsphere-network` |
| `shopsphere-readonly` (auditors) | `Shopsphere`, tenancy audit | `inspect all-resources in compartment Shopsphere`, `read audit-events in tenancy` |

> **OCI Verb Ladder:** `inspect` < `read` < `use` < `manage`. Pulling images needs `read repos`; pushing needs `manage repos`. Reading Vault secret metadata needs `read secret-family`; reading decrypted secret payloads needs `read secret-bundles` (or `read secret-family` depending on service); encrypting/decrypting with KMS keys directly needs `use keys`.

### 3.2 Machine identities: Dynamic Groups & OKE Workload Identity

Never create a human user + static API key for a cluster node or a pod.

1. **OKE worker nodes dynamic group** (Console → **Identity & Security** → **Domains** → your domain → **Dynamic groups** → `shopsphere-oke-nodes`):

```text
ALL {instance.compartment.id = '<SHOPSPHERE_PLATFORM_COMPARTMENT_OCID>'}
```

Policy (if nodes need OCI Logging / Monitoring / instance-principal access):

```text
Allow dynamic-group shopsphere-oke-nodes to read repos in compartment Shopsphere:shopsphere-platform
Allow dynamic-group shopsphere-oke-nodes to use log-content in compartment Shopsphere:shopsphere-security
```

2. **OKE Workload Identity policy for External Secrets Operator (ESO)** — grants **only** the `eso-vault-sa` ServiceAccount in namespace `shopsphere` on your exact `CLUSTER_OCID` permission to read secrets in `shopsphere-security`:

```text
Allow any-user to read secret-family in compartment Shopsphere:shopsphere-security where all {
  request.principal.type = 'workload',
  request.principal.cluster_id = '<CLUSTER_OCID>',
  request.principal.namespace = 'shopsphere',
  request.principal.service_account = 'eso-vault-sa'
}
Allow any-user to read vaults in compartment Shopsphere:shopsphere-security where all {
  request.principal.type = 'workload',
  request.principal.cluster_id = '<CLUSTER_OCID>',
  request.principal.namespace = 'shopsphere',
  request.principal.service_account = 'eso-vault-sa'
}
Allow any-user to read keys in compartment Shopsphere:shopsphere-security where all {
  request.principal.type = 'workload',
  request.principal.cluster_id = '<CLUSTER_OCID>',
  request.principal.namespace = 'shopsphere',
  request.principal.service_account = 'eso-vault-sa'
}
```

### 3.3 Verify IAM policies (OCI Console — Manual)

1. Open **Menu (☰) → Identity & Security → Policies** — check the **`root`**, **`Shopsphere`**, **`shopsphere-security`**, **`shopsphere-platform`**, and **`shopsphere-network`** compartments.
2. Open **Identity & Security → Domains → Default → Groups** and review every group's membership.

✅ **Verify:** No non-break-glass group has `manage all-resources in tenancy`, `shopsphere-ci` is restricted to `shopsphere-platform` repos, and the Workload Identity policy pins both `cluster_id` and `service_account`.

---

## 4. Configure OCI Vault, Master Key and Application Secrets

### 4.1 Create the Vault (`shopsphere-vault`)

1. Console → **Identity & Security** → **Vault** → select compartment **`shopsphere-security`** → **Create Vault**.
2. Enter:
   - **Name:** `shopsphere-vault`
   - **Vault Type:**
     - **Standard (shared HSM)** for learning/Free Tier budgets.
     - **Virtual Private Vault** (dedicated HSM partition + private endpoint inside your VCN) for regulated production workloads.
3. Click **Create Vault** and wait for **Active**. Record `VAULT_OCID`.

### 4.2 Create the Master Encryption Key

1. Open `shopsphere-vault` → **Master Encryption Keys** → **Create Key**.
2. Enter:
   - **Protection Mode:** `HSM`
   - **Name:** `shopsphere-master-key`
   - **Key Shape Algorithm:** `AES`, **Length:** `256 bits`
   - Enable **Auto-rotation** (e.g. every 180 or 365 days) if supported by your protection mode/tenancy.
3. Record `MASTER_KEY_OCID`.

### 4.3 Store ShopSphere Application Secrets in Vault

Create versioned secrets in `shopsphere-vault` matching the exact keys consumed by Phase 9's Helm chart so no application code changes are required:

| Vault Secret Name | Contents (JSON or string) | Synced K8s Secret |
|---|---|---|
| `shopsphere-user-db` | `{"DB_HOST":"...","DB_PORT":"3306","DB_NAME":"shopsphere_user","DB_USER":"shopsphere_user_svc","DB_PASSWORD":"..."}` | `user-db` |
| `shopsphere-product-db` | `{"DB_HOST":"...","DB_PORT":"3306","DB_NAME":"shopsphere_product","DB_USER":"shopsphere_product_svc","DB_PASSWORD":"..."}` | `product-db` |
| `shopsphere-cart-db` | `{"DB_HOST":"...","DB_PORT":"3306","DB_NAME":"shopsphere_cart","DB_USER":"shopsphere_cart_svc","DB_PASSWORD":"..."}` | `cart-db` |
| `shopsphere-order-db` | `{"DB_HOST":"...","DB_PORT":"3306","DB_NAME":"shopsphere_order","DB_USER":"shopsphere_order_svc","DB_PASSWORD":"..."}` | `order-db` |
| `shopsphere-payment-db` | `{"DB_HOST":"...","DB_PORT":"3306","DB_NAME":"shopsphere_payment","DB_USER":"shopsphere_payment_svc","DB_PASSWORD":"..."}` | `payment-db` |
| `shopsphere-notification-db` | `{"DB_HOST":"...","DB_PORT":"3306","DB_NAME":"shopsphere_notification","DB_USER":"shopsphere_notification_svc","DB_PASSWORD":"..."}` | `notification-db` |
| `shopsphere-internal-token` | Strong random hex (`openssl rand -hex 32`) | `internal-auth` (`INTERNAL_TOKEN`) |
| `shopsphere-jwt-private` | 3072-bit RSA PEM private key (from Phase 9 backup) | `jwt-private` (`jwt_private.pem`) |
| `shopsphere-jwt-public` | Matching RSA PEM public key | `jwt-public` (`jwt_public.pem`) |
| `shopsphere-rabbitmq-auth` | `{"RABBITMQ_DEFAULT_USER":"shopsphere","RABBITMQ_DEFAULT_PASS":"...","RABBITMQ_URL":"amqp://shopsphere:...@rabbitmq:5672/"}` | `rabbitmq-auth` & `rabbitmq-client` |

### Create each secret in OCI Console (Manual Step-by-Step)

1. Open **Menu (☰) → Identity & Security → Vault** (compartment **`shopsphere-security`**) → click **`shopsphere-vault`**.
2. In the left sidebar under **Resources**, click **Secrets** → click **Create Secret**.
3. Repeat for each of the **10 rows** in the table above:

| Field | What to Select / Enter |
|---|---|
| **Create in Compartment** | `shopsphere-security` |
| **Name** | Exact name from the table (e.g. `shopsphere-internal-token`, `shopsphere-user-db`, etc.) |
| **Description** | Short note (e.g. `ShopSphere User Service DB credentials`) |
| **Encryption Key** | Select **`shopsphere-master-key`** |
| **Secret Type Template** | **Manual secret generation** |
| **Secret Contents** | Select **Plain-Text** and paste the exact JSON string, token, or PEM key from the table *(generate a random internal token locally with `openssl rand -hex 32` first)* |

4. Click **Create Secret** and wait ~10 seconds until state turns **Active**.

### 4.4 Secret rotation procedure (OCI Console — Manual)

To rotate any secret with zero downtime:
1. Open **`shopsphere-vault` → Secrets → `<secret-name>`** → click **Create Secret Version**.
2. Paste the new secret value and click **Create Secret Version** (the new version becomes **`CURRENT`**, and the old version becomes **`PREVIOUS`**).
3. Wait for ESO + Reloader to update all pods (or verify pods are healthy with the new credential), then deprecate/revoke the old version if needed.

✅ **Verify (in OCI Console):** Open **`shopsphere-vault` → Secrets** and confirm all 10 ShopSphere secrets are listed in **`Active`** state.

---

## 5. Integrate Kubernetes with OCI Vault (External Secrets Operator and Workload Identity)

Target flow:

```text
OCI Vault (shopsphere-vault)
   │  (over OCI Service Gateway, authenticated via OKE Workload Identity)
   ▼
External Secrets Operator (ESO)  ──►  Native Kubernetes Secrets in `shopsphere`
                                         │  (auto-reloaded on rotation via Reloader)
                                         ▼
                                   ShopSphere Pods (envFrom / read-only volume)
```

### 5.1 Why ESO (vs CSI Driver or Runtime SDK)

| Approach | Pros | Trade-offs |
|---|---|---|
| **Option A — External Secrets Operator (ESO)** *(recommended)* | Syncs Vault → standard K8s Secrets on `refreshInterval`; zero app code changes; works cleanly with `envFrom` and GitOps | Secrets exist in etcd (ensure OKE etcd encryption with OCI KMS is enabled) |
| **Option B — Secrets Store CSI Driver** | Mounts secrets into tmpfs volume without persisting K8s Secret objects | Extra DaemonSet + provider; env vars still require secret syncing |
| **Option C — OCI SDK inside app** | No cluster operator needed | Couples every microservice to OCI SDK and complicates live rotation |

### 5.2 Install External Secrets Operator and Stakater Reloader

```bash
export KUBECONFIG=~/.kube/shopsphere-tunnel.config

helm repo add external-secrets https://charts.external-secrets.io
helm repo add stakater https://stakater.github.io/stakater-charts
helm repo update

helm upgrade --install external-secrets external-secrets/external-secrets \
  -n external-secrets --create-namespace \
  --set installCRDs=true \
  --wait

# Automatically restarts Deployments when an ESO-synced Secret changes after rotation
helm upgrade --install reloader stakater/reloader \
  -n external-secrets \
  --wait
```

> Add annotation `reloader.stakater.com/auto: "true"` to `podAnnotations` (or Deployment metadata) in `shopsphere-service` so rotated Vault secrets trigger a zero-downtime rolling update automatically.

### 5.3 Create the Workload-Identity ServiceAccount and `SecretStore`

Save in `~/shopsphere-oci/kubernetes/security/secretstore-oci-vault.yaml` (safe to commit to Git — contains no secret values):

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: eso-vault-sa
  namespace: shopsphere
---
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: oci-vault
  namespace: shopsphere
spec:
  provider:
    oracle:
      vault: "<VAULT_OCID>"
      region: "<OCI_REGION>"          # e.g. us-ashburn-1 or ap-mumbai-1
      principalType: Workload
      serviceAccountRef:
        name: eso-vault-sa
```

### 5.4 Create `ExternalSecret` manifests

Save in `~/shopsphere-oci/kubernetes/security/externalsecrets.yaml`:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: product-db
  namespace: shopsphere
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: oci-vault
    kind: SecretStore
  target:
    name: product-db
    creationPolicy: Owner
  dataFrom:
    - extract:
        key: shopsphere-product-db
---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: internal-auth
  namespace: shopsphere
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: oci-vault
    kind: SecretStore
  target:
    name: internal-auth
    creationPolicy: Owner
  data:
    - secretKey: INTERNAL_TOKEN
      remoteRef:
        key: shopsphere-internal-token
---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: jwt-private
  namespace: shopsphere
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: oci-vault
    kind: SecretStore
  target:
    name: jwt-private
    creationPolicy: Owner
  data:
    - secretKey: jwt_private.pem
      remoteRef:
        key: shopsphere-jwt-private
---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: jwt-public
  namespace: shopsphere
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: oci-vault
    kind: SecretStore
  target:
    name: jwt-public
    creationPolicy: Owner
  data:
    - secretKey: jwt_public.pem
      remoteRef:
        key: shopsphere-jwt-public
```

Create matching `ExternalSecret` objects for `user-db`, `cart-db`, `order-db`, `payment-db`, `notification-db`, `rabbitmq-auth`, and `rabbitmq-client`.

> **Migrating from Phase 9 manual secrets:** Delete the old hand-created secret (or set `creationPolicy: Merge` during cutover, then switch to `Owner`), apply the `ExternalSecret`, and confirm `STATUS: SecretSynced`.

```bash
kubectl apply -f ~/shopsphere-oci/kubernetes/security/secretstore-oci-vault.yaml
kubectl apply -f ~/shopsphere-oci/kubernetes/security/externalsecrets.yaml
kubectl -n shopsphere get secretstore,externalsecrets
```

✅ **Verify:** `SecretStore/oci-vault` reports `Valid` / `Ready=True` and every `ExternalSecret` reports `SecretSynced` with zero static OCI credentials stored in the cluster.

---

## 6. Harden End-to-End TLS (Edge and Internal)

Target flow:

```text
Customer ──► HTTPS (TLS 1.2/1.3) ──► OCI WAF ──► OCI Load Balancer (shopsphere-lb)
                                                      │
                                                      ▼  OKE Native Ingress (shopsphere-oci)
                                               ShopSphere Services
                                                      │  TLS (REQUIRED)
                                                      ▼
                                               MySQL HeatWave (10.0.4.0/24)
```

### 6.1 Replace the Phase 9 test CA with a trusted certificate

In Phase 9 section 12.6 you used a self-signed test CA (`shopsphere-tls`). For production with a real domain (`shopsphere.example.com`):

- **Path A — `cert-manager` + Let's Encrypt (automated renewal):** Phase 9 already enabled the OKE **Cert Manager** add-on. Create a `ClusterIssuer` using ACME **DNS-01** (OCI DNS webhook — works even before opening port 80) and a `Certificate` resource targeting `secretName: shopsphere-tls` in namespace `shopsphere`. The OCI Native Ingress Controller detects Secret renewals and updates the OCI Certificates service automatically.
- **Path B — OCI Certificates Service:** Import a CA-signed certificate or manage it in OCI Certificates and attach it directly to the LB HTTPS listener. Set a calendar + OCI Monitoring alert on `NotAfter` (< 30 days).

### 6.2 Harden the OCI Native Ingress TLS settings

In `~/shopsphere-oci/kubernetes/ingress/ingress.yaml`, enforce modern TLS and strict ciphers (note: `ingress-nginx` annotations are **not** used because Phase 9 uses the OCI Native Ingress Controller):

```yaml
metadata:
  name: shopsphere
  namespace: shopsphere
  annotations:
    oci-native-ingress.oraclecloud.com/https-listener-port: "443"
    oci-native-ingress.oraclecloud.com/listener-ssl-config: >-
      {"protocols":["TLSv1.2","TLSv1.3"],"cipherSuiteName":"oci-modern-ssl-cipher-suite-v1"}
    oci-native-ingress.oraclecloud.com/backend-tls-enabled: "false"
```

### 6.3 Enforce HTTPS-only & security headers

1. **Port 80 handling:** Either keep port 80 **closed** in `shopsphere-lb-nsg` (Phase 9 default) or add an OCI Load Balancer **Rule Set** on a port-80 listener that issues a `301` redirect to `https://{host}:443{path}{query}`.
2. **Security headers (HSTS, CSP, X-Content-Type-Options):** Add an OCI Load Balancer **Response Header Rule Set** (and/or `frontend/nginx.conf` headers):
   - `Strict-Transport-Security: max-age=31536000; includeSubDomains` *(enable only after verifying valid CA-signed TLS!)*
   - `X-Content-Type-Options: nosniff`
   - `X-Frame-Options: DENY`
   - `Referrer-Policy: strict-origin-when-cross-origin`
3. **Internal TLS:**
   - **MySQL HeatWave:** Phase 7 & 8 already require TLS (`ssl_mode=REQUIRED` / HeatWave default TLS). Confirm with `SHOW STATUS LIKE 'Ssl_cipher';`.
   - **RabbitMQ:** For multi-node or regulated production, enable TLS listener on port `5671` with a cert-manager certificate and update `RABBITMQ_URL` to `amqps://...`.

### 6.4 Verify TLS

```bash
curl -vI "https://${SHOP_HOST}" 2>&1 | grep -E "SSL connection|subject:|issuer:|Strict-Transport-Security"
openssl s_client -connect "${SHOP_HOST}:443" -servername "${SHOP_HOST}" </dev/null 2>/dev/null \
  | grep -E "Protocol|Cipher|Verify return code"
```

✅ **Verify:** Only TLS 1.2/1.3 negotiates, certificate chain verifies with `0 (ok)`, plain HTTP is rejected or redirected 301 to HTTPS, and SSL Labs scores **A** / **A+**.

---

## 7. Configure OCI Web Application Firewall (WAF)

OCI WAF inspects HTTP(S) traffic at the Load Balancer before requests ever reach OKE. (Note: WAF is a paid OCI service; check pricing and budget alerts before enabling.)

### 7.1 Create the WAF policy

1. Console → **Identity & Security** → **Web Application Firewall** → **Policies** → compartment **`shopsphere-security`** → **Create WAF policy**.
2. **Name:** `shopsphere-waf-policy`.
3. **Request Rate Limiting** (protects auth and checkout endpoints):
   - Rule `limit-login`: Path starts with `/api/users/login` → max **20 requests / 60s** per client IP → action **Detect** first (later **Return 429**).
   - Rule `limit-payments`: Path starts with `/api/payments` → max **30 requests / 60s** per client IP → action **Detect** first.
   - Rule `limit-api-general`: Path starts with `/api/` → max **300 requests / 60s** per client IP.
4. **Request Protection (OWASP Core Rule Set):**
   - Enable managed protection capabilities for **SQL Injection**, **Cross-Site Scripting (XSS)**, **Local/Remote File Inclusion**, and **HTTP Protocol Violations**.
   - Start with action **`Check` (log-only)**!
5. **Access Control:** Optional geo-blocking or IP allowlist/denylist rules + request body size limits.
6. Copy the resulting **`WAF_POLICY_OCID`**.

### 7.2 Attach WAF to `shopsphere-lb` via `IngressClass`

Update `~/shopsphere-oci/kubernetes/ingress/ingressclass.yaml` (Phase 9 section 12.9 already prepared this annotation):

```yaml
metadata:
  name: shopsphere-oci
  annotations:
    oci-native-ingress.oraclecloud.com/waf-policy-ocid: "<WAF_POLICY_OCID>"
```

```bash
kubectl apply -f ~/shopsphere-oci/kubernetes/ingress/ingressclass.yaml
```

### 7.3 Tune in Detect mode, then enforce

1. Run the full ShopSphere user journey (register, login, browse products, add to cart, checkout, payment) and inspect WAF logs in OCI Logging (Phase 12).
2. Confirm **zero false positives** on valid JSON API payloads.
3. Switch verified rules from `Check` to **`Block` (403 / 429)**.
4. Test blocking safely against your own domain:

```bash
# SQLi probe — expect HTTP 403 once enforced
curl -sS -o /dev/null -w "SQLi test -> %{http_code}\n" \
  "https://${SHOP_HOST}/api/products?search=%27%20OR%201=1--"

# Path traversal probe — expect HTTP 403 once enforced
curl -sS -o /dev/null -w "Traversal -> %{http_code}\n" \
  "https://${SHOP_HOST}/api/products/..%2F..%2Fetc%2Fpasswd"
```

✅ **Verify:** Legitimate ShopSphere flows succeed (200/201), crafted SQLi/traversal probes return `403`, and WAF events appear in OCI Logging.

---

## 8. Enforce Container Security and Pod Security Standards

### 8.1 Pod & Container `securityContext` baseline (verified against Phase 9)

Phase 9's `shopsphere-service` Helm chart already implements the restricted security profile. Verify every Deployment in `shopsphere` carries **both** pod-level and container-level controls:

```yaml
spec:
  automountServiceAccountToken: false
  securityContext:                       # Pod-level
    runAsNonRoot: true
    runAsUser: 10001                     # 101 for frontend (nginx-unprivileged)
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: "<OCIR_HOST>/<OCIR_NS>/shopsphere-product-service:git-a1b2c3d@sha256:..."
      securityContext:                   # Container-level
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: tmp-0
          mountPath: /tmp
  volumes:
    - name: tmp-0
      emptyDir: {}
```

### 8.2 Upgrade Pod Security Admission from `warn` to `enforce=restricted`

Phase 9 started with `warn=restricted` and `audit=restricted`. Now lock the namespace so Kubernetes rejects any privileged, root, `hostPath`, or `hostNetwork` pod at admission time:

```bash
kubectl label namespace shopsphere \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted \
  --overwrite

# Test that admission enforcement actually blocks an insecure pod
kubectl -n shopsphere run pss-test --image=busybox:1.36 --restart=Never \
  --overrides='{"spec":{"containers":[{"name":"pss-test","image":"busybox:1.36","securityContext":{"privileged":true}}]}}'
# Expected: Error from server (Forbidden): violates PodSecurity "restricted:latest"
```

### 8.3 Supply-chain controls beyond YAML

- **Minimal base images:** `python:3.12-slim` / `nginx-unprivileged` (Phase 8); consider distroless for minimal CVE footprint.
- **Hashed dependencies:** `pip-compile --generate-hashes` + `pip install --require-hashes` (Phase 8).
- **Scheduled registry rescanning:** Trivy in CI (Phase 10) plus a weekly GitHub Actions cron workflow scanning deployed OCIR digests for newly disclosed CVEs.
- **Image signing & admission verification (optional advanced):** Sign images in CI with `cosign` and enforce signatures in OKE using Kyverno (`ClusterPolicy` verifying `cosign` public key / OIDC identity).
- **Digest pinning:** Deploy `@sha256:...` digests written by Phase 10 CI so a moved tag can never alter running workloads.

✅ **Verify:** `shopsphere` namespace has `enforce=restricted`, the privileged test pod is rejected with `Forbidden`, and all production pods run non-root with read-only root filesystems.

---

## 9. Audit and Lock Down Kubernetes RBAC

Principle: every workload gets a dedicated `ServiceAccount` with `automountServiceAccountToken: false` and **zero** Kubernetes API permissions unless explicitly required.

### 9.1 Dedicated ServiceAccounts (Phase 9 alignment)

- Application microservices (`user-service`, `product-sa`, `cart-service`, `order-service`, `payment-service`, `notification-service`, `frontend`) do **not** call the Kubernetes API. Their `ServiceAccount` has `automountServiceAccountToken: false` and **no** `RoleBinding`.
- Only `eso-vault-sa` (for External Secrets Operator) needs Workload Identity mapping — and it has **no** cluster-admin or cross-namespace K8s RBAC either.
- Never use the `default` ServiceAccount for application workloads, and never bind `cluster-admin`, `admin`, or `edit` to any app ServiceAccount.

### 9.2 Example narrow `Role` (only if a future component genuinely needs K8s API reads)

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: product-config-reader
  namespace: shopsphere
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    resourceNames: ["product-service-config"]   # Specific object only, never "*"
    verbs: ["get"]
```

### 9.3 Audit effective permissions of every ServiceAccount

```bash
kubectl -n shopsphere get serviceaccounts
kubectl -n shopsphere get rolebindings

# Verify an app SA has zero unintended Kubernetes API permissions
kubectl auth can-i --list \
  --as=system:serviceaccount:shopsphere:product-sa -n shopsphere
```

Expected: only basic self-subject-review capabilities — **no** access to `secrets`, `pods`, `deployments`, or `*`.

✅ **Verify:** No application pod uses the `default` SA, `automountServiceAccountToken` is `false` across all app pods, and `kubectl auth can-i --list` shows zero excess permissions.

---

## 10. Verify and Harden Network Policies

### 10.1 Confirm CNI enforcement first

> **Critical OKE caveat:** Kubernetes always accepts `NetworkPolicy` objects, even when the CNI silently ignores them! Standard Flannel overlay does **not** enforce `NetworkPolicy` without a policy engine (Calico/Cilium). OKE's VCN-Native CNI supports `NetworkPolicy` (verify Oracle's current OKE CNI/Cilium/Calico support). Always prove enforcement with Phase 9 section 14.2's scratch-namespace timeout test before trusting any policy.

### 10.2 Default-deny + explicit allow architecture

Phase 9's `shopsphere-platform` chart deploys:
1. **`default-deny-all`** (blocks all Ingress and Egress in `shopsphere` by default).
2. **`allow-dns`** (egress UDP/TCP 53 to `kube-system` `k8s-app: kube-dns` — omitting DNS egress is the #1 NetworkPolicy outage).
3. **Per-service Ingress & Egress policies** using Phase 9's exact labels (`app.kubernetes.io/name: <service>`) and Phase 3's exact DB CIDR **`10.0.4.0/24:3306`**.

Example hardened policy for `product-service` (matching Phase 9 + Phase 12 Prometheus scrape readiness):

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: product-service
  namespace: shopsphere
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: product-service
  policyTypes: [Ingress, Egress]
  ingress:
    # Allowed callers: OCI LB/worker NodePort health checks, frontend, order-service
    - from:
        - ipBlock: { cidr: 10.0.1.0/24 }        # shopsphere-lb-subnet
        - ipBlock: { cidr: 10.0.2.0/24 }        # shopsphere-oke-worker-subnet (Flannel NodePort SNAT)
        - podSelector: { matchLabels: { app.kubernetes.io/name: frontend } }
        - podSelector: { matchLabels: { app.kubernetes.io/name: order-service } }
      ports:
        - { protocol: TCP, port: 8000 }
    # Prometheus scraper in `monitoring` namespace (Phase 12)
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring
      ports:
        - { protocol: TCP, port: 8000 }
  egress:
    # MySQL HeatWave in shopsphere-db-subnet (Phase 3 & 7)
    - to:
        - ipBlock: { cidr: 10.0.4.0/24 }
      ports:
        - { protocol: TCP, port: 3306 }
    # Optional: OCI Object Storage / Vault HTTPS via OCI Service Gateway (no public internet)
    # Only include for pods that actually call OCI APIs (e.g. product-service for shopsphere-assets)
    - to:
        - ipBlock: { cidr: 0.0.0.0/0 }
      ports:
        - { protocol: TCP, port: 443 }
```

### 10.3 Layer with VCN NSGs and Service Gateway

- **VCN Layer (Phase 3):** `shopsphere-lb-nsg`, `shopsphere-oke-worker-nsg`, and `shopsphere-database-nsg` enforce L4 boundaries outside the cluster.
- **OCI Service Gateway (Phase 3):** Route traffic to **OCIR**, **OCI Vault**, and **OCI Object Storage** through the Service Gateway (`All <region> Services in Oracle Services Network`) so nodes and pods never traverse the public internet to pull images or fetch secrets.

✅ **Verify:** CNI enforcement is proven, `kubectl -n shopsphere get networkpolicies` lists `default-deny-all`, `allow-dns`, and per-service policies, unauthorized cross-pod curls time out (e.g. `cart-service` → `payment-service`), and legitimate ShopSphere checkout still passes end to end.

---

## 11. Security Validation and Evidence Commands

Run every check below and save the output to your audit log (`~/shopsphere-oci/docs/phase10-evidence.txt`, git-ignored):

```bash
export KUBECONFIG=~/.kube/shopsphere-tunnel.config

# 1. Pod & NetworkPolicy inventory
kubectl get pods -n shopsphere
kubectl get networkpolicies -n shopsphere
kubectl get serviceaccounts,rolebindings -n shopsphere

# 2. Verify Pod Security Admission is enforcing `restricted`
kubectl get ns shopsphere --show-labels

# 3. Verify every container runs non-root, read-only root FS, no privilege escalation, no caps
kubectl get pods -n shopsphere -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}podSC={.spec.securityContext}{"\t"}ctrSC={.spec.containers[*].securityContext}{"\n"}{end}'

# 4. Confirm ZERO privileged pods across the namespace
kubectl get pods -n shopsphere -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}privileged={.spec.containers[*].securityContext.privileged}{"\n"}{end}'

# 5. Confirm zero excess RBAC permissions on app ServiceAccounts
for sa in user-service product-sa cart-service order-service payment-service notification-service frontend; do
  echo "=== SA: $sa ==="
  kubectl auth can-i --list --as="system:serviceaccount:shopsphere:${sa}" -n shopsphere | head -n 10
done

# 6. Confirm ESO secrets are synced and no stray manual secrets remain
kubectl get externalsecrets,secrets -n shopsphere

# 7. Confirm images are pinned to immutable tags / digests (no `latest`)
kubectl get pods -n shopsphere -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[*].image}{"\n"}{end}'

# 8. Confirm TLS 1.2+ and valid certificate chain
curl -vI "https://${SHOP_HOST}" 2>&1 | grep -E "SSL|subject|issuer|Strict-Transport-Security"

# 9. Confirm no secrets in Git repos
gitleaks detect --source ~/shopsphere --verbose
gitleaks detect --source ~/shopsphere-oci --verbose
gitleaks detect --source ~/shopsphere-gitops --verbose

```

**OCI Console Manual Verification Checks (#10 & #11):**
- **#10 Confirm MySQL HeatWave has NO public IP:** Open **Databases → HeatWave MySQL → DB Systems** (compartment **`shopsphere-data`**) → click **`shopsphere-mysql`** → verify **Subnet** is `shopsphere-db-subnet` (`10.0.4.0/24`), **Private IP** is assigned, and **no public endpoint** exists.
- **#11 Confirm OCI Audit events are flowing:** Open **Observability & Management → Logging → Audit** → select compartment **`Shopsphere`** and time range **Last 1 hour** → verify recent control-plane events appear.

### Additional Production Checks to Plan For

- **Runtime threat detection:** Deploy **Falco** (or OCI Cloud Guard Container Security) to alert on unexpected shell spawns inside containers or unexpected outbound connections.
- **Break-glass drill:** Document and test the offline emergency tenancy-admin recovery route (MFA + audit alert) so least privilege never turns into a self-lockout during an outage.
- **Backup restore proof:** Verified in Phase 13 (a backup in `shopsphere-backups` isn't proven until restored).

---

## 12. Validation Checklist

| # | Check | What "Good" Looks Like | Done |
|---|---|---|---|
| 1 | No public database access | HeatWave in `10.0.4.0/24`, no public IP, port 3306 open only to `10.0.2.0/24` & `10.0.5.0/24` | ☐ |
| 2 | No committed credentials | Zero findings from `gitleaks` across all 3 repos; `.env*` & keys git-ignored | ☐ |
| 3 | Scoped OCI IAM + dynamic groups | Distinct role groups per compartment; Workload Identity for ESO & Ingress; no tenancy-wide `manage` | ☐ |
| 4 | OCI Vault + ESO active | All app secrets in `shopsphere-vault` (HSM key); `ExternalSecret` = `SecretSynced`; Reloader active | ☐ |
| 5 | End-to-end TLS enabled | HTTPS only, TLS 1.2/1.3, valid cert, HSTS, MySQL TLS active | ☐ |
| 6 | OCI WAF tuned & enforced | OWASP CRS + login/payment rate limits attached via `IngressClass`; false positives cleared; SQLi returns 403 | ☐ |
| 7 | Restricted container security | `enforce=restricted` PSS on `shopsphere`; non-root, read-only FS, `drop: ALL`, `RuntimeDefault` seccomp, no privileged pods | ☐ |
| 8 | Minimal Kubernetes RBAC | Per-service SAs, `automountServiceAccountToken: false`, zero excess `can-i` permissions | ☐ |
| 9 | Enforced NetworkPolicies | CNI enforcement proven; `default-deny-all` + `allow-dns` + explicit per-service rules (`10.0.4.0/24:3306`) | ☐ |
| 10 | Audit & security logging active | OCI Audit events, Cloud Guard, and VCN Flow Logs enabled (expanded in Phase 12) | ☐ |

---

## 13. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ExternalSecret` shows `SecretSyncedError` / `404 NotAuthorizedOrNotFound` | Workload Identity IAM policy missing `cluster_id`, wrong namespace/SA name, or wrong `VAULT_OCID` | Verify `eso-vault-sa` name, namespace `shopsphere`, `CLUSTER_OCID`, and policy statements in section 3.2 |
| Pod fails with `Read-only file system` | App or nginx writes to a path without an `emptyDir` mount | Check `kubectl logs` for the exact path and add it to `tmpDirs` in the Helm values file |
| Pod rejected by API server with `violates PodSecurity "restricted"` | Missing `seccompProfile: RuntimeDefault`, `drop: ["ALL"]`, or numeric `runAsUser` | Verify both pod-level and container-level `securityContext` blocks in `shopsphere-service` |
| Every service times out after enabling NetworkPolicies | `allow-dns` policy missing or `kube-dns` labels don't match | Confirm `kube-system` has label `kubernetes.io/metadata.name: kube-system` and DNS pods have `k8s-app: kube-dns` |
| WAF returns `403` on valid checkout requests | False positive in OWASP CRS on a JSON field or header | Inspect WAF log rule ID in OCI Logging, add a targeted exclusion for that path/rule, re-test |
| Rotated Vault secret does not take effect in running pods | `refreshInterval` hasn't elapsed yet or Reloader annotation missing | Annotate Deployment with `reloader.stakater.com/auto: "true"` or run `kubectl -n shopsphere rollout restart deployment/<name>` |

---

## 14. Pitfalls and Hardening Checklist

### Pitfalls

1. **Treating `NetworkPolicy` as active without testing the CNI.** Flannel without Calico/Cilium silently ignores policies.
2. **Enabling HSTS with a self-signed test certificate.** Browsers cache HSTS for a year and refuse override clicks — enable HSTS only with a trusted CA certificate.
3. **Leaving `automountServiceAccountToken` at its default (`true`).** Every pod silently receives a Kubernetes API JWT at `/var/run/secrets/kubernetes.io/serviceaccount/token` unless explicitly disabled.
4. **Deleting `ocir-secret` after enabling Workload Identity.** Kubelet image pulls immediately break with `ImagePullBackOff`.
5. **Forgetting to test rotation.** A secret rotation that breaks checkout at 2 a.m. is worse than no rotation — rehearse rotating one secret in `dev` end to end.

### Hardening checklist

- [ ] Five+ least-privilege OCI IAM groups + dynamic groups / Workload Identity active; no shared admin keys
- [ ] `shopsphere-vault` (in `shopsphere-security`) holds all app secrets encrypted by an HSM AES-256 master key
- [ ] ESO syncs all secrets via Workload Identity with `refreshInterval: 1h` and Reloader enabled
- [ ] HTTPS enforced with TLS 1.2/1.3, modern cipher suite, valid CA cert, and MySQL TLS verified
- [ ] OCI WAF attached to `shopsphere-lb`, tuned in Detect mode first, then enforced with rate limits on login & payments
- [ ] `pod-security.kubernetes.io/enforce=restricted` active on `shopsphere`; all containers non-root + read-only root FS
- [ ] Per-service ServiceAccounts have `automountServiceAccountToken: false` and empty `kubectl auth can-i --list`
- [ ] CNI-enforced `default-deny-all` + explicit per-service NetworkPolicies active alongside VCN NSGs and Service Gateway
- [ ] Zero secrets detected by `gitleaks` across `shopsphere`, `shopsphere-oci`, and `shopsphere-gitops`

---

*End of Phase 11 (Manual). Next: **[Phase 12](./Phase-12.md)** – Monitoring, Logging & Alerting.*
