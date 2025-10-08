FROM postgres:16-alpine

ENV POSTGRES_DB=appdb \
    POSTGRES_USER=appuser \
    POSTGRES_PASSWORD=appsecret

COPY init.sql /docker-entrypoint-initdb.d/01-init.sql

ENV TZ=UTC

EXPOSE 5432
