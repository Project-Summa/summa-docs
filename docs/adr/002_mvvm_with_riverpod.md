# ADR-002 — MVVM with Riverpod

## Status

Accepted

## Context

Phase 0 docs briefly left state management open (MVVM vs BLoC vs Riverpod). Implementation cannot start with that open. The architecture requires clear separation between UI, ViewModel, Use Case and Repository.

## Decision

- **Architecture pattern:** MVVM
- **State management / DI:** Riverpod
- **ViewModels:** `StateNotifier` / `AsyncNotifier`
- **Navigation:** GoRouter

BLoC is not used.

## Consequences

- Single documented pattern for every feature.
- Riverpod covers DI; `get_it` is unnecessary.
- Domain layer stays pure Dart and testable without Flutter.
