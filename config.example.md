# seo-aeo-article configuration (example)

Copy this file to your project as `seo-aeo-article.config.md` (root) or
`.claude/seo-aeo-article.config.md`, then fill in the values. Leave a value empty to skip the
step that uses it. The skill reads this file at the start of every run.

```yaml
brand_name: "YourBrand"            # exact spelling, used in copy and checks
site:
  prod_url: "https://www.example.com"
  staging_url: "https://staging.example.com"   # preview environment, optional
  blog_path: "blog"                 # /<lang>/<blog_path>/<slug>
  dev_command: "npm run dev"
  dev_url: "http://localhost:3000"

locales:                            # one entry per published language
  - lang: en
    market: "United States"
    location_code: 2840            # DataForSEO codes, if you use it
    language_code: en
  - lang: fr
    market: "France"
    location_code: 2250
    language_code: fr

icp: "Who the articles are for, and which problems are in scope."

content:
  cms: "git-markdown"               # git-markdown | headless (Contentful, Sanity…) | wordpress | other
  content_dir: "content/blog"       # files at <content_dir>/<lang>/<slug>.md
  cover_dir: "public/images/blog"
  work_dir: "docs/articles"         # research.md, brief.md, log.md per article
  seo_notes_dir: "docs/seo"         # optional: opportunity analyses, pillars
  authors: ["jane-doe"]
  allowed_tags: ["guides", "seo"]
  frontmatter_map:                  # generic name -> your schema's name
    tags: tags
    draft: draft
    translationKey: translationKey
  redirects: "frontmatter aliases"  # or a redirects file path

slugs:
  rule: "lowercase ASCII, hyphens, 3-6 words, built on each language's main query, no year"

voice:
  brand_voice: ".claude/skills/brand-voice/SKILL.md"   # skill name or file path; empty = none
  comparison_policy: "docs/voice/comparisons.md"        # optional
  model_articles: ["content/blog/en/some-pillar.md"]

proof:
  proof_sources: ["content/case-studies/", "docs/approved-proof.md"]
  product_pages: ["src/pages/product/"]
  aeo_prompts_file: "aeo/prompts.json"

commands:                           # all optional; the skill falls back to manual steps
  scaffold_command: ""
  lint_command: ""
  link_check_command: ""
  cover_command: ""
  wait_for_preview_command: ""
  publish_status_command: ""
  publish_command: ""               # e.g. merge staging -> main, CMS publish, deploy script

git:
  staging_branch: "staging"
  prod_branch: "main"

connectors:                         # all optional: "skip if absent"
  search_console:
    property: "sc-domain:example.com"
    tools: ["search_analytics", "detect_quick_wins", "index_inspect"]
  keyword_data:                     # e.g. DataForSEO, Ahrefs, Semrush
    tools: ["api_request"]
  ads:                              # e.g. Google Ads (search term report)
    tools: ["search_search", "customers_list_accessible_customers"]
  analytics:                        # e.g. GA4
    tools: ["run_report"]
  aeo_tracker:                      # any AI-visibility tracker
    tools: []
  on_missing: "skip"                # note it in research.md and continue, never estimate
```

## Behaviour when a connector is absent

The skill searches for each tool by name suffix. If it is not found, or asks for
authentication, the step is skipped, the gap is written under "Unavailable connectors" in
`research.md`, and the pipeline continues. No figure is ever estimated to fill the gap.

## Human checkpoints (not configurable)

1. Brief approval before drafting.
2. Preview/staging review before switching the article to published.
3. Explicit go before production.

Nothing is committed, pushed or published without an explicit yes in the conversation.
