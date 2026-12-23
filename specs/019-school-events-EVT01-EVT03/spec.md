# Feature Specification: School Events

**Feature Branch**: `019-school-events-EVT01-EVT03`

**Created**: 2026-12-15

**Status**: Draft

**Input**: User description: "Create the School Events feature using only EVT-01 through EVT-03 from Requirements.md. Cover event setup and audience, optional event costs, and the event lifecycle states published, cancelled, postponed, and completed. Define authorized actors, event information, audience selection, optional-cost behavior, permitted lifecycle transitions, validation, notification dependencies only where justified, audit history, edge cases, assumptions, exclusions, traceability, and measurable success criteria."

## Scope and Traceability

This feature implements only the School Events requirements:

- **EVT-01**: Event setup & audience
- **EVT-02**: Every event costs (optional) not for all
- **EVT-03**: Event lifecycle like published, cancel, postponed, or completed

The existing roles-and-permissions capability determines which authenticated users receive event-management authority. This specification does not create new roles or permissions.

## Clarifications

### Session 2026-12-15

- Q: Which event information must be required before an event can be published? → A: Require title, description, date, start time, end time, location, and at least one audience.
- Q: Which audience types may an event manager select? → A: Allow school-wide, role-based, class/section-based, and individually selected existing users or groups.
- Q: How should optional event cost information be shown to the selected audience? → A: Show “Free” or the amount and currency to the selected audience after publication; keep unpublished cost details manager-only.
- Q: What should be the initial state and visibility of every newly created event? → A: Start every event as `unpublished`; only authorized event managers can view or edit it until publication.
- Q: When an already published event’s description, location, audience, or cost changes without a lifecycle transition, should it remain published and show the change immediately? → A: Keep it published; apply changes immediately to the authorized audience and audit before/after values.
- Q: Should an event be allowed to become `completed` only after its scheduled end time has passed? → A: Allow `completed` only after the scheduled end time has passed.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Set Up an Event and Audience (Priority: P1)

An authorized event manager creates an event with enough information for the school community to understand what it is, when and where it occurs, and who can see it. The manager may save it before publication while details are being completed.

**Why this priority**: A trustworthy event record and correctly scoped audience are the foundation of all other event behavior.

**Independent Test**: As an authenticated user with the existing event-management permission, create an event, select an audience, save it as unpublished, and verify that the record contains the supplied details and is not visible to unauthorized audiences.

**Acceptance Scenarios**:

1. **Given** an authorized event manager, **When** they provide a title, description, date, start time, end time, location, and audience and save the event, **Then** the event is stored as unpublished with those values and an audit entry identifies the actor and time.
2. **Given** an event with a selected audience, **When** an audience member views events, **Then** they can see the event only when they belong to the selected audience and the event is published.
3. **Given** a user without event-management permission, **When** they attempt to create, edit, publish, or change an event, **Then** the action is denied and no event data is changed.
4. **Given** an authorized event manager editing an unpublished event, **When** they change its audience, **Then** the new audience replaces the prior selection, the change is auditable, and the event remains unpublished.

### User Story 2 - Publish and Manage the Event Lifecycle (Priority: P1)

An authorized event manager publishes a validated event and can later record that it was postponed, cancelled, or completed. The lifecycle state communicates the event's current operational status to its authorized audience.

**Why this priority**: Clear lifecycle states prevent people from relying on stale event information.

**Independent Test**: Create a valid unpublished event, apply each permitted transition, and verify the resulting state, visibility behavior, rejection of forbidden transitions, and audit history.

**Acceptance Scenarios**:

1. **Given** a complete unpublished event, **When** the authorized event manager publishes it, **Then** its state becomes `published`, it becomes visible to its selected audience, and the transition is recorded.
2. **Given** a published event, **When** the authorized event manager postpones it with a replacement date and time, **Then** its state becomes `postponed`, the replacement schedule is shown, and the prior schedule and reason are retained in audit history.
3. **Given** a published or postponed event, **When** the authorized event manager cancels it with a reason, **Then** its state becomes `cancelled`, the cancellation reason is shown to authorized viewers, and it is not presented as an upcoming event.
4. **Given** a published or postponed event whose occurrence has ended, **When** the authorized event manager marks it completed, **Then** its state becomes `completed` and the event remains available as historical information to authorized viewers.
5. **Given** a cancelled or completed event, **When** any user attempts to publish, postpone, cancel, or complete it again, **Then** the transition is rejected and the existing state and history are unchanged.

### User Story 3 - Record an Optional Event Cost (Priority: P2)

An authorized event manager can identify that an event has a cost, or explicitly leave it free. A cost is visible as event information but does not automatically create a fee, invoice, payment obligation, or finance transaction.

**Why this priority**: Schools need to communicate cost-bearing and free events without making every event financial.

