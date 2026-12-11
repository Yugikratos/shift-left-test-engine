# Development Notes

Notes carried over from earlier working files, kept here for context.

## Phase status

| Phase | Scope | Status |
|---|---|---|
| 1 | Fix POC bugs, end-to-end 4-agent pipeline | Complete |
| 1.5 | Code quality, CI, tests (62 tests, GitHub Actions) | Complete |
| 2 | Map POC components to an enterprise ETL / data-warehouse stack | In progress |

Phase 2 progress is tracked in the "Enterprise stack mapping" table in the [README](../README.md).

## Notable bugs fixed

1. **Table deduplication.** The profiling agent treated `STG_BUSINESS_ENTITY` and
   `stg_business_entity` as separate tables because of case sensitivity. Fixed by
   normalizing table names to uppercase at ingestion.
2. **Masking quality.** Every PII field originally received a generic token
   (`1 MASKED ST`, `PERSON_0001`). `masking_agent.py` now routes by field type:
   - `name` / `nm` → `fake.name()`
   - `street` / `addr` → `fake.street_address()`
   - `city` / `cty` → `fake.city()`
   - `state` / `st_abbr` → `fake.state_abbr()`
   - `zip` / `postal` → `fake.zipcode()`

   Referential consistency is kept with a per-field-type cache, so the same input
   always masks to the same output.

## Reference demo output (clean run, rule-based mode)

| Metric | Value |
|---|---|
| Tables profiled | 3 |
| Fields analyzed | 130 |
| PII fields detected | 36 |
| Relationships mapped | 30 |
| Rows extracted | 150 |
| Values masked | 1,644 |
| Rows provisioned | 150 |
| Validation checks | 27/27 passed |

## Local development tips

- Python 3.10+ is supported; on very new Python versions install with
  `pip install -r requirements.txt --prefer-binary` to avoid C-extension builds.
- The engine runs fully without an LLM key (rule-based fallback). Set
  `ANTHROPIC_API_KEY`, or `LLM_PROVIDER=BEDROCK` plus `AWS_DEFAULT_REGION`, to enable LLM profiling.
