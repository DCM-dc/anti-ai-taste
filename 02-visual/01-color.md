# 02-visual / 01 · Color

## Default reflex

- **Purple-to-blue gradients** on hero text, buttons, and background blobs
- **Indigo/violet primary** (`#6366f1`, `#8b5cf6`, `#7c3aed`) as the default brand color
- **Blue-purple glow shadows** around cards and buttons (`rgba(124,58,237,0.35)`)
- **Pastel rainbow gradients** as decorative backgrounds with no semantic function
- **Gradient text** (`background: linear-gradient(...); -webkit-background-clip: text`) on headings
- **Near-black text on pure white** (`#0f172a` on `#ffffff`) with no warm or material tone
- **Saturated accent everywhere**: the same violet used for links, buttons, badges, icons, chart bars, and progress indicators
- **Color used decoratively rather than semantically**: accents do not encode state, category, or meaning

## Why the reflex exists

The training corpus for SaaS landing pages, developer tools, and AI products converged on a small set of palette patterns. Purple became associated with "AI" and "modern" because early generative-product marketing used it heavily, and RLHF reward models learned to favor polished, high-contrast, "premium" looking pages.

The result is a **distributional average**: a page that uses indigo gradients and violet accents looks like thousands of other AI products because it *is* the average of what the model saw.

This is not a claim that purple is objectively bad. It is a claim that purple is the modal answer when the prompt gives no brand, domain, or material source.

## Bad example (the default, annotated)

```html
<section class="hero" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);">
  <h1 style="background: linear-gradient(90deg, #fff, #c4b5fd); -webkit-background-clip: text; color: transparent;">
    Build smarter with AI
  </h1>
  <button style="background: #8b5cf6; box-shadow: 0 8px 24px rgba(139,92,246,0.4);">
    Get started
  </button>
</section>
```

**Why this smells:**
- The gradient carries no information about what the product does.
- The violet glow is the same shadow on every CTA across the industry.
- Gradient text is used as a novelty effect, not for hierarchy.
- The palette could be a chatbot, a CRM, a music app, or a crypto exchange — there is no domain signal.

## Good example (source-driven, annotated)

A field-maintenance app for water utilities might use:

- Base: warm paper `#f7f4ec` (field forms, printed work orders)
- Ink: deep slate-green `#1f2a24` (not pure black; easier on field tablets in sunlight)
- Primary action: hydraulic blue `#0b6e99` (water, but a specific industrial blue, not indigo)
- Warning: amber `#b45309` (pipe pressure alerts)
- Danger: brick red `#9b2c2c` (leak severity)
- Success: moss green `#3f6212` (service restored)

Each color has a job: paper for the field-form material, slate for readability, blue for water semantics, and the status colors for operational state. The palette is derivable from the domain and the reading context, not from "AI product."

## The purple-gradient default

The purple gradient is a **cliché, not a ban**.

