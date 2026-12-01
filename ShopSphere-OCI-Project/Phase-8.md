# Phase 8 (Manual) – Build & Push ShopSphere Microservices

Turn the infrastructure from Phases 2 to 7 into a real product: a **React** frontend, **six FastAPI** microservices, **RabbitMQ** messaging, and hardened **Docker** images, all runnable locally with `docker compose` and ready to push to OCIR.

Everything is built and run **by hand**: you create each file, run each command, and check each result yourself.

> **Builds on Phases 1 to 7.**
> - Each service owns **one MySQL schema and one DB user** (Phase 7): `shopsphere_user`, `shopsphere_product`, `shopsphere_cart`, `shopsphere_order`, `shopsphere_payment`, `shopsphere_notification`. Services never read each other's tables.
> - Secrets use the key names from Phase 7 (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`), so the same variables work locally and in Kubernetes.
> - Images go to the private, immutable OCIR repositories from Phase 6.
> - Cluster side (next phase): namespace `shopsphere`, node label `shopsphere/pool=app`, restricted Pod Security settings from Phase 5. The images here already run as a **numeric non-root user**.

> **How to use this guide:** Work top to bottom, tick each ✅ **Verify**, and commit often. Keep all real secrets out of Git.

---

## Table of Contents

1. [Objective and Design](#1-objective-and-design)
2. [Pre-flight Checks](#2-pre-flight-checks)
3. [Repository Structure](#3-repository-structure)
4. [Database Migrations](#4-database-migrations)
5. [Shared Library (`shopsphere-common`)](#5-shared-library-shopsphere-common)
6. [User Service](#6-user-service)
7. [Product Service](#7-product-service)
8. [Cart Service](#8-cart-service)
9. [Order Service](#9-order-service)
10. [Payment Service](#10-payment-service)
11. [RabbitMQ and the Notification Service](#11-rabbitmq-and-the-notification-service)
12. [Frontend (React and Vite)](#12-frontend-react-and-vite)
13. [Containerization](#13-containerization)
14. [Run the Whole Stack Locally](#14-run-the-whole-stack-locally)
15. [Tests](#15-tests)
16. [Supply Chain Checks and Push to OCIR](#16-supply-chain-checks-and-push-to-ocir)
17. [Validation Checklist](#17-validation-checklist)
18. [Troubleshooting](#18-troubleshooting)
19. [Pitfalls and Hardening Checklist](#19-pitfalls-and-hardening-checklist)
20. [Clean Up and Next Steps](#20-clean-up-and-next-steps)

---

## 1. Objective and Design

### 1.1 Architecture

```text
Browser ──► nginx (frontend container) ── same origin ──► /api/users ──► user-service
                                                           /api/products ► product-service
                                                           /api/cart ─────► cart-service
                                                           /api/orders ───► order-service ──┐
                                                           /api/payments ─► payment-service │ internal calls
                                                           /api/notifications ► notification-service
                                                                                             │
order-service ── reserve/release stock ───────────────► product-service  (/internal/*)       │
payment-service ─ read order, mark paid ──────────────► order-service    (/internal/*)       │
order-service ── outbox table ─► RabbitMQ topic exchange ─► notification-service ◄───────────┘
```

| Component | Port (in container) | Schema | MySQL user |
|---|---|---|---|
| user-service | 8000 | `shopsphere_user` | `shopsphere_user_svc` |
| product-service | 8000 | `shopsphere_product` | `shopsphere_product_svc` |
| cart-service | 8000 | `shopsphere_cart` | `shopsphere_cart_svc` |
| order-service | 8000 | `shopsphere_order` | `shopsphere_order_svc` |
| payment-service | 8000 | `shopsphere_payment` | `shopsphere_payment_svc` |
| notification-service | 8000 | `shopsphere_notification` | `shopsphere_notification_svc` |
| frontend (nginx) | 8080 | none | none |

Public API paths all start with `/api/<service>`. **Internal** paths start with `/internal` and are **never** proxied to the browser.

### 1.2 Corrections and design improvements to the usual approach

| Common approach | What this guide does instead, and why |
|---|---|
| One transaction does "check stock, decrement stock, create order" | With **one schema per service** (Phase 7) that transaction is impossible. The order service creates a `PENDING` order, then asks the product service to **reserve stock atomically**, and **compensates** (release and cancel) if anything fails. Only the product service touches `products.stock` |
| An "inventory consumer" decrements stock after `order.created` | That would **double-decrement** with the synchronous reservation. There is **no inventory consumer**; stock changes happen only through reserve and release |
| Publish `order.created` right after the commit | If the process dies between commit and publish, the event is lost. This guide uses a **transactional outbox**: the event is written in the **same transaction** as the order, and a background publisher sends it |
| `idempotency_key VARCHAR(64) UNIQUE` (global) | One user's key could collide with, or reveal, another's. The key is unique **per user**: `UNIQUE (user_id, idempotency_key)` |
| `POST /payments/simulate` takes `order_id` and `amount` | A client must never set the amount. The payment service takes **`order_id` only** and reads the amount from the order service. Unknown fields (such as card data) are rejected with 422 |
| `passlib[bcrypt]` | Recent `bcrypt` releases break passlib and bcrypt truncates input at 72 bytes. This guide uses **argon2** (`argon2-cffi`) |
| Shared HS256 JWT secret in every service | Any service holding the secret could mint tokens. This guide uses **RS256**: only the user service holds the private key; the others verify with the public key. The algorithm is pinned so tokens cannot downgrade it |
| `uvicorn main:app` with `app/main.py` | The module path is `app.main:app` |
| `RUN useradd appuser` then `USER appuser` | Kubernetes `runAsNonRoot` cannot verify a **named** user. The image uses a **numeric UID** (`10001`) |
| `pip install` of floating dependencies | Dependencies are **compiled to a lock file with hashes** and installed with `--require-hashes` |
| Frontend calls services on different origins | Same-origin `/api/...` through nginx (and a Vite proxy in development), so **no CORS** is needed |
| Published ports for all services in Compose | Only the frontend is published. Service ports are published to `127.0.0.1` through an optional override file for debugging |
| Admin role chosen at registration | The registration body **cannot contain a role** (extra fields are rejected). The first admin is promoted by hand in the database |

### 1.3 The order flow

```text
POST /api/orders  (JWT + Idempotency-Key)
 1. Same (user, key) already exists?  → return that order (HTTP 200, no duplicate)
 2. INSERT order status=PENDING (unique key blocks double-submits, even concurrent ones)
 3. product-service /internal/stock/reserve  (atomic UPDATE ... WHERE stock >= qty, all-or-nothing)
      409 → order CANCELLED, return 409
      error/timeout → release (idempotent), order CANCELLED, return 503
 4. One DB transaction: INSERT order_items (server prices), set total, INSERT outbox 'order.created'
 5. Return 201
POST /api/payments/simulate {order_id, method}
 6. payment-service reads order (owner and amount), records payment, calls order-service mark-paid
 7. Outbox publisher → RabbitMQ → notification-service (idempotent consumer)
```

---

## 2. Pre-flight Checks

| Check | How |
|---|---|
| Docker Engine, Compose and buildx installed | `docker --version`, `docker compose version`, `docker buildx version` (Phase 6) |
| OCIR repositories exist (7, immutable) | Phase 6 |
| Phase 7 schemas and DB users exist in HeatWave | Optional for local work; required for cluster deployment |
| Node.js 20 LTS and npm | `node --version` (install with nvm or NodeSource; avoid the old distro package) |
| Python 3.12 (optional) | Only if you run tests outside Docker. Tests can run inside a `python:3.12-slim` container (section 15) |
| `jq`, `openssl`, `curl`, `uuidgen` | `sudo apt install -y jq openssl curl uuid-runtime` |
| Separate Git repository for app code | Section 3 |

```bash
sudo apt install -y jq openssl curl uuid-runtime git
node --version
docker compose version
```

✅ **Verify:** All tools print versions, and `node --version` shows v20 or newer.

---

## 3. Repository Structure

Create the application as **its own repository** (`shopsphere`), separate from the infrastructure repository `shopsphere-oci`. Application code and infrastructure change at different speeds and need different access.

> The empty `application/` folders from Phase 1 can stay as a pointer or be removed.

### 3.1 Create the tree

```bash
mkdir -p ~/shopsphere && cd ~/shopsphere
git init -b main

mkdir -p \
  frontend \
  services/common/shopsphere_common \
  services/user-service/{app,tests} \
  services/product-service/{app,tests} \
  services/cart-service/{app,tests} \
  services/order-service/{app,tests} \
  services/payment-service/{app,tests} \
  services/notification-service/{app,tests} \
  database/migrations/{shopsphere_user,shopsphere_product,shopsphere_cart,shopsphere_order,shopsphere_payment,shopsphere_notification} \
  database/local-init \
  docs/{adr,runbooks} \
  .secrets
```

Resulting layout:

```text
shopsphere/
├── frontend/                     # React (Vite) app + nginx.conf
├── services/
│   ├── Dockerfile                # ONE parameterised Dockerfile for all six services
│   ├── .dockerignore
│   ├── common/                   # shared library (config, db, security, logging, messaging)
│   ├── user-service/   {app/, tests/, requirements.in, requirements.txt}
│   ├── product-service/ ...
│   ├── cart-service/ ...
│   ├── order-service/ ...
│   ├── payment-service/ ...
│   └── notification-service/ ...
├── database/
│   ├── migrations/<schema>/V1__..., V2__...
│   └── local-init/               # local MySQL bootstrap (dev only)
├── docker-compose.yml
├── docker-compose.override.yml   # debug ports on 127.0.0.1
├── .env.example                  # committed, dev-only placeholders
├── .env                          # git-ignored
├── .secrets/                     # git-ignored (dev JWT keys)
├── docs/
└── README.md
```

> Each service has its **own folder, code, tests and requirements**, but one shared `Dockerfile` avoids six copies drifting apart. The shared library `common/` removes copy-paste of config, logging and auth code.

### 3.2 `.gitignore` (create before the first commit)

```gitignore
# Secrets
.env
.env.*
!.env.example
.secrets/
*.pem
*.key

# Python
__pycache__/
*.pyc
.venv/
.pytest_cache/
.coverage
*.egg-info/

# Node
node_modules/
dist/

# Editors and OS
.vscode/
.idea/
.DS_Store
```

### 3.3 Secret scanning

Reuse the Phase 1 pre-commit setup:

```bash
cp ~/shopsphere-oci/.pre-commit-config.yaml . 2>/dev/null || true
pre-commit install
```

✅ **Verify:** `git status` shows no `.env`, `.secrets` or `.pem` files, and the folder tree matches the layout above.

---

## 4. Database Migrations

Schema changes live as **numbered SQL files**, one folder per schema. The `V1` files are the ones you saved from Phase 7 (sections 7.3 to 7.6), **without** the `USE` line. The `V2` files below add what the application needs.

```text
database/migrations/
  shopsphere_user/         V1__init.sql  V2__add_role.sql
  shopsphere_product/      V1__init.sql  V2__stock_reservations.sql
  shopsphere_cart/         V1__init.sql
  shopsphere_order/        V1__init.sql  V2__idempotency_outbox.sql
  shopsphere_payment/      V1__init.sql  V2__method_and_single_capture.sql
  shopsphere_notification/ V1__init.sql
```

### 4.1 `shopsphere_user/V2__add_role.sql`

```sql
ALTER TABLE users
  ADD COLUMN role VARCHAR(20) NOT NULL DEFAULT 'CUSTOMER' AFTER password_hash,
  ADD CONSTRAINT ck_users_role CHECK (role IN ('CUSTOMER','ADMIN'));
```

### 4.2 `shopsphere_product/V2__stock_reservations.sql`

```sql
CREATE TABLE stock_reservations (
  id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  order_ref  BIGINT UNSIGNED NOT NULL,
  product_id BIGINT UNSIGNED NOT NULL,
  quantity   INT UNSIGNED NOT NULL,
  unit_price DECIMAL(10,2) NOT NULL,
  status     VARCHAR(20) NOT NULL DEFAULT 'RESERVED',
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  CONSTRAINT uq_res_order_product UNIQUE (order_ref, product_id),
  CONSTRAINT ck_res_quantity CHECK (quantity > 0),
  CONSTRAINT ck_res_status   CHECK (status IN ('RESERVED','RELEASED')),
  CONSTRAINT fk_res_product  FOREIGN KEY (product_id) REFERENCES products (id),
  KEY idx_res_order (order_ref)
) ENGINE=InnoDB;
```

### 4.3 `shopsphere_cart/V1__init.sql`

```sql
CREATE TABLE carts (
  id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  user_id    BIGINT UNSIGNED NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  CONSTRAINT uq_carts_user UNIQUE (user_id)
) ENGINE=InnoDB;

CREATE TABLE cart_items (
  id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  cart_id    BIGINT UNSIGNED NOT NULL,
  product_id BIGINT UNSIGNED NOT NULL,
  quantity   INT UNSIGNED NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  CONSTRAINT uq_cart_items UNIQUE (cart_id, product_id),
  CONSTRAINT ck_cart_quantity CHECK (quantity BETWEEN 1 AND 99),
  CONSTRAINT fk_cart_items_cart FOREIGN KEY (cart_id) REFERENCES carts (id) ON DELETE CASCADE
) ENGINE=InnoDB;
```

The cart stores only `product_id` and `quantity`, **never prices**. Prices always come from the product service.

### 4.4 `shopsphere_order/V2__idempotency_outbox.sql`

```sql
ALTER TABLE orders
  ADD COLUMN idempotency_key VARCHAR(64) NULL,
  ADD CONSTRAINT uq_orders_user_idem UNIQUE (user_id, idempotency_key);

CREATE TABLE outbox_events (
  id           BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  event_id     CHAR(32) NOT NULL,
  event_type   VARCHAR(100) NOT NULL,
  payload      JSON NOT NULL,
  created_at   TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  published_at TIMESTAMP NULL,
  CONSTRAINT uq_outbox_event UNIQUE (event_id),
  KEY idx_outbox_unpublished (published_at, id)
) ENGINE=InnoDB;
```

> Phase 7 gave the order user `SELECT, INSERT, UPDATE` only. Published outbox rows should eventually be purged. Grant the narrow permission once the table exists, and nothing more:
>
> ```sql
> GRANT DELETE ON shopsphere_order.outbox_events TO 'shopsphere_order_svc'@'10.0.2.%';
> ```

### 4.5 `shopsphere_payment/V2__method_and_single_capture.sql`

```sql
ALTER TABLE payments
  ADD COLUMN method VARCHAR(20) NOT NULL DEFAULT 'sim_card',
  ADD COLUMN captured_order_id BIGINT UNSIGNED
      GENERATED ALWAYS AS (CASE WHEN status = 'CAPTURED' THEN order_id END) STORED,
  ADD CONSTRAINT uq_payments_one_capture UNIQUE (captured_order_id);
```

> The generated column is `NULL` unless the payment is `CAPTURED`, and a unique index ignores `NULL`s. So the **database itself** guarantees at most one captured payment per order, even if two requests race.

### 4.6 `shopsphere_notification/V1__init.sql`

```sql
CREATE TABLE notifications (
  id         BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  user_id    BIGINT UNSIGNED NOT NULL,
  type       VARCHAR(50) NOT NULL,
  subject    VARCHAR(255) NOT NULL,
  body       TEXT NOT NULL,
  status     VARCHAR(20) NOT NULL DEFAULT 'SENT',
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  KEY idx_notifications_user (user_id, created_at)
) ENGINE=InnoDB;

CREATE TABLE processed_events (
  event_id     CHAR(32) NOT NULL PRIMARY KEY,
  processed_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;
```

### 4.7 Local bootstrap (development only)

`database/local-init/01_init.sql` creates the six schemas, loads the migrations, and creates per-service users that mirror the Phase 7 grants. **These passwords are for local Docker only. Never reuse them anywhere else.**

```sql
CREATE DATABASE shopsphere_user         CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE DATABASE shopsphere_product      CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE DATABASE shopsphere_cart         CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE DATABASE shopsphere_order        CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE DATABASE shopsphere_payment      CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE DATABASE shopsphere_notification CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

USE shopsphere_user;
SOURCE /migrations/shopsphere_user/V1__init.sql;
SOURCE /migrations/shopsphere_user/V2__add_role.sql;

USE shopsphere_product;
SOURCE /migrations/shopsphere_product/V1__init.sql;
SOURCE /migrations/shopsphere_product/V2__stock_reservations.sql;

USE shopsphere_cart;
SOURCE /migrations/shopsphere_cart/V1__init.sql;

USE shopsphere_order;
SOURCE /migrations/shopsphere_order/V1__init.sql;
SOURCE /migrations/shopsphere_order/V2__idempotency_outbox.sql;

USE shopsphere_payment;
SOURCE /migrations/shopsphere_payment/V1__init.sql;
SOURCE /migrations/shopsphere_payment/V2__method_and_single_capture.sql;

USE shopsphere_notification;
SOURCE /migrations/shopsphere_notification/V1__init.sql;

CREATE USER 'shopsphere_user_svc'@'%'         IDENTIFIED BY 'dev-only-user-pw'    REQUIRE SSL;
CREATE USER 'shopsphere_product_svc'@'%'      IDENTIFIED BY 'dev-only-product-pw' REQUIRE SSL;
CREATE USER 'shopsphere_cart_svc'@'%'         IDENTIFIED BY 'dev-only-cart-pw'    REQUIRE SSL;
CREATE USER 'shopsphere_order_svc'@'%'        IDENTIFIED BY 'dev-only-order-pw'   REQUIRE SSL;
CREATE USER 'shopsphere_payment_svc'@'%'      IDENTIFIED BY 'dev-only-payment-pw' REQUIRE SSL;
CREATE USER 'shopsphere_notification_svc'@'%' IDENTIFIED BY 'dev-only-notif-pw'   REQUIRE SSL;

GRANT SELECT, INSERT, UPDATE         ON shopsphere_user.*         TO 'shopsphere_user_svc'@'%';
GRANT SELECT, INSERT, UPDATE, DELETE ON shopsphere_product.*      TO 'shopsphere_product_svc'@'%';
GRANT SELECT, INSERT, UPDATE, DELETE ON shopsphere_cart.*         TO 'shopsphere_cart_svc'@'%';
GRANT SELECT, INSERT, UPDATE         ON shopsphere_order.*        TO 'shopsphere_order_svc'@'%';
GRANT DELETE ON shopsphere_order.outbox_events                    TO 'shopsphere_order_svc'@'%';
GRANT SELECT, INSERT, UPDATE         ON shopsphere_payment.*      TO 'shopsphere_payment_svc'@'%';
GRANT SELECT, INSERT, UPDATE         ON shopsphere_notification.* TO 'shopsphere_notification_svc'@'%';
```

> Because local users carry the **same restricted grants** as production, a service that quietly depends on `DELETE` or `DROP` fails on your laptop, not in the cluster.

### 4.8 Applying `V2` to HeatWave later

From **`shopsphere-bastion-vm`** via **PuTTY** (Phase 2 & Phase 7 Section 6.1), as `shopsphere_migrator`, run one file at a time:

```bash
mysql -h <DB_PRIVATE_IP> -P 3306 -u shopsphere_migrator -p --ssl-mode=REQUIRED \
  shopsphere_order < database/migrations/shopsphere_order/V2__idempotency_outbox.sql
```

*(If using an optional OCI Managed Bastion local tunnel instead of `shopsphere-bastion-vm`, replace `-h <DB_PRIVATE_IP> -P 3306` with `-h 127.0.0.1 -P 3307`.)*

Record each applied file, environment and date in `docs/migration-log.md`. A migration tool (Flyway or Alembic) can replace this later.

✅ **Verify:** All migration files exist, the `V1` files match Phase 7, and `01_init.sql` references every file.

---

## 5. Shared Library (`shopsphere-common`)

One small package gives every service the same config, DB access, auth, logging, error format and messaging helpers.

### 5.1 Packaging

`services/common/pyproject.toml`:

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "shopsphere-common"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = []          # pinned in each service's lock file

[tool.setuptools.packages.find]
include = ["shopsphere_common*"]
```

`services/common/requirements.in` (direct dependencies shared by every service):

```text
fastapi
uvicorn[standard]
sqlalchemy>=2.0
pymysql
cryptography
pydantic-settings
pyjwt
httpx
pika
```

Create an empty `services/common/shopsphere_common/__init__.py`.

### 5.2 `config.py`

```python
from functools import lru_cache

from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(extra="ignore")

    service_name: str = "service"
    environment: str = "dev"          # use "production" in the cluster

    # Database (same names as the Kubernetes secrets from Phase 7)
    db_host: str
    db_port: int = 3306
    db_name: str
    db_user: str
    db_password: str
    db_ssl_required: bool = True
    db_ssl_ca: str | None = None      # path to a CA bundle to verify the server

    # Auth
    jwt_issuer: str = "shopsphere-user-service"
    jwt_audience: str = "shopsphere"
    jwt_public_key_path: str | None = None
    jwt_private_key_path: str | None = None   # user-service only
    access_token_minutes: int = 15
    internal_token: str | None = None

    # Business
    store_currency: str = "INR"       # set your currency policy here

    # Service-to-service
    user_service_url: str = "http://user-service:8000"
    product_service_url: str = "http://product-service:8000"
    order_service_url: str = "http://order-service:8000"

    # Messaging
    rabbitmq_url: str = "amqp://guest:guest@rabbitmq:5672/"


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

Environment variable names map to fields case-insensitively (`DB_HOST` to `db_host`).

### 5.3 `db.py`

```python
from collections.abc import Iterator
from functools import lru_cache

from sqlalchemy import create_engine, text
from sqlalchemy.engine import URL, Engine
from sqlalchemy.orm import DeclarativeBase, Session, sessionmaker

from .config import get_settings


class Base(DeclarativeBase):
    pass


@lru_cache
def get_engine() -> Engine:
    s = get_settings()
    # URL.create escapes special characters (+ / = @) in passwords correctly
    url = URL.create(
        "mysql+pymysql",
        username=s.db_user,
        password=s.db_password,
        host=s.db_host,
        port=s.db_port,
        database=s.db_name,
        query={"charset": "utf8mb4"},
    )
    connect_args: dict = {}
    if s.db_ssl_required:
        # With a CA bundle the server certificate is verified.
        # Without one, the connection is encrypted but the server is NOT verified:
        # acceptable on a local lab, not in production.
        connect_args["ssl"] = (
            {"ca": s.db_ssl_ca} if s.db_ssl_ca else {"fake_flag_to_enable_tls": True}
        )
    return create_engine(
        url,
        pool_pre_ping=True,
        pool_recycle=1800,
        pool_size=5,
        max_overflow=5,
        connect_args=connect_args,
    )


@lru_cache
def get_sessionmaker() -> sessionmaker[Session]:
    return sessionmaker(bind=get_engine(), autoflush=False, expire_on_commit=False)


def get_db() -> Iterator[Session]:
    db = get_sessionmaker()()
    try:
        yield db
    finally:
        db.close()


def ping() -> None:
    with get_engine().connect() as conn:
        conn.execute(text("SELECT 1"))
```

> The application users are created `REQUIRE SSL` (Phase 7), so TLS is mandatory. For HeatWave, provide a CA bundle through `DB_SSL_CA` once you have downloaded Oracle's certificate chain, so the server is verified.

### 5.4 `security.py`

```python
import hmac
from functools import lru_cache

import jwt
from fastapi import Depends, Header, HTTPException
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from pydantic import BaseModel

from .config import get_settings

bearer = HTTPBearer(auto_error=False)
_UNAUTH = {"WWW-Authenticate": "Bearer"}


class CurrentUser(BaseModel):
    id: int
    role: str


@lru_cache
def _public_key() -> str:
    path = get_settings().jwt_public_key_path
    if not path:
        raise RuntimeError("JWT_PUBLIC_KEY_PATH is not set")
    with open(path, encoding="utf-8") as f:
        return f.read()


def get_current_user(
    creds: HTTPAuthorizationCredentials | None = Depends(bearer),
) -> CurrentUser:
    if creds is None:
        raise HTTPException(401, "Not authenticated", headers=_UNAUTH)
    s = get_settings()
    try:
        claims = jwt.decode(
            creds.credentials,
            _public_key(),
            algorithms=["RS256"],             # pinned: no algorithm confusion
            audience=s.jwt_audience,
            issuer=s.jwt_issuer,
            options={"require": ["exp", "sub", "iss", "aud"]},
        )
        return CurrentUser(id=int(claims["sub"]), role=claims.get("role", "CUSTOMER"))
    except (jwt.PyJWTError, ValueError):
        raise HTTPException(401, "Invalid or expired token", headers=_UNAUTH)


def require_admin(user: CurrentUser = Depends(get_current_user)) -> CurrentUser:
    if user.role != "ADMIN":
        raise HTTPException(403, "Administrator access required")
    return user


def require_internal(x_internal_token: str | None = Header(default=None)) -> None:
    expected = get_settings().internal_token
    if not expected or not x_internal_token or not hmac.compare_digest(
        x_internal_token, expected
    ):
        raise HTTPException(403, "Forbidden")
```

> Identity always comes from the **token**, never from a `user_id` in a request body.

### 5.5 `logging.py`

```python
import contextvars
import json
import logging
import sys
import uuid

request_id_var: contextvars.ContextVar[str] = contextvars.ContextVar("request_id", default="-")


class JsonFormatter(logging.Formatter):
    def __init__(self, service: str) -> None:
        super().__init__()
        self.service = service

    def format(self, record: logging.LogRecord) -> str:
        payload = {
            "ts": self.formatTime(record, "%Y-%m-%dT%H:%M:%S%z"),
            "level": record.levelname,
            "service": self.service,
            "logger": record.name,
            "msg": record.getMessage(),
            "request_id": request_id_var.get(),
        }
        if record.exc_info:
            payload["exc"] = self.formatException(record.exc_info)
        return json.dumps(payload)


def setup_logging(service: str) -> None:
    handler = logging.StreamHandler(sys.stdout)
    handler.setFormatter(JsonFormatter(service))
    root = logging.getLogger()
    root.handlers = [handler]
    root.setLevel(logging.INFO)


async def request_id_middleware(request, call_next):
    rid = request.headers.get("X-Request-ID") or uuid.uuid4().hex
    token = request_id_var.set(rid)
    try:
        response = await call_next(request)
    finally:
        request_id_var.reset(token)
    response.headers["X-Request-ID"] = rid
    return response
```

> **Log rules:** never log passwords, tokens, full emails, or request bodies.

### 5.6 `errors.py`

```python
import logging
from http import HTTPStatus

from fastapi import FastAPI, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from starlette.exceptions import HTTPException as StarletteHTTPException

from .logging import request_id_var

log = logging.getLogger(__name__)


def _envelope(status: int, detail) -> JSONResponse:
    phrase = HTTPStatus(status)
    if isinstance(detail, dict):
        code = detail.get("code", phrase.name)
        message = detail.get("message", phrase.phrase)
        details = detail
    else:
        code, message, details = phrase.name, str(detail), None
    body = {"error": {"code": code, "message": message, "details": details,
                      "request_id": request_id_var.get()}}
    return JSONResponse(body, status_code=status)


def install_error_handlers(app: FastAPI) -> None:
    @app.exception_handler(StarletteHTTPException)
    async def http_error(request: Request, exc: StarletteHTTPException):
        resp = _envelope(exc.status_code, exc.detail)
        for k, v in (exc.headers or {}).items():
            resp.headers[k] = v
        return resp

    @app.exception_handler(RequestValidationError)
    async def validation_error(request: Request, exc: RequestValidationError):
        # Return field paths and messages only, never the submitted values
        details = [{"loc": list(e["loc"]), "msg": e["msg"]} for e in exc.errors()]
        return _envelope(422, {"code": "VALIDATION_ERROR",
                               "message": "Invalid request", "fields": details})

    @app.exception_handler(Exception)
    async def unhandled(request: Request, exc: Exception):
        log.exception("unhandled error")
        return _envelope(500, {"code": "INTERNAL_ERROR", "message": "Internal server error"})
```

### 5.7 `app_factory.py`

```python
from fastapi import FastAPI
from fastapi.responses import JSONResponse

from .config import get_settings
from .db import ping
from .errors import install_error_handlers
from .logging import request_id_middleware, setup_logging


def create_app(title: str, lifespan=None) -> FastAPI:
    s = get_settings()
    setup_logging(s.service_name)
    prod = s.environment == "production"
    app = FastAPI(
        title=title,
        lifespan=lifespan,
        docs_url=None if prod else "/docs",
        redoc_url=None,
        openapi_url=None if prod else "/openapi.json",
    )
    app.middleware("http")(request_id_middleware)
    install_error_handlers(app)

    @app.get("/health", include_in_schema=False)
    def health():
        return {"status": "healthy"}          # liveness: the process is up

    @app.get("/ready", include_in_schema=False)
    def ready():
        try:
            ping()                            # readiness: the database answers
        except Exception:
            return JSONResponse({"status": "unavailable"}, status_code=503)
        return {"status": "ready"}

    return app
```

### 5.8 `clients.py`

```python
import httpx

from .config import get_settings


def internal_client(base_url: str) -> httpx.Client:
    return httpx.Client(
        base_url=base_url,
        headers={"X-Internal-Token": get_settings().internal_token or ""},
        timeout=httpx.Timeout(3.0, connect=1.0),
    )
```

### 5.9 `messaging.py`

```python
import pika

from .config import get_settings

EXCHANGE = "shopsphere.events"
DLX = "shopsphere.dlx"
QUEUE_NOTIFICATIONS = "notification.orders"
DLQ_NOTIFICATIONS = "notification.orders.dlq"
NOTIFICATION_KEYS = ("order.created", "order.paid", "order.cancelled")


def connect() -> pika.BlockingConnection:
    params = pika.URLParameters(get_settings().rabbitmq_url)
    params.heartbeat = 30
    params.blocked_connection_timeout = 30
    return pika.BlockingConnection(params)


def declare_topology(ch) -> None:
    """Idempotent. Producer and consumer both call it, so start order does not matter."""
    ch.exchange_declare(EXCHANGE, exchange_type="topic", durable=True)
    ch.exchange_declare(DLX, exchange_type="direct", durable=True)
    ch.queue_declare(DLQ_NOTIFICATIONS, durable=True)
    ch.queue_bind(DLQ_NOTIFICATIONS, DLX, routing_key=DLQ_NOTIFICATIONS)
    ch.queue_declare(
        QUEUE_NOTIFICATIONS,
        durable=True,
        arguments={
            "x-dead-letter-exchange": DLX,
            "x-dead-letter-routing-key": DLQ_NOTIFICATIONS,
        },
    )
    for key in NOTIFICATION_KEYS:
        ch.queue_bind(QUEUE_NOTIFICATIONS, EXCHANGE, routing_key=key)
```

### 5.10 Dependency locks (per service, later)

Each service has a `requirements.in` that includes the common list. You will compile them in section 13.1.

✅ **Verify:** `services/common/shopsphere_common/` contains `config.py`, `db.py`, `security.py`, `logging.py`, `errors.py`, `app_factory.py`, `clients.py`, `messaging.py` and `__init__.py`.

---

## 6. User Service

Responsibilities: registration, login (issues a JWT), profile, admin user list, and an internal lookup for other services.

### 6.1 Layout and dependencies

```text
services/user-service/
├── app/{__init__.py, main.py, models.py, schemas.py, auth.py, routes.py}
├── tests/
└── requirements.in
```

`requirements.in`:

```text
-r ../common/requirements.in
argon2-cffi
email-validator
```

`requirements-dev.txt` (shared by all services, copy it into each):

```text
pytest
pytest-cov
httpx
```

### 6.2 `app/models.py`

```python
from datetime import datetime

from sqlalchemy import BigInteger, DateTime, String, func
from sqlalchemy.orm import Mapped, mapped_column

from shopsphere_common.db import Base


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    username: Mapped[str] = mapped_column(String(100), unique=True)
    email: Mapped[str] = mapped_column(String(255), unique=True)
    password_hash: Mapped[str] = mapped_column(String(255))
    role: Mapped[str] = mapped_column(String(20), default="CUSTOMER")
    status: Mapped[str] = mapped_column(String(20), default="ACTIVE")
    created_at: Mapped[datetime] = mapped_column(DateTime, server_default=func.now())
```

> The tables come from the **SQL migrations**, not from `Base.metadata.create_all()`. Never let the application create or alter tables (it has no DDL rights).

### 6.3 `app/schemas.py`

```python
from pydantic import BaseModel, ConfigDict, EmailStr, Field


class RegisterIn(BaseModel):
    model_config = ConfigDict(extra="forbid")      # a "role" field is rejected
    username: str = Field(min_length=3, max_length=100, pattern=r"^[A-Za-z0-9_.-]+$")
    email: EmailStr
    password: str = Field(min_length=10, max_length=128)


class LoginIn(BaseModel):
    model_config = ConfigDict(extra="forbid")
    email: EmailStr
    password: str = Field(min_length=1, max_length=128)


class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    username: str
    email: EmailStr
    role: str


class TokenOut(BaseModel):
    access_token: str
    token_type: str = "bearer"
    expires_in: int


class InternalUserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    username: str
    email: EmailStr
```

### 6.4 `app/auth.py` (hashing and tokens)

```python
import uuid
from datetime import datetime, timedelta, timezone
from functools import lru_cache

import jwt
from argon2 import PasswordHasher
from argon2.exceptions import InvalidHashError, VerificationError, VerifyMismatchError

from shopsphere_common.config import get_settings

_ph = PasswordHasher()
# Used to burn the same time when the email is unknown (reduces account-guessing signals)
_DUMMY_HASH = _ph.hash("not-a-real-password")


def hash_password(plain: str) -> str:
    return _ph.hash(plain)


def verify_password(stored_hash: str, plain: str) -> bool:
    try:
        return _ph.verify(stored_hash, plain)
    except (VerifyMismatchError, VerificationError, InvalidHashError):
        return False


def needs_rehash(stored_hash: str) -> bool:
    return _ph.check_needs_rehash(stored_hash)


def burn_time(plain: str) -> None:
    verify_password(_DUMMY_HASH, plain)


@lru_cache
def _private_key() -> str:
    path = get_settings().jwt_private_key_path
    if not path:
        raise RuntimeError("JWT_PRIVATE_KEY_PATH is not set")
    with open(path, encoding="utf-8") as f:
        return f.read()


def create_access_token(user_id: int, role: str) -> tuple[str, int]:
    s = get_settings()
    now = datetime.now(timezone.utc)
    expires = timedelta(minutes=s.access_token_minutes)
    token = jwt.encode(
        {
            "sub": str(user_id),
            "role": role,
            "iss": s.jwt_issuer,
            "aud": s.jwt_audience,
            "iat": now,
            "exp": now + expires,
            "jti": uuid.uuid4().hex,
        },
        _private_key(),
        algorithm="RS256",
    )
    return token, int(expires.total_seconds())
```

### 6.5 `app/routes.py`

```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy import select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session

from shopsphere_common.db import get_db
from shopsphere_common.security import (
    CurrentUser, get_current_user, require_admin, require_internal,
)

from .auth import (
    burn_time, create_access_token, hash_password, needs_rehash, verify_password,
)
from .models import User
from .schemas import (
    InternalUserOut, LoginIn, RegisterIn, TokenOut, UserOut,
)

router = APIRouter(prefix="/api/users", tags=["users"])
internal = APIRouter(prefix="/internal", dependencies=[Depends(require_internal)],
                     include_in_schema=False)


@router.post("/register", response_model=UserOut, status_code=201)
def register(body: RegisterIn, db: Session = Depends(get_db)):
    user = User(
        username=body.username,
        email=body.email.lower(),
        password_hash=hash_password(body.password),
        role="CUSTOMER",                      # never taken from the request
    )
    db.add(user)
    try:
        db.commit()
    except IntegrityError:
        db.rollback()
        raise HTTPException(409, "Username or email is already in use")
    return user


@router.post("/login", response_model=TokenOut)
def login(body: LoginIn, db: Session = Depends(get_db)):
    user = db.scalar(select(User).where(User.email == body.email.lower()))
    if user is None:
        burn_time(body.password)
        raise HTTPException(401, "Invalid credentials")
    if not verify_password(user.password_hash, body.password):
        raise HTTPException(401, "Invalid credentials")
    if user.status != "ACTIVE":
        raise HTTPException(401, "Invalid credentials")     # do not reveal the reason
    if needs_rehash(user.password_hash):
        user.password_hash = hash_password(body.password)
        db.commit()
    token, expires_in = create_access_token(user.id, user.role)
    return TokenOut(access_token=token, expires_in=expires_in)


@router.get("/profile", response_model=UserOut)
def profile(current: CurrentUser = Depends(get_current_user), db: Session = Depends(get_db)):
    user = db.get(User, current.id)
    if user is None or user.status != "ACTIVE":
        raise HTTPException(401, "Invalid or expired token")
    return user


@router.get("/admin/list", response_model=list[UserOut])
def admin_list(_: CurrentUser = Depends(require_admin), db: Session = Depends(get_db)):
    return db.scalars(select(User).order_by(User.id).limit(200)).all()


@internal.get("/users/{user_id}", response_model=InternalUserOut)
def internal_user(user_id: int, db: Session = Depends(get_db)):
    user = db.get(User, user_id)
    if user is None:
        raise HTTPException(404, "User not found")
    return user
```

> **Rate limiting and lockout** for `/login` are applied at the ingress or a gateway in the cluster phase. Until then, treat login as brute-forceable and use long passwords.

### 6.6 `app/main.py`

```python
from shopsphere_common.app_factory import create_app

from .routes import internal, router

app = create_app("ShopSphere User Service")
app.include_router(router)
app.include_router(internal)
```

✅ **Verify:** The folder contains the five files above, and `services/user-service/requirements.in` exists.

---

## 7. Product Service

Responsibilities: catalog reads, admin writes, and the **only** place where stock changes: atomic reserve and release.

`requirements.in`:

```text
-r ../common/requirements.in
```

### 7.1 `app/models.py`

```python
from datetime import datetime
from decimal import Decimal

from sqlalchemy import BigInteger, DateTime, ForeignKey, Integer, Numeric, String, Text, func
from sqlalchemy.orm import Mapped, mapped_column

from shopsphere_common.db import Base


class Category(Base):
    __tablename__ = "categories"
    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    name: Mapped[str] = mapped_column(String(100), unique=True)


class Product(Base):
    __tablename__ = "products"
    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    category_id: Mapped[int | None] = mapped_column(ForeignKey("categories.id"), nullable=True)
    name: Mapped[str] = mapped_column(String(255))
    description: Mapped[str | None] = mapped_column(Text, nullable=True)
    price: Mapped[Decimal] = mapped_column(Numeric(10, 2))
    stock: Mapped[int] = mapped_column(Integer, default=0)
    image_key: Mapped[str | None] = mapped_column(String(512), nullable=True)
    created_at: Mapped[datetime] = mapped_column(DateTime, server_default=func.now())


class StockReservation(Base):
    __tablename__ = "stock_reservations"
    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    order_ref: Mapped[int] = mapped_column(BigInteger)
    product_id: Mapped[int] = mapped_column(ForeignKey("products.id"))
    quantity: Mapped[int] = mapped_column(Integer)
    unit_price: Mapped[Decimal] = mapped_column(Numeric(10, 2))
    status: Mapped[str] = mapped_column(String(20), default="RESERVED")
```

### 7.2 `app/schemas.py`

```python
from decimal import Decimal
from typing import Annotated

from pydantic import BaseModel, ConfigDict, Field

Money = Annotated[Decimal, Field(ge=0, max_digits=10, decimal_places=2)]


class CategoryIn(BaseModel):
    model_config = ConfigDict(extra="forbid")
    name: str = Field(min_length=1, max_length=100)


class CategoryOut(CategoryIn):
    model_config = ConfigDict(from_attributes=True)
    id: int


class ProductIn(BaseModel):
    model_config = ConfigDict(extra="forbid")
    category_id: int | None = None
    name: str = Field(min_length=1, max_length=255)
    description: str | None = Field(default=None, max_length=5000)
    price: Money
    stock: int = Field(ge=0, le=1_000_000)
    image_key: str | None = Field(default=None, max_length=512, pattern=r"^[A-Za-z0-9/_\-.]+$")


class ProductOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    category_id: int | None
    name: str
    description: str | None
    price: Decimal
    stock: int
    image_key: str | None


class ReserveItem(BaseModel):
    model_config = ConfigDict(extra="forbid")
    product_id: int = Field(gt=0)
    quantity: int = Field(ge=1, le=99)


class ReserveIn(BaseModel):
    model_config = ConfigDict(extra="forbid")
    order_ref: int = Field(gt=0)
    items: list[ReserveItem] = Field(min_length=1, max_length=50)


class ReservedLine(BaseModel):
    product_id: int
    quantity: int
    unit_price: Decimal


class ReserveOut(BaseModel):
    items: list[ReservedLine]


class ReleaseIn(BaseModel):
    model_config = ConfigDict(extra="forbid")
    order_ref: int = Field(gt=0)
```

### 7.3 `app/routes.py`

```python
from fastapi import APIRouter, Depends, HTTPException, Query
from sqlalchemy import select, update
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session

from shopsphere_common.db import get_db
from shopsphere_common.security import require_admin, require_internal

from .models import Category, Product, StockReservation
from .schemas import (
    CategoryIn, CategoryOut, ProductIn, ProductOut,
    ReleaseIn, ReservedLine, ReserveIn, ReserveOut,
)

router = APIRouter(prefix="/api/products", tags=["products"])
internal = APIRouter(prefix="/internal", dependencies=[Depends(require_internal)],
                     include_in_schema=False)


# ---------- public catalog ----------
@router.get("", response_model=list[ProductOut])
def list_products(
    q: str | None = Query(default=None, max_length=100),
    category_id: int | None = None,
    ids: str | None = Query(default=None, max_length=400, description="comma-separated ids"),
    limit: int = Query(default=24, ge=1, le=100),
    offset: int = Query(default=0, ge=0),
    db: Session = Depends(get_db),
):
    stmt = select(Product).order_by(Product.id)
    if q:
        stmt = stmt.where(Product.name.like(f"%{q}%"))
    if category_id:
        stmt = stmt.where(Product.category_id == category_id)
    if ids:
        try:
            wanted = [int(x) for x in ids.split(",")][:50]
        except ValueError:
            raise HTTPException(422, "ids must be integers")
        stmt = stmt.where(Product.id.in_(wanted))
    return db.scalars(stmt.limit(limit).offset(offset)).all()


@router.get("/categories", response_model=list[CategoryOut])
def list_categories(db: Session = Depends(get_db)):
    return db.scalars(select(Category).order_by(Category.name)).all()


@router.get("/{product_id}", response_model=ProductOut)
def get_product(product_id: int, db: Session = Depends(get_db)):
    product = db.get(Product, product_id)
    if product is None:
        raise HTTPException(404, "Product not found")
    return product


# ---------- admin writes ----------
@router.post("/categories", response_model=CategoryOut, status_code=201,
             dependencies=[Depends(require_admin)])
def create_category(body: CategoryIn, db: Session = Depends(get_db)):
    category = Category(name=body.name)
    db.add(category)
    try:
        db.commit()
    except IntegrityError:
        db.rollback()
        raise HTTPException(409, "Category already exists")
    return category


@router.post("", response_model=ProductOut, status_code=201,
             dependencies=[Depends(require_admin)])
def create_product(body: ProductIn, db: Session = Depends(get_db)):
    product = Product(**body.model_dump())
    db.add(product)
    try:
        db.commit()
    except IntegrityError:
        db.rollback()
        raise HTTPException(422, "Unknown category")
    return product


@router.put("/{product_id}", response_model=ProductOut,
            dependencies=[Depends(require_admin)])
def update_product(product_id: int, body: ProductIn, db: Session = Depends(get_db)):
    product = db.get(Product, product_id)
    if product is None:
        raise HTTPException(404, "Product not found")
    for field, value in body.model_dump().items():
        setattr(product, field, value)
    try:
        db.commit()
    except IntegrityError:
        db.rollback()
        raise HTTPException(422, "Unknown category")
    return product


@router.delete("/{product_id}", status_code=204, dependencies=[Depends(require_admin)])
def delete_product(product_id: int, db: Session = Depends(get_db)):
    product = db.get(Product, product_id)
    if product is None:
        raise HTTPException(404, "Product not found")
    try:
        db.delete(product)
        db.commit()
    except IntegrityError:
        db.rollback()
        raise HTTPException(409, "Product has orders; set stock to 0 instead of deleting")


# ---------- internal: atomic stock reservation ----------
def _replay(db: Session, order_ref: int) -> ReserveOut | None:
    rows = db.scalars(
        select(StockReservation).where(StockReservation.order_ref == order_ref)
        .order_by(StockReservation.product_id)
    ).all()
    if not rows:
        return None
    if any(r.status != "RESERVED" for r in rows):
        raise HTTPException(409, {"code": "RESERVATION_RELEASED",
                                  "message": "Reservation was already released"})
    return ReserveOut(items=[ReservedLine(product_id=r.product_id, quantity=r.quantity,
                                          unit_price=r.unit_price) for r in rows])


@internal.post("/stock/reserve", response_model=ReserveOut)
def reserve(body: ReserveIn, db: Session = Depends(get_db)):
    replay = _replay(db, body.order_ref)          # idempotent: same order_ref, same answer
    if replay:
        return replay

    wanted: dict[int, int] = {}
    for item in body.items:
        wanted[item.product_id] = wanted.get(item.product_id, 0) + item.quantity

    lines: list[ReservedLine] = []
    try:
        for pid in sorted(wanted):                # fixed order avoids deadlocks
            qty = wanted[pid]
            result = db.execute(
                update(Product)
                .where(Product.id == pid, Product.stock >= qty)
                .values(stock=Product.stock - qty)
            )
            if result.rowcount == 0:              # not enough stock, or product missing
                db.rollback()
                raise HTTPException(409, {
                    "code": "INSUFFICIENT_STOCK",
                    "message": "A requested item is unavailable in that quantity",
                    "product_id": pid,
                })
            price = db.scalar(select(Product.price).where(Product.id == pid))
            db.add(StockReservation(order_ref=body.order_ref, product_id=pid,
                                    quantity=qty, unit_price=price, status="RESERVED"))
            lines.append(ReservedLine(product_id=pid, quantity=qty, unit_price=price))
        db.commit()                               # all items or none
    except IntegrityError:                        # a concurrent request reserved first
        db.rollback()
        replay = _replay(db, body.order_ref)
        if replay:
            return replay
        raise
    return ReserveOut(items=lines)


@internal.post("/stock/release")
def release(body: ReleaseIn, db: Session = Depends(get_db)):
    rows = db.scalars(
        select(StockReservation)
        .where(StockReservation.order_ref == body.order_ref,
               StockReservation.status == "RESERVED")
        .order_by(StockReservation.product_id)
        .with_for_update()
    ).all()
    for r in rows:
        db.execute(update(Product).where(Product.id == r.product_id)
                   .values(stock=Product.stock + r.quantity))
        r.status = "RELEASED"
    db.commit()
    return {"released": len(rows)}                # calling it twice releases nothing twice
```

> **Why this cannot oversell:** `UPDATE ... WHERE stock >= :qty` is a single atomic statement. Two concurrent orders for the last unit cannot both succeed. If any line fails, the whole transaction rolls back, so stock is never partly taken.

### 7.4 `app/main.py`

```python
from shopsphere_common.app_factory import create_app

from .routes import internal, router

app = create_app("ShopSphere Product Service")
app.include_router(router)
app.include_router(internal)
```

> **Images:** the catalog stores only `image_key`. Turning a key into a short-lived image URL (Phase 7, section 12) is added when the cluster workload identity is in place.

✅ **Verify:** The product service has `models.py`, `schemas.py`, `routes.py`, `main.py` and `requirements.in`.

---

## 8. Cart Service

Responsibilities: one cart per user, quantities only.

`requirements.in`:

```text
-r ../common/requirements.in
```

### 8.1 `app/models.py`

```python
from sqlalchemy import BigInteger, ForeignKey, Integer
from sqlalchemy.orm import Mapped, mapped_column

from shopsphere_common.db import Base


class Cart(Base):
    __tablename__ = "carts"
    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    user_id: Mapped[int] = mapped_column(BigInteger, unique=True)


class CartItem(Base):
    __tablename__ = "cart_items"
    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    cart_id: Mapped[int] = mapped_column(ForeignKey("carts.id"))
    product_id: Mapped[int] = mapped_column(BigInteger)
    quantity: Mapped[int] = mapped_column(Integer)
```

### 8.2 `app/schemas.py`

```python
from pydantic import BaseModel, ConfigDict, Field


class CartItemIn(BaseModel):
    model_config = ConfigDict(extra="forbid")
    product_id: int = Field(gt=0)
    quantity: int = Field(ge=1, le=99)


class CartItemOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    product_id: int
    quantity: int


class CartOut(BaseModel):
    items: list[CartItemOut]
```

### 8.3 `app/routes.py`

```python
from fastapi import APIRouter, Depends
from sqlalchemy import delete, select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session

from shopsphere_common.db import get_db
from shopsphere_common.security import CurrentUser, get_current_user

from .models import Cart, CartItem
from .schemas import CartItemIn, CartOut

router = APIRouter(prefix="/api/cart", tags=["cart"])


def _get_or_create_cart(db: Session, user_id: int) -> Cart:
    cart = db.scalar(select(Cart).where(Cart.user_id == user_id))
    if cart is None:
        cart = Cart(user_id=user_id)
        db.add(cart)
        try:
            db.commit()
        except IntegrityError:                   # another request created it first
            db.rollback()
            cart = db.scalar(select(Cart).where(Cart.user_id == user_id))
    return cart


def _items(db: Session, cart_id: int) -> CartOut:
    rows = db.scalars(select(CartItem).where(CartItem.cart_id == cart_id)
                      .order_by(CartItem.id)).all()
    return CartOut(items=rows)


@router.get("", response_model=CartOut)
def get_cart(user: CurrentUser = Depends(get_current_user), db: Session = Depends(get_db)):
    cart = _get_or_create_cart(db, user.id)
    return _items(db, cart.id)


@router.post("/items", response_model=CartOut, status_code=201)
def set_item(body: CartItemIn, user: CurrentUser = Depends(get_current_user),
             db: Session = Depends(get_db)):
    """Sets the quantity for a product (add or change)."""
    cart = _get_or_create_cart(db, user.id)
    item = db.scalar(select(CartItem).where(CartItem.cart_id == cart.id,
                                            CartItem.product_id == body.product_id))
    if item:
        item.quantity = body.quantity
    else:
        db.add(CartItem(cart_id=cart.id, product_id=body.product_id, quantity=body.quantity))
    try:
        db.commit()
    except IntegrityError:                       # double click: update instead
        db.rollback()
        db.execute(
            CartItem.__table__.update()
            .where(CartItem.cart_id == cart.id, CartItem.product_id == body.product_id)
            .values(quantity=body.quantity)
        )
        db.commit()
    return _items(db, cart.id)


@router.delete("/items/{product_id}", response_model=CartOut)
def remove_item(product_id: int, user: CurrentUser = Depends(get_current_user),
                db: Session = Depends(get_db)):
    cart = _get_or_create_cart(db, user.id)
    db.execute(delete(CartItem).where(CartItem.cart_id == cart.id,
                                      CartItem.product_id == product_id))
    db.commit()
    return _items(db, cart.id)


@router.delete("", response_model=CartOut)
def clear_cart(user: CurrentUser = Depends(get_current_user), db: Session = Depends(get_db)):
    cart = _get_or_create_cart(db, user.id)
    db.execute(delete(CartItem).where(CartItem.cart_id == cart.id))
    db.commit()
    return _items(db, cart.id)
```

### 8.4 `app/main.py`

```python
from shopsphere_common.app_factory import create_app

from .routes import router

app = create_app("ShopSphere Cart Service")
app.include_router(router)
```

> A cart only holds IDs. Checkout **re-reads prices and stock** from the product service, so a stale cart can never cause a wrong charge.

✅ **Verify:** The cart service has the four files above and `requirements.in`.

---

## 9. Order Service

Responsibilities: create orders safely (idempotent, stock-checked), list and cancel them, publish events through an outbox, and expose internal endpoints for payments.

`requirements.in`:

```text
-r ../common/requirements.in
```

### 9.1 `app/models.py`

```python
from datetime import datetime
from decimal import Decimal

from sqlalchemy import JSON, BigInteger, DateTime, ForeignKey, Integer, Numeric, String, func
from sqlalchemy.orm import Mapped, mapped_column, relationship

from shopsphere_common.db import Base


class Order(Base):
    __tablename__ = "orders"
    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    user_id: Mapped[int] = mapped_column(BigInteger)
    total_amount: Mapped[Decimal] = mapped_column(Numeric(10, 2))
    currency: Mapped[str] = mapped_column(String(3))
    status: Mapped[str] = mapped_column(String(50))
    idempotency_key: Mapped[str | None] = mapped_column(String(64), nullable=True)
    created_at: Mapped[datetime] = mapped_column(DateTime, server_default=func.now())
    items: Mapped[list["OrderItem"]] = relationship(lazy="selectin", order_by="OrderItem.id")


class OrderItem(Base):
    __tablename__ = "order_items"
    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    order_id: Mapped[int] = mapped_column(ForeignKey("orders.id"))
    product_id: Mapped[int] = mapped_column(BigInteger)
    quantity: Mapped[int] = mapped_column(Integer)
    unit_price: Mapped[Decimal] = mapped_column(Numeric(10, 2))


class OutboxEvent(Base):
    __tablename__ = "outbox_events"
    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    event_id: Mapped[str] = mapped_column(String(32), unique=True)
    event_type: Mapped[str] = mapped_column(String(100))
    payload: Mapped[dict] = mapped_column(JSON)
    created_at: Mapped[datetime] = mapped_column(DateTime, server_default=func.now())
    published_at: Mapped[datetime | None] = mapped_column(DateTime, nullable=True)
```

### 9.2 `app/schemas.py`

```python
from datetime import datetime
from decimal import Decimal

from pydantic import BaseModel, ConfigDict, Field


class OrderItemIn(BaseModel):
    model_config = ConfigDict(extra="forbid")
    product_id: int = Field(gt=0)
    quantity: int = Field(ge=1, le=99)


class OrderIn(BaseModel):
    model_config = ConfigDict(extra="forbid")     # prices and totals are rejected
    items: list[OrderItemIn] = Field(min_length=1, max_length=50)


class OrderItemOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    product_id: int
    quantity: int
    unit_price: Decimal


class OrderOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    total_amount: Decimal
    currency: str
    status: str
    created_at: datetime
    items: list[OrderItemOut]


class InternalOrderOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    user_id: int
    total_amount: Decimal
    currency: str
    status: str
```

### 9.3 `app/products.py` (client for the product service)

```python
from decimal import Decimal

import httpx
from pydantic import BaseModel

from shopsphere_common.clients import internal_client
from shopsphere_common.config import get_settings


class StockError(Exception):
    def __init__(self, detail: dict) -> None:
        self.detail = detail


class UpstreamError(Exception):
    pass


class ReservedLine(BaseModel):
    product_id: int
    quantity: int
    unit_price: Decimal


def reserve(order_id: int, items: list[dict]) -> list[ReservedLine]:
    try:
        with internal_client(get_settings().product_service_url) as c:
            r = c.post("/internal/stock/reserve", json={"order_ref": order_id, "items": items})
    except httpx.HTTPError as e:
        raise UpstreamError("product-service unreachable") from e
    if r.status_code == 409:
        detail = r.json().get("error", {}).get("details") or {}
        raise StockError(detail)
    if r.status_code != 200:
        raise UpstreamError(f"product-service returned {r.status_code}")
    return [ReservedLine(**line) for line in r.json()["items"]]


def release(order_id: int) -> None:
    try:
        with internal_client(get_settings().product_service_url) as c:
            r = c.post("/internal/stock/release", json={"order_ref": order_id})
    except httpx.HTTPError as e:
        raise UpstreamError("product-service unreachable") from e
    if r.status_code != 200:
        raise UpstreamError(f"product-service returned {r.status_code}")


def release_quietly(order_id: int) -> None:
    try:
        release(order_id)
    except UpstreamError:
        pass                                      # reconciliation job cleans up later
```

### 9.4 `app/events.py`

```python
import uuid
from datetime import datetime, timezone

from sqlalchemy.orm import Session

from .models import Order, OutboxEvent


def add_event(db: Session, event_type: str, order: Order) -> None:
    """Writes the event in the CALLER's transaction (transactional outbox)."""
    event_id = uuid.uuid4().hex
    db.add(OutboxEvent(
        event_id=event_id,
        event_type=event_type,
        payload={
            "event_id": event_id,
            "type": event_type,
            "occurred_at": datetime.now(timezone.utc).isoformat(),
            "order_id": order.id,
            "user_id": order.user_id,
            "total_amount": str(order.total_amount),
            "currency": order.currency,
        },
    ))
```

The payload carries **IDs and amounts only**, no email addresses or other personal data.

### 9.5 `app/routes.py`

```python
from decimal import Decimal

from fastapi import APIRouter, Depends, Header, HTTPException, Query, Response
from sqlalchemy import select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session

from shopsphere_common.config import get_settings
from shopsphere_common.db import get_db
from shopsphere_common.security import (
    CurrentUser, get_current_user, require_admin, require_internal,
)

from . import products
from .events import add_event
from .models import Order, OrderItem
from .schemas import InternalOrderOut, OrderIn, OrderOut

router = APIRouter(prefix="/api/orders", tags=["orders"])
internal = APIRouter(prefix="/internal", dependencies=[Depends(require_internal)],
                     include_in_schema=False)


def compute_total(lines) -> Decimal:
    return sum((l.unit_price * l.quantity for l in lines), Decimal("0.00"))


def _by_key(db: Session, user_id: int, key: str) -> Order | None:
    return db.scalar(select(Order).where(Order.user_id == user_id,
                                         Order.idempotency_key == key))


@router.post("", response_model=OrderOut, status_code=201)
def create_order(
    body: OrderIn,
    response: Response,
    idempotency_key: str = Header(alias="Idempotency-Key", min_length=16, max_length=64),
    user: CurrentUser = Depends(get_current_user),
    db: Session = Depends(get_db),
):
    # 1. Same user + same key: return the existing order, create nothing
    existing = _by_key(db, user.id, idempotency_key)
    if existing:
        response.status_code = 200
        return existing

    # 2. Create the PENDING order. The unique (user_id, key) blocks concurrent duplicates.
    order = Order(user_id=user.id, total_amount=Decimal("0.00"),
                  currency=get_settings().store_currency, status="PENDING",
                  idempotency_key=idempotency_key)
    db.add(order)
    try:
        db.commit()
    except IntegrityError:
        db.rollback()
        existing = _by_key(db, user.id, idempotency_key)
        if existing:
            response.status_code = 200
            return existing
        raise

    # 3. Ask the product service to reserve stock atomically
    wanted = [i.model_dump() for i in body.items]
    try:
        lines = products.reserve(order.id, wanted)
    except products.StockError as e:
        order.status = "CANCELLED"
        db.commit()
        raise HTTPException(409, {"code": "INSUFFICIENT_STOCK",
                                  "message": "An item is unavailable in that quantity", **e.detail})
    except products.UpstreamError:
        products.release_quietly(order.id)        # in case the reservation did succeed
        order.status = "CANCELLED"
        db.commit()
        raise HTTPException(503, "Inventory is temporarily unavailable. Please try again.")

    # 4. One transaction: items with SERVER prices, total, and the outbox event
    for line in lines:
        db.add(OrderItem(order_id=order.id, product_id=line.product_id,
                         quantity=line.quantity, unit_price=line.unit_price))
    order.total_amount = compute_total(lines)
    add_event(db, "order.created", order)
    db.commit()
    db.refresh(order)
    return order


@router.get("", response_model=list[OrderOut])
def my_orders(limit: int = Query(default=20, ge=1, le=100), offset: int = Query(default=0, ge=0),
              user: CurrentUser = Depends(get_current_user), db: Session = Depends(get_db)):
    stmt = (select(Order).where(Order.user_id == user.id)
            .order_by(Order.id.desc()).limit(limit).offset(offset))
    return db.scalars(stmt).all()


@router.get("/admin/all", response_model=list[OrderOut])
def admin_orders(limit: int = Query(default=50, ge=1, le=200),
                 _: CurrentUser = Depends(require_admin), db: Session = Depends(get_db)):
    return db.scalars(select(Order).order_by(Order.id.desc()).limit(limit)).all()


@router.get("/{order_id}", response_model=OrderOut)
def get_order(order_id: int, user: CurrentUser = Depends(get_current_user),
              db: Session = Depends(get_db)):
    order = db.get(Order, order_id)
    # Someone else's order looks exactly like a missing order
    if order is None or (order.user_id != user.id and user.role != "ADMIN"):
        raise HTTPException(404, "Order not found")
    return order


@router.post("/{order_id}/cancel", response_model=OrderOut)
def cancel_order(order_id: int, user: CurrentUser = Depends(get_current_user),
                 db: Session = Depends(get_db)):
    order = db.scalar(select(Order).where(Order.id == order_id, Order.user_id == user.id)
                      .with_for_update())
    if order is None:
        raise HTTPException(404, "Order not found")
    if order.status == "CANCELLED":
        return order
    if order.status != "PENDING":
        raise HTTPException(409, "Only pending orders can be cancelled")
    try:
        products.release(order.id)                # idempotent
    except products.UpstreamError:
        raise HTTPException(503, "Inventory is temporarily unavailable. Please try again.")
    order.status = "CANCELLED"
    add_event(db, "order.cancelled", order)
    db.commit()
    return order


# ---------- internal (payment-service) ----------
@internal.get("/orders/{order_id}", response_model=InternalOrderOut)
def internal_order(order_id: int, db: Session = Depends(get_db)):
    order = db.get(Order, order_id)
    if order is None:
        raise HTTPException(404, "Order not found")
    return order


@internal.post("/orders/{order_id}/mark-paid")
def mark_paid(order_id: int, db: Session = Depends(get_db)):
    order = db.scalar(select(Order).where(Order.id == order_id).with_for_update())
    if order is None:
        raise HTTPException(404, "Order not found")
    if order.status == "PAID":
        return {"status": "PAID"}                 # idempotent
    if order.status != "PENDING":
        raise HTTPException(409, {"code": "ORDER_NOT_PAYABLE",
                                  "message": f"Order is {order.status}"})
    order.status = "PAID"
    add_event(db, "order.paid", order)
    db.commit()
    return {"status": "PAID"}
```

> **Idempotency key rules for clients:** one key per **checkout attempt**. Re-sending the same key returns the same order. If the order came back `CANCELLED` (stock failure), start a new attempt with a **new** key.
>
> **Abandoned orders:** a `PENDING` order holds reserved stock. A scheduled cleanup (a Kubernetes CronJob in a later phase) must cancel and release orders that stay `PENDING` for too long.

### 9.6 `app/publisher.py` (outbox to RabbitMQ)

```python
import json
import logging
import threading

import pika
from sqlalchemy import func, select

from shopsphere_common.db import get_sessionmaker
from shopsphere_common.messaging import EXCHANGE, connect, declare_topology

from .models import OutboxEvent

log = logging.getLogger(__name__)


def publish_batch(ch) -> int:
    with get_sessionmaker()() as db:
        rows = db.scalars(
            select(OutboxEvent)
            .where(OutboxEvent.published_at.is_(None))
            .order_by(OutboxEvent.id)
            .limit(50)
            .with_for_update(skip_locked=True)    # safe with several order-service replicas
        ).all()
        for row in rows:
            ch.basic_publish(
                exchange=EXCHANGE,
                routing_key=row.event_type,
                body=json.dumps(row.payload).encode(),
                properties=pika.BasicProperties(
                    content_type="application/json",
                    delivery_mode=2,              # persistent
                    message_id=row.event_id,
                    type=row.event_type,
                ),
                mandatory=True,                   # fail loudly if nothing is bound
            )
            row.published_at = func.now()
        db.commit()
        return len(rows)


def run_publisher(stop: threading.Event) -> None:
    conn = None
    while not stop.is_set():
        try:
            if conn is None or conn.is_closed:
                conn = connect()
                ch = conn.channel()
                declare_topology(ch)
                ch.confirm_delivery()             # broker confirms every message
            sent = publish_batch(ch)
            conn.process_data_events(time_limit=0)
            if not sent:
                stop.wait(1.0)
        except Exception:
            log.exception("outbox publisher error; retrying")
            try:
                if conn and conn.is_open:
                    conn.close()
            except Exception:
                pass
            conn = None
            stop.wait(5.0)
    if conn and conn.is_open:
        conn.close()
```

> Delivery is **at least once**: a crash after publishing but before the `published_at` commit sends the event again. Consumers must be idempotent (section 11).
>
> Orders keep working while RabbitMQ is down. Events simply wait in the outbox table.

### 9.7 `app/main.py`

```python
import threading
from contextlib import asynccontextmanager

from shopsphere_common.app_factory import create_app

from .publisher import run_publisher
from .routes import internal, router


@asynccontextmanager
async def lifespan(app):
    stop = threading.Event()
    thread = threading.Thread(target=run_publisher, args=(stop,),
                              daemon=True, name="outbox-publisher")
    thread.start()
    yield
    stop.set()
    thread.join(timeout=5)


app = create_app("ShopSphere Order Service", lifespan=lifespan)
app.include_router(router)
app.include_router(internal)
```

✅ **Verify:** The order service has `models.py`, `schemas.py`, `products.py`, `events.py`, `routes.py`, `publisher.py`, `main.py` and `requirements.in`.

---

## 10. Payment Service

Responsibilities: **simulate** a payment. No real card data exists anywhere in this system.

`requirements.in`:

```text
-r ../common/requirements.in
```

### 10.1 `app/models.py`

```python
from datetime import datetime
from decimal import Decimal

from sqlalchemy import BigInteger, DateTime, Numeric, String, func
from sqlalchemy.orm import Mapped, mapped_column

from shopsphere_common.db import Base


class Payment(Base):
    __tablename__ = "payments"
    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    order_id: Mapped[int] = mapped_column(BigInteger)
    payment_reference: Mapped[str | None] = mapped_column(String(100), unique=True)
    amount: Mapped[Decimal] = mapped_column(Numeric(10, 2))
    currency: Mapped[str] = mapped_column(String(3))
    status: Mapped[str] = mapped_column(String(50))
    method: Mapped[str] = mapped_column(String(20), default="sim_card")
    created_at: Mapped[datetime] = mapped_column(DateTime, server_default=func.now())
```

> `captured_order_id` is a **generated** column. Do not map it; the database fills it.

### 10.2 `app/schemas.py`

```python
from decimal import Decimal
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field


class SimulatePaymentIn(BaseModel):
    # extra="forbid": card_number, cvv, expiry or amount => HTTP 422
    model_config = ConfigDict(extra="forbid")
    order_id: int = Field(gt=0)
    method: Literal["sim_card", "sim_wallet"] = "sim_card"
    simulate: Literal["success", "fail"] = "success"   # honoured outside production only


class PaymentOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    order_id: int
    payment_reference: str | None
    amount: Decimal
    currency: str
    status: str
    method: str
```

### 10.3 `app/orders.py` (client for the order service)

```python
import httpx
from pydantic import BaseModel
from decimal import Decimal

from shopsphere_common.clients import internal_client
from shopsphere_common.config import get_settings


class OrderInfo(BaseModel):
    id: int
    user_id: int
    total_amount: Decimal
    currency: str
    status: str


class UpstreamError(Exception):
    pass


def get_order(order_id: int) -> OrderInfo | None:
    try:
        with internal_client(get_settings().order_service_url) as c:
            r = c.get(f"/internal/orders/{order_id}")
    except httpx.HTTPError as e:
        raise UpstreamError("order-service unreachable") from e
    if r.status_code == 404:
        return None
    if r.status_code != 200:
        raise UpstreamError(f"order-service returned {r.status_code}")
    return OrderInfo(**r.json())


def mark_paid(order_id: int) -> None:
    try:
        with internal_client(get_settings().order_service_url) as c:
            r = c.post(f"/internal/orders/{order_id}/mark-paid")
    except httpx.HTTPError as e:
        raise UpstreamError("order-service unreachable") from e
    if r.status_code == 409:
        raise UpstreamError("order cannot be paid")
    if r.status_code != 200:
        raise UpstreamError(f"order-service returned {r.status_code}")
```

### 10.4 `app/routes.py`

```python
import uuid

from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy import select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session

from shopsphere_common.config import get_settings
from shopsphere_common.db import get_db
from shopsphere_common.security import CurrentUser, get_current_user

from . import orders
from .models import Payment
from .schemas import PaymentOut, SimulatePaymentIn

router = APIRouter(prefix="/api/payments", tags=["payments"])


def _captured(db: Session, order_id: int) -> Payment | None:
    return db.scalar(select(Payment).where(Payment.order_id == order_id,
                                           Payment.status == "CAPTURED"))


@router.post("/simulate", response_model=PaymentOut)
def simulate(body: SimulatePaymentIn, user: CurrentUser = Depends(get_current_user),
             db: Session = Depends(get_db)):
    try:
        order = orders.get_order(body.order_id)
    except orders.UpstreamError:
        raise HTTPException(503, "Orders are temporarily unavailable. Please try again.")
    if order is None or order.user_id != user.id:
        raise HTTPException(404, "Order not found")        # same answer for "not yours"

    done = _captured(db, order.id)
    if done:                                               # safe retry: finish the hand-off
        _finish(order.id)
        return done
    if order.status != "PENDING":
        raise HTTPException(409, f"Order is {order.status}")

    settings = get_settings()
    outcome = body.simulate if settings.environment != "production" else "success"
    payment = Payment(
        order_id=order.id,
        payment_reference=f"SIM-{uuid.uuid4().hex[:16].upper()}",
        amount=order.total_amount,                         # amount comes from the ORDER
        currency=order.currency,
        status="CAPTURED" if outcome == "success" else "FAILED",
        method=body.method,
    )
    db.add(payment)
    try:
        db.commit()
    except IntegrityError:                                 # a parallel request captured first
        db.rollback()
        done = _captured(db, order.id)
        if done:
            _finish(order.id)
            return done
        raise

    if payment.status == "FAILED":
        raise HTTPException(402, {"code": "PAYMENT_FAILED", "message": "Payment was declined"})
    _finish(order.id)
    return payment


def _finish(order_id: int) -> None:
    try:
        orders.mark_paid(order_id)                         # idempotent in the order service
    except orders.UpstreamError:
        raise HTTPException(503, "Payment recorded; order update pending. Retry to complete.")
```

> **Never add card fields** to this endpoint, its schema, its table or its logs. Real card handling belongs to a hosted payment page of a payment provider, so card data never touches your servers (and PCI scope stays small).

### 10.5 `app/main.py`

```python
from shopsphere_common.app_factory import create_app

from .routes import router

app = create_app("ShopSphere Payment Service")
app.include_router(router)
```

✅ **Verify:** The payment service has `models.py`, `schemas.py`, `orders.py`, `routes.py`, `main.py` and `requirements.in`.

---

## 11. RabbitMQ and the Notification Service

### 11.1 Event design

| Item | Value |
|---|---|
| Exchange | `shopsphere.events` (topic, durable) |
| Routing keys | `order.created`, `order.paid`, `order.cancelled` |
| Queue | `notification.orders` (durable), bound to all three keys |
| Dead-letter | `shopsphere.dlx` → `notification.orders.dlq` |
| Delivery | At least once, so consumers are idempotent |
| Payload | `event_id`, `type`, `occurred_at`, `order_id`, `user_id`, `total_amount`, `currency` |

```text
order-service (outbox) ─publish─► shopsphere.events ─┬─ order.created ┐
                                                     ├─ order.paid    ├─► notification.orders ─► notification-service
                                                     └─ order.cancelled┘            │
                                                                                    └─ after repeated failure ─► DLQ
```

> There is deliberately **no stock-changing consumer**. Stock moves only through reserve and release (section 7).

### 11.2 Notification service files

`requirements.in`:

```text
-r ../common/requirements.in
```

`app/models.py`:

```python
from datetime import datetime

from sqlalchemy import BigInteger, DateTime, String, Text, func
from sqlalchemy.orm import Mapped, mapped_column

from shopsphere_common.db import Base


class Notification(Base):
    __tablename__ = "notifications"
    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    user_id: Mapped[int] = mapped_column(BigInteger)
    type: Mapped[str] = mapped_column(String(50))
    subject: Mapped[str] = mapped_column(String(255))
    body: Mapped[str] = mapped_column(Text)
    status: Mapped[str] = mapped_column(String(20), default="SENT")
    created_at: Mapped[datetime] = mapped_column(DateTime, server_default=func.now())


class ProcessedEvent(Base):
    __tablename__ = "processed_events"
    event_id: Mapped[str] = mapped_column(String(32), primary_key=True)
    processed_at: Mapped[datetime] = mapped_column(DateTime, server_default=func.now())
```

`app/schemas.py`:

```python
from datetime import datetime

from pydantic import BaseModel, ConfigDict


class NotificationOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: int
    type: str
    subject: str
    body: str
    created_at: datetime
```

`app/consumer.py`:

```python
import json
import logging
import threading
import time

import httpx
from sqlalchemy.exc import IntegrityError

from shopsphere_common.clients import internal_client
from shopsphere_common.config import get_settings
from shopsphere_common.db import get_sessionmaker
from shopsphere_common.messaging import QUEUE_NOTIFICATIONS, connect, declare_topology

from .models import Notification, ProcessedEvent

log = logging.getLogger(__name__)

TEMPLATES = {
    "order.created": ("Order received", "We received your order #{order_id} for {total_amount} {currency}."),
    "order.paid": ("Payment confirmed", "Payment for order #{order_id} was received. Thank you."),
    "order.cancelled": ("Order cancelled", "Your order #{order_id} was cancelled."),
}


def _user_exists(user_id: int) -> bool:
    try:
        with internal_client(get_settings().user_service_url) as c:
            return c.get(f"/internal/users/{user_id}").status_code == 200
    except httpx.HTTPError:
        raise                                         # transient: retry, then dead-letter


def handle_event(body: bytes) -> None:
    evt = json.loads(body)
    event_id, etype = evt["event_id"], evt["type"]
    subject, text = TEMPLATES[etype]
    if not _user_exists(evt["user_id"]):
        log.warning("event for unknown user; recording and skipping")
    with get_sessionmaker()() as db:
        try:
            db.add(ProcessedEvent(event_id=event_id))          # dedupe key
            db.add(Notification(user_id=evt["user_id"], type=etype, subject=subject,
                                body=text.format(**evt), status="SENT"))
            db.commit()                                         # both rows, or neither
        except IntegrityError:
            db.rollback()
            log.info("duplicate event ignored")
            return
    # A real email provider call goes here. This phase only simulates sending,
    # and never logs addresses or message bodies.
    log.info("notification recorded for %s", etype)


def process_with_retries(body: bytes, attempts: int = 3) -> bool:
    for attempt in range(1, attempts + 1):
        try:
            handle_event(body)
            return True
        except (json.JSONDecodeError, KeyError):
            log.error("malformed event; sending to the dead-letter queue")
            return False                                   # retrying cannot fix a bad message
        except Exception:
            log.exception("processing failed (attempt %s/%s)", attempt, attempts)
            time.sleep(attempt)                            # 1s, 2s backoff
    return False


def run_consumer(stop: threading.Event) -> None:
    while not stop.is_set():
        conn = None
        try:
            conn = connect()
            ch = conn.channel()
            declare_topology(ch)
            ch.basic_qos(prefetch_count=10)
            for method, _props, body in ch.consume(QUEUE_NOTIFICATIONS, inactivity_timeout=1):
                if stop.is_set():
                    break
                if method is None:
                    continue
                if process_with_retries(body):
                    ch.basic_ack(method.delivery_tag)               # ack AFTER success
                else:
                    ch.basic_nack(method.delivery_tag, requeue=False)   # to the DLQ
        except Exception:
            log.exception("consumer connection error; retrying")
            stop.wait(5.0)
        finally:
            try:
                if conn and conn.is_open:
                    conn.close()
            except Exception:
                pass
```

`app/routes.py`:

```python
from fastapi import APIRouter, Depends, Query
from sqlalchemy import select
from sqlalchemy.orm import Session

from shopsphere_common.db import get_db
from shopsphere_common.security import CurrentUser, get_current_user

from .models import Notification
from .schemas import NotificationOut

router = APIRouter(prefix="/api/notifications", tags=["notifications"])


@router.get("", response_model=list[NotificationOut])
def my_notifications(limit: int = Query(default=50, ge=1, le=100),
                     user: CurrentUser = Depends(get_current_user),
                     db: Session = Depends(get_db)):
    stmt = (select(Notification).where(Notification.user_id == user.id)
            .order_by(Notification.id.desc()).limit(limit))
    return db.scalars(stmt).all()
```

`app/main.py`:

```python
import threading
from contextlib import asynccontextmanager

from shopsphere_common.app_factory import create_app

from .consumer import run_consumer
from .routes import router


@asynccontextmanager
async def lifespan(app):
    stop = threading.Event()
    thread = threading.Thread(target=run_consumer, args=(stop,),
                              daemon=True, name="notification-consumer")
    thread.start()
    yield
    stop.set()
    thread.join(timeout=5)


app = create_app("ShopSphere Notification Service", lifespan=lifespan)
app.include_router(router)
```

### 11.3 RabbitMQ rules

| Rule | Reason |
|---|---|
| Publish only from the outbox, after commit | No announcements for rolled-back orders |
| Acknowledge only after the database commit | A crash causes a redelivery, not a loss |
| Dedupe on `event_id` | At-least-once delivery means duplicates happen |
| Bad messages go to the DLQ | A poison message must not loop forever |
| No personal data in events | Messages are copied to queues and logs |
| Management UI bound to `127.0.0.1` | It is an admin interface |
| URL-encode or avoid special characters in the AMQP password | Use `openssl rand -hex 24` |

✅ **Verify:** The notification service has `models.py`, `schemas.py`, `consumer.py`, `routes.py`, `main.py` and `requirements.in`.

---

## 12. Frontend (React and Vite)

### 12.1 Scaffold

```bash
cd ~/shopsphere
npm create vite@latest frontend -- --template react
cd frontend
npm install
npm install react-router-dom @tanstack/react-query
```

### 12.2 Routes

| Route | Page | Guard |
|---|---|---|
| `/` | Home | none |
| `/products` | Product list, search and category filter | none |
| `/products/:id` | Product details, add to cart | none |
| `/cart` | Cart | login |
| `/checkout` | Checkout | login |
| `/login`, `/register` | Auth forms | none |
| `/my-orders` | Order history | login |
| `/admin` | Products, orders, users | **admin** |

> Route guards are **user experience only**. The services enforce every rule. Hiding a button never protects data.

### 12.3 Dev proxy: `vite.config.js`

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173,
    proxy: {
      '/api/users': 'http://localhost:8001',
      '/api/products': 'http://localhost:8002',
      '/api/cart': 'http://localhost:8003',
      '/api/orders': 'http://localhost:8004',
      '/api/payments': 'http://localhost:8005',
      '/api/notifications': 'http://localhost:8006',
    },
  },
})
```

Same origin in development and production means **no CORS configuration** and no wildcard origins.

### 12.4 `src/api.js`

```js
let accessToken = null
let onUnauthorized = () => {}

export const setToken = (t) => { accessToken = t }
export const setUnauthorizedHandler = (fn) => { onUnauthorized = fn }

export async function api(path, { method = 'GET', body, headers = {} } = {}) {
  const base = import.meta.env.VITE_API_BASE_URL ?? ''
  const res = await fetch(`${base}${path}`, {
    method,
    headers: {
      'Content-Type': 'application/json',
      ...(accessToken ? { Authorization: `Bearer ${accessToken}` } : {}),
      ...headers,
    },
    body: body === undefined ? undefined : JSON.stringify(body),
  })
  if (res.status === 401 && accessToken) onUnauthorized()
  const data = res.status === 204 ? null : await res.json().catch(() => null)
  if (!res.ok) {
    const err = new Error(data?.error?.message ?? res.statusText)
    err.status = res.status
    err.data = data
    throw err
  }
  return data
}
```

### 12.5 `src/auth.jsx`

The access token lives **in memory only**, never in `localStorage` (scripts injected by an XSS bug cannot read it). A page refresh logs the user out in this version. A refresh token in an `httpOnly` cookie is the later improvement.

```jsx
import { createContext, useContext, useState, useCallback } from 'react'
import { api, setToken, setUnauthorizedHandler } from './api'

const AuthContext = createContext(null)
export const useAuth = () => useContext(AuthContext)

export function AuthProvider({ children }) {
  const [user, setUser] = useState(null)

  const logout = useCallback(() => { setToken(null); setUser(null) }, [])
  setUnauthorizedHandler(logout)

  const login = async (email, password) => {
    const { access_token } = await api('/api/users/login', {
      method: 'POST', body: { email, password },
    })
    setToken(access_token)
    setUser(await api('/api/users/profile'))
  }

  const register = (username, email, password) =>
    api('/api/users/register', { method: 'POST', body: { username, email, password } })

  return (
    <AuthContext.Provider value={{ user, login, logout, register }}>
      {children}
    </AuthContext.Provider>
  )
}
```

### 12.6 `src/App.jsx`

```jsx
import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { AuthProvider, useAuth } from './auth'
import Home from './pages/Home'
import Products from './pages/Products'
import ProductDetails from './pages/ProductDetails'
import Cart from './pages/Cart'
import Checkout from './pages/Checkout'
import Login from './pages/Login'
import Register from './pages/Register'
import MyOrders from './pages/MyOrders'
import Admin from './pages/Admin'

const queryClient = new QueryClient()

function Protected({ children, admin = false }) {
  const { user } = useAuth()
  if (!user) return <Navigate to="/login" replace />
  if (admin && user.role !== 'ADMIN') return <Navigate to="/" replace />
  return children
}

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <AuthProvider>
        <BrowserRouter>
          <Routes>
            <Route path="/" element={<Home />} />
            <Route path="/products" element={<Products />} />
            <Route path="/products/:id" element={<ProductDetails />} />
            <Route path="/cart" element={<Protected><Cart /></Protected>} />
            <Route path="/checkout" element={<Protected><Checkout /></Protected>} />
            <Route path="/login" element={<Login />} />
            <Route path="/register" element={<Register />} />
            <Route path="/my-orders" element={<Protected><MyOrders /></Protected>} />
            <Route path="/admin" element={<Protected admin><Admin /></Protected>} />
          </Routes>
        </BrowserRouter>
      </AuthProvider>
    </QueryClientProvider>
  )
}
```

### 12.7 The pages that carry the business rules

**`src/pages/Products.jsx`** (list with search):

```jsx
import { useState } from 'react'
import { useQuery } from '@tanstack/react-query'
import { Link } from 'react-router-dom'
import { api } from '../api'

export default function Products() {
  const [q, setQ] = useState('')
  const { data = [], isLoading, error } = useQuery({
    queryKey: ['products', q],
    queryFn: () => api(`/api/products?limit=24${q ? `&q=${encodeURIComponent(q)}` : ''}`),
  })
  return (
    <main>
      <h1>Products</h1>
      <input value={q} onChange={(e) => setQ(e.target.value)} placeholder="Search" />
      {isLoading && <p>Loading…</p>}
      {error && <p role="alert">{error.message}</p>}
      <ul>
        {data.map((p) => (
          <li key={p.id}>
            <Link to={`/products/${p.id}`}>{p.name}</Link> — {p.price}
            {p.stock === 0 && ' (out of stock)'}
          </li>
        ))}
      </ul>
    </main>
  )
}
```

React escapes text by default. **Never** use `dangerouslySetInnerHTML` with product descriptions or any user-supplied text.

**`src/useCart.js`** (cart plus product details in one hook):

```js
import { useQuery } from '@tanstack/react-query'
import { api } from './api'

export function useCart() {
  return useQuery({
    queryKey: ['cart'],
    queryFn: async () => {
      const cart = await api('/api/cart')
      if (cart.items.length === 0) return { items: [], total: 0 }
      const ids = cart.items.map((i) => i.product_id).join(',')
      const products = await api(`/api/products?ids=${ids}`)
      const byId = Object.fromEntries(products.map((p) => [p.id, p]))
      const items = cart.items
        .filter((i) => byId[i.product_id])
        .map((i) => ({ ...i, product: byId[i.product_id] }))
      const total = items.reduce((s, i) => s + Number(i.product.price) * i.quantity, 0)
      return { items, total }          // display only: the server recalculates the real total
    },
  })
}
```

**`src/pages/Checkout.jsx`** (idempotency, no double submit, safe retry):

```jsx
import { useState } from 'react'
import { useMutation, useQueryClient } from '@tanstack/react-query'
import { useNavigate } from 'react-router-dom'
import { api } from '../api'
import { useCart } from '../useCart'

export default function Checkout() {
  const nav = useNavigate()
  const qc = useQueryClient()
  const { data: cart } = useCart()
  // One key per checkout ATTEMPT. Reused for retries of the same attempt.
  const [attemptKey, setAttemptKey] = useState(() => crypto.randomUUID())
  const [message, setMessage] = useState('')

  const place = useMutation({
    mutationFn: async () => {
      const order = await api('/api/orders', {
        method: 'POST',
        headers: { 'Idempotency-Key': attemptKey },
        body: { items: cart.items.map((i) => ({ product_id: i.product_id, quantity: i.quantity })) },
      })
      await api('/api/payments/simulate', {
        method: 'POST',
        body: { order_id: order.id, method: 'sim_card' },
      })
      await api('/api/cart', { method: 'DELETE' })
      return order
    },
    onSuccess: () => {
      setAttemptKey(crypto.randomUUID())
      qc.invalidateQueries()
      nav('/my-orders')
    },
    onError: (e) => {
      setMessage(e.message)
      // Stock failure: the order was cancelled, so the next try is a NEW attempt.
      // Payment failure or network error: keep the key so a retry reuses the same order.
      if (e.status === 409) setAttemptKey(crypto.randomUUID())
    },
  })

  if (!cart || cart.items.length === 0) return <p>Your cart is empty.</p>
  return (
    <main>
      <h1>Checkout</h1>
      <p>Total (estimate): {cart.total.toFixed(2)}</p>
      {message && <p role="alert">{message}</p>}
      <button onClick={() => place.mutate()} disabled={place.isPending}>
        {place.isPending ? 'Placing order…' : 'Place order'}
      </button>
    </main>
  )
}
```

> There is **no card form**. The payment step is a simulation that sends only an order id and a method.

### 12.8 The remaining pages

Build them the same way, using only the endpoints below.

| Page | Data and actions |
|---|---|
| Home | Static content and links |
| ProductDetails | `GET /api/products/{id}`; button calls `POST /api/cart/items` |
| Cart | `useCart()`; change with `POST /api/cart/items`; remove with `DELETE /api/cart/items/{id}` |
| Login / Register | `auth.login()` and `auth.register()`; show server messages, never password hints |
| MyOrders | `GET /api/orders`; cancel with `POST /api/orders/{id}/cancel`; `GET /api/notifications` |
| Admin | `POST/PUT/DELETE /api/products`, `POST /api/products/categories`, `GET /api/orders/admin/all`, `GET /api/users/admin/list` |

### 12.9 `frontend/nginx.conf`

This serves the built app and proxies **only the public API prefixes**. `/internal/*` does not exist here.

```nginx
server {
  listen 8080;
  server_name _;
  root /usr/share/nginx/html;
  index index.html;
  server_tokens off;

  add_header X-Content-Type-Options "nosniff" always;
  add_header X-Frame-Options "DENY" always;
  add_header Referrer-Policy "strict-origin-when-cross-origin" always;
  add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
  add_header Content-Security-Policy "default-src 'self'; img-src 'self' data: https:; style-src 'self' 'unsafe-inline'; script-src 'self'; connect-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'" always;

  location /api/users/         { proxy_pass http://user-service:8000; }
  location /api/products       { proxy_pass http://product-service:8000; }
  location /api/cart           { proxy_pass http://cart-service:8000; }
  location /api/orders         { proxy_pass http://order-service:8000; }
  location /api/payments/      { proxy_pass http://payment-service:8000; }
  location /api/notifications  { proxy_pass http://notification-service:8000; }

  location / {
    try_files $uri /index.html;
  }
}
```

> Tighten `img-src` to your Object Storage or CDN host once images are served, and remove `'unsafe-inline'` from `style-src` if your build does not need it. HSTS belongs on the TLS-terminating load balancer in a later phase.

✅ **Verify:** `npm run build` inside `frontend/` succeeds and creates `dist/`.

---

## 13. Containerization

### 13.1 Lock the dependencies

For each service, compile `requirements.in` into a **hashed lock file**. Run this inside a throw-away container so your Python version is irrelevant:

```bash
cd ~/shopsphere/services
for_service() {   # a helper typed once; you run it once per service name below
  docker run --rm -v "$PWD:/src" -w "/src/$1" python:3.12-slim sh -c \
    "pip install -q pip-tools && pip-compile --generate-hashes --strip-extras -o requirements.txt requirements.in"
}
for_service user-service
for_service product-service
for_service cart-service
for_service order-service
for_service payment-service
for_service notification-service
```

Review the generated `requirements.txt` files and commit them. **Upgrade deliberately** by re-running the compile, never by editing versions by hand.

### 13.2 One parameterised `services/Dockerfile`

```dockerfile
# syntax=docker/dockerfile:1

# ---------- build stage ----------
FROM python:3.12-slim AS build
ARG SERVICE
ENV PIP_NO_CACHE_DIR=1 PIP_DISABLE_PIP_VERSION_CHECK=1
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
WORKDIR /build
# Dependencies first: this layer is reused until the lock file changes
COPY ${SERVICE}/requirements.txt ./requirements.txt
RUN pip install --require-hashes -r requirements.txt
# Then the shared library (its dependencies are already in the lock file)
COPY common ./common
RUN pip install --no-deps ./common

# ---------- runtime stage ----------
FROM python:3.12-slim
ARG SERVICE
ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1
# Numeric UID/GID so Kubernetes "runAsNonRoot" can verify it
RUN groupadd --system --gid 10001 app \
 && useradd --system --uid 10001 --gid 10001 --no-create-home --shell /usr/sbin/nologin app
WORKDIR /app
COPY --from=build /opt/venv /opt/venv
COPY ${SERVICE}/app ./app
USER 10001:10001
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=3)" || exit 1
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--proxy-headers"]
```

Why each choice:

| Choice | Reason |
|---|---|
| `python:3.12-slim` | Small base with fewer packages to patch |
| Multi-stage build | No build tools or pip caches in the final image |
| Lock file with `--require-hashes` | Reproducible builds and tamper detection |
| Dependencies copied before code | Fast rebuilds: only changed layers are rebuilt |
| Numeric non-root user | Passes Kubernetes `runAsNonRoot` and limits damage from a compromise |
| `HEALTHCHECK` with `urllib` | No `curl` needed in the image (used by Compose; Kubernetes uses its own probes) |
| Exec-form `CMD` | `uvicorn` is PID 1 and receives SIGTERM for graceful shutdown |
| `app.main:app` | Matches the `app/main.py` layout |

> One worker per container is intentional. In Kubernetes you scale with **replicas**.

### 13.3 `services/.dockerignore`

```text
**/__pycache__
**/*.pyc
**/.pytest_cache
**/.venv
**/tests
**/.env*
**/*.pem
**/*.key
**/.git
**/requirements-dev.txt
```

Because the build context is `services/`, the secrets folder, the frontend and `.git` are never sent to the Docker daemon.

### 13.4 Frontend `frontend/Dockerfile`

```dockerfile
# syntax=docker/dockerfile:1
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
# API base stays empty: the browser calls the same origin (/api/...)
ARG VITE_API_BASE_URL=""
ENV VITE_API_BASE_URL=$VITE_API_BASE_URL
RUN npm run build

FROM nginxinc/nginx-unprivileged:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
```

`frontend/.dockerignore`:

```text
node_modules
dist
.env*
.git
```

> `nginx-unprivileged` runs as a non-root user and listens on 8080. Do **not** put secrets in `VITE_*` variables: everything prefixed `VITE_` is embedded in the public JavaScript bundle.

### 13.5 Build one image to check

```bash
cd ~/shopsphere
docker build -f services/Dockerfile --build-arg SERVICE=user-service -t shopsphere-user-service:dev services
docker run --rm shopsphere-user-service:dev id
```

Expected: `uid=10001(app) gid=10001(app)`.

✅ **Verify:** The image builds, runs as UID 10001, and the lock files are committed.

---

## 14. Run the Whole Stack Locally

### 14.1 Dev JWT keys (git-ignored)

```bash
cd ~/shopsphere
mkdir -p .secrets && chmod 700 .secrets
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out .secrets/jwt_private.pem
openssl rsa -pubout -in .secrets/jwt_private.pem -out .secrets/jwt_public.pem
chmod 644 .secrets/jwt_private.pem .secrets/jwt_public.pem
```

> `chmod 644` lets the container's user (UID 10001) read the **dev-only** keys. **Never** do that, or reuse these keys, outside this laptop. In the cluster the private key is a Kubernetes secret mounted only into the user service.

### 14.2 `.env.example` (committed) and `.env` (not committed)

```bash
cat > .env.example <<'EOF'
# DEV ONLY. These values must match database/local-init/01_init.sql
MYSQL_ROOT_PASSWORD=change-me-dev-root
RABBITMQ_PASSWORD=change-me-rabbit-hex
INTERNAL_TOKEN=change-me-internal-token

DB_PASSWORD_USER_SVC=dev-only-user-pw
DB_PASSWORD_PRODUCT_SVC=dev-only-product-pw
DB_PASSWORD_CART_SVC=dev-only-cart-pw
DB_PASSWORD_ORDER_SVC=dev-only-order-pw
DB_PASSWORD_PAYMENT_SVC=dev-only-payment-pw
DB_PASSWORD_NOTIFICATION_SVC=dev-only-notif-pw
EOF

cp .env.example .env
sed -i "s/change-me-dev-root/$(openssl rand -hex 16)/" .env
sed -i "s/change-me-rabbit-hex/$(openssl rand -hex 24)/" .env
sed -i "s/change-me-internal-token/$(openssl rand -hex 24)/" .env
```

### 14.3 `docker-compose.yml`

```yaml
name: shopsphere

x-service-defaults: &service-defaults
  restart: unless-stopped
  networks: [backend]
  read_only: true
  tmpfs: [/tmp]
  cap_drop: [ALL]
  security_opt: ["no-new-privileges:true"]

x-common-env: &common-env
  ENVIRONMENT: dev
  DB_HOST: mysql
  DB_PORT: "3306"
  JWT_PUBLIC_KEY_PATH: /run/secrets/jwt_public
  INTERNAL_TOKEN: ${INTERNAL_TOKEN}
  RABBITMQ_URL: amqp://shopsphere:${RABBITMQ_PASSWORD}@rabbitmq:5672/

services:
  mysql:
    image: mysql:8.4
    restart: unless-stopped
    networks: [backend]
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
    volumes:
      - mysql-data:/var/lib/mysql
      - ./database/migrations:/migrations:ro
      - ./database/local-init:/docker-entrypoint-initdb.d:ro
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "--silent"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 40s

  rabbitmq:
    image: rabbitmq:3.13-management
    restart: unless-stopped
    networks: [backend]
    environment:
      RABBITMQ_DEFAULT_USER: shopsphere
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASSWORD}
    ports:
      - "127.0.0.1:15672:15672"        # management UI, this machine only
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "ping"]
      interval: 15s
      timeout: 10s
      retries: 10
      start_period: 30s

  user-service:
    <<: *service-defaults
    build: { context: ./services, dockerfile: Dockerfile, args: { SERVICE: user-service } }
    environment:
      <<: *common-env
      SERVICE_NAME: user-service
      DB_NAME: shopsphere_user
      DB_USER: shopsphere_user_svc
      DB_PASSWORD: ${DB_PASSWORD_USER_SVC}
      JWT_PRIVATE_KEY_PATH: /run/secrets/jwt_private
    secrets: [jwt_public, jwt_private]
    depends_on: { mysql: { condition: service_healthy } }

  product-service:
    <<: *service-defaults
    build: { context: ./services, dockerfile: Dockerfile, args: { SERVICE: product-service } }
    environment:
      <<: *common-env
      SERVICE_NAME: product-service
      DB_NAME: shopsphere_product
      DB_USER: shopsphere_product_svc
      DB_PASSWORD: ${DB_PASSWORD_PRODUCT_SVC}
    secrets: [jwt_public]
    depends_on: { mysql: { condition: service_healthy } }

  cart-service:
    <<: *service-defaults
    build: { context: ./services, dockerfile: Dockerfile, args: { SERVICE: cart-service } }
    environment:
      <<: *common-env
      SERVICE_NAME: cart-service
      DB_NAME: shopsphere_cart
      DB_USER: shopsphere_cart_svc
      DB_PASSWORD: ${DB_PASSWORD_CART_SVC}
    secrets: [jwt_public]
    depends_on: { mysql: { condition: service_healthy } }

  order-service:
    <<: *service-defaults
    build: { context: ./services, dockerfile: Dockerfile, args: { SERVICE: order-service } }
    environment:
      <<: *common-env
      SERVICE_NAME: order-service
      DB_NAME: shopsphere_order
      DB_USER: shopsphere_order_svc
      DB_PASSWORD: ${DB_PASSWORD_ORDER_SVC}
    secrets: [jwt_public]
    depends_on:
      mysql: { condition: service_healthy }
      rabbitmq: { condition: service_healthy }
      product-service: { condition: service_healthy }

  payment-service:
    <<: *service-defaults
    build: { context: ./services, dockerfile: Dockerfile, args: { SERVICE: payment-service } }
    environment:
      <<: *common-env
      SERVICE_NAME: payment-service
      DB_NAME: shopsphere_payment
      DB_USER: shopsphere_payment_svc
      DB_PASSWORD: ${DB_PASSWORD_PAYMENT_SVC}
    secrets: [jwt_public]
    depends_on:
      mysql: { condition: service_healthy }
      order-service: { condition: service_healthy }

  notification-service:
    <<: *service-defaults
    build: { context: ./services, dockerfile: Dockerfile, args: { SERVICE: notification-service } }
    environment:
      <<: *common-env
      SERVICE_NAME: notification-service
      DB_NAME: shopsphere_notification
      DB_USER: shopsphere_notification_svc
      DB_PASSWORD: ${DB_PASSWORD_NOTIFICATION_SVC}
    secrets: [jwt_public]
    depends_on:
      mysql: { condition: service_healthy }
      rabbitmq: { condition: service_healthy }
      user-service: { condition: service_healthy }

  frontend:
    build: { context: ./frontend }
    restart: unless-stopped
    networks: [backend]
    read_only: true
    tmpfs: [/tmp, /var/cache/nginx]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    ports:
      - "127.0.0.1:8080:8080"
    depends_on:
      user-service: { condition: service_healthy }
      product-service: { condition: service_healthy }
      cart-service: { condition: service_healthy }
      order-service: { condition: service_healthy }
      payment-service: { condition: service_healthy }
      notification-service: { condition: service_healthy }

