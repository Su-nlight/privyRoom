# Security and privacy

## Current boundary

Local-only development on the owner's Windows laptop. No public internet
exposure.

Required: - Synapse bound to loopback (`127.0.0.1`). - PostgreSQL has no
published host port. - Private Docker network. - Federation disabled. -
Public registration disabled. - No router port forwarding or public DNS
pointing to laptop. - No VPS.

## Remote access later

Remote access is a separate stage requiring explicit approval. Prefer a
private VPN. Use HTTPS/TLS over untrusted networks. Do not expose
Synapse admin APIs. A VPN does not make a sleeping/offline laptop
available.

## Accounts

-   Owner is administrator.
-   Friend is regular user.
-   Each automation has separate credentials.
-   Restrict bots to dedicated rooms.
-   Revoke lost-device or compromised credentials.

## Encryption

-   E2EE for human direct/group conversations.
-   Verify devices and test recovery-key backup.
-   Never invent cryptography or commit recovery keys.
-   Priority service must not decrypt private human rooms.
-   Bot access to encrypted rooms requires explicit compatibility
    testing.
-   Minimize sensitive data in automated alerts.

## Secrets

Never commit database passwords, signing keys, registration shared
secrets, access tokens, VPN keys or E2EE recovery keys. Prefer protected
secrets mechanisms. If one-file Compose creates a security trade-off,
explain it and ask before weakening security.

## Containers/network

-   Pin image versions.
-   Validate Compose before startup.
-   Do not mount Docker socket into application containers.
-   Use least privilege where supported.
-   Do not publish PostgreSQL.
-   Avoid `0.0.0.0` binds in local-only phase.
-   Never use `docker compose down -v` as routine cleanup.

## Alert integrity

Authenticate automation submissions; use per-source credentials, event
allowlists, destination restrictions, rate limits, idempotency and audit
records. Do not log secrets or private message bodies.

## Data

Define retention, encrypt backups and test restore. Diagnostic logs must
not expose tokens or message content.
