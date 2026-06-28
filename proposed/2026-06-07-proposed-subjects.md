# Proposed Subjects — Snapshot 2026-06-07

A roll-up of every section and Decision Log entry currently carrying the `proposed` status tag across the Common Design System documentation. Generated from `DESIGN-DECISIONS.md` and `FIGMA-CONVENTIONS.md`.

Each entry links back to its source so the canonical text remains in the authoritative document.

---

## Foundations

### Tiered-by-breakpoint typography ✓ Adopted (2026-06-24)
- **Outcome:** Adopted — resolved by `DL-040` with the **Option C** mobile scale. Supersedes device-invariant typography (`DL-031`). See `Design.md` § Typography → Tiered-by-breakpoint typography, and the report `2026-06-09-typography-breakpoint-mobile-mode-report.md`.
- **Source:** [`Design.md` § Typography → Tiered-by-breakpoint typography](../Design.md#tiered-by-breakpoint-typography-stable)
- **Related:** `OQ-008` (resolved), `DL-040`.
- **Summary:** Typography moved from device-invariant to tiered-by-breakpoint: the same semantic tier resolves to a smaller pixel value on mobile while keeping one semantic name and a constant tier.
- **Rollout dependencies:** mobile-mode mechanism on the breakpoint collection; tokenizing ~900 raw text nodes.

### Choosing Simple vs Complex icons
- **Source:** [`DESIGN-DECISIONS.md` § Iconography → Choosing Simple vs Complex](../DESIGN-DECISIONS.md#choosing-simple-vs-complex-proposed) (line 316)
- **Related:** Open Question `OQ-013`
- **Summary:** A proposed rule for which icon library to draw from. Use **Simple** for UI affordances — buttons, menus, inline icons, navigation, status — where icons read quickly at small sizes. Use **Complex** for marketing surfaces, empty states, and illustrative purposes where the icon carries more visual weight.
- **Why proposed:** Without a rule, designers pick by feel and same-context usage diverges across products. A role-based split gives designers a fast decision and keeps usage consistent across teams.

---

## Tokens

### Planned refactor — extended collections
- **Source:** [`DESIGN-DECISIONS.md` § Tokens → Planned refactor](../DESIGN-DECISIONS.md#planned-refactor-proposed) (line 655)
- **Related:** Decision Log entry `DL-007`, Open Question `OQ-004`
- **Summary:** The token architecture will be refactored to "extended collections." The refactor will change the shape of the current three-layer architecture (`_Primitive-Colors` → `_Brand` → `Mode`). Details to be documented when scope is finalized.

---

## Component architecture

### Waiting Room Protocol
- **Source:** [`DESIGN-DECISIONS.md` § Component architecture → Waiting Room Protocol](../DESIGN-DECISIONS.md#waiting-room-protocol-proposed) (line 663)
- **Related:** Decision Log entry `DL-022`
- **Summary:** A five-question checklist a designer must complete before adding a component request to the waiting room. Each submission resolves to exactly one of four outcomes: **new component, component update, slot proposal, or no change needed.**
  - **Q0** — Search the DS library for components with similar names/functions (including synonyms).
  - **Q1** — Does a component already exist? No → Q4 (new). Yes → Q2.
  - **Q2** — Does it meet the need as-is? Yes → no submission. No → Q3.
  - **Q3** — Cross-product test: would all other places using this component benefit? Yes → component update. No → slot proposal.
  - **Q4** — New component proposals include intent and closest-existing-component analysis.
- **Review:** KIDO team triages submissions in the DS file itself.

---

## Figma authoring conventions

### Responsive variant strategy
- **Source:** [`FIGMA-CONVENTIONS.md` § Responsive variant strategy](../FIGMA-CONVENTIONS.md#responsive-variant-strategy-proposed) (line 84)
- **Related:** Decision Log entry `DL-017`, deprecated entry `DL-018` (`Wide`/`Narrow` migration), Open Question `OQ-005` (resolved by `DL-017`)
- **Summary:** A component set expresses responsiveness through exactly one of two properties, never both:
  - **`Device`** — values `Desktop`, `Mobile`. For variants locked to a device. Tablet is intentionally absent.
  - **`Size`** — values `L`, `M`, `S`. For variants usable across devices. Each maps to a viewport band (S: 320–767 px, M: 768–1023 px, L: 1024 px+) and authored with native min/max-width constraints on the root frame.
- **The Variant Question:** *Is this variant locked to a device, or can it work anywhere?* Locked → `Device`. Works anywhere → `Size`.
- **Device-bound components** must state this in their description field.

---

## Decision Log entries with `proposed` status

The following Decision Log entries are still in `proposed` state as of this snapshot. Newest first.

### DL-022 — Waiting Room Protocol — 2026-04-20
- **Source:** [`DESIGN-DECISIONS.md` § Decision Log → DL-022](../DESIGN-DECISIONS.md) (line 885)
- **Statement:** Five-question checklist (Q0 search → Q1 existence → Q2 fit → Q3 cross-product test → Q4 new-component details) with four outcomes: new component, component update, slot proposal, or no change needed. Reviewed by KIDO team. Waiting room lives in the DS file.
- **Rationale:** Catches duplicate proposals (Q1) and redirects local-customization needs to slots (Q3), preventing component bloat. Honors Principle 1 by keeping structural changes cross-product.

### DL-017 — Responsive variant strategy — 2026-04-20
- **Source:** [`DESIGN-DECISIONS.md` § Decision Log → DL-017](../DESIGN-DECISIONS.md) (line 920)
- **Statement:** `Device` (Desktop/Mobile) for device-locked variants; `Size` (L/M/S) for cross-device variants. Never both on one component set.
- **Rationale:** `Device` and `Size` answer different questions — "what this component is for" vs "what shape it takes." Separating them gives a clear vocabulary and a mechanical test ("The Variant Question") for which to use. Tablet is intentionally absent. Components remain horizontally flexible via Figma's native max-width constraint on the root frame.

### DL-014 — "Natural" brand as default — 2026-04-19
- **Source:** [`DESIGN-DECISIONS.md` § Decision Log → DL-014](../DESIGN-DECISIONS.md) (line 1012)
- **Related:** Open Question `OQ-002`
- **Statement:** A "Natural" brand may be added as the default for elements that do not carry brand identity.
- **Rationale:** Lets elements without brand meaning use a neutral base rather than defaulting to an arbitrary brand. Under evaluation — open concern is whether designers would forget to switch out of it.

### DL-007 — Token architecture refactor (extended collections) — 2026-04-19
- **Source:** [`DESIGN-DECISIONS.md` § Decision Log → DL-007](../DESIGN-DECISIONS.md) (line 970)
- **Related:** Open Question `OQ-004`, supersedes-pending of `DL-004`
- **Statement:** Token architecture will be refactored to "extended collections."
- **Rationale:** Current three-layer architecture has limitations being addressed. Scope and timeline TBD. Pending an `OQ-004` proposal document before this can produce further Decision Log entries.

---

## Cross-references — Open Questions feeding these proposals

| Open Question | Tied to | Status |
|---|---|---|
| `OQ-002` | DL-014 ("Natural" brand) | Open |
| `OQ-004` | DL-007 (extended-collections refactor) | Open |
| `OQ-008` | Tiered-by-breakpoint typography | ✓ Resolved (`DL-040`) |
| `OQ-013` | Choosing Simple vs Complex icons | Open |

---

_Snapshot generated 2026-06-07. The authoritative status of every item lives in `DESIGN-DECISIONS.md` and `FIGMA-CONVENTIONS.md` — if those documents diverge from this file, the source documents win._
