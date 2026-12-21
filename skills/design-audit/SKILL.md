---
name: design-audit
description: "Audit AI-generated web interfaces against 10 concrete AI-design signals (4+ = reads as AI-made), pick 3 real references from awesome-design-stack llms.txt, lock a DESIGN.md contract, refactor without touching logic, and re-audit before/after. Keyless."
license: CC0-1.0
compatibility: Works offline on HTML/CSS/React/Tailwind source files; optional network fetch of awesome-design-stack llms.txt and optional browser/DevTools verification.
metadata:
  repo: "awesome-design-stack"
  version: "1.0.0"
  updated: "2026-12-21"
  keys-required: "none"
---

# Design audit

Score an interface against 10 AI-design signals, pull three real references from the awesome-design-stack catalog, lock a `DESIGN.md` contract, refactor markup and copy without touching logic, then re-audit. No API keys.

## When to use

- Auditing an AI-generated landing page, SaaS marketing page, or app shell before shipping.
- Reviewing a pull request where an agent produced new UI and you need a hard score, not a vibe.
- Redesigning a page that came back generic: gradient hero, three identical cards, flat type.
- Bootstrapping a `DESIGN.md` contract for a repo that has none, so later agent runs stop guessing.

Skip when the page already scores under 4 signals, or when the task is pure business logic with no visual surface.

## The 10 AI-design signals

**Threshold: 4 or more signals = it reads as AI-generated.** Score every signal Yes/No against source and DOM. Every Yes needs evidence: `file:line` or a selector. Every No needs one sentence on why it is absent.

1. **Purple or blue gradient background in the hero**
   - How to spot: `bg-gradient-to-r from-purple-600 to-blue-600`, `from-indigo-500 via-violet-500 to-blue-500`, dark hero sections washed in `#4F46E5`, `#7C3AED`, `#2563EB`.
   - Why it reads as AI-made: it is the default "premium tech" wash every generator emits, with no link to the product's brand.
   - Fix: solid canvas or one flat brand tint behind the hero; move contrast into type scale, spacing, and a real product screenshot.

2. **Three identical cards with icon, title, and two lines of text**
   - How to spot: `grid-cols-3` of equal children, each `<div class="rounded-2xl shadow-lg p-6 text-center">` with `<Icon />`, `<h3>`, and two `<p>` lines; the same block repeated in every section.
   - Why it reads as AI-made: uniform bento grids pad page length without ranking information; nothing tells the reader what matters first.
   - Fix: rank the three items (one large lead card plus two smaller), vary column spans, or replace with a numbered list or a comparison table if the content is a sequence.

3. **Emojis used as UI icons**
   - How to spot: raw `🚀 ⚡ ✨ 🔥 💡` inside badges, feature headings, buttons, or nav items instead of an icon component.
   - Why it reads as AI-made: emoji render differently per OS, ignore the design system, and signal placeholder thinking.
   - Fix: swap to one disciplined set from the catalog (Lucide, Heroicons, Tabler) and reserve emoji for informal prose if at all.

4. **Everything centered, identical border-radius and identical shadow everywhere**
   - How to spot: every section `text-center`, every block `rounded-2xl shadow-lg`, no left-aligned long-form text, no size differences between a hero card and a footnote card.
   - Why it reads as AI-made: total symmetry and one radius mean no hierarchy and no editorial choice.
   - Fix: left-align body copy and long headings, use 2–3 deliberate radii (for example `0` for sections, `6px` for controls, `12px` for cards), and drop shadows in favor of 1px borders except for overlays.

5. **Inter everywhere, with no real hierarchy between headings and body**
   - How to spot: one `font-sans` default across the page, `text-4xl` heading sitting on `text-base` body with the same weight and tracking, no display face, no mono for data.
   - Why it reads as AI-made: a single flat type ramp is the path of least resistance; the page looks like an unstyled template at any zoom.
   - Fix: pair a display face with a body face, set explicit weights (`600`/`700` vs `400`), tighten heading tracking, add mono for code and numbers with `tabular-nums`.

6. **Generic marketing copy**
   - How to spot: "Supercharge your business with innovative solutions", "Potencia tu negocio con soluciones innovadoras", "Take your workflow to the next level".
   - Why it reads as AI-made: the sentence fits any product, so it describes nothing a buyer can verify.
   - Fix: name the object and the outcome ("Inspect failed webhooks with the raw payload and replay in one click"), use the customer's vocabulary, cut adjectives that no competitor could delete.