**Independent Test**: Create one free event and one cost-bearing event, verify their displayed cost behavior, reject invalid amounts, and confirm that neither creates a billing or payment record.

**Acceptance Scenarios**:

1. **Given** an event manager creating or editing an event, **When** they leave cost disabled, **Then** the event is marked free/no cost and no amount is required or displayed.
2. **Given** an event manager creating or editing an event, **When** they enable cost and provide a positive amount and the applicable currency, **Then** the event stores and displays the cost to authorized viewers.
3. **Given** cost is enabled, **When** the amount is missing, zero, negative, or not a valid monetary value, **Then** the event is not saved and a clear validation message identifies the correction.
4. **Given** a cost-bearing event, **When** it is published, cancelled, postponed, or completed, **Then** its cost information follows the event record and no fee, invoice, receipt, refund, or payment transaction is created by this feature.

### Edge Cases

- An event cannot be published without a title, description, date, start time, end time, location, and at least one audience selection.
- The end time cannot be earlier than the start time; a same-day event must have a strictly later end time.
- A postponed event requires a replacement date and time and a reason; its previous schedule remains auditable.
- A cancelled event requires a reason; cancellation does not erase the event or its prior states.
- A completed event remains readable as history but cannot return to an active state.
- An event cannot be marked completed until its scheduled end time has passed; an early completion attempt is rejected without changing state.
- An audience selection that resolves to no active recipients is rejected before publication.
- Removing all audience members from an already published event is rejected; the manager must postpone or cancel it, or select a valid replacement audience through an auditable edit.
- Concurrent attempts to apply lifecycle changes are resolved so that only one valid transition is committed; a rejected attempt does not create a partial audit record.
- Re-saving unchanged details does not create a misleading change entry, but an explicit lifecycle action always creates a transition entry.
- If a referenced audience member becomes inactive after publication, the event remains intact and is no longer shown to that inactive member.

## Requirements *(mandatory)*

### Authorized Actors

- **Event manager**: an authenticated user whose existing role-permission assignments authorize event management within the relevant school scope. The feature adds no role or permission; implementation must bind to an already configured permission and must not invent one. If no suitable permission exists, implementation is blocked pending an approved requirements change. May create, edit, publish, postpone, cancel, complete, and view audit history only where separately authorized.
- **Audience member**: an authenticated student, guardian, teacher, staff member, or other existing school user who belongs to the selected audience. May view published, postponed, cancelled, and completed events available to that audience, but may not change them.
- **Unauthorized user**: any authenticated or unauthenticated caller without the applicable event access. Must not create, alter, or read protected event records.

### Event Information

- **FR-001**: The system MUST require a title, description, event date, start time, end time, location, and at least one audience selection before an event can be published.
- **FR-002**: The system MUST allow an authorized event manager to edit event information while the event is unpublished and to make auditable corrections to schedule, location, description, audience, or cost after publication; published-event changes MUST remain published, become visible immediately to the currently selected audience members whose membership is active, and preserve prior values in history. Audience members removed by an edit lose access immediately; newly selected active members gain access immediately. An edit MUST NOT leave a published event with no active audience.
- **FR-003**: The system MUST show an event’s title, description, date, time, location, current lifecycle state, and any applicable postponement or cancellation reason to authorized viewers; selected audience members MUST see either “Free” or the configured amount and currency in every post-publication state (`published`, `postponed`, `cancelled`, and `completed`).
- **FR-004**: The system MUST enforce school and other applicable access scope for event creation, editing, viewing, and audit history.

### Audience Selection

- **FR-005**: The system MUST allow the event manager to select one or more existing directory-based audiences: school-wide, role-based, class/section-based, or individually selected school members.
- **FR-006**: The system MUST resolve audience membership at display time so an event is visible only to current authorized members of its selected audience.
- **FR-007**: The system MUST prevent publication when audience selection is empty or resolves to no active recipients.

### Optional Cost

- **FR-008**: The system MUST support an event with no cost; no amount is required, and selected audience members MUST see “Free” in every post-publication state when cost is disabled. “Free” means the organizer indicates that attendees have no event cost; it does not create a financial transaction.
- **FR-009**: The system MUST support an optional cost with a positive monetary amount and applicable currency when cost is enabled.
- **FR-010**: The system MUST validate monetary values for a valid amount, reject zero or negative values, and reject a cost-enabled event with a missing amount or currency.
- **FR-011**: The system MUST treat event cost as informational only within this feature and MUST NOT create or modify fees, invoices, receipts, refunds, payment obligations, or finance transactions.

### Lifecycle and Validation

