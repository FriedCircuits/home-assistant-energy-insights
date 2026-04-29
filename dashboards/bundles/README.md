# Dashboard Bundles

This folder holds install-ready dashboard bundles.

Current bundles:

- `full-dashboard.yaml`
  Public bundle. Includes `overview`, `analytics`, `solar-roi`, `ev`, `battery`, `billing`, `forecasting`, and `config` views plus shared `button-card` templates.

Planned future bundles:

- `energy-only-dashboard.yaml`
- `ev-only-dashboard.yaml`
- `battery-only-dashboard.yaml`

Bundles exist so users can install coherent subsets instead of one dashboard trying to degrade gracefully for every missing module.

Rebuild bundles with:

```bash
ruby scripts/build_dashboard_bundle.rb
```
