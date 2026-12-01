# Phase 0 (Foundation, Manual) – Private Linux Access Server (Jump / Bastion Host) & Multi-Server Connectivity

Build a single, hardened **Private Linux Access Server (`shopsphere-admin-vm`)** inside OCI with **no public IP address**, reach it securely through **OCI Managed Bastion (`shopspherebastion`)**, and use it as your central control server to connect to **every remaining private server** in ShopSphere — private Linux VMs, OKE worker nodes, the private OKE Kubernetes API, and private MySQL HeatWave.

> **Where Phase 0 fits in the 12-Phase Roadmap:**
> - **Do Sections 1–2 now (on your laptop):** Create your SSH keys and local project folder before Phase 1.
> - **OCI Prerequisite:** A Compute VM in OCI needs a **Compartment** (Phase 1) and a **VCN + Private Subnet + NAT Gateway + OCI Bastion** (Phase 2).
>   - **Following the full ShopSphere project?** Finish **Phase 1** and **Phase 2** first, then execute **Sections 3–10** of this guide right before Phase 3/4 so you have one central private Linux admin box for the entire project.
>   - **Practicing Phase 0 standalone right now?** Use the quick **Minimum OCI Prerequisite Checklist** in Section 3.1 to create the minimal private VCN + subnet + NAT GW + Bastion first, then continue straight through Section 10.

> **How to use this guide:** Follow top to bottom in the OCI Console and your terminal, tick each ✅ **Verify**, and record OCIDs and private IPs in your git-ignored notes file (`~/shopsphere-oci/docs/phase0-notes.md`).

---

## Table of Contents

