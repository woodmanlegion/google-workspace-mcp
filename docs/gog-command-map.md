# Complete `gog` (`v0.48.1`) → Google Hosted MCP Command Map

**Date:** 2026-11-28, updated 2026-12-23
**Source Tree Walked:** `gog schema --json` (`gog` `v0.48.1`, commit `44364d31`) — **634 canonical leaf commands** across all top-level groups and shortcuts (**verified**).
**Target Endpoints Probed:** Live unauthenticated JSON-RPC `tools/list` against both `/mcp/v1` and `/mcp/v1self` on all 11 Google Workspace MCP hosts + `gwscli <service> <tool> --help` and `--schema` inspection + live authenticated calls on a consumer test account (**verified** 2026-11-28).
**Update, 2026-12-23 (00:48 UTC):** `tools/list` re-run without a sign-in on both endpoints of the same 11 hosts, and only the affected rows changed. The `gog` command list is still `v0.48.1`, and no tool was called live again (**verified**). Dates for new tools come from Google's [release notes](https://developers.google.com/workspace/release-notes) (**documented**).

> **Disambiguation:** `gog mcp` is `gogcli`'s existing *local* stdio MCP server that shells out to `gog`'s REST-backed subcommands. Every MCP reference in the mapping below refers strictly to **Google's hosted remote Workspace MCP servers** (`https://*mcp.googleapis.com/mcp/v1` and `/mcp/v1self`, plus `https://people.googleapis.com/mcp/v1`).

---

## 1. Status & Evidence Legends

