<div align="center">

# Summa

**A privacy-first, open-source personal finance platform.**

*Own your data. Track your money. Your way.*

[![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-Phase%200%20complete%20—%20ready%20for%20Phase%201-green)](#current-status)

</div>

---

<p align="center">
  <em>Summa is a local-first personal finance application built for people who believe their financial data belongs to them — not to clouds, corporations, or subscriptions.</em>
</p>

<p align="center">
  <strong>Offline by default. Open forever. Private by design.</strong>
</p>

<p align="center">
  No accounts required. No data harvesting. No subscriptions needed to access your own financial history.
</p>

---

## Principles

- **Local First** — Everything works offline. No internet connection required.
- **User Owns the Data** — Your financial data belongs to you. Export it anytime.
- **Privacy by Default** — No telemetry. No tracking. No analytics.
- **Cloud is Optional** — Sync across devices when you want. Stay offline when you don't.
- **Open Source** — Transparent, auditable, community-driven.

---

## Current Status

Phase 0 — Foundation is **complete**. Architecture, database, API, security, ADRs and Phase 1 implementation docs are ready. Next up: Phase 1 — Local First MVP in [`summa-mobile`](https://github.com/Project-Summa/summa-mobile).

---

## Repositories

| Repository | Description |
|---|---|
| [`summa-docs`](https://github.com/Project-Summa/summa-docs) | Documentation, architecture and project governance |
| [`summa-mobile`](https://github.com/Project-Summa/summa-mobile) | Cross-platform mobile client (Flutter) |
| [`summa`](https://github.com/Project-Summa/summa) | Open-source synchronization backend |
| [`summa-website`](https://github.com/Project-Summa/summa-website) | Official website and documentation portal |
| [`summa-cloud`](https://github.com/Project-Summa/summa-cloud) | Cloud deployment and operations (private) |

---

## Documentation

All project documentation lives in the `docs/` directory.

```text
docs/
├── 00_PROJECT_OVERVIEW.md
├── 01_VISION_AND_PRINCIPLES.md
├── 02_ROADMAP.md
├── 03_TECH_STACK.md
├── 04_PROJECT_STRUCTURE.md
├── 05_GLOSSARY_AND_DOMAIN_LANGUAGE.md
├── adr/                   # Architecture Decision Records
├── phase-0/
│   ├── 00_README.md
│   ├── 01_ARCHITECTURE.md
│   ├── 02_DATABASE.md
│   ├── 03_MOBILE_ARCHITECTURE.md
│   ├── 04_BACKEND_ARCHITECTURE.md
│   ├── 05_API_DESIGN.md
│   ├── 06_SECURITY_MODEL.md
│   ├── 07_DESIGN_SYSTEM.md
│   ├── 08_GIT_WORKFLOW.md
│   ├── 09_CODING_GUIDELINES.md
│   └── 10_MILESTONES.md
└── phase-1/
    ├── 00_README.md
    ├── 01_IMPLEMENTATION_PLAN.md
    ├── 02_MOBILE_IMPLEMENTATION.md
    ├── 03_DATABASE_IMPLEMENTATION.md
    ├── 04_FEATURE_SPECIFICATIONS.md
    ├── 05_SECURITY_IMPLEMENTATION.md
    ├── 06_DESIGN_IMPLEMENTATION.md
    ├── 07_TESTING_STRATEGY.md
    ├── 08_RELEASE_PLAN.md
    └── 09_MILESTONES.md
```

---

## Repository Structure

```text
summa-docs/
├── README.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
├── CHANGELOG.md
├── docs/              # Project documentation
├── branding/          # Brand assets (planned)
├── design/            # Design files and tokens (planned)
├── scripts/           # Utility scripts (planned)
└── website/           # Project website (planned)
```

---

## Project Phases

| Phase | Name | Focus |
|---|---|---|
| 0 | Foundation | Documentation, architecture and development standards |
| 1 | Local First MVP | Mobile application with local-only financial tracking |
| 2 | Smart Features | OCR, bank import, smart categorization |
| 3 | Self-Hosted Platform | Synchronization server, multi-device support |
| 4 | Summa Cloud | Managed cloud hosting, billing and premium features |

---

## Getting Involved

- Read the [Contributing Guide](https://github.com/Project-Summa/.github/blob/main/CONTRIBUTING.md)
- Review the [Security Policy](https://github.com/Project-Summa/.github/blob/main/SECURITY.md)
- Check the [Code of Conduct](https://github.com/Project-Summa/.github/blob/main/CODE_OF_CONDUCT.md)

---

## License

See [LICENSE](LICENSE) for details.