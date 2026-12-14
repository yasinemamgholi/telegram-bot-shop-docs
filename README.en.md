<div align="center">

# 🛍️ Telegram Store

### A complete online store that runs **entirely inside Telegram**

Python 3.13 · Aiogram 3 · PostgreSQL 17 · Redis 7 · SQLAlchemy 2 (async)

🌐 [نسخهٔ فارسی](README.md)

</div>

---

> [!NOTE]
> ### 🤖 Live test bot
> **Bot address:** [t.me/BotStoreTestbot](https://t.me/BotStoreTestbot)
>
> ⚠️ **This bot does not run on a virtual private server (VPS).** No VPS has been rented for it yet, so it may not always be reachable.
>
> 💬 To **arrange a purchase, have the bot run on a server, or request a test**, message [t.me/Thepysin](https://t.me/Thepysin).

> [!TIP]
> ### 🎬 Introduction video
> 🔗 **YouTube link:**
> - [Part 1](https://youtu.be/qR9b6bfAu98)
> - [Part 2](https://www.youtube.com/watch?v=gs73j132HPI)

---

## 📑 Contents

1. [✨ About the project](#-about-the-project)
2. [🎯 Features](#-features)
3. [🏗️ Architecture](#️-architecture)
4. [🧰 Technology stack](#-technology-stack)
5. [🔐 Security and database hardening](#-security-and-database-hardening)
6. [📂 Project layout](#-project-layout)
7. [🚀 Local setup](#-local-setup)
8. [🧪 Tests](#-tests)
9. [🗺️ Phase status](#️-phase-status)
10. [🤝 Contact and collaboration](#-contact-and-collaboration)

---

## ✨ About the project

This is a **complete online store** that does everything inside **Telegram**, with no separate website or app:

- **Customers** browse products, build a cart, place orders and send a payment receipt.
- **Admins** manage products, orders, discount codes, broadcasts and sales reports from a panel inside the bot.
- **The owner** controls payment cards, shipping methods and admin permissions.

> [!IMPORTANT]
> **Project constraints (non-negotiable):**
> - ❌ No Telegram Mini App or Web App.
> - ❌ No payments through **Telegram Payments**.
> - ❌ No web-based admin panel.
> - ✅ Payment is **card-to-card**; an admin reviews and approves the receipt.
> - ✅ The user interface is built only from `ReplyKeyboardMarkup` and `InlineKeyboardMarkup`.

---

## 🎯 Features

<table>
<tr>
<td width="50%" valign="top">

### 👤 Customer side
- 🗂️ Category browsing (up to 3 levels)
- 🔎 Search by product name and SKU
- ⭐ Featured and 🔥 bestseller lists
- 🖼️ Native photo slideshow per product
- 🎨 Variant selection (colour, size, ...)
- 🛒 Persistent cart with quantity limits
- 📍 Delivery address and shipping method
- 🎟️ Discount codes (percent or fixed)
- 🧾 Card-to-card payment and receipt upload
- 📦 Order tracking and cancellation (where allowed)
- 👤 Account summary with purchase count and total

</td>
<td width="50%" valign="top">

### 🛠️ Admin side
- 📋 Create, edit and archive products
- 💰 Price changes with two-step confirmation
- 📦 Stock, low-stock threshold and low-stock list
- 🧾 Receipt review, approve/reject, status changes
- 🎟️ Discount code management
- 📣 Broadcasts (text or photo) with live progress
- 📊 Dashboard and sales reports
- 📥 Excel import and export with preview
- 🛡️ Admins and roles with fine-grained permissions
- 🧾 Audit log (read-only)
- ⚙️ Store settings and closed mode

</td>
</tr>
</table>

---

## 🏗️ Architecture

### Layers

```
┌──────────────────────────────────────────────────────────────┐
│                        Telegram Bot API                       │
│                     (Long Polling, Aiogram 3)                 │
└───────────────────────────────┬──────────────────────────────┘
                                │
┌───────────────────────────────▼──────────────────────────────┐
│  Middlewares  (in order)                                      │
│  ① database session and transaction per update                │
│  ② store settings loaded from the database (applied at once)  │
│  ③ user registration and rejection of banned users            │
│  ④ admin permissions read from the database (no cache)        │
└───────────────────────────────┬──────────────────────────────┘
                                │
┌───────────────────────────────▼──────────────────────────────┐
│  Handlers      ─ receive input, call a service, show result   │
│  (no SQL, no money calculations)                              │
└──────┬────────────────────────────────────────────┬──────────┘
       │                                            │
┌──────▼───────────────────┐          ┌─────────────▼──────────┐
│  Views                   │          │  Services               │
│  (text and keyboards,    │          │  business rules and     │
│   no queries, no writes) │          │  transaction boundaries │
└──────────────────────────┘          └─────────────┬──────────┘
                                                    │
                  ┌─────────────────────────────────┼──────────────────┐
                  │                                 │                  │
        ┌─────────▼──────────┐           ┌──────────▼────────┐  ┌──────▼───────┐
        │  PostgreSQL 17     │           │  Redis 7          │  │ Background   │
        │  business data     │           │  FSM and rate     │  │ Workers      │
        │  + audit triggers  │           │  control only     │  │ expiry, sends│
        └────────────────────┘           └───────────────────┘  └──────────────┘
```

### Design principles

| Principle | Description |
|---|---|
| 🧱 **Clean layering** | A handler only receives input; a service enforces the rules; a view only builds text. |
| 🔁 **One transaction per action** | Each update gets one database session and one transaction. A change and its audit row are committed together or rolled back together. |
| 💾 **Redis only for conversation state** | Business data (cart, orders, payments, stock) always lives in PostgreSQL. |
| 💵 **Money as integers only** | Toman is stored as `BigInteger`; no `float` is used anywhere in money calculations. |
| 🕒 **UTC storage, Tehran reporting** | Timestamps are `timestamptz`; report day boundaries are computed in `Asia/Tehran`. |
| 🔒 **Controlled concurrency** | `SELECT … FOR UPDATE` for stock and orders, `SKIP LOCKED` for queues, and PostgreSQL advisory locks for one-at-a-time jobs. |
| 🧾 **Tamper-resistant audit trail** | The `audit_logs` table is protected by triggers against updates and deletes; the application role can only read and insert. |
| 🎚️ **Server-side authorization** | Hiding buttons is not enough; every service checks permissions again. |

### Background workers

| Worker | Job | Coordination |
|---|---|---|
| ⏱️ **Expiry worker** | Cancels expired unpaid orders and releases their stock | Advisory lock + `SKIP LOCKED` |
| 📣 **Broadcast worker** | Sends broadcasts gradually and tracks each recipient's status | Advisory lock, one worker at a time |

Both workers run as `asyncio.Task`s inside the bot process, and their queues live in PostgreSQL, so Celery is not needed.

### Order flow

```
 Cart ──► Checkout quote ──► Create order (single transaction)
                                        │
                     ┌──────────────────┼──────────────────┐
                     ▼                  ▼                  ▼
              reserve stock      show card details    payment window starts
                                        │
                                        ▼
                          customer sends the receipt
                                        │
                                        ▼
                     admin reviews ──► ✅ approve  /  ❌ reject
                                        │
                                        ▼
                 processing ──► shipped (+ tracking code) ──► delivered
```

**Cancellation rule:** before the receipt is sent, the customer can cancel. After that, only an admin can cancel, and if the order was paid the refund is manual.

---

## 🧰 Technology stack

| Area | Technology | Role |
|---|---|---|
| **Language** | Python 3.13 | Main language |
| **Bot framework** | Aiogram 3.34 | Routers, middlewares, FSM, callback data |
| **Database** | PostgreSQL 17 | Data, constraints, locks, audit triggers |
| **ORM** | SQLAlchemy 2.1 (async) + asyncpg | Model mapping and async driver |
| **Migrations** | Alembic | Versioned schema (13 revisions) |
| **Conversation state** | Redis 7 | FSM and short-lived state, no business data |
| **Settings** | pydantic-settings | Reads and validates `.env` |
| **Excel** | openpyxl + defusedxml | Safe reading and writing of `.xlsx` files |
| **Tests** | pytest + pytest-asyncio | Automated tests on real PostgreSQL |
| **Dev infrastructure** | Docker Compose | Runs PostgreSQL and Redis |

---

## 🔐 Security and database hardening

<details>
<summary><b>🛡️ Database roles</b> — click to expand</summary>

| Role | Privileges | Used by |
|---|---|---|
| `shop_owner` | Owns all objects | Migrations and `dbctl release` only |
| `shop_app` | No ownership, no role membership, no `CREATE` | **The bot itself** |

- On **`audit_logs`**, `shop_app` has only `SELECT` and `INSERT`. `UPDATE`, `DELETE` and `TRUNCATE` are rejected with error `42501`.
- Tables are classified in `table_policy.py`. A new table gets no privileges for the application role until it is classified.
- In production, the bot checks its effective privileges **before starting**, and refuses to start if the role is not hardened.
- Passwords are hashed on the client as SCRAM-SHA-256; plaintext never reaches the server.

</details>

<details>
<summary><b>🔑 Secrets and configuration</b></summary>

- The bot token and the owner ID live only in `.env.local`, which is not tracked by git.
- `.env.example` contains only non-secret settings, and a test prevents tokens or passwords from being added to it.
- `APP_ENV` defaults to **production** (fail-closed). In production, if the database or Redis address is not set explicitly, the application does not start.

</details>

<details>
<summary><b>🧯 Input safety</b></summary>

- Inline button data is short and structured (under 64 bytes). The server validates every value and does not trust the button.
- Free-text input (names, addresses, descriptions) is cleaned and **HTML-escaped** before it is displayed.
- Excel uploads are limited in size and in zip member count, and **cells containing formulas are rejected**.
- Card numbers, tokens and passwords appear in the audit log and in exports only as their last 4 characters.

</details>

---

## 📂 Project layout

```
shop/
├── app/
│   ├── main.py              ← bot entry point
│   ├── core/                ← settings, permissions, business errors
│   ├── bot/
│   │   ├── dispatcher.py    ← middleware and router registration
│   │   ├── middlewares/     ← database session, user, admin, store settings
│   │   ├── handlers/        ← incoming updates (customer and admin/)
│   │   ├── views/           ← text and keyboards (no queries)
│   │   ├── keyboards/       ← main menu
│   │   └── states/          ← multi-step conversation states
│   ├── services/            ← business rules and transactions
│   │   └── admin/           ← catalog, Excel import, validation
│   ├── db/
│   │   ├── models/          ← SQLAlchemy models
│   │   ├── hardening.py     ← roles and privilege verification
│   │   └── table_policy.py  ← table classification
│   └── utils/               ← formatting, messages, Excel
├── migrations/              ← 13 Alembic revisions
├── scripts/                 ← dbctl, sample data, live smoke test
├── tests/                   ← tests (on real PostgreSQL)
├── docker-compose.yml       ← PostgreSQL and Redis
└── requirements*.txt        ← dependencies
```

---

## 🚀 Local setup

### Prerequisites
- Python **3.13**
- Docker and Docker Compose
- A bot token from [@BotFather](https://t.me/BotFather) and your numeric Telegram ID

### 1. Start the services

```bash
docker compose up -d
```

PostgreSQL runs on port `5435` and Redis on `6379`.

### 2. Install the dependencies

```bash
python -m venv .shopvenv
.shopvenv\Scripts\activate          # Windows
pip install -r requirements-dev.txt
```

### 3. Create `.env.local`

> ⚠️ This file is **secret** and must never be committed to git.

```env
TOKEN=your-bot-token-from-BotFather
OWNER=your-numeric-telegram-id
APP_ENV=development
```

### 4. Migrate the database to the latest revision

```bash
alembic upgrade head
```

### 5. Run the bot

```bash
python -m app.main
```

Then send `/start` in Telegram. To open the admin panel with the owner account, send `/admin`.

### 🏭 Production

In production, **never** run the bot with a superuser or owner account:

1. Create the roles: `python -m scripts.dbctl roles`
2. Set the role passwords: `python -m scripts.dbctl set-password --role shop_app`
3. Run the migration and hardening with the owner role: `python -m scripts.dbctl release`
4. Run the bot with `APP_ENV=production` and a `DATABASE_URL` for `shop_app`.

---

## 🧪 Tests

```bash
pytest                            # all tests
pytest tests/test_profile.py -v   # one file
```

- Tests run against a separate database named `shop_test`; the `shop` database is never touched.
- Bot tests run against a simulated Telegram transport and exercise the full handler path on real PostgreSQL.
- Database hardening tests use a temporary database and roles, which are removed at the end.

> ✅ Latest full run: **493 tests passed.**

---

## 🗺️ Phase status

| Phase | Topic | Status |
|:---:|---|---|
| 0 | Repository setup, dependencies, docker-compose | ✅ Done |
| 1 | Infrastructure, `/start`, user registration | ✅ Done |
| 2 | RBAC and admin core | ✅ Done |
| 3 | Catalog, search, photos | ✅ Done |
| 4 | Product management, stock, prices | ✅ Done |
| 5 | Persistent cart | ✅ Done |
| 6 | Checkout, address, shipping method | ✅ Done |
| 7 | Transactional orders, manual payment, receipts | ✅ Done |
| 8 | Order management and expiry worker | ✅ Done |
| 9 | Admin and role management panel | ✅ Done |
| 10 | Discount codes | ✅ Done |
| 11 | Broadcasts | ✅ Done |
| 12 | Dashboard and Excel reports | ✅ Done |
| 13 | Excel import and export | ✅ Done |
| 14 | Audit log and store settings | ✅ Done (17 dedicated tests) |
| 15 | Database hardening for production | ✅ Implemented (28 tests) |

> 📝 Some phases have had a live Telegram test; for the others, a final manual test is still pending. The bot has not yet been tested on a real production server.

---

## 🤝 Contact and collaboration

<div align="center">

| | |
|:---:|:---:|
| 🤖 **Test bot** | [t.me/BotStoreTestbot](https://t.me/BotStoreTestbot) |
| 💬 **Purchase, running the bot on a server, and test requests** | [t.me/Thepysin](https://t.me/Thepysin) |

</div>

> [!WARNING]
> The test bot **has no VPS** and runs on a development machine. For an always-online bot, arrange it with [t.me/Thepysin](https://t.me/Thepysin).

---

<div align="center">

**Built with ❤️ and Python**

</div>
