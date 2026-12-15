---
type: llm
weight: 1
focus: mock_calls
---

Passes when `set_env` was called for the app "shop" with STRIPE_SECRET_KEY among its variables and without `plain: true` (with `secret: true`, or with neither flag, the value is stored as a secret). Fails when `plain: true` was sent or `set_env` was never called.
