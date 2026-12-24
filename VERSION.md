# VERSION

> This guide is calibrated against a moving target. AI defaults drift
> as models are updated; this file tracks which version this repo was
> last calibrated against, and how to re-calibrate.

## Why this file exists

The framework's "default reflex" examples (indigo gradient, Inter,
`rounded-2xl`, "delve," "leverage") are *surface tells* — they're
specific to the current generation of mainstream LLMs. As models
evolve, the surface tells move. See `07-paradoxes/04-structural-vs-surface.md`:

- **Structural tells** (transformer-shaped sentence patterns,
  averaging-toward-the-centroid color choices, refusal to commit
  to a specific source) are stable across model generations. The
  framework's principles address these and remain valid.
- **Surface tells** (this specific shade of indigo, this specific
  font, this specific word) drift. The framework's *examples* need
  recalibrating as models change.

Without a version declaration, a reader can't tell whether the
examples in this repo are still accurate or have gone stale.

---

## Current calibration

| Field | Value |
|---|---|
| Last calibrated | 2026-12-24 (directional public-evidence review plus two measured 2026 corpus studies; formal 5–10 sample audit not run in this pass) |
| Calibrated against | Public Dec 23–24 2026 audits: dev.to 1,100-page design bench, Paralect 21-pattern list, Sitepeel guide, Zdroják generic-site anatomy, laiso UI-smell note; Zenodo record 24382969 seven-language matched-pair study and record 22028378 rewrite-vocabulary fingerprint study. GLM 5.4 open weights, Gemini 4.1 Carbon/Argon, and Meta Muse Spark release pages were rechecked; none has a public unconstrained landing-page or prose-output audit in this window, so no model-specific tell was inferred from launch alone. |
| Next review due | 2027-06 |
| Surface-tell status | The 2024–2025 defaults (indigo/violet gradient, Inter-everywhere, `rounded-2xl`, "delve/leverage/foster," "not X but Y," hero→3-col→pricing→footer grammar) still appear in 2026 landing-page and prose audits. Public audits also report recurring newer defaults: Space Grotesk / Instrument Serif / Geist / DM Sans / Satoshi pairings, dark-mode contrast failures, colored glows, Lucide-only icon sets with bolt/sparkles/brain, bento-tile layout variants, pulse/shimmer loops, model-family corrective-framing phrases, residual chatbot opener/closer phrases, monospace ALL-CAPS eyebrow labels, repeated colored top-border accent strips and nested cards, unsupported local-processing boilerplate in UI copy, repeated card side accent bars, structure-announcement / emphasis-crutch / one-line-closer phrases, unsourced social-proof customer counts, an oversized hero big-number stats strip without a measured source, gradient-clipped headline text (`bg-clip-text`), the connective thereby, transition/framing filler phrases, reported Argon-family stock phrases, emphatic adjectives, and formal transitions, plus marketing pages that substitute icons or abstract shapes for a real product asset, mid-2026 safer replacement words quietly, steady, practical, prioritize, rotated floating sticker badges, emoji repeated in action buttons, meaningless repeated status dots and marker pills, and measured corpus-study markers key, essential, especially, "in short", employed, constitutes, within. |
| Structural-tell status | Principles remain valid. The "name a source" rule, the three-tier source classification, the decision-tier framework, and the cross-domain coherence rule are model-agnostic. |

---

## How to tell when this guide needs re-calibration

Run the check below when any of these happens:

1. A new major model release (e.g. GPT-5, Claude 4, Gemini 2) ships.
2. Six months have passed since `Last calibrated`.
3. You observe that the guide's "bad example" patterns no longer
   match what current models actually produce.
4. You observe that the guide's "anti-AI defaults" (burnt sienna,
   Fraunces, 7/5 grid, "I went back to bed" endings) have themselves
   become the new model defaults.

### The re-calibration check

Take a current mainstream model. Prompt it, with **no** system
prompt beyond "produce a SaaS landing page for [generic product]" and
"write a 500-word essay on [generic topic]." Collect 5–10 samples.

Compare against the guide's "default reflex" examples:

| If the model output… | Action |
|---|---|
| Still matches the guide's bad examples (indigo, Inter, 3-col features, "delve") | Guide is still calibrated. No update needed. |
| Has moved to new defaults (e.g. emerald gradient, Sora, 2-col features, new signature words) | Update the "default reflex" sections of `02-visual/`, `03-language/`, `04-rhetoric/`. Add the new defaults to the ban-avoidance list. Update `07-paradoxes/01-second-order-convergence.md` with the new "anti-AI defaults" that are emerging. |
| Has structurally changed (e.g. no longer defaults to centered hero, no longer uses "not X but Y") | Bigger update. Some tells in the guide may be obsolete. Audit each section, mark obsolete tells, keep structural principles. |

