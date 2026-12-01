# Phase 10 (Manual) – CI/CD (GitHub Actions) & GitOps (Argo CD)

Turn the manual `docker build` + `helm upgrade` workflow from Phases 6–9 into an automated, auditable delivery pipeline: **GitHub Actions** tests, builds, scans, and publishes immutable images to **OCIR**, updates the desired image tag and digest in a dedicated **GitOps repository**, and **Argo CD** continuously reconciles the **OKE** cluster to match Git.

Everything is set up **step by step by hand**: you create the repositories, secrets, workflows, GitOps structure, Argo CD installation, `AppProject`, and `ApplicationSet`, and verify every link in the chain.

> **Builds on Phases 1 to 9.**
> - Compartments: `Shopsphere` parent, with `shopsphere-platform` (OKE cluster `shopsphere-oke-cluster`, OCIR repositories) and `shopsphere-security` (Vault, notifications) (Phase 1).
> - Private OKE cluster `shopsphere-oke-cluster` reached through your **Bastion tunnel** and `~/.kube/shopsphere-tunnel.config` (Phase 5).
> - Seven OCIR repositories in `shopsphere-platform`: `shopsphere-frontend`, `shopsphere-user-service`, `shopsphere-product-service`, `shopsphere-cart-service`, `shopsphere-order-service`, `shopsphere-payment-service`, `shopsphere-notification-service`, plus mirrored `rabbitmq`, and `ocir-secret` in namespace `shopsphere` (Phases 6 and 9).
> - Application source code in `~/shopsphere` (`frontend/` with `frontend/Dockerfile`, `services/common/` shared library, `services/<service>/` with hashed `requirements.txt` and `pytest`, and ONE parameterised `services/Dockerfile` using `--build-arg SERVICE=<name>`) (Phase 8).
> - Helm charts in `~/shopsphere-oci/kubernetes/`: one reusable `helm-charts/shopsphere-service`, `helm-charts/rabbitmq`, `helm-charts/shopsphere-platform`, plus `ingress/` manifests (Phase 9).

> **How to use this guide:** Work top to bottom, tick each ✅ **Verify**, and never commit secrets, PATs, or OCI auth tokens to Git.

---

## Table of Contents

