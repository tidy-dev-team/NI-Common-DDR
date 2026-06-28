# Common Design System — Documentation

This repository holds the authoritative documentation for the Common Design System.

## What's in this repo

### [`Design.md`](./Design.md)

The single source of truth: system principles, token architecture (including the color collections / extended-brands model), component architecture (including the Waiting Room Protocol), foundations, **Figma authoring conventions**, and a chronological Decision Log.

Audience: designers, system maintainers, and AI tools generating components from these guidelines.

### [`Table of contents.md`](./Table%20of%20contents.md)

A navigation index with links to every section in `Design.md`.

### [`Archive.md`](./Archive.md)

Superseded decisions and sections, kept for historical reference (e.g. the former `_Brand`-modes multi-brand model, replaced by extended collections).

### Token exports (canonical values)

- [`colors/`](./colors/) — one JSON per color collection: `_Primitive-Colors.json` (base palette) and the extended brand/theme collections (overrides only).
- [`mode.json`](./mode.json) — the `Mode` default semantic color layer (Light + Dark).
- [`typography.json`](./typography.json) and [`measurements.json`](./measurements.json) — type, spacing, and radius tokens.

If a table in `Design.md` and a JSON file disagree, **the JSON is the source of truth**.

## How to read

- Every rule uses a **Rule → Rationale → Example** structure.
- Every section carries a **status tag**: `stable`, `in-review`, `proposed`, `pending`, or `deprecated`.
- Significant decisions are logged in `Design.md` § Decision Log, newest first.
- Open questions are tracked in `Design.md` § Open Questions.

Start with `Design.md`, or use `Table of contents.md` to jump to a section.

## How to propose changes

1. Open a pull request with the proposed change.
2. Add a Decision Log entry in `Design.md` describing what changed and why.
3. Update the relevant section's status tag if appropriate.
4. Tag the KIDO team for review.

Changes to `stable` decisions warrant broader discussion than changes to `in-review` or `pending` items.

## Maintainers

KIDO team.
