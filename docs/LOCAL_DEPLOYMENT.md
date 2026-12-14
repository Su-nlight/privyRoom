# Local Docker deployment

This is the intended procedure, not proof that the host is already
configured or deployed.

## Host

-   Windows laptop.
-   Docker Engine capable of Linux containers.
-   Docker Compose v2.
-   WSL2 is recommended for Linux containers. Verify:

``` bash
docker info --format '{{.OSType}}'
docker compose version
```

Expected OS type: `linux`.

## Single Compose rule

Only one deployment manifest: `compose.yaml`. Initially it contains
Synapse and PostgreSQL. Add priority service or reverse proxy only when
needed and approved. Application source files are allowed; deployment
orchestration stays in one file.

## Initialization requirements

Before first initialization: 1. Confirm permanent Matrix server name
with owner. 2. Confirm current supported Synapse image tag and official
config-generation mechanism. 3. Generate `homeserver.yaml` and signing
key using the official image mechanism. 4. Configure PostgreSQL using
Synapse's documented database settings. 5. Disable registration and
federation. 6. Bind to loopback. 7. Do not publish PostgreSQL. 8.
Protect secrets.

A Compose-only first-run design must be validated against the exact
image entrypoint and lifecycle. If it cannot be done reliably with one
Compose file, stop and ask rather than adding scripts without approval.

## Validate and run

``` bash
docker compose config
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=100 synapse
docker compose logs --tail=100 postgres
curl http://127.0.0.1:8008/_matrix/client/versions
docker compose port synapse 8008
```

The host bind must be loopback only, not `0.0.0.0`.

## Accounts

Use Synapse's documented registration utility and generated registration
shared secret. Create owner as admin and friend as regular user. Keep
public registration disabled.

## Lifecycle

``` bash
docker compose up -d
docker compose down
docker compose restart
```

Do not use `docker compose down -v` unless the owner explicitly wants to
delete persistent volumes.

## Limitations

Loopback-only Synapse is reachable from the host, not another
phone/computer. Do not widen the bind casually. Remote access requires a
separately approved private VPN and HTTPS plan. Owning a domain does not
make a local service remotely reachable.
