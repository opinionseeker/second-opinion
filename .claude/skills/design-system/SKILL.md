---
name: design-system
description: Use when building reusable FlagCo design tokens, the type scale, the cut-sheet/PDF branding spec, accessible contrast pairings, or button/table/card patterns. Produces the concrete token list and component specs in the Navy/Brick Red/Gold system.
---

# design-system — FlagCo Tokens & Components

> Read `.claude/skills/brand-core/SKILL.md` and `docs/brand/flagco-brand-facts.md` first.

## When to use
- Defining or applying color tokens, the type scale, spacing, or component patterns (buttons, tables, cards).
- Building a cut sheet or PDF that must follow the FlagCo branding spec.
- Checking accessible contrast pairings against the palette.
- Standardizing repeatable UI/print elements across FlagCo properties.

## When NOT to use
- Overall personality or visual-plus-verbal identity: use `brand-identity`.
- Imagery direction, photography, or property look: use `visual-identity`.
- Logo clear space, minimum size, lockups, or co-brand logo rules: use `logo-system`.

## FlagCo context that shapes this work
- Palette tokens: **Navy `#101A43`** (primary), **Brick Red `#9A3022`** (accent), **Gold `#F0A21F`** (highlight).
- Cut-sheet/PDF branding spec is fixed: **Navy header bar**, **Brick Red accent stripe**, footer **"FlagCo | flagco.com"**, and every SKU prefixed **"FlagCo - "**.
- Self-serve tools (Cut Sheet Builder, Spec Builder, Wind Speed Tool, Beacon Selector) consume these components, so tokens must be stable and named.
- The identity is precise and engineered, so the type scale and spacing should be tight, legible, and consistent.
- Accessibility matters because spec buyers read detailed tables; contrast must hold for small type.

## How to do it (step by step)
1. Use named tokens, never raw hex inline, so the palette stays consistent across web and PDF.
2. Apply the type scale by role (display, H1–H3, body, caption, SKU/mono).
3. For any cut sheet or PDF, apply the branding spec exactly: Navy header bar, Brick Red accent stripe, "FlagCo | flagco.com" footer, "FlagCo - " SKU prefix.
4. Choose component variants from the patterns below; do not invent one-off styles.
5. Verify every text/background pairing against the contrast table before shipping.
6. Keep SKUs on a single domain; never duplicate a SKU across FlagCo.com and BuyUSFlags.com.

## Framework / template
**Color tokens**

| Token | Hex | Use |
|---|---|---|
| `--color-navy` | `#101A43` | Primary, header bars, body text on light |
| `--color-brick` | `#9A3022` | Accent stripe, emphasis, destructive |
| `--color-gold` | `#F0A21F` | Highlight, underline, primary CTA |
| `--color-paper` | `#FFFFFF` | Page background |

**Type scale**

| Role | Size / weight |
|---|---|
| Display | 40 px / 700 |
| H1 | 32 px / 700 |
| H2 | 24 px / 600 |
| H3 | 18 px / 600 |
| Body | 16 px / 400 |
| Caption | 13 px / 400 |
| SKU / mono | 13 px / 500, "FlagCo - " prefix |

**Cut-sheet / PDF spec**
- [ ] Navy `#101A43` header bar with logo
- [ ] Brick Red `#9A3022` accent stripe under the header
- [ ] Footer text "FlagCo | flagco.com"
- [ ] Every SKU prefixed "FlagCo - "
- [ ] Body specs in a left-aligned table

**Accessible contrast pairings (WCAG AA)**

| Foreground | Background | Pass |
|---|---|---|
| Navy `#101A43` | White | AA / AAA, body and headings |
| White | Navy `#101A43` | AA / AAA, reversed |
| White | Brick Red `#9A3022` | AA, use for emphasis/buttons |
| Navy `#101A43` | Gold `#F0A21F` | AA, use Navy text on Gold, not white |

**Component patterns**
- Button (primary): Gold `#F0A21F` fill, Navy `#101A43` label, square-ish radius.
- Button (secondary): Navy fill, white label.
- Table: Navy header row, white body, Brick Red 2 px rule under the header.
- Card: white surface, Navy title, Gold 3 px top accent, caption-size metadata.

## FlagCo examples
- Beacon cut sheet from the Cut Sheet Builder: Navy header bar with reversed logo, Brick Red accent stripe, spec table listing "FlagCo - BCN-EXT-3000K", footer "FlagCo | flagco.com".
- FlagCo.com Spec Builder result card: white card, Gold top accent, Navy H3 "Internal Cam, 25 ft", body specs, primary Gold button "Build cut sheet" with Navy label.
- BuyUSFlags.com product table: Navy header row "20 ft In-Ground Kit", Brick Red rule, body rows with SKU "FlagCo - RES-IG-20", AA contrast throughout.

## Guardrails for this skill
- Use exact hex tokens; never recolor or approximate the palette.
- No em dashes in any label, table cell, button, or footer that customers see.
- No SKU on more than one domain; split listings if a product serves two audiences.
- Do not alter the Shopify product feed (title/price/image/GTIN); this spec governs cut sheets and on-site components, not the Google Shopping feed.

## Hand-off
- Run by the **brand-designer**, enforced by the **brand-guardian**.
- Upstream: `visual-identity` and `logo-system`. These tokens feed the Cut Sheet Builder and Spec Builder, and `brand-guidelines` documents them.
