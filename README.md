# Tom Karsten Construction — Rebuilt Website Prototype

A single-file, zero-build modern rebuild of [karstenconstruction.com](https://karstenconstruction.com/).
Open `index.html` in any browser — no server, no `npm install`.

## What's in the box

- **One file**: `index.html` — self-contained, ~1,800 lines, no build step
- **No dependencies installed** — Tailwind CSS, Lucide icons, and Google Fonts (Fraunces / Inter / JetBrains Mono) load from CDN
- **Design system**: Trust & Authority + Editorial, deep slate-navy + safety orange + warm cream
- **Sections**: Announcement bar · Sticky nav (w/ Services + Guide dropdowns) · Hero · Stat band · 8 service cards · Before/After slider · Why Karsten · Manufacturer marquee · Project portfolio (filterable) · Testimonials · Service area (3 counties) · **Guide hub + 3 full articles** · Multi-step quote form · FAQ · Footer · Mobile bottom bar · **AI Chat widget**
- **SEO**: JSON-LD `GeneralContractor` schema, Open Graph tags, semantic HTML, descriptive alt text
- **Accessibility**: Skip-link, visible focus rings, keyboard-operable before/after slider, ARIA on chat dialog, respects `prefers-reduced-motion`
- **Local-first framing**: Woodstock-anchored headline, McHenry + Lake + Cook County service-area lists, 24+ city names for local SEO

## How to preview

```bash
open /Users/timtierney/Desktop/karsten-construction-rebuild/index.html
```

…or drag the file onto any browser window.
For an iPhone-accurate look, open in Chrome/Safari DevTools → toggle device toolbar → choose **iPhone 14 Pro** (390 × 844).

## Things to swap in before launch (TODOs)

| Where | What |
|---|---|
| `<head>` JSON-LD | Replace placeholder image URLs with real photography |
| Hero + cards | Replace Unsplash placeholders with real Karsten project photos |
| Manufacturer marquee | Swap text chips for real GAF / CertainTeed / Owens Corning / James Hardie / Andersen / Pella logos (get written permission first) |
| Testimonials | Replace 3 sample quotes with verified Google / Angi reviews and real first names + town |
| Footer license line | `IL Roofing Lic. #TODO-REPLACE` → real number |
| BBB badges | Replace inline Lucide shields with the official BBB Accredited Business seal once the membership is verified (BBB provides the linked image) |
| Quote form `<form>` action | Currently posts to `mailto:tom@karstenconstruction.com` via the browser. Wire to Formspree, a Netlify Form, or a serverless function for production |
| Chat widget `intentMatch()` | Currently uses scripted keyword responses. See "Wiring a real LLM" below |
| Service area photo strip | Add 1–2 real "trucks on a job in Woodstock / Crystal Lake" photos to ground the local angle |
| Guide articles | Bath article shell is referenced (`#guide-bath`) but the article body isn't drafted yet — write 3–6 more to start ranking. Suggested topics in the section below |

## Wiring a real LLM into the chat widget

The chat widget is fully XSS-safe (uses `textContent` / `document.createElement`, never `innerHTML` with user input) and persists messages as JSON in `localStorage`. To upgrade from scripted answers to a real LLM:

1. Open `index.html`, find the `intentMatch(text)` function (search for `=== PRODUCTION SWAP-IN ===`).
2. Replace the fallback `return` with a `fetch()` to your endpoint. Suggested shape:

```js
async function intentMatch(text) {
  const res = await fetch('/api/chat', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      messages: [
        { role: 'system', content: systemPromptFrom(KNOWLEDGE) },
        ...history.map(m => ({ role: m.who === 'me' ? 'user' : 'assistant', content: m.text })),
        { role: 'user', content: text }
      ]
    })
  });
  const { reply } = await res.json();
  return reply;
}
```

3. Recommended model: **Anthropic Claude (`claude-sonnet-4-6`)** — fast, low-cost for this scope, and excellent at staying on-brand.
4. Stand up `/api/chat` as a tiny serverless function (Vercel, Netlify, or Cloudflare Worker). Keep your API key on the server only — **never** ship it in the HTML.
5. The widget will continue to render replies through `renderMessage()`, which uses `textContent` — so even untrusted model output cannot inject HTML/script.

System-prompt sketch:

> You are the Karsten Construction assistant. You answer questions about a McHenry-County-based remodeling and roofing contractor (services: kitchen, bath, basement, roofing, gutters, siding, soffit/fascia, storm/insurance claims). Be warm, brief, and honest. If asked for a quote or price, route the user to the on-page form or to (815) 482-1271. Never invent specifics — if you don't know, say "let me have someone call you back."

## Design system reference

| Token | Value |
|---|---|
| Primary (ink) | `#0F2A44` |
| Trust blue | `#1E40AF` |
| Accent / CTA (ember) | `#EA580C` |
| Ember dark (hover) | `#C2410C` |
| Background (cream) | `#FAF7F2` |
| Paper | `#FFFFFF` |
| Foreground | `#0F172A` |
| Muted | `#E9EEF5` |
| Border | `#CBD5E1` / `#E2E8F0` |
| Success | `#15803D` |
| Star | `#F59E0B` |
| Display font | Fraunces |
| Body font | Inter |
| Mono / label font | JetBrains Mono |

## Suggested next Guide articles (for SEO)

- "Hail damage in McHenry County: how to read your insurance estimate"
- "Bath remodel checklist: 22 decisions to make before demo"
- "Should I finish my basement before selling? An honest answer"
- "Vinyl vs James Hardie vs LP SmartSide — which lasts longest in northern Illinois?"
- "When (and why) we recommend ridge vents over box vents"
- "Storm-season prep: 10 things every Woodstock homeowner should check in April"

## Convert to production

When you're ready to leave prototype-land, the natural upgrade paths are:

- **Astro + Tailwind + MDX** — best fit. Static-first, instant Lighthouse 100s, MDX gives you a real Guide CMS with the same Tailwind classes. ~1 day to port.
- **Next.js 14 + shadcn/ui + Contentlayer** — heavier but more flexible if you want a dashboard later.
- **WordPress block theme** — if Tom's office staff already manages WP. Same HTML, broken into Gutenberg blocks.

## File map

```
karsten-construction-rebuild/
├── index.html      ← the homepage
├── guide.html      ← the Guide hub + 3 full articles + 6 "coming soon" teasers
└── README.md       ← you are here
```

Both pages share the same Tailwind config, design tokens, fonts, header, footer, chat widget, and mobile bottom bar. The Guide page has its own `Blog` + `BlogPosting` JSON-LD schema for SEO; the homepage uses `GeneralContractor` schema.

Built May 2026 · designed via the `ui-ux-pro-max:designer4websites` skill (Trust & Authority pattern, Home Services product type).
