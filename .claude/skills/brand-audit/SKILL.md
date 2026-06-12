---
name: brand-audit
description: Use when reviewing existing FlagCo pages, assets, listings, or properties for brand and guardrail compliance. Produces a scored audit with severity-ranked findings and fix recommendations across FlagCo.com, FlagpoleWarehouse.com, and BuyUSFlags.com.
---

# brand-audit — Score existing FlagCo assets against the standard

> Read `.claude/skills/brand-core/SKILL.md` and `docs/brand/flagco-brand-facts.md` first.

## When to use
- A page, PDP, cut sheet, email, or ad already exists and you need to know how on-brand and compliant it is.
- Quarterly sweeps across the three properties for voice drift, dealer-voice leakage, and claim accuracy.
- Pre-migration checks (e.g. before FlagpoleWarehouse.com 301s into FlagCo.com) for canonical and duplicate-SKU risk.
- Competitive-response reviews after Concord or Federal Flags claims shift.

## When NOT to use
- A net-new asset that has not shipped yet. Use `brand-compliance` as the pre-publish gate instead.
- Writing or rewriting the offending copy. Hand to `brand-voice` / `tagline-and-copy` after the audit flags it.
- Building the standard itself. Use `brand-guidelines`.

## FlagCo context that shapes this work
- Three properties, three voices: FlagCo.com (authoritative, spec-literate, buyer-voiced), BuyUSFlags.com (warm DTC, made-in-USA pride), dealer-facing (the only place dealer voice is allowed).
- Concord claims "only" vertically integrated on shaft extrusion. Auditing FlagCo copy for any echo of that claim is high priority because FlagCo does NOT extrude its own shafts.
- Federal Flags is a page-depth AEO threat, so audits flag thin taxonomy pages that should be buyer-query pages.
- Beacon (US Patent 7,275,495, DarkSky when visor-configured) and pole domestic-content figures must stay separate and labeled.

## How to do it (step by step)
1. Inventory the asset: property, URL, audience segment, and intended job-to-be-done.
2. Run the rubric below, scoring each dimension 0-5.
3. Flag every guardrail breach as a hard fail regardless of score (dealer voice, em dash, shaft-extrusion claim, cross-domain SKU, altered feed, missing canonical, unsourced claim).
4. Check cross-property consistency: same product, two domains, two distinct listings with different titles and keyword targets.
5. Write findings into the report template, severity-ranked, with a concrete fix and the owning sibling skill.

## Framework / template
Scored rubric (0-5 each, 35 max):

| Dimension | What to check |
|---|---|
| Voice fit | Matches the property's voice rules in brand-core §5 |
| Dealer-voice leakage | Zero "your customers / as a distributor / offer your customers" in customer copy or meta |
| Em-dash hygiene | Zero em dashes in visible copy or meta/OG/Twitter |
| Claim accuracy | Patent, DarkSky, NAAMM FP 1001-07, 1989, Acworth match the fact sheet exactly |
| Domestic-content labeling | Beacon vs pole figures separate and labeled; no unconfirmed pole percentage |
| Canonical / feed hygiene | Filter/variation/tracking URLs canonical to clean parent; Shopify feed untouched |
| Cross-property consistency | No duplicate SKU across domains; tagline used exactly |

Findings report:
```
ASSET: <url> | Property: <FlagCo.com|BuyUSFlags.com|FlagpoleWarehouse.com> | Audience: <segment>
SCORE: <n>/35   HARD FAILS: <count>
FINDINGS (severity Critical/High/Medium/Low):
- [Critical] <guardrail breached> | Evidence: "<quote>" | Fix: <action> | Owner: <skill>
SUMMARY: <2-3 lines>  RECOMMENDATION: ship / fix-then-ship / block
```

## FlagCo examples
- FlagCo.com Internal Cam PDP scored 28/35 but failed hard: meta description read "offer your customers DarkSky lighting." Critical dealer-voice leak in meta. Fix: rewrite to buyer voice, hand to `tagline-and-copy`.
- BuyUSFlags.com 20 ft in-ground kit page claimed "50.6% domestic content" with no Beacon/pole label. Domestic-content labeling fail. Fix: scope the figure to Beacon or remove; pole percentage is unconfirmed.
- A residential telescoping SKU appeared on both BuyUSFlags.com and FlagCo.com. Cross-domain duplication hard fail. Fix: split into distinct listings with different titles and keyword targets.

## Guardrails for this skill
- Never "fix" by editing the Shopify product feed; flag feed issues for the Shopping channel owner instead.
- Do not invent a pole domestic-content number to fill a gap; flag it unknown.
- Keep Beacon vs pole figures separate in every finding you write.

## Hand-off
- Run by `brand-guardian`. Confirmed-clean assets exit. Failures route to `brand-voice`, `tagline-and-copy`, or `content-growth`, then back through `brand-compliance` before republish.