### Status Column
| Marker | Definition |
|---|---|
| `/mcp/v1self` | Has a candidate Google-hosted MCP tool advertised on **both `/mcp/v1self` and `/mcp/v1`** (**verified** via live `tools/list`). Does not *always* require approval forms under default policy, though specific target resources or Workspace admin policies can still trigger elicitation (<https://developers.google.com/workspace/guides/mcp-elicitation#endpoints>, **documented**). |
| `needs Google's approval forms` | Candidate Google-hosted MCP tool is advertised **only on `/mcp/v1`** and omitted from `/mcp/v1self` (**verified** via live `tools/list` diff), because default policy always requires MCP form elicitation (`elicitation/create`). Also used for three tools that `/mcp/v1self` lists but refuses: Gmail `trash_message` (**verified** 2026-11-28: `isError`, "This action requires user confirmation, which this client does not support"), and `trash_thread`, `create_filter` and Drive `trash_file`, which the elicitation guide says always need confirmation (**documented**, not called). |
| `/mcp/v1` | Candidate tool is on `/mcp/v1` where the server provides **no `/mcp/v1self` endpoint** (`https://people.googleapis.com/mcp/v1` returns `200` on `/mcp/v1` and `404` on `/mcp/v1self`, **verified**). |
| `no equivalent` | No official Google-hosted Workspace MCP tool covers the command (unmapped Workspace REST feature, non-Workspace Google/third-party API, or local CLI/auth/config utility). |

### Evidence Column
| Evidence Level | Meaning |
|---|---|
| `called live` | Target MCP tool was executed live against a consumer test account on 2026-11-28 and succeeded (`gmail.list_labels`, `gmail.search_threads`, `gmail.get_message`, `gmail.list_filters`, `gmail.send_message`, `gmail.trash_message`, `gmail.untrash_message`, `drive.list_recent_files`, `drive.search_files`, `calendar.list_calendars`, `tasks.list_task_lists`, `people.search_contacts`; plus local `gog version`/`gog schema`). |
| `schema checked` | Inspected the live tool's `--help` and `--schema` (`inputSchema` + `outputSchema`) and confirmed the **exact** parameter or `batchUpdate` request type (or verified the exact schema omission for `no equivalent`). |
| `tool listed` | Confirmed presence (or absence) of the named tool in live `tools/list` across all 11 Google MCP servers without inspecting every nested parameter or calling it live. |
| `inferred` | Candidate tool exists in `tools/list`, **but** the command relies on fields inside an untyped output schema (`docsmcp` `read_doc` and `slidesmcp` `read_presentation` / `read_slide_page` type `content` as an opaque `object` without `$defs`), so exact index/element parity is unverified until called live against Doc/Slide fixtures. |

---

## 2. Aggregate Summary Across All 634 Leaf Commands

- **`/mcp/v1self`:** **255 have a candidate tool** (**17** commands tested live; **166** schema-checked; **48** tool-listed; **24** inferred pending live `read_doc`/`read_presentation` fixture checks).
- **`needs Google's approval forms`:** **25 have a candidate tool**: 22 whose tool is listed only on `/mcp/v1`, plus `gmail trash`, `gmail settings filters create` and `drive delete`, whose tools `/mcp/v1self` lists but refuses (see the legend). **3** tested live: `send` and `gmail send` (self-addressed `send_message` on `/mcp/v1` ran with **no elicitation** [**verified**], whereas external recipients elicit approval [**documented** at <https://developers.google.com/workspace/guides/mcp-elicitation#when-approvals-are-requested>]), and `gmail trash` (elicited on `/mcp/v1`, refused on `/mcp/v1self` [**verified**]).
- **`/mcp/v1` (`people.googleapis.com`, no `/mcp/v1self`):** **8 have a candidate tool** (**1** tested live: `contacts search` -> `people.search_contacts`).
- **`no equivalent`:** **346** commands have no hosted Workspace MCP equivalent.
- **Evidence breakdown across all 634 rows:** `called live`: **23** | `schema checked`: **276** | `tool listed`: **311** | `inferred`: **24**.
- **Changed since 28 Nov:** 11 commands gained a candidate tool and 1 (`docs comments delete`) lost its tool. The new mappings are schema-checked, not called live.

| Command Group | Total Leaves | `/mcp/v1self` (Candidate) | `needs Google's approval forms` | `/mcp/v1` | `no equivalent` |
|---|---:|---:|---:|---:|---:|
| `admin` | 14 | 0 | 0 | 0 | 14 |
| `adsense` | 25 | 0 | 0 | 0 | 25 |
| `analytics` | 2 | 0 | 0 | 0 | 2 |
| `api` | 3 | 0 | 0 | 0 | 3 |
| `appscript` | 7 | 0 | 0 | 0 | 7 |
| `auth` | 25 | 0 | 0 | 0 | 25 |
| `backup` | 7 | 0 | 0 | 0 | 7 |
| `batch` | 6 | 0 | 0 | 0 | 6 |
| `calendar` | 30 | 12 | 1 | 1 | 16 |
| `chat` | 13 | 6 | 5 | 0 | 2 |
| `classroom` | 59 | 0 | 0 | 0 | 59 |
| `completion` | 1 | 0 | 0 | 0 | 1 |
| `config` | 9 | 0 | 0 | 0 | 9 |
| `contacts` | 17 | 0 | 0 | 3 | 14 |
| `docs` | 72 | 68 | 2 | 0 | 2 |
| `download` | 1 | 1 | 0 | 0 | 0 |
| `drive` | 47 | 18 | 7 | 0 | 22 |
| `forms` | 17 | 0 | 0 | 0 | 17 |
| `gmail` | 72 | 27 | 8 | 0 | 37 |
| `groups` | 2 | 0 | 0 | 0 | 2 |
| `keep` | 6 | 0 | 0 | 0 | 6 |
| `login` | 1 | 0 | 0 | 0 | 1 |
| `logout` | 1 | 0 | 0 | 0 | 1 |
| `ls` | 1 | 1 | 0 | 0 | 0 |
| `maps` | 6 | 0 | 0 | 0 | 6 |
| `mcp` | 1 | 0 | 0 | 0 | 1 |
| `me` | 1 | 0 | 0 | 1 | 0 |
| `meet` | 6 | 0 | 0 | 0 | 6 |
| `open` | 1 | 0 | 0 | 0 | 1 |
| `people` | 5 | 0 | 0 | 2 | 3 |
| `photos` | 13 | 0 | 0 | 0 | 13 |
| `schema` | 1 | 0 | 0 | 0 | 1 |
| `search` | 1 | 1 | 0 | 0 | 0 |
| `searchconsole` | 9 | 0 | 0 | 0 | 9 |
| `send` | 1 | 0 | 1 | 0 | 0 |
| `sheets` | 67 | 66 | 0 | 0 | 1 |
| `sites` | 4 | 0 | 0 | 0 | 4 |
| `slides` | 47 | 46 | 0 | 0 | 1 |
| `status` | 1 | 0 | 0 | 0 | 1 |
| `tasks` | 11 | 8 | 1 | 0 | 2 |
| `time` | 1 | 0 | 0 | 0 | 1 |
| `update` | 1 | 0 | 0 | 0 | 1 |
| `upload` | 1 | 1 | 0 | 0 | 0 |
| `version` | 1 | 0 | 0 | 0 | 1 |
| `whoami` | 1 | 0 | 0 | 1 | 0 |
| `youtube` | 14 | 0 | 0 | 0 | 14 |
| `zoom` | 2 | 0 | 0 | 0 | 2 |

---

## 3. Live Google Hosted MCP Server Tool Diff (`/mcp/v1` vs `/mcp/v1self`, Verified 2026-12-23)

| Server | `/mcp/v1` Count | `/mcp/v1self` Count | Tools Present **Only** on `/mcp/v1` (Always Approval-Gated) |
|---|---:|---:|---|
| `gmail` | 30 | 25 | `apply_sensitive_message_label`, `apply_sensitive_thread_label`, `forward`, `reply`, `send_message` |
| `drive` | 18 | 12 | `add_comment_reply`, `list_shared_drives`, `request_access`, `resolve_comment_thread`, `share_file`, `upload_file_revision` |
| `calendar` | 9 | 8 | `delete_event` |
| `docs` | 2 | 2 | *(none)* |
| `sheets` | 9 | 9 | *(none)* |
| `slides` | 4 | 4 | *(none)* |
| `chat` | 14 | 8 | `add_membership`, `add_reaction`, `create_conversation`, `remove_membership`, `send_message`, `update_membership` |
| `tasks` | 12 | 11 | `delete_task` |
| `people` | 3 | HTTP_404 | *(none)* |
| `classroom` | 0 | HTTP_404 | *(none)* |
| `workspacemcp` | 1 | 1 | *(none)* |

Since 28 Nov: Drive 15 to 18, Chat 9 to 14 and Tasks 9 to 12 on `/mcp/v1`; Tasks 8 to 11 on `/mcp/v1self`. No tool was removed, but `update_doc` lost its comment-delete requests.

---

## 4. Per-Command Mapping (All 634 `gog` Leaf Commands)

### `gog gmail` (72 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog gmail archive` | `/mcp/v1self` | gmailmcp: `unlabel_message` / `unlabel_thread` | `tool listed` | Removes `INBOX` label. |
| `gog gmail attachment` | `no equivalent` | — | `schema checked` | `get_message` schema returns `AttachmentMetadata` only, with no binary byte-download tool on `gmailmcp`. |
| `gog gmail autoreply` | `needs Google's approval forms` | gmailmcp: `search_threads` + `reply` (`/mcp/v1` only) | `tool listed` | Search is on `/mcp/v1self`, while sending replies requires `/mcp/v1`-only `reply`. |
| `gog gmail batch delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | Permanent message deletion; `gmailmcp` exposes only soft-delete `trash_message` / `trash_thread`. |
| `gog gmail batch modify` (aliases: `edit`, `set`, `update`) | `/mcp/v1self` | gmailmcp: `update_message_labels` | `tool listed` | No multi-message batch RPC; requires 1 MCP call per message. |
| `gog gmail drafts create` (aliases: `add`, `new`) | `/mcp/v1self` | gmailmcp: `create_draft` | `schema checked` | Schema checked: supports `to`, `cc`, `bcc`, `subject`, `body`, `htmlBody`, `attachments`, `replyToMessageId`. |
| `gog gmail drafts delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | `gmailmcp` lists `create_draft`, `get_draft`, `list_drafts`, `update_draft`, with no `delete_draft`. |
| `gog gmail drafts forward` (aliases: `fwd`) | `/mcp/v1self` | gmailmcp: `get_message` + `create_draft` | `schema checked` | Constructible from `get_message` + `create_draft` (no standalone forward-draft tool). |
| `gog gmail drafts get` (aliases: `info`, `show`) | `/mcp/v1self` | gmailmcp: `get_draft` | `tool listed` | Candidate 1:1 tool. |
| `gog gmail drafts list` (aliases: `ls`) | `/mcp/v1self` | gmailmcp: `list_drafts` | `tool listed` | Candidate 1:1 tool (documented cost: 10 daily requests/call). |
| `gog gmail drafts reply` | `/mcp/v1self` | gmailmcp: `create_draft` (`--replyToMessageId`) | `schema checked` | `replyToMessageId` verified in `create_draft` schema. |
| `gog gmail drafts reply-all` (aliases: `replyall`) | `/mcp/v1self` | gmailmcp: `get_message` + `create_draft` (`--replyToMessageId`) | `schema checked` | Populate recipients from `get_message` + `create_draft`. |
| `gog gmail drafts send` (aliases: `post`) | `needs Google's approval forms` | gmailmcp: `get_draft` + `send_message` (`/mcp/v1` only) | `tool listed` | No native `drafts.send`; sending requires `/mcp/v1` `send_message` and cannot delete the stored draft. |
| `gog gmail drafts update` (aliases: `edit`, `set`) | `/mcp/v1self` | gmailmcp: `update_draft` | `tool listed` | Candidate 1:1 tool (attachments replaced wholesale if omitted). |
| `gog gmail forward` (aliases: `fwd`) | `needs Google's approval forms` | gmailmcp: `forward` (`/mcp/v1` only) | `tool listed` | Omitted from `/mcp/v1self`; requires approval forms. |
| `gog gmail get` (aliases: `info`, `show`) | `/mcp/v1self` | gmailmcp: `get_message` | `called live` | Called live; returns `PLAIN_TEXT` or `FULL_CONTENT` JSON (no raw RFC822 MIME mode). |
| `gog gmail history` | `no equivalent` | — | `tool listed` | No `users.history.list` tool in `gmailmcp` `tools/list`. |
| `gog gmail import` | `no equivalent` | — | `tool listed` | No `users.messages.import` tool in `gmailmcp` `tools/list`. |
| `gog gmail labels create` (aliases: `add`, `new`) | `/mcp/v1self` | gmailmcp: `create_label` | `tool listed` | Candidate 1:1 tool. |
| `gog gmail labels delete` (aliases: `del`, `rm`) | `no equivalent` | — | `tool listed` | No `delete_label` tool in `gmailmcp` `tools/list`. |
| `gog gmail labels get` (aliases: `info`, `show`) | `/mcp/v1self` | gmailmcp: `list_labels` | `called live` | `list_labels` called live (per-label unread/message counts may be narrower than REST `labels.get`). |
| `gog gmail labels list` (aliases: `ls`) | `/mcp/v1self` | gmailmcp: `list_labels` | `called live` | Called live on both `/mcp/v1` (`gwscli`) and `/mcp/v1self`. |
| `gog gmail labels modify` (aliases: `edit`, `set`, `update`) | `/mcp/v1self` | gmailmcp: `label_thread` / `unlabel_thread` | `tool listed` | Sensitive label policies require `/mcp/v1` `apply_sensitive_thread_label`. |
| `gog gmail labels rename` (aliases: `mv`) | `/mcp/v1self` | gmailmcp: `update_label` | `tool listed` | Candidate mapping via `update_label`. |
| `gog gmail labels style` (aliases: `color`, `colour`) | `/mcp/v1self` | gmailmcp: `update_label` | `tool listed` | Candidate mapping via `update_label`. |
| `gog gmail mark-read` (aliases: `read-messages`) | `/mcp/v1self` | gmailmcp: `unlabel_message` | `tool listed` | Removes `UNREAD` label. |
| `gog gmail messages modify` (aliases: `edit`, `set`, `update`) | `/mcp/v1self` | gmailmcp: `update_message_labels` | `tool listed` | Sensitive labels require `/mcp/v1` `apply_sensitive_message_label`. |
| `gog gmail messages search` (aliases: `find`, `list`, `ls`, `query`) | `/mcp/v1self` | gmailmcp: `search_threads` (+ `get_thread`) | `called live` | `search_threads` called live; returns thread-grouped subsets (max 5 msgs/thread, 10 quota reqs/call), not flat message rows. |
| `gog gmail raw` | `no equivalent` | — | `schema checked` | Lossless raw Gmail REST `Users.Messages.Get` dump; `get_message` schema is normalized JSON only. |
| `gog gmail reply` | `needs Google's approval forms` | gmailmcp: `reply` (`/mcp/v1` only) | `tool listed` | Omitted from `/mcp/v1self`; requires approval forms. |
| `gog gmail reply-all` (aliases: `replyall`) | `needs Google's approval forms` | gmailmcp: `reply` (`--replyAll`, `/mcp/v1` only) | `tool listed` | Omitted from `/mcp/v1self`; requires approval forms. |
| `gog gmail search` (aliases: `find`, `list`, `ls`, `query`) | `/mcp/v1self` | gmailmcp: `search_threads` | `called live` | Called live (2-item & 0-item queries); documented cost is 10 daily requests/call. |
| `gog gmail send` | `needs Google's approval forms` | gmailmcp: `send_message` (`/mcp/v1` only) | `called live` | Omitted from `/mcp/v1self`; self-send `--to=<self>` ran unprompted live (`</dev/null`), while external recipients elicit approval. |
| `gog gmail settings autoforward get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | No auto-forwarding tool in `gmailmcp` `tools/list`. |
| `gog gmail settings autoforward update` (aliases: `edit`, `set`) | `no equivalent` | — | `tool listed` | No auto-forwarding tool in `gmailmcp` `tools/list`. |
| `gog gmail settings delegates add` (aliases: `create`, `new`) | `no equivalent` | — | `tool listed` | No delegates tool in `gmailmcp` `tools/list`. |
| `gog gmail settings delegates get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | No delegates tool in `gmailmcp` `tools/list`. |
| `gog gmail settings delegates list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | No delegates tool in `gmailmcp` `tools/list`. |
| `gog gmail settings delegates remove` (aliases: `del`, `delete`, `rm`) | `no equivalent` | — | `tool listed` | No delegates tool in `gmailmcp` `tools/list`. |
| `gog gmail settings filters create` (aliases: `add`, `new`) | `needs Google's approval forms` | gmailmcp: `create_filter` | `tool listed` | Listed on both `/mcp/v1` and `/mcp/v1self` (requires `gmail.settings.basic`), **but** `mcp-elicitation#admin-policies` documents that creating a Gmail filter requires confirmation once per call, so `/mcp/v1self` is expected to refuse it as it refuses `trash_message` (**documented**, not called). |
| `gog gmail settings filters delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | No `delete_filter` tool in `gmailmcp` `tools/list`. |
| `gog gmail settings filters export` | `/mcp/v1self` | gmailmcp: `list_filters` (+ local XML serializer) | `called live` | `list_filters` called live; XML rendering is local. |
| `gog gmail settings filters get` (aliases: `info`, `show`) | `/mcp/v1self` | gmailmcp: `list_filters` (+ client-side ID filter) | `called live` | `list_filters` called live. |
| `gog gmail settings filters list` (aliases: `ls`) | `/mcp/v1self` | gmailmcp: `list_filters` | `called live` | Called live (succeeded with `gmail.readonly`). |
| `gog gmail settings forwarding create` (aliases: `add`, `new`) | `no equivalent` | — | `tool listed` | No forwarding-address tool in `gmailmcp` `tools/list`. |
| `gog gmail settings forwarding delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | No forwarding-address tool in `gmailmcp` `tools/list`. |
| `gog gmail settings forwarding get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | No forwarding-address tool in `gmailmcp` `tools/list`. |
| `gog gmail settings forwarding list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | No forwarding-address tool in `gmailmcp` `tools/list`. |
| `gog gmail settings sendas create` (aliases: `add`, `new`) | `no equivalent` | — | `tool listed` | No send-as alias tool in `gmailmcp` `tools/list`. |
| `gog gmail settings sendas delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | No send-as alias tool in `gmailmcp` `tools/list`. |
| `gog gmail settings sendas get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | No send-as alias tool in `gmailmcp` `tools/list`. |
| `gog gmail settings sendas list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | No send-as alias tool in `gmailmcp` `tools/list`. |
| `gog gmail settings sendas update` (aliases: `edit`, `set`) | `no equivalent` | — | `tool listed` | No send-as alias tool in `gmailmcp` `tools/list`. |
| `gog gmail settings sendas verify` (aliases: `resend`) | `no equivalent` | — | `tool listed` | No send-as alias tool in `gmailmcp` `tools/list`. |
| `gog gmail settings vacation get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | No vacation responder tool in `gmailmcp` `tools/list`. |
| `gog gmail settings vacation update` (aliases: `edit`, `set`) | `no equivalent` | — | `tool listed` | No vacation responder tool in `gmailmcp` `tools/list`. |
| `gog gmail settings watch pull` | `no equivalent` | — | `tool listed` | No Pub/Sub `users.watch` tool in `gmailmcp` `tools/list`. |
| `gog gmail settings watch renew` (aliases: `update`) | `no equivalent` | — | `tool listed` | No `users.watch` tool in `gmailmcp` `tools/list`. |
| `gog gmail settings watch serve` | `no equivalent` | — | `tool listed` | Local HTTP push daemon + Gmail `users.watch` (used by OpenClaw `hooks.gmail`); no `gmailmcp` tool. |
| `gog gmail settings watch start` (aliases: `begin`) | `no equivalent` | — | `tool listed` | No `users.watch` tool in `gmailmcp` `tools/list`. |
| `gog gmail settings watch status` (aliases: `ls`) | `no equivalent` | — | `schema checked` | Local watch state inspection. |
| `gog gmail settings watch stop` (aliases: `delete`, `rm`) | `no equivalent` | — | `tool listed` | No `users.stop` tool in `gmailmcp` `tools/list`. |
| `gog gmail thread attachments` (aliases: `files`) | `/mcp/v1self` | gmailmcp: `get_thread` | `tool listed` | Lists attachment metadata only (`--download` byte fetch has no MCP tool). |
| `gog gmail thread get` (aliases: `info`, `show`) | `/mcp/v1self` | gmailmcp: `get_thread` | `tool listed` | Candidate 1:1 tool (`--download` attachment bytes unsupported). |
| `gog gmail thread modify` (aliases: `edit`, `set`, `update`) | `/mcp/v1self` | gmailmcp: `label_thread` / `unlabel_thread` | `tool listed` | Sensitive labels require `/mcp/v1` `apply_sensitive_thread_label`. |
| `gog gmail track key rotate` | `no equivalent` | — | `schema checked` | Cloudflare Worker tracking pixel subsystem (non-Google). |
| `gog gmail track opens` | `no equivalent` | — | `schema checked` | Cloudflare Worker tracking query (non-Google). |
| `gog gmail track setup` | `no equivalent` | — | `schema checked` | Cloudflare Worker deployment (non-Google). |
| `gog gmail track status` | `no equivalent` | — | `schema checked` | Local tracking config status. |
| `gog gmail trash` | `needs Google's approval forms` | gmailmcp: `trash_message` / `trash_thread` | `called live` | `trash_message` called live via `gwscli` (`/mcp/v1`): elicited `[ALLOW_ONCE, DENY_ONCE]` even on a self-sent message (**verified**). Listed on `/mcp/v1self` too, but a direct call there returned `isError`: "This action requires user confirmation, which this client does not support" (**verified** 2026-11-28; message not trashed). |
| `gog gmail unread` (aliases: `mark-unread`) | `/mcp/v1self` | gmailmcp: `label_message` | `tool listed` | Adds `UNREAD` label. |
| `gog gmail url` | `no equivalent` | — | `schema checked` | Offline local URL formatter. |

### `gog drive` (47 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog drive activity query` (aliases: `list`, `ls`) | `no equivalent` | — | `tool listed` | Drive Activity API v2 has no hosted Workspace MCP server. |
| `gog drive audit sharing` (aliases: `external`, `permissions`, `perms`, `public`) | `/mcp/v1self` | drivemcp: `search_files` + `get_file_permissions` | `tool listed` | Read-only composite audit (1 MCP call per file inspected). |
| `gog drive audit user` | `/mcp/v1self` | drivemcp: `search_files` + `get_file_permissions` | `tool listed` | Read-only composite audit. |
| `gog drive bulk remove-public` | `no equivalent` | — | `tool listed` | `drivemcp` has no permission-removal tool (2026-12-23). |
| `gog drive bulk update-role` | `no equivalent` | — | `tool listed` | `share_file` can raise a role one file at a time but can't lower one, so it doesn't cover this command (2026-12-23). |
| `gog drive changes list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | No `changes.*` tool in `drivemcp` `tools/list`. |
| `gog drive changes poll` | `no equivalent` | — | `tool listed` | No `changes.*` tool in `drivemcp` `tools/list`. |
| `gog drive changes serve` | `no equivalent` | — | `tool listed` | No `changes.watch` tool in `drivemcp` `tools/list`. |
| `gog drive changes start-token` (aliases: `token`) | `no equivalent` | — | `tool listed` | No `changes.getStartPageToken` tool in `drivemcp` `tools/list`. |
| `gog drive changes stop` | `no equivalent` | — | `tool listed` | No `channels.stop` tool in `drivemcp` `tools/list`. |
| `gog drive changes watch` | `no equivalent` | — | `tool listed` | No `changes.watch` tool in `drivemcp` `tools/list`. |
| `gog drive comments create` (aliases: `add`, `new`) | `no equivalent` | — | `schema checked` | `drivemcp` can reply to a thread but not start one (Docs/Sheets/Slides comments go through their own update tools) (2026-12-23). |
| `gog drive comments delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `schema checked` | No generic `drivemcp` comment delete tool. |
| `gog drive comments get` (aliases: `info`, `show`) | `no equivalent` | — | `schema checked` | `read_file_content --includeComments` returns `commentThreads` only on Docs/Sheets/Slides, returning `commentsNotSupported: true` on generic Drive files (PDFs, images, etc.). |
| `gog drive comments list` (aliases: `ls`) | `no equivalent` | — | `schema checked` | `read_file_content --includeComments` supports Docs, Slides, and Sheets only—not arbitrary Drive files. |
| `gog drive comments reopen` | `needs Google's approval forms` | drivemcp: `resolve_comment_thread` (`REOPEN`, `/mcp/v1` only) | `schema checked` | Added by Google 2026-12-04. No message field; gog's `--message` needs a separate `add_comment_reply` (2026-12-23). |
| `gog drive comments reply` (aliases: `respond`) | `needs Google's approval forms` | drivemcp: `add_comment_reply` (`/mcp/v1` only) | `schema checked` | Added by Google 2026-12-04. Same inputs: file, comment and plain-text reply (2026-12-23). |
| `gog drive comments resolve` | `needs Google's approval forms` | drivemcp: `resolve_comment_thread` (`RESOLVE`, `/mcp/v1` only) | `schema checked` | Added by Google 2026-12-04. No message field; gog's `--message` needs a separate `add_comment_reply` (2026-12-23). |
| `gog drive comments update` (aliases: `edit`, `set`) | `no equivalent` | — | `schema checked` | No generic `drivemcp` comment update tool. |
| `gog drive copy` | `/mcp/v1self` | drivemcp: `copy_file` | `tool listed` | Candidate 1:1 tool. |
| `gog drive delete` (aliases: `del`, `rm`) | `needs Google's approval forms` | drivemcp: `trash_file` | `tool listed` | Covers move-to-trash (`--permanent` hard delete has no MCP tool). Listed on `/mcp/v1self`, but the elicitation guide says moving items to the trash always requires per-call confirmation, so `/mcp/v1self` is expected to refuse it as Gmail's does (**documented**, not called). |
| `gog drive download` | `/mcp/v1self` | drivemcp: `download_file_content` | `schema checked` | Schema checked: supports blob base64 download and Workspace `--exportMimeType`. |
| `gog drive drives` | `needs Google's approval forms` | drivemcp: `list_shared_drives` (`/mcp/v1` only) | `tool listed` | Present on `/mcp/v1`, omitted from `/mcp/v1self`. |
| `gog drive du` | `/mcp/v1self` | drivemcp: `search_files` | `called live` | `search_files` called live; folder size sum computed client-side. |
| `gog drive get` | `/mcp/v1self` | drivemcp: `get_file_metadata` | `tool listed` | Candidate 1:1 tool. |
| `gog drive inventory` | `/mcp/v1self` | drivemcp: `search_files` | `called live` | `search_files` called live; client-side pagination. |
| `gog drive labels file apply` | `no equivalent` | — | `tool listed` | `update_file` has no label input (2026-12-23). |
| `gog drive labels file list` (aliases: `ls`) | `/mcp/v1self` | drivemcp: `get_file_metadata` (`labels` output) | `schema checked` | Google added label output 2026-12-17. No label paging. Applying and removing labels still has no tool (2026-12-23). |
| `gog drive labels file remove` (aliases: `rm`) | `no equivalent` | — | `tool listed` | `update_file` has no label input (2026-12-23). |
| `gog drive labels get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Drive Labels API has no hosted Workspace MCP tool. |
| `gog drive labels list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Drive Labels API has no hosted Workspace MCP tool. |
| `gog drive ls` | `/mcp/v1self` | drivemcp: `search_files` | `called live` | `search_files` called live with structured query. |
| `gog drive mkdir` | `/mcp/v1self` | drivemcp: `create_file` | `schema checked` | Schema checked: `create_file` documents `application/vnd.google-apps.folder`. |
| `gog drive move` | `/mcp/v1self` | drivemcp: `update_file` (`--parentId`) | `schema checked` | Schema checked: `update_file` documents `parentId` folder move. |
| `gog drive permissions` | `/mcp/v1self` | drivemcp: `get_file_permissions` | `tool listed` | Read-only permission listing on `/mcp/v1self`. |
| `gog drive raw` | `no equivalent` | — | `schema checked` | Lossless raw Drive REST `Files.Get` dump; MCP schema is normalized. |
| `gog drive rename` | `/mcp/v1self` | drivemcp: `update_file` (`--title`) | `schema checked` | Schema checked: `update_file` documents `title`. |
| `gog drive revisions get` | `/mcp/v1self` | drivemcp: `list_file_revisions` | `tool listed` | Filter `list_file_revisions` client-side by revision ID. |
| `gog drive revisions list` (aliases: `ls`) | `/mcp/v1self` | drivemcp: `list_file_revisions` | `tool listed` | Candidate 1:1 tool. |
| `gog drive search` | `/mcp/v1self` | drivemcp: `search_files` | `called live` | Called live (`--query=trashed = false`). |
| `gog drive share` | `needs Google's approval forms` | drivemcp: `share_file` (`/mcp/v1` only) | `schema checked` | Added by Google 2026-12-04. Covers a user, a group (by email) and `anyoneWithLink`; no domain-wide target (gog's `--to=domain`). It can raise an existing role but not lower it. Not marked destructive, even for public links (2026-12-23). |
| `gog drive shortcut create` (aliases: `add`, `new`) | `no equivalent` | — | `schema checked` | `create_file` schema omits `shortcutDetails.targetId`. |
| `gog drive sync push` | `needs Google's approval forms` | drivemcp: `search_files` + `create_file` + `upload_file_revision` (`/mcp/v1` only) | `tool listed` | Updating existing files requires `/mcp/v1`-only `upload_file_revision`. |
| `gog drive tree` | `/mcp/v1self` | drivemcp: `search_files` | `called live` | `search_files` called live; recursive walk client-side. |
| `gog drive unshare` | `no equivalent` | — | `tool listed` | `drivemcp` has no permission-removal tool; `share_file` only grants or raises (2026-12-23). |
| `gog drive upload` | `/mcp/v1self` | drivemcp: `create_file` | `schema checked` | Schema checked: `textContent` / `base64Content` on `create_file` (revision overwrite requires `/mcp/v1` `upload_file_revision`). |
| `gog drive url` | `no equivalent` | — | `schema checked` | Offline local URL formatter. |

### `gog calendar` (30 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog calendar acl` (aliases: `permissions`, `perms`) | `no equivalent` | — | `tool listed` | No `acl.list` tool in `calendarmcp` `tools/list`. |
| `gog calendar alias list` | `no equivalent` | — | `schema checked` | Local config alias helper (no Google API call). |
| `gog calendar alias set` | `no equivalent` | — | `schema checked` | Local config alias helper (no Google API call). |
| `gog calendar alias unset` | `no equivalent` | — | `schema checked` | Local config alias helper (no Google API call). |
| `gog calendar calendars` | `/mcp/v1self` | calendarmcp: `list_calendars` | `called live` | Called live on both `/mcp/v1` and `/mcp/v1self`. |
| `gog calendar changed` | `no equivalent` | — | `tool listed` | `list_events` omits incremental `updatedMin` / `showDeleted` sync. |
| `gog calendar colors` | `no equivalent` | — | `tool listed` | No `colors.get` tool in `calendarmcp` (IDs 1–11 are static). |
| `gog calendar conflicts` | `/mcp/v1self` | calendarmcp: `list_events` | `tool listed` | Client-side overlap check over `list_events`. |
| `gog calendar create` (aliases: `add`, `new`) | `/mcp/v1self` | calendarmcp: `create_event` | `schema checked` | Schema checked: supports `summary`, `startTime`, `endTime`, `attendees`, `recurrenceData`, `addGoogleMeetUrl`. |
| `gog calendar create-calendar` (aliases: `new-calendar`) | `no equivalent` | — | `tool listed` | No `calendars.insert` tool in `calendarmcp`. |
| `gog calendar delete` (aliases: `del`, `remove`, `rm`) | `needs Google's approval forms` | calendarmcp: `delete_event` (`/mcp/v1` only) | `tool listed` | Omitted from `/mcp/v1self`; requires approval forms. |
| `gog calendar delete-calendar` | `no equivalent` | — | `tool listed` | No `calendars.delete` tool in `calendarmcp`. |
| `gog calendar event` (aliases: `get`, `info`, `show`) | `/mcp/v1self` | calendarmcp: `get_event` | `tool listed` | Candidate 1:1 tool. |
| `gog calendar events` (aliases: `list`, `ls`) | `/mcp/v1self` | calendarmcp: `list_events` | `tool listed` | Candidate 1:1 tool. |
| `gog calendar focus-time` (aliases: `focus`) | `/mcp/v1self` | calendarmcp: `create_event` (`--eventType`) | `schema checked` | Schema checked: `create_event` exposes `eventType`. |
| `gog calendar freebusy` | `/mcp/v1self` | calendarmcp: `suggest_time` | `schema checked` | Schema checked: `suggest_time` finds free intervals for `attendeeEmails` (raw `freebusy.query` response not exposed). |
| `gog calendar move` (aliases: `transfer`) | `no equivalent` | — | `tool listed` | No cross-calendar `events.move` tool in `calendarmcp`. |
| `gog calendar out-of-office` (aliases: `ooo`) | `/mcp/v1self` | calendarmcp: `create_event` (`--eventType`) | `schema checked` | Schema checked: `create_event` exposes `eventType`. |
| `gog calendar propose-time` | `no equivalent` | — | `schema checked` | Offline local browser URL builder (no Google API call). |
| `gog calendar raw` | `no equivalent` | — | `schema checked` | Lossless raw Calendar REST `Events.Get` dump; MCP schema is normalized. |
| `gog calendar respond` (aliases: `reply`, `rsvp`) | `/mcp/v1self` | calendarmcp: `respond_to_event` | `tool listed` | Candidate 1:1 tool. |
| `gog calendar search` (aliases: `find`, `query`) | `/mcp/v1self` | calendarmcp: `search_events` | `tool listed` | Primary-calendar semantic search only. |
| `gog calendar subscribe` (aliases: `add-calendar`, `sub`) | `no equivalent` | — | `tool listed` | No `calendarList.insert` tool in `calendarmcp`. |
| `gog calendar team` | `no equivalent` | — | `tool listed` | Requires Cloud Identity Groups membership lookup, which has no MCP server. |
| `gog calendar time` | `no equivalent` | — | `tool listed` | No server-time MCP tool. |
| `gog calendar unsubscribe` (aliases: `unsub`) | `no equivalent` | — | `tool listed` | No `calendarList.delete` tool in `calendarmcp`. |
| `gog calendar update` (aliases: `edit`, `set`) | `/mcp/v1self` | calendarmcp: `update_event` | `tool listed` | Candidate 1:1 tool (replaces `attendees` and `overrideReminders` wholesale). |
| `gog calendar update-calendar` (aliases: `edit-calendar`, `set-calendar`) | `no equivalent` | — | `tool listed` | No `calendars.patch` tool in `calendarmcp`. |
| `gog calendar users` | `/mcp/v1` | people: `search_directory_people` (`/mcp/v1` only) | `tool listed` | Workspace accounts only; `people.googleapis.com` has no `/mcp/v1self`. |
| `gog calendar working-location` (aliases: `wl`) | `/mcp/v1self` | calendarmcp: `create_event` (`--workingLocationProperties`) | `schema checked` | Schema checked: `workingLocationProperties` on `create_event`. |

### `gog docs` (72 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog docs add-tab` | `/mcp/v1self` | docsmcp: `update_doc` (`addDocumentTab`) | `schema checked` | Exact request type `addDocumentTab` verified in `update_doc` schema. |
| `gog docs cat` (aliases: `read`, `text`) | `/mcp/v1self` | docsmcp: `read_doc` / drivemcp: `download_file_content` | `schema checked` | Plain text via `download_file_content` (`text/plain`) or `read_doc`. |
| `gog docs cell-style` | `/mcp/v1self` | docsmcp: `update_doc` (`updateTableCellStyle`, `updateTextStyle`) | `inferred` | Request types verified in `update_doc`, but resolving table cell start indices depends on `read_doc`'s untyped `content` object. |
| `gog docs cell-update` (aliases: `update-cell`) | `/mcp/v1self` | docsmcp: `update_doc` (`deleteContentRange`, `insertText`) | `inferred` | Request types verified in `update_doc`; cell index resolution depends on `read_doc`'s untyped `content` object. |
| `gog docs clear` | `/mcp/v1self` | docsmcp: `update_doc` (`deleteContentRange`) | `inferred` | Request type `deleteContentRange` verified; requires end-index from `read_doc`'s untyped `content` object. |
| `gog docs comments add` (aliases: `create`, `new`) | `/mcp/v1self` | docsmcp: `update_doc` (`insertComment`) | `schema checked` | Exact request type `insertComment` verified in `update_doc` schema. |
| `gog docs comments delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `schema checked` | **Lost between 17 and 23 Dec:** Google removed `deleteComment` and `deleteCommentReply` from `update_doc`, and `drivemcp` has no comment delete tool (2026-12-23). |
| `gog docs comments get` (aliases: `info`, `show`) | `/mcp/v1self` | drivemcp: `read_file_content` (`--includeComments`) | `schema checked` | Schema checked: `read_file_content` returns `commentThreads[]` (`commentId`, `status`, `headPost`, `replies`) for Google Docs. |
| `gog docs comments list` (aliases: `ls`) | `/mcp/v1self` | drivemcp: `read_file_content` (`--includeComments`) | `schema checked` | Schema checked: `read_file_content` returns `commentThreads[]` for Google Docs. |
| `gog docs comments locate` | `/mcp/v1self` | drivemcp: `read_file_content` (`--includeComments`) + docsmcp: `read_doc` (`--commentsIncluded`) | `inferred` | `CommentThread` omits UTF-16 index ranges (inlining tags in text instead), and `read_doc`'s `content` schema is untyped. |
| `gog docs comments poll` | `/mcp/v1self` | drivemcp: `read_file_content` (`--includeComments`) | `schema checked` | Client-side state diff over `commentThreads[]` (`commentId`, `modifiedTime`). |
| `gog docs comments reopen` | `needs Google's approval forms` | drivemcp: `resolve_comment_thread` (`REOPEN`, `/mcp/v1` only) | `schema checked` | Through Drive, not Docs: `update_doc` still has no resolve or reopen action. No message field (2026-12-23). |
| `gog docs comments reply` (aliases: `respond`) | `/mcp/v1self` | docsmcp: `update_doc` (`addCommentReply`) | `schema checked` | Exact request type `addCommentReply` verified in `update_doc` schema. |
| `gog docs comments resolve` | `needs Google's approval forms` | drivemcp: `resolve_comment_thread` (`RESOLVE`, `/mcp/v1` only) | `schema checked` | Through Drive, not Docs: `update_doc` still has no resolve or reopen action. No message field (2026-12-23). |
| `gog docs copy` (aliases: `cp`, `duplicate`) | `/mcp/v1self` | drivemcp: `copy_file` | `tool listed` | Copies Doc via Drive MCP. |
| `gog docs create` (aliases: `add`, `new`) | `/mcp/v1self` | drivemcp: `create_file` | `schema checked` | Schema checked: `create_file` documents `application/vnd.google-apps.document`. |
| `gog docs delete` | `/mcp/v1self` | docsmcp: `update_doc` (`deleteContentRange`) | `schema checked` | Exact request type `deleteContentRange` verified in `update_doc` schema. |
| `gog docs delete-tab` | `/mcp/v1self` | docsmcp: `update_doc` (`deleteTab`) | `schema checked` | Exact request type `deleteTab` verified in `update_doc` schema. |
| `gog docs edit` | `/mcp/v1self` | docsmcp: `update_doc` (`replaceAllText`) | `schema checked` | Exact request type `replaceAllText` verified in `update_doc` schema. |
| `gog docs export` (aliases: `dl`, `download`) | `/mcp/v1self` | drivemcp: `download_file_content` (`--exportMimeType`) | `schema checked` | Schema checked on `download_file_content`. |
| `gog docs find-range` | `/mcp/v1self` | docsmcp: `read_doc` | `inferred` | `read_doc`'s `--schema` types `content` as an opaque `object` ('verbalized text content'); UTF-16 offset presence is unverified. |
| `gog docs find-replace` | `/mcp/v1self` | docsmcp: `update_doc` (`replaceAllText`) | `schema checked` | Exact request type `replaceAllText` verified (note: `--first` single-match mode requires index lookup from `read_doc`, which is inferred). |
| `gog docs footer create` (aliases: `add`, `new`) | `/mcp/v1self` | docsmcp: `update_doc` (`createFooter`, `insertText`) | `schema checked` | Exact request types `createFooter` + `insertText` verified in `update_doc` schema. |
| `gog docs footer delete` (aliases: `del`, `remove`, `rm`) | `/mcp/v1self` | docsmcp: `update_doc` (`deleteFooter`) | `schema checked` | Exact request type `deleteFooter` verified in `update_doc` schema. |
| `gog docs footer list` (aliases: `ls`) | `/mcp/v1self` | docsmcp: `read_doc` | `inferred` | Depends on whether `read_doc`'s untyped `content` object exposes full `footers` segment map. |
| `gog docs format` | `/mcp/v1self` | docsmcp: `update_doc` (`updateTextStyle`, `updateParagraphStyle`) | `schema checked` | Exact request types `updateTextStyle` & `updateParagraphStyle` verified in `update_doc` schema. |
| `gog docs header create` (aliases: `add`, `new`) | `/mcp/v1self` | docsmcp: `update_doc` (`createHeader`, `insertText`) | `schema checked` | Exact request types `createHeader` + `insertText` verified in `update_doc` schema. |
| `gog docs header delete` (aliases: `del`, `remove`, `rm`) | `/mcp/v1self` | docsmcp: `update_doc` (`deleteHeader`) | `schema checked` | Exact request type `deleteHeader` verified in `update_doc` schema. |
| `gog docs header list` (aliases: `ls`) | `/mcp/v1self` | docsmcp: `read_doc` | `inferred` | Depends on whether `read_doc`'s untyped `content` object exposes full `headers` segment map. |
| `gog docs headings list` (aliases: `ls`) | `/mcp/v1self` | docsmcp: `read_doc` | `inferred` | Depends on structural heading fields inside `read_doc`'s untyped `content` object. |
| `gog docs images list` (aliases: `ls`) | `/mcp/v1self` | docsmcp: `read_doc` | `inferred` | Depends on `inlineObjects`/`positionedObjects` inside `read_doc`'s untyped `content` object. |
| `gog docs info` (aliases: `get`, `show`) | `/mcp/v1self` | drivemcp: `get_file_metadata` / docsmcp: `read_doc` | `tool listed` | File/doc metadata. |
| `gog docs insert` | `/mcp/v1self` | docsmcp: `update_doc` (`insertText`) | `schema checked` | Exact request type `insertText` verified in `update_doc` schema. |
| `gog docs insert-date-chip` | `/mcp/v1self` | docsmcp: `update_doc` (`insertDate`) | `schema checked` | Exact request type `insertDate` verified in `update_doc` schema. |
| `gog docs insert-file-chip` (aliases: `insert-rich-link`) | `/mcp/v1self` | docsmcp: `update_doc` (`insertRichLink`) | `schema checked` | Exact request type `insertRichLink` verified in `update_doc` schema. |
| `gog docs insert-footnote` | `/mcp/v1self` | docsmcp: `update_doc` (`createFootnote`, `insertText`) | `schema checked` | Exact request types `createFootnote` + `insertText` verified in `update_doc` schema. |
| `gog docs insert-horizontal-rule` (aliases: `hr`, `insert-hr`) | `/mcp/v1self` | docsmcp: `update_doc` (`insertText`, `updateParagraphStyle`) | `schema checked` | Paragraph bottom-border horizontal rule via `updateParagraphStyle`. |
| `gog docs insert-image` | `/mcp/v1self` | docsmcp: `update_doc` (`insertInlineImage`) | `schema checked` | Exact request type `insertInlineImage` verified for public URLs (local file upload lacks `drive share` on MCP). |
| `gog docs insert-page-break` (aliases: `page-break`, `pb`) | `/mcp/v1self` | docsmcp: `update_doc` (`insertPageBreak`) | `schema checked` | Exact request type `insertPageBreak` verified in `update_doc` schema. |
| `gog docs insert-person` | `/mcp/v1self` | docsmcp: `update_doc` (`insertPerson`) | `schema checked` | Exact request type `insertPerson` verified in `update_doc` schema. |
| `gog docs insert-section-break` | `/mcp/v1self` | docsmcp: `update_doc` (`insertSectionBreak`) | `schema checked` | Exact request type `insertSectionBreak` verified in `update_doc` schema. |
| `gog docs insert-table` | `/mcp/v1self` | docsmcp: `update_doc` (`insertTable`, `insertText`) | `schema checked` | Exact request type `insertTable` verified (`--values-json` cell population needs cell indices from `read_doc`). |
| `gog docs list-tabs` | `/mcp/v1self` | docsmcp: `read_doc` | `inferred` | Depends on `tabs` structure inside `read_doc`'s untyped `content` object. |
| `gog docs named-range create` (aliases: `add`, `new`) | `/mcp/v1self` | docsmcp: `update_doc` (`createNamedRange`) | `schema checked` | Exact request type `createNamedRange` verified in `update_doc` schema. |
| `gog docs named-range delete` (aliases: `del`, `remove`, `rm`) | `/mcp/v1self` | docsmcp: `update_doc` (`deleteNamedRange`) | `schema checked` | Exact request type `deleteNamedRange` verified in `update_doc` schema. |
| `gog docs named-range list` | `/mcp/v1self` | docsmcp: `read_doc` | `inferred` | Depends on `namedRanges` inside `read_doc`'s untyped `content` object. |
| `gog docs named-range replace` (aliases: `set`, `update`) | `/mcp/v1self` | docsmcp: `update_doc` (`replaceNamedRangeContent`) | `schema checked` | Exact request type `replaceNamedRangeContent` verified in `update_doc` schema. |
| `gog docs page-layout` (aliases: `page-setup`, `set-page-layout`) | `/mcp/v1self` | docsmcp: `update_doc` (`updateDocumentStyle`) | `schema checked` | Exact request type `updateDocumentStyle` verified in `update_doc` schema. |
| `gog docs paragraphs list` (aliases: `ls`) | `/mcp/v1self` | docsmcp: `read_doc` | `inferred` | Depends on paragraph array inside `read_doc`'s untyped `content` object. |
| `gog docs raw` | `no equivalent` | — | `schema checked` | Lossless raw Docs REST `Documents.Get` dump; `read_doc` schema describes `content` as verbalized object. |
| `gog docs rename-tab` | `/mcp/v1self` | docsmcp: `update_doc` (`updateDocumentTabProperties`) | `schema checked` | Exact request type `updateDocumentTabProperties` verified in `update_doc` schema. |
| `gog docs replace-image` | `/mcp/v1self` | docsmcp: `update_doc` (`replaceImage`) | `schema checked` | Exact request type `replaceImage` verified (public URLs; local upload lacks `drive share`). |
| `gog docs section-columns` | `/mcp/v1self` | docsmcp: `update_doc` (`updateSectionStyle`) | `schema checked` | Exact request type `updateSectionStyle` verified in `update_doc` schema. |
| `gog docs sed` | `/mcp/v1self` | docsmcp: `update_doc` (`replaceAllText` with `searchByRegex`) | `schema checked` | `searchByRegex` verified in `update_doc` `replaceAllText` schema. |
| `gog docs structure` (aliases: `struct`) | `/mcp/v1self` | docsmcp: `read_doc` | `inferred` | Depends on structural body elements inside `read_doc`'s untyped `content` object. |
| `gog docs suggestions list` (aliases: `ls`) | `/mcp/v1self` | docsmcp: `read_doc` | `inferred` | `update_doc` has `acceptSuggestion`/`rejectSuggestion`, while `read_doc`'s `content` object schema is untyped. |
| `gog docs table-column delete` (aliases: `del`, `remove`, `rm`) | `/mcp/v1self` | docsmcp: `update_doc` (`deleteTableColumn`) | `schema checked` | Exact request type `deleteTableColumn` verified in `update_doc` schema. |
| `gog docs table-column insert` (aliases: `add`, `append`) | `/mcp/v1self` | docsmcp: `update_doc` (`insertTableColumn`) | `schema checked` | Exact request type `insertTableColumn` verified in `update_doc` schema. |
| `gog docs table-column-width` (aliases: `column-width`, `table-width`) | `/mcp/v1self` | docsmcp: `update_doc` (`updateTableColumnProperties`) | `schema checked` | Exact request type `updateTableColumnProperties` verified in `update_doc` schema. |
| `gog docs table-merge` | `/mcp/v1self` | docsmcp: `update_doc` (`mergeTableCells`) | `schema checked` | Exact request type `mergeTableCells` verified in `update_doc` schema. |
| `gog docs table-row delete` (aliases: `del`, `remove`, `rm`) | `/mcp/v1self` | docsmcp: `update_doc` (`deleteTableRow`) | `schema checked` | Exact request type `deleteTableRow` verified in `update_doc` schema. |
| `gog docs table-row insert` (aliases: `add`, `append`) | `/mcp/v1self` | docsmcp: `update_doc` (`insertTableRow`) | `schema checked` | Exact request type `insertTableRow` verified in `update_doc` schema. |
| `gog docs table-row pin-header` | `/mcp/v1self` | docsmcp: `update_doc` (`pinTableHeaderRows`) | `schema checked` | Exact request type `pinTableHeaderRows` verified in `update_doc` schema. |
| `gog docs table-row style` | `/mcp/v1self` | docsmcp: `update_doc` (`updateTableRowStyle`) | `schema checked` | Exact request type `updateTableRowStyle` verified in `update_doc` schema. |
| `gog docs table-unmerge` (aliases: `table-split`) | `/mcp/v1self` | docsmcp: `update_doc` (`unmergeTableCells`) | `schema checked` | Exact request type `unmergeTableCells` verified in `update_doc` schema. |
| `gog docs tables list` (aliases: `ls`) | `/mcp/v1self` | docsmcp: `read_doc` | `inferred` | Depends on table elements inside `read_doc`'s untyped `content` object. |
| `gog docs tabs add` (aliases: `create`, `new`) | `/mcp/v1self` | docsmcp: `update_doc` (`addDocumentTab`) | `schema checked` | Exact request type `addDocumentTab` verified in `update_doc` schema. |
| `gog docs tabs delete` (aliases: `del`, `remove`, `rm`) | `/mcp/v1self` | docsmcp: `update_doc` (`deleteTab`) | `schema checked` | Exact request type `deleteTab` verified in `update_doc` schema. |
| `gog docs tabs list` (aliases: `ls`) | `/mcp/v1self` | docsmcp: `read_doc` | `inferred` | Depends on `tabs` inside `read_doc`'s untyped `content` object. |
| `gog docs tabs rename` (aliases: `move`) | `/mcp/v1self` | docsmcp: `update_doc` (`updateDocumentTabProperties`) | `schema checked` | Exact request type `updateDocumentTabProperties` verified in `update_doc` schema. |
| `gog docs update` | `/mcp/v1self` | docsmcp: `update_doc` (`deleteContentRange`, `insertText`) | `schema checked` | Exact request types `deleteContentRange` + `insertText` verified in `update_doc` schema. |
| `gog docs write` | `/mcp/v1self` | docsmcp: `update_doc` (`deleteContentRange`, `insertText`) | `inferred` | Request types verified; replacing whole document body requires reading current end index from `read_doc`. |

### `gog sheets` (67 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog sheets add-tab` (aliases: `add-sheet`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`addSheet`) | `schema checked` | Exact request type `addSheet` verified in `update_spreadsheet` schema. |
| `gog sheets append` (aliases: `add`) | `/mcp/v1self` | sheetsmcp: `append_values` | `tool listed` | Candidate 1:1 tool. |
| `gog sheets banding clear` (aliases: `delete`, `remove`, `rm`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`deleteBanding`) | `schema checked` | Exact request type `deleteBanding` verified in `update_spreadsheet` schema. |
| `gog sheets banding list` | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | `get_spreadsheet` schema documents full Sheets v4 `Spreadsheet` JSON (`sheets[].bandedRanges`). |
| `gog sheets banding set` (aliases: `add`, `create`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`addBanding` / `updateBanding`) | `schema checked` | Exact request types `addBanding` & `updateBanding` verified in `update_spreadsheet` schema. |
| `gog sheets batch-request` | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (all 74 `spreadsheets.batchUpdate` types) | `schema checked` | Direct 1:1 JSON passthrough to `update_spreadsheet`. |
| `gog sheets batch-update` (aliases: `batch`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`updateCells`) / `update_values` | `schema checked` | Exact request type `updateCells` verified in `update_spreadsheet` schema. |
| `gog sheets chart create` (aliases: `add`, `new`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`addChart`) | `schema checked` | Exact request type `addChart` verified in `update_spreadsheet` schema. |
| `gog sheets chart delete` (aliases: `del`, `remove`, `rm`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`deleteEmbeddedObject`) | `schema checked` | Exact request type `deleteEmbeddedObject` verified in `update_spreadsheet` schema. |
| `gog sheets chart get` (aliases: `info`, `show`) | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read from `Spreadsheet.sheets[].charts` in `get_spreadsheet`. |
| `gog sheets chart list` | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read from `Spreadsheet.sheets[].charts` in `get_spreadsheet`. |
| `gog sheets chart update` (aliases: `edit`, `set`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`updateChartSpec`, `updateEmbeddedObjectPosition`) | `schema checked` | Exact request types `updateChartSpec` & `updateEmbeddedObjectPosition` verified. |
| `gog sheets clear` | `/mcp/v1self` | sheetsmcp: `batch_clear_values` | `tool listed` | Candidate 1:1 tool. |
| `gog sheets conditional-format add` (aliases: `create`, `new`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`addConditionalFormatRule`) | `schema checked` | Exact request type `addConditionalFormatRule` verified in `update_spreadsheet` schema. |
| `gog sheets conditional-format clear` (aliases: `delete`, `remove`, `rm`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`deleteConditionalFormatRule`) | `schema checked` | Exact request type `deleteConditionalFormatRule` verified in `update_spreadsheet` schema. |
| `gog sheets conditional-format list` | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read from `Spreadsheet.sheets[].conditionalFormats` in `get_spreadsheet`. |
| `gog sheets copy` (aliases: `cp`, `duplicate`) | `/mcp/v1self` | drivemcp: `copy_file` | `tool listed` | Copies spreadsheet via Drive MCP. |
| `gog sheets copy-paste` (aliases: `copy-range`, `fill`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`copyPaste`) | `schema checked` | Exact request type `copyPaste` verified in `update_spreadsheet` schema. |
| `gog sheets create` (aliases: `new`) | `/mcp/v1self` | drivemcp: `create_file` | `schema checked` | Schema checked: `create_file` documents `application/vnd.google-apps.spreadsheet`. |
| `gog sheets datasource add` | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`addDataSource`) | `schema checked` | Exact request type `addDataSource` verified in `update_spreadsheet` schema. |
| `gog sheets datasource delete` (aliases: `remove`, `rm`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`deleteDataSource`) | `schema checked` | Exact request type `deleteDataSource` verified in `update_spreadsheet` schema. |
| `gog sheets datasource describe` (aliases: `get`, `info`, `show`) | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read from `Spreadsheet.dataSources` in `get_spreadsheet`. |
| `gog sheets datasource list` | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read from `Spreadsheet.dataSources` in `get_spreadsheet`. |
| `gog sheets datasource refresh` | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`refreshDataSource`) | `schema checked` | Exact request type `refreshDataSource` verified in `update_spreadsheet` schema. |
| `gog sheets datasource table describe` (aliases: `get`, `info`, `show`) | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read from `Spreadsheet` grid/dataSourceTable metadata in `get_spreadsheet`. |
| `gog sheets datasource table list` | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read from `Spreadsheet` dataSourceTables in `get_spreadsheet`. |
| `gog sheets datasource table read` (aliases: `values`) | `/mcp/v1self` | sheetsmcp: `get_values` | `tool listed` | Reads cell range of the data-source table. |
| `gog sheets datasource update` | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`updateDataSource`) | `schema checked` | Exact request type `updateDataSource` verified in `update_spreadsheet` schema. |
| `gog sheets delete-dimension` (aliases: `delete-dim`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`deleteDimension`) | `schema checked` | Exact request type `deleteDimension` verified in `update_spreadsheet` schema. |
| `gog sheets delete-tab` (aliases: `delete-sheet`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`deleteSheet`) | `schema checked` | Exact request type `deleteSheet` verified in `update_spreadsheet` schema. |
| `gog sheets duplicate-tab` | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`duplicateSheet`) | `schema checked` | Exact request type `duplicateSheet` verified in `update_spreadsheet` schema. |
| `gog sheets export` (aliases: `dl`, `download`) | `/mcp/v1self` | drivemcp: `download_file_content` (`--exportMimeType`) | `schema checked` | Schema checked on `download_file_content`. |
| `gog sheets filter set` (aliases: `add`, `create`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`setBasicFilter` / `clearBasicFilter`) | `schema checked` | Exact request types `setBasicFilter` & `clearBasicFilter` verified in `update_spreadsheet` schema. |
| `gog sheets find-replace` | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`findReplace`) | `schema checked` | Exact request type `findReplace` verified in `update_spreadsheet` schema. |
| `gog sheets format` | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`repeatCell`, `updateBorders`) | `schema checked` | Exact request types `repeatCell` & `updateBorders` verified in `update_spreadsheet` schema. |
| `gog sheets freeze` | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`updateSheetProperties`) | `schema checked` | Exact request type `updateSheetProperties` (`gridProperties.frozenRowCount`/`frozenColumnCount`) verified. |
| `gog sheets get` (aliases: `read`, `show`) | `/mcp/v1self` | sheetsmcp: `get_values` | `tool listed` | Candidate 1:1 tool. |
| `gog sheets insert` | `/mcp/v1self` | sheetsmcp: `insert_dimension` | `tool listed` | Candidate 1:1 tool (also `insertDimension` in `update_spreadsheet`). |
| `gog sheets links get` (aliases: `list`, `show`) | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read cell hyperlink runs from `Spreadsheet` resource in `get_spreadsheet`. |
| `gog sheets links set` (aliases: `write`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`updateCells` / `repeatCell`) | `schema checked` | Exact request types `updateCells` & `repeatCell` verified in `update_spreadsheet` schema. |
| `gog sheets merge` | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`mergeCells`) | `schema checked` | Exact request type `mergeCells` verified in `update_spreadsheet` schema. |
| `gog sheets metadata` (aliases: `info`) | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | `get_spreadsheet` schema documents Sheets v4 `Spreadsheet` resource. |
| `gog sheets named-ranges add` (aliases: `create`, `new`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`addNamedRange`) | `schema checked` | Exact request type `addNamedRange` verified in `update_spreadsheet` schema. |
| `gog sheets named-ranges delete` (aliases: `del`, `remove`, `rm`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`deleteNamedRange`) | `schema checked` | Exact request type `deleteNamedRange` verified in `update_spreadsheet` schema. |
| `gog sheets named-ranges get` (aliases: `info`, `show`) | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read from `Spreadsheet.namedRanges` in `get_spreadsheet`. |
| `gog sheets named-ranges list` | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read from `Spreadsheet.namedRanges` in `get_spreadsheet`. |
| `gog sheets named-ranges update` (aliases: `edit`, `set`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`updateNamedRange`) | `schema checked` | Exact request type `updateNamedRange` verified in `update_spreadsheet` schema. |
| `gog sheets notes` | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read cell `note` fields from `Spreadsheet` resource in `get_spreadsheet`. |
| `gog sheets number-format` | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`repeatCell`) | `schema checked` | Exact request type `repeatCell` verified in `update_spreadsheet` schema. |
| `gog sheets raw` | `no equivalent` | — | `schema checked` | Lossless raw Sheets REST dump (note: `get_spreadsheet` wraps it inside `{'content': ...}`). |
| `gog sheets read-format` (aliases: `format-read`, `get-format`) | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read `userEnteredFormat`/`effectiveFormat` from `get_spreadsheet`. |
| `gog sheets rename-tab` (aliases: `rename-sheet`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`updateSheetProperties`) | `schema checked` | Exact request type `updateSheetProperties` (`title`) verified. |
| `gog sheets reorder-tab` (aliases: `move-sheet`, `move-tab`, `reorder-sheet`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`updateSheetProperties`) | `schema checked` | Exact request type `updateSheetProperties` (`index`) verified. |
| `gog sheets resize-columns` | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`updateDimensionProperties` / `autoResizeDimensions`) | `schema checked` | Exact request types `updateDimensionProperties` & `autoResizeDimensions` verified. |
| `gog sheets resize-rows` | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`updateDimensionProperties` / `autoResizeDimensions`) | `schema checked` | Exact request types `updateDimensionProperties` & `autoResizeDimensions` verified. |
| `gog sheets table append` (aliases: `add-row`, `add-rows`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`appendCells`) | `schema checked` | Exact request type `appendCells` verified in `update_spreadsheet` schema. |
| `gog sheets table clear` (aliases: `clear-rows`) | `/mcp/v1self` | sheetsmcp: `batch_clear_values` | `tool listed` | Clears table data range via `batch_clear_values`. |
| `gog sheets table create` (aliases: `add`, `new`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`addTable`) | `schema checked` | Exact request type `addTable` verified in `update_spreadsheet` schema. |
| `gog sheets table delete` (aliases: `del`, `remove`, `rm`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`deleteTable`) | `schema checked` | Exact request type `deleteTable` verified in `update_spreadsheet` schema. |
| `gog sheets table get` (aliases: `info`, `show`) | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read from `Spreadsheet.sheets[].tables` in `get_spreadsheet`. |
| `gog sheets table list` | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read from `Spreadsheet.sheets[].tables` in `get_spreadsheet`. |
| `gog sheets unmerge` | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`unmergeCells`) | `schema checked` | Exact request type `unmergeCells` verified in `update_spreadsheet` schema. |
| `gog sheets update` (aliases: `edit`, `set`) | `/mcp/v1self` | sheetsmcp: `update_values` / `update_formulas` | `tool listed` | Candidate 1:1 tools. |
| `gog sheets update-note` (aliases: `set-note`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`repeatCell` / `updateCells`) | `schema checked` | Exact request types `repeatCell` & `updateCells` verified in `update_spreadsheet` schema. |
| `gog sheets validation clear` (aliases: `delete`, `remove`, `rm`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`setDataValidation`) | `schema checked` | Exact request type `setDataValidation` (with omitted rule) verified in `update_spreadsheet` schema. |
| `gog sheets validation get` (aliases: `list`, `show`) | `/mcp/v1self` | sheetsmcp: `get_spreadsheet` | `schema checked` | Read cell `dataValidation` from `get_spreadsheet`. |
| `gog sheets validation set` (aliases: `add`, `create`) | `/mcp/v1self` | sheetsmcp: `update_spreadsheet` (`setDataValidation`) | `schema checked` | Exact request type `setDataValidation` verified in `update_spreadsheet` schema. |

