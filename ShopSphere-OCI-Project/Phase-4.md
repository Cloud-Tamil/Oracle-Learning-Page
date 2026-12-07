# Phase 4 (Manual) – Access Governance, Workload Identity & Security Alerts

Verify end-to-end private administration through your **Linux Bastion Server (`shopsphere-bastion-vm`)**, give compute instances and OKE worker nodes keyless cloud identity (**Instance Principals** via Dynamic Groups), prepare per-pod **OKE Workload Identity** policies, and enable **OCI Audit + Events email alerts** so any network or compute security change notifies you immediately.

Everything is done **by hand** in the OCI Console and your SSH / PuTTY terminal.

> **Builds on Phases 1, 2, and 3.**
> - **Compartments (Phase 1):** `Shopsphere` parent → `shopsphere-network` (VCN, NSGs, Bastion VM), `shopsphere-security` (Vault, `shopsphere-alerts`), `shopsphere-platform` (OKE, OCIR), `shopsphere-app` (app compute), `shopsphere-data` (MySQL HeatWave, buckets).
> - **Bastion Access (Phase 2):** **`shopsphere-bastion-vm`** in `shopsphere-bastion-subnet` (`10.0.5.0/24`, Public, locked strictly to `<YOUR_IPV4>/32` via `shopsphere-bastion-nsg`), accessed via **SSH (`ssh -A`) or PuTTY + Pageant** using **`shopsphere-key`** / **`shopsphere-key.pub`**.
> - **Private Networking (Phase 3):** `shopsphere-private-rt` (NAT Gateway `shopsphere-nat` + Service Gateway `shopsphere-sgw`), empty locked-down `shopsphere-private-sl`, and all 5 NSGs with `shopsphere-bastion-nsg` rules in place.
> - **Notifications (Phase 1, section 10.3):** `shopsphere-alerts` topic in `shopsphere-security` with **Confirmed** email subscription.

> **How to use this guide:** Work top to bottom, tick each ✅ **Verify**, and record OCIDs in your git-ignored notes file (`~/shopsphere-oci/docs/phase4-notes.md`).

---

## Table of Contents