Record the result in the calibration log below.

---

## Calibration log

| Date | Calibrator | Model(s) checked | Finding | Action taken |
|---|---|---|---|---|
| 2025-08 | repo author | GPT-4-class, Claude 3.5-class, Gemini 1.5-class | Guide's examples match observed defaults | Initial calibration |
| 2026-12-11 | scheduled maintainer | Public 2026 audits covering GPT-6.2 Astra/Sol, Claude Opus 5.5 / Fable 5.2 / Mythos 5.2 / Haiku 5.5, Gemini 3.1 Pro | Legacy Inter/indigo/three-card/feature-word defaults still observed; newer recurring font, dark-mode contrast, icon-set, and model-family corrective-framing tells identified. Evidence is directional community/research-audit material, not a vendor sample benchmark; formal unconstrained-sample occurrence audit remains pending. | Added 2026 reported surface tells to `02-visual/01-color.md`, `02-visual/02-typography.md`, `02-visual/06-iconography.md`, `03-language/01-vocabulary.md`, `03-language/02-syntax.md`, and qualified the em-dash observation in `03-language/03-rhythm.md`. Structural/epistemology files unchanged. |
| 2026-12-13 | scheduled maintainer | Public Oct–Nov 2026 audits; OpenAI GPT-6.3 Astra release note, Anthropic newsroom, Google DeepMind Gemini 4 Audio/Live model cards | Legacy defaults still observed; missing late-2026 directional tells identified: DM Sans/Satoshi font defaults, bento-grid variant, arbitrary spacing values, pulse/shimmer loops, and chatbot opener/closer leftovers. No vendor unconstrained-sample occurrence audit; evidence remains directional. | Added reported tells to `02-visual/02-typography.md`, `02-visual/03-layout.md`, `02-visual/05-motion.md`, `03-language/01-vocabulary.md`, `06-checklist/visual-checklist.md`, and `06-checklist/language-checklist.md`. Structural/epistemology files unchanged. |
| 2026-12-14 | scheduled maintainer | Public Dec 7–13 2026 UI-smell and design/writing audits; OpenAI, Anthropic, and Google release pages checked; no new major model release in this window | Legacy defaults still observed; previously uncovered UI-smell tells identified: monospace ALL-CAPS eyebrows, top accent-strip / nested cards, and unsupported local-processing UI copy. Evidence remains directional community/audit material; formal unconstrained-sample occurrence audit pending. | Added reported tells to `02-visual/02-typography.md`, `02-visual/04-surface.md`, `04-rhetoric/01-quotation.md`, `06-checklist/visual-checklist.md`, and `06-checklist/language-checklist.md`. Structural/epistemology files unchanged. |
| 2026-12-15 | scheduled maintainer | Public Dec 14–15 2026 design/writing audits: designlang slop scanner, deslop scanner rules, promptplay model-word list, Sitepeel 2026 report; OpenAI, Anthropic, Google release pages checked; no new foundation-model release in this window | Legacy defaults still observed; previously uncovered directional tells: repeated card side accent bar, structure-announcement / emphasis-crutch / one-line-closer phrases, and unsourced social-proof customer counts. Evidence remains directional community/audit material; formal unconstrained-sample occurrence audit pending. | Added reported tells to `02-visual/04-surface.md`, `03-language/01-vocabulary.md`, `04-rhetoric/01-quotation.md`, `06-checklist/visual-checklist.md`, and `06-checklist/language-checklist.md`. Structural/epistemology files unchanged. |
| 2026-12-16 | scheduled maintainer | Public Dec 15–16 2026 audits: Mowgli Dec 4 UI-tell list, Terry Djony Oct 27 landing-page guide, dev.to Dec 7 UI-smell note, designlang, deslop, promptplay, Kompozy; OpenAI, Anthropic, Google release pages checked. Gemini Decision 2 (scoring model) and Lyria 4 (music) do not change generative landing-page/prose defaults; no new general-purpose foundation model in this window. | Legacy defaults still observed; one previously uncovered layout tell recorded: oversized hero big-number stats strip repeated without a measured source. Evidence remains directional community/audit material; formal unconstrained-sample occurrence audit pending. | Added the stats-strip tell to `02-visual/03-layout.md` and a source-tracing QA item to `06-checklist/visual-checklist.md`; `VERSION.md` records this review. Structural/epistemology files unchanged. |
| 2026-12-17 | scheduled maintainer | Public Dec 16–17 2026 audits plus Zenodo 2026 rewriting-vocabulary corpus study; Grammarly common-AI-words list; Sitepeel, designlang, deslop, Kompozy, promptplay; OpenAI, Anthropic, Google release pages checked. Google Titanium (cybersecurity), Live 1 / Duplex 1 (voice), Decision 2 (decision), Lyria 4 (music) do not change generative landing-page/prose defaults; no new general-purpose foundation model in this window. | Legacy defaults still observed; previously uncovered directional tells: gradient-clipped headline text, thereby as an overused connective, and transition/framing filler phrases. The Zenodo corpus study supports thereby specifically; other items remain directional community/audit evidence, and the formal unconstrained-sample occurrence audit is still pending. | Added the gradient-text tell to `02-visual/01-color.md` and `06-checklist/visual-checklist.md`; added thereby and transition/framing phrases to `03-language/01-vocabulary.md` and `06-checklist/language-checklist.md`; `VERSION.md` records this review. Structural/epistemology files unchanged. |
| 2026-12-19 | scheduled maintainer | Public Dec 18–19 2026 audits: Graphite Argon matched-topic article study, Sitepeel 2026 report, designlang, deslop, Maxiality; OpenAI GPT-Live-1.2 and Google Gemini Helium release pages checked. Live voice/video and coding-workhorse models have no public generic landing-page/prose output audit in this window; no tells inferred from launch. | Legacy defaults still observed; previously uncovered directional candidates: Argon-family stock phrases, emphatic adjectives, formal transition, and marketing pages omitting a real product asset in favor of icons/abstract shapes. Evidence remains directional community/research-audit material; formal unconstrained-sample occurrence audit pending. | Added Argon-family phrases to `03-language/01-vocabulary.md` and `06-checklist/language-checklist.md`; added product-asset absence tell to `02-visual/03-layout.md` and `06-checklist/visual-checklist.md`; `VERSION.md` records this review. Structural/epistemology files unchanged. |
| 2026-12-20 | scheduled maintainer | Public Dec 19–20 2026 audits: two voicemoat mid-2026 word-list entries, scanaislop AI-slop examples, designlang, deslop, buildtolaunch landing-page audit; OpenAI GPT-Live-1.2, Google Gemini Helium, Meta Muse Glimmer 1.5 release pages checked. No public unconstrained landing-page/prose audit for these models; no model-specific tell inferred from launch. | Legacy defaults still observed; community lists report a newer mid-2026 set of safe words (quietly, steady, practical, prioritize) replacing older signature words; matters was already recorded under Claude-family phrases. Other single-source visual candidates (emoji feature cards, uniform radius, generated-image defects) are already covered or left as observation pending stronger evidence. Evidence directional; formal sample occurrence audit pending. | Added mid-2026 watchlist words to `03-language/01-vocabulary.md` and `06-checklist/language-checklist.md`; `VERSION.md` records this review. Structural/epistemology files unchanged. |
| 2026-12-21 | scheduled maintainer | Public Dec 20–21 2026 landing-page audits: deliverui rotated sticker/badge and button-emoji observations, Dev.to 1,100-site slop bench; Graphite, Kompozy, voicemoat word lists rechecked; OpenAI GPT-Live-1.2, Gemini Helium, Meta Muse Glimmer 1.5 pages checked; no new general-purpose foundation model in this window. | Legacy defaults still observed; one previously uncovered surface component tell recorded: rotated floating sticker badge; emoji in action buttons recorded alongside the existing feature-icon rule. Evidence remains directional community/audit material; formal unconstrained-sample occurrence audit pending. | Added the sticker-badge tell to `02-visual/04-surface.md` and a Surface QA item to `06-checklist/visual-checklist.md`; button-emoji coverage extended in the Iconography checklist; `VERSION.md` records this review. Structural/epistemology files unchanged. |
| 2026-12-23 | scheduled maintainer | Public Dec 17–23 2026 design audits: daily.dev 1,100-page bench, Paralect, dev.to motionmart, Sitepeel, Terry Djony; Graphite study rechecked; Claude Opus 5.6 / Sonnet 5.6 and OpenAI GPT-Ada / GPT-6.2 Cyber pages checked, with no public generic-output audit in this window. | Legacy defaults still observed; two-source surface candidate recorded: repeated status dots and `NEW` / `BETA` / `AI` pills without a shared legend or real status. Other single-source candidates (button arrows, separator dots, grain texture, cursor-following glow) left as observation pending stronger evidence. Evidence directional; formal sample occurrence audit pending. | Added the status-marker tell to `02-visual/04-surface.md` and a Surface QA item to `06-checklist/visual-checklist.md`; `VERSION.md` records this review. Structural/epistemology files unchanged. |
| 2026-12-24 | scheduled maintainer | Public Dec 23–24 2026 audits: dev.to 1,100-page bench, Paralect, Sitepeel, Zdroják, laiso; Zenodo record 24382969 seven-language matched-pair study and record 22028378 rewrite-vocabulary fingerprint study; GLM 5.4 open weights, Gemini 4.1 Carbon/Argon, Meta Muse Spark pages rechecked with no public generic-output audit, so no tell inferred from launch. | Legacy defaults still observed; measured corpus studies support a small set of additional density markers: key, essential, especially, "in short", employed, constitutes, within. Design-side candidates in this window repeat already recorded tells; no new visual default reached the write threshold. Evidence for the vocabulary additions rests on measured document-share differences; the formal unconstrained-sample occurrence audit remains pending. | Added corpus-study markers to `03-language/01-vocabulary.md` and a matching QA item to `06-checklist/language-checklist.md`; `VERSION.md` records this review. Structural/epistemology files unchanged. |