networks:
  backend:

volumes:
  mysql-data:
  rabbitmq-data:

secrets:
  jwt_public:
    file: ./.secrets/jwt_public.pem
  jwt_private:
    file: ./.secrets/jwt_private.pem
```

Notes:

- Only the **frontend** (`127.0.0.1:8080`) and the RabbitMQ management UI (`127.0.0.1:15672`) are published, and only on your own machine.
- Containers use a **read-only filesystem**, drop all capabilities, and cannot gain privileges. This is the same posture the cluster will enforce.
- `depends_on ... service_healthy` waits for the image `HEALTHCHECK`.
- Only the **user service** receives the private JWT key.
- The `mysql` volume only runs the init scripts on the **first** start. After you change an init or migration file, reset with `docker compose down -v` (this **deletes** local data).

### 14.4 `docker-compose.override.yml` (debug ports)

Compose reads this file automatically. It exposes service ports on `127.0.0.1` only, matching the usual port plan:

```yaml
services:
  user-service:         { ports: ["127.0.0.1:8001:8000"] }
  product-service:      { ports: ["127.0.0.1:8002:8000"] }
  cart-service:         { ports: ["127.0.0.1:8003:8000"] }
  order-service:        { ports: ["127.0.0.1:8004:8000"] }
  payment-service:      { ports: ["127.0.0.1:8005:8000"] }
  notification-service: { ports: ["127.0.0.1:8006:8000"] }
