<!-- Generated: 2026-04-15 | Updated: 2026-04-15 -->

# seomachine

## Purpose
SEO Machine is an open-source Claude Code workspace for creating long-form, SEO-optimized blog content. It combines custom slash commands, specialized agents, and Python-based analytics to research, write, optimize, and publish articles for any business.

## Key Files

| File | Description |
|------|-------------|
| `CLAUDE.md` | Primary Claude Code guidance — always read this first |
| `README.md` | Project overview, workflows, and command reference |
| `QUICK-START.md` | Getting started instructions |
| `data-sources-setup.md` | Analytics API credential setup guide |
| `requirements.txt` | Python dependencies (via `data_sources/requirements.txt`) |

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `data_sources/` | Python analytics pipeline: data integrations and analysis modules (see `data_sources/AGENTS.md`) |
| `context/` | Brand voice, SEO guidelines, style guide, and content templates (see `context/AGENTS.md`) |
| `.claude/skills/` | 26 marketing/CRO/SEO skills (see `.claude/skills/AGENTS.md`) |
| `tests/` | Python test suite (see `tests/AGENTS.md`) |
| `examples/castos/` | Reference implementation of all context files for a podcast hosting SaaS |
| `topics/` | Raw topic ideas — pipeline entry point |
| `research/` | Research briefs and analysis reports |
| `drafts/` | Work-in-progress articles |
| `published/` | Final articles ready to publish |
| `rewrites/` | Updated/refreshed existing content |
| `output/` | Final published long-form content |

## For AI Agents

### Working In This Project
- **Read CLAUDE.md first** — it is the authoritative guide for all operations
- Always run `/research [topic]` before `/write [topic]`
- Context files in `context/` must be customized before production use — they are templates
- Python scripts run from the repo root, e.g. `python3 research_quick_wins.py`
- Credentials are in `data_sources/config/.env` (never commit this)

### Content Pipeline
```
topics/  →  research/  →  drafts/  →  published/
                           ↓
                        rewrites/  (for existing content updates)
```

### Key Commands
| Command | Purpose |
|---------|---------|
| `/research [topic]` | Keyword/competitor research → saves brief to `research/` |
| `/write [topic]` | Full 2000–3000 word article → saves to `drafts/` |
| `/rewrite [topic]` | Update existing content → saves to `rewrites/` |
| `/optimize [file]` | Final SEO polish pass |
| `/analyze-existing [URL or file]` | Content health audit |
| `/publish-draft [file]` | Publish to WordPress via REST API |
| `/cluster [topic]` | Topic cluster strategy with pillar + supporting articles |
| `/priorities` | Content prioritization matrix from analytics |

### Testing Requirements
- Run `python3 test_dataforseo.py` to verify API connectivity after setup
- Tests are in `tests/` — run with pytest
- SEO analysis scripts require `config/competitors.json` (copy from `competitors.example.json`)

### Python Script Conventions
- All scripts in repo root take no arguments — they read from config/env
- `data_sources/modules/` contains importable analysis modules; scripts import from there
- Use `python3` (not `python`) on Windows to ensure Python 3

## Dependencies

### Internal
- `data_sources/modules/` — all Python analysis and data integration code
- `context/` — all brand/SEO guidance files
- `.claude/commands/` — workflow orchestration commands
- `.claude/agents/` — specialized analysis agents

### External
- `google-analytics-data` — GA4 API client
- `google-search-console` — GSC API client
- `dataforseo` — SERP API client
- `nltk`, `textstat`, `scikit-learn` — NLP and text analysis
- `beautifulsoup4` — HTML parsing for content scraping
- `python-dotenv` — environment variable loading
- `requests` — HTTP client
- `google-auth` — Google API authentication

<!-- MANUAL: -->
