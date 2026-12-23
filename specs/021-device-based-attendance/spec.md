# Feature Specification: Device-Based Attendance

**Feature Branch**: `021-device-based-attendance`

**Created**: 2026-12-16

**Status**: Draft — DEV-01/DEV-02 scope; physical device validation pending

**Input**: User description: "Create the Device-Based Attendance feature using only DEV-01 and DEV-02 from Requirements.md. Cover connecting an attendance machine to the system and allowing students and teachers to mark attendance through it. Define authorized setup actors, device and user identity mapping, attendance-event behavior, integration boundaries requiring clarification, invalid or duplicate event handling, synchronization and failure behavior, security, audit history, assumptions, dependencies on existing attendance and user records, exclusions, traceability, and measurable success criteria. Do not claim compatibility with unnamed vendors or invent biometric, RFID, QR, offline, or cloud behavior without clarification."

## Scope Authority

`Requirements.md` is unchanged and is the sole product-scope authority for this feature: DEV-01, “Connect machine to System,” and DEV-02, “Student & Teacher both mark attendance.” The system requests attendance events from the machine; the selected model must support this connection direction. The machine is an attendance input channel. It does not replace the system's existing user identities or attendance record ownership and rules. The feature covers setup and attendance events from a connected machine for existing students and teachers. The first release is limited to one device model. ZKTeco ADMS is the user's stated integration choice. The terminal model and contract must be selected before physical integration. This does not imply support for other models or vendors. The hardware protocol, capture technology, and connectivity model remain open for clarification. Existing requirements for attendance and user records are dependencies; they do not authorize additional feature scope here.

## Clarifications

### Session 2026-12-16

- Q: Which attendance-machine type and vendor boundary should DEV-01 support? → A: Support one device model for the first release. ZKTeco ADMS is the stated integration choice. Select the terminal model and contract before physical integration.
- Q: Should the system request attendance events from the machine, or should the machine send them to the system? → A: The system requests events from the machine; the selected model must support this direction.
- Q: Which existing users should be allowed to set up and manage attendance machines? → A: Only existing users who hold an explicit device-management permission.
- Q: How should a machine identity be linked to an existing student or teacher record? → A: An authorized operator explicitly links each machine identity to exactly one existing student or teacher, with a uniqueness check.
- Q: How should the system handle repeated or delayed machine scans and conflicts with manually entered attendance? → A: Accept events only while the machine is connected; re-delivery of the same machine event is idempotent; distinct scans follow existing attendance rules; preserve conflicting manual entries and flag them for authorized review; report failed or unresolved delivery.

Until the specific model/vendor and integration contract are selected, no machine may be treated as compatible based on brand, protocol, biometric, RFID, QR, offline, or cloud assumptions. Events lacking a verified person mapping or an agreed event contract must not create or alter attendance records.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Connect an Attendance Machine (Priority: P1)

An authorized system operator connects and configures an attendance machine so that the system can receive attendance input from it.

**Why this priority**: DEV-01 requires connecting a machine to the system; student and teacher use depends on an established, controlled connection.

**Independent Test**: Using a supported machine and an authorized setup actor after the integration contract is approved, verify the machine can be registered and its connection status can be checked without granting setup access to unauthorized users.

**Acceptance Scenarios**:

1. **Given** an authenticated actor with the approved device-setup permission and an in-scope machine contract, **When** the actor registers and configures a machine, **Then** the system records its configured identity and reports whether the connection is available.
2. **Given** an actor without the approved setup permission, **When** the actor attempts to register, change, disable, or reconnect a machine, **Then** the system denies the operation and records the security-relevant outcome.
3. **Given** an unrecognized machine or a failed connection check, **When** setup is attempted, **Then** the system does not mark the machine connected or accept its events as valid attendance.

### User Story 2 - Mark Attendance as a Student or Teacher (Priority: P1)

A student or teacher presents themselves at a connected attendance machine and has an attendance event recorded against their existing system identity and attendance record, according to the approved event rules.

**Why this priority**: DEV-02 explicitly names both students and teachers as attendance users.

