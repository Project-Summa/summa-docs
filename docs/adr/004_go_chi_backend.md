# ADR-004 — Go with Chi for the backend

## Status

Accepted

## Context

Phase 3 needs an optional synchronization backend that is easy to self-host, cheap to run and simple to deploy with Docker. It must not become a reason the app depends on the network.

## Decision

- **Language:** Go
- **HTTP router:** Chi
- **Database:** PostgreSQL
- **Packaging:** Docker / Docker Compose

The repository is named `summa`.

## Consequences

- Small static binaries, straightforward Docker images.
- Chi stays close to `net/http` (no heavy framework lock-in).
- Same binary serves self-hosted and Summa Cloud deployments.
