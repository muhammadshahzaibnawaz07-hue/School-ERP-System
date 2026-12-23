# Research: Role-Based Dashboard

**Date**: 2026-12-15  
**Scope**: DSH-01 and DSH-02 only. This is a design review of existing project requirements and contracts; it does not select the application's technology stack.

## Decisions

### 1. Keep application technology unselected and contracts stack-neutral

**Decision**: Define the dashboard as a web application feature in a specification-only repository. Keep API and source contracts independent of a programming language, web framework, database, and test runner. Select those at the application bootstrap step before implementation tasks depend on them.

**Rationale**: The repository has no application source tree or executable test setup. `specs/018-notices-messages-MSG01-MSG02/plan.md` explicitly leaves the stack unselected and uses target-only backend/frontend directories. Selecting a stack in this feature plan would be unsupported.

**Alternatives considered**: Copy the stack named by older feature plans. Rejected because plans in the repository disagree and there is no code to verify which stack is current.

### 2. Compose source-owned read models; do not copy source records or pending state

**Decision**: Read through narrow source-owned ports or existing module APIs. Each owner determines the user's audience, business state, and authorized fields. A dashboard adapter may normalize a source response for presentation, but it may not recalculate dues, results, marks, attendance, status, recipients, or urgency.

**Rationale**: The Roles & Permissions contracts require server-side authorization from a trusted caller. Student Portal and fee reminder contracts already use explicit state, source timestamps, bounded fields, and source-computed values. Attendance notification contracts place alert creation and delivery with their source and the messaging boundary. This aligns with DSH-01/DSH-02 and the module-ownership principle.

**Alternatives considered**: Read other modules' private persistence directly or maintain a general dashboard task table. Rejected because either approach duplicates ownership and lifecycle, bypasses source authorization, and can leave dashboard state out of sync.

### 3. Source owns pending alerts and informational notification content

**Decision**: Source modules supply current-user alerts only when they identify a source item as explicitly awaiting action from that user. Sources separately supply informational notifications/reminders and their authorized audience. The aggregator does not infer pending state or generate notifications. It does not store alert records.

**Rationale**: The clarified specification distinguishes action-required alerts from informational notifications and excludes unsupported work types such as assignments. Existing requirements identify fee reminders, attendance alerts, teacher work, academic data, and event reminders in their owning modules; their rules remain with those owners.

**Alternatives considered**: Generate generic alerts by inspecting source records or treat all unfinished records as pending. Rejected because DSH-02 does not authorize the dashboard to define source lifecycle or action eligibility.

### 4. Persist only per-user notification read state

**Decision**: Store a minimal dashboard-owned marker keyed by authenticated `userId`, source key, and opaque source notification ID, with the first `readAt` time. The source retains the notification, audience, text, priority if any, and lifecycle. Mark-read is idempotent; no unread toggle, dismissal, acknowledgement, preference, or external delivery is added.

**Rationale**: The user clarified that each intended user can mark a notification as read. Per-user state avoids one reader changing another reader's state without copying the notification or its private content.

**Alternatives considered**: Add `read` to the source notification record or persist a full notification copy. Rejected because the dashboard must not mutate source records or become their content/lifecycle owner. No persistence at all cannot satisfy the per-user read-state requirement across dashboard visits.

### 5. Use current reads with parallel, isolated failure handling

**Decision**: On dashboard open or explicit refresh, read each authorized source in parallel with a bounded per-source deadline. A source timeout, invalid response, or failure yields an unavailable state for that source; other source sections remain usable. Do not use cached data as current. A source may return its own stale snapshot only with an explicit stale state and `asOf`; display that content with a clear stale label. A failed source call does not use an earlier dashboard response as fallback.

**Rationale**: This meets the clarification and follows existing read-only portal contracts: empty is distinct from unavailable, and one source failure does not make another source fail. A no-cache response prevents cross-user or stale private data from leaking.

**Alternatives considered**: Sequential calls, global fail-fast, or an unmarked stale fallback. Rejected because one slow/failing module would block unrelated content or misrepresent freshness.

### 6. Re-authorize navigation and read-state changes at execution time

**Decision**: The aggregator calls sources only for capabilities granted to the current principal and passes server-derived identity/scope. Each source still enforces its own permission and object-scope rules. Destinations are source-provided internal routes and never grant access. Before marking a notification read, the dashboard revalidates that the current user is an intended recipient of the current source notification.

**Rationale**: ROL contracts prohibit trust in client-supplied role, permission, or actor claims. Source owner and user may change between render and action.

**Alternatives considered**: Treat hidden controls, previously loaded responses, or client-supplied role claims as authorization. Rejected by least-privilege and server-side authorization requirements.

### 7. Treat performance goals as delivery checks, not new product metrics

**Decision**: Use parallel bounded reads, one request per source page (no per-item calls), and a 3-second p95 first-usable-dashboard target under healthy sources as an initial operational check. Start with a per-source timeout budget of 1.5 seconds. Revisit these numbers against the selected host stack and representative school data before release; they do not add dashboard metrics or business behavior.

**Rationale**: DSH-01/DSH-02 define no latency or volume targets. Adjacent school web features use 3-second read-view usability checks. A documented delivery target gives the requested performance and failure-isolation design an observable validation point without changing product scope.

**Alternatives considered**: No performance validation at all, or treating the target as an API/product SLA. The first leaves requested responsiveness unverified; the second invents a product guarantee not in `Requirements.md`.

## Repository Findings

- No executable application, database configuration, package manifest, or test runner exists in the repository.
- Roles & Permissions contracts define a trusted server-side principal and deny-by-default authorization; client-supplied roles/permissions/actor IDs never grant access.
- Existing Student Portal read models provide useful source-contract patterns: explicit `state`, source `asOf`, limited payloads, and source-computed results/dues.
- Fee reminder contracts make amount, contact, class, and student context sensitive; only source-authorized, minimum reminder fields may reach a dashboard preview.
- Attendance alert contract assigns alert creation to the Attendance owner and delivery to messaging; this dashboard does not recalculate or dispatch those alerts.
- The current application stack and the persistence mechanism for the small read-state record remain bootstrap decisions, not product clarifications.

## Implementation Consequences

- Design artifacts define ports, DTOs, state mapping, and acceptance flows without locking a transport or database.
- Implementation tasks must first align the conceptual backend/frontend layout with the selected host application and map each included source to its approved read boundary.
- No new permission code is introduced by this plan. The existing permission catalog decides whether a section can be read.
- No database table for alerts, tasks, source notifications, roles, or source data is planned. Only notification read metadata may be persisted by this feature.
- If an owning source cannot expose a stable notification reference and validate its recipient audience, that notification cannot safely offer persistent mark-as-read behavior until the source contract is available.
