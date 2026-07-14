# SEO Blog Writer — Claude Skill for SEO-Optimized, Human-Sounding Blog Content

**SEO Blog Writer** is a [Claude Skill](https://www.anthropic.com/) that writes research-grounded, SEO-optimized blog posts, then ships every supporting asset a ranking page needs: meta tags, a connected JSON-LD schema graph, an internal/external link plan, a keyword map, SERP analysis, and an FAQ built for Featured Snippets and AI Overviews. It works inside Claude.ai, Claude Cowork, and Claude Code.

Unlike a generic "write me a blog post" prompt, this skill runs live web research on every single run, mirrors the actual ranking SERP, and writes against known AI-content tells (em dashes, filler vocabulary, robotic pacing) so the output reads like a subject-matter expert wrote it, not a template.
---

## Table of Contents

- [Why This Skill Exists](#why-this-skill-exists)
- [Features](#features)
- [How It Works](#how-it-works)
- [The SEO Package](#the-seo-package-shipped-with-every-post)
- [Installation](#installation)
- [Usage](#usage)
- [Requirements](#requirements)
- [Quality Gate](#quality-gate)
- [Output Formats](#output-formats)
- [Related Skills](#related-skills)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

---

## Why This Skill Exists

Most AI-generated blog content fails one of two ways: it's SEO-shaped but reads like a machine, or it reads fine but ships with no meta, no schema, no internal-link plan, and no keyword strategy behind it. **SEO Blog Writer** is built to close both gaps in a single pass, producing content marketing and organic-search assets that are ready to publish, not a first draft that still needs an SEO pass.

It's purpose-built for teams doing real content operations: SaaS companies, multi-market brands (e.g., UAE + India), and anyone publishing to a CMS who needs consistent E-E-A-T, schema, and on-page SEO without re-explaining the brief every time.

## Features

- **Live SERP + web research on every run** — grounds the post in the current ranking landscape, not stale training data.
- **Human-voice writing rules** — bans em dashes, banned AI vocabulary ("delve," "moreover," "leverage," "in today's fast-paced world"), and enforces sentence-length variation (burstiness) to defeat AI-content detection and reader fatigue alike.
- **Full JSON-LD schema graph** — connected `@graph` covering BlogPosting, Organization, Person, WebSite, BreadcrumbList, and a correctly de-coupled FAQPage (and HowTo where relevant) so rich results aren't suppressed by graph-folding.
- **Answer-first structure (AEO/GEO-ready)** — TL;DR up top and every H2 opens with an extractable 1–2 sentence answer, matching how AI Overviews and answer engines actually cite pages.
- **Keyword-rich FAQ block** — targets People-Also-Ask and FAQ rich results with real search-phrased questions, not generic Q&A.
- **Multi-market awareness** — handles brands serving more than one country/region (currency, regulation, `hreflang`, `areaServed`) without blending markets.
- **Cannibalization check built in** — verifies no existing page already targets the same keyword + intent before a new post is written.
- **Brand-kit isolation** — locks each session to one company's colors, fonts, byline, and schema entities so multi-client work never bleeds brand assets across posts.
- **Optional Ubersuggest MCP integration** — pulls real search volume, difficulty, and SERP data into the keyword map instead of estimated numbers, when connected.
- **Mechanical + manual Quality Gate** — a companion validation script plus an E-E-A-T/YMYL manual checklist before anything ships.

## How It Works

The skill runs a fixed research-then-write pipeline:

1. **Inputs** — topic, primary keyword, target domain/URL, audience, and whether the post is a pillar (2,500+ words) or supporting (~1,500 words) piece.
2. **Live research** — SERP analysis, current facts/figures from primary sources, content-gap identification, and (if connected) real keyword volume/difficulty data.
3. **Planning** — a keyword map and an intent-matched outline built before any prose is written.
4. **Human-voice drafting** — TL;DR → body (answer-first H2s) → "Which Industries This Applies To" → FAQ → Final Thoughts.
5. **SEO package assembly** — meta, schema, link plan, keyword map, SERP analysis, and image assets attached in the same deliverable.
6. **Quality Gate** — a deterministic script check plus a manual E-E-A-T/YMYL pass before delivery.

It also supports **Mode B: refreshing an existing published post** — re-running research against the current SERP, producing a change plan, and updating schema/meta with a new `dateModified`, which is a measured freshness signal for both organic ranking and AI-citation rate.

## The SEO Package (shipped with every post)

Every post is delivered with:

| Asset | Purpose |
|---|---|
| Meta title (≤60 chars) + description (≤155 chars) | On-page SEO, SERP click-through |
| URL slug + canonical URL | Clean indexing, duplicate-content prevention |
| Social meta (`og:*`, `twitter:card`) | Controls link previews on LinkedIn/X |
| Connected JSON-LD `@graph` | Rich results eligibility (FAQ, breadcrumbs, author/E-E-A-T signals) |
| Internal + external link plan | Topical authority and link equity distribution |
| Keyword map (primary/secondary/long-tail, volume, difficulty, intent) | Content-strategy justification |
| SERP analysis | Documents the competitive gap the post exploits |
| Image list with keyword-led filenames + alt text | Image search visibility + accessibility |
| Quality Gate result | Pass/fail record, YMYL items called out |

## Installation

This is a [Claude Skill](https://www.anthropic.com/) — a Markdown-based capability definition Claude loads to perform a task consistently.

1. Copy `SKILL.md` (and `scripts/gate_check.py`, if included) into your skills directory:
   - **Claude.ai / Claude Cowork:** upload to your custom skills folder.
   - **Claude Code:** place under your project or user skills path so it's discoverable at session start.
2. Confirm the skill triggers on requests like *"write a blog post about..."*, *"write a ranking article for [keyword]"*, or *"refresh this published post."*
3. On first use in a session, the skill will ask which company/brand the work is for and collect (or confirm) that brand's kit (hex colors, fonts, byline, domain, social profiles) before writing anything.

## Usage

Just ask Claude to write a blog post, article, or long-form content for organic search — you don't need to say "SEO" explicitly. At minimum, have these ready:

- **Topic**
- **Primary keyword** (or let the skill propose 2–3 after a quick search)
- **Target URL/domain**
- **Audience** (and region, if the brand serves more than one market)

Example prompts:

```
Write a pillar blog post for peko.one targeting "WPS compliance UAE"
for HR managers at SMEs.
```

```
Refresh our existing post on Startup India company registration —
the rules changed this year.
```

## Requirements

- Claude (Claude.ai, Claude Cowork, or Claude Code).
- Web search capability (for live SERP and fact research).
- **Optional:** [Ubersuggest MCP](https://neilpatel.com/ubersuggest/) connector for real keyword volume/difficulty data and cannibalization checks. The skill degrades gracefully (and says so) if it isn't connected.
- **Optional:** the `docx` capability if you want Word-format output for review instead of Markdown for direct publishing.

## Quality Gate

Nothing ships without passing:

- **Mechanical check** (`scripts/gate_check.py`): word count vs. blog type, single H1, no skipped heading levels, zero em/en dashes, banned-vocabulary scan, keyword presence in H1/intro, meta-length limits, FAQ count matching schema, FAQPage correctly free-floating, and at least one table.
- **Manual E-E-A-T/YMYL check** for finance, legal, health, and payroll/compliance topics: sourced from primary/official references, current figures, and disclaimers where advice carries consequences.

## Output Formats

- **Markdown** (default) — for direct CMS publishing or handoff to a CMS-publishing skill.
- **Word (.docx)** — for human review/commenting, with the full SEO package delivered as an appendix section, not dropped for readability.

## Related Skills

This skill is designed to sit inside a broader SEO/content-ops skill stack:

- A CMS-publishing skill for pushing finished drafts to a headless CMS as drafts.
- A backlink/citation-building skill for off-page distribution.
- A Google Ads audit skill for aligning paid and organic keyword strategy.

## FAQ

**Does this replace an SEO strategist?**
No. It executes a defined content pipeline consistently; keyword strategy, brand voice calls, and publishing decisions still sit with the person running it.

**Does it work for non-English or multi-market content?**
Yes — it explicitly asks which market a post targets and sets `inLanguage`/`areaServed` accordingly, flagging when a topic needs market-specific variants with `hreflang` rather than one global post.

**What stops it from generating obviously AI-sounding text?**
A specific, enforced writing ruleset: no em dashes, no banned filler vocabulary, mandatory sentence-length variation, and a "would a knowledgeable human phrase it this way" check on every section.

## Contributing

Issues and pull requests are welcome. If you're adapting this skill for a different CMS, market, or brand-kit structure, please open an issue describing your use case first.

## License

MIT — see [LICENSE](LICENSE) for details.

---

*Keywords: Claude Skill, SEO blog writer, AI SEO content generator, JSON-LD schema markup, E-E-A-T content, AEO, GEO, answer engine optimization, content automation, SEO content pipeline.*
