<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-15 | Updated: 2026-04-15 -->

# data_sources

## Purpose
Python analytics pipeline for SEO Machine. Contains data integrations (GA4, GSC, DataForSEO, WordPress) and ~24 analysis modules covering search intent, keyword density, readability, CRO, and content scoring. All scripts in the repo root import from here.

## Key Files

| File | Description |
|------|-------------|
| `modules/__init__.py` | Package marker — see `modules/AGENTS.md` for module docs |
| `README.md` | Setup instructions for all API integrations |
| `requirements.txt` | Python dependencies (install via `pip install -r`) |
| `config/.env.example` | Template for API credentials — copy to `.env` and fill in |
| `cache/.gitkeep` | Cache directory for API responses (not committed) |

## Subdirectories

| Directory | Purpose |
|-----------|---------|
| `modules/` | All Python analysis modules — importable from root scripts (see `modules/AGENTS.md`) |
| `config/` | `.env` with API credentials (gitignored, never committed) |
| `cache/` | Local cache for API responses to avoid redundant calls |

## For AI Agents

### Working In This Directory
- **Environment setup**: `pip install -r data_sources/requirements.txt`
- **Credentials**: Copy `config/.env.example` to `config/.env` and fill in all API keys before running any scripts
- **GA4 credentials**: Place service account JSON in `credentials/ga4-credentials.json` (gitignored)
- **Import pattern**: Scripts at repo root use `from data_sources.modules import ...` or `import sys; sys.path.insert(0, 'data_sources/modules')` fallback for direct execution

### Testing Requirements
- Run `python3 test_dataforseo.py` after initial setup to verify API connectivity
- All modules have fallback behavior when APIs are not configured — they log a warning and return empty/null results

### Common Patterns
- Each module is self-contained with a main class and a `if __name__ == '__main__':` block for direct testing
- Use `dotenv.load_dotenv('data_sources/config/.env')` to load credentials
- All public modules are importable from `data_sources.modules`
- Cache responses locally when making API calls to avoid redundant requests

## Dependencies

### Internal
- Root scripts (`research_*.py`, `seo_*.py`) import modules from `modules/`
- `wordpress_publisher.py` communicates with the site via REST API

### External
- `google-analytics-data` — GA4 API
- `google-auth`, `google-auth-oauthlib`, `google-auth-httplib2` — Google auth
- `google-search-console` — GSC API
- `dataforseo` — SERP data API
- `nltk` — NLP / keyword clustering
- `textstat` — Readability scoring
- `scikit-learn` — TF-IDF and K-means clustering
- `beautifulsoup4` — HTML parsing
- `requests` — HTTP
- `python-dotenv` — Env loading
- `lxml` — XML/HTML processing

<!-- MANUAL: -->