```

> These direct ports also let the Vite dev server proxy (section 12.3) work. They bypass nginx, which is fine for local debugging.

### 14.5 Start it

```bash
cd ~/shopsphere
docker compose up --build -d
docker compose ps
docker compose logs -f order-service notification-service
```

Stop following logs with `Ctrl+C`.

✅ **Verify:** Every container shows `healthy` in `docker compose ps`, and the logs show no repeated tracebacks.

### 14.6 Health checks

```bash
for p in 8001 8002 8003 8004 8005 8006; do
  echo -n "$p: "; curl -s http://127.0.0.1:$p/health; echo
done
for p in 8001 8002 8003 8004 8005 8006; do
  echo -n "$p ready: "; curl -s http://127.0.0.1:$p/ready; echo
done
```

Every `/health` returns `{"status":"healthy"}`, and every `/ready` returns `{"status":"ready"}`.

### 14.7 End-to-end smoke test (through nginx on port 8080)

**1. Register and log in as a customer**

```bash
BASE=http://127.0.0.1:8080
curl -s -X POST $BASE/api/users/register -H 'Content-Type: application/json' \
  -d '{"username":"alice","email":"alice@example.com","password":"CorrectHorse-Battery9"}'

TOKEN=$(curl -s -X POST $BASE/api/users/login -H 'Content-Type: application/json' \
  -d '{"email":"alice@example.com","password":"CorrectHorse-Battery9"}' | jq -r .access_token)
