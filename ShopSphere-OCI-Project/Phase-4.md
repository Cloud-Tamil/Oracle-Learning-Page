# Phase 4 (Manual) – Access Governance, Workload Identity & Security Alerts

Verify end-to-end private administration through your **Linux Bastion Server (`shopsphere-bastion-vm`)**, give compute instances and OKE worker nodes keyless cloud identity (**Instance Principals** via Dynamic Groups), prepare per-pod **OKE Workload Identity** policies, and enable **OCI Audit + Events email alerts** so any network or compute security change notifies you immediately.

Everything is done **step by step by hand** in the OCI Console and your terminal (SSH / PuTTY / OCI Cloud Shell).

> **Builds on Phases 1, 2, and 3.**
> - **Compartments (Phase 1):** `Shopsphere` parent → `shopsphere-network` (VCN, NSGs, Bastion VM), `shopsphere-security` (Vault, `shopsphere-alerts`), `shopsphere-platform` (OKE, OCIR), `shopsphere-app` (app compute), `shopsphere-data` (MySQL HeatWave, buckets).
> - **Bastion Access (Phase 2):** **`shopsphere-bastion-vm`** in `shopsphere-bastion-subnet` (`10.0.5.0/24`, Public, locked strictly to `<YOUR_IPV4>/32` via `shopsphere-bastion-nsg`), accessed via **SSH (`ssh -A`) or PuTTY + Pageant** using **`shopsphere-key`** / **`shopsphere-key.pub`**.
> - **Private Networking (Phase 3):** `shopsphere-private-rt` (NAT Gateway `shopsphere-nat` + Service Gateway `shopsphere-sgw`), empty locked-down `shopsphere-private-sl`, and all 5 NSGs with `shopsphere-bastion-nsg` rules in place.
> - **Notifications (Phase 1, section 10.3):** `shopsphere-alerts` topic in `shopsphere-security` with **Active (Confirmed)** email subscription.

> **How to use this guide:** Follow Sections **1 → 13** in exact order, tick each ✅ **Verify** check before moving on, and record IPs/OCIDs in your git-ignored notes file (`~/shopsphere-oci/docs/phase4-notes.md`).

---

## Table of Contents

