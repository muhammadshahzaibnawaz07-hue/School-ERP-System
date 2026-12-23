# Implementation Plan: Device-Based Attendance

**Branch**: `021-device-based-attendance` | **Date**: 2026-12-21 | **Spec**: [spec.md](spec.md)

## Summary

Plan DEV-01 and DEV-02 around a system-initiated event retrieval workflow. An authorized operator manages the device association and maps device identities to existing students or teachers. Accepted events are applied through the existing attendance owner. Online events only, repeat delivery is idempotent, and manual entries take precedence on conflict. The user identified ZKTeco ADMS as the intended integration. The terminal model and protocol contract remain unverified. This is a design for simulation and planning until that selection is made.

## Technical Context

- **Language and version** — No application runtime is present in this repository.
- **Dependencies** — Existing user, permission, student attendance and staff attendance capabilities. See [data-model.md](data-model.md).
- **Storage** — Use the existing persistence approach when available. Keep attendance authoritative in its owning module.
- **Testing** — Deterministic simulated device and existing attendance fixtures. Test framework follows the application stack.
- **Target platform** — School ERP application. Deployment topology is not established.
- **Project type** — Application feature with an external device boundary.
- **Performance and scale** — Validate the acceptance sets in the spec. Device polling interval and supported fleet size remain unspecified.
- **Constraints** — System requests events from the device. No offline event application or automatic replacement of manual entries. No vendor compatibility claim.

## Constitution Check

| Principle | Design evidence | Status |
|---|---|---|
| I Requirements authority | DEV-01 and DEV-02 traceability in spec and research | Pass |
| II Module ownership | Device workflow delegates attendance changes to the owning module | Pass |
| III–V Access and privacy | Existing permissions and record scope govern operations. Device identity and credential handling must follow the existing platform and selected contract | Design constraint recorded |
| VI Audit history | Append-only history of mapping, device and event outcomes | Pass |
| VII Validation | Reject invalid mappings and events. Deduplicate repeat delivery | Pass |
| VIII Test first | tasks.md schedules acceptance scenarios before implementation and runs them afterward | Pass for design |
| IX Reliability | Confirm attendance only after persistence. Report failures and preserve history | Pass |
| X Accessible interfaces | Setup and status feedback must be understandable without color alone and use existing localized interface conventions | Pass for design |

The terminal model and contract remain deferred. ZKTeco ADMS is the stated integration choice. No physical device conformance or protocol research result is claimed. Existing permission availability and attendance interfaces must be confirmed against the application when it exists.

## Project Structure

### Documentation

```text
specs/021-device-based-attendance/
  spec.md
  plan.md
  research.md
  data-model.md
  contracts/device-adapter.md
  quickstart.md
```

### Source Code

No application source tree is present. Place the workflow in the existing attendance integration area and use the owning modules' public interfaces once the application structure is available. Keep the simulator in the test area. No additional service is required by this design.

## Design Review

The design preserves existing attendance ownership and uses a single device boundary. The model and protocol selection can be attached to that boundary without changing attendance rules. Physical conformance, actual credential handling and deployment decisions remain open until the device is selected. Review these against the constitution before integrating hardware.

## Complexity Tracking

No additional service or parallel attendance ledger is proposed.

