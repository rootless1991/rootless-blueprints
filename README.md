# Rootless Blueprints

Production-hardened Docker Compose blueprints (`before/` vs `after/`) from the **Rootless** YouTube channel. Every folder contains runnable Compose manifests and verification commands.

## Long-Form Episodes (`episodes/`)

| Episode | Topic | Folder |
| --- | --- | --- |
| **EP 01** | I Audited My 20 Docker Containers—And Found 5 Critical Security Holes | [`episodes/01-docker-compose-security-audit`](./episodes/01-docker-compose-security-audit) |
| **EP 02** | Why Your Docker Compose Database Shouldn't Have Internet Access | [`episodes/02-database-internet-isolation`](./episodes/02-database-internet-isolation) |
| **EP 03** | Stop Using Ollama? Docker Model Runner Changes Local AI Forever | [`episodes/03-docker-model-runner-local-ai`](./episodes/03-docker-model-runner-local-ai) |
| **EP 04** | I Ditched Portainer After 4 Years—Here's What Replaced It | [`episodes/04-gitops-compose-vs-portainer`](./episodes/04-gitops-compose-vs-portainer) |

## YouTube Shorts (`shorts/`)

| Short | Topic | Folder |
| --- | --- | --- |
| **Short #1** | Stop Putting Passwords in `.env` (Your Secrets Are Exposed) | [`shorts/01-stop-putting-passwords-in-env`](./shorts/01-stop-putting-passwords-in-env) |
| **Short #2** | One Runaway Container Can Crash Your Entire Server (3-Line Fix) | [`shorts/02-container-resource-limits`](./shorts/02-container-resource-limits) |
| **Short #3** | Can Your Postgres Container Reach the Internet? Check This Now | [`shorts/03-postgres-internet-egress`](./shorts/03-postgres-internet-egress) |
| **Short #4** | Where Did 40GB of Your SSD Go? (Docker Cleanup Forensics) | [`shorts/04-docker-disk-cleanup-forensics`](./shorts/04-docker-disk-cleanup-forensics) |
| **Short #5** | Run Local LLMs Without Ollama Using Native Docker Commands | [`shorts/05-local-llms-without-ollama`](./shorts/05-local-llms-without-ollama) |
| **Short #6** | Why `:latest` Tags Will Eventually Break Your Stack at 2 AM | [`shorts/06-stop-using-latest-tags`](./shorts/06-stop-using-latest-tags) |
| **Short #7** | The #1 Problem With GUI Docker Managers (And the GitOps Fix) | [`shorts/07-gui-docker-managers-gitops-fix`](./shorts/07-gui-docker-managers-gitops-fix) |
| **Short #8** | Why Docker Says "Healthy" While Your App Is Completely Down | [`shorts/08-docker-healthy-lying-healthchecks`](./shorts/08-docker-healthy-lying-healthchecks) |

## Latest Addition: Short #4 — Docker Disk Cleanup Forensics

Audit hidden disk bloat, prune dead BuildKit layers, and cap container `json-file` logs permanently:

```bash
cd shorts/04-docker-disk-cleanup-forensics
docker system df -v
docker builder prune -af
docker compose -f after/compose.yaml up -d
docker inspect --format '{{json .HostConfig.LogConfig}}' $(docker compose -f after/compose.yaml ps -q api)
docker compose -f after/compose.yaml down
```

## Secret Files Policy

Never commit real secrets. Any blueprint using Docker Compose `secrets:` tracks `*.example.txt` templates only, while local `**/secrets/*.txt` files are excluded via `.gitignore`.
