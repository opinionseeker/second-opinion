---
name: market-segmentation
description: Use when cutting FlagCo's market into addressable segments and routing each to the right domain, product, and message. Produces a segmentation grid keyed to audience, property, commercial-vs-residential, the shippability firewall, and use case, with segment-to-messaging mapping.
---

# market-segmentation — Segmenting and Routing FlagCo's Market

> Read `.claude/skills/brand-core/SKILL.md` and `docs/brand/flagco-brand-facts.md` first.

## When to use
- Deciding which domain, product line, and message a given buyer or use case belongs to.
- Resolving whether a product is commercial (freight/foundation) or residential (parcel) and where it lists.
- Building a coverage map before a launch, a content cluster, or a paid plan.

## When NOT to use
- Discovering an unknown audience or mining queries — use `audience-research`.
- Writing the named buyer with goals and objections — use `buyer-personas`.
- Where a single product should live and why (architecture rationale) — use `brand-architecture`.

## FlagCo context that shapes this work
- **Three domains:** FlagCo.com (commercial/institutional + federal GC), FlagpoleWarehouse.com (organic bridge, 301ing into FlagCo), BuyUSFlags.com (DTC residential, Shopify).
- **Shippability firewall (the hard divider):** parcel-shippable residential (telescoping, sectional, in-ground 15-25 ft kits, porch/wall mounts) routes to BuyUSFlags; freight / poured-foundation commercial poles route to FlagCo.com. The firewall decides the domain before the message does.
- **Commercial vs residential product split:** commercial = External Halyard, Internal Winch, Internal Cam, External Stationary, Illuminator Series, Fiberglass; residential = the parcel kits above.
- **No SKU on two domains:** if a product could serve two audiences, split into distinct listings with different titles and keyword targets.
- **Use cases differ:** spec/durability/compliance (commercial), BABA/domestic content (federal), margin/turnaround (dealer), easy made-in-USA install (DTC).

## How to do it (step by step)
1. List the candidate segments by audience and use case.
2. For each, apply the shippability firewall first: parcel or freight/foundation? That fixes the domain.
3. Confirm the product line (commercial vs residential) matches the domain; no SKU crosses domains.
4. Assign the use case and the one job-to-be-done that defines the segment.
5. Map each segment to its message pillar and voice (commercial-authoritative, DTC-warm, dealer-only).
6. Flag any product that needs splitting into two listings rather than dual-homing.

## Framework / template
```
SEGMENTATION GRID
| Segment / audience      | Firewall side        | Domain            | Product line        | Use case / JTBD              | Message pillar                  |
|-------------------------|----------------------|-------------------|---------------------|------------------------------|---------------------------------|
| Schools                 | freight + foundation | FlagCo.com        | Commercial poles    | Durable, spec-passing, served| Engineered and maintained for you|
| Hospitals               | freight + foundation | FlagCo.com        | Commercial + Beacon | Quiet, lit, low-maintenance  | Lit at rest, no liability       |
| Municipalities          | freight + foundation | FlagCo.com        | Commercial poles    | Tamper-resistant, compliant  | Built to standards since 1989   |
| Federal GCs             | freight + foundation | FlagCo.com        | Commercial + Beacon | BABA / domestic content      | Made in Acworth, submittal-ready|
| Dealers / distributors  | mixed                | Dealer program    | Full line           | Margin + turnaround          | Offer your customers more       |
| HOAs / homeowners       | parcel               | BuyUSFlags.com    | Residential kits    | Easy made-in-USA install     | Fly it right by the weekend     |
```

## FlagCo examples
- A 25 ft in-ground residential kit ships parcel, so it lists on BuyUSFlags.com with consumer-warm copy; the visually similar commercial External Halyard pole ships freight with a poured foundation and lists on FlagCo.com. Same shape, two domains, two listings, no shared SKU.
- A hospital that wants a quiet, lit pole maps to FlagCo.com commercial + Beacon, message pillar "lit at rest with Beacon+, no ladders and no liability." DarkSky-approved external/cam configs apply.
- A dealer segment maps to the dealer program with the only sanctioned "offer your customers" voice; the same Illuminator Series pole sold to a school on FlagCo.com must drop that voice entirely.
- FlagpoleWarehouse.com organic traffic is a transitional segment: route its commercial demand to FlagCo.com via 301s and its query equity into the matching commercial cluster, never into a new dual-homed listing.

## Gray-zone routing rule
- When a buyer or product seems to fit two segments, the firewall breaks the tie first: ask "parcel or freight/poured foundation?" The answer fixes the domain, then the product line and message follow.
- When the same shape exists in both worlds (a 25 ft residential kit and a 25 ft commercial External Halyard pole), create two listings with distinct titles and keyword targets, never one shared SKU.
- Federal demand is a use-case overlay on the commercial segment, not a separate domain: it lives on FlagCo.com with BABA framing and submittal-ready proof.
- Beacon-lit configurations are a product overlay on commercial segments, not a segment of their own: keep Beacon and pole domestic-content figures labeled separately wherever they appear.

## Guardrails for this skill
- No SKU on more than one domain (§6.5): split, never dual-home. This is the segmentation discipline that bites hardest.
- The shippability firewall is non-negotiable; parcel never lists as commercial freight and vice versa.
- Dealer voice (§6.1) only in the dealer segment; never in commercial or DTC message pillars.
- No em dashes in any example customer copy or meta (§6.2).
- Do not alter the Shopify product feed when re-routing residential SKUs (§6.6); segmentation is an organic/architecture decision.
- No "only/sole" shaft-extrusion claims (§6.3) anywhere a segment's message pillar touches manufacturing.

## Hand-off
- Runs under the brand-strategist agent with growth-marketer routing input.
- Next: `brand-positioning` per segment, then `brand-launch` to take a routed segment to market.
