# Tasks: School Events

**Input**: Design documents from `/specs/019-school-events-EVT01-EVT03/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/](./contracts/), and [quickstart.md](./quickstart.md)

**Tests**: TDD is required. For every story, write the listed tests first, observe them fail for the intended reason, then implement the smallest change that makes them pass and refactor while the suite remains green.

**Path convention**: The repository is specification-only and the application language is not selected. Paths below are exact, extension-free module paths under the target layout in `plan.md`; implementation bootstrap must bind each path to the selected language’s concrete filename before code tasks begin. Do not infer a framework or permission name from these paths.

## Phase 1: Setup

**Purpose**: Establish the target event module and test seams without selecting an unapproved stack.

- [ ] T001 Create target module directories in `backend/events/`, `frontend/events/`, `tests/{unit,integration,contract,e2e,performance}/events/`, `tests/fixtures/`, `tests/evidence/events/`, and `frontend/events/` according to `plan.md`
- [ ] T002 [P] Add event module ownership and dependency boundaries to `backend/events/README.md`, documenting directory, permissions, settings, portals, messaging, and finance as external authorities
- [ ] T003 [P] Add event test conventions and EVT-01–EVT-03 traceability mapping to `tests/events/README.md`
- [ ] T004 [P] Add deterministic school fixtures with configured time zone/currency, audience memberships, event-manager permission, audience-only user, and unauthorized user in `tests/fixtures/events_school_fixture`
- [ ] T005 [P] Add a controllable clock and fake directory/permission/settings adapters in `tests/fixtures/events_adapters`

---

## Phase 2: Foundational

**Purpose**: Blocking domain, persistence, authorization, audit, and integration seams required by every user story.

**⚠️ CRITICAL**: No user story implementation begins until this phase is complete.

- [ ] T006 Define event persistence schema/migration in `backend/events/infrastructure/persistence/events_schema`, including school scope, required event fields, `unpublished` initial state, version/conflict token, timestamps, and identifiers unique within school scope
- [ ] T007 [P] Define append-only status-history persistence in `backend/events/infrastructure/persistence/event_status_history_schema`, including previous state, new state, reason, replacement schedule, actor, timestamp, outcome, and correlation reference
- [ ] T008 [P] Define append-only audit persistence in `backend/events/infrastructure/persistence/event_audit_schema`, including actor/trigger, action, permission scope, timestamp, outcome, reason, before/after context, and correlation reference without secrets
- [ ] T009 [P] Implement the authorization adapter in `backend/events/infrastructure/authorization/event_authorization_port` using only already configured role-permission assignments for event management and event-history reading; if no suitable assignment exists, stop for an approved requirements change rather than creating a permission
- [ ] T010 [P] Implement directory, class/section, school-settings, portal, and messaging/reminder adapter contracts in `backend/events/infrastructure/integrations/event_dependencies`, keeping directory/permissions/settings authoritative and consumers read-only
- [ ] T011 Implement atomic event transaction and conflict handling in `backend/events/infrastructure/persistence/event_unit_of_work`, so validation, event changes, status history, and audit writes commit together or leave no partial state
- [ ] T012 Implement append-only audit writer and protected history reader in `backend/events/application/event_audit_service`, including audit of denied sensitive actions without exposing protected values
- [ ] T013 [P] Add foundational authorization allow/deny and cross-school isolation tests in `tests/integration/events/test_event_authorization_foundation`
- [ ] T014 [P] Add atomicity, optimistic-conflict, append-only history, and concurrent-write tests in `tests/integration/events/test_event_persistence_foundation`
- [ ] T015 [P] Add contract tests for directory/permission/settings dependencies and read-only portal/messaging boundaries in `tests/contract/events/test_event_dependencies_contract`

**Checkpoint**: Foundation is ready; user stories can proceed independently after T006–T015 pass.

---

## Phase 3: User Story 1 - Set Up an Event and Audience (Priority: P1) 🎯 MVP

**Goal**: An authorized event manager can create and edit an unpublished event with required information and supported audience selections; only authorized managers can see it before publication.

**Independent Test**: Create a valid event with school-wide, role-based, class/section-based, and individual audience selections, verify `unpublished` manager-only visibility, reject missing/invalid setup, and confirm unauthorized users cannot create, edit, or read it.

**Traceability**: EVT-01; FR-001–FR-007; FR-012; FR-017; User Story 1; `contracts/events-management.md`; `contracts/events-read.md`.

### Tests first (must fail before implementation)

- [ ] T016 [P] [US1] Add domain validation tests for required title, description, event date, start time, end time, location, and at least one audience in `tests/unit/events/test_event_setup_validation`
- [ ] T017 [P] [US1] Add schedule/time-zone boundary tests proving end time must be later than start time in the school’s configured time zone in `tests/unit/events/test_event_schedule_validation`
- [ ] T018 [P] [US1] Add audience-resolution tests for school-wide, role-based, class/section-based, and individual selections, including empty/no-active resolution rejection, in `tests/unit/events/test_event_audience_resolution`
- [ ] T019 [P] [US1] Add management contract tests for create/edit authorization, `unpublished` initial state, manager-only visibility, and no partial failure in `tests/contract/events/test_events_management_setup`
- [ ] T020 [P] [US1] Add integration tests for create/edit persistence, audit entry, current school scope, and unauthorized access denial in `tests/integration/events/test_event_setup_flow`
- [ ] T021 [P] [US1] Add end-to-end manager/audience visibility tests for the setup journey in `tests/e2e/events/test_event_setup_visibility`

### Implementation

- [ ] T022 [P] [US1] Implement `Event` domain entity in `backend/events/domain/event` with required fields, school scope, `unpublished` initial state, version token, and immutable identity
- [ ] T023 [P] [US1] Implement `EventAudience` domain entity and selection kinds in `backend/events/domain/event_audience` for `school-wide`, `role-based`, `class-section`, and `individual` references
- [ ] T024 [US1] Implement authoritative setup validation and current-membership audience resolution in `backend/events/domain/event_setup_policy`, including required fields and rejection of no-active-recipient audiences
- [ ] T025 [US1] Implement create/edit application commands in `backend/events/application/event_setup_service` with server-side authorization, school scope, conflict token, atomic event/audience/audit persistence, and manager-only unpublished reads
- [ ] T026 [US1] Implement authenticated management handlers in `backend/events/api/events_management` for create, edit, and scoped manager reads using `contracts/events-management.md`
- [ ] T027 [US1] Implement audience-filtered event list/detail handlers in `backend/events/api/events_read` using `contracts/events-read.md`; do not return unpublished records to audience members
- [ ] T028 [US1] Implement event setup and audience selection screens in `frontend/events/management/event_setup`, including field-associated errors, keyboard operation, visible focus, and non-color validation/status cues
- [ ] T029 [US1] Implement authorized audience event list/detail view in `frontend/events/audience-view/event_list_detail`, hiding unpublished records and applying configured time-zone display
- [ ] T030 [US1] Add setup journey integration wiring and audit/history display hooks in `backend/events/application/event_setup_integration`

**Checkpoint**: US1 is independently usable and testable as the MVP.

---

## Phase 4: User Story 2 - Publish and Manage Lifecycle (Priority: P1)

**Goal**: An authorized event manager can publish, postpone, cancel, or complete events through only the permitted transitions, with visible state and immutable status/audit history.

**Independent Test**: Start with a valid unpublished event, execute every permitted transition, verify preconditions and audience visibility, reject every forbidden transition, and reconstruct state history from append-only records.

**Traceability**: EVT-03; FR-012–FR-017; FR-020–FR-022; User Story 2; `contracts/events-management.md`; `contracts/event-audit.md`.

### Tests first (must fail before implementation)

- [ ] T031 [P] [US2] Add transition-matrix unit tests for `unpublished → published`, `published → postponed/cancelled/completed`, `postponed → published/cancelled/completed`, and terminal `cancelled`/`completed` states in `tests/unit/events/test_event_lifecycle_transitions`
- [ ] T032 [P] [US2] Add postponement validation tests for replacement date/time, reason, valid replacement schedule, and replacement schedule use when returning to `published` in `tests/unit/events/test_event_postponement`
- [ ] T033 [P] [US2] Add cancellation and completion precondition tests for required cancellation reason and scheduled end time passed in configured time zone in `tests/unit/events/test_event_terminal_transitions`
- [ ] T034 [P] [US2] Add lifecycle management contract tests for allowed/forbidden transitions, no partial failure, and non-sensitive errors in `tests/contract/events/test_events_management_lifecycle`
- [ ] T035 [P] [US2] Add integration tests for state/status-history/audit atomicity and concurrent lifecycle updates in `tests/integration/events/test_event_lifecycle_flow`
- [ ] T036 [P] [US2] Add end-to-end tests for published, postponed, cancelled, and completed audience displays in `tests/e2e/events/test_event_lifecycle_visibility`

### Implementation

- [ ] T037 [P] [US2] Implement closed transition graph and lifecycle invariants in `backend/events/domain/event_lifecycle`, including passed-end-time completion and terminal states
- [ ] T038 [P] [US2] Implement append-only `EventStatusHistory` entity in `backend/events/domain/event_status_history` with prior/current state, reason, replacement schedule, actor, timestamp, outcome, and correlation reference
- [ ] T039 [US2] Implement lifecycle application commands in `backend/events/application/event_lifecycle_service` with server-side authorization, current-state check, conflict token, atomic status/audit writes, and no partial changes
- [ ] T040 [US2] Implement publish, postpone, cancel, and complete handlers in `backend/events/api/events_lifecycle` with exact preconditions and error mapping from `contracts/events-management.md`
- [ ] T041 [US2] Extend authorized reads in `backend/events/api/events_read` to show current state, replacement schedule, and cancellation reason while preserving audience filtering
- [ ] T042 [US2] Implement lifecycle controls and state/reason displays in `frontend/events/management/event_lifecycle` with confirmation, accessible labels, and field-associated errors
- [ ] T043 [US2] Implement lifecycle badges and postponed/cancelled/completed detail treatment in `frontend/events/audience-view/event_status_display` without relying on color alone
- [ ] T044 [US2] Implement immutable status-history and audit-history retrieval in `backend/events/application/event_history_service` with explicit permission checks and no mutation operations

**Checkpoint**: US2 is independently testable; all EVT-03 transitions work without message delivery or finance integration.

---

## Phase 5: User Story 3 - Record Optional Event Cost (Priority: P2)

**Goal**: An authorized event manager can mark an event free or attach a positive informational amount/currency; published audience members see `Free` or amount/currency, with no finance side effects.

**Independent Test**: Create free and cost-bearing events, verify manager-only unpublished cost and published audience display, reject invalid monetary values, and prove that no fee, invoice, payment, receipt, refund, or finance record is created.

**Traceability**: EVT-02; FR-008–FR-011; FR-020–FR-022; User Story 3; `contracts/events-management.md`; `contracts/events-read.md`.

### Tests first (must fail before implementation)

- [ ] T045 [P] [US3] Add cost-value unit tests for disabled cost, positive amount/currency, missing amount/currency, zero, negative, malformed, and precision boundary values in `tests/unit/events/test_event_cost_validation`
- [ ] T046 [P] [US3] Add contract tests for `Free` versus amount/currency display and unpublished manager-only cost visibility in `tests/contract/events/test_event_cost_visibility`
- [ ] T047 [P] [US3] Add integration tests proving cost changes are audited and create no finance/fee/payment side effects in `tests/integration/events/test_event_cost_flow`
- [ ] T048 [P] [US3] Add end-to-end tests for free and cost-bearing event setup and audience display in `tests/e2e/events/test_event_cost_journey`

### Implementation

- [ ] T049 [P] [US3] Implement `EventCost` domain entity in `backend/events/domain/event_cost` with enabled flag, decimal amount, currency, and audit linkage; enabled cost requires one positive amount and currency
- [ ] T050 [US3] Implement cost validation and update policy in `backend/events/domain/event_cost_policy`, rejecting zero/negative/malformed/currency-less values without partial state
- [ ] T051 [US3] Integrate optional cost into create/edit application commands in `backend/events/application/event_setup_service`, auditing cost changes and preserving published state on correction
- [ ] T052 [US3] Extend management handlers in `backend/events/api/events_management` to accept and validate optional cost without invoking finance or messaging services
- [ ] T053 [US3] Extend authorized read projection in `backend/events/api/events_read` to return `Free` or configured amount/currency only according to lifecycle and audience visibility rules
- [ ] T054 [US3] Implement cost controls and accessible free/amount/currency display in `frontend/events/management/event_cost` and `frontend/events/audience-view/event_cost_display`
- [ ] T055 [US3] Add an integration guard in `backend/events/infrastructure/integrations/event_side_effect_guard` proving event cost operations cannot create finance records or outbound messages

**Checkpoint**: All three stories are independently verifiable; EVT-01, EVT-02, and EVT-03 are implemented without expanding into billing, registration, attendance, or delivery.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Complete cross-story quality gates and verify approved integration boundaries.

- [ ] T056 [P] Add portal/reminder read-contract tests in `tests/contract/events/test_events_read_consumers` proving current audience authorization, field minimization, and read-only behavior when messaging delivery is unavailable
- [ ] T057 [P] Add accessibility and localization tests in `tests/e2e/events/test_event_accessibility_localization` covering keyboard operation, visible focus, associated errors, English base text, configured time zone, and configured currency/PKR display where configured
- [ ] T058 [P] Add performance fixture and measurements in `tests/performance/events/test_event_views_and_commands` proving 95% of normal setup, lifecycle, and audience-filtered view operations are usable within 2 seconds under the agreed school fixture
- [ ] T059 [P] Add security/privacy regression tests in `tests/integration/events/test_event_privacy_regressions` covering cross-school isolation, inactive audience members, unauthorized history access, secret/log redaction, and no protected data on authorization failure
- [ ] T060 Run every scenario in `quickstart.md`, record evidence, and trace each result to `tests/evidence/events/EVT-01-EVT-03-validation`
- [ ] T061 Update `backend/events/README.md`, `frontend/events/README.md`, and `tests/events/README.md` with final ownership, permission, failure, audit, backup/restore, and operational assumptions
- [ ] T062 [P] Add published-event edit tests in `tests/integration/events/test_published_event_edits` covering immediate detail/schedule visibility, audience replacement, access removal/addition, before/after history, and rejection of edits that leave no active audience
- [ ] T063 [P] Run and record timed manager setup usability and first-review state/cost recognition scenarios in `tests/evidence/events/event_usability`, verifying SC-001 (at least 90% create a valid unpublished event with audience within 3 minutes) and SC-006 (at least 90% correctly distinguish free, published, postponed, cancelled, and completed on first review)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies; T002–T005 can run in parallel after T001.
- **Foundational (Phase 2)**: Depends on T001; T007–T010 and T013–T015 can run in parallel where files do not overlap. T011–T012 depend on persistence/adapter seams.
- **US1 (Phase 3)**: Depends on T006–T015. T016–T021 are tests first; T022–T030 implement setup after tests fail.
- **US2 (Phase 4)**: Depends on foundational phase and event/audience persistence seams from US1; transition tests and domain rules remain independently testable.
- **US3 (Phase 5)**: Depends on foundational phase and event setup/read seams from US1; no dependency on finance or messaging implementation.
- **Polish (Phase 6)**: Depends on the desired US1–US3 increments.

### User Story Dependencies

- **US1 (P1)**: Foundational only; MVP and first implementation increment.
- **US2 (P1)**: Foundational plus event/audience aggregate seams from US1.
- **US3 (P2)**: Foundational plus event setup/read seams from US1; no finance or messaging implementation.

### Parallel Opportunities

- T002–T005 can run in parallel after T001.
- T007–T010 and T013–T015 can run in parallel within foundational work.
- All story test tasks marked `[P]` can run in parallel before implementation.
- US1, US2, and US3 test/domain tasks can be split across developers after foundational contracts are agreed; shared-file integration tasks remain sequenced.
- T056–T059 can run in parallel during polish.
- T062 can run alongside other integration tests; T063 can run after the management and audience views are available.

## Parallel Example: User Story 1

```text
Task T016: Required-field tests in tests/unit/events/test_event_setup_validation
Task T017: Schedule tests in tests/unit/events/test_event_schedule_validation
Task T018: Audience tests in tests/unit/events/test_event_audience_resolution
Task T019: Management contract tests in tests/contract/events/test_events_management_setup
Task T020: Setup integration tests in tests/integration/events/test_event_setup_flow
Task T021: Setup E2E tests in tests/e2e/events/test_event_setup_visibility
```

## Implementation Strategy

### MVP First (US1 only)

1. Complete Setup and Foundational phases.
2. Write and fail US1 tests before implementation.
3. Implement event setup, audience resolution, manager-only unpublished visibility, and audit history.
4. Run the US1 independent test and demonstrate no unauthorized visibility.
5. Stop for review or demo before adding lifecycle and cost behavior.

### Incremental Delivery

1. Add US1 for event setup/audience (EVT-01) and validate independently.
2. Add US2 for lifecycle/status history (EVT-03) without requiring messaging or finance.
3. Add US3 for optional informational cost (EVT-02) and prove no financial side effects.
4. Run portal/messaging boundary, privacy, accessibility, localization, performance, and quickstart evidence tasks.

## Traceability Summary

| Requirement | Tasks |
|---|---|
| EVT-01 Event setup & audience | T016–T030, T056–T061 |
| EVT-02 Optional event cost | T045–T055, T056–T061 |
| EVT-03 Event lifecycle | T031–T044, T056–T061 |
| SC-001 and SC-006 usability outcomes | T063 |
| Published event edit/audience visibility behavior | T062 |

## Notes

- `[P]` means the task can run in parallel because it uses different files and has no dependency on incomplete work.
- Every task has a checkbox, sequential ID, required story label for story tasks, and an exact target path.
- No task introduces registration, attendance, billing, payment, outbound messaging, recurrence, new roles, or new audience-directory ownership.
- Before code tasks begin, bind the extension-free module paths to the selected application stack without changing contracts or traceability. Authorization must use existing ROL-configured assignments; absence of a suitable assignment blocks implementation pending an approved requirements change.
