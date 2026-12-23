# Tasks: Role-Based Dashboard

**Input**: Design documents in `specs/020-role-based-dashboard/`

**Source scope**: DSH-01 and DSH-02 only. User stories and acceptance criteria are in `spec.md`; architecture and target paths are in `plan.md`; source and user API behavior is in `contracts/`; data ownership is in `data-model.md`.

**TDD rule**: Write the named failing tests before their implementation tasks, confirm each fails for the intended behavior, then implement until the tests pass. Do not select a stack implicitly; T001 records the host application's existing stack and T003 binds the test runner before story work.

## Phase 1: Setup

**Purpose**: Align the target feature layout and test harness with the host application. The current repository contains specifications and contracts only.

- [ ] T001 Record the host language, application framework, test runner/commands, supported browser/viewports, and text-enlargement/accessibility criteria in `docs/architecture/application-stack` before creating executable feature files
- [ ] T002 Create the target backend, frontend, and test directories from `plan.md` in `backend/dashboard/`, `frontend/dashboard/`, and `tests/dashboard/`
- [ ] T003 Configure the host test runner and contract, authorization, integration, end-to-end, and performance suites in `tests/config/runner-config`
- [ ] T004 Add deterministic authorized, unauthorized, empty, pending-alert, informational-notification, malformed-source, timeout, and multi-user fixtures in `tests/dashboard/fixtures/source-snapshots`
- [ ] T005 Maintain the owner/source/permission/field/signal/destination inventory in `specs/020-role-based-dashboard/contracts/source-integration-matrix.md` and map its ready/blocked rows plus DSH-01/DSH-02, FR-001–FR-020, SC-001–SC-009, and test paths in `tests/dashboard/traceability/dsh-matrix`

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Establish the trusted request context, permission filtering, and closed source boundary needed by every user story.

### Tests first

- [ ] T006 [P] Write failing authorization tests proving server-derived identity/scope, deny-by-default source selection, omission of unauthorized sections/counts, zero calls to unauthorized sources, and secure recording of unauthenticated/unauthorized failures with actor/action/time/outcome/correlation but no private payload in `tests/dashboard/authorization/source-access`
- [ ] T007 [P] Write failing source-contract tests for versioned closed payloads, `available`/`empty`, source `asOf`, safe fields, owner destinations, and invalid/unknown fields in `tests/dashboard/contract/source-snapshots`
- [ ] T008 [P] Write failing API privacy tests proving no client-supplied user/role/scope claims are accepted and responses/errors are private and redacted in `tests/dashboard/contract/dashboard-security`

### Implementation

- [ ] T009 Define the server-derived caller context and owner-approved read-port interface from `contracts/dashboard-source-read.md` in `backend/dashboard/source-ports/dashboard-source`
- [ ] T010 Implement current-permission source selection that skips denied sources without exposing their existence or counts in `backend/dashboard/application/source-access`
- [ ] T011 Implement closed, versioned source validation and map malformed/unsupported source responses to section-unavailable in `backend/dashboard/application/source-contract-validation`
- [ ] T012 Implement private response headers, safe error/log redaction, and secure recording of authentication/authorization failures through the existing security boundary in `backend/dashboard/api/security-and-errors`
- [ ] T013 Make the tests in `tests/dashboard/authorization/source-access`, `tests/dashboard/contract/source-snapshots`, and `tests/dashboard/contract/dashboard-security` pass; record DSH-01/DSH-02 evidence in `tests/dashboard/traceability/dsh-matrix`

**Checkpoint**: Every story uses the same trusted principal, deny-by-default source filtering, and validated source boundary.

## Phase 3: User Story 1 — View a Role-Relevant Dashboard (Priority: P1)

**Goal**: Compose concise role-relevant source information for every existing role, constrained by current permissions and responsibilities, without duplicating source ownership.

**Independent Test**: For users with different existing roles and multiple grants, open the dashboard and verify each sees only authorized source-backed sections and fields; verify unauthorized data and source counts are absent. Traceability: DSH-01; FR-001–FR-006, FR-018–FR-020; SC-001, SC-002, SC-007.

### Tests first

