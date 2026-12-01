# Phase 4 (Manual) – Access Governance, Workload Identity & Security Alerts

Give authorized administrators a **time-limited, audited, IAM-controlled** path to private ShopSphere resources (OKE worker nodes, private OKE API endpoint, MySQL HeatWave database, internal VMs) with **no public IPs and no inbound internet ports**. Then give workloads their own cloud identity (**Instance Principals** for VMs/nodes and **Workload Identity** for OKE pods) so no static API keys or long-lived passwords ever live on servers.

Everything is done **by hand** in the OCI Console and a terminal.

> **Builds on Phases 1, 2, and 3:**
> - **Primary Admin Access (Phase 2):** You already created your simple Linux Bastion server **`shopsphere-bastion-vm`** in `shopsphere-bastion-subnet` (`10.0.5.0/24`, Public, locked strictly to `<YOUR_IPV4>/32` via `shopsphere-bastion-nsg`) and connect to it directly with **PuTTY + Pageant** (`shopsphere-key.ppk` / `shopsphere-key.pub`) to jump into all remaining private servers.
> - **What Phase 4 adds on top of Phase 2:** OCI IAM policies, **Dynamic Groups & Instance Principals** (Sections 9–10), **OKE Workload Identity** (Section 11), and **OCI Events security alerts** (`shopsphere-alerts`, Section 12).
> - **Optional Serverless Bastion (`shopspherebastion`):** Sections 3–8 below are **optional** if you use `shopsphere-bastion-vm` via PuTTY from Phase 2 — follow them only if you also want OCI's serverless Managed Bastion service alongside your Linux Bastion VM.
> - **Compartments:** `Shopsphere` parent → `shopsphere-network` (bastion, VCN, NSGs), `shopsphere-security` (Vault, `shopsphere-alerts`), `shopsphere-platform` (OKE, OCIR), `shopsphere-app` (app compute), `shopsphere-data` (MySQL HeatWave, buckets).
> - **Groups:** `shopsphere-admins`, `shopsphere-developers`, `shopsphere-dba`, `shopsphere-readonly`. Alert topic: `shopsphere-alerts` (Phase 1, section 10.3).

> **How to use this guide:** Work top to bottom, tick each ✅ **Verify**, and record OCIDs in your git-ignored notes file (`~/shopsphere-oci/docs/phase4-notes.md`).

---

## Table of Contents

