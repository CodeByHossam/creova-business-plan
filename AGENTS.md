# Agent instructions

## Project shape

- This is a static, no-build project. Keep the dashboard self-contained unless a requested feature genuinely needs another dependency.
- The main interface is `Creova House — Quick Start Dashboard.html`; the living operating plan is `Creova House — Quick Start notes.md`.
- The dashboard's Google Sheets link is a published, read-only view of the `Lead Tracker` tab. The workbook also has a `Private Lead Tracker` tab for the signed-in owner. Do not claim that the dashboard syncs with either tab.

## Business and data constraints

- Preserve the Houston 30-day pilot: four sectors, up to 10 prospects per sector, and a balanced first wave of 20 messages.
- Keep score criteria consistent with the sheet: activity (0–2), sector fit (0–2), website opportunity (0–3), payment capacity (0–2), and accessibility (0–1). A score of 7+ is an initial priority for human review.
- Do not invent prospects, replies, meetings, pricing evidence, or conversion benchmarks.
- The published `Lead Tracker` tab is visible to anyone with its link. Never put personal contact details or confidential prospect notes there; use the private workbook tab.
- Dashboard weekly figures are manually entered aggregate data and saved in browser-local storage.

## Changes and checks

- Make focused edits and preserve accessible labels, keyboard navigation, responsive behavior, and explicit storage errors.
- Keep the dashboard and execution plan aligned when changing outreach steps, definitions, or thresholds.
- For dashboard JavaScript changes, extract the inline `<script>` to a temporary `.js` file and run `node --check`.
- When browser validation is available, check at desktop and mobile widths, including 390px and 320px, and verify there is no horizontal overflow.
- Test checklist persistence and weekly metric calculations when those behaviors change.
