# Research playbook: connectors and calls

Every call below is read-only. Load deferred MCP tools with `ToolSearch` before the first call,
searching by tool-name suffix (the prefix differs between claude.ai, Claude Desktop and Claude
Code). The tool names are **examples** from common connectors; use whatever equivalent the
config lists. If a connector is unavailable, write it under "Unavailable connectors" in
`research.md` and continue with the others: never replace it with estimated figures.

## Markets

Taken from `locales` in the config. Common DataForSEO codes:

| Lang | Market | `location_code` | `language_code` |
|---|---|---|---|
| fr | France | 2250 | fr |
| en | United States | 2840 | en |
| en | United Kingdom | 2826 | en |
| es | Spain | 2724 | es |
| de | Germany | 2276 | de |

ICP: read `<icp>` from the config. A consumer query unrelated to the ICP's problems is not worth
an article, even with volume.

## 1. Search Console (e.g. `*search_analytics`, `*detect_quick_wins`, `*index_inspect`)

Property: `<search_console_property>`.

- Search analytics: last 90 days, dimensions `query,page`, filter `query contains <term>`. For
  the inventory (which page ranks, position, cannibalisation) and long-tail queries.
- Quick wins: pages in positions 5–20 with impressions, candidates for an update rather than a
  new article.
- After publication: URL inspection on the production URL.

## 2. Keyword and SERP data (e.g. DataForSEO `*api_request`)

Check an endpoint with the provider's docs tool when unsure. Paid per call: single `live`
calls, 1 to 3 seeds per language.

| Need | DataForSEO endpoint | Key params |
|---|---|---|
| Volumes for a list | `keywords_data/google_ads/search_volume/live` | `keywords[]`, `location_code`, `language_code` |
| Ideas and related queries | `dataforseo_labs/google/keyword_ideas/live` or `related_keywords/live` | seed `keywords[]`, `limit` 100, volume > 20 |
| Intent | `dataforseo_labs/google/search_intent/live` | `keywords[]` |
| Difficulty | `dataforseo_labs/google/bulk_keyword_difficulty/live` | `keywords[]` |
| SERP, PAA, AI Overview | `serp/google/organic/live/advanced` | `keyword`, `depth` 10, `people_also_ask_click_depth` 1 |
| Competitor page content | `on_page/content_parsing/live` | `url` |
| What a competitor ranks for | `dataforseo_labs/google/ranked_keywords/live` | `target` (domain) |
| AI mentions (AI Overview, ChatGPT) | `ai_optimization/llm_mentions/search_mentions/live` | `target` keyword or domain, `platform` |
| An assistant's answer to a prompt | `ai_optimization/chat_gpt/llm_responses/live` (also `claude`, `gemini`, `perplexity`) | `user_prompt`, `web_search` true |
| Demand inside AI assistants | `ai_optimization/ai_keyword_data/keywords_search_volume/live` | `keywords[]` |

Keep from the SERP: result types (AI Overview, PAA, video, Shopping), winning format (guide,
list, comparison, definition), length and H2s of the top 3, what none of them covers.

Other providers (Ahrefs, Semrush, Similarweb…) work the same way: volumes, intent, difficulty,
SERP features.

## 3. Paid search terms (e.g. Google Ads `*search_search`, `*customers_list_accessible_customers`)

Usually no Keyword Planner via connector (volumes come from step 2). Use: real search terms
that spent and converted.

1. List accessible customers for the `customer_id`.
2. Read resource metadata for `search_term_view` before writing fields.
3. Typical GAQL: `search_term_view.search_term`, `metrics.impressions`, `metrics.clicks`,
   `metrics.conversions`, last 180 days, `search_term_view.search_term LIKE '%<term>%'`, order
   by conversions.

A paid term that converts is a candidate H2, FAQ or title.

## 4. AEO tracker (optional; e.g. `*get_aeo_metrics`, `*manage_aeo_prompts`)

If an AI-visibility tracking tool is connected:

- Summary, tracked prompts, citations and competitors, filtered by language: prompts on the
  topic, brand visibility, cited domains, competitor share of voice.
- Prompt detail: URLs cited for a prompt. Cited pages show the format assistants expect.
- Existing recommendations on the topic.
- Brand voice, if the tool exposes one: note it; `<brand_voice>` stays the reference.

Write to the tracker (add prompts) only after publication, with approval.

## 5. Project prompt panel

`<aeo_prompts_file>` (e.g. `aeo/prompts.json`): reuse prompts on the topic, add 3 to 5 phrased
like a buyer ("which tool to…", "how do I reduce…"). Test them through LLM responses and note:
brand cited or not, competitors cited, sources cited.

## 6. Background research

- Web: `WebSearch` then `WebFetch` on primary sources. Priority: official platform
  documentation, dated announcements, studies with a methodology. No agency blog as the source
  of a fact.
- Books and PDFs provided by the user: read the useful passages (or turn a frequently reused
  book into a skill).
- Internal: `<proof_sources>` (published case studies, approved proof list) and product pages
  (`<product_pages>`) to describe the product without inventing features.

## Output: `<work_dir>/<key>/research.md`

```markdown
# Research: <topic> (<date>)
## Decision: create | update <url> | consolidate
## Queries per language
| Lang | Query | Volume | Intent | KD | Current position | Source |
## SERP (per main language)
Formats, AI Overview (yes/no, cited sources), PAA, missing angle
## AEO
Prompts tested, brand cited?, competitors and domains cited, questions to cover
## Converting paid search terms
## Facts and sources
| Fact | Source (URL) | Access date |
## Usable internal proof
## Unavailable connectors
```