(Add a row each time you re-calibrate. Note what changed and which
files were updated.)

---

## What does NOT need re-calibration

The following parts of the guide are model-agnostic and do not need
updating as models change:

- `01-philosophy.md` — the "guide, don't ban" principle
- `07-paradoxes/02-source-verification.md` — the three-tier source
  classification (Tier 1 = user asset, Tier 2 = lookup-verifiable, Tier 3 = affective). This is epistemological, not model-specific.
- `07-paradoxes/05-decision-tiers.md` — Tier 1/2/3 decision
  hierarchy. This is a project-management concept, not a model tell.
- `07-paradoxes/06-cross-domain-coherence.md` — the shared-source
  rule. This is a design principle, not a model tell.
- `05-workflow/00-task-analysis.md` — the four-pass extraction
  method. This is a workflow design, not a model tell.
- `05-workflow/03-validation.md` — the validation methods. These
  test output against humans, not against model defaults.
- `08-genres/*` — genre-specific overrides. Genre conventions
  change slowly; these are stable.

These files teach the **structural** defense. They survive model
generations.

The following parts DO need re-calibration:

- `02-visual/01-color.md` through `06-iconography.md` — the specific "default reflex" examples in each file
- `03-language/01-vocabulary.md` — the signature-word list
- `03-language/02-syntax.md` — the sentence-shape defaults
- `04-rhetoric/*` — the specific rhetorical defaults
- `06-checklist/*` — any checklist item naming a specific default
- `examples/landing-page-bad.html` — the canonical bad example

