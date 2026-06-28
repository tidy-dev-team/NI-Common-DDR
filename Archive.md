# Archive — superseded design decisions

> Decisions and sections that were in effect but have been superseded, kept for historical reference. The current rules live in `Design.md`. Each item notes what replaced it.

---

## Superseded sections

### Multi-brand strategy `deprecated`

> **Superseded** by `Color collections & extended brands` (`DL-039`). Brands are no longer modes inside a single `_Brand` collection — each brand is its own **extended collection** that overrides a subset of `Mode`'s tokens. The principle below still holds (brands vary color only); only the mechanism changed. Retained for history.

> **Rule (historical):** Brands are expressed as modes within the `_Brand` collection. Designers select their brand by choosing the appropriate mode. Brands may override color tokens only — no other foundations are brand-variable.
>
> **Rationale:** Isolating brand variation to color keeps the system's structural consistency intact across brands, honoring Principle 1 (structure is shared, content is swappable).
>
> **Example:** A designer working on Product A selects the "Brand A" mode in `_Brand`. The `Mode` collection resolves automatically. Typography, spacing, and component structure remain identical to Product B.

---

### Planned refactor `deprecated`

> **Realized.** The "extended collections" refactor (`DL-007`) has landed — see `Color collections & extended brands` below (`DL-039`). This entry is retained for history.

> _Historical:_ The token architecture will be refactored to "extended collections." The refactor will change the shape of the three-layer architecture described above. Details to be documented when the refactor scope is finalized. See Decision Log entry DL-007.

---

### Device-invariant typography `deprecated`

> **Superseded** by tiered-by-breakpoint typography (`DL-040`). Typography tokens now resolve to a smaller value on mobile via a breakpoint mode (mobile scale = "Option C"), instead of being the same size on every device. The semantic-tier-consistency rule still holds (an element's heading/body tier does not change across breakpoints); only the per-device-size rule changed. Retained for history.

> **Rule (historical):** Typography is **device-invariant**: a typography token has the same size on every device. A text element that uses `headingSm` is 20 px on desktop, 20 px on tablet, and 20 px on mobile. The token does not vary per breakpoint. Additionally, a text element's **semantic tier** is constant across breakpoints.
>
> **Rationale:** Device-invariant typography produced predictable, auditable type behavior across the system and was simpler to maintain because there was only one set of tokens to choose from. Keeping semantic tiers constant preserves document hierarchy regardless of screen size.
>
> **Example:**
> - Correct: a card title is `headingSm` (20 px) on all devices.
> - Incorrect: a card title is `headingSm` on desktop and `headingMd` on mobile because "mobile needs bigger titles."
> - Incorrect: a card title is a heading tier on desktop and a body tier on mobile (breaks semantic-tier consistency — this part of the rule survives in `DL-040`).

---

## Superseded Decision Log entries

> Removed from the main Decision Log in `Design.md` after the decisions they describe were superseded. The color-architecture entries (`DL-004` / `DL-006` / `DL-007`) were replaced by `DL-039` (extended collections); `DL-031` was replaced by `DL-040` (tiered-by-breakpoint typography).

**DL-031** — 2026-04-20 — `deprecated`
**Typography is device-invariant: a typography token has the same size on every device. A text element's semantic tier is constant across breakpoints.**
Rationale: Device-invariant typography produces predictable, auditable type behavior and is simpler to maintain than tiered-by-breakpoint. Semantic-tier consistency preserves document hierarchy regardless of screen size.
Superseded by `DL-040` (2026-06-24): typography moved to tiered-by-breakpoint with the "Option C" mobile scale. The semantic-tier-consistency half of the rule was carried forward into `DL-040`.

---

**DL-004** — 2026-04-19 — `deprecated`
**Token architecture: three layers — `_Primitive-Colors` → `_Brand` → `Mode`.**
Rationale: Clean separation of raw values, brand identity, and consumption. Supports multi-brand via modes in `_Brand`.
Superseded by `DL-039` (extended collections): the `_Brand` layer was removed and brands became extended collections of `Mode`.

---

**DL-006** — 2026-04-19 — `deprecated`
**Multi-brand is expressed as modes within `_Brand`. Brands may override color only.**
Rationale: Isolates brand variation to color, preserving structural consistency across brands.
Superseded by `DL-039`: brands are now separate extended collections, not modes within `_Brand`. The "color only" principle still holds.

---

**DL-007** — 2026-04-19 — `deprecated`
**Token architecture will be refactored to "extended collections."**
Rationale: Current three-layer architecture has limitations being addressed. Scope and timeline TBD.
Realized and closed by `DL-039` (2026-06-22): the extended-collections architecture has landed.
