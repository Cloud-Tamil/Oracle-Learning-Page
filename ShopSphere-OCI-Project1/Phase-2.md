# Phase 2 (Manual) – Simple Linux Bastion Server (`shopsphere-bastion-vm`) & SSH / PuTTY Access

Build **one simple, hardened Linux Bastion (Jump) Server (`shopsphere-bastion-vm`)** by hand in the OCI Console, connect to it step-by-step via **SSH** (Windows PowerShell / CMD / Git Bash / Linux / macOS **or** Windows **PuTTY + Pageant**), and use it as your single entry point to access **every remaining private server** in ShopSphere (OKE worker nodes, private Linux app servers, private OKE Kubernetes API, and private MySQL HeatWave).

> **Builds on Phase 1.**
> - **Compartments:** `Shopsphere` parent → `shopsphere-network` (where `shopsphere-vcn`, `shopsphere-bastion-subnet`, `shopsphere-bastion-nsg`, and `shopsphere-bastion-vm` live).
> - **Tags:** `shopsphere.environment`, `shopsphere.owner`, `shopsphere.cost-center` (Phase 1, section 8).
> - **Zero rework in Phase 3:** Every resource name below (`shopsphere-vcn`, `shopsphere-igw`, `shopsphere-public-rt`, `shopsphere-public-sl`, `shopsphere-bastion-subnet`, `shopsphere-bastion-nsg`) matches **Phase 3** exactly.

> **How to use this guide:** Work top to bottom in the OCI Console and your terminal, tick each ✅ **Verify**, and record IPs and OCIDs in your git-ignored notes file (`~/shopsphere-oci/docs/phase2-notes.md`).

---

## Table of Contents

