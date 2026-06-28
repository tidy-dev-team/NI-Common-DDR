# Design — Common Design System

> Common Design System — Design documentation: principles, token architecture, component decisions, and Figma authoring conventions.

---

## Meta

**Status:** `in-review` — Document is actively being drafted. Sections without status tags are stubs pending content.

**Version:** 0.2 · **Last updated:** 2026-06-24

> Versioning: `MAJOR.MINOR`, pre-1.0 while the system stabilizes. Bump **MINOR** for any substantive change (a new or superseded decision, a status change, a new section). Reserve **MAJOR** (→ 1.0) for graduating the doc to fully `stable` or a structural overhaul. The Decision Log is the detailed changelog.

### Purpose

This document defines the principles, conventions, and decisions that guide how components are built, refactored, and added to the Common Design System. It is the source of truth for *why* the system is shaped the way it is — not just what it contains.

### Audience

This document serves two audiences:

1. **Designers and system maintainers** making authoring decisions in Figma and in the system itself.
2. **AI code-generation tools** (Cursor today, potentially others later) generating or refactoring components based on these guidelines.

When a rule would be phrased differently for each audience, the document errs toward the form an AI tool can follow unambiguously. Humans benefit from unambiguous rules too.

### How to read this document

Every decision is written in a three-part form:

> **Rule:** A prescriptive, unambiguous statement.
> **Rationale:** One or two sentences on why.
> **Example:** A concrete illustration, do/don't pair, or reference.

The Rule is authoritative. The Rationale explains it. The Example grounds it.

### Status tags

Every section, subsection, or individual decision may carry a status tag:

| Tag | Meaning |
|---|---|
| `stable` | Decided, in effect, not planned to change. |
| `in-review` | Decided, but being reconsidered. Follow it today; expect it to change. |
| `proposed` | Drafted but not yet accepted. Do not follow yet. |
| `pending` | Known gap — no decision exists. Flagged for future work. |
| `deprecated` | Was in effect, no longer is. Kept for historical reference. |

For recent changes, a `⟶ updated YYYY-MM-DD` annotation may appear next to a heading for ~30 days, then be removed.

### How to propose changes

1. Open a PR modifying this document.
2. Add a Decision Log entry at the bottom describing the change.
3. Update the relevant section's status tag if appropriate.
4. Tag the system maintainers for review.

Changes to `stable` decisions require broader discussion than changes to `in-review` or `pending` items.

### Scope

- **In scope:** principles, token architecture, component architecture, Figma authoring conventions, patterns, anti-patterns, AI generation guidelines.
- **Out of scope:** product-specific design decisions, brand guidelines (owned by brand teams), code-level implementation details beyond what's needed for AI generation.

---

## Principles `in-review`

These are the foundational statements everything else in this document derives from. They are deliberately opinionated. If a rule elsewhere in this document contradicts a principle, the principle wins and the rule is wrong.

### 1. Structure is shared, content is swappable.

> **Rule:** Components define layout, behavior, and visual structure that remains consistent across products and brands. Content — text, icons, imagery, brand color — flows in through slots, props, and tokens. A component used in two products should look like siblings, not strangers.
>
> **Rationale:** The Common Design System serves multiple products and brands. Its value comes from components that are recognizable across contexts while accommodating product-specific content. Breaking this separation means every product reinvents the system, and the system stops being common.
>
> **Example:** A `Card` component defines its padding, border radius, elevation, and internal layout. The title text, body content, and optional action button are passed in via slots and props. Two products using the same `Card` will have visually identical containers with different content inside.

### 2. Components are authored once and consumed everywhere.

> **Rule:** If content varies in a component, it must flow through a sanctioned mechanism — a slot, a prop, a variant, or a token. Detaching a component instance to modify it is an anti-pattern.
>
> **Rationale:** Detaching breaks the structure/content separation from Principle 1 and makes systemic updates impossible. Every detached instance is a silent fork. Sanctioned variation mechanisms preserve the link between the component and its source.
>
> **Example:** A user needs a card with a custom illustration in the header. Correct: the card has a header slot that accepts any component, including the illustration. Incorrect: the user detaches the card and replaces the header manually.

### 3. Semantic layers are the consumption surface; primitives are infrastructure.

> **Rule:** Components consume semantic tokens from the consumption layer — the `Mode` collection and its extended brand/theme collections, which share the same token set. They never reference `_Primitive-Colors` (or any other underscore-prefixed infrastructure collection, e.g. `_Role`) directly. Infrastructure collections are prefixed with an underscore to signal this.
>
> **Rationale:** The semantic layer is where meaning lives and where multi-brand swapping happens. Reaching past it into primitives couples components to implementation details that are allowed to change, and breaks brand-switching.
>
> **Example:** A button's background references `Primary` — a semantic token. It does not reference `Turquoise-500` from `_Primitive-Colors` directly. Brand is selected by applying the relevant extended collection (e.g. `🟣 Simplify`), which overrides `Primary` while inheriting every other token from `Mode` — so the button's appearance changes with no component change required. See Tokens § Extended collections (`DL-039`).

### 4. Decisions are explicit, including the decision not to decide.

> **Rule:** Undecided questions belong in the Open Questions section, not in tribal knowledge. Every status tag in this document is honest.
>
> **Rationale:** The system serves many designers across many teams. Ambiguity compounds: one undecided question produces N inconsistent answers across N teams. Explicit "we haven't decided this yet" is more useful than an implied answer.
>
> **Example:** The role of the `_Role` collection is currently unclear. It is not silently used as if decided; it is listed under Open Questions with a plan to review it.

### 5. The document is living, and truth has a date.

> **Rule:** Every significant decision is logged with a date. When a decision changes, the old entry is marked `deprecated` and moved to `Archive.md` — it is not deleted.
>
> **Rationale:** A design system's history is load-bearing. Understanding why a current rule exists often requires knowing what it replaced. A clean history is a readable history.
>
> **Example:** When the token architecture refactor landed (`DL-039`), the previous three-layer architecture description was marked `deprecated` and moved to `Archive.md`, the new architecture was added with a fresh entry, and the Decision Log recorded the transition date.

> **Note:** Principles are `in-review` while this document is being drafted. Once the initial document is complete and accepted, they become `stable` and further changes require broader discussion.

---

## Foundations

### Typography

#### Tiered-by-breakpoint typography `stable`

> Corresponds to Decision Log entry `DL-040`. Supersedes device-invariant typography (`DL-031`, archived).

> **Rule:** Typography is **tiered-by-breakpoint**: a typography token resolves to a **different size per breakpoint** — larger on desktop, smaller on mobile — while keeping one semantic name. A text element that uses `headingSm` is 20 px on desktop and 18 px on mobile; the token carries the breakpoint, so the designer does not pick a different token per device.
>
> A text element's **semantic tier** (its heading or body level) is still constant across breakpoints. An element that is a heading on desktop remains a heading on mobile — only its resolved pixel value changes, never its tier. You do not promote or demote a text element's tier to adjust for screen size.
>
> The per-breakpoint values are listed in the Typography inventory below. Mobile uses existing scale numbers only — no new values are introduced.
>
> **Rationale:** Designers were already shrinking type on mobile by hand, inconsistently — the same desktop token converted to several different mobile sizes in different places. Carrying the breakpoint inside the token enforces one consistent answer, optimizes readability per screen size, and keeps a single semantic name for code generation (one token → a `clamp()` / media query). Tier-consistency still preserves document hierarchy regardless of screen size.
>
> **Rollout:** the decision is settled; full coverage depends on two in-progress prerequisites — the mobile-mode mechanism on the breakpoint collection, and tokenizing the ~900 still-raw text nodes (untokenized text will not respond to the mode until bound). Until a component is migrated, it renders at its authored size.
>
> **Example:**
> - Correct: a card title is `headingSm` everywhere — 20 px on desktop, 18 px on mobile — and stays a heading tier on both. The token resolves the size; the designer never swaps it.
> - Incorrect: hardcoding a card title to `headingMd` on desktop and `headingSm` on mobile by hand. The breakpoint mode does this automatically; manual per-device token-swapping is what this rule replaces.
> - Incorrect: a card title is a heading tier on desktop and a body tier on mobile. This still breaks semantic-tier consistency.

#### Typography inventory `stable`

> Corresponds to Decision Log entries `DL-034` (inventory) and `DL-040` (per-breakpoint values).

> **Canonical source.** The typography token inventory is canonically defined in **`typography.json`**, exported from Figma. If the tables below and `typography.json` ever disagree, **`typography.json` is the source of truth**. The tables are a human-readable mirror maintained for doc readability.
>
> **Font sizes.** All values in pixels. Each token carries a desktop and a mobile value (per the tiered-by-breakpoint rule above): on mobile a token drops to the next-smaller token's desktop value, with the body tier (18 ↓) frozen.
>
> | Token | Desktop | Mobile | Tier |
> |---|---|---|---|
> | `heroXl` | 64 | 48 | Hero |
> | `heroLg` | 48 | 40 | Hero |
> | `heroMd` | 40 | 36 | Hero |
> | `heroSm` | 36 | 32 | Hero |
> | `headingXl` | 32 | 28 | Heading |
> | `headingLg` | 28 | 24 | Heading |
> | `headingMd` | 24 | 20 | Heading |
> | `headingSm` | 20 | 18 | Heading |
> | `bodyLg` | 18 | 18 | Body |
> | `bodyMd` | 16 | 16 | Body |
> | `bodySm` | 14 | 14 | Body |
> | `label` | 12 | 12 | Label |
> | `caption` | 10 | 10 | Caption |
> | `captionSm` | 8 | 8 | Caption |
>
> **Weights.**
>
> | Token | Value |
> |---|---|
> | `Regular` | Regular |
> | `SemiBold` | SemiBold |
> | `Bold` | Bold |
>
> **Tiers.** The inventory is organized into five semantic tiers, from largest to smallest: **Hero**, **Heading**, **Body**, **Label**, **Caption**. When choosing a token, pick the tier that matches the text's role in the content hierarchy; choose the size within the tier based on the element's visual prominence at that hierarchy level.

### Spacing & layout `stable`

> Corresponds to Decision Log entry `DL-035`.

> **Canonical source.** The spacing token inventory is canonically defined in **`measurements.json`**, under the `Spacing` group, exported from Figma. If the table below and `measurements.json` ever disagree, **`measurements.json` is the source of truth**. The table is a human-readable mirror maintained for doc readability.
>
> **Spacing inventory.**
>
> | Token | Value (px) |
> |---|---|
> | `Spacing-0` | 0 |
> | `Spacing-2` | 2 |
> | `Spacing-4` | 4 |
> | `Spacing-8` | 8 |
> | `Spacing-12` | 12 |
> | `Spacing-16` | 16 |
> | `Spacing-20` | 20 |
> | `Spacing-24` | 24 |
> | `Spacing-32` | 32 |
> | `Spacing-36` | 36 |
> | `Spacing-40` | 40 |
> | `Spacing-48` | 48 |
> | `Spacing-72` | 72 |
>
> **About the scale.** Spacing tokens are named by their **numeric value**, not by semantic tier (e.g., `Spacing-16`, not `Spacing-md`). This is deliberate: when a design need arises that calls for a value the scale does not yet include, a new token can be added in the correct numeric position without renaming anything else or deciding where it fits in a semantic hierarchy. The numeric naming makes the scale directly extensible.
>
> The scale is mostly aligned to a 4 px grid (0, 4, 8, 12, 16, 20, 24, 32, 36, 40, 48, 72). The `Spacing-2` token is a deliberate exception for fine-grained use cases — small nudges, tight compositions, and cases where 4 px would be visually excessive. It is not a suggestion that "2 px increments are OK"; it is a specific allowed value for specific needs.
>
> **Scope.** The `Measurements` collection defines spacing and radius values only. Where and how spacing is applied within components (auto-layout `gap`, padding, component internals) is covered in Figma authoring conventions § Auto-layout conventions (`DL-025`).
>
> **Rationale:** Numeric naming makes the spacing scale self-documenting and extensible. A designer proposing a new spacing value doesn't have to argue about what semantic tier it belongs in — they propose the number, and the scale accepts it in its natural position. This is the right trade-off for a multi-product design system where spacing needs are diverse and unpredictable.
>
> **Example:**
> - Correct: a card uses `Spacing-16` for internal padding and `Spacing-8` for gap between children.
> - Correct: a new use case emerges requiring a 28 px value. A `Spacing-28` token is added to the scale, slotting naturally between `Spacing-24` and `Spacing-32`.
> - Incorrect: a component uses a raw value like `17 px` instead of binding to a token.

