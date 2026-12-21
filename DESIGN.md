# DESIGN.md

> Drop-in design contract for coding agents (Claude Code, Cursor, OpenCode, Codex, Hermes).
> Copy this file to your repository root, replace every `[REPLACE]` value, and point your agent to it before generating or refactoring UI.

## 1. Product, sector, and tone

- **Product:** `[REPLACE: product name and one-line job — e.g. Tracekit, local and CI webhook debugger for backend teams]`
- **Sector:** `[REPLACE: developer tools / B2B SaaS / fintech / editorial / e-commerce]`
- **Visual personality:** `[REPLACE: 3 concrete adjectives — e.g. quiet, technical, high-contrast]`
- **Copy voice:** concrete, verifiable, short sentences. Name the object and the outcome. Never write generic marketing filler ("Supercharge your business with innovative solutions").

### Structural references (from `llms.txt`)

Copy structure, pacing, and density — never pixels or brand assets.

1. `[REPLACE: Reference 1 name + URL from awesome-design-stack llms.txt]` — borrow: `[REPLACE: e.g. asymmetric hero split and single primary CTA]`
2. `[REPLACE: Reference 2 name + URL from awesome-design-stack llms.txt]` — borrow: `[REPLACE: e.g. dense feature table instead of equal cards]`
3. `[REPLACE: Reference 3 name + URL from awesome-design-stack llms.txt]` — borrow: `[REPLACE: e.g. neutral surface hierarchy and 1px hairline borders]`

## 2. Color palette

Define one canvas, one elevated surface, one hairline border, two text tiers, and **one** accent color. Never use gradients as a substitute for contrast.

```css
:root {
  --bg-canvas: #fafaf9;       /* [REPLACE] main page background */
  --bg-surface: #ffffff;      /* [REPLACE] cards, code blocks, panels */
  --bg-subtle: #f4f4f2;       /* [REPLACE] secondary bands, hover fills */
  --border-subtle: #e5e5e2;   /* [REPLACE] 1px hairlines */
  --border-strong: #c8c8c3;   /* [REPLACE] active inputs, focused panels */

  --text-primary: #141413;    /* [REPLACE] >= 12:1 on --bg-canvas */
  --text-secondary: #52524e;  /* [REPLACE] >= 7:1 on --bg-canvas (WCAG AAA) */
  --text-muted: #6e6e68;      /* [REPLACE] >= 4.5:1 on --bg-canvas (WCAG AA min) */

  --accent: #0f62fe;          /* [REPLACE] single brand accent */
  --accent-hover: #0043ce;    /* [REPLACE] darker solid hover state */
  --accent-fg: #ffffff;       /* [REPLACE] >= 4.5:1 on --accent */

  --status-ok: #15803d;
  --status-warn: #b45309;
  --status-error: #b91c1c;
}
```

- Minimum contrast: **4.5:1** for body text, **3:1** for large headings (≥ 24px or 18.66px bold) and UI controls (WCAG AA).
- Accent color covers ≤ 10% of the viewport (primary CTA, active tab, key link).

## 3. Typography

Do not default to Inter everywhere with flat sizing. Pair a distinct display or editorial face with a readable body face and a monospace face for code, shortcuts, and metrics.

- **Display / headings:** `[REPLACE: e.g. "Instrument Serif", "Space Grotesk", or "Newsreader", serif/sans]`
- **Body / UI:** `[REPLACE: e.g. "Plus Jakarta Sans" or "IBM Plex Sans", system-ui, sans-serif]`
- **Monospace / metrics:** `[REPLACE: e.g. "JetBrains Mono" or "IBM Plex Mono", ui-monospace, monospace]`

| Role | Size | Weight | Line height | Letter spacing |
|------|------|--------|-------------|----------------|
| H1 | `clamp(2.25rem, 4.5vw, 3.75rem)` | 600–700 | 1.05 | `-0.03em` |
| H2 | `clamp(1.5rem, 2.5vw, 2.25rem)` | 600 | 1.15 | `-0.02em` |
| H3 | `1.125rem` | 600 | 1.3 | `-0.01em` |
| Body | `1rem` (16px) | 400 | 1.6 | `0` |
| Small / meta | `0.875rem` (14px) | 400–500 | 1.45 | `0` |
| Code / KPI | `0.875rem` | 400–500 | 1.5 | `0` + `font-variant-numeric: tabular-nums` |

