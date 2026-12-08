# Phase 6 (Manual) – OCI Container Registry (OCIR)

Stand up a **private, access-controlled, immutable-tag** container registry for the seven ShopSphere services, push your first images, and let the OKE cluster from Phase 5 pull them securely.

Everything is done **by hand** in the OCI Console and a terminal. No pipelines or scripts; each service is built and pushed with the same few commands you type yourself.

> **Builds on Phases 1 to 5.**
> - Repositories live in **`shopsphere-platform`** (the "registries and shared tooling" compartment from Phase 1).
> - Groups: `shopsphere-developers` (already has `manage repos` in `shopsphere-platform`), `shopsphere-admins`, `shopsphere-readonly`.
> - Cluster: `shopsphere-oke-cluster`; workloads run in the Kubernetes namespace **`shopsphere`**.
> - Network: worker nodes reach OCIR through the **Service Gateway** (Phase 3, private route table rule 2 and the worker NSG egress to the Oracle Services Network on 443).
> - Tags: apply `shopsphere.environment`, `shopsphere.owner`, `shopsphere.cost-center` to repositories.

> **How to use this guide:** Work top to bottom, tick each ✅ **Verify**, and keep values in your git-ignored notes file (`docs/phase6-notes.md`). **Never** paste an auth token into that file.

---

## Table of Contents

