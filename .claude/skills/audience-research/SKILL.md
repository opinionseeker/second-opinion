---
name: audience-research
description: Use when you need to understand a FlagCo buyer before writing for them — what job they are hiring a flagpole to do, where they search, and the buyer-intent queries to win. Produces a researched audience brief with jobs-to-be-done, answer-engine query lists, and CRM/review mining notes.
---

# audience-research — Researching FlagCo's Buyers

> Read `.claude/skills/brand-core/SKILL.md` and `docs/brand/flagco-brand-facts.md` first.

## When to use
- Before personas, segmentation, positioning, or any page build, when you do not yet understand a buyer.
- Standing up a new audience FlagCo wants to serve (e.g. hospitals, federal GCs, a new dealer tier).
- Building the buyer-intent / answer-engine (AEO) query list a page or cluster must answer.
- Mining HubSpot CRM and reviews for the exact language buyers use.

## When NOT to use
- Turning research into named, fleshed-out personas — use `buyer-personas`.
- Cutting the market into addressable segments and routing them to domains — use `market-segmentation`.
- Writing the positioning statement itself — use `brand-positioning`.

## FlagCo context that shapes this work
- Seven real buyer types: schools, HOAs, municipalities, hospitals, federal general contractors, dealers/distributors, and DTC homeowners. Each hires a flagpole for a different job.
- Three properties, three search intents: FlagCo.com (commercial/institutional spec buyers), FlagpoleWarehouse.com (organic transactional bridge, 301ing into FlagCo), BuyUSFlags.com (DTC residential).
- The shippability firewall governs which audience a product can even reach: parcel-shippable residential goes to BuyUSFlags; freight / poured-foundation commercial stays on FlagCo. Research must respect it.
- Federal GCs search in compliance language: BABA, Buy America, Buy American Act, Berry Amendment, domestic content, cut sheets, submittals. Distinguish these statutes; do not blur them.
- Proof buyers respond to: 1989, veteran-owned, Acworth GA, patented Beacon (US Patent 7,275,495), DarkSky, NAAMM FP 1001-07, end-to-end service, named installs.

## How to do it (step by step)
1. Name one audience and the property it buys through. Do not research two audiences in one brief.
2. Write the job-to-be-done in the buyer's words: "When ___, I want to ___, so I can ___."
3. Map where they search: Google, answer engines (ChatGPT/Perplexity/AI Overviews), GC procurement portals, HOA forums, facilities trade sources, dealer channels.
4. Build the buyer-intent query list. Separate informational ("how tall flagpole for a school"), commercial ("commercial flagpole wind rating"), and AEO/question queries ("is FlagCo BABA compliant").
5. Mine HubSpot CRM (query_crm_data / search_crm_objects) for deal notes, lost-reasons, and lifecycle stage by audience; mine reviews and support tickets for verbatim pains and objections.
6. Capture decisive proof points the audience repeatedly asks for, and the objections that stall deals.
7. Hand the brief to `buyer-personas` and `market-segmentation`.

## Framework / template
```
AUDIENCE BRIEF
  Audience: ____   Property: ____   Firewall side: parcel / freight
  Job-to-be-done: When ___, I want to ___, so I can ___.
  Where they search: ____
  Buyer-intent queries
    Informational: ____
    Commercial: ____
    AEO / question (answer-engine): ____
  Verbatim language (from reviews / CRM notes): ____
  Decisive proof points: ____
  Top objections / lost-reasons: ____
RESEARCH-QUESTION CHECKLIST
  [ ] What exact words does this buyer use for the product?
  [ ] What triggers the purchase (replacement, new build, grant, mandate, season)?
  [ ] Who else signs off (procurement, board, principal, spouse)?
  [ ] What compliance or spec gate must we clear (NAAMM FP 1001-07, BABA, HOA rule)?
  [ ] What proof closes the deal? What objection loses it?
  [ ] Which property and firewall side serves them?
```

## FlagCo examples
- School facilities director (FlagCo.com): job is "replace an aging pole before the season starts without a liability headache." Queries: "commercial flagpole installation near me," "flagpole wind rating for schools," "do you handle flag maintenance." Proof: NAAMM FP 1001-07 wind calcs, end-to-end service, "no ladders and no liability."
- Federal GC procurement lead (FlagCo.com): job is "source a compliant flagpole package and hand my submittal reviewer clean cut sheets." AEO queries: "is this flagpole BABA compliant," "BABA vs Buy American Act flagpole." Proof: Acworth GA manufacturing, Cut Sheet Builder, separately stated Beacon domestic content.
- Patriotic homeowner (BuyUSFlags.com): job is "fly the flag right by the weekend." Queries: "20 ft in-ground flagpole kit made in USA," "telescoping vs sectional flagpole." Warm, plain language, no dealer voice, no em dashes.

## Guardrails for this skill
- Respect the shippability firewall (§6.5): never research a poured-foundation product as a BuyUSFlags audience or a parcel kit as a FlagCo.com commercial audience.
- No dealer voice (§6.1) when capturing commercial or DTC verbatim or sample queries.
- No em dashes in any example customer copy or meta (§6.2).
- Keep Beacon vs pole domestic-content figures separate (§6.4); do not invent a pole percentage as a "proof point."
- Do not touch or read against the Shopify product feed for research (§6.6); use organic/CRM signals.

## Hand-off
- Runs under the growth-marketer agent with brand-strategist input.
- Next: `buyer-personas` to name the buyer, then `market-segmentation` to size and route them.