- Limit long-form prose to `60ch–65ch` max width.
- Left-align body copy and multi-line headings; avoid centering entire pages.

## 4. Spacing scale and layout rhythm

- **Base unit:** `4px` (`4, 8, 12, 16, 24, 32, 48, 64, 96`).
- **Max container width:** `1120px` (`70rem`) with `16px–24px` horizontal padding.
- **Section rhythm:** vary vertical density intentionally instead of repeating `py-24` everywhere (e.g. tight `48px` proof strip, generous `96px` hero, `64px` feature breakdown).
- **Asymmetry:** use 2-column splits (`7/5` or `6/6`), ranked lead + secondary cards, or structured tables rather than uniform 3-column centered card grids.
- **Breakpoints to verify:** `360px`, `768px`, `1280px`, `1440px`. Zero horizontal overflow.

## 5. Radii, borders, and elevation

- **Radii (deliberate, not identical everywhere):**
  - Full-width sections / strips: `0`
  - Inputs, buttons, tags: `6px`
  - Panels, cards, code frames: `10px`
- **Borders:** prefer `1px solid var(--border-subtle)` over drop shadows.
- **Shadows:** reserved strictly for floating overlays (menus, dialogs, popovers). Never apply uniform `shadow-lg` to static cards or glowing colored shadows to buttons.

## 6. Component library and interactive states

- **Component library:** `[REPLACE: e.g. shadcn/ui + Radix primitives / Base UI / Ark UI]` — use real, accessible primitives instead of hand-rolling buttons, modals, or tabs.
- **Icon set:** `[REPLACE: e.g. Lucide, 1.75px stroke, 16px–20px]` — one set across the entire product. Never use raw emojis as UI icons.
- **Primary button:** solid `--accent` fill, `--accent-fg` text, solid `--accent-hover` on hover. No gradient, no glow.
- **Secondary button:** `--bg-surface` fill, `1px solid var(--border-strong)`, `--text-primary` text.
- **Focus state:** explicit `:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }` on every interactive element.

## 7. Motion and accessibility

- Animate only purposeful state transitions (`150ms–220ms`, `ease-out`, `transform` and `opacity` only).
- Do not attach scroll-reveal animations to content blocks.
- Always honor `@media (prefers-reduced-motion: reduce)` by disabling non-essential transitions and transforms.
- Use semantic HTML (`<header>`, `<main>`, `<nav>`, `<section>`, `<button>`, `<a>`). Never use clickable `<div>`s.

## 8. Anti-slop guardrails (the 10 signals)

Never ship a page that triggers 4 or more of these signals (see [`skills/design-audit/SKILL.md`](skills/design-audit/SKILL.md)):

1. No purple or blue gradient background in the hero.
2. No three identical cards with icon, title, and two lines of text.
3. No emojis acting as UI icons.
4. No everything-centered layout with identical border-radius and shadow everywhere.
5. No Inter everywhere without real heading-to-body hierarchy.
6. No generic marketing copy ("Supercharge your business with innovative solutions").
7. No scroll-reveal animations on every block.
8. No gradient or glowing buttons.
9. No invented testimonials with generic avatars.
10. No default choices anyone else would make — defend at least one opinionated visual anchor above.

## 9. Pre-ship verification checklist

- [ ] Re-run `design-audit` skill: score < 4 signals (target 0–1).
- [ ] WCAG AA contrast verified for body (≥ 4.5:1) and large text / controls (≥ 3:1).
- [ ] Checked at `360px`, `768px`, `1280px`, and `1440px` — zero horizontal overflow, no clipped focus rings.
- [ ] `prefers-reduced-motion: reduce` leaves all content immediately readable.
- [ ] Business logic, routes, forms, and handlers untouched from before the visual refactor.
