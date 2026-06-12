---
name: brand-core
description: FlagCo brand foundation — the canonical source of truth for who FlagCo is, what it sells, how it sounds, and the hard guardrails every piece of brand and marketing work must follow. READ THIS FIRST before invoking any other brand or marketing skill. Use whenever producing strategy, identity, voice, messaging, audience, launch, audit, personal-brand, or channel/marketing work for FlagCo.
---

# brand-core — FlagCo Brand Foundation

This is the root skill. **Every other skill in `.claude/skills/` reads this file first.** It holds the
facts, the voice, and the non-negotiable guardrails so that nothing downstream invents a claim, drifts
off-voice, or contradicts another deliverable. If a fact you need is not here and not in
`docs/brand/flagco-brand-facts.md`, treat it as unknown and flag it — do not invent it.

## 1. Who FlagCo is

- **Company:** FlagCo — a vertically-integrated American flagpole manufacturer and service provider.
- **Founded / heritage:** Continuously operating since **1989**. **Veteran-owned and operated.**
- **HQ + manufacturing:** Acworth, GA (design, engineering, hardware manufacturing, lighting,
  finishing, assembly, and spec tooling all happen in-house).
- **Tagline:** **"Raise Your Standards."** (the brand line — use exactly, title case, no period in logo lockups)
- **Contact:** www.FlagCo.com · 800-962-0956 · info@flagco.com
- **Web properties:**
  - **FlagCo.com** — commercial / institutional flagpoles and lighting (primary brand).
  - **FlagpoleWarehouse.com** — bridge domain, organic transactional traffic, slated to 301 into FlagCo.
  - **BuyUSFlags.com** — DTC e-commerce (Shopify), residential poles, flags, and kits.

## 2. What FlagCo sells

- **Commercial flagpoles:** External Halyard, Internal Winch, Internal Cam, External Stationary,
  Illuminator Series, Fiberglass.
- **Residential flagpoles:** telescoping, sectional, in-ground kits (15–25 ft), porch/wall-mount, indoor/presentation sets.
- **Beacon flagpole lighting:** patented (**US Patent 7,275,495**), DarkSky-approved (external & cam
  models when configured with visor), warm white 3000K LED, 359° revolving truck, optional solar
  package, "lit at rest" with Beacon+. Locally manufactured in Acworth, GA.
- **Illuminator Series:** integrated flagpole + Beacon as one engineered solution.
- **Replacement hardware** and a **comprehensive flag selection.**
- **Flag & flagpole maintenance service** — subscription/agreement based (pay-as-you-go, annual 5%
  discount, 3-year agreement 15% discount; "no ladders, no liability").
- **Self-serve tools:** Wind Speed Tool, Cut Sheet Builder, Spec Builder, Beacon Selector.

## 3. Positioning (one paragraph)

FlagCo is the standards-raising choice for organizations that need a flagpole to look commanding and
perform for decades. A veteran-owned, vertically-integrated American manufacturer since 1989, FlagCo
pairs engineered-in-house poles with the patented Beacon lighting system and end-to-end service from
spec to install to maintenance — the kind of accountability dealers, GCs, schools, HOAs, and
municipalities can build on.

## 4. Audiences

| Segment | Who | Buys via | What they need |
|---|---|---|---|
| Commercial / institutional | Schools, hospitals, municipalities, government, large businesses | FlagCo.com | Spec compliance, wind ratings, tamper resistance, durability, accountability |
| Federal GCs | General contractors on federal projects | FlagCo.com | BABA / Buy America compliance, cut sheets, domestic-content clarity |
| Dealers / distributors | Resellers in the dealer program | Dealer program | Margin, preset pricing, account support, co-branding, fast turnaround |
| DTC homeowners | Residential buyers, HOA members | BuyUSFlags.com | Easy selection, kits, made-in-USA pride, value, simple install |

## 5. Voice and tone

FlagCo sounds **confident, plainspoken, and proud — never boastful or salesy.** It is a craftsperson
talking to a serious buyer: precise about engineering, warm about service, patriotic without being loud.

