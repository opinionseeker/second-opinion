---
name: brand-compliance
description: Use as the mandatory pre-publish gate for any customer-facing FlagCo asset (page, PDP, email, ad, cut sheet, meta). Produces a hard pass/fail check mapped to brand-core §6 with a blocking verdict before anything ships.
---

# brand-compliance — The pre-publish guardrail gate

> Read `.claude/skills/brand-core/SKILL.md` and `docs/brand/flagco-brand-facts.md` first.

## When to use
- Right before any customer-facing asset goes live on FlagCo.com, FlagpoleWarehouse.com, or BuyUSFlags.com.
- Before sending an email, launching an ad, or publishing a cut sheet or spec PDF.
- As the final step after any copy or content skill produces a deliverable.

## When NOT to use
- Reviewing assets already live and at scale. Use `brand-audit` for scored sweeps.
- Writing the asset. This skill only judges; it does not author.
- Internal-only documents with no customer surface (still avoid claim errors, but the gate targets customer copy and meta).

## FlagCo context that shapes this work
- The gate exists because dealer voice, em dashes, and shaft-extrusion claims are the most common ways FlagCo copy fails.
- Shopping runs off the untouchable Shopify product feed; any asset that proposes a feed change fails automatically.
- Beacon carries US Patent 7,275,495 and DarkSky approval (external and cam models with visor); these are the only patent/cert claims allowed without a new source.
- One SKU lives on one domain only; the gate catches cross-domain duplication before it ships.

## How to do it (step by step)
1. Identify property and audience; load the matching voice rules.
2. Run every checklist item below. Any single FAIL blocks publish.
3. Quote the offending text as evidence for each fail.
4. For claim items, verify against the fact sheet word-for-word.
5. Emit the pass/fail block. Return fails to the authoring skill.

## Framework / template
Hard checklist (mapped to brand-core §6):
```
[ ] Dealer voice: zero "your customers / as a distributor / offer your customers" in copy AND meta/OG/Twitter   (§6.1)
[ ] Em dashes: zero in visible copy or meta                                                                    (§6.2)
[ ] Shaft extrusion: no claim/implication of in-house extrusion, spinning, smelting; no "only/sole"            (§6.3)
[ ] Domestic content: Beacon vs pole figures separate + labeled; no unconfirmed pole percentage                (§6.4)
[ ] SKU/domain: this SKU appears on exactly one domain; distinct title/keywords if dual-audience               (§6.5)
[ ] Shopify feed: asset proposes NO change to feed title/price/image/GTIN                                       (§6.6)
[ ] Canonical: filter/variation/tracking URLs canonical to clean parent                                        (§6.7)
[ ] Claims: patent 7,275,495, DarkSky, NAAMM FP 1001-07 match the fact sheet exactly; no new claim             (§6.8)
[ ] Tagline: "Raise Your Standards." exact, title case
```
Output:
```
ASSET: <name/url> | Property: <...> | Audience: <...>
VERDICT: PASS / FAIL
FAILS: <§ + item> — Evidence: "<quote>" — Required fix: <action>
```

## FlagCo examples
- PASS: BuyUSFlags.com email, "Made in the USA flagpole kits, raise yours this weekend." Warm DTC voice, no em dash, no dealer voice, no claim error.
- FAIL §6.2: FlagCo.com PMax headline "Engineered in Acworth — built to last." Em dash. Fix: "Engineered in Acworth, built to last."
- FAIL §6.3: cut sheet line "the only fully integrated pole, extruded in-house." Shaft-extrusion + "only" fail. Fix: scope integration to design, engineering, hardware, lighting, finishing, assembly, spec tooling.

## Guardrails for this skill
- A single hard fail blocks the whole asset; do not average or waive.
- Never approve an asset that touches the Shopify feed.
- Keep Beacon and pole domestic-content claims separate; reject combined or unlabeled figures.

## Hand-off
- Run by `brand-guardian` as the last gate. Fails route back to `tagline-and-copy`, `brand-voice`, `paid-ads`, `owned-channels`, or `content-growth` for rework, then re-enter this gate.
