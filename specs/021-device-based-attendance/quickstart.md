# Device-Based Attendance Validation Guide

## Prerequisites

Use the application test environment when available, existing student and teacher fixtures, an authorized operator and a simulated device. The repository currently contains design documents only, so no executable test command is available yet.

## Simulation scenarios

| Scenario | Expected result | Trace |
|---|---|---|
| Authorized setup and successful connection | Device identity recorded and connected status shown | DEV-01, SC-001 |
| Setup without permission | Denied with no configuration change | DEV-01, SC-001 |
| Valid student and teacher events | Each updates only the matching existing attendance record | DEV-02, SC-002 |
| Missing, ambiguous or inactive mapping | No attendance change and visible outcome | DEV-02, SC-003 |
| Replay the same event concurrently | One attendance effect and traceable repeat outcomes | DEV-02, SC-004 |
| Distinct scans | Existing attendance rules determine applicability | DEV-02, FR-008 |
| Delayed event or connection loss | No delayed attendance applied and failure visible | DEV-01 and DEV-02, SC-005 |
| Manual entry conflicts | Manual entry preserved and review flagged | DEV-02, FR-011 |
| Persistence failure | No success confirmation or partial attendance change | DEV-02, SC-005 |
| Audit review | Authorized reviewer can trace actor, time, reference and outcome | DEV-01 and DEV-02, SC-006 |

## Run procedure

1. Configure the simulator with one enabled device and separate student and teacher mappings.
2. Run each scenario with isolated attendance fixtures and inspect the owning attendance records and audit outcomes.
3. Repeat the acceptance sets specified in [spec.md](spec.md), including concurrent replays.
4. Verify failure visibility and that unauthorized operators cannot view or change protected records.
5. After selecting hardware, repeat the applicable scenarios against the documented device contract and record any gaps before deployment.

## Hardware validation

The simulation demonstrates the proposed workflow only. Device conformance remains unverified until a model and protocol are selected.
