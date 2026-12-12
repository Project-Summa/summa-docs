# ADR-001 — Flutter for mobile

## Status

Accepted

## Context

Summa needs a high-quality mobile client on Android and iOS with a small team. Native Android + iOS means two codebases, two release trains and duplicated business logic. The earlier `summa-android` / `summa-ios` native repos were archived after evaluating this tradeoff.

## Decision

Use **Flutter (Dart)** as the single mobile codebase for Android and iOS.

## Consequences

- One codebase for UI, domain and data layers.
- Platform conventions must still be respected (Material 3 / Cupertino where appropriate).
- Platform channels may be required for biometrics, secure storage and file access.
- Desktop is a possible later extension of the same codebase.