1. [Objective and Design](#1-objective-and-design)
2. [Pre-flight Checks](#2-pre-flight-checks)
3. [Record the Registry Details](#3-record-the-registry-details)
4. [IAM: Groups, Policies, Dedicated Users](#4-iam-groups-policies-dedicated-users)
5. [Create the Repositories](#5-create-the-repositories)
6. [Install and Configure Docker on Ubuntu](#6-install-and-configure-docker-on-ubuntu)
7. [Create Auth Tokens and Log In](#7-create-auth-tokens-and-log-in)
8. [Build, Tag and Push the First Image](#8-build-tag-and-push-the-first-image)
9. [Immutable Tags and Versioning](#9-immutable-tags-and-versioning)
10. [Push the Other Six Services](#10-push-the-other-six-services)
11. [Verify Images in OCIR](#11-verify-images-in-ocir)
12. [Let Kubernetes Pull the Images](#12-let-kubernetes-pull-the-images)
13. [Registry Hardening](#13-registry-hardening)
14. [Validation Checklist](#14-validation-checklist)
15. [Troubleshooting](#15-troubleshooting)
16. [Pitfalls and Hardening Checklist](#16-pitfalls-and-hardening-checklist)
17. [Clean Up](#17-clean-up)

---

## 1. Objective and Design

### 1.1 What OCIR is

OCIR is Oracle's managed, **private** Docker/OCI registry inside your tenancy. It integrates with OCI IAM, supports the Docker CLI, and is reachable privately from your VCN through the Service Gateway.

### 1.2 Repositories (one per service)

| Repository | Purpose |
|---|---|
| `shopsphere-frontend` | UI / web app |
| `shopsphere-user-service` | Authentication and user profiles |
| `shopsphere-product-service` | Product catalog |
| `shopsphere-cart-service` | Shopping cart |
| `shopsphere-order-service` | Order management |
| `shopsphere-payment-service` | Payments |
| `shopsphere-notification-service` | Emails and alerts |

Image address format:

```text
<region-key>.ocir.io/<tenancy-namespace>/<repository>:<tag>
```

Example:

```text
bom.ocir.io/mytenancyns/shopsphere-product-service:v1.0.0
```

### 1.3 Access model

| Identity | Allowed to | Credential |
|---|---|---|
| Developers / admins | Push and manage repositories | Their own user plus an auth token |
| **`shopsphere-ocir-puller`** (dedicated user) | **Pull only** | Auth token stored as a Kubernetes secret |
| Worker nodes | Reach OCIR over the Service Gateway | Network path only |
| CI or build users (later) | Push only | Separate dedicated user and token |

### 1.4 Corrections to common explanations

| Common statement | Better picture |
|---|---|
| "For a root-tenancy user the Docker username is just your OCI username" | The username **always includes the tenancy namespace**: `<namespace>/<username>`. For users in a **non-default identity domain**: `<namespace>/<domain-name>/<username>`. Federated users have an extra provider segment |
| "The first `docker push` auto-creates the repo, so it's fine" | Auto-created repositories typically land in the **root compartment**, and the pushing user needs broad permission to allow it. Create repositories **explicitly** in `shopsphere-platform` |
| "Enable immutable tag enforcement" (without saying how) | Tick **Immutable artifacts** when you create the repository (the CLI flag is `--is-immutable`). It cannot be assumed on, and you must decide before you start tagging |
| "Use workload identity or instance principal so pods pull without a secret" | Workload identity and instance principals authenticate **your application's OCI API calls**. The kubelet pulling an image is a different mechanism, and for private OCIR repositories it normally needs an **`imagePullSecret`**. Check Oracle's OKE docs for your Kubernetes version before relying on a secret-less pull |
| "Add your user to the `docker` group" | Anyone in that group is effectively **root** on the machine. Acceptable on a personal lab box; use rootless Docker on shared machines |
| "`docker build -t shopsphere-product:v1 .` then re-tag" | Fine for learning, but building directly with the **full registry tag** avoids a mismatch between local and pushed names |
| "Auth token = password for life" | Tokens are shown **once**, each user can hold **two**, and they should be **rotated** (section 13.3) |

---

## 2. Pre-flight Checks

| Check | How |
|---|---|
| Phase 5 cluster healthy; connected via **`shopsphere-bastion-vm`** (PuTTY) | `kubectl get nodes` inside `shopsphere-bastion-vm` (Phase 2 & 5) |
| Namespace `shopsphere` exists | `kubectl get ns shopsphere` (create it in section 12.1 if missing) |
| You are in `shopsphere-developers` or `shopsphere-admins` | Domains → your domain → Groups |
| Admin machine runs Ubuntu with internet | Needed to reach OCIR from your workstation |
| Service source code and a `Dockerfile` per service | Each service directory contains its own `Dockerfile` |
| OCI Console access to `shopsphere-platform` | Developer Services → **Container Registry** opens with no authorization error |
| Know your node CPU architecture | `kubectl get nodes -o wide` and `kubectl get nodes -L kubernetes.io/arch` |

✅ **Verify:** `kubectl get nodes -L kubernetes.io/arch` shows the architecture of your workers (`amd64` or `arm64`). You need this for section 8.3.

---

## 3. Record the Registry Details

### 3.1 Registry endpoint and namespace

1. Menu (☰) → **Developer Services** → **Container Registry**.
2. Set the compartment to `shopsphere-platform`.
3. Read the **namespace** shown on the page (also in **Profile → Tenancy → Object storage namespace**).

### 3.2 Region key

| Region | Key | Region | Key |
|---|---|---|---|
| US East (Ashburn) | `iad` | India West (Mumbai) | `bom` |
| UK South (London) | `lhr` | India South (Hyderabad) | `hyd` |
| Germany Central (Frankfurt) | `fra` | Singapore | `sin` |

> The full region name also works as the host (for example `ap-mumbai-1.ocir.io`). Use whichever form you choose **everywhere**, or image addresses will not match.

### 3.3 Add to your notes file and shell

Append to `~/shopsphere-oci/.env.oci` (git-ignored):

```bash
export REGION_KEY="bom"
export OCIR_NS="<tenancy-namespace>"
export OCIR_HOST="${REGION_KEY}.ocir.io"
```

```bash
source ~/shopsphere-oci/.env.oci
echo "$OCIR_HOST/$OCIR_NS"
```

✅ **Verify:** The `echo` prints something like `bom.ocir.io/<namespace>`.

---

## 4. IAM: Groups, Policies, Dedicated Users

### 4.1 Create the pull-only group

1. Menu → **Identity & Security** → **Domains** → your domain → **User management** → **Groups** → **Create group**.
2. **Name:** `shopsphere-ocir-pull`, **Description:** `Pull-only access to ShopSphere images`.

### 4.2 Create the policy

1. Menu → **Identity & Security** → **Policies**; set compartment to **root**.
2. **Create policy**:
   - **Name:** `shopsphere-ocir-policies`
   - **Description:** `Registry access for ShopSphere`
   - **Compartment:** root
3. Manual editor:

```text
Allow group shopsphere-ocir-pull to read repos in compartment Shopsphere:shopsphere-platform
Allow group shopsphere-readonly to inspect repos in compartment Shopsphere:shopsphere-platform
```

> `shopsphere-developers` already has `manage repos in compartment shopsphere-platform` (Phase 1), and `shopsphere-admins` has everything. Do not duplicate them. If your groups are in a non-default identity domain, use the `'Domain'/'group'` syntax.

### 4.3 Create the dedicated pull user

1. Domains → your domain → **User management** → **Users** → **Create user**.
2. **Username:** `shopsphere-ocir-puller`, add a **service mailbox** email you control.
3. Assign to group `shopsphere-ocir-pull` **only**.
4. Open the user → make sure its **capabilities** allow **Auth tokens** (and no console password, API keys or other credentials unless needed).
5. Record the exact **username** you will use for `docker login` (see section 7.1).

> **Why a dedicated user?** If the Kubernetes secret leaks, the blast radius is read-only access to images. A personal token would expose everything you can do.

### 4.4 Developers who push

Developers use **their own** users and their own auth tokens. Do not share one push credential between people.

✅ **Verify:** Group, policy and user exist; the pull user belongs only to `shopsphere-ocir-pull`.

---

## 5. Create the Repositories

Create explicitly, in the right compartment, as **private**.

### 5.1 Create each repository

1. Developer Services → **Container Registry** → compartment `shopsphere-platform`.
2. Click **Create repository**.
3. Enter:

| Field | Value |
|---|---|
| Compartment | `shopsphere-platform` |
| Repository name | e.g. `shopsphere-product-service` |
| Access | **Private** |
| Immutable artifacts | ✅ **Enabled** (tag overwrite blocked) |
| Tags | The three Phase 1 tags |

4. Click **Create repository**.
5. Repeat for all seven names in section 1.2.

> **Immutable artifacts:** With this on, a tag can never be pushed again with different content, including `latest`. Every rebuild needs a **new tag**. This is the behavior you want for production (section 9), but it surprises people who push `v1` repeatedly while testing. Decide now. You can turn it off for a throw-away repository such as `shopsphere-sandbox`.

### 5.2 Repository names

- Lowercase letters, numbers, dashes and slashes are allowed.
- Keep the flat names above so manifests and docs stay simple.
- Do not create public repositories for application code.

✅ **Verify:** Seven **private** repositories in `shopsphere-platform`, each showing **Immutable** as enabled.

---

## 6. Install and Configure Docker on Ubuntu

### 6.1 Remove conflicting packages

```bash
sudo apt remove -y docker.io docker-doc docker-compose podman-docker containerd runc 2>/dev/null
```

### 6.2 Add Docker's official apt repository

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
```

### 6.3 Install

```bash
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 6.4 Verify

```bash
docker --version
sudo docker info | head -20
sudo docker run --rm hello-world
```

### 6.5 Run without `sudo` (decide consciously)

```bash
sudo usermod -aG docker "$USER"
```

Log out and in again, then:

```bash
docker info | head -5
```

> **Security note:** Membership in the `docker` group is root-equivalent. Keep that user account protected (disk encryption, screen lock, passphrased SSH keys). On shared machines use **rootless Docker** or keep using `sudo`.

✅ **Verify:** `docker --version`, `docker buildx version` and `docker run --rm hello-world` all succeed.

---

## 7. Create Auth Tokens and Log In

### 7.1 Work out your username

| Your user | Docker username |
|---|---|
| Default identity domain | `<OCIR_NS>/<username>` |
| Non-default identity domain | `<OCIR_NS>/<domain-name>/<username>` |
| Federated / SSO user | `<OCIR_NS>/oracleidentitycloudservice/<username>` (check the exact form in the Console) |

> The username is often an **email address**. Copy it exactly as shown under **My profile**.

### 7.2 Generate an auth token (for yourself, to push)

1. Profile avatar → **My profile** → **Auth tokens** → **Generate token**.
2. Description: `shopsphere-ocir-push-<yourname>`.
3. **Copy the token immediately.** It is shown once.
4. Store it in a password manager, not in a file in the repository.

> Each user can hold **two** tokens, which makes rotation possible without downtime.

### 7.3 Log in without leaving the token in shell history

```bash
read -rs OCIR_TOKEN
# paste the token, press Enter (nothing is echoed)
echo "$OCIR_TOKEN" | docker login "$OCIR_HOST" -u "$OCIR_NS/<your-username>" --password-stdin
unset OCIR_TOKEN
```

Expected: `Login Succeeded`.

### 7.4 Where the credential is stored

`docker login` writes the credential to `~/.docker/config.json`, **base64 encoded and not encrypted**, unless a credential helper is configured.

| Option | Action |
|---|---|
| Simple (lab) | Run `docker logout "$OCIR_HOST"` when you finish pushing |
| Better | Install a credential helper (for example `docker-credential-pass` or the secret service helper) and set `credsStore` in `~/.docker/config.json` |

### 7.5 Test the credential

```bash
docker pull "$OCIR_HOST/$OCIR_NS/shopsphere-product-service:does-not-exist"
```

Expected: an error such as "not found" or "manifest unknown". That means authentication **worked** (an authentication failure would say `unauthorized`).

✅ **Verify:** `Login Succeeded`, and the test pull fails with *not found*, not *unauthorized*.

---

## 8. Build, Tag and Push the First Image

The example uses **product-service**. Run these from inside that service's directory (it must contain a `Dockerfile`).

### 8.1 Dockerfile quality bar

| Requirement | Why |
|---|---|
| Multi-stage build | Smaller image, no compilers or build tools in the final stage |
| Pinned base image version (not `latest`) | Reproducible builds |
| Runs as a **non-root** user | Pairs with the Pod Security settings from Phase 5 |
| Only runtime files copied in | Smaller attack surface |
| `.dockerignore` present | Keeps `.git`, `.env`, `*.pem` and local files out of the image |
| No secrets in the image or build args | Image layers are readable by anyone who can pull |

`.dockerignore` starter:

```text
.git
.gitignore
.env*
*.pem
*.key
node_modules
target
*.log
docker-compose*.yml
```

Illustrative multi-stage pattern (a Node.js example; **adapt it to your stack**):

```dockerfile
# build stage
FROM node:20.18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# runtime stage
FROM node:20.18-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/dist ./dist
COPY --from=build /app/package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
USER node
EXPOSE 8080
CMD ["node", "dist/server.js"]
```

### 8.2 Decide your first tag

For this walkthrough use a semantic version plus the git commit (section 9):

```bash
export SVC="shopsphere-product-service"
export VERSION="v1.0.0"
export GIT_SHA="git-$(git rev-parse --short HEAD)"
echo "$OCIR_HOST/$OCIR_NS/$SVC:$VERSION"
```

### 8.3 Build for the right CPU architecture

Check what your nodes use (section 2). Your build machine's architecture may differ.

| Nodes are | Build with |
|---|---|
| `amd64` and your machine is `amd64` | Plain `docker build` (8.4) |
| `arm64` (for example Ampere A1) | `buildx` with `--platform linux/arm64` (8.5) |
| Mixed, or you want to be safe | Multi-arch `buildx` (8.5) |

### 8.4 Single-architecture build, tag and push

```bash
docker build -t "$OCIR_HOST/$OCIR_NS/$SVC:$VERSION" .
docker tag   "$OCIR_HOST/$OCIR_NS/$SVC:$VERSION" "$OCIR_HOST/$OCIR_NS/$SVC:$GIT_SHA"
docker push  "$OCIR_HOST/$OCIR_NS/$SVC:$VERSION"
docker push  "$OCIR_HOST/$OCIR_NS/$SVC:$GIT_SHA"
```

### 8.5 Multi-architecture build and push in one step

Set up `buildx` and emulation once:

```bash
sudo apt install -y qemu-user-static binfmt-support
docker buildx create --name shopsphere-builder --use
docker buildx inspect --bootstrap
```

Build and push:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t "$OCIR_HOST/$OCIR_NS/$SVC:$VERSION" \
  -t "$OCIR_HOST/$OCIR_NS/$SVC:$GIT_SHA" \
  --push .
```

> Multi-arch builds under emulation are slow but work. The result is one tag that resolves to the right image for each node.

### 8.6 Check what you pushed

```bash
docker buildx imagetools inspect "$OCIR_HOST/$OCIR_NS/$SVC:$VERSION"
```

Note the **digest** (`sha256:...`). You can pin deployments to it later (section 13.4).

### 8.7 What happened

Docker authenticated with the credential from `docker login`, uploaded the image layers to OCIR, and registered the tags. A second tag on the same content simply adds another pointer to the same digest.

✅ **Verify:** Both tags appear in the console under `shopsphere-product-service`, and `imagetools inspect` lists the platforms you built.

---

## 9. Immutable Tags and Versioning

### 9.1 Rules

| Rule | Reason |
|---|---|
| Never deploy `latest` | You cannot tell which build is running, and nodes may not re-pull it |
| One unique tag per build | Rollbacks and audits point to an exact image |
| Two tags per release: **semantic version** and **git commit** | Humans read versions; incident response reads commits |
| Repository **Immutable artifacts** on | The registry itself refuses tag overwrites |

### 9.2 Scheme

```text
v1.0.0          # release
git-a1b2c3d     # exact source commit
```

Optional extras you may add later: `v1.0` (floating minor) only in **non-immutable** repositories, and a build date tag.

### 9.3 What immutability does when you break the rule

```bash
docker push "$OCIR_HOST/$OCIR_NS/$SVC:$VERSION"
```

If the local image differs from what is already in the registry under `$VERSION`, the push is **rejected**. Tag a new version instead (`v1.0.1`). If the content is identical, the push succeeds without changing anything.

### 9.4 Release flow (typed by hand each time)

1. Commit your change.
2. Set `VERSION` and `GIT_SHA` as in 8.2.
3. Build and push (8.4 or 8.5).
4. Update the manifest or Helm value to the **new** tag.
5. Roll out and watch (`kubectl rollout status`).
6. If it fails, redeploy the **previous** tag.

✅ **Verify:** A repeat push with changed content under the same tag is rejected; pushing under a new tag works.

---

## 10. Push the Other Six Services

Use exactly the same flow as section 8, one service at a time. Run each from that service's own directory.

| Service directory (yours) | `SVC` value |
|---|---|
| `frontend/` | `shopsphere-frontend` |
| `user-service/` | `shopsphere-user-service` |
| `product-service/` | `shopsphere-product-service` *(done in section 8)* |
| `cart-service/` | `shopsphere-cart-service` |
| `order-service/` | `shopsphere-order-service` |
| `payment-service/` | `shopsphere-payment-service` |
| `notification-service/` | `shopsphere-notification-service` |

For each service:

1. `cd` into the service directory.
2. `export SVC="<repo name from the table>"`
3. Set `VERSION` and `GIT_SHA`.
4. Run the build and push commands from 8.4 or 8.5.
5. Run `docker buildx imagetools inspect` and record the digest in `docs/phase6-notes.md`.

> If all seven services live in **one Git repository**, `git rev-parse --short HEAD` gives the same SHA for every service built from one commit. That is normal and useful.

✅ **Verify:** All seven repositories contain at least a semantic version tag and a `git-` tag.

---

## 11. Verify Images in OCIR

### 11.1 Verify in OCI Console (Manual)

1. Open **Menu (☰) → Developer Services → Containers & Artifacts → Container Registry** (compartment **`shopsphere-platform`**).
2. Click each of the **7 private repositories** (`shopsphere-frontend`, `shopsphere-user-service`, `shopsphere-product-service`, `shopsphere-cart-service`, `shopsphere-order-service`, `shopsphere-payment-service`, `shopsphere-notification-service`).
3. Open the **Images** tab and verify:
   - Both the semantic version tag (e.g. `v1.0.0`) and `git-<sha>` tag are listed.
   - **Access** shows **Private** and **Immutable artifacts** is **Enabled**.
   - Image size and push timestamp match your latest build.

### 11.2 Pull test from a clean state

```bash
docker rmi "$OCIR_HOST/$OCIR_NS/$SVC:$VERSION"
docker pull "$OCIR_HOST/$OCIR_NS/$SVC:$VERSION"
```

✅ **Verify:** Each image lists in the OCI Console and pulls cleanly after removing the local copy.

---

## 12. Let Kubernetes Pull the Images

Private repositories need credentials. Create an `imagePullSecret` from the **pull-only user** (section 4.3), not from a personal or admin account.

### 12.1 Make sure the namespace exists

Log in to **`shopsphere-bastion-vm`** via **PuTTY** (Phase 2 & Phase 5 Section 7), then run:

```bash
kubectl get ns shopsphere || kubectl create namespace shopsphere
```

> If you created the namespace in Phase 5 with Pod Security labels and quotas, keep them.

### 12.2 Generate a token for the pull user

Sign in as an administrator and open the `shopsphere-ocir-puller` user: **Auth tokens** → **Generate token** (for example, description `shopsphere-oke-pull-1`). Copy it once.

> If the Console does not allow generating a token for another user, use the **user's own** sign-in (a one-time setup), or ask your tenancy administrator to enable the capability.

### 12.3 Create the secret

```bash
read -rs OCIR_PULL_TOKEN
# paste the pull user's token, press Enter

kubectl create secret docker-registry ocir-secret \
  --docker-server="$OCIR_HOST" \
  --docker-username="$OCIR_NS/shopsphere-ocir-puller" \
  --docker-password="$OCIR_PULL_TOKEN" \
  --docker-email="<service-mailbox>" \
  -n shopsphere

unset OCIR_PULL_TOKEN
```

> Use the **full** username form from section 7.1 (with the namespace, and the domain if it is not the default).

### 12.4 Use the secret

**Per workload (preferred):**

```yaml
spec:
  imagePullSecrets:
    - name: ocir-secret
  containers:
    - name: product-service
      image: bom.ocir.io/<namespace>/shopsphere-product-service:v1.0.0
```

**Per service account (so you do not repeat it):** create a service account for each workload and attach the secret to it:

```bash
kubectl create serviceaccount product-sa -n shopsphere
kubectl patch serviceaccount product-sa -n shopsphere \
  -p '{"imagePullSecrets":[{"name":"ocir-secret"}]}'
```

Then set `serviceAccountName: product-sa` in the pod spec.

> Avoid patching the namespace's `default` service account for everything. It hides which workloads depend on the secret.

### 12.5 Prove it works (positive test)

```yaml
# ocir-pull-test.yaml
apiVersion: v1
kind: Pod
metadata:
  name: ocir-pull-test
  namespace: shopsphere
spec:
  restartPolicy: Never
  nodeSelector:
    shopsphere/pool: app
  imagePullSecrets:
    - name: ocir-secret
  containers:
    - name: app
      image: bom.ocir.io/<namespace>/shopsphere-product-service:v1.0.0
      resources:
        requests:
          cpu: 50m
          memory: 64Mi
        limits:
          cpu: 200m
          memory: 128Mi
```

```bash
kubectl apply -f ocir-pull-test.yaml
kubectl -n shopsphere describe pod ocir-pull-test | sed -n '/Events/,$p'
```

Expected events include `Pulling image` followed by `Successfully pulled image`. The application itself may crash without its configuration; that does not matter for this test.

### 12.6 Prove it fails without the secret (negative test)

Remove the `imagePullSecrets` block, apply it as `ocir-pull-test-nosecret`, and check events:

```bash
kubectl -n shopsphere describe pod ocir-pull-test-nosecret | sed -n '/Events/,$p'
```

Expected: `ErrImagePull` / `ImagePullBackOff` with an **unauthorized** message. This proves the repository is private.

### 12.7 Remove the test pods

```bash
kubectl -n shopsphere delete pod ocir-pull-test ocir-pull-test-nosecret --ignore-not-found
```

### 12.8 Secret handling rules

| Rule | Reason |
|---|---|
| Never commit the token or a secret YAML | Git history is permanent |
| Do not paste the token on the command line | It lands in shell history and process lists |
| Scope the user to `read repos` in one compartment | Limits damage if leaked |
| Use one secret per namespace that needs it | Secrets are namespace-scoped |
| Rotate on a schedule (section 13.3) | Tokens are long-lived credentials |
| Restrict who can read secrets via RBAC | `get secret` reveals the token |

✅ **Verify:** The pull test succeeds with the secret, fails without it, and no token appears in your shell history or repository.

---

## 13. Registry Hardening

### 13.1 Vulnerability scanning (recommended)

OCI's **Vulnerability Scanning** service can scan container images in OCIR.

1. Menu → **Identity & Security** → **Scanning** (or search "Vulnerability Scanning").
2. Create a **container image scan recipe**, then a **target** pointing at the `shopsphere-platform` compartment and the repositories.
3. Allow the scanning service to read the repositories (the Console shows the required policy; add it to `shopsphere-ocir-policies`).
4. Review the report after each push.

> Scanning finds known CVEs in OS packages and libraries. It does not replace keeping base images current.

### 13.2 Retention (control growth and cost)

Check the Container Registry settings and repository pages for **retention or cleanup policy** options. If available, delete **untagged** images and old non-release tags after a set time, but never delete the tags currently running in a cluster. If your Console has no such option, remove old images by hand on a monthly schedule.

### 13.3 Token rotation (every 90 days, or when anyone leaves)

Using the two-token allowance for the pull user:

1. Generate a **second** auth token for `shopsphere-ocir-puller`.
2. Replace the secret:

```bash
read -rs OCIR_PULL_TOKEN
kubectl -n shopsphere delete secret ocir-secret
kubectl create secret docker-registry ocir-secret \
  --docker-server="$OCIR_HOST" \
  --docker-username="$OCIR_NS/shopsphere-ocir-puller" \
  --docker-password="$OCIR_PULL_TOKEN" \
  --docker-email="<service-mailbox>" \
  -n shopsphere
unset OCIR_PULL_TOKEN
```

3. Trigger a new pod (for example, a rollout restart) and confirm the image pull still works.
4. **Delete the old token** in the Console.

> Pods already running keep running; only **new** pulls use the new secret. Do the pull test (12.5) before deleting the old token.

### 13.4 Pin to digests for production

Tags are friendly; digests are exact. Even with immutable repositories, production manifests should prefer:

```yaml
image: bom.ocir.io/<namespace>/shopsphere-product-service@sha256:<digest-from-section-8.6>
```

Keep the tag in a comment for humans:

```yaml
# v1.0.0 / git-a1b2c3d
```

### 13.5 Signing and admission control (planned)

Image signing with a Vault key and cluster-side verification belongs in the security phase. Record the intent in `docs/adr/0005-image-supply-chain.md` now.

### 13.6 Audit

Menu → **Observability & Management** → **Audit**; search the `shopsphere-platform` compartment for **Container Registry** events (repository creation, deletion, image push). Optionally create an Events rule that notifies `shopsphere-alerts` when a **repository is deleted** or **made public**.

✅ **Verify:** A scan recipe exists, rotation steps are documented, and Audit shows your repository creations.

---

## 14. Validation Checklist

| # | Check | Done |
|---|---|---|
| 1 | Registry host and namespace recorded; `echo "$OCIR_HOST/$OCIR_NS"` is correct | ☐ |
| 2 | `shopsphere-ocir-policies` active; pull group and pull-only user exist | ☐ |
| 3 | Seven **private** repositories in `shopsphere-platform` with **Immutable artifacts** on | ☐ |
| 4 | Docker Engine installed from the official repository; `hello-world` works | ☐ |
| 5 | `docker login` succeeds with the namespace-qualified username | ☐ |
| 6 | Token was entered via `read -rs` and never stored in a repo or note | ☐ |
| 7 | First image built for the correct architecture and pushed with version and git tags | ☐ |
| 8 | A same-tag push with changed content is rejected | ☐ |
| 9 | All seven services pushed; digests recorded | ☐ |
| 10 | Images visible in Console and pullable after local removal | ☐ |
| 11 | `ocir-secret` created in `shopsphere` from the **pull-only** user | ☐ |
| 12 | Pull test succeeds with the secret and fails without it | ☐ |
| 13 | Workloads reference the secret through a pod spec or dedicated service account | ☐ |
| 14 | No `latest` tag used in any manifest | ☐ |
| 15 | Scan recipe created; rotation steps and owner documented | ☐ |
| 16 | `docker logout` run; `~/.docker/config.json` contains no stale credentials | ☐ |

---

## 15. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `unauthorized: authentication required` on login or push | Wrong username format, or a console password used instead of an auth token | Use `<namespace>/<username>` (add the domain if non-default) and an **auth token** |
| `denied: Anonymous users are only allowed read access on public repos` | Not logged in, or login to a different host | Log in to the exact host used in the image name |
| `denied: requested access to the resource is denied` on push | No `manage repos` permission, or repo is in another compartment | Check your group policy and the repository's compartment |
| Push creates a repo in the wrong place | Auto-create used instead of explicit repository | Delete it and create the repo in `shopsphere-platform` first |
| Push rejected: tag already exists | Immutable repository | Use a new tag |
| `name unknown` / `repository does not exist` | Repo name or region key typo | Compare with the Console repository name and `REGION_KEY` |
| `exec format error` in the pod | Image built for the wrong CPU architecture | Rebuild multi-arch (8.5) or for the node architecture |
| `ErrImagePull` / `ImagePullBackOff` with *unauthorized* | Missing or wrong secret, wrong username, or expired/deleted token | Recreate the secret; check namespace; test the same login with `docker login` |
| `ImagePullBackOff` with timeout | Workers cannot reach OCIR | Check the Service Gateway route and worker NSG egress to the Oracle Services Network on 443; check the NAT route if you use the internet path |
| Secret exists but pull still fails | Secret is in a different namespace than the pod | Create it in the pod's namespace |
| `docker login` stores plain text and you are worried | No credential helper | Use a helper or `docker logout` after use |
| `permission denied` on `/var/run/docker.sock` | User not in `docker` group or session not refreshed | Add the group (6.5) and log out and in |
| `buildx` multi-arch very slow or failing | No QEMU/binfmt emulation | Install `qemu-user-static` and `binfmt-support` (8.5) |
| Cannot generate a token for another user | Console capability or domain setting | Use that user's own sign-in once, or ask the tenancy administrator |

---

## 16. Pitfalls and Hardening Checklist

### Pitfalls

1. **Using the console password with `docker login`.** An auth token is required.
2. **Leaving out the namespace in the username.**
3. **Relying on auto-created repositories.** They end up in the wrong compartment.
4. **Deploying `latest`.**
5. **Making repositories public** "to save time".
6. **Building on one architecture and deploying to another.**
7. **Putting the personal admin token in a Kubernetes secret.**
8. **Pasting tokens on the command line** or committing secret YAML.
9. **Sharing one push credential** between several people.
10. **Baking secrets, `.env` files or keys into images.**
11. **Never rotating tokens.**
12. **Deleting a tag that a running workload needs.**
13. **Assuming kubelet image pulls work like workload identity.** Check your OKE version's documentation.

### Hardening checklist

- [ ] Repositories are private, in `shopsphere-platform`, with immutable artifacts on
- [ ] Pull-only user and group exist; push rights limited to named developers
- [ ] No personal or admin credentials stored in the cluster
- [ ] Tokens rotated every 90 days; two-token overlap procedure documented
- [ ] Every image tagged with version **and** git commit; no `latest` in manifests
- [ ] Production manifests pin image digests
- [ ] Images run as non-root, built multi-stage from pinned base images
- [ ] `.dockerignore` blocks secrets and VCS data
- [ ] Vulnerability scanning enabled and reviewed after each release
- [ ] Retention approach defined (cleanup of untagged or obsolete images)
- [ ] Audit reviewed; alert on repository deletion or visibility change
- [ ] Docker credential helper used, or `docker logout` after pushing
- [ ] Workers reach OCIR through the Service Gateway (no unnecessary internet egress)
- [ ] ADR `0005-image-supply-chain.md` committed (signing and admission control plan)

---

## 17. Clean Up

Keep the repositories, policies and pull secret. Remove local and temporary items:

```bash
docker logout "$OCIR_HOST"
docker image prune -f
docker buildx rm shopsphere-builder 2>/dev/null
```

Also:

- Delete test pods (12.7).
- Remove any throw-away repository such as `shopsphere-sandbox`.
- Confirm `docs/phase6-notes.md` contains **no tokens** and is git-ignored.
- Update your ADR with the registry region, namespace and tagging rules.

---

## Phase 6 Completion Target

✅ **Docker images for all seven ShopSphere services** are built for the correct architecture and pushed to **private, immutable** OCIR repositories.

✅ Every image carries a **semantic version tag and a git-commit tag**, with digests recorded.

✅ The OKE cluster can pull the images through a **dedicated, pull-only, rotatable** image-pull secret, and an unauthenticated pull is proven to fail.

*End of Phase 6 (Manual). Next: **[Phase 7](./Phase-7.md)** – MySQL HeatWave, Object Storage & Persistent Volumes.*