**Independent Test**: With one existing student and one existing teacher mapped under the approved contract, submit one valid event for each through a connected machine and verify both are attributed to the correct existing person and attendance record; submit an unknown identity and verify no attendance is changed.

**Acceptance Scenarios**:

1. **Given** a connected, authorized machine and a uniquely mapped student with an eligible attendance record, **When** the system retrieves a valid event for the student, **Then** the system records it for that student under the approved attendance rules.
2. **Given** a connected, authorized machine and a uniquely mapped teacher with an eligible attendance record, **When** the system retrieves a valid event for the teacher, **Then** the system records it for that teacher under the approved attendance rules.
3. **Given** a submitted event cannot be tied unambiguously to an existing student or teacher, **When** the system receives it, **Then** it rejects or quarantines the event for authorized review and makes no attendance change.
4. **Given** the person has no eligible attendance record or applicable attendance rule, **When** an event is received, **Then** the system does not invent a record or rule and reports the event as unresolved according to the approved handling process.

### User Story 3 - Diagnose and Reconcile Device Events (Priority: P2)

An authorized operator can identify connection or event failures and understand whether each received event was accepted, rejected, or remains unresolved, without losing the system's attendance history.

**Why this priority**: Attendance input must be accountable and recoverable when external devices or their connection fail.

**Independent Test**: Exercise invalid, repeated, delayed, and unavailable-connection cases under the approved integration contract; verify event outcomes are visible to authorized operators, do not silently corrupt records, and can be reconciled through an approved process.

**Acceptance Scenarios**:

1. **Given** an invalid event or an event from an unauthorized device, **When** it is received, **Then** it is rejected without changing attendance and a non-sensitive outcome is recorded for investigation.
2. **Given** an event is repeated, **When** the system evaluates it under the approved duplicate key and policy, **Then** it does not create unintended duplicate attendance and its outcome is traceable.
3. **Given** the machine connection or synchronization is unavailable, **When** events cannot be retrieved or processed, **Then** the system reports the failure and does not claim those events were recorded. Offline and delayed events are not applied.

### Edge Cases

