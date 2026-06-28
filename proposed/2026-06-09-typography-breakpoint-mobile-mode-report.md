# Tiered-by-Breakpoint Typography — Mobile Mode Proposal & Findings

**Date:** 2026-06-09 · **Decided:** 2026-06-24
**Status:** ✓ **Decided — adopted.** Typography moves to tiered-by-breakpoint with the **Option C** mobile scale. Recorded as `DL-040` in `Design.md` (supersedes `DL-031`; resolves `OQ-008`). This document is retained as the supporting analysis and findings.
**Related:** `Design.md` § Typography → Tiered-by-breakpoint typography + Mobile scale — Option C (`DL-040`, `OQ-008`).
**Demo:** Figma → Templates file → "🟢 Common Page Template" page → section **"📱 Mobile Typography Proposal — Demo (A vs B)"**, plus the "📱 Option C — Template Showcase" page (Current vs Option C on three real mobile templates).

> **Note on this document's framing.** It was written to *pose* the decision (Option A vs B, "is it worth it?"). The decision has since been made: adopt tiered-by-breakpoint with **Option C** (added below). The A/B analysis and the "Phase 2 / higher-leverage fixes first" caveats below are kept as the reasoning of record — the prerequisites they name (tokenize ~900 raw nodes; normalize variant vocabulary) are now the **rollout dependencies** for the adopted decision, not arguments against it.

---

## TL;DR

- **What:** Add a **Mobile mode** to the typography `Size` tokens so a single semantic token (e.g. `heroXl`) resolves to a smaller value on mobile — instead of designers manually picking a different token per breakpoint (which is what happens today, inconsistently).
- **The real split is small.** Measured against actual usage, only **the hero tier + `headingXl`** genuinely shrink on mobile. Everything `headingLg` and below mostly stays the **same size** as desktop today.
- **Two options to choose from:**
  - **Option A (Conservative, recommended):** only 4 tokens shrink; everything `headingLg`↓ is frozen. Matches how the DS already behaves.
  - **Option B (Fuller shrink):** also steps down mid headings + `bodyLg` + the stat numbers. More "responsive feel," but changes far more mobile screens.
- **⚠️ Key impact:** This is a **mode applied system-wide**. Many components today have **no dedicated mobile version** — they're authored once and are device-invariant. Once typography is mode-driven, those components will **automatically render smaller text in the mobile mode**, even though nobody designed a mobile version for them. That is a global, partly-untested UI change on mobile.
- **Is it worth it for AI?** Honestly — **it's a nice-to-have, not the high-leverage fix.** AI can already read the current system. The bigger AI-readability wins are (1) tokenizing ~900 untokenized text nodes and (2) normalizing the Device/Size variant vocabulary. Recommend treating this typography change as **Phase 2 polish**.

---

## The decision being asked

1. Do we adopt tiered-by-breakpoint typography (a Mobile mode) at all, or keep device-invariant typography?
2. If yes — **Option A or Option B** for the mobile scale?
3. Do we accept the global mobile UI change on components that have no explicit mobile version?

---

## Proposed mobile scale — Option A vs Option B

All mobile values use **existing token values only** (no new numbers introduced into the scale).

| Token | Desktop | **Option A** | **Option B** | Notes |
|---|---|---|---|---|
| `heroXl` | 64 | **40** | **40** | Main hero headline |
| `heroLg` | 48 | **40** | **36** | ⚠️ barely used (3×) |
| `heroMd` | 40 | **40** (freeze) | **32** | Stat numbers ("300k") — display role |
| `heroSm` | 36 | **28** | **28** | Section headlines |
| `headingXl` | 32 | **24** | **24** | Section titles — strongest evidence (×7) |
| `headingLg` | 28 | **28** (freeze) | **24** | |
| `headingMd` | 24 | **24** (freeze) | **20** | |
| `headingSm` | 20 | **20** (freeze) | **18** | Card titles |
| `bodyLg` | 18 | **18** (freeze) | **16** | |
| `bodyMd` | 16 | **16** | **16** | Base reading size |
| `bodySm` | 14 | **14** | **14** | |
| `label` | 12 | **12** | **12** | |
| `caption` | 10 | **10** | **10** | |
| `captionSm` | 8 | **8** | **8** | 🔴 effectively dead (1× in DS) |

**Option A changes 4 tokens. Option B changes 9 tokens.**

---

## A vs B — where you'd actually see the difference