- If the brand's actual logo, product identity, or historical material uses purple, keep it.
- If the gradient encodes a real visual metaphor (e.g., a model's embedding space, a flow of data, a spectrum), it may be justified — but the metaphor should be visible in the product itself, not just the hero background.
- If the only reason is "it looks modern," replace it with a source-driven palette.

The same logic applies to any color: the question is not "is this color overused?" but "does this color have a source in the brief, brand, domain, material, or user context?"

## The second-wave "tasteful" palette default

After the purple-gradient cluster became recognizable, a second cluster appeared in vendor design guidance and community observations: a warm cream or paper background (for example, near `#F4F1EA`), a high-contrast serif display, and a terracotta or warm-clay accent (often near `#D97757`). Another branch uses a near-black surface with one acid-green or vermilion accent.

This is not a ban. Cream, serif, and clay can be the right answer for editorial, literary, culinary, archival, craft, or material-realistic products. The failure is the same default process in a new costume: choosing the palette because it is the current "non-AI" look rather than because the product, audience, and material context support it.

**Evidence boundary:** Anthropic's public `frontend-design` skill lists these as current generated-page clusters and notes that `#D97757` is tied to Anthropic's own interaction accent; late-2026 community audits and design write-ups also describe cream, beige, and rust as a rising "tasteful" template. These sources establish vendor guidance and observed community discussion, not a measured model-frequency claim. Treat the hex values as examples, not universal tokens.

Check before using this cluster:

- Does the warm neutral come from the subject's paper, fabric, food, archive, packaging, or brand material?
- Does the serif display have a real typographic role, or is it only a "literary" signal?
- Is the clay or terracotta accent used for meaningful actions and states, with contrast checked on the actual background?
- If the page uses near-black plus acid green or vermilion, is the high-energy accent tied to actual feedback semantics rather than applied everywhere?
- Would the same palette be selected for a different brief with no material reason? If yes, it is a template swap.

## The dark-mode contrast default

AI-generated dark mode often uses `#0f172a` or `#111827` backgrounds with `#94a3b8` or `#9ca3af` body text. The problem is not dark mode itself; it is that the text contrast frequently falls below WCAG AA for body copy, and the background is a generic blue-slate rather than a material surface.

Dark mode should be designed as a separate surface system:

- Background: `#121212` or a material-tinted variant, not the same blue-slate as a light-mode shadow
- Surface: `#1e1e1e` / `#242424` with visible elevation
- Primary text: `#e8e8e8` or warmer, not `#94a3b8` for paragraphs
- Accent: adjusted for dark backgrounds (a color that passes contrast on the actual surface, not the light-mode hex copied unchanged)

## The green/teal gradient rule

Green-to-teal gradients appear in AI output for sustainability, health, fintech, and "growth" products. Same rule as purple: if the gradient is decorative, cut it. If it represents a real semantic transition (e.g., progress from warning to healthy), use a discrete scale with labels and verify contrast.

## Heuristic questions

1. **Where did each color come from?** Brand, domain semantics, material, locale, user context, or "modern AI aesthetic"?
2. **Can the palette be described without mentioning the model?** If the only description is "clean, modern, professional," it has no source.
3. **Does every accent color encode something?** State, category, action, or hierarchy — not decoration.
4. **Is the gradient doing work?** If removed, does any information, metaphor, or hierarchy disappear?
5. **Does the palette survive a domain swap?** If the same colors would fit a completely unrelated product, it is a default, not a choice.
6. **Does the dark mode have its own surface system?** Not just inverted light mode with lower-contrast gray text.
7. **Are status colors distinguishable for the actual users?** Check color-blindness, sunlight readability, and contrast on the real background.

## Instruction template

```
Choose a palette. Before generating, state the source of each color:

- Base surface: ___ (source: brand / material / locale / context)
- Primary ink: ___ (source: readability / material)
- Primary action: ___ (source: brand / domain semantics)
- Success / warning / danger: ___ (source: operational state)
- Accent: ___ (source: semantic role, not "modern" or "AI")

If a gradient is used, state what it represents. If it represents nothing,
replace it with a flat surface or a semantic scale.

Do not default to indigo/violet, purple glow, or gradient text unless the
brand or domain specifically requires it. Do not swap that reflex for a
cream/serif/terracotta or near-black/acid-accent cluster unless the same
source test supports it.
```

## Historical default appendix

The following were common AI-product defaults in the 2024–2025 period. They are not banned; they are recorded so the guide can recognize them and so the rationale survives even when models stop producing them:

- Indigo/violet primary (`#6366f1`, `#8b5cf6`, `#7c3aed`)
- Purple-to-blue hero gradients
- Violet glow shadows (`rgba(124,58,237,0.35)`)
- Gradient clip text on headings
- Blue-slate dark backgrounds (`#0f172a`, `#111827`) with muted gray body text
- Pastel rainbow decorative gradients

The 2026-12 calibration added the then-current cream/terracotta and acid-accent second-wave observations; see `VERSION.md` and `calibration-logs/2026-12-27.md`.
