# Implementation Plan: Role-Based Dashboard

**Branch**: `020-role-based-dashboard` | **Date**: 2026-12-15 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/020-role-based-dashboard/spec.md`

**Scope gate**: This plan implements DSH-01 and DSH-02 only. Other modules remain owners of source records, pending state, notification content and audience, lifecycle, and domain rules. The dashboard composes authorized read models and owns only per-user notification read metadata. `Requirements.md` remains unchanged.

## Summary

Deliver the dashboard as a secure, read-only aggregation and navigation layer in the authenticated school ERP. At each dashboard open or user-requested refresh, the backend derives the caller from the existing authenticated principal, selects only source sections allowed by existing roles and permissions, and reads each source in parallel through an owner-approved boundary. It presents source-owned work items as alerts only when the source explicitly says the current user must act; source-owned informational updates and reminders appear as notifications. The dashboard never creates an alert record or copies source content into its own store. Its only feature-owned state is a minimal per-user read marker for a source-owned notification.

**Technical approach**: Keep interfaces and project layout technology-neutral because this repository contains requirements and design artifacts but no executable application, package manifest, database configuration, or test runner. Define the aggregate response, source read port, and notification read-state command in contracts. Use current reads, parallel calls, bounded per-source timeouts, fail-per-section behavior, server-side authorization, allowlisted private fields, and owner-supplied internal destinations. Do not read source tables directly or maintain a generic dashboard task/notification store.

## Technical Context

**Language/Version**: Not selected. The repository has no application source; source and user-facing contracts remain stack-neutral until application bootstrap.

**Primary Dependencies**: Existing authentication and trusted caller principal; Roles & Permissions; owner-approved read boundaries for each included source module; existing school scope/context; existing audit boundary where current policy classifies an operation as sensitive.

**Storage**: No source records, alert records, notification bodies, roles, or permission copies. Persist only `(userId, sourceKey, sourceNotificationId, readAt)` in the host application's existing persistence choice. Use a uniqueness rule on `(userId, sourceKey, sourceNotificationId)`; application storage is not present to select a database here.

**Testing**: Plan contract, unit, authorization, adapter integration, fault-isolation, privacy, accessibility, and end-to-end acceptance coverage. The concrete test runner and local test commands are not present and must be selected at application bootstrap.

**Target Platform**: Authenticated school ERP web application. Server/API architecture and supported browser matrix are host-application decisions.

**Project Type**: Web application feature with a backend aggregation/read-state boundary and dashboard UI, integrated into the existing school ERP rather than a standalone service.

**Performance Goals**: Delivery checks, not new product metrics: first usable dashboard p95 ≤ 3 seconds with authorized sources healthy on a representative one-school fixture; invoke authorized source reads concurrently, once per source page (no per-record fan-out); begin with a 1.5-second per-source deadline. A slow or failed source becomes unavailable without delaying healthy sections beyond its own deadline. Recheck these initial budgets against the host stack and representative school data before release.

**Constraints**:
- No new user role, permission code, module, dashboard metric, chart, export, or source-owned lifecycle.
- Do not call a source when the existing permission boundary denies that source; do not reveal omitted sections, source existence, or counts for unauthorized data.
- The authenticated principal, school context, user identity, and permissions are server-derived. Client claims never grant access.
- Every source continues to enforce its own audience, record scope, and current lifecycle; dashboard navigation re-enters that source's authorization boundary.
- No stale cache fallback. If a source call fails, display unavailable and do not reuse earlier dashboard values. If the source itself successfully returns a stale snapshot with source-provided freshness context, display it only with a clear stale label.
- The repository does not establish source call protocols or a runtime stack; implementation adapters must fit the existing host application and the stack-neutral contracts here.

**Scale/Scope**: One authenticated user's currently authorized school-context data at a time. Cross-school aggregation is excluded. Source results are one bounded source-owned summary page; source modules own ordering, truncation, and continuation to their full worklists/notice views. User concurrency, exact source page limits, and production data volume are not defined by DSH-01/DSH-02 and must be load-checked during bootstrap.

## Constitution Check

*GATE: evaluated before Phase 0 research and re-evaluated after Phase 1 design.*

| Principle | Result | Evidence / enforcement |
|---|---|---|
| I. Requirements authority and traceability | PASS | Product behavior maps only to DSH-01/DSH-02 and the five clarification decisions in `spec.md`. Other module IDs are dependencies for source ownership, not new dashboard product scope. |
| II. Module ownership and separation | PASS | Dashboard owns composition, presentation-state mapping, and per-user notification read state only. Source modules own source records, audiences, pending state, informational content, and destinations. No direct source-table reads. |
| III. Least-privilege access control | PASS | Existing permission catalog and source scopes determine access. Deny by default, omit unauthorized sections, and add no dashboard permission or role. |
| IV. Authentication and authorization enforcement | PASS | Resolve trusted principal at every request. Recheck source access for reads, destinations, and notification read-state changes; client-supplied role or user identifiers never authorize. Existing security logging records authentication and authorization failures with safe actor/action/outcome/correlation fields and no protected payload. |
| V. Privacy and secure data handling | PASS | Source allowlists, minimal previews, no private content in read-state persistence or ordinary logs, no cache fallback, per-user read state, and private response headers. |
| VI. Immutable auditability and historical integrity | PASS | No source history is changed. Mark-read is the only state change; use the existing audit boundary if school policy classifies the notification or access as sensitive, with no notification body or secret in the event. |
| VII. Validation and duplicate prevention | PASS | Closed versioned source models; malformed or unexpected payloads fail closed. Unique read-state key and idempotent mark-read prevent duplicate state. |
| VIII. Test-first verification | PASS | Contract, source ownership, authorization allow/deny, per-user isolation, failure, privacy, accessibility, and end-to-end journeys map to spec criteria. Test tooling is selected with the host stack. |
| IX. Reliability, recovery, and observability | PASS | Parallel per-source isolation, bounded reads, truthful unavailable status, correlation-safe diagnostics, no stale fallback, and measured response-time budget. The host platform owns backup and recovery for the small read-state record. |
| X. Accessible, localizable, and context-correct interfaces | PASS | Acceptance evidence covers keyboard-only tasks, visible focus, programmatic labels, manual screen-reader review, adequate contrast, non-color status, supported responsive viewports, text enlargement, and externalized English strings/localization. Host viewport/browser matrix is recorded during application bootstrap. |

No gate fails. No requirements amendment or exception is needed. The 1.5-second adapter deadline and 3-second p95 target are delivery checks, not product SLAs.

**Post-design gate**: PASS. Rechecked after defining the source read contract, per-user read-state record, API behavior, privacy filtering, and fault-isolation approach; none introduces new roles, source ownership, unsupported product behavior, or a constitution exception.

## Design Overview

### Ownership and composition

| Boundary | Owns | Does not own |
|---|---|---|
| Dashboard application | Role-aware composition, source adapters, presentation states, privacy allowlist, destination handoff, per-user notification read marker | Source records, business rules, pending lifecycle, notification content/audience, role/permission definitions |
| Authentication / Roles & Permissions | Trusted principal, current role grants, permissions, school context | Dashboard content or source business state |
| Each source module | Its records, actor/audience resolution, permissions, pending/action-required decision, notification text and lifecycle, safe preview fields, as-of time, destination | Dashboard layout and other modules' data |
| Host persistence | Minimal unique read marker per intended user and source notification | Notification content, alert data, source state |
| Existing audit boundary | Audit evidence required by existing policy | Dashboard task or notification lifecycle |

The UI receives a single aggregate `DashboardView` for the current authenticated user. The application asks the existing policy which sources the principal can read, omits denied source sections without disclosing them, then queries allowed source ports concurrently. It combines only source responses already scoped to that caller. No static role-to-card matrix or new role grant is introduced; the effective source permissions and responsibilities control composition. Adapter implementation is gated by the row-level owner and contract status in [source-integration-matrix.md](./contracts/source-integration-matrix.md); a blocked source is omitted until its owner supplies the missing boundary.

### Source-owned summaries and classification

Each source read returns a bounded page of safe summaries. The source owns the page order and any continuation route to its full worklist or notice detail. Dashboard does not scan an entire table, count hidden records, rank items, derive due/overdue state, calculate academic values, or infer that an unfinished record is actionable.

| Dashboard presentation | Source requirement | Owner-provided condition | Dashboard behavior |
|---|---|---|---|
| Role-relevant data section | DSH-01 | User's current source permission and responsibility allow the source's existing information | Show only minimal fields from the approved source read model; otherwise omit the section |
| Alert | DSH-02 | Owner explicitly identifies a source item as requiring action from this user | Show the owner-supplied label, safe preview, current state/as-of, and optional internal destination |
| Notification | DSH-02 | Owner identifies a user-specific informational update or reminder | Show an authorized safe preview, overlay the current user's read marker, and allow mark-read |
| Empty | DSH-01/02 | Authorized source read succeeds with no relevant entries | Show an explicit empty state; do not imply an error |
| Stale | DSH-01/02 | Source successfully returns prior values with explicit stale state and source `asOf` | Show source-provided values only with a clear stale label |
| Unavailable | DSH-01/02 | Timeout, source failure, or invalid contract response | Mark only that section unavailable; retain other sections; do not substitute cached data as current |

Existing examples in Requirements.md include a student's attendance/results and fee/event reminders, a teacher's class performance and own status, and staff decisions within assigned responsibilities. These examples are not a hardcoded role inventory: the applicable source module and current permissions determine what is actually returned. Student assignments are excluded because no owning assignment requirement exists.

### Authorization and privacy flow

1. Authenticate the request using the existing security boundary; resolve current principal and school context on the server.
2. Determine current permissions for candidate sources using the existing catalog. Skip a source entirely when no read capability is granted; do not return a `not_granted` section or hidden count.
3. Pass only server-derived actor and school scope to each authorized source. Each source rechecks its own authorization and record/audience scope and returns only permitted fields.
4. Validate source version, state, allowed fields, and bounded page shape. Reject the full source payload for that section on any unexpected field or invalid shape; never partially render an invalid response.
5. Apply a strict output allowlist. Do not include private student, guardian, staff, finance, salary, fee, or attendance fields unless that exact summary field is source-approved for the current actor.
6. Before a notification read-state write, ask the source boundary to resolve the current notification and confirm that the current caller remains an intended recipient. Derive `userId` from the principal; never accept it in the body.
7. On destination selection, navigate only to a source-provided internal destination. The destination source performs its own current authorization; the dashboard link conveys no access grant.
8. Return private/no-store responses. Do not cache cross-user source payloads. Logs contain correlation, source key, status, and duration only, never notification text, source payloads, or private identifiers.

Authentication and authorization failures are recorded through the existing secure security-logging boundary with actor, action, time, outcome, and correlation context, excluding private payloads and secrets. Whether successful mark-read requires an append-only audit event follows the existing security classification policy; verify that classification before implementation. This feature does not add audit browsing, retention settings, or a new audit module.

### Read-state persistence and source ownership

The dashboard does **not** persist alerts, pending work, notification content, source audiences, read receipts at source level, or source lifecycle. Its sole owned record is `DashboardNotificationReadState(userId, sourceKey, sourceNotificationId, readAt)`, unique by `(userId, sourceKey, sourceNotificationId)`. The source reference is opaque and contains no personal data. Mark-read is an idempotent upsert; no unread, dismiss, acknowledge, or mark-all operation exists. State is combined with notifications returned by the source on each dashboard read. When a source no longer returns a notification, the dashboard no longer displays it; cleanup/retention of the small read marker follows host data-retention policy and is not a new notification history.

### Failure isolation and performance

- Start allowed source calls concurrently; cap fan-out at one bounded summary read per source per dashboard request, with no request per row/item.
- Apply a 1.5-second initial source deadline. Timeout, 5xx, schema-version mismatch, malformed fields, or failed owner authorization maps to source-unavailable or a non-disclosing denied result; healthy source sections still render.
- A successful empty result remains empty. A failed result never becomes empty. Do not retry a failed source indefinitely inside the dashboard request.
- Do not show cached data as current. A failed source call omits prior values and becomes unavailable. A successful source response explicitly marked stale may show its source-provided values only with an unmistakable stale state and as-of context.
- Target first usable dashboard p95 ≤ 3 seconds with healthy sources. Measure against a representative school fixture after the host stack and data volume are selected; this is a delivery quality target, not a user-facing SLA.
- Use bounded source pages. When more items exist, show an owner-provided continuation destination or cursor-backed source route; do not invent dashboard sorting or omit the source's continuation signal.

### Interface summary

Detailed payload shapes and command behavior are in:

- [Dashboard source read contract](./contracts/dashboard-source-read.md)
- [Dashboard user API contract](./contracts/dashboard-api.md)

The aggregate GET is read-only and returns sections, source state/as-of, source-owned alerts, and source-owned notifications with per-user read state. The only dashboard command marks one source notification read for the authenticated user. It does not update a source notification or pending item.

## Project Structure

The following is a **target feature layout**, not directories present in this documentation-only repository. It introduces no separate deployment or new module owner.

```text
backend/dashboard/
├── api/                       # aggregate read and mark-read boundary
├── application/               # authorization, composition, state mapping
├── source-ports/              # owner-approved read adapters
└── notification-read-state/   # minimal per-user read marker persistence

