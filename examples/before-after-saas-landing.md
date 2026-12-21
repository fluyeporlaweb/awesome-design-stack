# Before and after: refactoring an AI-generated SaaS landing page

**Type:** Worked reference case (fictional product: *Tracekit*, a local and CI webhook debugger for backend teams).
**Workflow used:** [`skills/design-audit/SKILL.md`](../skills/design-audit/SKILL.md) (5-step workflow, 10-signal audit, 4+ threshold) + [`DESIGN.md`](../DESIGN.md).
**Note:** No real client data or testimonials are invented. All contrast ratios are computed directly from the declared hex pairs.

---

## Step 1 — Read `llms.txt` and audit the 10 signals (Before)

### Before snippet (`app/page.tsx`)

Typical output from an unguided "build me a modern SaaS landing page" prompt:

```tsx
export default function HomePage() {
  return (
    <main className="bg-slate-950 text-white text-center font-sans">
      {/* Hero */}
      <section className="py-24 px-6 bg-gradient-to-br from-purple-700 via-indigo-800 to-blue-900">
        <span className="inline-block px-4 py-1 rounded-full bg-white/10 text-sm mb-4">
          ✨ Next-gen AI Webhook Platform
        </span>
        <h1 className="text-4xl font-semibold mb-4">
          Supercharge your business with innovative webhook solutions
        </h1>
        <p className="text-slate-300 max-w-xl mx-auto mb-8">
          Streamline your developer workflow and unlock seamless integrations at scale.
        </p>
        <form action="/api/waitlist" method="post" className="flex justify-center gap-3">
          <input name="email" type="email" required placeholder="you@company.com" className="rounded-2xl px-4 py-3 text-slate-900" />
          <button
            type="submit"
            className="rounded-2xl px-6 py-3 bg-gradient-to-r from-purple-500 to-blue-500 shadow-[0_0_24px_rgba(139,92,246,0.55)] font-medium"
          >
            🚀 Get Started Free
          </button>
        </form>
      </section>

      {/* Features */}
      <section className="py-24 px-6 max-w-6xl mx-auto" data-aos="fade-up">
        <h2 className="text-3xl font-semibold mb-12">Powerful Features</h2>
        <div className="grid grid-cols-3 gap-6">
          <div className="rounded-2xl shadow-lg bg-slate-900 p-6" data-aos="fade-up">
            <div className="text-3xl mb-3">⚡</div>
            <h3 className="text-lg font-medium mb-2">Lightning Fast</h3>
            <p className="text-slate-400 text-sm">Inspect every event in real time with zero latency.</p>
          </div>
          <div className="rounded-2xl shadow-lg bg-slate-900 p-6" data-aos="fade-up">
            <div className="text-3xl mb-3">🔒</div>
            <h3 className="text-lg font-medium mb-2">Enterprise Security</h3>
            <p className="text-slate-400 text-sm">End-to-end encryption built for modern teams.</p>
          </div>
          <div className="rounded-2xl shadow-lg bg-slate-900 p-6" data-aos="fade-up">
            <div className="text-3xl mb-3">🔥</div>
            <h3 className="text-lg font-medium mb-2">Effortless Replay</h3>
            <p className="text-slate-400 text-sm">Re-run failed webhooks with a single click.</p>
          </div>
        </div>
      </section>

      {/* Testimonials */}
      <section className="py-24 px-6 max-w-4xl mx-auto" data-aos="fade-up">
        <div className="rounded-2xl shadow-lg bg-slate-900 p-6">
          <img src="/avatars/jane-placeholder.png" alt="Jane Doe" className="w-12 h-12 rounded-full mx-auto mb-3" />
          <p className="text-slate-300">"Tracekit boosted our team productivity by 300% overnight!"</p>
          <span className="text-slate-400 text-sm">Jane Doe — CTO at Acme Cloud</span>
        </div>
      </section>
    </main>
  );
}
```

### 10-signal audit scorecard (Before)

**Verdict:** **10/10 signals triggered** — reads as AI-generated (threshold: **4+**).

| # | Signal | Before | Evidence |
|---|--------|--------|----------|
| 1 | Purple or blue gradient background in the hero | Yes | `section` hero: `bg-gradient-to-br from-purple-700 via-indigo-800 to-blue-900` |
| 2 | Three identical cards with icon, title, and two lines | Yes | Features `grid-cols-3`: three identical `rounded-2xl shadow-lg bg-slate-900 p-6` blocks |
| 3 | Emojis used as UI icons | Yes | `✨`, `🚀`, `⚡`, `🔒`, `🔥` inside badge, CTA button, and cards |
| 4 | Everything centered, identical radius and shadow everywhere | Yes | `main` has `text-center`; inputs, buttons, cards, and testimonial all use `rounded-2xl` + `shadow-lg` |
| 5 | Inter everywhere, no real hierarchy between headings and body | Yes | Single `font-sans` across page; H1 is `text-4xl font-semibold` with default tracking and no display or mono pairing |
| 6 | Generic marketing copy | Yes | "Supercharge your business with innovative webhook solutions", "Streamline your developer workflow" |
| 7 | Scroll-reveal animations on every block | Yes | `data-aos="fade-up"` on every section and every feature card, no `prefers-reduced-motion` |
| 8 | Buttons with gradients and glow | Yes | Submit button uses `bg-gradient-to-r from-purple-500 to-blue-500 shadow-[0_0_24px_rgba(139,92,246,0.55)]` |
| 9 | Invented testimonials with generic avatars | Yes | "Jane Doe — CTO at Acme Cloud", placeholder avatar, unsourced "300% overnight" claim |
| 10 | Zero decisions that anyone else wouldn't make | Yes | Swapping the name "Tracekit" makes the page fit any generic SaaS prompt |

