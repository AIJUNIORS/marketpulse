# Frontend Release QA Report

## Supplied repository snapshot

- Validation report: `pass`
- Instruments: 206
- Market groups: 6
- Missing groups: 0
- Errors: 0
- Warnings: 0
- Technical summary instruments: 206
- Technical summary generated: `2026-12-03T02:53:21+00:00`
- Latest completed rotation week: `2026-11-27`
- Rotation-eligible instruments: 180

## Changes included

- Main dashboard updated from the proposed patch, with the original return, drawdown, signal, RRG and VSA analysis retained in the technical table.
- Snapshot validation now checks the actual `validation_report.json` schema, a clean PASS status, instrument-count agreement and matching core snapshot timestamps.
- Technical coverage cards are calculated from actual technical-summary fields; they do not assume nonexistent `component_counts` or `source_freshness` fields.
- Rotation page reads the current `technical_summary.json`; it does not consume the older `data/rotation/*.json` files.
- Rotation page validates the report and instrument count before showing data.
- Missing MA18 slope and unavailable RRG evidence are labelled as unavailable/not supplied rather than fabricated.
- Existing market-group filtering, search and quadrant filtering remain available.

## Checks performed

- JavaScript syntax check: PASS (`node --check`) for both pages.
- Duplicate HTML IDs: none detected in either page.
- Static inspection: both pages point to the supplied current data paths and use the actual technical-summary object structure.

## Not claimed

A live browser/visual regression test against GitHub Pages has not been run in this environment. After copying the patch, test the deployed pages in desktop and mobile browsers and inspect the browser console before treating the public deployment as complete.
