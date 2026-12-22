# Methods notes: company selection, sources and decisions

## Company selection

Candidates came from external evaluators named in a frontier lab system card (Claude) and from announced agreements with OpenAI. Government bodies (UK AISI, US CAISI) were excluded: the funders and buyers fields do not apply to them.

| Company | Group | Type | Why it is in |
| --- | --- | --- | --- |
| Trajectory Labs | service | company | single-page site (tests "not disclosed") |
| Apollo Research | service | company (PBC, previously nonprofit) | similar work to METR with a different legal structure, can take venture money |
| Gray Swan | platform | company | funders and buyers visible |
| Vals AI | platform | company | many independent benchmarks, closest to a "credit score" |
| Transluce | service | nonprofit | clean holdout (replaces METR, see below) |

- The mix was chosen to test the schema on both groups. It is not representative of the market.
- Apollo and Transluce are also building agent products; they are grouped by their model-evaluation offering. Gray Swan is the reverse: a platform that also sells private evaluations. The group label is only for the mix, not an agent output field.

## Fixed URLs (frozen 22 Dec 2026)

| Company | URLs |
| --- | --- |
| Trajectory Labs | https://www.trajectorylabs.com/ (single-page site; all links point to sections of the homepage) |
| Apollo Research | https://www.apolloresearch.ai/about; https://www.apolloresearch.ai/research; https://www.apolloresearch.ai/monitoring/reflections-from-red-teaming-codex-auto-review; https://www.apolloresearch.ai/blog/apollo-research-is-becoming-a-pbc |
| Gray Swan | https://www.grayswan.ai/about; https://www.grayswan.ai/news/gray-swan-announces-series-a; https://www.grayswan.ai/solutions/platform/shade; https://grayswan.ai/hazards/methodology |
| Vals AI | https://www.vals.ai/methodology; https://www.vals.ai/about; https://www.vals.ai/news/series-a; https://www.vals.ai/benchmarks/vals_index |
| Transluce | https://transluce.org/independence-and-transparency-policy; https://transluce.org/eu-ai-office-harmful-manipulation; https://transluce.org/posteriorbench; https://transluce.org/embedded-assessment-pilot-with-openai |

### Rule for the methodology URL

1. A dedicated, standing methodology page linked from the main navigation, if one exists (Vals, Gray Swan).
2. Otherwise, the most recent post in the research or blog listing that is an HTML page (not a PDF).
3. Either way: under 50,000 characters and at least 1,000 characters when fetched; otherwise the next most recent qualifying post.
4. No condition on mentioning labs.

This rule was settled after two earlier rules were tried and dropped (most recent report; most recent update mentioning a lab), each chosen after seeing the candidates. The lab condition would have tilted the lab access field towards pre-deployment. Recorded as an example of the "garden of forking paths": choosing evidence after seeing the options.

### Fetch check

Every URL was fetched with the same code the agent uses (requests + BeautifulSoup, visible text only) and its length checked before labelling. All returned real text. One page was dropped: METR's frontier risk report (593,918 characters, about 150,000 tokens), too long for the model input, the cost and a fair baseline. One Gray Swan research post returned 108 characters (JavaScript-rendered) and was replaced under the rule.

## METR replaced by Transluce

The labelling rules were adjusted after reading METR's about page (its funding section), so METR could no longer test the agent fairly: its agreement would flatter the agent. METR was removed and replaced by Transluce, a nonprofit service evaluator that keeps the mix. METR's frozen URLs are kept for a possible check run: metr.org/about; metr.org/risk-assessment; metr.org/blog/2026-10-14-our-approach-to-risk-assessment; metr.org/blog/2026-12-17-hawk.

## Holdout discipline

1. Test for any rule change: would it be needed even if this company did not exist?
2. Rules frozen before reading the holdout companies' pages.
3. Gaps found while labelling are noted, not fixed mid-baseline. An unavoidable change is logged and the companies already done are relabelled.

## Baseline method

- Labelled by hand, blind (no agent run before the baseline was committed), from the fixed URLs only, by company.
- Each page read once, then a keyword sweep per field. Every empty field set to "not disclosed".
- Exact quotes copied from the pages.
- Evidence visible only as an image (logos) marked "image only": the agent reads text only.

## Known limits

- Links are not followed; content behind collapsed sections may or may not be in the fetched text.
- Evidence in labs' own documents (system cards) is outside the fixed URLs and recorded only as "found elsewhere".
- Entity matching: a search for "Braintrust" first returned an unrelated company at braintrust.com (the evals company is braintrust.dev). A case to test the agent on later.