- **FR-012**: The system MUST create every new event in `unpublished` state and support the states `unpublished`, `published`, `postponed`, `cancelled`, and `completed`; an unpublished event MUST be visible only to authorized event managers until explicitly published.
- **FR-013**: The system MUST permit only these lifecycle transitions: `unpublished → published`; `published → postponed`, `published → cancelled`, or `published → completed`; and `postponed → published`, `postponed → cancelled`, or `postponed → completed`.
- **FR-014**: The system MUST reject all transitions from `cancelled` or `completed`, and MUST leave the event unchanged when a transition is rejected.
- **FR-015**: The system MUST require a complete valid event before publication, a replacement date/time and reason for postponement, a reason for cancellation, and a scheduled end time that has passed before completion.
- **FR-016**: The system MUST validate that the event date and times are valid in the school’s configured time zone and that the end time is later than the start time.
- **FR-017**: The system MUST return clear, non-sensitive validation or authorization feedback and MUST NOT save partial event changes after a failed request.

### Notification Dependencies

- **FR-018**: The system MUST NOT require message delivery, email, SMS, WhatsApp, or push notification services to create, publish, postpone, cancel, complete, or view an event.
- **FR-019**: The event record MUST be available for the existing authorized student event-reminder and notice/message capabilities to consume as a read-only dependency, if those capabilities are enabled; delivery, templates, retries, and provider outcomes remain outside this feature.

### Audit History

- **FR-020**: The system MUST keep an append-only history for event creation, material information changes, audience changes, cost changes, publication, postponement, cancellation, and completion.
- **FR-021**: Each audit entry MUST identify the actor, action, event, timestamp, outcome, and sufficient before/after context to explain the change, including reasons for postponement or cancellation, without storing secrets.
- **FR-022**: Ordinary event managers and audience members MUST NOT be able to alter or delete audit history; viewing it MUST require an existing role-permission assignment that separately authorizes event-history access within school scope.

### Key Entities

- **Event**: A school activity with descriptive information, schedule, location, audience, optional cost, current state, and timestamps.
- **Event audience**: The relationship between an event and the existing school users or audience groups allowed to view it.
- **Event cost**: Optional informational amount and currency associated with an event; it is not a financial transaction.
- **Event lifecycle history**: Append-only record of state transitions, reasons, actors, timestamps, and prior/current values.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In usability testing, at least 90% of authorized event managers can create and save a valid unpublished event with an audience in 3 minutes or less without assistance.
- **SC-002**: In authorization and visibility tests, 100% of published events are visible to every current selected audience member and to no unauthorized viewer.
- **SC-003**: In validation tests, 100% of invalid schedules, empty audiences, invalid costs, missing postponement details, and missing cancellation reasons are rejected without partial changes.
- **SC-004**: In lifecycle tests, 100% of permitted transitions succeed when preconditions are met and 100% of forbidden transitions are rejected without changing state.
- **SC-005**: In audit verification, 100% of event creations, material edits, cost/audience changes, and lifecycle transitions have an append-only entry containing actor, timestamp, outcome, and change context.
- **SC-006**: In task-completion testing, at least 90% of event managers correctly distinguish free, published, postponed, cancelled, and completed events on first review.
- **SC-007**: No event setup or lifecycle operation creates a fee, invoice, payment, refund, or outbound message as a side effect in scope verification.
- **SC-008**: Under the agreed normal school test fixture, 95% of event setup, lifecycle, and audience-filtered view operations complete within 2 seconds.

## Assumptions

- Existing authentication, school scoping, user directory, and roles-and-permissions capabilities are available and remain authoritative.
- Existing audience groups and school-member relationships can be selected without introducing a new audience-management feature.
- The school’s configured time zone is authoritative for event date/time validation and display.
- The school’s configured currency is used for event costs; this feature does not establish currency configuration.
- An event is initially `unpublished` so an authorized manager can complete and validate setup before public audience visibility.
- Event cost is informational only; a separate approved finance or fee requirement would be needed for collection or accounting.
- Historical audit records follow the project’s approved retention and backup policy.

## Exclusions

- Event registration, RSVP, capacity, attendance marking, tickets, invitations, or participant lists.
- Fee generation, billing, collection, receipts, refunds, discounts, or finance posting for event costs.
- Automatic email, SMS, WhatsApp, push, or in-system message delivery, templates, retries, or delivery tracking.
- Event recurrence, calendars, room/resource conflict detection, attachments, media, maps, or online meeting links.
- New roles, permissions, audience groups, directory records, or notification services.
- Editing or deleting audit history, or deleting events as a way to conceal their lifecycle.

## Traceability Matrix

| Requirement | Specification coverage |
|---|---|
| EVT-01 Event setup & audience | FR-001–FR-007; User Story 1; Event and Event audience entities |
| EVT-02 Optional event cost | FR-008–FR-011; User Story 3; Event cost entity |
| EVT-03 Event lifecycle | FR-012–FR-017, FR-020–FR-022; User Story 2; Event lifecycle history entity |