- A device identifier is unknown, disabled, duplicated, or impersonated.
- A machine identity maps to no system person or to multiple people, or a mapping is stale after a person record changes.
- The event refers to a person who is inactive, outside the relevant school or attendance scope, or has no applicable attendance record.
- The event has missing, malformed, future, stale, or timezone-ambiguous time or identity data.
- The same event is delivered more than once, concurrently, or after a prior event has already changed attendance.
- Student and teacher events use different source-owned attendance rules or schedules; the device feature does not infer those rules.
- A connection fails during setup, event transfer, or acknowledgement; the user must not be told that unconfirmed attendance was successfully recorded.
- A device reports success but the system cannot persist the event; no partial attendance change is represented as complete.
- A person or device mapping is changed after earlier events; prior audit history remains attributable to the mapping used at the time.
- An operator attempts a device or mapping action beyond their authorized school or organizational scope.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST support connecting one first-release attendance-machine model through an approved device integration contract. The system requests events from the machine, and the selected model MUST support that direction. The exact model and contract must be selected before physical integration. (DEV-01)
- **FR-002**: Only existing users with an explicit device-management permission MUST be able to register, configure, test, disable, or reconnect devices. The system MUST deny setup actions by default when that permission is absent. (DEV-01)
- **FR-003**: The system MUST maintain an identifiable association between the enabled machine and the system's authorized device record; events from unknown or disabled devices MUST NOT change attendance. (DEV-01)
- **FR-004**: An authorized operator MUST explicitly link each machine-reported person identity to exactly one existing student or teacher record before accepting attendance events for that identity. The system MUST reject duplicate mappings and MUST NOT accept events with absent or ambiguous mappings. (DEV-02)
- **FR-005**: The system MUST allow both students and teachers to mark attendance through an enabled connected machine, attributing each accepted event to the matching existing user and applicable existing attendance record. (DEV-02)
- **FR-006**: The feature MUST use existing attendance records, identity records, authorization, and attendance rules as authoritative. It MUST NOT create a parallel attendance ledger or infer eligibility, present/absent status, schedules, or correction rules that the existing attendance owner has not defined. (DEV-02)
- **FR-007**: The system MUST validate device authorization, person mapping, event fields, timestamp validity, and applicability under the approved event contract before any attendance change. Invalid events MUST fail without partial attendance state. Events are accepted only while the machine is connected; delayed or offline events MUST NOT be applied. (DEV-01, DEV-02)
- **FR-008**: Duplicate recognition MUST use a stable event identity or an explicitly approved equivalent rule. Re-delivery of the same machine event MUST be traceable to its original outcome and MUST NOT create additional attendance changes. Distinct scans are evaluated under existing attendance rules. (DEV-01, DEV-02)
- **FR-009**: The system MUST distinguish accepted, rejected, and unresolved events and MUST NOT report an event as recorded before the authoritative attendance record has been successfully updated. (DEV-02)
- **FR-010**: When device communication, synchronization, or attendance persistence fails, the system MUST expose a failure outcome to authorized operators and preserve sufficient context for investigation. It MUST NOT silently discard a known failed event or claim successful attendance recording. The system MUST report failed or unresolved delivery to authorized operators. It MUST NOT buffer or apply events received after connection loss; no offline support is included. (DEV-01, DEV-02)
- **FR-011**: When a machine event conflicts with an existing manual attendance entry, the system MUST preserve the manual entry, make no automatic overwrite, and flag the event for authorized review. (DEV-02)
- **FR-012**: The system MUST record an append-only audit history for device setup and status changes, identity mapping changes, event acceptance/rejection/unresolved outcomes, and any later correction. Each audit record MUST include actor or originating device, action, time, affected device/person/attendance reference, outcome, and reason/context sufficient for investigation without secrets or unnecessary personal data. (DEV-01, DEV-02)
- **FR-013**: Ordinary users and device event submission MUST NOT alter or delete audit history. Corrections to attendance MUST follow the existing attendance owner's authorized correction behavior and preserve the prior state and reason. (DEV-02)
- **FR-014**: Device credentials and other secrets MUST be protected from display, ordinary logs, and unauthorized access. Each device connection MUST authenticate the registered machine identity, and event receipt MUST be authorized only from that registered, enabled machine. Credential type and lifecycle are defined by the selected model's approved integration contract. (DEV-01)
- **FR-015**: Device, identity mapping, event, and audit data MUST be limited to the minimum needed for attendance attribution, secure operation, and investigation; access MUST respect the existing user, school, and attendance-record scopes. (DEV-01, DEV-02)
- **FR-016**: The system MUST provide authorized operators with device connection status and event outcomes sufficient to identify and investigate rejected or unresolved submissions. It MUST NOT expose another school's or unauthorized person's attendance details. (DEV-01, DEV-02)
- **FR-017**: The system MUST NOT claim support for an unnamed manufacturer, protocol, capture method, connectivity mode, offline queue, cloud service, or event timing guarantee. Those boundaries require explicit clarification and an approved contract before implementation. (DEV-01)

### Integration Boundaries Requiring Clarification

- Specific first-release device model/vendor and connection interface; device authentication and credential lifecycle; local, networked, or remote connection boundaries.
- Existing device enrollment/configuration authority and scope, including whether any existing role/permission currently covers these actions. No new role is authorized by this spec.
- Device-to-person mapping lifecycle and revocation remain to be defined. No biometric, RFID, QR, or other identity method is assumed.
- The meaning of a machine event and the existing attendance record/rule it may update, including event time, timezone, multiple events in one period, and out-of-window events.
- Stable event identifier, duplicate window/key, ordering, delivery acknowledgement, retries, failure recovery and operator reconciliation procedure; offline buffering and delayed-event application are out of scope, and manual entries are preserved on conflict with a flag for review.
- Whether device reported time is trusted and how clock drift or delayed delivery is evaluated.

### Key Entities

