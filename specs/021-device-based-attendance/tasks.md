# Tasks: Device-Based Attendance

**Input** [spec.md](spec.md), [plan.md](plan.md), [data-model.md](data-model.md), [adapter contract](contracts/device-adapter.md)

**Path assumption** The repository has no application runtime. These are proposed Python paths for simulation work. Confirm the application stack when source code is available.

**Scope** DEV-01 and DEV-02. ZKTeco ADMS is the user’s stated integration choice. The terminal model, protocol and compatibility with system-initiated retrieval remain unverified. The simulation represents the approved behavior only.

## Phase 1 — Setup

- [ ] T001 Create the feature and test packages in src/device_attendance/__init__.py and tests/device_attendance/__init__.py.
- [ ] T002 [P] Create deterministic student, teacher and attendance fixtures in tests/device_attendance/fixtures.py.
- [ ] T003 [P] Create simulated event fixtures with stable references and source times in tests/device_attendance/device_fixtures.py.

## Phase 2 — Foundation

For each behavior, observe the new test fail for the intended reason before implementation.

- [ ] T004 [P] Write event validation tests in tests/device_attendance/test_event_model.py for required fields, times and outcome values.
- [ ] T005 [P] Write mapping uniqueness tests in tests/device_attendance/test_mapping_model.py for one device identity resolving to one person.
- [ ] T006 Implement event fields and outcomes in src/device_attendance/events.py after T004.
- [ ] T007 Implement device and mapping records in src/device_attendance/models.py after T005.
- [ ] T008 Define logical retrieval and attendance owner boundaries in src/device_attendance/ports.py from specs/021-device-based-attendance/contracts/device-adapter.md.
- [ ] T009 [P] Write acceptance simulation scenarios in tests/device_attendance/test_device_workflow.py for both person types, repeated delivery, conflicts, failure, audit history and SC-002 through SC-004 sets of at least 100 events each. Keep these failing until each story is implemented.

## Phase 3 — User Story 1 — Connect an Attendance Machine

**Independent test** Simulate successful and failed connection checks and system-requested retrieval. DEV-01.

- [ ] T010 [P] [US1] Write adapter contract tests in tests/device_attendance/test_adapter_contract.py for connection status, requested retrieval and failure results.
- [ ] T011 [P] [US1] Write registration and connection outcome tests in tests/device_attendance/test_devices.py for success and failure.
- [ ] T012 [US1] Implement deterministic simulated retrieval in src/device_attendance/simulator.py after T010.
- [ ] T013 [US1] Implement registration state and connection outcomes in src/device_attendance/devices.py after T011.

## Phase 4 — User Story 2 — Mark Attendance as a Student or Teacher

**Independent test** Retrieve a valid event for each person type and an unknown identity. Verify only the matching existing attendance records change. DEV-02. Requires US1.

- [ ] T014 [P] [US2] Write mapping workflow tests in tests/device_attendance/test_mappings.py for explicit links, ambiguity, inactive people and changed mappings.
- [ ] T015 [P] [US2] Write attendance owner contract tests in tests/device_attendance/test_attendance_contract.py for student and teacher attribution and unavailable records.
- [ ] T016 [P] [US2] Write replay and concurrent delivery tests in tests/device_attendance/test_deduplication.py for one attendance effect per source event.
- [ ] T017 [P] [US2] Write manual conflict tests in tests/device_attendance/test_conflicts.py for preserving the manual entry and flagging review.
- [ ] T018 [US2] Implement operator mapping in src/device_attendance/mappings.py after T014.
- [ ] T019 [US2] Implement repeat outcome reuse in src/device_attendance/deduplication.py after T016.
- [ ] T020 [US2] Implement conflict outcomes in src/device_attendance/conflicts.py after T017.
- [ ] T021 [US2] Implement event resolution and attendance owner delegation in src/device_attendance/processing.py after T015 and T018–T020.

## Phase 5 — User Story 3 — Diagnose and Reconcile Device Events

**Independent test** Simulate retrieval failure, delayed events, conflicting entries and persistence failure. Verify visible outcomes and preserved history. DEV-01 and DEV-02. Requires US1 and US2.

- [ ] T022 [P] [US3] Write synchronization tests in tests/device_attendance/test_sync.py for online retrieval, connection loss and rejection of delayed events.
- [ ] T023 [P] [US3] Write audit tests in tests/device_attendance/test_audit.py for device, mapping, event, conflict and correction history.
- [ ] T024 [P] [US3] Write persistence failure tests in tests/device_attendance/test_failures.py for no partial attendance change and no success confirmation.
- [ ] T025 [P] [US3] Write status feedback tests in tests/device_attendance/test_status_feedback.py for readable success, failure and unresolved states without reliance on color.
- [ ] T026 [US3] Implement append only history in src/device_attendance/audit.py after T023.
- [ ] T027 [US3] Implement retrieval runs and failure outcomes in src/device_attendance/synchronization.py after T022 and T024.
- [ ] T028 [US3] Connect audit outcomes and readable status feedback in src/device_attendance/synchronization.py and src/device_attendance/status.py after T025–T027.
- [ ] T029 [US3] Complete the end to end simulation in tests/device_attendance/test_device_workflow.py against T009, including correction history and failure visibility.

## Phase 6 — Validation

- [ ] T030 [P] Run the acceptance sets prepared in T009 from tests/device_attendance/test_device_workflow.py and record outcomes in specs/021-device-based-attendance/quickstart.md.
- [ ] T031 [P] Document the SC-007 participant usability procedure and 90 percent completion target in specs/021-device-based-attendance/quickstart.md.
- [ ] T032 Review DEV-01 and DEV-02 coverage and record simulation commands and results in specs/021-device-based-attendance/quickstart.md once the runtime exists.
- [ ] T033 Record the remaining terminal model and protocol questions in specs/021-device-based-attendance/research.md without claiming compatibility.

## Dependencies and parallel work

Complete setup before foundation. US1 follows foundation. US2 uses the US1 simulator. US3 uses the US2 attendance workflow. T014–T017 and T022–T025 can be prepared in parallel after their shared fixtures and interfaces exist. T030 runs the acceptance tests written in T009 after the workflow implementation. Each behavior needs its failing test before its implementation.

## Delivery strategy

The first useful increment combines US1 and US2 in simulation. US3 completes failure visibility and history. Physical device validation remains pending the terminal documentation.

## Traceability

| Requirement | Tasks |
|---|---|
| DEV-01 | T003, T008–T013, T022, T026–T029, T032–T033 |
| DEV-02 | T002–T009, T014–T021, T023–T032 |

## Device authentication

The specification requires device authentication. Its implementation and security testing remain outside this task list. Physical integration is incomplete until that work is addressed.