1. [Objective and Design](#1-objective-and-design)
2. [Pre-flight Checks](#2-pre-flight-checks)
3. [SSH Key Generation (Cloud Shell / FIPS-Safe RSA) & Optional OCI Bastion Commands](#3-ssh-key-generation-cloud-shell--fips-safe-rsa--optional-oci-bastion-commands)
4. [Create a Temporary Private Test Target](#4-create-a-temporary-private-test-target)
5. [Verify End-to-End Bastion Jump & Network Isolation](#5-verify-end-to-end-bastion-jump--network-isolation)
6. [Dynamic Groups and Least-Privilege Service Policies](#6-dynamic-groups-and-least-privilege-service-policies)
7. [Verify Instance Principals (Zero Static API Keys)](#7-verify-instance-principals-zero-static-api-keys)
8. [Workload Identity Templates for OKE Pods](#8-workload-identity-templates-for-oke-pods)
9. [Audit and Security Alerts (OCI Events → Email)](#9-audit-and-security-alerts-oci-events--email)
10. [Clean Up the Temporary Test Target](#10-clean-up-the-temporary-test-target)
11. [Validation Checklist](#11-validation-checklist)
12. [Troubleshooting](#12-troubleshooting)
13. [Pitfalls and Hardening Checklist](#13-pitfalls-and-hardening-checklist)

---

## 1. Objective and Design

### 1.1 Goal

| Requirement | How this phase meets it |
|---|---|
| Zero public exposure of private servers | Every app VM, OKE worker node, OKE API endpoint, and MySQL DB stays in a **private subnet** with **no public IP** |
| Single hardened entry point | All admin SSH hops go through **`shopsphere-bastion-vm`** (`shopsphere-bastion-nsg` locked to `<YOUR_IPV4>/32`) with **zero private keys stored on the Bastion** |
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

### 1.3 Execution Order at a Glance

| Step | Section | Where | Purpose |
|---|---|---|---|
| **1st** | Section 2 | OCI Console + Laptop | Verify Phases 1–3 prerequisites and collect 3 OCIDs |
| **2nd** | Section 3 | Cloud Shell / Laptop *(optional)* | Generate FIPS-safe RSA 4096 key or run optional OCI Bastion commands |
| **3rd** | Section 4 | OCI Console | Create temporary `shopsphere-test-nsg` + private `shopsphere-private-test` VM |
| **4th** | Section 5 | Laptop → Bastion → Private VM | Prove SSH Agent Forwarding jump, NAT egress, and private isolation |
| **5th** | Section 6 | OCI Console (IAM) | Create Dynamic Group `shopsphere-oke-nodes` + policy `shopsphere-service-access` |
| **6th** | Section 7 | Inside `shopsphere-private-test` | Prove Instance Principal works with zero `~/.oci/config` |
| **7th** | Section 8 | Laptop | Save OKE Workload Identity policy templates for Phases 7, 9, and 11 |
| **8th** | Section 9 | OCI Console (Audit + Events) | Create `shopsphere-security-changes` Events rule in `Shopsphere` |
| **9th** | Section 10 | OCI Console | Delete test VM + NSG and verify your real-time email alert arrives |

### 1.4 Important OCI Rules Verified in This Phase

| Common Mistake | Correct OCI Rule Used Here |
|---|---|
| Using `compartment shopsphere-platform` in a root-level IAM policy | Root-level policies **must** use **`Shopsphere:shopsphere-platform`** (OCI rejects child names without `Shopsphere:`) |
| Creating an OCI Events rule in `shopsphere-security` | An Events rule only sees events in **its own compartment and children**. Create it in **`Shopsphere`** (parent) and target `shopsphere-alerts` in `shopsphere-security` |
| Using Dynamic Groups for Kubernetes pods | **Dynamic Groups** apply to **compute VMs / OKE worker nodes** (`instance.compartment.id`). Individual pods use **OKE Workload Identity** (`request.principal.type = 'workload'`) |
| Running `ssh-keygen -t ed25519` in OCI Cloud Shell | Cloud Shell enforces **FIPS mode**, which blocks Ed25519 — always use **RSA 4096-bit** (`-t rsa -b 4096`) |
| Installing `python39-oci-cli` on Oracle Linux 9 | On Oracle Linux 9, the correct package name is **`python3-oci-cli`** |
| Copying `shopsphere-key` onto `shopsphere-bastion-vm` | Never store private keys on the Bastion — use **SSH Agent Forwarding** (`ssh -A` or PuTTY **Pageant + Allow agent forwarding**) |

---

## 2. Pre-flight Checks

Complete these checks before starting:

### 2.1 Verify Prerequisites

| # | Check | Exact OCI Console Path / Command |
|---|---|---|
| 1 | You are in `shopsphere-admins` | Menu (☰) → **Identity & Security → Domains** → your domain → **Groups → `shopsphere-admins`** |
| 2 | `shopsphere-bastion-vm` is **Running** | Menu (☰) → **Compute → Instances** (compartment **`shopsphere-network`**) → confirm Public IP and NSG **`shopsphere-bastion-nsg`** |
| 3 | Agent forwarding works on `shopsphere-bastion-vm` | SSH/PuTTY into `shopsphere-bastion-vm` and run `ssh-add -l` → must list your key |
| 4 | Phase 3 private networking is ready | Menu (☰) → **Networking → `shopsphere-vcn`** (`shopsphere-network`) → **`shopsphere-private-rt`** has routes to `shopsphere-nat` (`0.0.0.0/0`) and `shopsphere-sgw` (All Oracle Services); **`shopsphere-private-sl`** has `0` rules |
| 5 | `shopsphere-key.pub` is ready on your laptop | Single line starting with `ssh-rsa AAAAB3...` (created in Phase 2, section 3.1) |
| 6 | `shopsphere-alerts` email subscription is **Active** | Menu (☰) → **Developer Services → Notifications** (compartment **`shopsphere-security`**) → **`shopsphere-alerts`** → Subscription Status = **Active** |

### 2.2 Copy Required OCIDs Into Your Notes File

Copy these 4 values from your Phase 1 & Phase 2 notes (or OCI Console → **Identity & Security → Compartments**) into `~/shopsphere-oci/docs/phase4-notes.md` so you can paste them quickly in Sections 4–7:

| Placeholder | Where to Copy It |
|---|---|
| `<TENANCY_OCID>` | Profile icon (top-right) → **Tenancy** → **OCID → Copy** |
| `<SHOPSPHERE_APP_COMPARTMENT_OCID>` | **Identity & Security → Compartments → `Shopsphere` → `shopsphere-app`** → **OCID → Copy** |
| `<SHOPSPHERE_PLATFORM_COMPARTMENT_OCID>` | **Identity & Security → Compartments → `Shopsphere` → `shopsphere-platform`** → **OCID → Copy** |
| `<BASTION_PUBLIC_IP>` | **Compute → Instances** (`shopsphere-network`) → **`shopsphere-bastion-vm`** → **Public IP address** |

✅ **Verify:** All 6 pre-flight checks pass and all 4 placeholders are saved in `phase4-notes.md`.

---

## 3. SSH Key Generation (Cloud Shell / FIPS-Safe RSA) & Optional OCI Bastion Commands

> **Which path do you need?**
> - **Standard ShopSphere path (Phase 2 `shopsphere-bastion-vm`):** If you already have `shopsphere-key` and `shopsphere-key.pub` working from Phase 2, **skip directly to Section 4**.
> - **Cloud Shell / Optional OCI Managed Bastion path:** Follow **Steps 3.1–3.4** below if you want to generate a FIPS-safe RSA 4096 key in **OCI Cloud Shell**, convert a Windows PuTTY `.ppk` key to OpenSSH format, or connect through the optional **OCI Managed Bastion Service (`shopspherebastion`)** from Phase 3, section 12.

### 3.1 Generate a FIPS-Safe RSA 4096 Key Pair (OCI Cloud Shell / Linux / macOS)

OCI Cloud Shell runs in **FIPS mode**, which blocks `ed25519` keys. Always generate an **RSA 4096-bit** key pair:

1. Open **OCI Cloud Shell** (terminal icon **`>_`** in the top-right bar of the OCI Console) — or open your local Linux/macOS terminal.
2. Run these commands in order:

```bash
# 1. Ensure ~/.ssh directory exists with strict permissions
mkdir -p ~/.ssh && chmod 700 ~/.ssh

# 2. Generate an RSA 4096-bit key pair (FIPS-safe)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/shopsphere_bastion -C "shopsphere-bastion-access"

# 3. Lock down private key permissions (required by OpenSSH & Oracle OCI docs)
chmod 400 ~/.ssh/shopsphere_bastion

# 4. Print the single-line public key to paste in OCI Console
cat ~/.ssh/shopsphere_bastion.pub
```

3. **Passphrase prompt:** Enter a strong passphrase for production use (or press **Enter** twice only if you want a quick temporary lab key).
4. Copy the single `ssh-rsa AAAAB3...` line printed by `cat ~/.ssh/shopsphere_bastion.pub`.

| File Created | Permission | Purpose |
|---|---|---|
| `~/.ssh/shopsphere_bastion` | `400` (`-r--------`) | **Private key** — stays only on your laptop / Cloud Shell; **never** upload or share |
| `~/.ssh/shopsphere_bastion.pub` | `644` (`-rw-r--r--`) | **Public key** — paste this single line when creating a Compute VM or OCI Bastion session |

### 3.2 Convert a Windows PuTTY `.ppk` Key to OpenSSH Format *(Optional)*

If you created a `.ppk` key in Windows PuTTYgen and need an OpenSSH private key for `ssh` CLI or OCI Bastion commands:

1. Open **PuTTYgen** → click **Load** → select your `.ppk` file (enter passphrase if prompted).
2. In the top menu, click **Conversions → Export OpenSSH key**.
3. Save as `shopsphere_bastion` (no extension) inside `~/.ssh/`.
4. Set strict permissions (`chmod 400 ~/.ssh/shopsphere_bastion` in WSL/Git Bash/Linux/macOS).

### 3.3 Connect Using Optional OCI Managed Bastion Service *(Optional)*

Use these steps **only if** you created the optional **OCI Managed Bastion (`shopspherebastion`)** in Phase 3, section 12.

> **Important NSG difference for OCI Managed Bastion:** The managed OCI Bastion service does **not** use `shopsphere-bastion-nsg` — its traffic comes from the Bastion subnet CIDR (**`10.0.5.0/24`**). If you use OCI Managed Bastion to reach `shopsphere-private-test`, also allow Ingress CIDR **`10.0.5.0/24`** TCP **`22`** in Section 4.1.

#### Method 1 — SSH Port Forwarding Session *(Recommended — Does Not Require Instance Plugin)*

Works for every private VM, OKE node, and MySQL endpoint without requiring the Oracle Cloud Agent Bastion plugin.

1. **Create the session in OCI Console:**
   - Menu (☰) → **Identity & Security → Bastion** (compartment **`shopsphere-network`**) → **`shopspherebastion`** → **Create session**.
   - **Session type:** **SSH port forwarding session**
   - **Session name:** `shopsphere-test-pf`
   - **Connect to target host by using:** **IP address** → enter `<TEST_PRIVATE_IP>` | **Port:** `22`
   - **Add SSH key:** **Paste SSH key** → paste `~/.ssh/shopsphere_bastion.pub` → click **Create session**.
   - Wait ~15 seconds until **State = Active**, then copy the **Session OCID** (`<SESSION_OCID>`).
2. **Terminal 1 — Open the SSH tunnel** *(replace `<region>` with your region, e.g. `ap-mumbai-1` or `ap-osaka-1`)*:

```bash
ssh -i ~/.ssh/shopsphere_bastion \
  -o ServerAliveInterval=60 \
  -N -L 2222:<TARGET_PRIVATE_IP>:22 \
  -p 22 <SESSION_OCID>@host.bastion.<region>.oci.oraclecloud.com
```

   - `-N`: Port-forwarding only (no remote shell).
   - `-L 2222:<TARGET_PRIVATE_IP>:22`: Forwards local port `2222` to port `22` on your private target VM.
   - `-o ServerAliveInterval=60`: Keeps the tunnel alive while idle.
   - **Normal behavior:** Terminal 1 appears to pause with no prompt — **leave it open**.

3. **Terminal 2 — SSH into the private VM through the local tunnel:**

```bash
# Use the private key whose public key was pasted onto the target VM
# (shopsphere-key from Phase 2, or shopsphere_bastion if you pasted that key on the VM)
ssh -i ~/.ssh/shopsphere-key -p 2222 opc@127.0.0.1
```

*(If your target VM runs Ubuntu instead of Oracle Linux, replace `opc` with `ubuntu`.)*

#### Method 2 — Managed SSH Session *(Only If Oracle Cloud Agent Bastion Plugin Is `Running`)*

1. On the target Compute VM's details page, open the **Oracle Cloud Agent** tab → enable **Bastion** → wait **5–10 minutes** until Plugin Status = **Running**.
2. In **`shopspherebastion` → Create session**, choose **Managed SSH session**, select the target instance, username `opc`, paste `~/.ssh/shopsphere_bastion.pub`, and click **Create session**.
3. Run:

```bash
ssh -i ~/.ssh/shopsphere_bastion \
  -o ServerAliveInterval=60 \
  -o ProxyCommand="ssh -i ~/.ssh/shopsphere_bastion -W %h:%p -p 22 <SESSION_OCID>@host.bastion.<region>.oci.oraclecloud.com" \
  -p 22 opc@<TARGET_PRIVATE_IP>
```

### 3.4 Debugging, Keepalive & OpenSSH 8.8+ RSA Compatibility Fix

1. **Debug a failing OCI Bastion tunnel** *(use a single `-v` for clean readable output)*:

```bash
ssh -v -i ~/.ssh/shopsphere_bastion \
  -o ServerAliveInterval=60 \
  -N -L 2222:<TARGET_PRIVATE_IP>:22 \
  -p 22 <SESSION_OCID>@host.bastion.<region>.oci.oraclecloud.com
```

2. **Fix `no matching host key type` or RSA key rejection on OpenSSH 8.8+ (Linux, macOS, Windows 11):**
   Add this block to `~/.ssh/config` — scoped **strictly** to OCI Bastion hosts (never globally under `Host *`):

```sshconfig
Host host.bastion.*.oci.oraclecloud.com
  HostKeyAlgorithms +ssh-rsa
  PubkeyAcceptedAlgorithms +ssh-rsa
  ServerAliveInterval 60
  ServerAliveCountMax 3
```

3. Lock down `~/.ssh/config` permissions:

```bash
chmod 600 ~/.ssh/config
```

> **Older OpenSSH (< 8.5)?** If SSH reports `Bad configuration option: pubkeyacceptedalgorithms`, replace `PubkeyAcceptedAlgorithms +ssh-rsa` with `PubkeyAcceptedKeyTypes +ssh-rsa`.

✅ **Verify:** Your private key has strict permissions (`chmod 400` or `chmod 600`), and its single-line `.pub` public key is ready to paste.

---

## 4. Create a Temporary Private Test Target

Create one small **private-only** test VM (`shopsphere-private-test`) to prove:
1. Bastion SSH jump works with **zero private keys** on `shopsphere-bastion-vm`.
2. Private **NAT Gateway** + **Service Gateway** egress routing works.
3. **Instance Principal** authentication works with **zero static API keys**.

You delete both `shopsphere-private-test` and `shopsphere-test-nsg` cleanly in **Section 10**.

### 4.1 Create Temporary NSG (`shopsphere-test-nsg`)

Because Phase 3 intentionally left `shopsphere-private-sl` empty (0 rules), this NSG controls 100% of the test VM's network access.

1. Menu (☰) → **Networking → Virtual cloud networks** → set compartment to **`shopsphere-network`** → click **`shopsphere-vcn`**.
2. Left menu → **Network security groups → Create network security group**.
3. Enter:
   - **Name:** `shopsphere-test-nsg`
   - **Compartment:** `shopsphere-network`
   - **Tags:** `shopsphere.environment = dev`, `shopsphere.owner`, `shopsphere.cost-center`
   - Click **Next**.
4. Add **1 Ingress rule** and **2 Egress rules** (leave **Stateless** unchecked and **Source port range** blank on every row):

| Direction | Source / Dest Type | Source / Destination | Protocol | Dest Port | Why It Is Needed |
|---|---|---|---|---|---|
| **Ingress** | **Network security group** | **`shopsphere-bastion-nsg`** | TCP | **`22`** | Allows SSH jump **only** from `shopsphere-bastion-vm` |
| **Egress** | **Service** | `All <region> Services In Oracle Services Network` | TCP | **`443`** | OCI APIs (Instance Principal) and Oracle Linux `dnf` via **Service Gateway** |
| **Egress** | **CIDR** | `0.0.0.0/0` | TCP | **`443`** | Outbound HTTPS smoke test via **NAT Gateway** (`curl https://ifconfig.me`) |

   *(Optional: If you also want to test the optional OCI Managed Bastion from Section 3.3, add one extra **Ingress** rule: Type = **CIDR**, Source = **`10.0.5.0/24`**, Protocol = **TCP**, Dest Port = **`22`**.)*

5. Click **Create**.

### 4.2 Launch the Private Test VM (`shopsphere-private-test`)

1. Menu (☰) → **Compute → Instances** → set compartment dropdown (left sidebar) to **`shopsphere-app`** → click **Create instance**.
2. Fill in each section in exact Console order:

| Console Section | Field | Exact Value |
|---|---|---|
| **Basic** | **Name** | `shopsphere-private-test` |
| **Basic** | **Create in compartment** | **`shopsphere-app`** |
| **Image and shape** | **Image** | **Oracle Linux 9** (latest) |
| **Image and shape** | **Shape** | `VM.Standard.A1.Flex` (`1` OCPU, `6` GB RAM — Always Free) or `VM.Standard.E2.1.Micro` |
| **Networking** | **VCN** | Click **(Change compartment) → `shopsphere-network`** → select **`shopsphere-vcn`** |
| **Networking** | **Subnet** | *(In `shopsphere-network`)* → select **`shopsphere-oke-worker-subnet`** (`10.0.2.0/24`, **Private**) |
| **Networking** | **Public IPv4 address** | **Do not assign a public IPv4 address** *(greyed out on private subnet)* |
| **Networking** | **Network security groups** | ✅ Check **Use network security groups to control traffic** → *(in `shopsphere-network`)* → **`shopsphere-test-nsg`** |
| **Add SSH keys** | **SSH key option** | **Paste public keys** → paste the exact single line from **`shopsphere-key.pub`** (Phase 2, section 3.1) |
| **Tags** *(Show advanced options)* | **Defined tags** | `shopsphere.environment = dev`, `shopsphere.owner`, `shopsphere.cost-center` |

3. Click **Create** and wait **1–2 minutes** until **State = Running**.
4. Under **Instance access**, copy the **Private IP address** (e.g. `10.0.2.15`) and save it as **`<TEST_PRIVATE_IP>`** in `phase4-notes.md`.

✅ **Verify:** `shopsphere-private-test` is **Running**, **Public IP address** is blank (`—`), **Private IP address** is inside `10.0.2.0/24`, and **Primary VNIC** shows **`shopsphere-test-nsg`** attached.

---

## 5. Verify End-to-End Bastion Jump & Network Isolation

### 5.1 Jump From `shopsphere-bastion-vm` Into `shopsphere-private-test`

1. **Connect to `shopsphere-bastion-vm` from your laptop with Agent Forwarding enabled:**
   - **Linux / macOS / Windows OpenSSH:**
     ```bash
     ssh-add ~/.ssh/shopsphere-key
     ssh -A -i ~/.ssh/shopsphere-key opc@<BASTION_PUBLIC_IP>
     ```
   - **Windows PuTTY:** Confirm **Pageant** is running in your system tray with `shopsphere-key.ppk` loaded, open your saved `shopsphere-bastion` session (**Connection → SSH → Auth → Allow agent forwarding** checked), and click **Open**.

2. **Inside `shopsphere-bastion-vm`, verify your forwarded key and test TCP port `22` to the private VM:**

```bash
# Must list your laptop's SSH key (proves Agent Forwarding is active)
ssh-add -l

# Must print "Connected to <TEST_PRIVATE_IP>" or "succeeded!"
nc -zv -w 5 <TEST_PRIVATE_IP> 22
```

3. **Jump into `shopsphere-private-test`** *(uses your laptop's forwarded agent — zero private keys stored on Bastion)*:

```bash
ssh opc@<TEST_PRIVATE_IP>
```

Type `yes` when prompted to trust the private host fingerprint. Your prompt changes to `[opc@shopsphere-private-test ~]$`.

### 5.2 Verify Private-Only IP & NAT Gateway Outbound Egress

Run these 3 commands **inside `shopsphere-private-test`**:

```bash
hostname
ip -4 addr show | grep inet
curl -4 -s -m 5 https://ifconfig.me ; echo
```

Confirm all 3 expected outputs:
- `hostname` prints **`shopsphere-private-test`**.
- `ip -4 addr show | grep inet` shows **only** `127.0.0.1` and `10.0.2.x` (**no public IP**).
- `curl -4 -s -m 5 https://ifconfig.me` prints your **NAT Gateway (`shopsphere-nat`) public IP** — proving outbound internet access works while inbound access stays completely blocked.

### 5.3 Run Negative Security Checks (Prove Isolation)

| # | Negative Test | Where to Run | Exact Command | Expected Result |
|---|---|---|---|---|
| 1 | Direct SSH from internet to private VM | **Your Laptop** (new terminal) | `ssh -o ConnectTimeout=5 opc@<TEST_PRIVATE_IP>` | **Connection timed out** (private IP unreachable from internet) |
| 2 | Zero private keys stored on Bastion | **`shopsphere-bastion-vm`** | `ls -la ~/.ssh/` | Only `authorized_keys`, `known_hosts`, `config` — **zero `shopsphere-key` or `.ppk` files** |

✅ **Verify:** Bastion jump succeeded with zero keys on `shopsphere-bastion-vm`, `shopsphere-private-test` egressed via `shopsphere-nat`, and direct laptop SSH timed out.

---

## 6. Dynamic Groups and Least-Privilege Service Policies

**Dynamic Groups** give OCI compute instances and OKE worker nodes automatic keyless identity. Phase 1 already created `shopsphere-app-instances` (for `shopsphere-app`). Now create **`shopsphere-oke-nodes`** and attach least-privilege IAM policies.

### 6.1 Create Dynamic Group `shopsphere-oke-nodes`

1. Menu (☰) → **Identity & Security → Domains** → click your Identity Domain (usually **`Default`**).
2. Left menu → **Dynamic groups → Create dynamic group**.
3. Enter:
   - **Name:** `shopsphere-oke-nodes`
   - **Description:** `OKE worker nodes and app instances across platform and app compartments`
   - **Matching rules** → paste this exact rule (replace both OCIDs from Section 2.2):

```text
ANY {
  instance.compartment.id = '<SHOPSPHERE_APP_COMPARTMENT_OCID>',
  instance.compartment.id = '<SHOPSPHERE_PLATFORM_COMPARTMENT_OCID>'
}
```

4. Click **Create**.

> Including both `shopsphere-app` and `shopsphere-platform` lets you verify Instance Principals right now on `shopsphere-private-test` (`shopsphere-app`) and automatically covers your OKE worker nodes in Phase 5 (`shopsphere-platform`).

### 6.2 Create Service Access Policy (`shopsphere-service-access`)

1. Menu (☰) → **Identity & Security → Policies**.
2. Set the compartment filter (left sidebar) to **`root`** (your tenancy root).
3. Click **Create policy**:
   - **Name:** `shopsphere-service-access`
   - **Description:** `Least-privilege OCI API permissions for ShopSphere dynamic groups`
   - **Compartment:** **`root`**
4. Toggle **Show manual editor** ON and paste these exact 3 statements:

```text
Allow dynamic-group shopsphere-oke-nodes to read repos in compartment Shopsphere:shopsphere-platform
Allow dynamic-group shopsphere-oke-nodes to use log-content in compartment Shopsphere:shopsphere-security
Allow dynamic-group shopsphere-app-instances to read secret-bundles in compartment Shopsphere:shopsphere-security
```

5. Click **Create** and wait **30–60 seconds** for IAM propagation.

> **Using a non-default Identity Domain?** Prefix both dynamic groups as `'YourDomain'/'shopsphere-oke-nodes'` and `'YourDomain'/'shopsphere-app-instances'`.
>
> **Why `Shopsphere:<child>` is required:** Because this policy is attached to **`root`**, OCI requires the full `Shopsphere:<child>` compartment path. Never grant `manage` permissions to compute dynamic groups.

✅ **Verify:** `shopsphere-oke-nodes` lists both compartment OCIDs, and `shopsphere-service-access` is **Active** in `root` with zero syntax errors.

---

## 7. Verify Instance Principals (Zero Static API Keys)

**Instance Principals** let a compute VM call OCI APIs using short-lived X.509 certificates automatically rotated by OCI's metadata service (`169.254.169.254`) — **zero `~/.oci/config` files and zero API keys on disk**.

### 7.1 Run Positive & Negative Instance Principal Tests

Run these 4 steps inside your open SSH session on **`shopsphere-private-test`**:

1. **Install OCI CLI for Oracle Linux 9** *(downloads privately through `shopsphere-sgw`)*:

```bash
sudo dnf install -y python3-oci-cli
```

2. **Confirm zero static OCI credentials exist on the VM:**

```bash
ls -la ~/.oci 2>&1 || true
```

   Expected output: `ls: cannot access '/home/opc/.oci': No such file or directory`.

3. **Run the POSITIVE test** *(must SUCCEED — permitted by `shopsphere-service-access`)*:

```bash
oci artifacts container repository list \
  --compartment-id "<SHOPSPHERE_PLATFORM_COMPARTMENT_OCID>" \
  --auth instance_principal
```

   Expected output: Clean JSON (`{"data": {"items": []}}` before Phase 6 creates OCIR repositories) — proving keyless OCI authentication works!

4. **Run the NEGATIVE test** *(must FAIL — proves least privilege)*:

```bash
oci iam compartment list \
  --compartment-id "<TENANCY_OCID>" \
  --auth instance_principal
```

   Expected output: **`ServiceError: ... "status": 404, "code": "NotAuthorizedOrNotFound"`** — proving the VM cannot access any OCI resource outside the exact permissions granted.

✅ **Verify:** Positive Instance Principal call succeeded with zero `~/.oci/config`, and negative call returned `404 NotAuthorizedOrNotFound`.

---

## 8. Workload Identity Templates for OKE Pods

**OKE Workload Identity** scopes an IAM policy to a single **Cluster OCID + Kubernetes Namespace + ServiceAccount** — instead of granting worker-node-wide permissions that every pod on that node would inherit.

### 8.1 Requirements

| Requirement | Detail |
|---|---|
| OKE Cluster Type | **Enhanced** cluster (created in Phase 5) |
| Identity Triple | `request.principal.cluster_id` + `request.principal.namespace` + `request.principal.service_account` |
| Dynamic Group Needed? | **No** — Workload Identity uses `Allow any-user ... where all { request.principal.type = 'workload', ... }` |

### 8.2 Save Ready-to-Use Policy Templates on Your Laptop

Because `shopsphere-oke-cluster` (and its `<CLUSTER_OCID>`) is created in Phase 5, save these exact templates on your laptop now so you can paste them into OCI Policies in **Phases 7, 9, and 11**:

```bash
mkdir -p ~/shopsphere-oci/docs

cat << 'EOF' > ~/shopsphere-oci/docs/workload-identity-template.txt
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
EOF
```

### 8.3 Identity Decision Matrix (Reference Across Phases 5–13)

| Who / What Needs OCI Access | Correct Mechanism |
|---|---|
| Human administrator (OCI Console) | Individual IAM user in `shopsphere-admins` + **MFA** |
| Admin SSH to private VMs / OKE / MySQL | **SSH / PuTTY + Agent Forwarding** through `shopsphere-bastion-vm` |
| Compute VM or OKE **worker node** | **Instance Principal** + Dynamic Group (`shopsphere-oke-nodes`) |
| Individual **Kubernetes pod** | **OKE Workload Identity** (`request.principal.type = 'workload'`) |
| GitHub Actions CI | Scoped `shopsphere-ci` token or **OIDC Federation** (Phase 10) |

✅ **Verify:** `~/shopsphere-oci/docs/workload-identity-template.txt` is saved with exact `Shopsphere:<child>` compartment paths.

---

## 9. Audit and Security Alerts (OCI Events → Email)

### 9.1 Inspect OCI Audit Logs

1. Menu (☰) → **Observability & Management → Audit**.
2. Set **Compartment** to **`shopsphere-app`** (or **`shopsphere-network`**), set time range to **Past 1 hour**, and click **Search**.
3. Confirm you see your recent **`LaunchInstance`** and **`CreateNetworkSecurityGroup`** entries with **principal (user OCID)**, **source IP**, and **timestamp**.

### 9.2 Create Security Change Alert Rule (`shopsphere-security-changes`)

> **Critical OCI Compartment Rule:** An OCI Events rule only sees events inside **its own compartment and child compartments**. You **must** create this rule in **`Shopsphere`** (parent compartment) so it monitors **all 5 child compartments** (`network`, `security`, `platform`, `app`, `data`), and send alerts to **`shopsphere-alerts`** in `shopsphere-security`. **Do NOT create the rule inside `shopsphere-security`** or it will silently miss network and compute events!

1. Menu (☰) → **Observability & Management → Events Service → Rules**.
2. Set the compartment dropdown (left sidebar) to **`Shopsphere`** → click **Create rule**.
3. Enter:
   - **Display name:** `shopsphere-security-changes`
   - **Description:** `Email alert on NSG, Security List, or Compute instance changes in ShopSphere`
4. Under **Rule Conditions**, add 2 conditions:
   - **Condition 1:**
     - **Condition:** `Event Type`
     - **Service Name:** `Networking`
     - **Event Type:** select **`Network Security Group - Update`** and **`Security List - Update`**
   - Click **+ Another Condition** → **Condition 2:**
     - **Condition:** `Event Type`
     - **Service Name:** `Compute`
     - **Event Type:** select **`Instance - Launch End`** and **`Instance - Terminate End`**
5. Under **Actions**:
   - **Action Type:** `Notifications`
   - **Notification Compartment:** `shopsphere-security`
   - **Topic:** `shopsphere-alerts`
6. Click **Create rule** and confirm **State = Active**.

### 9.3 Trigger a Real Alert Immediately

Move directly to **Section 10** and terminate `shopsphere-private-test` — within **1–2 minutes**, an **`Instance - Terminate End`** email alert must arrive in your inbox from `shopsphere-alerts`.

✅ **Verify:** `shopsphere-security-changes` is **Active** inside compartment **`Shopsphere`**.

---

## 10. Clean Up the Temporary Test Target

Remove the temporary test resources now to avoid idle compute costs and keep your VCN clean before Phase 5 (OKE):

1. **Exit your SSH session** on `shopsphere-private-test`:
   ```bash
   exit
   ```
2. **Terminate `shopsphere-private-test`:**
   - Menu (☰) → **Compute → Instances** (compartment **`shopsphere-app`**) → click **`shopsphere-private-test`**.
   - Click **More actions → Terminate** → ✅ check **Permanently delete the attached boot volume** → click **Terminate instance**.
3. **Confirm your OCI Events email alert:** Check your inbox within **1–2 minutes** for the **`Instance - Terminate End`** notification from `shopsphere-alerts`.
4. **Delete temporary NSG `shopsphere-test-nsg`:**
   - Wait until `shopsphere-private-test` shows **State = Terminated** *(OCI blocks NSG deletion while a terminating VNIC is still attached)*.
   - Menu (☰) → **Networking → Virtual cloud networks → `shopsphere-vcn`** (compartment **`shopsphere-network`**) → **Network security groups** → click the **`⋮`** menu on **`shopsphere-test-nsg`** → **Delete**.

| Status | Resources |
|---|---|
| **Deleted (temporary)** | `shopsphere-private-test`, its boot volume, `shopsphere-test-nsg` |
| **Kept permanently** | `shopsphere-bastion-vm`, `shopsphere-bastion-nsg`, `shopsphere-oke-nodes`, `shopsphere-app-instances`, `shopsphere-service-access`, `shopsphere-security-changes` |

✅ **Verify:** `shopsphere-private-test`, its boot volume, and `shopsphere-test-nsg` are deleted, and your real-time alert email arrived.

---

## 11. Validation Checklist

| # | Check | Done |
|---|---|---|
| 1 | `shopsphere-private-test` launched in `shopsphere-oke-worker-subnet` with **no public IP** and `shopsphere-test-nsg` | ☐ |
| 2 | SSH jump from `shopsphere-bastion-vm` → `shopsphere-private-test` succeeded with **zero private keys** on Bastion | ☐ |
| 3 | Outbound `curl -4 https://ifconfig.me` from `shopsphere-private-test` returned `shopsphere-nat` public IP | ☐ |
| 4 | Direct laptop SSH to `<TEST_PRIVATE_IP>` timed out (strict private isolation proven) | ☐ |
| 5 | Dynamic group `shopsphere-oke-nodes` matches both `shopsphere-app` and `shopsphere-platform` OCIDs | ☐ |
| 6 | Policy `shopsphere-service-access` is **Active** in `root` using `Shopsphere:<child>` paths | ☐ |
| 7 | Instance Principal positive test succeeded with zero `~/.oci/config`; negative test returned `404 NotAuthorizedOrNotFound` | ☐ |
| 8 | Workload Identity templates (`product-sa`, `eso-vault-sa`) saved to `~/shopsphere-oci/docs/workload-identity-template.txt` | ☐ |
| 9 | OCI Events rule `shopsphere-security-changes` created in **`Shopsphere`** and delivered email via `shopsphere-alerts` | ☐ |
| 10 | Temporary `shopsphere-private-test`, boot volume, and `shopsphere-test-nsg` deleted | ☐ |

---

## 12. Troubleshooting

| Symptom | Likely Cause | Exact Fix |
|---|---|---|
| `ssh-keygen -t ed25519` fails in OCI Cloud Shell | Cloud Shell runs in **FIPS mode**, which blocks Ed25519 | Use RSA 4096-bit: `ssh-keygen -t rsa -b 4096 -f ~/.ssh/shopsphere_bastion` and `chmod 400 ~/.ssh/shopsphere_bastion` (Section 3.1) |
| OCI Managed Bastion SSH fails with `no matching host key type` or rejects RSA key | Modern OpenSSH (8.8+) disables `ssh-rsa` by default | Add the scoped `Host host.bastion.*.oci.oraclecloud.com` block (`HostKeyAlgorithms +ssh-rsa` & `PubkeyAcceptedAlgorithms +ssh-rsa`) to `~/.ssh/config` and run `chmod 600 ~/.ssh/config` (Section 3.4) |
| OCI Managed Bastion Port Forwarding connects on Terminal 1, but Terminal 2 times out | Target NSG only allows `shopsphere-bastion-nsg` and not the Bastion subnet CIDR | Add an Ingress rule on the target NSG for CIDR **`10.0.5.0/24`** TCP **`22`** (Section 4.1) |
| Jump from `shopsphere-bastion-vm` to `shopsphere-private-test` times out | Missing Ingress rule on `shopsphere-test-nsg` (`shopsphere-bastion-nsg` TCP `22`) or missing Egress `10.0.0.0/16` TCP `22` on `shopsphere-bastion-nsg` | Verify both NSG rules and confirm `shopsphere-test-nsg` is attached to `shopsphere-private-test`'s Primary VNIC |
| Jump prints `Permission denied (publickey)` | Agent forwarding not active, or wrong public key pasted on `shopsphere-private-test` | Run `ssh-add -l` inside `shopsphere-bastion-vm` (must list key); verify `shopsphere-key.pub` was pasted during VM creation |
| `curl -4 https://ifconfig.me` times out on private VM | Missing `0.0.0.0/0` TCP `443` Egress rule on `shopsphere-test-nsg` or missing NAT route in `shopsphere-private-rt` | Verify `shopsphere-test-nsg` Egress rules and `shopsphere-private-rt` (`0.0.0.0/0 → shopsphere-nat`) |
| `sudo dnf install -y python3-oci-cli` fails | Missing Service Gateway route in `shopsphere-private-rt` or missing Service Gateway Egress TCP `443` on `shopsphere-test-nsg` | Verify `All <region> Services In Oracle Services Network` route → `shopsphere-sgw` and NSG Egress rule |
| `404 NotAuthorizedOrNotFound` on **positive** Instance Principal test | Compartment OCID typo in `shopsphere-oke-nodes`, missing `Shopsphere:` prefix in policy, non-default domain prefix missing, or IAM propagation delay | Verify exact compartment OCIDs in `shopsphere-oke-nodes`, verify `Shopsphere:shopsphere-platform` in `shopsphere-service-access`, and wait 60 seconds |
| Events alert email never arrives | Rule created in sibling compartment `shopsphere-security`, or `shopsphere-alerts` email subscription still `Pending` | Create the Events rule in **`Shopsphere`** (parent) and confirm your email subscription in `shopsphere-alerts` |
| Cannot delete `shopsphere-test-nsg` | `shopsphere-private-test` is still in `Terminating` state | Wait 1–2 minutes until instance state is **Terminated**, then delete `shopsphere-test-nsg` |

---

## 13. Pitfalls and Hardening Checklist

### Pitfalls

1. **Missing `Shopsphere:` prefix in root IAM policies.** OCI rejects `in compartment shopsphere-platform` on a `root` policy — always write `in compartment Shopsphere:shopsphere-platform`.
2. **Putting the Events rule in `shopsphere-security`.** Sibling compartments never see `shopsphere-network` or `shopsphere-app` events — always create project-wide Events rules in **`Shopsphere`**.
3. **Copying private keys onto `shopsphere-bastion-vm`.** If the Bastion is ever compromised, stored keys expose every private server. Always use laptop Agent Forwarding.
4. **Adding `Host *` RSA overrides in `~/.ssh/config`.** Never weaken RSA globally — scope `HostKeyAlgorithms +ssh-rsa` strictly to `Host host.bastion.*.oci.oraclecloud.com`.
5. **Using Dynamic Groups for Kubernetes pods.** Grant pod permissions via **OKE Workload Identity** (`request.principal.type = 'workload'`), not worker-node-wide Dynamic Groups.
6. **Forgetting to delete `shopsphere-private-test` and its boot volume.** Terminate both as soon as testing completes.

### Hardening Checklist

- [ ] Zero public IPs on any private workload subnet (`10.0.2.0/24`, `10.0.3.0/24`, `10.0.4.0/24`)
- [ ] Zero private SSH keys or `~/.oci/config` files stored on `shopsphere-bastion-vm` or private servers
- [ ] `shopsphere-oke-nodes` and `shopsphere-service-access` active with least-privilege `read`/`use` verbs only
- [ ] Instance Principal positive and negative authorization tests passed
- [ ] OKE Workload Identity policy templates saved for Phases 7, 9, and 11
- [ ] `shopsphere-security-changes` Events rule active in **`Shopsphere`** and verified by live email alert
- [ ] Temporary `shopsphere-private-test`, boot volume, and `shopsphere-test-nsg` deleted
- [ ] Decisions recorded in `docs/adr/0004-secure-administration.md`

---

*End of Phase 4 (Manual). Next: **[Phase 5](./Phase-5.md)** – OKE Kubernetes Cluster & Node Pools.*