frontend/dashboard/
├── home/                      # role-scoped sections and source status
├── alerts/                    # source-owned action-required previews
└── notifications/             # informational previews and per-user read control

tests/dashboard/
├── contract/
├── authorization/
├── integration/
└── end-to-end/
```

**Structure Decision**: Keep one logical dashboard feature boundary inside the host ERP, with a read-only aggregation path and one narrow read-state command. Use existing shared authentication, authorization, persistence, audit, and UI infrastructure. Select concrete package, language, and framework paths at application bootstrap; do not use the target tree to imply those technologies are already selected.

## Validation Strategy

| Area | Evidence required | Level |
|---|---|---|
| Role composition | Multiple existing roles; current source permission controls inclusion; no fixed role taxonomy; unauthorized sections and counts absent | Unit, authorization, end-to-end |
| Source contracts | Version, allowed fields, state, as-of, bounded page, internal destination, malformed/extra-field rejection | Contract and adapter integration |
| Ownership | Dashboard creates no alert/source state; pending status and reminder classification come from owner; source data is never recalculated | Contract and integration |
| Notification read state | Same user sees read after refresh; another intended user remains unread; duplicate mark-read is idempotent; unauthorized recipient cannot mark a notification | Unit, authorization, persistence integration |
| Failure isolation | One slow/down/malformed source becomes unavailable while healthy sections render; empty remains distinct; no stale value appears as current | Fault-injected integration and end-to-end |
| Navigation | Source destination opens the owner; changed permission/state is denied at destination; invalid/external destination is rejected | Authorization and end-to-end |
| Privacy | No client-selected identity/scope; no private content in errors/logs; per-user notification boundary holds; response is not cached | Security/contract integration |
| Performance | Parallel source reads, no per-item fan-out, per-source deadline, 3-second p95 target with healthy sources and representative data | Load/performance check after host bootstrap |
| Accessibility | Keyboard-only completion, visible focus, programmatic labels, announced read/empty/stale/unavailable status, non-color state, adequate contrast, manual screen-reader review, host-supported responsive viewports, text enlargement, and externalized/localizable strings | Automated and manual end-to-end |

## Governance and Traceability

- **Source requirements**: DSH-01 and DSH-02 only. Role-specific examples rely on existing owning-module requirements as source dependencies, not additional dashboard feature requirements.
- **No scope amendment**: `Requirements.md` remains unchanged. Assignments, dashboards for new actors, external notification channels, metrics/charts/exports, new permission definitions, and source write workflows are excluded.
- **Source ownership**: Each owner decides audience, permissions, business state, safe preview fields, and continuation destination. The dashboard contract is a read port and cannot replace those owner decisions.
- **Authorization**: Existing roles and capabilities are reused. This plan does not introduce a dashboard-specific permission or role.
- **Persistence**: Only per-user notification read metadata is dashboard-owned. The source keeps content and lifecycle.
- **Constitution**: The design passes all applicable principles. Source details and no-store behavior are in the interface contracts; tests must prove the authorization and failure boundaries above.

## Complexity Tracking

No constitution violations require justification. No alert store, cache tier, background job, or cross-module write integration is introduced. The one read-state record is required by the clarified per-user mark-as-read behavior.