echo "${TOKEN:0:20}..."
```

**2. Create an admin and promote it by hand**

```bash
curl -s -X POST $BASE/api/users/register -H 'Content-Type: application/json' \
  -d '{"username":"admin","email":"admin@example.com","password":"AnotherLongPassw0rd!"}'

docker compose exec -e MYSQL_PWD="$(grep ^MYSQL_ROOT_PASSWORD .env | cut -d= -f2)" mysql \
  mysql -uroot -e "UPDATE shopsphere_user.users SET role='ADMIN' WHERE email='admin@example.com';"

ADMIN=$(curl -s -X POST $BASE/api/users/login -H 'Content-Type: application/json' \
  -d '{"email":"admin@example.com","password":"AnotherLongPassw0rd!"}' | jq -r .access_token)
```

The role is inside the token, so the admin must **log in again** after promotion.

**3. Create catalog data as admin**

```bash
curl -s -X POST $BASE/api/products -H "Authorization: Bearer $ADMIN" \
  -H 'Content-Type: application/json' \
  -d '{"name":"Laptop","description":"14 inch","price":"55000.00","stock":5}' | jq .
curl -s $BASE/api/products | jq .
```

**4. Place an order, then repeat it with the same key**

```bash
KEY=$(uuidgen)
curl -s -X POST $BASE/api/orders -H "Authorization: Bearer $TOKEN" \
  -H "Idempotency-Key: $KEY" -H 'Content-Type: application/json' \
  -d '{"items":[{"product_id":1,"quantity":2}]}' | jq '{id,status,total_amount}'

