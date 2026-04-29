# Core Packages

This folder holds source-agnostic derived logic.

Files:

- `billing.yaml`
- `credits.yaml`
- `energy_mix.yaml`
- `battery_runtime.yaml`
- `vpp.yaml`
- `ev.yaml`
- `forecasting.yaml`
- `records.yaml`

Rule: if logic can work with canonical entities regardless of vendor, it belongs here.

Current split:

- `credits.yaml`
  Credit-bank and grid-cost math built on top of grid meters and billing rates.
- `energy_mix.yaml`
  Solar/battery/grid consumption mix derived from daily meters.
- `battery_runtime.yaml`
  Battery time-to-threshold and ETA calculations.
- `vpp.yaml`
  VPP valuation, payoff, and event-application logic.
- `ev.yaml`
  Source-agnostic EV percentages and miles estimates built on EV meters and helper inputs.
- `forecasting.yaml`
  Billing-cycle and calendar progress/status sensors.
- `records.yaml`
  Peak power and daily energy record tracking.
- `roi.yaml`
  Solar ROI, payback, and savings calculations.
  Solar savings, breakeven, and payback math built on billing and lifetime energy totals.