1. [Objective and Design](#1-objective-and-design)
2. [Pre-flight Checks](#2-pre-flight-checks)
3. [IAM Policies for Bastion Access](#3-iam-policies-for-bastion-access)
4. [Create or Verify the Bastion](#4-create-or-verify-the-bastion)
5. [Generate SSH Keys](#5-generate-ssh-keys)
6. [Create a Temporary Test Target](#6-create-a-temporary-test-target)
7. [Create Sessions](#7-create-sessions)
8. [Connect and Test](#8-connect-and-test)
9. [Dynamic Groups and Service Policies](#9-dynamic-groups-and-service-policies)
10. [Instance Principals](#10-instance-principals)
11. [Workload Identity for OKE Pods](#11-workload-identity-for-oke-pods)
12. [Audit and Alerting on Bastion Use](#12-audit-and-alerting-on-bastion-use)
13. [Validation Checklist](#13-validation-checklist)
14. [Clean Up the Test Target](#14-clean-up-the-test-target)
15. [Troubleshooting](#15-troubleshooting)
16. [Pitfalls and Hardening Checklist](#16-pitfalls-and-hardening-checklist)

---

## 1. Objective and Design

### 1.1 Goal

| Requirement | How this phase meets it |
|---|---|
| No public SSH/RDP/DB exposure | Targets keep private IPs only; zero internet ingress rules |
| Auditable | Every Bastion session create/delete appears in OCI Audit and triggers an alert email |
| Time-bound | Sessions expire automatically (short 1-hour TTL max) and cannot be extended |
| Least privilege | Only authorized IAM groups may create sessions; only allowlisted IPs may connect |
| No static credentials on servers | Instance Principals for VMs/OKE nodes; Workload Identity for OKE pods |

### 1.2 What OCI Bastion is

A **fully managed, serverless jump service** — there is no jump VM to patch, harden, or monitor. You attach the Bastion to **one private target subnet** (`shopsphere-bastion-subnet`, `10.0.5.0/24`), where OCI creates a private endpoint. Time-limited SSH sessions connect to OCI's public Bastion gateway and emerge inside your VCN from that private endpoint, subject to your NSGs and Security Lists.

| Session type | Use for | How authentication works |
|---|---|---|
| **Managed SSH** | Linux compute instances running Oracle Cloud Agent with the **Bastion plugin** | The Bastion plugin temporarily injects your **session public key** (`shopsphere_bastion.pub`) onto the VM for `opc`, so **both hops use `shopsphere_bastion`** |
| **SSH port forwarding** | Any private IP and TCP port (OKE API `6443`, MySQL `3306`, worker SSH `22`) | Bastion forwards raw TCP packets; the tunnel uses **`shopsphere_bastion`**, and the target uses its own auth (`shopsphere_node` for SSH, kubeconfig for `6443`, DB user for `3306`) |
| **Dynamic port forwarding (SOCKS5)** | Reaching multiple private targets through one tunnel | Optional; requires explicit enablement and short TTL |

### 1.3 Flow

```text
Admin workstation (allowlisted public IP <ADMIN_IP>/32, SSH key)
        │  Encrypted SSH to host.bastion.<region>.oci.oraclecloud.com
        ▼
OCI Bastion (`shopspherebastion`, private endpoint in 10.0.5.0/24)
        │  Private VCN traffic (allowed by CIDR 10.0.5.0/24 in target NSGs)
        ▼
 ┌──────────────────────┬──────────────────────┬──────────────────────┐
 │ OKE API / Workers    │ MySQL HeatWave       │ Internal Test VM     │
 │ (10.0.3.x:6443 /     │ (10.0.4.x:3306,      │ (10.0.2.x:22,        │
 │  10.0.2.x:22)        │  no public IP)       │  no public IP)       │
 └──────────────────────┴──────────────────────┴──────────────────────┘
```

### 1.4 Corrections to common explanations

| Common statement | What is actually true in OCI (and what this guide does) |
|---|---|
| "Name the bastion `shopsphere-bastion`" | **OCI Bastion names allow alphanumeric characters only (`a-z`, `A-Z`, `0-9`) — hyphens (`-`) are rejected by the OCI Console/API.** Use **`shopspherebastion`** (matching Phase 3, section 12) |
| "Managed SSH uses `shopsphere_node` on the outer command and `shopsphere_bastion` in `ProxyCommand`" | **False for Managed SSH.** The Bastion plugin injects your **session key** (`shopsphere_bastion.pub`) onto the target VM, so **both hops** in Managed SSH use `shopsphere_bastion`. Separate keys (`shopsphere_bastion` + `shopsphere_node`) apply to **Port Forwarding** (section 8.3) |
| "Put the Events rule for Bastion alerts in `shopsphere-security`" | **An Events rule only sees events inside its own compartment (and child compartments).** Because `shopspherebastion` lives in `shopsphere-network` (a sibling of `shopsphere-security`), put the Events rule in **`Shopsphere`** (parent) or **`shopsphere-network`**, and point its Notification action to `shopsphere-alerts` in `shopsphere-security` |
| "Sessions last up to 24 hours" | OCI Bastion caps maximum session TTL at **3 hours (10,800 seconds)**. This guide sets it to **1 hour (3,600 seconds)** |
| "Bastion rules can reference `shopsphere-bastion-nsg`" | The managed Bastion's private endpoint does **not** attach to an NSG. Target NSGs must allow the **Bastion subnet CIDR (`10.0.5.0/24`)** as the source |
| "Workload identity maps a pod to a **dynamic group**" | OKE Workload Identity uses **IAM policies with `request.principal` conditions** (`cluster_id`, `namespace`, `service_account`). Dynamic groups are for **compute instances / OKE nodes** |
| "Use `resource.type = 'cluster'` to match OKE worker nodes" | Worker nodes are **compute instances** — match them with `instance.compartment.id`. `resource.type = 'cluster'` matches the cluster control-plane resource itself |
| "Port 1521 for the database" | Only for Oracle Database. ShopSphere uses **MySQL HeatWave on TCP 3306** (Phase 7) |

> **Important follow-up to Phase 3:** Phase 3 added `shopsphere-bastion-nsg` as a placeholder source on target NSGs. Because we use the **managed OCI Bastion service**, add CIDR rules for **`10.0.5.0/24`** (section 6.2) so sessions actually reach OKE and HeatWave.

---

## 2. Pre-flight Checks

| Check | How |
|---|---|
| You are in `shopsphere-admins` | Identity & Security → Domains → your domain → Groups |
| OCI Console region & compartment ready | Top-right region set correctly; `shopsphere-network` & `shopsphere-app` accessible |
| `shopsphere-bastion-vm` & `shopsphere-bastion-subnet` exist (Phase 2) | Compute → Instances (`shopsphere-bastion-vm` Running with `shopsphere-bastion-nsg` locked to `<YOUR_IPV4>/32`); Networking → `shopsphere-vcn` → Subnets (`10.0.5.0/24`) |
| NAT Gateway & Service Gateway routes in `shopsphere-private-rt` | Phase 3, section 7.2 |
| Your current public **IPv4** known | `curl -4 -s https://ifconfig.me; echo` from your admin machine |
| Audit active & `shopsphere-alerts` topic **Confirmed** | Phase 1, section 10 |

Record your public IP in `~/shopsphere-oci/docs/phase4-notes.md` as `ADMIN_IP`.

✅ **Verify:** `shopsphere-bastion-subnet` (`10.0.5.0/24`) is **Private**, `shopsphere-private-rt` has both NAT and Service Gateway routes, and `ADMIN_IP` is recorded.

---

## 3. IAM Policies for Bastion Access

> **Why create a dedicated Bastion policy if `shopsphere-admins` already has `manage all-resources in compartment Shopsphere` (Phase 1)?**
> Keeping explicit Bastion policies documents the exact minimum permissions required by OCI Bastion and gives you a ready template for least-privilege roles (`shopsphere-session-users`, `shopsphere-dba`) that do **not** get `manage all-resources`.

### 3.1 Create the policy

1. Menu → **Identity & Security** → **Policies**; set compartment filter to **root**.
2. Click **Create policy**:
   - **Name:** `shopsphere-bastion-policies`
   - **Description:** `Explicit Bastion administration and session permissions`
   - **Compartment:** root
3. Toggle **Show manual editor** and paste:

```text
Allow group shopsphere-admins to manage bastion in compartment Shopsphere:shopsphere-network
Allow group shopsphere-admins to manage bastion-session in compartment Shopsphere:shopsphere-network
Allow group shopsphere-admins to manage virtual-network-family in compartment Shopsphere:shopsphere-network
Allow group shopsphere-admins to read instance-family in compartment Shopsphere:shopsphere-app
Allow group shopsphere-admins to read instance-family in compartment Shopsphere:shopsphere-platform
Allow group shopsphere-admins to read instance-agent-plugins in compartment Shopsphere:shopsphere-app
Allow group shopsphere-admins to read instance-agent-plugins in compartment Shopsphere:shopsphere-platform
Allow group shopsphere-admins to inspect work-requests in compartment Shopsphere:shopsphere-network
```

4. Click **Create**.

> **Non-default identity domain?** Prefix every group as `'YourDomain'/'shopsphere-admins'`.
>
> **Why `read instance-agent-plugins` is required:** For **Managed SSH** sessions, OCI Bastion checks whether the target VM's Oracle Cloud Agent has the Bastion plugin enabled. Without `read instance-agent-plugins` on the target's compartment, Managed SSH fails or hides the VM in the Console dropdown.

### 3.2 Who should **not** get Bastion access

| Group | Bastion access |
|---|---|
| `shopsphere-developers` | **None by default.** Developers deploy via GitOps (Phase 10), not SSH into nodes |
| `shopsphere-readonly` | **None** (read-only auditors never open SSH tunnels) |
| `shopsphere-dba` | Optional: `read bastion` + `manage bastion-session` in `shopsphere-network` + `read virtual-network-family` in `shopsphere-network` for port forwarding to HeatWave (TCP 3306) |

### 3.3 Optional: separate "session user" role (cannot modify or delete the Bastion)

For operators who should create sessions without being able to widen the CIDR allowlist or change TTL:

```text
Allow group shopsphere-session-users to read bastion in compartment Shopsphere:shopsphere-network
Allow group shopsphere-session-users to manage bastion-session in compartment Shopsphere:shopsphere-network
Allow group shopsphere-session-users to read virtual-network-family in compartment Shopsphere:shopsphere-network
# Add these two lines ONLY if session-users need Managed SSH (not needed for IP port forwarding):
Allow group shopsphere-session-users to read instance-family in compartment Shopsphere:shopsphere-app
Allow group shopsphere-session-users to read instance-agent-plugins in compartment Shopsphere:shopsphere-app
```

✅ **Verify:** `shopsphere-bastion-policies` is **Active** with zero syntax errors.

---

## 4. Create or Verify the Bastion

### 4.1 If you did **not** create it in Phase 3

1. Menu → **Identity & Security** → **Bastion** → **Create bastion**.
2. Set compartment to **`shopsphere-network`**.
3. Enter:

| Field | Value | Notes |
|---|---|---|
| Name | **`shopspherebastion`** | **Alphanumeric only** — OCI rejects hyphens (`-`) in Bastion names |
| Bastion type | `Standard` | Default managed service |
| Target virtual cloud network | `shopsphere-vcn` | In `shopsphere-network` |
| Target subnet | `shopsphere-bastion-subnet` | Private `10.0.5.0/24` |
| CIDR block allowlist | `<ADMIN_IP>/32` | Single IP only — never `0.0.0.0/0` |
| Maximum session TTL | **60 minutes (3600 seconds)** | Intentionally shorter than the 3-hour (10,800s) service max |

4. Add your Phase 1 tags (`shopsphere.environment`, `shopsphere.owner`, `shopsphere.cost-center`) → click **Create bastion**.
5. Wait until **Active** and record its OCID as `BASTION_OCID` in `phase4-notes.md`.

### 4.2 If you already created `shopspherebastion` in Phase 3

1. Open **Identity & Security → Bastion → `shopspherebastion`** (compartment `shopsphere-network`).
2. Verify **Target subnet** is `shopsphere-bastion-subnet`, **CIDR block allowlist** contains only `<ADMIN_IP>/32`, and **Maximum session TTL** is **60 minutes (3600s)**.
3. Click **Edit** if you need to shorten TTL or tighten the allowlist.

### 4.3 Allowlist rules

| Scenario | Allowed value |
|---|---|
| Single admin workstation | `<ADMIN_IP>/32` |
| Corporate VPN | Exact VPN egress CIDR |
| Never | `0.0.0.0/0` |

> If your ISP changes your home IP, edit the allowlist to the new `/32` and delete the old one. Never widen to `0.0.0.0/0` to troubleshoot.

### 4.4 Endpoint format

Every session connects to the regional OCI Bastion gateway:

```text
host.bastion.<region>.oci.oraclecloud.com
```

(For example `host.bastion.ap-mumbai-1.oci.oraclecloud.com` or `host.bastion.us-ashburn-1.oci.oraclecloud.com`.)

✅ **Verify:** `shopspherebastion` is **Active**, attached to `shopsphere-bastion-subnet`, allowlist has only `<ADMIN_IP>/32`, and max session TTL is 1 hour.

---

## 5. Generate SSH Keys

Use **two separate key pairs** — one for authenticating to **OCI Bastion sessions**, and one for authenticating to **target VMs / OKE worker nodes** over port-forwarding tunnels. Never share private keys across team members.

### 5.1 Create SSH directory

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

Verify:

```bash
ls -ld ~/.ssh
```

Expected permissions:

```text
drwx------
```

### 5.2 Generate Bastion session key (RSA 4096)

Generate an RSA 4096-bit key pair:

```bash
ssh-keygen -t rsa -b 4096 \
  -f ~/.ssh/shopsphere_bastion \
  -C "shopsphere-bastion-session"
```

Enter a strong **passphrase** when prompted.

Set private and public key permissions:

```bash
chmod 600 ~/.ssh/shopsphere_bastion
chmod 644 ~/.ssh/shopsphere_bastion.pub
```

Verify:

```bash
ls -l ~/.ssh/shopsphere_bastion*
```

### 5.3 Generate Target Node key (Ed25519 or RSA 4096)

Choose **Option A (Ed25519)** by default, or **Option B (RSA 4096)** if the OCI Console or target VM requires an RSA public key. *(Pick only one — both write to `~/.ssh/shopsphere_node`.)*

#### Option A — Target Node key (Ed25519)

Generate a separate Ed25519 key pair:

```bash
ssh-keygen -t ed25519 -a 100 \
  -f ~/.ssh/shopsphere_node \
  -C "shopsphere-node-access"
```

Enter a strong **passphrase** when prompted.

Set private and public key permissions:

```bash
chmod 600 ~/.ssh/shopsphere_node
chmod 644 ~/.ssh/shopsphere_node.pub
```

Verify:

```bash
ls -l ~/.ssh/shopsphere_node*
```

#### Option B — Target Node key (RSA 4096 fallback)

Use this instead if the OCI Console rejects Ed25519 when creating a Compute instance or OKE node pool:

1. Generate Target Node RSA key:

```bash
ssh-keygen -t rsa -b 4096 \
  -f ~/.ssh/shopsphere_node \
  -C "shopsphere-node-access"
```

When prompted, enter a strong **passphrase**.

2. Set permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/shopsphere_node
chmod 644 ~/.ssh/shopsphere_node.pub
```

3. Verify the generated keys:

```bash
ls -l ~/.ssh/shopsphere_node*
```

Expected output:

```text
-rw-------  shopsphere_node
-rw-r--r--  shopsphere_node.pub
```

4. Validate the private key:

```bash
ssh-keygen -y -f ~/.ssh/shopsphere_node > /dev/null \
  && echo "Target Node RSA key: VALID"
```

5. Display the public key:

```bash
cat ~/.ssh/shopsphere_node.pub
```

Use this public key wherever the target VM requires SSH public-key configuration.

### 5.4 Display public keys

You must upload or provide **only the public keys** where required.

Display Bastion public key:

```bash
cat ~/.ssh/shopsphere_bastion.pub
```

Display Target Node public key:

```bash
cat ~/.ssh/shopsphere_node.pub
```

> - **Safe to share:** Files ending in `.pub` are public keys.
> - **Never share:** Private keys without `.pub`. Never upload private keys to OCI Console, GitHub, or chat.

### 5.5 Verify SSH keys

List the directory and key files:

```bash
echo "===== SSH DIRECTORY ====="
ls -ld ~/.ssh

echo "===== BASTION KEY ====="
ls -l ~/.ssh/shopsphere_bastion*

echo "===== NODE KEY ====="
ls -l ~/.ssh/shopsphere_node*
```

Verify private key permissions:

```bash
stat -c "%a %n" \
  ~/.ssh/shopsphere_bastion \
  ~/.ssh/shopsphere_node
```

Expected output:

```text
600 /home/ubuntu/.ssh/shopsphere_bastion
600 /home/ubuntu/.ssh/shopsphere_node
```

Validate both private keys (each command prompts for its passphrase):

```bash
ssh-keygen -y -f ~/.ssh/shopsphere_bastion > /dev/null \
  && echo "Bastion private key: VALID"

ssh-keygen -y -f ~/.ssh/shopsphere_node > /dev/null \
  && echo "Node private key: VALID"
```

### 5.6 Key hygiene

| Rule | Why |
|---|---|
| Passphrase on every private key | A stolen laptop/key file alone cannot open sessions |
| One key pair per admin | Individual accountability and clean offboarding |
| Never commit keys to Git or paste private keys into chat | Public keys (`.pub`) only are pasted into OCI Console |
| `~/.ssh` is `700`; private keys `600`; public keys `644` | OpenSSH refuses to use keys with loose permissions |

✅ **Verify:** `~/.ssh` is `700`, both private keys report `600` in `stat`, and `ssh-keygen -y` confirms both keys are `VALID`.

---

## 6. Create a Temporary Test Target

Because OKE and HeatWave do not exist yet, spin up one small private throw-away VM to test Managed SSH, Port Forwarding, NAT egress, and Instance Principals end to end. You terminate it completely in section 14.

### 6.1 Create a temporary NSG (`shopsphere-test-nsg`)

Because Phase 3 intentionally left `shopsphere-private-sl` empty (all rules in NSGs), this NSG controls 100% of the test VM's traffic.

1. Menu → **Networking → Virtual cloud networks → `shopsphere-vcn` → Network security groups → Create network security group**.
2. Name: `shopsphere-test-nsg`, compartment: `shopsphere-network`, add Phase 1 tags.
3. Add **one ingress** rule and **two egress** rules:

| Dir | Source / Destination | Protocol | Port | Why it is needed |
|---|---|---|---|---|
| **Ingress** | CIDR `10.0.5.0/24` | TCP | `22` | SSH from OCI Bastion private endpoint (temporary) |
| **Egress** | Service `All <region> Services In Oracle Services Network` | TCP | `443` | Oracle Cloud Agent (Bastion plugin), OCI APIs (Instance Principal), and Oracle Linux `dnf` updates via **Service Gateway** |
| **Egress** | CIDR `0.0.0.0/0` | TCP | `443` | Required **only** for the section 8.4 NAT Gateway smoke test (`curl https://ifconfig.me`) |

> Without the second egress rule (`0.0.0.0/0` TCP 443), `curl https://ifconfig.me` in section 8.4 will time out because `shopsphere-private-sl` has no default allow-all egress!

### 6.2 Permanent Bastion rules for real targets (apply now or when creating Phases 5 & 7)

Because OCI Bastion's private endpoint does not use `shopsphere-bastion-nsg`, add CIDR-based ingress from `10.0.5.0/24` to your three permanent target NSGs:

| Target NSG | Source | Protocol | Port | Purpose |
|---|---|---|---|---|
| `shopsphere-oke-worker-nsg` | CIDR `10.0.5.0/24` | TCP | `22` | Emergency SSH to OKE worker nodes via Bastion |
| `shopsphere-oke-api-nsg` | CIDR `10.0.5.0/24` | TCP | `6443` | `kubectl` and `helm` via Bastion port forwarding (Phase 5+) |
| `shopsphere-database-nsg` | CIDR `10.0.5.0/24` | TCP | `3306` | Admin MySQL HeatWave access via Bastion (Phase 7+) |

### 6.3 Launch the temporary test VM (`shopsphere-bastion-test`)

1. Menu → **Compute → Instances → Create instance**.
2. Enter:

| Field | Value |
|---|---|
| Name | `shopsphere-bastion-test` |
| Compartment | `shopsphere-app` |
| Image | Oracle Linux 9 (latest) |
| Shape | Smallest available (e.g. `VM.Standard.E2.1.Micro` Always Free or 1 OCPU flexible) |
| Virtual cloud network | `shopsphere-vcn` (`shopsphere-network`) |
| Subnet | `shopsphere-oke-worker-subnet` (`10.0.2.0/24`, private) |
| **Public IPv4 address** | **Do not assign a public IPv4 address** |
| Network security group | `shopsphere-test-nsg` |
| SSH keys | **Paste public keys** → paste `~/.ssh/shopsphere_node.pub` |

3. Expand **Show advanced options → Oracle Cloud Agent** → check **Bastion** (enabled).
4. Add Phase 1 tags (`shopsphere.environment = dev`) → click **Create**.
5. Wait for state **Running**, record the private IP as `TARGET_IP`, and open the **Oracle Cloud Agent** tab until **Bastion** shows **Running** (takes ~2–5 minutes after boot).

✅ **Verify:** `shopsphere-bastion-test` is **Running**, has **no public IP**, has `shopsphere-test-nsg` attached, and the **Bastion** Cloud Agent plugin shows **Running**.

---

## 7. Create Sessions

Open **Identity & Security → Bastion → `shopspherebastion` → Sessions → Create session**.

### 7.1 Managed SSH session (for Oracle Linux VMs with Bastion plugin)

| Field | Value |
|---|---|
| Session type | **Managed SSH session** |
| Session name | `test-managed-ssh` |
| Username | `opc` |
| Compute instance | `shopsphere-bastion-test` (compartment `shopsphere-app`) |
| Add SSH key | **Paste SSH key** → paste **`~/.ssh/shopsphere_bastion.pub`** |
| Maximum session TTL | `60` minutes (or less) |

Click **Create session** and wait for **Active** (the Bastion plugin installs your temporary session key onto the VM).

### 7.2 SSH port forwarding session (works for any private TCP IP + port)

| Field | Value |
|---|---|
| Session type | **SSH port forwarding session** |
| Session name | `test-port-forward` |
| Connect to the target by using | **IP address** |
| IP address | `<TARGET_IP>` |
| Port | `22` |
| Add SSH key | **Paste SSH key** → paste **`~/.ssh/shopsphere_bastion.pub`** |
| Maximum session TTL | `60` minutes (or less) |

Click **Create session** and wait for **Active**.

### 7.3 Dynamic port forwarding (SOCKS5), optional

Only needed if you must reach several private hosts simultaneously (for example an internal web dashboard plus SSH). Keep TTL short and prefer single-target port forwarding for day-to-day work.

### 7.4 Reference table for later phases

| Phase & Target | Session Type | Target | Port |
|---|---|---|---|
| Phase 5+: OKE Private API (`kubectl`) | SSH port forwarding | OKE API private IP (`10.0.3.x`) | `6443` |
| Phase 5+: OKE Worker Node SSH | SSH port forwarding | Worker private IP (`10.0.2.x`) | `22` |
| Phase 7+: MySQL HeatWave (`shopsphere-mysql`) | SSH port forwarding | DB private IP (`10.0.4.x`) | `3306` |

### 7.5 Session discipline

- **One session per task** — delete the session as soon as you finish.
- **TTL cannot be extended** — once expired, create a fresh session.

✅ **Verify:** Both `test-managed-ssh` and `test-port-forward` show **Active**.

---

## 8. Connect and Test

### 8.1 Copy the exact SSH command from Console

Open each session → **⋮ (Actions)** → **Copy SSH command**. Always start from the Console command so the session OCID and region host are exact, then replace `<privateKey>` with the right local key file.

### 8.2 Connect via Managed SSH (BOTH hops use the Bastion session key!)

```bash
ssh -i ~/.ssh/shopsphere_bastion \
  -o ProxyCommand="ssh -i ~/.ssh/shopsphere_bastion -W %h:%p -p 22 <MANAGED_SESSION_OCID>@host.bastion.<region>.oci.oraclecloud.com" \
  -p 22 opc@<TARGET_IP>
```

> **Why BOTH `-i` flags use `~/.ssh/shopsphere_bastion`:** In a **Managed SSH** session, the Oracle Cloud Agent Bastion plugin temporarily authorizes the **session public key** (`shopsphere_bastion.pub`) on the target VM for user `opc` (and removes it when the session ends). You do **not** need `shopsphere_node` for Managed SSH!

### 8.3 Connect via SSH Port Forwarding (TWO separate keys — two terminals!)

**Terminal 1 — open the Bastion tunnel** (uses **session key** `shopsphere_bastion`):

```bash
ssh -i ~/.ssh/shopsphere_bastion -N -L 2222:<TARGET_IP>:22 \
  -p 22 <PORTFWD_SESSION_OCID>@host.bastion.<region>.oci.oraclecloud.com
```

**Terminal 2 — SSH through the local tunnel** (uses **target VM key** `shopsphere_node`):

```bash
ssh -i ~/.ssh/shopsphere_node -p 2222 opc@127.0.0.1
```

> **Why two different keys here:** Port forwarding does **not** touch the target VM's `authorized_keys` — it only forwards TCP port 22. So Terminal 1 authenticates to OCI Bastion with `shopsphere_bastion`, and Terminal 2 authenticates to the Linux VM with `shopsphere_node`.

### 8.4 Smoke test inside the private VM

```bash
hostname
ip -4 addr show | grep inet
curl -s -m 5 https://ifconfig.me ; echo
```

Expected:
- `ip -4 addr` shows only a private IP (`10.0.2.x`) — **zero public IP**.
- `curl https://ifconfig.me` prints your **NAT Gateway's public IP** (proving outbound traffic routes through NAT while inbound stays completely private).

### 8.5 Negative security tests (prove the defenses actually block)

| Test | How | Expected Result |
|---|---|---|
| Direct SSH from internet | `ssh -i ~/.ssh/shopsphere_node opc@<TARGET_IP>` directly from workstation | Times out (private RFC1918 IP, unreachable from internet) |
| Non-allowlisted IP | Run the Bastion SSH command from a phone hotspot (different IP) | Connection refused / timed out by Bastion allowlist |
| Deleted / expired session | Delete `test-port-forward` and retry Terminal 1 command | Authentication rejected immediately |
| Unauthorized IAM user | Sign in as a user in `shopsphere-readonly` and open Bastion | Cannot create sessions |

> Switch back from your hotspot afterwards — never add a temporary hotspot IP to the Bastion allowlist.

✅ **Verify:** Managed SSH works, Port Forwarding works, NAT egress works, and all four negative tests fail as expected.

---

## 9. Dynamic Groups and Service Policies

**Dynamic groups** give **OCI compute instances and OKE worker nodes** (machines, not humans) an identity so they never store static API keys. Phase 1 already created `shopsphere-app-instances` (for `shopsphere-app`). Now add `shopsphere-oke-nodes`.

### 9.1 Create `shopsphere-oke-nodes`

1. Menu → **Identity & Security → Domains** → your domain → **Dynamic groups → Create dynamic group**.
2. **Name:** `shopsphere-oke-nodes`
3. **Description:** `OKE worker node instances across app and platform compartments`
4. **Matching rule** (replace with your Phase 1 compartment OCIDs):

```text
ANY {
  instance.compartment.id = '<SHOPSPHERE_APP_COMPARTMENT_OCID>',
  instance.compartment.id = '<SHOPSPHERE_PLATFORM_COMPARTMENT_OCID>'
}
```

> Include every compartment where worker nodes or app compute instances will run. A node in a compartment omitted from this rule will fail with `404 NotAuthorizedOrNotFound`.

### 9.2 Optional: `shopsphere-oke-clusters` (cluster control-plane resource)

Only needed if an OKE cluster-level feature explicitly asks for the cluster resource principal:

```text
ALL {resource.type = 'cluster', resource.compartment.id = '<SHOPSPHERE_PLATFORM_COMPARTMENT_OCID>'}
```

### 9.3 Create the service access policy (`shopsphere-service-access`)

Menu → **Identity & Security → Policies** (root compartment) → **Create policy**:
- **Name:** `shopsphere-service-access`
- **Description:** `Least-privilege OCI API permissions for ShopSphere dynamic groups`

```text
Allow dynamic-group shopsphere-oke-nodes to read repos in compartment Shopsphere:shopsphere-platform
Allow dynamic-group shopsphere-oke-nodes to use log-content in compartment Shopsphere:shopsphere-security
Allow dynamic-group shopsphere-app-instances to read secret-bundles in compartment Shopsphere:shopsphere-security
```

> Never grant `manage` verbs to compute/node dynamic groups. Vault secret reads for Kubernetes pods are handled more narrowly per-pod via **OKE Workload Identity** (section 11 & Phase 11) rather than granting every worker node blanket access to all secrets.

✅ **Verify:** `shopsphere-oke-nodes` shows both compartment OCIDs, and `shopsphere-service-access` is **Active**.

---

## 10. Instance Principals

**What it is:** A compute instance calls OCI APIs using a short-lived X.509 certificate automatically issued and rotated by OCI's metadata service (`169.254.169.254`). Zero `~/.oci/config`, zero private API key files on disk.

### 10.1 Prerequisites

- The VM is matched by a dynamic group (`shopsphere-app-instances` and `shopsphere-oke-nodes` both match `shopsphere-bastion-test` in `shopsphere-app`).
- A policy grants that dynamic group a specific permission (`read repos in compartment shopsphere-platform`).
- The VM can reach OCI API endpoints via the **Service Gateway** egress rule in `shopsphere-test-nsg`.

### 10.2 Test Instance Principal from `shopsphere-bastion-test`

Inside your SSH session on `shopsphere-bastion-test`, install the OCI CLI from Oracle Linux's package repo (travels over the Service Gateway) and run both a **positive** and a **negative** authorization test:

```bash
# Install OCI CLI on Oracle Linux 9 (no API key config needed!)
sudo dnf install -y oraclelinux-developer-release-el9
sudo dnf install -y python39-oci-cli

# Positive test — succeeds because `shopsphere-oke-nodes` has `read repos in compartment shopsphere-platform`
oci artifacts container repository list \
  --compartment-id "<SHOPSPHERE_PLATFORM_COMPARTMENT_OCID>" \
  --auth instance_principal

# Negative test — MUST FAIL with 404 NotAuthorizedOrNotFound (proves least privilege!)
oci iam compartment list \
  --compartment-id "<TENANCY_OCID>" \
  --auth instance_principal
```

Expected:
- `oci artifacts container repository list` returns JSON (`{"data": {"items": []}}` before Phase 6, or your repos later) with **no `~/.oci/config` file present**.
- `oci iam compartment list` returns `404 NotAuthorizedOrNotFound` — proving the VM only has the narrow permission you granted and nothing else.

✅ **Verify:** Authorized Instance Principal API call succeeds with zero stored credentials, and unauthorized call fails with `404 NotAuthorizedOrNotFound`.

---

## 11. Workload Identity for OKE Pods

**What it is:** Instead of granting an entire OKE worker node access to secrets or Object Storage (where every pod on that node would inherit the same permissions), **OKE Workload Identity** binds an IAM policy directly to a single **Kubernetes ServiceAccount + Namespace + Cluster OCID**.

### 11.1 Requirements

| Requirement | Detail |
|---|---|
| OKE Cluster Type | Must be an **Enhanced** cluster (Phase 5) |
| Identity Triple | `request.principal.cluster_id` + `request.principal.namespace` + `request.principal.service_account` |
| Dynamic Group Needed? | **No!** Workload Identity uses `Allow any-user ... where all { request.principal.type = 'workload', ... }` |

> Because the OKE cluster is built in Phase 5, save this policy template in `~/shopsphere-oci/docs/workload-identity-template.txt` now and apply it in Phases 7, 9, and 11.

### 11.2 Policy templates (ready for Phases 7, 9 and 11)

```text
# Example 1 (Phase 7 & 9): Allow ONLY `product-sa` in namespace `shopsphere` to access `shopsphere-assets`
Allow any-user to manage objects in compartment Shopsphere:shopsphere-data
  where all {
    request.principal.type = 'workload',
    request.principal.cluster_id = '<CLUSTER_OCID>',
    request.principal.namespace = 'shopsphere',
    request.principal.service_account = 'product-sa',
    target.bucket.name = 'shopsphere-assets'
  }

# Example 2 (Phase 11): Allow ONLY `eso-vault-sa` to read Vault secrets in `shopsphere-security`
Allow any-user to read secret-family in compartment Shopsphere:shopsphere-security
  where all {
    request.principal.type = 'workload',
    request.principal.cluster_id = '<CLUSTER_OCID>',
    request.principal.namespace = 'shopsphere',
    request.principal.service_account = 'eso-vault-sa'
  }
```

### 11.3 Identity decision matrix

| Who/What needs OCI API access? | Correct Mechanism |
|---|---|
| Human administrator (laptop CLI) | Short-lived session token (`oci session authenticate`) + MFA |
| Compute VM or OKE **worker node** | **Instance Principal** + Dynamic Group (`shopsphere-oke-nodes`) |
| Individual **Kubernetes pod** | **OKE Workload Identity** (`request.principal.type = 'workload'`) |
| GitHub Actions CI | **OIDC Workload Identity Federation** (Phase 10) or scoped dedicated token |

✅ **Verify (design):** Policy template saved in `~/shopsphere-oci/docs/workload-identity-template.txt` using `product-sa` and `eso-vault-sa` for Phases 7–11.

---

## 12. Audit and Alerting on Bastion Use

### 12.1 Inspect the OCI Audit trail

1. Menu → **Observability & Management → Audit**.
2. Set compartment to **`shopsphere-network`**, time range to the last hour, and click **Search**.
3. Locate `CreateSession` and `DeleteSession` events from `bastion`.
4. Expand an event and confirm it logs **who** (user OCID), **source IP**, **target IP/instance**, and **timestamp**.

### 12.2 Alert by email on every Bastion session creation

> **Critical Compartment Rule:** An OCI Events rule only captures events emitted in **its own compartment and child compartments**. Because `shopspherebastion` lives in **`shopsphere-network`**, create the Events rule in **`Shopsphere`** (the parent compartment) or **`shopsphere-network`** — **NOT** in `shopsphere-security` (which is a sibling compartment and would silently miss every Bastion event!).

1. Menu → **Observability & Management → Events Service → Rules → Create rule**.
2. Set compartment selector to **`Shopsphere`** (or **`shopsphere-network`**).
3. Enter:

| Field | Value |
|---|---|
| Display name | `shopsphere-bastion-session-created` |
| Compartment | **`Shopsphere`** *(covers `shopsphere-network` and all children)* |
| Condition type | **Event Type** |
| Service name | **Bastion** |
| Event type | **Session - Create Begin** and/or **Session - Create End** (select both or **Create End** for one clean email per active session) |
| Action type | **Notifications** |
| Notification Compartment | `shopsphere-security` |
| Topic | `shopsphere-alerts` |

4. Click **Create rule**.
5. Test immediately: create a 15-minute port-forwarding session on `shopspherebastion`, delete it, and confirm the alert email arrives in your inbox within 1–2 minutes.

✅ **Verify:** Audit lists your `CreateSession` / `DeleteSession` events, and the Events rule delivers an email to your inbox when a session is created.

---

## 13. Validation Checklist

| # | Check | Done |
|---|---|---|
| 1 | `shopsphere-bastion-policies` is **Active** | ☐ |
| 2 | `shopspherebastion` is **Active**, in `shopsphere-bastion-subnet`, allowlist is `<ADMIN_IP>/32`, TTL 60 min | ☐ |
| 3 | Test VM `shopsphere-bastion-test` has **no public IP**; Bastion Cloud Agent plugin is **Running** | ☐ |
| 4 | Managed SSH session connects using `shopsphere_bastion` for both hops | ☐ |
| 5 | Port-forwarding session connects using `shopsphere_bastion` (tunnel) + `shopsphere_node` (target) | ☐ |
| 6 | Smoke test proves private IP only (`10.0.2.x`) and outbound egress via NAT Gateway | ☐ |
| 7 | All four negative tests fail as expected (direct SSH, hotspot IP, deleted session, non-admin user) | ☐ |
| 8 | Dynamic group `shopsphere-oke-nodes` matches both `shopsphere-app` and `shopsphere-platform` | ☐ |
| 9 | Instance Principal positive test (`oci artifacts container repository list`) succeeds; negative test (`oci iam compartment list`) fails | ☐ |
| 10 | Workload Identity policy template (`product-sa`, `eso-vault-sa`) saved for Phases 7–11 | ☐ |
| 11 | Audit shows session events and Events rule in `Shopsphere` / `shopsphere-network` emails `shopsphere-alerts` | ☐ |
| 12 | Temporary test VM, boot volume, sessions, and `shopsphere-test-nsg` deleted (section 14) | ☐ |

---

## 14. Clean Up the Test Target

Run cleanup immediately after validation so you avoid ongoing compute cost and remove temporary test rules:

1. **Delete test sessions:** Bastion → `shopspherebastion` → Sessions → delete `test-managed-ssh`, `test-port-forward`, and any alert-test session.
2. **Terminate the test VM:** Compute → Instances → `shopsphere-bastion-test` → **Terminate** (check **Permanently delete the attached boot volume**).
3. **Delete temporary NSG:** Networking → `shopsphere-vcn` → Network security groups → delete `shopsphere-test-nsg` (after VM termination finishes).
4. **Clean local `known_hosts`:** `ssh-keygen -R '[127.0.0.1]:2222'`.

> **Keep permanently:** `shopspherebastion`, `shopsphere-bastion-policies`, `shopsphere-service-access`, `shopsphere-oke-nodes`, `shopsphere-app-instances`, the permanent `10.0.5.0/24` NSG rules (section 6.2), and the `shopsphere-bastion-session-created` Events rule.

✅ **Verify:** Zero test VMs, zero orphaned boot volumes, and `shopsphere-test-nsg` is gone.

---

## 15. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Console rejects Bastion name `shopsphere-bastion` | OCI Bastion names allow alphanumeric characters only (no hyphens) | Name it **`shopspherebastion`** |
| `Permission denied (publickey)` on **Managed SSH** | Used `shopsphere_node` instead of `shopsphere_bastion` on the outer `ssh -i` flag | Use **`shopsphere_bastion`** for **both** `-i` flags in Managed SSH (section 8.2) |
| `Permission denied (publickey)` on **Port Forwarding** | Used `shopsphere_bastion` on Terminal 2 instead of `shopsphere_node` | Use `shopsphere_bastion` on Terminal 1 (tunnel) and **`shopsphere_node`** on Terminal 2 (target) |
| Managed SSH dropdown does not show VM or fails | Bastion Cloud Agent plugin disabled/still starting, or missing `read instance-agent-plugins` | Enable Bastion plugin on VM, verify IAM policy (3.1), wait 3–5 minutes for plugin status `Running` |
| Connection to `host.bastion...` hangs / times out | Current public IP differs from Bastion CIDR allowlist | Check `curl https://ifconfig.me` and update allowlist to `<NEW_IP>/32` |
| Port-forward tunnel opens, but SSH/DB connection hangs | Target NSG does not allow ingress from CIDR `10.0.5.0/24` | Add `10.0.5.0/24` ingress rule on the target NSG (section 6.2) — do not rely on `shopsphere-bastion-nsg` |
| `curl https://ifconfig.me` times out on test VM | `shopsphere-test-nsg` only has Service Gateway egress (missing `0.0.0.0/0:443`) | Add temporary egress `0.0.0.0/0` TCP `443` on `shopsphere-test-nsg` (section 6.1) |
| `NotAuthorizedOrNotFound` with `--auth instance_principal` | VM compartment missing from dynamic group rule, or IAM policy not yet propagated (takes ~1–2 min) | Verify compartment OCIDs in `shopsphere-oke-nodes` and wait 60 seconds after policy save |
| Events rule email never arrives | Rule created in sibling compartment `shopsphere-security`, or `shopsphere-alerts` email subscription still `PENDING` | Move Events rule to **`Shopsphere`** or **`shopsphere-network`** and confirm the email subscription |

---

## 16. Pitfalls and Hardening Checklist

### Pitfalls

1. **Allowlist set to `0.0.0.0/0`.** Defeats the IP perimeter around your Bastion.
2. **Putting the Events rule in `shopsphere-security`.** Sibling compartments never receive `shopsphere-network` Bastion events — alerts silently fail.
3. **Using `shopsphere-bastion-nsg` instead of `10.0.5.0/24`.** Managed OCI Bastion private endpoints do not attach to NSGs.
4. **Long 3-hour TTLs "for convenience".** Keep TTL at 60 minutes or less and delete sessions when done.
5. **Sharing one SSH key across admins.** Destroys individual attribution and makes revocation painful.
6. **Using dynamic groups for Kubernetes pods.** Pods must use OKE Workload Identity (`request.principal.type = 'workload'`), not node-wide dynamic groups.
7. **Forgetting to terminate `shopsphere-bastion-test` and its boot volume.** Leaves unnecessary exposure and billing.

### Hardening checklist

- [ ] Bastion named `shopspherebastion` in `shopsphere-network`, allowlist restricted to `<ADMIN_IP>/32` (or VPN CIDR)
- [ ] Maximum session TTL set to 60 minutes (3600s) or less
- [ ] Only `shopsphere-admins` (and optional `shopsphere-session-users`) may create Bastion sessions
- [ ] Every admin uses separate, passphrase-protected `shopsphere_bastion` and `shopsphere_node` keys (`chmod 600`)
- [ ] Target NSGs allow only CIDR `10.0.5.0/24` on the exact required ports (`22`, `6443`, `3306`)
- [ ] Zero public IPs and zero `0.0.0.0/0` SSH/DB ingress rules anywhere in the VCN
- [ ] Events rule lives in `Shopsphere` (or `shopsphere-network`) and emails `shopsphere-alerts` on every session creation
- [ ] Instance Principals replace static API keys on VMs/OKE nodes; Workload Identity templates ready for OKE pods
- [ ] Temporary test VM, boot volume, and `shopsphere-test-nsg` deleted
- [ ] Decisions recorded in `docs/adr/0003-secure-administration.md`

---

## Phase 4 Completion Target

✅ Private ShopSphere infrastructure is reachable only through an **auditable, time-bound, IAM-controlled OCI Bastion**, with:

- Zero public exposure of worker nodes, OKE API endpoint, databases, or internal VMs
- Short-lived sessions locked to allowlisted IPs and passphrase-protected keys
- Session creation recorded in OCI Audit and emailed via OCI Events + Notifications
- Instance Principals verified on compute with zero stored API keys, and OKE Workload Identity policies ready for pods

*End of Phase 4 (Manual). Next: **[Phase 5](./Phase-5.md)** – OKE Kubernetes Cluster & Node Pools.*
