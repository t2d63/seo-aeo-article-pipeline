---
name: seo-aeo-article
description: Produce a blog article end to end, optimised for SEO and for AI answers (AEO/GEO), from research to production, with three human checkpoints. Use when asked to write, plan, refresh or publish a blog article, guide, comparison or pillar page, or to run the "SEO/AEO article" pipeline (inventory, keyword and SERP research, AI-answer audit, brief, drafting in the brand voice, localisation, fact-check, slugs and metadata, cover, staging review, publish).
---

# SEO / AEO article: from topic to production

A 16-step pipeline grouped into 6 phases. Every phase writes its output to
`<work_dir>/<translationKey>/` so a human (or another session) can pick it up.
Three **human checkpoints** block the pipeline: brief approval, preview/staging review,
production go.

Before starting, read the project configuration (`seo-aeo-article.config.md` or `.yaml` at the
project root, or `.claude/seo-aeo-article.config.md`; see `config.example.md` in this repo).
Every `<placeholder>` below refers to a config key. If no config exists, ask the user for the
missing values in one grouped question and offer to save them as a config file.

Load the references only when the phase needs them:

| Reference | Phase |
|---|---|
| `references/research-playbook.md` | Research: connectors, endpoints, parameters, output format |
| `references/brief-template.md` | Brief |
| `references/writing-aeo.md` | Drafting, AEO structure, localisation, proof |
| `references/metadata-slugs.md` | Frontmatter, slugs, tags, cover |
| `references/publish.md` | Preview/staging, production, post-publication |

## Phase A. Framing and inventory (5 min)

0. **Starting point.** Four possible inputs; the rest of the pipeline is identical:
   - **A query or topic**: go straight to step 1.
   - **A source** (study, report, article, PDF, URL, webinar transcript): read it in full
     (file dropped in `<work_dir>/_inbox/`, a given path, or a URL), then write
     `<work_dir>/_inbox/<name>-extraction.md`: thesis, 5 to 10 figures with page or paragraph,
     methodology and date, limits. The source becomes proof, never the outline: the article
     answers a real query, and the source feeds it.
   - **A loose idea** (notes, chat message, hunch): restate it as a one-sentence thesis and
     3 to 5 candidate buyer queries or prompts.
   - **AI-visibility recommendations** (if an AEO tracking connector is configured): list open
     recommendations and the tracked prompts where the brand has the lowest visibility. Sort
     each into **new article**, **refresh of an existing URL** (name it), or **off-blog**
     (product page, comparison page, review sites, forums, PR: flag it, do not handle it).
     Keep the first two categories, rank them by prompts covered and buyer intent. The user
     picks one row; its ID and linked prompts go into `brief.md` and become the prompts to
     track after publication.

   For the last three inputs, propose **2 to 3 angles**, each with its likely target query and
   article type, and let the user choose before step 2. Research (phase B) then confirms or
   corrects the query with real volumes. Once the `translationKey` is set, move the extraction
   into `<work_dir>/<key>/`.

1. **Frame** with the user, in a single grouped question if anything is missing: topic or
   target query, markets and languages (from `<locales>`), type (pillar, how-to guide,
   comparison, news, update of an existing article), product or conversion page to support,
   author.
2. **Inventory and cannibalisation.** Before any external research:
   - search existing articles on the topic (`grep -ril "<term>" <content_dir>/<lang>`, titles,
     `translationKey`, tags);
   - read `<seo_notes_dir>` if configured (latest opportunity analysis, designated pillars,
     known cannibalisation);
   - Search Console, if configured (search analytics on the query, `page` dimension): which of
     your URLs already rank, at what position.

   Decide and write down the decision: **create**, **update** (same URL, `updated` field), or
   **consolidate** (one pillar + links). One query = one target page.

## Phase B. Research (delegated)

Launch the `article-researcher` agent with: topic, markets, languages, type, step 2 decision,
`translationKey`. It covers steps 3 to 6 and writes `<work_dir>/<key>/research.md`:

3. **Keywords** per market: keyword volumes, ideas, intent, difficulty (e.g. DataForSEO),
   queries already visible (Search Console), paid search terms that convert (Google Ads search
   term report), if those connectors exist.
4. **SERP and competition**: organic top 10, People Also Ask, AI Overview, structure of the top
   3, missing angle.
5. **AEO audit**: tracked prompts and citations (AEO tracking tool if any), LLM mentions and
   LLM responses on 3 to 5 buyer prompts, the project prompt panel (`<aeo_prompts_file>`).
   Output: the questions to cover, the sources AI assistants cite, where the brand stands.