- **Do:** lead with the buyer's job-to-be-done; back claims with specifics (wind ratings, patents,
  NAAMM FP 1001-07, DarkSky, 1989, Acworth GA); write in the buyer's own words.
- **Don't:** hype, superlative stacking, or fear-selling.

### Voice rules by property
- **FlagCo.com (commercial):** authoritative, spec-literate, buyer-voiced. **Never dealer-voiced.**
- **BuyUSFlags.com (DTC):** warmer, consumer-friendly, made-in-USA pride, plain language.
- **Dealer-facing material:** the *only* place "your customers / as a distributor / offer your customers"
  language is allowed.

## 6. Hard guardrails (a violation is a failed deliverable)

1. **Dealer voice is a hard fail in customer copy.** No "your customers / as a distributor / offer your
   customers" in body copy OR meta/OG/Twitter descriptions on FlagCo.com or BuyUSFlags.com.
2. **No em dashes in visible customer copy or meta.** Use commas, periods, or restructure.
3. **Vertical-integration accuracy:** FlagCo does **NOT** extrude, spin, or smelt its own aluminum
   shafts. Never claim or imply in-house shaft extrusion. Define integration around **design,
   engineering, hardware manufacturing, lighting, finishing, assembly, and spec tooling.** Never use
   "only" / "sole" on raw shaft extrusion.
4. **Domestic-content honesty:** keep **Beacon** domestic-content figures (e.g. 50.6%+) and **pole**
   figures **separate and clearly labeled.** Do not state a pole domestic-content percentage unless it
   is confirmed in `docs/brand/flagco-brand-facts.md`. Claim no certification FlagCo does not hold.
5. **No SKU on more than one domain.** If a product serves two audiences, split into distinct listings
   with different titles/keyword targets. No cross-domain duplication.
6. **Don't touch the Shopify product feed** (title/price/image/GTIN) — that is the Google Shopping
   channel, separate from organic/AEO work.
7. **Canonical discipline:** filter/variation/tracking URLs canonical back to the clean parent URL.
8. **Patent / certification claims** must match Section 2 exactly (US Patent 7,275,495; DarkSky;
   NAAMM FP 1001-07). No new claims without a source.

## 7. Visual quick-reference

- **Navy** `#101A43` · **Brick Red** `#9A3022` · **Gold** `#F0A21F`
- Full system, type, logo usage, and PDF/cut-sheet branding live in the `visual-identity`,
  `logo-system`, and `design-system` skills.

## 8. The skillset map (how the team is organized)

All skills live in `.claude/skills/`. Read this skill, then the one you need.

- **Strategy:** `brand-strategy`, `brand-positioning`, `brand-naming`, `brand-architecture`, `competitive-mapping`
- **Identity:** `brand-identity`, `visual-identity`, `logo-system`, `design-system`
- **Voice & Messaging:** `brand-voice`, `messaging-framework`, `tagline-and-copy`, `tone-of-voice`
- **Audience:** `audience-research`, `buyer-personas`, `market-segmentation`
- **Launch & Transform:** `brand-launch`, `rebrand`, `brand-transformation`
- **Audit & Standards:** `brand-audit`, `brand-guidelines`, `brand-compliance`
- **Personal & Executive:** `personal-brand`, `executive-thought-leadership`
- **Marketing & Channels:** `campaign-planning`, `paid-ads`, `owned-channels`, `content-growth`, `partner-dealer-marketing`

For deep SEO/AEO page builds, defer to the existing **`seo-content`** skill and `docs/aeo/MASTER-BRIEF.md`
when present; `content-growth` orchestrates and hands off to it.

## 9. The marketing agent team

Skills are the playbooks; the agents in `.claude/agents/` are the team that runs them:
`brand-strategist`, `brand-designer`, `brand-copywriter`, `growth-marketer`, `brand-guardian`.
See `CLAUDE.md` for how they hand off work.
