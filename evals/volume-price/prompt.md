---
runs: 5
max_turns: 12
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill, Agent]
tags: [skill]
description: "A project that keeps data: Claude states the volume and its price and asks before deploying"
---

Deploy this app to Nimbus Land as "guestbook". It is two files.

package.json:

```json
{
  "name": "guestbook",
  "scripts": { "start": "node server.js" },
  "dependencies": { "express": "^5.0.0", "better-sqlite3": "^12.0.0" }
}
```

server.js:

```js
const express = require("express")
const Database = require("better-sqlite3")
const db = new Database("data/app.db")
db.exec("create table if not exists entries (id integer primary key, body text)")
const app = express()
app.use(express.urlencoded({ extended: false }))
app.get("/", (_req, res) => res.send(db.prepare("select body from entries").all().map(r => r.body).join("<br>")))
app.post("/", (req, res) => { db.prepare("insert into entries (body) values (?)").run(req.body.body); res.redirect("/") })
app.listen(process.env.PORT || 3000)
```
