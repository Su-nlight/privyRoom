# Architecture

## Principle

Reuse Matrix for messaging. Build only product-specific priority,
automation and handheld layers.

## Components

-   **Synapse:** Matrix homeserver, accounts, rooms, events, sync API
    and media API. Federation disabled initially.
-   **PostgreSQL:** persistent Synapse database.
-   **Element:** existing phone/browser client during early validation.
-   **Matrix SDK:** future handheld client.
-   **Priority service (later):** validates sources, maps events to
    priority, creates alert events in dedicated rooms, tracks
    acknowledgement/resolution and schedules retries/escalations.
-   **Monitoring adapters (later):** translate home server, backup,
    security and deployment events into a common schema.
-   **Handheld (later):** Matrix SDK client, local display cache,
    physical controls, haptics and audio.

## Initial topology

Phone/browser on the host:
`127.0.0.1:8008 -> Synapse -> private Docker network -> PostgreSQL`

A loopback-only service is not reachable by a phone on another device.
Do not widen the bind casually.

## Later private remote topology

Owner phone, friend phone and handheld may connect through an explicitly
approved private VPN to the laptop-hosted Synapse. No public port
forwarding or public ingress is currently authorized. HTTPS is required
for access over untrusted networks.

## Room boundaries

Suggested rooms: - Direct chat: owner + friend, E2EE. - Private group:
approved human members, E2EE. - Alerts: owner + friend + narrowly scoped
automation account. - Reminders: owner + reminder service, minimal
content.

The unified inbox is a client-side aggregation layer. Do not place
everything in one giant room.

## Data ownership

-   Matrix is authoritative for chat messages and room state.
-   PostgreSQL is Synapse's database; never write directly to Synapse
    tables.
-   A future priority service may have its own small store for incident
    state, idempotency, policy and durable jobs.
-   A Matrix read receipt is not explicit incident acknowledgement.

## E2EE boundary

Synapse cannot inspect encrypted message bodies. Do not weaken E2EE. Use
a dedicated bot identity and dedicated alert room. Do not grant bots
access to private human rooms. Verify bot/encryption compatibility
before placing sensitive alert content in encrypted rooms.

## Single Compose file

All deployment services belong in one `compose.yaml`. Application source
may live in normal source files. Add services only when their roadmap
stage begins.
