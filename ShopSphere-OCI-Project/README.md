# ShopSphere on OCI — Complete 12-Phase Production Engineering Guide

A hands-on, production-grade roadmap for building, deploying, automating, securing, observing, and stress-testing **ShopSphere** — a 7-component e-commerce microservices platform (React/Nginx frontend + 6 Python FastAPI microservices + RabbitMQ + MySQL HeatWave) on **Oracle Cloud Infrastructure (OCI)** and **OKE (Oracle Kubernetes Engine)**.

Every phase builds directly on the previous one with consistent compartment names, CIDR plans, IAM policies, OCIR image names, Helm charts, secrets, and verification checklists.

---

## Complete 12-Phase Roadmap

| Phase | Title | Core Deliverables | Guide |
|---|---|---|---|
| **Phase 1** | OCI Account & Foundation | Parent `Shopsphere` + 5 child compartments (`network`, `security`, `platform`, `app`, `data`), IAM groups/policies, dynamic group, MFA, cost-tracking tags, monthly budget, Audit, Cloud Guard, `shopsphere-alerts` topic | [Phase-1.md](./Phase-1.md) |
| **Phase 2** | Building OCI Networking from Scratch | VCN (`10.0.0.0/16`), IGW, NAT GW, Service GW, 5 subnets (`10.0.1.0/24` LB public; `10.0.2.0/24` OKE workers; `10.0.3.0/24` OKE API; `10.0.4.0/24` DB; `10.0.5.0/24` Bastion), locked-down Security Lists & 5 NSGs | [Phase-2.md](./Phase-2.md) |
| **Phase 3** | Bastion & Secure Administration | Private OCI Bastion service, scoped IAM policies, SSH session & target keys, managed & port-forwarding tunnels, OKE Workload Identity policy pattern | [Phase-3.md](./Phase-3.md) |
| **Phase 4** | Create the OKE Kubernetes Cluster | Enhanced private-endpoint OKE cluster `shopsphere-oke-cluster`, system + `pool=app` worker node pools, Bastion API tunnel (`~/.kube/shopsphere-tunnel.config`), `kubectl` & `helm` setup | [Phase-4.md](./Phase-4.md) |
| **Phase 5** | OCI Container Registry (OCIR) | 7 private OCIR repositories in `shopsphere-platform`, dedicated pull-only user `shopsphere-ocir-puller`, Docker setup, immutable tagging, `ocir-secret` in namespace `shopsphere` | [Phase-5.md](./Phase-5.md) |
| **Phase 6** | MySQL HeatWave, Object Storage & Persistent Volumes | Private MySQL HeatWave (`shopsphere-mysql` in `10.0.4.0/24`, TLS), per-service schemas & least-privilege users, `shopsphere-assets` & `shopsphere-backups` buckets, encrypted `shopsphere-block` StorageClass | [Phase-6.md](./Phase-6.md) |
| **Phase 7** | Build the ShopSphere E-Commerce Application | Shared `shopsphere-common` library (`app_factory`, JSON logging with `X-Request-ID`, `/health` & `/ready`), 6 FastAPI services + React/Nginx frontend, outbox + RabbitMQ events, hashed `requirements.txt`, parameterised `services/Dockerfile`, pytest & smoke tests | [Phase-7.md](./Phase-7.md) |
| **Phase 8** | Kubernetes & Helm: Deploy ShopSphere to OKE | Reusable `shopsphere-service` Helm chart + `rabbitmq` StatefulSet + `shopsphere-platform` (Quota, LimitRange, NetworkPolicies), **OCI Native Ingress Controller** (`shopsphere-oci`) + `cert-manager`, end-to-end TLS & zero-downtime rollout test | [Phase-8.md](./Phase-8.md) |
| **Phase 9** | CI/CD with GitHub Actions & GitOps with Argo CD | `shopsphere` + `shopsphere-oci` + private `shopsphere-gitops`, scoped `shopsphere-ci` / OIDC auth, pytest + Docker build + Trivy scan + immutable `git-<sha>` & `@sha256:` push, automated GitOps bump, pinned Argo CD, `AppProject` + multi-source `ApplicationSet`, drift self-heal & `git revert` rollback | [Phase-9.md](./Phase-9.md) |
| **Phase 10** | Production Security Hardening | Compartment-scoped OCI IAM + Workload Identity, `shopsphere-vault` (HSM AES-256) + External Secrets Operator (ESO) + Reloader, end-to-end TLS 1.2/1.3, OCI WAF tuned & enforced, `enforce=restricted` Pod Security, minimal Kubernetes RBAC, CNI-verified NetworkPolicies, audit evidence commands | [Phase-10.md](./Phase-10.md) |
| **Phase 11** | Monitoring, Logging & Observability | Rightsized `kube-prometheus-stack` with `shopsphere-block` PVCs & 7d retention, secured Grafana + `oci-metrics-datasource` (Workload Identity), FastAPI `/metrics` in `shopsphere-common`, `ServiceMonitor` + NetworkPolicy scrape rule + `PrometheusRule`, OCI Monitoring alarms, `shopsphere-log-group` (30d retention), OCI Notifications, 7-step triage runbook | [Phase-11.md](./Phase-11.md) |
| **Phase 12** | HA, Backup, Disaster Recovery, Load Testing & Terraform | Multi-node/AD `topologySpreadConstraints`, PDB (`AlwaysAllow`), hardened HPA (`minReplicas: 2`, 300s stabilization), zero-downtime `RollingUpdate`, HeatWave PITR + `shopsphere-backups` dumps + restore drill, `docs/disaster-recovery.md`, staged `k6` load tests, 6 failure drills & scorecard, **Complete Terraform Automation (Section 24)**, **Final ShopSphere Architecture (Section 25)** | [Phase-12.md](./Phase-12.md) |

