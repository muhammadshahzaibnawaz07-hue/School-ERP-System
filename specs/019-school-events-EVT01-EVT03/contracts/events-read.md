# Events Read Contract

This is the read-only boundary for authenticated audience views, student portals, and existing event-reminder/notice capabilities.

## Caller and scope

- Caller must be authenticated for protected event data.
- The events module resolves current school, role, class/section, individual, and active-account membership through authoritative boundaries.
- A caller receives no record when they are not an authorized event manager or current member of the event audience.

## Visibility rules

| Event state | Event manager | Current selected audience member | Other user |
|---|---|---|---|
| `unpublished` | View/edit within scope | Not visible | Not visible |
| `published` | View within scope | Visible | Not visible |
| `postponed` | View within scope | Visible with replacement schedule | Not visible |
| `cancelled` | View within scope | Visible as historical/cancelled with reason | Not visible |
| `completed` | View within scope | Visible as historical/completed | Not visible |

## Returned fields

Authorized reads may return event identifier, title, description, date, start/end time, school time zone, location, lifecycle state, applicable reason, and cost display. In every post-publication state, cost display is `Free` when disabled (meaning the organizer indicates attendees have no event cost) or amount plus configured currency when enabled. Unpublished cost is never returned to audience members.

## Consumer boundary

Consumers may read current authorized event information and lifecycle state. Consumers MUST NOT mutate events, create financial records, send messages, or bypass audience authorization. Messaging delivery, templates, retries, provider outcomes, and portal layout remain outside this contract.