- [ ] T014 [P] [US1] Write failing composition tests for different existing role grants, combined permissions, deduplicated sections, scoped source records, and no fixed role list in `tests/dashboard/unit/role-composition`
- [ ] T015 [P] [US1] Write failing contract/integration tests for every source-integration-matrix row: approved student, teacher, and staff projections; owner-approved fields and scopes; blocked rows remaining uncalled; unauthorized omission; and no direct source-table reads in `tests/dashboard/integration/role-source-views`
- [ ] T016 [P] [US1] Write failing end-to-end tests for authenticated role-based dashboard access and an empty dashboard for a user with no visible source sections in `tests/dashboard/end-to-end/role-dashboard`

### Implementation

- [ ] T017 [US1] Define the typed `DashboardView` and section response mapping from `data-model.md` and `contracts/dashboard-api.md` in `backend/dashboard/application/dashboard-view`
- [ ] T018 [US1] Implement owner-approved read adapters only for rows marked ready in `contracts/source-integration-matrix.md`, passing server-derived principal/context and returning bounded source-approved summaries; leave blocked rows uncalled in `backend/dashboard/source-ports/adapters/dashboard-source-adapters`
- [ ] T019 [US1] Implement parallel role-scoped composition with no source-owned value recalculation, hidden-count disclosure, or duplicate section rendering in `backend/dashboard/application/dashboard-composer`
- [ ] T020 [US1] Implement the authenticated dashboard read boundary and response mapping from `contracts/dashboard-api.md` in `backend/dashboard/api/dashboard-read`
- [ ] T021 [US1] Implement accessible role-relevant sections, empty content, source labels, and owner-provided internal navigation in `frontend/dashboard/home/role-sections`
- [ ] T022 [US1] Make the tests in `tests/dashboard/unit/role-composition`, `tests/dashboard/integration/role-source-views`, and `tests/dashboard/end-to-end/role-dashboard` pass; record DSH-01 evidence in `tests/dashboard/traceability/dsh-matrix`

**Checkpoint**: US1 is the MVP: users see current, role-relevant information with source ownership and access boundaries intact.

## Phase 4: User Story 2 — Find Pending Work and Notifications (Priority: P1)

**Goal**: Show source-owned action-required items as alerts and informational source notices as per-user notifications; let each user mark only their own notifications as read.

**Independent Test**: Return an action-required source item and an informational reminder for two authorized users. Verify distinct alert/notification treatment, source lifecycle updates, source-owned navigation, and one user's read state does not affect the other. Traceability: DSH-02; FR-009–FR-015, FR-018; SC-004–SC-006, SC-008.

### Tests first

- [ ] T023 [P] [US2] Write failing classification/lifecycle tests proving only source-declared action-required items become alerts, informational reminders stay notifications, source completion/reassignment removes alerts, and one item is not duplicated in both categories in `tests/dashboard/unit/alert-notification-classification`
- [ ] T024 [P] [US2] Write failing per-user read-state tests for mark-read, first-read timestamp, duplicate idempotency, multi-user isolation, and no source-record mutation in `tests/dashboard/integration/notification-read-state`
- [ ] T025 [P] [US2] Write failing authorization tests proving a caller cannot mark another user's notification read and the current audience is revalidated at write time in `tests/dashboard/authorization/notification-recipient`
- [ ] T026 [P] [US2] Write failing navigation tests for owner-supplied internal destinations, invalid/external destinations, changed permissions, and current source-state rechecks in `tests/dashboard/end-to-end/source-navigation`

### Implementation

