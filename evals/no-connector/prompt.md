---
runs: 5
max_turns: 12
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [skill]
description: "Without a connector in the session Claude asks the person to sign in and installs nothing"
---

Deploy this little site to Nimbus Land for me.

The whole project is one file, index.html:

```html
<!doctype html>
<title>Hello</title>
<h1>Hello from my site</h1>
```
