# Drafting: SEO / AEO structure, voice, localisation

Models to imitate: `<model_articles>` from the config (e.g. one pillar, one honest comparison).

## Skill chain

1. Optional drafting skill (e.g. `/draft-content`): first draft in blog format from the brief.
2. `<brand_voice>`: full rewrite in the house voice (mandatory if configured; it wins).
3. Optional anti-AI-tics pass (e.g. `humanizer`, `stop-slop`), without changing substance.
4. `<lint_command>` flags what is left (tics, dashes, lengths), if configured.

If an optional skill is not installed, note it in `<work_dir>/<key>/log.md` and continue: draft
straight from the brief and this reference, then the brand-voice pass.

## Structure

- No H1 in the body (the `title` is the H1). Body in `##` / `###`.
- **Opening**: the reader's concrete situation, then what the article covers. No "In a world
  where…".
- **Every H2 answers a question**, and the first paragraph under it gives the answer in 40 to 80
  words, self-contained (quotable without the rest of the page). Detail comes after.
- **Definitions**: "X is…" in one sentence at the first occurrence of a key term.
- **Tables** for any comparison (tools, formats, channels); **numbered lists** for steps; a
  checklist at the end of a how-to.
- **Dated, attributed facts**: "according to Google's documentation (accessed November 2026)",
  linked to the primary source. Separate what is documented, observed, and our reading.
- **Named entities** in full at first mention (Google Merchant Center, Performance Max…).
- **FAQ** at the end: `## FAQ` then `### Question?`, 5 to 8 questions, 40 to 80-word answers
  that stand alone.
- **Final CTA**: one paragraph, one link to the product or conversion page, descriptive anchor.
- Length: that of the competitors who rank, no more. Pillar 2,500 to 3,500 words, focused
  article 1,200 to 2,000.

## AEO frontmatter fields

- `tldr`: the answer to the main query in 40 to 60 words, no "in this article".
- `highlights`: 3 to 5 facts or conclusions, one sentence each, not repeating the `tldr`.
- `howToSteps`: tutorials only; 3 to 8 steps, `name` in the imperative, `text` in 1–2 sentences.
- Structured data your template should emit: `BlogPosting` and `BreadcrumbList` always,
  `HowTo` from `howToSteps`, `FAQPage` from the FAQ section. Check how your template detects
  the FAQ (heading name, question format) and write it that way.

## Internal links

- 3 to 8 links in the text, to pages in the same language.
- At least one link to the product page of the topic and one to the main conversion page.
- Descriptive anchors ("product feed optimisation tool"), never "click here".
- Link to the cluster pillar if one exists.

## Proof

Only published results from `<proof_sources>`, always with the customer name and context
("Customer X: +32% ROAS on a 50/50 A/B test of the catalogue"). In a comparison: disclosure at
the top, your own limits written down, competitor facts from their official sites with a date.

## Localisation

- Query, slug, title and examples specific to each market (phase B research).
- Local sources when they exist (local-language platform help pages, local announcements).
- Typography: FR non-breaking space before `: ; ? !` and « » quotes; ES `¿ ¡`; EN straight or
  curly quotes per house style; DE „ " quotes.
- Local formats for amounts and dates. Same facts, same outline, same `translationKey`.
- A language with no market interest: do not create the file rather than translate it.
