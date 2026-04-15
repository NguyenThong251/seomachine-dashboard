<!-- Parent: ../AGENTS.md -->
<!-- Generated: 2026-04-15 | Updated: 2026-04-15 -->

# tests

## Purpose
Python test suite for SEO Machine's data source modules and research scripts. Tests verify API resilience, compatibility helpers, and research quick-wins logic.

## Key Files

| File | Description |
|------|-------------|
| `test_dataforseo_resilience.py` | Tests DataForSEO API resilience — retry logic, timeout handling, empty result handling |
| `test_google_analytics_compat.py` | Tests GA4 compatibility helpers and GA page-performance integration |
| `test_research_quick_wins_helpers.py` | Tests helper functions used by `research_quick_wins.py` |

## For AI Agents

### Working In This Directory
- Run tests with `pytest` from the repo root: `pytest tests/`
- Each test file is self-contained and can be run individually
- Tests mock API responses where needed to avoid external dependencies during CI

### Testing Requirements
- All new data source modules should have corresponding tests
- Tests should cover: happy path, empty responses, API errors, and timeout scenarios
- Run `python3 test_dataforseo.py` separately for manual API connectivity checks

### Common Patterns
- Use `pytest` as the test framework (see `rules/python/testing.md`)
- Use `pytest.mark` for test categorization
- Mock external HTTP calls with `unittest.mock` or `responses` library
- Provide fixture data inline rather than relying on external fixtures

## Dependencies

### Internal
- `data_sources/modules/` — all modules under test

### External
- `pytest` — test runner
- `pytest-mock` or `unittest.mock` — mocking
- `responses` or `requests-mock` — HTTP mocking

<!-- MANUAL: -->
