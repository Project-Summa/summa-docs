# ADR-003 — drift / SQLite for local storage

## Status

Accepted

## Context

Summa is local-first. All Phase 1 data lives on the device and must survive offline use, app restarts and years of history. The schema must also map cleanly to PostgreSQL later for synchronization.

## Decision

Use **SQLite** accessed through **drift** (type-safe Dart SQL).

## Consequences

- Compile-time query checking and migrations via drift.
- Schema can stay nearly identical to the future server schema.
- Not a shared file format outside the app sandbox.
- Database encryption is a later hardening step on top of this stack.
