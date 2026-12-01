# Phase 2 (Manual) – Simple Linux Bastion Server (`shopsphere-bastion-vm`) & PuTTY Access

Build **one simple, hardened Linux Bastion (Jump) Server (`shopsphere-bastion-vm`)** by hand in the OCI Console, connect to it directly from Windows using **PuTTY + Pageant**, and use it as your single common entry point to reach **every remaining private server** in ShopSphere (OKE worker nodes, private Linux app servers, private OKE Kubernetes API, and private MySQL HeatWave).

> **Builds on Phase 1.**
> - **Compartments:** `Shopsphere` parent → `shopsphere-network` (where the VCN, Bastion subnet, Bastion NSG, and `shopsphere-bastion-vm` live).
> - **Tags:** `shopsphere.environment`, `shopsphere.owner`, `shopsphere.cost-center` (Phase 1, section 8).
> - **Zero rework in Phase 3:** Every resource name below (`shopsphere-vcn`, `shopsphere-igw`, `shopsphere-public-rt`, `shopsphere-public-sl`, `shopsphere-bastion-subnet`, `shopsphere-bastion-nsg`) matches **Phase 3** exactly.

> **How to use this guide:** Work top to bottom in the OCI Console and Windows/PuTTY, tick each ✅ **Verify**, and record IPs and OCIDs in your git-ignored notes file (`~/shopsphere-oci/docs/phase2-notes.md`).

---

## Table of Contents

