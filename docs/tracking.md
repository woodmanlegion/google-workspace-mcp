# Dates and things to watch, to 1 April 2027

Baseline: 28 November 2026.

| When | What | Where to look |
|---|---|---|
| 5 December 2026, 10 January 2027 | Google's MCP rollout. 8 servers have been GA since 24 November, People is on `people.googleapis.com/mcp/v1` only, and Classroom and Universal Search are still preview. Re-check each server's `tools/list` | [Workspace release notes](https://developers.google.com/workspace/release-notes) |
| December | Google's reply on the Drive permission issue | [Issue 590216050](https://issuetracker.google.com/issues/590216050) |
| Monthly | gwscli fixes: the read-only bundle, a `--json` flag, `/mcp/v1self` support. Its release notes link is currently broken | [Workspace CLI guide](https://developers.google.com/workspace/guides/workspace-cli) |
| Monthly | Changes to the AI Tools Addendum and to Personal mode | [Addendum](https://workspace.google.com/terms/ai-tools/), [Personal mode](https://support.google.com/cloud/answer/15544987#personal-mode-onboarding) |
| Monthly | Quota costs. Gmail `search_threads` and `list_drafts` count as 10 requests each; Google says item-based charging is coming | [Gmail quotas](https://developers.google.com/workspace/gmail/api/guides/quotas) |
| 1 February 2027 | The MCP requirement, the 30-day cap on derived data and deletion on disconnect take effect. REST calls by agents are held to Standard Tier | [Addendum](https://workspace.google.com/terms/ai-tools/) |
| Late February 2027 | "Always allow" approvals given in late November expire. Google documents a 90-day limit that users can't view or revoke | [Configure MCP servers, known issues](https://developers.google.com/workspace/guides/configure-mcp-servers) |
| 1 April 2027 | Scaled Tier billing starts. Check that no personal project has opted in by accident | [Quota pricing](https://developers.google.com/workspace/guides/quota-pricing) |
| Ongoing | OpenClaw's MCP approvals: [openclaw/openclaw#205466](https://github.com/openclaw/openclaw/issues/205466), [#204401](https://github.com/openclaw/openclaw/issues/204401). gogcli's response: [openclaw/gogcli#1354](https://github.com/openclaw/gogcli/issues/1354) | GitHub |
