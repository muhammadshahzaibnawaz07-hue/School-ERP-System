# Event Audit Contract

## Audit entry

Each event audit entry contains:

- `audit_event_id`
- event identifier and school scope
- actor or system trigger
- action (`created`, `edited`, `audience_changed`, `cost_changed`, `published`, `postponed`, `cancelled`, `completed`, `history_viewed`, or `denied`)
- unambiguous timestamp
- outcome (`succeeded` or `denied`)
- permission/scope context
- reason where supplied or required
- before/after field summary for material changes
- correlation/request reference

## Rules

- Audit entries are append-only and protected from ordinary alteration/deletion.
- Before/after context must reconstruct event state and lifecycle history without secrets or unnecessary private directory data.
- Denied sensitive actions are recorded without exposing protected event values to the caller.
- Audit history reads require explicit authorization and are themselves auditable where supported by common policy.
