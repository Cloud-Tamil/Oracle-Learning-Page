# Phase 7 (Manual) – MySQL HeatWave, Object Storage & Persistent Volumes

Give ShopSphere the three storage layers it needs, all **private by default**:

1. A managed **MySQL HeatWave** DB system for relational data, with per-service schemas and least-privilege users.
2. **Object Storage** buckets for product images and database backups.
3. **Persistent volumes** on OKE for in-cluster stateful components (RabbitMQ, Redis and similar).

Everything is done **by hand** in the OCI Console and a terminal.

> **Builds on Phases 1 to 6.**
> - Compartment: DB system and buckets go in **`shopsphere-data`** (Phase 1 hierarchy). Persistent volumes are created by the cluster in `shopsphere-platform`.
> - Network: `shopsphere-db-subnet` (`10.0.4.0/24`, private), `shopsphere-oke-worker-subnet` (`10.0.2.0/24`), `shopsphere-bastion-subnet` (`10.0.5.0/24`).
> - Access to the private DB goes directly from **`shopsphere-bastion-vm`** via **PuTTY** (Phase 2, allowed by `shopsphere-bastion-nsg` → `shopsphere-database-nsg` TCP `3306`) — no local tunnel required! *(Optional fallback: OCI Managed Bastion port-forwarding session.)*
> - Cluster namespace: `shopsphere`. Pull secret: `ocir-secret` (Phase 6).
> - Groups: `shopsphere-dba`, `shopsphere-admins`, `shopsphere-developers`, `shopsphere-readonly`.
> - Tags: apply the three Phase 1 tags to every resource.

> **How to use this guide:** Work top to bottom, tick each ✅ **Verify**, and keep non-secret values in `docs/phase7-notes.md` (git-ignored). **Never** write passwords into that file.

---

## Table of Contents

