# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased]

### Added

- **summa-mobile Milestone 1.2 (data layer):** drift DAOs for all Phase 1 entities (workspace, profile, account, category, transaction, split, budget, attachment); domain repository interfaces; data repository implementations; first-launch bootstrap (workspace + default profile + seeded categories); Riverpod providers; in-memory DAO unit tests
- **summa-mobile Milestone 1.1 (foundation):** Flutter project scaffold (Android + iOS), layered `lib/` structure, Riverpod + GoRouter + drift stack, Figma-aligned light/dark theme, Inter font, prefix currency formatter, dashboard UI shell
- **ADR-008:** design baseline, accent themes, prefix currency, Inter typography, platform adaptation, fixed (non-stretching) scroll

### Changed

- Migrated mobile strategy from native Kotlin/Swift (summa-android + summa-ios) to Flutter (summa-mobile) — single cross-platform codebase replacing two separate native repositories
- Updated all documentation to reflect Flutter/Dart stack: tech stack, mobile architecture, project structure, coding guidelines, security model, git workflow, milestones, glossary
- Updated project structure documentation to reflect multi-repo strategy with correct repository names and directory layouts
- Standardized default branch naming to `main` across all documentation

### Added

- Phase 1 documentation (implementation plan, mobile implementation, database implementation, feature specifications, security implementation, design implementation, testing strategy, release plan, milestones)
- Project overview documentation
- Vision and principles documentation
- Product roadmap
- Technology stack decisions
- Project structure documentation
- Glossary and domain language
- Phase 0 documentation (architecture, database, mobile architecture, backend architecture, API design, security model, design system, git workflow, coding guidelines, milestones)
- Root README
- CHANGELOG
- LICENSE (AGPL-3.0)
- .gitignore
- .editorconfig
- .gitattributes
- Directory structure (docs/, design/, branding/, scripts/, website/)