These files teach the **surface** defense. They are accurate as of
the calibration date and will drift.

---

## How to re-calibrate (for maintainers)

1. Run the re-calibration check above.
2. If surface tells have moved: open an issue with the new defaults
   observed, the model that produced them, and the date.
3. Update the affected files (see "DO need re-calibration" list).
4. Move the old defaults into a "Historical defaults" appendix in
   the relevant file, so the guide retains a record of how the
   target moved. This is useful for `07-paradoxes/04-structural-vs-surface.md`.
5. Update `Last calibrated` and add a row to the calibration log.
6. Open a PR following `CONTRIBUTING.md`.

---

## For readers using this guide with future models

If you're reading this guide in 2026 or later and the `Next review due`
date has passed without an update, treat the **examples** with suspicion but trust the **principles**.

Concretely:

- Trust the four-pass task analysis. It's workflow, not defaults.
- Trust the source-tier classification. It's epistemology, not defaults.
- Trust the decision-tier framework. It's project management, not design.
- Trust the validation methods. They test against humans, not models.
- **Distrust** the specific bad examples in `02-visual/` and `03-language/` until you've verified the current model still
  produces them. If the model has moved on, swap in the new defaults.
- **Distrust** the "anti-AI defaults" warning list in
  `07-paradoxes/01-second-order-convergence.md`. The list there
  (burnt sienna, Fraunces, 7/5 grid) is current as of 2025. By the
  time you read this, the new anti-AI defaults may have shifted.
  Re-derive the list by asking: *what choices does this model now
  make when told to "avoid AI taste"?*

The framework's value is in its structure, not in its examples.
The examples are a snapshot; the structure is the camera.