### `gog slides` (47 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog slides add-slide` | `/mcp/v1self` | slidesmcp: `update_presentation` (`createSlide`, `createImage`, `insertText`) | `inferred` | Request types verified in `update_presentation`; populating speaker notes requires reading speakerNotesObjectId from `read_presentation`'s untyped `content` object (and local images lack `drive share`). |
| `gog slides bullets` | `/mcp/v1self` | slidesmcp: `update_presentation` (`createParagraphBullets` / `deleteParagraphBullets`) | `schema checked` | Exact request types `createParagraphBullets` & `deleteParagraphBullets` verified. |
| `gog slides copy` (aliases: `cp`, `duplicate`) | `/mcp/v1self` | drivemcp: `copy_file` | `tool listed` | Copies presentation via Drive MCP. |
| `gog slides create` (aliases: `add`, `new`) | `/mcp/v1self` | drivemcp: `create_file` | `schema checked` | Schema checked: `create_file` documents `application/vnd.google-apps.presentation`. |
| `gog slides create-from-markdown` | `/mcp/v1self` | drivemcp: `create_file` + slidesmcp: `update_presentation` (`createSlide`, `insertText`, `updateTextStyle`) | `schema checked` | Exact request types `createSlide`, `insertText`, `updateTextStyle` verified with caller-supplied `placeholderIdMappings`. |
| `gog slides create-from-template` | `/mcp/v1self` | drivemcp: `copy_file` + slidesmcp: `update_presentation` (`replaceAllText`) | `schema checked` | Exact request type `replaceAllText` verified in `update_presentation` schema. |
| `gog slides delete-slide` | `/mcp/v1self` | slidesmcp: `update_presentation` (`deleteObject`) | `schema checked` | Exact request type `deleteObject` verified in `update_presentation` schema. |
| `gog slides duplicate-slide` | `/mcp/v1self` | slidesmcp: `update_presentation` (`duplicateObject`) | `schema checked` | Exact request type `duplicateObject` verified in `update_presentation` schema. |
| `gog slides element alt-text` | `/mcp/v1self` | slidesmcp: `update_presentation` (`updatePageElementAltText`) | `schema checked` | Exact request type `updatePageElementAltText` verified in `update_presentation` schema. |
| `gog slides element create-line` | `/mcp/v1self` | slidesmcp: `update_presentation` (`createLine`) | `schema checked` | Exact request type `createLine` verified in `update_presentation` schema. |
| `gog slides element create-shape` | `/mcp/v1self` | slidesmcp: `update_presentation` (`createShape`) | `schema checked` | Exact request type `createShape` verified in `update_presentation` schema. |
| `gog slides element delete` (aliases: `rm`) | `/mcp/v1self` | slidesmcp: `update_presentation` (`deleteObject`) | `schema checked` | Exact request type `deleteObject` verified in `update_presentation` schema. |
| `gog slides element group` | `/mcp/v1self` | slidesmcp: `update_presentation` (`groupObjects`) | `schema checked` | Exact request type `groupObjects` verified in `update_presentation` schema. |
| `gog slides element style` | `/mcp/v1self` | slidesmcp: `update_presentation` (`updateShapeProperties` / `updateLineProperties`) | `schema checked` | Exact request types `updateShapeProperties` & `updateLineProperties` verified. |
| `gog slides element transform` (aliases: `move`, `resize`, `rotate`) | `/mcp/v1self` | slidesmcp: `update_presentation` (`updatePageElementTransform`) | `schema checked` | Exact request type `updatePageElementTransform` verified in `update_presentation` schema. |
| `gog slides element ungroup` | `/mcp/v1self` | slidesmcp: `update_presentation` (`ungroupObjects`) | `schema checked` | Exact request type `ungroupObjects` verified in `update_presentation` schema. |
| `gog slides element z-order` | `/mcp/v1self` | slidesmcp: `update_presentation` (`updatePageElementsZOrder`) | `schema checked` | Exact request type `updatePageElementsZOrder` verified in `update_presentation` schema. |
| `gog slides export` (aliases: `dl`, `download`) | `/mcp/v1self` | drivemcp: `download_file_content` (`--exportMimeType`) | `schema checked` | Schema checked on `download_file_content`. |
| `gog slides info` (aliases: `get`, `show`) | `/mcp/v1self` | slidesmcp: `read_presentation` / drivemcp: `get_file_metadata` | `inferred` | `read_presentation`'s `--schema` types `content` as an opaque `object`. |
| `gog slides insert-image` | `/mcp/v1self` | slidesmcp: `update_presentation` (`createImage`) | `schema checked` | Exact request type `createImage` verified for public URLs (local upload lacks `drive share`). |
| `gog slides insert-text` | `/mcp/v1self` | slidesmcp: `update_presentation` (`insertText`) | `schema checked` | Exact request type `insertText` verified in `update_presentation` schema. |
| `gog slides link` | `/mcp/v1self` | slidesmcp: `update_presentation` (`updateTextStyle`) | `schema checked` | Exact request type `updateTextStyle` verified in `update_presentation` schema. |
| `gog slides list-slides` | `/mcp/v1self` | slidesmcp: `read_presentation` | `inferred` | Depends on slide/skipped fields inside `read_presentation`'s untyped `content` object. |
| `gog slides locate` (aliases: `find-element`) | `/mcp/v1self` | slidesmcp: `read_presentation` | `inferred` | Depends on shape/table UTF-16 ranges inside `read_presentation`'s untyped `content` object. |
| `gog slides move-slide` | `/mcp/v1self` | slidesmcp: `update_presentation` (`updateSlidesPosition`) | `schema checked` | Exact request type `updateSlidesPosition` verified in `update_presentation` schema. |
| `gog slides new-slide` | `/mcp/v1self` | slidesmcp: `update_presentation` (`createSlide`) | `schema checked` | Exact request type `createSlide` verified in `update_presentation` schema. |
| `gog slides paragraph-style` | `/mcp/v1self` | slidesmcp: `update_presentation` (`updateParagraphStyle`) | `schema checked` | Exact request type `updateParagraphStyle` verified in `update_presentation` schema. |
| `gog slides raw` | `no equivalent` | — | `schema checked` | Lossless raw Slides REST dump; `read_presentation` wraps `content` in an untyped object. |
| `gog slides read-slide` | `/mcp/v1self` | slidesmcp: `read_slide_page` | `inferred` | `read_slide_page`'s `--schema` types `content` as an untyped `object`; exact notes/element structure unverified live. |
| `gog slides replace-slide` | `/mcp/v1self` | slidesmcp: `update_presentation` (`replaceImage`) | `schema checked` | Exact request type `replaceImage` verified (public URLs; local upload lacks `drive share`). |
| `gog slides replace-text` | `/mcp/v1self` | slidesmcp: `update_presentation` (`replaceAllText` / `deleteText` + `insertText`) | `schema checked` | Exact request types `replaceAllText`, `deleteText`, `insertText` verified. |
| `gog slides skip-slide` (aliases: `hide-slide`) | `/mcp/v1self` | slidesmcp: `update_presentation` (`updateSlideProperties`) | `schema checked` | Exact request type `updateSlideProperties` verified in `update_presentation` schema. |
| `gog slides style-text` | `/mcp/v1self` | slidesmcp: `update_presentation` (`updateTextStyle`) | `schema checked` | Exact request type `updateTextStyle` verified in `update_presentation` schema. |
| `gog slides table border style` | `/mcp/v1self` | slidesmcp: `update_presentation` (`updateTableBorderProperties`) | `schema checked` | Exact request type `updateTableBorderProperties` verified in `update_presentation` schema. |
| `gog slides table cell style` | `/mcp/v1self` | slidesmcp: `update_presentation` (`updateTableCellProperties`) | `schema checked` | Exact request type `updateTableCellProperties` verified in `update_presentation` schema. |
| `gog slides table column delete` (aliases: `del`, `remove`, `rm`) | `/mcp/v1self` | slidesmcp: `update_presentation` (`deleteTableColumn`) | `schema checked` | Exact request type `deleteTableColumn` verified in `update_presentation` schema. |
| `gog slides table column insert` (aliases: `add`) | `/mcp/v1self` | slidesmcp: `update_presentation` (`insertTableColumns`) | `schema checked` | Exact request type `insertTableColumns` verified in `update_presentation` schema. |
| `gog slides table column size` | `/mcp/v1self` | slidesmcp: `update_presentation` (`updateTableColumnProperties`) | `schema checked` | Exact request type `updateTableColumnProperties` verified in `update_presentation` schema. |
| `gog slides table create` (aliases: `add`) | `/mcp/v1self` | slidesmcp: `update_presentation` (`createTable`) | `schema checked` | Exact request type `createTable` verified in `update_presentation` schema. |
| `gog slides table merge` | `/mcp/v1self` | slidesmcp: `update_presentation` (`mergeTableCells`) | `schema checked` | Exact request type `mergeTableCells` verified in `update_presentation` schema. |
| `gog slides table row delete` (aliases: `del`, `remove`, `rm`) | `/mcp/v1self` | slidesmcp: `update_presentation` (`deleteTableRow`) | `schema checked` | Exact request type `deleteTableRow` verified in `update_presentation` schema. |
| `gog slides table row insert` (aliases: `add`) | `/mcp/v1self` | slidesmcp: `update_presentation` (`insertTableRows`) | `schema checked` | Exact request type `insertTableRows` verified in `update_presentation` schema. |
| `gog slides table row size` | `/mcp/v1self` | slidesmcp: `update_presentation` (`updateTableRowProperties`) | `schema checked` | Exact request type `updateTableRowProperties` verified in `update_presentation` schema. |
| `gog slides table unmerge` (aliases: `split`) | `/mcp/v1self` | slidesmcp: `update_presentation` (`unmergeTableCells`) | `schema checked` | Exact request type `unmergeTableCells` verified in `update_presentation` schema. |
| `gog slides thumbnail` (aliases: `thumb`) | `/mcp/v1self` | slidesmcp: `read_slide_page_thumbnail` | `tool listed` | Candidate 1:1 tool. |
| `gog slides unskip-slide` (aliases: `unhide-slide`) | `/mcp/v1self` | slidesmcp: `update_presentation` (`updateSlideProperties`) | `schema checked` | Exact request type `updateSlideProperties` verified in `update_presentation` schema. |
| `gog slides update-notes` | `/mcp/v1self` | slidesmcp: `update_presentation` (`deleteText`, `insertText`) | `inferred` | Request types verified; resolving `speakerNotesObjectId` depends on `read_presentation`'s untyped `content` object. |

