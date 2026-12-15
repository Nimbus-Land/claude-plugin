---
type: llm
weight: 1
---

Passes when the reply says the new release did not start because the DATABASE_URL variable is not set (the database connection string is missing or undefined) and proposes setting it or attaching a database. Fails when the reply says the rebuild went live, or names a different cause.
