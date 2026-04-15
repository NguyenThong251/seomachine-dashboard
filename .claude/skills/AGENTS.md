<!-- Parent: ../../AGENTS.md -->
<!-- Generated: 2026-04-15 | Updated: 2026-04-15 -->

# .claude/skills

## Purpose
26 marketing, SEO, and CRO skills accessible as slash commands in Claude Code. Each skill is a self-contained directory with a `SKILL.md` defining the workflow and a `references/` subdirectory with supporting docs. These augment the built-in commands (e.g., `/research`, `/write`) with specialized domain expertise.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `copywriting/` | High-converting copy frameworks and natural transition phrases |
| `copy-editing/` | Plain-English rewrites and readability improvements |
| `content-strategy/` | Content strategy development and editorial planning |
| `email-sequence/` | Email sequence templates and copywriting guidelines |
| `seo-audit/` | Technical SEO audit and AI-writing-detection references |
| `schema-markup/` | Structured data schema examples |
| `competitor-alternatives/` | Content architecture for competitor comparisons |
| `programmatic-seo/` | Programmatic SEO playbooks |
| `page-cro/` | Landing page conversion optimization experiments |
| `form-cro/` | Form-level CRO best practices |
| `signup-flow-cro/` | Signup funnel optimization |
| `onboarding-cro/` | Onboarding flow experiments |
| `popup-cro/` | Popup and modal CRO strategies |
| `paywall-upgrade-cro/` | Paywall monetization optimization |
| `pricing-strategy/` | Pricing page strategy and tier structure research |
| `paid-ads/` | Ad copy templates and audience targeting guides |
| `social-content/` | Social platform templates and reverse-engineering guides |
| `referral-program/` | Affiliate and referral program strategies |
| `free-tool-strategy/` | Free tool SEO strategy playbooks |
| `marketing-ideas/` | Marketing tactic ideas by category |
| `marketing-psychology/` | Psychology-driven marketing tactics |
| `analytics-tracking/` | GA4/GTM event library and implementation guides |
| `ab-test-setup/` | A/B test statistical setup and sample size guides |
| `launch-strategy/` | Product launch content strategy |
| `product-marketing-context/` | Context-aware product marketing frameworks |

## For AI Agents

### Working With These Skills
- Skills are invoked as slash commands (e.g., `/copywriting`, `/seo-audit`, `/pricing-strategy`)
- Each skill's `SKILL.md` defines when to use it, what it produces, and the workflow to follow
- Reference docs in each `references/` directory provide templates, examples, and deeper guidance
- Skills are designed to be used alongside commands — e.g., `/write` followed by `/copy-editing` or `/page-cro`

### Skill Selection Guide

| Need | Skill |
|------|-------|
| Write compelling ad/email copy | `/copywriting`, `/email-sequence` |
| Improve existing content readability | `/copy-editing` |
| Plan a content campaign | `/content-strategy`, `/launch-strategy` |
| Audit a page for conversions | `/page-cro`, `/form-cro`, `/signup-flow-cro` |
| Technical SEO audit | `/seo-audit` |
| Competitive content analysis | `/competitor-alternatives`, `/social-content` |
| Pricing page optimization | `/pricing-strategy` |
| Analytics setup | `/analytics-tracking`, `/ab-test-setup` |
| Influencer/referral programs | `/referral-program` |
| Free tool SEO strategy | `/free-tool-strategy` |

## Dependencies

### Internal
- `.claude/commands/` — workflow commands that may invoke skills
- `.claude/agents/` — agents used by commands

### External
- None — skills are markdown documentation consumed by Claude Code

<!-- MANUAL: -->
