# Emerito: Marketing & Metadata Review

**Date:** 31 Oct 2026 · **Scope:** all 42 built pages (EN + ES), measured against `positioning-seo-strategy-2026.md` and `messaging-copy-system.md`
**Phase 1 of 3:** (1) this review → (2) keyword research → (3) SEO optimization pass. No metadata rewrites are proposed here on purpose: titles and descriptions should be written *from* the keyword research, not before it.

---

## 0. The Palmódromo snippet (resolved)

The Google snippet that mentions sim racing was **not the meta description**. The meta description was clean ("A racing game born on Las Palmas…"). Google ignores the description when it thinks body text answers the query better, and it picked a sentence from the page body: *"Fellow creators have already taken Las Palmas into sim racing… they're friends of the house."* This existed in EN and ES.

- **Done:** sentence removed from `work/palmodromo-medellin.astro` and `es/trabajo/palmodromo-medellin.astro` (rest of the paragraph untouched). Uncommitted.
- **Still needed:** deploy, then "Request indexing" for `/work/palmodromo-medellin/` and `/es/trabajo/palmodromo-medellin/` in Search Console. Until Google re-crawls, the old snippet stays.
- **Lesson for step 3:** Google rewrites snippets when the description doesn't match the query. Every description must contain the words people actually search, or Google will grab body text again. Body copy is public marketing copy too: a search for "sim racing" / "Las Palmas" found no other instances, but a full read of body copy for peer/competitor mentions is still part of phase 3.

---

## 1. Biggest finding: the site has drifted from its own strategy

| | Strategy docs say | Live site says |
|---|---|---|
| Category | "Creative content studio" | **"Creative intelligence platform"** (home `<title>`, description, hero badge, hero paragraph) |
| Home meta title | `Emerito, Creative Content Studio \| Characters & Stories People Remember` | `Creative Intelligence Platform \| Emerito` |
| Home H1 | "We make characters, stories, and worlds people remember." | "Give your message a character people remember." |
| Behavior-change wording | "Never in titles/descriptions" | Present in: Methodology, Case Studies, Insights, Home-pillar copy, contact-form placeholder |
| Money pages | 5 BOFU service pages + industry pages first | **None exist.** No services, industries, pricing or cost pages |

"Creative intelligence platform" is a phrase nobody searches for and it implies software. That is a positioning decision, not a typo, so it needs a deliberate answer (see §5, Q1) before keyword research.

---

## 2. Metadata audit (rendered output of the build)

### Site-wide (`BaseLayout.astro`)
| # | Issue | Severity |
|---|---|---|
| M1 | **No structured data anywhere** (0 JSON-LD blocks). Strategy calls for Organization, Service, VideoObject, Article, FAQ. | High |
| M2 | **hreflang is wrong on every blog post.** EN post → `/es/insights/` (the ES *index*), ES post → `/insights/`. hreflang must point to the equivalent page. 6 translated pairs exist, so each should point to its twin. Google will ignore or misread these. | High |
| M3 | One OG image for all 42 pages (`og-default.png`, 1200×630 OK). Blog posts and projects have their own covers that are not used, so social shares all look identical. | Medium |
| M4 | `og:type` is always `website`. Articles should be `article` (+ `published_time`). | Medium |
| M5 | Title template `{title} \| Emerito` is applied to everything, so titles carry no category keyword. 13 of 42 titles exceed 60 chars (11 blog posts, plus the ES lab and ES craft pages); several are 80-104 chars. | High |
| M6 | 12 of 42 descriptions exceed ~160 chars and truncate (home EN 226, home ES 257, lab ES 210). Blog descriptions are the opposite: 77-106 chars, too thin to sell the click. | Medium |
| M7 | No `twitter:site`, no `theme-color`, no apple-touch-icon / manifest. | Low |
| M8 | Sitemap has no `lastmod`. `/contact/` and `/es/contacto/` are in the sitemap but are unlinked duplicates of the home form (thin pages). | Low |
| M9 | Descriptions with third-party brand names: Zero Risk Zone → "Think **Bluey**, for industrial workers." Same family of risk as the Palmódromo incident: borrowed fame in a snippet, plus trademark exposure. Body copy also uses "**the GTA of Colombia**". | Medium |

### Page by page (EN; ES mirrors have the same patterns)
| Page | Current title | Problem |
|---|---|---|
| `/` | Creative Intelligence Platform | Wrong category, no keyword, no "Medellín"/"animation"/"characters". Description 226 chars, truncates mid-pitch. |
| `/work/` | Work | One word. Wasted. |
| `/work/zero-risk-zone/` | Zero Risk Zone | This is the revenue-relevant project (safety training) but the title is brand-only. No "animated safety training series". |
| `/work/palmodromo-medellin/` | Palmódromo Medellín | Fine as a brand page, but the description doesn't match how people search (see §0). Missing what the audience wants (game status, how to get involved). |
| `/work/bacano-go/`, `/work/home-in-motion/` | brand-only | Same pattern. Home in Motion is a *service* (real estate content) with no commercial keywords. |
| `/team/` | The Studio | Generic. |
| `/methodology/` | Cauce™ Methodology | Fine for brand; description says "behavior-change methodology" (against own rule). |
| `/case-studies/`, `/case-studies/working-safely-at-heights/` | Case Studies / Case Study: … | Case study is the best asset on the site; title and description lead with a question, not the buyer outcome. |
| `/craft/3d-character-process/` | 3D Character Design Process: Concept to Animation | Best-optimised page on the site: topic keyword in title, descriptive meta. Model for the rest. Description is 192 chars though. |
| `/lab/` | The Lab: Quick Content Creation Experiments | Vague; 53 chars OK. |
| `/insights/` | Insights | One word; description says "behavior change". |
| `/contact/` | Contact | Orphan page; "responds within 48 hours" contradicts home's "within one business day". |
| Blog posts (6 EN, 6 ES) | Full article title + `\| Emerito` | Mostly 57-104 chars. "Corporate Foresight…" is 100 chars and will truncate. |

