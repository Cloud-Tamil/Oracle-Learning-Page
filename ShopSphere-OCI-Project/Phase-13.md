# Phase 13 (Manual) – HA, Backup/DR Drills, Load Testing & Terraform

This is the final production-readiness phase. Phases 1–12 built an application that runs, deploys via GitOps, is security-hardened, and is observable. Phase 13 proves what happens **when components fail** — covering high availability (multi-replica spreading, PDB, HPA, zero-downtime rolling updates), data durability (HeatWave automated backups + PITR + independent dumps + tested restores), a complete Disaster Recovery runbook, k6 load testing, **six concrete failure drills**, **Complete Terraform Automation (Section 24)**, and the **Final ShopSphere Architecture (Section 25)**.

> **Builds on Phases 1 to 12.**
> - Multi-compartment OCI tenancy (`Shopsphere` → `network`, `security`, `platform`, `app`, `data`) and VCN `10.0.0.0/16` (Phases 1–3).
> - Enhanced OKE cluster `shopsphere-oke-cluster` with ≥ 2 worker nodes (`shopsphere/pool=app`) accessed directly from `shopsphere-bastion-vm` via PuTTY (Phases 2 & 5).
> - MySQL HeatWave (`shopsphere-mysql` in `10.0.4.0/24`) and Object Storage buckets `shopsphere-assets` and `shopsphere-backups` (versioned, private) (Phase 7).
> - Reusable Helm chart `shopsphere-service` with `/health` (liveness), `/ready` (readiness), `preStop` sleep, and `app.kubernetes.io/name: <service>` labels, fronted by OCI Native Ingress (`shopsphere-oci` / `shopsphere-lb`) (Phase 9).
> - GitOps (`shopsphere-gitops` + Argo CD), OCI Vault + ESO, WAF/TLS, Prometheus + Grafana + OCI Monitoring + OCI Notifications (Phases 10–12).

> **How to use this guide:** Complete sections 1–7, **actually execute** all six failure drills in section 8 (filling in real measured MTTD, MTTR, RTO, and RPO), then codify your manual build into Terraform (section 9 / reference section 24).

---

## Table of Contents

