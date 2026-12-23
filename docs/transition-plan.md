# Moving gog from REST to Google's MCP servers: a two-stage plan

This plan is about `gog` ([openclaw/gogcli](https://github.com/openclaw/gogcli)) and the agent skills built on it. The same reasoning applies to any tool that reaches Workspace through the REST APIs on behalf of an AI agent. Which option gog takes is the gogcli maintainers' decision. This page sets out what we found, so they can make it. Discussion: [openclaw/gogcli#1354](https://github.com/openclaw/gogcli/issues/1354).

## The rules being designed for

- **From 1 February 2027, AI-driven access goes through a Google MCP.** A Workspace access tool "must use a Google MCP" when it is driven by an AI agent, harness or model. Agents that call the REST APIs directly are held to Standard Tier quotas. ([AI Tools Addendum](https://workspace.google.com/terms/ai-tools/), Additional Terms item 1; [quota tiers](https://developers.google.com/workspace/guides/quota-usage-tiers))
- **Since 12 November 2026, agent clients must be flagged.** Google's MCP servers accept only OAuth clients marked "Use this client for an AI-powered agent". ([Configure MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers))
- **From 1 February 2027, data limits apply.** Derived "Google Technical Information" can be kept for at most 30 days, and no user data may be kept after disconnect. (Addendum items 2(b) and 2(d))
- **From 1 April 2027, Scaled Tier billing starts.** Projects that opt into Scaled Tier pay per request. Standard Tier stays free at 5,000 requests per day, per project, per product. ([Quota pricing](https://developers.google.com/workspace/guides/quota-pricing))

`gog mcp`, gogcli's own local MCP server, still calls REST underneath. As far as we can tell it isn't a Google MCP under these terms.

## Stage 1, now: Personal mode setup

Add `gog auth setup --personal`, which opens Google's Personal mode page and stores the downloaded client. This is useful today, whatever happens in Stage 2. Users get an agent-flagged client without consent-screen work or 7-day token expiry, and the same client works later with Google's MCP servers. Tested live on 28 November 2026; see [findings](findings.md#1-personal-mode-gives-one-person-an-agent-ready-oauth-client-from-one-page).

## Stage 2, by 1 February: how gog reaches Google for agents

Coverage first ([command map](gog-command-map.md)): 288 of gog's 634 commands have a candidate tool on Google's MCP servers (23 December 2026), made up of:

- 255 on `/mcp/v1self`
- 8 on People's `/mcp/v1`
- 25 behind Google's approval prompts: 22 listed only on `/mcp/v1`, and 3 that `/mcp/v1self` lists but refuses (Gmail trash and filter creation, Drive trash)

The other 346 have no equivalent. For an agent, they would have to be refused.

| | Option 1: use gwscli | Option 2: MCP transport inside gog | Option 3: the host's own MCP client |
|---|---|---|---|
| What it is | Point agent users and skills at Google's CLI | gog talks to Google's MCP servers itself | Agents call Google's MCP servers through their host, such as OpenClaw's `mcp.servers` |
| Who maintains it | Google | gogcli, against Google's changing tool schemas, across a large set of command translations | The host, and the plugin that configures it |
| Read-only setup today | Broken for Drive and People ([finding 6](findings.md#6-gwsclis-recommended-read-only-setup-breaks-drive-and-people-reads)) | Works; gog controls its own scopes | Needs host support for Google's client secret |
| Accounts and token storage | One client, one account, plain-file token | Several clients and accounts, encrypted file keyring | Host-managed auth profiles |
| Output for scripts | No `--json`, shapes vary ([finding 9](findings.md#9-gwsclis-output-is-hard-for-scripts-to-rely-on)) | gog's existing stable output | Typed MCP results |
| Google's approval prompts | Answered on stdin, which the agent can answer itself ([finding 4](findings.md#4-gwsclis-approval-prompt-can-be-answered-by-the-agent-itself)) | Needs a relay to a person; must not read stdin in agent mode | Needs host support. For OpenClaw: [#205466](https://github.com/openclaw/openclaw/issues/205466) |

## What holds under any option

- **Keep tokens out of the agent's reach.** If the agent can read the token, it can call REST directly ([finding 3](findings.md#3-an-agent-that-can-read-the-stored-token-can-call-rest-and-skip-mcp-entirely)). Hold agent credentials across a boundary the agent process can't read through: a separate user, a container, a credential helper or the host's own store.
- **Approvals go to a person, not to stdin.** In agent mode, a tool should fail fast with a clear "approval required" error and let the host relay the question. It shouldn't wait for an answer the agent can supply itself. gog's own [VISION](https://github.com/openclaw/gogcli/blob/main/VISION.md) already asks for "no hidden prompts in automation".
- **Tie the rule to the credential, not to a flag.** Whether a client is agentic is recorded when it's created. A tool can refuse direct REST calls on an agentic client, whatever flags or environment variables say. (Guess, as a design proposal)
- **No backups for agents.** `gog backup` exports mailbox data to persistent archives. Run by an agent, that would keep user data past disconnect (Addendum item 2(d)).

## Further out: real human sign-off

MCP's specification has a stronger approval mode than the one Google uses. In URL mode, the person completes the step on a web page the client never sees, and the server must verify who they are. Servers "MUST use URL mode" for interactions involving credentials or authorizing transactions. ([MCP elicitation](https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation)) Google's Workspace servers use form mode, where the answer passes back through the client.

OpenClaw has an accepted design for outside verification of approvals, such as a hardware key: RFC 0011, plugin-owned external verification. Its runtime work hasn't landed. Neither of these is gog's to solve, but both show where a sign-off the agent can't fake would come from.
