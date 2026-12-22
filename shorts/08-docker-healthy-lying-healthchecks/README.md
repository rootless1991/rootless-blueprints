# Short #8: Why Docker Says "Healthy" While Your App Is Completely Down

Replace plain `depends_on` with `condition: service_healthy` backed by a real `pg_isready` healthcheck.
