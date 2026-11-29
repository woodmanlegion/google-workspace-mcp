# Setting up and fully undoing a Personal mode client

Google's AI Tools Addendum (item 2(d), effective 1 February 2027) forbids keeping user data after an agent tool is disconnected or its access revoked. Nothing in Google's guides says what "disconnected" means across the pieces involved. This page does, for a Personal mode setup.

## Set up one client per machine

Personal mode allows several OAuth clients in one project. Give each machine or agent its own client, named for where it runs, for example `personal-oauth-openclaw-laptop`. Deleting that one client then cuts off that machine and nothing else. A single shared client means one deletion breaks every machine that uses it, and you may not know which ones those are.

One catch: Google holds a single grant per account and project, not per client. **Revoking any one machine's token signs out every machine in the same project** (see below). So cut off a machine by deleting its client, not by revoking its token. If machines must be able to revoke independently, give each its own project.

1. Sign the browser into **only** the account you're setting up, or use a private window. The Personal mode page uses whichever account is active.
2. Open Google's published link, as given in the [Workspace CLI guide](https://developers.google.com/workspace/guides/workspace-cli).
3. Choose the project, or "Create a new project", then the application type, "Desktop app" for a command-line tool. Leave "Use this client for an AI-powered agent" ticked.
4. Tick the terms checkbox and click "Continue".
5. In the "OAuth client created" dialog, click **"Download JSON"** before closing it. The secret can't be shown again.
6. Give your tool the downloaded file as it is. There's no need to move or rename it; tools such as gwscli and gog copy what they need into their own store. You can delete the download afterwards.

## Undo it completely

Four separate records exist. Removing one doesn't remove the others.

| What | Where | How to remove | Effect |
|---|---|---|---|
| Local token | The tool's own store, such as `~/.config/gwscli/` or gog's keyring | Delete it locally: `gog auth remove <account>` (gog doesn't contact Google), or delete gwscli's `token.json`. `gwscli auth logout` also revokes at Google, which cuts off every machine in the project | That machine can no longer act |
| The account's grant to the project | [myaccount.google.com/connections](https://myaccount.google.com/connections), listed once per project under the project's name | Remove the app, or revoke any token from the project | Ends the grant for every client in the project. Tokens stop refreshing with `invalid_grant` |
| OAuth client | Cloud Console, Google Auth Platform, Clients | Delete the client | That client stops working; other clients in the project keep working. It can be restored for about 30 days ([Google help](https://support.google.com/cloud/answer/15549257)) |
| Cloud project | Cloud Console | Delete the project | The project enters a 30-day pending deletion |

**To cut off one machine:** delete its local token without revoking it, then delete its client in the Console.

**To cut off everything:** remove the app on the connections page (or revoke any one token), then delete the clients or the whole project.

### What we tested (28 November 2026, consumer test account)

- **One listing per project.** With two clients from one project signed in, the connections page listed the project once.
- **Revoking one token revokes the grant.** After `gwscli auth logout` on client A, client B's next refresh failed: `oauth2: "invalid_grant" "Token has been expired or revoked."` The listing disappeared at the same time. The clients and project stayed in place.
- **Deleting one client leaves the others working.** With both signed in again, we deleted A's local token without revoking it, then deleted client A in the Console. Client B still refreshed and made calls.
- **Deleting doesn't revoke.** Deleting the project and its clients, in an earlier test, left the listing on the connections page. It had to be removed separately.
