---
name: tailwind-html-to-nextjs
description: Convert an approved static HTML/Tailwind prototype into componentized, statically-rendered Next.js pages matching an existing project's conventions — no CMS/data-fetching yet. Invoke explicitly once a client has approved a prototype, e.g. "use tailwind-html-to-nextjs to migrate this".
---

# HTML to Next.js

Turns a client-approved static HTML page into properly structured Next.js components inside an existing codebase. This step deliberately excludes Sanity/CMS wiring — the goal is a pixel-matched, statically-rendered baseline first.

## Guidance to use

- **The project's own conventions** come first, including its `AGENTS.md` / `CLAUDE.md`, linter and formatter.
- **Next.js docs for the installed version**: read the relevant pages in `node_modules/next/dist/docs/` if that folder exists, rather than relying on memory.
- **`vercel-react-best-practices`**, if installed: use it while writing and reviewing components. If it isn't installed, mention that once and continue.

## Inputs to gather before starting

- The approved HTML file (paste or upload)
- The final design system from the prototype step: `design.md` if there is one, otherwise the written summary (fonts, colors, spacing) — if both are missing, extract it from the HTML directly and confirm with the user before proceeding
- The existing project's conventions: component folder structure, naming patterns (PascalCase vs kebab, `components/` layout), whether it uses the App Router, TypeScript vs JS, any existing shared components (Button, Container, etc.) to reuse instead of recreating

If any of these conventions aren't visible in context, look at the actual project files before writing new components — don't guess at structure.

## Process

1. **Update `tailwind.config`** (or `globals.css` theme tokens if using Tailwind v4) with the approved design system — fonts, colors, spacing/radius — so utility classes in the new components can use semantic names (`bg-primary`) rather than raw values copied from the prototype.
2. **Break the HTML into components** along natural section boundaries (Hero, ServiceCard, TestimonialGrid, Footer, etc.), matching the granularity and location conventions of the existing codebase.
3. **Hardcode all content as-is for now** — text, images, links stay static. Do not invent props or dynamic data structures; that happens in the Sanity step.
4. **Preserve responsive behavior and interactive states** (hover, focus, any JS interactivity) from the original HTML.
   - Keep components as server components. Add `'use client'` only to the smallest component that needs interactivity.
   - Carry CSS motion over as it is, including its `prefers-reduced-motion` fallback.
   - Add library-based motion (e.g. GSAP) only if the user asks, after the parity check passes. Ask before installing a dependency, and clean up animations on unmount (`useGSAP` for GSAP).
5. **Checkpoint: measure parity, don't assume it.**
   - Open the original HTML and the Next.js page in a browser tool (e.g. Playwright) at 375, 768 and 1440 px wide, with the same content and state. Wait for fonts and images, and let animations settle.
   - Take full-page screenshots of both and compare them section by section.
   - For each section, compare size and position (`getBoundingClientRect()`) and computed font family, font size, line height, color, padding and gap.
   - Check hover, focus, the mobile menu and any other interactive state.
   - Fix unintended differences and measure again. Then report what matches, plus any remaining difference and its cause.
   - If no browser is available, say parity is unverified and list the sections the user should check by hand.

## What NOT to do

- Don't add Sanity client setup, GROQ queries, or `fetch`/`getStaticProps`/server component data loading — this step is static only.
- Don't invent a different design system than what was approved — reuse the exact values from the prototype's design summary.
- Don't restructure the existing project's conventions to fit the new page; fit the new page to the existing conventions.