curl -s -o /dev/null -w "repeat -> HTTP %{http_code}\n" -X POST $BASE/api/orders \
  -H "Authorization: Bearer $TOKEN" -H "Idempotency-Key: $KEY" \
  -H 'Content-Type: application/json' -d '{"items":[{"product_id":1,"quantity":2}]}'

curl -s $BASE/api/products/1 | jq .stock
```

Expected: one order, the repeat returns HTTP `200` with the **same** order id, and stock is `3` (not `1`).

**5. Order more than the stock**

```bash
curl -s -X POST $BASE/api/orders -H "Authorization: Bearer $TOKEN" \
  -H "Idempotency-Key: $(uuidgen)" -H 'Content-Type: application/json' \
  -d '{"items":[{"product_id":1,"quantity":50}]}' | jq .
```

Expected: HTTP `409` with `INSUFFICIENT_STOCK`, and stock unchanged.

**6. Pay for the order**

```bash
curl -s -X POST $BASE/api/payments/simulate -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' -d '{"order_id":1,"method":"sim_card"}' | jq .
curl -s $BASE/api/orders/1 -H "Authorization: Bearer $TOKEN" | jq .status
```

Expected: payment `CAPTURED`, order `PAID`.

**7. Card fields are rejected**

```bash
curl -s -o /dev/null -w "card fields -> HTTP %{http_code}\n" -X POST $BASE/api/payments/simulate \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"order_id":1,"card_number":"4111111111111111","cvv":"123"}'
```

Expected: HTTP `422`.

**8. Events and notifications**

```bash
curl -s $BASE/api/notifications -H "Authorization: Bearer $TOKEN" | jq '.[].subject'
```

Open `http://127.0.0.1:15672` (user `shopsphere`, password from `.env`) and look at **Queues**: `notification.orders` should show messages delivered and acknowledged, and `notification.orders.dlq` should be empty.

