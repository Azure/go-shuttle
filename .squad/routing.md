# Work Routing

How to decide who handles what.

## Routing Table

| Work Type | Route To | Examples |
|-----------|----------|----------|
| Messaging implementation | Messaging | Send and receive, batching, retries, failover, lock renewal, settlement, dead-lettering |
| Messaging architecture and guarantees | Architect | Delivery semantics, ordering, duplicates, flow control, failure recovery, AMQP and broker contracts |
| Observability | Observability | OpenTelemetry propagation, Prometheus metrics, logging, health probes |
| Verification and test infrastructure | Verification | Race tests, regressions, Azure-backed contract tests, CI wiring for the local module |
| API compatibility and releases | Compatibility Lead | Public APIs, SDK and Go upgrades, migration notes, release readiness |

## Issue Routing

| Label | Action | Who |
|-------|--------|-----|
| `squad` | Triage: analyze issue, assign `squad:{member}` label | Compatibility Lead |
| `squad:{name}` | Pick up issue and complete the work | Named member |

### How Issue Assignment Works

1. When a GitHub issue gets the `squad` label, the **Compatibility Lead** triages it, assigns the right `squad:{member}` label, and comments with triage notes.
2. When a `squad:{member}` label is applied, that member picks up the issue in their next session.
3. Members can reassign by removing their label and adding another member's label.
4. The `squad` label is the inbox for untriaged issues.

## Rules

1. Pick one accountable owner per outcome. Add collaborators only for a specific need.
2. Bring in Architect when a change alters messaging semantics or proposes a new caller-visible guarantee, not for routine fixes.
3. Keep regression tests with implementation work; route independent contract coverage and test infrastructure to Verification.
4. Route upgrade and release work to Compatibility Lead; involve the affected specialist when an upgrade changes behavior.
5. The coordinator answers quick factual questions directly.
