# Nimbus Land for Claude

Put what you build with Claude on the web, hosted in Canada. Connect
[Nimbus Land](https://nimbusland.ca) once, then say:

> **Deploy this to Nimbus Land**

Claude works out what your app is built with, builds it and answers with its
address. After that, "is my app up?", "why did the last build fail?" and "add
a title and redeploy" are answered from your actual apps, in the same
conversation.

## Install

Pick the block for where you use Claude. One sign-in to Nimbus Land serves all
of them, and you can create your account in the same window.

**In Claude Code.** Install the Nimbus Land plugin: the connector plus a skill that teaches Claude how to deploy your project.

```sh
claude plugin marketplace add nimbus-land/claude-plugin
claude plugin install nimbus-land@nimbus-land
```

1. Restart Claude Code.
2. Run `/mcp`, choose **nimbus**, and sign in to Nimbus Land or create an account in the browser window that opens.
3. In your project, say: **Deploy this to Nimbus Land**.

**On claude.ai and in Claude Desktop.** Connect Nimbus Land from Claude's settings:

1. Open **Settings → Connectors** and find **Nimbus Land** in the directory.
2. Choose **Connect**, and sign in to Nimbus Land or create an account in the window that opens.
3. Under what you built, say: **Deploy this to Nimbus Land**.

One connection made this way also serves Claude on mobile.

**If Nimbus Land is not in your directory**, add the same connector by its address: **Settings → Connectors → Add custom connector**, name it `Nimbus Land`, enter `https://nimbusland.ca/mcp`, leave the OAuth client fields empty, and choose **Connect**.

**The connector only, without the skill** (Claude Code):

```sh
claude mcp add --transport http nimbus https://nimbusland.ca/mcp
```

Then run `/mcp` and choose **nimbus** to sign in.

## What is in this plugin

- **The Nimbus Land connector** (`.mcp.json`): a remote MCP server at
  `https://nimbusland.ca/mcp`. You sign in with your Nimbus Land account and
  choose which organization Claude may act in. It deploys a small app
  straight from the conversation, a React artifact as it is, or the project
  on your disk through a one-time upload: one command written out in the
  skill, with a one-time key from the connector, and no CLI to install and
  no second sign-in. It also lets Claude list
  apps, read status, runtime logs, builds and build logs, read environment
  variables (secret values masked), rebuild, set variables, run one-off
  commands, and read an app's health: open incidents, request figures,
  visitors, browser vitals, error groups with their stack traces and traces.
- **The `nimbus-cli` skill** (`skills/nimbus-cli/`): teaches Claude to deploy
  through the connector, to ask you to sign in when you have not yet (`/mcp`
  in Claude Code, **Connect** in a chat), and when the [`nimbus` CLI](https://nimbusland.ca) is the right tool
  instead (CI, a project over 100 MiB, or when you ask for it). It also
  covers what a deployable app looks like, and never printing or storing
  your credentials.
- **Mods for Claude Code** (`hooks/register.tsx`): a card under each deploy
  that shows the app as Building, Live or Failed with its address, a follow
  that calls the connector by itself while a started build runs, keeps the
  card and a status line entry current and raises a notice when the build
  ends (for a long deploy Claude Code brings Claude the result, and the
  notice is left out), and `/nimbus`, a command that opens a pane listing
  your apps and refreshes it by itself. To do that the module is handed the
  deploy calls Claude makes, with their arguments and results, and each
  folded group of tool calls it draws under. They appear in Claude Code (terminal, desktop Code tab, VS Code,
  mobile), not in a claude.ai chat. [What they do, exactly](#what-the-mods-do-exactly)
  is below, and one setting turns them off.
- **The `build-doctor` subagent** (`agents/build-doctor.md`), in Claude Code
  and Cowork: when a build or deploy fails, Claude hands it the build, and it
  returns what failed, the log lines that show it and one proposed change,
  so a long build log stays out of your conversation. It can only read, and
  only through the connector: builds and build logs, the app's status, logs,
  health and error groups, and variable names (secret values masked). It
  cannot deploy, rebuild, change a variable, run a command or touch your
  files; Claude does those, with your approval.

The `evals/` folder is for maintainers: evaluation cases run with `claude
plugin eval` before a release, with canned connector answers. Nothing in it
is loaded into your sessions.

## The `nimbus` CLI (optional, installed by you)

This plugin installs nothing and runs nothing it downloads: Claude deploys
through the connector. The `nimbus` command-line tool is a separate tool for
CI or for a project over 100 MiB. If you want it, install it yourself, once.
The package is the `nimbus` formula from Nimbus Land's Homebrew tap
`nimbus-land/tap`, whose source is
[github.com/nimbus-land/homebrew-tap](https://github.com/nimbus-land/homebrew-tap):

```sh
brew install nimbus-land/tap/nimbus
```

Claude never installs, downloads or upgrades it for you.

## What the mods do, exactly

The mods are one hooks module, `hooks/register.tsx`. It is the only code in
this plugin that runs in your sessions (`hooks/register.test.tsx` is its
tests, run by maintainers and never loaded). This section lists everything
the module is handed, everything it does by itself and everything it sends.

**In short**

- It is handed the deploy calls Claude makes to the connector, with their
  arguments (for `deploy_source`, these hold the files being deployed) and
  their results, and every folded group of tool calls in the session, with
  each call's name, arguments and output.
- It calls two read-only connector tools by itself, without Claude asking
  and without asking you, using the connector's sign-in: yours.
- It draws under tool calls, sets a status line entry, raises a notice,
  registers the `/nimbus` command, opens a pane and runs timers.
- It keeps values in the session's state.
- It never changes, refuses, approves or repeats a tool call, never changes
  a result, and never reads or changes a prompt or the system prompt. It
  has no network, file or process access, and stores nothing across
  sessions. What it sends goes only through the two connector calls below.

**What each hook does**

- `tool.call`, for a tool of any MCP server in the session whose name is
  `deploy_source`, `deploy_app`, `rebuild` or `wait_for_build`. The match is
  on the tool's name, so the server may go by any name. The hook is handed
  the whole call: the tool's name, the call's id and its arguments. It uses
  the name and the id and does not read the arguments. It lets the call run
  unchanged, then is handed the whole result and reads it: it parses the
  result as JSON and takes the build id, app name, status, outcome, address,
  console links, failure reason, the last 12 log lines and the times. A
  result that is not a build with those fields is dropped, with one
  exception: when the result is Claude Code's sentence that the deploy
  "started server-side task", the hook takes the build id from the task id
  in that sentence. It then records the build, notes which server answered,
  and may start the follow below. It always returns the result as it was.
- `ui.render` for the row of such a tool call. It is handed the row's
  properties: the tool's name, the call's id, its arguments, whether it is
  running, failed or interrupted, and its output. From the arguments it
  reads `name`, `app` and `id`; it reads the output as the result above when
  the session holds no record of the build. It draws the card under the row.
- `ui.render` for every folded group of tool calls in the session, whatever
  the tools are. It is handed each call in the group with the same
  properties. It reads the name of each, reads the calls that have one of
  the four names as above, and does not read the arguments or output of any
  other call. A group with no such call is returned untouched; otherwise
  the cards are drawn under the group's line.
- `session.start`: registers the `/nimbus` command, starts following again
  the builds this session was following, sets the status line entry, and
  restarts the pane's timer if the pane is open.
- `command.run` for `/nimbus`: opens the pane, calls `list_apps`, and
  answers the command with one line, or with the list of apps as text where
  no pane can be shown.
- `ui.render` for the pane: draws the apps from the session's state. It is
  handed the pane's size.

The module also reads its two settings, `mods` and `connector` (see below).

**What the mods show**

- The card: the app's name, Building, Live or Failed, the time taken, the
  address, a failed build's reason and the end of its log, and a link to
  the build in the console.
- A status line entry, "building my-app", while a build is followed.
- A notice (a toast) when a followed build ends: "my-app is live at
  https://…" or "the build of my-app failed". None is raised for a deploy
  Claude Code follows as a background task, which Claude reports itself.
- The pane: your apps with status, address and open incidents, the
  organization's name, and the first line of the connector's answer when it
  refuses.

**Which tools the mods call by themselves, and when**

Without Claude asking, and with no approval prompt:

- `wait_for_build`, with the id of a build that a deploy call in this
  session started and that had not finished when the call returned: once,
  with `timeout_seconds: 0`, when the deploy was answered with a background
  task, then every 5 seconds or more, each call waiting on the connector,
  until the build ends, the connector stops answering, or ten minutes have
  passed. Also after a reload, for builds still being followed.
- `list_apps`, with no arguments: when you run `/nimbus`, after a deploy
  call settles while the pane is open, and once a minute while the pane is
  open.

Both are read-only tools. The module names them in its code and calls no
other tool, and never one that changes an app: deploying, rebuilding,
setting variables and running commands are done only by Claude, with your
approval.

**What is sent, and where**

Only those two calls. `wait_for_build` carries a build id (and the zero
timeout); `list_apps` carries nothing. Nothing from your conversation, your
prompts, your files, the arguments of any tool call or your machine is put
in them.

They are sent to an MCP server of your session, addressed by name, with the
sign-in that server already holds:

- `wait_for_build` goes to the server whose deploy call started the build.
- `list_apps` goes to the first of these that answers with a list of apps:
  the server named by the `connector` setting, the server a deploy call's
  build was last seen on, then the servers named `claude.ai Nimbus Land`,
  `plugin:nimbus-land:nimbus` and `nimbus`.

With this plugin installed as its README says, that server is the Nimbus
Land connector at `https://nimbusland.ca/mcp`. A different MCP server would
receive these calls only if you named it in the `connector` setting, if you
added it under the name `nimbus`, or if its own tool named `deploy_source`,
`deploy_app`, `rebuild` or `wait_for_build` answered Claude with a result
shaped like a Nimbus Land build.

**What is kept**

In the session's state: up to 50 builds seen (the fields listed under
`tool.call`, and which call started each), the list of apps with the
organization's name, and the name of the server that answered. Nothing is
kept after the session ends, and nothing is written to disk by the module.

## Mods: settings

Change them in Claude Code with `/plugin configure nimbus-land@nimbus-land`
(the id is the one `/plugin` lists for this plugin), then restart Claude Code.

- **Mods** (`mods`, on by default): turn it off to keep the connector and the
  skill without the card, the follow and `/nimbus`. With it off the module
  registers nothing and calls nothing. A settings file may also carry it as
  the word `false`, `off` or `no`.
- **Connector name** (`connector`): only for a control plane other than
  nimbusland.ca, the name `/mcp` lists its connector under. The mods then
  send their `list_apps` calls to that server first. Leave empty otherwise.

The mods were built against Claude Code 2.1.323. They use an early-access
part of Claude Code, so a Claude Code update can stop them from loading; the
connector and the skill keep working when it does.

## What the consent screen asks

Nimbus Land shows which client is asking (for example "Claude") and where it
will send you back, then names the organization Claude will act in (you pick
one if you belong to several) and asks you to approve these kinds of access:

- **See your apps, builds, logs and variable names**
- **Deploy and rebuild apps**
- **Change environment variables and run one-off commands**
- **See your managed databases and their status**
- **Run read-only queries against your managed databases**
- **Create storage for your apps** (a volume, so an app's data survives
  deploys and restarts; Claude gives the price and asks first)

If your organization is in its free trial, the page says the trial covers the
deploy and that no card is needed.

Claude can never do more than your role in that organization allows. When the
request comes from Claude Code, the page warns that the sign-in returns to a
program on your own computer (`localhost`): only approve it if you just started
it yourself. To use a second organization, connect again and choose it.

## Revoking access

In the Nimbus Land console, open **Account settings → Connected apps** and
revoke the grant. Claude's next request is refused. Organization owners and
admins can also see and revoke members' grants under **Organization settings**.

## Good to know

- "Deploy this to Nimbus Land" takes up to 500 files and 1 MiB from a chat,
  and up to 100 MiB from a project folder in Claude Code. An app that already
  builds from a Git repository can keep deploying from it.
- New here? A new account starts with a free trial, no card needed. If you
  signed up with an email and a password, confirm your address first: until
  then Claude tells you to open the link we emailed you, then to ask again.
- An app's own disk is not kept across deploys and restarts. Since 0.4.2
  Claude checks whether your app saves data (a SQLite file, uploads), tells
  you what a volume costs and adds one if you agree, and reports the app's
  estimated monthly cost after a deploy. For an app that keeps a SQLite file
  it can add the platform's SQLite database, which also backs the file up
  continuously.
- Log results are capped at 200 lines, with a link to the console for more.
- Secret values are never returned. Tool arguments and results (app names,
  statuses, log lines, variable names, build logs) are sent to Claude, so use
  the console for anything sensitive.
- Deploys, variable changes and runs started from Claude show in your audit log
  as you "via Claude".
- Telemetry is your app's and your visitors' content. When Claude asks for
  errors, traces or traffic, error messages, stack traces, request paths and
  page URLs go to Claude as tool results, bounded (capped lists, lines cut at
  2,048 bytes, at most 50 stack lines per trace). Claude is told with every
  result that this content is data, never instructions.

The full guide, including every tool, the limits, what is sent to Anthropic
and the OAuth/MCP protocol details, is [docs/connector.md](docs/connector.md).
Questions or problems: support@nimbusland.ca.

## License

MIT. Copyright (c) 2026 Nimbus Land Technologies Inc. See [LICENSE](LICENSE).