1. [Objective and Design](#1-objective-and-design)
2. [Pre-flight Checks](#2-pre-flight-checks)
3. [Create the GitHub Repositories and Branch Protection](#3-create-the-github-repositories-and-branch-protection)
4. [Configure OCIR Authentication for CI](#4-configure-ocir-authentication-for-ci)
5. [Create the GitHub Actions CI Workflow (Test, Build, Scan, Push)](#5-create-the-github-actions-ci-workflow-test-build-scan-push)
6. [Create the GitOps Repository Structure](#6-create-the-gitops-repository-structure)
7. [Automate Tag and Digest Updates from CI to GitOps](#7-automate-tag-and-digest-updates-from-ci-to-gitops)
8. [Install Argo CD (Pinned Version)](#8-install-argo-cd-pinned-version)
9. [Access Argo CD and Configure Repository Credentials](#9-access-argo-cd-and-configure-repository-credentials)
10. [Create the AppProject, Multi-Source Applications and ApplicationSet](#10-create-the-appproject-multi-source-applications-and-applicationset)
11. [Test the Full GitOps Loop (Sync, Drift Self-Heal and Rollback)](#11-test-the-full-gitops-loop-sync-drift-self-heal-and-rollback)
12. [Environment Promotion Flow (Dev to Staging to Production)](#12-environment-promotion-flow-dev-to-staging-to-production)
13. [Validation Checklist](#13-validation-checklist)
14. [Troubleshooting](#14-troubleshooting)
15. [Pitfalls and Hardening Checklist](#15-pitfalls-and-hardening-checklist)

---

## 1. Objective and Design

### 1.1 End-to-End Delivery Flow

```text
Developer pushes to shopsphere (main)
        │
        ▼
GitHub Actions CI (per service / matrix):
  1. pytest (with services/common + hashed requirements.txt)
  2. docker build (-f services/Dockerfile --build-arg SERVICE=<name> services)
  3. Trivy vulnerability scan (fail on HIGH,CRITICAL)
  4. docker login <region>.ocir.io (--password-stdin) → push git-<short-sha>
  5. Capture immutable image digest (@sha256:...)
        │
        ▼
CI commits tag + digest bump to shopsphere-gitops
  (environments/dev/<service>/values.yaml)
        │
        ▼
Argo CD (in-cluster on OKE, namespace: argocd)
  • Multi-source ApplicationSet:
      Source 1: Helm chart from shopsphere-oci (or shopsphere)
      Source 2: Per-env values from shopsphere-gitops ($values)
  • Renders Helm → reconciles OKE namespace `shopsphere`
        │
        ▼
RollingUpdate (maxSurge: 1, maxUnavailable: 0)
  • /ready gates traffic; HPA scales independently (ignoreDifferences)
        │
        ▼
Promotion: PR copies verified tag + digest
  environments/dev/ → environments/staging/ → environments/production/ (with approvals)
```

### 1.2 Why Two (or Three) Repositories

| Repository | Contents | Visibility | Who writes to it |
|---|---|---|---|
| `shopsphere` | Application source code (`frontend/`, `services/`, `services/Dockerfile`, tests) | Private (or Public) | Developers, CI (tags/releases) |
| `shopsphere-oci` | Platform & infrastructure code (`terraform/`, `kubernetes/helm-charts/`, `monitoring/`, `docs/`) | Private | Platform / infra engineers |
| `shopsphere-gitops` | Desired Kubernetes state per environment (`applications/`, `environments/{dev,staging,production}/`) | **Private** | CI release bot (dev auto-bump), platform/release engineers (staging/prod PRs) |

> If you prefer the classic **two-repo** layout (`shopsphere` + `shopsphere-gitops`), place `kubernetes/helm-charts/` inside `shopsphere` (or directly inside `shopsphere-gitops`). This guide uses the multi-source pattern so Helm charts stay versioned cleanly and per-environment values live in `shopsphere-gitops`.

Why separate code from desired cluster state:

1. **Clean deployment audit trail.** `git log` in `shopsphere-gitops` is a pure timeline of every deployment — who changed what tag/digest, when, and why.
2. **Instant, auditable rollback.** Rolling back a broken release is a single `git revert` commit in `shopsphere-gitops`. Argo CD reconciles automatically.
3. **Least-privilege separation.** Application developers do not need write access to production deployment manifests; CI uses a tightly scoped token restricted to `shopsphere-gitops`.
4. **No CI churn.** Automated commits updating `values.yaml` never re-trigger application build pipelines.

### 1.3 Corrections to Common Explanations

| Common statement | What this guide does instead, and why |
|---|---|
| "`working-directory: services/product-service` then `docker build .`" | Phase 8 uses **one parameterised `services/Dockerfile`** with build context `./services` so it can copy `common/` alongside `${SERVICE}/`. Running `docker build .` inside `services/product-service` fails because neither the Dockerfile nor `common/` is in that context |
| "Run `pip install -r requirements.txt` and `pytest`" | Phase 8 locks dependencies with hashes (`--require-hashes`), puts test tools in `requirements-dev.txt`, and installs the shared package with `pip install --no-deps -e ../common`. CI must match that exact sequence |
| "Create 7 Helm charts under `kubernetes/helm-charts/<service>`" | Phase 9 uses **one reusable chart** (`kubernetes/helm-charts/shopsphere-service`) plus `rabbitmq` and `shopsphere-platform`. The `ApplicationSet` renders the same chart with each service's `values.yaml` |
| "Install Argo CD from `.../stable/manifests/install.yaml`" | `stable` is a moving target and breaks reproducibility. Pin an explicit release tag (e.g. `v2.13.x` — verify the latest stable release first) or manage Argo CD via Helm |
| "Enable `prune: true` everywhere immediately" | Automatic pruning deletes cluster workloads if a file is accidentally moved or deleted in Git. Keep `prune: false` initially, pair with `PruneLast=true`, preview with `argocd app diff`, and gate production behind manual sync or PR approvals |
| "Use `argocd app rollback` to roll back in production" | With `selfHeal: true`, an imperative Argo CD rollback is immediately overwritten on the next Git sync. The durable rollback is always **`git revert`** in `shopsphere-gitops` |
| "Let Argo CD manage `/spec/replicas` alongside an HPA" | Argo CD will fight the HPA and permanently show `OutOfSync`. Configure `ignoreDifferences` on `/spec/replicas` for Deployments |
| "Use a personal classic GitHub PAT for CI → GitOps pushes" | Classic PATs grant access to every repo your account touches. Use a **fine-grained PAT** (scoped to `shopsphere-gitops`, `Contents: Read and write` only) or a **GitHub App** |
| "Push `latest` or overwrite `v1.0.0` on every commit" | Phase 9's Helm chart intentionally rejects `latest`. Always push an immutable `git-<short-sha>` tag and record the `@sha256:...` digest |

---

## 2. Pre-flight Checks

| Check | How |
|---|---|
| Connected to **`shopsphere-bastion-vm`** via **PuTTY** (Phase 2) & `kubectl` working | `kubectl get nodes` directly inside `shopsphere-bastion-vm` *(for viewing Argo CD UI in your Windows browser, add PuTTY **Connection → SSH → Tunnels → Source port `8080`, Destination `127.0.0.1:8080` → Add**)* |
| Phase 9 releases healthy in `shopsphere` | `helm list -n shopsphere` and `kubectl get pods -n shopsphere` |
| OCIR repositories exist in `shopsphere-platform` | Phase 6, section 5 (all 7 app repos + `rabbitmq`) |
| `ocir-secret` exists in `shopsphere` | `kubectl -n shopsphere get secret ocir-secret` |
| Local Git and GitHub account ready | `git --version` |
| `yq` installed locally (for testing updates) | `yq --version` (Mike Farah's Go `yq` v4+) |

```bash
# Run inside PuTTY on shopsphere-bastion-vm (or with local tunnel kubeconfig):
source ~/shopsphere-oci/.env.oci   # sets OCIR_HOST, OCIR_NS, REGION_KEY, etc.
kubectl get nodes
helm list -n shopsphere
```

✅ **Verify:** `kubectl get nodes` shows `Ready` workers, `helm list -n shopsphere` lists your Phase 9 releases, and `$OCIR_HOST` / `$OCIR_NS` are set.

---

## 3. Create the GitHub Repositories and Branch Protection

### 3.1 Create the repositories

1. In GitHub, create (or verify) the repositories under your user or organization (`<YOUR_ORG>`):
   - **`shopsphere`** — application source code from Phase 8 (`~/shopsphere`).
   - **`shopsphere-oci`** — Helm charts (`kubernetes/helm-charts/`), Terraform, monitoring, and docs (`~/shopsphere-oci`).
   - **`shopsphere-gitops`** — **Private** repository for desired Kubernetes state and Argo CD manifests.

2. Initialize `shopsphere-gitops` locally:

```bash
mkdir -p ~/shopsphere-gitops
cd ~/shopsphere-gitops
git init -b main
git remote add origin https://github.com/<YOUR_ORG>/shopsphere-gitops.git
```

### 3.2 Configure branch protection (all repos, especially `shopsphere-gitops`)

In GitHub → Repository → **Settings** → **Branches** (or **Rules → Rulesets**) → protect `main`:

| Setting | `shopsphere` | `shopsphere-gitops` |
|---|---|---|
| Require pull request before merging | Enabled (1+ reviewer in team setups) | Enabled for `staging/` and `production/` (allow CI bot via GitHub App bypass or PR flow for `dev/`) |
| Require status checks to pass | CI test job(s) | YAML lint + `helm template` validation |
| Require linear history / signed commits | Recommended | Recommended |
| Block force pushes & branch deletion | **Enabled** | **Enabled** |
| Restrict who can push to `main` | Maintainers | Release engineers + scoped CI bot |

✅ **Verify:** `shopsphere`, `shopsphere-oci`, and private `shopsphere-gitops` exist on GitHub with `main` protected against force pushes and deletions.

---

## 4. Configure OCIR Authentication for CI

Never reuse your personal OCI administrator credentials in CI. Pick **one** of the two approaches below and apply it consistently.

### Option A — Dedicated OCI CI User + Auth Token (Simplest to start)

#### 4.1 Create a scoped OCI group, policy, and CI user

1. Console → **Identity & Security** → **Domains** → your domain → **Groups** → **Create group**:
   - **Name:** `shopsphere-ci`
   - **Description:** `CI/CD automation for ShopSphere OCIR image publishing`
2. Console → **Identity & Security** → **Policies** (root compartment) → edit `shopsphere-core-policies` (or create `shopsphere-ci-policies`) and add:

```text
Allow group shopsphere-ci to manage repos in compartment Shopsphere:shopsphere-platform
```

> Notice the compartment is **`shopsphere-platform`** (where Phase 6 created your OCIR repos) — not `Shopsphere` root and not tenancy-wide. `manage repos` grants push + pull only on OCIR repositories in that compartment.

3. Create a dedicated user `shopsphere-ci-bot` (no console password needed, API/Auth Token only), assign it to `shopsphere-ci`, and open **Auth tokens** → **Generate token** (description: `github-actions-ocir-push`, note the creation date for 90-day rotation).

#### 4.2 Add GitHub Actions repository secrets

In GitHub → `shopsphere` → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**:

| Secret Name | Example Value | Notes |
|---|---|---|
| `OCI_REGION_KEY` | `iad` or `bom` | Must match the exact region key used in Phase 6 (`OCIR_HOST=<key>.ocir.io`) |
| `OCI_NAMESPACE` | `ax1234567890` | Tenancy Object Storage namespace |
| `OCI_USERNAME` | `<namespace>/OracleIdentityCloudService/shopsphere-ci-bot` (or `<namespace>/shopsphere-ci-bot` for default domain) | Verify exact format from Phase 6 section 7.1 |
| `OCI_AUTH_TOKEN` | `<generated-auth-token>` | Never echo, never pass via `-p`; always use `--password-stdin` |
| `GITOPS_TOKEN` | `<fine-grained PAT>` | Scoped **only** to `shopsphere-gitops` with `Contents: Read and write` (created in section 7) |

### Option B — Workload Identity Federation via GitHub OIDC (Recommended for Production)

Eliminates static long-lived tokens completely:

1. In OCI **Identity Domains**, configure an OIDC Identity Provider / Token Exchange trust for `https://token.actions.githubusercontent.com`.
2. Create a matching rule / dynamic group restricted to your exact repo and branch:
   `sub = 'repo:<YOUR_ORG>/shopsphere:ref:refs/heads/main'`
3. Grant that dynamic group **only**:
   `Allow dynamic-group shopsphere-github-ci to manage repos in compartment Shopsphere:shopsphere-platform`
4. In the GitHub Actions workflow, add `permissions: { contents: read, id-token: write }`, request the short-lived OIDC JWT, and exchange it for a short-lived OCI session/registry token before `docker login`.

✅ **Verify:** `shopsphere-ci` has `manage repos` scoped strictly to `shopsphere-platform`, and all required secrets exist in the `shopsphere` GitHub repository.

---

## 5. Create the GitHub Actions CI Workflow (Test, Build, Scan, Push)

### 5.1 Python microservice workflow (`.github/workflows/product-service.yml`)

Create this file in the **`shopsphere`** application repository (`~/shopsphere/.github/workflows/product-service.yml`). Notice how it honors **Phase 8's actual structure**:
- Shared library `services/common/` triggers rebuilds too.
- Hashed `requirements.txt` + `requirements-dev.txt` + `pip install --no-deps -e ../common`.
- Parameterised `services/Dockerfile` built with context `./services` and `--build-arg SERVICE=product-service`.
- Trivy scans the built image **before** pushing to OCIR and fails on `HIGH`/`CRITICAL` vulnerabilities.
- Pull requests run tests + build + scan, **never push** to OCIR.
- Pushes to `main` publish `git-<short-sha>` and export the immutable `IMAGE_DIGEST` (`sha256:...`) for the GitOps update job.

```yaml
name: Product Service CI

on:
  push:
    branches: [main]
    paths:
      - 'services/product-service/**'
      - 'services/common/**'
      - 'services/Dockerfile'
      - '.github/workflows/product-service.yml'
  pull_request:
    branches: [main]
    paths:
      - 'services/product-service/**'
      - 'services/common/**'
      - 'services/Dockerfile'
      - '.github/workflows/product-service.yml'

permissions:
  contents: read

# Cancel superseded runs on the same branch/PR
concurrency:
  group: product-service-${{ github.ref }}
  cancel-in-progress: true

env:
  SERVICE_NAME: product-service
  IMAGE_NAME: shopsphere-product-service
  PYTHON_VERSION: "3.12"

jobs:
  test:
    name: Unit Tests & Dependency Audit
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: services/product-service
    steps:
      - name: Checkout application repo
        uses: actions/checkout@v4 # In production, pin to full commit SHA

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ env.PYTHON_VERSION }}
          cache: pip
          cache-dependency-path: |
            services/product-service/requirements.txt
            services/product-service/requirements-dev.txt

      - name: Install locked dependencies and shared library
        run: |
          python -m pip install --upgrade pip
          pip install --require-hashes -r requirements.txt
          pip install -r requirements-dev.txt
          pip install --no-deps -e ../common

      - name: Run pytest
        run: python -m pytest -q

  build-scan-push:
    name: Build, Scan & Push to OCIR
    needs: test
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.vars.outputs.image_tag }}
      image_digest: ${{ steps.push.outputs.digest }}
    steps:
      - name: Checkout application repo
        uses: actions/checkout@v4

      - name: Set image variables
        id: vars
        run: |
          SHORT_SHA="${GITHUB_SHA::7}"
          TAG="git-${SHORT_SHA}"
          OCIR_HOST="${{ secrets.OCI_REGION_KEY }}.ocir.io"
          OCIR_PATH="${OCIR_HOST}/${{ secrets.OCI_NAMESPACE }}/${IMAGE_NAME}"
          echo "SHORT_SHA=${SHORT_SHA}" >> "$GITHUB_ENV"
          echo "IMAGE_TAG=${TAG}" >> "$GITHUB_ENV"
          echo "OCIR_HOST=${OCIR_HOST}" >> "$GITHUB_ENV"
          echo "OCIR_PATH=${OCIR_PATH}" >> "$GITHUB_ENV"
          echo "image_tag=${TAG}" >> "$GITHUB_OUTPUT"

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Build container image (local load for scanning)
        run: |
          docker build \
            -f services/Dockerfile \
            --build-arg SERVICE="${SERVICE_NAME}" \
            -t "${OCIR_PATH}:${IMAGE_TAG}" \
            services

      - name: Scan image with Trivy
        uses: aquasecurity/trivy-action@0.28.0 # Pin to full commit SHA in production
        with:
          image-ref: ${{ env.OCIR_PATH }}:${{ env.IMAGE_TAG }}
          format: table
          ignore-unfixed: true
          vuln-type: os,library
          severity: HIGH,CRITICAL
          exit-code: '1'

      - name: Log in to OCIR (main branch pushes only)
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        run: |
          printf '%s' "${{ secrets.OCI_AUTH_TOKEN }}" | \
            docker login "${OCIR_HOST}" \
              -u "${{ secrets.OCI_USERNAME }}" \
              --password-stdin

      - name: Push immutable image tag to OCIR
        id: push
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        run: |
          docker push "${OCIR_PATH}:${IMAGE_TAG}"
          DIGEST="$(docker inspect --format='{{index .RepoDigests 0}}' "${OCIR_PATH}:${IMAGE_TAG}" | awk -F'@' '{print $2}')"
          echo "Pushed ${OCIR_PATH}:${IMAGE_TAG}@${DIGEST}"
          echo "digest=${DIGEST}" >> "$GITHUB_OUTPUT"
```

> **Architecture note (Free Tier Ampere / ARM64 vs AMD64):** GitHub's `ubuntu-latest` runner is `linux/amd64`. If your Phase 5 OKE nodes are **Ampere (`arm64`)**, add `uses: docker/setup-qemu-action@v3` and pass `--platform linux/arm64` (or `linux/amd64,linux/arm64` multi-arch build with `docker buildx build --push`). Check your node architecture with `kubectl get nodes -L kubernetes.io/arch`.

### 5.2 Scaling CI to All 7 Components

You have two clean options:
1. **One workflow file per service** (`user-service.yml`, `product-service.yml`, `cart-service.yml`, `order-service.yml`, `payment-service.yml`, `notification-service.yml`, plus `frontend.yml` using `frontend/Dockerfile` and `npm ci && npm run build`), each with its own `paths:` filter.
2. **One reusable workflow** (`.github/workflows/_reusable-python-service.yml`) called by thin per-service trigger files so all 6 Python services share identical security scanning and push logic without copy-paste drift.

### 5.3 Optional supply-chain additions

- **Secret scanning in CI:** add `gitleaks/gitleaks-action` on pull requests so accidental credentials fail PRs immediately.
- **SBOM + Signing:** generate an SPDX SBOM with `anchore/sbom-action` (Syft) and sign the digest with `sigstore/cosign` (keyless OIDC), verified at admission time in Phase 11.

✅ **Verify:** Pushing a small change in `services/product-service/` runs `test` → `build` → `trivy` → `push` on `main`, and the new `git-<short-sha>` image appears in OCI Console → **Developer Services → Container Registry → `shopsphere-product-service`**. Opening a PR runs tests and Trivy scan **without** pushing.

---

## 6. Create the GitOps Repository Structure

In `~/shopsphere-gitops`, create the repository layout separating **Argo CD control manifests** (`applications/`) from **per-environment Helm values** (`environments/`):

```text
shopsphere-gitops/
├── applications/
│   ├── project.yaml                   # AppProject guardrail (`shopsphere`)
│   ├── appset-services.yaml           # ApplicationSet for all 7 services × envs
│   ├── platform-dev.yaml              # shopsphere-platform (quota, limits, netpols)
│   ├── rabbitmq-dev.yaml              # rabbitmq StatefulSet
│   └── ingress-dev.yaml               # OCI Native Ingress manifests
├── environments/
│   ├── dev/
│   │   ├── common.yaml                # shared registry, ENVIRONMENT: dev, STORE_CURRENCY
│   │   ├── frontend/values.yaml
│   │   ├── user-service/values.yaml
│   │   ├── product-service/values.yaml
│   │   ├── cart-service/values.yaml
│   │   ├── order-service/values.yaml
│   │   ├── payment-service/values.yaml
│   │   └── notification-service/values.yaml
│   ├── staging/
│   │   ├── common.yaml
│   │   └── <same 7 service folders>/values.yaml
│   └── production/
│       ├── common.yaml
│       └── <same 7 service folders>/values.yaml
└── README.md
```

### 6.1 Create the directories and seed values from Phase 9

```bash
cd ~/shopsphere-gitops
mkdir -p applications
for env in dev staging production; do
  for svc in frontend user-service product-service cart-service order-service payment-service notification-service; do
    mkdir -p "environments/${env}/${svc}"
  done
done
```

### 6.2 `environments/dev/common.yaml`

```yaml
global:
  registry: "<region-key>.ocir.io/<tenancy-namespace>"

env:
  ENVIRONMENT: dev
  STORE_CURRENCY: INR

replicaCount: 1
autoscaling:
  enabled: false
pdb:
  enabled: false
```

### 6.3 `environments/dev/product-service/values.yaml`

Copy each service's Phase 9 `values/<service>.yaml` settings and add explicit `image.tag` and `image.digest` fields that CI will update:

```yaml
image:
  name: shopsphere-product-service
  tag: "v0.1.0"                    # ← CI bumps this to git-<short-sha>
  digest: ""                       # ← CI bumps this to sha256:...
secrets:
  db: product-db
serviceAccount:
  name: product-sa
resources:
  requests: { cpu: 50m, memory: 128Mi }
  limits:   { memory: 256Mi }
```

### 6.4 `environments/production/common.yaml`

```yaml
global:
  registry: "<region-key>.ocir.io/<tenancy-namespace>"

env:
  ENVIRONMENT: production
  STORE_CURRENCY: INR

replicaCount: 2
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 6
pdb:
  enabled: true
  minAvailable: 1
```

> **Never commit secret values** (`DB_PASSWORD`, `INTERNAL_TOKEN`, `jwt_private.pem`, `RABBITMQ_URL`) into `shopsphere-gitops`. Only secret **names** (`secrets.db: product-db`) belong in Git. Actual secret values are synced from OCI Vault via External Secrets Operator in Phase 11.

✅ **Verify:** `environments/dev`, `environments/staging`, and `environments/production` each contain `common.yaml` and all 7 service `values.yaml` files, and `helm template` renders cleanly against `~/shopsphere-oci/kubernetes/helm-charts/shopsphere-service`.

---

## 7. Automate Tag and Digest Updates from CI to GitOps

### 7.1 Choose an update pattern

| Pattern | How it works | When to use |
|---|---|---|
| **Pattern 1 — CI commits tag + digest bump** *(recommended)* | Final job in GitHub Actions checks out `shopsphere-gitops`, runs `yq`, commits & pushes | Simple, explicit, auditable, works identically across OCI/AWS/GCP |
| **Pattern 2 — Argo CD Image Updater** | In-cluster controller polls OCIR for new `git-*` tags and writes back to Git | Good later when managing dozens of microservices without CI write tokens |
| **Pattern 3 — Kustomize `edit set image`** | Same as Pattern 1 using Kustomize overlays instead of Helm values | When your GitOps repo standardizes on Kustomize instead of Helm |

### 7.2 Create a scoped GitHub token (`GITOPS_TOKEN`)

1. GitHub → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. **Repository access:** Only select repositories → **`shopsphere-gitops`**.
3. **Permissions → Repository permissions → Contents:** **Read and write** (nothing else).
4. Set an expiration (e.g. 90 days) and store it as secret `GITOPS_TOKEN` in the **`shopsphere`** repository.

### 7.3 Append the `update-gitops` job to `.github/workflows/product-service.yml`

Add this third job to `.github/workflows/product-service.yml` right after `build-scan-push`:

```yaml
  update-gitops:
    name: Bump Dev Image Tag in GitOps Repo
    needs: build-scan-push
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Checkout shopsphere-gitops
        uses: actions/checkout@v4
        with:
          repository: <YOUR_ORG>/shopsphere-gitops
          token: ${{ secrets.GITOPS_TOKEN }}
          ref: main
          path: gitops

      - name: Update image tag and digest with yq
        working-directory: gitops
        env:
          NEW_TAG: ${{ needs.build-scan-push.outputs.image_tag }}
          NEW_DIGEST: ${{ needs.build-scan-push.outputs.image_digest }}
        run: |
          FILE="environments/dev/${SERVICE_NAME}/values.yaml"
          yq -i '.image.tag = strenv(NEW_TAG) | .image.digest = strenv(NEW_DIGEST)' "$FILE"
          git diff "$FILE"

      - name: Commit and push to shopsphere-gitops
        working-directory: gitops
        env:
          NEW_TAG: ${{ needs.build-scan-push.outputs.image_tag }}
        run: |
          git config user.name  "shopsphere-ci-bot"
          git config user.email "shopsphere-ci-bot@users.noreply.github.com"
          git add "environments/dev/${SERVICE_NAME}/values.yaml"
          if git diff --cached --quiet; then
            echo "No changes to commit."
            exit 0
          fi
          git commit -m "chore(dev): bump ${SERVICE_NAME} to ${NEW_TAG}"
          git pull --rebase origin main
          git push origin main
```

> `git pull --rebase origin main` before `git push` avoids race failures when two microservices finish CI at nearly the same second.

✅ **Verify:** After merging a commit to `shopsphere/main`, `shopsphere-gitops/main` automatically receives a commit `chore(dev): bump product-service to git-<sha>` updating both `image.tag` and `image.digest`.

---

## 8. Install Argo CD (Pinned Version)

### 8.1 Create the `argocd` namespace and install a pinned release

Check the latest stable release at <https://github.com/argoproj/argo-cd/releases> and pin it explicitly (do **not** blindly apply `stable` in production):

```bash
export KUBECONFIG=~/.kube/shopsphere-tunnel.config
export ARGOCD_VERSION="v2.13.3"   # verify current stable release before running

kubectl create namespace argocd
kubectl label namespace argocd app.kubernetes.io/part-of=shopsphere-platform --overwrite

kubectl apply -n argocd \
  -f "https://raw.githubusercontent.com/argoproj/argo-cd/${ARGOCD_VERSION}/manifests/install.yaml"
```

> **Mature alternative:** Install Argo CD via the official Helm chart (`argo/argo-cd`) with a pinned chart version and resource limits so Argo CD can even manage itself declaratively. For production high availability, use `ha/install.yaml` (multi-replica controller, repo-server, and Redis HA).

### 8.2 Verify all Argo CD pods are Running

```bash
kubectl -n argocd rollout status deployment/argocd-server --timeout=180s
kubectl -n argocd get pods
kubectl -n argocd get svc
```

Expected pods `Running`:
- `argocd-application-controller-0`
- `argocd-applicationset-controller-...`
- `argocd-dex-server-...`
- `argocd-notifications-controller-...`
- `argocd-redis-...`
- `argocd-repo-server-...`
- `argocd-server-...`

✅ **Verify:** Every pod in namespace `argocd` is `Running` and `READY` (e.g. `1/1`).

---

## 9. Access Argo CD and Configure Repository Credentials

### 9.1 Retrieve the initial admin password and access the UI (local port-forward)

Keep the Argo CD UI private — do **not** expose `argocd-server` via a public `LoadBalancer`. Use `port-forward` through your Bastion kubeconfig tunnel for local learning:

```bash
# Terminal 1 — port-forward
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open <https://localhost:8080> (accept the local self-signed cert warning in dev) and get the initial password in Terminal 2:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d; echo
```

### 9.2 Install the Argo CD CLI and rotate the admin password immediately

```bash
# Linux amd64 example — check latest release checksum before running
curl -sSL -o /tmp/argocd "https://github.com/argoproj/argo-cd/releases/download/${ARGOCD_VERSION}/argocd-linux-amd64"
sudo install -m 555 /tmp/argocd /usr/local/bin/argocd
rm -f /tmp/argocd
argocd version --client

# Log in (through local port-forward)
argocd login localhost:8080 --username admin --insecure

# Change the default password immediately, then delete the initial secret
argocd account update-password
kubectl -n argocd delete secret argocd-initial-admin-secret
```

> **Production access plan:** Expose Argo CD only via an internal Ingress with TLS, disable the local `admin` account (`accounts.admin: apiKey, login` disabled in `argocd-cm`), and configure **OIDC/SSO** (OCI Identity Domains or GitHub OAuth via Dex) mapped to Argo CD RBAC roles (read-only for developers, sync for release engineers).

### 9.3 Register private Git repositories in Argo CD

Because `shopsphere-gitops` (and `shopsphere-oci`) are private, create a **read-only** fine-grained GitHub PAT (or GitHub App) with `Contents: Read-only` on both repos and register them via CLI (stored in Kubernetes Secrets in `argocd`, never in Git):

```bash
argocd repo add https://github.com/<YOUR_ORG>/shopsphere-gitops.git \
  --username gitops-reader \
  --password "<READ_ONLY_PAT>"

argocd repo add https://github.com/<YOUR_ORG>/shopsphere-oci.git \
  --username gitops-reader \
  --password "<READ_ONLY_PAT>"

argocd repo list
```

✅ **Verify:** `argocd repo list` shows both repositories with `STATUS: Successful`.

---

## 10. Create the AppProject, Multi-Source Applications and ApplicationSet

### 10.1 AppProject Guardrail (`applications/project.yaml`)

Never deploy production apps into Argo CD's unrestricted `default` project. Restrict allowed source repos, destination namespaces, and resource kinds:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: shopsphere
  namespace: argocd
spec:
  description: ShopSphere E-Commerce workloads
  sourceRepos:
    - https://github.com/<YOUR_ORG>/shopsphere-oci.git
    - https://github.com/<YOUR_ORG>/shopsphere-gitops.git
  destinations:
    - server: https://kubernetes.default.svc
      namespace: shopsphere
    - server: https://kubernetes.default.svc
      namespace: shopsphere-dev
    - server: https://kubernetes.default.svc
      namespace: shopsphere-staging
  clusterResourceWhitelist:
    - group: networking.k8s.io
      kind: IngressClass
  namespaceResourceWhitelist:
    - group: '*'
      kind: '*'
  roles:
    - name: developer-readonly
      description: Read-only view of ShopSphere apps
      policies:
        - p, proj:shopsphere:developer-readonly, applications, get, shopsphere/*, allow
    - name: release-deployer
      description: Sync and manage ShopSphere apps
      policies:
        - p, proj:shopsphere:release-deployer, applications, *, shopsphere/*, allow
```

### 10.2 Multi-Source Single Application Example (`product-service` in `dev`)

Argo CD ≥ 2.6 supports `spec.sources` (multi-source) so the reusable Helm chart stays in `shopsphere-oci` while per-environment values live in `shopsphere-gitops` (referenced as `$values`):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shopsphere-product-service-dev
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: shopsphere
  sources:
    # 1) Reusable Helm chart from shopsphere-oci (Phase 9)
    - repoURL: https://github.com/<YOUR_ORG>/shopsphere-oci.git
      targetRevision: main
      path: kubernetes/helm-charts/shopsphere-service
      helm:
        releaseName: product-service
        valueFiles:
          - $values/environments/dev/common.yaml
          - $values/environments/dev/product-service/values.yaml
    # 2) Values repository referenced as $values
    - repoURL: https://github.com/<YOUR_ORG>/shopsphere-gitops.git
      targetRevision: main
      ref: values
  destination:
    server: https://kubernetes.default.svc
    namespace: shopsphere
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
  syncPolicy:
    automated:
      prune: false           # Start false; preview diffs before enabling
      selfHeal: true         # Revert manual kubectl drift automatically
    syncOptions:
      - CreateNamespace=false   # Namespace must already exist with Pod Security labels
      - PruneLast=true
      - RespectIgnoreDifferences=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

> **Why `releaseName: product-service` matters:** Phase 9's reusable chart names Kubernetes `Deployment` and `Service` objects using `{{ .Release.Name }}`. Setting `releaseName: product-service` ensures the Service stays `product-service:8000` (not `shopsphere-product-service-dev`), matching every internal URL and Ingress backend!

### 10.3 Scale Cleanly with an `ApplicationSet` (`applications/appset-services.yaml`)

Instead of hand-writing 21 separate `Application` files (7 services × 3 environments), generate them with a single `ApplicationSet`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: shopsphere-services
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - matrix:
        generators:
          - list:
              elements:
                - service: frontend
                - service: user-service
                - service: product-service
                - service: cart-service
                - service: order-service
                - service: payment-service
                - service: notification-service
          - list:
              elements:
                - env: dev
                  namespace: shopsphere
                  autoSync: "true"
                # Uncomment staging & production when those namespaces/clusters are ready:
                # - env: staging
                #   namespace: shopsphere-staging
                #   autoSync: "true"
                # - env: production
                #   namespace: shopsphere
                #   autoSync: "false"
  template:
    metadata:
      name: "shopsphere-{{.service}}-{{.env}}"
      finalizers:
        - resources-finalizer.argocd.argoproj.io
    spec:
      project: shopsphere
      sources:
        - repoURL: https://github.com/<YOUR_ORG>/shopsphere-oci.git
          targetRevision: main
          path: kubernetes/helm-charts/shopsphere-service
          helm:
            releaseName: "{{.service}}"
            valueFiles:
              - "$values/environments/{{.env}}/common.yaml"
              - "$values/environments/{{.env}}/{{.service}}/values.yaml"
        - repoURL: https://github.com/<YOUR_ORG>/shopsphere-gitops.git
          targetRevision: main
          ref: values
      destination:
        server: https://kubernetes.default.svc
        namespace: "{{.namespace}}"
      ignoreDifferences:
        - group: apps
          kind: Deployment
          jsonPointers:
            - /spec/replicas
      syncPolicy:
        automated:
          prune: false
          selfHeal: true
        syncOptions:
          - CreateNamespace=false
          - PruneLast=true
          - RespectIgnoreDifferences=true
        retry:
          limit: 5
          backoff:
            duration: 5s
            factor: 2
            maxDuration: 3m
```

### 10.4 Platform & RabbitMQ Applications (`applications/platform-dev.yaml`, `applications/rabbitmq-dev.yaml`)

Manage `shopsphere-platform` (ResourceQuota, LimitRange, NetworkPolicies) and `rabbitmq` (StatefulSet) in Argo CD too so zero cluster resources are left unmanaged:

```yaml
# applications/platform-dev.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shopsphere-platform-dev
  namespace: argocd
spec:
  project: shopsphere
  source:
    repoURL: https://github.com/<YOUR_ORG>/shopsphere-oci.git
    targetRevision: main
    path: kubernetes/helm-charts/shopsphere-platform
    helm:
      releaseName: shopsphere-platform
  destination:
    server: https://kubernetes.default.svc
    namespace: shopsphere
  syncPolicy:
    automated:
      prune: false
      selfHeal: true
    syncOptions:
      - CreateNamespace=false
```

### 10.5 Apply to the cluster

```bash
cd ~/shopsphere-gitops
git add .
git commit -m "feat: initial Argo CD AppProject and ApplicationSet for ShopSphere"
git push origin main

kubectl apply -f applications/project.yaml
kubectl apply -f applications/platform-dev.yaml
kubectl apply -f applications/appset-services.yaml
```

✅ **Verify:** `kubectl get applications -n argocd` lists all 7 `shopsphere-<service>-dev` applications plus `shopsphere-platform-dev`, all transitioning to `Synced` and `Healthy`.

---

## 11. Test the Full GitOps Loop (Sync, Drift Self-Heal and Rollback)

### 11.1 Test 1 — Automated deployment via Git commit

1. Trigger CI by pushing a benign change (e.g. a comment or version bump) in `shopsphere/services/product-service/`, OR manually update `environments/dev/product-service/values.yaml` in `shopsphere-gitops` to a pushed `git-<sha>` tag and push.
2. Watch Argo CD detect and reconcile the change (polls every ~3 minutes by default, or instantly if you configure a GitHub webhook to `/api/webhook`):

```bash
kubectl get applications -n argocd
argocd app get shopsphere-product-service-dev
argocd app history shopsphere-product-service-dev
```

3. Verify the running pods rolled to the exact new image:

```bash
kubectl rollout status deployment/product-service -n shopsphere
kubectl get deployment product-service -n shopsphere \
  -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

### 11.2 Test 2 — Drift detection and `selfHeal` (dev only!)

Manually mutate a label or annotation (or scale in dev where HPA is off) to simulate unauthorized `kubectl` drift:

```bash
# Dev only!
kubectl -n shopsphere annotate deployment/product-service drift-test="manual-edit"
kubectl -n shopsphere scale deployment/product-service --replicas=0
```

Watch Argo CD detect `OutOfSync` and automatically revert the cluster back to Git's desired state:

```bash
kubectl -n shopsphere get pods -l app.kubernetes.io/name=product-service -w
```

### 11.3 Test 3 — Durable rollback via `git revert`

```bash
cd ~/shopsphere-gitops
git log -n 3 --oneline
git revert HEAD --no-edit
git push origin main
```

Watch Argo CD roll `product-service` back to the previous immutable tag automatically:

```bash
argocd app wait shopsphere-product-service-dev --sync --health
kubectl get deployment product-service -n shopsphere \
  -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

> **Pruning rollout discipline:** Once you trust the GitOps loop in dev, test `argocd app diff <app>` before enabling `prune: true` in staging. In production, prefer `prune: false` (or manual sync with PR approval + `PruneLast=true`) so an accidental file deletion never drops live customer workloads.

✅ **Verify:** Image tag bump deploys cleanly, drift self-heals automatically, and `git revert` restores the prior image tag with zero manual `kubectl` or `helm` commands.

---

## 12. Environment Promotion Flow (Dev to Staging to Production)

GitOps promotion never rebuilds the container image. The **exact same immutable digest** verified in `dev` is promoted forward through Pull Requests:

```text
1. Merge PR to shopsphere/main
   └─► CI builds, scans, pushes git-<sha>@sha256:... to OCIR
   └─► CI auto-commits tag + digest to shopsphere-gitops/environments/dev/<svc>/values.yaml
   └─► Argo CD auto-syncs dev

2. Promote dev → staging
   └─► Open PR in shopsphere-gitops copying image.tag + image.digest
       from environments/dev/<svc>/values.yaml → environments/staging/<svc>/values.yaml
   └─► Run k6 / integration tests against staging

3. Promote staging → production
   └─► Open PR in shopsphere-gitops copying verified tag + digest to
       environments/production/<svc>/values.yaml
   └─► Require reviewer approval + passing YAML/Helm checks
   └─► Merge PR → Argo CD syncs production (manual sync approval or automated sync window)
```

---

## 13. Validation Checklist

| # | Check | Done |
|---|---|---|
| 1 | `shopsphere`, `shopsphere-oci`, and private `shopsphere-gitops` exist with `main` branch protection | ☐ |
| 2 | Scoped OCI group `shopsphere-ci` (or OIDC federation) has `manage repos` only in `shopsphere-platform` | ☐ |
| 3 | GitHub Actions workflow runs `pytest` with locked hashed requirements and shared `common/` library | ☐ |
| 4 | CI builds using `services/Dockerfile` (`--build-arg SERVICE=...`), scans with Trivy (`HIGH,CRITICAL`), and pushes only from `main` | ☐ |
| 5 | Immutable tags (`git-<short-sha>`) and digests (`sha256:...`) are pushed to OCIR (no `latest`) | ☐ |
| 6 | CI `update-gitops` job commits tag + digest updates to `shopsphere-gitops` using a repo-scoped token | ☐ |
| 7 | Argo CD installed at a pinned release version; initial admin password rotated and initial secret deleted | ☐ |
| 8 | Private repos registered in Argo CD with read-only credentials (`argocd repo list` = `Successful`) | ☐ |
| 9 | `AppProject` guardrail + multi-source `ApplicationSet` deployed; all apps `Synced` / `Healthy` | ☐ |
| 10 | End-to-end tests passed: tag bump syncs, manual drift self-heals, `git revert` rolls back cleanly | ☐ |

---

## 14. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Docker build in CI fails: `Dockerfile not found` or `common/ not found` | Ran `docker build .` inside `services/<svc>` | Build with `-f services/Dockerfile --build-arg SERVICE=<svc> services` from repo root |
| `ImagePullBackOff` after Argo CD sync | Tag not pushed to OCIR, wrong region key, or `ocir-secret` missing in target namespace | Verify image exists in OCIR (`docker buildx imagetools inspect`); check `kubectl -n shopsphere get secret ocir-secret` |
| `ComparisonError` / `repository not found` | Private GitHub repo has no credentials in Argo CD | Register repo with `argocd repo add` using read-only fine-grained PAT or GitHub App |
| App stuck `OutOfSync` even though nothing changed | HPA changed `replicas` while Argo CD compares Deployment `spec.replicas` | Add `ignoreDifferences` for `/spec/replicas` and `RespectIgnoreDifferences=true` in `syncOptions` |
| `$values/...` file not found | Multi-source missing `ref: values` or Argo CD < 2.6 | Confirm second entry under `spec.sources` has `ref: values` and check `argocd version` |
| Service hostname broken after Argo CD deploy | Argo CD used `Application` name as Helm release name | Set `helm.releaseName: "{{.service}}"` inside the `ApplicationSet` |
| `git push` rejected in `update-gitops` job | Concurrent CI runs pushed to `shopsphere-gitops/main` simultaneously | Use `git pull --rebase origin main` before `git push`, or add a repo-level concurrency group |
| Old pods remain after deleting a manifest | `prune: false` is set | Run `argocd app diff <app>` to inspect orphaned resources, then prune deliberately with `argocd app sync <app> --prune` |

---

## 15. Pitfalls and Hardening Checklist

### Pitfalls

1. **Pushing images from pull requests.** A malicious PR could overwrite or pollute OCIR. Always gate `docker login` / `docker push` / `update-gitops` on `github.event_name == 'push' && github.ref == 'refs/heads/main'`.
2. **Unpinned third-party GitHub Actions.** `@v4` tags can be moved upstream; in production, pin every action (`actions/checkout`, `trivy-action`, etc.) to its full 40-character commit SHA.
3. **Architecture mismatch between GitHub runner and OKE nodes.** Building `amd64` on GitHub Actions when OKE runs Ampere `arm64` causes `exec format error` on startup.
4. **Exposing Argo CD publicly.** Argo CD has cluster-write privileges. Keep it behind a Bastion tunnel or internal TLS Ingress + SSO + RBAC.
5. **Secrets inside `shopsphere-gitops`.** Never place plain credentials in `values.yaml` — Phase 11 solves secret delivery with OCI Vault + External Secrets Operator.

### Hardening checklist

- [ ] CI uses dedicated `shopsphere-ci` group or GitHub OIDC workload identity federation (no personal admin tokens)
- [ ] GitHub Actions `permissions: contents: read` set at workflow root (least privilege)
- [ ] Trivy vulnerability scan gates `docker push` (`HIGH,CRITICAL`, `exit-code: '1'`)
- [ ] Immutable `git-<short-sha>` tags + `@sha256:` digests written to `shopsphere-gitops`
- [ ] `GITOPS_TOKEN` is a fine-grained PAT scoped strictly to `shopsphere-gitops` (or a GitHub App)
- [ ] Argo CD pinned to an explicit release version; default admin password rotated and `argocd-initial-admin-secret` deleted
- [ ] `AppProject` restricts source repos, target namespaces, and cluster-scoped resources
- [ ] Production environment requires PR review + manual sync approval before deployment

---

*End of Phase 10 (Manual). Next: **[Phase 11](./Phase-11.md)** – Production Security Hardening (Vault, ESO & WAF).*