**9. Security negatives**

```bash
curl -s -o /dev/null -w "no token        -> %{http_code}\n" $BASE/api/orders
curl -s -o /dev/null -w "customer->admin -> %{http_code}\n" $BASE/api/users/admin/list -H "Authorization: Bearer $TOKEN"
curl -s -o /dev/null -w "internal route  -> %{http_code}\n" $BASE/internal/users/1
curl -s -o /dev/null -w "role at signup  -> %{http_code}\n" -X POST $BASE/api/users/register \
  -H 'Content-Type: application/json' \
  -d '{"username":"eve","email":"eve@example.com","password":"SomethingLong123!","role":"ADMIN"}'
```

Expected: `401`, `403`, `404` (not proxied), and `422`.

### 14.8 Concurrency test: stock must never go negative

Set product 1 to 5 units, then fire 20 parallel single-unit orders:

```bash
curl -s -X PUT $BASE/api/products/1 -H "Authorization: Bearer $ADMIN" -H 'Content-Type: application/json' \
  -d '{"name":"Laptop","description":"14 inch","price":"55000.00","stock":5}' > /dev/null

export TOKEN BASE
seq 1 20 | xargs -P 20 -I{} sh -c \
  'curl -s -o /dev/null -w "%{http_code}\n" -X POST $BASE/api/orders \
   -H "Authorization: Bearer $TOKEN" -H "Idempotency-Key: $(cat /proc/sys/kernel/random/uuid)" \
   -H "Content-Type: application/json" -d "{\"items\":[{\"product_id\":1,\"quantity\":1}]}"' | sort | uniq -c

curl -s $BASE/api/products/1 | jq .stock
```