1. [Architecture — How One Private Bastion Server Connects to Everything](#1-architecture-how-one-private-bastion-server-connects-to-everything)
2. [Local Machine Preparation and SSH Keys (On Your Laptop)](#2-local-machine-preparation-and-ssh-keys-on-your-laptop)
3. [Pre-flight Network and NSG Rules (OCI Console)](#3-pre-flight-network-and-nsg-rules-oci-console)
4. [Create the Private Linux Access Server (OCI Console Step-by-Step)](#4-create-the-private-linux-access-server-oci-console-step-by-step)
5. [Connect from Your Laptop to the Private Linux Access Server](#5-connect-from-your-laptop-to-the-private-linux-access-server)
6. [Install the Admin Toolkit on the Private Linux Access Server](#6-install-the-admin-toolkit-on-the-private-linux-access-server)
7. [Connect to All Remaining Private Servers Through This Bastion Server](#7-connect-to-all-remaining-private-servers-through-this-bastion-server)
8. [End-to-End Connectivity and Isolation Test](#8-end-to-end-connectivity-and-isolation-test)
9. [Security Hardening and Cost Control](#9-security-hardening-and-cost-control)
10. [Validation Checklist and Troubleshooting](#10-validation-checklist-and-troubleshooting)

---

## 1. Architecture: How One Private Bastion Server Connects to Everything

### 1.1 Why a Private Linux Access Server (Zero Public SSH Exposure)

Traditional "public bastion VMs" sit in a public subnet with port `22` open to the internet — bots scan them 24/7. In this architecture, **not a single Linux server has a public IP address**:

```text
Your Laptop (Local Terminal)
   │  SSH keys stay ONLY on your laptop (never copied to servers!)
   │  Allowed only from <YOUR_PUBLIC_IP>/32
   ▼
[ OCI Managed Bastion Service: shopspherebastion ]   (Free, ephemeral ≤ 3h session)
   │  Private endpoint inside 10.0.5.0/24
   ▼
┌──────────────────────────────────────────────────────────────────────┐
│  shopsphere-admin-vm  (Private Linux Access Server)                  │
│  Subnet : shopsphere-bastion-subnet (10.0.5.0/24, PRIVATE — NO pubIP)│
│  NSG    : shopsphere-bastion-nsg                                     │
│  Tools  : ssh, oci, kubectl, helm, mysqlsh, docker, git, tmux        │
└──────┬─────────────────┬──────────────────┬──────────────────┬───────┘
       │ TCP 22          │ TCP 6443         │ TCP 3306         │ TCP 22
       ▼                 ▼                  ▼                  ▼
 OKE Worker Nodes   Private OKE API   MySQL HeatWave    Any Other Private
 (10.0.2.x)         (10.0.3.x)        (10.0.4.x)        Linux / App Server
 shopsphere-oke-    shopsphere-oke-   shopsphere-       (10.0.x.x)
 worker-nsg         api-nsg           database-nsg      target NSG

Outbound internet updates/images : shopsphere-admin-vm ──► NAT Gateway ──► Internet
OCI APIs & OCIR                  : shopsphere-admin-vm ──► Service Gateway (private)
```

### 1.2 Key Benefits of This Setup

| Benefit | What It Gives You |
|---|---|
| **Zero public IPs on VMs** | Neither `shopsphere-admin-vm` nor any target server is reachable from the internet |
| **Single entry point** | One OCI Bastion session logs you into `shopsphere-admin-vm`; from there, `ssh`, `kubectl`, `helm`, and `mysql` work directly over the private VCN |
| **Persistent workspace (`tmux`)** | Long-running deploys, builds, or database tasks keep running on `shopsphere-admin-vm` even if your laptop sleeps or the 3-hour Bastion session expires |
| **Zero private keys on servers** | Using **SSH Agent Forwarding** or **ProxyJump (`-J`)**, your private keys never leave your laptop |
| **Consistent with Phases 1–12** | Uses the exact Phase 2 subnet (`shopsphere-bastion-subnet`, `10.0.5.0/24`), NSG (`shopsphere-bastion-nsg`), and OCI Bastion (`shopspherebastion`) |

### 1.3 Naming and Addressing Summary

| Item | Standard Value |
|---|---|
| **Server name** | `shopsphere-admin-vm` |
| **Compartment** | `shopsphere-network` *(same compartment as `shopsphere-vcn`, `shopsphere-bastion-subnet`, and `shopspherebastion`)* |
| **VCN** | `shopsphere-vcn` (`10.0.0.0/16`) |
| **Subnet** | `shopsphere-bastion-subnet` (`10.0.5.0/24`, Private) |
| **NSG** | `shopsphere-bastion-nsg` |
| **Public IP** | **None** |
| **OS (choice)** | **Oracle Linux 9** (`opc` user — recommended, native OCI Cloud Agent) **or** **Ubuntu 24.04 LTS** (`ubuntu` user) |
| **Shape** | `VM.Standard.A1.Flex` (1 OCPU, 6 GB — Always Free ARM) **or** `VM.Standard.E2.1.Micro` (Always Free x86) **or** `VM.Standard.E4.Flex` (1 OCPU, 8 GB x86) |
| **OCI Bastion** | `shopspherebastion` (alphanumeric only — OCI Bastion rejects hyphens) |

---

## 2. Local Machine Preparation and SSH Keys (On Your Laptop)

Run every command in Section 2 on **your local laptop / workstation**.

### 2.1 Create the Local Workspace and Notes File

```bash
mkdir -p ~/shopsphere-oci/docs
touch ~/shopsphere-oci/docs/phase0-notes.md
```

Make sure `docs/*-notes.md` is ignored by Git so OCIDs and private IPs are never pushed to GitHub:

```bash
echo "docs/*-notes.md" >> ~/shopsphere-oci/.gitignore
```

### 2.2 Generate Separate SSH Keys

Use **two separate SSH key pairs** (matching Phase 3):
- **`shopsphere_bastion`** (RSA 4096) — used **only** when creating OCI Bastion sessions.
- **`shopsphere_node`** (RSA 4096 or Ed25519) — installed on **`shopsphere-admin-vm`** and on **all remaining private Linux servers / OKE nodes**.

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh

# 1. OCI Bastion session key (RSA 4096 — OCI Bastion requires RSA or supported key format)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/shopsphere_bastion -C "shopsphere-bastion-session"

# 2. Linux server & OKE node key (RSA 4096 for widest compatibility across all Linux & OCI images)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/shopsphere_node -C "shopsphere-node-access"
```

Enter a **strong passphrase** for each key when prompted.

Lock down permissions:

```bash
chmod 600 ~/.ssh/shopsphere_bastion ~/.ssh/shopsphere_node
chmod 644 ~/.ssh/shopsphere_bastion.pub ~/.ssh/shopsphere_node.pub
```

### 2.3 Verify Keys and Display Public Keys

```bash
stat -c "%a %n" ~/.ssh/shopsphere_bastion ~/.ssh/shopsphere_node
```

Expected output:

```text
600 /home/<you>/.ssh/shopsphere_bastion
600 /home/<you>/.ssh/shopsphere_node
```

Display your **public** keys when OCI Console asks for them:

```bash
# Paste this into OCI Bastion session creation
cat ~/.ssh/shopsphere_bastion.pub

# Paste this into shopsphere-admin-vm AND every other private Linux server / OKE node pool
cat ~/.ssh/shopsphere_node.pub
```

> 🚫 **Golden Rule:** Files ending in **`.pub`** are public and safe to paste into OCI Console. Files **without `.pub`** are private keys — **never upload them to OCI Console, GitHub, chat, or copy them onto `shopsphere-admin-vm`**.

### 2.4 Record Your Current Laptop Public IPv4 Address

```bash
curl -4 -s https://ifconfig.me && echo
```

*(Always include **`-4`** — OCI Bastion's CIDR allowlist expects an **IPv4** `/32` address, not IPv6.)*

Save this IP as `ADMIN_IP` in `~/shopsphere-oci/docs/phase0-notes.md` (you will allow `<ADMIN_IP>/32` on `shopspherebastion`).

✅ **Verify:** Both key pairs exist in `~/.ssh/` with `600` permissions on the private keys, and you know your current `<ADMIN_IP>`.

---

## 3. Pre-flight Network and NSG Rules (OCI Console)

### 3.1 Minimum OCI Prerequisites

Before launching `shopsphere-admin-vm`, verify these resources exist in **`shopsphere-network`** (already built if you completed Phases 1 & 2):

| # | Resource | Exact Name / Value |
|---|---|---|
| 1 | Compartment | `shopsphere-network` (Active) |
| 2 | VCN | `shopsphere-vcn` (`10.0.0.0/16`, DNS hostnames enabled) |
| 3 | Gateways | `shopsphere-nat` (NAT Gateway) + `shopsphere-sgw` (Service Gateway — All Services) |
| 4 | Private Route Table | `shopsphere-private-rt` with 2 routes: `0.0.0.0/0 → shopsphere-nat` and `All <region> Services → shopsphere-sgw` |
| 5 | Private Bastion Subnet | `shopsphere-bastion-subnet` (`10.0.5.0/24`, **Private**, route table `shopsphere-private-rt`, locked-down `shopsphere-private-sl`) |
| 6 | Bastion NSG | `shopsphere-bastion-nsg` |
| 7 | OCI Managed Bastion | `shopspherebastion` (Target VCN `shopsphere-vcn`, Target Subnet `shopsphere-bastion-subnet`, Allowlist `<ADMIN_IP>/32`) |

*(If you are practicing Phase 0 standalone before Phase 1–2, create those 7 items in OCI Console under **Networking → Virtual cloud networks** and **Identity & Security → Bastion** using the exact names above so Phases 2–12 will plug right in without rework.)*

### 3.2 Complete NSG Rules for `shopsphere-bastion-nsg` (OCI Console)

Open **Networking → Virtual cloud networks → `shopsphere-vcn` → Network security groups → `shopsphere-bastion-nsg` → Security rules**.

Confirm it has **all** of the following stateful rules (if you came from Phase 2, rules #2–#5 are already there — **add rules #1, #6, #7, and #8**):

| # | Direction | Source / Destination Type | Source / Destination | Protocol | Port | Why It Is Needed |
|---|---|---|---|---|---|---|
| **1** | **Ingress** | CIDR | **`10.0.5.0/24`** | TCP | **22** | **Required:** Allows OCI Bastion (`shopspherebastion`) private endpoints in `shopsphere-bastion-subnet` to SSH into `shopsphere-admin-vm` |
| 2 | Egress | NSG | `shopsphere-oke-api-nsg` | TCP | 6443 | Run `kubectl` and `helm` directly from `shopsphere-admin-vm` to Private OKE API |
| 3 | Egress | NSG | `shopsphere-oke-worker-nsg` | TCP | 22 | SSH from `shopsphere-admin-vm` to OKE worker nodes |
| 4 | Egress | NSG | `shopsphere-database-nsg` | TCP | 3306 | Connect `mysql` / `mysqlsh` from `shopsphere-admin-vm` to MySQL HeatWave |
| 5 | Egress | Service | `All <region> Services In Oracle Services Network` | TCP | 443 | OCI CLI, OCIR, Object Storage, and Oracle Linux yum/dnf repos via Service Gateway |
| **6** | **Egress** | CIDR | **`0.0.0.0/0`** | TCP | **443** | **Required:** Download `kubectl`, `helm`, `docker`, Ubuntu `apt` packages, and GitHub repos via NAT Gateway |
| **7** | **Egress** | CIDR | **`0.0.0.0/0`** | TCP | **80** | Required for Ubuntu `apt` / package metadata mirrors that use HTTP over NAT Gateway *(optional on Oracle Linux)* |
| **8** | **Egress** | CIDR | **`10.0.0.0/16`** | TCP | **22** | Allows `shopsphere-admin-vm` to SSH to **any remaining private Linux server** anywhere inside `shopsphere-vcn` |

> **Why rule #1 (`Ingress 10.0.5.0/24 TCP 22`) is critical:** The OCI Bastion service does not attach itself to an NSG — its connections originate from an IP inside `shopsphere-bastion-subnet` (`10.0.5.0/24`). Because `shopsphere-private-sl` has zero ingress rules, without rule #1 every Bastion connection to `shopsphere-admin-vm` will time out!

### 3.3 Required Ingress Rule on Every Remaining Private Server You Want to Reach

Whenever you create **any other private Linux server** (app server, worker node, database host, test VM) in `shopsphere-vcn`, its attached NSG only needs **one single ingress rule** to accept connections from `shopsphere-admin-vm`:

| Target Resource NSG | Direction | Source Type | Source | Protocol | Port | Status in Phase 2 |
|---|---|---|---|---|---|---|
| `shopsphere-oke-worker-nsg` | Ingress | NSG | `shopsphere-bastion-nsg` | TCP | `22` | Already added in Phase 2 |
| `shopsphere-oke-api-nsg` | Ingress | NSG | `shopsphere-bastion-nsg` | TCP | `6443` | Already added in Phase 2 |
| `shopsphere-database-nsg` | Ingress | NSG | `shopsphere-bastion-nsg` | TCP | `3306` | Already added in Phase 2 |
| *Any custom private Linux server NSG* | Ingress | NSG | `shopsphere-bastion-nsg` | TCP | `22` | Add this rule to allow SSH from `shopsphere-admin-vm` |

> **Notice how clean NSG-to-NSG rules are:** You never have to hardcode `shopsphere-admin-vm`'s private IP in target firewalls. Because `shopsphere-admin-vm` belongs to `shopsphere-bastion-nsg`, every target NSG automatically trusts it — and blocks everything else!

✅ **Verify:** `shopsphere-bastion-nsg` contains all 8 rules above, has **no** `0.0.0.0/0` ingress rules, and `shopspherebastion` is **Active** with your `<ADMIN_IP>/32` in its CIDR allowlist.

---

## 4. Create the Private Linux Access Server (OCI Console Step-by-Step)

Follow every section of the OCI Console **Create compute instance** screen in exact order.

### 4.1 Open the Compute Wizard

1. Click **Menu (☰)** → **Compute** → **Instances**.
2. On the left sidebar under **List scope → Compartment**, select **`shopsphere-network`**.
3. Click **Create instance**.

### 4.2 Basic Info & Placement

| Field | What to Select / Enter |
|---|---|
| **Name** | `shopsphere-admin-vm` |
| **Create in compartment** | `shopsphere-network` |
| **Placement → Availability domain** | `AD-1` *(any available AD)* |

### 4.3 Security

Leave defaults (Shielded instance / Secure Boot optional; standard defaults work cleanly with both Oracle Linux 9 and Ubuntu 24.04).

### 4.4 Image and Shape

Click **Change image** and choose **one**:

| Choice | Image to Select | Default SSH User | Best For |
|---|---|---|---|
| **Option A (Recommended)** | **Oracle Linux 9** *(latest platform image)* | `opc` | OCI Cloud Agent **Bastion plugin** works out of the box with zero extra setup |
| **Option B** | **Canonical Ubuntu 24.04** *(Minimal or standard)* | `ubuntu` | Familiar Debian/Ubuntu `apt` workflow |

Click **Change shape** and choose **one**:

| Shape | Sizing | Cost | Notes |
|---|---|---|---|
| **`VM.Standard.A1.Flex`** *(Recommended Free Tier)* | 1 OCPU, 6 GB RAM | **$0** (Always Free) | ARM64 (`aarch64`) — plenty of RAM for `kubectl`, `helm`, `oci`, `docker` |
| **`VM.Standard.E2.1.Micro`** | 1 OCPU, 1 GB RAM | **$0** (Always Free) | x86_64 — light SSH/CLI only (tight RAM for Docker builds) |
| **`VM.Standard.E4.Flex`** | 1 OCPU, 8 GB RAM | Small hourly cost | x86_64 — smooth for x86 Docker builds + full CLI |

### 4.5 Primary VNIC Information (Networking — Very Important!)

| Field | What to Select / Enter |
|---|---|
| **VNIC name** | `shopsphere-admin-vnic` *(optional)* |
| **Primary network** | **Select existing virtual cloud network** |
| **Virtual cloud network** | `shopsphere-vcn` *(in `shopsphere-network`)* |
| **Subnet** | **Select existing subnet** → **`shopsphere-bastion-subnet`** (`10.0.5.0/24`, Private) |
| **Private IPv4 address** | **Automatically assign private IPv4 address** *(or manually set `10.0.5.10` so you always remember it)* |
| **Public IPv4 address** | **Do not assign a public IPv4 address** *(automatically locked off because the subnet is private)* |
| **Use network security groups to control traffic** | ✅ **Checked (Yes)** |
| **Network security group** | **`shopsphere-bastion-nsg`** *(in `shopsphere-network`)* |

> **Do not skip the NSG checkbox!** If you forget to attach `shopsphere-bastion-nsg`, `shopsphere-admin-vm` will inherit the empty `shopsphere-private-sl` and block all SSH and outbound traffic.

### 4.6 Add SSH Keys

1. Select **Paste public keys** (or **Upload public key files (.pub)**).
2. Paste the output of `cat ~/.ssh/shopsphere_node.pub` from your laptop.
   *(Use `shopsphere_node.pub` — NOT `shopsphere_bastion.pub`, and NEVER a private key.)*

### 4.7 Boot Volume

Leave default (**~47–50 GB** default boot volume, in-transit encryption enabled).

### 4.8 Show Advanced Options → Oracle Cloud Agent & Tags (Critical!)

Expand **Show advanced options** at the bottom of the screen:

1. Click the **Oracle Cloud Agent** tab:
   - ✅ **Bastion** — **MUST BE CHECKED** (this enables **Managed SSH** sessions from `shopspherebastion`!).
   - ✅ **Compute Instance Monitoring** — Checked (optional).
2. Click the **Tags** tab:
   - Namespace `shopsphere` → `environment = dev`, `owner = <your-name>`, `cost-center = shopsphere`.

### 4.9 Create and Record Details

1. Click **Create**. Wait **2–5 minutes** until instance state turns **Running** (green).
2. On the `shopsphere-admin-vm` details page, verify & copy into `~/shopsphere-oci/docs/phase0-notes.md`:
   - **OCID** → `ADMIN_VM_OCID`
   - **Private IP address** (e.g., `10.0.5.10`) → `ADMIN_VM_PRIVATE_IP`
   - **Public IP address** → Must say **`—`** (empty!)
   - **Network security groups** → Must list **`shopsphere-bastion-nsg`**
3. Click the **Oracle Cloud Agent** tab on the instance page and wait until **Bastion** plugin status shows **Running** *(usually 2–4 minutes after first boot)*.

✅ **Verify:** `shopsphere-admin-vm` is **Running**, has a Private IP in `10.0.5.0/24`, has **no Public IP**, has `shopsphere-bastion-nsg` attached, and the **Bastion** Cloud Agent plugin shows **Running**.

---

## 5. Connect from Your Laptop to the Private Linux Access Server

You have **two ways** to connect from your laptop to `shopsphere-admin-vm` through `shopspherebastion`. Use **Method A** whenever the Bastion plugin is **Running** (fastest & cleanest), or **Method B** if the Bastion plugin is unavailable or you also want to forward local ports.

### 5.1 Load Your Node Key into Your Laptop's SSH Agent (Do This First!)

Loading `shopsphere_node` into your laptop's local `ssh-agent` lets you jump from `shopsphere-admin-vm` into **every remaining server** with **zero private keys ever copied onto `shopsphere-admin-vm`**:

```bash
# Run on your laptop
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/shopsphere_node
ssh-add -l
```

Expected: `ssh-add -l` lists your `shopsphere-node-access` key fingerprint.

---

### 5.2 Method A (Recommended) — OCI Bastion Managed SSH Session

#### Step 1: Create the Session in OCI Console
1. Go to **Identity & Security → Bastion** (compartment `shopsphere-network`) → click **`shopspherebastion`**.
2. Click **Create session**:

| Field | Value |
|---|---|
| **Session type** | **Managed SSH session** |
| **Session name** | `admin-vm-ssh` |
| **Username** | `opc` *(Oracle Linux)* **or** `ubuntu` *(Ubuntu)* |
| **Compute instance** | `shopsphere-admin-vm` *(in `shopsphere-network`)* |
| **Add SSH key** | Paste **`~/.ssh/shopsphere_bastion.pub`** |
| **Maximum session TTL** | `180` minutes *(or `60` minutes for tighter security)* |

3. Click **Create session** and wait ~15 seconds for state to turn **Active**.

#### Step 2: Copy the SSH Command and Connect with Agent Forwarding (`-A`)
1. On the active session row, click the **three dots (⋮)** → **Copy SSH command**.
2. Replace `<privateKey>` with `~/.ssh/shopsphere_bastion` AND add **`-A`** (so your laptop's `ssh-agent` with `shopsphere_node` is forwarded securely to `shopsphere-admin-vm`):

```bash
# Run on your laptop (replace <SESSION_OCID>, <region>, <USER>, and <ADMIN_VM_PRIVATE_IP>)
ssh -A \
  -i ~/.ssh/shopsphere_bastion \
  -o ProxyCommand="ssh -i ~/.ssh/shopsphere_bastion -W %h:%p -p 22 <SESSION_OCID>@host.bastion.<region>.oci.oraclecloud.com" \
  -p 22 <USER>@<ADMIN_VM_PRIVATE_IP>
```

> **Wait — why does Managed SSH use `shopsphere_bastion` for both hops?** OCI Managed SSH automatically injects the session's public key (`shopsphere_bastion.pub`) temporarily into `shopsphere-admin-vm` via the Bastion Cloud Agent plugin for the lifetime of the session, and removes it when the session expires! Meanwhile, **`-A`** forwards your loaded `shopsphere_node` key in memory so you can immediately SSH from `shopsphere-admin-vm` to all remaining servers.

---

### 5.3 Method B (Universal Fallback) — OCI Bastion SSH Port Forwarding Session

Use this if the Oracle Cloud Agent Bastion plugin isn't running yet, or if you want to connect using `shopsphere_node` directly.

#### Step 1: Create Port-Forwarding Session in OCI Console
1. **Identity & Security → Bastion → `shopspherebastion` → Create session**:

| Field | Value |
|---|---|
| **Session type** | **SSH port forwarding session** |
| **Session name** | `admin-vm-pf-22` |
| **Connect to the target host by using** | **IP address** |
| **IP address** | `<ADMIN_VM_PRIVATE_IP>` *(e.g. `10.0.5.10`)* |
| **Port** | `22` |
| **Add SSH key** | Paste **`~/.ssh/shopsphere_bastion.pub`** |
| **Maximum session TTL** | `180` minutes |

2. Click **Create session** → wait until **Active** → copy the SSH command.

#### Step 2: Open the Tunnel (Terminal 1 on Laptop)

```bash
# Terminal 1 — keeps the encrypted tunnel open to port 22 of shopsphere-admin-vm
ssh -i ~/.ssh/shopsphere_bastion -N \
  -L 2222:<ADMIN_VM_PRIVATE_IP>:22 \
  -p 22 <SESSION_OCID>@host.bastion.<region>.oci.oraclecloud.com
```

*(Terminal 1 stays silent while connected — leave it running.)*

#### Step 3: SSH into `shopsphere-admin-vm` (Terminal 2 on Laptop)

```bash
# Terminal 2 — connects to shopsphere-admin-vm using shopsphere_node + forwards agent (-A)
ssh -A -i ~/.ssh/shopsphere_node -p 2222 <USER>@127.0.0.1
```

*(If modern OpenSSH rejects an RSA key with `Permission denied`, add `-o PubkeyAcceptedAlgorithms=+ssh-rsa` to the `ssh` command.)*

---

### 5.4 Method C (Zero-Tunnel OCI Console Alternative) — OCI Cloud Shell Private Network

If your local Wi-Fi/corporate firewall blocks outbound port `22` or you want **zero Bastion tunnels**:

1. In the OCI Console top-right bar, click **`>_` (Developer tools → Cloud Shell)**.
2. In the Cloud Shell toolbar, click **Network → Private network setup**.
3. Select:
   - **VCN:** `shopsphere-vcn` (compartment `shopsphere-network`)
   - **Subnet:** `shopsphere-bastion-subnet` (`10.0.5.0/24`)
   - **Network security group:** `shopsphere-bastion-nsg`
4. Click **Use as active network**. Once connected, Cloud Shell sits directly inside your private VCN — SSH directly to `shopsphere-admin-vm` or any private server without creating a Bastion session:
   ```bash
   ssh -i ~/.ssh/shopsphere_node <USER>@<ADMIN_VM_PRIVATE_IP>
   ```

---

### 5.5 Verify You Are Inside the Private Linux Access Server

Once logged into `shopsphere-admin-vm`, run:

```bash
hostname
hostname -I
curl -s https://ifconfig.me && echo
ssh-add -l
```

Expected results:
- `hostname` → `shopsphere-admin-vm`
- `hostname -I` → your private IP in `10.0.5.0/24` (e.g., `10.0.5.10`)
- `curl -s https://ifconfig.me` → the **NAT Gateway's** public IP (proving outbound internet goes through NAT, and the VM itself has no public IP)
- `ssh-add -l` → shows your `shopsphere-node-access` key forwarded in memory from your laptop!

✅ **Verify:** You have an interactive shell on `shopsphere-admin-vm`, outbound HTTPS works via NAT, and `ssh-add -l` shows your forwarded key.

---

## 6. Install the Admin Toolkit on the Private Linux Access Server

Run these commands **inside `shopsphere-admin-vm`** so this single server can administer every OCI service, Kubernetes cluster, database, and Linux host in ShopSphere.

### 6.1 Base Utilities (`git`, `jq`, `tmux`, `nc`, `dnsutils`)

**If you chose Oracle Linux 9 (`opc`):**

```bash
sudo dnf update -y
sudo dnf install -y git curl jq tmux nmap-ncat bind-utils unzip tar
```

**If you chose Ubuntu 24.04 (`ubuntu`):**

```bash
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install -y git curl jq tmux netcat-openbsd dnsutils unzip tar ca-certificates gnupg
```

### 6.2 Install OCI CLI

**Oracle Linux 9:**

```bash
sudo dnf install -y python3-oci-cli
oci --version
```

**Ubuntu 24.04:**

```bash
bash -c "$(curl -L https://raw.githubusercontent.com/oracle/oci-cli/master/scripts/install/install.sh)" -- --accept-all-defaults
exec -l $SHELL
oci --version
```

### 6.3 Install `kubectl` and `helm` (For Phase 4–12 OKE)

Auto-detects ARM64 (`A1.Flex`) or AMD64 (`E4.Flex` / `E2.1.Micro`) automatically:

```bash
ARCH=$(uname -m)
[ "$ARCH" = "x86_64" ] && K8S_ARCH="amd64" || K8S_ARCH="arm64"

# Install kubectl (latest stable)
K8S_VER=$(curl -L -s https://dl.k8s.io/release/stable.txt)
curl -LO "https://dl.k8s.io/release/${K8S_VER}/bin/linux/${K8S_ARCH}/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm -f kubectl

# Install Helm
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify
kubectl version --client
helm version
```

### 6.4 Install MySQL Client (For Phase 6 MySQL HeatWave)

**Oracle Linux 9:**

```bash
sudo dnf install -y mysql
mysql --version
```

**Ubuntu 24.04:**

```bash
sudo apt-get install -y mysql-client
mysql --version
```

### 6.5 (Optional, Recommended) Enable Instance Principal Auth for OCI CLI

Instead of storing OCI API keys on `shopsphere-admin-vm`, let OCI authenticate the VM directly by its OCID:

1. In OCI Console → **Identity & Security → Domains → Default → Dynamic groups → Create dynamic group**:
   - **Name:** `shopsphere-admin-vm-dg`
   - **Matching rule:**
     ```text
     ALL {instance.id = '<ADMIN_VM_OCID>'}
     ```
2. Add least-privilege IAM policies in **`Shopsphere`** compartment (adjust to only what you need):
   ```text
   Allow dynamic-group shopsphere-admin-vm-dg to read cluster-family in compartment shopsphere-platform
   Allow dynamic-group shopsphere-admin-vm-dg to use cluster-family in compartment shopsphere-platform
   Allow dynamic-group shopsphere-admin-vm-dg to read virtual-network-family in compartment shopsphere-network
   Allow dynamic-group shopsphere-admin-vm-dg to read instance-family in compartment Shopsphere
   ```
3. Test on `shopsphere-admin-vm`:
   ```bash
   export OCI_CLI_AUTH=instance_principal
   echo 'export OCI_CLI_AUTH=instance_principal' >> ~/.bashrc
   oci iam region-subscription list --auth instance_principal
   ```

✅ **Verify:** `oci --version`, `kubectl version --client`, `helm version`, `mysql --version`, and `tmux -V` all succeed on `shopsphere-admin-vm`.

---

## 7. Connect to All Remaining Private Servers Through This Bastion Server

Now that `shopsphere-admin-vm` is running inside `shopsphere-vcn`, here is **exactly how to connect to every other private server and service** through it.

---

### 7.1 Connect to Any Other Private Linux Server or OKE Worker Node (SSH)

**Prerequisite on every target server:**
1. The target server has your **`~/.ssh/shopsphere_node.pub`** public key installed.
2. The target server's NSG allows **Ingress TCP `22`** from **`shopsphere-bastion-nsg`** (already configured on `shopsphere-oke-worker-nsg` in Phase 2!).

#### Option 1 — Simple Direct SSH from Inside `shopsphere-admin-vm` (Everyday Workflow)

Once you are logged into `shopsphere-admin-vm` (using `-A` from Section 5):

```bash
# 1. Verify your laptop's forwarded key is available (zero private keys stored on disk!)
ssh-add -l

# 2. Connect directly to any private Linux server or OKE worker node by Private IP:
ssh opc@10.0.2.15          # Example: OKE worker node (Oracle Linux uses 'opc')
# or
ssh ubuntu@10.0.2.25       # Example: Private Ubuntu app server (uses 'ubuntu')
```

> **Tip — Create Short Aliases inside `shopsphere-admin-vm`:**
> Create `~/.ssh/config` on `shopsphere-admin-vm` (contains ONLY hostnames and private IPs — NO private keys!):
> ```sshconfig
> Host worker-1
>     HostName 10.0.2.15
>     User opc
>
> Host worker-2
>     HostName 10.0.2.16
>     User opc
>
> Host app-vm-1
>     HostName 10.0.2.25
>     User ubuntu
> ```
> Run `chmod 600 ~/.ssh/config`. Now from inside `shopsphere-admin-vm`, simply type:
> ```bash
> ssh worker-1
> ssh app-vm-1
> ```

#### Option 2 — One-Command Jump Directly from Your Laptop (`ProxyJump`)

If you want to SSH straight from your laptop into a private target server in **one command** (using your active Method B port-forwarding tunnel on `127.0.0.1:2222`), add this to **`~/.ssh/config` on your laptop**:

```sshconfig
# Your Private Linux Access Server (via active OCI Bastion tunnel on port 2222)
Host shopsphere-admin
    HostName 127.0.0.1
    Port 2222
    User opc
    IdentityFile ~/.ssh/shopsphere_node
    IdentitiesOnly yes
    StrictHostKeyChecking accept-new

# Example Remaining Private Server #1 (OKE Worker Node)
Host worker-1
    HostName 10.0.2.15
    User opc
    ProxyJump shopsphere-admin
    IdentityFile ~/.ssh/shopsphere_node
    IdentitiesOnly yes

# Example Remaining Private Server #2 (Private App/DB Linux Server)
Host app-vm-1
    HostName 10.0.2.25
    User ubuntu
    ProxyJump shopsphere-admin
    IdentityFile ~/.ssh/shopsphere_node
    IdentitiesOnly yes
```

Now from your laptop terminal, a single command hops securely `Laptop → OCI Bastion → shopsphere-admin-vm → Target Server` without even needing `-A`:

```bash
ssh worker-1
ssh app-vm-1
```

#### Option 3 — Copy Files (`scp`) to Any Private Server Through `shopsphere-admin-vm`

Using the laptop `~/.ssh/config` above:

```bash
# Copy a local file directly to a private target server through shopsphere-admin-vm
scp ./my-config.yaml worker-1:/tmp/my-config.yaml

# Download logs from a private target server back to your laptop
scp worker-1:/var/log/messages ./worker-1-messages.log
```

---

### 7.2 Connect to the Private OKE Kubernetes Cluster (`10.0.3.x:6443`)

Because `shopsphere-admin-vm` is **already inside `shopsphere-vcn`** and attached to **`shopsphere-bastion-nsg`** (which has Egress TCP `6443` → `shopsphere-oke-api-nsg`), you do **not** need a separate Kubernetes API tunnel once you are on `shopsphere-admin-vm`!

Run directly inside `shopsphere-admin-vm` (after completing Phase 4):

```bash
# Generate kubeconfig pointing directly at the Private OKE API endpoint
oci ce cluster create-kubeconfig \
  --cluster-id <CLUSTER_OCID> \
  --file $HOME/.kube/config \
  --region <region> \
  --token-version 2.0.0 \
  --kube-endpoint PRIVATE_ENDPOINT \
  --auth instance_principal

chmod 600 ~/.kube/config

# Manage the entire cluster directly from shopsphere-admin-vm!
kubectl get nodes -o wide
kubectl get pods -A
helm list -A
```

---

### 7.3 Connect to Private MySQL HeatWave (`10.0.4.x:3306`)

Because `shopsphere-bastion-nsg` has Egress TCP `3306` → `shopsphere-database-nsg` (and `shopsphere-database-nsg` allows Ingress TCP `3306` from `shopsphere-bastion-nsg`), connect directly from `shopsphere-admin-vm` (after Phase 6):

```bash
mysql -h <MYSQL_PRIVATE_IP> -P 3306 -u admin -p --ssl-mode=REQUIRED
```

---

### 7.4 Open Private Web Dashboards (Argo CD / Grafana) in Your Laptop Browser

When you later deploy Argo CD (Phase 9) or Grafana (Phase 11) inside private OKE, forward their port to your laptop browser safely through `shopsphere-admin-vm`:

1. **Inside `shopsphere-admin-vm`:**
   ```bash
   kubectl port-forward svc/argocd-server -n argocd 8443:443
   ```
2. **In a new terminal on your laptop** (using Method B's `shopsphere-admin` entry):
   ```bash
   ssh -N -L 8443:127.0.0.1:8443 shopsphere-admin
   ```
3. Open `https://localhost:8443` in your laptop browser.

---

### 7.5 Keep Long Jobs Alive with `tmux`

OCI Bastion sessions expire after at most **3 hours**. Always start a `tmux` session on `shopsphere-admin-vm` before running long commands:

```bash
# Start (or re-attach to) your persistent admin session
tmux new -As shopsphere
```

If your Bastion session expires mid-task, just open a fresh Bastion session, log back into `shopsphere-admin-vm`, and run `tmux attach -t shopsphere` — everything is still right where you left it!

---

## 8. End-to-End Connectivity and Isolation Test

Verify that **routing through `shopsphere-admin-vm` works** and **direct internet access to private servers is blocked**.

### 8.1 Test Private Port Reachability from `shopsphere-admin-vm`

Run inside `shopsphere-admin-vm` against any target server you have created (for example, an OKE worker node in `10.0.2.x`, OKE API in `10.0.3.x`, MySQL in `10.0.4.x`, or a second private Linux VM):

```bash
# Check TCP 22 to another private Linux server / worker node
nc -zv -w 5 <TARGET_PRIVATE_IP> 22

# Check TCP 6443 to Private OKE API (after Phase 4)
nc -zv -w 5 <API_PRIVATE_IP> 6443

# Check TCP 3306 to Private MySQL HeatWave (after Phase 6)
nc -zv -w 5 <MYSQL_PRIVATE_IP> 3306
```

Expected: `Connection to <IP> <PORT> port [tcp/*] succeeded!`

### 8.2 Test Real Multi-Hop Login & Private Identity

From inside `shopsphere-admin-vm`:

```bash
ssh <TARGET_USER>@<TARGET_PRIVATE_IP> 'hostname && hostname -I && whoami'
```

Expected: prints the target server's hostname, its private IP (`10.0.2.x` etc.), and user — proving the hop `Laptop → OCI Bastion → shopsphere-admin-vm → Target Server` works cleanly.

### 8.3 Negative Isolation Check (From Your Laptop)

Try to SSH directly to `shopsphere-admin-vm`'s private IP from your laptop without the Bastion:

```bash
ssh -o ConnectTimeout=5 <USER>@<ADMIN_VM_PRIVATE_IP>
```

Expected: **times out / unreachable** — confirming no public exposure exists.

✅ **Verify:** `nc -zv` succeeds from `shopsphere-admin-vm` to target private servers, SSH jump succeeds without storing private keys on `shopsphere-admin-vm`, and direct access from your laptop fails.

---

## 9. Security Hardening and Cost Control

### 9.1 Harden SSH on `shopsphere-admin-vm`

Run on `shopsphere-admin-vm`:

```bash
sudo tee /etc/ssh/sshd_config.d/99-shopsphere-hardening.conf > /dev/null <<'EOF'
PasswordAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
AllowAgentForwarding yes
AllowTcpForwarding yes
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
EOF

sudo sshd -t && sudo systemctl reload sshd
```

### 9.2 Confirm Zero Private Keys on `shopsphere-admin-vm`

```bash
ls -la ~/.ssh/
```

Expected: only `authorized_keys`, `known_hosts`, and optionally `config` (host aliases). **Never** `shopsphere_node` or `shopsphere_bastion` private keys!

### 9.3 Lock Down OCI Bastion Allowlist When Your IP Changes

Home/office ISP IPs change occasionally. When your IP changes:
1. Check new IP on your laptop: `curl -s https://ifconfig.me && echo`
2. OCI Console → **Identity & Security → Bastion → `shopspherebastion` → Edit** → replace the old `<OLD_IP>/32` with `<NEW_IP>/32`. Never put `0.0.0.0/0` in the allowlist.

### 9.4 Cost Control

- **`VM.Standard.A1.Flex` (1 OCPU, 6 GB)** and **`VM.Standard.E2.1.Micro`** are **OCI Always Free ($0/month)**.
- **OCI Managed Bastion (`shopspherebastion`)** is **free**.
- If you chose a paid shape (`VM.Standard.E4.Flex`), click **Stop** on `shopsphere-admin-vm` in OCI Console when you are not working (stopped VMs stop billing OCPU/RAM and keep their boot volume and installed tools intact).

---

## 10. Validation Checklist and Troubleshooting

### 10.1 Final Validation Checklist

| # | Check | Done |
|---|---|---|
| 1 | Two separate SSH keys exist on laptop (`shopsphere_bastion` and `shopsphere_node`) with `chmod 600` | ☐ |
| 2 | `shopsphere-admin-vm` is **Running** in `shopsphere-bastion-subnet` (`10.0.5.0/24`) with **NO Public IP** | ☐ |
| 3 | `shopsphere-bastion-nsg` is attached to `shopsphere-admin-vm` with all 8 rules (including Ingress `10.0.5.0/24:22` and Egress NAT `443` + VCN `22`) | ☐ |
| 4 | Oracle Cloud Agent **Bastion** plugin is **Running** on `shopsphere-admin-vm` | ☐ |
| 5 | `shopspherebastion` CIDR allowlist contains **only** `<YOUR_IP>/32` | ☐ |
| 6 | Connected from laptop → `shopspherebastion` → `shopsphere-admin-vm` successfully | ☐ |
| 7 | `curl -s https://ifconfig.me` on `shopsphere-admin-vm` returns the **NAT Gateway** public IP | ☐ |
| 8 | Admin tools (`oci`, `kubectl`, `helm`, `mysql`, `git`, `jq`, `tmux`) installed and verified on `shopsphere-admin-vm` | ☐ |
| 9 | Connected from `shopsphere-admin-vm` to a remaining private server via SSH (or `kubectl`/`mysql`) with **zero private keys stored on `shopsphere-admin-vm`** | ☐ |
| 10 | `sshd` hardened (`PasswordAuthentication no`, `PermitRootLogin no`) and OCIDs/IPs saved in `docs/phase0-notes.md` | ☐ |

### 10.2 Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| **Managed SSH session fails to create** ("Bastion plugin not enabled/running") | Cloud Agent Bastion plugin not checked or still starting | Open `shopsphere-admin-vm` → **Oracle Cloud Agent** tab → enable **Bastion** and wait 3–5 min. Meanwhile, use **Method B (Port Forwarding)** which works immediately |
| **SSH to `shopsphere-admin-vm` hangs / times out** | Missing Ingress rule `10.0.5.0/24 → TCP 22` on `shopsphere-bastion-nsg`, OR NSG not attached to VNIC | Attach `shopsphere-bastion-nsg` to `shopsphere-admin-vm`'s primary VNIC and add Ingress CIDR `10.0.5.0/24` TCP `22` |
| **Bastion rejects connection immediately** | Your laptop's public IP changed | Run `curl -s ifconfig.me` on your laptop and update `shopspherebastion` CIDR allowlist to `<NEW_IP>/32` |
| **`Permission denied (publickey)` on `shopsphere-admin-vm`** | Wrong SSH username (`opc` vs `ubuntu`) or wrong key file | Use `opc` for Oracle Linux, `ubuntu` for Ubuntu. For Managed SSH use `shopsphere_bastion`; for Port Forwarding tunnel step 2 use `shopsphere_node` |
| **`Permission denied (publickey)` when jumping from `shopsphere-admin-vm` to a remaining server** | Forgot `ssh-add ~/.ssh/shopsphere_node` or forgot `-A`, OR target server lacks `shopsphere_node.pub` | Run `ssh-add -l` on `shopsphere-admin-vm` (if empty, reconnect with `-A` after running `ssh-add` on laptop) and verify target server has `shopsphere_node.pub` |
| **SSH from `shopsphere-admin-vm` to another private server times out** | Target server's NSG is missing Ingress TCP `22` from `shopsphere-bastion-nsg`, OR `shopsphere-bastion-nsg` is missing Egress TCP `22` | Add **Ingress NSG `shopsphere-bastion-nsg` TCP `22`** to the target server's NSG and verify Rule #8 on `shopsphere-bastion-nsg` |
| **`dnf update` or `apt-get update` hangs on `shopsphere-admin-vm`** | Missing NAT route or missing Egress `0.0.0.0/0` TCP `443`/`80` on `shopsphere-bastion-nsg` | Check `shopsphere-private-rt` has `0.0.0.0/0 → shopsphere-nat` and add Rules #6 & #7 to `shopsphere-bastion-nsg` |
| **`oci` CLI says `NotAuthenticated`** | Instance Principal dynamic group/policy missing or `OCI_CLI_AUTH` not exported | Confirm `shopsphere-admin-vm-dg` matches exact `ADMIN_VM_OCID` and run `export OCI_CLI_AUTH=instance_principal` |

---

## Phase 0 Completion Target

✅ You now have **one hardened Private Linux Access Server (`shopsphere-admin-vm`)** with **zero public IP exposure**, reachable exclusively through **OCI Managed Bastion (`shopspherebastion`)**, pre-loaded with all CLI tools, and ready to connect securely to **every remaining private server, OKE node, Kubernetes API, and MySQL database** across Phases 1–12.

*Next: Continue to **[Phase 1](./Phase-1.md)** (if starting from scratch) or **[Phase 4](./Phase-4.md)** (if Phases 1–3 are already built).*
