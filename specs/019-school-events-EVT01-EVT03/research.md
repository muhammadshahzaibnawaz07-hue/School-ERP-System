# Research: School Events

## Decision: Keep the implementation stack-neutral

**Rationale**: The repository currently contains specification artifacts but no application source tree, language, framework, or test runner. Domain rules and contracts can be defined without selecting technology.

**Alternatives considered**: Selecting a framework or database now would be speculative and conflict with the simplest-design constraint.

## Decision: Use a relational, transactionally consistent event aggregate

**Rationale**: Event setup, audience changes, cost changes, lifecycle transitions, and audit/status history require atomic validation and durable uniqueness/concurrency controls.

**Alternatives considered**: An unstructured document model would make transition constraints, append-only history, and audience references less explicit.

## Decision: Represent lifecycle transitions as explicit domain rules

**Rationale**: EVT-03 requires a closed transition graph. Centralizing the graph makes forbidden transitions, completion timing, postponement data, cancellation reasons, and concurrent transition handling testable.

**Alternatives considered**: Treating status as a freely editable field would permit invalid changes and weaken auditability.

## Decision: Resolve audience visibility at read time using existing directory and permission authority

**Rationale**: The specification requires current members only, manager-only unpublished events, and immediate effect for published audience/detail changes. Read-time resolution avoids a second directory.

**Alternatives considered**: Freezing a recipient list at publication would conflict with current-membership visibility; creating a new audience directory is excluded.

## Decision: Expose a read-only event contract to portals and messaging/reminder consumers

**Rationale**: Consumers need authorized event information, but EVT-01–EVT-03 do not authorize message delivery or portal ownership. A read-only boundary preserves module ownership and keeps notification delivery optional.

**Alternatives considered**: Coupling state changes to message delivery would make lifecycle operations depend on external providers and expand scope into MSG-02.

## Decision: Treat cost as informational event data

**Rationale**: EVT-02 makes cost optional while the feature explicitly prohibits fee, invoice, payment, refund, and finance posting.

**Alternatives considered**: Creating finance or fee records would introduce unapproved behavior and ownership conflicts.

## Decision: Keep audit and status history append-only

**Rationale**: The constitution requires actor, action, timestamp, outcome, and before/after context for sensitive changes.

**Alternatives considered**: Storing only current state or mutable change logs would not preserve historical integrity.