Expected: exactly **five** `201` and fifteen `409`, and final stock `0`. Never negative.

### 14.9 Outbox resilience test

```bash
docker compose stop rabbitmq
KEY=$(uuidgen); curl -s -X POST $BASE/api/orders -H "Authorization: Bearer $TOKEN" \
  -H "Idempotency-Key: $KEY" -H 'Content-Type: application/json' \
  -d '{"items":[{"product_id":1,"quantity":1}]}' -w "\nHTTP %{http_code}\n"
docker compose start rabbitmq
```

(Restock the product first if it is at 0.) Expected: the order succeeds **while RabbitMQ is down**, and a minute later the notification appears, because the outbox row is published once the broker is back.

✅ **Verify:** Every step above gives the expected result.

---

## 15. Tests

Run tests **inside a container** so you do not need Python 3.12 on the host.

### 15.1 Test dependencies

`services/user-service/requirements-dev.txt` (copy the same file into each service):

```text
pytest
pytest-cov
httpx
```

### 15.2 `tests/conftest.py` (same in every service)

```python
import os

# Settings needed at import time. No real database is contacted by these unit tests.
os.environ.setdefault("DB_HOST", "localhost")
os.environ.setdefault("DB_NAME", "test")
os.environ.setdefault("DB_USER", "test")
os.environ.setdefault("DB_PASSWORD", "test")
os.environ.setdefault("ENVIRONMENT", "dev")
os.environ.setdefault("INTERNAL_TOKEN", "test-internal-token")
```

### 15.3 Common library tests (`services/common/tests/test_security.py`)

```python
import time
import jwt
import pytest
from cryptography.hazmat.primitives import serialization
from cryptography.hazmat.primitives.asymmetric import rsa
from fastapi import HTTPException
from fastapi.security import HTTPAuthorizationCredentials

from shopsphere_common import security
from shopsphere_common.config import get_settings


@pytest.fixture(scope="module")
def keys(tmp_path_factory):
    key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
    private = key.private_bytes(serialization.Encoding.PEM,
                                serialization.PrivateFormat.PKCS8,
                                serialization.NoEncryption()).decode()
    public = key.public_key().public_bytes(
        serialization.Encoding.PEM, serialization.PublicFormat.SubjectPublicKeyInfo).decode()
    path = tmp_path_factory.mktemp("k") / "pub.pem"
    path.write_text(public)
    return private, str(path)


@pytest.fixture(autouse=True)
def configure(monkeypatch, keys):
    monkeypatch.setenv("JWT_PUBLIC_KEY_PATH", keys[1])
    get_settings.cache_clear()
    security._public_key.cache_clear()


def _token(private, **over):
    s = get_settings()
    claims = {"sub": "7", "role": "CUSTOMER", "iss": s.jwt_issuer, "aud": s.jwt_audience,
              "exp": int(time.time()) + 300, **over}
    return jwt.encode(claims, private, algorithm="RS256")


def _creds(token):
    return HTTPAuthorizationCredentials(scheme="Bearer", credentials=token)


def test_valid_token(keys):
    user = security.get_current_user(_creds(_token(keys[0])))
    assert user.id == 7 and user.role == "CUSTOMER"


def test_expired_token_rejected(keys):
    with pytest.raises(HTTPException) as e:
        security.get_current_user(_creds(_token(keys[0], exp=int(time.time()) - 10)))
    assert e.value.status_code == 401


def test_hs256_token_rejected():
    forged = jwt.encode({"sub": "1", "iss": "x", "aud": "y", "exp": int(time.time()) + 60},
                        "secret", algorithm="HS256")
    with pytest.raises(HTTPException) as e:
        security.get_current_user(_creds(forged))
    assert e.value.status_code == 401


def test_missing_token_rejected():
    with pytest.raises(HTTPException) as e:
        security.get_current_user(None)
    assert e.value.status_code == 401


def test_internal_token_required():
    with pytest.raises(HTTPException):
        security.require_internal(None)
    with pytest.raises(HTTPException):
        security.require_internal("wrong")
    assert security.require_internal("test-internal-token") is None
```

