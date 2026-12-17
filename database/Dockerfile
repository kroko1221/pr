FROM python:3.12-slim

RUN apt-get update \
    && apt-get install -y --no-install-recommends postgresql \
    && rm -rf /var/lib/apt/lists/*

ENV POSTGRES_DB=studentclass \
    POSTGRES_USER=postgres \
    POSTGRES_PASSWORD=postgres

EXPOSE 5432

CMD ["sh", "-ec", "PGBIN=$(ls -d /usr/lib/postgresql/*/bin | head -n1); PGDATA=/var/lib/postgresql/data; if [ ! -s \"$PGDATA/PG_VERSION\" ]; then mkdir -p \"$PGDATA\" && chown -R postgres:postgres \"$PGDATA\" && su - postgres -c \"$PGBIN/initdb -D $PGDATA\"; echo \"listen_addresses = '*'\" >> \"$PGDATA/postgresql.conf\"; echo \"host all all 0.0.0.0/0 scram-sha-256\" >> \"$PGDATA/pg_hba.conf\"; su - postgres -c \"$PGBIN/pg_ctl -D $PGDATA -w start\"; su - postgres -c \"psql -c \\\"ALTER USER $POSTGRES_USER WITH PASSWORD '$POSTGRES_PASSWORD';\\\"\"; su - postgres -c \"psql -c \\\"CREATE DATABASE $POSTGRES_DB;\\\"\"; su - postgres -c \"$PGBIN/pg_ctl -D $PGDATA -m fast -w stop\"; fi; exec su - postgres -c \"$PGBIN/postgres -D $PGDATA\""]