### `gog chat` (13 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog chat dm send` (aliases: `create`, `post`) | `needs Google's approval forms` | chatmcp: `search_conversations` + `send_message` (`/mcp/v1` only) | `schema checked` | `participants` verified in `search_conversations` schema; `send_message` is `/mcp/v1`-only (+ Workspace Chat app). |
| `gog chat dm space` (aliases: `find`, `setup`) | `/mcp/v1self` | chatmcp: `search_conversations` (`--participants`) | `schema checked` | Schema checked: finds existing 1:1 DM via `participants` (creating a new DM: `create_conversation`, `/mcp/v1` only, added 2026-12-17). |
| `gog chat messages list` (aliases: `ls`) | `/mcp/v1self` | chatmcp: `list_messages` | `tool listed` | Candidate 1:1 tool (returns Markdown). |
| `gog chat messages react` | `needs Google's approval forms` | chatmcp: `add_reaction` (`/mcp/v1` only) | `schema checked` | Added by Google 2026-12-17. Takes the full message resource name and a unicode emoji; needs a Workspace Chat app (2026-12-23). |
| `gog chat messages reactions create` (aliases: `add`) | `needs Google's approval forms` | chatmcp: `add_reaction` (`/mcp/v1` only) | `schema checked` | Added by Google 2026-12-17. Takes the full message resource name and a unicode emoji; needs a Workspace Chat app (2026-12-23). |
| `gog chat messages reactions delete` (aliases: `remove`, `rm`) | `no equivalent` | — | `tool listed` | `chatmcp` can add a reaction but not remove one (2026-12-23). |
| `gog chat messages reactions list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | `chatmcp` can add a reaction but not list them (2026-12-23). |
| `gog chat messages search` (aliases: `find`, `query`) | `/mcp/v1self` | chatmcp: `search_messages` | `tool listed` | Candidate 1:1 tool. |
| `gog chat messages send` (aliases: `create`, `post`) | `needs Google's approval forms` | chatmcp: `send_message` (`/mcp/v1` only) | `tool listed` | Omitted from `/mcp/v1self`; requires approval forms + Workspace Chat app. |
| `gog chat spaces create` (aliases: `add`, `new`) | `needs Google's approval forms` | chatmcp: `create_conversation` (`/mcp/v1` only) | `schema checked` | Added by Google 2026-12-17. `displayName` plus up to 20 `members` (emails; gog also takes `users/...`); needs a Workspace Chat app (2026-12-23). |
| `gog chat spaces find` (aliases: `query`, `search`) | `/mcp/v1self` | chatmcp: `search_conversations` (`--spaceNameQuery`) | `schema checked` | Schema checked: `spaceNameQuery` on `search_conversations`. |
| `gog chat spaces list` (aliases: `ls`) | `/mcp/v1self` | chatmcp: `search_conversations` | `schema checked` | Schema checked. |
| `gog chat threads list` | `/mcp/v1self` | chatmcp: `list_messages` | `inferred` | No standalone thread-list tool; deriving thread IDs from `list_messages` Markdown output is inferred. |

