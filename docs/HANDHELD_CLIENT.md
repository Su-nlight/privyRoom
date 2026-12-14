# Handheld client requirements

## Role

The handheld is an additional Matrix client, not the server or
authoritative message store. Phones and browsers must continue working
when it is powered off.

## Non-negotiable

-   Readable screen.
-   Compact and portable.
-   Predefined emoji reactions.
-   Alert acknowledgement.
-   Quick replies.
-   Vibration and sound for Critical.
-   Low distraction and long battery life.

## MVP client capabilities

-   Secure authentication.
-   Matrix sync and room access.
-   Unified priority inbox from permitted rooms.
-   Display sender, room, timestamp and priority.
-   Curated emoji reactions.
-   Explicit incident acknowledgement.
-   Predefined quick replies.
-   Unread/pending indicators.
-   Reconnect and catch up after offline periods.

## Later

-   Media previews/attachments.
-   Search.
-   More composition features.
-   Configurable notification policy.

## Hardware selection

Evaluate Matrix Rust SDK supported targets before selecting hardware. Do
not assume a low-cost microcontroller can run a complete Matrix E2EE
client. A Linux-capable SBC may simplify SDK integration but consume
more power; a microcontroller may need a constrained architecture. Test
SDK, TLS, cryptography, memory and networking first.

## Security

Use secure credential storage where available, support device
verification and revocation, never hardcode passwords/tokens, avoid
logging message bodies and treat attachments as untrusted.

## Suggested controls

-   Up/down: navigate.
-   Select: open.
-   Back: return.
-   Dedicated action/long press: acknowledge.
-   Reaction menu: choose emoji.
-   Quick-reply menu: send preset response. Avoid accidental
    acknowledgement; confirm critical actions when appropriate.

## Acceptance

Receive direct/group message, display critical alert, vibrate/beep,
acknowledge and stop retries, react, quick reply, reconnect/sync, revoke
credentials and operate without phone proximity.
