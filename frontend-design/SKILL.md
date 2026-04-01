---
name: frontend-design
description: 'Create distinctive, production-grade frontend interfaces with high design quality. Use when: building web components, pages, artifacts, posters, dashboards, landing pages, React/Vue/Svelte components, HTML/CSS layouts, styling/beautifying web UI, or any frontend design task. Generates creative, polished code with unique aesthetics — never generic AI slop.'
argument-hint: 'Describe what to build, its purpose, and any style preferences'
license: Complete terms in LICENSE.txt
---

# Frontend Design Skill

Build distinctive, production-grade frontend interfaces. Every output must look like it was crafted by a senior designer — never template-driven, never repetitive.

## CRITICAL: Anti-Repetition System

**The #1 rule: NEVER produce similar-looking designs across different requests.**

Before choosing any aesthetic direction, generate a **Design Seed** by combining:
1. The first letter of each word in the user's request (e.g., "build a dashboard for weather" → "b-a-d-f-w")
2. The current day of month (odd = dark theme bias, even = light theme bias)
3. The content domain (finance, food, health, etc.)

Use this seed to select from the [design archetypes](./references/design-archetypes.md) — you MUST pick a DIFFERENT archetype each time. Cross-reference the archetype list and avoid the most common picks (Neo-Brutalist and Glassmorphism are overused — only pick these if the domain demands it).

**Banned defaults** — NEVER use these unless explicitly requested:
- Purple-on-white gradient schemes
- Inter, Roboto, Arial, system-ui, Space Grotesk as primary fonts
- Card grids with uniform border-radius and box-shadow
- Generic hero-section → features-grid → testimonials → CTA layouts
- Blue primary + gray secondary color schemes
- Tailwind default colors without customization

## Procedure

### Step 1: Understand Context
- **What** is being built? (component, page, full app)
- **Who** uses it? (developers, consumers, enterprise, children)
- **Where** does it live? (standalone, embedded, mobile-first)
- **What framework?** Detect from codebase, or default to vanilla HTML/CSS/JS for standalone requests

### Step 2: Choose Aesthetic Direction
Load and consult [design archetypes](./references/design-archetypes.md). Select ONE archetype using the Design Seed method. Then customize:

1. **Pick archetype** → Read its font, color, and layout guidance
2. **Adapt to domain** → A "Neo-Brutalist" restaurant site looks different from a "Neo-Brutalist" dev tool
3. **Choose ONE signature element** — the thing that makes this design unforgettable:
   - A dramatic full-screen animation on load
   - Custom cursor that changes per section
   - Diagonal clip-path section transitions
   - Scroll-triggered parallax storytelling
   - A bold oversized element that breaks the grid
   - Micro-interactions on every interactive element
   - Textured backgrounds with animated grain/noise
   - Split-screen asymmetric layout

### Step 3: Select Typography
Load [font pairings](./references/font-pairings.md). Pick a pairing that matches the archetype. Rules:
- Always load fonts via Google Fonts or Fontshare CDN — never rely on system fonts
- Display font for headings, body font for text — never use the same font for both (unless the archetype calls for it, like monospace themes)
- Set `font-display: swap` for performance
- Use meaningful `font-weight` variations — don't just bold everything

### Step 4: Build Color System
Load [color systems](./references/color-systems.md). Either pick a ready-made palette or derive one using the domain method. Rules:
- Define ALL colors as CSS custom properties on `:root`
- Every palette needs: `--bg`, `--surface`, `--text`, `--primary`, `--accent`, `--muted`
- Test contrast ratios mentally: light text on dark, dark text on light (4.5:1 minimum)
- One DOMINANT color + one SHARP accent beats evenly distributed colors

### Step 5: Implement Code
Write complete, working code. Framework detection:
- If React/Vue/Svelte/etc in project → use that framework idiomatically
- If standalone request → single HTML file with embedded CSS/JS
- If complex → separate files with clear structure

**Code quality checklist:**
- [ ] Semantic HTML (`<header>`, `<main>`, `<section>`, `<article>`, `<nav>`)
- [ ] CSS custom properties for all colors and spacing
- [ ] Responsive design: mobile-first, works at 320px-1920px+
- [ ] Keyboard navigable: focus states on all interactive elements
- [ ] Smooth animations: use `transform` and `opacity` for 60fps
- [ ] Loading state: fonts loaded before first paint (`font-display: swap`)
- [ ] Reduceed motion: `@media (prefers-reduced-motion: reduce)` disables animations

### Step 6: Add Atmosphere
After the core layout works, add the finishing layer:
- **Background texture**: noise overlay, gradient mesh, pattern, or animated gradient
- **Transitions**: hover states on ALL interactive elements
- **Scroll effects**: at minimum, fade-in on scroll for content sections
- **Micro-details**: custom selection color, smooth scroll behavior, cursor changes

## Design Execution Standards

### Typography Rules
- Headlines: dramatic size (clamp(2rem, 5vw, 5rem) for responsive scaling)
- Body: readable (16-18px, line-height 1.5-1.7)
- Letter-spacing: use it intentionally — tight for large text, normal for body
- Never center-align body paragraphs longer than 3 lines

### Layout Rules
- Max content width: 1200-1400px, centered with auto margins
- Section padding: generous (clamp(3rem, 8vw, 8rem) vertical)
- Don't fear asymmetry — off-center hero text, overlapping elements
- CSS Grid for complex layouts, Flexbox for component alignment
- At least ONE layout element should break expectations (overlap, bleed, diagonal)

### Animation Rules
- Page load: staggered entrance animations (opacity + translateY, 200ms delay between elements)
- Scroll: IntersectionObserver for reveal animations — never animate everything at once
- Hover: transform + transition for buttons/cards (scale, translateY, shadow change)
- Duration: 200-400ms for micro-interactions, 600-1000ms for page transitions
- Easing: `cubic-bezier(0.22, 1, 0.36, 1)` for smooth deceleration
- ALWAYS include `@media (prefers-reduced-motion: reduce)` to disable animations

### Responsive Rules
- Mobile-first: start with single column, expand with `min-width` breakpoints
- Breakpoints: 640px (sm), 768px (md), 1024px (lg), 1280px (xl)
- Touch targets: minimum 44x44px on mobile
- Font scaling: use `clamp()` for fluid typography
- Images: `max-width: 100%; height: auto;`
- Test mental model: does this work if someone rotates their phone?

## Final Check

Before delivering, verify:
1. Does this look like it was designed by a human with taste, or does it look AI-generated?
2. Could someone identify the aesthetic direction in one word?
3. Is there at least ONE element that surprises or delights?
4. Would this look good in a design portfolio?
5. Is it DIFFERENT from the last frontend you built?

If any answer is "no" — go back and push harder on the aesthetic direction.
