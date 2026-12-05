# Short #1: Stop Putting Passwords in `.env`

Companion blueprint for the 45-second Short demonstrating why plaintext `environment:` secrets leak through `docker inspect`, and how to mount secrets cleanly at `/run/secrets/db_password`. For the full 5-fix stack, see [`ep01-compose-security-audit/`](../../ep01-compose-security-audit/).

## 1. Prove the Leak (`before/`)

```bash
cd shorts/01-env-secrets
docker compose -f before/compose.yaml up -d
docker inspect $(docker compose -f before/compose.yaml ps -q db) --format '{{.Config.Env}}'
```

## 2. Verify the Hardened Fix (`after/`)

```bash
cp after/secrets/db_password.example.txt after/secrets/db_password.txt
docker compose -f after/compose.yaml up -d
docker inspect $(docker compose -f after/compose.yaml ps -q db) --format '{{.Config.Env}}'
docker compose -f after/compose.yaml exec db ls -la /run/secrets/db_password
```

## 3. Clean Up

```bash
docker compose -f before/compose.yaml down -v
docker compose -f after/compose.yaml down -v
```