1. [Objective and Design](#1-objective-and-design)
2. [Pre-flight Checks](#2-pre-flight-checks)
3. [Generate SSH Keys with PuTTYgen & Record Your IPv4](#3-generate-ssh-keys-with-puttygen--record-your-ipv4)
4. [Verify Compartment (`shopsphere-network`)](#4-verify-compartment-shopsphere-network)
5. [Create VCN, Internet Gateway, Public Route Table, Locked-Down Security List & Bastion Subnet](#5-create-vcn-internet-gateway-public-route-table-locked-down-security-list--bastion-subnet)
6. [Create Bastion NSG (`shopsphere-bastion-nsg`) & Firewall Rules](#6-create-bastion-nsg-shopsphere-bastion-nsg--firewall-rules)
7. [Create the Linux Bastion Server (`shopsphere-bastion-vm`)](#7-create-the-linux-bastion-server-shopsphere-bastion-vm)
8. [Connect via PuTTY & Pageant and Configure Bastion Tools](#8-connect-via-putty--pageant-and-configure-bastion-tools)
9. [Connect to Every Remaining Private Server Through This Bastion](#9-connect-to-every-remaining-private-server-through-this-bastion)
10. [Validation Checklist](#10-validation-checklist)
11. [Troubleshooting](#11-troubleshooting)
12. [Pitfalls and Hardening Checklist](#12-pitfalls-and-hardening-checklist)

---

## 1. Objective and Design

### 1.1 Architecture

```text
Your Windows Laptop (PuTTY + Pageant)
  • Private key (shopsphere-key.ppk) stays ONLY on your laptop
  • Allowed ONLY from <YOUR_IPV4>/32 on TCP port 22
   │
   │  Direct SSH via PuTTY (Port 22 + Agent Forwarding enabled)
   ▼
┌──────────────────────────────────────────────────────────────────────┐
│  shopsphere-bastion-vm  (Simple Linux Bastion / Jump Server)         │
│  Compartment   : shopsphere-network                                  │
│  Subnet        : shopsphere-bastion-subnet (10.0.5.0/24, PUBLIC)     │
│  Security List : shopsphere-public-sl (empty / locked down)          │
│  NSG           : shopsphere-bastion-nsg (ONLY <YOUR_IPV4>/32 → 22)   │
│  Public IP     : YES (only entry point from your laptop)             │
└──────┬──────────────────────┬───────────────────────┬────────────────┘
       │ Private VCN TCP 22   │ Private VCN TCP 22    │ TCP 6443 / 3306
       ▼                      ▼                       ▼
  OKE Worker Nodes       Any Private Linux       Private OKE API (10.0.3.x)
  (10.0.2.x, NO pub IP)  App / DB VMs (NO pub)   Private MySQL   (10.0.4.x)
```

### 1.2 Exact Creation Order Inside Phase 2

| Step | Resource / Tool | Where | Why This Order Matters |
|---|---|---|---|
| **1st** | `shopsphere-key.ppk` + `shopsphere-key.pub` + `<YOUR_IPV4>` | Windows Laptop (PuTTYgen) | Needed before creating NSG rules and launching the VM |
| **2nd** | `shopsphere-network` compartment check | OCI Console | Target compartment for all network and bastion resources |
| **3rd** | `shopsphere-vcn` (`10.0.0.0/16`, DNS `shopsphere`) | OCI Console | Parent network for gateways, route table, subnet, and NSG |
| **4th** | `shopsphere-igw` + `shopsphere-public-rt` + empty `shopsphere-public-sl` | OCI Console | Must exist before creating `shopsphere-bastion-subnet` |
| **5th** | `shopsphere-bastion-subnet` (`10.0.5.0/24`, Public) | OCI Console | Subnet where `shopsphere-bastion-vm` is launched |
| **6th** | `shopsphere-bastion-nsg` + 4 core rules | OCI Console | Must exist before attaching to `shopsphere-bastion-vm` |
| **7th** | `shopsphere-bastion-vm` (Oracle Linux 9 or Ubuntu 24.04) | OCI Console | Single common Linux Bastion server |
| **8th** | Pageant + PuTTY connection + `tmux` / `nc` / aliases | Windows + Bastion | Direct PuTTY login and agent-forwarded jump to all private servers |

---

## 2. Pre-flight Checks

| Check | How |
|---|---|
| Phase 1 completed | `Shopsphere` + `shopsphere-network` Active; you are in `shopsphere-admins` |
| OCI Console region selected | Top-right region selector shows your target region (example: `ap-mumbai-1`) |
| PuTTY suite installed on Windows | Download installer from `https://www.putty.org/` (includes **PuTTY**, **PuTTYgen**, and **Pageant**) |
| Phase 1 tags exist | `shopsphere.environment`, `shopsphere.owner`, `shopsphere.cost-center` |

✅ **Verify:** You can open `shopsphere-network` in OCI Console and launch **PuTTYgen**, **Pageant**, and **PuTTY** on Windows.

---

## 3. Generate SSH Keys with PuTTYgen & Record Your IPv4

### 3.1 Generate your SSH key pair using PuTTYgen

1. Open **PuTTYgen** from the Windows Start Menu.
2. At the bottom, choose:
   - **Type of key to generate:** `RSA`
   - **Number of bits in a generated key:** `4096`
3. Click **Generate** and move your mouse randomly over the blank area until complete.
4. Set **Key comment:** `shopsphere-bastion-key`.
5. Enter a **Key passphrase** and **Confirm passphrase** *(strongly recommended — Pageant caches it for your entire Windows session)*.
6. Click **Save private key** → save as `C:\Users\<YourName>\.ssh\shopsphere-key.ppk`.
7. Save your **OpenSSH Public Key** *(CRITICAL STEP)*:
   - Click inside the top box labeled **"Public key for pasting into OpenSSH authorized_keys file"** (starts with `ssh-rsa AAAAB3Nza...`).
   - Press `Ctrl + A` → `Ctrl + C`.
   - Open Notepad, paste that single line, and save it as `C:\Users\<YourName>\.ssh\shopsphere-key.pub`.
   - > **Important:** Do **NOT** use PuTTYgen's **"Save public key"** button for OCI Console — it writes a multi-line SSH2 format (`---- BEGIN SSH2 PUBLIC KEY ----`) that OCI rejects. Always copy the single line starting with `ssh-rsa ` from the top box.

### 3.2 Find your laptop's Public IPv4 address

Open **Command Prompt** or **PowerShell** on Windows and run:

```cmd
curl -4 -s https://ifconfig.me
```

Write down the IPv4 address (example: `49.207.12.34`) as **`<YOUR_IPV4>`**.

> **Dynamic home IP tip:** If your ISP changes your IP after a router restart and PuTTY times out later, run `curl -4 -s https://ifconfig.me` again and update Rule #1 in `shopsphere-bastion-nsg` with your new `<YOUR_IPV4>/32`.

✅ **Verify:** You have `shopsphere-key.ppk` (private key), `shopsphere-key.pub` (one line starting with `ssh-rsa `), and `<YOUR_IPV4>`.

---

## 4. Verify Compartment (`shopsphere-network`)

*(Created in Phase 1, section 3.2 — verify it exists before creating networking resources.)*

1. OCI Console → **Menu (☰) → Identity & Security → Compartments**.
2. Click **`Shopsphere`** and confirm **`shopsphere-network`** is **Active** inside it.

✅ **Verify:** `shopsphere-network` appears as **Active** under parent compartment `Shopsphere`.

---

## 5. Create VCN, Internet Gateway, Public Route Table, Locked-Down Security List & Bastion Subnet

> Set the **Compartment** dropdown (left sidebar) to **`shopsphere-network`** on every screen below.

### 5.1 Create the VCN (`shopsphere-vcn`)

1. **Menu (☰) → Networking → Virtual cloud networks → Create VCN** *(do **not** use the VCN Wizard)*.
2. Enter:
   - **Name:** `shopsphere-vcn`
   - **Compartment:** `shopsphere-network`
   - **IPv4 CIDR blocks:** `10.0.0.0/16`
   - **Use DNS hostnames in this VCN:** ✅ Checked
   - **DNS label:** `shopsphere` *(cannot be changed later — matches Phase 3)*
3. Add Phase 1 tags (`shopsphere.environment = dev`, `shopsphere.owner`, `shopsphere.cost-center`) and click **Create VCN**.

### 5.2 Create the Internet Gateway (`shopsphere-igw`)

1. Open `shopsphere-vcn` → **Internet Gateways** → **Create Internet Gateway**.
2. **Name:** `shopsphere-igw` | **Compartment:** `shopsphere-network` → click **Create Internet Gateway**.

### 5.3 Create the Public Route Table (`shopsphere-public-rt`)

1. `shopsphere-vcn` → **Route Tables** → **Create Route Table**.
2. **Name:** `shopsphere-public-rt` | **Compartment:** `shopsphere-network`.
3. Click **+ Another Route Rule**:
   - **Target Type:** Internet Gateway
   - **Destination CIDR Block:** `0.0.0.0/0`
   - **Target Internet Gateway:** `shopsphere-igw`
4. Click **Create**.

### 5.4 Create a Locked-Down Empty Security List (`shopsphere-public-sl`) — Critical!

> **Why you MUST NOT use the Default Security List:** In OCI, Security Lists and NSGs are **additive (union)**. The Default Security List allows **`Ingress 0.0.0.0/0 TCP 22`** (the entire internet!) and would bypass your NSG lock. Attaching an empty custom Security List makes **`shopsphere-bastion-nsg`** the single true firewall.

1. `shopsphere-vcn` → **Security Lists** → **Create Security List**.
2. **Name:** `shopsphere-public-sl` | **Compartment:** `shopsphere-network`.
3. Leave **Ingress Rules** empty (0 rules) and **Egress Rules** empty (0 rules).
4. Click **Create Security List**.

### 5.5 Create the Bastion Subnet (`shopsphere-bastion-subnet`)

1. `shopsphere-vcn` → **Subnets** → **Create Subnet**.
2. Enter:
   - **Name:** `shopsphere-bastion-subnet`
   - **Compartment:** `shopsphere-network`
   - **Subnet Type:** Regional
   - **IPv4 CIDR Block:** `10.0.5.0/24`
   - **Route Table:** **`shopsphere-public-rt`**
   - **Subnet Access:** ✅ **Public Subnet** *(required so `shopsphere-bastion-vm` gets a Public IP for direct PuTTY login)*
   - **DNS Resolution:** ✅ Use DNS hostnames in this subnet → **DNS Label:** `bastion`
   - **Security Lists:** Select **`shopsphere-public-sl`** *(remove Default Security List!)*
3. Click **Create Subnet**.

✅ **Verify:** `shopsphere-bastion-subnet` is **Public**, CIDR `10.0.5.0/24`, Route Table `shopsphere-public-rt`, and Security List **`shopsphere-public-sl`** (0 rules).

---

## 6. Create Bastion NSG (`shopsphere-bastion-nsg`) & Firewall Rules

### 6.1 Create the NSG

1. `shopsphere-vcn` → **Network Security Groups** → **Create Network Security Group**.
2. **Name:** `shopsphere-bastion-nsg` | **Compartment:** `shopsphere-network` → **Next** → **Create**.

### 6.2 Add the 4 Core Stateful Rules Now

Open `shopsphere-bastion-nsg` → **Security Rules** → **Add Rules**. Keep **Stateless** unchecked (stateful) and **Source port range** blank (`All`) for every rule:

| # | Direction | Source/Dest Type | Source / Destination | Protocol | Dest Port | Description |
|---|---|---|---|---|---|---|
| **1** | **Ingress** | CIDR | **`<YOUR_IPV4>/32`** | TCP | **`22`** | **Direct PuTTY SSH ONLY from your Windows laptop** |
| **2** | Egress | CIDR | **`10.0.0.0/16`** | TCP | **`22`** | **SSH from Bastion to every remaining private Linux server in VCN** |
| **3** | Egress | CIDR | `0.0.0.0/0` | TCP | `443` | Outbound HTTPS for package updates, `kubectl`, `helm`, OCI tools |
| **4** | Egress | CIDR | `0.0.0.0/0` | TCP | `80` | Outbound HTTP mirrors (needed for Ubuntu `apt` / repos) |

> 🚫 **Security Rule:** **NEVER** set Rule #1 Source CIDR to `0.0.0.0/0`. Always lock it to `<YOUR_IPV4>/32`.

### 6.3 Additional Rules Added in Phase 3

Once you create the remaining Phase 3 NSGs, add these **3 egress rules** to `shopsphere-bastion-nsg`:

| # | Direction | Destination Type | Destination NSG | Protocol | Port | Purpose |
|---|---|---|---|---|---|---|
| 5 | Egress | NSG | `shopsphere-oke-api-nsg` | TCP | `6443` | Run `kubectl` / `helm` to private OKE API (Phase 5) |
| 6 | Egress | NSG | `shopsphere-oke-worker-nsg` | TCP | `22` | SSH into OKE worker nodes (Phase 5) |
| 7 | Egress | NSG | `shopsphere-database-nsg` | TCP | `3306` | Connect `mysql` client to private HeatWave DB (Phase 7) |

And on **every remaining private server's NSG**, verify **1 Ingress rule** with Source Type = **Network Security Group → `shopsphere-bastion-nsg`**:

| Target Private Server NSG | Ingress Source NSG | Protocol | Port |
|---|---|---|---|
| `shopsphere-oke-worker-nsg` | `shopsphere-bastion-nsg` | TCP | `22` |
| `shopsphere-oke-api-nsg` | `shopsphere-bastion-nsg` | TCP | `6443` |
| `shopsphere-database-nsg` | `shopsphere-bastion-nsg` | TCP | `3306` |
| *Any custom private Linux server NSG* | `shopsphere-bastion-nsg` | TCP | `22` |

✅ **Verify:** `shopsphere-bastion-nsg` has Rules #1–#4 and **zero** ingress rules from `0.0.0.0/0`.

---

## 7. Create the Linux Bastion Server (`shopsphere-bastion-vm`)

1. **Menu (☰) → Compute → Instances**.
2. Set **Compartment** (left sidebar) to **`shopsphere-network`** → click **Create instance**.
3. Fill in each section carefully:
   - **Name:** `shopsphere-bastion-vm`
   - **Create in compartment:** `shopsphere-network`
   - **Placement:** Any available Availability Domain.
   - **Image and shape → Edit:**
     - **Image:** **Oracle Linux 9** *(SSH user `opc` — recommended)* **or** **Ubuntu 24.04** *(SSH user `ubuntu`)*.
     - **Shape:** **`VM.Standard.A1.Flex`** (`1` OCPU, `6` GB RAM — Always Free $0). If *Out of host capacity*, choose **`VM.Standard.E2.1.Micro`** (Always Free $0).
   - **Primary VNIC Information (Networking) → Edit:**
     - **Primary network:** Select existing VCN → **`shopsphere-vcn`**
     - **Subnet:** Select existing subnet → **`shopsphere-bastion-subnet`** (`10.0.5.0/24`, Public)
     - **Private IPv4 address:** Automatically assign *(or manually set `10.0.5.10`)*
     - **Public IPv4 address:** ✅ **Assign a public IPv4 address**
     - **Network security groups:** ✅ Check **Use network security groups to control traffic** → select **`shopsphere-bastion-nsg`**
   - **Add SSH keys:**
     - Select **Paste public keys**.
     - Paste the single line starting with `ssh-rsa AAAAB3...` from your Notepad file `shopsphere-key.pub` (section 3.1).
   - **Show advanced options → Tags:** Add `shopsphere.environment = dev`, `shopsphere.owner`, `shopsphere.cost-center`.
4. Click **Create** and wait **1–2 minutes** until State shows **Running**.
5. Copy and save in `phase2-notes.md`:
   - **Public IP address:** `<BASTION_PUBLIC_IP>`
   - **Private IP address:** `<BASTION_PRIVATE_IP>` (e.g. `10.0.5.10`)

✅ **Verify:** `shopsphere-bastion-vm` is **Running**, has a **Public IPv4 address**, and shows **`shopsphere-bastion-nsg`** attached under **Primary VNIC**.

---

## 8. Connect via PuTTY & Pageant and Configure Bastion Tools

### 8.1 Load your private key into Pageant (Do this first!)

1. Open **Pageant** from the Windows Start Menu *(look in the bottom-right Windows system tray `^` for the computer-with-hat icon)*.
2. Right-click the **Pageant** icon → **Add Key** → select `C:\Users\<YourName>\.ssh\shopsphere-key.ppk` → enter your passphrase → **OK**.
3. Right-click **Pageant → View Keys** and confirm `shopsphere-bastion-key` is listed.

### 8.2 Configure and save your PuTTY session

1. Open **PuTTY**.
2. **Session:**
   - **Host Name (or IP address):** `opc@<BASTION_PUBLIC_IP>` *(or `ubuntu@<BASTION_PUBLIC_IP>` for Ubuntu)*
   - **Port:** `22` | **Connection type:** `SSH`
3. **Connection → SSH → Auth → Credentials** *(older PuTTY: **Connection → SSH → Auth**)*:
   - **Private key file for authentication:** Browse → select `shopsphere-key.ppk`.
4. **Connection → SSH → Auth:**
   - ✅ Check **Allow agent forwarding** *(CRITICAL — lets you SSH from Bastion to all remaining private servers without copying private keys!)*.
5. **Connection:**
   - **Seconds between keepalives (0 to turn off):** `60` *(prevents idle disconnects)*.
6. Return to **Session** → **Saved Sessions:** type `shopsphere-bastion` → click **Save** → click **Open** → click **Accept** on the first host-key prompt.

### 8.3 Verify Agent Forwarding & Install Essential Tools Inside PuTTY

Run inside your PuTTY window on `shopsphere-bastion-vm`:

```bash
hostname && hostname -I
ssh-add -l                 # Must list your ssh-rsa key forwarded from Pageant
```

Install `tmux` and `nc`:

```bash
# Oracle Linux 9
sudo dnf install -y tmux nmap-ncat

# Ubuntu 24.04
sudo apt-get update && sudo apt-get install -y tmux netcat-openbsd
```

Start a persistent `tmux` session (if PuTTY disconnects, reconnect and run the same command to resume):

```bash
tmux new -As bastion
```

### 8.4 Add Short SSH Aliases for Remaining Private Servers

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

*(Contains only private IPs and usernames — zero private keys. Update the IPs as you build each remaining private server.)*

✅ **Verify:** PuTTY logs straight into `shopsphere-bastion-vm`, `ssh-add -l` prints your key, and `tmux` + `nc` are installed.

---

## 9. Connect to Every Remaining Private Server Through This Bastion

### 9.1 Requirements for Every New Private Linux Server or OKE Node Pool

Whenever you create any remaining private server in OCI Console (Phase 5 OKE worker nodes, private app servers, or Linux DB VMs):

1. **Private Subnet:** Place it in a **Private Subnet** (`10.0.2.0/24`, `10.0.4.0/24`, etc.) with **NO public IP**.
2. **NSG Rule:** Attach an NSG with **Ingress → Source Type: Network Security Group → `shopsphere-bastion-nsg` → TCP `22`**.
3. **SSH Key:** Paste the **exact same single-line public key** from `shopsphere-key.pub` (`ssh-rsa AAAAB3...`).

### 9.2 Jump from PuTTY (`shopsphere-bastion-vm`) to Any Private Server

```bash
# 1. Test private port 22 connectivity
nc -zv -w 5 <TARGET_PRIVATE_IP> 22

# 2. SSH into the private server (uses Pageant agent forwarding — no key copied to Bastion!)
ssh opc@<TARGET_PRIVATE_IP>       # Oracle Linux / OKE worker node
ssh ubuntu@<TARGET_PRIVATE_IP>    # Ubuntu private server
ssh worker-1                      # Using alias from section 8.4
```

### 9.3 Direct Private Access to OKE Cluster & MySQL HeatWave (Later Phases)

- **Phase 5 (Private OKE API, `10.0.3.x:6443`):** Run `kubectl` and `helm` directly inside PuTTY on `shopsphere-bastion-vm` (Rule #5).
- **Phase 7 (Private MySQL HeatWave, `10.0.4.x:3306`):** Run `mysql -h <DB_PRIVATE_IP> -P 3306 -u shopsphere_dba -p --ssl-mode=REQUIRED` directly inside PuTTY on `shopsphere-bastion-vm` (Rule #7).

---

## 10. Validation Checklist

| # | Check | Done |
|---|---|---|
| 1 | RSA 4096 key generated in PuTTYgen (`shopsphere-key.ppk` + single-line `shopsphere-key.pub`) | ☐ |
| 2 | `shopsphere-vcn` (`10.0.0.0/16`, DNS `shopsphere`), `shopsphere-igw`, and `shopsphere-public-rt` exist in `shopsphere-network` | ☐ |
| 3 | `shopsphere-bastion-subnet` (`10.0.5.0/24`, Public) uses locked-down empty **`shopsphere-public-sl`** (NOT Default Security List) | ☐ |
| 4 | `shopsphere-bastion-nsg` allows Ingress TCP `22` **only** from `<YOUR_IPV4>/32` and Egress TCP `22` to `10.0.0.0/16` | ☐ |
| 5 | `shopsphere-bastion-vm` is **Running** with a Public IP and `shopsphere-bastion-nsg` attached | ☐ |
| 6 | Pageant has `shopsphere-key.ppk` loaded and PuTTY has **Allow agent forwarding** checked | ☐ |
| 7 | Direct PuTTY login works and `ssh-add -l` prints your key inside `shopsphere-bastion-vm` | ☐ |
| 8 | Zero private keys (`*.ppk` / `id_rsa`) exist inside `shopsphere-bastion-vm` (`ls -la ~/.ssh/`) | ☐ |

---

## 11. Troubleshooting

| PuTTY Error / Symptom | Exact Cause & Fix |
|---|---|
| **`Network error: Connection timed out`** | 1. Your home/Wi-Fi IP changed — run `curl -4 -s https://ifconfig.me` and update NSG Rule #1 to your new `<YOUR_IPV4>/32`.<br>2. Confirm `shopsphere-bastion-subnet` uses `shopsphere-public-rt` (`0.0.0.0/0 → shopsphere-igw`).<br>3. Confirm `shopsphere-bastion-nsg` is attached to `shopsphere-bastion-vm`'s Primary VNIC.<br>4. If your Wi-Fi blocks outbound port `22`, test on a mobile hotspot and update `<YOUR_IPV4>/32`. |
| **`Server refused our key`** or **`No supported authentication methods available`** | 1. Wrong username: use **`opc`** for Oracle Linux or **`ubuntu`** for Ubuntu.<br>2. Wrong public key format pasted in OCI Console: paste the single line starting with `ssh-rsa AAAAB3...` from PuTTYgen's top box, NOT the multi-line SSH2 file.<br>3. Wrong `.ppk` selected in **Connection → SSH → Auth → Credentials**. |
| **`ssh-add -l` fails or jump says `Permission denied (publickey)`** | 1. Open **Pageant** on Windows and load `shopsphere-key.ppk`.<br>2. In PuTTY → **Connection → SSH → Auth** → check ✅ **Allow agent forwarding** → **Save** → reconnect.<br>3. Confirm the target private server was created with the same `shopsphere-key.pub`. |
| **Jump from Bastion to a private server hangs / times out** | 1. Target NSG missing **Ingress** from Source NSG **`shopsphere-bastion-nsg`** TCP `22`.<br>2. `shopsphere-bastion-nsg` missing Rule #2 (**Egress** CIDR `10.0.0.0/16` TCP `22`). |
| **PuTTY disconnects after idle time** | In PuTTY → **Connection** → set **Seconds between keepalives** to `60` → **Save**. Use `tmux new -As bastion`. |
| **`dnf` or `apt` fails inside `shopsphere-bastion-vm`** | Verify `shopsphere-bastion-nsg` has Egress Rules #3 (`0.0.0.0/0` TCP `443`) and #4 (`0.0.0.0/0` TCP `80`). |

---

## 12. Pitfalls and Hardening Checklist

### 12.1 Harden `sshd` on `shopsphere-bastion-vm`

Run inside PuTTY on `shopsphere-bastion-vm`:

```bash
sudo tee /etc/ssh/sshd_config.d/99-shopsphere-bastion.conf > /dev/null <<'EOF'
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

> Keep your current PuTTY window open and verify a **second** PuTTY login succeeds before closing the first one.

### 12.2 Pitfalls

1. **Leaving Default Security List attached to `shopsphere-bastion-subnet`.** It opens TCP `22` to `0.0.0.0/0` and bypasses your NSG lock.
2. **Copying `shopsphere-key.ppk` onto the Bastion server.** Always keep private keys on your Windows laptop and use **Pageant + Agent Forwarding**.
3. **Opening NSG Rule #1 to `0.0.0.0/0`.** Always restrict Ingress TCP `22` to `<YOUR_IPV4>/32`.
4. **Using PuTTYgen's "Save public key" button for OCI.** OCI requires the single-line OpenSSH format (`ssh-rsa ...`) from the top box.

### 12.3 Hardening checklist

- [ ] `shopsphere-public-sl` attached with 0 rules (Default Security List removed)
- [ ] `shopsphere-bastion-nsg` Ingress TCP `22` locked strictly to `<YOUR_IPV4>/32`
- [ ] `sshd` hardened (`PasswordAuthentication no`, `PermitRootLogin no`) and tested
- [ ] `ls -la ~/.ssh/` on `shopsphere-bastion-vm` confirms zero private keys stored on the VM
- [ ] Every remaining ShopSphere server stays strictly in a private subnet with no public IP

---

*End of Phase 2 (Manual). Next: **[Phase 3](./Phase-3.md)** – OCI Networking (VCN, Gateways, Subnets & NSGs).*
