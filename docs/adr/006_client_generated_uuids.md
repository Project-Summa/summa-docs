# ADR-006 — Client-generated UUIDs

## Status

Accepted

## Context

The app must create transactions, accounts, categories and profiles while fully offline, then synchronize later. Server-generated integer IDs would require connectivity to create records and would collide across devices.

## Decision

All financial entities use **client-generated UUIDs** (v4). Auto-increment IDs are never exposed publicly.

## Consequences

- Offline creation works with no server round-trip.
- Sync can merge records by stable ID.
- IDs are opaque strings in the API and in JSON.