1. [Objective and Design](#1-objective-and-design)
2. [Pre-flight Checks](#2-pre-flight-checks)
3. [IAM Amendments](#3-iam-amendments)
4. [Network Rules for the Database](#4-network-rules-for-the-database)
5. [Create the MySQL HeatWave DB System](#5-create-the-mysql-heatwave-db-system)
6. [Connect Through the Bastion](#6-connect-through-the-bastion)
7. [Create Schemas and Tables](#7-create-schemas-and-tables)
8. [Create Least-Privilege Application Users](#8-create-least-privilege-application-users)
9. [Kubernetes Secrets and a Connection Test](#9-kubernetes-secrets-and-a-connection-test)
10. [Backups and a Restore Drill](#10-backups-and-a-restore-drill)
11. [Create the Object Storage Buckets](#11-create-the-object-storage-buckets)
12. [Serving Product Images Safely](#12-serving-product-images-safely)
13. [Lifecycle and Protection](#13-lifecycle-and-protection)
14. [Persistent Volumes for Kubernetes](#14-persistent-volumes-for-kubernetes)
15. [Validation Checklist](#15-validation-checklist)
16. [Troubleshooting](#16-troubleshooting)
17. [Pitfalls and Hardening Checklist](#17-pitfalls-and-hardening-checklist)
18. [Clean Up](#18-clean-up)

---

## 1. Objective and Design

### 1.1 Architecture

```text
OKE pods (worker subnet 10.0.2.0/24)
   │  TCP 3306, TLS required
   ▼
MySQL HeatWave DB system  ── shopsphere-db-subnet (10.0.4.0/24, private, no public IP)
   ▲
   │  Bastion port forward (admins only, short TTL)
Admin workstation

Pods / admins ──► Service Gateway ──► Object Storage
                                      ├── shopsphere-assets   (private; PAR / app-generated URLs)
                                      └── shopsphere-backups  (private; versioned; DBA-only)

OKE StatefulSets ──► Block Volume (CSI) for RabbitMQ, Redis, caches
```

### 1.2 What each layer is for

| Layer | Use it for | Do **not** use it for |
|---|---|---|
| MySQL HeatWave | Users, products, orders, payments | Files, queues, caches |
| Object Storage | Product images, exported backups | Relational queries |
| Block Volume PVs | In-cluster stateful pods (queue state, cache) | Replacing the managed database |

### 1.3 Corrections and design improvements

| Common statement | Better picture |
|---|---|
| "Point automatic backups at the `shopsphere-backups` bucket" | DB system **automatic and manual backups are stored by the MySQL service itself**, not in your bucket. The bucket is for **logical dumps** you create and for imports (section 10) |
| "Create one `shopsphere` database for all services" | In microservices each service should own its data. This guide uses **one schema per service**, grants at schema level, and uses **no cross-service foreign keys** (an order does not hold a hard FK into `users`) |
| "Add foreign keys later" | Add the ones that live **inside one service** now (`order_items` → `orders`, `products` → `categories`). Reference other services by ID only |
| "`FLOAT` is wrong for money, use DECIMAL" | Correct. Also add `CHECK` constraints, a `currency` column and `NOT NULL` on money columns |
| "Host pattern `'%'` is acceptable because the DB is private" | Use the **worker subnet pattern** (`10.0.2.%`). With flannel overlay networking, pod traffic reaches the DB from the **node IP**; with VCN-native pod networking it comes from the **pod subnet**. Verify what the DB sees (section 9.3) |
| "Public bucket for assets is fine for a demo" | Keep both buckets **private** and hand out **time-limited URLs**. A public bucket is hard to undo once URLs are embedded and cached |
| "Use the DB admin user for admin tasks from pods" | The admin account never goes into the cluster. Only per-service users do |
| "`oci-bv-encrypted` and `oci-fss` storage classes exist" | OKE ships `oci` and `oci-bv`. **Encrypted and File Storage classes are ones you create yourself** |
| "`requests.storage: 10Gi`" | OCI block volumes have a **minimum of 50 GB**. A smaller request is rounded up and billed at 50 GB |
| "`read all-resources` is a safe read-only grant" | In Phase 1 it also lets `shopsphere-developers` and `shopsphere-readonly` **read objects**, including database backups. Section 3.2 fixes this |
| "Phase 1 DBAs use `database-family`" | That covers the Oracle Database service. MySQL HeatWave uses **`mysql-family`**. Section 3.1 adds it |

---

## 2. Pre-flight Checks

| Check | How |
|---|---|
| Cluster healthy & `kubectl` working on `shopsphere-bastion-vm` | `kubectl get nodes` inside PuTTY (Phase 2 & 5) |
| Namespace `shopsphere` and `ocir-secret` exist | `kubectl -n shopsphere get secret ocir-secret` |
| `shopsphere-bastion-vm` **Running** & PuTTY connected | Phase 2 (`shopsphere-bastion-nsg` has Egress TCP `3306` → `shopsphere-database-nsg`) |
| `shopsphere-data` compartment **Active** | Identity & Security → Compartments |
| You know your CNI type | Flannel overlay or VCN-native (Phase 5 ADR) |
| Budget alerts active | MySQL HeatWave and block volumes cost money |
| MySQL client installed on `shopsphere-bastion-vm` | Oracle Linux: `sudo dnf install -y mysql` / Ubuntu: `sudo apt install -y mysql-client` |
| A password manager is ready | For the admin and service passwords |

Install helpers on the workstation:

```bash
sudo apt update
sudo apt install -y mysql-client openssl gnupg
mysql --version
```

✅ **Verify:** `kubectl` reaches the cluster, and `mysql --version` prints a version.

---

## 3. IAM Amendments

### 3.1 MySQL and Object Storage policies

1. Menu → **Identity & Security** → **Policies**; compartment **root**.
2. **Create policy**: name `shopsphere-data-policies`, description `Data tier access for ShopSphere`.
3. Manual editor (replace `<region>` with the region identifier, for example `ap-mumbai-1`):

```text
Allow group shopsphere-dba to manage mysql-family in compartment Shopsphere:shopsphere-data
Allow group shopsphere-dba to manage object-family in compartment Shopsphere:shopsphere-data
Allow group shopsphere-dba to use virtual-network-family in compartment Shopsphere:shopsphere-network
Allow group shopsphere-readonly to inspect mysql-family in compartment Shopsphere:shopsphere-data
Allow service objectstorage-<region> to manage object-family in compartment Shopsphere:shopsphere-data
```

> The last statement lets the Object Storage **lifecycle engine** move and delete objects for you. Without it, lifecycle rules (section 13) silently fail.
>
> If your groups live in a non-default identity domain, use `'Domain'/'group'` syntax. MySQL resource names in policies can change, so use the policy builder's autocomplete if a statement is rejected.

### 3.2 Phase 1 amendment: stop broad reads from exposing backups

Phase 1's `shopsphere-core-policies` contains:

```text
Allow group shopsphere-developers to read all-resources in compartment Shopsphere
Allow group shopsphere-readonly to read all-resources in compartment Shopsphere
Allow group shopsphere-network-admins to read all-resources in compartment Shopsphere
```

`all-resources` includes **object reads**, so these groups could download database backups. OCI has **no deny rules**, so you must remove the broad grants and replace them with explicit ones:

1. Open `shopsphere-core-policies` → **Edit policy statements**.
2. **Delete** the three `read all-resources` lines above.
3. **Add**:

```text
Allow group shopsphere-developers to inspect all-resources in compartment Shopsphere
Allow group shopsphere-developers to read instance-family, virtual-network-family, cluster-family, repos, buckets, metrics, alarms in compartment Shopsphere

Allow group shopsphere-readonly to inspect all-resources in compartment Shopsphere
Allow group shopsphere-readonly to read instance-family, virtual-network-family, cluster-family, repos, buckets, metrics, alarms in compartment Shopsphere

Allow group shopsphere-network-admins to inspect all-resources in compartment Shopsphere
Allow group shopsphere-network-admins to read instance-family, cluster-family, buckets, metrics, alarms in compartment Shopsphere
```

4. Save, then re-test with a non-DBA user (section 15, check 3).

> `read buckets` shows bucket **metadata only**, not object contents. If a statement is rejected, build it with the policy builder.

### 3.3 Workload identity for pods that use Object Storage (template)

Apply when the product service needs to write images or create URLs. Replace the placeholders:

```text
Allow any-user to manage objects in compartment Shopsphere:shopsphere-data
  where all {
    request.principal.type = 'workload',
    request.principal.namespace = 'shopsphere',
    request.principal.service_account = 'product-sa',
    request.principal.cluster_id = '<CLUSTER_OCID>',
    target.bucket.name = 'shopsphere-assets'
  }
```

> Creating pre-authenticated requests from code needs an additional permission. Check the **Object Storage policy reference** for the PAR permission name before granting it.

✅ **Verify:** Both policies are **Active**, and the three `read all-resources` lines are gone.

---

## 4. Network Rules for the Database

### 4.1 Allowed paths

| Source | Port | Purpose |
|---|---|---|
| Worker subnet `10.0.2.0/24` (or the worker NSG) | TCP 3306 | Application pods |
| Bastion subnet `10.0.5.0/24` | TCP 3306 | Admin access through Bastion sessions |
| Nothing else | | No `0.0.0.0/0`, no `33060` unless you use the X protocol |

### 4.2 Where to put the rules

Phase 3 created `shopsphere-database-nsg` (3306 from workers). Whether MySQL DB systems accept an NSG depends on what the create wizard offers.

- **If the wizard has a Network security groups field:** attach `shopsphere-database-nsg` and add the Bastion rule (below).
- **If it does not:** use a **security list** on the DB subnet.

Add this ingress rule to `shopsphere-database-nsg` (if used):

| Dir | Source | Protocol | Port | Description |
|---|---|---|---|---|
| Ingress | CIDR `10.0.5.0/24` | TCP | 3306 | Bastion sessions |

**Security list fallback** (Networking → `shopsphere-vcn` → Security lists → Create):

1. Name `shopsphere-db-sl`, ingress rules (stateful):

| Source | Protocol | Port | Description |
|---|---|---|---|
| `10.0.2.0/24` | TCP | 3306 | Workers |
| `10.0.5.0/24` | TCP | 3306 | Bastion |
| `10.0.0.0/16` | ICMP 3,4 | n/a | Path MTU |

2. Open `shopsphere-db-subnet` → **Edit** → replace `shopsphere-private-sl` with `shopsphere-db-sl`.

> The worker NSG already has egress to the database NSG on 3306 (Phase 3). If you use a security list instead of an NSG, change that worker egress rule to **CIDR `10.0.4.0/24`, TCP 3306**.

✅ **Verify:** Only the worker and Bastion sources can reach the DB subnet on 3306, in either the NSG or the security list.

---

## 5. Create the MySQL HeatWave DB System

### 5.1 Open the service

Menu (☰) → **Databases** → **HeatWave MySQL** (it may appear as **MySQL**) → **DB systems**. Set the compartment to **`shopsphere-data`**.

### 5.2 Create

Click **Create DB system** and fill in:

| Section | Field | Value |
|---|---|---|
| Basics | Name | `shopsphere-mysql` |
| Basics | Compartment | `shopsphere-data` |
| Basics | Type | **Standalone** for learning (use **High availability** for production) |
| Admin | Username | A non-obvious name such as `shopsphere_dba` (avoid `admin`, `root`) |
| Admin | Password | Long, random, from your password manager |
| Network | VCN | Click **(Change compartment)** → **`shopsphere-network`** → select `shopsphere-vcn` |
| Network | Subnet | Click **(Change compartment)** → **`shopsphere-network`** → select `shopsphere-db-subnet` (`10.0.4.0/24`, Private) |
| Network | NSG | Click **(Change compartment)** → **`shopsphere-network`** → select `shopsphere-database-nsg` *(if offered)* |
| Placement | Availability domain | Pick one; remember it |
| Hardware | Shape | Smallest suitable shape. See the note on the Always Free shape below |
| Hardware | Data storage | Start small (for example 50 GB); it can grow |
| HeatWave | Cluster | **Off** (you need the OLTP engine only) |
| Backup | Automatic backups | ✅ Enabled |
| Backup | Retention | 7 to 14 days |
| Backup | Point-in-time recovery | ✅ Enabled (if available) |
| Advanced | Port | `3306` (leave the X protocol port unused) |
| Advanced | Deletion protection / final backup | ✅ Enable whatever your wizard offers |
| Advanced | Maintenance window | A low-traffic window |
| Tags | | The three Phase 1 tags |

Click **Create** and wait for **Active** (it can take 10 to 20 minutes).

> **Always Free option:** An Always Free MySQL shape exists in some tenancies and regions with tight limits (single instance, no HA, small storage). If it is not offered, use the smallest paid shape. The steps are identical. Check current limits and pricing before you start.

### 5.3 Record these (non-secret) values

| Value | Where |
|---|---|
| `DB_PRIVATE_IP` | DB system details → Endpoint |
| `DB_HOSTNAME` | DB system details → Endpoint hostname (FQDN) |
| `DB_PORT` | `3306` |

> Prefer the **hostname** in application configuration, and the **IP** for the Bastion session target.

✅ **Verify:** DB system **Active**; the endpoint is a **private IP** in `10.0.4.0/24`; no public endpoint exists.

---

## 6. Connect Through the Bastion

### 6.1 Option A (Recommended): Connect Directly from `shopsphere-bastion-vm` via PuTTY

Because **`shopsphere-bastion-vm`** (Phase 2) runs inside `shopsphere-vcn` and `shopsphere-database-nsg` allows **Ingress TCP `3306` from `shopsphere-bastion-nsg`**, log in to **`shopsphere-bastion-vm` via PuTTY** and connect straight to `<DB_PRIVATE_IP>` — **no SSH tunnel needed!**

```bash
# Install MySQL client on shopsphere-bastion-vm (first time only)
sudo dnf install -y mysql            # Oracle Linux 9
# sudo apt-get install -y mysql-client   # Ubuntu 24.04

# Connect without saving passwords in ~/.mysql_history
export MYSQL_HISTFILE=/dev/null
mysql -h <DB_PRIVATE_IP> -P 3306 -u shopsphere_dba -p --ssl-mode=REQUIRED
```

> **Why `MYSQL_HISTFILE=/dev/null`:** the `mysql` client records every statement, including `CREATE USER ... IDENTIFIED BY '...'`, in `~/.mysql_history`.

---

### 6.2 Option B (Optional): Connect from Local Laptop via OCI Managed Bastion Tunnel

*(Skip this if you used Option A on `shopsphere-bastion-vm` above.)*

1. Identity & Security → **Bastion** → `shopspherebastion` → **Create session** (`SSH port forwarding`, IP `<DB_PRIVATE_IP>`, Port `3306`, TTL `60` min).
2. Run the copied tunnel command on local port `3307`:
   ```bash
   ssh -i ~/.ssh/shopsphere_bastion -N -L 3307:<DB_PRIVATE_IP>:3306 \
     -p 22 <SESSION_OCID>@host.bastion.<region>.oci.oraclecloud.com
   ```
3. In a second terminal:
   ```bash
   export MYSQL_HISTFILE=/dev/null
   mysql -h 127.0.0.1 -P 3307 -u shopsphere_dba -p --ssl-mode=REQUIRED
   ```

### 6.3 Confirm TLS and version

```sql
STATUS;
SHOW VARIABLES LIKE 'version';
```

Look for an `SSL: Cipher in use` line.

✅ **Verify:** You get a `mysql>` prompt through the tunnel, using TLS; closing the tunnel breaks the connection.

---

## 7. Create Schemas and Tables

### 7.1 Design rules used here

| Rule | Reason |
|---|---|
| One schema per service | Isolated ownership and grants |
| `utf8mb4` and InnoDB | Full Unicode, transactional |
| `DECIMAL` for money, with `CHECK` | No rounding errors, no negatives |
| FKs **inside** a service only | Services stay independently deployable |
| IDs from other services are plain indexed columns | Loose coupling |
| `created_at` and `updated_at` | Auditing and debugging |

### 7.2 Create the schemas

```sql
CREATE DATABASE shopsphere_user         CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE DATABASE shopsphere_product      CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE DATABASE shopsphere_cart         CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE DATABASE shopsphere_order        CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE DATABASE shopsphere_payment      CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE DATABASE shopsphere_notification CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
```

> `shopsphere_cart` and `shopsphere_notification` stay empty until those services' data models are final. Creating the schemas now gives each service an identity and a grant target.

### 7.3 User service

```sql
USE shopsphere_user;

CREATE TABLE users (
  id            BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  username      VARCHAR(100) NOT NULL,
  email         VARCHAR(255) NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  status        VARCHAR(20)  NOT NULL DEFAULT 'ACTIVE',
  created_at    TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at    TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  CONSTRAINT uq_users_email    UNIQUE (email),
  CONSTRAINT uq_users_username UNIQUE (username),
  CONSTRAINT ck_users_status   CHECK (status IN ('ACTIVE','LOCKED','DISABLED'))
) ENGINE=InnoDB;
```

> `password_hash` stores a **slow password hash** (bcrypt or argon2) created by the application. Never store passwords or reversible encryption.

### 7.4 Product service

```sql
USE shopsphere_product;

CREATE TABLE categories (
  id   BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  CONSTRAINT uq_categories_name UNIQUE (name)
) ENGINE=InnoDB;

CREATE TABLE products (
  id          BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  category_id BIGINT UNSIGNED NULL,
  name        VARCHAR(255) NOT NULL,
  description TEXT,
  price       DECIMAL(10,2) NOT NULL,
  stock       INT UNSIGNED NOT NULL DEFAULT 0,
  image_key   VARCHAR(512) NULL,
  created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  CONSTRAINT ck_products_price CHECK (price >= 0),
  CONSTRAINT fk_products_category FOREIGN KEY (category_id) REFERENCES categories (id),
  KEY idx_products_category (category_id),
  KEY idx_products_name (name)
) ENGINE=InnoDB;
```

> `image_key` stores the **object name** in the `shopsphere-assets` bucket (section 12), never a full URL or a credential.

### 7.5 Order service

```sql
USE shopsphere_order;

CREATE TABLE orders (
  id           BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  user_id      BIGINT UNSIGNED NOT NULL,
  total_amount DECIMAL(10,2) NOT NULL,
  currency     CHAR(3) NOT NULL,
  status       VARCHAR(50) NOT NULL,
  created_at   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  CONSTRAINT ck_orders_total  CHECK (total_amount >= 0),
  CONSTRAINT ck_orders_status CHECK (status IN ('PENDING','PAID','SHIPPED','DELIVERED','CANCELLED')),
  KEY idx_orders_user (user_id),
  KEY idx_orders_status (status)
) ENGINE=InnoDB;

CREATE TABLE order_items (
  id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  order_id   BIGINT UNSIGNED NOT NULL,
  product_id BIGINT UNSIGNED NOT NULL,
  quantity   INT UNSIGNED NOT NULL,
  unit_price DECIMAL(10,2) NOT NULL,
  CONSTRAINT ck_items_quantity CHECK (quantity > 0),
  CONSTRAINT ck_items_price    CHECK (unit_price >= 0),
  CONSTRAINT fk_items_order FOREIGN KEY (order_id) REFERENCES orders (id) ON DELETE CASCADE,
  KEY idx_items_order (order_id),
  KEY idx_items_product (product_id)
) ENGINE=InnoDB;
```

> `unit_price` is a **snapshot** of the price at order time. Do not look it up from `products` later.
>
> Choose your currency policy (one currency or many) before launch; `currency` has no default on purpose.

### 7.6 Payment service

```sql
USE shopsphere_payment;

CREATE TABLE payments (
  id                BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  order_id          BIGINT UNSIGNED NOT NULL,
  payment_reference VARCHAR(100) NULL,
  amount            DECIMAL(10,2) NOT NULL,
  currency          CHAR(3) NOT NULL,
  status            VARCHAR(50) NOT NULL,
  created_at        TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at        TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  CONSTRAINT uq_payments_reference UNIQUE (payment_reference),
  CONSTRAINT ck_payments_amount    CHECK (amount >= 0),
  CONSTRAINT ck_payments_status    CHECK (status IN ('INITIATED','AUTHORIZED','CAPTURED','FAILED','REFUNDED')),
  KEY idx_payments_order (order_id),
  KEY idx_payments_status (status)
) ENGINE=InnoDB;
```

> Never store full card numbers or CVV here. Keep only the **reference** returned by your payment provider.

### 7.7 Check

```sql
SHOW DATABASES LIKE 'shopsphere%';
SELECT table_schema, table_name FROM information_schema.tables WHERE table_schema LIKE 'shopsphere%' ORDER BY 1,2;
SHOW CREATE TABLE shopsphere_order.order_items\G
```

### 7.8 Keep the schema in version control

Save the SQL above in `application/services/<service>/db/migrations/V1__init.sql` (one file per service) and commit it. From now on, schema changes go through **numbered migration files**, never ad hoc edits in a console session.

✅ **Verify:** Six `shopsphere_*` schemas exist; tables exist in user, product, order and payment; constraints appear in `SHOW CREATE TABLE`.

---

## 8. Create Least-Privilege Application Users

### 8.1 Plan

| MySQL user | Schema | Privileges | Why |
|---|---|---|---|
| `shopsphere_user_svc` | `shopsphere_user` | SELECT, INSERT, UPDATE | Accounts are disabled with `status`, not deleted |
| `shopsphere_product_svc` | `shopsphere_product` | SELECT, INSERT, UPDATE, DELETE | Catalog edits and removals |
| `shopsphere_cart_svc` | `shopsphere_cart` | SELECT, INSERT, UPDATE, DELETE | Carts are temporary |
| `shopsphere_order_svc` | `shopsphere_order` | SELECT, INSERT, UPDATE | Orders are cancelled, not deleted |
| `shopsphere_payment_svc` | `shopsphere_payment` | SELECT, INSERT, UPDATE | Payment records are kept |
| `shopsphere_notification_svc` | `shopsphere_notification` | SELECT, INSERT, UPDATE | Message log |
| `shopsphere_migrator` | all `shopsphere_*` | + CREATE, ALTER, INDEX, DROP, REFERENCES | **Only** used by deploy-time migrations |

> **Application users get no DDL rights.** A compromised service cannot drop or alter tables. Schema changes run under `shopsphere_migrator` from a controlled step.

### 8.2 Generate passwords

On your workstation (one per user), store each in your password manager immediately:

```bash
openssl rand -base64 24
```

### 8.3 Create users (host pattern from section 1.3)

Use the worker subnet pattern `10.0.2.%` (flannel overlay). For VCN-native pod networking use the **pod subnet** pattern instead (for example `10.0.6.%`). Confirm in section 9.3 before relying on it.

In your `mysql>` session (history disabled). Repeat per user, changing the name and password:

```sql
CREATE USER 'shopsphere_product_svc'@'10.0.2.%'
  IDENTIFIED BY '<PASTE_GENERATED_PASSWORD>'
  REQUIRE SSL
  PASSWORD EXPIRE NEVER;

GRANT SELECT, INSERT, UPDATE, DELETE ON shopsphere_product.* TO 'shopsphere_product_svc'@'10.0.2.%';
```

The remaining grants:

```sql
GRANT SELECT, INSERT, UPDATE         ON shopsphere_user.*         TO 'shopsphere_user_svc'@'10.0.2.%';
GRANT SELECT, INSERT, UPDATE, DELETE ON shopsphere_cart.*         TO 'shopsphere_cart_svc'@'10.0.2.%';
GRANT SELECT, INSERT, UPDATE         ON shopsphere_order.*        TO 'shopsphere_order_svc'@'10.0.2.%';
GRANT SELECT, INSERT, UPDATE         ON shopsphere_payment.*      TO 'shopsphere_payment_svc'@'10.0.2.%';
GRANT SELECT, INSERT, UPDATE         ON shopsphere_notification.* TO 'shopsphere_notification_svc'@'10.0.2.%';
```

> Create each `CREATE USER` first (with its own password), then the matching `GRANT`.

Migrator (one grant per schema, from the Bastion subnet side if you run migrations through the tunnel):

```sql
CREATE USER 'shopsphere_migrator'@'10.0.%'
  IDENTIFIED BY '<PASTE_GENERATED_PASSWORD>' REQUIRE SSL;

GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, DROP, REFERENCES
  ON shopsphere_order.* TO 'shopsphere_migrator'@'10.0.%';
-- repeat the GRANT for each shopsphere_* schema
```

> `10.0.%` covers the worker and Bastion subnets (the Bastion's private endpoint address is in `10.0.5.0/24`). Narrow it if you can.

### 8.4 Verify each user's privileges

```sql
SELECT user, host FROM mysql.user WHERE user LIKE 'shopsphere_%' ORDER BY user;
SHOW GRANTS FOR 'shopsphere_order_svc'@'10.0.2.%';
```

No account except the DBA should have `ALL PRIVILEGES`, `GRANT OPTION` or `*.*` grants.

### 8.5 Rotating a password with no downtime

MySQL keeps the **old and new** passwords valid during a rotation:

```sql
ALTER USER 'shopsphere_order_svc'@'10.0.2.%' IDENTIFIED BY '<NEW_PASSWORD>' RETAIN CURRENT PASSWORD;
-- update the Kubernetes secret, restart the workload, confirm it connects
ALTER USER 'shopsphere_order_svc'@'10.0.2.%' DISCARD OLD PASSWORD;
```

Rotate every 90 days and when anyone with access leaves.

✅ **Verify:** Seven service/migration users exist, each with the narrow grants above and `REQUIRE SSL`, none with global privileges.

---

## 9. Kubernetes Secrets and a Connection Test

### 9.1 Create one secret per service

Open the cluster tunnel (Phase 5 section 9), then, for each service (example: the order service). The password is typed without echo and never appears in history:

```bash
read -rs ORDER_DB_PASSWORD
# paste the password from your password manager, press Enter

kubectl create secret generic order-db \
  -n shopsphere \
  --from-literal=DB_HOST='<DB_HOSTNAME>' \
  --from-literal=DB_PORT='3306' \
  --from-literal=DB_NAME='shopsphere_order' \
  --from-literal=DB_USER='shopsphere_order_svc' \
  --from-literal=DB_PASSWORD="$ORDER_DB_PASSWORD"

unset ORDER_DB_PASSWORD
```

Repeat for `user-db`, `product-db`, `cart-db`, `payment-db`, `notification-db`.

> **Kubernetes secrets are base64, not encryption.** Restrict who may `get secrets` through RBAC (Phase 5, section 11.2), and plan **secrets encryption with a Vault key** and a Vault-backed secret flow in the security phase. Never commit secret YAML.

### 9.2 Connection test pod

```yaml
# db-conn-test.yaml
apiVersion: v1
kind: Pod
metadata:
  name: db-conn-test
  namespace: shopsphere
spec:
  restartPolicy: Never
  nodeSelector:
    shopsphere/pool: app
  securityContext:
    runAsNonRoot: true
    runAsUser: 999
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: mysql
      image: mysql:8.4
      command: ["sh", "-c"]
      args:
        - >
          mysql -h "$DB_HOST" -P "$DB_PORT" -u "$DB_USER" --ssl-mode=REQUIRED
          -e "SELECT CURRENT_USER() AS grant_identity, USER() AS connected_as, @@hostname AS server;
              SHOW GRANTS;"
      env:
        - name: DB_HOST
          valueFrom: { secretKeyRef: { name: order-db, key: DB_HOST } }
        - name: DB_PORT
          valueFrom: { secretKeyRef: { name: order-db, key: DB_PORT } }
        - name: DB_USER
          valueFrom: { secretKeyRef: { name: order-db, key: DB_USER } }
        - name: MYSQL_PWD
          valueFrom: { secretKeyRef: { name: order-db, key: DB_PASSWORD } }
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
      resources:
        requests: { cpu: 50m, memory: 64Mi }
        limits:   { cpu: 200m, memory: 128Mi }
```

```bash
kubectl apply -f db-conn-test.yaml
kubectl -n shopsphere logs db-conn-test
```

### 9.3 Read the result

- `connected_as` shows the **source address the database saw** (for example `shopsphere_order_svc@10.0.2.37`). That tells you which host pattern is correct: a **node IP** means the worker-subnet pattern works (flannel overlay); a **pod subnet IP** means you need the pod-subnet pattern.
- `SHOW GRANTS` should list only `SELECT, INSERT, UPDATE` on `shopsphere_order.*`.
- An `Access denied for user ...@'10.0.x.y'` error means the **host pattern does not match**; create the user for the address shown in the error, then drop the wrong one.

### 9.4 Negative tests

| Test | Expected |
|---|---|
| Run `DROP TABLE shopsphere_order.orders;` as the order user | `DROP command denied` |
| Query another schema (`SELECT * FROM shopsphere_user.users`) as the order user | `SELECT command denied` |
| Connect from a pod with `--ssl-mode=DISABLED` | Refused (user requires SSL) |
| Reach port 3306 from outside the VCN | No route |

### 9.5 Clean up the test

```bash
kubectl -n shopsphere delete pod db-conn-test
```

✅ **Verify:** The order user connects from a pod over TLS, sees only its grants, and fails the negative tests.

---

## 10. Backups and a Restore Drill

You want **two independent kinds** of backup.

| Kind | Where it lives | Good for |
|---|---|---|
| **Service backups** (automatic, manual, point-in-time) | Managed by the MySQL service | Fast restore into a new DB system, point-in-time recovery |
| **Logical dumps** you create | `shopsphere-backups` bucket | Portability, long retention, protection from a bad service-level event |

### 10.1 Check the service backups

DB system → **Backups**. Confirm automatic backups appear, then take one **manual backup** (`shopsphere-mysql-baseline`) and wait for **Active**.

### 10.2 Create a logical dump (through the tunnel)

Keep the Bastion tunnel (section 6) open and use a user with read access to all `shopsphere_*` schemas (the DBA account is fine for this manual step). Dump **per schema**:

```bash
export MYSQL_PWD_PROMPT=1
mkdir -p ~/shopsphere-backups && cd ~/shopsphere-backups
STAMP=$(date -u +%Y%m%dT%H%M%SZ)

mysqldump -h 127.0.0.1 -P 3307 -u shopsphere_dba -p \
  --ssl-mode=REQUIRED --single-transaction --routines --triggers \
  --set-gtid-purged=OFF \
  shopsphere_order > "shopsphere_order-${STAMP}.sql"
```

Repeat for each schema that has data. Then compress and **encrypt** before uploading:

```bash
gzip "shopsphere_order-${STAMP}.sql"
gpg --symmetric --cipher-algo AES256 "shopsphere_order-${STAMP}.sql.gz"
sha256sum "shopsphere_order-${STAMP}.sql.gz.gpg" > "shopsphere_order-${STAMP}.sha256"
```

> The passphrase goes in your password manager, separate from the bucket. A dump in a bucket is only as safe as its encryption and access policy.

### 10.3 Upload to the backups bucket (OCI Console — Manual, after section 11)

1. Open **Menu (☰) → Storage → Object Storage & Archive Storage → Buckets** (compartment **`shopsphere-data`**).
2. Click **`shopsphere-backups`** → under **Objects**, click **Upload**.
3. Set **Object name prefix** to `mysql/shopsphere_order/<STAMP>/` (e.g. `mysql/shopsphere_order/2026-11-29/`).
4. Select both **`shopsphere_order-<STAMP>.sql.gz.gpg`** and **`shopsphere_order-<STAMP>.sha256`**, then click **Upload**.
5. Once uploaded, **delete the local copies** from your workstation:

```bash
shred -u "shopsphere_order-${STAMP}.sql.gz" 2>/dev/null; rm -f shopsphere_order-${STAMP}.*
```

> Confirm both files appear under **Objects** inside `shopsphere-backups` before shredding the local files.

### 10.4 Restore drill (do this at least once, then quarterly)

A backup you have not restored is a hope, not a backup.

1. Download the object, verify the checksum, decrypt and decompress it.
2. In the DB (through the tunnel), create a **scratch schema** `shopsphere_restore_test`.
3. Load the dump into it:

```bash
mysql -h 127.0.0.1 -P 3307 -u shopsphere_dba -p --ssl-mode=REQUIRED \
  shopsphere_restore_test < shopsphere_order-<STAMP>.sql
```

> The dump's `USE`/`CREATE DATABASE` handling depends on how it was produced. If it targets `shopsphere_order` directly, restore into a **separate, new DB system** from a service backup instead of overwriting real data.

4. Run row-count and spot checks, then `DROP DATABASE shopsphere_restore_test;`.
5. Also test a **service backup restore** into a new DB system once, then delete that DB system.

✅ **Verify:** A manual service backup exists, one encrypted dump sits in `shopsphere-backups` with its checksum, and you completed a restore test.

---

## 11. Create the Object Storage Buckets

### 11.1 Create each bucket

1. Menu → **Storage** → **Object Storage & Archive Storage** → **Buckets**.
2. Compartment **`shopsphere-data`** → **Create bucket**.

| Field | `shopsphere-assets` | `shopsphere-backups` |
|---|---|---|
| Name | `shopsphere-assets` | `shopsphere-backups` |
| Default storage tier | Standard | Standard |
| Object versioning | ✅ Enable (recover overwritten images) | ✅ **Enable** (a bad upload cannot replace a good one) |
| Emit object events | Off for now | Optional (alert on writes/deletes) |
| Encryption | Oracle-managed keys (customer-managed keys later) | Oracle-managed keys (customer-managed keys later) |
| Tags | The three Phase 1 tags | The three Phase 1 tags |

3. Click **Create**. Note the **Object Storage namespace** and **region** for URLs.

### 11.2 Visibility

Both buckets stay **Private**. Open each bucket → **Visibility** and confirm it says **Private**.

> Any bucket can later be made public, so keep a note in `docs/adr/0006-data-tier.md` that **neither bucket may be public**. An Events rule or periodic review (section 17) catches drift.

### 11.3 Who can touch what

| Group or identity | `shopsphere-assets` | `shopsphere-backups` |
|---|---|---|
| `shopsphere-admins`, `shopsphere-dba` | Manage | Manage |
| `shopsphere-developers` | Read metadata only (`read buckets`), plus app access via workload identity | **No object access** |
| `shopsphere-readonly` | Metadata only | **No object access** |
| Product service (workload identity) | Read and write objects in this bucket only | **None** |
| Backup operators | None needed | Write |

### 11.4 Test the buckets (OCI Console — Manual)

1. On your workstation, create a tiny test file:
   ```bash
   echo "hello" > test.txt
   ```
2. In OCI Console → **Storage → Object Storage & Archive Storage → Buckets** (compartment **`shopsphere-data`**) → click **`shopsphere-assets`**.
3. Click **Upload**:
   - **Object name prefix:** `test/`
   - **Choose files:** select `test.txt` → click **Upload** → **Close**.
4. Confirm **`test/test.txt`** appears in the **Objects** list.
5. Verify anonymous public access fails:

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  "https://objectstorage.<region>.oraclecloud.com/n/<OS_NAMESPACE>/b/shopsphere-assets/o/test/test.txt"
```

Expected: `404` (or `401`/`403`).

✅ **Verify:** Both buckets are **Private** and versioned; manual Console upload works; anonymous download fails.

---

## 12. Serving Product Images Safely

### 12.1 Options

| Option | How | Verdict |
|---|---|---|
| Public bucket | Anyone with a URL can read; listing may also be possible | **Avoid**, even for demos |
| **Pre-authenticated requests (PARs)** | A secret URL with an **expiry** for one object (or prefix) | Good for manual and low-volume use |
| **App-generated links** | The product service uses workload identity to create short-lived access on demand | Best for production |
| Front the bucket with a CDN or load balancer | Cache in front, bucket stays private | Later optimization |

> A PAR is a **bearer secret**: whoever has the URL has the access until it expires or is deleted. Use short expiries and treat the URL like a password. PARs are shown only once at creation.

### 12.2 Create a test PAR by hand

1. Open `shopsphere-assets` → **Objects** → `test/test.txt` → **⋮** → **Create pre-authenticated request**.
2. Access type **Permit object reads**; expiry **1 hour**.
3. Copy the full URL (shown once).

```bash
curl -s -o /dev/null -w "%{http_code}\n" "<PAR_URL>"
```

Expected `200`. After the expiry (or after you delete the PAR under **Pre-authenticated requests**), the same URL must fail.

### 12.3 How the application should do it

1. The product row stores only `image_key` (object name).
2. The frontend asks the product service for an image URL.
3. The service creates a short-lived URL (a few minutes) using its workload identity (section 3.3) and returns it.
4. Nothing in the bucket is listable by the public.

### 12.4 Upload conventions (OCI Console — Manual)

```text
products/<product-id>/<filename>.webp
```

When uploading product images manually in **Storage → Object Storage → Buckets → `shopsphere-assets` → Upload**:
- **Object name prefix:** `products/1001/`
- **File:** `main.webp` (so the full object key is `products/1001/main.webp`)
- Click **Show advanced options** → set **Content-Type** to `image/webp` and **Cache-Control** to `public, max-age=86400`.

> Never put credentials, personal data or secrets in object names or metadata.

✅ **Verify:** A 1-hour PAR works, then stops working after deletion or expiry.

---

## 13. Lifecycle and Protection

### 13.1 Lifecycle rules

Requires the service policy from section 3.1.

| Bucket | Rule | Setting |
|---|---|---|
| `shopsphere-backups` | Move to Archive | Objects older than **30 days** *(archive objects take time to restore; keep recent dumps in Standard)* |
| `shopsphere-backups` | Delete | Objects older than **365 days** |
| `shopsphere-backups` | Delete previous versions | Older than **30 days** |
| Both | Abort incomplete multipart uploads | Older than **7 days** |
| `shopsphere-assets` | Delete previous versions | Older than **30 days** |

Console: bucket → **Lifecycle policy rules** → **Create rule**. Test with a short rule on a scratch prefix before relying on long ones.

### 13.2 Protection options

| Control | Use |
|---|---|
| Versioning | Already on; recovers overwritten objects |
| Object events + Events rule + `shopsphere-alerts` topic | Email when backups are deleted or written unexpectedly |
| Retention rules (write-once locks) | Consider for backups to resist ransomware or accidental deletion. Check compatibility with versioning in the current docs before enabling |
| Customer-managed keys (Vault) | Security phase |

### 13.3 Restore from Archive

Archived objects must be **restored** before download (it can take hours). Do not archive the backups you may need within a month.

✅ **Verify:** Lifecycle rules show **Active** and the policy from section 3.1 is in place.

---

## 14. Persistent Volumes for Kubernetes

### 14.1 When to use them

Persistent volumes are for **in-cluster stateful** components, such as RabbitMQ queues or Redis persistence. Business data lives in MySQL.

| Need | Volume type |
|---|---|
| One pod at a time reads/writes (`ReadWriteOnce`) | **Block Volume** via the CSI driver |
| Many pods on different nodes share files (`ReadWriteMany`) | **File Storage (FSS)**, with a custom StorageClass |

### 14.2 What your cluster provides

```bash
kubectl get storageclass
kubectl get storageclass oci-bv -o yaml
```

Look for `provisioner: blockvolume.csi.oraclecloud.com` and note `reclaimPolicy`, `volumeBindingMode` and `allowVolumeExpansion`.

### 14.3 IAM check for the CSI driver

If a PVC stays `Pending` with an authorization error in its events, the cluster may lack permission to create volumes. Follow Oracle's **CSI volume plugin policy** documentation for your cluster. A cluster-principal policy in the same style as Phase 5 (section 4.2) is typical:

```text
Allow any-user to manage volume-family in compartment Shopsphere:shopsphere-platform
  where all {request.principal.type = 'cluster', request.principal.id = '<CLUSTER_OCID>'}
```

Add it **only if** needed, and compare with the current Oracle statements.

### 14.4 A safer StorageClass of your own

The built-in `oci-bv` class usually **deletes** the volume when the claim is deleted. For data you care about, create a class that **retains** it:

```yaml
# shopsphere-block-sc.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: shopsphere-block
provisioner: blockvolume.csi.oraclecloud.com
parameters:
  vpusPerGB: "10"                 # balanced performance
  attachment-type: "paravirtualized"
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
```

```bash
kubectl apply -f shopsphere-block-sc.yaml
kubectl get storageclass shopsphere-block
```

> `WaitForFirstConsumer` creates the volume **in the same availability domain as the pod**. A block volume is tied to **one AD**, so a pod rescheduled to a node in another AD cannot reattach it. If your node pool spans several ADs, plan for that or keep stateful pods in one AD.
>
> To encrypt with your own key, add a `kms-key-id` parameter once you have a Vault key (security phase).

### 14.5 Persistence test with a StatefulSet

Use a `StatefulSet` so each replica gets its own claim through `volumeClaimTemplates`.

```yaml
# pv-test.yaml
apiVersion: v1
kind: Service
metadata:
  name: pv-test
  namespace: shopsphere
spec:
  clusterIP: None
  selector:
    app: pv-test
  ports:
    - port: 80
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: pv-test
  namespace: shopsphere
spec:
  serviceName: pv-test
  replicas: 1
  selector:
    matchLabels:
      app: pv-test
  template:
    metadata:
      labels:
        app: pv-test
    spec:
      nodeSelector:
        shopsphere/pool: app
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: writer
          image: busybox:1.36
          command: ["sh", "-c", "echo \"$(date -u) started\" >> /data/test.log; sleep 3600"]
          volumeMounts:
            - name: data
              mountPath: /data
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          resources:
            requests: { cpu: 25m, memory: 32Mi }
            limits:   { cpu: 100m, memory: 64Mi }
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: shopsphere-block
        resources:
          requests:
            storage: 50Gi
```

```bash
kubectl apply -f pv-test.yaml
kubectl -n shopsphere get pvc,pv
kubectl -n shopsphere exec pv-test-0 -- cat /data/test.log
```

Prove persistence:

```bash
kubectl -n shopsphere delete pod pv-test-0
kubectl -n shopsphere wait --for=condition=Ready pod/pv-test-0 --timeout=300s
kubectl -n shopsphere exec pv-test-0 -- cat /data/test.log
```

Expected: the log now shows **two** `started` lines. The first one survived the pod restart.

> **Why 50Gi:** OCI block volumes start at 50 GB. Asking for less still provisions (and bills) 50 GB.

### 14.6 Real workloads later

| Workload | Notes |
|---|---|
| RabbitMQ | `StatefulSet`, one volume per replica, a PDB, and a storage class with `Retain` |
| Redis (cache only) | Often needs no persistence at all |
| Databases in-cluster | Avoid. Use MySQL HeatWave |

### 14.7 Expanding and snapshotting

- **Expand:** edit the PVC `spec.resources.requests.storage` (class must allow expansion), then check events.
- **Backups of volumes:** use Block Volume backups or CSI snapshots if your OKE version supports them. Check Oracle's current documentation, and test a restore.

### 14.8 Clean up the test properly

```bash
kubectl -n shopsphere delete statefulset pv-test
kubectl -n shopsphere delete service pv-test
kubectl -n shopsphere delete pvc data-pv-test-0
kubectl get pv
```

With `Retain`, the **PV and the underlying block volume remain**. Delete the leftover PV (`kubectl delete pv <name>`), then delete the **block volume** in the Console (Storage → Block Volumes) so you stop paying for it.

✅ **Verify:** The test file survived a pod deletion, and no stray PVs or block volumes remain after cleanup.

---

## 15. Validation Checklist

| # | Check | Done |
|---|---|---|
| 1 | `shopsphere-data-policies` active; MySQL access granted via `mysql-family` | ☐ |
| 2 | Phase 1 `read all-resources` grants replaced with explicit ones | ☐ |
| 3 | A non-DBA user **cannot** download from `shopsphere-backups` | ☐ |
| 4 | DB system **Active**, private IP only, in `shopsphere-db-subnet` | ☐ |
| 5 | DB reachable only from workers and Bastion subnet on 3306 | ☐ |
| 6 | Bastion tunnel to `DB_PRIVATE_IP:3306` works with TLS | ☐ |
| 7 | Six schemas created; tables and constraints verified | ☐ |
| 8 | Schema SQL committed as migration files | ☐ |
| 9 | Seven users created with narrow grants, `REQUIRE SSL`, no global privileges | ☐ |
| 10 | Connection test pod connects; negative tests fail as expected | ☐ |
| 11 | Source host seen by the DB matches the user host pattern | ☐ |
| 12 | Per-service secrets created via `read -rs`; no passwords in history or Git | ☐ |
| 13 | Manual service backup taken; one encrypted dump uploaded with checksum | ☐ |
| 14 | Restore drill completed | ☐ |
| 15 | Both buckets private and versioned; anonymous access fails | ☐ |
| 16 | PAR works then expires or is deleted | ☐ |
| 17 | Lifecycle rules created and service policy in place | ☐ |
| 18 | `shopsphere-block` StorageClass created; persistence test passed | ☐ |
| 19 | Test PVC, PV and block volume deleted | ☐ |
| 20 | Admin password and dump passphrase stored only in the password manager | ☐ |

---

## 16. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Cannot create the DB system | Missing `mysql-family`, `use virtual-network-family`, or wrong compartment | Re-check section 3.1 and the subnet's compartment |
| DB system stuck **Creating** or fails | Capacity or subnet problem | Check work requests; try another AD or shape |
| Tunnel connects but `mysql` hangs | DB rules block `10.0.5.0/24` | Add the Bastion rule (section 4) |
| `ERROR 2026 SSL connection error` | Client SSL options mismatch | Use `--ssl-mode=REQUIRED` |
| `Access denied for user 'x'@'10.0.x.y'` | Host pattern does not match the source address | Create the user for the host in the error message |
| `Access denied` with the right host | Wrong password, or the secret holds an older password | Reset with `ALTER USER`, update the secret |
| `DROP/ALTER command denied` from an app | Correct: app users have no DDL rights | Run migrations with `shopsphere_migrator` |
| Pod cannot resolve the DB hostname | VCN DNS or DHCP options changed | Use the DB hostname in the `oraclevcn.com` domain; test `nslookup` in a pod |
| `mysqldump` fails with privilege errors | Account lacks `SELECT`, `SHOW VIEW`, `TRIGGER`, `EVENT` | Use the DBA account for manual dumps |
| Object Storage `404 NotAuthorizedOrNotFound` | Missing policy or wrong bucket or namespace | Check group policy and the exact namespace and region |
| Lifecycle rules do nothing | Service policy missing | Add the `objectstorage-<region>` statement |
| PAR returns `404` immediately | Expired, deleted, or wrong bucket or object name | Create a new one |
| PVC stays `Pending` | No default class, wrong class name, missing CSI permission, or `WaitForFirstConsumer` with no pod yet | `kubectl describe pvc`; check the class and policy; create the pod |
| Pod stuck after node move | Volume is in a different AD | Run the pod in the volume's AD or recreate the volume |
| Billing higher than expected | 50 GB minimum, leftover volumes, large DB shape | Clean up test volumes; review shape and storage size |

---

## 17. Pitfalls and Hardening Checklist

### Pitfalls

1. **Using the DB admin account from pods** or in application config.
2. **Host pattern `'%'`.** It works everywhere, including places it should not.
3. **Shared DB user for every service.** One breach reaches every table.
4. **Foreign keys across services.** They couple deployments and migrations.
5. **Application users with DDL rights.**
6. **Passwords typed into a `mysql` session with history enabled.**
7. **Believing service backups live in your bucket.**
8. **Never testing a restore.**
9. **Public buckets or long-lived PARs** for convenience.
10. **Broad `read all-resources` grants** exposing backups.
11. **Lifecycle rules without the service policy.**
12. **Assuming 10Gi means 10 GB billed.** It is 50 GB.
13. **Using `Delete` reclaim for data you care about**, and forgetting leftover volumes when you use `Retain`.
14. **Running databases in the cluster** instead of using the managed service.

### Hardening checklist

- [ ] DB system private, TLS required, deletion protection and backups on
- [ ] One schema and one user per service; migrator account separate and rarely used
- [ ] Host patterns match the network the DB actually sees; verified by test
- [ ] Passwords generated randomly, stored in a password manager, rotated every 90 days with `RETAIN CURRENT PASSWORD`
- [ ] Admin and migrator credentials never stored in the cluster
- [ ] Kubernetes secrets restricted by RBAC; Vault-backed secrets and secrets encryption planned
- [ ] Service backups **and** encrypted logical dumps; restore drill every quarter
- [ ] Both buckets private, versioned, with lifecycle rules; backups limited to DBAs
- [ ] Phase 1 read policies tightened; non-DBA denial tested
- [ ] Workload identity (not static keys) for pods using Object Storage
- [ ] Events and alerts on backup deletion and any visibility change
- [ ] `Retain` StorageClass for important volumes; cleanup of stray volumes documented
- [ ] Budget alerts cover DB, storage and volumes
- [ ] ADR `0006-data-tier.md` records schemas, host patterns, backup policy and bucket rules

---

## 18. Clean Up

Keep the DB system, buckets, policies, users and secrets. Remove temporary items:

1. Close the Bastion session and delete it.
2. Delete test pods, the StatefulSet and its PVC, leftover PVs and block volumes (14.8).
3. Delete `test/test.txt` and any test PARs from `shopsphere-assets`.
4. Drop `shopsphere_restore_test` and delete any scratch DB systems.
5. Delete local dumps (`shred -u` or `rm`), and confirm `~/.mysql_history` does not exist or is empty.
6. Confirm `docs/phase7-notes.md` contains **no passwords** and is git-ignored.

---

## Phase 7 Completion Target

✅ A **private MySQL HeatWave DB system** (`shopsphere-mysql`) with per-service schemas, constraints, and **least-privilege users** (no service runs as admin), reachable from pods over TLS and from admins only through the Bastion.

✅ **Two private Object Storage buckets**: `shopsphere-assets` (controlled delivery through expiring links) and `shopsphere-backups` (versioned, DBA-only, with lifecycle rules), plus tested **service and logical backups**.

✅ **Durable Block Volume persistence** for in-cluster stateful components through a `Retain` StorageClass, with persistence proven and test resources removed.

*End of Phase 7 (Manual). Next: **[Phase 8](./Phase-8.md)** – Build & Push ShopSphere Microservices.*
