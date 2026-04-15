<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-15 | Updated: 2026-04-15 -->

# .claude

## Purpose
Claude Code workspace configuration directory containing commands, agents, and skills that orchestrate the SEO Machine content pipeline.

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `commands/` | Custom slash-command workflows (research, write, rewrite, optimize, etc.) |
| `agents/` | Specialized analysis agent definitions (SEO optimizer, meta creator, etc.) |
| `skills/` | 26 marketing/CRO/SEO skills (see `skills/AGENTS.md`) |

## Key Files

| File | Description |
|------|-------------|
| `commands/research.md` | `/research` — keyword/competitor research workflow |
| `commands/write.md` | `/write` — full article generation workflow |
| `commands/rewrite.md` | `/rewrite` — existing content update workflow |
| `commands/optimize.md` | `/optimize` — final SEO polish pass |
| `commands/scrub.md` | `/scrub` — AI watermark removal from generated content |
| `commands/analyze-existing.md` | `/analyze-existing` — content health audit |
| `commands/priorities.md` | `/priorities` — analytics-driven content prioritization |
| `commands/cluster.md` | `/cluster` — topic cluster strategy generation |
| `commands/publish-draft.md` | `/publish-draft` — WordPress publishing workflow |
| `agents/content-analyzer.md` | Content Analyzer agent — data-driven content evaluation |
| `agents/seo-optimizer.md` | SEO Optimizer agent — on-page SEO recommendations |
| `agents/meta-creator.md` | Meta Creator agent — title/description generation |
| `agents/internal-linker.md` | Internal Linker agent — strategic linking suggestions |
| `agents/keyword-mapper.md` | Keyword Mapper agent — keyword placement analysis |
| `agents/editor.md` | Editor agent — humanity and voice improvements |
| `agents/performance.md` | Performance agent — analytics-driven priorities |
| `agents/headline-generator.md` | Headline Generator agent — headline variations |
| `agents/cro-analyst.md` | CRO Analyst agent — landing page conversion analysis |
| `agents/landing-page-optimizer.md` | Landing Page Optimizer agent — CRO scoring and fixes |
| `agents/cluster-strategist.md` | Cluster Strategist agent — topic cluster architecture |

## For AI Agents

### Working In This Directory
- **Do not modify commands or agents** without understanding the full content pipeline first (read `CLAUDE.md`)
- Commands orchestrate multi-step workflows — changes here affect all content production
- Agents auto-run after `/write` — their output appears in `drafts/` alongside the article
- Skills in `skills/` are referenced by commands and can be invoked as standalone slash commands

### How Commands and Agents Relate
```
/write [topic]
  → Generates article in drafts/
  → Auto-triggers: seo-optimizer, meta-creator, internal-linker, keyword-mapper agents
  → Agent reports land alongside the article in drafts/
```

## Dependencies

### Internal
- `../CLAUDE.md` — authoritative project guidance
- `../context/` — brand voice and SEO guidelines consumed by commands
- `../data_sources/` — Python modules used by research commands

### External
- None — all content is markdown consumed by Claude Code

<!-- MANUAL: -->
