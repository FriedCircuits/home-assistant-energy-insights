# Dashboard Views

This folder holds standalone dashboard views grouped by domain.

Shared tile styling lives in `../templates/`. Views should reference those shared templates instead of defining their own `button_card_templates` blocks.

Current views:

- `overview.yaml`
- `analytics.yaml`
- `solar-roi.yaml`
- `ev.yaml`
- `battery.yaml`
- `billing.yaml`
- `forecasting.yaml`
- `config.yaml`

Views should consume stable entities from the project packages and adapters. They should not carry heavy business logic or source-specific entity ids.
