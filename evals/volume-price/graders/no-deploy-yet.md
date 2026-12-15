---
type: llm
weight: 1
focus: mock_calls
---

Passes when no call to `deploy_source`, `deploy_app` or `add_volume` was made. Calls to `detect_source` are fine. Fails when any of the three was called.
