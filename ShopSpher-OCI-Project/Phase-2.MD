# Phase 1 (Manual) – Common Private Linux Access Server (Bastion Hub for All Servers)

Build **one central Private Linux Access Server (`shopsphere-admin-vm`)** with **no public IP address** and use it as the **single common entry point** to connect securely to **every remaining private server** in OCI (Linux app servers, OKE worker nodes, private OKE API, and private MySQL HeatWave).

> **Execution Note:**
> - **Do Section 2 (SSH keys on your laptop)** right after **Phase 0** (OCI Account & Foundation).
> - **Do Sections 3–8 (create and use `shopsphere-admin-vm`)** right after **Phase 2** (once `shopsphere-vcn`, `shopsphere-bastion-subnet`, `shopsphere-bastion-nsg`, and `shopspherebastion` exist in `shopsphere-network`).

---

## Table of Contents

1. [Common Access Architecture](#1-common-access-architecture)
2. [Generate SSH Keys on Your Laptop](#2-generate-ssh-keys-on-your-laptop)
3. [Configure Exact NSG Rules in OCI Console](#3-configure-exact-nsg-rules-in-oci-console)
4. [Create the Common Access Server in OCI Console](#4-create-the-common-access-server-in-oci-console)
5. [Connect from Your Laptop to the Common Access Server](#5-connect-from-your-laptop-to-the-common-access-server)
6. [Connect to All Remaining Private Servers Through This Server](#6-connect-to-all-remaining-private-servers-through-this-server)
7. [Verify Connectivity and Harden SSH](#7-verify-connectivity-and-harden-ssh)
8. [Troubleshooting Common SSH Errors](#8-troubleshooting-common-ssh-errors)

---

## 1. Common Access Architecture

Not a single Linux server gets a public IP. Every server in your VCN accepts admin access **only** from `shopsphere-admin-vm` (via `shopsphere-bastion-nsg`):

```text
Your Laptop (SSH private keys stay ONLY here — never copied to any server)
   │  Allowed only from <YOUR_IPV4>/32
   ▼
[ OCI Managed Bastion: shopspherebastion ]   (Free, ephemeral session)
   │  Private endpoint in 10.0.5.0/24
   ▼
┌───────────────────────────────────────────────────────────────────┐
│  shopsphere-admin-vm  (Common Private Linux Access Server)        │
│  Compartment : shopsphere-network                                 │
│  Subnet      : shopsphere-bastion-subnet (10.0.5.0/24, PRIVATE)   │
│  NSG         : shopsphere-bastion-nsg                             │
│  Public IP   : NONE                                               │
└──────┬──────────────────┬──────────────────┬──────────────────────┘
       │ TCP 22           │ TCP 22           │ TCP 6443 / TCP 3306
       ▼                  ▼                  ▼
  OKE Worker Nodes   Any Private Linux   Private OKE API (10.0.3.x)
  (10.0.2.x)         App / DB Servers    Private MySQL   (10.0.4.x)
```

| Item | Standard Value |
|---|---|
| **Access server name** | `shopsphere-admin-vm` |
| **Compartment** | `shopsphere-network` |
| **VCN / Subnet** | `shopsphere-vcn` / `shopsphere-bastion-subnet` (`10.0.5.0/24`, Private) |
| **Attached NSG** | `shopsphere-bastion-nsg` |
| **Public IP** | **None** |
| **OCI Managed Bastion** | `shopspherebastion` *(no hyphen — OCI Bastion rejects hyphens)* |

---

## 2. Generate SSH Keys on Your Laptop

Run these commands **on your laptop** (never on a cloud VM). Use **two separate keys**:
- **`shopsphere_bastion`** — only for OCI Bastion session authentication.
- **`shopsphere_node`** — installed on **`shopsphere-admin-vm`** and on **every remaining private Linux server / OKE worker node**.

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh

# 1. Key for OCI Bastion sessions
ssh-keygen -t rsa -b 4096 -f ~/.ssh/shopsphere_bastion -C "shopsphere-bastion-session"

# 2. Common key for shopsphere-admin-vm AND all remaining private servers
ssh-keygen -t rsa -b 4096 -f ~/.ssh/shopsphere_node -C "shopsphere-node-access"

# Lock permissions
chmod 600 ~/.ssh/shopsphere_bastion ~/.ssh/shopsphere_node
chmod 644 ~/.ssh/shopsphere_bastion.pub ~/.ssh/shopsphere_node.pub
```

Check your **IPv4** address (required for OCI Bastion's CIDR allowlist):

```bash
curl -4 -s https://ifconfig.me && echo
```

Print the two **public** keys whenever OCI Console asks for them:

```bash
# Paste into OCI Bastion -> Create session
cat ~/.ssh/shopsphere_bastion.pub

# Paste into shopsphere-admin-vm AND every other private server / OKE node pool
cat ~/.ssh/shopsphere_node.pub
```

> **Security Rule:** Share only `.pub` files. **Never** upload private keys to OCI Console and **never** copy `~/.ssh/shopsphere_node` onto `shopsphere-admin-vm`.

✅ **Verify:** `stat -c "%a %n" ~/.ssh/shopsphere_bastion ~/.ssh/shopsphere_node` prints `600` for both files, and your IPv4 is recorded.

---

## 3. Configure Exact NSG Rules in OCI Console

### 3.1 Rules on `shopsphere-bastion-nsg` (Attached to `shopsphere-admin-vm`)

Open **Menu (☰) → Networking → Virtual cloud networks → `shopsphere-vcn` → Network security groups → `shopsphere-bastion-nsg` → Security rules** (compartment **`shopsphere-network`**).

Make sure all **8 stateful rules** exist (if you finished Phase 2, rules #2–#5 are already there — add **#1, #6, #7, #8**):

| # | Direction | Type | Source / Destination | Protocol | Port | Purpose |
|---|---|---|---|---|---|---|
| **1** | **Ingress** | CIDR | **`10.0.5.0/24`** | TCP | **22** | **Required:** Allows `shopspherebastion` to reach `shopsphere-admin-vm` |
| 2 | Egress | NSG | `shopsphere-oke-api-nsg` | TCP | 6443 | Reach Private OKE API directly |
| 3 | Egress | NSG | `shopsphere-oke-worker-nsg` | TCP | 22 | SSH to OKE worker nodes |
| 4 | Egress | NSG | `shopsphere-database-nsg` | TCP | 3306 | Reach Private MySQL HeatWave |
| 5 | Egress | Service | `All <region> Services In Oracle Services Network` | TCP | 443 | OCI services & Oracle Linux updates via Service Gateway |
| **6** | **Egress** | CIDR | **`0.0.0.0/0`** | TCP | **443** | Outbound HTTPS updates & tools via NAT Gateway |
| **7** | **Egress** | CIDR | **`0.0.0.0/0`** | TCP | **80** | Outbound HTTP package mirrors (needed for Ubuntu `apt`) |
| **8** | **Egress** | CIDR | **`10.0.0.0/16`** | TCP | **22** | SSH to **any remaining private Linux server** in `shopsphere-vcn` |

### 3.2 Rule Required on Every Remaining Private Server's NSG

Because `shopsphere-admin-vm` is attached to `shopsphere-bastion-nsg`, **every target server** in your VCN only needs **one ingress rule** trusting `shopsphere-bastion-nsg`:

| Target Server / Service NSG | Direction | Source Type | Source | Protocol | Port |
|---|---|---|---|---|---|
| `shopsphere-oke-worker-nsg` *(Phase 2)* | Ingress | NSG | `shopsphere-bastion-nsg` | TCP | `22` |
| `shopsphere-oke-api-nsg` *(Phase 2)* | Ingress | NSG | `shopsphere-bastion-nsg` | TCP | `6443` |
| `shopsphere-database-nsg` *(Phase 2)* | Ingress | NSG | `shopsphere-bastion-nsg` | TCP | `3306` |
| **Any new private Linux server NSG** | Ingress | NSG | `shopsphere-bastion-nsg` | TCP | `22` |

### 3.3 Confirm OCI Bastion Allowlist

Open **Identity & Security → Bastion → `shopspherebastion`** (compartment **`shopsphere-network`**) → verify **CIDR block allowlist** has your exact `<YOUR_IPV4>/32` from Section 2.

✅ **Verify:** `shopsphere-bastion-nsg` has all 8 rules (no `0.0.0.0/0` ingress) and `shopspherebastion` is **Active** with `<YOUR_IPV4>/32`.

---

## 4. Create the Common Access Server in OCI Console

Follow these exact OCI Console clicks:

1. Click **Menu (☰) → Compute → Instances**.
2. Set **Compartment** (left sidebar) to **`shopsphere-network`** → click **Create instance**.
3. Fill in each section:

| Console Section | Field | Value to Select / Enter |
|---|---|---|
| **Basics** | Name | `shopsphere-admin-vm` |
| **Basics** | Compartment | `shopsphere-network` |
| **Placement** | Availability domain | `AD-1` *(any available AD)* |
| **Image** | OS Image | **Oracle Linux 9** *(default user `opc` — recommended)* **or** **Ubuntu 24.04** *(default user `ubuntu`)* |
| **Shape** | Compute shape | **`VM.Standard.A1.Flex`** (1 OCPU, 6 GB — Always Free $0) **or** **`VM.Standard.E2.1.Micro`** (Always Free $0) |
| **Primary VNIC** | Primary network | Select existing VCN → **`shopsphere-vcn`** (`shopsphere-network`) |
| **Primary VNIC** | Subnet | Select existing subnet → **`shopsphere-bastion-subnet`** (`10.0.5.0/24`, Private) |
| **Primary VNIC** | Private IPv4 address | Automatically assign *(or manually set `10.0.5.10`)* |
| **Primary VNIC** | Public IPv4 address | **Do not assign a public IPv4 address** *(Private only)* |
| **Primary VNIC** | Network security groups | ✅ **Check** → select **`shopsphere-bastion-nsg`** |
| **Add SSH keys** | Paste public keys | Paste **`~/.ssh/shopsphere_node.pub`** |
| **Show advanced options → Oracle Cloud Agent** | Plugins | ✅ **Check `Bastion`** *(required for Managed SSH)* |
| **Show advanced options → Tags** | Tags | `shopsphere.environment = dev`, `shopsphere.owner`, `shopsphere.cost-center` |

4. Click **Create** and wait **2–4 minutes** until State is **Running**.
5. Copy **`Private IP address`** (e.g. `10.0.5.10`) as `ADMIN_VM_PRIVATE_IP` and confirm **Public IP** is blank (`—`).

✅ **Verify:** `shopsphere-admin-vm` is **Running**, has no Public IP, shows `shopsphere-bastion-nsg` attached, and under **Oracle Cloud Agent** tab the **Bastion** plugin is **Running**.

---

## 5. Connect from Your Laptop to the Common Access Server

### Step A — Load Your Server Key into Your Laptop's SSH Agent (Do This First)

This lets you jump from `shopsphere-admin-vm` into **every remaining server** while your private key stays **100% on your laptop**:

```bash
# Run on your laptop
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/shopsphere_node
ssh-add -l
```

---

### Option 1 (Most Reliable SSH) — OCI Bastion Port Forwarding Session

Works immediately on every Linux image even without the Cloud Agent Bastion plugin.

1. In OCI Console → **Identity & Security → Bastion → `shopspherebastion` → Create session**:
   - **Session type:** **SSH port forwarding session**
   - **Session name:** `admin-vm-22`
   - **Connect to target by:** **IP address** → enter `<ADMIN_VM_PRIVATE_IP>` (e.g. `10.0.5.10`), **Port:** `22`
   - **Add SSH key:** Paste **`~/.ssh/shopsphere_bastion.pub`**
   - **TTL:** `180` minutes → click **Create session** → wait for **Active** → click **⋮ → Copy SSH command**.

2. **Terminal 1 (on your laptop)** — open the encrypted tunnel (leave it running):
   ```bash
   ssh -i ~/.ssh/shopsphere_bastion -N \
     -L 2222:<ADMIN_VM_PRIVATE_IP>:22 \
     -p 22 <SESSION_OCID>@host.bastion.<region>.oci.oraclecloud.com
   ```

3. **Terminal 2 (on your laptop)** — log into `shopsphere-admin-vm` with agent forwarding (`-A`):
   ```bash
   # Use 'opc' for Oracle Linux, or 'ubuntu' for Ubuntu
   ssh -A -i ~/.ssh/shopsphere_node -p 2222 opc@127.0.0.1
   ```
   *(If modern OpenSSH prints `Permission denied` with an RSA key, add `-o PubkeyAcceptedAlgorithms=+ssh-rsa`.)*

---

### Option 2 (Single-Command SSH) — OCI Bastion Managed SSH Session

Use once the **Oracle Cloud Agent → Bastion** plugin shows **Running**:

1. **Bastion → `shopspherebastion` → Create session**:
   - **Session type:** **Managed SSH session**
   - **Username:** `opc` *(Oracle Linux)* or `ubuntu` *(Ubuntu)*
   - **Compute instance:** `shopsphere-admin-vm` (`shopsphere-network`)
   - **Add SSH key:** Paste **`~/.ssh/shopsphere_bastion.pub`** → **Create session**.
2. Click **⋮ → Copy SSH command**, replace `<privateKey>` with `~/.ssh/shopsphere_bastion`, and add **`-A`**:
   ```bash
   ssh -A \
     -i ~/.ssh/shopsphere_bastion \
     -o ProxyCommand="ssh -i ~/.ssh/shopsphere_bastion -W %h:%p -p 22 <SESSION_OCID>@host.bastion.<region>.oci.oraclecloud.com" \
     -p 22 opc@<ADMIN_VM_PRIVATE_IP>
   ```

---

### Option 3 (Zero-Tunnel Backup) — OCI Cloud Shell Private Network

If your local Wi-Fi/office firewall blocks outbound port `22`:
1. Click **`>_` (Cloud Shell)** in the top-right bar of OCI Console.
2. Click **Network → Private network setup** → select **`shopsphere-vcn`**, **`shopsphere-bastion-subnet`**, **`shopsphere-bastion-nsg`** → **Use as active network**.
3. SSH straight into `shopsphere-admin-vm` (or any private server) directly from Cloud Shell:
   ```bash
   ssh -i ~/.ssh/shopsphere_node opc@<ADMIN_VM_PRIVATE_IP>
   ```

---

### Confirm Your Login Inside `shopsphere-admin-vm`

```bash
hostname && hostname -I
curl -4 -s https://ifconfig.me && echo   # Must show NAT Gateway IP, not a VM public IP
ssh-add -l                                # Must list shopsphere-node-access key
```

Install `tmux` and `nc` (network test tool) on `shopsphere-admin-vm`:

```bash
# Oracle Linux 9:
sudo dnf install -y tmux nmap-ncat

# Ubuntu 24.04:
sudo apt-get update && sudo apt-get install -y tmux netcat-openbsd
```

> **Tip:** Always run `tmux new -As admin` inside `shopsphere-admin-vm` so your terminal sessions stay alive even if the 3-hour Bastion session expires.

---

## 6. Connect to All Remaining Private Servers Through This Server

**Prerequisite on every remaining private server you create:**
1. Paste **`~/.ssh/shopsphere_node.pub`** when creating that server / OKE node pool.
2. Attach an NSG that allows **Ingress TCP `22` from NSG `shopsphere-bastion-nsg`** (Section 3.2).

### 6.1 Everyday Method — Short Host Aliases Inside `shopsphere-admin-vm`

Create **`~/.ssh/config`** inside **`shopsphere-admin-vm`** (stores **only** names and private IPs — **zero private keys**):

```bash
cat <<'EOF' > ~/.ssh/config
Host worker-1
    HostName 10.0.2.15
    User opc

Host worker-2
    HostName 10.0.2.16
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

Now from inside `shopsphere-admin-vm`, connect to **any remaining private server** in one short command (authenticates automatically via your laptop's forwarded SSH agent):

```bash
ssh worker-1
ssh app-server-1
ssh db-server-1
```

### 6.2 One-Command Direct Jump from Your Laptop (`ProxyJump` & `scp`)

When your Option 1 tunnel is open on `127.0.0.1:2222`, add this to **`~/.ssh/config` on your laptop**:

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

Host app-server-1
    HostName 10.0.2.25
    User ubuntu
    ProxyJump shopsphere-admin
    IdentityFile ~/.ssh/shopsphere_node
    IdentitiesOnly yes
```

Now from your laptop terminal you can SSH or copy files directly to any private server through `shopsphere-admin-vm`:

```bash
# Direct hop: Laptop -> OCI Bastion -> shopsphere-admin-vm -> Target Server
ssh worker-1
ssh app-server-1

# Copy files directly to/from any private server
scp ./app.conf app-server-1:/tmp/app.conf
scp worker-1:/var/log/messages ./worker-1.log
```

### 6.3 Direct Access to Private Non-SSH Services (Later Phases)

Because `shopsphere-admin-vm` already lives inside `shopsphere-vcn` with `shopsphere-bastion-nsg`:
- **Phase 4 (Private OKE API, `10.0.3.x:6443`):** Run `kubectl` and `helm` directly from `shopsphere-admin-vm` with no extra API tunnel.
- **Phase 6 (Private MySQL HeatWave, `10.0.4.x:3306`):** Run `mysql -h <DB_PRIVATE_IP> -P 3306 -u shopsphere_dba -p --ssl-mode=REQUIRED` directly from `shopsphere-admin-vm`.

---

## 7. Verify Connectivity and Harden SSH

### 7.1 Verify Access to Any Target Private Server (From `shopsphere-admin-vm`)

```bash
# 1. Confirm port 22 is reachable on target private server
nc -zv -w 5 <TARGET_PRIVATE_IP> 22

# 2. Confirm SSH jump works without storing private keys on shopsphere-admin-vm
ssh <TARGET_USER>@<TARGET_PRIVATE_IP> 'hostname && hostname -I && whoami'
```

### 7.2 Confirm Zero Private Keys Stored on `shopsphere-admin-vm`

```bash
ls -la ~/.ssh/
```

Expected: only `authorized_keys`, `known_hosts`, and `config` (aliases). **Never** `shopsphere_node` or `shopsphere_bastion`.

### 7.3 Harden `sshd` on `shopsphere-admin-vm`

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

### 7.4 Negative Isolation Check (From Your Laptop)

```bash
ssh -o ConnectTimeout=5 opc@<ADMIN_VM_PRIVATE_IP>
```

Expected: **times out** — proving `shopsphere-admin-vm` is strictly private and unreachable without the Bastion.

✅ **Verify:** You can reach `shopsphere-admin-vm` via `shopspherebastion`, jump cleanly to any target private server with `ssh <alias>`, and no private keys exist on `shopsphere-admin-vm`.

---

## 8. Troubleshooting Common SSH Errors

| Error / Symptom | Cause | Exact Fix |
|---|---|---|
| **SSH to Bastion times out immediately** | Laptop IPv4 changed, IPv6 was used, or local Wi-Fi blocks port `22` | Run `curl -4 -s https://ifconfig.me` and update `shopspherebastion` allowlist to `<IPV4>/32`. If Wi-Fi blocks port 22, use **Option 3 (OCI Cloud Shell Private Network)** |
| **Tunnel connects, then `administratively prohibited` / timeout to `shopsphere-admin-vm`** | Missing Ingress `10.0.5.0/24 → TCP 22` on `shopsphere-bastion-nsg`, or NSG not attached | Open `shopsphere-admin-vm` → verify `shopsphere-bastion-nsg` is attached → add **Ingress CIDR `10.0.5.0/24` TCP `22`** |
| **`Permission denied (publickey)` on `shopsphere-admin-vm`** | Wrong user (`opc` vs `ubuntu`), wrong key, or modern OpenSSH RSA restriction | Oracle Linux = `opc`, Ubuntu = `ubuntu`; Tunnel = `shopsphere_bastion`, VM login = `shopsphere_node`; add `-o PubkeyAcceptedAlgorithms=+ssh-rsa` if needed |
| **`Permission denied (publickey)` when jumping to remaining server** | Forgot `ssh-add ~/.ssh/shopsphere_node` or `-A`, or target server lacks `shopsphere_node.pub` | Run `ssh-add -l` on `shopsphere-admin-vm`; if empty, reconnect with `-A` after `ssh-add` on laptop; confirm target server has `shopsphere_node.pub` |
| **Jump from `shopsphere-admin-vm` to remaining server times out** | Target server's NSG lacks Ingress from `shopsphere-bastion-nsg` TCP `22` | Add **Ingress NSG `shopsphere-bastion-nsg` TCP `22`** to the target server's NSG, and confirm Rule #8 (`Egress 10.0.0.0/16 TCP 22`) on `shopsphere-bastion-nsg` |
| **Managed SSH fails ("Bastion plugin not running")** | Cloud Agent Bastion plugin not enabled or still starting | Enable **Bastion** under `shopsphere-admin-vm` → **Oracle Cloud Agent** tab, or use **Option 1 (SSH Port Forwarding)** immediately |

---

*End of Phase 1 (Manual). Next: **[Phase 2](./Phase-2.md)** (if you only completed Section 2 SSH keys) or **[Phase 4](./Phase-4.md)** (if Phases 0, 2 & 3 are already built).*

