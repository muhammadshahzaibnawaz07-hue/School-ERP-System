# Dashboard User API Contract

**Contract owner**: Dashboard application.  
**Status**: Technology-neutral boundary contract for DSH-01/DSH-02.

All operations require the existing authenticated session. The server resolves the current user and school context from the trusted principal. No endpoint accepts a user ID, role, permission, student ID, staff ID, or scope that can widen access.

## Read Dashboard

```text
GET /dashboard
```

The operation reads each currently authorized source in parallel and returns one per-request composition.

```text
DashboardView
  generatedAt: timestamp
  sections: DashboardSection[]
  alerts: DashboardAlert[]
  notifications: DashboardNotification[]
```

```text
DashboardSection
  sourceKey: allowlisted source key
  state: "available" | "empty" | "stale" | "unavailable"
  asOf: timestamp?                    # source-provided
  content: closed source-specific preview?
  hasMore: boolean
  continuation: InternalDestination?
```

`alerts` and `notifications` carry source provenance and owner-approved preview fields defined by [Dashboard Source Read Contract](./dashboard-source-read.md). `DashboardNotification.isRead` is overlaid from the authenticated user's read-state record. Only authorized source sections are returned; denied sections and their counts are omitted.

The response is private and non-cacheable (`Cache-Control: no-store`; no shared or client persistence). A source failure is represented as `unavailable` for that section; it does not fail the entire response while other sections are healthy. A source-returned stale snapshot is `stale`, includes source `asOf`, and is labeled stale. Authentication or dashboard-wide context failure returns no dashboard data.

## Mark One Notification Read

```text
PUT /dashboard/notifications/read-state
Content-Type: application/json

{
  "sourceKey": "<allowlisted source key>",
  "sourceNotificationRef": "<opaque source-owned reference>"
}
```

The authenticated user ID is resolved server-side. The dashboard rechecks its current read permission, asks the source to revalidate the notification's current intended recipient, then idempotently writes the user's read marker. The request cannot mark a notification read for another user. A repeated request preserves the first `readAt`.

Success:

```text
204 No Content
```

Errors:

| Outcome | Result | Privacy rule |
|---|---|---|
| Missing/invalid session | `401` | No dashboard or notification details |
| Current caller is not entitled to read the notification | `404` | Use the same result when the reference is absent or not in this user's audience |
| Source cannot revalidate audience or is unavailable | `503` | No read-state change; no notification content in error |
| Read-state persistence fails | `503` | No success response; do not claim it was marked read |

The command does not edit source notification content/state, mark all notifications, revert read state, dismiss, acknowledge, change preferences, or send an external notification.

## Shared Response and Logging Rules

- Error bodies contain a stable safe code and correlation ID only; no raw source payloads, names, fees, marks, contacts, roles, or hidden counts.
- Every returned content field is allowlisted by a source-specific contract. Unsupported fields are rejected at the adapter boundary.
- Source identifiers are opaque and non-PII. They are not authorization credentials.
- Destinations use allowlisted internal routes, never arbitrary URLs. The destination service repeats authentication, permission, scope, and current-state checks.
- Structured operational logs may contain correlation ID, source key, coarse result state, and duration. They must not include notification text, source item content, or raw identifiers.
- The host application selects the concrete transport, serialization, error envelope, and schema-validation library at bootstrap without changing the behavior above.
