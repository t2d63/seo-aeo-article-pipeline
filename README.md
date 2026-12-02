# SEO / AEO article pipeline for Claude Code

[English](#english) · [Français](#français)

## English

A Claude Code skill and two sub-agents that take a blog article from topic to production,
optimised for search engines (SEO) and for AI answers (AEO / GEO: ChatGPT, AI Overviews,
Perplexity, Claude…).

### What it does

16 steps in 6 phases, each writing its output to a per-article folder so a human or another
session can resume:

| Phase | What happens |
|---|---|
| A. Framing | Start from a query, a source document, a loose idea or AI-visibility recommendations. Inventory existing content, detect cannibalisation, decide: create, update or consolidate. |
| B. Research | `article-researcher` agent: keywords per market, SERP and People Also Ask, AI Overview, AI-assistant answers to buyer prompts, primary sources with dates. |
| C. Brief | Localised slugs, outline where every H2 answers a question, FAQ, proof, internal links. **Checkpoint 1: brief approval.** |
| D. Drafting | First draft, brand-voice pass, anti-AI-tics pass, localisation (not translation), `article-fact-checker` agent. |
| E. Metadata | SEO title, description, TL;DR, highlights, HowTo, cover, lint and link checks, local preview. |
| F. Publishing | Draft on staging/preview, **checkpoint 2: review**, publish on preview, **checkpoint 3: production go**, then URL inspection, inbound links, AEO prompts to track, D+28 review. |

### Install

Copy the folders into your Claude Code config, either per user or per project:

```bash
# per user (all projects)
cp -r skills/seo-aeo-article ~/.claude/skills/
cp agents/*.md ~/.claude/agents/

# per project
cp -r skills/seo-aeo-article <your-repo>/.claude/skills/
cp agents/*.md <your-repo>/.claude/agents/
```

Then run `/seo-aeo-article` or ask Claude to "write an SEO article about …".

### Configure

Copy `config.example.md` to `seo-aeo-article.config.md` at your project root (or in
`.claude/`) and fill in: content directory, locales and markets, CMS type, slug rules,
brand-voice file or skill, proof sources, optional commands (scaffold, lint, cover, publish)
and optional connectors.

Connectors are all optional (Search Console, DataForSEO or another keyword provider, Google
Ads, GA4, an AI-visibility tracker). A missing connector is noted in `research.md` and the
pipeline continues; it never fills the gap with estimates.

### Human checkpoints

1. **Brief approval** before any drafting.
2. **Staging / preview review** before the article is switched to published.
3. **Production go** before anything ships.

Nothing is committed, pushed or published without an explicit yes in the conversation. Writes
to external tools (trackers, Search Console, ads accounts) are always asked first.

### License

MIT, see [LICENSE](LICENSE).

---

## Français

Une skill Claude Code et deux sous-agents qui mènent un article de blog du sujet à la
production, optimisé pour les moteurs de recherche (SEO) et pour les réponses des IA (AEO / GEO :
ChatGPT, AI Overviews, Perplexity, Claude…).

### Ce que ça fait

16 étapes en 6 phases. Chaque phase écrit sa sortie dans un dossier par article, pour qu'un
humain ou une autre session puisse reprendre :

| Phase | Contenu |
|---|---|
| A. Cadrage | Partir d'une requête, d'une source, d'une idée en vrac ou de recommandations de visibilité IA. Inventaire de l'existant, cannibalisation, décision : créer, mettre à jour ou consolider. |
| B. Recherche | Agent `article-researcher` : mots-clés par marché, SERP et « Autres questions posées », AI Overview, réponses des assistants IA à des prompts acheteurs, sources primaires datées. |
| C. Brief | Slugs localisés, plan où chaque H2 répond à une question, FAQ, preuves, maillage. **Arrêt 1 : validation du brief.** |
| D. Rédaction | Premier jet, passe voix de marque, passe anti-tics IA, localisation (pas de traduction littérale), agent `article-fact-checker`. |
| E. Métadonnées | Titre SEO, description, TL;DR, highlights, HowTo, vignette, lint et liens, aperçu local. |
| F. Publication | Brouillon en préprod, **arrêt 2 : relecture**, passage en publié, **arrêt 3 : feu vert prod**, puis inspection d'URL, liens entrants, prompts AEO à suivre, revue à J+28. |

### Installation

Copier les dossiers dans la configuration Claude Code, au niveau utilisateur ou projet :

```bash
# niveau utilisateur (tous les projets)
cp -r skills/seo-aeo-article ~/.claude/skills/
cp agents/*.md ~/.claude/agents/

# niveau projet
cp -r skills/seo-aeo-article <votre-repo>/.claude/skills/
cp agents/*.md <votre-repo>/.claude/agents/
```

Puis lancer `/seo-aeo-article` ou demander à Claude « écris un article SEO sur … ».

### Configuration

Copier `config.example.md` en `seo-aeo-article.config.md` à la racine du projet (ou dans
`.claude/`) et renseigner : dossier de contenu, langues et marchés, type de CMS, règles de slug,
fichier ou skill de voix de marque, sources de preuves, commandes optionnelles (scaffold, lint,
vignette, publication) et connecteurs optionnels.

Tous les connecteurs sont optionnels (Search Console, DataForSEO ou autre fournisseur de
mots-clés, Google Ads, GA4, outil de suivi de visibilité IA). Un connecteur absent est noté dans
`research.md` et le pipeline continue, sans jamais combler le manque par des estimations.

### Arrêts humains

1. **Validation du brief** avant toute rédaction.
2. **Relecture en préprod** avant de passer l'article en publié.
3. **Feu vert production** avant toute mise en ligne.

Rien n'est commité, poussé ni publié sans un oui explicite dans la conversation. Toute écriture
dans un outil externe (suivi IA, Search Console, compte Ads) est demandée avant.

### Licence

MIT, voir [LICENSE](LICENSE).
