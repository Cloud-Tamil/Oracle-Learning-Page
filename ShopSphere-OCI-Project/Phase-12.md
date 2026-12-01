# Phase 12 (Manual) – Monitoring, Logging & Alerting

Phases 1–11 built, automated, and hardened ShopSphere. Phase 12 gives you visibility across every layer so you detect failures before customers report them, diagnose root causes quickly, and verify SLOs with data.

The guiding principle: **metrics** tell you *that* something is wrong, **logs** tell you *why*, and **traces** (with `X-Request-ID` correlation today, OpenTelemetry next) tell you *where*.

> **Builds on Phases 1 to 11.**
> - Compartments (Phase 1): `shopsphere-security` (already holds Notifications topic `shopsphere-alerts`, Vault, and log groups), `shopsphere-platform` (OKE cluster `shopsphere-oke-cluster`), `shopsphere-data` (MySQL HeatWave `shopsphere-mysql`, buckets `shopsphere-assets` and `shopsphere-backups`), `shopsphere-app` (`shopsphere-lb`).
> - StorageClass `shopsphere-block` for encrypted OCI Block Volumes (Phase 7, section 14.4).
> - Shared FastAPI factory `services/common/shopsphere_common/app_factory.py` and structured JSON `logging.py` with `X-Request-ID` middleware already built into all six microservices (Phase 8).
> - Namespace `monitoring` created in Phase 9; `shopsphere` services expose named port `http` (8000) with label `app.kubernetes.io/name: <service>`, behind **OCI Native Ingress Controller** (`native-ingress-controller-system`).
> - Enforced `default-deny-all` NetworkPolicy in `shopsphere` (Phases 9 & 11) — requires an explicit allow rule so Prometheus in `monitoring` can scrape `/metrics`.

> **How to use this guide:** Work top to bottom, tick each ✅ **Verify**, and rightsize monitoring resource requests before deploying so observability never starves your ShopSphere pods.

---

## Table of Contents

