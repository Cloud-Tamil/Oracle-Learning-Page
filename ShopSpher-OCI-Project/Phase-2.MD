# Phase 2 (Manual) – Common Private Linux Access Server (`shopsphere-admin-vm`)

Build **one central Private Linux Access Server (`shopsphere-admin-vm`)** from scratch in exact OCI Console click order, with **zero public IP exposure**, and use it as your single common entry point to connect securely to **every remaining private server** in ShopSphere.

> **Using this with Phase 0 & Phase 2:**
> - All resource names below (`shopsphere-network`, `shopsphere-vcn`, `shopsphere-nat`, `shopsphere-sgw`, `shopsphere-private-rt`, `shopsphere-private-sl`, `shopsphere-bastion-subnet`, `shopsphere-bastion-nsg`, `shopspherebastion`) match **Phase 0** and **Phase 2** exactly — zero renaming or rework later.
> - If you already created any resource in **Phase 0** or **Phase 2**, simply verify it matches and skip to the next step.
> - **Region:** Use one region for everything (example: `ap-mumbai-1`). Replace `<region>` below with yours.

---

## Table of Contents

1. [Build Order at a Glance](#1-build-order-at-a-glance)
2. [Part A — Laptop: SSH Keys and IPv4](#2-part-a--laptop-ssh-keys-and-ipv4)
3. [Part B — Compartment (`shopsphere-network`)](#3-part-b--compartment-shopsphere-network)
4. [Part C — Network: VCN, Gateways, Route Table, Locked-Down Security List & Private Subnet](#4-part-c--network-vcn-gateways-route-table-locked-down-security-list--private-subnet)
5. [Part D — Network Security Group (`shopsphere-bastion-nsg`) & Rules](#5-part-d--network-security-group-shopsphere-bastion-nsg--rules)
6. [Part E — OCI Bastion Service (`shopspherebastion`)](#6-part-e--oci-bastion-service-shopspherebastion)
7. [Part F — Create `shopsphere-admin-vm` (No Public IP)](#7-part-f--create-shopsphere-admin-vm-no-public-ip)
8. [Part G — Connect from Your Laptop (SSH Tunnel + Cloud Shell Backup)](#8-part-g--connect-from-your-laptop-ssh-tunnel--cloud-shell-backup)
9. [Part H — Configure the Admin VM (Inside the VM)](#9-part-h--configure-the-admin-vm-inside-the-vm)
10. [Part I — Connect to Every Remaining Private Server Through This VM](#10-part-i--connect-to-every-remaining-private-server-through-this-vm)
11. [Part J — Harden, Verify & Troubleshooting](#11-part-j--harden-verify--troubleshooting)

---

## 1. Build Order at a Glance

```text
Your Laptop (SSH private keys stay ONLY here — never copied to any server)
   │  Allowed only from <YOUR_IPV4>/32
   ▼
[ OCI Managed Bastion: shopspherebastion ]   (Free, ephemeral ≤ 3h session)
   │  Private endpoint inside 10.0.5.0/24
   ▼
┌───────────────────────────────────────────────────────────────────┐
│  shopsphere-admin-vm  (Common Private Linux Access Server)        │
│  Compartment   : shopsphere-network                               │
│  Subnet        : shopsphere-bastion-subnet (10.0.5.0/24, PRIVATE) │
│  Security List : shopsphere-private-sl (empty / locked down)      │
│  NSG           : shopsphere-bastion-nsg (controls all traffic)    │
│  Public IP     : NONE                                             │
└──────┬──────────────────┬──────────────────┬──────────────────────┘
       │ TCP 22           │ TCP 22           │ TCP 6443 / TCP 3306
       ▼                  ▼                  ▼
  OKE Worker Nodes   Any Private Linux   Private OKE API (10.0.3.x)
  (10.0.2.x)         App / DB Servers    Private MySQL   (10.0.4.x)
```

| Part | What You Build | Where |
|---|---|---|
| **A** | SSH keys + laptop IPv4 | Laptop |
| **B** | Compartment `shopsphere-network` (under `Shopsphere`) | OCI Console |
| **C** | `shopsphere-vcn`, `shopsphere-nat`, `shopsphere-sgw`, `shopsphere-private-rt`, locked-down `shopsphere-private-sl`, `shopsphere-bastion-subnet` | OCI Console |
| **D** | `shopsphere-bastion-nsg` + exact stateful rules | OCI Console |
| **E** | OCI Managed Bastion `shopspherebastion` | OCI Console |
| **F** | Private VM `shopsphere-admin-vm` (no public IP) | OCI Console |
| **G** | Connect via Bastion Port Forwarding (or Cloud Shell Private Network) | Laptop |
| **H** | Configure `tmux`, `nc`, and SSH host aliases | Inside VM |
| **I** | Connect to any remaining private server, OKE API, or MySQL | OCI Console + VM |
| **J** | Harden `sshd`, verify isolation, and troubleshoot | VM / Laptop |

---

## 2. Part A — Laptop: SSH Keys and IPv4

Run on your **laptop only**.

### A1. Create the SSH folder

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

### A2. Create two separate RSA 4096 keys

- **`shopsphere_bastion`** — used **only** for OCI Bastion sessions.
- **`shopsphere_node`** — installed on **`shopsphere-admin-vm`** and **every remaining private server / OKE worker node**.

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/shopsphere_bastion -C "shopsphere-bastion-session"
ssh-keygen -t rsa -b 4096 -f ~/.ssh/shopsphere_node -C "shopsphere-node-access"
```

Enter a **strong passphrase** when prompted (never leave admin SSH keys unencrypted — `ssh-add` caches your passphrase for the whole session).

### A3. Lock file permissions

```bash
chmod 600 ~/.ssh/shopsphere_bastion ~/.ssh/shopsphere_node
chmod 644 ~/.ssh/shopsphere_bastion.pub ~/.ssh/shopsphere_node.pub
```

### A4. Record your public IPv4 address

```bash
curl -4 -s https://ifconfig.me && echo
```

Write it down as `<YOUR_IPV4>`. Always use **`-4`** (OCI Bastion allowlists require **IPv4** `/32`, not IPv6).

✅ **Verify:** `stat -c "%a %n" ~/.ssh/shopsphere_bastion ~/.ssh/shopsphere_node` prints `600` for both files, and you have `<YOUR_IPV4>`.

---

## 3. Part B — Compartment (`shopsphere-network`)

*(Skip if you already created `Shopsphere → shopsphere-network` in Phase 0.)*

1. OCI Console → **Menu (☰) → Identity & Security → Compartments**.
2. Confirm parent compartment **`Shopsphere`** exists (create it under `root` if not).
3. Click **`Shopsphere`** → click **Create compartment**:
   - **Name:** `shopsphere-network`
   - **Description:** `ShopSphere networking and bastion access`
   - **Parent compartment:** **`Shopsphere`** *(keep under `Shopsphere`, not root, so Phase 0 budgets, tags, and admin policies apply)*
4. Click **Create compartment**.

✅ **Verify:** `shopsphere-network` appears as **Active** under `Shopsphere`.

---

## 4. Part C — Network: VCN, Gateways, Route Table, Locked-Down Security List & Private Subnet

> Set the **Compartment** dropdown (left sidebar) to **`shopsphere-network`** on every screen below. *(Skip any item already created in Phase 2.)*

### C1. Create the VCN

1. **Menu (☰) → Networking → Virtual cloud networks → Create VCN** *(do **not** use the VCN Wizard)*.
2. Enter:
   - **Name:** `shopsphere-vcn`
   - **Compartment:** `shopsphere-network`
   - **IPv4 CIDR blocks:** `10.0.0.0/16`
   - **Use DNS hostnames in this VCN:** ✅ Enabled
   - **DNS label:** `shopsphere` *(cannot be changed later — matches Phase 2)*
3. Click **Create VCN**.

### C2. Create the NAT Gateway (Outbound internet for private servers)

1. Open `shopsphere-vcn` → **NAT Gateways** → **Create NAT Gateway**.
2. **Name:** `shopsphere-nat` | **Compartment:** `shopsphere-network` | **Public IP address:** *Ephemeral* → **Create**.

### C3. Create the Service Gateway (Private route to Oracle services)

1. `shopsphere-vcn` → **Service Gateways** → **Create Service Gateway**.
2. **Name:** `shopsphere-sgw` | **Compartment:** `shopsphere-network`.
3. **Services:** Select **All `<region>` Services In Oracle Services Network** → **Create**.

### C4. Create the Private Route Table (`shopsphere-private-rt`)

1. `shopsphere-vcn` → **Route Tables** → **Create Route Table**.
2. **Name:** `shopsphere-private-rt` | **Compartment:** `shopsphere-network`.
3. Add **both** route rules:
   - **Rule 1:** Target type = **NAT Gateway**, Destination CIDR = `0.0.0.0/0`, Target = **`shopsphere-nat`**
   - **Rule 2:** Click **+ Another Route Rule** → Target type = **Service Gateway**, Destination service = **All `<region>` Services In Oracle Services Network**, Target = **`shopsphere-sgw`**
4. Click **Create**. *(OCI allows both rules together — longest-prefix matching sends Oracle traffic over `shopsphere-sgw` and everything else over `shopsphere-nat`.)*

### C5. Create a Locked-Down Empty Security List (`shopsphere-private-sl`) — Critical!

> **Why you MUST NOT use the Default Security List:** In OCI, Security Lists and NSGs are **additive (union)**. The Default Security List automatically allows **`Ingress 0.0.0.0/0 TCP 22`** and **`Egress 0.0.0.0/0 ALL`**, which would completely bypass your NSG firewall rules! Always attach an **empty** custom Security List so your NSG (`shopsphere-bastion-nsg`) is the true firewall.

1. `shopsphere-vcn` → **Security Lists** → **Create Security List**.
2. **Name:** `shopsphere-private-sl` | **Compartment:** `shopsphere-network`.
3. Leave **Ingress Rules** empty (0 rules) and **Egress Rules** empty (0 rules).
4. Click **Create Security List**.

### C6. Create the Private Subnet (`shopsphere-bastion-subnet`)

1. `shopsphere-vcn` → **Subnets** → **Create Subnet**.
2. Enter:
   - **Name:** `shopsphere-bastion-subnet`
   - **Compartment:** `shopsphere-network`
   - **Subnet type:** Regional
   - **IPv4 CIDR block:** `10.0.5.0/24`
   - **Route table:** **`shopsphere-private-rt`**
   - **Subnet access:** ✅ **Private subnet** *(critical)*
   - **Security lists:** Select **`shopsphere-private-sl`** *(remove Default Security List!)*
3. Click **Create Subnet**.

✅ **Verify:** `shopsphere-bastion-subnet` is **Private**, CIDR `10.0.5.0/24`, Route Table `shopsphere-private-rt`, Security List **`shopsphere-private-sl`** (0 rules).

---

## 5. Part D — Network Security Group (`shopsphere-bastion-nsg`) & Rules

### D1. Create the NSG

1. `shopsphere-vcn` → **Network Security Groups** → **Create Network Security Group**.
2. **Name:** `shopsphere-bastion-nsg` | **Compartment:** `shopsphere-network` → **Next** → **Create**.

### D2. Add the 5 Core Stateful Rules Now

Open `shopsphere-bastion-nsg` → **Security Rules** → **Add Rules**. Keep **Stateless** unchecked (stateful) and **Source port range** blank (All) for every rule:

| # | Direction | Source/Dest Type | Source / Destination | Protocol | Dest Port | Description |
|---|---|---|---|---|---|---|
| **1** | **Ingress** | CIDR | **`10.0.5.0/24`** | TCP | **`22`** | **Required:** OCI Bastion (`shopspherebastion`) → `shopsphere-admin-vm` |
| **2** | Egress | Service | `All <region> Services In Oracle Services Network` | TCP | `443` | OCI services & Oracle Linux updates via Service Gateway |
| **3** | Egress | CIDR | `0.0.0.0/0` | TCP | `443` | Outbound HTTPS packages/tools via NAT Gateway |
| **4** | Egress | CIDR | `0.0.0.0/0` | TCP | `80` | Outbound HTTP mirrors (needed for Ubuntu `apt`) |
| **5** | Egress | CIDR | **`10.0.0.0/16`** | TCP | **`22`** | SSH from `shopsphere-admin-vm` to **any private Linux server** in VCN |

### D3. Additional Rules (Once Phase 2 NSGs Exist)

Add these **3 egress rules** to `shopsphere-bastion-nsg` when the Phase 2 NSGs exist:

| # | Direction | Destination Type | Destination NSG | Protocol | Port |
|---|---|---|---|---|---|
| 6 | Egress | NSG | `shopsphere-oke-api-nsg` | TCP | `6443` |
| 7 | Egress | NSG | `shopsphere-oke-worker-nsg` | TCP | `22` |
| 8 | Egress | NSG | `shopsphere-database-nsg` | TCP | `3306` |

And on each target NSG, verify **one ingress rule** with Source Type = **Network security group** → **`shopsphere-bastion-nsg`**:

| Target NSG | Protocol | Port |
|---|---|---|
| `shopsphere-oke-worker-nsg` | TCP | `22` |
| `shopsphere-oke-api-nsg` | TCP | `6443` |
| `shopsphere-database-nsg` | TCP | `3306` |
| *Any custom private Linux server NSG* | TCP | `22` |

✅ **Verify:** `shopsphere-bastion-nsg` has Rules #1–#5 (plus #6–#8 once Phase 2 NSGs exist) and **zero** ingress rules from `0.0.0.0/0`.

---

## 6. Part E — OCI Bastion Service (`shopspherebastion`)

1. **Menu (☰) → Identity & Security → Bastion**.
2. Set **Compartment** to **`shopsphere-network`** → click **Create bastion**.
3. Enter:
   - **Bastion name:** `shopspherebastion` *(alphanumeric only — OCI rejects hyphens)*
   - **Target virtual cloud network:** `shopsphere-vcn`
   - **Target subnet:** `shopsphere-bastion-subnet` (`10.0.5.0/24`)
   - **CIDR block allowlist:** `<YOUR_IPV4>/32`
4. Click **Create bastion** and wait until State is **Active**.

✅ **Verify:** `shopspherebastion` is **Active** and CIDR allowlist shows only `<YOUR_IPV4>/32`.

---

## 7. Part F — Create `shopsphere-admin-vm` (No Public IP)

1. **Menu (☰) → Compute → Instances**.
2. Set **Compartment** to **`shopsphere-network`** → click **Create instance**.
3. Fill in every section:
   - **Name:** `shopsphere-admin-vm` | **Compartment:** `shopsphere-network`
   - **Placement:** Pick any available Availability Domain.
   - **Image and shape → Edit:**
     - **Image:** **Oracle Linux 9** *(SSH user `opc` — recommended)* **or** **Ubuntu 24.04** *(SSH user `ubuntu`)*.
     - **Shape:** **`VM.Standard.A1.Flex`** (`1` OCPU, `6` GB RAM — Always Free $0). If *Out of capacity*, choose **`VM.Standard.E2.1.Micro`** (Always Free $0).
   - **Primary VNIC Information (Networking) → Edit:**
     - **Primary network:** Select existing VCN → **`shopsphere-vcn`**
     - **Subnet:** **`shopsphere-bastion-subnet`** (`10.0.5.0/24`, Private)
     - **Private IPv4 address:** Automatically assign *(or manually set `10.0.5.10`)*
     - **Public IPv4 address:** **Do not assign a public IPv4 address** *(greyed out on private subnet)*
     - ✅ **Use network security groups to control traffic** → select **`shopsphere-bastion-nsg`**
   - **Add SSH keys → Paste public keys:** Paste full output of `cat ~/.ssh/shopsphere_node.pub` *(do NOT paste `shopsphere_bastion.pub`!)*.
   - **Show advanced options → Oracle Cloud Agent:** ✅ Check **Bastion** plugin.
   - **Show advanced options → Tags:** Add `shopsphere.environment = dev`, `shopsphere.owner`, `shopsphere.cost-center`.
4. Click **Create** and wait **2–4 minutes** until State is **Running**.
5. Record **`Private IP address`** as `<ADMIN_VM_PRIVATE_IP>` (e.g. `10.0.5.10`).

✅ **Verify:** State = **Running**, **Public IP** = blank (`—`), NSG = **`shopsphere-bastion-nsg`**, and under **Oracle Cloud Agent** tab the **Bastion** plugin becomes **Running**.

---

## 8. Part G — Connect from Your Laptop (SSH Tunnel + Cloud Shell Backup)

### G1. Load your server key into your laptop's SSH agent

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/shopsphere_node
ssh-add -l
```

### G2. Create a Port Forwarding session (Most Reliable)

1. **Identity & Security → Bastion → `shopspherebastion` → Sessions → Create session**.
2. Enter:
   - **Session type:** **SSH port forwarding session**
   - **Session name:** `admin-vm-22`
   - **Connect to target host by:** **IP address** → `<ADMIN_VM_PRIVATE_IP>`, **Port:** `22`
   - **Add SSH key:** Paste output of `cat ~/.ssh/shopsphere_bastion.pub`
   - **Session TTL:** `180` minutes
3. Click **Create session** → wait for **Active** → click **⋮ → Copy SSH command**.

### G3. Open the tunnel (Terminal 1 — leave running)

```bash
ssh -i ~/.ssh/shopsphere_bastion -N \
  -L 2222:<ADMIN_VM_PRIVATE_IP>:22 \
  -p 22 <SESSION_OCID>@host.bastion.<region>.oci.oraclecloud.com
```

Type `yes` on first host-key prompt. Silence afterward means the tunnel is active. *(If modern OpenSSH rejects RSA, add `-o PubkeyAcceptedAlgorithms=+ssh-rsa`.)*

### G4. Log in with Agent Forwarding (Terminal 2)

```bash
# Oracle Linux
ssh -A -i ~/.ssh/shopsphere_node -p 2222 opc@127.0.0.1

# Ubuntu
ssh -A -i ~/.ssh/shopsphere_node -p 2222 ubuntu@127.0.0.1
```

*(If modern OpenSSH prints `Permission denied (publickey)` with the right user and key, retry with `-o PubkeyAcceptedAlgorithms=+ssh-rsa`.)*

### G5. Zero-Tunnel Backup — OCI Cloud Shell Private Network

If your local Wi-Fi/corporate firewall blocks outbound port `22`:
1. Click **`>_` (Cloud Shell)** in the OCI Console top-right bar.
2. Click **Network → Private network setup** → select **`shopsphere-vcn`**, **`shopsphere-bastion-subnet`**, **`shopsphere-bastion-nsg`** → **Use as active network**.
3. SSH directly into `shopsphere-admin-vm` (no Bastion tunnel needed):
   ```bash
   ssh -i ~/.ssh/shopsphere_node opc@<ADMIN_VM_PRIVATE_IP>
   ```

✅ **Verify:** You have an interactive shell prompt inside `shopsphere-admin-vm`.

---

## 9. Part H — Configure the Admin VM (Inside the VM)

### H1. Confirm identity, NAT egress & SSH agent

```bash
hostname && hostname -I
curl -4 -s https://ifconfig.me && echo     # Must print NAT Gateway public IP
ssh-add -l                                  # Must list shopsphere-node-access
```

### H2. Install `tmux` and `nc`

```bash
# Oracle Linux 9
sudo dnf install -y tmux nmap-ncat

# Ubuntu 24.04
sudo apt-get update && sudo apt-get install -y tmux netcat-openbsd
```

### H3. Start a persistent `tmux` session

```bash
tmux new -As admin
```

If your 3-hour Bastion session expires later, reopen the tunnel and run `tmux new -As admin` to resume right where you left off.

### H4. Create short SSH aliases for remaining private servers

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cat <<'EOF' > ~/.ssh/config
Host worker-1
    HostName 10.0.2.15
    User opc

Host app-server-1
    HostName 10.0.2.25
    User ubuntu

Host db-server-1
    HostName 10.0.4.10
    User opc
EOF
chmod 600 ~/.ssh/config
```

*(Contains only hostnames and private IPs — zero private keys. Replace with your real IPs as you build each server.)*

---

## 10. Part I — Connect to Every Remaining Private Server Through This VM

### I1. Requirements for Every New Private Linux Server or OKE Node Pool

1. Paste **`~/.ssh/shopsphere_node.pub`** in **Add SSH keys** during creation.
2. Place it in a **private subnet** (locked-down `shopsphere-private-sl`) and attach an NSG with **Ingress → Source type NSG → `shopsphere-bastion-nsg` → TCP `22`**.

### I2. Connect from Inside `shopsphere-admin-vm`

```bash
nc -zv -w 5 <TARGET_PRIVATE_IP> 22
ssh worker-1                  # or: ssh <user>@<TARGET_PRIVATE_IP>
```

Because you logged in with `-A`, your laptop's `ssh-agent` authenticates you — **never** copy `shopsphere_node` onto `shopsphere-admin-vm`.

### I3. Optional: One-Command `ProxyJump` and `scp` Directly from Your Laptop

With Terminal 1's tunnel running on `127.0.0.1:2222`, add this to **`~/.ssh/config` on your laptop**:

```sshconfig
Host shopsphere-admin
    HostName 127.0.0.1
    Port 2222
    User opc
    IdentityFile ~/.ssh/shopsphere_node
    IdentitiesOnly yes
    StrictHostKeyChecking accept-new

Host worker-1
    HostName 10.0.2.15
    User opc
    ProxyJump shopsphere-admin
    IdentityFile ~/.ssh/shopsphere_node
    IdentitiesOnly yes
```

Now run `ssh worker-1` or `scp ./config.yaml worker-1:/tmp/` directly from your laptop.

### I4. Direct Private Access to OKE API & MySQL (Later Phases)

- **Phase 4 (Private OKE API, `10.0.3.x:6443`):** Run `kubectl` and `helm` directly from `shopsphere-admin-vm` (Rule #6).
- **Phase 6 (Private MySQL HeatWave, `10.0.4.x:3306`):** Run `mysql -h <DB_PRIVATE_IP> -P 3306 -u shopsphere_dba -p --ssl-mode=REQUIRED` directly from `shopsphere-admin-vm` (Rule #8).

---

## 11. Part J — Harden, Verify & Troubleshooting

### J1. Harden `sshd` on `shopsphere-admin-vm`

```bash
sudo tee /etc/ssh/sshd_config.d/99-shopsphere-hardening.conf > /dev/null <<'EOF'
PasswordAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
AllowAgentForwarding yes
AllowTcpForwarding yes
MaxAuthTries 6
ClientAliveInterval 300
ClientAliveCountMax 2
EOF

sudo sshd -t && (sudo systemctl reload sshd 2>/dev/null || sudo systemctl reload ssh)
```

Keep your current session open and test a **second** login before closing it.

### J2. Confirm Zero Private Keys on `shopsphere-admin-vm`

```bash
ls -la ~/.ssh/
```

Expected: only `authorized_keys`, `known_hosts`, and `config`. **No** `shopsphere_node` or `shopsphere_bastion`.

### J3. Negative Isolation Check (From Your Laptop, Without Tunnel)

```bash
ssh -o ConnectTimeout=5 opc@<ADMIN_VM_PRIVATE_IP>
```

Expected: **timeout** — proving `shopsphere-admin-vm` is strictly private.

### J4. Final Checklist

- [ ] Both RSA 4096 SSH key pairs created with passphrases and `chmod 600`
- [ ] `shopsphere-network` exists under `Shopsphere`
- [ ] `shopsphere-vcn` (`10.0.0.0/16`, DNS label `shopsphere`) with `shopsphere-nat` + `shopsphere-sgw`
- [ ] `shopsphere-private-rt` routes `0.0.0.0/0` → `shopsphere-nat` and Oracle Services → `shopsphere-sgw`
- [ ] `shopsphere-bastion-subnet` (`10.0.5.0/24`) is **Private** with **locked-down empty `shopsphere-private-sl`** (NOT Default Security List!)
- [ ] `shopsphere-bastion-nsg` has Rules #1–#5 (plus #6–#8 once Phase 2 NSGs exist) and no `0.0.0.0/0` ingress
- [ ] `shopspherebastion` Active with `<YOUR_IPV4>/32`
- [ ] `shopsphere-admin-vm` Running, no public IP, `shopsphere-bastion-nsg` attached, Bastion plugin enabled
- [ ] Tunnel + `-A` login works, `ssh-add -l` lists your key inside VM, `curl -4 ifconfig.me` returns NAT IP
- [ ] Zero private keys stored on VM and direct laptop SSH times out

### J5. Quick Troubleshooting

| Symptom | Fix |
|---|---|
| **Tunnel hangs or times out** | Run `curl -4 -s https://ifconfig.me` and update `shopspherebastion` allowlist to `<YOUR_IPV4>/32`; if Wi-Fi blocks port 22, use **Part G5 (OCI Cloud Shell Private Network)** |
| **`administratively prohibited` / connection closed after tunnel** | Missing NSG Rule #1 (`Ingress 10.0.5.0/24 → TCP 22`) on `shopsphere-bastion-nsg` or NSG not attached to VNIC |
| **`Permission denied (publickey)` on admin VM** | Check username (`opc` vs `ubuntu`) and key (`shopsphere_bastion` for Terminal 1, `shopsphere_node` for Terminal 2); retry with `-o PubkeyAcceptedAlgorithms=+ssh-rsa` |
| **`Permission denied` when jumping to remaining server** | Run `ssh-add ~/.ssh/shopsphere_node` on laptop, reconnect with `-A`, and verify target server has `shopsphere_node.pub` |
| **Jump to remaining server times out** | Target NSG missing Ingress from `shopsphere-bastion-nsg` TCP `22`, or Rule #5 (`Egress 10.0.0.0/16 TCP 22`) missing on `shopsphere-bastion-nsg` |
| **`dnf` / `apt` hangs** | `shopsphere-private-rt` missing NAT/SGW routes, or Egress Rules #2–#4 missing on `shopsphere-bastion-nsg` |
| **Session expired** | Create a new Bastion session (max 3 hours), reopen Terminal 1 tunnel, and run `tmux new -As admin` to resume |

---

*End of Phase 2 (Manual). Next: **[Phase 3](./Phase-3.md)** (add the remaining LB, OKE worker, OKE API & DB subnets/NSGs into `shopsphere-vcn`)