---

## 3. Marketing review

### What works
- **Distinct voice and visual identity.** Pop Studio look, the frog character, "content people remember" is memorable and consistent in nav, footer and hero.
- **Honest copy.** "In development", "Team credit", "Measurement in progress" build trust with sophisticated buyers.
- **Strong proof assets exist:** Zero Risk Zone (live episodes, 47.4% stat in the problem framing), Bacano Go! (LINE NEXT / DOSI, 300,000 NFTs), the 3D character process page.
- Clean URL structure, redirects, sitemap, canonicals, bilingual structure all in place.

### What hurts conversion (ordered by impact)
| # | Finding | Why it matters |
|---|---|---|
| P0-1 | **No service/landing pages.** The strategy's whole acquisition engine (training video production, safety training videos, brand characters, cost pages) is unbuilt. Visitors can only land on a portfolio. | There is nothing to rank for any commercial query. |
| P0-2 | **Case study has no result.** "The results" section reads "Measurement in progress… we'll update when we have field data." Two TODOs in code. | The proof engine is empty at the moment buyers look for it. Interim fix: lead with the 47.4% problem stat, the output (episode live on 3 platforms), or any leading indicator. |
| P0-3 | **Positioning is split four ways:** B2B training/safety, brand characters, a games passion project, real-estate content, plus Medellín industry blog posts. The home never says who it is for. | A buyer from the safety niche and a buyer who wants a mascot see the same page. Strategy intended landing pages to resolve this; they don't exist yet. |
| P1-1 | **"Real, shipped work ✦" badge** sits above a grid that contains an in-development game, a team-credit project and an experiments page. | Contradicts the honest labelling elsewhere. Easy trust leak. |
| P1-2 | **"What do you need made?" cards (8 services) look clickable and aren't.** They have `cursor-pointer` and a custom-cursor hint but no link. | Highest-intent section of the home page goes nowhere. Perfect internal-link slots once service pages exist. |
| P1-3 | **No social proof on home**: no client names, logos, quotes or numbers. The messaging doc planned a "results strip" (still a TODO). Naming policy removes people names, but client/project names and metrics remain usable. | |
| P1-4 | **Home omits Home in Motion**; the work grid shows 5 projects, home shows 4. | Minor. |
| P1-5 | **Anchor `#contacto` (Spanish word) used on every English CTA.** Works but the URL `/#contacto` is visible in the browser and in shares. Rename to `#contact` on EN with a redirect or alias. | Polish. |
| P1-6 | **Contact form copy still reflects the old positioning:** placeholder "What behavior do you want to change?…". Promise inconsistency: "within one business day" vs "within 48 hours". | |
| P2-1 | Footer tagline "Content people remember." is good; footer also says "Hecho en Medellín" on the English site. | Language mixing. |
| P2-2 | Insights are mostly event recaps and industry commentary in "Futuro/Comportamiento" categories: none targets a buyer query (strategy §4 articles 4-12 are unwritten). | Low traffic potential as is. |
| P2-3 | Spanish side still carries older positioning in places (methodology, contact placeholder). Fine while EN-first, but should be queued. | |

---

## 4. What I can and can't do for keyword research

- Ahrefs and Similarweb connectors exist for this workspace but are **not authorized** yet (authorize through `/mcp` if you want real volume/difficulty data). Without them I'd use web search for SERP analysis, competitor titles, and "People also ask" patterns, which is good for intent and wording but gives **no search volume numbers**.
- Starting keyword sets implied by the strategy doc: training video production company, safety training video production, animated training video company, brand character design / mascot animation studio, 3D character animation studio Medellín/Colombia, plus Spanish equivalents (producción de videos de capacitación, animación 3D Medellín, personajes de marca).

---

## 5. Decisions needed from you before phase 2

1. **Category:** keep "creative intelligence platform", or return to "creative content studio" as the docs say? (Recommendation: studio. "Platform" costs you every search for animation/character/training-video studios.)
2. **Primary market for the home page:** US/international B2B training & safety (per strategy), or a broader studio gallery? Determines whether Palmódromo/Home in Motion keep home-page real estate.
3. **Is Palmódromo meant to be searchable for racing/Las Palmas queries?** If yes, it deserves its own keyword plan (game, Medellín car culture) and a waitlist form instead of "/#contacto". If it is a brand/culture showpiece, we keep it out of the keyword effort.
4. **Case-study result:** is any Airfan metric available now, or do we publish an interim "what we measured so far" block?
5. **Third-party references in copy** ("Bluey", "GTA of Colombia"): OK to remove from metadata and keep in body? (Recommendation: remove from metadata; body is your call.)