1. [Objective and Dual-Pipeline Architecture](#1-objective-and-dual-pipeline-architecture)
2. [Pre-flight Checks](#2-pre-flight-checks)
3. [Install Rightsized Prometheus Stack (`kube-prometheus-stack`)](#3-install-rightsized-prometheus-stack-kube-prometheus-stack)
4. [Access, Secure and Configure Grafana (with OCI Monitoring Data Source)](#4-access-secure-and-configure-grafana-with-oci-monitoring-data-source)
5. [Instrument FastAPI Services, Configure ServiceMonitor and Alert Rules](#5-instrument-fastapi-services-configure-servicemonitor-and-alert-rules)
6. [Configure OCI Monitoring and Cloud Infrastructure Alarms](#6-configure-oci-monitoring-and-cloud-infrastructure-alarms)
7. [Configure OCI Logging (Infrastructure Logs and Container Stdout)](#7-configure-oci-logging-infrastructure-logs-and-container-stdout)
8. [Configure OCI Notifications and Alert Routing](#8-configure-oci-notifications-and-alert-routing)
9. [Troubleshooting Command Reference and Incident Triage Flow](#9-troubleshooting-command-reference-and-incident-triage-flow)
10. [Validation Checklist](#10-validation-checklist)
11. [Troubleshooting](#11-troubleshooting)
12. [Pitfalls and Hardening Checklist](#12-pitfalls-and-hardening-checklist)

---

## 1. Objective and Dual-Pipeline Architecture

### 1.1 Why Two Telemetry Pipelines Meet in Grafana

```text
                    ┌───────────────────────────────────┐
   ShopSphere Pods ─► /metrics (FastAPI + custom)        │
   (ns: shopsphere) └────────────────┬──────────────────┘
                                     │ scrape (ServiceMonitor + NetPol allow)
                                     ▼
   kube-state-metrics ────────► Prometheus ◄──── node-exporter (per OKE node)
   (restarts/deploy/HPA)             │
                                     ├──────► Alertmanager ──► Slack / PagerDuty / Email
                                     ▼
                                  Grafana ◄── OCI Metrics Plugin (Workload Identity) ── OCI Monitoring
                                     │                                                       │
                                     ▼                                                       ▼
                            Unified Dashboards                                       OCI Alarms
                                                                                             │
                                                                                             ▼
   Container stdout ──► Fluent Bit ──► OCI Logging (shopsphere-log-group)        OCI Notifications
   VCN Flow / LB / WAF / OKE Audit ──┘   (correlate via X-Request-ID)           (shopsphere-alerts)
```

| Pipeline | Scope | Why it is the right tool |
|---|---|---|
| **Prometheus (in-cluster)** | Pod CPU/memory, restarts, HPA, FastAPI HTTP latency histograms, 4xx/5xx rates, business counters | Pull-based, Kubernetes label-native, cheap high-frequency scraping |
| **OCI Monitoring (cloud)** | MySQL HeatWave CPU/connections/storage/availability, OCI Load Balancer backend health & 5xx, Compute nodes, Object Storage, VCN | Sees managed OCI resources outside OKE that Prometheus cannot scrape directly |
| **Grafana (unified UI)** | Connects to **both** Prometheus and OCI Monitoring | One pane of glass showing pod p95 latency next to HeatWave CPU and LB health |

### 1.2 The Three Pillars

| Pillar | Tooling in ShopSphere | Question Answered |
|---|---|---|
| **Metrics** | Prometheus → Grafana; OCI Monitoring | Is something wrong? How fast is it trending? |
| **Logs** | OCI Logging (VCN/LB/WAF/OKE/container JSON logs via Fluent Bit) | Why did request `X-Request-ID` fail at 14:02? |
| **Traces** | `X-Request-ID` propagation now; OpenTelemetry → Tempo/Jaeger next | Which hop in `order → product → db` is slow? |

### 1.3 Corrections to Common Explanations

| Common statement | What this guide does instead, and why |
|---|---|
| "Run `helm install monitoring prometheus-community/kube-prometheus-stack` with defaults" | Default requests/limits consume several GB of RAM and store data on ephemeral `emptyDir` (all metrics vanish on restart). Always supply a rightsized `monitoring-values.yaml` with PVC persistence (`shopsphere-block` or `oci-bv`) and bounded retention (`7d`) |
| "Prometheus replaces Metrics Server for `kubectl top` and HPA" | They are separate components. `kube-prometheus-stack` powers dashboards and alerts; **Metrics Server** powers `kubectl top` and standard CPU HPA (Phase 9/13) |
| "Add `prometheus_fastapi_instrumentator` separately inside all 6 `main.py` files" | Phase 8 created a shared factory in `services/common/shopsphere_common/app_factory.py`. Wire HTTP instrumentation **once** in `app_factory.py` so all six services expose `/metrics` consistently, and add domain-specific counters only where needed |
| "Just apply a `ServiceMonitor` and Prometheus scrapes `shopsphere`" | Two silent blockers break scraping: (1) `ServiceMonitor` **must** carry `release: monitoring` (matching the operator's `serviceMonitorSelector`), and (2) Phase 9/11's `default-deny-all` NetworkPolicy in `shopsphere` **blocks** the `monitoring` namespace until you add an explicit ingress rule on TCP 8000 |
| "Check `kubectl logs -n ingress-nginx ...` when debugging 502/503" | Phase 9 uses the **OCI Native Ingress Controller** (`native-ingress-controller-system`), not retired `ingress-nginx` |
| "Use `type: oracle-oci-datadog` in Grafana data sources" | Use the official Oracle plugin **`oci-metrics-datasource`** authenticated via OKE Workload Identity / Instance Principal (zero static API keys) |

---

## 2. Pre-flight Checks

| Check | How |
|---|---|
| Connected to **`shopsphere-bastion-vm`** via **PuTTY** (Phase 2) & `kubectl` connected | `kubectl get nodes` directly inside `shopsphere-bastion-vm` *(add PuTTY **SSH → Tunnels → Source `3000`, Dest `127.0.0.1:3000`** to open Grafana at `http://localhost:3000` in your Windows browser)* |
| Namespace `monitoring` exists | `kubectl get ns monitoring` (created in Phase 9) |
| StorageClass available | `kubectl get storageclass` (`shopsphere-block` from Phase 7, or `oci-bv`) |
| Spare node capacity for monitoring stack | `kubectl top nodes` (need ~500m CPU & ~1.2 GiB RAM headroom) |
| Notifications topic `shopsphere-alerts` exists | Phase 1, section 10.3 (in `shopsphere-security`) |

✅ **Verify:** `monitoring` namespace exists, `shopsphere-block` (or `oci-bv`) StorageClass is present, and worker nodes have enough free memory for the monitoring pods.

---

## 3. Install Rightsized Prometheus Stack (`kube-prometheus-stack`)

`kube-prometheus-stack` bundles Prometheus, Alertmanager, Grafana, `node-exporter`, `kube-state-metrics`, and curated Kubernetes dashboards + recording/alert rules.

### 3.1 Create `~/shopsphere-oci/monitoring/prometheus/monitoring-values.yaml`

```yaml
# ~/shopsphere-oci/monitoring/prometheus/monitoring-values.yaml
prometheus:
  prometheusSpec:
    retention: 7d
    retentionSize: "15GB"
    # Match ServiceMonitors and PrometheusRules carrying `release: monitoring`
    serviceMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false
    resources:
      requests: { cpu: 200m, memory: 512Mi }
      limits:   { memory: 1Gi }
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: shopsphere-block    # Use `oci-bv` if Phase 7 StorageClass wasn't created
          accessModes: [ReadWriteOnce]
          resources:
            requests:
              storage: 20Gi

alertmanager:
  alertmanagerSpec:
    resources:
      requests: { cpu: 50m, memory: 64Mi }
      limits:   { memory: 128Mi }

grafana:
  admin:
    existingSecret: grafana-admin-secret        # Created manually or via ESO from OCI Vault
    userKey: admin-user
    passwordKey: admin-password
  plugins:
    - oci-metrics-datasource
  grafana.ini:
    users:
      allow_sign_up: false
    analytics:
      reporting_enabled: false
      check_for_updates: false
    security:
      cookie_secure: true
      strict_transport_security: true
  resources:
    requests: { cpu: 50m, memory: 128Mi }
    limits:   { memory: 256Mi }
  persistence:
    enabled: true
    storageClassName: shopsphere-block
    size: 10Gi

prometheus-node-exporter:
  resources:
    requests: { cpu: 20m, memory: 32Mi }
    limits:   { memory: 64Mi }

kube-state-metrics:
  resources:
    requests: { cpu: 20m, memory: 64Mi }
    limits:   { memory: 128Mi }
```

### 3.2 Create the Grafana admin Secret (never leave default password)

```bash
umask 077
SECDIR="$(mktemp -d -p /dev/shm grafana-sec.XXXXXX)"
printf '%s' "shopsphere-admin" > "$SECDIR/admin-user"
openssl rand -base64 24 | tr -d '\n' > "$SECDIR/admin-password"

kubectl -n monitoring create secret generic grafana-admin-secret \
  --from-file=admin-user="$SECDIR/admin-user" \
  --from-file=admin-password="$SECDIR/admin-password"

# Save admin-password into your password manager / OCI Vault before wiping!
cat "$SECDIR/admin-password"; echo
shred -u "$SECDIR"/* && rmdir "$SECDIR"
```

### 3.3 Install the Helm chart

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  -f ~/shopsphere-oci/monitoring/prometheus/monitoring-values.yaml \
  --wait --timeout 10m
```

### 3.4 Verify all monitoring components and PVCs

```bash
kubectl -n monitoring get pods
kubectl -n monitoring get pvc
kubectl -n monitoring get svc
```

Expected:
- `prometheus-monitoring-kube-prometheus-prometheus-0` (`Running`, PVC `Bound`)
- `alertmanager-monitoring-kube-prometheus-alertmanager-0` (`Running`)
- `monitoring-grafana-...` (`Running`, PVC `Bound`)
- `monitoring-kube-state-metrics-...` (`Running`)
- `monitoring-prometheus-node-exporter-...` (`Running`, one per worker node)

✅ **Verify:** Every pod in `monitoring` is `Running`, PVCs for Prometheus and Grafana are `Bound`, and no ShopSphere pods were evicted due to memory pressure.

---

## 4. Access, Secure and Configure Grafana (with OCI Monitoring Data Source)

### 4.1 Local access via port-forward (learning / Bastion workflow)

```bash
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
# Open http://localhost:3000 (username: shopsphere-admin, password from section 3.2)
```

> **Production access:** Never expose Grafana on a public LoadBalancer. Serve it only via an internal/admin-allowlisted TLS Ingress (Phase 11.4) and enable **SSO** (OCI Identity Domains OIDC or GitHub OAuth under `grafana.grafana.ini [auth.generic_oauth]` / `[auth.github]`) with viewer/editor role mapping, then disable local password login.

### 4.2 Connect OCI Monitoring as a Grafana Data Source

1. Grant the Grafana pod's ServiceAccount (or `shopsphere-oke-nodes` dynamic group) read-only metrics access in OCI IAM:

```text
Allow any-user to read metrics in compartment Shopsphere where all {
  request.principal.type = 'workload',
  request.principal.cluster_id = '<CLUSTER_OCID>',
  request.principal.namespace = 'monitoring',
  request.principal.service_account = 'monitoring-grafana'
}
Allow any-user to read compartments in tenancy where all {
  request.principal.type = 'workload',
  request.principal.cluster_id = '<CLUSTER_OCID>',
  request.principal.namespace = 'monitoring',
  request.principal.service_account = 'monitoring-grafana'
}
```

2. Add the data source declaratively in `monitoring-values.yaml` (so configuration lives in Git, not hand-clicked in the UI):

```yaml
grafana:
  additionalDataSources:
    - name: OCI Monitoring
      type: oci-metrics-datasource
      access: proxy
      jsonData:
        environment: OCI Instance
        tenancyOCID: "<TENANCY_OCID>"
        defaultRegion: "<OCI_REGION>"
```

3. **Dashboard provisioning:** Commit your custom ShopSphere JSON dashboards as ConfigMaps carrying label `grafana_dashboard: "1"` in namespace `monitoring` — the Grafana sidecar imports them automatically and keeps them version-controlled in Git.

✅ **Verify:** Grafana opens cleanly, built-in Kubernetes dashboards (`Kubernetes / Compute Resources / Namespace (Pods)`) populate for `shopsphere`, and the `OCI Monitoring` data source test returns green.

---

## 5. Instrument FastAPI Services, Configure ServiceMonitor and Alert Rules

### 5.1 What gets monitored and where it comes from

| Signal | Source | Notes |
|---|---|---|
| Node CPU, memory, disk, network | `node-exporter` (built in) | Per OKE worker node |
| Pod/container CPU & memory | kubelet / cAdvisor (built in) | Correlate against memory limits to spot OOM risk |
| Pod phase, readiness, restarts, HPA | `kube-state-metrics` (built in) | `kube_pod_container_status_restarts_total` |
| HTTP request rate, latency (p50/p95/p99), 4xx/5xx | FastAPI `/metrics` (`prometheus-fastapi-instrumentator`) | Instrumented once in `shopsphere-common` |
| Business & DB pool metrics | Custom `prometheus_client` metrics | Orders created, stock check duration, active DB pool connections |
| HeatWave MySQL & OCI LB health | OCI Monitoring → Grafana | Managed cloud resources outside OKE |

### 5.2 Instrument all six services cleanly via `shopsphere-common`

1. Add `prometheus-fastapi-instrumentator` to `~/shopsphere/services/common/requirements.in`, then re-compile hashed `requirements.txt` for each service (Phase 8 section 13.1):

```bash
# In ~/shopsphere/services/common/requirements.in, append:
# prometheus-fastapi-instrumentator>=7.0,<8.0
# Then re-run pip-compile --generate-hashes for each service's requirements.txt
```

2. Update `~/shopsphere/services/common/shopsphere_common/app_factory.py` (Phase 8 section 5.7) to expose `/metrics` on every microservice automatically:

```python
from prometheus_fastapi_instrumentator import Instrumentator

# Inside create_app(title: str, lifespan=None) -> FastAPI:
    Instrumentator(
        should_group_status_codes=False,
        excluded_handlers=["/health", "/ready", "/metrics"],
    ).instrument(app).expose(app, endpoint="/metrics", include_in_schema=False)
```

3. Add targeted **business metrics** in individual services (for example `order-service` and `product-service`):

```python
from prometheus_client import Counter, Gauge, Histogram

orders_created_total = Counter(
    "shopsphere_orders_created_total",
    "Total orders created",
    ["status"],   # Bounded labels ONLY: success | out_of_stock | failed
)

db_pool_checked_out = Gauge(
    "shopsphere_db_pool_checked_out",
    "Active database connections checked out from the pool",
    ["service"],
)

stock_check_duration_seconds = Histogram(
    "shopsphere_stock_check_seconds",
    "Latency of internal product stock reservation calls",
    buckets=(0.01, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5),
)
```

> **Instrumentation discipline:**
> - **Bounded label cardinality:** NEVER put `user_id`, `email`, `order_id`, or raw un-templated URL paths in Prometheus labels. High cardinality explodes Prometheus RAM and crashes monitoring.
> - **Histograms for latency:** Always use Histograms (never Gauges/averages) so PromQL `histogram_quantile(0.95, ...)` works across replicas.
> - **Keep `/metrics` private:** Phase 9's OCI Native Ingress routes only `/api/<service>` and `/`, so `/metrics` is never reachable from the public internet.

### 5.3 Allow Prometheus to scrape `shopsphere` through the NetworkPolicy

Because Phase 9/11 enabled `default-deny-all` in `shopsphere`, create `~/shopsphere-oci/monitoring/prometheus/netpol-allow-monitoring.yaml` (or add it to `shopsphere-platform`):

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-prometheus-scrape
  namespace: shopsphere
spec:
  podSelector: {}
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: monitoring
      ports:
        - { protocol: TCP, port: 8000 }
```

### 5.4 Create the `ServiceMonitor` (`~/shopsphere-oci/monitoring/prometheus/servicemonitor-shopsphere.yaml`)

Phase 9's `shopsphere-service` Helm chart labels every Service with `app.kubernetes.io/part-of: shopsphere` (or add `monitoring: enabled` in `templates/service.yaml`) and names the port **`http`**:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: shopsphere-services
  namespace: monitoring
  labels:
    release: monitoring          # Required by kube-prometheus-stack operator selector
spec:
  namespaceSelector:
    matchNames:
      - shopsphere
  selector:
    matchLabels:
      app.kubernetes.io/part-of: shopsphere
  endpoints:
    - port: http                 # Must match Service port name in Phase 9 templates/service.yaml
      path: /metrics
      interval: 30s
      scrapeTimeout: 10s
      relabelings:
        - sourceLabels: [__meta_kubernetes_pod_label_app_kubernetes_io_name]
          targetLabel: service
```

### 5.5 Create ShopSphere `PrometheusRule` Alerts (`~/shopsphere-oci/monitoring/prometheus/prometheusrule-shopsphere.yaml`)

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: shopsphere-alerts
  namespace: monitoring
  labels:
    release: monitoring
spec:
  groups:
    - name: shopsphere.rules
      rules:
        - alert: ShopSphereHighErrorRate
          expr: |
            sum by (service) (rate(http_requests_total{namespace="shopsphere",status=~"5.."}[5m]))
            /
            clamp_min(sum by (service) (rate(http_requests_total{namespace="shopsphere"}[5m])), 0.001)
            > 0.05
          for: 10m
          labels:
            severity: critical
          annotations:
            summary: "High HTTP 5xx rate on {{ $labels.service }}"
            description: "{{ $labels.service }} 5xx error ratio exceeded 5% for 10 minutes."
            runbook_url: "https://github.com/<YOUR_ORG>/shopsphere-oci/blob/main/docs/disaster-recovery.md"

        - alert: ShopSphereHighLatencyP95
          expr: |
            histogram_quantile(0.95,
              sum by (le, service) (rate(http_request_duration_seconds_bucket{namespace="shopsphere"}[5m]))
            ) > 2
          for: 10m
          labels:
            severity: warning
          annotations:
            summary: "High p95 latency on {{ $labels.service }}"
            description: "95th percentile HTTP latency exceeded 2s for 10 minutes."

        - alert: ShopSpherePodCrashLooping
          expr: |
            increase(kube_pod_container_status_restarts_total{namespace="shopsphere"}[15m]) > 3
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "Pod {{ $labels.pod }} is restarting repeatedly"
            description: "Container {{ $labels.container }} restarted > 3 times in 15 minutes."

        - alert: ShopSphereDbPoolNearExhaustion
          expr: shopsphere_db_pool_checked_out > 16
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "DB pool near exhaustion on {{ $labels.service }}"
            description: "Checked-out MySQL connections exceeded threshold for 5 minutes."

        - alert: ShopSphereDeploymentRolloutStalled
          expr: |
            kube_deployment_status_observed_generation{namespace="shopsphere"}
              != kube_deployment_metadata_generation{namespace="shopsphere"}
          for: 10m
          labels:
            severity: critical
          annotations:
            summary: "Deployment {{ $labels.deployment }} rollout stalled"
            description: "Deployment has not completed rolling out within 10 minutes."
```

Apply and verify target discovery:

```bash
kubectl apply -f ~/shopsphere-oci/monitoring/prometheus/netpol-allow-monitoring.yaml
kubectl apply -f ~/shopsphere-oci/monitoring/prometheus/servicemonitor-shopsphere.yaml
kubectl apply -f ~/shopsphere-oci/monitoring/prometheus/prometheusrule-shopsphere.yaml

# Sanity-check /metrics directly from a service first
kubectl -n shopsphere port-forward svc/product-service 8000:8000 &
PF_PID=$!
sleep 2
curl -s http://localhost:8000/metrics | head -n 20
kill $PF_PID
```

✅ **Verify:** In Prometheus UI (`kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090` → **Status → Targets**), all six Python microservices show **`UP`** with `service=<name>` labels and zero scrape errors.

---

## 6. Configure OCI Monitoring and Cloud Infrastructure Alarms

Prometheus monitors what runs *inside* OKE. OCI Monitoring covers managed cloud infrastructure *outside* OKE.

### 6.1 Explore metrics in Console

Navigation: **Observability & Management → Monitoring → Metrics Explorer**.

Key OCI metric namespaces for ShopSphere:
- `oci_mysql_database` (compartment `shopsphere-data`): `CPUUtilization`, `CurrentConnections`, `ActiveConnections`, `StorageUsed`, `DbVolumeUtilization`, `Statements`
- `oci_lbaas` (compartment `shopsphere-app`): `UnHealthyBackendServers`, `HttpResponses5xx`, `PeakBandwidth`, `TotalRequestLatency`
- `oci_computeagent` (compartment `shopsphere-platform`): `CpuUtilization`, `MemoryUtilization`, `DiskBytesRead`
- `oci_objectstorage` (compartment `shopsphere-data`): `ClientErrors`, `ServerErrors`, `TotalRequestLatency`

### 6.2 Create OCI Alarms wired to `shopsphere-alerts`

Create each alarm in **Menu (☰) → Observability & Management → Monitoring → Alarm Definitions → Create Alarm**, targeting the **`shopsphere-alerts`** topic from Phase 1:

| Resource | OCI Metric | Initial Threshold | Pending Duration | Severity |
|---|---|---|---|---|
| MySQL HeatWave (`shopsphere-mysql`) | `CPUUtilization` | `> 80%` | `5m` | Warning |
| MySQL HeatWave | `CurrentConnections` | `> 80%` of `max_connections` | `5m` | Warning |
| MySQL HeatWave | `StorageUsed` / Utilization | `> 85%` | `15m` | Critical |
| MySQL HeatWave | Availability / Absent metric | Absent for `3m` | `3m` | Critical |
| OCI Load Balancer (`shopsphere-lb`) | `UnHealthyBackendServers` | `> 0` | `3m` | Critical |
| OCI Load Balancer | `HttpResponses5xx` | Sustained spike above baseline | `5m` | Critical |
| OKE Worker Compute Nodes | `CpuUtilization` / `MemoryUtilization` | `> 80%` / `> 85%` | `5m` | Warning |
| Object Storage (`shopsphere-assets` / `backups`) | `ServerErrors` (5xx) | `> 5` in 5m | `5m` | Warning |

**Exact OCI Console steps for creating an alarm (example: `shopsphere-mysql-high-cpu`):**
1. Open **Observability & Management → Monitoring → Alarm Definitions** → click **Create Alarm**.
2. **Alarm name:** `shopsphere-mysql-high-cpu` | **Alarm severity:** `Warning` | **Alarm body:** `MySQL HeatWave CPU exceeded 80% for 5 minutes`.
3. **Metric description:**
   - **Compartment:** `shopsphere-data`
   - **Metric namespace:** `oci_mysql_database`
   - **Metric name:** `CPUUtilization` | **Interval:** `1m` | **Statistic:** `Mean`
4. **Trigger rule:** **Operator:** `greater than`, **Value:** `80`, **Trigger delay minutes:** `5`.
5. **Define alarm notifications:**
   - **Destination service:** `Notifications`
   - **Compartment:** `shopsphere-security`
   - **Topic:** **`shopsphere-alerts`**
   - Check **Enable this alarm?** → click **Save alarm**.
6. Repeat for the remaining rows in the table above (switching **Compartment** and **Metric namespace** for each resource).

✅ **Verify:** Alarms show `OK` (active, evaluating) in OCI Console → **Monitoring → Alarm Definitions**, with `Trigger delay` set to 3–5 minutes to prevent transient blips.

---

## 7. Configure OCI Logging (Infrastructure Logs and Container Stdout)

### 7.1 Create the centralized log group (OCI Console — Manual)

1. Open **Menu (☰) → Observability & Management → Logging → Log Groups**.
2. Set **Compartment** to **`shopsphere-security`** → click **Create Log Group**.
3. Enter:
   - **Name:** `shopsphere-log-group`
   - **Description:** `Centralized infrastructure, security, and application logs for ShopSphere`
4. Click **Create** and record `LOG_GROUP_OCID`.

### 7.2 Enable OCI Service Logs into `shopsphere-log-group` (OCI Console — Manual)

| Log Source | Compartment of Resource | Why It Matters |
|---|---|---|
| **VCN Flow Logs** (subnets: LB, worker, DB) | `shopsphere-network` | Proves allowed/blocked flows; detects unexpected DB/internet egress |
| **OCI Load Balancer** (`access` + `error`) | `shopsphere-app` *(or `shopsphere-network`)* | Edge HTTP status codes, client IPs, latency, TLS handshakes |
| **OCI WAF** (`access` / `protection`) | `shopsphere-security` | Shows matched OWASP & rate-limit rules (essential for Phase 11 tuning) |
| **OKE Control Plane** (API audit / events) | `shopsphere-platform` | Records who ran `kubectl delete` or modified RBAC |
| **Object Storage** (`shopsphere-backups` read/write) | `shopsphere-data` | Proves backup bucket stays private and tracks every download |
| **OCI Audit** (always on, 365 days) | Tenancy / `Shopsphere` | All IAM, Vault, DB, and network control-plane mutations |

**Exact OCI Console steps to enable each Service Log (example: Load Balancer access logs):**
1. Open **Observability & Management → Logging → Logs** → click **Enable service log**.
2. Select **Resource compartment** (from the table above), **Service** (e.g. `Load Balancer`, `Virtual Cloud Network`, `Web Application Firewall`, `Object Storage`), **Resource** (e.g. `shopsphere-lb`), and **Log category** (e.g. `Access Logs` or `Flow Logs`).
3. Enter **Log name** (e.g. `shopsphere-lb-access`).
4. Click **Show advanced options**:
   - **Log group compartment:** `shopsphere-security`
   - **Log group:** **`shopsphere-log-group`**
   - **Log retention:** **`1 month` (30 days)** *(prevents unbounded log storage cost)*
5. Click **Enable log**. Repeat for VCN Flow Logs, LB Error Logs, WAF Logs, and `shopsphere-backups` read/write logs.

### 7.3 Ship Kubernetes container stdout logs to OCI Logging

Phase 8's `shopsphere_common/logging.py` already emits **structured JSON logs** to `stdout` with `timestamp`, `level`, `service`, `request_id` (`X-Request-ID`), `route`, `status`, and `latency_ms` — and never logs passwords, JWTs, or card data.

To centralize container logs:
- **Option A — Fluent Bit DaemonSet → OCI Logging Custom Log (standard OCI path):** Create a **Custom Log** (`shopsphere-oke-apps`, 30-day retention) in `shopsphere-log-group` and deploy Oracle's **Fluent Bit** OCI Logging plugin DaemonSet (authenticating via `shopsphere-oke-nodes` dynamic group — zero static keys).
- **Option B — Grafana Loki (optional in-cluster):** If you want logs searchable directly beside Prometheus graphs in Grafana, install `loki-stack` in `monitoring`. Pick **one** primary log backend to avoid paying for duplicate ingestion.

✅ **Verify:** OCI Console → **Observability & Management → Logging → Search** returns live Load Balancer, VCN Flow, WAF, and container JSON logs within 2–3 minutes, and every log has explicit retention (e.g. 30 days) configured.

---

## 8. Configure OCI Notifications and Alert Routing

### 8.1 Verify topic and add confirmed subscriptions (OCI Console — Manual)

Phase 1 section 10.3 already created topic **`shopsphere-alerts`** in **`shopsphere-security`**. Verify it and add any additional Email, Slack, or PagerDuty subscriptions in OCI Console:

1. Open **Menu (☰) → Developer Services → Application Integration → Notifications** (compartment **`shopsphere-security`**).
2. Click **`shopsphere-alerts`** → under **Resources**, click **Subscriptions** → **Create Subscription**.
3. Choose **Protocol** (`Email`, `Slack`, or `PagerDuty`), enter your endpoint (e.g. `oncall@example.com`), and click **Create**.
4. Open the confirmation email / webhook prompt and **confirm the subscription** so its status changes from `Pending` to **`Active`**.

> **Silent failure trap:** Unconfirmed OCI Notifications subscriptions stay in `Pending` state and silently drop every alert. Always verify **State = `Active`** in the OCI Console.

### 8.2 Tune thresholds using real baselines

| Alert | Starting Threshold | How to Tune After Phase 13 Load Tests |
|---|---|---|
| CPU utilization | `> 80%` for 5m | App pods near 80% are normal while HPA scales — alert on sustained saturation or node CPU > 85% |
| Memory utilization | `> 85%` for 5m | Watch for monotonic upward slope (memory leaks), not just spikes |
| HTTP 5xx rate | `> 5%` for 10m (or `> 2×` 7-day baseline) | Use error **ratio** rather than raw count so traffic growth doesn't spam false alerts |
| Pod restarts | `> 3` in 15m or `CrashLoopBackOff` | Critical — pages immediately |
| DB connectivity / pool | Connection failures or pool `> 80%` | Separate DB down (Critical) from high pool utilization (Warning) |
| Deployment rollout | Stalled `> 10m` | Catch stuck surges or failing `/ready` probes early |

### 8.3 Routing hygiene

- **Severity separation:** `critical` → PagerDuty / urgent on-call email; `warning` → Slack `#shopsphere-alerts` channel; `info` → dashboard only.
- **Deduplication & grouping:** Configure Alertmanager `group_by: ['alertname', 'service']` so a single HeatWave outage sends **one** grouped incident alert instead of 50 pod alerts.
- **Runbooks:** Every alert annotation includes a `runbook_url` pointing directly to the matching recovery scenario in `docs/disaster-recovery.md` (Phase 13).

✅ **Verify (in OCI Console):** Open **`shopsphere-alerts`** → click **Publish Message** → Title: `Test`, Body: `ShopSphere alert test` → click **Publish** and confirm it arrives in your inbox / Slack channel.

---

## 9. Troubleshooting Command Reference and Incident Triage Flow

### 9.1 Essential `kubectl` Diagnostic Commands

```bash
export KUBECONFIG=~/.kube/shopsphere-tunnel.config

# 1. Node & pod CPU/memory pressure (requires Metrics Server)
kubectl top nodes
kubectl top pods -A --sort-by=memory
kubectl top pods -n shopsphere --sort-by=cpu

# 2. Cluster events sorted chronologically (fastest way to spot OOM, evictions, probe/pull errors)
kubectl get events -n shopsphere --sort-by=.lastTimestamp
kubectl get events -A --field-selector type=Warning --sort-by=.lastTimestamp

# 3. Application logs (live, crashed previous container, or across all replicas)
kubectl logs deployment/product-service -n shopsphere --tail=100
kubectl logs -f deployment/product-service -n shopsphere
kubectl logs deployment/product-service -n shopsphere --previous
kubectl logs -l app.kubernetes.io/name=product-service -n shopsphere --tail=200

# 4. Pod restart count and last termination reason (OOMKilled? Exit code 1?)
kubectl get pods -n shopsphere \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}restarts={.status.containerStatuses[0].restartCount}{"\t"}last={.status.containerStatuses[0].lastState}{"\n"}{end}'

# 5. Deep pod inspection (scheduling, image pull, probe failures, volume mounts)
kubectl describe pod <pod-name> -n shopsphere

# 6. Rollout & Argo CD state
kubectl rollout status deployment/product-service -n shopsphere
kubectl rollout history deployment/product-service -n shopsphere
kubectl get applications -n argocd

# 7. Service endpoints & HPA state (verify ready pods are actually receiving traffic)
kubectl get endpoints product-service -n shopsphere
kubectl get hpa -n shopsphere
kubectl describe hpa product-service -n shopsphere

# 8. OCI Native Ingress & Load Balancer troubleshooting (NOT ingress-nginx!)
kubectl describe ingress shopsphere -n shopsphere
kubectl logs -n native-ingress-controller-system -l app=oci-native-ingress-controller --tail=100

# 9. External Secrets sync check
kubectl get secretstore,externalsecrets -n shopsphere

# 10. In-cluster connectivity & NetworkPolicy test (using ephemeral debug pod or curl)
kubectl -n shopsphere exec -it deployment/order-service -- \
  python -c "import urllib.request; print(urllib.request.urlopen('http://product-service:8000/ready', timeout=3).read())"
```

### 9.2 Seven-Step Incident Triage Flow

When an alert fires:
1. **Identify the symptom:** 5xx spike, latency jump, pod restarts, or DB/LB health drop?
2. **Check Grafana:** Is it one microservice, one node, or all services? Did an Argo CD sync happen right before the inflection point?
3. **Check Kubernetes events:** `kubectl get events -n shopsphere --sort-by=.lastTimestamp` (OOMKilled, FailedScheduling, Unhealthy probe, ImagePullBackOff).
4. **Inspect logs (including `--previous`):** Search OCI Logging or `kubectl logs` by `request_id` (`X-Request-ID`) to follow one failing checkout across `order → product → payment → notification`.
5. **Inspect pod / endpoints / HPA / Ingress:** `kubectl describe pod`, `kubectl get endpoints`, `kubectl logs -n native-ingress-controller-system ...`.
6. **Correlate cloud layer:** Check HeatWave CPU/connections and OCI Load Balancer backend health in OCI Monitoring.
7. **Mitigate safely:** For a bad release, **`git revert`** in `shopsphere-gitops` (Phase 10) for a durable rollback (or `kubectl rollout undo` for immediate emergency relief followed immediately by `git revert`).

---

## 10. Validation Checklist

| # | Check | Done |
|---|---|---|
| 1 | `kube-prometheus-stack` installed in `monitoring` with rightsized limits, `shopsphere-block` PVCs, and 7d retention | ☐ |
| 2 | Grafana secured with custom secret (or SSO), non-public access, and `OCI Monitoring` data source connected via Workload Identity | ☐ |
| 3 | All 6 Python services expose `/metrics` via `shopsphere-common/app_factory.py` + bounded-cardinality custom metrics | ☐ |
| 4 | NetworkPolicy allows `monitoring` namespace to scrape TCP 8000 in `shopsphere`; Prometheus targets all show `UP` | ☐ |
| 5 | `PrometheusRule` alerts loaded and visible in Prometheus/Alertmanager with `runbook_url` annotations | ☐ |
| 6 | OCI Monitoring alarms configured for HeatWave MySQL, OCI LB, Compute, and Object Storage with 3–5m pending duration | ☐ |
| 7 | `shopsphere-log-group` created in `shopsphere-security` with VCN Flow, LB, WAF, OKE audit, and Object Storage logs + 30-day retention | ☐ |
| 8 | Container JSON logs include `X-Request-ID` correlation and contain zero secrets or PII | ☐ |
| 9 | OCI Notifications `shopsphere-alerts` has `ACTIVE` (confirmed) subscriptions and passed a test publish | ☐ |
| 10 | Triage commands (`top`, `events`, `logs --previous`, `endpoints`, `native-ingress-controller-system`) verified | ☐ |

---

## 11. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Prometheus shows 0 targets for `shopsphere` | `ServiceMonitor` missing `release: monitoring` label or `selector` doesn't match Service labels | Check `kubectl get prometheus -n monitoring -o yaml \| grep -A3 serviceMonitorSelector` and confirm Service labels & named port `http` |
| Prometheus target exists but shows `context deadline exceeded` | `default-deny-all` NetworkPolicy in `shopsphere` blocks traffic from namespace `monitoring` | Apply `netpol-allow-monitoring.yaml` (section 5.3) and confirm `monitoring` namespace has label `kubernetes.io/metadata.name: monitoring` |
| `kubectl top pods` fails with `Metrics API not available` | Metrics Server is missing (Prometheus alone does not provide `metrics.k8s.io`) | Install/verify Kubernetes Metrics Server (`kubectl get apiservice v1beta1.metrics.k8s.io`) |
| Prometheus or Grafana loses dashboards/history after pod restart | `storageSpec` / `grafana.persistence.enabled` was left false (`emptyDir`) | Enable PVCs with `shopsphere-block` StorageClass and run `helm upgrade` |
| Monitoring install causes OOMKills on OKE nodes | Installed default chart values without resource limits | Apply `monitoring-values.yaml` (section 3.1) or move monitoring onto a dedicated node pool |
| OCI Alarms fire in Console but no email arrives | Subscription is still `PENDING` (confirmation email not clicked) | Check OCI Notifications → `shopsphere-alerts` → Subscriptions → resend & confirm |

---

## 12. Pitfalls and Hardening Checklist

### Pitfalls

1. **Unbounded Prometheus label cardinality.** Putting `user_id`, `product_id`, or `order_id` into metric labels will OOM-kill Prometheus within hours.
2. **Installing `kube-prometheus-stack` without PVCs or retention caps.** Disk fills silently or all historical graphs wipe on every node drain.
3. **Leaving OCI Log retention unbounded.** VCN Flow Logs and LB access logs grow fast; always set 30-day retention and archive compliance logs to Object Storage.
4. **Alert fatigue from untuned thresholds.** An alarm that fires on normal traffic gets muted and ignored during a real outage.
5. **Exposing Grafana or Prometheus publicly.** Metrics reveal internal architecture, pod names, and traffic patterns — keep them private behind Bastion or internal TLS + SSO.

### Hardening checklist

- [ ] Prometheus & Grafana backed by encrypted `shopsphere-block` PVCs with bounded retention (`7d` / `15GB`)
- [ ] Grafana default password replaced (stored in OCI Vault / SSO enabled) and `allow_sign_up = false`
- [ ] OCI Monitoring data source authenticates via Workload Identity (no static OCI API keys in Grafana)
- [ ] `/metrics` is never routed through the public OCI Load Balancer Ingress
- [ ] Structured JSON app logs scrub credentials/PII and carry `X-Request-ID` across service hops
- [ ] All OCI Logging streams have explicit retention rules (e.g. 30 days)
- [ ] Critical alerts page; warning alerts route to chat; every alert links to a runbook

---

*End of Phase 12 (Manual). Next: **[Phase 13](./Phase-13.md)** – HA, Backup/DR Drills, Load Testing & Terraform.*