- **Attendance Machine**: An externally operated attendance device represented by an authorized system record, with configured identity, status, and connection context.
- **Device Person Mapping**: An authorized, operator-created, unique link between the machine's person identifier and one existing student or teacher record, with lifecycle and audit history.
- **Device Attendance Event**: A machine-originated submission with device identity, mapped person reference, event identity and time as defined by the approved contract, and processing outcome.
- **Existing Attendance Record**: The authoritative attendance record owned by the existing attendance capability; receives an accepted device event only under its applicable rules.
- **Device Audit Entry**: Append-only evidence of setup, mapping, event processing, failure, and correction activity.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In acceptance scenarios using each explicitly approved machine contract, 100% of valid test connection attempts by authorized setup actors reach a clearly reported connected or failed state; unauthorized setup attempts result in zero device configuration changes.
- **SC-002**: In an acceptance set containing at least 100 valid mapped events split across students and teachers, 100% are attributed to the intended existing person and attendance record under the approved rules, with zero cross-person attribution.
- **SC-003**: In an acceptance set of at least 100 unknown, ambiguous, malformed, or inapplicable events, zero events change an attendance record and 100% receive a visible rejected or unresolved outcome.
- **SC-004**: Replaying each event in a set of at least 100 duplicate submissions results in zero unintended additional attendance changes, and every replay is traceable to its original outcome.
- **SC-005**: In failure simulations covering connection loss, event retrieval failure, and attendance persistence failure, 100% of unconfirmed events are visibly distinguished from recorded attendance; none is reported as successfully recorded, and authorized operators can identify the failure outcome.
- **SC-006**: For 100% of sampled setup, mapping, event, and correction actions, an authorized reviewer can identify the actor or source, affected reference, time, action, and outcome from protected audit history without access to secrets.
- **SC-007**: In usability acceptance, at least 90% of representative student and teacher participants can complete one valid machine attendance action without assistance, and each receives an unambiguous outcome before leaving the machine interaction.

## Assumptions

- Existing student and teacher identities, authorization, and attendance records are available and remain authoritative.
- A machine is not considered connected or trusted merely because it can communicate; an authorized setup action and approved integration contract are required.
- The system must fail closed when device identity, person mapping, event validity, or attendance eligibility cannot be established.
- A setup actor must come from existing roles and permissions; DEV-01 does not authorize adding an administrator role or permission model. The specific current permission is unresolved.
- The system's existing attendance owner determines which attendance record an accepted event may update and how subsequent manual corrections work.
- No specific device vendor/model is implied until selected; no communications protocol, biometric/RFID/QR method, cloud service, synchronization schedule, or delivery guarantee is implied. Events are online-only; delayed/offline events are not applied.

## Dependencies

- Existing student and teacher user records with stable identifiers and current status.
- Existing attendance capability, including authoritative record ownership, applicable attendance rules, authorization boundary, and correction history.
- Existing roles and permissions for device setup and review, if such permissions exist; their applicability must be clarified before implementation.
- A named, documented device integration contract and operational access to the selected machine for conformance and failure acceptance.

## Exclusions

- Selecting or certifying a device vendor/model, or claiming compatibility with unlisted devices.
- Defining or implementing biometric, RFID, QR, PIN, camera, or other identification capture behavior absent clarification.
- Offline and delayed event application, including store-and-forward. Deployment topology and transport remain unselected.
- Replacing attendance rules, adding attendance reports or analytics, changing manual attendance flows, or changing existing student/teacher records.
- Creating new roles, access privileges, school policies, attendance statuses, schedules, or identity-enrollment policy not authorized by DEV-01/DEV-02.
- Payroll, payroll eligibility, parent notifications, disciplinary actions, or other downstream use of attendance.

## Traceability

| Requirement | Spec coverage |
|---|---|
| DEV-01 — Connect machine to System | FR-001–FR-003, FR-010–FR-016; User Story 1; Attendance Machine and Device Audit Entry |
| DEV-02 — Student & Teacher both mark attendance | FR-004–FR-015; User Story 2; Device Person Mapping, Device Attendance Event, Existing Attendance Record |








