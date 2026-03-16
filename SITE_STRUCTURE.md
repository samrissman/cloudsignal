# CloudSignal — Site Structure

## Architecture

Single-page application (SPA-style) — one HTML file, vanilla JS routing between views.

**Why single file?**
- Zero build tooling required
- Trivially deployable to any static host
- Entire site is one git commit
- Fast: everything is pre-loaded, no navigation round-trips
- Easy to add new posts (copy/paste a block)

---

## Page / View Structure

```
index.html
│
├── [NAV] — Sticky navigation
│   ├── Logo → Home
│   ├── Articles → #posts (anchor)
│   ├── About → #about (anchor)
│   └── Subscribe → #newsletter (anchor)
│
├── [MAIN VIEW] — Home / Listing page
│   │
│   ├── [HERO] — Intro section
│   │   ├── Headline + sub copy
│   │   ├── CTA buttons
│   │   └── Mock analytics card (visual hook)
│   │
│   ├── [BLOG GRID] — Post listing
│   │   ├── Filter tabs (All / Engagement / Growth & Advanced / Data Cloud)
│   │   └── Post cards (12-column grid)
│   │       ├── Featured post (7 cols) — most recent
│   │       ├── Side post (5 cols) — second most recent
│   │       └── Third-width posts (4 cols each) — remaining
│   │
│   ├── [ABOUT STRIP] — Dark section
│   │   ├── Brand copy
│   │   └── Skills grid (6 cells)
│   │
│   ├── [NEWSLETTER] — Subscribe section
│   │
│   └── [FOOTER]
│
└── [POST VIEWS] — Individual post pages
    ├── Post 1: Journey Builder re-entry logic (Engagement)
    ├── Post 2: AMPscript vs SSJS (Growth & Advanced)
    ├── Post 3: Data Cloud identity resolution (Data Cloud)
    ├── Post 4: AMPscript production patterns (Growth & Advanced)
    └── Post 5: Data Cloud segment activation (Data Cloud)
```

---

## Content Categories

### Engagement
Topics: Journey Builder, Email Studio, Mobile Studio, Contact Builder, Classic sends, A/B testing, deliverability

**Target reader:** SFMC admins, email marketers, marketing operations professionals

### Growth & Advanced
Topics: AMPscript, SSJS, REST/SOAP APIs, Query Studio, Automation Studio, SFMC Intelligence (Datorama), Einstein features, multi-org architecture

**Target reader:** SFMC developers, technical architects, advanced practitioners

### Data Cloud
Topics: Data Model Objects (DMOs), identity resolution, segmentation, activation, Calculated Insights, streaming data, Data Cloud for Marketing Cloud

**Target reader:** Data architects, senior SFMC practitioners, marketing data engineers

---

## Post Structure Template

Each post follows a consistent structure:

```
1. Category tag chip
2. Title (direct, specific, benefit-led)
3. Lead paragraph (what this post is and who it's for)
4. Byline (author, date, read time)

5. CONTENT BODY
   ├── Opening paragraph (the problem / why this matters)
   ├── H2: Core concept sections (2–4)
   │   ├── Prose explanation
   │   ├── Code block (where applicable)
   │   └── Callout box (key insight / warning)
   ├── HR divider
   └── Closing paragraph (practical takeaway)
```

---

## URL Structure (when expanded to multi-page)

If you outgrow single-file architecture, migrate to this URL structure:

```
/                           → Home / listing
/posts/                     → Full post archive
/posts/[slug]/              → Individual post

/category/engagement/       → Filtered listing
/category/growth-advanced/  → Filtered listing
/category/data-cloud/       → Filtered listing

/about/                     → Extended about page
/uses/                      → Tools & stack page (popular in developer blogs)
```

Recommended static site generators for migration:
- **Astro** — excellent for content-heavy sites, zero JS by default
- **Eleventy (11ty)** — minimal, fast, Markdown-based
- **Hugo** — fastest build times, good for large post archives

---

## Future Content Plan

### Next 6 months — suggested post backlog

| Title | Category | Priority |
|-------|----------|----------|
| Query Studio vs Data Cloud queries: which to use when | Growth/Advanced | High |
| Building a suppression framework across Business Units | Engagement | High |
| Data Cloud Calculated Insights: a practical guide | Data Cloud | High |
| SFMC REST API: authenticated requests from CloudPages | Growth/Advanced | Medium |
| Einstein Send Time Optimisation: what the data actually shows | Engagement | Medium |
| Multi-BU architecture patterns: pros, cons, and when to split | Growth/Advanced | Medium |
| Data Cloud streaming: connecting real-time event data | Data Cloud | Medium |
| AMPscript debugging: tools, techniques, and the _messagecontext trick | Growth/Advanced | Low |

---

## Personalisation Sandbox Features (Roadmap)

The site is built as a test canvas for SFMC personalisation:

| Feature | Implementation | Status |
|---------|---------------|--------|
| Cookie-based segment simulation | JS cookie → conditional CSS class | Ready to build |
| Interaction Studio beacon | Evergage JS embed | Planned |
| Einstein Recommendations widget | JS embed on post pages | Planned |
| Dynamic content via CloudPage API | CORS-enabled CloudPage endpoint | Planned |
| A/B testing via header variant | URL param → content variant | Ready to build |

Document each implementation as a blog post — the site itself becomes a case study for the content on it.
