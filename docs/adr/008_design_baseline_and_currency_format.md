# ADR-008 — Design baseline and currency display format

## Status

Accepted

## Context

A community-contributed Figma file (`MVP — Dashboard`) defines the MVP dashboard: light and dark themes, a purple default accent, and a set of alternate accent colors (blue, indigo, coral). Display mockups mix symbol placement; implementation needs one rule.

## Decision

1. **Follow the Figma dashboard** as the visual baseline for MVP screens (layout, component shapes, accent set).
2. **Light + dark** are both first-class. Users pick an **accent color from a curated set** (default purple). Semantic colors (income/expense) stay fixed across accents.
3. **Currency symbol is a prefix** in all UI: `€1,250.50`, `$48,750`, `+€2,500.00`. Locale controls decimal/grouping separators only. Wire format remains `amount_minor` + ISO 4217.
4. Remaining design decisions not covered by Figma (empty states, forms, settings) are decided in-repo against `docs/phase-0/07_DESIGN_SYSTEM.md`.
5. **Typography:** **Inter** is the app typeface (bundled TTFs, weights 400/500/600/700). Figma screens use Inter; theme `fontFamily: Inter`.
6. **Platform adaptation (confirmed):**
   - Navigation shell: Material `NavigationBar` on Android, `CupertinoTabBar` on iOS.
   - iOS pushed screens must show a visible back control (swipe alone is not enough).
   - Dialogs and pickers use adaptive widgets (`showAdaptiveDialog`, platform date/time pickers).
   - Scroll content stays **fixed** — no stretching/deforming of components on overscroll. Android uses clamping; iOS uses its native bounce without content distortion.

## Consequences

- No per-locale symbol position branching in UI code.
- Accent theming is a palette swap, not a full redesign.
- Design system tokens in `07_DESIGN_SYSTEM.md` are aligned to the Figma colors rather than the earlier slate `#2C3E50` palette.