7. **Scroll-reveal animations on every block**
   - How to spot: `animate-in fade-in slide-in-from-bottom` or IntersectionObserver `.visible` classes on every section and card, staggered delays, no `prefers-reduced-motion` branch.
   - Why it reads as AI-made: animation applied uniformly slows reading, hides content from find-in-page, and ignores users who asked for less motion.
   - Fix: remove reveal from content blocks; keep motion only for meaningful state changes, and gate everything behind `@media (prefers-reduced-motion: reduce)`.

8. **Buttons with gradients and glow**
   - How to spot: `bg-gradient-to-r from-purple-500 to-pink-500`, `shadow-[0_0_20px_rgba(168,85,247,0.4)]`, neon `hover:shadow-purple-500/40` glows.
   - Why it reads as AI-made: glow substitutes for contrast; the button competes with the page instead of standing out of it.
   - Fix: one solid, high-contrast fill with a darker hover state, a visible `:focus-visible` ring, and no gradient inside the control.

9. **Invented testimonials with generic avatars**
   - How to spot: "Jane Doe, CEO at Acme", stock circular avatars, "Increased conversions by 340%" with no source, initials-in-a-circle placeholders.
   - Why it reads as AI-made: fabricated social proof is both an ethical and a legal problem, and readers pattern-match it instantly.
   - Fix: delete the section, or replace with verifiable proof: real logos you may use, public quotes with a link, benchmark numbers from your own docs, or raw usage stats.

10. **Zero decisions that anyone else wouldn't make**
    - How to spot: swap the logo and the palette and the page could belong to any company; no opinionated anchor, no restraint, no sector-specific layout.
    - Why it reads as AI-made: the absence of choices is the tell; generic defaults average out to a page no one chose.
    - Fix: commit to one anchor (a typeface, a single accent used sparingly, an asymmetric hero, a dense data-first layout typical of developer tools) and defend it in `DESIGN.md`.

## The 5-step workflow

1. **Read `llms.txt` and audit the 10 signals.** Fetch or read `https://raw.githubusercontent.com/fluyeporlaweb/awesome-design-stack/main/llms.txt` as the reference catalog (or read the local copy if the repo is checked out). Inspect the target page's source and DOM. Output a 10-row table: signal, Yes/No, evidence (`file:line` or selector). Apply the **4+ threshold** and state the verdict in one line.
2. **Propose 3 real references from the catalog.** Pick 3 sites, galleries, or systems that appear in `llms.txt` and fit the project's sector. For each, state what *structure* to take: layout rhythm, section order, density, information hierarchy. Copy structure, never pixels.
3. **Write a `DESIGN.md` at the repo root.** Lock palette, typography, spacing scale, border radii, and voice/tone. Start from the `DESIGN.md` template in this repository, replace every `[REPLACE]` token, and keep the file under 200 lines so agents actually read it.
4. **Rebuild the landing page following `DESIGN.md` without touching logic.** Refactor markup, styles, and copy while keeping business logic, routes, form actions, validation, and handlers intact. Pull real component primitives from the catalog (shadcn/ui, Radix, Base UI) instead of hand-rolling every button and dialog.
5. **Re-run the audit and show before vs after.** Re-score all 10 signals against the refactored page. Target: below 4, ideally 0–1. Present the before/after table plus viewport and contrast verification.

## Output format

```md
## Audit: <page or PR>

**Verdict:** 9/10 signals — reads as AI-generated (threshold: 4+).

| # | Signal | Before | Evidence | After |
|---|--------|--------|----------|-------|
| 1 | Purple/blue gradient hero | Yes | app/page.tsx:41 | No |
| 2 | Three identical cards | Yes | app/page.tsx:78 | No |
| ... | ... | ... | ... | ... |

### References (from llms.txt)
1. <name> (<url>) — borrow: <structure, not pixels>
2. ...
3. ...

### Verification checklist
- [ ] Score < 4 after refactor (target 0–1)
- [ ] Contrast: body ≥ 4.5:1, large text ≥ 3:1 (WCAG AA)
- [ ] Viewports: 360, 768, 1280, 1440 — no overflow, no clipped focus rings
- [ ] `prefers-reduced-motion: reduce` honored
- [ ] Forms, routes, and handlers unchanged from before
- [ ] No emoji icons, no gradient/glow buttons, no fake testimonials
```

Keep the table compact. One evidence cell per row; no prose paragraphs inside the table. State the threshold verdict before the table so the reader does not have to count.
