# Quickstart Validation Guide

This guide defines runnable, stack-independent scenarios for validating School Events. Commands are placeholders until the application stack is selected; assertions are mandatory.

## Prerequisites

1. Seed one school with configured time zone and currency, two classes/sections, active students, guardians, teachers, staff, and directory memberships.
2. Create an existing event-manager permission with school scope and one user who lacks it.
3. Enable audit capture and provide deterministic fake directory/permission boundaries.
4. Provide a controllable clock so completion and time-zone scenarios are deterministic.

## Validation scenarios

### 1. Required event setup and initial visibility

Omit each required field in turn. Verify publication is rejected with a field-level correction and no partial state. Create a valid event and verify it starts `unpublished`, is visible only to the event manager, and has an audit entry.

### 2. Audience selection and authorization

Select school-wide, role-based, class/section-based, and individual audiences. Verify each resolves through the existing directory, empty/no-active audiences cannot publish, selected audience members can read a published event, and out-of-audience or unauthenticated users cannot read it. Verify manager allow and deny paths server-side.

### 3. Optional cost behavior

Create a free event and a cost-bearing event. Verify unpublished cost is manager-only; after publication, selected audience members see `Free` or amount plus currency. Verify missing, zero, negative, malformed, or currency-less costs fail without partial changes and create no fee, invoice, receipt, refund, or payment record.

### 4. Lifecycle transition matrix

Exercise every permitted transition: `unpublished → published`; `published → postponed/cancelled/completed`; `postponed → published/cancelled/completed`. Verify replacement schedule/reason for postponement, cancellation reason, and passed-end-time precondition for completion. Attempt every forbidden transition from `cancelled` and `completed`; verify unchanged state and no partial status entry.

### 5. Published-event corrections

Change description, location, schedule, audience, and cost on a published event. Verify it remains published, the currently authorized audience sees the committed change immediately, prior values are retained in audit/status history, and an invalid or stale edit changes nothing. Verify removing all active audience members is rejected.

### 6. Concurrency and audit integrity

Submit concurrent lifecycle changes and stale edits. Verify one valid transition/update wins, rejected operations do not partially mutate state, and audit/status history identifies actor, action, timestamp, outcome, and before/after context. Verify ordinary users cannot alter or delete history.

### 7. Messaging and portal boundary

Read events through the portal/reminder boundary as authorized and unauthorized callers. Verify only fields and records allowed by [events-read.md](contracts/events-read.md) are returned. Verify event setup and lifecycle operations succeed when messaging delivery is unavailable and no outbound message or finance operation is created.

### 8. Accessibility, localization, and performance

Run manager and audience journeys with keyboard navigation, visible focus, field-associated errors, non-color state labels, English base text, configured time zone, and configured currency. Measure that 95% of normal setup, lifecycle, and audience-filtered view operations are usable within 2 seconds under the agreed school fixture.

## Evidence to retain

Retain request/correlation references, authorization allow/deny results, state transitions, resolved audience counts without unnecessary personal data, audit references, validation errors, and timing measurements. Do not retain production contacts or secrets in test logs.
