# Calibration log

This file records when the **surface layer** was last checked against
current model output. The structure and epistemology files do not change
with model generations.

## Current calibration

- **Last calibrated**: 2026-12-27 (Asia/Shanghai)
- **Next review due**: 2027-06, or sooner after a major model release
- **Calibrated against**: public model-release notes and design/writing audits through 2026-12-27; official Anthropic release notes and community audits for Claude Opus 5.6 / Sonnet 5.6; the 2026-12-24 daily.dev Opus 5.6 Slop Bench follow-up; daily.dev's 2026-12-17 1,100-page design-skill benchmark; public design audits and corpus studies from 2026-12-11 through 2026-12-27. These are directional evidence unless the repository's own unconstrained sample audit has been run.
- **Surface status**:
  - **Visual**: current public audits still cluster around indigo/violet gradients, centered hero grammar, generic three-card feature grids, Lucide marketing icons, glass/glow surfaces, bento variants, pulse/shimmer loops, eyebrow labels, unsupported stats, and missing real product assets. Daily.dev's 1,100-page community benchmark gives observed shares for big stat rows (29%), headline pills (23%), gray-text dark mode (22%), mixed headline fonts (20%), gradients/glows (19%), and purple (3%); these are page-pattern frequencies across generated setups, not vendor model frequencies. The useful signal is stacking several markers, not any single element.
  - **Language**: current audits still cluster around signature transitions, marketing four-packs, model-family phrasing, dialogue preambles/closings, corrective framing, and density rather than isolated words. The 2026-12-24 corpus-study update adds `key`, `essential`, `especially`, `"in short"`, `employed`, `constitutes`, and `within` as measured density markers; keep them as candidates rather than mechanical bans.
  - **Rhetoric**: decorative quotations, unsourced statistics, invented customer counts, and unsupported implementation claims remain stable tells.
  - **Examples**: `examples/landing-page-bad.html` still matches the recurring public landing-page grammar observed through 2026-12-25.

## Calibration protocol

1. Check official release notes for new mainstream models and notable output changes.
2. Check current public audits of generated landing pages, articles, and chat responses.
3. Read the surface files and compare their examples with current output.
4. Update only files under `02-visual/`, `03-language/`, `04-rhetoric/`, `06-checklist/`, and `examples/` when evidence supports it.
5. Move retired defaults into the relevant file's historical appendix rather than deleting them silently.
6. Add a row below with the date, models/sources checked, findings, and files changed.
7. Do not modify `01-philosophy.md`, `05-workflow/`, `07-paradoxes/`, or `08-genres/` for model-version drift.

The strongest calibration is an unconstrained sample audit: run the same
five to ten tasks through each current mainstream model, count the same
surface features, and compare frequencies. Until that audit is performed,
community benchmarks and corpus studies are directional evidence, not
vendor conclusions.

## Log

