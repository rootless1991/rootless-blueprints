# EP 02: Why Your Docker Compose Database Shouldn't Have Internet Access

Side-by-side **Before vs. After** blueprint isolating PostgreSQL on an `internal: true` Docker bridge network with Docker secrets, `cap_drop: [ALL]`, and non-root execution.

## Quickstart

```bash
cd episodes/02-database-internet-isolation
cp after/secrets/db_password.example.txt after/secrets/db_password.txt
docker compose -f before/compose.yaml up -d --remove-orphans
docker compose -f after/compose.yaml up -d --remove-orphans
```

## Verification

```bash
docker compose -f before/compose.yaml exec db ping -c 2 8.8.8.8
docker compose -f after/compose.yaml exec db ping -c 2 8.8.8.8
```

## Teardown

```bash
docker compose -f before/compose.yaml down -v --remove-orphans
docker compose -f after/compose.yaml down -v --remove-orphans
```
