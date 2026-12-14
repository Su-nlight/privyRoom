# Coding-agent instructions

You are helping develop the Personal Communication Terminal (PCT). Treat
this file and `docs/` as the project contract.

## Workflow

-   Work one roadmap stage at a time.
-   Inspect the actual repository and runtime before editing; do not
    assume prior generated files exist or are correct.
-   Make small, reviewable changes.
-   Validate every change and report exact commands and results.
-   Never claim deployment success without verifying it.
-   Ask only when a decision blocks safe progress; otherwise record
    conservative assumptions.
-   Update `docs/DECISIONS.md` when a decision changes.

## Fixed architecture

-   Matrix Synapse is the homeserver; PostgreSQL is its database.
-   Use Element or another existing Matrix client during phone-based
    validation.
-   Use Matrix APIs/SDKs for future custom clients.
-   Do not build a custom messaging protocol, chat database,
    authentication system or encryption.
-   Keep all container deployment configuration in one `compose.yaml`.
-   Do not add bootstrap scripts, Python config generators, `.env` files
    or extra Compose manifests unless the owner explicitly approves.
-   Application source code may exist in normal source files; the
    one-file rule applies to deployment orchestration.
-   Initial deployment is local-only on the owner's Windows laptop. No
    VPS, public DNS, port forwarding, public ingress or federation
    unless explicitly approved.
-   Do not build handheld hardware before phone-to-phone messaging
    works.

## Security

-   Bind Synapse to loopback for the initial phase (for example
    `127.0.0.1:8008:8008`).
-   Never publish PostgreSQL to the host.
-   Disable public registration and federation initially.
-   Do not commit passwords, access tokens, signing keys, registration
    secrets, VPN keys or E2EE recovery keys.
-   Human conversations must use Matrix E2EE.
-   Automation identities must be separate and narrowly scoped to
    dedicated rooms.
-   Never give bots access to private human rooms for convenience.
-   Do not log message bodies or credentials.
-   Backups containing private data must be protected and encrypted.
-   Obtain explicit approval before changing network exposure.

## Matrix constraints

-   Synapse provides messaging infrastructure, not every custom PCT
    feature.
-   Use standard Matrix capabilities for rooms, events, reactions,
    receipts, media and E2EE.
-   Synapse cannot inspect E2EE message bodies. Do not weaken private
    chat encryption to enable priority processing.
-   Keep machine alerts in a dedicated room with a dedicated bot
    identity.
-   Matrix server name is effectively permanent after initialization.
    Confirm the exact value with the owner before generating the initial
    config.
-   Verify current official docs and SDK compatibility before pinning
    versions.

## Compose constraints

-   One `compose.yaml`; use pinned supported image versions, not
    `latest`.
-   PostgreSQL stays on an internal Docker network without a published
    host port.
-   Use persistent named volumes and health checks where supported.
-   Run `docker compose config` before starting.
-   Do not recommend `docker compose down -v` for routine cleanup.
-   Do not assume a one-file Compose setup can safely perform
    initialization without verifying the official image entrypoint and
    lifecycle. If it cannot be done reliably within the constraint, stop
    and ask rather than silently adding scripts.
-   Do not mount the Docker socket into application containers.

## Delivery format

For each stage, report files changed, rationale, commands, expected
results, security implications, rollback/recovery, acceptance criteria
and known limitations.

## Owner's environment and choices

-   Windows laptop.
-   Docker Engine; exact Linux-container/WSL2 integration must be
    verified.
-   Laptop usually remains on.
-   Owner has a custom domain but does not want to publish it or change
    DNS for the initial deployment.
-   Initial server runs locally in Docker only.
-   Remote access is a later decision; a private VPN may be evaluated.
-   User prefers a concise, single-Compose deployment workflow.
