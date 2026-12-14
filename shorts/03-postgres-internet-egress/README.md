# Short #3: Can Your Postgres Container Reach the Internet? Check This Now

By default, containers on Docker's standard bridge network have full outbound internet access. Placing `db` on an `internal: true` bridge blocks outbound egress at the network layer.

## Verification

```bash
cd shorts/03-postgres-internet-egress
docker compose -f before/compose.yaml up -d --remove-orphans
docker compose -f after/compose.yaml up -d --remove-orphans
docker compose -f before/compose.yaml exec db ping -c 2 1.1.1.1
docker compose -f after/compose.yaml exec db ping -c 2 1.1.1.1
```

## Teardown

```bash
docker compose -f before/compose.yaml down -v --remove-orphans
docker compose -f after/compose.yaml down -v --remove-orphans
```
