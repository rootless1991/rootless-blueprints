# EP 01: 5 Docker Compose Security Fixes

## Quick Demo Commands Used in the Video

1. **Prove root ownership on the host:**
   `docker compose exec db touch /var/lib/postgresql/data/testfile && ls -la`
2. **Expose plain-text secrets via `docker inspect`:**
   `docker inspect <container_name> --format '{{json .Config.Env}}'`
3. **Prove the database can reach the public internet:**
   `docker compose exec db ping -c 2 1.1.1.1`
4. **Verify network isolation in the `after/` stack:**
   `cp after/secrets/db_password.example.txt after/secrets/db_password.txt`
   `docker compose -f after/compose.yaml up -d`
   `docker compose -f after/compose.yaml exec db ping -c 2 1.1.1.1` *(Fails: Network is unreachable)*