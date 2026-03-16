# CloudSignal — Brand Guidelines

## Brand Concept

**CloudSignal** is a practitioner-first SFMC blog. The name reflects the core mission: cutting through the noise ("cloud") to deliver clear, actionable signal. It positions the site as a technical resource — precise, direct, and built on real implementation experience.

---

## Name & Logo

**Brand Name:** CloudSignal  
**Tagline:** Where data meets signal.  
**Logo mark:** A filled blue dot (●) followed by the wordmark in Syne 800.

The dot represents a signal origin point — minimal, intentional, and distinct from generic tech iconography.

---

## Voice & Tone

CloudSignal's voice is that of a senior practitioner writing for peers. Not a vendor, not a consultant pitching, not a course creator selling access.

**Principles:**
- **Direct.** No preamble. Lead with the insight. The reader already knows why the topic matters — get to the substance.
- **Balanced.** Present the tradeoffs between approaches clearly. "Here's when each option is the right call" is more useful than a single prescription. Where multiple valid paths exist, acknowledge them.
- **Precise.** Use the correct SFMC terminology. Don't simplify to the point of inaccuracy.
- **Honest about limitations.** If something breaks in a specific scenario, say so. Document the failure modes alongside the implementation.

**Other principles to consider:**

- **Curious.** Write from a place of genuine interest in how things work. Posts that start from a question ("I wanted to understand why identity resolution behaves differently at scale") tend to be more engaging than posts that start from a conclusion.
- **Contextual.** Before explaining how to do something, briefly explain when to do it — and when not to. Context prevents copy-paste mistakes.
- **Evidence-led.** Where you've observed something in a real implementation, say so. "In my experience" is more credible than an assertion with no grounding.
- **Respectful of complexity.** Avoid flattening genuinely complex topics into false simplicity. It's fine to say "this topic deserves its own post" rather than overcompressing.
- **Calm.** No hype, no urgency, no "you need to know this now." The tone is considered and unhurried — a practitioner who has time to think through what they're sharing.
- **Consistent across categories.** The voice doesn't shift between an Engagement post and a Data Cloud post. Technical depth may vary, but the register stays the same.

**Avoid:**
- Marketing language ("powerful," "seamless," "robust")
- Passive voice
- Unqualified hedging ("it depends" is only useful if followed by the actual conditions)
- Beginner hand-holding in posts tagged as Advanced/Growth

---

## Colour Palette

### Primary
| Name | Hex | Usage |
|------|-----|-------|
| Ink | `#0d0d0d` | Body text, primary UI elements |
| Surface | `#fafaf8` | Page background |
| Paper | `#ffffff` | Card backgrounds |
| Accent (Signal Blue) | `#0057FF` | CTAs, links, key highlights |
| Accent Light | `#e0e9ff` | Accent backgrounds, callouts |

### Category Colours
| Category | Background | Foreground |
|----------|-----------|-----------|
| Engagement | `#d4f0e6` | `#003D2E` |
| Growth & Advanced | `#e8e2ff` | `#2d1a6e` |
| Data Cloud | `#ffe5d0` | `#5c1a00` |
| Personalisation | `#e0f0ff` | `#003566` |

### Semantic
| Use | Hex |
|-----|-----|
| Rule / border | `#e8e6e0` |
| Muted text | `#555555` |
| Ghost text | `#999999` |
| Positive metric | `#0d7a4e` |
| Negative metric | `#b8270e` |

---

## Typography

### Display / Headings
**Syne** (Google Fonts)  
- Weight: 700 (headings), 800 (hero, logo)
- Letter-spacing: −0.02em to −0.03em (tighter at larger sizes)
- Used for: page headings, post titles, section headers, logo

### Body Text
**DM Sans** (Google Fonts)  
- Weight: 300 (body copy, excerpts), 400 (UI), 500 (labels, buttons)
- Line height: 1.7–1.8 for reading text
- Used for: all body copy, navigation, UI elements

### Code / Mono
**IBM Plex Mono** (Google Fonts)
- Weight: 400, 500
- Used for: code blocks, pre elements, eyebrows, metadata, tag labels
- Background: `#0f1117` (dark) for code blocks

### Scale
| Element | Size | Weight |
|---------|------|--------|
| Hero H1 | clamp(2.25rem, 4.5vw, 3.75rem) | 800 |
| Section H2 | clamp(1.75rem, 3vw, 2.75rem) | 700–800 |
| Post Title (card) | 1.1rem (featured: 1.4rem) | 700 |
| Post H2 (content) | 1.5rem | 700 |
| Body | 1rem (16px) | 300–400 |
| Meta / labels | 0.75–0.8rem | 400–500 |
| Code | 0.8–0.82rem | 400 |

---

## Layout Principles

- **Max width:** 1160px for most sections; 760px for post content (optimal reading width)
- **Gutter:** `clamp(1.25rem, 4vw, 3rem)` — responsive
- **Grid:** 12-column grid for blog listing (featured: 7 cols, sidebar: 5 cols, thirds: 4 cols each)
- **Card style:** 1px border (`#e8e6e0`), 6–8px border radius, white background, hover lift (translateY −3px)
- **Sticky nav:** 60px height, frosted glass effect (backdrop-filter blur)

---

## Post Category System

**4 categories, visually distinct:**

1. **Engagement** — Journey Builder, Email Studio, Mobile, Classic sends, AMPscript, SSJS, APIs, SFMC Intelligence, automation architecture
2. **Growth & Advanced** — Marketing Cloud Next, agentic marketing, AI-driven campaign orchestration, autonomous journey optimisation, next-best-action at scale, prompt-based automation
3. **Data Cloud** — Identity resolution, segmentation, DMOs, activation, real-time data
4. **Personalisation** — Salesforce Personalisation (formerly Interaction Studio), web and app personalisation, behavioural tracking, real-time decisioning, campaign configuration, Einstein decisioning integration

Each has a distinct colour chip applied to cards, post headers, and navigation filters.

**On the Growth & Advanced category:** this is the forward-looking section of the site. Posts here explore what the SFMC platform is becoming — the shift from rule-based to AI-orchestrated marketing, how agentic systems are changing the role of the practitioner, and what Marketing Cloud Next means in practice. The aim is to document the transition as it happens, not in retrospect.

**On the Personalisation category:** Salesforce Personalisation sits at the intersection of behaviour, data, and real-time decisioning — distinct enough from the other categories to warrant its own space. Posts here cover both the technical implementation (beacon setup, catalog objects, campaign types) and the strategic layer (segmentation rules, Einstein recipe configuration, A/B testing within the platform). This category also doubles as documentation for how CloudSignal itself uses Personalisation, making it a live sandbox as much as a content category.

---

## Do / Don't

| Do | Don't |
|----|-------|
| Use code examples in every technical post | Publish theory without implementation detail |
| Present tradeoffs clearly and let the reader decide | Force a single "correct" answer where multiple valid options exist |
| Link to official documentation for foundational context | Reproduce documentation |
| Acknowledge when something works differently across contexts | Flatten nuance into a single blanket recommendation |
| Use the category system consistently | Mix categories within a post |
| Keep post length to what the topic needs | Pad for SEO word count |
