---
name: brand-naming
description: Use when naming a FlagCo product, line, tool, or campaign so it fits the existing system (Beacon, Beacon+, Illuminator Series, the halyard/winch/cam Series names, and the self-serve tools). Produces candidate names plus naming criteria, a do/don't list, and how each name relates to the master brand.
---

# brand-naming — FlagCo Naming System

> Read `.claude/skills/brand-core/SKILL.md` and `docs/brand/flagco-brand-facts.md` first.

## When to use
- Naming a new product, product line, self-serve tool, or marketing campaign.
- Extending an existing line (a new Beacon variant, a new Series, a new tool).
- Auditing a proposed name for fit, conflict, or brand-architecture drift.

## When NOT to use
- Deciding whether a product should exist or which property sells it — use `brand-architecture`.
- Writing the positioning or benefit story behind the name — use `brand-positioning`.
- Setting overall vision and values — use `brand-strategy`.
- Comparing a name against a competitor's name — use `competitive-mapping`.

## FlagCo context that shapes this work
- Existing product/sub-brand names: Beacon, Beacon+ (the "lit at rest" upgrade), Illuminator Series (integrated pole plus Beacon).
- Existing line/Series names describe the mechanism: External Halyard, Internal Winch, Internal Cam, External Stationary, Fiberglass. The pattern is plain mechanism plus "Series" where a family is implied.
- Existing tool names are function-first and benefit-clear: Wind Speed Tool, Cut Sheet Builder, Spec Builder, Beacon Selector.
- The master brand is FlagCo; the tagline is "Raise Your Standards." Beacon is the one true sub-brand and the only proprietary, patented name (US Patent 7,275,495).
- Names live across three properties; a name should not imply a SKU sits on two domains.

## How to do it (step by step)
1. Classify what you are naming: master-brand product, Beacon sub-brand extension, a Series, a tool, or a campaign.
2. Match the existing pattern for that class (mechanism-plus-Series for poles, function-plus-Builder/Selector/Tool for tools, Beacon-plus-modifier for lighting).
3. Generate 3-5 candidates that are plain, spec-literate, and pronounceable. Favor clarity over cleverness.
4. Score each against the criteria table. Reject anything that overclaims or implies cross-domain duplication.
5. State the relationship to the master brand: descriptor, sub-brand, or endorsed name.
6. Scrub for guardrail conflicts (no "only/sole" integration language baked into a name, no em dashes in campaign taglines).

## Framework / template
```
NAMING CRITERIA (score each candidate 1-5)
  Fits existing pattern (mechanism / function / Beacon family)  __
  Plainspoken and spec-literate, not hype                       __
  Pronounceable, ownable, no overclaim                          __
  Clear master-brand relationship (descriptor/sub-brand/endorsed) __
  No cross-domain or shaft-extrusion implication                __

DO                                  | DON'T
- Describe the mechanism or job     | - Invent fanciful coined words for poles
- Reuse "Series / Builder / Selector"| - Stack superlatives ("Ultimate", "Pro Max")
- Let Beacon anchor lighting names  | - Imply "only" / "sole" integration
- Keep campaign lines em-dash-free  | - Imply a SKU lives on two domains

NAME RELATIONSHIP
  <name> is a [descriptor | Beacon sub-brand extension | endorsed product]
  under FlagCo, sold via <property>.
```

## FlagCo examples
- New solar lighting variant: name it within the Beacon family as "Beacon Solar" rather than a coined word, so it inherits the patent equity and reads as part of the lighting sub-brand.
- New federal-submittal helper tool: "BABA Cut Sheet Builder" follows the function-first Builder pattern and signals the compliance job without overclaiming a certification.
- DTC campaign for BuyUSFlags.com: "Fly It Today" works as a warm, plain campaign line with no em dashes and no dealer voice. It endorses under FlagCo without competing with the master tagline "Raise Your Standards."

## Guardrails for this skill
- No em dashes in campaign taglines or any customer-facing name copy (§6.2).
- Never bake "only" or "sole" vertical-integration or shaft-extrusion language into a name (§6.3).
- A name must not imply a single SKU lives on two domains (§6.5); if a product serves two audiences, name the two listings distinctly.
- Patent and certification words (Beacon, DarkSky, BABA) must match the fact sheet usage exactly (§6.8).

## Hand-off
- Runs under the brand-strategist agent; final lockups and wordmark treatment hand to the brand-designer.
- Next: `brand-architecture` to slot the new name into the hierarchy, then `brand-positioning` to write its story.