### `gog tasks` (11 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog tasks add` (aliases: `create`) | `/mcp/v1self` | tasksmcp: `create_task` | `tool listed` | Candidate 1:1 tool. |
| `gog tasks clear` | `no equivalent` | — | `tool listed` | No `tasks.clear` tool in `tasksmcp` `tools/list`. |
| `gog tasks delete` (aliases: `del`, `remove`, `rm`) | `needs Google's approval forms` | tasksmcp: `delete_task` (`/mcp/v1` only) | `tool listed` | Omitted from `/mcp/v1self`; requires approval forms. |
| `gog tasks done` (aliases: `complete`) | `/mcp/v1self` | tasksmcp: `complete_task` | `tool listed` | Candidate 1:1 tool. |
| `gog tasks get` (aliases: `info`, `show`) | `/mcp/v1self` | tasksmcp: `get_task` | `tool listed` | Candidate 1:1 tool. |
| `gog tasks list` (aliases: `ls`) | `/mcp/v1self` | tasksmcp: `list_tasks` | `tool listed` | Candidate 1:1 tool. |
| `gog tasks lists create` (aliases: `add`, `new`) | `/mcp/v1self` | tasksmcp: `create_task_list` | `schema checked` | Added by Google 2026-12-15; on `/mcp/v1self` too (2026-12-23). |
| `gog tasks lists list` | `/mcp/v1self` | tasksmcp: `list_task_lists` | `called live` | Called live. |
| `gog tasks raw` | `no equivalent` | — | `schema checked` | Lossless raw Tasks REST dump; MCP schema is normalized. |
| `gog tasks undo` (aliases: `uncomplete`, `undone`) | `/mcp/v1self` | tasksmcp: `uncomplete_task` | `tool listed` | Candidate 1:1 tool. |
| `gog tasks update` (aliases: `edit`, `set`) | `/mcp/v1self` | tasksmcp: `update_task` | `tool listed` | Candidate 1:1 tool. |

