# Implementation roadmap

Complete each stage's acceptance criteria before proceeding.

## Stage 0 --- Environment and decisions

-   Verify Windows, Docker Engine, Linux-container support and Compose
    v2.
-   If using WSL2, verify distro is WSL2 and keep project files inside
    Linux filesystem.
-   Confirm exact permanent Matrix server name before initializing
    Synapse.
-   Confirm local access path, backup location and secret handling.
    Acceptance: Linux containers and Compose work; server name is
    confirmed; no network exposure.

## Stage 1 --- Local Matrix homeserver

-   One `compose.yaml` with Synapse and PostgreSQL.
-   Pin supported image versions.
-   Configure Synapse with PostgreSQL using official supported
    configuration.
-   Generate homeserver config and signing key through documented
    official image mechanism.
-   Disable public registration and federation.
-   Bind Synapse to `127.0.0.1` only; do not publish PostgreSQL.
-   Use persistent named volumes.
-   Validate with `docker compose config`.
-   Start and test `/_matrix/client/versions`.
-   Create owner admin and friend regular accounts with Synapse's
    supported registration utility. Acceptance: services run; API
    responds; both accounts authenticate; data persists after restart;
    no public exposure.

## Stage 2 --- Phone/browser messaging

-   Connect compatible Matrix clients using explicit local homeserver
    URL.
-   Test login, E2EE direct chat, history, reactions, receipts, group
    rooms, attachments and media limits.
-   Test device verification and encryption key backup/recovery.
    Acceptance: encrypted owner/friend chat, groups, reactions and
    history work.

## Stage 3 --- Private remote access (only after explicit approval)

-   Evaluate Tailscale versus self-managed WireGuard.
-   Keep service private; no public port forwarding.
-   Configure HTTPS for access beyond loopback.
-   Bind only to an approved VPN/private interface.
-   Test from a separate network and test laptop sleep/offline
    behaviour. Acceptance: friend connects through approved private
    access; no public ingress; TLS/firewall verified.

## Stage 4 --- Automation

-   Define a versioned event schema.
-   Create a dedicated bot account and alert room.
-   Add one harmless test event first.
-   Add authentication, event allowlists, rate limits, idempotency and
    audit.
-   Add home, backup, security, deployment, workplace and reminder
    adapters individually. Acceptance: authorized test events appear in
    the intended room; invalid credentials/events are rejected;
    duplicates are suppressed.

## Stage 5 --- Priority and escalation

-   Implement requested/effective priority separately.
-   Implement role permissions and explicit acknowledgement/resolution.
-   Durable retries every 5 minutes.
-   Escalate outage/security after 15 minutes only.
-   Cancel retry when acknowledged or resolved.
-   Add deduplication, expiry, rate limits and audit.
-   Test restart with pending jobs. Acceptance: permissions enforced;
    retries and escalation correct; no duplicate incident messages;
    schedules survive restart.

## Stage 6 --- Unified inbox

-   Build custom inbox only if Element does not meet the product UX.
-   Aggregate permitted rooms without bypassing E2EE.
-   Display priority, source, timestamp and incident state.
-   Add curated reactions and quick replies.
-   Keep normal messages quiet. Acceptance: user can act quickly;
    privacy boundaries remain intact.

## Stage 7 --- Handheld

-   Evaluate Matrix Rust SDK targets before choosing MCU/SBC.
-   Prototype display and controls before PCB.
-   Implement authentication, sync, room navigation, rendering,
    reactions, quick replies, vibration and sound.
-   Add credential revocation, offline cache and safe reconnect.
-   Test battery life. Acceptance: device receives messages, reacts,
    acknowledges, replies and reconnects reliably.

## Stage 8 --- Reliability/migration

-   Encrypted backups and restore drills.
-   Disk/database/container monitoring.
-   Upgrade and rollback procedure.
-   VPS migration only if explicitly requested. Acceptance: restore and
    rollback demonstrated; migration not performed without approval.
