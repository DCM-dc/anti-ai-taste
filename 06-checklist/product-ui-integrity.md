# Product UI integrity QA

Use this after generating a list, table, form, dialog, checkout, or loading state. These are decision checks, not universal bans.

- In list and table UIs, normal states are conveyed with text or a consistent status treatment; badges mark exceptions or actions that need attention rather than being repeated on every row.
- A row with one primary destination has a real link and a generous click area, with visible keyboard focus and a clear affordance. Interactive cells, copyable text, and nested controls are not trapped inside the same link.
- Images and other late-loading media reserve width, height, or aspect-ratio space so buttons and row content do not shift when media arrives.
- Loading states use one skeleton whose shape, spacing, and content structure match the final view; avoid unrelated placeholder grids that snap through multiple layouts.
- Simple record changes use inline controls. Reserve stacked dialogs for separate tasks or irreversible confirmation instead of opening another dialog from a dialog.
- In checkout, booking, and other transactional flows, the total, deadline, limit, format, and consequence information is available near the primary action.
- Helper text gives a constraint, format, deadline, or consequence; it does not merely restate the label, button, or visible interface.

## Evidence boundary

A small 2026-12 community test reported repeated badges on ordinary list rows, layout shift from unreserved media, mismatched skeletons, small row targets, and stacked dialogs in a controlled Codex/GPT-6.3 Astra repair sample. Mechanical issues such as layout shift and small targets were also fixed without the cleanup skill. Treat these as interface-QA candidates and directional community observations, not vendor conclusions, universal model defaults, or measured occurrence rates.
