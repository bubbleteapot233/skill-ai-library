---
name: beautiful-html-templates
description: Pick the right HTML template from 32 beautiful designs, clone it, and replace placeholder content with user's real content to produce a finished HTML deck. Use when user needs presentation decks, landing pages, or styled HTML documents.
---

# Beautiful HTML Templates

A skill for building stunning HTML slide decks by selecting from 32 professionally designed templates and adapting them to the user's content.

## When to Use

- User wants to create an HTML presentation / slide deck
- User needs a beautiful, styled HTML document (pitch deck, brand manifesto, research report, etc.)
- User asks for "slides", "deck", "presentation" in HTML format
- User references this repo or asks for "beautiful HTML templates"

## Resource Acquisition Strategy

**DO NOT `git clone` the entire repository.** Instead, download only the files you need via direct URL using `curl`.

### URL Pattern

All files are available at:

```
https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/<path>
```

Common paths:
- **Template HTML**: `templates/<slug>/template.html`
- **Template metadata**: `templates/<slug>/template.json`
- **Navigation runtime**: `runtime/deck-stage.js` (download once if the chosen template uses `<deck-stage>`)

### Download Example

```bash
# Download a single template
curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/neo-grid-bold/template.html

# Download deck-stage.js runtime (only if needed)
curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/runtime/deck-stage.js
```

## Workflow

Follow this exact sequence for every deck-building request:

### Step 1 — Clarify Occasion and Mood

Before picking a template, ask the user:

> "Two quick questions before I pick a template:
> 1. **What's the occasion?** (e.g. founder pitch, research synthesis, brand manifesto, classroom kickoff, etc.)
> 2. **What mood / vibe do you want?** (e.g. confident & punchy, quiet & literary, warm & playful, dark & moody, etc.)"

Wait for the user's answer. Do not pick yet.

### Step 2 — Pick 3 Candidates from the Template Catalog Below

Match the user's stated occasion + mood against each template's `mood`, `tone`, `best_for`, and `formality` fields in the catalog below. **Pick three templates** that genuinely fit but are different enough to give a real choice.

### Step 3 — Download and Build Title-Slide Previews

For each of the 3 candidates:
1. Download the template's `template.html` via `curl` using the URL pattern above
2. Take the first slide only (the cover/title slide)
3. Replace placeholder content with the user's actual deck topic/title/subtitle/author/date
4. Save as a standalone HTML file in a `previews/` folder
5. If the template uses `<deck-stage>`, also download `runtime/deck-stage.js` once and reference it

### Step 4 — Present Previews to User

Show the user all 3 preview options with:
- Template name
- One-line tone description
- File path to the preview HTML

Ask: "Which one feels right?"

### Step 5 — Build the Full Deck

Once the user picks:
1. Use the already-downloaded `template.html` as the base (do NOT clone the repo)
2. Replace all placeholder content with the user's real content
3. Add/remove slides as needed (duplicate existing layouts for more; drop from bottom for fewer)
4. If a slide layout is missing, design it from scratch using the template's design system (same fonts, colors, decorations, spacing)
5. Update page-number labels

### Step 6 — Deliver the Final Deck

Upload the finished deck and send the file to the user with a one-line rationale about the tone match.

---

## Template Catalog (32 Templates)

Use this catalog directly for template selection. No need to download `index.json`.

### 1. 8-Bit Orbit
- **Slug**: `8-bit-orbit`
- **Tagline**: Pixel-art neon arcade aesthetic on a deep navy void.
- **Mood**: retro-tech, playful, cyberpunk, energetic
- **Tone**: geeky, neon, rebellious, sci-fi
- **Formality**: low | **Density**: medium | **Scheme**: dark
- **Best for**: Anything that should feel like a CRT screen at 2am: cyberpunk, gaming, web3, indie dev tools, hackathon demos.
- **Avoid for**: Quiet institutional finance, healthcare patient-facing, traditional luxury.
- **Slides**: 10
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/8-bit-orbit/template.html`

### 2. Biennale Yellow
- **Slug**: `biennale-yellow`
- **Tagline**: Solar yellow on warm parchment with deep indigo serif and atmospheric sun-glow gradients.
- **Mood**: editorial, atmospheric, warm, cultural-institution, poster-like
- **Tone**: literary, considered, contemplative, warm-modern, Dutch-editorial
- **Formality**: high | **Density**: medium | **Scheme**: light
- **Best for**: Art-biennale posters, museum annual programmes, design conference brochures, curatorial pitches, studio retrospectives.
- **Avoid for**: Decks needing visual punch or saturated multi-color energy.
- **Slides**: 8
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/biennale-yellow/template.html`

