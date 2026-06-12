---
name: brand-architecture
description: Use when defining how the FlagCo master brand, its three web properties, product lines, the Beacon sub-brand, and the dealer program relate and nest. Produces a hierarchy map plus rulings on the no-SKU-on-two-domains firewall, the FlagpoleWarehouse 301, and the 20-25ft gray-zone pole split.
---

# brand-architecture — FlagCo Brand Architecture

> Read `.claude/skills/brand-core/SKILL.md` and `docs/brand/flagco-brand-facts.md` first.

## When to use
- Mapping the hierarchy: master brand, properties, product lines, Beacon sub-brand, dealer program.
- Ruling where a product or SKU lives, and which domain owns it.
- Applying the firewall rule (no SKU on two domains) and the FlagpoleWarehouse 301.
- Resolving the 20-25ft gray-zone (residential vs light-commercial) split.

## When NOT to use
- Choosing the actual name for a product or line — use `brand-naming`.
- Writing the audience positioning or benefit story — use `brand-positioning`.
- Vision, mission, values, or investment priorities — use `brand-strategy`.
- Mapping against external competitors — use `competitive-mapping`.

## FlagCo context that shapes this work
- Master brand: FlagCo. Tagline "Raise Your Standards."
- Three properties with distinct jobs: FlagCo.com (commercial/institutional), FlagpoleWarehouse.com (bridge domain, organic capture, 301s into FlagCo), BuyUSFlags.com (DTC Shopify).
- Beacon is the one sub-brand (patented, US Patent 7,275,495), with Beacon+ and the Illuminator Series (pole plus Beacon integrated).
- Product lines by mechanism: External Halyard, Internal Winch, Internal Cam, External Stationary, Illuminator Series, Fiberglass (commercial); telescoping, sectional, in-ground kits 15-25 ft, porch/wall-mount, indoor/presentation (residential, parcel-shippable).
- Dealer program is a separate channel with its own voice; dealer language never appears in customer copy on FlagCo.com or BuyUSFlags.com.
- Firewall: no SKU on more than one domain. FlagpoleWarehouse.com 301s into FlagCo.com.

## How to do it (step by step)
1. Place the item in the hierarchy: master brand to property to line to product to sub-brand.
2. Assign exactly one owning domain based on the buyer and the buying motion (spec/commercial vs parcel-shippable DTC).
3. Apply the firewall: if the product seems to serve two audiences, split it into two distinct listings with different titles and keyword targets, one per domain.
4. For gray-zone 20-25ft poles, apply the split test below to decide residential (BuyUSFlags) vs light-commercial (FlagCo).
5. Confirm any FlagpoleWarehouse equity is routed by 301 into the matching FlagCo page, never duplicated.
6. Note where the dealer program touches the item, and keep that channel walled off from customer voice.

## Framework / template
```
HIERARCHY MAP
  FlagCo (master brand)
   ├─ FlagCo.com (commercial/institutional + federal/BABA)
   │    ├─ Lines: External Halyard | Internal Winch | Internal Cam
   │    │         External Stationary | Illuminator Series | Fiberglass
   │    └─ Sub-brand: Beacon / Beacon+ (lighting)
   ├─ FlagpoleWarehouse.com (bridge — organic capture, 301 → FlagCo)
   ├─ BuyUSFlags.com (DTC Shopify)
   │    └─ Residential: telescoping | sectional | in-ground kits 15-25ft
   │                    porch/wall-mount | indoor/presentation
   └─ Dealer program (separate channel, dealer voice only)

GRAY-ZONE SPLIT TEST (20-25 ft)
  Parcel-shippable kit, homeowner/HOA buyer, self-install  → BuyUSFlags (residential)
  Spec/wind-rated, institutional buyer, freight/install    → FlagCo (light-commercial)
  Serves both? → TWO listings, distinct titles/keywords, one per domain (firewall)

FIREWALL CHECK
  [ ] SKU lives on exactly one domain
  [ ] No duplicate listing across domains
  [ ] FlagpoleWarehouse equity 301s into the FlagCo equivalent
```

## FlagCo examples
- A 20ft in-ground residential kit, parcel-shippable, sold to a homeowner: lives on BuyUSFlags.com only. A 20ft wind-rated External Halyard pole specified by a school: lives on FlagCo.com only. Same height, two listings, no overlap.
- The Illuminator Series nests under FlagCo.com as a line and carries the Beacon sub-brand inside it; it is not duplicated onto BuyUSFlags.com.
- A FlagpoleWarehouse.com category page that ranks for "commercial flagpole" 301s into the matching FlagCo.com category, passing authority forward rather than competing with it.

## Guardrails for this skill
- No SKU on more than one domain (§6.5); split into distinct listings when an item serves two audiences.
- Canonical discipline (§6.7): filter, variation, and tracking URLs canonical back to the clean parent.
- Do not touch the Shopify product feed (§6.6) when ruling on BuyUSFlags listings; architecture decisions are organic/structural, not feed edits.
- Keep dealer voice out of any customer-facing property (§6.1).

## Hand-off
- Runs under the brand-strategist agent, with the brand-guardian enforcing the firewall and 301 rules.
- Next: `brand-naming` to name new entries cleanly, and `brand-positioning` to voice each property's listings.
