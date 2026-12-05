# Rootless Blueprints

Production-hardened Docker, Linux, and DevOps configurations from the **Rootless** YouTube channel. Every blueprint includes a `before/` (vulnerable default) and `after/` (hardened production) stack you can verify locally.

## Episodes (Long-Form)

| Episode | Topic | Blueprint |
| :--- | :--- | :--- |
| **EP 01** | 5 Docker Compose Security Flaws & Production Fixes | [`ep01-compose-security-audit/`](./ep01-compose-security-audit/) |

## YouTube Shorts

| Short | Topic | Blueprint |
| :--- | :--- | :--- |
| **Short #1** | Stop Putting Passwords in `.env` (Use `/run/secrets`) | [`shorts/01-env-secrets/`](./shorts/01-env-secrets/) · Full stack in [EP 01](./ep01-compose-security-audit/) |

## Quickstart (EP 01)

```bash
cd ep01-compose-security-audit
cp after/secrets/db_password.example.txt after/secrets/db_password.txt
docker compose -f before/compose.yaml up -d
docker compose -f after/compose.yaml up -d
```