### 15.4 User service tests (`services/user-service/tests/test_auth.py`)

```python
from fastapi.testclient import TestClient

from app.auth import hash_password, needs_rehash, verify_password
from app.main import app


def test_password_is_hashed_and_verified():
    h = hash_password("CorrectHorse-Battery9")
    assert h != "CorrectHorse-Battery9" and h.startswith("$argon2")
    assert verify_password(h, "CorrectHorse-Battery9") is True
    assert verify_password(h, "wrong") is False
    assert needs_rehash(h) is False


def test_register_rejects_role_field():
    client = TestClient(app)
    r = client.post("/api/users/register", json={
        "username": "eve", "email": "eve@example.com",
        "password": "SomethingLong123!", "role": "ADMIN"})
    assert r.status_code == 422


def test_register_rejects_short_password():
    client = TestClient(app)
    r = client.post("/api/users/register", json={
        "username": "bob", "email": "bob@example.com", "password": "short"})
    assert r.status_code == 422
```

### 15.5 Payment service tests (`services/payment-service/tests/test_schema.py`)

```python
from fastapi.testclient import TestClient

from app.main import app
from shopsphere_common.security import CurrentUser, get_current_user


def test_card_fields_are_rejected():
    app.dependency_overrides[get_current_user] = lambda: CurrentUser(id=1, role="CUSTOMER")
    try:
        client = TestClient(app)
        for extra in ({"card_number": "4111111111111111"}, {"cvv": "123"}, {"amount": "1.00"}):
            r = client.post("/api/payments/simulate", json={"order_id": 1, **extra})
            assert r.status_code == 422
    finally:
        app.dependency_overrides.clear()
```

### 15.6 Order service tests (`services/order-service/tests/test_totals.py`)

```python
from decimal import Decimal

from app.products import ReservedLine
from app.routes import compute_total


def test_total_uses_server_prices_exactly():
    lines = [ReservedLine(product_id=1, quantity=3, unit_price=Decimal("0.10")),
             ReservedLine(product_id=2, quantity=1, unit_price=Decimal("19.99"))]
    assert compute_total(lines) == Decimal("20.29")      # no float rounding errors
```

### 15.7 Run the tests

```bash
cd ~/shopsphere/services
run_tests() {
  docker run --rm -v "$PWD:/src" -w "/src/$1" python:3.12-slim sh -c \
    "pip install -q -r requirements.txt -r requirements-dev.txt && pip install -q --no-deps -e ../common && python -m pytest -q"
}
run_tests user-service
run_tests payment-service
run_tests order-service
```

For the common library:

```bash
docker run --rm -v "$PWD:/src" -w /src/common python:3.12-slim sh -c \
  "pip install -q -r ../user-service/requirements.txt pytest && pip install -q --no-deps -e . && python -m pytest -q tests"
```

> Add similar tests for the product reserve and release logic as you extend the project. The end-to-end checks in sections 14.7 to 14.9 cover idempotency, stock safety and the outbox against real MySQL and RabbitMQ.

### 15.8 What is covered where

| Rule | Proven by |
|---|---|
| Passwords hashed | `test_password_is_hashed_and_verified` |
| Unauthenticated, forged or expired tokens rejected | `test_security.py` and step 9 |
| Admin-only routes protected | Step 9 (`403`) |
| Role cannot be chosen at signup | `test_register_rejects_role_field` and step 9 |
| Stock checked and atomic | Steps 5 and 14.8 |
| Duplicate orders prevented | Step 4 |
| Card data never accepted | `test_card_fields_are_rejected` and step 7 |
| Totals exact | `test_total_uses_server_prices_exactly` |
| Events delivered and not lost | Steps 8 and 14.9 |

✅ **Verify:** All unit tests pass, and every smoke, concurrency and outbox check gave the expected result.

---

## 16. Supply Chain Checks and Push to OCIR

### 16.1 Dependency and image scans

```bash
# Python dependencies (run once per service, in a container)
cd ~/shopsphere/services
docker run --rm -v "$PWD:/src" -w /src/user-service python:3.12-slim sh -c \
  "pip install -q pip-audit && pip-audit -r requirements.txt"

# Frontend
cd ~/shopsphere/frontend && npm audit --omit=dev

# Dockerfile lint (optional)
docker run --rm -i hadolint/hadolint < ~/shopsphere/services/Dockerfile
```

Fix or consciously accept every finding, and record accepted risks in `docs/adr/0007-app-security.md`. The OCIR vulnerability scan from Phase 6 reviews the pushed images as well.

### 16.2 Tag and push (Phase 6 procedure)

Use **new** tags: Phase 6's immutable repositories already hold earlier test tags.

```bash
cd ~/shopsphere
source ~/shopsphere-oci/.env.oci
export VERSION="v0.1.0"
export GIT_SHA="git-$(git rev-parse --short HEAD)"
```

Log in (token entered without echo):

```bash
read -rs OCIR_TOKEN
echo "$OCIR_TOKEN" | docker login "$OCIR_HOST" -u "$OCIR_NS/<your-username>" --password-stdin
unset OCIR_TOKEN
```

For **each** service, build a multi-architecture image and push both tags:

```bash
export SVC=shopsphere-user-service
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -f services/Dockerfile --build-arg SERVICE=user-service \
  -t "$OCIR_HOST/$OCIR_NS/$SVC:$VERSION" \
  -t "$OCIR_HOST/$OCIR_NS/$SVC:$GIT_SHA" \
  --push services
```

| Service folder | `SERVICE` build arg | `SVC` (repository) |
|---|---|---|
| `user-service` | `user-service` | `shopsphere-user-service` |
| `product-service` | `product-service` | `shopsphere-product-service` |
| `cart-service` | `cart-service` | `shopsphere-cart-service` |
| `order-service` | `order-service` | `shopsphere-order-service` |
| `payment-service` | `payment-service` | `shopsphere-payment-service` |
| `notification-service` | `notification-service` | `shopsphere-notification-service` |

Frontend:

```bash
export SVC=shopsphere-frontend
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t "$OCIR_HOST/$OCIR_NS/$SVC:$VERSION" \
  -t "$OCIR_HOST/$OCIR_NS/$SVC:$GIT_SHA" \
  --push frontend
```

Record each digest:

```bash
docker buildx imagetools inspect "$OCIR_HOST/$OCIR_NS/$SVC:$VERSION"
```

Finish with `docker logout "$OCIR_HOST"`.

> Build the image from **committed** code so the `git-` tag really identifies what is inside. Never push `latest`, and never bake secrets or `.env` files into an image (the `.dockerignore` files above prevent it).

✅ **Verify:** Seven repositories each show `v0.1.0` and a `git-` tag, and the digests are recorded.

---

## 17. Validation Checklist

| # | Check | Done |
|---|---|---|
| 1 | Separate `shopsphere` repo with `.gitignore`, no secrets committed | ☐ |
| 2 | Migrations present for all six schemas; `01_init.sql` loads them | ☐ |
| 3 | Shared library written; each service imports it, with no copy-pasted config or auth | ☐ |
| 4 | Dependencies compiled to hashed lock files | ☐ |
| 5 | `docker compose up --build -d` brings every container to `healthy` | ☐ |
| 6 | Every `/health` and `/ready` returns success | ☐ |
| 7 | Register, login, browse, cart, order, pay all work through the UI and API | ☐ |
| 8 | Passwords stored as argon2 hashes only | ☐ |
| 9 | JWT is RS256; only the user service has the private key | ☐ |
| 10 | Unauthenticated calls return 401; customer on admin route returns 403 | ☐ |
| 11 | Role field at signup is rejected; admin promoted only by hand | ☐ |
| 12 | Same idempotency key returns the same order, and stock drops once | ☐ |
| 13 | Over-ordering returns 409 with no stock change | ☐ |
| 14 | 20 parallel orders on stock of 5 give exactly five 201 and final stock 0 | ☐ |
| 15 | Payment amount comes from the order; card fields return 422 | ☐ |
| 16 | `order.created`, `order.paid` flow to `notification.orders`; the DLQ is empty | ☐ |
| 17 | Orders still succeed while RabbitMQ is stopped, and events arrive after restart | ☐ |
| 18 | `/internal/*` is not reachable through nginx | ☐ |
| 19 | Containers run as UID 10001, read-only, all capabilities dropped | ☐ |
| 20 | Unit tests pass; `pip-audit` and `npm audit` reviewed | ☐ |
| 21 | Seven images pushed to OCIR with version and git tags; digests recorded | ☐ |
| 22 | ADR notes written (`0007-app-security.md`, order saga and outbox decision) | ☐ |

---

## 18. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| MySQL init scripts did not run | The data volume already existed | `docker compose down -v`, then `up` again (deletes local data) |
| `Access denied for user 'shopsphere_..._svc'` | `.env` password differs from `01_init.sql` | Make the two match, then reset the volume |
| `SSL connection error` | Server TLS disabled or the connection options mismatch | Keep `DB_SSL_REQUIRED=true`; MySQL 8.4 has TLS on by default |
| Service crashes at start: `Field required` | A required environment variable is missing | Compare `environment:` with the settings fields |
| `RuntimeError: JWT_PUBLIC_KEY_PATH is not set` | Secret not mounted | Check `secrets:` and the path `/run/secrets/jwt_public` |
| `Permission denied` reading `/run/secrets/...` | Key file not readable by UID 10001 | `chmod 644` the **dev** keys (never in production) |
| `401 Invalid or expired token` everywhere | Key pair mismatch, or clock skew | Regenerate both keys together; restart services |
| `422` on a valid-looking request | `extra="forbid"` rejects unknown fields | Remove the extra field; read `error.details.fields` |
| `409` on order with plenty of stock | Product id wrong, or stock lower than quantity | `GET /api/products/{id}` and compare |
| Order returns `503` | Product service unreachable or wrong `INTERNAL_TOKEN` | Check `docker compose logs product-service`; make tokens match |
| Internal call returns `403` | Internal tokens differ between services | Use one `INTERNAL_TOKEN` in all services |
| No notifications | Consumer not running or queue unbound | Check the notification logs; check bindings in the RabbitMQ UI |
| Messages stuck in the DLQ | Malformed events or repeated processing failures | Inspect a message in the UI; fix; republish by hand |
| `PRECONDITION_FAILED` declaring a queue | Queue exists with different arguments | Delete the queue in the UI, or `docker compose down -v` |
| Outbox rows never published | RabbitMQ down or `mandatory` returns unroutable | Check broker health and bindings; the publisher retries every 5 seconds |
| `pip install` hash error | Lock file out of date | Recompile (section 13.1) |
| `exec format error` on a node | Image built for the other CPU architecture | Use the multi-arch build (section 16.2) |
| nginx `host not found in upstream` | A service container is not up | Check `docker compose ps`; start order uses `depends_on` |
| Vite dev proxy returns 502 | A service port is not published | Use the override file; check `docker compose ps` |
| Browser blocks scripts or styles | Content-Security-Policy too strict | Adjust `nginx.conf` for the exact origins you need, and no wider |
| Login works but the page refresh logs out | Token held in memory by design | Add a refresh-token cookie later |

---

## 19. Pitfalls and Hardening Checklist

### Pitfalls

1. **Letting services read each other's tables** because "it is one database".
2. **Decrementing stock from two places** (a consumer and a reservation).
3. **Publishing events outside the database transaction.**
4. **A global idempotency key** instead of one scoped to the user.
5. **Trusting `user_id`, price, total or role from a request body.**
6. **Storing JWTs in `localStorage`**, or using a shared HS256 secret everywhere.
7. **bcrypt through old passlib**, or fast hashes such as SHA-256 for passwords.
8. **Exposing `/internal` routes** through the ingress or nginx.
9. **Running containers as root**, or with a named (non-numeric) user.
10. **Floating dependencies** and `latest` tags.
11. **`allow_origins=["*"]`** CORS to "make it work".
12. **Logging request bodies, tokens or email addresses.**
13. **Publishing the RabbitMQ AMQP or management port** to the network.
14. **Embedding secrets in `VITE_*` variables or images.**
15. **No cleanup for abandoned `PENDING` orders**, leaving stock reserved forever.

### Hardening checklist

- [ ] Each service uses only its own schema and DB user; application users have no DDL rights
- [ ] Stock changes only through reserve and release; verified under concurrency
- [ ] Orders: idempotent per user, server-side prices, outbox for events
- [ ] Payments take the amount from the order; card fields impossible by schema
- [ ] RS256 JWT with pinned algorithm; 15-minute lifetime; only the user service signs
- [ ] Internal endpoints protected by token and not routed publicly; NetworkPolicies added in the cluster phase
- [ ] Request validation uses `extra="forbid"`, length and range limits everywhere
- [ ] Error format is consistent, with no stack traces or input values returned
- [ ] Structured JSON logs with request IDs; no secrets or personal data
- [ ] Consumers are idempotent; a dead-letter queue exists and is monitored
- [ ] Hashed dependency locks, `pip-audit` and `npm audit` reviewed on every change
- [ ] Images are multi-stage, numeric non-root, read-only capable, and carry immutable tags
- [ ] nginx sets CSP and security headers; HSTS added at the TLS load balancer
- [ ] Rate limiting on login and write endpoints planned at the ingress
- [ ] Reconciliation job planned for stale `PENDING` orders and outbox purge
- [ ] Refresh-token flow, Vault-backed secrets, and email provider integration planned

---

## 20. Clean Up and Next Steps

Local cleanup when you finish a session:

```bash
cd ~/shopsphere
docker compose down              # keep data volumes
# docker compose down -v         # also deletes the local database and queue data
docker image prune -f
```

Check that:

- `.env` and `.secrets/` are untracked (`git status`).
- You ran `docker logout "$OCIR_HOST"` after pushing.
- Commit with the `v0.1.0` tag: `git tag v0.1.0 && git push --tags` (when you add a remote).

### What the cluster phase will need from this one

| Item | Source |
|---|---|
| Seven images with immutable tags | Section 16 |
| Per-service secrets with `DB_*` keys | Phase 7, section 9 |
| JWT key pair as secrets (private key **only** for the user service) | Section 14.1 pattern, new production keys |
| `internal-auth` secret holding `INTERNAL_TOKEN` | Section 14.2 pattern |
| RabbitMQ in-cluster with a PVC from the `shopsphere-block` StorageClass | Phase 7, section 14 |
| Liveness probe `/health`, readiness probe `/ready` | Section 5.7 |
| `shopsphere/pool=app` node selector, requests and limits, PDBs, HPA | Phase 5 baseline |
| Ingress routing only `/api/*` and `/` | Section 12.9 |
| Applying the V2 migrations to HeatWave through the migrator account | Section 4.8 |

---

## Phase 8 Completion Target

✅ A working **React frontend** with all pages, and **six FastAPI microservices** with health and readiness endpoints, strict validation, hashed passwords, RS256 JWT authentication, atomic stock reservation, per-user idempotent orders, and a payment simulation that cannot accept card data.

✅ **RabbitMQ** carries order events from a transactional outbox to an idempotent notification consumer with a dead-letter queue.

✅ Every component is **containerized** with hashed dependency locks, numeric non-root users and read-only-capable images, verified locally with `docker compose`, smoke tests, a concurrency test, an outage test, and pytest.

✅ Seven versioned, multi-architecture images are pushed to the immutable OCIR repositories.

*End of Phase 8 (Manual). Next: **[Phase 9](./Phase-9.md)** – Deploy ShopSphere to OKE & OCI Native Ingress.*