### 3. BlockFrame
- **Slug**: `block-frame`
- **Tagline**: Neobrutalist deck with pastel-neon color blocks and chunky black borders.
- **Mood**: bold, playful, graphic, fresh
- **Tone**: confident, graphic, pop, design-led
- **Formality**: medium-low | **Density**: high | **Scheme**: light
- **Best for**: Indie SaaS launches, agency credentials, creative reviews, brand redesigns.
- **Avoid for**: Quiet institutional restraint or traditional weight.
- **Slides**: 10
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/block-frame/template.html`

### 4. Blue Professional
- **Slug**: `blue-professional`
- **Tagline**: Cream paper background with electric cobalt blue accents; clean modern professional.
- **Mood**: professional, modern, calm, trustworthy
- **Tone**: clean, considered, polished, neutral
- **Formality**: medium-high | **Density**: medium | **Scheme**: light
- **Best for**: B2B SaaS pitches, consulting deliverables, advisory updates, investor reports.
- **Avoid for**: Contexts where the deck should feel hot, playful, or intentionally informal.
- **Slides**: 10
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/blue-professional/template.html`

### 5. Bold Poster
- **Slug**: `bold-poster`
- **Tagline**: Editorial poster aesthetic with massive Shrikhand display and a single fire-engine red accent.
- **Mood**: bold, editorial, loud, confident
- **Tone**: dramatic, graphic, sharp, intentional
- **Formality**: medium | **Density**: low | **Scheme**: light
- **Best for**: Brand manifestos, founder vision decks, editorial / cultural pitches, creative reviews.
- **Avoid for**: Decks needing dense information per slide.
- **Slides**: 10
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/bold-poster/template.html`

### 6. Broadside
- **Slug**: `broadside`
- **Tagline**: Dark editorial canvas with a single fire orange accent and bilingual Latin/Chinese type stack.
- **Mood**: editorial, dramatic, loud, newspaper
- **Tone**: graphic, punchy, literary, considered
- **Formality**: medium-high | **Density**: medium | **Scheme**: dark
- **Best for**: Brand manifestos, magazine/cultural pitches, design talks, bilingual EN/CN decks, founder vision statements.
- **Avoid for**: Decks needing quiet, warm, or institutionally traditional feel.
- **Slides**: 20
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/broadside/template.html`

### 7. Capsule
- **Slug**: `capsule`
- **Tagline**: Modular pill-shaped cards on warm bone with a full pastel-pop palette.
- **Mood**: playful, modern, warm, fresh, fun
- **Tone**: upbeat, graphic, approachable, cool
- **Formality**: medium-low | **Density**: medium | **Scheme**: light
- **Best for**: Lifestyle brands, creator portfolios, DTC launches, beauty / wellness, Y2K-tinged brand work.
- **Avoid for**: Contexts requiring traditional institutional weight.
- **Slides**: 10
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/capsule/template.html`

### 8. Cartesian
- **Slug**: `cartesian`
- **Tagline**: Quiet warm-neutral palette with classical Playfair serifs; tasteful and unhurried.
- **Mood**: quiet, considered, elegant, warm-minimal
- **Tone**: classical, literary, restrained, confident-quiet
- **Formality**: high | **Density**: low | **Scheme**: light
- **Best for**: Investment theses, white papers, advisory work, longform research, gallery / cultural decks.
- **Avoid for**: Decks needing visual heat, multiple accents, or urgency.
- **Slides**: 10
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/cartesian/template.html`

