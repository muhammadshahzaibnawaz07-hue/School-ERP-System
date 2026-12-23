# Role-Based Dashboard Validation Guide

This guide defines end-to-end checks for DSH-01 and DSH-02 and the acceptance criteria in [spec.md](./spec.md). It is not an executable command guide yet: the repository has no application source tree, local environment, or selected test runner. When the host application is bootstrapped, bind these scenarios to its test and run commands without changing the source-ownership or authorization expectations.

## Prerequisites

- An authenticated ERP session with a trusted principal and active school context.
- Existing Roles & Permissions grants for the scenario users; no dashboard-specific role or permission.
- An owner-reviewed entry for each enabled source in [source-integration-matrix.md](./contracts/source-integration-matrix.md); blocked rows must remain uncalled.
- Source fixtures or test services for role-relevant information, pending work, informational notifications, and source destinations.
- A source notification reference stable enough to revalidate its intended recipient and record per-user read state.
- Fault injection for source timeout, error, malformed contract response, and partial availability.

See [dashboard-source-read.md](./contracts/dashboard-source-read.md), [dashboard-api.md](./contracts/dashboard-api.md), and [data-model.md](./data-model.md) for contract and state details.

## End-to-End Scenarios

### 1. Role-scoped composition

1. Configure two users with different existing roles and source grants. Include student-readable attendance/results/reminder summaries for one user and teacher class-performance/own-status summaries for another.
2. Open the dashboard as each user.
3. Confirm each sees only the source sections and fields authorized for that user's current grants and responsibilities. Confirm the response contains no role catalog or source permission list.
4. Give one user multiple existing grants and verify allowed sections combine without duplicate items or scope widening.

**Pass**: SC-001 and SC-002; no unsupported role or new permission is introduced.

### 2. Pending alert versus informational notification

1. For one principal, return one source item explicitly marked as awaiting that user's action and one informational reminder not marked action-required.
2. Open the dashboard.
3. Confirm the action-required item appears as an alert and the reminder as a notification. Confirm the same source item is not duplicated in both categories.
4. Change the pending source state to completed or reassign it, then refresh.

**Pass**: The alert disappears after the owner reports completion/reassignment; the reminder remains informational until its source lifecycle changes. No state is derived by the dashboard.

### 3. Per-user notification read state

1. Address one source notification to two authorized test users and leave its read marker absent for both.
2. Read the dashboard as each user; both initially see `isRead=false`.
3. Mark it read as user A, then reload for users A and B.
4. Repeat the mark-read command as user A.

**Pass**: User A sees read with the original first-read timestamp; user B remains unread; the duplicate request is idempotent; no source notification record changes.

### 4. Audience and permission revalidation

1. Load a notification and alert while the test user has the required permission and source audience.
2. Remove the user from the audience or revoke its source permission before a mark-read request or destination navigation.
3. Attempt the action using the old dashboard reference.

**Pass**: The operation is denied without a read-state write or protected existence/content disclosure; the owning module independently enforces its current permission on navigation.

### 5. Empty and unavailable source isolation

1. Make source A return a successful empty result; source B return valid content; source C time out or return an invalid contract.
2. Open the dashboard, then request refresh.

**Pass**: A is explicitly empty, B remains available, and C is marked unavailable. No previous C values appear as current; no failed source is presented as empty; the dashboard remains usable.

### 6. Freshness and performance

1. Record the time the dashboard opens and when each authorized source call begins/ends.
2. Use representative one-school data with all source adapters healthy, then repeat with one slow source that exceeds the 1.5-second adapter deadline.
3. Confirm calls are parallel and bounded to one summary page per source, with no source request per item.

**Pass**: Healthy-source first usable dashboard meets the initial p95 ≤ 3-second delivery target; the slow source becomes unavailable at its deadline while healthy sections render. Revalidate the target after host stack and representative scale are selected.

### 7. Privacy, destination, and accessibility

1. Inspect responses, errors, and logs while source previews contain private sample fields not approved for the dashboard.
2. Attempt a source-provided internal destination, an arbitrary external destination, and a destination after permission revocation.
3. Complete dashboard navigation and mark-read using keyboard only, including visible focus and announced status.
4. Repeat critical tasks with a screen reader, at the supported responsive viewports, and with host-defined text enlargement; verify localized strings remain understandable.

**Pass**: Unapproved fields, raw source payloads, personal identifiers, and hidden counts do not leak; external routes are rejected; the owner reauthorizes navigation; read/unavailable/empty states are available without color alone; keyboard, screen-reader, responsive, text-enlargement, and localization checks pass.

## Commands

No build, run, or automated test commands are defined in this repository. Once application bootstrap selects a stack and test runner, add its exact commands here and retain the scenarios above as the end-to-end acceptance set.
