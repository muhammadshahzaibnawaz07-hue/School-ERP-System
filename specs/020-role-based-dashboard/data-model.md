# Data Model: Role-Based Dashboard

**Scope**: DSH-01/DSH-02. Source records and their business state remain owned outside the dashboard. This model distinguishes ephemeral composition views from the only new persisted metadata.

## Ownership Model

| Model | Owner | Persisted by dashboard? | Purpose |
|---|---|---:|---|
| Authenticated Principal | Existing authentication boundary | No | Trusted actor and active school context for this request |
| Role/Permission Decision | Existing Roles & Permissions boundary | No | Current authorization for each candidate source section |
| Source Section Snapshot | Owning source module | No | Current permission-filtered preview and source status/as-of |
| Pending Work Alert | Owning source module | No | A source item explicitly awaiting action from this user |
| Informational Notification | Owning source module | No | A source-authored update/reminder addressed to this user |
| Dashboard View | Dashboard composition boundary | No | Per-request role-filtered projection of allowed source snapshots |
| Notification Read State | Dashboard | Yes | Minimal per-user marker recording that one source notification was read |

## Entities and Read Models

### `TrustedDashboardContext` (request context)

- `userId`: immutable ID from the authenticated server principal; never accepted from request parameters or body.
- `schoolContextId`: active school/campus context resolved by the existing application boundary.
- `correlationId`: request correlation token used for diagnostics.
- Current permissions are resolved through the existing policy; raw client role or permission claims are not used.

### `DashboardSourceSnapshot` (source-owned read result)

- `sourceKey`: stable owner/module key from server configuration.
- `state`: `available`, `empty`, or `stale` for a successful read. Transport, timeout, owner denial, and contract errors are mapped by the dashboard to `unavailable` or omitted as specified by the API contract.
- `asOf`: source timestamp for the returned snapshot, including empty snapshots.
- `sections`: owner-approved, bounded, safe summary fields. The source decides ordering and any continuation into its own worklist/detail view.
- `alerts`: zero or more source-owned `PendingWorkAlert` previews.
- `notifications`: zero or more source-owned `InformationalNotification` previews for this intended user.
- `continuation`: optional owner-provided internal route/cursor when more source-owned work exists.

### `PendingWorkAlert` (ephemeral source view)

- `sourceItemRef`: opaque reference stable for the source item; no personal data.
- `title` and `summary`: short fields explicitly approved by the owner for dashboard display.
- `requiredAction`: owner asserts this item is currently awaiting action from the authenticated user.
- `actionLabel`: optional safe label supplied by the owner.
- `destination`: optional owner-provided internal route key; never an authorization grant.
- `asOf`: source state time or enclosing snapshot time.

The dashboard must not persist this entity, derive it from unfinished records, compute priority or due state, or continue displaying it after the source stops returning it as pending.

### `InformationalNotification` (ephemeral source view)

- `sourceNotificationRef`: opaque source notification reference stable for the source lifecycle.
- `title` and `summary`: minimum source-approved preview fields.
- `createdAt`: source-created time.
- `isRead`: composed from the user's `NotificationReadState`; it is not written back to the source notification.

The source resolves the intended audience and current user authorization before returning a notification. Recipient lists, contact details, and unrelated user records are never part of this view.

### `NotificationReadState` (dashboard-owned persistence)

| Field | Meaning | Constraint |
|---|---|---|
| `userId` | Authenticated intended user | Server-derived, required |
| `sourceKey` | Owning module identity | Required, stable configured value |
| `sourceNotificationRef` | Opaque source notification identity | Required; contains no personal data |
| `readAt` | First time this user marked the notification read | Required, server timestamp |

**Identity/uniqueness**: one row per `(userId, sourceKey, sourceNotificationRef)`.  
**State transition**: absent/unread → read. Repeated mark-read is an idempotent success and preserves the first `readAt`; there is no transition back to unread.  
**Lifecycle**: a row is used only when the current source read returns the matching notification for that user. Source content and source retention are not copied or extended by this marker.

### `DashboardView` (aggregate response model)

- `sections`: only sections for which the current user is currently authorized to read.
- Each included section has a source key, source label from approved configuration, state (`available`, `empty`, `stale`, or `unavailable`), source `asOf` when available, source-approved summary values, and optional owner-provided continuation.
- `alerts`: flattened or section-grouped current source alerts. The source key is retained for provenance.
- `notifications`: current source notifications with the per-user `isRead` overlay.
- No `roles`, permission catalog, user IDs, hidden counts, source payloads, private contact information, stale cached values, or cross-user read states are returned.

## State Mapping

| Source/access outcome | Dashboard state | Content behavior |
|---|---|---|
| Current source success with entries | `available` | Show only validated source-approved preview fields |
| Current source success with no entries | `empty` | Show empty state; do not imply failure |
| Current permission denies source | Omitted | Do not call source; do not reveal source existence or counts |
| Source owner denies stale/ineligible request | Omitted or generic denied result | No protected details; do not distinguish record existence |
| Timeout, unavailable source, invalid version/schema | `unavailable` | Show source unavailable; no cached value is represented as current |
| Source successfully supplies an explicitly stale snapshot with `asOf` | `stale` | Show only with a clear stale label and source as-of time |

## Validation Rules

- Source contracts are versioned and closed to undeclared fields. Invalid payloads are discarded for that source section as a whole.
- A source alert is valid only if the source asserts current action-required state for the current principal.
- A source notification is valid only if the source confirms the current principal is an intended recipient.
- A notification read-state write re-resolves the notification and recipient at execution time; source or authorization failure cannot create/update read state.
- Notification IDs and destinations are opaque, non-PII values. The router accepts only internal routes registered by the host application.
- A source item is never shown as both alert and notification unless its owner supplies two distinct source items.
- The dashboard does not calculate fee due state, results, attendance percentages, notification audience, pending eligibility, or source lifecycle.
