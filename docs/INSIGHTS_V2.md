# Insights V2 — initial implementation

Homepage markup and art unchanged. New CSS is scoped to .insights-v2. Existing Compare and Activity views remain in place.

Implemented: six report sections, light/dark tokens, responsive layout, repository search and filters, 30/90/365-day push recency, coverage panel, repository/event deduplication, explicit event ceiling, fork denominator, missing-data score handling, Gemini primary-language allowlist and valid JSON input budget.

Pending: calibrated score, evidence coverage, manifest/README inspection, language-byte analysis, long-range public contribution data, chart labels and factual validation of free-text AI claims. For future changes, run `npm run check` and browser regression at 320/375/768/1440px in both themes before release. This document records the initial implementation milestone, not a claim of completed browser or live API validation.
