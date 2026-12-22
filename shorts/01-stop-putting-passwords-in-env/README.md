# Short #1: Stop Putting Passwords in .env (Your Secrets Are Exposed)

Move database passwords out of `environment:` (visible in `docker inspect`) and into `/run/secrets/db_pw` with `POSTGRES_PASSWORD_FILE`.
