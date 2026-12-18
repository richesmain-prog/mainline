# MainLine — Underground Utility Bid

A single-file web app that prices an underground utility run (gravity sewer, water main,
force main, laterals) **by its depth, station by station**, and prints a bid sheet with an
overhead guardrail and an A/B option compare. No build step, no dependencies — open
`index.html`.

Reverse-engineered from the `custom_ai_systems` (Jarred Bonica) Instagram reel
`Dgh2vvrhUOC` — *Land feasibility site plans for civil and utility contractors*
(663 Arlington Rd, Greer SC concept site plan).

## The one idea

**A utility run is priced by how DEEP you dig, not how LONG it is.** The pipe is a few
dollars a foot. The money is the trench — the excavator, the trench box, and whether you
hit rock or water. Past ~20 ft the law makes you hire a registered engineer (PE) to design
the shoring. So the run is always taken off **by depth bracket**, never as one number.

## What it does

- Depth-bracket take-off (0–6, 6–8, 8–10, 10–12, 12–20, 20+ ft) → crew-days from production rates.
- Live bid sheet: crew · equipment · trench protection per bracket, then materials,
  structures, and risk contingencies (rock, dewatering, undercut, fill over pipe).
- Three money numbers: **direct cost**, **bid at your overhead %**, and the **guardrail range**.
- **Slice across the run** — a stepped trench cross-section coloured by depth, so the deep
  section's cost is visible.
- Option A vs Option B, a per-LF benchmark, and Print/PDF + Save/Load (JSON).

## Sibling skills / apps

Part of the `custom_ai_systems` family already built for Main LLC:
`land-feasibility-check` · `land-density-test-fit` · `land-preliminary-site-plan` ·
`dirt-cost-screen` (earthwork/vertical) · **this one (underground utilities)** ·
`land-development-ai-feasibility`. The matching Hermes skill is `underground-utility-bid`
(with a `scripts/utility_bid.py` calculator whose `verify` reproduces the source's own math).

## Honesty boundary

Screening + estimating only — not a design, survey or engineering opinion. Pipe sizing, the
hydraulic grade line, the protective-system design, the plat and the survey are engineer
deliverables. Defaults are the source demo's rate card; replace every rate with a local quote.
The source demo's own printed totals do not reconcile with its own rate card — this app prices
the run honestly from the rates you enter.

## Files

- `index.html` — the whole app.
- `preview-desktop.png`, `preview-phone.png` — screenshots.
