# Visual checklist

Run this after generating a page or component. It is a QA list, not a
style ban list. Every item should be answered with the specific product,
user, and content in mind.

## Color

- [ ] Primary color comes from a brand asset, domain convention, or explicit user context — not just "modern" or "professional."
- [ ] Gradient is justified by brand, data, or atmosphere; otherwise it is removed.
- [ ] Body text meets contrast requirements on both light and dark surfaces.
- [ ] Dark mode does not rely only on medium-grey text and large colored glows.
- [ ] Gradient text is not used as the default headline treatment.

## Typography

- [ ] Type pairing has a reason beyond "Inter is clean."
- [ ] Display and body roles differ in size, weight, tracking, or optical sizing.
- [ ] Mono is used for code, data, or real labels rather than decorative eyebrows.
- [ ] Headline tracking and body line-height are tuned for the reading context.
- [ ] No all-caps monospace eyebrow appears above every section without a real label role.

## Layout

- [ ] The layout reflects content weight rather than a universal centered hero + three-card grid.
- [ ] At least one standard section deliberately omitted (hero / social proof / 3-col features / pricing / FAQ / CTA banner / 4-col footer).
- [ ] No secondary label or description merely restates the heading, grid, icon, or visible status; if the layout already explains it, delete the extra copy.
- [ ] If several benchmarked markers—stat row, headline pill, gray-on-dark mode, mixed headline fonts, gradients/glow—are stacked, each has a source or is removed; one marker alone is not a failure.
- [ ] Grids are asymmetric when content weights are unequal.
- [ ] Real screenshots, interface states, or product images replace decorative icons/blobs when the product itself must be demonstrated.
- [ ] Spacing uses a shared scale rather than arbitrary one-off values.

## Surface

- [ ] Radius, shadow, border, and padding form a hierarchy tied to element class and state.
- [ ] No colored top/side bar is repeated on every card without a grouping reason.
- [ ] No rotated sticker badge, floating pill, or emoji carries an unsupported claim.
- [ ] Status dots and `NEW` / `BETA` / `AI` pills correspond to real states and change what the user does.
- [ ] Glass blur is used only when the product context supports it.

## Motion

- [ ] Transition properties are explicit rather than `transition: all`.
- [ ] Hover feedback matches the product register and does not use a generic 1.05 scale.
- [ ] Loops and shimmer effects are meaningful, not constant decoration.
- [ ] Data updates do not animate the number itself in a way that implies computation.

## Iconography

- [ ] Each icon adds information the title cannot carry.
- [ ] Recurring marketing icons (`Zap`, `Shield`, `Rocket`, `Sparkles`, `Brain`) are not used as the default feature-card pack.
- [ ] Icons match the domain's visual language and stroke weight.
- [ ] Emoji are not used as serious product icons.

## Alignment & Completeness

- [ ] Icon, title, description, and action share one visual centerline; no element is optically offset by its container.
- [ ] Text is centered only when its line length and role support it; multi-line copy has balanced ragged edges and no orphaned words.
- [ ] Cards, buttons, inputs, and list rows have matching internal padding and aligned baselines.
- [ ] Visual weight is symmetric across a row: the primary action, title block, and supporting control do not leave one side empty.
- [ ] No text is clipped, overflowing, truncated mid-word, or touching its container edge.
- [ ] Spacing, font size, weight, and line-height form one hierarchy; no section looks like a stack of unrelated defaults.
- [ ] The reading path is clear: title → core information → action → optional supporting detail.
- [ ] Every visible control has a complete label, state, and target; no button is an icon-only mystery unless its meaning is conventional.

## Final pass

- [ ] Every number, customer claim, testimonial, logo, and implementation claim has a source or is removed.
- [ ] The page could not be swapped into a different product without changing the reasoning.
- [ ] The output has at least one choice tied to this specific user, task, domain, or content type.