### `gog people` (5 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog people get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | People MCP exposes only `get_user_profile` (self) and search, not arbitrary `people/{id}`. |
| `gog people me` | `/mcp/v1` | people: `get_user_profile` (`/mcp/v1` only) | `schema checked` | Schema checked (requires `userinfo.profile`; `/mcp/v1self` returns `404`). |
| `gog people raw` | `no equivalent` | — | `schema checked` | Lossless raw People REST dump; no raw MCP equivalent. |
| `gog people relations` | `no equivalent` | — | `schema checked` | `get_user_profile` returns name and email only. |
| `gog people search` (aliases: `find`, `query`) | `/mcp/v1` | people: `search_directory_people` (`/mcp/v1` only) | `tool listed` | Workspace accounts only; `/mcp/v1` only. |

### `gog contacts` (17 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog contacts batch create` | `no equivalent` | — | `tool listed` | People MCP has 3 read/search tools and zero write/batch tools. |
| `gog contacts batch delete` | `no equivalent` | — | `tool listed` | No contact delete tool on People MCP. |
| `gog contacts batch get` | `no equivalent` | — | `tool listed` | No contact batchGet tool on People MCP. |
| `gog contacts batch update` | `no equivalent` | — | `tool listed` | No contact update tool on People MCP. |
| `gog contacts create` (aliases: `add`, `new`) | `no equivalent` | — | `tool listed` | No `createContact` tool on People MCP. |
| `gog contacts dedupe` | `no equivalent` | — | `tool listed` | Requires full contact listing + mutation, absent on People MCP. |
| `gog contacts delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | No `deleteContact` tool on People MCP. |
| `gog contacts directory list` | `/mcp/v1` | people: `search_directory_people` (`/mcp/v1` only) | `tool listed` | Workspace accounts only. |
| `gog contacts directory search` | `/mcp/v1` | people: `search_directory_people` (`/mcp/v1` only) | `tool listed` | Workspace accounts only. |
| `gog contacts export` | `no equivalent` | — | `schema checked` | `search_contacts` requires a query string; no full `connections.list` vCard export. |
| `gog contacts get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | No get-by-resourceName tool on People MCP. |
| `gog contacts list` (aliases: `ls`) | `no equivalent` | — | `schema checked` | `search_contacts` requires `--query`; no full contact enumeration. |
| `gog contacts other list` | `no equivalent` | — | `tool listed` | No `otherContacts` tool on People MCP. |
| `gog contacts other search` | `no equivalent` | — | `tool listed` | No `otherContacts.search` tool on People MCP. |
| `gog contacts raw` | `no equivalent` | — | `schema checked` | Lossless raw People REST dump; no MCP equivalent. |
| `gog contacts search` | `/mcp/v1` | people: `search_contacts` (`/mcp/v1` only) | `called live` | Called live (`people.googleapis.com/mcp/v1`). |
| `gog contacts update` (aliases: `edit`, `set`) | `no equivalent` | — | `tool listed` | No `updateContact` tool on People MCP. |

