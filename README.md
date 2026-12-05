# Rootless Blueprints: Docker Security

This repository contains the hardened Docker Compose configurations discussed in our security audit.

## Vulnerabilities vs Fixes

| Flaw | Hardened Fix |
| :--- | :--- |
| Running as Root | Use Unprivileged User (101:101) |
| Env Secret Leak | Use Docker Secrets Mounts |
| Kernel Caps | `cap_drop: ALL` |
| Mutable FS | `read_only: true` + `tmpfs` |
| No Limits | `mem_limit` + `pids_limit` |

## Quickstart

1. Run vulnerable setup: `docker compose -f before/compose.yaml up -d`
2. Run hardened setup: `docker compose -f after/compose.yaml up -d`