| Element | Option A | Option B | Visible difference |
|---|---|---|---|
| Hero headline (`heroXl`) | 40 | 40 | none |
| Section headline (`heroSm`) | 28 | 28 | none |
| Section title (`headingXl`) | 24 | 24 | none |
| Subhead (`headingMd`) | 24 (same) | 20 | B is ~17% smaller |
| Card title (`headingSm`) | 20 (same) | 18 | B is 2px smaller |
| Body copy (`bodyLg`) | 18 (same) | 16 | **B shrinks body paragraphs; A leaves them** |
| Stat number (`heroMd`) | 40 (same) | 32 | **A keeps stats punchy; B shrinks them** |

**In short:** Option A only touches large display/heading sizes. Option B additionally compresses the reading-level text (body + mid headings) and the big stat numbers. The biggest day-to-day difference users would notice is **body-copy size** and **stat-number size**.

---

## Option C — "one notch down" (added 2026-06-24)

A third option proposed after the A/B review. The rule is mechanical: **each token resolves to the next-smaller token's desktop value**, tapering to frozen across the whole body tier. No judgment calls, no new numbers.

| Token | Desktop | **Option C** | Notes |
|---|---|---|---|
| `heroXl` | 64 | **48** | = desktop `heroLg` |
| `heroLg` | 48 | **40** | = desktop `heroMd` |
| `heroMd` | 40 | **36** | = desktop `heroSm` |
| `heroSm` | 36 | **32** | |
| `headingXl` | 32 | **28** | = desktop `headingLg` |
| `headingLg` | 28 | **24** | = desktop `headingMd` |
| `headingMd` | 24 | **20** | = desktop `headingSm` |
| `headingSm` | 20 | **18** | = desktop `bodyLg` |
| `bodyLg` | 18 | **18** (freeze) | body tier frozen — user decision 2026-06-24 |
| `bodyMd` | 16 | **16** | |
| `bodySm` | 14 | **14** | |
| `label` | 12 | **12** | |
| `caption` | 10 | **10** | |
| `captionSm` | 8 | **8** | |

**Option C changes 8 tokens; the entire body tier (18↓) freezes.** It is gentler at the top than B (`heroXl` 48 vs 40) but converges with B from `headingLg` down. Because the map is monotonic, the only place a shrinking token lands on a frozen one is `headingSm` (20→18) meeting `bodyLg` (18). That single convergence is the basis of the collision check below.

---

## Collision scan — does `headingSm`/`bodyLg` converging at 18 break anything? (2026-06-24)

**Concern:** under Option C a card title (`headingSm` 20→18) and large body text (`bodyLg` 18, frozen) both resolve to 18 on mobile, so a title and its body could become the same size, separated only by weight.

**Method:** scanned all 13 component/feature pages in the Common Design System — Buttons, Form, Data Display, Navigation, Feedback, Media (❖ Components); Structure and layout, Content Display, Products & Promotions, Reviews and Score, Data Display and Comparisons (🧩 Features); Table, Side-by-Side (🪞 WYSIWYG). Excluded 🚧 Component WIP. For every size-20 text node, found the tightest frame that also contains a size-18 node, then verified whether the two co-occur **inside a single variant/instance** (a real collision) versus across **different variants** (just compact-vs-full sizing).

**Result — no customer-facing collision exists:**

| Apparent hit | What it actually is | Real collision? |
|---|---|---|
| `checklist-design-QA` (Buttons) | Internal DS QA checklist | Yes — internal-only tooling |
| "Storybook" frames (Data Display, Navigation, Brand Strip, Team, Mini-Chart, Score Breakdown) | Documentation wrappers — "Storybook" is a 20px section label; 18px body sits elsewhere in the same large frame | No |
| `.text`, `.Product Intro`, `original pI`, `.step-item`, `3_Step_Header`, `Common-header` (component sets) | 20 and 18 live in **different variants** — verified **0 variants contain both** | No |
| `Frame 1309` (Reviews) | Both texts are **already 18** today — Option C changes nothing | No |
| `🚧WIP-Mini-Chart-Desktop` | Distant "Legal" label + body stat, in a **WIP-flagged** component | No (and WIP) |

Across ~470 size-20 and ~600 size-18 text nodes, the only adjacent title-over-body at 20/18 in a single rendered instance is the **internal QA checklist**. Nothing a customer sees.

**Bonus finding:** several components (`.text`, `.Product Intro`, `.step-item`…) already render the same text at 20 in one variant and 18 in a compact variant — they are *already* doing manual breakpoint sizing by hand. Option C would formalize what they do ad-hoc.