6. **Background research**: primary sources (official platform documentation, dated studies),
   reference books if provided, authorised internal proof (`<proof_sources>`). Every fact keeps
   its URL and access date.

Do not run the research yourself in parallel: wait for the report, then read it.

## Phase C. Brief → CHECKPOINT 1

7. **Scaffold**: one localised slug per language, built on each market's main keyword (from the
   research), never a translation of another language's slug. All language files share the
   same `translationKey`, which drives hreflang between versions. Example for a Google PLA guide:

   | Lang | Main keyword | Slug |
   |---|---|---|
   | fr | guide google pla | `guide-google-pla` |
   | en | google pla guide | `google-pla-guide` |
   | es | guía google pla | `guia-google-pla` |

   Create the files with `<scaffold_command>` if configured, otherwise by hand, in draft state
   (`draft: true` or your CMS equivalent), plus `<work_dir>/<key>/brief.md` from
   `references/brief-template.md`. Never overwrite an existing file.
8. **Fill the brief** from `research.md`: main and secondary queries per language, intent,
   angle, H2/H3 outline with the question each H2 answers, FAQ, proof, internal links, CTA,
   slugs. **Show the brief and wait for explicit approval.** No drafting before that.

## Phase D. Drafting

9. **Brand voice.** Load `<brand_voice>` (a skill name or a file path; mandatory if configured:
   voice, typography, naming, banned tics). If a connector also exposes a brand voice, read it
   and note differences; in case of conflict, `<brand_voice>` wins. For a comparison or a reply
   to a competitor, also apply `<comparison_policy>` if configured.
10. **First draft** in the priority market's language (optionally with a drafting skill such as
    `/draft-content`, brief as input), then a **full brand-voice pass**, then an anti-AI-tics
    check (e.g. `humanizer` or `stop-slop` if installed). Structure and AEO rules:
    `references/writing-aeo.md`.
11. **Localise** the other languages: no literal translation. Local query from the research,
    local examples and sources, local slug, local typography. Same `translationKey`, same
    outline, same facts.
12. **Fact-check**: launch the `article-fact-checker` agent on the files. Fix or remove every
    claim marked unsourced. No customer figure outside `<proof_sources>`.

## Phase E. Metadata, cover, checks

13. **Frontmatter**: `title`, `seoTitle` (≤ 60), `seoDescription` (120–155), `tldr` (40–60
    words), `highlights` (3–5), `howToSteps` for tutorials, tags, `cover`. Map field names to
    your CMS schema (`<frontmatter_map>`). Rules: `references/metadata-slugs.md`.
14. **Cover**: one per language, localised short title. Use `<cover_command>` or `<cover_tool>`
    if configured (image montage preferred over text-only; logo-tile banner for comparisons and
    tool listicles). Open the image to check it.
15. **Checks**, all green before proposing a commit:
    - `<lint_command>` if configured: 0 errors, warnings fixed or justified;
    - `<link_check_command>` if configured;
    - `<dev_command>` then open `<dev_url>/<lang>/<blog_path>/<slug>` in a browser: rendering,
      TL;DR, highlights, tables, cover, links.

## Phase F. Preview → CHECKPOINT 2 → production → CHECKPOINT 3

16. Follow `references/publish.md`:
    - commit to `<staging_branch>` in draft, **only after explicit approval**, push, wait for
      the preview deploy, then give the preview URL for review (**checkpoint 2**);
    - after review: set the article to published, commit, push, wait for the preview;
    - list everything that would go to production with the article; if anything else is
      pending, list it and ask; otherwise **ask for the production go** (**checkpoint 3**),
      then run `<publish_command>` and check the production URL;
    - post-publication: URL inspection, inbound links from 3 to 5 existing articles, AEO prompts
      to track, dated entry in `<work_dir>/<key>/log.md`.

## Where to run

The full pipeline runs in a **Claude Code** session opened on the site repository: phases E and
F need the shell, git and your deploy tooling. Connectors (Search Console, keyword data, ads,
AEO tracking) must be enabled in that same session. A chat without the repository only covers
phases A to D and connector-based post-publication checks; it cannot write files, commit or
publish.

## Permanent rules

- Never commit, push or publish without explicit approval in the conversation.
- Never invent a figure, quote, feature or customer result.
- Write the brand name exactly as `<brand_name>`. Internal links in the article's language,
  descriptive anchors.
- An update keeps the URL: change the content and `updated`, never the slug of an indexed
  article (otherwise add a 301 redirect).
- Any write to an external tool (AEO tracker, Search Console sitemap, ads account) is asked
  first.
- A missing connector is noted in `research.md` and the pipeline continues without it. Never
  replace missing data with estimates.
