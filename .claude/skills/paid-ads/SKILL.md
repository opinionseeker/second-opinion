---
name: paid-ads
description: Use when planning or writing FlagCo paid media across Google Search/PMax, Meta, and LinkedIn. Produces account structure by property and audience, on-voice ad copy with no em dashes, and the hard rule that Shopping runs off the untouchable Shopify feed.
---

# paid-ads — FlagCo Paid Media

> Read `.claude/skills/brand-core/SKILL.md` and `docs/brand/flagco-brand-facts.md` first.

## When to use
- Standing up or restructuring Google Search, Performance Max, Meta, or LinkedIn accounts for FlagCo.
- Writing ad copy (headlines, descriptions, primary text) for any property or audience.
- Deciding channel and audience splits for a campaign brief handed over from `campaign-planning`.

## When NOT to use
- Email, organic social, or website lifecycle: use `owned-channels`.
- SEO/AEO page builds or content clusters: use `content-growth`.
- Dealer recruitment or co-branded dealer ads: use `partner-dealer-marketing`.

## FlagCo context that shapes this work
- Google Shopping runs off the Shopify product feed (title/price/image/GTIN). That feed is untouchable. Paid never edits it; PMax and Shopping consume it as-is.
- Three properties, three jobs: FlagCo.com (commercial/institutional + federal GC), BuyUSFlags.com (DTC homeowners, Shopify), FlagpoleWarehouse.com (bridge, 301s into FlagCo, so do not build a paid destination there).
- Channel fit: Google Search/PMax across both selling properties; Meta for DTC on BuyUSFlags; LinkedIn for commercial buyers and federal GCs.
- Proof to feature is finite and cited: US Patent 7,275,495, DarkSky, NAAMM FP 1001-07, Acworth GA manufacturing, 1989, veteran-owned, and the named installs.

## How to do it (step by step)
1. Take the brief: objective, audience, property, offer, KPI.
2. Choose channels by audience (commercial/GC lean Search + LinkedIn; DTC leans Meta + PMax).
3. Build account structure by property then audience then offer (see template).
4. Write copy in the property's voice; commercial and DTC copy carry zero dealer voice and zero em dashes.
5. For Shopping/PMax, confirm the feed is the source and that nothing in the campaign asks to change it.
6. Route every ad through `brand-compliance` before launch.

## Framework / template
Account structure:
```
Account: FlagCo.com (commercial)
  Campaign: Search — Commercial flagpoles
    Ad group: Internal Cam | External Halyard | Illuminator (Beacon)
  Campaign: Search — Federal / BABA
    Ad group: Buy America cut sheets | domestic-content questions
  Campaign: PMax — commercial (feed + assets, feed read-only)
  Channel: LinkedIn — GCs, facilities, procurement

Account: BuyUSFlags.com (DTC, Shopify)
  Campaign: PMax / Shopping (Shopify feed = source, do not edit)
  Campaign: Search — residential kits / telescoping / in-ground
  Channel: Meta — homeowners, HOA members
```
Ad-copy pattern: hook the buyer's job, name one cited proof, one clear action. No em dashes.
```
H: Wind-rated commercial flagpoles
H: Engineered in Acworth, GA since 1989
D: Internal cam poles rated to NAAMM FP 1001-07. Request a cut sheet.
```

## FlagCo examples
- LinkedIn, federal GC, FlagCo.com: "Buy America flagpoles with clear domestic-content cut sheets. Manufactured in Acworth, GA. Talk to our spec team." On-voice, no em dash, no dealer voice.
- Meta, DTC, BuyUSFlags.com: "A made-in-USA flagpole kit you can raise this weekend. Built to fly proud for decades." Warm, no dealer voice.
- PMax, Beacon Illuminator, FlagCo.com: assets feature DarkSky and patent 7,275,495; Shopping side consumes the Shopify feed unchanged.

## Guardrails for this skill
- Never edit the Shopify product feed to improve Shopping/PMax; feed changes go to the channel owner, not paid copy.
- No dealer voice ("offer your customers") in any FlagCo.com or BuyUSFlags.com ad or its meta.
- No em dashes in headlines, descriptions, or primary text.
- Do not run one SKU through two property accounts; one SKU, one domain.
- Beacon domestic-content figures stay labeled as Beacon; never attach a pole percentage that is not confirmed.

## Hand-off
- Run by `growth-marketer`, briefed by `campaign-planning`. Copy can be drafted with `tagline-and-copy`. Every ad clears `brand-compliance` before it goes live; live ads are swept by `brand-audit`.
