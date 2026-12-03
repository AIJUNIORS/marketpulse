# MarketPulse Frontend Release Patch

This patch updates only the two static frontend pages:

- `index.html` — main MarketPulse dashboard
- `rotation.html` — Rotation Intelligence

## Installation

1. Back up the current `index.html` and `rotation.html`.
2. Copy these two files into the root of the existing frontend repository, replacing the current versions.
3. Keep the existing `data/` folder and backend-generated JSON files unchanged.
4. Deploy the frontend using the repository's existing GitHub Pages workflow.

Do not copy old `data/rotation/*.json` files over current data. The Rotation page reads `data/technical_summary.json` and `data/validation_report.json`.

## Data contract

Both pages require:

- `data/market_pulse_combined.json` (main dashboard)
- `data/last_updated.json` (main dashboard)
- `data/technical_summary.json`
- `data/validation_report.json`
- `data/ai_pulse.json` (optional; shown only when complete and snapshot-matched)

The main dashboard refuses to render a snapshot when validation is not clean, instrument counts differ, or the market, technical and last-updated timestamps do not match. Rotation checks the validation report and instrument count before rendering.

## Important data limitations shown honestly

- The supplied technical feed has daily and weekly MA18 values and distance-to-MA18, but does not provide MA18 slope. The UI therefore displays `Not supplied`; it does not calculate or invent a slope.
- The feed provides weekly, monthly and annual pivot objects, plus daily/weekly signal pivot objects. The UI labels these separately and does not relabel a monthly/annual reference as a daily/weekly completed-period pivot.
- RRG points are displayed only when valid ratio, momentum and quadrant values exist. Missing benchmark/RRG evidence remains unavailable.
- AI Pulse is hidden unless its `data_generated_at` matches the current technical snapshot and its status is `complete`. The supplied AI feed is partial and snapshot-mismatched, so it is correctly suppressed.
- Legacy `data/rotation/*.json` files are not used by the updated Rotation page.

## Scope

This is a frontend-only patch. It does not modify backend scripts, generated data, universe definitions, or scheduled workflows.