### 9. Cobalt Grid
- **Slug**: `cobalt-grid`
- **Tagline**: Electric cobalt italic serifs on a graph-paper canvas, anchored by stair-stepped pixel-glitch decorations.
- **Mood**: editorial, design-research, studious, modernist, tech-print, monochrome
- **Tone**: considered, literary, studious, quietly-modern, editorial
- **Formality**: high | **Density**: medium | **Scheme**: light
- **Best for**: Design/research bulletins, art publications, studio annuals, agency capabilities decks, academic decks.
- **Avoid for**: Decks needing warmth, multi-colour energy, or casual/playful voice.
- **Slides**: 8
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/cobalt-grid/template.html`

### 10. Coral
- **Slug**: `coral`
- **Tagline**: Cream and coral on near-black, set in oversized Bebas Neue.
- **Mood**: bold, warm, modern, confident
- **Tone**: graphic, punchy, magazine
- **Formality**: medium | **Density**: medium | **Scheme**: mixed
- **Best for**: Fashion, beauty, fitness, F&B, lifestyle brands, agency credentials.
- **Avoid for**: Contexts needing quiet or institutional feel.
- **Slides**: 10
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/coral/template.html`

### 11. Creative Mode
- **Slug**: `creative-mode`
- **Tagline**: Cream paper canvas with confident multi-color (green, pink, orange, yellow) accents and Archivo Black display.
- **Mood**: creative, confident, playful, design-led
- **Tone**: graphic, expressive, modern
- **Formality**: medium | **Density**: medium-high | **Scheme**: light
- **Best for**: Creative agency pitches, design studio decks, ad shop credentials, brand creative reviews.
- **Avoid for**: Contexts demanding institutional restraint and quiet authority.
- **Slides**: 8
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/creative-mode/template.html`

### 12. Daisy Days
- **Slug**: `daisy-days`
- **Tagline**: Cheerful pastel deck with hand-drawn daisies, stars, and rainbows. Friendly, soft, and warm.
- **Mood**: cheerful, playful, warm, sunny, wholesome
- **Tone**: friendly, soft, encouraging, approachable, lighthearted
- **Formality**: low | **Density**: medium | **Scheme**: light
- **Best for**: Education, kids products, wellness programs, community workshops, craft/illustration portfolios.
- **Avoid for**: Contexts where the audience expects authority and precision.
- **Slides**: 10
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/daisy-days/template.html`

### 13. Editorial Tri-Tone
- **Slug**: `editorial-tri-tone`
- **Tagline**: Three-color editorial system: dusty pink, mustard cream, and deep burgundy, set in Bricolage + Instrument Serif.
- **Mood**: editorial, warm, intentional, moody
- **Tone**: literary, warm, considered, stylish
- **Formality**: medium-high | **Density**: medium | **Scheme**: mixed
- **Best for**: Fashion-magazine spreads, editorial pitches, fashion brand decks, art direction reviews.
- **Avoid for**: Decks needing to read as soft or comforting.
- **Slides**: 8
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/editorial-tri-tone/template.html`

### 14. Grove
- **Slug**: `grove`
- **Tagline**: Forest-green canvas with cream type, classical Playfair serifs, and a single rust accent.
- **Mood**: organic, considered, warm, literary, natural
- **Tone**: classical, warm, considered, patient
- **Formality**: medium-high | **Density**: medium | **Scheme**: mixed
- **Best for**: Sustainability brands, wellness brands, outdoor/nature products, wineries, literary/arts decks.
- **Avoid for**: Decks needing neon energy or rapid-fire pop.
- **Slides**: 12
- **Files**: `template.html`, `template.json`, `deck-stage.js`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/grove/template.html`

### 15. Long Table
- **Slug**: `long-table`
- **Tagline**: Warm cream and rust-red supper-club aesthetic with bold uppercase grotesk headlines, italic Fraunces, and pill-shaped outlined buttons.
- **Mood**: warm, intimate, modern, friendly, small-batch, social, hospitality
- **Tone**: warm, playful, considered, social, magazine-friendly, modern-editorial
- **Formality**: medium | **Density**: medium | **Scheme**: light
- **Best for**: Supper clubs, dinner series, small restaurants, creative-studio events, membership pitches, lifestyle/wine brands.
- **Avoid for**: Decks needing corporate polish, technical density, or cold/minimalist register.
- **Slides**: 8
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/long-table/template.html`

### 16. Mat
- **Slug**: `mat`
- **Tagline**: Dark sage canvas with bone paper and burnt-orange accent; mid-century modern with wood undertones.
- **Mood**: warm-modern, considered, tactile, mid-century
- **Tone**: warm, design-led, intentional, considered
- **Formality**: medium | **Density**: medium | **Scheme**: mixed
- **Best for**: Design studio credentials, architecture/interior brands, ceramics/craft/furniture, advisory decks.
- **Avoid for**: Fast tech energy or institutional restraint.
- **Slides**: 9
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/mat/template.html`