| Date | Models / sources checked | Findings | Files changed |
|---|---|---|---|
| 2026-12-27 | Daily.dev's 2026-12-17 1,100-page design-skill benchmark (community benchmark across generated pages and setups; not a vendor conclusion or unconstrained model sample), plus 2026-12-26–27 release and design/writing coverage. No new general-purpose model release was found in the checked window. | Added observed community frequencies for big stat rows (29%), headline pills (23%), gray-text dark mode (22%), mixed headline fonts (20%), gradients/glows (19%), and purple (3%). Clarified that stacking several template markers is the warning; one marker alone is not a ban. The low purple share updates the frequency claim, while the source-driven color rule remains. Existing individual checks already covered most patterns, so no structural files or example-page rewrite were justified. | `02-visual/01-color.md`; `02-visual/03-layout.md`; `06-checklist/visual-checklist.md`; `VERSION.md` |
| 2026-12-25 | Daily.dev's 2026-12-24 Opus 5.6 Slop Bench follow-up (community benchmark: 1,600 pages across setups/models; not a vendor conclusion), plus 2026-12-24–25 design/writing coverage. No new official general-purpose model release was found in the checked window. | The benchmark reports that a short rule—avoid unnecessary secondary labels and descriptions and let layout explain—ranked highly. This overlaps existing eyebrow, information-density, and layout-omission guidance, but adds a specific QA case: labels or subtitles that only restate the heading, grid, icon, or visible status should be deleted unless they add a filter, date, unit, state, count, or action. The benchmark's claims about fewer invented numbers and model-specific skill effectiveness are validation/workflow evidence; they do not justify changing the protected epistemology files or treating community scores as vendor facts. Slop Sans was assessed as a detector/experiment, not a new model output default, so it was not added as a style rule. | `02-visual/03-layout.md`; `06-checklist/visual-checklist.md` |
| 2026-12-24 | Zenodo seven-language AI-text study (2026-12-18), TextPulse vocabulary-fingerprint study (2026-12-22), Graphite model-family analysis, Fello phrase catalog, and 2026-12-23–24 design coverage. | Added measured corpus-study density markers `key`, `essential`, `especially`, `"in short"`, `employed`, `constitutes`, and `within`; updated the language checklist to distinguish corpus-document-share evidence from model-family or community word lists. No new official model release was found in the window. | `03-language/01-vocabulary.md`; `06-checklist/language-checklist.md`; `VERSION.md` |
| 2026-12-23 | Public design audits and UI observations from 2026-12-10–13, including Japanese UI-slop coverage, plus current landing-page examples. | Added low-information status markers and repeated `NEW` / `BETA` / `AI` capsules, rotated sticker badges, and button emoji as surface QA candidates. These remain community observations, not model-frequency measurements. | `02-visual/04-surface.md`; `02-visual/06-iconography.md`; `06-checklist/visual-checklist.md`; `VERSION.md` |
| 2026-12-22 | Official Anthropic release notes for Claude Opus 5.6 and Sonnet 5.6 (2026-12-21), plus 2026-12-20–22 design and writing coverage. | No official release note identifies a new visual or rhetorical default. Public audits continue to show gradient titles, bento grids, pulse/shimmer, side accent bars, and unsupported social proof; these were already recorded. The release's agentic/tool-use framing does not justify changing protected workflow or epistemology files. | `VERSION.md` |
| 2026-12-21 | Public design and writing audits from 2026-12-15–21, including landing-page teardowns, AI-writing phrase lists, and model-output observations. | Added Hero big-number stat strips, gradient headline text, and unsupported customer-count/social-proof QA. Added `thereby` and transition-frame density candidates. No new official model release was found. | `02-visual/03-layout.md`; `04-rhetoric/01-quotation.md`; `03-language/01-vocabulary.md`; `06-checklist/visual-checklist.md`; `VERSION.md` |
| 2026-12-20 | Public design audits and AI-writing phrase coverage from 2026-12-14–20. | Added bento-grid variants, looping pulse/shimmer, top/side accent bars, and fake live status dots as visual candidates. Added mid-2026 safer replacement words (`quietly`, `steady`, `practical`, `prioritize`) as density candidates rather than bans. | `02-visual/03-layout.md`; `02-visual/05-motion.md`; `02-visual/04-surface.md`; `06-checklist/visual-checklist.md`; `06-checklist/language-checklist.md`; `VERSION.md` |
| 2026-12-19 | Public landing-page teardowns and UI-slop coverage from 2026-12-12–19. | Added rotated sticker badges, button emoji, and repeated `NEW` / `BETA` / `AI` capsules as surface candidates. No new official-model release was found. | `02-visual/04-surface.md`; `02-visual/06-iconography.md`; `06-checklist/visual-checklist.md`; `VERSION.md` |
| 2026-12-18 | Public design audits and writing phrase coverage from 2026-12-11–18. | Added missing real product assets, unsupported local-processing/privacy copy, and model-family phrasing candidates. Kept these as evidence-based checks rather than mechanical bans. | `02-visual/03-layout.md`; `04-rhetoric/01-quotation.md`; `03-language/01-vocabulary.md`; `06-checklist/visual-checklist.md`; `06-checklist/language-checklist.md`; `VERSION.md` |
| 2026-12-17 | Public typography and landing-page audits from 2026-12-10–17. | Added reported 2026 font pairings (`DM Sans`, `Satoshi`) and the monospace all-caps eyebrow pattern. No evidence supported changing the structural files. | `02-visual/02-typography.md`; `06-checklist/visual-checklist.md`; `VERSION.md` |
| 2026-12-16 | Public AI-writing audits and chat-output observations from 2026-12-10–16. | Added dialogue preambles/closings and one-line conversational tails as language QA candidates. | `03-language/01-vocabulary.md`; `06-checklist/language-checklist.md`; `VERSION.md` |
| 2026-12-15 | Public syntax and model-generation observations from 2026-12-08–15. | Added corrective-framing variants (`not simply`, `rather than relying on`, `more than an X, it's a Y`) to the syntax checklist. | `03-language/02-syntax.md`; `06-checklist/language-checklist.md`; `VERSION.md` |
| 2026-12-14 | Public punctuation and model-generation observations from 2026-12-07–14. | Recorded the reported Opus 5.5 em-dash decline as a generation-specific caveat; did not make low em-dash count a stable ban. | `03-language/03-rhythm.md`; `VERSION.md` |
| 2026-12-13 | Public design audits and landing-page examples from 2026-12-06–13. | Added dark-mode contrast, colored glow shadows, and gradient text as current visual candidates. | `02-visual/01-color.md`; `06-checklist/visual-checklist.md`; `VERSION.md` |
| 2026-12-12 | Public design audits and writing phrase coverage from 2026-12-05–12. | Added the recurring `Brain` icon and expanded button-emoji guidance. No new official-model release was found. | `02-visual/06-iconography.md`; `06-checklist/visual-checklist.md`; `VERSION.md` |
| 2026-12-11 | Initial daily maintenance pass. No new official model release was found. | Created the visual and language QA checklists and recorded the first calibration. The checklist is a decision aid, not a banned-word list. | `06-checklist/visual-checklist.md`; `06-checklist/language-checklist.md`; `VERSION.md` |
| 2026-12-10 | Repository creation and initial surface audit. | Established the initial color, typography, layout, surface, motion, iconography, vocabulary, syntax, rhythm, quotation, summarization, and concept-coining guidance. | All initial surface files |

## Historical model-release notes

- **Claude Opus 5.6 / Sonnet 5.6** (official release notes, 2026-12-21):
  - The release emphasizes coding, computer use, agentic workflows, context
    management, and tool use.
  - No official note identifies a new visual style, font pairing, color
    preference, or rhetorical default.
  - The 2026-12-24 community benchmark suggests model-specific skill
    effectiveness and fewer invented numbers in its tested setup, but this
    is not a vendor conclusion and does not replace source verification.
- **Earlier 2026 frontier releases**: no release note in the checked public
  sources established a universal new landing-page or article style. The
  recurring patterns in public audits are better treated as corpus and
  template feedback loops than as model-specific preferences.

## Sources reviewed

- Anthropic Newsroom and Claude Opus 5.6 / Sonnet 5.6 release notes.
- OpenAI and Google public release pages checked for the daily window.
- Public design audits and teardowns from Paralect, Zdroják, Craftwork,
  ITmedia, DeliverUI, Laiso, and related design coverage.
- Writing and corpus evidence from Graphite, Zenodo, TextPulse, Fello, and
  daily.dev's Slop Bench follow-up.
- Community discussions and benchmark write-ups; these are labeled as
  directional evidence unless independently reproduced by this repository.