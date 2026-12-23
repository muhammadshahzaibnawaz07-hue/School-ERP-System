# Dashboard Source Read Contract

**Contract owner**: Dashboard application owns the adapter shape; each domain module owns its source data, authorization, audience, lifecycle, safe preview fields, and destination.  
**Status**: Technology-neutral interface contract for DSH-01/DSH-02.

## Purpose and Boundary

This is a server-to-server/read-port contract. It lets the dashboard compose a minimal current view without querying another module's private tables. An adapter may wrap an existing owner-approved read interface; this document does not require a duplicate source API when an equivalent interface already exists.

The contract carries three kinds of source-owned information:

1. Role-relevant read-only section previews from DSH-01.
2. Alerts where the source asserts an item is explicitly awaiting action from this principal.
3. Informational notifications/reminders for this principal.

The source is authoritative for the user's audience and scope, pending state, notification audience/content, due/status calculations, and destination. The dashboard never derives these values.

## Request

```text
readDashboardSnapshot(context: TrustedDashboardContext) -> DashboardSourceSnapshot

TrustedDashboardContext
  userId: server-resolved authenticated actor ID
  schoolContextId: server-resolved active school/campus context
  correlationId: request correlation ID
```

`userId` and `schoolContextId` come from the existing server-side principal/context boundary. Neither may be accepted from the dashboard query/body. The source rechecks its own current permission and record/audience scope. No caller role name or permission list is trusted from client input.

## Successful Response

Every source response uses a versioned, closed schema. Unknown fields or a version the adapter does not support fail validation for that source response; they are not silently copied through.

```text
DashboardSourceSnapshot
  contractVersion: string
  sourceKey: string                    # matches an allowlisted server adapter
  state: "available" | "empty" | "stale"
  asOf: timestamp                      # source time for this snapshot
  sections: SourceSectionPreview[]     # closed source-specific schema
  alerts: PendingWorkAlert[]
  notifications: InformationalNotification[]
  hasMore: boolean
  continuation: InternalDestination?  # source-owned full worklist/notice route
```

Rules:

- `state=empty` means an authorized successful read with no sections, alerts, or notifications. It is not a failure.
- `state=available` means one or more authorized current preview items are present.
- `state=stale` means the source successfully returned prior values and explicitly identifies them as stale with an `asOf` value. The dashboard must label them stale and must not imply freshness. A transport failure is not a stale response and does not permit a cache fallback.
- A response is one bounded page. The source chooses ordering and page size and indicates additional owner-owned work with `hasMore` and, when supported, its own `continuation` destination. The dashboard does not invent ranking or truncate without signaling continuation.
- `sections` are source-specific typed objects, not an arbitrary key/value map. Each owner documents the fields allowed for each role/scope. Use existing module contracts where they already define the desired fields; do not pass full source records by default.
- The owner includes only the current principal's relevant records. Do not return recipient rosters, other users' data, hidden counts, contact details, or internal diagnostic payloads.
- When a source cannot authorize the current read, it returns a generic denied result without record-existence details. The dashboard omits that section. A source transport/timeout/schema failure is mapped by the adapter to dashboard state `unavailable`.

### `PendingWorkAlert`

```text
PendingWorkAlert
  sourceItemRef: opaque string
  title: safe string
  summary: safe string
  requiredAction: true
  actionLabel: safe string?
  destination: InternalDestination?
  asOf: timestamp
```

Only return an item while the source currently identifies it as awaiting action from the caller. The source controls the permitted fields, labels, ordering, and current state. The same item must not be returned as a notification unless the source owns a separate informational notification record.

### `InformationalNotification`

```text
InformationalNotification
  sourceNotificationRef: opaque string
  title: safe string
  summary: safe string
  createdAt: timestamp
  destination: InternalDestination?
```

Return notifications only when the caller is a current intended recipient. Notifications are informational updates or reminders; an action-required source record belongs in `PendingWorkAlert`. Do not include recipient lists or read state in the source notification record returned to the aggregator.

### `InternalDestination`

```text
InternalDestination
  routeKey: registered internal route key
  resourceRef: opaque source resource reference
```

Destinations are optional and owner-supplied. They are resolved only by the host application's allowlisted internal router; arbitrary URLs and personal data in route parameters are rejected. A destination is navigation only and grants no permission. The destination owner rechecks authorization and current state on entry.

## Notification Audience Revalidation

Before the mark-read command is committed, the source adapter must provide:

```text
resolveNotificationForRecipient(
  context: TrustedDashboardContext,
  sourceNotificationRef: opaque string
) -> CurrentNotification | NotFoundOrNotRecipient
```

`CurrentNotification` confirms that the notification is still current and addressed to the caller. `NotFoundOrNotRecipient` is deliberately non-disclosing. The notification body is not needed for the read-state command.

## Failure Mapping

| Source outcome | Dashboard treatment |
|---|---|
| Successful `available` or `empty` response | Validate and include the section |
| Successful `stale` response with source `asOf` | Validate and include only with an unmistakable stale state |
| Owner denies access / item not in current audience | Omit affected section/item without revealing existence |
| Timeout or transport/service failure | Mark only that source unavailable; keep other sections |
| Unsupported contract version, unknown property, malformed state, invalid destination | Discard that source response and mark only that source unavailable |
| Notification audience cannot be revalidated | Do not write read state; return a non-disclosing not-found/forbidden result |

The dashboard does not retry indefinitely, use an invalid partial payload, recalculate data, or substitute a cached result as current. Source errors shown to users are generic and contain no protected details.

## Existing Source Contract Mapping

Candidate fields and read boundaries are mapped only where existing module specifications/contracts authorize them. Examples include attendance/marks/results and student fee/event reminders, teacher class performance and own status, and staff decisions within an assigned permission. The dashboard adapter consumes the smallest source-approved summary and leaves the source owner's policy unchanged. If an owner does not expose a safe summary or a stable notification reference, do not infer one from its private storage; that owner boundary must be designed before enabling the section.