1. [Objective and Production-Readiness Design](#1-objective-and-production-readiness-design)
2. [Pre-flight Checks](#2-pre-flight-checks)
3. [High Availability: Replicas, Topology Spread, PDB, HPA and Rolling Updates](#3-high-availability-replicas-topology-spread-pdb-hpa-and-rolling-updates)
4. [Configure Database Backups, PITR and Independent Copies](#4-configure-database-backups-pitr-and-independent-copies)
5. [Create the Disaster Recovery Runbook (`docs/disaster-recovery.md`)](#5-create-the-disaster-recovery-runbook-docsdisaster-recoverymd)
6. [Install k6 and Run Staged Load Tests](#6-install-k6-and-run-staged-load-tests)
7. [Execute the Six Failure Drills and Scorecard](#7-execute-the-six-failure-drills-and-scorecard)
8. [Complete Terraform Automation (Section 24)](#8-complete-terraform-automation-section-24)
9. [Final ShopSphere Production Architecture (Section 25)](#9-final-shopsphere-production-architecture-section-25)
10. [Master Production-Readiness Checklist](#10-master-production-readiness-checklist)
11. [Troubleshooting](#11-troubleshooting)
12. [Pitfalls and Hardening Checklist](#12-pitfalls-and-hardening-checklist)

---

## 1. Objective and Production-Readiness Design

### 1.1 Availability vs Durability vs Proven Recovery

| Pillar | Controls | Proof |
|---|---|---|
| **Application Availability** | `replicas ≥ 2`, `topologySpreadConstraints` across nodes/ADs, `PodDisruptionBudget` (`minAvailable: 1`), hardened `HPA` (`minReplicas: 2`), `RollingUpdate` (`maxSurge: 1, maxUnavailable: 0`) + `/ready` + `preStop` | Failure Tests 1, 2, 3, 5 |
| **Data Durability & DR** | HeatWave automated daily backups + continuous PITR binlogs, backup failure alarms, independent encrypted logical dumps in `shopsphere-backups` (cross-region copy), `docs/disaster-recovery.md` | Failure Tests 4, 6 |
| **Performance Envelope** | k6 staged load test with SLO thresholds (`http_req_failed < 1%`, `p95 < 500ms`) correlated with Grafana/Prometheus | Load test knee recorded |
| **Reproducibility (IaC)** | Modular Terraform under `shopsphere-oci/terraform/`, per-env remote state (`shopsphere-tfstate`), `prevent_destroy` on stateful resources, imported existing OCI resources | Clean `terraform plan` ("No changes") |

### 1.2 Corrections to Common Explanations

| Common statement | What this guide does instead, and why |
|---|---|
| "Set `replicas: 2` and you have High Availability" | If both replicas land on the **same worker node**, one node crash kills the service. Add `topologySpreadConstraints` across `topology.kubernetes.io/zone` (ADs) and `kubernetes.io/hostname`, and verify spare node capacity |
| "Set HPA `minReplicas: 1` with PDB `minAvailable: 1`" | Classic Kubernetes deadlock: when HPA scales down to 1 pod, `kubectl drain` and OKE node upgrades **hang forever** because the PDB forbids evicting the sole pod. Always keep **`HPA.minReplicas ≥ PDB.minAvailable + 1`** (`minReplicas: 2`, `minAvailable: 1`) |
| "Point HeatWave automated backups at the `shopsphere-backups` bucket" | As noted in Phase 7 section 1.3, MySQL HeatWave stores its own managed automated/manual backups inside the MySQL service. Use **`shopsphere-backups`** for **independent scheduled logical dumps** (`mysqldump` / MySQL Shell `util.dumpInstance`) and cross-region DR copies |
| "Use `readinessProbe: /health` during rolling updates" | Phase 8 & 9 deliberately split liveness (`/health`) from readiness (`/ready`, which checks DB reachability). Using `/ready` ensures `maxUnavailable: 0` never sends customer traffic to a pod that cannot reach HeatWave |
| "Run `k6` directly against production without thresholds" | Run staged load tests against **staging** (with explicit authorization), include `sleep(1)` think time, define strict SLO `thresholds`, and never trigger real payment captures |
| "Put `sensitive = true` in Terraform variables to keep secrets out of state" | `sensitive = true` only redacts CLI logs — values **still live in `terraform.tfstate`**. Encrypt the remote `shopsphere-tfstate` bucket with OCI Vault KMS, restrict bucket IAM to Terraform admins, and never commit `terraform.tfvars` |

---

## 2. Pre-flight Checks

| Check | How |
|---|---|
| Connected to **`shopsphere-bastion-vm`** via **PuTTY** (Phase 2) & `kubectl` working | `kubectl get nodes -L topology.kubernetes.io/zone,shopsphere/pool` directly inside `shopsphere-bastion-vm` |
| At least 2 Ready app worker nodes with headroom | `kubectl top nodes` (Metrics Server must work!) |
| Grafana & Prometheus dashboards open | Phase 12 (`http://localhost:3000`) |
| Argo CD healthy & synced | `kubectl get applications -n argocd` |
| Staging / authorized target domain ready | `echo "$SHOP_HOST"` |

✅ **Verify:** At least 2 Ready nodes exist, `kubectl top pods -n shopsphere` returns live CPU/memory metrics, and Grafana is open to watch live behavior during tests.

---

## 3. High Availability: Replicas, Topology Spread, PDB, HPA and Rolling Updates

### 3.1 Multiple Replicas + Topology Spread (Section 12.1)

What `replicas: 2` + spreading protects against:

| Protects against | Does NOT protect against alone |
|---|---|
| Single pod crash or OOMKill | Cluster-wide control-plane or region outage (covered by DR) |
| Zero-downtime rolling update | Stateful data corruption (RabbitMQ MUST remain a StatefulSet with its own PVC) |
| Single node drain / node crash *(only when spread across ≥ 2 nodes!)* | Database outage (covered by HeatWave HA & backups) |

In `~/shopsphere-oci/kubernetes/helm-charts/shopsphere-service/templates/deployment.yaml` (upgrading Phase 9's single-node spread to multi-AD + multi-node):

```yaml
spec:
  template:
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone       # Spread across OCI Availability Domains
          whenUnsatisfiable: ScheduleAnyway              # Switch to DoNotSchedule on multi-AD prod pools
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: {{ .Release.Name }}
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname            # Never co-locate both pods on the same node
          whenUnsatisfiable: DoNotSchedule               # Requires >= 2 worker nodes
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: {{ .Release.Name }}
```

Verify pods are genuinely spread across different nodes:

```bash
kubectl get pods -n shopsphere -l app.kubernetes.io/name=product-service \
  -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,STATUS:.status.phase
```

### 3.2 Pod Disruption Budget — PDB (Section 12.2)

A PDB governs **voluntary disruptions** (`kubectl drain`, OKE node pool upgrades, Cluster Autoscaler scale-down). It does **not** prevent involuntary crashes (OOMKill, node hardware failure, or `kubectl delete pod`).

Update `templates/pdb.yaml` in `shopsphere-service` to include `unhealthyPodEvictionPolicy: AlwaysAllow` (Kubernetes ≥ 1.27) so a CrashLooping pod never blocks a node drain:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: {{ .Release.Name }}
  namespace: shopsphere
spec:
  minAvailable: 1
  unhealthyPodEvictionPolicy: AlwaysAllow
  selector:
    matchLabels:
      app.kubernetes.io/name: {{ .Release.Name }}
```

Verify PDB status and test dry-run drain behavior:

```bash
kubectl get pdb -n shopsphere
kubectl drain <worker-node-name> --ignore-daemonsets --delete-emptydir-data --dry-run=server
```

### 3.3 Production-Hardened Horizontal Pod Autoscaler — HPA (Section 12.3)

Verify Metrics Server first (if `kubectl get hpa` shows `<unknown>`, HPA cannot scale):

```bash
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl top pods -n shopsphere
```

Production HPA configuration in `shopsphere-gitops/environments/production/<service>/values.yaml` (rendered by Phase 9's `templates/hpa.yaml`):

```yaml
autoscaling:
  enabled: true
  minReplicas: 2                     # Keeps HA intact and prevents PDB drain deadlocks
  maxReplicas: 6
  targetCPUUtilizationPercentage: 70
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
        - type: Pods
          value: 2
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300   # Prevents rapid flapping after brief traffic bursts
      policies:
        - type: Pods
          value: 1
          periodSeconds: 60
```

> **Two production scaling realities:**
> 1. **I/O-bound microservices:** FastAPI services waiting on MySQL or RabbitMQ can saturate latency while CPU stays low. For `notification-service`, pair with **KEDA** scaling on RabbitMQ queue depth (`notification.orders`); for API services, scale on RPS/latency via Prometheus Adapter.
> 2. **Pods need nodes:** Enable the **OKE Cluster Autoscaler** on the `shopsphere/pool=app` node pool so newly scaled-up HPA pods never sit `Pending` when existing nodes fill up.

### 3.4 Zero-Downtime Rolling Updates (Section 12.4)

A `RollingUpdate` is only truly zero-downtime when **all five** pieces work together (already templated in Phase 9's `shopsphere-service` — verify these values in production):

| Strategy | Zero Downtime? | Extra Node Headroom Required |
|---|---|---|
| `maxSurge: 1, maxUnavailable: 0` *(ShopSphere production)* | ✅ Yes | +1 pod capacity during deploy |
| `maxSurge: 25%, maxUnavailable: 25%` | Usually | Balanced |
| `maxSurge: 0, maxUnavailable: 1` | ❌ Brief capacity dip | None |

```yaml
spec:
  minReadySeconds: 10                # New pod must stay Ready 10s before old pod terminates
  progressDeadlineSeconds: 300       # Fail fast (5m) instead of hanging silently
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    spec:
      terminationGracePeriodSeconds: 30
      containers:
        - name: app
          readinessProbe:
            httpGet: { path: /ready, port: http }   # Checks DB connectivity!
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              exec:
                command: ["sh", "-c", "sleep 5"]    # Lets OCI LB / endpoints drain cleanly
```

✅ **Verify:** Every production service runs ≥ 2 replicas on distinct nodes, `kubectl get pdb -n shopsphere` shows `ALLOWED DISRUPTIONS: 1`, `kubectl get hpa -n shopsphere` shows numeric CPU targets (no `<unknown>`), and `maxSurge: 1, maxUnavailable: 0` is active.

---

## 4. Configure Database Backups, PITR and Independent Copies

### 4.1 Automated HeatWave Backups & Point-in-Time Recovery (PITR)

1. Open **Menu (☰) → Databases → HeatWave MySQL → DB Systems** (compartment **`shopsphere-data`**) → click **`shopsphere-mysql`** → under **Resources**, click **Backups**.
2. Confirm **Automatic Backups** are **Enabled**, **Point-in-Time Recovery (PITR)** is **Enabled**, and **Retention** matches your RPO/compliance requirement (e.g. **30 days**, up to HeatWave's 35-day limit).
3. Take an on-demand manual full backup before major schema changes or drills (OCI Console):
   - Click **Create manual backup**.
   - **Name:** `shopsphere-manual-<YYYY-MM-DD>` | **Backup type:** **Full** | **Retention period:** `30` days.
   - Click **Create** and wait until the backup state shows **Active** in the **Backups** table.
4. Ensure an **OCI Monitoring alarm** watches HeatWave backup health / failure events and alerts `shopsphere-alerts` — a silent backup failure is worse than no backup.

### 4.2 Independent Encrypted Backup Copy in `shopsphere-backups`

For true disaster recovery (region outage, accidental tenancy deletion, ransomware), keep an independent logical dump in **`shopsphere-backups`** (Phase 7, private, versioned, KMS-encrypted) with **Object Storage Cross-Region Replication** to a secondary OCI region:

```bash
# Run through your Bastion DB tunnel or an authorized DBA job using MySQL Shell:
mysqlsh --uri "shopsphere_dba@127.0.0.1:3306" -- \
  util dump-instance "shopsphere-dump-$(date +%F-%H%M)" \
  --osBucketName="shopsphere-backups" \
  --osNamespace="$OCIR_NS" \
  --consistent=true \
  --threads=4
```

### 4.3 Mandatory Test Restore (Never Skip)

A backup you have never restored is an assumption, not a backup. Restore the latest HeatWave backup (or PITR timestamp) into a **brand-new separate DB system** (never overwrite live production during a drill) and verify:
1. Row counts match source across `shopsphere_user`, `shopsphere_product`, `shopsphere_order`, `shopsphere_payment`.
2. Checksums on critical tables (`users`, `orders`, `payments`) match.
3. Application smoke test passes against the restored DB.
4. Record **actual RTO** (wall-clock restore duration) and **actual RPO** (time gap to last recoverable point) into `docs/disaster-recovery.md`, then delete the temporary drill DB system so it does not incur ongoing charges.

| Recovery Target | Example Production Goal *(replace with measured values after Test 6)* |
|---|---|
| **RPO** (max data loss) | ≤ 15 minutes (continuous PITR binlogs + daily full) |
| **RTO** (time to recover) | ≤ 1 hour |
| **Automated backup retention** | 30 days |
| **Independent copy** | Daily logical dump in `shopsphere-backups` + cross-region replication |
| **Restore drill cadence** | Quarterly (at least once every 90 days, documented) |

✅ **Verify:** Automated backups + PITR are active, an independent dump exists in `shopsphere-backups`, and a test restore into a separate DB system has been timed and verified.

---

## 5. Create the Disaster Recovery Runbook (`docs/disaster-recovery.md`)

Create `~/shopsphere-oci/docs/disaster-recovery.md` containing four concrete sections so an engineer who did not build the system can recover it at 3 a.m.

### 5.1 Section 1 — Component Recovery Matrix

| Component | Recovery Procedure | Source of Truth / Tool | Target RTO |
|---|---|---|---|
| **VCN & Network** (`shopsphere-network`) | Re-apply `terraform/environments/<env>` networking module | Terraform HCL + `shopsphere-tfstate` | ~15 min |
| **OKE Cluster & Node Pools** (`shopsphere-platform`) | Re-apply Terraform OKE module; enable `cert-manager` & Native Ingress add-ons; install Argo CD + ESO | Terraform + `shopsphere-oci` | ~30 min |
| **ShopSphere Applications** | Apply `AppProject` + `ApplicationSet`; Argo CD reconciles all 7 services + RabbitMQ + Platform | `shopsphere-gitops` (Git is truth) | ~10 min |
| **Container Images (OCIR)** | Persist in OCIR; if region lost, re-run CI from tagged release commits in `shopsphere` | OCIR + `shopsphere` Git tags | ~20 min |
| **MySQL HeatWave** (`shopsphere-mysql`) | Restore latest backup / PITR to new DB system (or load `shopsphere-backups` cross-region dump); update `DB_HOST` in OCI Vault → ESO refreshes | HeatWave Backups + `shopsphere-backups` | ~60 min |
| **Object Storage** (`shopsphere-assets`, `backups`) | Recover deleted objects via bucket versioning or fail over to cross-region replicated bucket | OCI Object Storage Versioning + Replication | ~30 min |
| **OCI Vault & Secrets** | Secrets persist in Vault; if vault/region lost, execute break-glass recovery, recreate vault/keys, re-seed secrets & rotate credentials | OCI Vault + offline break-glass procedure | ~30 min |
| **DNS & TLS** | Lower DNS TTL beforehand (e.g. 60–300s); repoint A record to new `shopsphere-lb` reserved IP; cert-manager reissues TLS | OCI DNS + cert-manager / OCI Certificates | ~15 min |
| **Terraform State** | Restore previous object version from versioned `shopsphere-tfstate` bucket in `shopsphere-security` | OCI Object Storage Versioning | ~10 min |
| **GitOps & Code Repos** | Restore from GitHub (or secondary Git mirror) | GitHub + encrypted mirror | ~10 min |

### 5.2 Section 2 — Numbered Disaster Scenarios

1. **Single pod / service crash:** ReplicaSet recreates pod automatically; verify via `kubectl get pods -n shopsphere` and Grafana error rate.
2. **Worker node failure:** Cordon & drain dead node; workloads reschedule on surviving nodes (PDB respected); OKE Cluster Autoscaler provisions a replacement node.
3. **Availability Domain (AD) outage:** Surviving AD replicas continue serving traffic (`topologySpreadConstraints`); scale HPA/node pool if remaining capacity is tight.
4. **MySQL HeatWave outage:** `/ready` fails gracefully (pods return clean 503, do not crash-loop); `ShopSphereHighErrorRate` & HeatWave alarms fire; if prolonged, restore latest PITR backup into a new DB system, update `DB_HOST` in OCI Vault, verify ESO + Reloader reconnect pods.
5. **Broken application deployment:** `maxUnavailable: 0` + `/ready` halt the bad rollout before customer impact; execute **`git revert`** in `shopsphere-gitops` and let Argo CD reconcile (or `kubectl rollout undo` for immediate relief followed by `git revert`).
6. **Full OCI region loss:** Run Terraform against the DR region (`terraform/environments/dr`); restore HeatWave from cross-region `shopsphere-backups` dump; install Argo CD + ESO; sync `shopsphere-gitops`; repoint DNS A record to DR Load Balancer.
7. **Compromised credential / secret:** Immediately create a new secret version in OCI Vault (section 4.4 of Phase 11); force ESO refresh + Reloader rollout; revoke compromised OCI auth token / dynamic group; inspect OCI Audit & VCN Flow Logs for blast radius.

### 5.3 Section 3 — Operational Metadata & Preconditions

Include in `docs/disaster-recovery.md`:
- **Measured RPO & RTO** (updated after every quarterly restore drill).
- **Contacts & escalation tree** (on-call primary/secondary, DBA approver, break-glass custodians).
- **Communication plan** (status page updates, customer incident templates).
- **Break-glass runbook** (where offline tenancy-admin MFA recovery codes live and how access is audited).
- **Preconditions checklist:** verified restorable backup, clean-compartment Terraform rebuild tested, Argo CD verified on fresh cluster, low DNS TTL set, runbook executed by someone who did not write it.

✅ **Verify:** `~/shopsphere-oci/docs/disaster-recovery.md` is committed to `shopsphere-oci` with all four sections populated.

---

## 6. Install k6 and Run Staged Load Tests

> **Mandatory authorization warning:** Run load tests **only against your own staging environment** (or production only during an approved maintenance window). Never point `k6` at a domain you do not own, never submit real payment captures, and monitor OCI Load Balancer bandwidth & autoscaling costs.

### 6.1 Install k6 (Ubuntu/Debian example — verify current instructions at <https://grafana.com/docs/k6/latest/set-up/install-k6/>)

```bash
sudo gpg -k
sudo gpg --no-default-keyring --keyring /usr/share/keyrings/k6-archive-keyring.gpg \
  --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys C5AD17C747E3415A3642D57D77C6C491D6AC1D69
echo "deb [signed-by=/usr/share/keyrings/k6-archive-keyring.gpg] https://dl.k6.io/deb stable main" \
  | sudo tee /etc/apt/sources.list.d/k6.list
sudo apt-get update && sudo apt-get install -y k6
k6 version
```

### 6.2 Staged Load Test with SLO Thresholds (`~/shopsphere-oci/tests/load-test.js`)

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

const BASE = __ENV.BASE_URL; // e.g. https://staging.shopsphere.example.com
if (!BASE) {
  throw new Error('Set BASE_URL env var before running k6');
}

export const options = {
  stages: [
    { duration: '1m', target: 10 },  // Warm-up ramp
    { duration: '3m', target: 50 },  // Sustained load
    { duration: '1m', target: 0 },   // Graceful ramp-down
  ],
  thresholds: {
    http_req_failed:   ['rate<0.01'],   // < 1% errors required to pass
    http_req_duration: ['p(95)<500'],   // 95th percentile latency < 500ms
  },
};

export default function () {
  const catalog = http.get(`${BASE}/api/products`);
  check(catalog, {
    'catalog status is 200': (r) => r.status === 200,
    'catalog returns JSON':  (r) => String(r.headers['Content-Type'] || '').includes('application/json'),
  });

  const frontend = http.get(`${BASE}/`);
  check(frontend, {
    'frontend status is 200': (r) => r.status === 200,
  });

  sleep(1); // Realistic user think time
}
```

### 6.3 Run and correlate with Grafana / Prometheus

```bash
BASE_URL="https://${SHOP_HOST}" k6 run ~/shopsphere-oci/tests/load-test.js

# Optional: stream live k6 metrics into Prometheus (if remote-write receiver is enabled)
# K6_PROMETHEUS_RW_SERVER_URL="http://localhost:9090/api/v1/write" \
#   BASE_URL="https://${SHOP_HOST}" k6 run -o experimental-prometheus-rw ~/shopsphere-oci/tests/load-test.js
```

Watch Grafana + `kubectl get hpa -n shopsphere -w` during the run. Record the **performance knee** (the RPS where p95 crosses 500ms or 5xx starts) and use it to calibrate your Phase 12 alert thresholds and HPA targets.

✅ **Verify:** `k6` exits with code `0` (all SLO thresholds met) and Grafana captures the load curve alongside pod CPU and HPA replica count.

---

## 7. Execute the Six Failure Drills and Scorecard

Run each drill methodically in **staging/dev** (never run destructive drills unannounced in production). Record **MTTD** (Mean Time to Detect) and **MTTR** (Mean Time to Recover) for every test.

### Test 1 — Delete one application pod

```bash
POD="$(kubectl -n shopsphere get pod -l app.kubernetes.io/name=product-service \
  --field-selector=status.phase=Running -o jsonpath='{.items[0].metadata.name}')"
kubectl -n shopsphere delete pod "$POD"
kubectl -n shopsphere get pods -l app.kubernetes.io/name=product-service -w
```
- **Expected:** ReplicaSet immediately spawns a replacement; surviving replica serves traffic continuously with **zero 5xx** in Grafana.

### Test 2 — Make one worker node unavailable

```bash
kubectl cordon <worker-node-name>
kubectl drain <worker-node-name> --ignore-daemonsets --delete-emptydir-data
kubectl -n shopsphere get pods -o wide -w
# After verifying traffic continues cleanly, restore the node:
kubectl uncordon <worker-node-name>
```
- **Expected:** PDB (`minAvailable: 1`) evicts pods safely one by one; rescheduled pods come up on remaining nodes; zero customer errors.

### Test 3 — Generate traffic (observe metrics & autoscaling)

```bash
# Terminal 1:
BASE_URL="https://${SHOP_HOST}" k6 run ~/shopsphere-oci/tests/load-test.js
# Terminal 2:
kubectl -n shopsphere get hpa -w
kubectl -n shopsphere top pods
```
- **Expected:** Grafana shows RPS & CPU climb; HPA scales replicas up above `minReplicas: 2`; after traffic drops, scale-down waits for the 300s stabilization window without flapping.

### Test 4 — Interrupt database connectivity *(staging/dev only — OCI Console Manual)*

1. In OCI Console → **Databases → HeatWave MySQL → DB Systems** (compartment **`shopsphere-data`**) → click your staging DB system → click **Stop** → choose **Fast** → click **Stop**. *(Alternatively, temporarily block `10.0.4.0/24:3306` in a test NetworkPolicy.)*
2. Watch `/ready` fail (`503`) and confirm `ShopSphereHighErrorRate` fires in Grafana / `shopsphere-alerts`.
3. Click **Start** on the staging DB system in OCI Console to restore connectivity.
- **Expected:** `/ready` returns `503` (removing pods from LB without crash-looping `/health`); users get clean controlled errors (no indefinite hangs); alerts fire; when HeatWave returns, connection pools reconnect automatically without manual pod restarts.

### Test 5 — Deploy a broken application version and roll back

```bash
# Commit a deliberately broken tag (or failing startup config) in shopsphere-gitops (dev), push, and watch:
kubectl -n shopsphere rollout status deployment/product-service
kubectl -n shopsphere get pods -l app.kubernetes.io/name=product-service
# Confirm old healthy pods keep serving (maxUnavailable: 0) while new pod fails /ready.
# Durable GitOps rollback:
cd ~/shopsphere-gitops && git revert HEAD --no-edit && git push origin main
```
- **Expected:** Rollout stalls at `progressDeadlineSeconds` without taking down healthy replicas; Argo CD shows `Degraded`; `git revert` restores `Synced` / `Healthy` cleanly.

### Test 6 — Restore a database backup into a separate DB system (OCI Console — Manual)

1. Open **Menu (☰) → Databases → HeatWave MySQL → DB Systems → `shopsphere-mysql` → Backups**.
2. On the latest **Active** backup row, click the **three dots (⋮)** → **Restore to new DB system** *(never overwrite live production)*.
3. Enter:
   - **Name:** `shopsphere-mysql-drill-<YYYY-MM-DD>`
   - **Compartment:** `shopsphere-data`
   - **VCN / Subnet / NSG:** click **(Change compartment)** → **`shopsphere-network`** → select `shopsphere-vcn`, `shopsphere-db-subnet`, `shopsphere-database-nsg`
   - **Shape & Availability Domain:** same as `shopsphere-mysql`
4. Click **Restore** and start a timer to measure real **RTO**.
- **Expected:** New DB system becomes **Active**; row counts & table checksums match; smoke test passes; **actual RTO and RPO recorded into `docs/disaster-recovery.md`**; delete the temporary drill DB system in OCI Console afterwards (**Actions → Delete**) so it does not incur ongoing charges.

### Failure-Test Scorecard

| # | Failure Drill | Pass? | MTTD | MTTR | User Impact | Runbook Updated? |
|---|---|---|---|---|---|---|
| 1 | Pod delete | ☐ | | | None expected | ☐ |
| 2 | Worker node cordon & drain | ☐ | | | None expected | ☐ |
| 3 | k6 load + HPA scaling | ☐ | | | None expected (p95 < 500ms) | ☐ |
| 4 | DB connectivity loss + auto-recovery | ☐ | | | Controlled 503 errors | ☐ |
| 5 | Broken deploy + `git revert` rollback | ☐ | | | None expected (`maxUnavailable: 0`) | ☐ |
| 6 | DB backup restore drill | ☐ | n/a | (actual RTO) | None (separate DB) | ☐ |

> **Ongoing practice:** Run these six drills quarterly as a timed **Game Day** in staging, and consider **Chaos Mesh** or **LitmusChaos** in OKE to automate scheduled pod-kill and latency experiments.

---

## 8. Complete Terraform Automation (Section 24)

Now that you have built and operated every resource manually across Phases 1–13, codify the entire OCI estate in **Terraform** so environments are reproducible, peer-reviewed, and rebuildable during Disaster Recovery.

### 8.1 Final Repository Layout (Section 24.1)

```text
shopsphere-oci/
├── terraform/
│   ├── modules/
│   │   ├── iam/               # Compartments, groups, policies, dynamic groups
│   │   ├── networking/        # VCN 10.0.0.0/16, 5 subnets, IGW/NAT/SGW, route tables, NSGs
│   │   ├── bastion/           # OCI Bastion service & allowlist
│   │   ├── ocir/              # 7 app repos + mirrored rabbitmq in shopsphere-platform
│   │   ├── oke/               # Enhanced cluster + system & app node pools + add-ons
│   │   ├── storage/           # shopsphere-assets, shopsphere-backups, shopsphere-tfstate
│   │   ├── database/          # MySQL HeatWave in 10.0.4.0/24 + automated backups/PITR
│   │   ├── load-balancer/     # Reserved public IP / LB config & certs
│   │   ├── security/          # OCI Vault, HSM key, WAF policy, Cloud Guard
│   │   └── monitoring/        # Log group, service logs, notifications topic, alarms
│   ├── environments/
│   │   ├── dev/               # main.tf, backend.tf, variables.tf, terraform.tfvars.example
│   │   ├── staging/           # Isolated state key: staging/terraform.tfstate
│   │   └── production/        # Isolated state key: production/terraform.tfstate
│   └── versions.tf
├── kubernetes/                # Helm charts (shopsphere-service, rabbitmq, shopsphere-platform), ingress, security
├── monitoring/                # Prometheus values, ServiceMonitor, PrometheusRule, Grafana dashboards
├── tests/                     # k6 load tests
├── .github/workflows/         # Terraform fmt/validate/plan/apply CI
└── docs/                      # architecture.md, networking.md, deployment.md, security.md, disaster-recovery.md
```

### 8.2 Install Terraform (Section 24.2)

Install Terraform `>= 1.6.0` (or OpenTofu) using HashiCorp's official package repository and pin the exact version via `tfenv` / `.terraform-version` so laptops and CI render identical plans:

```bash
terraform version
# Expect: Terraform v1.9.x (>= 1.6.0)
```

### 8.3 Configure the OCI Provider & Authentication (Section 24.3)

Verify the current major release of `oracle/oci` before locking `version`, and always commit `.terraform.lock.hcl`:

```hcl
# terraform/environments/production/providers.tf
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    oci = {
      source  = "oracle/oci"
      version = "~> 7.0"    # Verify latest release before locking; commit .terraform.lock.hcl
    }
  }
}

# Preferred: profile/OIDC-friendly auth (never hardcode private keys in HCL)
provider "oci" {
  region              = var.region
  config_file_profile = var.oci_profile   # Local: "DEFAULT" (~/.oci/config); CI: OIDC-federated profile
}
```

| Execution Context | Recommended OCI Auth Method |
|---|---|
| Local workstation | Short-lived session token (`oci session authenticate`) or `~/.oci/config` (`chmod 600`, outside Git) |
| GitHub Actions CI | GitHub OIDC Workload Identity Federation (Phase 10 Option B) — zero static API keys |
| OCI compute / Bastion runner | Instance Principal (`auth = "InstancePrincipal"`) |

### 8.4 Variables and Input Validation (Section 24.4)

Never commit `terraform.tfvars` containing real OCIDs, keys, or passwords. Commit `terraform.tfvars.example` with placeholders and inject sensitive values via `TF_VAR_*` or OCI Vault data sources (`data "oci_vault_secret"`):

```hcl
# terraform/environments/production/variables.tf
variable "region"           { type = string }
variable "oci_profile"      { type = string; default = "DEFAULT" }
variable "tenancy_ocid"     { type = string; sensitive = true }
variable "compartment_name" { type = string; default = "Shopsphere" }

variable "vcn_cidr" {
  type    = string
  default = "10.0.0.0/16"
  validation {
    condition     = can(cidrhost(var.vcn_cidr, 0))
    error_message = "vcn_cidr must be a valid IPv4 CIDR block."
  }
}

variable "oke_kubernetes_version" { type = string }
variable "app_node_shape"         { type = string }
variable "app_node_count"         { type = number; default = 2 }
variable "db_shape"               { type = string }
variable "domain_name"            { type = string }
```

### 8.5 Remote State Storage & Protection (Section 24.6)

Configure an isolated, encrypted, versioned remote state bucket (`shopsphere-tfstate` in `shopsphere-security`) **before** team collaboration or production applies:

```hcl
# terraform/environments/production/backend.tf
terraform {
  backend "oci" {
    bucket    = "shopsphere-tfstate"
    namespace = "<TENANCY_NAMESPACE>"
    key       = "production/terraform.tfstate"
    region    = "<OCI_REGION>"
  }
}
```

State protection rules:
- Bucket must be **private**, **versioning enabled**, **encrypted with `shopsphere-master-key`**, and IAM-restricted strictly to `shopsphere-admins` / Terraform CI.
- Use **separate state keys per environment** (`dev/`, `staging/`, `production/`).
- **Serialize applies in CI** (one pipeline run at a time per environment) — concurrent applies corrupt state.
- Add `lifecycle { prevent_destroy = true }` on HeatWave DB, Object Storage buckets (`shopsphere-assets`, `shopsphere-backups`, `shopsphere-tfstate`), and OCI Vault so an accidental `terraform destroy` can never erase customer data.

### 8.6 Module Dependency Order & Safe Workflow (Sections 24.5 & 24.6)

Implement and import modules in strict dependency order:
1. **`iam`** → 2. **`networking`** → 3. **`bastion`** → 4. **`ocir`** → 5. **`oke`** → 6. **`storage`** → 7. **`database`** → 8. **`load-balancer`** → 9. **`security`** → 10. **`monitoring`**.

Migrating your manual Phases 1–12 build without recreating live infrastructure:

```bash
cd ~/shopsphere-oci/terraform/environments/production
terraform init

# Import existing manually created resources into state instead of recreating them:
terraform import module.networking.oci_core_vcn.this "<VCN_OCID>"
terraform import module.database.oci_mysql_mysql_db_system.this "<MYSQL_DB_OCID>"
# ... repeat for each resource until `terraform plan` reports "No changes."
```

Standard reviewed workflow (never run naked `terraform apply` on production):

```bash
terraform fmt -recursive
terraform validate
terraform plan -out=tfplan
# Review every single add / change / destroy line carefully!
terraform apply tfplan
```

Wire a Terraform CI workflow (`.github/workflows/terraform.yml`): `fmt -check` → `validate` → `tflint` + `checkov` → `plan` posted as PR comment → mandatory human approval → serialized `apply` on `main`.

✅ **Verify:** Remote state is active in `shopsphere-tfstate`, stateful resources have `prevent_destroy = true`, existing resources are imported, and `terraform plan` shows `No changes`.

---

## 9. Final ShopSphere Production Architecture (Section 25)

Every phase from Phase 1 to Phase 13 comes together in one cohesive production architecture:

```text
                                  CUSTOMERS
                                      │
                                      ▼
                       OCI DNS / OCI WAF (Phase 11.7)
                    (OWASP CRS, login & payment rate limits)
                                      │
                                      ▼
                     OCI LOAD BALANCER — shopsphere-lb
                    (Public 10.0.1.0/24, TLS 1.2/1.3, NSG)
                                      │
                                      ▼
                  OCI NATIVE INGRESS CONTROLLER (Phase 9)
                (ingressClass: shopsphere-oci, path routing)
                     ┌────────────────┴────────────────┐
                     ▼                                 ▼
              FRONTEND (nginx)               MICROSERVICES (OKE 10.0.2.0/24)
              (UID 101, :8080)         ┌────────┬──────┴──────┬────────┐
                                       ▼        ▼             ▼        ▼
                                     USER    PRODUCT        CART     ORDER
                                   SERVICE   SERVICE      SERVICE   SERVICE
                                      ▲                       │     │    │
                                      │                       │     │    ▼
                                 NOTIFICATION ◄── RABBITMQ ◄──┘     │  PAYMENT
                                   SERVICE      (StatefulSet)       │  SERVICE
                                       └──────────────┬─────────────┴────┘
                                                      ▼
                                        MYSQL HEATWAVE (10.0.4.0/24)
                                     (Private, TLS, Per-Service Users, PITR)
                                                      │
                                                      ▼
                                       OCI OBJECT STORAGE (shopsphere-data)
                                    • shopsphere-assets (private, PAR URLs)
                                    • shopsphere-backups (versioned, cross-region)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  DEVOPS / GITOPS PIPELINE (Phase 10)
  Developer ─► GitHub (shopsphere) ─► GitHub Actions (pytest → build → Trivy → OCIR)
                     │                                            │
                     ▼                                            ▼
               shopsphere-gitops (tag + @sha256 bump) ──► Argo CD ──► OKE

  SECURITY & SECRETS (Phase 11)
  OCI IAM (5 compartments + Workload Identity) │ OCI Vault ─► ESO + Reloader ─► Pods
  Pod Security: enforce=restricted │ Per-Service SAs │ CNI-Enforced NetworkPolicies

  OBSERVABILITY (Phase 12)
  App /metrics + node-exporter + kube-state-metrics ─► Prometheus ─► Alertmanager
  OCI Resources ─► OCI Monitoring ─► OCI Alarms ─► OCI Notifications ◄─┘
  Grafana (Unified Dashboards) │ OCI Logging (VCN Flow, LB, WAF, OKE, App JSON)

  INFRASTRUCTURE AS CODE (Phase 13 / Section 24)
  Terraform (10 modules, per-env remote state in shopsphere-tfstate) ─► All OCI Layers
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## 10. Master Production-Readiness Checklist

| # | Area | Readiness Requirement | Done |
|---|---|---|---|
| 1 | **High Availability** | Every stateless service runs `≥ 2` replicas spread across nodes/ADs (`topologySpreadConstraints`) with verified spare capacity | ☐ |
| 2 | **Disruption & Scaling** | PDB (`minAvailable: 1`, `AlwaysAllow`), HPA (`minReplicas: 2`, 300s scale-down window) backed by working Metrics Server, and OKE Cluster Autoscaler | ☐ |
| 3 | **Safe Rollouts** | `RollingUpdate` (`maxSurge: 1, maxUnavailable: 0`), `minReadySeconds: 10`, `/ready` DB probe, `preStop` sleep 5 | ☐ |
| 4 | **Database Durability** | HeatWave automated daily backups + PITR enabled, backup-failure alarms wired, independent encrypted dump in `shopsphere-backups` + cross-region copy | ☐ |
| 5 | **Disaster Recovery** | `docs/disaster-recovery.md` complete with component recovery matrix, 7 scenario runbooks, measured RTO/RPO, break-glass steps, and quarterly drill cadence | ☐ |
| 6 | **Load Testing** | k6 staged load test with SLO thresholds passes against staging; correlated with Grafana; performance knee recorded | ☐ |
| 7 | **Failure Drills** | All 6 failure tests executed and scored (pod delete, node drain, load/HPA, DB outage, broken deploy + `git revert`, DB restore) | ☐ |
| 8 | **Terraform Automation** | 10 modules in dependency order, per-env encrypted/versioned remote state (`shopsphere-tfstate`), `prevent_destroy` on stateful resources, existing infra imported cleanly | ☐ |
| 9 | **Architecture Documented** | Final ShopSphere architecture (Section 25) committed under `docs/architecture.md` matching running reality | ☐ |

---

## 11. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Second pod stays `Pending` after adding `topologySpreadConstraints` | Only 1 worker node available (or single AD) with `whenUnsatisfiable: DoNotSchedule` | Add a 2nd worker node (or change zone constraint to `ScheduleAnyway` on single-AD clusters) |
| `kubectl drain` hangs indefinitely | HPA scaled down to `minReplicas: 1` while PDB has `minAvailable: 1`, or a pod is CrashLooping without `AlwaysAllow` | Set `HPA.minReplicas: 2`, `PDB.minAvailable: 1`, and `unhealthyPodEvictionPolicy: AlwaysAllow` |
| `kubectl get hpa` shows `<unknown>/70%` | Metrics Server missing or pod `resources.requests.cpu` omitted | Install/verify Metrics Server and confirm every container defines `resources.requests.cpu` |
| Rolling update times out at `progressDeadlineSeconds` | Cluster lacks spare capacity for `maxSurge: 1` pod, or `/ready` fails | Check `kubectl describe pod` for `Insufficient cpu/memory` or DB connectivity errors |
| `terraform plan` wants to recreate an imported HeatWave DB or VCN | HCL attribute differs from live OCI resource (e.g. tags, default values, shape) | Compare `terraform state show <addr>` against your `.tf` file and align attributes before ever applying |
| `k6` reports sudden `403` or `429` errors during load test | OCI WAF rate-limit rule blocked the load generator IP | Allowlist the authorized staging load-test runner IP during the test window or test rate-limiting intentionally |

---

## 12. Pitfalls and Hardening Checklist

### Pitfalls

1. **Assuming HA without testing a node drain.** Co-located replicas or a PDB/HPA mismatch only reveal themselves when a node actually drains.
2. **Untested database backups.** A restore drill catches missing IAM permissions, broken dump scripts, and unrealistic RTO estimates before an actual outage.
3. **Destroying stateful Terraform resources by accident.** Always wrap HeatWave DB, Vault, and Object Storage buckets in `lifecycle { prevent_destroy = true }`.
4. **Running concurrent `terraform apply` jobs on one state.** Serialize Terraform applies per environment in CI to prevent state corruption.
5. **Treating Phase 13 as a one-time checkbox.** Re-run failure drills and restore tests every quarter as the application, Kubernetes version, and traffic evolve.

### Hardening checklist

- [ ] Multi-replica spreading verified across distinct worker nodes (`kubectl get pods -o wide`)
- [ ] `HPA.minReplicas >= PDB.minAvailable + 1` enforced across all production microservices
- [ ] Zero-downtime rollout confirmed with zero `502`/`503` responses during a live `kubectl rollout restart`
- [ ] HeatWave PITR + independent `shopsphere-backups` copy + tested restore completed within the last 90 days
- [ ] All 6 failure drills completed with recorded MTTD, MTTR, RTO, and RPO in `docs/disaster-recovery.md`
- [ ] `k6` SLO thresholds integrated as an optional staging release gate
- [ ] Terraform remote state (`shopsphere-tfstate`) encrypted, versioned, private, and free of committed `terraform.tfvars` secrets
- [ ] `lifecycle { prevent_destroy = true }` applied to HeatWave DB, Vault, and Object Storage buckets

---

*End of Phase 13 (Manual). Congratulations — ShopSphere is now built, deployed, automated, secured, observed, and load-tested across all 13 phases (Phase 1 – Phase 13)!*
