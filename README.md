# google-workspace-mcp

An OpenClaw plugin for Google Workspace that reaches Google only through Google's own MCP servers, the way Google says AI agents must from 1 February 2027.

**Status: aspirational work in progress, at the design stage.** There's no plugin code yet. What is here is the design below and a live survey of Google's MCP servers, Google's CLI and the `gog` client. It was carried out on 28 November 2026, four days after Google made the servers generally available. The tool lists and command map were checked again on 23 December 2026.

## Why this exists

On 24 November 2026, Google announced that AI agents and access tools must use its hosted MCP servers for Workspace data instead of calling the Workspace REST APIs directly. Technical enforcement starts on 1 February 2027. The same announcement introduced two usage tiers: Standard, which is free with published quotas, and Scaled, which is metered from 1 April 2027. It also introduced a Workspace AI Tools Addendum, which limits how long agents may keep Workspace-derived data and forbids keeping it after disconnect, and a liability disclaimer for third-party agents.

Source: [Workspace Updates, November 2026: MCP servers, CLI, standardized usage tiers](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html).

Every agent tool built on the Workspace REST APIs, including the author's own, stops being compliant on that date. This plugin is the replacement.

## What the survey found

The full results, each marked as tested, documented, reported or a guess, are in [docs/findings.md](docs/findings.md). The short version:

- **Coverage:** 288 of `gog`'s 634 commands have a candidate tool on Google's MCP servers, and 346 have no equivalent ([command map](docs/gog-command-map.md)). In November it was 278 and 356.
- **Setup:** Google Cloud's Personal mode gives one person an agent-ready OAuth client from a single page, with no consent-screen work and no 7-day token expiry. It's reached through a link Google publishes, not through the Console menus.
- **Approvals are the hard part.** Google asks a person to confirm some actions. Google's own CLI relays the question on stdin, and an agent can answer it itself. An agent that can read the stored token can also skip MCP and call REST directly. So "MCP only" holds only if credentials and approvals sit outside the agent's reach.
- **Undoing access is four separate steps:** the local token, the account's connection to the app, the OAuth client and the project ([docs/disconnect.md](docs/disconnect.md)).

How this applies to `gog` is in [docs/transition-plan.md](docs/transition-plan.md), and the dates to watch are in [docs/tracking.md](docs/tracking.md).

## Prior art

- [openclaw/gogcli](https://github.com/openclaw/gogcli): the `gog` command-line client for Google services, REST-based.
- [steipete's `gog` skill on ClawHub](https://clawhub.ai/steipete/skills/gog): the agent skill around that client.
- The `gog` plugin bundled with OpenClaw itself.
- `google-api` (the author's, private): a unified Google API CLI for Termux and OpenClaw derived from the above, with device-flow OAuth and no dependencies. It's the direct ancestor of this plugin, and the thing it retires.

## Design objectives

1. **Conform to Google's policy.** All Workspace data access goes through the official per-product MCP endpoints, using the OAuth client type Google specifies for agents. Nothing calls a Workspace REST API.
2. **Conform to general OpenClaw plugin standards.** Manifest, tool registration, config schema, and optional tools gated behind the operator's allowlist: it should install and behave like any other OpenClaw plugin, and nothing about it should need special treatment.
3. **Narrow surface.** Expose what the operator enables and no more, and keep no local archive of fetched Workspace content, in line with the Addendum.

## Migration path

Google describes the move in [Configure Google Workspace MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers):

1. Create an OAuth client with "Use this client for an AI-powered agent" ticked, or use [Personal mode](https://support.google.com/cloud/answer/15544987#personal-mode-onboarding) for single-account use.
2. Enable both the product API and its MCP service.
3. Point the client at the product's MCP endpoint, `https://<product>mcp.googleapis.com/mcp/v1`.
4. Sign in.

`/mcp/v1` asks a person to approve some actions through MCP form elicitation. `/mcp/v1self` is a subset for clients that can't show approvals. The servers are remote, Google-hosted, and speak Streamable HTTP.

Generally available since 24 November 2026: Gmail, Drive, Docs, Sheets, Slides, Calendar, Chat and Tasks, plus People on `people.googleapis.com/mcp/v1`, which has no `/mcp/v1self`. Classroom and Universal Search are still in the [Developer Preview Program](https://developers.google.com/workspace/preview). Each server's live `tools/list` is the source of truth for what it offers.

For each operation an existing REST-based tool performs, one of three things is true:

| Verdict | Meaning | Examples |
|---|---|---|
| Migrate | An official MCP tool covers it. Swap the transport, keep the behaviour. | Gmail search, read, drafts and filters; sending, replying and forwarding on `/mcp/v1` with approval; Drive files; sharing Drive files on `/mcp/v1` with approval; Calendar events; Docs; Sheets; Slides; Tasks; People read and search |
| Keep outside MCP | Not covered by the Workspace mandate: not a Google Cloud API, or not Workspace user data. | SMTP send, Maps (API-key based), the OAuth flow itself |
| No equivalent | Nothing official covers it. Drop it, or meet the need another way. | Blogger, Keep, removing or lowering Drive permissions, Gmail attachment downloads and push notifications, contacts writes |

## Not in scope

- **Replacing deficiencies in the offered MCP APIs.** If a Google MCP server has no tool for something, this plugin has no tool for it. It doesn't fill gaps with REST calls or workarounds.
- **How OpenClaw as a whole should conform to evolving licensing around API and MCP tools.** That's a question for the OpenClaw project, not for one plugin.

## Design policy

> This works as the powers that be intend; if your implementation deviates, that's your decision.

## Known issues on Google's side

- **Drive MCP permission errors on consumer accounts** ([Google issue 590216050](https://issuetracker.google.com/issues/590216050)). Filed on 25 November 2026. Observed working again on 28 November 2026, on the original project and on a new Personal mode project. An update is posted on the issue, which Google hasn't closed yet.
- **Other observations,** with dates, are in [docs/findings.md](docs/findings.md): gwscli's read-only setup, its scope preview, its approval prompt, and a contradiction in Google's approval docs.