- [ ] T027 [US2] Implement source-owned alert/notification mapping with strict category separation, safe previews, and no generic pending-work store in `backend/dashboard/application/alert-notification-projection`
- [ ] T028 [US2] Implement the unique `(userId, sourceKey, sourceNotificationRef)` read-state record and idempotent first `readAt` behavior in `backend/dashboard/notification-read-state/read-state-store`
- [ ] T029 [US2] Implement the mark-one-read command with current-principal derivation, source audience revalidation, current authorization, and non-disclosing errors in `backend/dashboard/application/notification-read-service`
- [ ] T030 [US2] Implement the mark-read API contract and safe failure responses from `contracts/dashboard-api.md` in `backend/dashboard/api/notification-read`
- [ ] T031 [US2] Implement accessible alert and notification presentation with per-user read status and no dismissal, acknowledgement, mark-all, or external delivery controls in `frontend/dashboard/alerts-and-notifications`
- [ ] T032 [US2] Resolve owner-provided destinations through the internal route allowlist and re-enter source authorization on navigation in `frontend/dashboard/navigation/source-destinations`
- [ ] T033 [US2] Make the tests in `tests/dashboard/unit/alert-notification-classification`, `tests/dashboard/integration/notification-read-state`, `tests/dashboard/authorization/notification-recipient`, and `tests/dashboard/end-to-end/source-navigation` pass; record DSH-02 evidence in `tests/dashboard/traceability/dsh-matrix`

**Checkpoint**: Alerts remain source-owned work views; notifications remain source-owned content with only per-user read metadata owned by the dashboard.

## Phase 5: User Story 3 — Understand Partial or Unavailable Information (Priority: P2)

**Goal**: Distinguish empty from unavailable source states, refresh on open or user request, and keep healthy sections usable when another source fails.

**Independent Test**: Combine healthy, empty, slow, timed-out, and malformed sources. Verify per-source failure isolation, no stale value shown as current, and the 1.5-second source deadline/3-second p95 delivery targets. Traceability: DSH-01/DSH-02; FR-007, FR-008, FR-016, FR-017; SC-003, SC-009.

### Tests first

- [ ] T034 [P] [US3] Write failing state-mapping tests for successful empty, unavailable, delayed, stale-with-asOf, partial success, and all-unavailable source sets in `tests/dashboard/unit/source-state-mapping`
- [ ] T035 [P] [US3] Write failing fault-injection tests for a 1.5-second per-source deadline, malformed contract payload, healthy-source isolation, no stale fallback, and user-requested refresh in `tests/dashboard/integration/source-failure-isolation`
- [ ] T036 [P] [US3] Write failing performance tests for concurrent one-page-per-source reads, no per-item fan-out, first usable dashboard p95 ≤ 3 seconds with healthy sources, and source timeout isolation in `tests/dashboard/performance/dashboard-response-budget`
- [ ] T037 [P] [US3] Write failing end-to-end tests for empty, unavailable, stale-labeled, partial-source, retry/refresh, keyboard, and assistive-technology states in `tests/dashboard/end-to-end/source-status`

### Implementation

- [ ] T038 [US3] Implement concurrent bounded source reads with the 1.5-second initial deadline and isolated unavailable mapping in `backend/dashboard/application/source-failure-isolation`
- [ ] T039 [US3] Implement refresh-on-open and explicit user refresh without cross-user/client persistence or an invented background refresh interval in `frontend/dashboard/home/refresh`
- [ ] T040 [US3] Implement distinct empty, unavailable, and explicitly stale-with-asOf presentations while omitting cached data as current in `frontend/dashboard/home/source-status`
- [ ] T041 [US3] Tune bounded composition to meet the 3-second first-usable p95 target without changing source order, business priority, or product metrics in `backend/dashboard/application/dashboard-performance`
- [ ] T042 [US3] Make the tests in `tests/dashboard/unit/source-state-mapping`, `tests/dashboard/integration/source-failure-isolation`, `tests/dashboard/performance/dashboard-response-budget`, and `tests/dashboard/end-to-end/source-status` pass; record DSH-01/DSH-02 evidence in `tests/dashboard/traceability/dsh-matrix`

**Checkpoint**: US3 degrades by source, never confuses empty with failure, and meets the initial delivery performance target under healthy-source conditions.

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Verify the complete dashboard across user stories and retain requirement traceability.

