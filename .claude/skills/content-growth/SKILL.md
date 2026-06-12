---
name: content-growth
description: Use when planning FlagCo's content, SEO, and answer-engine growth strategy. Produces the buyer-query diagnosis (pages organized by taxonomy not buyer questions), content pillars, and the self-serve-tool internal-link cluster. Orchestrates only; deep page builds hand off to seo-content.
---

# content-growth — FlagCo Content & SEO/AEO Growth Engine

> Read `.claude/skills/brand-core/SKILL.md` and `docs/brand/flagco-brand-facts.md` first.

## When to use
- Setting content and SEO/AEO strategy: pillars, query mapping, internal-link clusters.
- Diagnosing why FlagCo pages underperform in search and answer engines.
- Prioritizing which buyer questions deserve a page and which tool anchors the cluster.

## When NOT to use
- Writing or building the deep page itself: hand off to the `seo-content` skill and `docs/aeo/MASTER-BRIEF.md` when present. This skill orchestrates, it does not duplicate them.
- Paid Search/PMax/Shopping: use `paid-ads`.
- Email, lifecycle, organic social distribution: use `owned-channels`.

## FlagCo context that shapes this work
- Core diagnosis: FlagCo pages are organized by product taxonomy (External Halyard, Internal Cam) not by buyer queries ("what wind rating do I need," "is this Buy America compliant"). Answer engines reward the question framing, so the gap is structural.
- AEO threats: Federal Flags wins on page depth; Concord claims "only" vertically integrated on shaft extrusion (a claim FlagCo must never echo).
- Self-serve tools are the internal-link spine and proof of capability: Wind Speed Tool, Cut Sheet Builder, Spec Builder, Beacon Selector.
- FlagpoleWarehouse.com is a bridge that 301s into FlagCo; consolidate its organic equity inward, do not build new clusters there.

## How to do it (step by step)
1. Inventory existing pages and tag taxonomy pages vs buyer-query pages.
2. Build the buyer-query map: the real questions each audience asks before buying.
3. Assign each high-value query to a pillar and a target page (new or existing).
4. Design the internal-link cluster around the relevant self-serve tool.
5. Write the brief, then hand the deep build to `seo-content` / `docs/aeo/MASTER-BRIEF.md`.
6. Send every finished page through `brand-compliance`; sweep live pages with `brand-audit`.

## Framework / template
Content pillars:
```
1 Spec & engineering — wind ratings (NAAMM FP 1001-07), pole types, tamper resistance
2 Federal / BABA — Buy America vs Buy American Act vs Berry Amendment, domestic-content clarity
3 Beacon lighting — DarkSky, patent 7,275,495, solar, "lit at rest" with Beacon+
4 Service & ownership — maintenance agreements, "no ladders, no liability"
5 DTC made-in-USA — kit selection, install, residential heights (BuyUSFlags)
```
Internal-link cluster pattern:
```
Buyer-query page  ->  anchor tool  ->  supporting pages
"What wind rating do I need?"  ->  Wind Speed Tool  ->  pole-type pages, NAAMM explainer
"Is this Buy America compliant?"  ->  Cut Sheet Builder  ->  BABA pillar, domestic-content page
"Which pole spec fits my site?"  ->  Spec Builder  ->  commercial pole pages
"Which Beacon fits my pole?"  ->  Beacon Selector  ->  Illuminator, DarkSky page
```

## FlagCo examples
- Replace a thin "Internal Cam Flagpoles" taxonomy page with a buyer-query page, "How do I pick a tamper-resistant flagpole for a school?", linking the Spec Builder and the cam pole page.
- Build a BABA pillar that distinguishes BABA vs Buy American Act vs Berry Amendment, anchored to the Cut Sheet Builder, with Beacon and pole domestic-content figures labeled separately.
- A "Which Beacon fits my pole?" page routes through the Beacon Selector to the Illuminator and DarkSky pages, citing patent 7,275,495.

## Guardrails for this skill
- Never echo Concord's "only/sole" shaft-extrusion framing; FlagCo does not extrude its own shafts.
- No em dashes and no dealer voice in any customer-facing page or meta.
- Keep Beacon vs pole domestic-content figures separate and labeled; never publish an unconfirmed pole percentage.
- One SKU, one domain; split dual-audience products into distinct listings. Never touch the Shopify feed.
- Canonical filter/variation/tracking URLs back to the clean parent.

## Hand-off
- Orchestrated by `growth-marketer`. Deep page builds go to the `seo-content` skill and `docs/aeo/MASTER-BRIEF.md` when present. Distribution via `owned-channels` and `paid-ads`. Every page clears `brand-compliance`.
