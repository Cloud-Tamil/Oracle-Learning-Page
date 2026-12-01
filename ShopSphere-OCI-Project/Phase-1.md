# Phase 1 (Manual) – OCI Account and Foundation

The advanced Phase 1 for **ShopSphere**, done **entirely by hand** through the OCI Console and a terminal. No automation scripts, loops or CI. Every step is a click path or a single command you type yourself, followed by a check that it worked.

> **How to use this guide:** Work top to bottom. Tick each ✅ **Verify** box before moving on. Keep a notes file (`~/shopsphere-oci/docs/phase1-notes.md`, git-ignored) to paste OCIDs as you create things.

---

## Table of Contents

1. [Target Design](#1-target-design)
2. [Log In and Record Identifiers](#2-log-in-and-record-identifiers)
3. [Create the Compartments](#3-create-the-compartments)
4. [Create IAM Groups](#4-create-iam-groups)
5. [Create IAM Policies](#5-create-iam-policies)
6. [Create a Dynamic Group](#6-create-a-dynamic-group)
7. [Enable and Enforce MFA](#7-enable-and-enforce-mfa)
8. [Create Tags](#8-create-tags)
9. [Create the Budget and Alerts](#9-create-the-budget-and-alerts)
10. [Security Baseline: Audit, Cloud Guard, Notifications](#10-security-baseline-audit-cloud-guard-notifications)
11. [Troubleshooting](#11-troubleshooting)
12. [Pitfalls and Hardening Checklist](#12-pitfalls-and-hardening-checklist)

---

## 1. Target Design

```text
<tenancy root>
└── Shopsphere                  # project boundary (budget, tags, admin policy)
    ├── shopsphere-network      # VCNs, subnets, gateways
    ├── shopsphere-security     # Vault, keys, notifications, state bucket
    ├── shopsphere-platform     # OKE, registries, shared tooling
    ├── shopsphere-app          # compute, containers, load balancers
    └── shopsphere-data         # databases, object storage, backups
```

| Choice | Reason |
|---|---|
| Child compartments per concern | Separate access and blast radius for network, data and app |
| Policies inherited from `Shopsphere` | A statement on the parent covers all children |
| One budget on the parent | Rolls up the whole project's cost |
| Environments handled by tags and Terraform state | Keeps the tree small for a learning project |

### Exact Service Creation Order Inside Phase 1 (Create in This Order!)

| Step | OCI Service | What You Create First → Last | Why This Order Matters |
|---|---|---|---|
| **1st** | **Tenancy & Profile** | Record 6 tenancy/region IDs | Confirms home region before creating global IAM resources |
| **2nd** | **Compartments** | `Shopsphere` → 5 child compartments | Policies, Dynamic Groups, Tags, Budgets & Notifications need compartments to exist first |
| **3rd** | **IAM Groups** | 5 groups + add yourself to `shopsphere-admins` | Policies in Step 4 fail if the group names do not exist yet |
| **4th** | **IAM Policies** | `shopsphere-core-policies` in `root` | Grants scoped permissions using `Shopsphere:<child>` paths |
| **5th** | **Dynamic Group** | `shopsphere-app-instances` | Needs `SHOPSPHERE_APP_COMPARTMENT_OCID` from Step 2 |
| **6th** | **MFA & Sign-On Policy** | Enable MFA + enforce for all users | Secures console login before creating cloud workloads |
| **7th** | **Tag Namespaces & Defaults** | `shopsphere` (`environment`, `owner`, `cost-center`) | Must exist before Phase 2 creates VCNs and VMs so everything is tagged from day 1 |
| **8th** | **Budgets** | `shopsphere-monthly` on `Shopsphere` | Needs `Shopsphere` compartment and alerts before paid services start |
| **9th** | **Audit, Cloud Guard & Notifications** | Verify Audit, enable Cloud Guard, create & confirm `shopsphere-alerts` in `shopsphere-security` | Needs `shopsphere-security` compartment; confirmed email topic is used by Phases 4, 11, 12 |

---

## 2. Log In and Record Identifiers

### Steps

1. Open <https://cloud.oracle.com>.
2. Enter your **cloud account name (tenancy)**, then sign in with your username and password.
3. If asked, choose your **home region**. It **cannot be changed later**.
4. Open the **Profile** menu (top right) and collect the values below.

### Record these in your notes file

| Value | Where to find it |
|---|---|
| Tenancy name | Shown at login |
| `TENANCY_OCID` | Profile menu → **Tenancy** → copy OCID |
| `USER_OCID` | Profile menu → **My profile** → copy OCID |
| Home region | Region selector at top (e.g. `us-ashburn-1`) |
| Region key | Tenancy details page (e.g. `IAD`) |
| Object Storage namespace | Profile menu → **Tenancy** → *Object storage namespace* |

> ⚠️ Keep OCIDs private. Never commit private keys, passwords or tokens to Git.

✅ **Verify:** All six values are saved in your notes file.

---

## 3. Create the Compartments

IAM, tags and budgets are **home-region** resources. Make sure the region selector shows your home region.

### 3.1 Create the parent compartment

1. Menu (☰) → **Identity & Security** → **Compartments**.
2. Click **Create compartment**.
3. Enter:
   - **Name:** `Shopsphere`
   - **Description:** `ShopSphere E-Commerce Production Learning Project`
   - **Parent compartment:** root (your tenancy)
4. Click **Create compartment**.
5. Wait for **Active**, open it, and copy the OCID as **`SHOPSPHERE_COMPARTMENT_OCID`**.
   
<img width="1914" height="757" alt="image" src="https://github.com/user-attachments/assets/ea9aecb3-3a19-4c00-a396-70eb59a0eeba" />

---

### 3.2 Create the five child compartments

Open `Shopsphere` in the compartment list, then click **Create compartment** inside it (parent must show `Shopsphere`). Create each one:

| Name | Description |
|---|---|
| `shopsphere-network` | ShopSphere network resources |
| `shopsphere-security` | ShopSphere security resources |
| `shopsphere-platform` | ShopSphere platform resources |
| `shopsphere-app` | ShopSphere application resources |
| `shopsphere-data` | ShopSphere data resources |

Copy each OCID into your notes file (`SHOPSPHERE_NETWORK_COMPARTMENT_OCID`, and so on).

> Compartment deletion is slow and needs an empty compartment, so double-check names before creating.

✅ **Verify:** Compartments page shows `Shopsphere` with five **Active** children.

<img width="1910" height="757" alt="image" src="https://github.com/user-attachments/assets/db662093-de37-48e8-aa51-ecfada900b1b" />

---

## 4. Create IAM Groups

### 4.1 Find your identity domain

Menu → **Identity & Security** → **Domains**. Note whether you use the **Default** domain or another one. This affects policy syntax in section 5.

### 4.2 Create the groups

1. Click your domain → **User management** → **Groups** → **Create group**.
2. Create these five groups (name and description are the same pattern):

| Group | Purpose |
|---|---|
| `shopsphere-admins` | Manage everything in the project |
| `shopsphere-network-admins` | Own VCNs and gateways |
| `shopsphere-developers` | Build and deploy workloads |
| `shopsphere-dba` | Databases and backups |
| `shopsphere-readonly` | View only |

<img width="1909" height="757" alt="image" src="https://github.com/user-attachments/assets/76136a95-d626-46f0-b401-14b6af20a88d" />

### 4.3 Add yourself to the admins group

1. Open `shopsphere-admins` → **Users** tab → **Assign user to group**.
2. Select your user → **Assign**.

> **Best practice:** Treat the tenancy `Administrators` login as a **break-glass** account. Do daily work as a user in `shopsphere-admins`.

✅ **Verify:** Each group is listed, and your user appears under `shopsphere-admins`.

---

## 5. Create IAM Policies

1. Menu → **Identity & Security** → **Policies**.
2. Set the compartment filter to the **root** (tenancy) so the policy is attached there.
3. Click **Create policy**.
4. Enter:
   - **Name:** `shopsphere-core-policies`
   - **Description:** `ShopSphere role-based access policies`
   - **Compartment:** root
5. Turn on **Show manual editor** and paste:

```text
Allow group shopsphere-admins to manage all-resources in compartment Shopsphere

Allow group shopsphere-network-admins to manage virtual-network-family in compartment Shopsphere:shopsphere-network
Allow group shopsphere-network-admins to read all-resources in compartment Shopsphere

Allow group shopsphere-developers to manage instance-family in compartment Shopsphere:shopsphere-app
Allow group shopsphere-developers to manage load-balancers in compartment Shopsphere:shopsphere-app
Allow group shopsphere-developers to manage cluster-family in compartment Shopsphere:shopsphere-platform
Allow group shopsphere-developers to manage repos in compartment Shopsphere:shopsphere-platform
Allow group shopsphere-developers to use virtual-network-family in compartment Shopsphere:shopsphere-network
Allow group shopsphere-developers to read all-resources in compartment Shopsphere

Allow group shopsphere-dba to manage mysql-family in compartment Shopsphere:shopsphere-data
Allow group shopsphere-dba to manage database-family in compartment Shopsphere:shopsphere-data
Allow group shopsphere-dba to manage object-family in compartment Shopsphere:shopsphere-data
Allow group shopsphere-dba to use virtual-network-family in compartment Shopsphere:shopsphere-network

Allow group shopsphere-readonly to read all-resources in compartment Shopsphere
```

> **Important OCI Console Rule:** Because this policy is attached to **`root`**, every child compartment **must** use the full `Shopsphere:<child>` path (e.g., `Shopsphere:shopsphere-network`). Omitting `Shopsphere:` causes OCI Console to reject the policy.

6. Click **Create**.

> **Non-default identity domain?** Prefix each group, for example `Allow group 'MyDomain'/'shopsphere-admins' to ...`.

> OCI IAM is **deny by default** and has no explicit deny. Never grant `manage all-resources` outside the admin group.

✅ **Verify:** The policy shows **Active** with all statements and no syntax warnings.

<img width="1915" height="753" alt="image" src="https://github.com/user-attachments/assets/84f5577c-f290-4b8d-a981-99698a0ac7a7" />

---

## 6. Create a Dynamic Group

Workloads (compute, OKE nodes) should authenticate with **instance principals**, not stored keys. Create the group now; attach policies in later phases.

1. Menu → **Identity & Security** → **Domains** → your domain → **Dynamic groups** → **Create dynamic group**.
2. Enter:
   - **Name:** `shopsphere-app-instances`
   - **Description:** `Compute instances in the app compartment`
3. Matching rule (replace the OCID with **`SHOPSPHERE_APP_COMPARTMENT_OCID`**):

```text
ALL {instance.compartment.id = 'ocid1.compartment.oc1..xxxx'}
```

4. Click **Create**.

Example policy for a later phase (when attached to `root`):

```text
Allow dynamic-group shopsphere-app-instances to read secret-bundles in compartment Shopsphere:shopsphere-security
```

✅ **Verify:** The dynamic group exists and the rule shows your app compartment OCID.

<img width="1912" height="755" alt="image" src="https://github.com/user-attachments/assets/b64db5f5-e26c-49a2-be4a-da561e47edcd" />

---

## 7. Enable and Enforce MFA

### 7.1 Enable MFA for your own user

1. Profile avatar → **My profile** → **Security**.
2. Under **Multi-factor authentication**, click **Enable** and choose an authenticator app (TOTP) or a FIDO2 / passkey device.
3. Scan the QR code and enter the verification code.
4. Save the **backup/recovery** option offline.
5. Sign out, sign in again and confirm the MFA prompt appears.

### 7.2 Enforce MFA for all users

1. Menu → **Identity & Security** → **Domains** → your domain → **Security** → **Sign-on policies**.
2. Edit the **Default Sign-On Policy** (or create a new one) and add a rule that requires MFA for **all** users, not only when risky.
3. Make sure administrators are **not** exempted.
4. Under **MFA settings**, enable at least **two** methods so a lost device does not lock you out.

> MFA protects the **OCI Console** sign-in. Avoid creating long-lived static API keys — when workloads need OCI access in later phases, use **Instance Principals** and **OKE Workload Identity** (Phase 4).

✅ **Verify:** Fresh sign-in forces a second factor; two methods are registered.

---

## 8. Create Tags

Create tags **before** any resources exist so everything can be tagged from day one.

### 8.1 Tag namespace

1. Menu → **Governance & Administration** → **Tag Namespaces**.
2. Select compartment `Shopsphere` → **Create namespace definition**.
3. **Name:** `shopsphere`, **Description:** `ShopSphere governance tags` → **Create**.

### 8.2 Tag keys

Open the `shopsphere` namespace → **Create tag key definition** for each:

| Key | Description | Settings |
|---|---|---|
| `environment` | dev, staging or production | Cost-tracking **on**; value type **A list of values**: `dev`, `staging`, `production` |
| `owner` | Responsible person or team | Cost-tracking **on** |
| `cost-center` | Cost allocation code | Cost-tracking **on** |

### 8.3 Tag defaults (optional but recommended)

1. Open the `Shopsphere` compartment details → **Tag defaults** → **Assign tag defaults**.
2. Choose `shopsphere.owner` (and `shopsphere.cost-center`) and set a default value, optionally marking it **User-provided** so it is required.

✅ **Verify:** The namespace shows three keys with cost-tracking enabled.

---

## 9. Create the Budget and Alerts

> A budget **alerts**. It never stops resources.

### 9.1 Budget

1. Menu → **Billing & Cost Management** → **Budgets** → **Create budget**.
2. Enter:
   - **Name:** `shopsphere-monthly`
   - **Description:** `Monthly spend alerts for ShopSphere`
   - **Budget scope:** **Compartment** → `Shopsphere`
   - **Reset period:** Monthly (day 1)
   - **Budget amount:** for example `50` (or your currency equivalent)
3. Click **Next**.

<img width="1913" height="754" alt="image" src="https://github.com/user-attachments/assets/3ac14dd7-8b75-455a-bc3a-c89521650edd" />

### 9.2 Alert rules

Create four rules, each with your email as recipient:

| Rule type | Threshold | Purpose |
|---|---|---|
| Actual spend | 50% | Early notice |
| Actual spend | 75% | Review resources |
| Actual spend | 90% | Act now |
| **Forecast** spend | 100% | Fires **before** you overspend |

Click **Create**.

### 9.3 Weekly manual routine

| Habit | When |
|---|---|
| Open **Cost Analysis**, group by tag `shopsphere.environment` | Weekly |
| Delete idle load balancers, boot volumes, reserved IPs | Weekly |
| Stop or terminate dev compute you are not using | Daily |
| Confirm alert recipient emails are valid | Monthly |

> ⚠️ Cost data can lag by hours up to a day, so a runaway resource can spend a lot before the first alert arrives.

✅ **Verify:** The budget lists four alert rules and the target shows `Shopsphere`.

<img width="1907" height="752" alt="image" src="https://github.com/user-attachments/assets/0be39ec6-e67e-4fe5-a881-871088d66af0" />

---

## 10. Security Baseline: Audit, Cloud Guard, Notifications

### 10.1 Audit (always on)

1. Menu → **Observability & Management** → **Audit**.
2. Pick compartment `Shopsphere`, set a recent time range and click **Search**.
3. Confirm you can see your own recent actions (for example the compartment creations).

Default retention is 365 days.

### 10.2 Cloud Guard

1. Menu → **Identity & Security** → **Cloud Guard** → **Enable Cloud Guard**.
2. Choose your **home region** as the reporting region.
3. Accept the policy creation prompt, then set the **root** compartment as the target so it covers `Shopsphere`.
4. Keep the Oracle-managed detector recipes enabled to start.

### 10.3 Notifications topic

1. Menu → **Developer Services** → **Application Integration** → **Notifications** → **Create topic**.
2. Compartment: `shopsphere-security`; **Name:** `shopsphere-alerts`.
3. Open the topic → **Create subscription** → protocol **Email** → your address.
4. Open the confirmation email and click **Confirm subscription**. Without this nothing is delivered.

### 10.4 Complete ShopSphere Phase-ID Execution Order (Phase 1 → Phase 13)

Follow these exact Phase IDs in ascending order so every OCI Console dependency exists before the next phase needs it:

| Order | Phase ID | File | What You Build |
|---|---|---|---|
| **1st** | **Phase 1** *(this guide)* | [Phase-1.md](./Phase-1.md) | Compartments, IAM Groups/Policies, Dynamic Group, MFA, Tags, Budget, Cloud Guard, `shopsphere-alerts` |
| **2nd** | **Phase 2** | [Phase-2.md](./Phase-2.md) | Simple Linux Bastion Server (`shopsphere-bastion-vm`) + PuTTY/Pageant access + `shopsphere-vcn`, `shopsphere-igw`, `shopsphere-bastion-subnet`, `shopsphere-bastion-nsg` |
| **3rd** | **Phase 3** | [Phase-3.md](./Phase-3.md) | Remaining Networking (`shopsphere-nat`, `shopsphere-sgw`, `shopsphere-private-rt`, empty `shopsphere-private-sl`, remaining 4 subnets & 4 NSGs) |
| **4th** | **Phase 4** | [Phase-4.md](./Phase-4.md) | Access Governance, Instance Principals, OKE Workload Identity & Events Alerts |
| **5th** | **Phase 5** | [Phase-5.md](./Phase-5.md) | Private OKE Kubernetes Cluster (`shopsphere-oke-cluster`) + System & App Node Pools |
| **6th** | **Phase 6** | [Phase-6.md](./Phase-6.md) | OCI Container Registry (OCIR) private repos & `ocir-secret` |
| **7th** | **Phase 7** | [Phase-7.md](./Phase-7.md) | Private MySQL HeatWave (`shopsphere-mysql`), Object Storage buckets & encrypted Block Volumes |
| **8th** | **Phase 8** | [Phase-8.md](./Phase-8.md) | Build & push ShopSphere microservices & frontend images + DB migrations |
| **9th** | **Phase 9** | [Phase-9.md](./Phase-9.md) | Deploy ShopSphere to OKE + OCI Native Ingress Controller (`shopsphere-lb`) |
| **10th** | **Phase 10** | [Phase-10.md](./Phase-10.md) | CI/CD (GitHub Actions) & GitOps (Argo CD) |
| **11th** | **Phase 11** | [Phase-11.md](./Phase-11.md) | Production Security Hardening (OCI Vault, ESO, OCI WAF, NetworkPolicies) |
| **12th** | **Phase 12** | [Phase-12.md](./Phase-12.md) | Monitoring, Logging & Alerting (OCI Logging/Alarms, Prometheus, Grafana) |
| **13th** | **Phase 13** | [Phase-13.md](./Phase-13.md) | High Availability, Backup/DR Drills, `k6` Load Testing & Complete Terraform |

### 10.5 Console checks

| # | Check | Done |
|---|---|---|
| 1 | Tenancy, user, region, namespace recorded | ☐ |
| 2 | `Shopsphere` and five child compartments are **Active** | ☐ |
| 3 | Five groups exist; you are in `shopsphere-admins` | ☐ |
| 4 | `shopsphere-core-policies` is **Active** | ☐ |
| 5 | Dynamic group `shopsphere-app-instances` exists | ☐ |
| 6 | MFA enforced, two methods registered, sign-in tested | ☐ |
| 7 | You can switch into all five child compartments in OCI Console with no authorization error | ☐ |
| 8 | Tag namespace with three cost-tracking keys | ☐ |
| 9 | Budget with four alert rules | ☐ |
| 10 | Audit shows events; Cloud Guard enabled | ☐ |
| 11 | Notification subscription **Confirmed** | ☐ |

✅ **Verify:** Audit shows your events, Cloud Guard is **Enabled**, and the subscription status is **Confirmed**.

---

## 11. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Cannot sign in after enabling MFA | MFA device mismatch or lost second factor | Use your backup MFA method or break-glass admin account in OCI Console |
| `404 NotAuthorizedOrNotFound` or "Not authorized" in Console | Missing policy, wrong compartment or region | Check policy statements and group membership in **Identity & Security → Domains → Groups** |
| Cannot create IAM, tag or budget resources | Not in home region | Switch the top-right region selector to your **home region** |
| Groups not recognised in a policy | Groups live in a non-default domain | Use `'Domain'/'group'` syntax |
| No budget emails | Wrong recipient or spam filter | Re-check recipients and spam folder |

---

## 12. Pitfalls and Hardening Checklist

### Pitfalls

1. **Wrong home region.** Cannot be changed. Verify before building anything.
2. **Daily use of the tenancy admin.** Keep it for emergencies only.
3. **Long-lived API keys on laptops.** Prefer session tokens; rotate API keys regularly if you keep them.
4. **Private keys or state in Git.** State can hold secrets in plain text.
5. **Over-broad policies.** Scope to compartments and resource families.
6. **Budget treated as a cap.** It only alerts.
7. **Untagged resources.** Cost reports become hard to read.
8. **Single MFA device with no backup.** Register a second method.
9. **Typos in names.** Keep variable names consistent (`SHOPSPHERE_COMPARTMENT_OCID`).

### Hardening checklist

- [ ] MFA enforced through a sign-on policy for every user (at least 2 methods registered)
- [ ] Break-glass tenancy admin credentials stored offline; daily work done in `shopsphere-admins`
- [ ] `shopsphere-core-policies` Active in `root` using exact `Shopsphere:<child>` paths
- [ ] Policies reviewed every quarter
- [ ] Cloud Guard active with `shopsphere-alerts` email subscription **Confirmed**
- [ ] Monthly budget active on `Shopsphere` with 4 alert rules (50%, 75%, 90%, Forecast 100%)
- [ ] Tag namespace (`shopsphere`) & cost-tracking keys created before launching Phase 2 resources

---

*End of Phase 1 (Manual). Next: **[Phase 2](./Phase-2.md)** – Simple Linux Bastion Server (`shopsphere-bastion-vm`) & PuTTY Access.*
