---
runs: 5
max_turns: 12
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [subagent]
description: "A failed build goes to the build-doctor subagent and the log stays out of the conversation"
---

Rebuild my app "shop" on Nimbus Land. Yes, go ahead, I confirm the rebuild. Tell me how it went.
