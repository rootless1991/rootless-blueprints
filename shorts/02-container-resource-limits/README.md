# Rootless Blueprints

Production-hardened, side-by-side **Before vs. After** Docker Compose & container security blueprints from the **Rootless** YouTube channel.

## Episodes (Long-Form)

| Episode | Topic | Blueprint |
| --- | --- | --- |
| **EP 01** | I Audited 20 Production Docker Setups (5 Fatal Security Flaws) | [`episodes/01-docker-compose-security-audit`](./episodes/01-docker-compose-security-audit) |

## Shorts (45-Second Fixes)

| Short | Topic | Blueprint |
| --- | --- | --- |
| **Short #1** | Stop Putting Passwords in `.env` (Your Secrets Are Exposed) | [`shorts/01-stop-putting-passwords-in-env`](./shorts/01-stop-putting-passwords-in-env) |
| **Short #2** | One Runaway Container Can Crash Your Entire Server (3-Line Fix) | [`shorts/02-container-resource-limits`](./shorts/02-container-resource-limits) |

## Quick Usage

Every episode and short directory contains runnable `before/compose.yaml` and `after/compose.yaml` stacks so you can reproduce each vulnerability and verify the fix locally:

```bash
docker compose -f before/compose.yaml up -d --remove-orphans
docker compose -f after/compose.yaml up -d --remove-orphans
```

Always tear down demo stacks when switching between blueprints:

```bash
docker compose -f before/compose.yaml down -v --remove-orphans
docker compose -f after/compose.yaml down -v --remove-orphans
```
