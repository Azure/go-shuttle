# Squad Team

> go-shuttle

## Coordinator

| Name | Role | Notes |
|------|------|-------|
| Squad | Coordinator | Routes work, enforces handoffs and reviewer gates. |

## Members

| Name | Role | Charter | Status |
|------|------|---------|--------|
| Messaging | Messaging Engineer | .squad/agents/messaging/charter.md | Active |
| Architect | Messaging Systems Architect | .squad/agents/architect/charter.md | Active |
| Observability | Observability Engineer | .squad/agents/observability/charter.md | Active |
| Verification | Test Engineer | .squad/agents/verification/charter.md | Active |
| Compatibility Lead | API and Release Lead | .squad/agents/compatibility-lead/charter.md | Active |

## Built-in Support

| Name | Role | Charter |
|------|------|---------|
| Scribe | Decision records | .squad/agents/scribe/charter.md |
| Ralph | Work monitor | .squad/agents/ralph/charter.md |
| Rai | RAI reviewer | .squad/agents/rai/charter.md |
| Fact Checker | Claim verification and design challenge | .squad/agents/fact-checker/charter.md |

## Project Context

- **Project:** go-shuttle
- **Purpose:** Go library for sending and processing Azure Service Bus messages, with settlement middleware, lock renewal, tracing, and metrics.
- **Layering:** go-shuttle is an opinionated application wrapper around the Azure Service Bus Go SDK, which uses AMQP 1.0.
- **Library:** `v2/` is the published Go module. Use Go 1.26 and run `go test ./...` from `v2/` for unit tests.
- **Integration tests:** `e2e/` is a separate module that needs Azure Service Bus credentials and currently pins a released library version. It does not exercise the local `v2/` checkout by default.
- **Created:** 2026-12-04
