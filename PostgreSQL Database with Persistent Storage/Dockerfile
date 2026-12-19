# Pin the major version: "latest" can jump to a new major release whose data
# directory format is incompatible with your existing volume.
FROM postgres:17

# Never put passwords in ENV: they are baked into the image and visible to
# anyone who can pull it (docker inspect / docker history). Provide them at
# runtime instead, ideally as a secret file:
#   docker run -e POSTGRES_PASSWORD_FILE=/run/secrets/pg_password \
#     -v "$PWD/pg_password.txt:/run/secrets/pg_password:ro" my-postgres
ENV POSTGRES_USER=user
ENV POSTGRES_DB=mydb

VOLUME ["/var/lib/postgresql/data"]
EXPOSE 5432
# This Dockerfile sets up a PostgreSQL database with persistent storage.
