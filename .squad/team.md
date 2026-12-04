# Squad Team

> go-shuttle

## Coordinator

| Name | Role | Notes |
|------|------|-------|
| Squad | Coordinator | Routes work, enforces handoffs and reviewer gates. |

## Members

| Name | Role | Charter | Status |
|------|------|---------|--------|

## Project Context

- **Project:** go-shuttle
- **Purpose:** Go library for sending and processing Azure Service Bus messages, with settlement middleware, lock renewal, tracing, and metrics.
- **Library:** `v2/` is the published Go module. Use Go 1.26 and run `go test ./...` from `v2/` for unit tests.
- **Integration tests:** `e2e/` is a separate module that needs Azure Service Bus credentials and currently pins a released library version. It does not exercise the local `v2/` checkout by default.
- **Created:** 2026-12-04
