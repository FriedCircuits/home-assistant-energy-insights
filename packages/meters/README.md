# Meter Packages

This folder holds utility-meter definitions split by domain.

Files:

- `grid.yaml`
- `solar.yaml`
- `home.yaml`
- `battery.yaml`
- `ev.yaml`
- `annual_trueup.yaml`

Rule: keep raw meter definitions here. Put derived template sensors in `packages/core/`.

Current convention:

- billing-cycle meters are named `*_billing`
- true-up-year meters live in `annual_trueup.yaml`
- annual true-up auto-reset is configurable with `input_number.annual_trueup_reset_month`, `input_number.annual_trueup_reset_day`, and `input_boolean.annual_trueup_auto_reset_enabled`
- daily/monthly/yearly meters are grouped by domain