### 17. Monochrome
- **Slug**: `monochrome`
- **Tagline**: Ivory ledger paper with all-black type; Lora serif headlines, Jost body, no color at all.
- **Mood**: restrained, literary, archival, ledger
- **Tone**: literary, considered, neutral, honest
- **Formality**: high | **Density**: high | **Scheme**: light
- **Best for**: User research synthesis, white papers, longform reports, academic/policy briefs, bilingual EN/CN reports.
- **Avoid for**: Decks needing visual personality or color-led storytelling.
- **Slides**: 18
- **Files**: `template.html`, `template.json`, `deck-stage.js`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/monochrome/template.html`

### 18. Neo-Grid Bold
- **Slug**: `neo-grid-bold`
- **Tagline**: Editorial neo-brutalism with a single neon yellow accent on off-white paper.
- **Mood**: confident, punchy, editorial, modern
- **Tone**: bold, minimal, design-led, graphic
- **Formality**: medium | **Density**: high | **Scheme**: light
- **Best for**: Design-led pitches, brand work, founder talks, conference keynotes. Excellent for stat-heavy slides.
- **Avoid for**: Contexts needing quiet, traditional, or warm feel.
- **Slides**: 13
- **Files**: `template.html`, `template.json`, `deck-stage.js`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/neo-grid-bold/template.html`

### 19. People's Platform (Block & Bold)
- **Slug**: `peoples-platform`
- **Tagline**: Activist poster energy: blue, orange, red on cream, with Alfa Slab + Caveat Brush.
- **Mood**: activist, loud, graphic, honest
- **Tone**: punchy, direct, expressive, warm-bold
- **Formality**: medium-low | **Density**: medium-high | **Scheme**: light
- **Best for**: Cultural commentary, manifestos, civic/community decks, design talks, campaign pitches.
- **Avoid for**: Contexts where institutional restraint is the actual goal.
- **Slides**: 10
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/peoples-platform/template.html`

### 20. Pin & Paper
- **Slug**: `pin-and-paper`
- **Tagline**: Yellow paper with safety-pin illustrations, ink-blue handwritten Caveat, paper-grain texture.
- **Mood**: crafted, handmade, warm, thoughtful, literary
- **Tone**: literary, intimate, warm, grounded
- **Formality**: medium | **Density**: medium | **Scheme**: light
- **Best for**: Qualitative research findings, founder reflections, longform brand stories, workshop debriefs.
- **Avoid for**: Decks needing digital-native polish or rigorous data-driven feel.
- **Slides**: 11
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/pin-and-paper/template.html`

### 21. Pink Script — After Hours
- **Slug**: `pink-script`
- **Tagline**: Black canvas, hot pink accent, pearl-cream paper, Instrument Serif headlines: late-night editorial luxury.
- **Mood**: nocturnal, moody, intentional, luxe, expressive
- **Tone**: literary, sultry, considered, magazine
- **Formality**: medium-high | **Density**: low | **Scheme**: dark
- **Best for**: Fashion brand decks, creator personal brands, nightlife/spirits launches, luxury product reveals.
- **Avoid for**: Daytime corporate-professional and traditional B2B contexts.
- **Slides**: 9
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/pink-script/template.html`

### 22. Playful
- **Slug**: `playful`
- **Tagline**: Sun-warm peach background with Syne display: a friendly indie launch deck.
- **Mood**: warm, approachable, indie, friendly
- **Tone**: upbeat, informal, welcoming
- **Formality**: low | **Density**: medium | **Scheme**: light
- **Best for**: Creator portfolios, indie product launches, lifestyle brands, small-business pitches, community decks.
- **Avoid for**: Contexts where institutional credibility matters more than warmth.
- **Slides**: 10
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/playful/template.html`

