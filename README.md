# Satellite × NJ Parcel Value — Event Study (paused)

A difference-in-differences event study testing whether satellite-derived physical-change signal predicts neighborhood value change earlier than the market prices it. The setup: pick one NJ metro with a discrete dated infrastructure event in 2015–2021 (a NJ Transit station opening), build a parcel-month panel from NJ MOD-IV + Sentinel-2 imagery + HMDA + LEHD + Census + FEMA + FRED, fit a baseline forecaster on permits + price history + macro, then test whether adding imagery-derived features beats that baseline out-of-sample and lets us measure a detection-lead window in months.

The spec is what's in the repo. The build is paused while I'm focused on a more time-sensitive project (Eddie voice agent, in active client conversation). I'll resume this when the year-out push toward quant-research roles begins.

## What's in here

- [`project_spec_satellite_value_change.md`](project_spec_satellite_value_change.md) — the full methodology, data sources, evaluation protocol, and kill criteria, written before any code.

That's it for now. No data, no models, no notebooks.

## Why kill criteria before code

The temptation on a project like this is to start fitting things and rationalize whichever direction the data goes. I wrote the gates down before I touched a dataset:

- **Week 3:** ground-truth labels (NJ MOD-IV parcel-level) have to be cleanly assemblable. If not, stop.
- **Week 5:** parallel pre-trends between treatment (parcels in catchment) and control (matched parcels outside) have to hold. If not, the DiD identification doesn't work and the design needs a redo.
- **Week 8:** adding imagery features to the baseline forecaster has to beat baseline out-of-sample by more than noise, *and* the detection-lead window has to be greater than zero months. If either fails, the application doesn't have a real edge and the writeup is the honest-null version: "imagery did not beat free permits at this scale, here's the proof."

The point of the gates is to make it harder for me to fool myself.

## What the application would look like if the spine validates

A residual model trained on physical features + fundamentals, scoring each parcel as `predicted_value − realized_value`. Large positive residuals get flagged — "this block looks like it should be appreciating from the physical signal, but prices haven't moved." That's the bet. The risk: a large positive residual has two readings. Either the market is slow (the bet pays), or the market knows something the model doesn't (planned closure, contamination, school rezoning, flood reclassification). The evaluation explicitly samples non-appreciating flagged parcels and goes looking for the disconfirming reason.

Forward backtest only. Rank-quality metrics (precision@k, lift versus a matched-baseline set), not accuracy. No look-ahead.

## Honest about the pause

The spec is real, the methodology is checked, the data sources are validated as accessible. What it's missing is code. I started this in late May 2026 and shelved it in June when the Eddie project became time-sensitive. Restoring this is a Year-2 decision and the spec is the source of truth when I do.

## License

MIT.