**Verdict:** the 18-collision is **closed as a non-issue.** It does not occur in the product library, and the broader pattern argues *for* a breakpoint mode.

---

## ⚠️ Impact on components with no mobile version

This is the most important consequence to weigh.

A large share of DS components are authored **once** and are **device-invariant** — they have no separate mobile variant or mobile component set. Today that's fine because typography is also device-invariant: the text is the same size everywhere.

The moment typography becomes **mode-driven**, the mobile mode applies to **every component that consumes a typography token**, including the ones nobody ever designed a mobile version for. Their text will **shrink in the mobile mode automatically**.

- **Upside:** instant, consistent mobile typography coverage across the whole library — no per-component mobile authoring needed.
- **Risk:** components that were never visually checked at mobile sizes will change appearance, and some may break (truncation, wrapping, layout shifts) in ways no one reviewed. This is a **broad, partly-untested visual change**, and it lands harder with **Option B** (more tokens shrink) than **Option A**.

---

## Evidence behind the recommendation

Measured from the real files (Templates + Common Design System), not assumptions:

1. **The manual conversion is already drifting.** In the templates, the *same* desktop token converts to *different* mobile tokens depending on context — e.g. `heroSm` (36px) becomes `headingMd` (24), `headingLg` (28), **and** a hardcoded 26px in different places. A mode would enforce one consistent answer. *(This consistency gain is the strongest argument FOR the change.)*
2. **The split is small and top-heavy.** Across 24 Device-variant component sets + 10 desktop/mobile split pairs in the DS, body/label/most headings **freeze** between desktop and mobile. Only `headingXl` (→`headingMd`, ×7) and the hero tier reliably shrink.
3. **~900 untokenized text nodes** exist in the DS components (raw px, no token bound). These will **not** respond to a mobile mode until tokenized — a prerequisite, not a detail.
4. **Variant vocabulary is inconsistent:** `device` vs `Device`, a `dekstop` typo, `Tablet` present despite `DL-017` forbidding it, deprecated `Narrow/Wide` still live, and `Size` spelled five ways (`L/M/S`, `Small/Large`, `s/m`…).

---

## Strategic note — how much does this help AI?

The original motivation is making the DS easier for AI to read and build from. Candidly:

- **Typography mode is a modest AI benefit.** AI already reads the *concrete* bound token on each variant (it sees `headingMd` on a mobile variant today). A breakpoint-resolving token is cleaner for code generation (one semantic name → a `clamp()`/media query) but the AI is **not blocked** by the current device-invariant model.
- **The higher-leverage AI-readability fixes are elsewhere:**
  1. **Tokenize the ~900 raw text nodes** — AI cannot map untokenized text to a design token at all.
  2. **Normalize the Device/Size variant vocabulary** (fix `dekstop`, casing, `Tablet`, `Narrow/Wide`, unify `Size` values).
  3. Reduce the two-pattern split (separate sets vs Device variant) where feasible.
- **Verdict:** Not overkill, but **mis-prioritized if done first.** Recommend sequencing the variant-vocabulary cleanup and raw-node tokenization ahead of this, and treating tiered-by-breakpoint typography as **Phase 2 polish** that mainly buys *authoring consistency* (killing the drift in #1 above).

---

## Risks & dependencies

- **`DL-007` extended-collections refactor** — a typography mode may be cleaner to land as part of, or after, this refactor. Confirm sequencing.
- **Prerequisite:** ~900 raw text nodes must be tokenized or they won't respond to the mode.
- **Mode binding signal** — the mobile mode needs a clean breakpoint/device signal; current variant vocabulary is inconsistent and would need normalizing first.
- **Broad visual change** on components with no mobile version (see Impact section).

---

## Recommended path

1. **Decision now:** adopt or defer; if adopt, pick **Option A** (recommended) or **Option B**.
2. **Phase 1 (higher AI leverage):** normalize Device/Size variant vocabulary; tokenize the ~900 raw text nodes.
3. **Phase 2 (this proposal):** add the Mobile mode using the chosen scale; validate against components that lack a mobile version before publishing.
4. Log the outcome in `DESIGN-DECISIONS.md` § Decision Log and resolve `OQ-008`.

---

*Prepared for KIDO team-lead review. Demo lives in the Templates file on the "🟢 Common Page Template" page. No production tokens or components were modified — the demo is a standalone, labeled specimen.*
