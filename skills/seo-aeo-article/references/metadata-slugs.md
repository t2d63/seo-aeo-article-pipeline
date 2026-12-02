# Frontmatter, slugs, tags, cover

Your schema lives in your CMS or content config. Map the generic fields below to your own
names with `frontmatter_map` in the config; drop fields your template does not use.

## Typical frontmatter

```yaml
---
title: "Google PLA: the complete guide for retailers"
date: "2026-11-10T08:00:00.000Z"
updated: "2026-12-01T08:00:00.000Z"   # only for an editorial update
author: "<author-slug>"
cover: "<cover_dir>/<key>-en.png"
seoTitle: "Google PLA guide 2026 for e-commerce"
seoDescription: "…"
tldr: "…"
highlights: ["…", "…", "…"]
howToSteps:                            # tutorials only
  - name: "…"
    text: "…"
tags: ["shopping-ads", "product-feed"]
translationKey: "<key>"
draft: true
---
```

## Rules

| Field | Rule |
|---|---|
| `title` | Page H1. Main query first, clear promise, ≤ 75 chars. |
| `seoTitle` | ≤ 60 chars. Main query on the left. Do not append the brand if the layout already does. |
| `seoDescription` | 120 to 155 chars. Answers the intent and gives a reason to click. |
| `date` | ISO. Does not change on update. |
| `updated` | Set on every substantial revision (schema.org `dateModified`). |
| `author` | An existing author slug from `<authors>`. |
| `tags` | From `<allowed_tags>`. 1 to 3. |
| `translationKey` | Required on new articles. Same value in every language, kebab-case. It links the localised slugs in hreflang; without it, different slugs become competing pages. |
| `hidden` (or equivalent) | On a language you do not publish, if the file exists. |
| `draft` | `true` until the preview review. A draft should be noindex and out of listings. |

## Slugs

- File name = URL slug (e.g. `<content_dir>/<lang>/<slug>.md` → `/<lang>/<blog_path>/<slug>`),
  unless your CMS stores slugs elsewhere.
- Lowercase ASCII, single hyphens, no accents, no unnecessary stop words, 3 to 6 words.
- Built on **the language's own** main query (`guide-google-pla` FR, `google-pla-guide` EN,
  `guia-google-pla` ES). Transliterate accents (`guía` → `guia`).
- Check hreflang on the local build or in production: each version lists every language URL
  plus `x-default`. Staging and drafts are usually noindex and emit no hreflang: that is normal.
- No year in the slug (put the year in the title and keep the content updated).
- Never rename the slug of a published article. If unavoidable: keep the `translationKey`,
  rename, and add a 301 from the old URL (aliases or redirects file, per `<redirects>`).
- Check that no file already exists before creating one.

## Cover

- **Image montage banner** preferred over a text-only card: short title, eyebrow
  (theme · format), an interface screenshot and 1 to 3 square visuals already published on the
  site or generated. Real PNG/JPEG/WebP at the size your template expects (e.g. 1600×900).
- **Comparison, listicle or "best tools"**: a logo-tile banner instead of the montage: logos of
  the tools in article order, your brand last with an accent border. Use real SVG/PNG logos from
  each tool's official site; open the result: every logo legible, none left as a black or empty
  box.
- One cover per language (localised title). Short title (≤ 8 words), may differ from the
  `seoTitle`.
- Open the image to check line breaks and legibility before committing.
- Encode files for real in the format of their extension: servers sending
  `X-Content-Type-Options: nosniff` will refuse a PNG named `.jpg`.
