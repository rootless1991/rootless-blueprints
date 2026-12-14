# EP 01: I Audited 20 Production Docker Setups (5 Fatal Security Flaws)

Side-by-side **Before vs. After** Docker Compose blueprint fixing the 5 most common production container security flaws: root UID execution, dropped Linux capabilities (`cap_drop: [ALL]`), read-only root filesystems, Docker secrets instead of `.env` passwords, and internal database network isolation.

## Quickstart

```bash
cd episodes/01-docker-compose-security-audit
cp after/secrets/db_password.example.txt after/secrets/db_password.txt
docker compose -f before/compose.yaml up -d --remove-orphans
docker compose -f after/compose.yaml up -d --remove-orphans
```

## Verification Commands

Check container UID (root vs non-root):

```bash
docker compose -f before/compose.yaml exec web id
docker compose -f after/compose.yaml exec web id
```

Inspect exposed plaintext password in `before` vs secret file mount in `after`:

```bash
docker inspect $(docker compose -f before/compose.yaml ps -q db) --format '{{json .Config.Env}}'
docker inspect $(docker compose -f after/compose.yaml ps -q db) --format '{{json .Config.Env}}'
```

Verify outbound internet access from the database (`before` succeeds, `after` is blocked):

```bash
docker compose -f before/compose.yaml exec db ping -c 2 1.1.1.1
docker compose -f after/compose.yaml exec db ping -c 2 1.1.1.1
```

## Teardown

```bash
docker compose -f before/compose.yaml down -v --remove-orphans
docker compose -f after/compose.yaml down -v --remove-orphans
```
