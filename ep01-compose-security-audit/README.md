# EP 01: 5 Docker Compose Security Fixes

Run all commands below from inside the `ep01-compose-security-audit/` directory.

## 1. Demo the Vulnerable Stack (`before/`)

Start the insecure stack:

```bash
docker compose -f before/compose.yaml up -d
curl -s http://localhost:8080
```

1. **Prove container runs as `root` and writes root-owned files to the host:**
   ```bash
   docker compose -f before/compose.yaml exec web id
   docker compose -f before/compose.yaml exec web touch /usr/share/nginx/html/pwned.txt
   ls -la before/html/
   ```

2. **Expose plain-text secrets via `docker inspect`:**
   ```bash
   docker inspect $(docker compose -f before/compose.yaml ps -q web) --format '{{json .Config.Env}}'
   ```

3. **Prove the database can reach the public internet:**
   ```bash
   docker compose -f before/compose.yaml exec db ping -c 2 1.1.1.1
   ```

4. **Check unrestricted memory and PIDs:**
   ```bash
   docker stats --no-stream
   ```

Clean up the `before/` stack when finished (optional — `after/` runs on port `8081` so both stacks can run side by side):

```bash
rm -f before/html/pwned.txt
docker compose -f before/compose.yaml down -v
```

## 2. Verify the Hardened Stack (`after/`)

Create the local secret file and launch the hardened stack:

```bash
cp after/secrets/db_password.example.txt after/secrets/db_password.txt
docker compose -f after/compose.yaml up -d
curl -s http://localhost:8081
```

1. **Confirm non-root execution (UID 101 / UID 70):**
   ```bash
   docker compose -f after/compose.yaml exec web id
   docker compose -f after/compose.yaml exec db id
   ```

2. **Confirm read-only root filesystem and `:ro` mount block tampering:**
   ```bash
   docker compose -f after/compose.yaml exec web touch /usr/share/nginx/html/pwned.txt
   # Fails: Read-only file system
   ```

3. **Confirm no plain-text password in `docker inspect`:**
   ```bash
   docker inspect $(docker compose -f after/compose.yaml ps -q db) --format '{{json .Config.Env}}'
   ```

4. **Confirm internal backend network blocks outbound internet from `db`:**
   ```bash
   docker compose -f after/compose.yaml exec db ping -c 2 1.1.1.1
   # Fails: Network is unreachable
   ```

5. **Confirm memory and PID limits are enforced:**
   ```bash
   docker stats --no-stream
   ```

Clean up when finished:

```bash
docker compose -f after/compose.yaml down -v
```
