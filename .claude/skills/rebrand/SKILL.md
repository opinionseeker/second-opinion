---
name: rebrand
description: Use when migrating, consolidating, or retiring a FlagCo property, template, or voice (e.g. 301ing FlagpoleWarehouse.com into FlagCo.com, retiring dealer-voiced templates, unifying property voice). Produces a phased rollout with a redirect/canonical plan and a risk checklist.
---

# rebrand — Migrating and Consolidating FlagCo Properties

> Read `.claude/skills/brand-core/SKILL.md` and `docs/brand/flagco-brand-facts.md` first.

## When to use
- Migrating FlagpoleWarehouse.com into FlagCo.com via 301 redirects without losing organic equity.
- Retiring legacy dealer-voiced templates from FlagCo.com or BuyUSFlags.com customer surfaces.
- Unifying property voice so each domain sounds like its audience (commercial-authoritative vs DTC-warm).
- Consolidating overlapping or duplicate listings into one canonical home per SKU.

## When NOT to use
- Bringing a brand-new offer to market — use `brand-launch`.
- A multi-quarter shift in what the brand stands for or its service identity — use `brand-transformation`.
- Deciding where a product belongs in the first place — use `market-segmentation` / `brand-architecture`.

## FlagCo context that shapes this work
- FlagpoleWarehouse.com is the bridge domain: it carries organic transactional traffic and is slated to 301 into FlagCo.com. Preserve its rankings on the way over; do not drop equity.
- Three voices must stay clean post-migration: FlagCo.com commercial-authoritative and buyer-voiced (never dealer), BuyUSFlags.com DTC-warm, and dealer material as the only home for "offer your customers" language.
- The shippability firewall survives any migration: parcel residential stays on BuyUSFlags, freight/poured-foundation commercial stays on FlagCo. A migration must not dual-home a SKU across domains.
- Canonical discipline: filter, variation, and tracking URLs canonical back to the clean parent URL. Beacon and pole domestic-content figures stay separate and labeled wherever content moves.

## How to do it (step by step)
1. Inventory every URL, template, and listing in scope; tag each by domain, audience, voice, and firewall side.
2. Map old to new 1:1. Every retiring URL gets a 301 to its closest equivalent, never a blanket redirect to home.
3. Flag dealer-voiced templates on customer surfaces for rewrite into the destination property's voice.
4. Set canonicals on the destination; point variation/filter/tracking URLs back to the clean parent.
5. Phase the rollout: redirect a low-risk cluster first, verify, then the high-traffic clusters.
6. Monitor rankings, crawl errors, and redirect chains; fix loops and orphaned pages fast.
7. Decommission the source only after the destination holds equity and customer voice is clean.

## Framework / template
```
MIGRATION / CONSOLIDATION PLAN
  Source: ____   Destination: ____   Firewall integrity check: pass / fail
  URL MAP
    | old URL | new URL | 301 | canonical | voice rewrite needed | firewall side |
  RISK CHECKLIST
    [ ] No 301 to home; every URL maps to closest equivalent
    [ ] No redirect chains or loops
    [ ] Canonicals point variation/filter/tracking to clean parent
    [ ] No SKU dual-homed across domains post-migration
    [ ] Dealer voice removed from all customer copy and meta
    [ ] No em dashes introduced in migrated copy or meta
    [ ] Beacon vs pole domestic-content figures stay separate and labeled
    [ ] Shopify product feed untouched
  PHASING: cluster 1 (low risk) -> verify -> cluster 2 -> ... -> decommission source
```

## FlagCo examples
- FlagpoleWarehouse.com External Halyard pages 301 into the matching FlagCo.com commercial pages. Each old URL maps to its closest equivalent, dealer-toned lines are rewritten to buyer-voiced commercial copy, and canonicals are set. Redirect chains are checked before the source is retired.
- A legacy template that says "offer your customers" on a BuyUSFlags.com product page is retired and rewritten in DTC-warm, made-in-USA voice with no dealer language and no em dashes.
- A residential kit that briefly appeared on both BuyUSFlags.com and a FlagpoleWarehouse.com page is consolidated to a single canonical home on BuyUSFlags, with the freight commercial equivalent kept separate on FlagCo.com.

## Phased rollout pattern
- Phase 0: full inventory and old-to-new URL map; nothing redirects until the map is complete and reviewed.
- Phase 1: migrate a low-traffic, low-risk cluster; verify 301s resolve clean, canonicals hold, and rankings stay.
- Phase 2: migrate high-traffic commercial clusters in batches, watching crawl errors and redirect chains.
- Phase 3: rewrite any dealer-voiced templates into the destination property's voice before they go live.
- Phase 4: decommission the source domain or template only after the destination demonstrably holds the equity.

## Guardrails for this skill
- Redirect discipline: 301 to closest equivalent, never blanket-to-home; no chains or loops (§6.7).
- Canonical discipline: variation/filter/tracking URLs canonical to the clean parent (§6.7).
- No SKU on two domains after consolidation (§6.5).
- Strip all dealer voice from migrated customer copy and meta (§6.1); no em dashes (§6.2).
- Keep Beacon vs pole domestic-content figures separate when content moves (§6.4).
- Do not alter the Shopify product feed during migration (§6.6).

## Hand-off
- Runs under the growth-marketer agent with brand-guardian gating voice and compliance; brand-copywriter rewrites templates.
- Inputs from `brand-architecture`. Next: `brand-audit` to verify the consolidated estate, then `brand-launch` for any net-new pages.