### Grid & breakpoints `stable`

> Corresponds to Decision Log entry `DL-033`.

> **Rule:** The Common Design System defines **five viewport breakpoints** — `XS`, `S`, `M`, `L`, `XL` — representing screen-width ranges. These are distinct from the `Size` property used on component variants, which groups viewports into **three authoring bands** (see `DL-017`).
>
> **Viewport breakpoints.**
>
> | Token | Range | Usage |
> |---|---|---|
> | `XS` | 320 – 374 px | Small mobile (portrait) |
> | `S` | 375 – 767 px | Standard mobile (portrait) |
> | `M` | 768 – 1023 px | Tablet, mobile (landscape), desktop window not full screen |
> | `L` | 1024 – 1199 px | Small desktop, tablet (landscape) |
> | `XL` | 1200 px and up | Standard desktop |
>
> **Size bands.** The three-value `Size` property used on component variants maps to the five viewport breakpoints as bands:
>
> | `Size` | Covers viewports | Range |
> |---|---|---|
> | `S` | `XS` + `S` | 320 – 767 px |
> | `M` | `M` | 768 – 1023 px |
> | `L` | `L` + `XL` | 1024 px and up |
>
> **Min / max widths per Size.** Components use these values when authoring min-width and max-width constraints on the root frame (per `DL-017`):
>
> | `Size` | Min width | Max width |
> |---|---|---|
> | `S` | 320 px | 767 px |
> | `M` | 768 px | 1023 px |
> | `L` | 1024 px | uncapped |
>
> **Rationale:** Two concepts are separated because they answer different questions. **Viewport breakpoints** answer *"how wide is the screen?"* — they describe the granular reality a layout must respond to. **Size bands** answer *"what shape is this component authored in?"* — they describe how a component variant responds to a range of viewports. One component authored at `Size=S` covers both `XS` and `S` viewports because the mobile band is a coherent design context.
>
> The overlap in names (`Size=S`, `Viewport=S`) is intentional alignment, not collision. `Size=M` and `Viewport=M` point to the same band (768–1023 px), which is why they share the letter. `Size=S` and `Size=L` each cover two viewports, so the relationship is not one-to-one but the letter marks the band's anchor.
>
> **Examples:**
>
> - A designer building a `Card` component authors three variants: `Size=S` (320–767 px), `Size=M` (768–1023 px), `Size=L` (1024 px+). The `S` variant is used on both `XS` and `S` viewports; the `L` variant is used on both `L` and `XL` viewports.
> - A layout designer working on a responsive page reads viewport behavior at the five-value granularity (`XS` vs `S` matters for a specific element), but picks components authored at the three-value granularity.

### Iconography `stable`

> Corresponds to Decision Log entry `DL-037`. See also `DL-027` (Figma authoring conventions for icons).

> **Authoring location.** Icons are authored in the **`Icons Assets`** file, inside the **`Studio Assets - NI (Common, Top10, BM, BH)`** project.
>
> Authoring mechanics — flattened vectors, internal layer named `ic`, default fill `#919191`, consumed as instance-swap properties with defaults set, color bound to a variable when used in components — are documented in Figma authoring conventions § Icon handling (`DL-027`).

#### Icon libraries `stable`

> **Two libraries.** Icons are organized into two libraries with different visual densities:
>
> - **Simple** — lower visual detail. Each Simple icon has both an **outlined** and a **filled** variant.
> - **Complex** — higher visual detail. No outlined/filled variant pair.
>
> **Categories.** Each library is organized into categories. Categories may overlap between libraries, but the icon sets within them are distinct.
>
> | Library | Categories |
> |---|---|
> | Simple | general, sports, casino, system, education, descriptive, money, hands, food, time and date, emoji, user, trustpilot, social, ai, pets |
> | Complex | general, status & feedback, time and date, home equipment & municipality, users, hands, pets, network & technology, media, transport, dating, sports, money, food, communication, health |

#### Sizing `stable`

> **Authoring size.** Every icon is authored at **24 × 24 px**. There is no other authoring size; all icons share a single canvas.
>
> **Render sizing.** Icons are scalable. They may render at any size in components, but **render sizes must align to the 4 px grid**. There is no defined icon-size scale, no "default render size," and no icon-size tokens. Render size is decided per consumption context.
>
> **Rationale:** A single authoring size eliminates an entire class of consistency problems (icons drawn at different scales accumulating subtle visual mismatches). Scaling to render is a small visual cost in exchange for a much simpler authoring model. The 4 px-grid render rule keeps icon usage aligned with the system's spatial vocabulary.
>
> **Example:**
> - Correct: a 16 px icon inside a button. (16 is on the 4 px grid.)
> - Correct: a 32 px icon in a feature card.
> - Incorrect: an 18 px icon. (Off-grid render size.)

#### Naming guideline `stable`

> **Aim for generic, basic names.** Icon names may be **function-based** (e.g., `search`, `edit`), **metaphor-based** (e.g., `magnifier`, `pencil`), or a sensible mix — whichever produces the clearest, most discoverable name in context. There is no strict rule favoring one over the other.
>
> **The test:** if a designer searching for an icon by intuition would type the name you chose, the name is good.
>
> **Variant naming for Simple icons.** Each Simple icon has outlined and filled variants. _Naming convention for the variant pair is currently undocumented — see `OQ-012`._

#### Unflattened backup `stable`

> Icons are flattened to a single SVG before being consumed. A dedicated **unflattened page** in the `Icons Assets` file preserves the original stroke vectors as a backup, so an icon can be re-edited if its design needs to change.
>
> **Rule:** The unflattened page is **not** an active authoring surface for new icons or for daily edits. It is the archive of editable sources. Icons consumed by components always come from the flattened, published surface.

#### Choosing Simple vs Complex `proposed`

> **Status:** No formal rule today; designer discretion. The following is a **proposal** to evaluate.
>
> **Proposed rule:** Use **Simple** for UI affordances — buttons, menus, inline icons, navigation, status — where icons are read quickly and at small sizes. Use **Complex** for marketing surfaces, empty states, and illustrative purposes where the icon carries more visual weight.
>
> **Why proposed.** Without a rule, designers pick by feel, and the same context across products may end up with different libraries. A simple split based on the icon's *role* in the interface gives designers a fast decision and keeps usage consistent across teams.
>
> See Open Questions § `OQ-013`.

#### Illustrations and logos `stable`

