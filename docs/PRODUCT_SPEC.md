# Product specification

## Vision

A compact, portable, readable personal communication terminal for
private messages, urgent human communications, machine alerts and
personal reminders. It should reduce the need to open a smartphone for
high-priority information. The server and phone clients must work before
the handheld exists.

## Users

Initial users: owner (administrator) and one trusted friend (regular
user). New accounts are owner-controlled.

## Unified inbox

The UI presents one priority-oriented inbox. Backend Matrix rooms remain
separated by purpose and permission. Unified presentation does not mean
all sources share the same encryption boundary.

Categories: - **Critical:** immediate attention; repeat until
acknowledged; eligible outage/security alerts may escalate. -
**Important:** notify once and keep visibly pending until
acknowledged. - **Normal:** quiet delivery. - **Reminder:** scheduled
personal reminder.

Priority is PCT metadata/policy layered on Matrix, not a replacement for
Matrix events.

## Permissions

-   Owner may send all priorities.
-   Authorized automation may send Critical only for allowlisted event
    types and dedicated rooms.
-   Friend may send Normal and Important and may request Critical, but
    cannot directly assert effective Critical under the initial policy.
-   Record requested priority separately from effective priority.
-   Reject or downgrade unauthorized sources according to explicit
    policy.

## Critical behaviour

Agreed defaults: - Notify immediately. - Repeat every 5 minutes while
active and unacknowledged. - Escalate after 15 minutes for outage and
security categories only. - Escalation recipient: trusted friend. -
Future device uses vibration and sound.

Keep these states distinct: - Delivered: reached the Matrix
account/device. - Acknowledged: a person explicitly confirms
seeing/taking responsibility. - Resolved: underlying incident is no
longer active.

A read receipt is not an incident acknowledgement. If an alert resolves
before acknowledgement, stop retries but preserve history. Retries
notify about one incident; they must not create duplicate incident
messages.

## Automation sources

Initial targets: home-server uptime/outage, backup failures, security
incidents, application/deployment failures, workplace alerts and
personal reminders. Use authenticated integrations, per-source identity,
event allowlists, rate limits and idempotency.

## Handheld

Required: readable screen, receive/display messages, predefined emoji
reactions, acknowledge alerts, quick replies, vibration and sound. No
full keyboard required. Phones may send media; handheld should
eventually support media where practical, with safe attachment
indicators/opening as a minimum viable fallback.

## Exclusions

No voice/video, public registration, public rooms, public federation,
social feed, custom messaging protocol, custom cryptography or handheld
hardware before phone workflows are proven.

## MVP success

1.  Owner and friend exchange E2EE messages using existing Matrix
    clients.
2.  Private groups and reactions work.
3.  History survives container restart.
4.  Authorized automation sends a test event to its dedicated room.
5.  Acknowledgement and escalation can be demonstrated.
6.  Service remains local-only until remote access is explicitly
    approved.