### 23. Raw Grid
- **Slug**: `raw-grid`
- **Tagline**: Neo-brutalist deck with thick borders, offset shadows, and a pink/sage/ink palette.
- **Mood**: raw, punchy, energetic, confident
- **Tone**: direct, modern, no-nonsense, graphic
- **Formality**: medium-low | **Density**: high | **Scheme**: light
- **Best for**: Founder pitches, accelerator demos, brand decks, indie launches. Strong for stat slides and comparisons.
- **Avoid for**: Contexts needing soft, warm, or intentionally quiet feel.
- **Slides**: 10
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/raw-grid/template.html`

### 24. Retro Windows
- **Slug**: `retro-windows`
- **Tagline**: Windows 95 chrome: gray title bars, MS Sans Serif, pixel typography, full nostalgia.
- **Mood**: nostalgic, retro, geeky, playful
- **Tone**: winking, nostalgic, geeky, fun
- **Formality**: low | **Density**: medium | **Scheme**: light
- **Best for**: Retro gaming, Y2K brands, 90s-aesthetic creator portfolios, tech-history talks, tongue-in-cheek decks.
- **Avoid for**: Decks needing modern, elegant, or institutionally credible feel.
- **Slides**: 10
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/retro-windows/template.html`

### 25. Retro Zine
- **Slug**: `retro-zine`
- **Tagline**: Beige paper with green accent and Bebas Neue + Caveat: a riso-printed zine in HTML form.
- **Mood**: crafted, lo-fi, underground, warm-retro
- **Tone**: scrappy, warm, intentional, DIY
- **Formality**: medium-low | **Density**: medium | **Scheme**: light
- **Best for**: Indie zines, music/arts brands, creator portfolios, small-batch craft launches, community decks.
- **Avoid for**: Contexts demanding digital-native polish or fast modern-tech energy.
- **Slides**: 10
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/retro-zine/template.html`

### 26. Sakura Chroma
- **Slug**: `sakura-chroma`
- **Tagline**: Vintage Japanese cassette-package aesthetic: cream paper, diagonal rainbow ribbons, condensed bold type.
- **Mood**: retro, playful, kawaii-tech, warm, tactile, product-catalogue
- **Tone**: playful, confident, warm, tactile, 80s-Japanese-tech
- **Formality**: low | **Density**: medium | **Scheme**: light
- **Best for**: Indie hardware brand decks, music-label release schedules, analog studio retrospectives, zine/magazine pitches.
- **Avoid for**: Decks needing restrained, corporate, or quiet typography.
- **Slides**: 8
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/sakura-chroma/template.html`

### 27. Scatterbrain
- **Slug**: `scatterbrain`
- **Tagline**: Post-it inspired: pastel sticky notes, Caveat handwriting, Shrikhand and Zilla Slab type stack.
- **Mood**: playful, creative, warm, messy-on-purpose, workshop
- **Tone**: informal, warm, expressive, human
- **Formality**: low | **Density**: high | **Scheme**: light
- **Best for**: Brainstorms, workshops, creative-agency credentials, design-thinking sessions, ideation pitches.
- **Avoid for**: Contexts demanding precision and institutional weight.
- **Slides**: 10
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/scatterbrain/template.html`

### 28. Signal
- **Slug**: `signal`
- **Tagline**: Deep navy canvas with bone paper and a single muted-gold accent; institutional with quiet weight.
- **Mood**: institutional, trustworthy, considered, weighty
- **Tone**: sober, polished, established, literary
- **Formality**: high | **Density**: high | **Scheme**: mixed
- **Best for**: Investor decks, board presentations, consulting deliverables, legal/policy briefs, advisory pitches.
- **Avoid for**: Contexts needing hot, fast, or intentionally playful feel.
- **Slides**: 18
- **Files**: `template.html`, `template.json`, `deck-stage.js`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/signal/template.html`

### 29. Soft Editorial
- **Slug**: `soft-editorial`
- **Tagline**: Cormorant Garamond serif on warm paper with sage, blush, and lemon accents.
- **Mood**: literary, elegant, quiet, warm-classical
- **Tone**: literary, considered, warm, magazine
- **Formality**: high | **Density**: low | **Scheme**: light
- **Best for**: Editorial features, longform brand stories, gallery/museum decks, advisory deliverables, wedding/lifestyle media.
- **Avoid for**: Decks needing visual heat or punch.
- **Slides**: 12
- **Files**: `template.html`, `template.json`, `deck-stage.js`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/soft-editorial/template.html`

### 30. Stencil & Tablet
- **Slug**: `stencil-tablet`
- **Tagline**: Bone paper with stencil-cut headlines and a six-color earth palette: archaeology meets brand.
- **Mood**: archival, earthy, tactile, considered, graphic
- **Tone**: weighty, considered, tactile, literary
- **Formality**: medium-high | **Density**: medium | **Scheme**: light
- **Best for**: Museum/cultural-institution decks, art/architecture brands, longform research, heritage/craft brands, manifestos.
- **Avoid for**: Contexts demanding digital-native polish or playful pop.
- **Slides**: 11
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/stencil-tablet/template.html`