> Iconography sits next to two related but separately-managed asset types. Each has its own home and its own (or non-existent) governance:
>
> | Asset type | Lives in | Notes |
> |---|---|---|
> | **Icons** | `Icons Assets` file | This section. |
> | **Internal logos** (the company's own logos) | A dedicated page within the Design System file | Same library and authoring conventions as icons (flattened, instance-swap consumption). |
> | **Client logos** | A separate "Logos" file | Logos of partner / client brands. |
> | **Illustrations** | Not centrally managed today | No file, page, or gallery. See `OQ-010`. |
>
> _The illustration gap is intentionally surfaced here rather than silently accepted._

#### Open icon topics `pending`

> The following icon-related topics do not yet have decisions; each is tracked as an Open Question and will be resolved into Decision Log entries when addressed:
>
> - **`OQ-009`** — Icon governance: how new icons are added to the library, who reviews, and how duplicates are prevented.
> - **`OQ-010`** — Illustrations: should they be centrally managed, and if so, where and how?
> - **`OQ-011`** — Icon accessibility conventions: alt text, decorative-vs-meaningful distinction, ARIA attributes. Likely tied to `OQ-007` (implementation technology).
> - **`OQ-012`** — Variant naming for Simple icons (outlined / filled).
> - **`OQ-013`** — Choosing Simple vs Complex: formalize the proposed rule above, or adopt a different approach.

### Color

> Color is not documented here as a standalone foundation because it is inseparable from token architecture. See [Tokens](#tokens).

### Elevation

> Elevation is expressed through color tokens. See [Tokens](#tokens).

### Motion

> Motion is out of scope for this document.

### Radius `stable`

> Corresponds to Decision Log entry `DL-036`.

> **Canonical source.** The border-radius token inventory is canonically defined in **`measurements.json`**, under the `Border Radius` group, exported from Figma. If the table below and `measurements.json` ever disagree, **`measurements.json` is the source of truth**. The table is a human-readable mirror maintained for doc readability.
>
> **Radius inventory.**
>
> | Token | Value (px) |
> |---|---|
> | `Border Radius-0` | 0 |
> | `Border Radius-2` | 2 |
> | `Border Radius-4` | 4 |
> | `Border Radius-8` | 8 |
> | `Border Radius-16` | 16 |
> | `Border Radius-20` | 20 |
> | `Border Radius-40` | 40 |
> | `Border Radius-circle` | 80 |
>
> **About the scale.** Radius tokens follow the same numeric-naming convention as spacing: the token name is the value, not a semantic tier. New values can be added in their natural numeric position without disrupting the existing scale.
>
> The scale is mostly 4 px-aligned (0, 4, 8, 16, 20, 40) with `Border Radius-2` as a deliberate fine-grained exception, mirroring `Spacing-2`.
>
> **The `circle` exception.** `Border Radius-circle` (value: 80 px) is the one semantically-named token in the scale. It represents "as round as possible" — the value is high enough to produce a fully-round shape on any element at typical component sizes, which is the behavior the semantic name captures. A numeric name (e.g., `Border Radius-80`) would misrepresent the intent: the token's purpose is "make this round," not "apply an 80 px radius specifically." When authoring a component that should appear circular regardless of size, use `Border Radius-circle`, not a specific numeric value.
>
> **Rationale:** Numeric naming keeps the scale extensible and self-documenting, consistent with the spacing scale. The `circle` exception is justified by intent — a fully-round shape is a recurring design goal that the numeric scale cannot express without accidentally locking in a specific pixel value.
>
> **Example:**
> - Correct: a card uses `Border Radius-8`. An avatar uses `Border Radius-circle`.
> - Correct: a new use case requires a 12 px radius. A `Border Radius-12` token is added to the scale.
> - Incorrect: an avatar uses `Border Radius-40` to approximate a circle. Use `Border Radius-circle` instead — the intent is "round," not "40 px."

---

## Tokens

### Architectural principles `stable`

These principles apply regardless of the current architecture, and are expected to survive the planned refactor.

> **Rule:** Infrastructure collections are prefixed with an underscore. Collections without an underscore are the consumption surface.
>
> **Rationale:** Gives designers and AI tools a mechanical signal for which tokens to consume. No need to understand the full architecture to know what's safe to use.
>
> **Example:** `_Primitive-Colors` (and `_Role`, under review) are infrastructure. `Mode`, the extended brand/theme collections, `Measurements`, and `Typography` are the consumption surface. (`_Brand` is **deprecated** — replaced by the standalone extended collections in the refactor; see `DL-039`.)

> **Rule:** Components consume only the semantic/consumption layer. They never reach past it into infrastructure collections.
>
> **Rationale:** The semantic layer is the stable interface. Infrastructure can be restructured without breaking components, as long as the semantic layer's surface is preserved.

> **Rule:** Every semantic token must have a documented usage intent. A designer should be able to read the token's documentation and know when to use it without asking a maintainer.
>
> **Rationale:** Multi-brand consumption requires designers to pick tokens correctly. Without documented intent, designers guess, and the system diverges across teams.

> **Rule:** Published components contain **no hardcoded values** for properties that have a token. Every color fill, stroke, typography attribute, effect, spacing value, corner radius, and sizing value in a published component is bound to a Figma variable or style.
>
> **Rationale:** A component with hardcoded values is a silent fork — it will not respond to system-level updates, will not switch with brand mode, and will diverge from the rest of the library over time. Binding everything to variables or styles is what makes the semantic layer actually the consumption surface (Principle 3) rather than a suggestion. Enforcement mechanics live in the Figma authoring conventions section; the rule itself is authored here because it governs all components, not only their Figma representation.
>
> **Example:** A button's background is bound to `primary` from `Mode`, its corner radius is bound to a radius variable from `Measurements`, its label typography is bound to a style from `Typography`. A button with a `#3B82F6` fill hardcoded on the frame is in violation — regardless of whether it looks correct today.

### Current architecture `stable`

> The "extended collections" refactor has landed (`DL-039`). The shape below reflects current reality; the detailed token tables, override model, and per-brand matrix live in Tokens § Extended collections. The previous three-layer (`_Primitive-Colors → _Brand → Mode`) model is superseded — see `Archive.md` (historical entries `DL-004` / `DL-006`).

**Color architecture:**

1. **`_Primitive-Colors`** — Raw HEX values. No semantics. Single mode. Example: `Turquoise/Turquoise-500`. Infrastructure; not consumed directly.
2. **`Mode`** — Default semantic / consumption layer, aliasing primitives directly. Two modes: 🌤️ Light and 🌒 Dark. Holds the 55 semantic / brand / status / elevation / component tokens.
3. **Extended collections** (19, one per brand/theme) — carry the same token set as `Mode`, **override a subset** (chiefly the eight brand tokens) and **inherit the rest**. Brand selection = applying the relevant extended collection. Each brand is a **standalone** collection; this replaces the now-**deprecated** `_Brand` collection (brands are no longer modes within `_Brand`).

**Other collections:**

- **`Measurements`** `stable` — spacing, radius, and related scalar values.
- **`Typography`** `stable` — type-related tokens.
- **`_Role`** `in-review` — purpose under review. See Open Questions.

### Token usage guide `in-review`

> Corresponds to Decision Log entry `DL-038`.

#### Purpose and structure

> This guide documents the **intent** of each semantic token in the `Mode` collection — what it represents, when to use it, when not to. It is the answer to "I don't know which token to pick" and the foundation that makes multi-brand consumption reliable: a designer choosing tokens for a new brand, or an AI tool generating components, can resolve the right choice from this guide alone.
>
> **Canonical source.** The token inventory is defined canonically in **`mode.json`**, exported and merged from Figma's `Mode` collection (light + dark modes combined into one file). If the descriptions in this guide and the `$description` fields in `mode.json` ever disagree, **the Figma source is authoritative** — the JSON is exported from Figma, and Figma is where token descriptions are edited. The doc text is a human-readable mirror plus the additional intent and pairing context that doesn't fit in a Figma description.
>
> **Each token entry contains:**
> - **Intent** — one sentence on what the token represents.
> - **When to use** — concrete cases.
> - **When not to use** — cases that look similar but call for a different token.
> - **Pairs with** — tokens commonly used alongside (e.g., body color paired with a surface).
> - **Light / Dark** — both hex values, since the token resolves differently per mode.
>
> **Status of this section.** The guide is `in-review` while groups are populated. Each group's status reflects how complete it is. Body and Level groups are populated; remaining groups are structured stubs that will be filled in future iterations.

#### Pairing matrix — Body × Level `stable`

> Restrictions are authored on the Body tokens (the source of truth — see `DL-038`). Level tokens describe the surface; the matrix below is a visualization of the Body-side rules across both light and dark modes.
>
> A pairing fails if it fails in **either** mode (descriptions are mode-agnostic — one rule must hold for both).

| Body / Level | Background | Background-Alt | Down-10 | Down-10-Alt | Base | Base-Alt | Up-10 | Up-10-Alt | Up-20 | Up-20-Alt |
|---|---|---|---|---|---|---|---|---|---|---|
| **Body-1** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Body-2** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| **Body-3** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Body-4** | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

> **Reading the matrix.** ✅ means the pairing is allowed in both modes. ❌ means the pairing fails contrast (or is visibly weak) in at least one mode and should not be used.

#### Body group `stable`

> Body tokens carry text and icon color. They pair with surface (Level) tokens; restrictions are authored here on the Body side.

##### `Body-1`

> **Light:** `#191919` · **Dark:** `#EEEEEE`
>
> **Intent:** primary text and icons — the strongest, most-prominent foreground color.
>
> **When to use:** any text or icon that should be most readable and most emphasized — body copy, primary headings, default icon color in most components.
>
> **When not to use:** when reduced visual prominence is the design intent (use `Body-2`, `Body-3`, or `Body-4`).
>
> **Pairs with:** any Level token. No surface restrictions.

##### `Body-2`

> **Light:** `#383838` · **Dark:** `#D5D5D5`
>
> **Intent:** secondary text and icons — slightly less prominent than `Body-1`.
>
> **When to use:** secondary information, subordinate labels, less-emphasized icons.
>
> **When not to use:** primary content (use `Body-1`); on the topmost surfaces (see restrictions).
>
> **Pairs with:** all Level tokens **except** `Up-20`, `Up-20-Alt` (insufficient contrast in dark mode).

##### `Body-3`

> **Light:** `#4C4C4C` · **Dark:** `#BDBDBD`
>
> **Intent:** tertiary text and icons — visibly de-emphasized but still readable.
>
> **When to use:** captions, helper text, supporting metadata, less-important icons.
>
> **When not to use:** content that needs full prominence (use `Body-1` or `Body-2`); on upper surfaces where contrast collapses (see restrictions).
>
> **Pairs with:** Levels `Background`, `Background-Alt`, `Down-10`, `Down-10-Alt`, `Base`, `Base-Alt`. **Forbidden on:** `Up-10`, `Up-10-Alt`, `Up-20`, `Up-20-Alt`.

##### `Body-4`

> **Light:** `#8B8B8B` · **Dark:** `#8B8B8B`
>
> **Intent:** disabled or least prominent text and icons — intentionally low-contrast for de-emphasis.
>
> **When to use:** disabled states, placeholder text, the most subordinate UI labels.
>
> **When not to use:** any content that needs to be read at a glance; on most upper surfaces (see restrictions).
>
> **Pairs with:** Levels `Background`, `Background-Alt`, `Down-10`. **Forbidden on:** `Down-10-Alt`, `Base`, `Base-Alt`, `Up-10`, `Up-10-Alt`, `Up-20`, `Up-20-Alt`.
>
> **Note:** `Body-4` is intentionally low-contrast by design. Even on the surfaces where it is allowed, it does not meet AA-normal contrast in either mode — its allowed pairings reflect the system's accepted threshold for disabled / least-prominent text. Use sparingly and never for content that needs to be read quickly.

#### Level group `stable`

> Level tokens express **vertical position** in the interface — page background at the bottom, tooltips at the top. Each level has an `-Alt` variant for cases where two adjacent levels must be visually distinguished. The `-Alt` value differs from its base in light mode (slightly off-white or gray) and equals its base in dark mode for several levels (the dark-mode contrast comes from level position, not from `-Alt` differentiation).
>
> Pairing restrictions with Body tokens are **not duplicated here** — they are authored on the Body side as the single source of truth (see `DL-038`).

##### `Background`

> **Light:** `#FFFFFF` · **Dark:** `#191919`
>
> **Intent:** main page background.
>
> **When to use:** the lowest-elevation surface — the page itself.

##### `Background-Alt`

> **Light:** `#F9F9F9` · **Dark:** `#191919`
>
> **Intent:** main page background alternative — visually distinct from `Background` when needed in light mode.
>
> **Previous name:** `Surface-Subtle`.

##### `Down-10`

> **Light:** `#FFFFFF` · **Dark:** `#383838`
>
> **Intent:** drawers and components placed on top of the page background.

##### `Down-10-Alt`

> **Light:** `#EEEEEE` · **Dark:** `#383838`
>
> **Intent:** alternative background for drawers and components on top of the page background.
>
> **Previous name:** `Surface-2`.

##### `Base`

> **Light:** `#FFFFFF` · **Dark:** `#4C4C4C`
>
> **Intent:** base level components such as cards.
>
> **Previous name:** `Surface-3`.

##### `Base-Alt`

> **Light:** `#F9F9F9` · **Dark:** `#4C4C4C`
>
> **Intent:** alternative background for base level components.

##### `Up-10`

> **Light:** `#FFFFFF` · **Dark:** `#717171`
>
> **Intent:** components that sit on top of base level (cards) — e.g., a popover within a card.

##### `Up-10-Alt`

> **Light:** `#EEEEEE` · **Dark:** `#717171`
>
> **Intent:** alternative background for components on top of cards/base level.
>
> **Previous name:** `Surface-4`.

##### `Up-20`

> **Light:** `#FFFFFF` · **Dark:** `#8B8B8B`
>
> **Intent:** components closest to the user, e.g., tooltips.

##### `Up-20-Alt`

> **Light:** `#BDBDBD` · **Dark:** `#8B8B8B`
>
> **Intent:** alternative background for components closest to the user.
>
> **Previous name:** `Surface-5`.

#### Border group `pending`

> _Pending — to be populated in a future iteration._
>
> Tokens: `Border-1`, `Border-2`. Both currently described as "separators, borders, dividers" — a future round will distinguish their intents.

#### Brand group `pending`

> _Pending — high priority. Several tokens currently lack documented intent or have one-word descriptions._
>
> Tokens: `Primary`, `Secondary`, `Tertiary`, `Shade`, `Saturated`, `CTA`, plus `Accent` and `Accent-Subtle`. The brand group is most exposed to multi-brand confusion and is the section that most directly addresses the original "designers can't pick tokens" problem.

#### Semantic / Status group `pending`

> _Pending._
>
> Tokens: `Info`, `Info-Bg`, `Info-Hover`, `Error`, `Positive`, `Element`. Note: `Warning` is absent at this level and exists only in the Severity group — relationship to be clarified.

#### Severity group `pending`

> _Pending._
>
> Twelve tokens across four sub-groups (Positive, Error, Warning, Info), each with three intensity levels (`01` strongest, `02` mid, `03` lightest). Descriptions are currently empty in Figma.

#### Black/White polarity group `pending`

> _Pending._
>
> Tokens: `Black-White`, `White-Black`, `Black-Black`, `White-White`. Descriptions are present in Figma; doc entries to be written.

#### Component-color group `pending`

> _Pending. Per `DL-008`, component-token exceptions exist for `Button` and `Sidebar`; `Reviews` and `Footer-Bg` are also component-specific tokens within `Mode`._
>
> Tokens: `Reviews`, `Footer-Bg`, `Sidebar / Bg`, `Button / Contained / Fg`, `Button / Contained / Fg-Info`, `Button / Outlined / Fg`, `Button / Outlined / Fg-Hover`, `Button / Ghost / Fg`, `Button / Ghost / Fg-Hover`.

### Component tokens `in-review`

> **Rule:** Component-specific tokens exist for `Button` and `Sidebar` only, within the `Mode` collection. This pattern is not being extended to additional components.
>
> **Rationale:** Component tokens add a layer of indirection that has been valuable for these two components but is not currently justified system-wide. Documented here so the inconsistency is explicit rather than accidental.
>
> **Example:** `button-background` in `Mode` references `primary`. A new component should consume `primary` directly, not define its own component-level token.

### Extended collections `stable`

> Corresponds to Decision Log entry `DL-039`. Supersedes the `Multi-brand strategy` and `Planned refactor` sections (now in `Archive.md`).

> **Canonical source.** Every color collection is exported to the repo's [`colors/`](./colors/) folder as one JSON per collection: [`colors/_Primitive-Colors.json`](./colors/_Primitive-Colors.json) (base palette), [`mode.json`](./mode.json) (the `Mode` default layer), and one `colors/<Brand>.json` per extended collection. The tables in this section are a human-readable mirror — **if a table and the JSON disagree, the JSON is the source of truth.**

> **Rule — three-role architecture.**
>
> | Role | Collection(s) | Modes | Holds |
> |---|---|---|---|
> | **Primitive base** | `_Primitive-Colors` | single (`Mode 1`) | 141 literal colors. Not consumed directly; **not** an extended collection. |
> | **Default semantic layer** | `Mode` | 🌤️ Light / 🌒 Dark | 55 semantic / brand / status / elevation / component tokens, each aliasing a primitive. |
> | **Extended collections** | 19 brand & theme collections | 🌤️ Light / 🌒 Dark | The same 55-token set; each **overrides a subset** of tokens and **inherits the rest** from `Mode`. |
>
> **Rationale:** Per-brand extended collections with selective overrides give each brand its identity while inheriting every shared semantic from `Mode`, so brands stay in sync automatically. This matches how tokens actually flow out of Figma (one collection per brand, resolved per mode).

> **Override model.** Within an extended collection a token is either **overridden** — a value was explicitly selected for it (`com.figma.isOverride` in Figma; `$override` in the JSON) — or it has **no value of its own and inherits the `Mode` default**. An override may resolve to the *same* color as the default; the marker means a value was *chosen*, not that it necessarily differs.

> **`Mode`'s brand tokens are not tied to any brand.** The brand tokens in `Mode` — `Accent`, `Accent-Subtle`, `Primary`, `Secondary`, `Tertiary`, `Shade`, `Saturated`, `CTA` — currently hold values identical to the **Best Money** collection. This is **only because Figma requires a default value** for every variable, and Best Money was used to populate that default. These values are a **technical placeholder, not a brand designation**: `Mode`'s brand tokens are brand-agnostic, and the actual brand is determined by the selected extended collection. Do not read the values in `Mode` as "the Best Money brand."

> **Brand identity lives in the eight brand tokens.** Across the 19 extended collections, overrides concentrate on those eight tokens (overridden in nearly every collection and both modes). A few collections additionally override component colors — `Footer-Bg`, `Reviews`, and occasionally `Button/*` or `Sidebar/Bg`.

> **Status — WIP collections.** **Jade**, **Business-Hub**, and all five **[Cappsool]** collections (Turquoise, Blue, Yellow, Green, Purple) are work in progress: their **dark-mode** values are **not yet confirmed**. Jade and Business-Hub specifically have unconfirmed dark-mode *brand* colors; the five Cappsool collections have all dark-mode values unconfirmed. Flagged `$wip` in each collection's JSON, and ⚠️ in the matrix below.

> **Consistency note — raw overrides.** A few component-color overrides are **hardcoded hex with no primitive alias** (flagged `$raw` in the JSON): `Reviews` in Simplify, Lagoon, Blue [Funnels], and Top10-Yellow; the entire `Button` set in Top10-Yellow; `Button/Contained/Fg` in Yellow [Cappsool]; `Sidebar/Bg` in Top10. The expectation is that an override aliases a primitive; these do not, and are candidates for cleanup.

> **Consistency note — primitive names.** Several `_Primitive-Colors` ramps carry a stray space in their name (e.g. `Steel Blue/Blue- 100`, `Emerald Green/Green- 100`, `Aqua Turquoise/Turquoise- 100`, `Lavender Purple/Purple- 200`). Names are preserved exactly as exported from Figma; flagged here for a future naming cleanup.

#### `Mode` default — token → `_Primitive-Colors` alias `stable`

> Canonical values in [`mode.json`](./mode.json). `{Token}` denotes an internal alias to another `Mode` token (the `Component colors`), not a primitive.
>
> | Group | Token | Light → primitive | Dark → primitive |
> |---|---|---|---|
> | Base | Black-White | Grayscale/Black | Grayscale/White |
> | | White-Black | Grayscale/White | Grayscale/Black |
> | | Black-Black | Grayscale/Black | Grayscale/Black |
> | | White-White | Grayscale/White | Grayscale/White |
> | Text | Body-1 | Grayscale/Gray-1000 | Grayscale/Gray-100 |
> | | Body-2 | Grayscale/Gray-900 | Grayscale/Gray-200 |
> | | Body-3 | Grayscale/Gray-800 | Grayscale/Gray-300 |
> | | Body-4 | Grayscale/Gray-500 | Grayscale/Gray-500 |
> | | Border-1 | Grayscale/Gray-200 | Grayscale/Gray-700 |
> | | Border-2 | Grayscale/Gray-150 | Grayscale/Gray-900 |
> | Brand | Accent | Turquoise/Turquoise-100 | Turquoise/Turquoise-500-Muted-1 |
> | | Accent-Subtle | Turquoise/Turquoise-50 | Turquoise/Turquoise-500-Muted-2 |
> | | Primary | Turquoise/Turquoise-500 | Turquoise/Turquoise-200 |
> | | Secondary | Turquoise/Turquoise-200 | Green/Green-500 |
> | | Tertiary | Turquoise/Turquoise-300 | Turquoise/Turquoise-300 |
> | | Shade | Green/Green-500 | Turquoise/Turquoise-300 |
> | | Saturated | Turquoise/Turquoise-300 | Turquoise/Turquoise-300 |
> | | CTA | Turquoise/Turquoise-500 | Turquoise/Turquoise-200 |
> | Status | Info | Blue/Blue-400 | Blue/Blue-200 |
> | | Info-Bg | Blue/Blue-100 | Blue/Blue-500 |
> | | Info-Hover | Blue/Blue-300 | Blue/Blue-250 |
> | | Error | Magenta/Magenta-400 | Magenta/Magenta-200 |
> | | Element | Yellow/Yellow-300 | Yellow/Yellow-200 |
> | | Positive | Green/Green-400 | Green/Green-200 |
> | Level | Background | Grayscale/White | Grayscale/Gray-1000 |
> | | Background-Alt | Grayscale/Gray-50 | Grayscale/Gray-1000 |
> | | Down-10 | Grayscale/White | Grayscale/Gray-900 |
> | | Down-10-Alt | Grayscale/Gray-100 | Grayscale/Gray-900 |
> | | Base | Grayscale/White | Grayscale/Gray-800 |
> | | Base-Alt | Grayscale/Gray-50 | Grayscale/Gray-800 |
> | | Up-10 | Grayscale/White | Grayscale/Gray-600 |
> | | Up-10-Alt | Grayscale/Gray-100 | Grayscale/Gray-600 |
> | | Up-20 | Grayscale/White | Grayscale/Gray-500 |
> | | Up-20-Alt | Grayscale/Gray-300 | Grayscale/Gray-500 |
> | Severity | Positive 🟢 01 / 02 / 03 | Green-500 / Green-400 / Green-150 | Green-400 / Green-200 / Green-125 |
> | | Error 🔴 01 / 02 / 03 | Red-700 / Red-500 / Red-200 | Red-600 / Red-400 / Red-100 |
> | | Warning 🟡 01 / 02 / 03 | Orange-600 / Orange-450 / Yellow-125 | Orange-500 / Yellow-300 / Yellow-125 |
> | | Info 🔵 01 / 02 / 03 | Blue-500 / Blue-400 / Blue-150 | Blue-400 / Blue-200 / Blue-125 |
> | Component | Reviews | {Saturated} | {Saturated} |
> | | Footer-Bg | {Primary} | {Level.Base} |
> | | Button/Contained/Fg (+ Fg-Info) | {White-Black} | {White-Black} |
> | | Button/Outlined/Fg | {CTA} | {CTA} |
> | | Button/Outlined/Fg-Hover | {Shade} | {Shade} |
> | | Button/Ghost/Fg | {CTA} | {CTA} |
> | | Button/Ghost/Fg-Hover | {Shade} | {Shade} |
> | | Sidebar/Bg | {Level.Down-10} | {Level.Down-10} |

#### Extended-collection override matrix `stable`

> Compact view — each collection's dominant brand ramp (light mode) and any non-brand overrides. Exact per-token light/dark primitives and hex live in each `colors/<name>.json`. ⚠️ = WIP (dark-mode values unconfirmed).
>
> | Collection | Brand ramp (light) | Non-brand overrides |
> |---|---|---|
> | 🟢 Best Money | Turquoise | — |
> | 🟢 BM-Funnel united | Turquoise | — |
> | 🔴 Top10 | Magenta (Tertiary → Turquoise) | Reviews, Sidebar/Bg `raw` |
> | 🔴 Top10-Funnel united | Magenta (Tertiary → Purple) | — |
> | 🟡 Top10-Yellow | Blue + Yellow | Reviews + all Button `raw` |
> | 🟣 Simplify | Purple | Reviews `raw` |
> | 🌈 SoFi | Cyan (+ Coral / Purple) | — |
> | 🌈 Floa | Turquoise / Pink / Blue (5 tokens only) | — |
> | 🌈 Lemonade | Hot Pink (Secondary → Gray) | — |
> | 👗 Lagoon | Blue | Reviews `raw` |
> | 🟠 Orange [Funnels] | Orange (+ Blue [Funnels]) | — |
> | 🔵 Blue [Funnels] | Blue [Funnels] | Reviews `raw` |
> | 🛻 Turquoise [Cappsool] ⚠️ | Aqua Turquoise (+ Yellow) | Footer-Bg |
> | 🟦 Blue [Cappsool] ⚠️ | Steel Blue (+ Yellow) | Footer-Bg |
> | 🟨 Yellow [Cappsool] ⚠️ | Yellow (+ Steel Blue) | Footer-Bg, Button/Contained/Fg `raw` |
> | 🟩 Green [Cappsool] ⚠️ | Emerald Green (+ Yellow) | Footer-Bg |
> | 🟪 Purple [Cappsool] ⚠️ | Lavender Purple (+ Yellow) | Footer-Bg |
> | 🚧 Business-Hub ⚠️ | Turquoise | — |
> | 🚧 Jade ⚠️ | Green / Turquoise | — |
>
> _Floa and Lemonade override only 5 of the 8 brand tokens (they leave `Tertiary`, `Shade`, `Saturated` inherited)._

---

## Component architecture

### Waiting Room Protocol `proposed`

> Corresponds to Decision Log entry `DL-022`.

> **Rule:** Before adding a component request to the waiting room, the designer completes a five-question checklist. Each question determines the submission path. Every submission resolves to exactly one of four outcomes: **new component, component update, slot proposal, or no change needed.**
>
> **Q0 — Search the DS library** for components with similar names or similar functions (including synonyms — "dialog," "modal," "popup," "overlay" may describe the same thing).
>
> **Q1 — Does a component already exist that does, or could do, what I need?**
> - **No** → Proceed to **Q4**. Submit as **new component**.
> - **Yes** → Proceed to **Q2**.
>
> **Q2 — Does the existing component, as-is, meet my need?**
> - **Yes** → **No submission needed.** Use the existing component.
> - **No, it needs a change** → Proceed to **Q3**.
>
> **Q3 — The cross-product test: Would all other places that use this component benefit from the change, or need this element added?**
> - **Yes (cross-product relevance)** → Submit as **component update** with a one-line justification of the cross-product relevance.
> - **No — this is specific to my case** → Submit as **slot proposal**: request a slot or property that lets your case customize without modifying the shared structure.
>
> **Q4 — New component proposals include:**
> - **Intent** — one sentence: what problem does this solve?
> - **Closest existing components** — what did you check, and why didn't they work?
>
> The waiting room lives inside the DS file itself. Proposals are reviewed and triaged by the **KIDO team**, who classify each entry into one of the four outcomes.
>
> **Rationale:** The waiting room currently receives proposals without a systematic duplication check or a cross-product check. This produces two failure modes: duplicate components entering the library under different names, and component bloat from requests that are actually local-customization needs. The checklist catches both — Q1 blocks duplicates, Q3 redirects local needs to slots. Every "no" path ends in a better-fitting outcome than "build a new thing."
>
> The cross-product test in Q3 honors Principle 1 (structure is shared, content is swappable). A request that isn't cross-product is, by definition, a content or context need — which slots exist to serve. Keeping structural changes cross-product means components stay stable across products, which is the Common Design System's core value.
>
> **Examples:**
> - A designer needs a confirmation dialog. Q1: dialogs exist. Q2: the existing `Dialog` works. → **Use existing, no submission.**
> - A designer needs `Dialog` to expose a dismiss callback. Q1: `Dialog` exists. Q2: no callback today. Q3: all products using `Dialog` would benefit from a dismiss callback. → **Component update**, justified cross-product.
> - A designer needs their `Card` to show a small star icon in the corner for their specific product. Q3: no other product needs this. → **Slot proposal** — request a `corner-decoration` slot on `Card`.
> - A designer needs a `SplitButton` primitive that doesn't resemble any existing component. Q1: nothing close. → **New component**, with intent and closest-existing-component analysis.

### Component naming `stable`

> Corresponds to Decision Log entry `DL-032`.

> **Rule:** A component's name matches its **developer implementation name exactly**. The name is agreed with engineering before the component is built.
>
> **Rationale:** When designer-side and developer-side names diverge, every conversation about a component requires translation, and every handoff becomes a coordination tax. Agreeing on the name up-front — before the component exists on either side — eliminates this entirely. The name becomes a shared vocabulary that designers, developers, and AI generation tools can all rely on without ambiguity.
>
> This rule interacts directly with the AI generation use case: an AI tool producing code from a Figma component should be able to use the component's name as its code name without transformation.
>
> **Example:** A composite component in Figma named `IconButton` is implemented in code as `IconButton` (same casing, same word boundaries). It is not `icon-button` in Figma and `IconButton` in code. It is not `Icon Button` in Figma and `IconButton` in code.
>
> **Note:** This rule concerns the component's *name* specifically. Figma property names use Title Case (`DL-023`); layer names use lowercase-hyphenated (`DL-024`). The component name itself matches code conventions because the code name is downstream.

### Other component architecture topics `pending`

> _Content pending. Will cover:_
> - Composition and slotting rules (including component-property-based slots)
> - State model (default, hover, focus, active, disabled, loading, error)
> - Variant strategy at the component level
> - Component naming conventions
> - Accessibility baseline
> - Anatomy documentation standard per component

---

## Templates

> Templates are full-page compositions that use DS components. They live in a separate template file and are not part of the DS component library. Their detailed documentation is out of scope for this document.
>
> See: Figma authoring conventions § Component organization → File structure, and Decision Log entry `DL-019`.

---

## Anti-patterns `pending`

> _Content pending._
>
> Will cover what not to do, and why. Early entries will include:
> - Detaching component instances to modify them
> - Referencing `_Primitive-Colors` (or any underscore-prefixed infrastructure collection, e.g. `_Role`) directly from a component
> - Using the legacy slot component pattern in new components

---

## Figma authoring conventions

> Figma-specific conventions for authoring and refactoring components in the source DS file. The principles and token architecture above are authoritative and apply here too. (Merged from the former `FIGMA-CONVENTIONS.md`; see `DL-016`.)

### Component organization

#### File structure `stable`

> Corresponds to Decision Log entry `DL-019`.

> **Rule:** Components — both atoms and composite components — live in a single DS file, which is the component library. Templates — full-page compositions that use DS components to demonstrate whole-screen layouts — live in a separate template file. There is no intermediate layer between component and template.
>
> **Rationale:** A single DS file is the library's surface. One source, one entry point, no ambiguity about where components live. Templates are separated because their purpose is different: they demonstrate how components compose into pages, not introduce new reusable primitives. Mixing them blurs the line between "authored component" and "example composition."
>
> **Example:** A new `Card` component is added to the DS file. A new "Onboarding flow" full-page template is added to the template file. A complex login form that is reused identically across products is a composite component in the DS file — not a partial template.

#### Single component vs component set `stable`

> Corresponds to Decision Log entry `DL-020`.

> **Rule:** A component becomes a component set as soon as it has at least one **variant** property. Boolean, text, and instance-swap properties do not require a component set — they may exist on a single component. When a component set exists (because it has at least one variant property), boolean, text, and instance-swap properties attach to the set as a whole and apply cross-variant.
>
> **Rationale:** Figma's mechanics split "variant" from other property types: variants produce a matrix of combinations, while booleans, text, and instance-swaps are free-floating. Aligning the authoring rule with Figma's mechanics keeps single components simple when they can be, and avoids spurious component sets.
>
> **Examples:**
> - A `Tag` component with only `hasIcon` (boolean) and a text label → **single component**.
> - A `Button` component with `Size` variants → **component set**. A boolean property like `hasIcon` applies across all `Size` variants.
> - A `Banner` component with `Variant` = Info / Warning / Error and a `dismissible` boolean → **component set**; `dismissible` applies across all variants.

#### Separate component sets vs variants within one set `stable`

> Corresponds to Decision Log entry `DL-021`.

> **Rule:** When a family of components is closely related but **structurally different**, each member is its own component set. When the difference is only in tokens, text, state, or property-level variation — not structure — the members are variants within one set.
>
> **Rationale:** Principle 1 (structure is shared, content is swappable) applies here. Structure is what makes a component what it is. If two components have different anatomies, they are not variants of the same thing — they are siblings, and forcing siblings into a single set misrepresents them and produces variant matrices that don't reflect the underlying reality.
>
> **Examples:**
> - `Button`, `IconButton`, and `LinkButton` have different anatomies (text + optional icon, icon-only, link-styled-as-button). **Separate component sets.**
> - A `Button` with `Variant` = Primary / Secondary / Tertiary has the same anatomy throughout; only tokens differ. **Variants within one set.**
> - A `Modal` and a `Drawer` serve similar purposes but have different structural shapes. **Separate component sets.**

---

### Responsive variant strategy `proposed`

> Corresponds to Decision Log entry `DL-017`.

> **Rule:** A component set expresses responsiveness through exactly one of two properties, never both:
>
> **`Device`** — with values `Desktop` and `Mobile`. Used when variants are locked to a device: the desktop variant cannot meaningfully appear on a mobile layout, and vice versa. Tablet is not a value — tablet layouts fall back to desktop or mobile via responsive breakpoints.
>
> **`Size`** — with values `L`, `M`, and `S`. Used when variants can work across devices, regardless of whether they have a "best fit" breakpoint. Each `Size` value corresponds to a **viewport band** defined in § Grid & breakpoints:
>
> | `Size` | Covers viewports | Range |
> |---|---|---|
> | `S` | `XS` + `S` | 320 – 767 px |
> | `M` | `M` | 768 – 1023 px |
> | `L` | `L` + `XL` | 1024 px and up |
>
> A `Size=S` variant is authored once and used across both mobile viewports (`XS` and `S`); a `Size=L` variant covers both desktop viewports (`L` and `XL`). See `DL-033` for the full viewport-breakpoint table.
>
> **`Size` may govern density, dimensions, or both**, depending on the component. What defines `Size` is not *what* it controls but *how it is used*: any `Size` variant may be used across breakpoints and is not locked to a single device.
>
> **Components remain horizontally flexible.** Each `Size` variant has both a **min-width** and a **max-width** authored on the component's root frame, corresponding to the viewport band it covers. Width between min and max is free. Both constraints are enforced using Figma's native min-width and max-width settings on the root frame's auto-layout — not by convention.
>
> The authoring values per `Size` are defined in § Grid & breakpoints:
>
> | `Size` | Min width | Max width |
> |---|---|---|
> | `S` | 320 px | 767 px |
> | `M` | 768 px | 1023 px |
> | `L` | 1024 px | uncapped |
>
> **Components may use any subset of `L/M/S`.** The full set is not required. A component may use only `L` and `S`, only `M`, or any combination that matches its actual variation.
>
> A component set must not use both `Device` and `Size` simultaneously. If you feel you need both, the component is device-bound and further variation should be expressed through other properties (e.g., a `Compact` boolean within each device variant).
>
> **Rationale:** `Device` and `Size` answer different questions. `Device` says *what this component is for* (locked to a specific device). `Size` says *what shape it takes* (usable across devices). Conflating them produces components where designers can't tell whether they're making a semantic choice ("this is the mobile one") or a formal choice ("this is the compact one"). Two clean properties, each with a narrow vocabulary, scale better than one overloaded property.
>
> Tablet is intentionally absent from `Device` because tablet layouts are not designed as a distinct breakpoint — they fall between desktop and mobile via responsive behavior. If a component genuinely needs a tablet-specific structural variant, that is a signal it belongs under `Size`, not `Device`.
>
> The flexibility rule exists because components must adapt to their containers (Principle 1: structure is shared, content is swappable). Authoring min-width and max-width via Figma's native constraints — rather than through designer discipline — makes the rule mechanical and enforced. Min-widths prevent a component from collapsing below its intended smallest usage; max-widths prevent it from stretching beyond its intended largest.
>
> **The Variant Question.** When authoring a component with more than one responsive variant, ask:
>
> > *Is this variant locked to a device, or can it work anywhere?*
> >
> > - **Locked to device** — this variant only makes sense on this device → use `Device`
> > - **Works anywhere** — this variant works across devices, even if it has a "best fit" → use `Size`
>
> **Examples:**
>
> - A mobile bottom navigation bar → `Device=Mobile`. A desktop version of this component does not exist as a meaningful variant.
> - A data table with a desktop multi-column layout and a mobile stacked layout → `Device=Desktop/Mobile`. Each variant is locked to its device.
> - A card component → `Size=L/M/S`. Any size can appear on any device; the variant is a shape/density choice, not a device choice.
> - A banner component with `Size=L` and `Size=S` but no `Size=M` → valid. Only variants the component actually has are defined.
> - A button with no responsive variation → neither property needed.
>
> **Device-bound components must state this in their description field**, for example: *"This component is device-bound: Desktop and Mobile variants are not interchangeable."* This surfaces the authoring rule as consumption context for anyone inserting the component elsewhere.
>
> **Reserved / deprecated names.** `Wide` and `Narrow` are deprecated variant values. Components currently using them should migrate to `Size`, with `Wide → L` and `Narrow → S`, leaving `M` blank. The components themselves remain in use; only the variant names and property change.
>
> Existing components using `Device=Desktop/Mobile` for cases that would more honestly be `Size` remain as-is. The rule applies to new components; refactoring existing ones is at maintainers' discretion.

---

### Property naming conventions `stable`

> Corresponds to Decision Log entry `DL-023`.

> **Rule:** Property names and variant values use **Title Case**. The documented exception is `Size`, whose values are `L`, `M`, `S` (per `DL-017`). Boolean property names are **plain** — a single noun describing the thing being toggled, not `has*` / `show*` / `with*` / `is*` prefixes.
>
> **Property order in the panel:**
>
> 1. Variant properties first (e.g., `Size`, `State`, `Variant`).
> 2. Boolean properties next.
> 3. Properties dependent on a boolean are placed **directly under that boolean** in the property panel, grouped as a visual unit. This grouping is visual ordering only — no "show when" conditional logic is used.
> 4. Text and instance-swap properties follow.
>
> **Conditional applicability.** If a property only applies to some variants, it is present only in those variants and absent from the rest. No conditional hiding mechanics; just omission.
>
> **Rationale:** A narrow, consistent property vocabulary makes component panels predictable across the library. Plain boolean names avoid the proliferation of `has*` / `show*` / `with*` variants that creep in over time and produce inconsistent naming. Grouping dependent properties under their boolean communicates the dependency visually, without the overhead of conditional-display logic that would need to be maintained per variant.
>
> **Examples:**
>
> A button with a trailing icon:
>
> ```
> Variant: Primary / Secondary / Tertiary   (variant property)
> Size: L / M / S                             (variant property)
> State: Default / Hover / Focus / Disabled   (variant property)
> Icon                                        (boolean)
>   Icon Type                                 (instance swap, grouped under Icon)
> Label                                       (text)
> ```
>
> - Correct boolean name: `Icon`. Incorrect: `hasIcon`, `showIcon`, `withIcon`.
> - Correct variant values: `Primary`, `Secondary`. Incorrect: `primary`, `PRIMARY`.
> - The exception `L / M / S` is documented in `DL-017` and does not generalize to other variant properties.

---

### Layer naming conventions `stable`

> Corresponds to Decision Log entry `DL-024`.

> **Rule:** Every layer carries a **semantic name** that describes its role. No `Frame 1`, `Group 2`, `Rectangle 3`, or other Figma default names in published components.
>
> Layer names are **lowercase and hyphenated** for multi-word nodes: `icon-left`, `button-label`, `input-field`, `helper-text`.
>
> **Common semantic names:** `container`, `wrapper`, `header`, `body`, `footer`, `content`, `icon`, `label`, `caption`, `action`, `divider`, `badge`.
>
> **Root frame naming.** The component's outermost frame uses the **component's own name** (e.g., `card`, `icon-button`, `form-field`), in lowercase-hyphenated form. Every other layer uses its semantic role.
>
> **Structural frames.** A frame that exists only for layout (e.g., an auto-layout wrapper grouping two elements for spacing) must still earn a semantic name. If no meaningful semantic name fits its role, use a generic one — `wrapper` or `container` — rather than a Figma default.
>
> **Component tree depth.** Each layer level should represent a real layout boundary. Not too deep — no unnecessary wrapper frames. Not too flat — no "everything in one frame."
>
> **Rationale:** Semantic layer names make components self-documenting in Figma's layer panel. A reader can understand a component's anatomy by skimming the tree, without inspecting properties or guessing from visual thumbnails. Lowercase-hyphenated naming distinguishes layers from variant values (Title Case) and property names (Title Case) at a glance.
>
> **Examples:**
>
> A `Card` component's layer tree:
>
> ```
> card
>  ├─ header
>  │   ├─ icon
>  │   └─ label
>  ├─ body
>  │   └─ content
>  └─ footer
>      ├─ divider
>      └─ action
> ```
>
> - Correct: `icon-left`, `helper-text`, `button-label`.
> - Incorrect: `Icon Left`, `iconLeft`, `HelperText`, `Frame 42`.
> - Correct: a wrapping frame with no better name → `wrapper`.
> - Incorrect: a wrapping frame left as `Frame 7`.

---

### Slots and nested instances `stable`

> Corresponds to Decision Log entries `DL-009`, `DL-010`, `DL-011`, and `DL-026`.

> **Rule:** When a component contains content that varies — either text, icons, or other components — that variation flows through a sanctioned mechanism:
>
> - **Text properties** for every user-facing text node (`label`, `title`, `helper-text`, `placeholder`). The value is editable from the instance panel without detaching.
> - **Boolean properties** for optional elements that can be shown or hidden (icon slot, badge, helper text, loading state). Never toggle visibility by manually showing or hiding layers — use a boolean.
> - **Instance-swap properties** for slots whose contents are other components (icons, action buttons, decorative components). Every instance-swap slot has a **default value set**.
> - **Variant properties** for visual states that differ in structure or color across the component.
> - **Component-property-based slots** (Figma's native slot feature) for slots that accept arbitrary components. This is the sanctioned slotting mechanism per `DL-009`. The legacy slot-component pattern is deprecated (`DL-010`).
>
> **Nested instances, not detached copies.** When a component contains another component (e.g., a `Button` inside a `Card`), the nested element is an **instance** of the source component, never a detached copy. Detaching is an anti-pattern (`DL-011`).
>
> **Exposing nested-instance properties.** Properties of nested instances that designers will commonly need to change (e.g., the button's variant, the icon's shape) are **exposed** on the parent component's property panel via Figma's nested-instance exposure. This lets consumers customize without drilling into the nested instance.
>
> **Preferred components.** When only certain variants are valid inside a slot (e.g., only icon-only button variants belong in a toolbar), set them as **"preferred" components** in the Figma component panel. Designers see the right options first, reducing the chance of inserting the wrong variant.
>
> **Nesting depth — soft guidelines.**
>
> - More than **~5 distinct nested component types** inside a single component is a signal to split the component into sub-components (atoms → molecules). This is a soft rule — when exceeded, review whether the component is trying to do too much.
> - A component with **no nested components at all**, where every detail is baked into a single frame, is a signal that atoms are missing from the system and should be extracted.
>
> **Rationale:** Every sanctioned variation mechanism preserves the link between an instance and its source component. Detaching breaks that link and creates a silent fork — the instance will not receive future updates, and its divergence is invisible. Exposing nested-instance properties gives designers the flexibility they need without encouraging detachment. Preferred components nudge consumers toward valid choices without restricting them by rule. The nesting-depth guidelines prevent the two failure modes of composite components: unmanageable monoliths (too many nested types) and premature flattening (no reusable atoms at all).
>
> **Examples:**
>
> - Correct: a `Dialog` with a `title` text property, a `description` text property, a `dismiss` boolean, and an `actions` slot accepting any `Button` variant. The dismiss icon is an instance-swap with a default.
> - Incorrect: a `Dialog` where the title is hardcoded, and designers are expected to detach to change it.
> - Correct: a `Toolbar` with a slot that has icon-only `Button` variants set as preferred components.
> - Incorrect: a `Toolbar` with a slot where any button is allowed — designers regularly insert full-label buttons that break the layout.
> - Signal to split: a `PageHeader` with 7 distinct nested component types. Reconsider whether `PageHeader` should be broken into `PageTitle`, `PageActions`, and `PageBreadcrumbs`.

---

### Icon handling `stable`

> Corresponds to Decision Log entry `DL-027`.

> **Rule:** Icons in the Common Design System are authored in a **separate icon file** and consumed by components as instances — never pasted as detached vectors.
>
> **Authoring conventions (icon file):**
>
> - Each icon is a **flattened vector** — no nested groups, no masks, no boolean operations.
> - The vector layer inside each icon component is named **`ic`**. (This is a documented exception to the semantic-layer-naming rule in `DL-024`.)
> - The vector's fill is **`#919191`** by default. Color is not applied on the path itself.
>
> **Consumption conventions (in components):**
>
> - When an icon is placed inside a component, **its color must be bound to a variable** from the `Mode` collection. Hardcoded colors on icon instances are not permitted.
> - Icons are inserted as **instance-swap properties** (see Slots and Nested Instances), with a default value set.
>
> **Icon updates propagate automatically.** Because every icon is a component instance sourced from the icon file, upstream changes in the icon file flow to every consumer without manual intervention.
>
> **Rationale:** Centralizing icons in one source file makes upstream updates safe and universal — fix a path once, every component using that icon updates. Flattened vectors eliminate variation in how icons are internally structured, which matters for consistent rendering, handoff, and code export. The `ic` layer name is a deliberate exception to semantic naming because icons are a known, uniform primitive — there is no ambiguity about what an icon's single path represents, so the short name is a convention rather than a loss of semantic clarity. The `#919191` base color is a neutral gray that is visible against light and dark backgrounds during authoring, which makes it immediately clear when an icon is missing its color binding in a component (it will appear gray, not invisible and not mis-tinted).
>
> **Examples:**
>
> - Correct: inserting an icon instance into a `Button` and binding its color to the token used by the button's label.
> - Incorrect: pasting an icon's vector paths directly into a button.
> - Correct: an icon's internal layer named `ic`, fill `#919191`.
> - Incorrect: an icon's internal layer named `vector-1`, fill `#000000`.

---

### Interactive states `stable`

> Corresponds to Decision Log entry `DL-028`.

> **Rule:** Interactive states are modeled as a **variant property** named `State`, using the following vocabulary:
>
> `Default` / `Hover` / `Focus` / `Disabled` / `Error`
>
> Additional states (e.g., `Loading`, `Selected`, `Pressed`) are added to the `State` property only when the component genuinely supports them. A component without a hover state (e.g., a static badge) does not need a `State` property at all.
>
> **Rationale:** A narrow, consistent state vocabulary across the library makes components predictable. `Focus` (not `Focused`) aligns with CSS pseudo-class conventions (`:focus`, `:hover`) and reads naturally in code. `Error` is included as a state rather than a separate property because in most components it co-occurs with the other interactive states mutually exclusively — a component is either in a default, hover, focus, disabled, *or* error state at any given moment.
>
> **Reserved / avoid.** The following state names should not be used: `Normal`, `Active`, `Inactive`, `Focused`, `Focussed`. These are ambiguous (`Active` especially — it means "pressed" to some and "selected" to others) or simply inconsistent with the chosen vocabulary.
>
> **Examples:**
>
> - A `Button` component has `State = Default / Hover / Focus / Disabled`. No `Error` — buttons don't generally have an error state.
> - A `TextInput` component has `State = Default / Hover / Focus / Disabled / Error`.
> - A `Badge` component is static and has no `State` property.

---

### Auto-layout conventions `stable`

> Corresponds to Decision Log entry `DL-025`.

> **Rule:** **Every frame that contains children must use auto-layout.** No exceptions.
>
> - Auto-layout is applied at **every level** of the component tree: e.g., `card` → `content` → `row` → `icon + label`.
> - **Spacing between children is expressed as `gap`** in the auto-layout panel — never as margins on individual nodes.
> - **Resizing mode is explicitly set on every frame**: `fixed`, `hug contents`, or `fill container`. Never left undefined.
> - **Absolute positioning** is permitted only for:
>   - Decorative overlays
>   - Focus rings drawn as effects
>   - Elements that genuinely float (tooltips, badges positioned relative to a parent)
>
> **Rationale:** Auto-layout is the only way components resize correctly in production. A component without it will break the moment a designer changes instance text or swaps an icon. Expressing spacing as `gap` (rather than per-node margins) keeps the spacing contract at the container level, where it belongs and where it can be changed once. Explicit resizing modes eliminate the silent, brittle "default" behavior that breaks when a component is placed in an unfamiliar container.
>
> **Examples:**
>
> - Correct: a `card` frame with auto-layout, `gap: 16px`, `padding: 24px`, resizing `hug contents`. Its children are all auto-layout frames with their own resizing explicitly set.
> - Incorrect: a `card` frame where the title sits 24px from the top via a manual Y coordinate, and the body has a 16px top margin.
> - Correct: a tooltip positioned relative to its trigger via absolute positioning — this genuinely floats.
> - Incorrect: a footer action row positioned absolutely at the bottom of a card — this should be an auto-layout child with `fill container` horizontal sizing.

---

### Library and page organization `stable`

> Corresponds to Decision Log entry `DL-029`.

> **Rule:** The DS file is the single source of truth for all components (atoms and composites). Templates live in a separate template file (see Component organization § File structure).
>
> **Component placement within the DS file.** Every component **lives above any frame or section** in the Figma layers panel — never nested inside a frame or section as a master. Only **instances** of components live inside frames.
>
> **Rationale:** Keeping component masters at the file's top level, outside any frame, preserves their discoverability and prevents accidental nesting. A master component nested inside a frame behaves unpredictably (for example, its variants can become hard to navigate, and publishing behavior can subtly differ from a top-level master). Confining frames to contain only instances — never masters — keeps the line between "authored component" and "used component" crisp.
>
> **Examples:**
>
> - Correct: a `Button` component master sits at the file root on its designated page; instances of `Button` appear inside documentation frames, example frames, and within other composite component masters.
> - Incorrect: a `Button` component master placed inside a `Components / Buttons` section frame for organization purposes.

---

### Description field conventions `stable`

> Corresponds to Decision Log entry `DL-030`.

> **Rule:** Every published component has a Figma description in the following format:
>
> ```
> Also known as: {alias1}, {alias2}, {alias3}
> {component name typed on Hebrew keyboard layout — for Hebrew-locale search}
> {one-line purpose description — optional}
> ```
>
> **Additional rule for device-bound components.** A component whose responsive variant strategy uses `Device` (see `DL-017`) must include a line stating so in its description — for example: *"This component is device-bound: Desktop and Mobile variants are not interchangeable."*
>
> **Field responsibilities.**
>
> - **Also known as** — common synonyms and informal names used by PMs, developers, and non-designers. Helps designers find the component when they don't know the official name.
> - **Hebrew-keyboard misprint** — the component name typed on an English keyboard while the Hebrew keyboard layout is active. Ensures Hebrew-locale designers can find the component when they have the wrong layout active. The component author generates the misprint; a helper tool is available.
> - **Purpose line** — optional. One sentence describing what the component does. Skip if the component's name and aliases already make this obvious.
>
> **Rationale:** Figma's search matches against the description field. Populating it deliberately turns search into a reliable discovery tool, which directly supports the Waiting Room Protocol (`DL-022`) — a designer searching thoroughly before proposing a new component depends on components being findable under the words they actually use. The Hebrew-keyboard misprint line handles a specific, high-frequency failure mode in a bilingual environment that English-only libraries never encounter.
>
> **Example — `Button`:**
>
> ```
> Also known as: CTA, action button, primary action
> נואאםמ
> A clickable element that triggers an action or navigation.
> ```
>
> **Example — a device-bound `BottomNavigation`:**
>
> ```
> Also known as: bottom nav, tab bar, mobile nav
> ניאאםצ משהןע
> This component is device-bound: Desktop and Mobile variants are not interchangeable.
> ```

---

### Publishing and versioning `pending`

> _Content pending._
>
> Will cover: publishing cadence, versioning conventions, deprecation process, changelog conventions.

---

### Appendix: breakpoint min/max reference `stable`

> The canonical definition of viewport breakpoints, `Size` bands, and per-`Size` min/max authoring values lives in § Grid & breakpoints (`DL-033`). See also `DL-017` for the Responsive variant strategy rule that uses these values.
>
> **Summary (reference only):**
>
> | `Size` | Covers viewports | Min width | Max width |
> |---|---|---|---|
> | `S` | `XS` + `S` | 320 px | 767 px |
> | `M` | `M` | 768 px | 1023 px |
> | `L` | `L` + `XL` | 1024 px | uncapped |
>
> Use these values when authoring the min-width and max-width constraints on a component's root frame per the Responsive variant strategy rule.

---

## Code / implementation conventions `pending`

> _Content pending. Will be filled when implementation technology is chosen._

---

## AI generation guidelines `pending`

> _Content pending._
>
> This section will be a condensed, prompt-ready digest of the rest of the document, optimized for consumption by AI coding tools (Cursor first, others later). It will reference other sections rather than duplicate them, and will include explicit do/don't examples for the patterns most likely to be generated incorrectly.

---

## Decision Log

Decisions are listed newest first. Each entry has a unique ID, date, status, and supersession chain if applicable.

---

**DL-040** — 2026-06-24 — `stable`
**Typography is tiered-by-breakpoint: a typography token resolves to a different size per breakpoint (larger on desktop, smaller on mobile) while keeping one semantic name and a constant semantic tier. The mobile scale is "Option C" (one notch down): each token resolves to the next-smaller token's desktop value, with the entire body tier (18 px ↓) frozen. Mobile uses existing scale numbers only.**
Rationale: Designers were already shrinking type on mobile by hand, inconsistently (one desktop token → several different mobile sizes). Carrying the breakpoint inside the token enforces one consistent answer and keeps a single semantic name for code generation, while tier-consistency preserves document hierarchy.
Supersedes `DL-031` (device-invariant typography, now `deprecated` in `Archive.md`) and resolves `OQ-008`. Rollout prerequisites in progress: the mobile-mode mechanism on the breakpoint collection, and tokenizing the ~900 still-raw text nodes (untokenized text will not respond to the mode until bound). A scan of all 13 component/feature pages confirmed the `headingSm`/`bodyLg` convergence at 18 px does not occur in any customer-facing component.
Full rule: see Foundations § Typography → Tiered-by-breakpoint typography and Mobile scale — Option C.

---

**DL-039** — 2026-06-22 — `stable`
**Color architecture is three-role: `_Primitive-Colors` (base palette, single mode, *not* an extended collection) → `Mode` (default semantic layer, 🌤️ Light / 🌒 Dark, 55 tokens) → 19 extended brand/theme collections that override a subset of tokens (chiefly the 8 brand tokens) and inherit the rest from `Mode`. Overrides are marked `com.figma.isOverride` / `$override` and may resolve equal to the default. `Mode`'s brand-token defaults mirror Best Money for the technical reason that Figma requires a default value — they are brand-agnostic, not a brand designation. Collections are exported to `colors/*.json` (canonical source).**
Rationale: Per-brand extended collections with selective overrides give each brand its identity while inheriting all shared semantics from `Mode`, keeping brands in sync automatically and matching how tokens flow out of Figma.
Supersedes `Multi-brand strategy` (the `_Brand`-modes model, `DL-006`) and realizes/closes the `Planned refactor` (`DL-007`). Open: Jade, Business-Hub, and all five [Cappsool] collections have unconfirmed dark-mode values (WIP — Jade/Business-Hub brand colors specifically, Cappsool all dark values); some component-color overrides are raw hex (`$raw`); some `_Primitive-Colors` names carry a stray space.
Full rule: see Tokens § Extended collections.

---

**DL-038** — 2026-04-20 — `in-review`
**Token Usage Guide structure: each token entry contains Intent / When to use / When not to use / Pairs with / Light + Dark hex. Body × Level pairing rules are authored on the Body side as the single source of truth (Level descriptions intentionally do not duplicate the restrictions). The `mode.json` file (a merged light + dark export of the `Mode` collection) is the canonical source for token values and Figma descriptions.**
Rationale: Single-source pairing rules avoid the drift risk of double-documenting them on both Body and Level. Each Body token's restrictions are derived from contrast analysis across both modes — a pairing fails the test if it fails in either light or dark.
The `in-review` status reflects partial coverage: Body and Level groups are populated; Border, Brand, Semantic, Severity, Black/White, and Component-color groups are structured stubs.
Full rule: see Tokens § Token usage guide.

---

**DL-037** — 2026-04-20 — `stable`
**Iconography: icons authored in `Icons Assets` (project: `Studio Assets - NI (Common, Top10, BM, BH)`); two libraries (Simple with outlined/filled variants per icon, Complex without); single 24 px authoring size; render sizes aligned to 4 px grid; flattened consumption with unflattened-page backup. Internal logos live in the Design System file; client logos in a separate file; illustrations not centrally managed. Naming aims for generic, basic names — function-based or metaphor-based as fits context.**
Rationale: Two-library split balances UI density (Simple) with illustrative weight (Complex). Single authoring size avoids cross-icon scale drift. The 4 px-grid render rule keeps icons consistent with the system's spatial vocabulary.
Open icon topics tracked separately: `OQ-009` (governance), `OQ-010` (illustrations), `OQ-011` (a11y), `OQ-012` (Simple variant naming), `OQ-013` (Simple vs Complex selection rule).
Full rule: see Foundations § Iconography.

---

**DL-036** — 2026-04-20 — `stable`
**Radius inventory: canonically defined in `measurements.json` under the `Border Radius` group. Tokens named by numeric value (`Border Radius-4`, `Border Radius-16`, etc.) with one semantically-named exception: `Border Radius-circle` (value: 80 px) expresses "as round as possible" and should be used for fully-round shapes rather than a specific pixel value.**
Rationale: Numeric naming mirrors the spacing scale and keeps the set extensible. The `circle` exception preserves the intent ("make this round") rather than locking in a pixel value.
Full rule: see Foundations § Radius.

---

**DL-035** — 2026-04-20 — `stable`
**Spacing inventory: canonically defined in `measurements.json` under the `Spacing` group. Tokens named by numeric value (`Spacing-4`, `Spacing-16`, etc.) rather than semantic tiers. Mostly 4 px-aligned with `Spacing-2` as a deliberate fine-grained exception.**
Rationale: Numeric naming makes the scale self-documenting and extensible — new values slot into their natural position without renaming or semantic debates. Well-suited to a multi-product system with diverse spacing needs.
Full rule: see Foundations § Spacing & layout.

---

**DL-034** — 2026-04-20 — `stable`
**Typography inventory: defined canonically in `typography.json` (exported from Figma). Sizes range from `captionSm` (8 px) to `heroXl` (64 px), organized into five tiers (Hero, Heading, Body, Label, Caption). Weights are `Regular`, `SemiBold`, `Bold`. Inline tables in the doc are a human-readable mirror; the JSON is the source of truth.**
Rationale: Canonical source in the exported JSON matches how tokens actually flow from Figma to consumers; inline tables serve doc readability without becoming a second source of truth to maintain.
Full rule: see Foundations § Typography → Typography inventory.

---

**DL-033** — 2026-04-20 — `stable`
**Viewport breakpoints: five tokens (`XS / S / M / L / XL`) with defined width ranges. The three-value `Size` property (from `DL-017`) maps to viewport breakpoints as bands: `Size=S` covers `XS`+`S`, `Size=M` covers `M`, `Size=L` covers `L`+`XL`. Per-`Size` min/max width authoring values are defined (`S`: 320–767 px; `M`: 768–1023 px; `L`: 1024 px–uncapped).**
Rationale: Two concepts separated — granular viewport ranges for layout responsiveness, coarser `Size` bands for component authoring. The band relationship lets a single `Size` variant cover a coherent design context (two mobile viewports, or two desktop viewports) rather than forcing a variant per viewport.
Refines `DL-017` by replacing the loose "`L ↔ desktop, M ↔ tablet, S ↔ mobile`" suggested mapping with the explicit band definition, and adds min-width authoring to the flexibility rule.
Full rule: see Foundations § Grid & breakpoints.

---

**DL-032** — 2026-04-20 — `stable`
**Component naming: a component's name in Figma matches the developer implementation name exactly. Name is agreed with engineering before build.**
Rationale: Eliminates translation and coordination tax between design and engineering. Provides a single shared vocabulary for designers, developers, and AI generation tools.
Full rule: see Component architecture § Component naming.

---

**DL-030** — 2026-04-20 — `stable`
**Description field format for every published component: "Also known as" aliases line, Hebrew-keyboard misprint line, optional purpose line. Device-bound components additionally state this in their description.**
Rationale: Populating the description makes Figma search a reliable discovery tool, supporting the Waiting Room Protocol. The Hebrew-keyboard misprint handles a specific bilingual failure mode.
Full rule: see Figma authoring conventions § Description field conventions.

---

**DL-029** — 2026-04-20 — `stable`
**Library organization: components live above any frame or section in the Figma layers panel. Only instances live inside frames.**
Rationale: Top-level masters preserve discoverability and avoid unpredictable behavior caused by nested masters. Keeps the line between "authored component" and "used component" crisp.
Full rule: see Figma authoring conventions § Library and page organization.

---

**DL-028** — 2026-04-20 — `stable`
**Interactive states: modeled as a `State` variant property with vocabulary `Default / Hover / Focus / Disabled / Error`. Additional states (Loading, Selected, Pressed) added only when genuinely supported. Components without interactive states have no `State` property. Reserved/avoid: `Normal`, `Active`, `Inactive`, `Focused`.**
Rationale: Narrow, consistent state vocabulary. `Focus` aligns with CSS pseudo-class conventions. `Error` is a state because it co-occurs mutually exclusively with other interactive states.
Full rule: see Figma authoring conventions § Interactive states.

---

**DL-027** — 2026-04-20 — `stable`
**Icon handling: icons authored in a separate icon file as flattened vectors; internal vector layer named `ic` (exception to semantic layer naming); default fill `#919191`. When consumed in components, icon color must be bound to a variable; icons are inserted as instance-swap properties with defaults set.**
Rationale: Centralizing icons in one source file makes upstream updates propagate automatically. The neutral gray default surfaces missing color bindings visually.
Full rule: see Figma authoring conventions § Icon handling.

---

**DL-026** — 2026-04-20 — `stable`
**Slots and nested instances: text / boolean / instance-swap / variant / component-property-based slots are the sanctioned variation mechanisms. Nested components are instances, never detached. Properties of nested instances that designers commonly change are exposed on the parent. Preferred components are used for slots with restricted valid options. Soft depth guideline: >5 distinct nested types is a signal to split; zero nested components is a signal that atoms are missing.**
Rationale: Every sanctioned mechanism preserves the instance-to-source link. Exposing nested properties gives flexibility without encouraging detachment. Preferred components nudge toward valid choices. The depth guideline catches both monolith and premature-flatten failure modes.
Full rule: see Figma authoring conventions § Slots and nested instances.

---

**DL-025** — 2026-04-20 — `stable`
**Auto-layout is required on every frame that contains children. Spacing between children is expressed as `gap`, never per-node margins. Resizing mode (`fixed` / `hug contents` / `fill container`) must be explicitly set on every frame. Absolute positioning is permitted only for decorative overlays, focus rings, and elements that genuinely float (tooltips, positioned badges).**
Rationale: Auto-layout is the only way components resize correctly. `gap` keeps the spacing contract at the container level. Explicit resizing eliminates brittle defaults.
Full rule: see Figma authoring conventions § Auto-layout conventions.

---

**DL-024** — 2026-04-20 — `stable`
**Layer naming: semantic names for every layer; lowercase and hyphenated; root frame uses the component's name; structural-only frames fall back to `wrapper` or `container`. No Figma default names in published components.**
Rationale: Semantic names make components self-documenting in the layer panel. The lowercase-hyphenated convention distinguishes layers from property and variant names visually.
Full rule: see Figma authoring conventions § Layer naming conventions.

---

**DL-023** — 2026-04-20 — `stable`
**Property naming: Title Case for property names and variant values (exception: `L / M / S`). Boolean names are plain nouns (no `has*` / `show*` / `with*` prefixes). Order: variants first, then booleans with dependent properties grouped directly under them, then text and instance-swap. Conditional applicability is expressed by omission, not by "show when" logic.**
Rationale: Narrow vocabulary scales consistently across the library. Plain booleans avoid prefix proliferation. Visual grouping of dependent properties communicates dependency without the overhead of conditional-display logic.
Full rule: see Figma authoring conventions § Property naming conventions.

---

**DL-022** — 2026-04-20 — `proposed`
**Waiting Room Protocol: a five-question checklist (Q0 search → Q1 existence → Q2 fit → Q3 cross-product test → Q4 new-component details). Four outcomes: new component, component update, slot proposal, or no change needed. Reviewed by the KIDO team. Waiting room lives in the DS file.**
Rationale: Catches duplicate proposals (Q1) and redirects local-customization needs to slots (Q3), preventing component bloat. Honors Principle 1 by keeping structural changes cross-product.
Full rule: see Component architecture § Waiting Room Protocol.

---

**DL-021** — 2026-04-20 — `stable`
**Separate component sets vs variants: different anatomy → separate component sets; only token/text/state/property differences → variants within one set.**
Rationale: Structure defines what a component *is*. Siblings with different anatomies are not variants of the same thing.
Full rule: see Figma authoring conventions § Component organization → Separate component sets vs variants.

---

**DL-020** — 2026-04-20 — `stable`
**Single component vs component set: any variant property forces a component set. Boolean, text, and instance-swap properties do not require a component set and apply cross-variant when present in one.**
Rationale: Aligns authoring with Figma's own mechanics (variants produce matrices; other property types are free-floating). Avoids spurious component sets.
Full rule: see Figma authoring conventions § Component organization → Single component vs component set.

---

**DL-019** — 2026-04-20 — `stable`
**File structure: components (atoms + composites) live in a single DS file. Templates (full-page compositions) live in a separate template file. No intermediate layer between component and template.**
Rationale: One source of truth for the component library. Templates are separated because their purpose — demonstrating composition — is categorically different from authoring reusable primitives.
Full rule: see Figma authoring conventions § Component organization → File structure.

---

**DL-018** — 2026-04-20 — `deprecated`
**`Wide` and `Narrow` as variant values are deprecated. Migration: `Wide → Size=L`, `Narrow → Size=S`, with `Size=M` left blank.**
Rationale: `Wide/Narrow` was device-agnostic in intent, which aligns with the new `Size` property rather than `Device`. Components retain their structure; only variant names and the property change.
See: Figma authoring conventions § Responsive variant strategy.

---

**DL-017** — 2026-04-20 — `proposed`
**Responsive variant strategy: `Device` (Desktop/Mobile) for device-locked variants; `Size` (L/M/S) for cross-device variants. Never both on one component set.**
Rationale: `Device` and `Size` answer different questions — "what this component is for" vs "what shape it takes." Separating them gives designers (and AI tools) a clear vocabulary and a mechanical test ("The Variant Question") for which to use. Tablet is intentionally absent from `Device` because it is not designed as a distinct breakpoint. Components remain horizontally flexible via Figma's native max-width constraint on the root frame.
Full rule: Figma authoring conventions § Responsive variant strategy.

---

**DL-016** — 2026-04-20 — `stable`
**Figma authoring conventions are documented in their own top-level section (Figma authoring conventions), within this single document. The Decision Log is unified for the whole system.**
Rationale: Different audiences — this document serves designers and AI code tools; the Figma authoring conventions section serves designers authoring components in the source file. Splitting keeps each document dense and focused. A single chronological Decision Log preserves one history of the system.

---

**DL-001** — 2026-04-19 — `stable`
**Document format: Markdown, single file, lives in the repo.**
Rationale: Cursor can reference specific sections via anchors; the document is versionable with the codebase; portable to other AI tools later.

---

**DL-002** — 2026-04-19 — `stable`
**Voice: Rule → Rationale → Example for every decision.**
Rationale: Unambiguous rule for LLMs; explanatory rationale for humans; grounded example for both.

---

**DL-003** — 2026-04-19 — `stable`
**Status tags: `stable`, `in-review`, `proposed`, `pending`, `deprecated`.**
Rationale: Five tags cover the confidence spectrum. A `new` tag was considered and rejected — temporal information is captured by Decision Log dates and optional `⟶ updated` annotations.

---

**DL-005** — 2026-04-19 — `stable`
**Underscore prefix on collection names signals "infrastructure — do not consume directly."**
Rationale: Mechanical, visible signal for designers and AI tools. No need to understand full architecture to know what's safe to use.

---

**DL-008** — 2026-04-19 — `in-review`
**Component tokens exist for `Button` and `Sidebar` only; pattern is not being extended.**
Rationale: Documents the current inconsistency explicitly. Future components use semantic tokens directly.

---

**DL-009** — 2026-04-19 — `stable`
**Component-property-based slotting (Figma's native feature) is the sanctioned slot mechanism for new components.**
Rationale: Replaces the legacy slot component pattern. Aligns with Figma's direction and reduces indirection.

---

**DL-010** — 2026-04-19 — `deprecated`
**Legacy slot component pattern is not used in new components.**
Rationale: Superseded by component-property-based slotting (DL-009). Existing usages remain until refactored.

---

**DL-011** — 2026-04-19 — `stable`
**Detaching component instances to modify them is an anti-pattern.**
Rationale: Breaks the structure/content separation; every detached instance is a silent fork. Sanctioned variation mechanisms (slots, props, variants, tokens) exist for this purpose.

---

**DL-012** — 2026-04-19 — `in-review`
**The `_Role` collection's purpose is under review and may be removed.**
Rationale: Its current role is unclear; a review is planned. See Open Questions.

---

**DL-013** — 2026-04-19 — `pending`
**Dark mode implementation needs refactoring.**
Rationale: Current implementation known to have issues. Scope TBD.

---

**DL-014** — 2026-04-19 — `proposed`
**A "Natural" brand may be added as the default for elements that do not carry brand identity.**
Rationale: Allows elements without brand meaning to use a neutral base, rather than defaulting to an arbitrary brand. Under evaluation.

---

**DL-015** — 2026-04-19 — `in-review`
**Principle: Structure is shared, content is swappable.**
Rationale: Anchors the Common Design System's value proposition across multiple products and brands.

---

## Open Questions

Questions the team has raised but not resolved. Each should eventually produce a Decision Log entry (either resolving it, or formally deferring it).

---

**OQ-001 — What is the `_Role` collection for, and should it stay?**
Current status: the collection exists but its purpose is unclear. A review is planned to determine whether it's genuinely needed or whether it can be removed or merged into another collection.
Owner: TBD. Target resolution: TBD.

---

**OQ-002 — Should a "Natural" brand be added as the default for non-branded elements?**
Some elements in the system don't carry brand identity (e.g., system utilities, neutral surfaces). A "Natural" brand mode would give these elements a sanctioned home. Needs evaluation: does it simplify authoring, or does it add a mode designers forget to switch out of?
Owner: TBD. Target resolution: TBD.

---

**OQ-003 — Dark mode refactor: what's the scope?**
The current dark-mode implementation is known to need work, but the scope isn't defined. Questions to resolve: is it a token-level fix, a mode-architecture fix, or both? Does it interact with the extended-collections architecture (now landed, `DL-039`)?
Owner: TBD. Target resolution: TBD.

---

**OQ-004 — Extended-collections refactor: what's the target architecture?** ✓ **Resolved**
Resolved by `DL-039`: the architecture is `_Primitive-Colors` → `Mode` (default) → per-brand extended collections that override a subset of `Mode`'s tokens. See Tokens § Extended collections.

---

**OQ-005 — Responsive variant strategy: one rule across the library.** ✓ **Resolved**
Resolved by `DL-017` (responsive variant strategy: `Device` vs `Size`) and `DL-018` (`Wide/Narrow` deprecation). See Figma authoring conventions § Responsive variant strategy.

---

**OQ-006 — Figma property and layer naming conventions.** ✓ **Resolved**
Resolved by `DL-023` (property naming) and `DL-024` (layer naming). See Figma authoring conventions § Property naming conventions and § Layer naming conventions.

---

**OQ-007 — Implementation technology.**
Not yet decided. The Code / Implementation Conventions section remains `pending` until chosen. Impacts how AI generation guidelines are framed.
Owner: TBD. Target resolution: TBD.

---

**OQ-008 — Tiered-by-breakpoint typography.** ✓ **Resolved**
Resolved by `DL-040`: typography moves from device-invariant to tiered-by-breakpoint, with the "Option C" mobile scale (one notch down, body tier frozen). Supersedes `DL-031`. See Foundations § Typography → Tiered-by-breakpoint typography. Rollout prerequisites (mobile-mode mechanism; tokenizing ~900 raw nodes) are tracked in the proposal report.

---

**OQ-009 — Icon governance.**
There is no formal process today for adding, reviewing, or retiring icons. Designers add icons informally. Likely to mirror the spirit of the Waiting Room Protocol (`DL-022`) — duplication checks, generic-name preference, KIDO triage — but adapted to the icon library's reality.
Owner: TBD. Target resolution: TBD.

---

**OQ-010 — Illustrations: centrally managed?**
Illustrations are not currently managed in any file, page, or gallery. Whether they should be — and if so, where they should live and what authoring conventions should apply — is undecided. Without a home, illustration usage is invisible to the system and likely diverges across products.
Owner: TBD. Target resolution: TBD.

---

**OQ-011 — Icon accessibility conventions.**
No conventions today for alt text, decorative-vs-meaningful distinction, or ARIA attributes on icons. Likely to be addressed alongside `OQ-007` (implementation technology), since most icon-accessibility decisions are code-level.
Owner: TBD. Target resolution: TBD.

---

**OQ-012 — Variant naming for Simple icons.**
Each Simple icon has outlined and filled variants, but the naming convention for the variant pair is not documented. Candidates include suffixes (`search-outlined` / `search-filled`), prefixes, or a Figma variant property within a single component. Decision pending.
Owner: TBD. Target resolution: TBD.

---

**OQ-013 — Choosing Simple vs Complex icons.**
A `proposed` rule exists in Foundations § Iconography (Simple for UI affordances, Complex for marketing and illustrative use). Whether to adopt this rule, refine it, or take a different approach is undecided. Without a rule, designers pick by feel and same-context usage diverges across products.
Owner: TBD. Target resolution: TBD.

---

## Glossary `pending`

> _Content pending._
>
> Will disambiguate terms used throughout the document where the meaning is system-specific or easily confused: "primary," "emphasis," "subtle," "slot," "mode," "brand," "primitive," "semantic," "component token," "component set," etc.

---

_End of document._
