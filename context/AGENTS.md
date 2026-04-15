<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-15 | Updated: 2026-04-15 -->

# context

## Purpose
Brand guidelines, SEO rules, style standards, and content templates that inform all article generation. These are the **authoritative source of truth** for all content produced by SEO Machine. Fill them in before using `/write` or `/rewrite` — the repo ships with placeholder templates.

## Key Files

| File | Description |
|------|-------------|
| `brand-voice.md` | Brand tone, voice pillars, messaging framework (templates provided) |
| `style-guide.md` | Grammar, formatting, capitalization rules |
| `seo-guidelines.md` | Content length, keyword density, meta element standards |
| `target-keywords.md` | Keyword research organized by topic cluster (template provided) |
| `internal-links-map.md` | Key site pages for internal linking strategy |
| `features.md` | Product/service features and benefits for content differentiation |
| `competitor-analysis.md` | Competitor intel and content gap identification |
| `cro-best-practices.md` | Conversion optimization guidelines for CTAs and trust signals |
| `ai-citation-targets.md` | Directories and platforms where the brand should be cited by AI |
| `reddit-strategy.md` | Reddit engagement strategy for AI SEO and community visibility |
| `writing-examples.md` | 3–5 exemplary blog posts demonstrating the brand's writing style |

## For AI Agents

### Working In This Directory
- **Always read `brand-voice.md` and `seo-guidelines.md` before writing content**
- These files are templates — fill them in with real company info before production use
- Use `examples/castos/` as a reference for a fully populated set of context files
- When `/write` or `/rewrite` runs, it reads these files to guide content generation
- Keep `internal-links-map.md` current — stale internal link targets reduce SEO value

### Content Quality Rules Derived From Here
- Primary keyword density: 1–2% (from `seo-guidelines.md`)
- Article length: 2,000–3,000 words (pillar: up to 5,000)
- Meta title: 50–60 chars; Meta description: 150–160 chars
- Internal links: 3–5 per article; External authority links: 2–3 per article
- Reading level: 8th–10th grade

### Customization Checklist
- [ ] Fill in `brand-voice.md` with real voice pillars and examples
- [ ] Add 3–5 real articles to `writing-examples.md`
- [ ] Populate `target-keywords.md` with actual keyword research
- [ ] Update `features.md` with real product/service features
- [ ] Map key site pages in `internal-links-map.md`
- [ ] Fill in `competitor-analysis.md` with real competitive intel

## Dependencies

### Internal
- All `/write` and `/rewrite` commands read from this directory
- `/analyze-existing` may reference `seo-guidelines.md` for scoring criteria
- `internal-links-map.md` is used by the Internal Linker agent

### External
- None — all content is local markdown

<!-- MANUAL: -->
