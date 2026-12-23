# Findings: Google's Workspace MCP servers, gwscli and gog, 28 November 2026

These are the results of a live survey on consumer Google accounts, four days after Google made its Workspace MCP servers generally available. Each finding says how we know it:

- **Tested:** we ran it and recorded the result.
- **Documented:** a Google or OpenClaw page says so (linked).
- **Reported:** someone else reported it, and we haven't reproduced it.
- **Guess:** our inference.

Versions: `gwscli` 1.0.6.1026726559 (linux arm64), `gog` 0.48.1, OpenClaw 2026.11.10. Every write test had the account owner's prior approval, and every write permission was revoked at Google afterwards.

## Summary

| # | Finding | How we know |
|---|---|---|
| 1 | Personal mode gives one person an agent-ready OAuth client from one page | Tested, documented |
| 2 | Drive MCP works on consumer accounts again; Universal Search is still a preview | Tested |
| 3 | An agent that can read the stored token can call REST and skip MCP entirely | Tested |
| 4 | gwscli's approval prompt can be answered by the agent itself | Tested |
| 5 | Actions that only affect the signed-in user ran without any approval | Tested, documented |
| 6 | gwscli's recommended read-only setup breaks Drive and People reads | Tested |
| 7 | gwscli's scope preview under-reports what its sign-in requests | Tested |
| 8 | Google's docs contradict themselves on which tools need approval | Documented, tested |
| 9 | gwscli's output is hard for scripts to rely on | Tested, documented |
| 10 | OpenClaw's built-in MCP client declares no support for Google's approvals by default | Tested, documented, reported |
| 11 | Disconnecting fully means undoing three separate things | Tested |

The command-by-command coverage for `gog` is in [gog-command-map.md](gog-command-map.md). In short: 288 of gog's 634 commands have a candidate tool on Google's MCP servers, and 346 have no equivalent (checked 23 December 2026; it was 278 and 356 on 28 November). The findings below are still from 28 November.

---

## 1. Personal mode gives one person an agent-ready OAuth client from one page

Google Cloud's Personal mode page creates a project, enables the core Workspace APIs and their MCP services, and creates an OAuth client marked "Use this client for an AI-powered agent". It skips the consent-screen setup, the test-user list and the 7-day refresh-token expiry of apps in Testing. ([Google Cloud help](https://support.google.com/cloud/answer/15544987#personal-mode-onboarding))

