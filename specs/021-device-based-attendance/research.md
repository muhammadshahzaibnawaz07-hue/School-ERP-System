# Research and Design Decisions

## Device selection

**Decision** — The user identified ZKTeco ADMS as the intended integration. The terminal model remains unspecified. Design against a simulated system-initiated retrieval contract.

**Rationale** — DEV-01 and DEV-02 do not name a device or protocol. The approved direction provides a useful planning boundary without claiming hardware support.

**Alternatives considered** — Binding the design to a guessed vendor would create an unverified dependency. Allowing unsolicited submissions would conflict with the approved direction.

## Protocol and device conformance

**Decision** — No protocol has been selected or researched as an approved integration. When the model is selected, use its official documentation to verify retrieval support, event fields, identity representation, time semantics, duplicate identity and failure outcomes.

**Rationale** — Those properties determine whether the device meets the agreed boundary. No protocol or security mechanism can be verified from an unnamed model.

**Alternatives considered** — A generic protocol claim would imply compatibility without evidence.

## Attendance ownership

**Decision** — Resolve a device identity to one existing person, then request the applicable attendance operation from the existing owner. Preserve manual entries on conflict and flag the event for review.

**Rationale** — Existing student and staff attendance rules remain authoritative and historical changes remain attributable.

**Alternatives considered** — A separate device attendance ledger would duplicate business rules.

## Repeated and delayed events

**Decision** — Deduplicate repeat delivery of the same event. Evaluate distinct scans under existing attendance rules. Do not apply offline or delayed events. The device contract must define event identity and time interpretation.

**Rationale** — This follows the clarification and avoids silently changing historical attendance.

**Alternatives considered** — Applying buffered events would require a different approved policy.

## Device access and credentials

**Decision** — Use the existing permission boundary and platform credential facilities. The eventual device contract must document its supported authentication model and credential reference lifecycle before hardware integration.

**Rationale** — The device has not been selected and no particular credential mechanism is established.

**Alternatives considered** — Selecting device credentials now would assume capabilities that have not been verified.

