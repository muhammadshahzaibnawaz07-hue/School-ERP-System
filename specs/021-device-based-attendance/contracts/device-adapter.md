# Device Adapter Contract

## Scope

This is a logical contract for the simulator and future device integration. It does not identify a wire protocol or supported vendor.

## Operations

| Operation | Input | Result |
|---|---|---|
| Check connection | Registered device reference | Connected or failed outcome with time |
| Retrieve events | Registered device reference and retrieval context | Events or a failure outcome |
| Apply attendance | Resolved person, source event reference and interpreted event time | Accepted attendance reference, conflict, rejection or unresolved outcome |
| Record outcome | Device and event references, result and reason | Audit reference |

The device adapter owns connection checks and retrieval. The attendance owner owns the attendance operation. An adapter cannot directly change attendance records.

## Event requirements

Each event needs a stable source identity or approved equivalent, a machine person identifier and interpretable source time. The selected device contract must define how these are obtained. Reject invalid or ambiguous inputs. Do not apply delayed events.

## Failure and repeat behavior

Report retrieval and persistence failures without claiming attendance success. Repeated delivery returns the original outcome. A manual conflict leaves the existing entry intact and creates a review flag. The simulator can exercise each outcome without hardware.

## Device selection boundary

Before hardware integration, document the named model, official protocol documentation, connection direction, credential reference handling, time semantics, event identity and failure behavior. Verify the model against this contract. No compatibility is implied for other devices.