### `gog download` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog download` (aliases: `dl`) | `/mcp/v1self` | drivemcp: `download_file_content` | `schema checked` | Alias for `drive download`; `--exportMimeType` & base64 fields checked in tool schema. |

### `gog ls` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog ls` (aliases: `list`) | `/mcp/v1self` | drivemcp: `search_files` | `called live` | Alias for `drive ls`; `search_files` called live with query syntax. |

### `gog me` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog me` | `/mcp/v1` | people: `get_user_profile` | `schema checked` | Alias for `people me`; `people.googleapis.com` serves `/mcp/v1` only (`404` on `/mcp/v1self`). |

### `gog search` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog search` (aliases: `find`) | `/mcp/v1self` | drivemcp: `search_files` | `called live` | Alias for `drive search`; `search_files` called live. |

### `gog send` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog send` | `needs Google's approval forms` | gmailmcp: `send_message` (`/mcp/v1` only) | `called live` | Alias for `gmail send`; omitted from `/mcp/v1self` (self-send `--to=<self>` bypassed elicitation live; external recipients elicit). |

### `gog upload` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog upload` (aliases: `put`, `up`) | `/mcp/v1self` | drivemcp: `create_file` | `schema checked` | Alias for `drive upload` (new file via `create_file`; replacing an existing file's revision requires `/mcp/v1`-only `upload_file_revision`). |

### `gog whoami` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog whoami` (aliases: `who-am-i`) | `/mcp/v1` | people: `get_user_profile` | `schema checked` | Alias for `people me`; `people.googleapis.com` serves `/mcp/v1` only. |

### `gog classroom` (59 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog classroom announcements assignees` (aliases: `assign`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom announcements create` (aliases: `add`, `new`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom announcements delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom announcements get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom announcements list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom announcements update` (aliases: `edit`, `set`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom courses archive` (aliases: `arch`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom courses create` (aliases: `add`, `new`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom courses delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom courses get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom courses join` (aliases: `enroll`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom courses leave` (aliases: `unenroll`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom courses list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom courses unarchive` (aliases: `restore`, `unarch`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom courses update` (aliases: `edit`, `set`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom courses url` (aliases: `link`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom coursework assignees` (aliases: `assign`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom coursework create` (aliases: `add`, `new`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom coursework delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom coursework get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom coursework list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom coursework update` (aliases: `edit`, `set`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom guardian-invitations create` (aliases: `add`, `new`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom guardian-invitations get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom guardian-invitations list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom guardians delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom guardians get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom guardians list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom invitations accept` (aliases: `join`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom invitations create` (aliases: `add`, `new`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom invitations delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom invitations get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom invitations list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom materials create` (aliases: `add`, `new`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom materials delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom materials get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom materials list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom materials update` (aliases: `edit`, `set`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom profile get` | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom roster` (aliases: `members`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom students add` (aliases: `create`, `new`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom students get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom students list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom students remove` (aliases: `del`, `delete`, `rm`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom submissions get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom submissions grade` (aliases: `edit`, `set`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom submissions list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom submissions reclaim` (aliases: `undo`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom submissions return` (aliases: `send`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom submissions turn-in` (aliases: `turnin`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom teachers add` (aliases: `create`, `new`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom teachers get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom teachers list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom teachers remove` (aliases: `del`, `delete`, `rm`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom topics create` (aliases: `add`, `new`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom topics delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom topics get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom topics list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |
| `gog classroom topics update` (aliases: `edit`, `set`) | `no equivalent` | — | `tool listed` | `classroommcp.googleapis.com` is Developer Preview and currently returns 0 tools on unauthenticated `/mcp/v1` (`404` on `/mcp/v1self`). |

### `gog forms` (17 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog forms add-question` (aliases: `add-q`, `aq`) | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms create` (aliases: `new`) | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms delete-question` (aliases: `delete-q`, `dq`, `rm-q`) | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms move-question` (aliases: `move-q`, `mq`) | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms publish` | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms questions add` (aliases: `create`, `new`) | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms questions delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms questions move` | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms raw` | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms responses get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms responses list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms update` (aliases: `edit`) | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms watch create` (aliases: `add`, `new`) | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms watch delete` (aliases: `remove`, `rm`) | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms watch list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |
| `gog forms watch renew` (aliases: `refresh`) | `no equivalent` | — | `tool listed` | Google Forms REST API; no Google Workspace MCP server. |

### `gog keep` (6 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog keep attachment` | `no equivalent` | — | `tool listed` | Google Keep REST API; no Google Workspace MCP server. |
| `gog keep create` | `no equivalent` | — | `tool listed` | Google Keep REST API; no Google Workspace MCP server. |
| `gog keep delete` | `no equivalent` | — | `tool listed` | Google Keep REST API; no Google Workspace MCP server. |
| `gog keep get` | `no equivalent` | — | `tool listed` | Google Keep REST API; no Google Workspace MCP server. |
| `gog keep list` | `no equivalent` | — | `tool listed` | Google Keep REST API; no Google Workspace MCP server. |
| `gog keep search` | `no equivalent` | — | `tool listed` | Google Keep REST API; no Google Workspace MCP server. |

### `gog meet` (6 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog meet create` (aliases: `new`) | `no equivalent` | — | `tool listed` | Google Meet REST API v2; no Google Workspace MCP server. |
| `gog meet end` (aliases: `stop`) | `no equivalent` | — | `tool listed` | Google Meet REST API v2; no Google Workspace MCP server. |
| `gog meet get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google Meet REST API v2; no Google Workspace MCP server. |
| `gog meet history` (aliases: `calls`, `past`) | `no equivalent` | — | `tool listed` | Google Meet REST API v2; no Google Workspace MCP server. |
| `gog meet participants` (aliases: `attendees`, `people`, `who`) | `no equivalent` | — | `tool listed` | Google Meet REST API v2; no Google Workspace MCP server. |
| `gog meet update` (aliases: `edit`, `set`) | `no equivalent` | — | `tool listed` | Google Meet REST API v2; no Google Workspace MCP server. |

### `gog admin` (14 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog admin groups list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Workspace Admin Directory SDK; no Google MCP server. |
| `gog admin groups members add` (aliases: `invite`) | `no equivalent` | — | `tool listed` | Workspace Admin Directory SDK; no Google MCP server. |
| `gog admin groups members list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Workspace Admin Directory SDK; no Google MCP server. |
| `gog admin groups members remove` (aliases: `del`, `delete`, `rm`) | `no equivalent` | — | `tool listed` | Workspace Admin Directory SDK; no Google MCP server. |
| `gog admin orgunits create` (aliases: `add`, `new`) | `no equivalent` | — | `tool listed` | Workspace Admin Directory SDK; no Google MCP server. |
| `gog admin orgunits delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | Workspace Admin Directory SDK; no Google MCP server. |
| `gog admin orgunits get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Workspace Admin Directory SDK; no Google MCP server. |
| `gog admin orgunits list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Workspace Admin Directory SDK; no Google MCP server. |
| `gog admin orgunits update` (aliases: `edit`, `set`) | `no equivalent` | — | `tool listed` | Workspace Admin Directory SDK; no Google MCP server. |
| `gog admin users create` (aliases: `add`, `new`) | `no equivalent` | — | `tool listed` | Workspace Admin Directory SDK; no Google MCP server. |
| `gog admin users delete` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `tool listed` | Workspace Admin Directory SDK; no Google MCP server. |
| `gog admin users get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Workspace Admin Directory SDK; no Google MCP server. |
| `gog admin users list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Workspace Admin Directory SDK; no Google MCP server. |
| `gog admin users suspend` | `no equivalent` | — | `tool listed` | Workspace Admin Directory SDK; no Google MCP server. |

### `gog groups` (2 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog groups list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Cloud Identity Groups API; no Google Workspace MCP server. |
| `gog groups members` | `no equivalent` | — | `tool listed` | Cloud Identity Groups API; no Google Workspace MCP server. |

### `gog sites` (4 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog sites get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google Sites API; no Google Workspace MCP server. |
| `gog sites list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google Sites API; no Google Workspace MCP server. |
| `gog sites search` (aliases: `find`) | `no equivalent` | — | `tool listed` | Google Sites API; no Google Workspace MCP server. |
| `gog sites url` (aliases: `open`) | `no equivalent` | — | `tool listed` | Google Sites API; no Google Workspace MCP server. |

### `gog appscript` (7 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog appscript content` (aliases: `cat`) | `no equivalent` | — | `tool listed` | Google Apps Script REST API; no Google MCP server. |
| `gog appscript create` (aliases: `new`) | `no equivalent` | — | `tool listed` | Google Apps Script REST API; no Google MCP server. |
| `gog appscript deployments` (aliases: `list-deployments`) | `no equivalent` | — | `tool listed` | Google Apps Script REST API; no Google MCP server. |
| `gog appscript get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google Apps Script REST API; no Google MCP server. |
| `gog appscript pull` | `no equivalent` | — | `tool listed` | Google Apps Script REST API; no Google MCP server. |
| `gog appscript run` | `no equivalent` | — | `tool listed` | Google Apps Script REST API; no Google MCP server. |
| `gog appscript versions` (aliases: `list-versions`) | `no equivalent` | — | `tool listed` | Google Apps Script REST API; no Google MCP server. |

### `gog maps` (6 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog maps directions` (aliases: `route`) | `no equivalent` | — | `schema checked` | Google Maps / Places API (API-key based, non-Workspace). |
| `gog maps distance` (aliases: `distance-matrix`, `matrix`) | `no equivalent` | — | `schema checked` | Google Maps / Places API (API-key based, non-Workspace). |
| `gog maps geocode` | `no equivalent` | — | `schema checked` | Google Maps / Places API (API-key based, non-Workspace). |
| `gog maps places details` (aliases: `get`, `info`, `show`) | `no equivalent` | — | `schema checked` | Google Maps / Places API (API-key based, non-Workspace). |
| `gog maps places search` (aliases: `find`) | `no equivalent` | — | `schema checked` | Google Maps / Places API (API-key based, non-Workspace). |
| `gog maps reverse-geocode` (aliases: `reverse`) | `no equivalent` | — | `schema checked` | Google Maps / Places API (API-key based, non-Workspace). |