---

## Step 2 — Propose 3 real references from `llms.txt`

Selected from [`llms.txt`](../llms.txt) (copy structure, never pixels):

1. **[Land-book](https://land-book.com)** *(Inspiration galleries)* — borrow: left-aligned split hero that pairs one concrete headline + form on the left with a real product artifact (a raw webhook payload + status diff) on the right.
2. **[Material 3](https://m3.material.io)** *(Design systems and guidelines)* — borrow: strict surface and contrast hierarchy (canvas vs elevated surface separated by 1px borders instead of stacked drop shadows) and explicit WCAG AA token pairings.
3. **[Lucide](https://lucide.dev)** *(Icons)* — borrow: one consistent 16px, 1.75px-stroke monochrome icon set replacing all raw emojis, paired with accessible primitives from the UI components catalog (such as Radix / shadcn/ui) instead of hand-rolled controls.

---

## Step 3 — Lock `DESIGN.md` at the repo root

Key locked decisions derived from [`DESIGN.md`](../DESIGN.md):

- **Palette:** warm off-white canvas `#FAFAF9`, white panel surface `#FFFFFF`, `#E5E5E2` 1px hairlines, primary ink `#141413` (**17.6:1** on `#FAFAF9`), secondary ink `#52524E` (**7.5:1** on `#FAFAF9`), single cobalt accent `#0F62FE` with `#FFFFFF` label (**5.0:1**) and solid hover `#0043CE`.
- **Typography:** `Newsreader` (editorial display H1, tight `-0.03em` tracking), `IBM Plex Sans` (body/UI), `JetBrains Mono` with `tabular-nums` (HTTP status codes, latency ms, JSON payloads).
- **Layout rhythm:** left-aligned `7/5` hero split (`py-16`), tight `40px` CLI install strip, asymmetric `2:1` feature breakdown (one lead replay workflow + two compact technical specs). No fake testimonials section; replaced by a verifiable HTTP replay trace.
- **Radii & borders:** `0` on full-width strips, `6px` on inputs/buttons, `10px` on the payload frame; `1px` borders, zero static card shadows.
- **Logic invariant:** keep `<form action="/api/waitlist" method="post">` and `name="email" type="email" required` unchanged.

---

## Step 4 — Rebuild following `DESIGN.md` without touching logic (After)

```tsx
import { Terminal, RotateCcw, ShieldCheck } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";

export default function HomePage() {
  return (
    <main className="min-h-screen bg-[#FAFAF9] text-[#141413] font-sans antialiased">
      {/* Split hero — left-aligned copy + real webhook trace */}
      <section className="mx-auto max-w-[1120px] px-6 py-16 md:py-24 grid gap-12 md:grid-cols-12 items-start">
        <div className="md:col-span-7 space-y-6">
          <p className="font-mono text-xs uppercase tracking-wider text-[#52524E]">
            Local &amp; CI webhook debugger
          </p>
          <h1 className="font-display text-4xl md:text-6xl font-semibold leading-[1.05] tracking-[-0.03em]">
            Inspect failed webhooks with the raw payload and replay in one click.
          </h1>
          <p className="text-base leading-relaxed text-[#52524E] max-w-[60ch]">
            Capture Stripe, GitHub, and custom POST deliveries locally, diff headers and HMAC signatures, and re-run any event against localhost without re-triggering checkout.
          </p>

          {/* Identical form action and field contract */}
          <form action="/api/waitlist" method="post" className="flex flex-col sm:flex-row gap-3 max-w-md pt-2">
            <label htmlFor="waitlist-email" className="sr-only">Work email</label>
            <Input
              id="waitlist-email"
              name="email"
              type="email"
              required
              placeholder="you@company.com"
              className="rounded-[6px] border-[#C8C8C3] bg-white text-[#141413] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#0F62FE]"
            />
            <Button
              type="submit"
              className="rounded-[6px] bg-[#0F62FE] hover:bg-[#0043CE] text-white font-medium px-5 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#0F62FE] motion-reduce:transition-none"
            >
              Request CLI access
            </Button>
          </form>
        </div>

        <aside
          aria-label="Sample captured webhook delivery"
          className="md:col-span-5 rounded-[10px] border border-[#E5E5E2] bg-white p-5 font-mono text-xs leading-6 tabular-nums"
        >
          <div className="flex items-center justify-between border-b border-[#E5E5E2] pb-3 mb-3">
            <span className="font-medium text-[#141413]">POST /webhooks/stripe</span>
            <span className="text-[#B91C1C]">500 · 142 ms</span>
          </div>
          <pre className="overflow-x-auto text-[#52524E]">{
`{
  "id": "evt_1QX9k2",
  "type": "invoice.payment_failed",
  "signature_valid": true,
  "attempt": 3
}`
          }</pre>
        </aside>
      </section>

      {/* Asymmetric capability breakdown — ranked lead + 2 concise rows */}
      <section className="border-t border-[#E5E5E2] bg-white">
        <div className="mx-auto max-w-[1120px] px-6 py-16 grid gap-10 md:grid-cols-12">
          <div className="md:col-span-7 space-y-3">
            <div className="inline-flex items-center gap-2 text-sm font-medium text-[#141413]">
              <RotateCcw className="h-4 w-4 text-[#0F62FE]" aria-hidden="true" />
              Deterministic replay against localhost
            </div>
            <h2 className="text-2xl font-semibold tracking-[-0.02em]">
              Fix the handler once, replay the exact failing request ten times.
            </h2>
            <p className="text-[#52524E] max-w-[58ch]">
              Tracekit stores raw bytes, headers, and timestamps so HMAC verification behaves identically during local debugging and CI regression tests.
            </p>
          </div>

          <dl className="md:col-span-5 space-y-6 border-t md:border-t-0 md:border-l border-[#E5E5E2] pt-6 md:pt-0 md:pl-8">
            <div>
              <dt className="flex items-center gap-2 text-sm font-semibold text-[#141413]">
                <Terminal className="h-4 w-4 text-[#52524E]" aria-hidden="true" />
                Single binary, zero tunnel config
              </dt>
              <dd className="mt-1 text-sm text-[#52524E]">
                Forward inbound webhooks to any local port with one command; logs stay on disk.
              </dd>
            </div>
            <div>
              <dt className="flex items-center gap-2 text-sm font-semibold text-[#141413]">
                <ShieldCheck className="h-4 w-4 text-[#52524E]" aria-hidden="true" />
                Signature diff before you deploy
              </dt>
              <dd className="mt-1 text-sm text-[#52524E]">
                Flags mismatched signing secrets, stale timestamps, and body-parser mutations automatically.
              </dd>
            </div>
          </dl>
        </div>
      </section>
    </main>
  );
}
```

---

## Step 5 — Re-audit before vs after

**After verdict:** **0/10 signals triggered** — passes (threshold: **< 4**).

| # | Signal | Before | After | What changed |
|---|--------|--------|-------|--------------|
| 1 | Purple or blue gradient background in the hero | Yes | No | Replaced with solid `#FAFAF9` canvas and white surface bands |
| 2 | Three identical cards with icon, title, and two lines | Yes | No | Replaced with ranked `7/5` lead narrative + `<dl>` specification column |
| 3 | Emojis used as UI icons | Yes | No | Replaced all 5 emojis with monochrome 16px Lucide icons |
| 4 | Everything centered, identical radius and shadow everywhere | Yes | No | Left-aligned layout; `0` / `6px` / `10px` radii; `1px` borders instead of `shadow-lg` |
| 5 | Inter everywhere, no real hierarchy | Yes | No | `Newsreader` display H1 + `IBM Plex Sans` body + `JetBrains Mono` `tabular-nums` |
| 6 | Generic marketing copy | Yes | No | Concrete webhook debugging copy naming payloads, HMAC signatures, and localhost replay |
| 7 | Scroll-reveal animations on every block | Yes | No | Removed all `data-aos` reveals; added `motion-reduce:transition-none` |
| 8 | Buttons with gradients and glow | Yes | No | Solid `#0F62FE` fill with `#0043CE` hover and visible `:focus-visible` outline |
| 9 | Invented testimonials with generic avatars | Yes | No | Deleted fabricated quote; showed an inspectable webhook trace instead |
| 10 | Zero decisions that anyone else wouldn't make | Yes | No | Editorial serif headline + raw JSON terminal card tailored to backend developers |

### Verification checklist
- [x] Score < 4 after refactor (**0/10**)
- [x] Contrast: primary text **17.6:1**, secondary text **7.5:1**, primary button **5.0:1** (all ≥ WCAG AA)
- [x] Viewports checked: `360px`, `768px`, `1280px`, `1440px` — responsive grid stacks cleanly, `overflow-x-auto` isolates wide JSON lines
- [x] `prefers-reduced-motion: reduce` honored
- [x] `<form action="/api/waitlist" method="post">` and `email` field contract unchanged
