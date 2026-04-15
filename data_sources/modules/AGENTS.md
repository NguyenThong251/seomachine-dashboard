<!-- Parent: ../../AGENTS.md -->
<!-- Generated: 2026-04-15 | Updated: 2026-04-15 -->

# data_sources/modules

## Purpose
~24 Python analysis modules forming the SEO analytics pipeline. Importable from root scripts. Organized into functional groups: **Data Integrations**, **Content Analysis**, **CRO/Landing Pages**, and **Helpers**.

## Key Files — Data Integrations

| File | Description |
|------|-------------|
| `google_analytics.py` | GA4 API client — traffic, engagement, conversions |
| `google_search_console.py` | GSC API client — rankings, impressions, CTR per query |
| `dataforseo.py` | DataForSEO API client — SERP positions, keyword metrics, competitor data |
| `data_aggregator.py` | Combines GA4 + GSC + DataForSEO into unified analytics dict |
| `wordpress_publisher.py` | Publishes articles to WordPress via REST API with Yoast SEO metadata |

## Key Files — Content Analysis

| File | Description |
|------|-------------|
| `search_intent_analyzer.py` | Classifies query intent (informational/navigational/transactional/commercial) |
| `keyword_analyzer.py` | Keyword density, TF-IDF clustering, LSI keywords, stuffing detection |
| `content_length_comparator.py` | Benchmarks article word count against top 10 SERP competitors |
| `readability_scorer.py` | Flesch Reading Ease, Flesch-Kincaid Grade Level, passive voice ratio |
| `seo_quality_rater.py` | Comprehensive 0–100 SEO score with category breakdowns |
| `content_scrubber.py` | Removes AI watermarks and robotic patterns from generated content |
| `content_scorer.py` | 5-dimension quality score: humanity, specificity, structure, SEO, readability |
| `engagement_analyzer.py` | Content engagement pattern analysis |
| `competitor_gap_analyzer.py` | Identifies content gaps vs. competitors |
| `article_planner.py` | Data-driven article outline generation |
| `section_writer.py` | Section-level content guidance |
| `social_research_aggregator.py` | Social media research aggregation |
| `trust_signal_analyzer.py` | Detects testimonials, social proof, risk reversals in content |

## Key Files — CRO / Landing Pages

| File | Description |
|------|-------------|
| `above_fold_analyzer.py` | Above-the-fold analysis: headline, value prop, CTA, trust signals |
| `cta_analyzer.py` | CTA quality, distribution, and goal alignment scoring |
| `landing_page_scorer.py` | Overall CRO score (0–100) with category breakdowns |
| `landing_performance.py` | Landing page performance tracking via GA4/GSC |
| `cro_checker.py` | CRO best practices checklist validation |

## Key Files — Scoring & Strategy

| File | Description |
|------|-------------|
| `opportunity_scorer.py` | 8-factor weighted scoring: Volume (25%), Position (20%), Intent (20%), Competition (15%), Cluster (10%), CTR (5%), Freshness (5%), Trend (5%) |

## For AI Agents

### Working In This Directory
- All modules are importable: `from data_sources.modules import KeywordAnalyzer, OpportunityScorer`
- Each module has a `if __name__ == '__main__':` block for direct execution/testing
- All modules load credentials via `load_dotenv('data_sources/config/.env')`
- Modules gracefully degrade — they return empty results with warnings when APIs are not configured

### Import Pattern (in root scripts)
```python
import sys
sys.path.insert(0, 'data_sources/modules')
# OR
from data_sources.modules import DataAggregator  # when pip install is used
```

### Common Patterns
- Each module defines a main class (e.g., `class KeywordAnalyzer`)
- Constructor loads env vars and initializes API clients (with try/except fallback)
- Return types are documented with type annotations
- Use `dataclasses` or `NamedTuple` for structured return values

## Dependencies

### Internal
- Scripts in repo root (`research_*.py`, `seo_*.py`) import from here
- `data_aggregator.py` is the hub — it imports all individual API clients

### External
- `google-analytics-data`, `google-auth` — GA4
- `google-search-console` — GSC
- `dataforseo` — SERP API
- `nltk`, `scikit-learn` — NLP and clustering
- `textstat` — Readability
- `beautifulsoup4`, `lxml` — HTML parsing
- `requests` — HTTP
- `python-dotenv` — Env loading

<!-- MANUAL: -->
