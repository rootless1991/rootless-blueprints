# Rootless Blueprints

Production-hardened, side-by-side **Before vs. After** Docker Compose & container security blueprints from the **Rootless** YouTube channel.

## Episodes (Long-Form)

| Episode | Topic | Blueprint |
| --- | --- | --- |
| **EP 01** | I Audited 20 Production Docker Setups (5 Fatal Security Flaws) | [`episodes/01-docker-compose-security-audit`](./episodes/01-docker-compose-security-audit) |
| **EP 02** | Why Your Docker Compose Database Shouldn't Have Internet Access | [`episodes/02-database-internet-isolation`](./episodes/02-database-internet-isolation) |

## Shorts (45-Second Fixes)

| Short | Topic | Blueprint |
| --- | --- | --- |
| **Short #1** | Stop Putting Passwords in `.env` (Your Secrets Are Exposed) | [`shorts/01-stop-putting-passwords-in-env`](./shorts/01-stop-putting-passwords-in-env) |
| **Short #2** | One Runaway Container Can Crash Your Entire Server (3-Line Fix) | [`shorts/02-container-resource-limits`](./shorts/02-container-resource-limits) |
| **Short #3** | Can Your Postgres Container Reach the Internet? Check This Now | [`shorts/03-postgres-internet-egress`](./shorts/03-postgres-internet-egress) |

## Local Usage

1. `cd` into the episode or short directory you want to test:

```bash
cd episodes/02-database-internet-isolation
```

2. If the blueprint uses Docker secrets, copy the example secret file first:

```bash
cp after/secrets/db_password.example.txt after/secrets/db_password.txt
```

3. Start both `before` and `after` stacks:

```bash
docker compose -f before/compose.yaml up -d --remove-orphans
docker compose -f after/compose.yaml up -d --remove-orphans
```

4. Tear down both stacks before switching to another blueprint:

```bash
docker compose -f before/compose.yaml down -v --remove-orphans
docker compose -f after/compose.yaml down -v --remove-orphans
```

## License

MIT — use these hardened blueprints freely in your own homelab or production infrastructure.
