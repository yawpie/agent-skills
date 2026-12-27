# Visibility measurement protocol

Define a repeatable baseline before changes and reuse it after deployment, allowing for recrawl/indexing delay.

1. Choose a bounded query budget by audit mode: quick 3–5 representative queries on 1–2 relevant available surfaces; full 10–20 across relevant intents/surfaces unless scope requires otherwise; pre-launch define the baseline/retest without querying protected staging content. Include branded, non-branded category, specific informational questions, comparison/decision and local queries where appropriate. Select genuine audience intents and expected verifiable facts/URLs. Avoid questions leading the model to cite the target domain; branded and unbranded results must be separate.
2. For each available engine/surface, explicitly enable web search where applicable. Record date/time, surface/model if exposed, language/region, query text, search mode and session/personalization context. Use comparable fresh sessions. Quick: one observation per query/surface; expand only if important or anomalous. Full: repeat selected queries (e.g. three times) when useful to quantify variability, within budget; respect rate limits and access. Record actual sample size and do not compare unequal cohorts as equivalent.
3. Record only actual observed answers. For each run capture whether an AI answer appeared, target brand mentioned, target URL cited, cited URL resolves, claim supported by cited content, other sources, and expected answer correctness. A mention without supporting citation is not a citation. No AI answer and inaccessible/unavailable run are separate states.
4. Report counts and denominators, stratified by surface and query intent:
   - Citation rate = runs with a visible citation to a target-domain URL / valid AI-answer runs.
   - Mention rate = runs mentioning target entity / valid AI-answer runs.
   - Factual accuracy = supported correct target-related claims / evaluated target-related claims (state evaluation rubric).
   - Also report how many attempted runs produced AI answers, and unavailable/untested counts. A zero denominator is N/A.
5. Where authorized, record index coverage, search impressions/clicks, actual referral sessions and provider-reported AI citations with date windows and metric definitions. Inspect genuine crawler logs only with permission; distinguish verified identity from spoofed agents. Search Console and ordinary search impressions are not universal AI citation metrics.
6. After deployment verify technical outcomes first, then rerun same query set and compare comparable time windows. Report changes, variability, and confounders (recrawl lag, model updates, geography, content updates, competitors). Do not claim causation from a small uncontrolled before/after sample.

Suggested evidence table:

| Run | Date | Surface / locale | Query | AI answer? | Mention? | Citation URL(s) | Claim accuracy / evidence | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

Use ordinary search or site: queries for discovery hints only, never as definitive index coverage. If live AI surfaces or owner metrics are unavailable, provide the exact query set and test procedure with Not tested status; never substitute your own generated answer as measured engine output.
