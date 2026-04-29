# Home Assistant Energy Insights

Home Assistant dashboards and packages for energy, EV charging, battery storage, billing, forecasting, and ROI insights.

This repository provides a reusable, source-agnostic Home Assistant energy dashboard stack. The goal is to support multiple data sources through adapters while keeping dashboards pointed at a stable set of canonical entities.

## Status

The repo now has:

- helper packages
- meter packages
- core packages
- Tesla adapter packages
- generic adapter templates
- a public dashboard bundle with `Overview`, `Analytics`, `Solar ROI`, `EV`, `Battery`, `Billing`, `Forecasting`, and `Config` views
- shared `button-card` templates so the public dashboards keep the same tile-driven look and feel as the source setup

The current Tesla adapter is validated against a dev Home Assistant instance and now includes the lifetime energy source layer, ROI/payback sensors, billing reset automation/script, configurable annual true-up tracking, and the migrated Analytics / Solar ROI / Forecasting views.

## Structure

- `dashboards/`
  Public Lovelace dashboards that depend only on canonical entities.
- `dashboards/templates/`
  Shared dashboard templates, including the public `button-card` tile definitions.
- `packages/`
  Shared Home Assistant packages for derived sensors, billing logic, forecasting, and analytics.
- `adapters/`
  Source-specific mapping packages that translate Tesla, charger, inverter, utility, or other integration entities into the canonical entity model.
- `docs/`
  Install, configuration, and entity model documentation.
- `examples/`
  Example snippets and reference mappings.
## Design Direction

The project is intended to separate:

1. canonical entities
2. adapter packages
3. dashboards

That keeps the UI portable and avoids hard-coding one vendor or one house layout into every file.

## Docs

- [Install Guide](docs/install.md)
- [Entity Model](docs/entity-model.md)
- [Adapter Guide](docs/adapters.md)
