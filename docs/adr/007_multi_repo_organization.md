# ADR-007 — Multi-repo organization

## Status

Accepted

## Context

Mobile, backend, docs and website have different release cycles and CI needs. A monorepo would couple them; too many empty repos create ceremony.

## Decision

Keep a **multi-repo** layout under the Project-Summa organization:

| Repository | Role |
|---|---|
| `summa-docs` | Documentation, ADRs, design, governance |
| `summa-mobile` | Flutter client |
| `summa` | Synchronization backend (name kept) |
| `summa-website` | Marketing / docs site |
| `summa-cloud` | Private cloud operations (when needed) |
| `.github` | Org health files and templates |

## Consequences

- Independent CI and release per component.
- Default branch is `main` everywhere.
- New component repos are created only when they have real content.