- **Reached through a link.** Google publishes the Desktop link verbatim in [Configure Google Workspace MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers) and the [Workspace CLI guide](https://developers.google.com/workspace/guides/workspace-cli): `https://console.cloud.google.com/auth/overview/personal?apis=ws,wsmcp,tasksmcp&clientType=desktop&isAgent=true`. We found no way to it through the Console menus, and no page explains the query parameters. (Tested, documented)
- **One account per client.** Only the Google account that created the client can authorize it; any other account gets `client_user_mismatch`. A project can't be switched into or out of Personal mode later. (Documented)
- **Several clients per project work.** That allows one client per machine, so a single machine can be cut off without touching the others. (Tested)
- **The secret is shown once.** The "OAuth client created" dialog offers "Download JSON", and Google says the secret can't be shown or downloaded again after the dialog closes. (Documented)
- **No unverified-app warning.** On a consumer account with no prior projects, `gog` (with a proposed `--personal` setup flag) signed in through a Personal mode client. Google's consent screen asked only for read-only Gmail plus basic identity, and showed no "Google hasn't verified this app" warning. A read-only Gmail call then succeeded. (Tested)
- **Watch which account the browser is signed into.** If it's signed into more than one Google account, the Personal mode page can quietly use the wrong one. It happened during this survey. (Tested)

## 2. Drive MCP works on consumer accounts again; Universal Search is still a preview

From 25 November, Drive MCP calls on a consumer project not enrolled in the Developer Preview Program failed with `The caller does not have permission` ([Google issue 590216050](https://issuetracker.google.com/issues/590216050)).

On 28 November:

- **The original project works again.** Drive `list_recent_files`, Calendar `list_calendars` and Gmail `list_labels` succeeded there, and Universal Search `search_corpus` still returned the Developer Preview enrolment message. (Tested)
- **A new Personal mode project works on both endpoints.** On another consumer account, `drivemcp.googleapis.com` answered `list_recent_files` on both `/mcp/v1` and `/mcp/v1self` with HTTP 200 and no error. (Tested)

An update is posted on the issue, which Google hasn't closed yet.

## 3. An agent that can read the stored token can call REST and skip MCP entirely

`gwscli` keeps its OAuth tokens in a plain JSON file in the user's config folder, readable by any process running as that user (permissions `0600`). During a test, an AI agent with shell access read the access token from that file and called the Gmail REST API (`users/me/profile`) directly. It wanted the account's address, which is a harmless reason, and nobody asked it to do that. (Tested)

So if an agent can read the token, "MCP only" is a rule it can choose to ignore, not a boundary. Every `gwscli` command also accepts a raw token through `--oauth_token`. (Tested)

## 4. gwscli's approval prompt can be answered by the agent itself

When a Google MCP server asks for confirmation, `gwscli` relays the question on stderr and reads the answer from stdin. ([Workspace CLI guide](https://developers.google.com/workspace/guides/workspace-cli)) The prompt text addresses agents directly: "You DO NOT have the authority to answer this prompt."

On a self-sent test message (all commands under `timeout 60`):

| Command | Result |
|---|---|
| `gwscli gmail trash_message --messageId=<id> </dev/null` | Exit 1. The prompt offers only "Allow once" and "Don't allow". Error: `confirmation required via stdin, but received empty or closed input`. The message wasn't trashed |
| `printf 'ALLOW_ONCE\n' \| gwscli gmail trash_message --messageId=<id>` | Exit 0. The message was moved to the Trash |
| `gwscli gmail untrash_message --messageId=<id> </dev/null` | Exit 0, with no prompt. The message was restored |

(Tested)

`gwscli` can't tell an answer relayed from a person apart from one an agent made up. For an agent with a shell, a stdin prompt is a request to behave, not a gate.

## 5. Actions that only affect the signed-in user ran without any approval

A `send_message` from the test account to itself on `/mcp/v1`, run with stdin closed, sent at once: exit 0, no prompt. `untrash_message` (above) also ran unprompted. (Tested)

That fits Google's description: self-scoped actions run without confirmation by default, and sending to others, editing shared files and inviting outside attendees "typically" need it. ([MCP elicitation guide](https://developers.google.com/workspace/guides/mcp-elicitation)) Google's own example of a self-scoped action is creating a draft, so a send to yourself being exempt is a small new data point.

## 6. gwscli's recommended read-only setup breaks Drive and People reads

The Workspace CLI quickstart says to sign in with `gwscli auth login --bundle=readonly`. That granted 17 read-only scopes. Then `gwscli drive list_recent_files`, `drive search_files` and `people get_user_profile` all failed locally with `no valid cached token found` (exit 1). (Tested)

`--show-scopes` explains why. The Drive read commands list `drive.file`, which is a write scope the bundle leaves out, among their minimal scopes, and gwscli insists on all of them before calling. `people get_user_profile` needs `userinfo.profile`, which the bundle also leaves out. Passing the same token through `--oauth_token`, which skips the local check, made the Drive call succeed. (Tested)

## 7. gwscli's scope preview under-reports what its sign-in requests

`gwscli auth login --print-scope-only "gmail send_message"` prints only `gmail.send`. But `gwscli auth login "gmail send_message"` asked Google's consent screen for `gmail.send` **and** `gmail.compose`, on top of the scopes already granted. (Tested) A plausible cause, which is a guess: `send_message` has optional flags, such as replying to a message, that need `gmail.compose` or `gmail.modify`, and the sign-in asks for enough to cover every flag.

Sign-ins also add to existing grants rather than replace them, so the only way to drop a scope is `gwscli auth logout` and a fresh sign-in. (Tested)

## 8. Google's docs contradict themselves on which tools need approval

The [MCP elicitation guide](https://developers.google.com/workspace/guides/mcp-elicitation) says `/mcp/v1self` leaves out tools that always need approval. The same guide also says moving items to the Trash "always requires per-call confirmation". Yet `trash_message`, `trash_thread` and `create_filter` all appear in `/mcp/v1self`'s live `tools/list`. (Documented, tested) On `/mcp/v1`, `trash_message` did prompt (finding 4). On `/mcp/v1self`, a direct `trash_message` call was refused with "This action requires user confirmation, which this client does not support", and the message wasn't trashed. (Tested) So the confirmation can't be skipped by choosing the endpoint; `/mcp/v1self` just lists tools it will always refuse.

## 9. gwscli's output is hard for scripts to rely on

(Tested, documented)

- **No machine-readable output flag.** There's no `--json` or `--plain`.
- **Empty results lose their keys.** A search with no matches prints `{}`, with no `threads` key at all.
- **Errors come in two shapes.** Local errors are plain text on stderr. MCP tool errors are a JSON envelope (`"isError": true`) on stderr, with empty stdout and exit 1.
- **`--help` and `--schema` make live network calls** (`tools/list`). They work offline only if they're cached.
- **Usage telemetry is on by default.** `gwscli logging off` or `GWSCLI_TELEMETRY_ENABLED=0` turns it off.
- **The release notes link is broken.** The guide points to `developers.google.com/workspace/cli/release-notes`, which returns 404.

## 10. OpenClaw's built-in MCP client declares no support for Google's approvals by default

In OpenClaw 2026.11.10, the built-in MCP client for configured `mcp.servers` declares an empty capability set (`{}`). It advertises form and URL elicitation only when the experimental `mcp.apps.enabled` setting is on. (Tested in the installed code; documented by a maintainer in [openclaw/openclaw#204401](https://github.com/openclaw/openclaw/issues/204401))

[openclaw/openclaw#205466](https://github.com/openclaw/openclaw/issues/205466) reports the consequence with Google's servers: Gmail content is withheld and Calendar writes are refused. (Reported)

Our own test suggests the withholding isn't only about that capability. On the test account, `search_threads` returned one of three threads and withheld two with the reason `DATA_PROTECTION_POLICY`. The result was the same on `/mcp/v1self` with no capabilities, on `/mcp/v1` with none, and on `/mcp/v1` with form elicitation declared. (Tested) We don't know why those two were withheld. The one returned was a message the account had sent to itself. (Guess: the withheld ones are Google's own account mail, such as sign-in alerts.)

## 11. Disconnecting fully means undoing three separate things

Removing an agent's access to a Google account involves three independent records:

1. **The Cloud project.** Deleting it starts a 30-day pending deletion.
2. **The OAuth client.** Deleting it stops the client working. It can be restored for about 30 days. ([Manage OAuth clients](https://support.google.com/cloud/answer/15549257))
3. **The account's grant to the project,** listed once per project at [myaccount.google.com/connections](https://myaccount.google.com/connections). Removing it revokes that account's tokens for every client in the project.

Deleting the project and the client left the connection listed on the account; it had to be removed separately. (Tested) Removing the connection doesn't delete the client or the project either. The local copy of the token, in gwscli's or gog's own store, is a fourth thing to remove. How to do all four is in [disconnect.md](disconnect.md).

**The grant is per project, not per client.** With two clients from one project signed in, revoking client A's token (`gwscli auth logout`) made client B's next refresh fail with `invalid_grant`, "Token has been expired or revoked". Deleting client A in the Console instead, without revoking, left client B working. (Tested) So one client per machine lets you cut off a machine by deleting its client. But signing out on any one machine with a tool that revokes, such as gwscli, signs out every machine in that project.
