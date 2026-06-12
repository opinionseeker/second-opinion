# FlagCo Marketing — Agent & Skill Workspace

This repo is the home of FlagCo's **marketing agent team** and its **brand skillset**. It exists so that
brand strategy, identity, voice, audience, launch, audit, and channel work is produced consistently,
on-brand, and factually accurate every time — instead of re-prompting from scratch.

## Read this first
**`.claude/skills/brand-core/SKILL.md`** is the root brand skill. Every skill and every agent reads it
before doing anything. The canonical fact sheet is **`docs/brand/flagco-brand-facts.md`**. If a fact you
need is in neither, treat it as unknown and flag it — never invent claims, numbers, or certifications.

## The skillset (`.claude/skills/`)
Thirty FlagCo-specific brand skills, organized like a brand-building workflow. Invoke the one that
matches the task; it will tell you which sibling skills to chain.

- **Strategy:** brand-strategy · brand-positioning · brand-naming · brand-architecture · competitive-mapping
- **Identity:** brand-identity · visual-identity · logo-system · design-system
- **Voice & Messaging:** brand-voice · messaging-framework · tagline-and-copy · tone-of-voice
- **Audience:** audience-research · buyer-personas · market-segmentation
- **Launch & Transform:** brand-launch · rebrand · brand-transformation
- **Audit & Standards:** brand-audit · brand-guidelines · brand-compliance
- **Personal & Executive:** personal-brand · executive-thought-leadership
- **Marketing & Channels:** campaign-planning · paid-ads · owned-channels · content-growth · partner-dealer-marketing

## The marketing agent team (`.claude/agents/`)
Skills are the playbooks; agents are the people who run them and hand work to each other.

| Agent | Owns | Reaches for skills |
|---|---|---|
| **brand-strategist** | Positioning, naming, architecture, competitive & audience strategy | strategy/*, audience/* |
| **brand-designer** | Visual identity, logo, design system, guidelines | identity/*, brand-guidelines |
| **brand-copywriter** | Voice, messaging, taglines, on-brand copy, personal/exec brand | voice/*, personal-brand, executive-thought-leadership |
| **growth-marketer** | Campaigns, paid, owned, content/SEO-AEO, dealer marketing, launches | marketing/*, brand-launch, campaign-planning |
| **brand-guardian** | Brand audits, compliance, guardrail enforcement before anything ships | brand-audit, brand-compliance, brand-guidelines |

### Typical hand-offs
- New offer/page → **brand-strategist** sets positioning → **brand-copywriter** writes → **brand-guardian** checks guardrails → **growth-marketer** distributes.
- Campaign → **growth-marketer** plans via `campaign-planning`, pulls messaging from **brand-copywriter**, assets from **brand-designer**.
- Anything customer-facing passes **brand-guardian** (`brand-compliance`) before publish.

## AEO / SEO page work
For deep page builds, the **`seo-content`** skill and `docs/aeo/MASTER-BRIEF.md` (when present) are
authoritative. The `content-growth` skill and **growth-marketer** orchestrate and hand off to them.

## Non-negotiables (full list in brand-core §6)
No dealer voice in customer copy/meta · no em dashes in visible copy/meta · no shaft-extrusion claims ·
Beacon vs pole domestic-content kept separate · no SKU on two domains · don't touch the Shopify feed.
