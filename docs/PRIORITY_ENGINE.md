# Priority engine specification

Implement only in roadmap Stages 4--5.

## Purpose

Add priority, acknowledgement, retry and escalation on top of Matrix.
Matrix remains the messaging backend and chat history source.

## Categories

`critical`, `important`, `normal`, `reminder`.

## Conceptual event schema

``` json
{
  "event_id": "source-generated-unique-id",
  "source_id": "home-monitor",
  "event_type": "host.unreachable",
  "requested_priority": "critical",
  "effective_priority": "critical",
  "category": "outage",
  "title": "Home server unreachable",
  "summary": "Health checks failed.",
  "created_at": "ISO-8601 timestamp",
  "incident_key": "home-server-primary",
  "status": "active"
}
```

This is an application event, not a Matrix event format. Avoid secrets
and unnecessary personal data.

## Permissions

-   Owner: all priorities.
-   Friend: Normal/Important; Critical is a request only.
-   Authorized automation: Critical only for allowlisted event types and
    dedicated rooms.
-   Unknown sources: reject.
-   Record requested and effective priority separately.

## Incident state

``` text
ACTIVE_UNACKNOWLEDGED
        |
        | explicit acknowledgement
        v
ACTIVE_ACKNOWLEDGED
        |
        | trusted recovery signal or authorized resolution
        v
RESOLVED
```

An incident may also resolve before acknowledgement. Preserve history. A
Matrix read receipt is not incident acknowledgement.

## Timing

-   Notify immediately.
-   Repeat every 5 minutes while active and unacknowledged.
-   Escalate after 15 minutes for outage/security only.
-   Friend is escalation recipient.
-   Stop retries when acknowledged or resolved.
-   Use durable persisted scheduling; do not rely only on in-memory
    sleep loops.
-   Retries notify about the same incident, not duplicate incident
    messages.

## Integrity

Require unique event IDs; group by incident key; suppress duplicates;
rate-limit sources; set expiry and maximum alert volume; audit
rejected/downgraded/accepted events.

## Reminders

One-time reminders first: owner, due time/timezone, text, delivery and
cancellation state. Recurrence is later scope.

## Matrix integration

Dedicated bot account and alert room. No access to human private rooms.
Use Matrix APIs/SDKs, never direct SQL into Synapse tables. Verify E2EE
compatibility before encrypted bot-room use.

## Tests

Test valid/invalid priority permissions, bad credentials, disallowed
event type, duplicate event, retry timing, acknowledgement cancellation,
resolution cancellation, eligible/ineligible escalation, process restart
with pending jobs, rate-limit floods and secret-free audit logs.
