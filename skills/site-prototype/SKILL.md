---
name: site-prototype
description: Build a standalone Tailwind-powered HTML prototype for a client website, including a proposed design system (fonts, colors, spacing) when none exists yet. Invoke explicitly when starting a new client site design, e.g. "use site-prototype for [client]".
---

# Site Prototype

Produces a single static HTML file (Tailwind via CDN) that can be sent straight to a client for design sign-off, before any Next.js/Sanity work begins.

## Inputs to gather before starting

Ask the user for anything missing from the conversation:
- Client name / business type
- Brand info: existing logo, colors, fonts, or "none — you choose"
- Reference sites they like (style, not to copy)
- Page structure / sections needed (hero, services, testimonials, etc.)
- Copy they already have, or "placeholder is fine for now". Push for real copy: it decides the layout. Use supplied copy in full; don't shorten or drop any of it without asking.
- Who leads the visual direction: a design skill used in the same run (e.g. `hallmark` or `impeccable`), or this skill. If the user named a design skill, that one leads.
- Tailwind version of the project this will be converted into (v4 if unknown)

## Output requirements

1. **A single `.html` file** using the Tailwind CDN. No build step — this is throwaway scaffolding for client review, not production code.
   - **v4 (default):** `<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>`, with the design tokens in an `@theme` block inside `<style type="text/tailwindcss">`.
   - **v3, only if the target project uses it:** `<script src="https://cdn.tailwindcss.com"></script>`, with the tokens in an inline `tailwind.config`.
   - If a design skill produces separate CSS files (e.g. Hallmark's `tokens.css` and `base.css`), inline them so the client still gets one file. Put base styles in `@layer base` so they don't override utilities.
2. **One owner for the visual direction.** If a design skill leads, it chooses the fonts, colors, spacing and layout; this skill only supplies the brief and the HTML/Tailwind format. Run both as one build: never make a first design here for the other skill to replace. If a design system already exists, use it. Otherwise don't reach for generic defaults. Actively design one:
   - Pick a font pairing (heading + body) and load via Google Fonts link tag
   - Pick a small color palette (1 primary, 1 accent, neutrals) — real hex/OKLCH values, not `blue-500`
   - Pick a spacing/radius rhythm (e.g. consistent `rounded-xl`, consistent section padding scale)
3. **A short written summary** immediately after the file, listing the design decisions in plain language:
   - Fonts used and why
   - Color values and their role (primary/accent/neutral)
   - Any layout conventions (max-width, section spacing) established
   
   This summary is what gets turned into the real Tailwind theme later — write it so it stands alone without needing to re-read the HTML.
4. **A `design.md` once the design is approved**, holding the final summary and exact token values, so the conversion step has one source of truth. If the leading design skill writes its own (Hallmark: "lock the system"), use that instead. If a `design.md` already exists, ask before changing it.

## What NOT to do

- Don't wire up any framework, don't add React, don't reference Sanity — pure static HTML/CSS/minimal JS only.
- Don't use placeholder gray boxes for images if real image direction was given — use descriptive `<img>` alt text and a real (even if stock/placeholder-service) src so the client sees a believable page.
- Don't invent testimonials, statistics, client logos or reviews. Leave them out, or label them clearly as placeholders.
- Don't add GSAP or other animation libraries. Keep motion to simple CSS with a `prefers-reduced-motion` fallback; library-based motion is built after the Next.js conversion.
- Don't over-explain the code back to the user — lead with the file, keep commentary to the design-decision summary.