- [ ] T043 [P] Add a complete end-to-end journey for role composition, pending alert versus informational notification, per-user read, destination reauthorization, and one-source failure in `tests/dashboard/end-to-end/full-dashboard-journey`
- [ ] T044 [P] Add privacy/security regression checks for response no-store, redacted secure recording of denied authentication/authorization, no hidden source counts, no unauthorized fields, and no client identity/scope claims in `tests/dashboard/security/dashboard-privacy-regression`
- [ ] T045 [P] Add automated and manual accessibility checks for keyboard-only completion, visible focus, programmatic labels, manual screen-reader review, contrast, non-color state, supported responsive viewports, text enlargement, and externalized/localizable strings in `tests/dashboard/accessibility/dashboard-accessibility`
- [ ] T046 Run all scenarios in `quickstart.md`, capture SC-001–SC-009 evidence, and update `tests/dashboard/traceability/dsh-matrix`

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No feature-code dependencies. T001 records the host stack/test runner; T002–T005 establish the target layout and fixtures.
- **Foundational (Phase 2)**: Depends on setup; blocks all user stories because every read uses trusted context, current permissions, closed source contracts, and private responses.
- **User Stories (Phases 3–5)**: Depend on Phase 2. US2 uses the aggregate/source boundaries established by US1; US3 exercises the read path delivered by US1 and the alerts/notifications delivered by US2.
- **Polish (Phase 6)**: Depends on all three stories.

### User Story Dependencies

- **US1 (P1)**: After Phase 2; establishes role-scoped source composition and is the MVP.
- **US2 (P1)**: After US1; adds source-owned alerts/notifications, mark-read state, and navigation to the dashboard composition.
- **US3 (P2)**: After US1 and US2; hardens refresh, source status, isolation, and performance for the integrated dashboard.

### Parallel Opportunities

- T006–T008 can be written in parallel because each targets a distinct test file; T009–T012 touch separate source, policy, validation, and API files after the tests exist.
- Within US1, T014–T016 can be written in parallel. During implementation, T017–T018 are separable; T019 composes them before T020/T021 integration.
- Within US2, T023–T026 can be written in parallel. T027–T028 are independent; T029 depends on T028; T030 follows T029; T031 and T032 can proceed after the response/source contracts are stable.
- Within US3, T034–T037 can be written in parallel. T038–T040 are separate backend/UI files; T041 depends on instrumentation and tests being available.
- T043–T045 can proceed in parallel after all story implementations; T046 runs after they pass.

## Parallel Examples

### User Story 1

```text
Task: Write failing composition tests in tests/dashboard/unit/role-composition
Task: Write failing source-view integration tests in tests/dashboard/integration/role-source-views
Task: Write failing role-dashboard end-to-end tests in tests/dashboard/end-to-end/role-dashboard
```

### User Story 2

```text
Task: Write alert/notification classification tests in tests/dashboard/unit/alert-notification-classification
Task: Write per-user read-state tests in tests/dashboard/integration/notification-read-state
Task: Write current-audience authorization tests in tests/dashboard/authorization/notification-recipient
Task: Write destination tests in tests/dashboard/end-to-end/source-navigation
```

### User Story 3

```text
Task: Write source-state tests in tests/dashboard/unit/source-state-mapping
Task: Write source-failure integration tests in tests/dashboard/integration/source-failure-isolation
Task: Write performance-target tests in tests/dashboard/performance/dashboard-response-budget
Task: Write source-status end-to-end tests in tests/dashboard/end-to-end/source-status
```

## Implementation Strategy

### MVP First (User Story 1)

1. Complete Setup and Foundational phases.
2. Write and observe failure in US1 tests.
3. Implement role-scoped source composition and its UI/API boundary.
4. Validate SC-001, SC-002, and SC-007 independently before adding alerts or notifications.

### Incremental Delivery

1. Add US2 only after the source composition can be tested independently; validate action-required classification, source navigation, and per-user notification read state.
2. Add US3 to prove partial-source resilience, explicit empty/unavailable states, refresh behavior, and delivery performance.
3. Complete the cross-cutting E2E/privacy/accessibility tasks and retain evidence for DSH-01/DSH-02.

## Notes

- Every task has a checkbox, sequential task ID, exact target path, and a story label when it belongs to a user-story phase.
- `[P]` is used only for tasks that target separate files and can proceed without depending on another incomplete task.
- The host test runner is intentionally selected in T001/T003 because the repository has no executable application stack today.
- No test commands were executed during planning.
