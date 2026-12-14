# Production database hardening (Phase 15)

Code: `app/db/hardening.py`, `app/db/table_policy.py`, `scripts/dbctl.py`, startup guard in `app/main.py`,
`APP_ENV` in `app/core/settings.py`. Tests: `tests/test_db_hardening.py` (real PostgreSQL 17, throwaway database and roles).

## Why
`audit_logs` is append-only through triggers, but a role that owns the table can disable them. In production the bot
therefore runs as a role that owns nothing and has only the privileges below. A compromised bot can still add rows
(they are not authenticated, only immutable), but it cannot rewrite or delete history: UPDATE, DELETE and TRUNCATE are
refused with SQLSTATE 42501 before the trigger is even reached.

## Roles (names are parameters; defaults shown)
| | `shop_owner` | `shop_app` |
|---|---|---|
| Used by | `alembic upgrade`, `dbctl grants`. Never by the bot. | The bot (`DATABASE_URL`) |
| Cluster flags | LOGIN only (no superuser, createdb, createrole, replication, bypassrls), NOINHERIT | same |
| Memberships | none | **none** (not of `shop_owner`, not of `pg_write_all_data` etc.) |
| Database / schema `public` | owner | CONNECT / USAGE only (no CREATE, no TEMP) |
| Tables in `MUTABLE` | owner | SELECT, INSERT, UPDATE, DELETE |
| Tables in `APPEND_ONLY` (`audit_logs`, `order_events`) | owner | **SELECT, INSERT** |
| `alembic_version` (`INTERNAL`) | owner | none |
| Sequences | owner | USAGE |
| Functions, triggers | owner | no management rights; `SET session_replication_role` not allowed |

Table classification lives in `app/db/table_policy.py`. Default privileges are deliberately **not used**: a table added
by a migration is invisible to `shop_app` until it is classified and grants are re-applied, so a new append-only table
can never silently receive UPDATE/DELETE. `test_every_model_table_is_classified` fails in development until you decide.

## Configuration
| Variable | Development | Production |
|---|---|---|
| `APP_ENV` | `development` (put it in `.env.local`) | unset or `production` (the default) |
| `DATABASE_URL` | `shop:shop@localhost:5435/shop` as before | `shop_app` credentials, set explicitly |
| `MIGRATION_DATABASE_URL` | unset (Alembic uses `DATABASE_URL`) | `shop_owner` credentials, **only** in the shell/CI step that migrates |
| `ADMIN_DATABASE_URL` | – | superuser, only for the one-time setup commands |

In production the bot refuses to start if `DATABASE_URL`/`REDIS_URL` are not set explicitly, if `MIGRATION_DATABASE_URL`
is present in its environment, or if the startup preflight finds the role over-privileged.
Do not put these URLs in `.env.example` (`tests/test_env_files.py` forbids it).

## Fresh database (path A)
Credentials come from the environment, never from arguments. Passwords are hashed client side (SCRAM-SHA-256), so the
server and its logs never see them.
```
export ADMIN_DATABASE_URL=postgresql+asyncpg://<superuser>:...@host/postgres
python -m scripts.dbctl roles                                  # idempotent, no passwords in it
python -m scripts.dbctl set-password --role shop_owner         # prompts (hidden)
python -m scripts.dbctl set-password --role shop_app           # CI: --password-env VAR (min 12 chars)
psql ... -c 'CREATE DATABASE shop OWNER shop_owner'
export MIGRATION_DATABASE_URL=postgresql+asyncpg://shop_owner:...@host/shop
export DATABASE_URL=postgresql+asyncpg://shop_app:...@host/shop
python -m scripts.dbctl release                                # alembic upgrade + grants + verify
```

## Existing database (path B)
`ALTER DATABASE ... OWNER` does not move the objects inside. Take a `pg_dump` first, then:
```
python -m scripts.dbctl roles && python -m scripts.dbctl set-password ... (both roles)
export ADMIN_DATABASE_URL=...@host/shop                         # superuser, connected to the target database
python -m scripts.dbctl transfer-ownership                     # database, schema, tables, standalone sequences, functions, types
python -m scripts.dbctl release
```
Sequences owned by a column follow their table, so only standalone ones (`order_number_seq`) are moved explicitly.
Re-running transfers nothing. Objects owned by extensions are skipped.

## Every release (mandatory)
`python -m scripts.dbctl release` = `alembic upgrade head` (owner) -> grants from the policy -> `verify` as `shop_app`.
It exits non-zero on any failure; do not start or restart the bot after a failed release. As a technical backstop the
bot's own preflight (catalog checks of the effective privileges) stops it from starting on a role that was never granted
or verified. Inspect before applying with `python -m scripts.dbctl grants --dry-run`.

`verify` checks effective access, not just direct grants: PUBLIC, role membership (recursive), column-level UPDATE,
ownership of any object, extra grantees, views and `SECURITY DEFINER` functions (indirect write paths), sequence
rights, trigger presence and enablement, and then proves it by behaviour (INSERT works; UPDATE, DELETE, TRUNCATE,
`DISABLE TRIGGER`, `DROP`, `SET ROLE owner`, `SET session_replication_role` are all refused with 42501).

## Rollback
- `permission denied` after a release: re-run `python -m scripts.dbctl release` (idempotent) and read `verify`.
- Emergency: point `DATABASE_URL` at the previous role, fix the cause, switch back, and rotate that password afterwards.
- Remove the scheme: `DROP OWNED BY shop_app; DROP ROLE shop_app;` and revert the URL. Schema and data are untouched.
- A failed migration rolls back (PostgreSQL transactional DDL); `alembic downgrade` runs as the owner.

## Limits (be honest about them)
- Anyone holding the owner or superuser credentials can still change history. Keep them out of the bot's environment.
- INSERT is allowed, so a compromised bot can add fake audit rows. Rows are immutable, not authenticated.
- `shop_app` still has full write access to business data (orders, payments, ...). Backups and monitoring are not
  part of this phase.
- New append-only tables: put them in `APPEND_ONLY` in `table_policy.py` (and give them a trigger if you want the second layer).