1. [Objective and Design](#1-objective-and-design)
2. [Pre-flight Checks](#2-pre-flight-checks)
3. [Create a Temporary Private Test Target](#3-create-a-temporary-private-test-target)
4. [Verify End-to-End Bastion Jump & Network Isolation](#4-verify-end-to-end-bastion-jump--network-isolation)
5. [Dynamic Groups and Least-Privilege Service Policies](#5-dynamic-groups-and-least-privilege-service-policies)
6. [Verify Instance Principals (Zero Static API Keys)](#6-verify-instance-principals-zero-static-api-keys)
7. [Workload Identity Templates for OKE Pods](#7-workload-identity-templates-for-oke-pods)
8. [Audit and Security Alerts (OCI Events → Email)](#8-audit-and-security-alerts-oci-events--email)
9. [Clean Up the Temporary Test Target](#9-clean-up-the-temporary-test-target)
10. [Validation Checklist](#10-validation-checklist)
11. [Troubleshooting](#11-troubleshooting)
12. [Pitfalls and Hardening Checklist](#12-pitfalls-and-hardening-checklist)

---

## 1. Objective and Design

### 1.1 Goal

| Requirement | How this phase meets it |
|---|---|
| Zero public exposure of private servers | Every app VM, OKE worker node, OKE API endpoint, and MySQL DB stays in a **private subnet** with **no public IP** |
| Single hardened entry point | All admin SSH hops go through **`shopsphere-bastion-vm`** (`shopsphere-bastion-nsg` locked to `<YOUR_IPV4>/32`) with **zero private keys stored on the VM** |
| Verified private egress | Private servers reach the internet only outbound via **`shopsphere-nat`** and Oracle services privately via **`shopsphere-sgw`** |
| Zero static API keys on servers | Compute VMs and OKE nodes authenticate with **Instance Principals** (`shopsphere-oke-nodes` / `shopsphere-app-instances`); OKE pods use **Workload Identity** |
| Audited & alerted security changes | Every NSG, Security List, and Compute change is logged in **OCI Audit** and emailed immediately via **OCI Events → `shopsphere-alerts`** |

### 1.2 Architecture Flow

```text
Your Laptop (SSH -A / PuTTY + Pageant — private key stays ONLY here)
   │  TCP 22 allowed ONLY from <YOUR_IPV4>/32
   ▼
shopsphere-bastion-vm  (10.0.5.x, Public IP, NSG: shopsphere-bastion-nsg)
   │  Private VCN traffic (NSG-to-NSG, zero private keys on Bastion)
   ├─────────────────────────┬─────────────────────────┐
   ▼ TCP 22                  ▼ TCP 6443                ▼ TCP 3306
Private Linux / OKE Nodes   Private OKE API           Private MySQL HeatWave
(10.0.2.x, NO public IP)    (10.0.3.x, Phase 5)       (10.0.4.x, Phase 7)
   │
   ├──► Service Gateway (shopsphere-sgw) ──► OCI APIs (Instance Principal / OCIR / Vault)
   └──► NAT Gateway     (shopsphere-nat) ──► Outbound HTTPS updates only
```

### 1.3 Important OCI Rules Verified in This Phase

| Common Mistake | Correct OCI Rule Used Here |
|---|---|
| Using `compartment shopsphere-platform` in a root-level IAM policy | Root-level policies **must** use the full child path **`Shopsphere:shopsphere-platform`** (OCI rejects child names without `Shopsphere:`) |
| Putting an OCI Events rule in `shopsphere-security` | An Events rule only sees events in **its own compartment and children**. Create the rule in **`Shopsphere`** (parent) and send notifications to `shopsphere-alerts` in `shopsphere-security` |
| Using Dynamic Groups for Kubernetes pods | **Dynamic Groups** are for **compute instances / OKE worker nodes** (`instance.compartment.id`). Individual pods use **OKE Workload Identity** (`request.principal.type = 'workload'`) |
| Installing `python39-oci-cli` on Oracle Linux 9 | On Oracle Linux 9, the package name is **`python3-oci-cli`** |
| Copying `shopsphere-key` onto `shopsphere-bastion-vm` | Never store private keys on the Bastion — use **SSH Agent Forwarding** (`ssh -A` or PuTTY **Pageant + Allow agent forwarding**) |

---

## 2. Pre-flight Checks

| Check | How to Verify |
|---|---|
| You are in `shopsphere-admins` | Identity & Security → Domains → your domain → Groups |
| `shopsphere-bastion-vm` is **Running** (Phase 2) | Compute → Instances (`shopsphere-network`): Public IP assigned, NSG = `shopsphere-bastion-nsg` (Ingress TCP `22` locked to `<YOUR_IPV4>/32`) |
| SSH / PuTTY Agent Forwarding works (Phase 2) | Log in to `shopsphere-bastion-vm` and run `ssh-add -l` → must list your `shopsphere-bastion-key` |
| Phase 3 private networking ready | `shopsphere-private-rt` has routes to `shopsphere-nat` (`0.0.0.0/0`) and `shopsphere-sgw` (All Oracle Services); `shopsphere-private-sl` has 0 rules |
| `shopsphere-key.pub` ready on your laptop | Single line starting with `ssh-rsa AAAAB3...` (Phase 2, section 3.1) |
| `shopsphere-alerts` topic **Confirmed** | Developer Services → Notifications (`shopsphere-security`) → `shopsphere-alerts` → email subscription status = **Active** |

✅ **Verify:** You can SSH/PuTTY into `shopsphere-bastion-vm`, `ssh-add -l` lists your key, and `shopsphere-private-rt` has both NAT and Service Gateway routes.

---

## 3. Create a Temporary Private Test Target

Before launching OKE (Phase 5) and MySQL HeatWave (Phase 7), create one small **private-only** test VM (`shopsphere-private-test`) to prove:
1. Bastion SSH jump works cleanly with zero private keys on `shopsphere-bastion-vm`.
2. Private NAT Gateway + Service Gateway routing works.
3. **Instance Principal** authentication works with zero stored API keys.

You delete this test VM and its temporary NSG cleanly in Section 9.

### 3.1 Create temporary NSG (`shopsphere-test-nsg`)

Because Phase 3 intentionally left `shopsphere-private-sl` empty (0 rules), this NSG controls 100% of the test VM's traffic.

1. Menu (☰) → **Networking → Virtual cloud networks → `shopsphere-vcn`** (compartment **`shopsphere-network`**) → **Network security groups → Create network security group**.
2. **Name:** `shopsphere-test-nsg` | **Compartment:** `shopsphere-network` → add Phase 1 tags → **Next**.
3. Add **1 Ingress rule** and **2 Egress rules** (keep **Stateless** unchecked):

| Dir | Source / Dest Type | Source / Destination | Protocol | Dest Port | Why It Is Needed |
|---|---|---|---|---|---|
| **Ingress** | **Network security group** | **`shopsphere-bastion-nsg`** | TCP | **`22`** | Allows SSH jump **only** from `shopsphere-bastion-vm` |
| **Egress** | Service | `All <region> Services In Oracle Services Network` | TCP | `443` | OCI APIs (Instance Principal) and Oracle Linux `dnf` updates via **Service Gateway** |
| **Egress** | CIDR | `0.0.0.0/0` | TCP | `443` | Outbound HTTPS smoke test via **NAT Gateway** (`curl https://ifconfig.me`) |

4. Click **Create**.

### 3.2 Launch the private test VM (`shopsphere-private-test`)

1. Menu (☰) → **Compute → Instances** → set compartment to **`shopsphere-app`** → click **Create instance**.
2. Fill in every field:

| Field | Value |
|---|---|
| **Name** | `shopsphere-private-test` |
| **Compartment** | **`shopsphere-app`** |
| **Image** | **Oracle Linux 9** (latest) |
| **Shape** | `VM.Standard.A1.Flex` (`1` OCPU, `6` GB RAM — Always Free) or `VM.Standard.E2.1.Micro` |
| **Primary network (VCN)** | *(Click **(Change compartment) → `shopsphere-network`**)* → **`shopsphere-vcn`** |
| **Subnet** | *(In `shopsphere-network`)* → **`shopsphere-oke-worker-subnet`** (`10.0.2.0/24`, Private) |
| **Public IPv4 address** | **Do not assign a public IPv4 address** *(greyed out on private subnet)* |
| **Network security groups** | ✅ Check **Use network security groups** → *(in `shopsphere-network`)* → **`shopsphere-test-nsg`** |
| **Add SSH keys** | **Paste public keys** → paste the exact single line from **`shopsphere-key.pub`** (Phase 2, section 3.1) |
| **Tags** *(Show advanced options)* | `shopsphere.environment = dev`, `shopsphere.owner`, `shopsphere.cost-center` |

3. Click **Create** and wait **1–2 minutes** until State is **Running**.
4. Record the VM's **Private IP address** (e.g. `10.0.2.15`) as **`<TEST_PRIVATE_IP>`** in `phase4-notes.md`.

✅ **Verify:** `shopsphere-private-test` is **Running**, **Public IP** is blank (`—`), **Private IP** is in `10.0.2.0/24`, and **`shopsphere-test-nsg`** is attached.

---

## 4. Verify End-to-End Bastion Jump & Network Isolation

### 4.1 Jump from `shopsphere-bastion-vm` into `shopsphere-private-test`

1. Log in to **`shopsphere-bastion-vm`** via SSH (`ssh shopsphere-bastion`) or **PuTTY** (with **Pageant** running and **Allow agent forwarding** checked).
2. Confirm your forwarded key is available and test private port `22`:

```bash
ssh-add -l
nc -zv -w 5 <TEST_PRIVATE_IP> 22
```

3. SSH into the private server (uses your laptop's forwarded agent — **no private key needed on Bastion**):

```bash
ssh opc@<TEST_PRIVATE_IP>
```

Type `yes` to trust the private host fingerprint. You are now inside `[opc@shopsphere-private-test ~]$`!

### 4.2 Verify Private IP & NAT Gateway Outbound Routing

Run inside **`shopsphere-private-test`**:

```bash
hostname
ip -4 addr show | grep inet
curl -4 -s -m 5 https://ifconfig.me ; echo
```

Expected results:
- `ip -4 addr` shows **only** `127.0.0.1` and `10.0.2.x` (**zero public IP**).
- `curl -4 -s https://ifconfig.me` prints your **NAT Gateway (`shopsphere-nat`) public IP** — proving private servers can reach the internet outbound while staying completely unreachable inbound.

### 4.3 Negative Security Checks (Prove Isolation Works)

| Test | Command / Action | Expected Result |
|---|---|---|
| Direct SSH from laptop to private VM | Run `ssh -o ConnectTimeout=5 opc@<TEST_PRIVATE_IP>` directly on your laptop | **Connection timed out** (private IP is unreachable from internet) |
| Zero private keys on Bastion | Run `ls -la ~/.ssh/` inside `shopsphere-bastion-vm` | Only `authorized_keys`, `known_hosts`, `config` — **no `shopsphere-key` / `.ppk`** |
| Unauthorized user check | Sign in as a `shopsphere-readonly` user (optional) | Cannot modify NSGs, instances, or policies |

✅ **Verify:** Bastion jump works with zero keys on `shopsphere-bastion-vm`, `shopsphere-private-test` reaches outbound via NAT Gateway, and direct laptop SSH times out.

---

## 5. Dynamic Groups and Least-Privilege Service Policies

**Dynamic groups** give **OCI compute instances and OKE worker nodes** their own identity so you never put static OCI API keys or passwords onto servers. Phase 1 already created `shopsphere-app-instances` (for `shopsphere-app`). Now create **`shopsphere-oke-nodes`** and attach least-privilege service policies.

### 5.1 Create Dynamic Group `shopsphere-oke-nodes`

1. Menu (☰) → **Identity & Security → Domains** → click your identity domain → **Dynamic groups → Create dynamic group**.
2. Enter:
   - **Name:** `shopsphere-oke-nodes`
   - **Description:** `OKE worker nodes and app instances across platform and app compartments`
   - **Matching rule** *(replace with your real Phase 1 compartment OCIDs)*:

```text
ANY {
  instance.compartment.id = '<SHOPSPHERE_APP_COMPARTMENT_OCID>',
  instance.compartment.id = '<SHOPSPHERE_PLATFORM_COMPARTMENT_OCID>'
}
```

3. Click **Create**.

> Include both `shopsphere-app` and `shopsphere-platform` so our test VM (now) and OKE worker nodes (Phase 5) are both matched cleanly.

### 5.2 Create Service Access Policy (`shopsphere-service-access`)

1. Menu (☰) → **Identity & Security → Policies**.
2. Set the compartment filter to **`root`** (tenancy).
3. Click **Create policy**:
   - **Name:** `shopsphere-service-access`
   - **Description:** `Least-privilege OCI API permissions for ShopSphere dynamic groups`
   - **Compartment:** `root`
4. Turn on **Show manual editor** and paste:

```text
Allow dynamic-group shopsphere-oke-nodes to read repos in compartment Shopsphere:shopsphere-platform
Allow dynamic-group shopsphere-oke-nodes to use log-content in compartment Shopsphere:shopsphere-security
Allow dynamic-group shopsphere-app-instances to read secret-bundles in compartment Shopsphere:shopsphere-security
```

5. Click **Create**.

> **Non-default identity domain?** Prefix dynamic groups as `'YourDomain'/'shopsphere-oke-nodes'`.
>
> **Why every statement uses `Shopsphere:<child>`:** Because this policy lives in **`root`**, OCI Console requires the full `Shopsphere:<child>` compartment path. Never grant `manage` permissions to compute dynamic groups.

✅ **Verify:** `shopsphere-oke-nodes` shows both compartment OCIDs, and `shopsphere-service-access` is **Active** with zero syntax warnings.

---

## 6. Verify Instance Principals (Zero Static API Keys)

**What it is:** A compute instance calls OCI APIs using short-lived X.509 certificates automatically rotated by OCI's local metadata service (`169.254.169.254`). Zero `~/.oci/config` files and zero API keys on disk.

### 6.1 Run Positive & Negative Instance Principal Tests

Inside your SSH session on **`shopsphere-private-test`**, install the Oracle Linux 9 OCI CLI (travels privately over **`shopsphere-sgw`**) and run both tests:

```bash
# Install OCI CLI on Oracle Linux 9 (zero API key setup!)
sudo dnf install -y python3-oci-cli

# Confirm NO ~/.oci/config exists
ls -la ~/.oci 2>&1 || true

# POSITIVE TEST — must SUCCEED (allowed by shopsphere-service-access)
oci artifacts container repository list \
  --compartment-id "<SHOPSPHERE_PLATFORM_COMPARTMENT_OCID>" \
  --auth instance_principal

# NEGATIVE TEST — must FAIL with 404 NotAuthorizedOrNotFound (proves least privilege!)
oci iam compartment list \
  --compartment-id "<TENANCY_OCID>" \
  --auth instance_principal
```

Expected results:
- **Positive test:** Returns clean JSON (`{"data": {"items": []}}` before Phase 6 creates OCIR repos) with **zero credentials stored on the VM**.
- **Negative test:** Fails with **`404 NotAuthorizedOrNotFound`**, proving the VM cannot read anything outside the exact permission you granted.

✅ **Verify:** Positive Instance Principal call succeeds with zero `~/.oci/config`, and negative call returns `404 NotAuthorizedOrNotFound`.

---

## 7. Workload Identity Templates for OKE Pods

**What it is:** Instead of granting an entire OKE worker node access to Vault secrets or Object Storage buckets (which every pod on that node would inherit), **OKE Workload Identity** scopes an IAM policy strictly to one **Cluster OCID + Namespace + Kubernetes ServiceAccount**.

### 7.1 Requirements

| Requirement | Detail |
|---|---|
| OKE Cluster Type | **Enhanced** cluster (created in Phase 5) |
| Identity Triple | `request.principal.cluster_id` + `request.principal.namespace` + `request.principal.service_account` |
| Dynamic Group Needed? | **No** — Workload Identity uses `Allow any-user ... where all { request.principal.type = 'workload', ... }` |

### 7.2 Save Policy Templates (Applied in Phases 7, 9, and 11)

Because `shopsphere-oke-cluster` is created in Phase 5, save these ready-to-use policies in `~/shopsphere-oci/docs/workload-identity-template.txt`:

```text
# Template 1 (Phases 7 & 9): Allow ONLY product-sa in namespace shopsphere to manage shopsphere-assets
Allow any-user to manage objects in compartment Shopsphere:shopsphere-data
  where all {
    request.principal.type = 'workload',
    request.principal.cluster_id = '<CLUSTER_OCID>',
    request.principal.namespace = 'shopsphere',
    request.principal.service_account = 'product-sa',
    target.bucket.name = 'shopsphere-assets'
  }

# Template 2 (Phase 11): Allow ONLY eso-vault-sa to read Vault secrets in shopsphere-security
Allow any-user to read secret-family in compartment Shopsphere:shopsphere-security
  where all {
    request.principal.type = 'workload',
    request.principal.cluster_id = '<CLUSTER_OCID>',
    request.principal.namespace = 'shopsphere',
    request.principal.service_account = 'eso-vault-sa'
  }
```

### 7.3 Identity Decision Matrix

| Who / What Needs OCI Access | Correct Mechanism |
|---|---|
| Human administrator (OCI Console) | Individual IAM user in `shopsphere-admins` + **MFA** |
| Admin SSH to private VMs / OKE / MySQL | **SSH / PuTTY + Agent Forwarding** through `shopsphere-bastion-vm` |
| Compute VM or OKE **worker node** | **Instance Principal** + Dynamic Group (`shopsphere-oke-nodes`) |
| Individual **Kubernetes pod** | **OKE Workload Identity** (`request.principal.type = 'workload'`) |
| GitHub Actions CI | Scoped `shopsphere-ci` token or **OIDC Federation** (Phase 10) |

✅ **Verify:** Workload Identity policy templates are saved for Phases 7, 9, and 11 with exact `Shopsphere:<child>` paths.

---

## 8. Audit and Security Alerts (OCI Events → Email)

### 8.1 Inspect OCI Audit Logs

1. Menu (☰) → **Observability & Management → Audit**.
2. Select compartment **`shopsphere-app`** (or **`shopsphere-network`**), set time range to the last hour, and click **Search**.
3. Confirm you see your recent `LaunchInstance` and `CreateNetworkSecurityGroup` events with **user OCID**, **source IP**, and **timestamp**.

### 8.2 Create Security Change Alert Rule (`shopsphere-security-changes`)

> **Critical OCI Compartment Rule:** An OCI Events rule only sees events inside **its own compartment and child compartments**. Create this rule in **`Shopsphere`** (parent compartment) so it monitors **all 5 child compartments** (`network`, `security`, `platform`, `app`, `data`), and route notifications to **`shopsphere-alerts`** in `shopsphere-security`. **Do NOT create the rule in `shopsphere-security`** or it will silently miss network and compute events!

1. Menu (☰) → **Observability & Management → Events Service → Rules**.
2. Set the compartment dropdown (left sidebar) to **`Shopsphere`** → click **Create rule**.
3. Enter:
   - **Display name:** `shopsphere-security-changes`
   - **Description:** `Email alert on NSG, Security List, or Compute instance changes in ShopSphere`
4. Under **Rule Conditions**, add:
   - **Condition 1:** **Event Type** | Service Name: **Networking** | Event Type: **Network Security Group - Update**, **Security List - Update**
   - Click **+ Another Condition** → **Condition 2:** **Event Type** | Service Name: **Compute** | Event Type: **Instance - Launch End**, **Instance - Terminate End**
5. Under **Actions**:
   - **Action Type:** **Notifications**
   - **Notification Compartment:** `shopsphere-security`
   - **Topic:** `shopsphere-alerts`
6. Click **Create rule**.

### 8.3 Test the Alert Immediately

Proceed to **Section 9** and terminate `shopsphere-private-test` — within **1–2 minutes**, confirm an `Instance - Terminate End` email alert arrives in your inbox from `shopsphere-alerts`!

✅ **Verify:** `shopsphere-security-changes` is **Active** in compartment **`Shopsphere`**, and terminating the test VM delivers an email alert.

---

## 9. Clean Up the Temporary Test Target

Clean up the temporary test resources now so you avoid idle compute charges and keep your VCN clean before Phase 5 (OKE):

1. Exit your SSH session on `shopsphere-private-test` (`exit`).
2. **Terminate the test VM:** OCI Console → **Compute → Instances** (compartment `shopsphere-app`) → `shopsphere-private-test` → **More actions → Terminate** → ✅ check **Permanently delete the attached boot volume** → **Terminate instance**.
3. Confirm the **OCI Events email alert** arrives in your inbox from `shopsphere-alerts`.
4. **Delete temporary NSG:** Once `shopsphere-private-test` finishes terminating, open **Networking → `shopsphere-vcn` → Network security groups** (`shopsphere-network`) → delete **`shopsphere-test-nsg`**.

> **Keep permanently:** `shopsphere-bastion-vm`, `shopsphere-bastion-nsg`, `shopsphere-oke-nodes`, `shopsphere-app-instances`, `shopsphere-service-access`, and `shopsphere-security-changes`.

✅ **Verify:** `shopsphere-private-test`, its boot volume, and `shopsphere-test-nsg` are deleted, and your alert email arrived.

---

## 10. Validation Checklist

| # | Check | Done |
|---|---|---|
| 1 | `shopsphere-private-test` launched in `shopsphere-oke-worker-subnet` with **no public IP** and `shopsphere-test-nsg` | ☐ |
| 2 | SSH jump from `shopsphere-bastion-vm` → `shopsphere-private-test` succeeded with zero private keys on Bastion | ☐ |
| 3 | Outbound `curl -4 https://ifconfig.me` from `shopsphere-private-test` returned `shopsphere-nat` public IP | ☐ |
| 4 | Direct laptop SSH to `<TEST_PRIVATE_IP>` timed out (strict private isolation proven) | ☐ |
| 5 | Dynamic group `shopsphere-oke-nodes` matches both `shopsphere-app` and `shopsphere-platform` | ☐ |
| 6 | Policy `shopsphere-service-access` is **Active** in `root` using `Shopsphere:<child>` paths | ☐ |
| 7 | Instance Principal positive test succeeded with zero `~/.oci/config`; negative test returned `404 NotAuthorizedOrNotFound` | ☐ |
| 8 | Workload Identity templates (`product-sa`, `eso-vault-sa`) saved for Phases 7, 9, and 11 | ☐ |
| 9 | OCI Events rule `shopsphere-security-changes` created in **`Shopsphere`** and delivered email to `shopsphere-alerts` | ☐ |
| 10 | Temporary `shopsphere-private-test`, boot volume, and `shopsphere-test-nsg` deleted | ☐ |

---

## 11. Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| Jump from `shopsphere-bastion-vm` to `shopsphere-private-test` times out | Missing Ingress rule on `shopsphere-test-nsg` (Source NSG `shopsphere-bastion-nsg` TCP `22`) or missing Egress `10.0.0.0/16` TCP `22` on `shopsphere-bastion-nsg` | Verify both NSG rules and confirm `shopsphere-test-nsg` is attached to `shopsphere-private-test`'s Primary VNIC |
| Jump prints `Permission denied (publickey)` | Agent forwarding not active, or wrong public key pasted on `shopsphere-private-test` | Run `ssh-add -l` inside `shopsphere-bastion-vm` (must show key); verify `shopsphere-key.pub` was pasted during VM creation |
| `curl -4 https://ifconfig.me` times out on private VM | Missing `0.0.0.0/0` TCP `443` Egress rule on `shopsphere-test-nsg` or missing NAT route in `shopsphere-private-rt` | Verify `shopsphere-test-nsg` Egress rules and `shopsphere-private-rt` routes (`0.0.0.0/0 → shopsphere-nat`) |
| `sudo dnf install -y python3-oci-cli` fails | Missing Service Gateway route in `shopsphere-private-rt` or missing Service Gateway Egress TCP `443` on `shopsphere-test-nsg` | Verify `All <region> Services In Oracle Services Network` route → `shopsphere-sgw` and NSG Egress rule |
| `404 NotAuthorizedOrNotFound` on positive Instance Principal test | Compartment OCID typo in `shopsphere-oke-nodes`, wrong policy path (missing `Shopsphere:`), or IAM propagation delay | Confirm exact `SHOPSPHERE_APP_COMPARTMENT_OCID` in `shopsphere-oke-nodes`, verify `Shopsphere:shopsphere-platform` in `shopsphere-service-access`, and wait 60 seconds |
| Events alert email never arrives | Rule created in sibling compartment `shopsphere-security`, or `shopsphere-alerts` email subscription still `PENDING` | Create the Events rule in **`Shopsphere`** (parent) and confirm your email subscription in `shopsphere-alerts` |

---

## 12. Pitfalls and Hardening Checklist

### Pitfalls

1. **Missing `Shopsphere:` prefix in root IAM policies.** OCI Console rejects `in compartment shopsphere-platform` when the policy is attached to `root`; always write `in compartment Shopsphere:shopsphere-platform`.
2. **Putting the Events rule in `shopsphere-security`.** Sibling compartments never see `shopsphere-network` or `shopsphere-app` events — always place project-wide Events rules in **`Shopsphere`**.
3. **Copying `shopsphere-key` onto `shopsphere-bastion-vm`.** If the Bastion is ever compromised, stored keys expose every server. Always use laptop Agent Forwarding.
4. **Using Dynamic Groups for Kubernetes pods.** Grant pod permissions via **OKE Workload Identity** (`request.principal.type = 'workload'`), not worker-node-wide Dynamic Groups.
5. **Forgetting to terminate `shopsphere-private-test` and its boot volume.** Delete both as soon as testing completes.

### Hardening checklist

- [ ] Zero public IPs on any private workload subnet (`10.0.2.0/24`, `10.0.3.0/24`, `10.0.4.0/24`)
- [ ] Zero private SSH keys or `~/.oci/config` files stored on `shopsphere-bastion-vm` or private servers
- [ ] `shopsphere-oke-nodes` and `shopsphere-service-access` active with least-privilege `read`/`use` verbs only
- [ ] Instance Principal positive and negative authorization tests passed
- [ ] OKE Workload Identity policy templates ready for Phases 7, 9, and 11
- [ ] `shopsphere-security-changes` Events rule active in `Shopsphere` and verified via email
- [ ] Temporary test VM, boot volume, and `shopsphere-test-nsg` deleted
- [ ] Decisions recorded in `docs/adr/0004-secure-administration.md`

---

*End of Phase 4 (Manual). Next: **[Phase 5](./Phase-5.md)** – OKE Kubernetes Cluster & Node Pools.*
