# Implementation Plan: School Events

**Branch**: `019-school-events-EVT01-EVT03` | **Date**: 2026-12-15 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification for EVT-01 through EVT-03, including clarification decisions recorded in [spec.md](./spec.md).

## Summary

Implement a school-scoped events module for event setup, audience selection, optional informational cost, and lifecycle management. The events module owns event records, audience definitions, state transitions, status history, and event audit evidence. Existing authentication, roles/permissions, school directory, class/section, and configured time-zone/currency capabilities remain authoritative. Portals and messaging consume an authorized read model only; this feature does not send messages or create financial transactions.

## Technical Context

**Language/Version**: Not selected in the repository; keep domain/application contracts stack-neutral until implementation bootstrap.

**Primary Dependencies**: Existing authentication, roles/permissions, school directory, class/section, school settings, portal read, and messaging/reminder capabilities; one durable relational store; an append-only audit facility.

**Storage**: Relational persistence with transactional constraints for event data, audience membership references, lifecycle transitions, and audit/status history. Exact engine is deferred to implementation bootstrap.

**Testing**: Unit, contract, integration, authorization, concurrency, privacy, accessibility/localization, and end-to-end acceptance tests. The concrete runner is selected with the repository stack.

**Target Platform**: Authenticated school web application with a backend event module and read-only consumers for student/portal and reminder surfaces.

**Project Type**: Web application with a backend school-events module and authenticated management/portal views.

**Performance Goals**: 95% of event setup, lifecycle, and audience-filtered view operations complete within 2 seconds under the agreed normal school fixture (SC-008); audience visibility is evaluated against current membership without exposing unauthorized records.

**Constraints**: EVT-01 through EVT-03 only; no registration, attendance, billing, payment, outbound message delivery, recurrence, or new roles/audience directory. Published corrections remain published and immediately visible to the currently authorized audience. Unpublished events are manager-only.

**Authorization boundary**: Reuse only existing role-permission assignments from the Roles & Permissions capability. Do not create an event-specific permission in this feature; if no existing assignment can authorize event actions or history reads, stop implementation and seek an approved requirements change.

**Scale/Scope**: One school scope with campuses/classes/sections and several thousand audience members; event history retained under the approved retention policy. No cross-school event visibility.

## Constitution Check

*GATE: PASS before Phase 0 research.*

- **Requirements authority**: All product behavior traces to EVT-01, EVT-02, or EVT-03. Portal, directory, permissions, and messaging are documented dependencies only; no new product scope is introduced.
- **Module ownership**: Events owns event details, audience definitions, cost-as-information, lifecycle transitions, status history, and event audit evidence. Directory, permissions, settings, portals, and messaging retain ownership of their records and capabilities.
- **Least privilege and authorization**: Event-manager actions and audit reads are authorized server-side through existing role-permission assignments and school scope. This feature defines no new role or permission; if no existing permission can authorize an operation, implementation is blocked pending an approved requirements change. Audience reads resolve current membership and reveal only authorized event fields.
- **Privacy and secure handling**: Audience references and event data are minimized, scoped, and excluded from ordinary diagnostic logs. Cost is informational and not treated as a financial record.
- **Historical integrity**: Lifecycle/status changes and material edits are append-only in history; audit records cannot be altered or deleted by ordinary users.
- **Validation and reliability**: Required fields, monetary values, audience resolution, time-zone schedule rules, state transitions, and concurrency conflicts are validated atomically with no partial changes.
- **Testing and accessibility**: Acceptance tests cover user journeys, allow/deny authorization paths, lifecycle boundaries, current audience visibility, keyboard/focus/error behavior, English base text, configured time zone, and PKR-compatible display where configured.

*GATE: PASS after Phase 1 design.* The design introduces no new roles, notification delivery, finance posting, or external provider dependency. Release remains gated on implementation-specific backup/restore evidence and the project stack’s test execution, which are implementation-phase concerns rather than unresolved product decisions.

## Project Structure

```text
specs/019-school-events-EVT01-EVT03/
├── plan.md
├── research.md
├── data-model.md
├── contracts/
│   ├── events-management.md
│   ├── events-read.md
│   └── event-audit.md
├── quickstart.md
└── tasks.md                 # generated by speckit-tasks

backend/                     # target application layout; repository is currently specification-only
└── events/
    ├── domain/              # Event, audience, cost, lifecycle rules, status history
    ├── application/         # authorized commands, audience resolution, read-model orchestration
    ├── infrastructure/      # persistence, transactional audit/history, directory/permission adapters
    └── api/                 # authenticated management and read contracts

frontend/
└── events/
    ├── management/          # event setup, edit, publish, postpone, cancel, complete
    └── audience-view/       # authorized event list/detail and lifecycle/cost display

tests/
├── unit/events/             # validation and transition rules
├── integration/events/      # persistence, authorization, directory/settings boundaries
├── contract/events/         # management and read contracts
└── e2e/events/              # manager and audience journeys
```

**Structure Decision**: Use a modular backend event boundary with a thin authenticated management and audience-view UI. The current repository has no source tree, so these are target paths for implementation; contracts and domain rules must remain stable when the stack is selected.

## Complexity Tracking

No constitutional violations identified; no complexity exception is required.