### 31. Studio
- **Slug**: `studio`
- **Tagline**: Black canvas with electric-yellow type; high-voltage design studio aesthetic.
- **Mood**: electric, bold, graphic, design-led, high-contrast
- **Tone**: graphic, loud, modern, intentional
- **Formality**: medium | **Density**: medium | **Scheme**: dark
- **Best for**: Design studio credentials, creative agency pitches, brand showcases, art-direction reviews, fashion/sneaker brands.
- **Avoid for**: Contexts that should feel quiet or institutional.
- **Slides**: 12
- **Files**: `template.html`, `template.json`, `deck-stage.js`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/studio/template.html`

### 32. Vellum
- **Slug**: `vellum`
- **Tagline**: Deep navy canvas with warm-yellow italic Cormorant serifs and a single dusty teal accent. A quiet, scholarly aesthetic.
- **Mood**: scholarly, literary, considered, quiet, intellectual
- **Tone**: literary, considered, patient, intelligent
- **Formality**: high | **Density**: low | **Scheme**: dark
- **Best for**: Research synthesis, white papers, academic/policy briefs, advisory deliverables, longform editorial, founder reflections.
- **Avoid for**: Contexts needing visual heat or pop.
- **Slides**: 9
- **Files**: `template.html`, `template.json`
- **Download**: `curl -sO https://raw.githubusercontent.com/zarazhangrui/beautiful-html-templates/main/templates/vellum/template.html`

---

## Template Selection Guide

Templates are matched by **tone**, not industry. Key matching fields:

| Field | Purpose |
|-------|---------|
| `mood` | Emotional adjectives — match against user's feeling keywords |
| `tone` | Voice/personality descriptors |
| `formality` | `low` / `medium-low` / `medium` / `medium-high` / `high` |
| `density` | Content volume per slide the template handles |
| `scheme` | `light` / `dark` / `mixed` — hard signal if user explicitly wants light or dark |
| `best_for` | Feeling + example contexts (lead with this) |
| `avoid_for` | Tone clashes — soft warning, not a hard veto |

## Adaptation Rules

### Always Preserve (Design System)
- Fonts (Google Fonts imports, `font-family` declarations) — never substitute
- Color palette (`:root` CSS variables, all color values) — never recolor
- Layout grid (columns, positioning, flex hierarchies) — don't restructure
- Slide-level CSS classes (`.s-toc`, `.slide--quote`, `.layout-cover`, etc.)
- Decorative elements (corner brackets, paper grain, SVGs, doodles) — they are part of the system
- Navigation runtime (`deck-stage.js` or equivalent)

### Always Replace (User Content)
- Headlines (`<h1>`, `<h2>`, `<h3>`)
- Body copy (`<p>`, lists, captions)
- Numbers and stats
- Names, dates, attributions
- Section labels and chrome text (placeholder tokens like `[Topic]`, `[Year]`)
- Image placeholders

## Designing Missing Layouts

If the user's deck needs a slide layout the template doesn't have, design it from scratch using the template's existing design system:
- Same fonts, weights, letter-spacing, line-heights
- Same color palette (use existing `:root` CSS variables)
- Same decorative vocabulary
- Same spacing rhythm
- Same component grammar
- Same chrome (top label / bottom page-number / corner mark)

## Common Pitfalls to Avoid

- Never skip the clarifying step (Step 1)
- Never `git clone` the entire repo — download individual files with `curl`
- Never substitute fonts — typography IS the design system
- Never recolor — even small accent shifts break palette harmony
- Never combine layouts from different templates
- Never strip decorative elements thinking they're noise
- Always upload/deliver the final HTML file to the user
