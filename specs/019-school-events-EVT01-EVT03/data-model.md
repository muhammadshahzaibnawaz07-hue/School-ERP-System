# Data Model: School Events

The events module owns the entities below. Authentication, permissions, school scope, user directory, class/section membership, school settings, portal presentation, and messaging delivery remain authoritative in their owning modules and are referenced through stable identifiers.

## Event

School activity record with `event_id`, school scope, title, description, scheduled date, start time, end time, configured time-zone reference, location, lifecycle state, optional cost reference, creator, last editor, created time, updated time, published time, and completion time where applicable.

Required before publication: title, description, date, start time, end time, location, and at least one valid audience. End time must be later than start time in the school’s configured time zone. Every new event starts `unpublished`.

## Event Audience

Audience definition linked to an event with `audience_id`, event reference, selection kind (`school-wide`, `role-based`, `class-section`, or `individual`), referenced group/member identifiers, school scope, created/updated metadata, and active/inactive status as supplied by the authoritative directory.

The event stores the selection definition, not a private duplicate directory. At read time, current authorized membership is resolved. Publication is rejected if the selection is empty or resolves to no active recipients.

## Event Cost

Optional informational value with `cost_id`, event reference, enabled flag, decimal amount, currency, creator/editor, timestamps, and audit linkage. When disabled, the event is shown as `Free` to selected audience members in every post-publication state; `Free` means the organizer indicates attendees have no event cost. When enabled, amount and currency are required and amount must be positive; the amount and currency remain visible in every post-publication state. No fee, invoice, receipt, refund, or payment relationship exists.

## Event Status History

Append-only lifecycle record with `status_history_id`, event reference, previous state, new state, reason where required, replacement schedule where applicable, actor, timestamp, outcome, and correlation reference.

Allowed transitions:

```text
unpublished -> published
published   -> postponed | cancelled | completed
postponed   -> published | cancelled | completed
cancelled   -> terminal
completed   -> terminal
```

`postponed` requires replacement date/time and reason. Returning from `postponed` to `published` uses the replacement schedule. `cancelled` requires a reason. `completed` requires the scheduled end time to have passed. A failed transition writes no status change.

## Event Audit Event

Append-only audit record with `audit_event_id`, event reference, actor or system trigger, action, permission/scope context, timestamp, outcome, reason, before/after change context, and correlation reference. It covers creation, material edits, audience/cost changes, publication, postponement, cancellation, completion, audit-history access, and denied sensitive actions. It excludes secrets and unnecessary private directory data.

## Authorized Event Read

Read projection containing only fields permitted for the caller: event identifier, title, description, schedule, location, state, applicable reason, and cost display. Unpublished events are manager-only. Published/postponed/cancelled/completed events are visible only to current authorized audience members or authorized event managers. Published cost displays `Free` or amount/currency.

## Invariants and uniqueness

- Event identifiers are unique within the school scope.
- An event cannot publish without all required information and a non-empty active audience.
- An enabled cost has exactly one valid positive amount and currency for the current event version.
- A lifecycle transition is accepted only once against the current state; concurrent stale transitions fail safely.
- Audit and status history are append-only and cannot be edited or deleted by ordinary users.
- Published-event corrections retain prior values and immediately affect active members of the resulting audience after successful commit; removed members lose access and added active members gain access. A published event must retain at least one active audience member.
