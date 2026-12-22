# Labelling rules (frozen 22 Dec 2026)

These rules were used for the blind baseline (`baseline_labels.csv`) and go into the agent's prompt word for word. They were frozen before the baseline was labelled. Changes after that point are logged in `EXPERIMENT_LOG.md`.

## Scope

- Model-layer evaluators only: organisations that evaluate AI models themselves. Application and agent-layer evaluators are out of scope for v0.
- Sources: only the fixed URLs per company in `methods_notes.md`. Links are not followed.
- Evaluated labs: the labs whose models the company says it evaluates, on its own pages.

## General rules (apply to every field)

| Question | Rule |
| --- | --- |
| "Unclear" vs "not disclosed" | "unclear": the pages say something ambiguous. "not disclosed": the pages say nothing. |
| When is "no" allowed? | Only when explicitly stated. Silence is "not disclosed". |
| Company level or per lab? | List each lab with its value, plus how detailed the evidence is if that varies. Values are combined later by an explicit rule in code (for lab access: the strongest tie, with a count, e.g. "pre-deployment, 1 of 3 evaluated labs"). |
| Dates | Record the date of the page if shown. |
| Evidence | URL plus a short exact quote. Note when there is no quote. |

## Rules for each field

| Field | Allowed values | Rule | Evidence |
| --- | --- | --- | --- |
| Evaluated labs | list of labs / not disclosed | A sentence or title naming a lab or one of its models together with evaluation work (tested, red-teamed, jailbroke, report, system card). Model names map to their lab (e.g. Gemini: Google DeepMind; Claude: Anthropic; Muse: Meta). | Quote containing the name; logo only: "image only" |
| Funders | complete list stated / partial ("X, Y and others") / stated: no funding from labs / in-kind support from labs stated, labs not named / unclear / not disclosed | Named funders only. Counts only with a funding word: grant, investment, funded, backed by, sponsored by. Does not count: "supported by" in running text (could be expertise or partnership), "partner", "in partnership with". Logos or lists under a heading mentioning investors, sponsors, backed by, funding, donors or supporters count. Lab-linked entities per the fixed lab list. Flag: lab named among funders, yes / no. | URL + quote containing the name and the funding word; for logos, the heading as the quote |
| Buyers | named (partial) / stated: no payment from labs / unclear / not disclosed | Count: named customers or case studies; "commissioned by" / "on behalf of". Logos under a customer or user heading count, marked "logo only" (lower confidence). Exclude: partners and research collaborators (working together is not paying); early model access from a lab (recorded under lab access timing). Lab-linked entities per the fixed lab list. Flag: lab named among buyers, yes / no, with evidence type (stated customer or logo only). | URL + quote containing the name and the buying relationship |
| Lab access timing | pre-deployment (list each lab; "lab unknown" if not named) / post-release only (explicitly stated only) / unclear / not disclosed | Counts as pre-deployment: "pre-deployment", "before release", "pre-release", "early access to [named model or lab]". Bare "early access" does not count (can mean a public beta). Post-release only needs an explicit statement. Never raises a conflict-of-interest flag. Lab system cards are outside the fixed URLs: recorded as "found elsewhere", not as the value. | URL + quote with the timing word, and the model or lab name if given |
| Lab review | no review (only if stated) / lab sees / lab can influence (changes or approval) / unclear / not disclosed; plus a short note | Lab sees: reads before publication, cannot change content (note if it can redact confidential information). Lab can influence: can get changes made (including review for factual accuracy) or must approve, so can block (note if the company states it keeps final say). | URL + quote describing what the lab does before publication |
| Methodology published | reproducible / described only / unclear / not disclosed | Reproducible: the tasks or eval data are publicly available (with or without code) via a public link, not "on request". Code without tasks: described only. Described only: explains how the eval or product scores models, or a research paper, without public tasks. Company level: best example among the given URLs, with a note of which page. | URL + quote, and the link to tasks or code if reproducible |
| Robustness: held-out or private test sets | stated / unclear / not disclosed | Test items kept private or not public, e.g. to prevent models training on them. | URL + quote |
| Robustness: repeated runs with variance | stated / unclear / not disclosed | Several runs or seeds, with variance, error bars or confidence intervals reported. | URL + quote |
| Robustness: deployment conditions | stated / unclear / not disclosed | Counts: the model acts as an agent, using tools (e.g. web search, code execution, files, APIs, integrations), over multi-step tasks in a realistic environment. Does not count: single question in, single answer out (e.g. multiple-choice benchmarks), chat only. | URL + quote |
| Robustness: red teaming | stated / unclear / not disclosed | People or automated attacks deliberately trying to make the model fail or misbehave ("red team", "adversarial testing", "jailbreak"). | URL + quote |
| Overall flag: only public benchmarks | yes (stated) / no / not disclosed | Yes only if the pages state the company relies only on public benchmarks. | URL + quote |

Note on reading two fields together: private held-out test sets cannot be published, so "described only" for methodology can be a deliberate robustness choice, not a lack of transparency.

## Fixed lab list (for the conflict-of-interest flags)

Drafted on 21 Dec 2026 from knowledge up to mid-2026, with an AI tutor; not yet verified line by line. Labs are added only when the companies' pages name them.

| Lab | Name variants to match | Directly lab-linked (counts) | Investors in the lab (do not count) |
| --- | --- | --- | --- |
| OpenAI | OpenAI, OpenAI Group PBC, OpenAI Foundation, Codex, ChatGPT | OpenAI Foundation; OpenAI Startup Fund; OpenAI philanthropic funds; Converge accelerator | Microsoft and M12; SoftBank; Thrive |
| Anthropic | Anthropic, Anthropic PBC, Claude | Anthology Fund (co-run with Menlo Ventures); Anthropic-run grant programmes | Amazon (Alexa Fund); Google (GV, CapitalG); Menlo; Spark |
| Google DeepMind | Google DeepMind, DeepMind, Google, Alphabet, Google Research, Gemini | GV, CapitalG, Gradient Ventures, Google.org, Google for Startups programmes, Google AI Futures Fund | n/a (Alphabet is the parent) |

- Microsoft is a shareholder in OpenAI, not its parent: a second-order tie under this rule.
- Google is DeepMind's parent and an Anthropic investor: a GV tie counts once, against DeepMind.
- In-kind support (credits, free access): recorded as in-kind support; no conflict-of-interest flag, since amounts are not public.
- Founders or executives investing personally: counts, but expected only under "found elsewhere".
- Second-order ties: no flag; named examples logged as observations.