---

## Core Architecture Constants (Consistent Across All 12 Phases)

| Resource | Standard Name / Value | Defined In |
|---|---|---|
| **Compartment Tree** | `Shopsphere` → `shopsphere-network`, `shopsphere-security`, `shopsphere-platform`, `shopsphere-app`, `shopsphere-data` | Phase 1 |
| **VCN & Subnets** | `10.0.0.0/16` — LB `10.0.1.0/24` (public), Workers `10.0.2.0/24`, OKE API `10.0.3.0/24`, DB `10.0.4.0/24`, Bastion `10.0.5.0/24` | Phase 2 |
| **OKE Cluster** | `shopsphere-oke-cluster` (Enhanced, private API endpoint, `pool=app` workers) | Phase 4 |
| **OCIR Repositories** | `shopsphere-{frontend,user-service,product-service,cart-service,order-service,payment-service,notification-service}` + `rabbitmq` in `shopsphere-platform` | Phases 5 & 8 |
| **Database & Buckets** | `shopsphere-mysql` (HeatWave, TLS, `10.0.4.0/24`), `shopsphere-assets`, `shopsphere-backups`, `shopsphere-tfstate` | Phases 6 & 12 |
| **Kubernetes Namespaces** | `shopsphere` (`enforce=restricted`), `monitoring`, `argocd`, `external-secrets`, `cert-manager`, `native-ingress-controller-system` | Phases 8–11 |
| **Ingress & Load Balancer** | OCI Native Ingress Controller (`ingressClassName: shopsphere-oci`) → `shopsphere-lb` + OCI WAF (`shopsphere-waf-policy`) | Phases 8 & 10 |
| **Secrets & Observability** | `shopsphere-vault` (HSM) + ESO (`oci-vault`), `shopsphere-log-group`, `shopsphere-alerts` | Phases 1, 10, 11 |

---

## Recommended Execution Order

1. Complete **Phases 1 → 8** manually to understand every OCI, networking, database, container, and Kubernetes detail first-hand.
2. Automate builds and cluster reconciliation in **Phase 9** before scaling to multiple environments.
3. Lock down IAM, Vault/ESO, TLS, WAF, PSS, RBAC, and NetworkPolicies in **Phase 10**.
4. Instrument metrics, dashboards, logs, and alerts in **Phase 11** *before* running load or failure drills.
5. Prove resilience with `k6`, the 6 failure drills, and DB restore timing in **Phase 12**, then codify and import the entire estate into Terraform (Section 24).
