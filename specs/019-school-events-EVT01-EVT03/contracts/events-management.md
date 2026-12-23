# Events Management Contract

This contract describes the authenticated boundary for event-manager operations. It is transport-neutral.

## Authorization

- Caller must be authenticated and have an already configured role-permission assignment authorizing the requested event operation within the event’s school scope. This feature creates no permission; if no suitable assignment exists, implementation requires an approved requirements change.
- Event-history reads require a separately authorized existing role-permission assignment.
- Server-side checks repeat at execution time; client-supplied role, school, audience, cost, or state claims are untrusted.
- Unauthorized requests reveal no protected event details and do not create sensitive audit payloads.

## Commands

### Create event

Input: title, description, date, start time, end time, location, audience selection, optional cost, request correlation.

Result: new event in `unpublished` state, visible only to authorized event managers. Creation is audited atomically.

Validation: required fields, time-zone schedule, supported audience selection, and optional cost rules.

### Edit event

Input: event identifier, changed fields, expected current version or equivalent conflict token, actor context.

Result: changed event with before/after audit context. Unpublished edits remain manager-only. Published edits remain published and become visible immediately to the currently authorized audience after commit.

Failure: stale version, invalid value, invalid audience, or denied scope causes no partial update.

### Publish event

Preconditions: current state `unpublished`; required fields valid; audience selection non-empty and resolves to active authorized recipients.

Result: state `published`, audience visibility enabled, status history and audit entry created atomically.

### Postpone event

Preconditions: current state `published`; replacement date/time and reason supplied and valid.

Result: state `postponed`, replacement schedule visible, prior schedule retained, audit entry created.

### Cancel event

Preconditions: current state `published` or `postponed`; non-empty reason supplied.

Result: state `cancelled`, cancellation reason visible to authorized viewers, event retained as history, audit entry created.

### Complete event

Preconditions: current state `published` or `postponed`; scheduled end time has passed in the school’s configured time zone.

Result: state `completed`, event retained as history, audit entry created.

## Transition failure behavior

Transitions from `cancelled` or `completed`, stale transitions, and unmet preconditions are rejected with a clear non-sensitive error. Current state and event values remain unchanged except for securely recorded denied-action audit evidence required by policy.
