# Device-Based Attendance Data Model

## Attendance Machine

- System device reference, selected model reference, enabled state, organizational scope, last connection outcome and time.
- A machine must be registered and enabled before its events are applied. A failed connection does not make it connected.
- The model reference remains unassigned until selection. No physical device is certified by this design.

## Credential Reference

- Reference to the platform-managed device credential, owning device and lifecycle status.
- Store only the reference in the device record. Credential content is outside attendance records and ordinary audit details.
- The device-specific credential format and lifecycle are deferred to the selected contract.

## Device Person Mapping

- Device reference, machine person identifier, existing person reference, person type, scope, effective state and change history.
- A device and machine person identifier resolve to exactly one existing student or teacher. Reject ambiguous or duplicate links.
- An authorized operator creates or changes the mapping. Earlier events retain the mapping reference used at processing time.

## Device Attendance Event

- Device reference, source event identity, machine person identifier, source time and its interpretation, received time, resolved person reference, attendance reference when applicable, outcome and reason.
- Outcomes are accepted, rejected or unresolved. Acceptance follows successful attendance persistence.
- Repeated delivery of the same event returns its prior outcome without another attendance change. Distinct scans follow existing attendance rules.

## Synchronization Run

- Device reference, start and finish time, retrieval outcome, event counts and failure context.
- Retrieval runs only against an enabled device. A failed run is visible to authorized operators. No offline buffer or delayed application is included.

## Conflict

- Event reference, existing attendance reference, conflict reason and review outcome.
- A conflicting manual entry remains current. An authorized attendance owner handles any correction through the existing correction process.

## Audit Entry

- Action, actor or source device, time, affected reference, outcome and change context.
- Preserve device and mapping changes, event results, failures and correction history. Entries are append only and exclude credential contents.

## Relationships

A machine has mappings and retrieval runs. An event belongs to a machine and may resolve to one mapping and one existing attendance record. Conflicts and audit entries refer to the original event. Attendance records remain owned by the existing attendance capability.