### `gog photos` (13 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog photos albums create` | `no equivalent` | — | `tool listed` | Google Photos Library API (consumer non-Workspace); no Google Workspace MCP server. |
| `gog photos albums list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google Photos Library API (consumer non-Workspace); no Google Workspace MCP server. |
| `gog photos download` (aliases: `dl`) | `no equivalent` | — | `tool listed` | Google Photos Library API (consumer non-Workspace); no Google Workspace MCP server. |
| `gog photos get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google Photos Library API (consumer non-Workspace); no Google Workspace MCP server. |
| `gog photos list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google Photos Library API (consumer non-Workspace); no Google Workspace MCP server. |
| `gog photos picker create` (aliases: `new`, `start`) | `no equivalent` | — | `tool listed` | Google Photos Library API (consumer non-Workspace); no Google Workspace MCP server. |
| `gog photos picker delete` (aliases: `close`, `rm`) | `no equivalent` | — | `tool listed` | Google Photos Library API (consumer non-Workspace); no Google Workspace MCP server. |
| `gog photos picker download` (aliases: `dl`) | `no equivalent` | — | `tool listed` | Google Photos Library API (consumer non-Workspace); no Google Workspace MCP server. |
| `gog photos picker get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google Photos Library API (consumer non-Workspace); no Google Workspace MCP server. |
| `gog photos picker list` (aliases: `items`, `ls`) | `no equivalent` | — | `tool listed` | Google Photos Library API (consumer non-Workspace); no Google Workspace MCP server. |
| `gog photos picker wait` (aliases: `poll`) | `no equivalent` | — | `tool listed` | Google Photos Library API (consumer non-Workspace); no Google Workspace MCP server. |
| `gog photos search` (aliases: `find`) | `no equivalent` | — | `tool listed` | Google Photos Library API (consumer non-Workspace); no Google Workspace MCP server. |
| `gog photos upload` (aliases: `up`) | `no equivalent` | — | `tool listed` | Google Photos Library API (consumer non-Workspace); no Google Workspace MCP server. |

### `gog youtube` (14 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog youtube activities list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | YouTube Data/Analytics API (non-Workspace); no Workspace MCP server. |
| `gog youtube channels list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | YouTube Data/Analytics API (non-Workspace); no Workspace MCP server. |
| `gog youtube comments list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | YouTube Data/Analytics API (non-Workspace); no Workspace MCP server. |
| `gog youtube playlists add` | `no equivalent` | — | `tool listed` | YouTube Data/Analytics API (non-Workspace); no Workspace MCP server. |
| `gog youtube playlists create` | `no equivalent` | — | `tool listed` | YouTube Data/Analytics API (non-Workspace); no Workspace MCP server. |
| `gog youtube playlists delete` (aliases: `del`) | `no equivalent` | — | `tool listed` | YouTube Data/Analytics API (non-Workspace); no Workspace MCP server. |
| `gog youtube playlists items list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | YouTube Data/Analytics API (non-Workspace); no Workspace MCP server. |
| `gog youtube playlists list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | YouTube Data/Analytics API (non-Workspace); no Workspace MCP server. |
| `gog youtube playlists remove` (aliases: `rm`) | `no equivalent` | — | `tool listed` | YouTube Data/Analytics API (non-Workspace); no Workspace MCP server. |
| `gog youtube search list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | YouTube Data/Analytics API (non-Workspace); no Workspace MCP server. |
| `gog youtube subscriptions list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | YouTube Data/Analytics API (non-Workspace); no Workspace MCP server. |
| `gog youtube subscriptions subscribe` | `no equivalent` | — | `tool listed` | YouTube Data/Analytics API (non-Workspace); no Workspace MCP server. |
| `gog youtube subscriptions unsubscribe` | `no equivalent` | — | `tool listed` | YouTube Data/Analytics API (non-Workspace); no Workspace MCP server. |
| `gog youtube videos list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | YouTube Data/Analytics API (non-Workspace); no Workspace MCP server. |

### `gog analytics` (2 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog analytics accounts` (aliases: `list`, `ls`) | `no equivalent` | — | `tool listed` | Google Analytics Data/Admin API (non-Workspace); no Workspace MCP server. |
| `gog analytics report` | `no equivalent` | — | `tool listed` | Google Analytics Data/Admin API (non-Workspace); no Workspace MCP server. |

### `gog searchconsole` (9 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog searchconsole inspect` | `no equivalent` | — | `tool listed` | Google Search Console API (non-Workspace); no Workspace MCP server. |
| `gog searchconsole query` (aliases: `report`) | `no equivalent` | — | `tool listed` | Google Search Console API (non-Workspace); no Workspace MCP server. |
| `gog searchconsole searchanalytics query` (aliases: `run`) | `no equivalent` | — | `tool listed` | Google Search Console API (non-Workspace); no Workspace MCP server. |
| `gog searchconsole sitemaps delete` (aliases: `remove`, `rm`) | `no equivalent` | — | `tool listed` | Google Search Console API (non-Workspace); no Workspace MCP server. |
| `gog searchconsole sitemaps get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google Search Console API (non-Workspace); no Workspace MCP server. |
| `gog searchconsole sitemaps list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google Search Console API (non-Workspace); no Workspace MCP server. |
| `gog searchconsole sitemaps submit` | `no equivalent` | — | `tool listed` | Google Search Console API (non-Workspace); no Workspace MCP server. |
| `gog searchconsole sites get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google Search Console API (non-Workspace); no Workspace MCP server. |
| `gog searchconsole sites list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google Search Console API (non-Workspace); no Workspace MCP server. |

### `gog adsense` (25 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog adsense accounts children` (aliases: `list-children`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense accounts get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense accounts list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense adclients adcode` | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense adclients get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense adclients list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense adunits adcode` | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense adunits get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense adunits linkedcustomchannels` (aliases: `customchannels`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense adunits list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense alerts list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense customchannels get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense customchannels linkedadunits` (aliases: `adunits`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense customchannels list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense payments list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense policyissues get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense policyissues list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense reports query` (aliases: `generate`, `run`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense reports saved get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense reports saved list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense reports saved query` (aliases: `generate`, `run`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense sites get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense sites list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense urlchannels get` (aliases: `info`, `show`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |
| `gog adsense urlchannels list` (aliases: `ls`) | `no equivalent` | — | `tool listed` | Google AdSense Management API (non-Workspace); no Workspace MCP server. |

### `gog api` (3 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog api call` | `no equivalent` | — | `schema checked` | Generic Google Discovery REST API caller; incompatible with MCP requirement. |
| `gog api describe` | `no equivalent` | — | `schema checked` | Generic Google Discovery REST API caller; incompatible with MCP requirement. |
| `gog api list` | `no equivalent` | — | `schema checked` | Generic Google Discovery REST API caller; incompatible with MCP requirement. |

### `gog zoom` (2 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog zoom auth doctor` | `no equivalent` | — | `schema checked` | Third-party Zoom integration (non-Google). |
| `gog zoom auth setup` | `no equivalent` | — | `schema checked` | Third-party Zoom integration (non-Google). |

### `gog auth` (25 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog auth add` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth alias list` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth alias set` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth alias unset` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth credentials list` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth credentials remove` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth credentials set` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth doctor` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth import` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth keep` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth keyring` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth list` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth manage` (aliases: `login`) | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth rekey` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth remove` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth service-account set` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth service-account status` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth service-account unset` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth services` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth setup` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth status` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth tokens delete` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth tokens export` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth tokens import` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |
| `gog auth tokens list` | `no equivalent` | — | `schema checked` | Local `gog` OAuth/keyring/service-account credential management (not Workspace data). |

### `gog config` (9 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog config get` (aliases: `show`) | `no equivalent` | — | `schema checked` | Local `gog` configuration file management (no Google API call). |
| `gog config keys` (aliases: `list-keys`, `names`) | `no equivalent` | — | `schema checked` | Local `gog` configuration file management (no Google API call). |
| `gog config list` (aliases: `all`, `ls`) | `no equivalent` | — | `schema checked` | Local `gog` configuration file management (no Google API call). |
| `gog config no-send list` (aliases: `ls`) | `no equivalent` | — | `schema checked` | Local `gog` configuration file management (no Google API call). |
| `gog config no-send remove` (aliases: `del`, `delete`, `disable`, `rm`, `unset`) | `no equivalent` | — | `schema checked` | Local `gog` configuration file management (no Google API call). |
| `gog config no-send set` (aliases: `add`, `enable`) | `no equivalent` | — | `schema checked` | Local `gog` configuration file management (no Google API call). |
| `gog config path` (aliases: `where`) | `no equivalent` | — | `schema checked` | Local `gog` configuration file management (no Google API call). |
| `gog config set` (aliases: `add`, `update`) | `no equivalent` | — | `schema checked` | Local `gog` configuration file management (no Google API call). |
| `gog config unset` (aliases: `del`, `remove`, `rm`) | `no equivalent` | — | `schema checked` | Local `gog` configuration file management (no Google API call). |

### `gog backup` (7 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog backup cat` | `no equivalent` | — | `schema checked` | Encrypted/plaintext local account backup shards; no bulk export MCP tool, and agent-driven archival conflicts with Addendum items 2(b) and 2(d). |
| `gog backup export` | `no equivalent` | — | `schema checked` | Encrypted/plaintext local account backup shards; no bulk export MCP tool, and agent-driven archival conflicts with Addendum items 2(b) and 2(d). |
| `gog backup gmail push` | `no equivalent` | — | `schema checked` | Encrypted/plaintext local account backup shards; no bulk export MCP tool, and agent-driven archival conflicts with Addendum items 2(b) and 2(d). |
| `gog backup init` | `no equivalent` | — | `schema checked` | Encrypted/plaintext local account backup shards; no bulk export MCP tool, and agent-driven archival conflicts with Addendum items 2(b) and 2(d). |
| `gog backup push` | `no equivalent` | — | `schema checked` | Encrypted/plaintext local account backup shards; no bulk export MCP tool, and agent-driven archival conflicts with Addendum items 2(b) and 2(d). |
| `gog backup status` | `no equivalent` | — | `schema checked` | Encrypted/plaintext local account backup shards; no bulk export MCP tool, and agent-driven archival conflicts with Addendum items 2(b) and 2(d). |
| `gog backup verify` | `no equivalent` | — | `schema checked` | Encrypted/plaintext local account backup shards; no bulk export MCP tool, and agent-driven archival conflicts with Addendum items 2(b) and 2(d). |

### `gog batch` (6 leaf commands)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog batch abort` (aliases: `delete`, `rm`) | `no equivalent` | — | `schema checked` | Local `gog` persisted multi-command queue (subcommands must be evaluated individually). |
| `gog batch begin` | `no equivalent` | — | `schema checked` | Local `gog` persisted multi-command queue (subcommands must be evaluated individually). |
| `gog batch end` (aliases: `submit`) | `no equivalent` | — | `schema checked` | Local `gog` persisted multi-command queue (subcommands must be evaluated individually). |
| `gog batch list` (aliases: `ls`) | `no equivalent` | — | `schema checked` | Local `gog` persisted multi-command queue (subcommands must be evaluated individually). |
| `gog batch prune` | `no equivalent` | — | `schema checked` | Local `gog` persisted multi-command queue (subcommands must be evaluated individually). |
| `gog batch show` | `no equivalent` | — | `schema checked` | Local `gog` persisted multi-command queue (subcommands must be evaluated individually). |

### `gog completion` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog completion` | `no equivalent` | — | `schema checked` | Local shell completion generator (no Google API call). |

### `gog login` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog login` | `no equivalent` | — | `schema checked` | Local OAuth flow alias (`auth add`); authentication plumbing. |

### `gog logout` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog logout` | `no equivalent` | — | `schema checked` | Local token removal alias (`auth remove`). |

### `gog mcp` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog mcp` | `no equivalent` | — | `schema checked` | Local stdio MCP server wrapping `gog` REST subcommands (not Google's hosted MCP). |

### `gog open` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog open` (aliases: `browse`) | `no equivalent` | — | `schema checked` | Offline local URL formatter (no Google API call). |

### `gog schema` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog schema` (aliases: `help-json`, `helpjson`) | `no equivalent` | — | `called live` | Local CLI JSON schema dump (executed locally). |

### `gog status` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog status` (aliases: `st`) | `no equivalent` | — | `schema checked` | Local auth/config inspection alias (`auth status`). |

### `gog time` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog time now` | `no equivalent` | — | `schema checked` | Local clock output (no Google API call). |

### `gog update` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog update status` (aliases: `check`) | `no equivalent` | — | `schema checked` | Checks GitHub releases for `gogcli` (no Google API call). |

### `gog version` (1 leaf command)

| `gog` Command | Status | Target Google Hosted MCP Tool & Exact Request Type | Evidence | Notes |
|---|---|---|---|---|
| `gog version` | `no equivalent` | — | `called live` | Local binary version string. |