1. [Objective and Design](#1-objective-and-design)
2. [Pre-flight Checks](#2-pre-flight-checks)
3. [Generate SSH Keys & Record Your Public IPv4](#3-generate-ssh-keys--record-your-public-ipv4)
4. [Verify Compartment (`shopsphere-network`)](#4-verify-compartment-shopsphere-network)
5. [Create VCN, Internet Gateway, Public Route Table, Locked-Down Security List & Bastion Subnet](#5-create-vcn-internet-gateway-public-route-table-locked-down-security-list--bastion-subnet)
6. [Create Bastion NSG (`shopsphere-bastion-nsg`) & Firewall Rules](#6-create-bastion-nsg-shopsphere-bastion-nsg--firewall-rules)
7. [Create the Linux Bastion Server (`shopsphere-bastion-vm`)](#7-create-the-linux-bastion-server-shopsphere-bastion-vm)
8. [Step-by-Step SSH Access to `shopsphere-bastion-vm` (PuTTY & OpenSSH)](#8-step-by-step-ssh-access-to-shopsphere-bastion-vm-putty--openssh)
9. [Access Every Remaining Private Server Through This Bastion via SSH](#9-access-every-remaining-private-server-through-this-bastion-via-ssh)
10. [Validation Checklist](#10-validation-checklist)
11. [Troubleshooting](#11-troubleshooting)
12. [Pitfalls and Hardening Checklist](#12-pitfalls-and-hardening-checklist)

---

## 1. Objective and Design

### 1.1 Architecture

```text
Your Laptop (Windows PowerShell / Linux / macOS / PuTTY)
  • Private key (shopsphere-key / shopsphere-key.ppk) stays ONLY on your laptop
  • Allowed ONLY from <YOUR_IPV4>/32 on TCP port 22
   │
   │  Direct SSH (Port 22 + Agent Forwarding enabled)
   ▼
┌──────────────────────────────────────────────────────────────────────┐
│  shopsphere-bastion-vm  (Simple Linux Bastion / Jump Server)         │
│  Compartment   : shopsphere-network                                  │
│  Subnet        : shopsphere-bastion-subnet (10.0.5.0/24, PUBLIC)     │
│  Security List : shopsphere-public-sl (empty / locked down)          │
│  NSG           : shopsphere-bastion-nsg (ONLY <YOUR_IPV4>/32 → 22)   │
│  Public IP     : YES (only SSH entry point from your laptop)         │
└──────┬──────────────────────┬───────────────────────┬────────────────┘
       │ Private VCN TCP 22   │ Private VCN TCP 22    │ TCP 6443 / 3306
       ▼                      ▼                       ▼
  OKE Worker Nodes       Any Private Linux       Private OKE API (10.0.3.x)
  (10.0.2.x, NO pub IP)  App / DB VMs (NO pub)   Private MySQL   (10.0.4.x)
```

### 1.2 Exact Creation Order Inside Phase 2

| Step | Resource / Action | Where | Why This Order Matters |
|---|---|---|---|
| **1st** | Generate `shopsphere-key.ppk` + single-line `shopsphere-key.pub` in PuTTYgen & note `<YOUR_IPV4>` | Your Laptop | Needed before creating NSG rules and launching the Bastion VM |
| **2nd** | Verify `shopsphere-network` compartment | OCI Console | Target compartment for VCN, subnet, NSG, and Bastion VM |
| **3rd** | Create `shopsphere-vcn` (`10.0.0.0/16`, DNS `shopsphere`) | OCI Console | Parent network for gateways, route table, subnet, and NSG |
| **4th** | Create `shopsphere-igw`, `shopsphere-public-rt`, empty `shopsphere-public-sl` | OCI Console | Must exist before creating `shopsphere-bastion-subnet` |
| **5th** | Create `shopsphere-bastion-subnet` (`10.0.5.0/24`, Public) | OCI Console | Subnet where `shopsphere-bastion-vm` is launched |
| **6th** | Create `shopsphere-bastion-nsg` + 4 core rules | OCI Console | Must exist before attaching to `shopsphere-bastion-vm` |
| **7th** | Launch `shopsphere-bastion-vm` (Oracle Linux 9 or Ubuntu 24.04) | OCI Console | Single common Linux Bastion server |
| **8th** | Connect via SSH (`ssh -A` or PuTTY) & jump to all private servers | Laptop + Bastion | End-to-end verified SSH access with zero private keys on the server |

---

## 2. Pre-flight Checks

| Check | How |
|---|---|
| Phase 1 completed | `Shopsphere` + `shopsphere-network` Active; you are in `shopsphere-admins` |
| OCI Console region selected | Top-right region selector shows your target region (example: `ap-mumbai-1`) |
| SSH client ready on your laptop | Built-in `ssh` (Windows 10/11 PowerShell, Git Bash, macOS, Linux) **or** PuTTY suite (`https://www.putty.org/`) |
| Phase 1 tags exist | `shopsphere.environment`, `shopsphere.owner`, `shopsphere.cost-center` |

✅ **Verify:** Run `ssh -V` in your terminal (it prints your OpenSSH version) or confirm PuTTY is installed, and verify you can open `shopsphere-network` in OCI Console.

---

## 3. Generate SSH Keys & Record Your Public IPv4

Create **one** RSA 4096 SSH key pair on your local Windows machine using **PuTTYgen**. You will use **`shopsphere-key.ppk`** inside **PuTTY & Pageant** on your laptop, and paste the single-line OpenSSH public key (**`shopsphere-key.pub`**) into **`shopsphere-bastion-vm`** and every remaining private server you create later.

### 3.1 Generate the SSH Key Pair with PuTTYgen (Recommended for Windows PuTTY)

1. Install the latest **64-bit PuTTY suite** (`putty.exe`, `puttygen.exe`, `pageant.exe`) from <https://www.putty.org/>.
2. Open **PuTTYgen** from the Windows Start Menu.
3. At the bottom under **Parameters**:
   - **Type of key to generate:** Select **RSA**
   - **Number of bits in a generated key:** Enter **`4096`**
4. Click **Generate** and move your mouse randomly over the blank area until the green bar finishes.
5. Set **Key comment:** `shopsphere-bastion-key`.
6. Enter a strong **Key passphrase** and **Confirm passphrase** *(Pageant caches it so you only type it once per session)*.
7. **Save your PuTTY Private Key (`.ppk`):**
   - Create the folder `C:\Users\<YourName>\.ssh\` if it does not already exist.
   - Click **Save private key** → save as **`C:\Users\<YourName>\.ssh\shopsphere-key.ppk`**. *(Never copy or share this file!)*
8. **Save your Single-Line OCI Public Key (`shopsphere-key.pub`) — CRITICAL STEP:**
   - **Do NOT click PuTTYgen's "Save public key" button** — that saves a multi-line SSH2 file (`---- BEGIN SSH2 PUBLIC KEY ----`) which OCI Console rejects.
   - Instead, click inside the top box labeled **"Public key for pasting into OpenSSH authorized_keys file:"** → press **Ctrl+A**, then **Ctrl+C**.
   - Open **Notepad** → press **Ctrl+V** → confirm it is **one single line** starting with `ssh-rsa AAAAB3Nza...` and ending with `shopsphere-bastion-key`.
   - Click **File → Save As** → change **Save as type** to **All Files (`*.*`)** → save as **`C:\Users\<YourName>\.ssh\shopsphere-key.pub`**.
9. *(Optional)* If you also want an OpenSSH-format private key for PowerShell/Git Bash later: in PuTTYgen click **Conversions → Export OpenSSH key** → save as `C:\Users\<YourName>\.ssh\shopsphere-key`.

> **Key files summary on your local machine:**
> - **`shopsphere-key.ppk`** — PuTTY **PRIVATE key** loaded into **PuTTY & Pageant** *(stays strictly on your laptop)*.
> - **`shopsphere-key.pub`** — Single-line OpenSSH **PUBLIC key** (`ssh-rsa AAAAB3Nza...`) pasted into **OCI Console**.

### 3.2 Alternative: Generate Keys via OpenSSH Terminal & Convert to `.ppk`

*(Skip this section if you already generated `shopsphere-key.ppk` and `shopsphere-key.pub` with PuTTYgen in 3.1.)*

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.ssh" | Out-Null
ssh-keygen -t rsa -b 4096 -f "$env:USERPROFILE\.ssh\shopsphere-key" -C "shopsphere-bastion-key"
icacls "$env:USERPROFILE\.ssh\shopsphere-key" /inheritance:r /grant:r "$($env:USERNAME):R"
```

**Linux / macOS / Git Bash:**

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
ssh-keygen -t rsa -b 4096 -f ~/.ssh/shopsphere-key -C "shopsphere-bastion-key"
chmod 600 ~/.ssh/shopsphere-key
chmod 644 ~/.ssh/shopsphere-key.pub
```

**Convert to `.ppk` for PuTTY:** Open **PuTTYgen** → click **Load** → set file filter to **All Files (`*.*`)** → select `C:\Users\<YourName>\.ssh\shopsphere-key` → enter passphrase → click **Save private key** → save as `C:\Users\<YourName>\.ssh\shopsphere-key.ppk`.

### 3.3 Record Your Local Machine's Public IPv4 Address

Run one of these on your local machine *(note: in Windows PowerShell, use `curl.exe` instead of `curl`)*:

**Windows Command Prompt (CMD) or PowerShell:**

```powershell
curl.exe -4 -s https://ifconfig.me
```

**PowerShell native fallback:**

```powershell
(Invoke-RestMethod -Uri https://api.ipify.org)
```

**Git Bash / Linux / macOS:**

```bash
curl -4 -s https://ifconfig.me
```

Write down the **IPv4 address** (example: `49.207.12.34` — must be 4 numbers separated by dots, **not** an IPv6 address) as **`<YOUR_IPV4>`**.

> **Dynamic home IP tip:** If your internet router restarts and your public IP changes later, run `curl.exe -4 -s https://ifconfig.me` again and update NSG Rule #1 with your new `<YOUR_IPV4>/32`.

✅ **Verify:** Confirm `C:\Users\<YourName>\.ssh\shopsphere-key.ppk` exists for PuTTY, open `shopsphere-key.pub` in Notepad (or run `Get-Content "$env:USERPROFILE\.ssh\shopsphere-key.pub"`) to confirm it is **one single line** starting with `ssh-rsa `, and confirm `<YOUR_IPV4>` is saved.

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
   - **Subnet Access:** ✅ **Public Subnet** *(required so `shopsphere-bastion-vm` gets a Public IP for direct SSH login)*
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
| **1** | **Ingress** | CIDR | **`<YOUR_IPV4>/32`** | TCP | **`22`** | **Direct SSH ONLY from your laptop** |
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
     - **Image:** **Oracle Linux 9** *(default SSH username: `opc` — recommended)* **or** **Ubuntu 24.04** *(default SSH username: `ubuntu`)*.
     - **Shape:** **`VM.Standard.A1.Flex`** (`1` OCPU, `6` GB RAM — Always Free $0). If *Out of host capacity*, choose **`VM.Standard.E2.1.Micro`** (Always Free $0).
   - **Primary VNIC Information (Networking) → Edit:**
     - **Primary network:** Select existing VCN → **`shopsphere-vcn`**
     - **Subnet:** Select existing subnet → **`shopsphere-bastion-subnet`** (`10.0.5.0/24`, Public)
     - **Private IPv4 address:** Automatically assign *(or manually set `10.0.5.10`)*
     - **Public IPv4 address:** ✅ **Assign a public IPv4 address**
     - **Network security groups:** ✅ Check **Use network security groups to control traffic** → select **`shopsphere-bastion-nsg`**
   - **Add SSH keys:**
     - Select **Paste public keys** (or **Choose public key files** → upload `shopsphere-key.pub`).
     - Paste the exact single line from `shopsphere-key.pub` starting with `ssh-rsa AAAAB3...`.
   - **Show advanced options → Tags:** Add `shopsphere.environment = dev`, `shopsphere.owner`, `shopsphere.cost-center`.
4. Click **Create** and wait **1–2 minutes** until State shows **Running**.
5. Copy and save in `phase2-notes.md`:
   - **Public IP address:** `<BASTION_PUBLIC_IP>`
   - **Private IP address:** `<BASTION_PRIVATE_IP>` (e.g. `10.0.5.10`)

✅ **Verify:** `shopsphere-bastion-vm` is **Running**, has a **Public IPv4 address**, and shows **`shopsphere-bastion-nsg`** attached under **Primary VNIC**.

---

## 8. Step-by-Step SSH Access to `shopsphere-bastion-vm` (PuTTY & OpenSSH)

Use **Option A (Windows PuTTY + Pageant — recommended for Windows local machines)** OR **Option B (Direct OpenSSH Terminal)**. Both use **SSH Agent Forwarding** so your private key stays **only on your laptop** and is never copied to the Bastion server.

### 8.1 Option A (Recommended): Windows PuTTY + Pageant

**Step 1 — Load `shopsphere-key.ppk` into Pageant (required for jumping to private servers):**

1. Open **Pageant** from the Windows Start Menu *(look in the bottom-right Windows taskbar tray `^` for the small computer-with-hat icon)*.
2. Right-click the **Pageant** tray icon → **Add Key** → select `C:\Users\<YourName>\.ssh\shopsphere-key.ppk` → enter your passphrase → click **OK**.
3. Right-click **Pageant → View Keys** and confirm `ssh-rsa 4096 ... shopsphere-bastion-key` appears in the list.

**Step 2 — Configure, Save, and Connect in PuTTY:**

1. Open **PuTTY** → **Session**:
   - **Host Name (or IP address):** `<BASTION_PUBLIC_IP>`
   - **Port:** `22`
   - **Connection type:** `SSH`
2. In the left sidebar, go to **Connection → Data**:
   - **Auto-login username:** `opc` *(if you selected Oracle Linux 9)* or `ubuntu` *(if you selected Ubuntu 24.04)*.
3. Go to **Connection → SSH → Auth → Credentials** *(on older PuTTY versions: **Connection → SSH → Auth**)*:
   - Click **Browse...** next to **Private key file for authentication** and select `C:\Users\<YourName>\.ssh\shopsphere-key.ppk`.
4. Go to **Connection → SSH → Auth**:
   - ✅ Check **Allow agent forwarding** *(lets you SSH from Bastion into private OKE/DB servers using Pageant without storing any key on the Bastion)*.
5. Go to **Connection**:
   - Set **Seconds between keepalives (0 to turn off):** `60`
   - ✅ Check **Enable TCP keepalives (SO_KEEPALIVE option)**.
6. Click **Session** at the top of the left sidebar:
   - Under **Saved Sessions**, enter `shopsphere-bastion` and click **Save**.
   - Click **Open**.
7. On first login, click **Accept** on the **PuTTY Security Alert** (server host key prompt). You are now connected to `shopsphere-bastion-vm`!

> **Next time you connect:** Just open **Pageant** (add `shopsphere-key.ppk`), open **PuTTY**, double-click **`shopsphere-bastion`**, and you are straight in.

---

### 8.2 Option B: Direct OpenSSH Terminal (PowerShell / Git Bash / Linux / macOS)

**Step 1 — Start `ssh-agent` and load your private key on your laptop:**

*Linux / macOS / Git Bash:*

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/shopsphere-key
ssh-add -l
```

*Windows PowerShell (run once as Administrator if `ssh-agent` service is disabled):*

```powershell
Set-Service -Name ssh-agent -StartupType Automatic
Start-Service ssh-agent
ssh-add "$env:USERPROFILE\.ssh\shopsphere-key"
ssh-add -l
```

**Step 2 — Connect to `shopsphere-bastion-vm` via SSH with Agent Forwarding (`-A`):**

```bash
# If you chose Oracle Linux 9:
ssh -A -i ~/.ssh/shopsphere-key opc@<BASTION_PUBLIC_IP>

# If you chose Ubuntu 24.04:
ssh -A -i ~/.ssh/shopsphere-key ubuntu@<BASTION_PUBLIC_IP>
```

Type `yes` when prompted to trust the server's fingerprint on first login.

**Step 3 — Save a short SSH shortcut on your laptop (`~/.ssh/config`):**

Add this block to `~/.ssh/config` (on Windows: `C:\Users\<YourName>\.ssh\config`) so next time you simply type **`ssh shopsphere-bastion`**:

```sshconfig
Host shopsphere-bastion
    HostName <BASTION_PUBLIC_IP>
    User opc
    IdentityFile ~/.ssh/shopsphere-key
    IdentitiesOnly yes
    ForwardAgent yes
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

*(Change `User opc` to `User ubuntu` if you chose Ubuntu 24.04.)*

---

### 8.3 Verify Agent Forwarding & Install Essential Tools Inside `shopsphere-bastion-vm`

Once logged into `shopsphere-bastion-vm`, run:

```bash
hostname && hostname -I
ssh-add -l                 # Must list shopsphere-bastion-key forwarded from your laptop!
```

Install `tmux` and `nc`:

```bash
# Oracle Linux 9
sudo dnf install -y tmux nmap-ncat

# Ubuntu 24.04
sudo apt-get update && sudo apt-get install -y tmux netcat-openbsd
```

Start a persistent `tmux` session (if your Wi-Fi drops, reconnect and run the same command to resume):

```bash
tmux new -As bastion
```

Add short SSH aliases inside `shopsphere-bastion-vm` for your remaining private servers:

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

*(Contains only private IPs and usernames — zero private keys. Update the IPs as you build each private server.)*

✅ **Verify:** You are logged into `shopsphere-bastion-vm`, `ssh-add -l` prints your key, and `tmux` + `nc` are installed.

---

## 9. Access Every Remaining Private Server Through This Bastion via SSH

### 9.1 Requirements for Every New Private Linux Server or OKE Node Pool

Whenever you create any remaining private server in OCI Console (Phase 5 OKE worker nodes, private app servers, or Linux DB VMs):

1. **Private Subnet:** Place it in a **Private Subnet** (`10.0.2.0/24`, `10.0.4.0/24`, etc.) with **NO public IP**.
2. **NSG Rule:** Attach an NSG with **Ingress → Source Type: Network Security Group → `shopsphere-bastion-nsg` → TCP `22`**.
3. **SSH Key:** Paste the **exact same single-line public key** from `shopsphere-key.pub` (`ssh-rsa AAAAB3...`).

### 9.2 Method 1 — SSH from Inside `shopsphere-bastion-vm`

```bash
# 1. Test private TCP port 22 connectivity
nc -zv -w 5 <TARGET_PRIVATE_IP> 22

# 2. SSH straight into the private server (your laptop's ssh-agent / Pageant authenticates you!)
ssh opc@<TARGET_PRIVATE_IP>       # Oracle Linux / OKE worker node
ssh ubuntu@<TARGET_PRIVATE_IP>    # Ubuntu private server
ssh worker-1                      # Using alias from section 8.3
```

### 9.3 Method 2 — One-Command Direct `ProxyJump` & `scp` from Your Laptop (OpenSSH)

Add any private server below `Host shopsphere-bastion` in **`~/.ssh/config` on your laptop**:

```sshconfig
Host worker-1
    HostName 10.0.2.15
    User opc
    ProxyJump shopsphere-bastion
    IdentityFile ~/.ssh/shopsphere-key
    IdentitiesOnly yes
```

Now run directly from your laptop terminal:

```bash
ssh worker-1
scp ./app.yaml worker-1:/tmp/
```

### 9.4 Direct Private Access to OKE Cluster & MySQL HeatWave (Later Phases)

- **Phase 5 (Private OKE API, `10.0.3.x:6443`):** Run `kubectl` and `helm` directly inside `shopsphere-bastion-vm` (Rule #5).
- **Phase 7 (Private MySQL HeatWave, `10.0.4.x:3306`):** Run `mysql -h <DB_PRIVATE_IP> -P 3306 -u shopsphere_dba -p --ssl-mode=REQUIRED` directly inside `shopsphere-bastion-vm` (Rule #7).

---

## 10. Validation Checklist

| # | Check | Done |
|---|---|---|
| 1 | RSA 4096 SSH key pair generated (`shopsphere-key` private + single-line `shopsphere-key.pub`) with locked permissions | ☐ |
| 2 | `shopsphere-vcn` (`10.0.0.0/16`, DNS `shopsphere`), `shopsphere-igw`, and `shopsphere-public-rt` exist in `shopsphere-network` | ☐ |
| 3 | `shopsphere-bastion-subnet` (`10.0.5.0/24`, Public) uses locked-down empty **`shopsphere-public-sl`** (NOT Default Security List) | ☐ |
| 4 | `shopsphere-bastion-nsg` allows Ingress TCP `22` **only** from `<YOUR_IPV4>/32` and Egress TCP `22` to `10.0.0.0/16` | ☐ |
| 5 | `shopsphere-bastion-vm` is **Running** with a Public IP and `shopsphere-bastion-nsg` attached | ☐ |
| 6 | SSH login works (`ssh shopsphere-bastion` or PuTTY) and `ssh-add -l` prints your key inside `shopsphere-bastion-vm` | ☐ |
| 7 | Zero private keys (`shopsphere-key` / `*.ppk`) exist inside `shopsphere-bastion-vm` (`ls -la ~/.ssh/`) | ☐ |
| 8 | Jumping via SSH from `shopsphere-bastion-vm` to a private server works cleanly | ☐ |

---

## 11. Troubleshooting

| SSH / PuTTY Error | Exact Cause & Fix |
|---|---|
| **`Connection timed out`** | 1. Your public IP changed — run `curl.exe -4 -s https://ifconfig.me` (Windows) or `curl -4 -s https://ifconfig.me` (Linux/macOS) and update NSG Rule #1 to your new `<YOUR_IPV4>/32`.<br>2. Confirm `shopsphere-bastion-subnet` uses `shopsphere-public-rt` (`0.0.0.0/0 → shopsphere-igw`).<br>3. Confirm `shopsphere-bastion-nsg` is attached to `shopsphere-bastion-vm`'s Primary VNIC.<br>4. If office/college Wi-Fi blocks outbound port `22`, test on a mobile hotspot and update `<YOUR_IPV4>/32`. |
| **`Unable to use key file (OpenSSH SSH-2 private key)`** (PuTTY) | You selected an OpenSSH private key instead of a `.ppk` file. In **PuTTY → Connection → SSH → Auth → Credentials**, select **`shopsphere-key.ppk`** saved from PuTTYgen. |
| **`Disconnected: No supported authentication methods available`** or **`Server refused our key`** | 1. Wrong username: set **Auto-login username** to **`opc`** for Oracle Linux 9 or **`ubuntu`** for Ubuntu 24.04.<br>2. Wrong public key pasted in OCI Console: you must paste the **single line** starting with `ssh-rsa AAAAB3...` from PuTTYgen's top box (`shopsphere-key.pub`) — **never** the multi-line file from PuTTYgen's *Save public key* button.<br>3. Make sure `shopsphere-key.ppk` belongs to the exact same key pair whose public key you pasted into OCI Console. |
| **`WARNING: UNPROTECTED PRIVATE KEY FILE!`** (OpenSSH) | Private key permissions are too open.<br>• Linux/macOS/Git Bash: `chmod 600 ~/.ssh/shopsphere-key`<br>• Windows PowerShell: `icacls "$env:USERPROFILE\.ssh\shopsphere-key" /inheritance:r /grant:r "$($env:USERNAME):R"` |
| **`ssh-add -l` fails inside Bastion or jump says `Permission denied (publickey)`** | 1. Open **Pageant** on Windows and verify `shopsphere-key.ppk` is loaded (**View Keys**), or load into `ssh-agent` (`ssh-add ~/.ssh/shopsphere-key`).<br>2. Reconnect with PuTTY **Allow agent forwarding** checked (and click **Save** on your session!) or OpenSSH **`-A`**.<br>3. Confirm the target private server has the same `shopsphere-key.pub`. |
| **Jump from Bastion to private server hangs / times out** | 1. Target NSG missing **Ingress** from Source NSG **`shopsphere-bastion-nsg`** TCP `22`.<br>2. `shopsphere-bastion-nsg` missing Rule #2 (**Egress** CIDR `10.0.0.0/16` TCP `22`). |
| **Session disconnects when idle** | In PuTTY set **Connection → Seconds between keepalives: `60`** and check **Enable TCP keepalives** (or `ServerAliveInterval 60` in `~/.ssh/config`), and work inside `tmux new -As bastion`. |
| **`dnf` or `apt` fails inside `shopsphere-bastion-vm`** | Verify `shopsphere-bastion-nsg` has Egress Rules #3 (`0.0.0.0/0` TCP `443`) and #4 (`0.0.0.0/0` TCP `80`). |

---

## 12. Pitfalls and Hardening Checklist

### 12.1 Harden `sshd` on `shopsphere-bastion-vm`

Run inside `shopsphere-bastion-vm`:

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

> Keep your current SSH session open and verify a **second** SSH login succeeds before closing the first one.

### 12.2 Pitfalls

1. **Leaving Default Security List attached to `shopsphere-bastion-subnet`.** It opens TCP `22` to `0.0.0.0/0` and bypasses your NSG lock.
2. **Copying `shopsphere-key` or `shopsphere-key.ppk` onto the Bastion server.** Always keep private keys strictly on your laptop and use **Agent Forwarding (`ssh -A` / Pageant)** or **`ProxyJump`**.
3. **Opening NSG Rule #1 to `0.0.0.0/0`.** Always restrict Ingress TCP `22` to `<YOUR_IPV4>/32`.
4. **Using PuTTYgen's "Save public key" button for OCI.** OCI requires the single-line OpenSSH format (`ssh-rsa ...`) from `shopsphere-key.pub`.

### 12.3 Hardening checklist

- [ ] `shopsphere-public-sl` attached with 0 rules (Default Security List removed)
- [ ] `shopsphere-bastion-nsg` Ingress TCP `22` locked strictly to `<YOUR_IPV4>/32`
- [ ] `sshd` hardened (`PasswordAuthentication no`, `PermitRootLogin no`) and tested
- [ ] `ls -la ~/.ssh/` on `shopsphere-bastion-vm` confirms zero private keys stored on the VM
- [ ] Every remaining ShopSphere server stays strictly in a private subnet with no public IP

---

*End of Phase 2 (Manual). Next: **[Phase 3](./Phase-3.md)** – OCI Networking (VCN, Gateways, Subnets & NSGs).*
