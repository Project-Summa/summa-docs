# ADR-005 — REST over HTTP for the sync API

## Status

Accepted

## Context

Mobile clients synchronize through unreliable networks. The API must be documentable (OpenAPI), testable, cache-friendly enough for ops, and safe to retry. gRPC or GraphQL add tooling and client complexity that Phase 3 does not need.

## Decision

Use a **JSON REST API** over HTTPS, versioned in the URL (`/api/v1`), with batch push/pull synchronization endpoints and cursor pagination.

## Consequences

- OpenAPI-first contract shared by self-hosted and Cloud.
- Idempotency keys and optimistic concurrency are first-class.
- Generated clients can come later; domain models stay separate from transport models.
