# Setting up and fully undoing a Personal mode client

Google's AI Tools Addendum (item 2(d), effective 1 February 2027) forbids keeping user data after an agent tool is disconnected or its access revoked. Nothing in Google's guides says what "disconnected" means across the pieces involved. This page does, for a Personal mode setup.

## Set up one client per machine

Personal mode allows several OAuth clients in one project. Give each machine or agent its own client, named for where it runs, for example `personal-oauth-openclaw-laptop`. Deleting that one client then cuts off that machine and nothing else. A single shared client means one deletion breaks every machine that uses it, and you may not know which ones those are.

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
| Local token | The tool's own store, such as `~/.config/gwscli/` or gog's keyring | `gwscli auth logout` (revokes the token at Google, then deletes it); `gog auth remove <account>` | That machine can no longer act |
| The account's connection to the app | [myaccount.google.com/connections](https://myaccount.google.com/connections) | Remove the app | Revokes the account's tokens for the app. We believe the page lists access per project, not per client, which would cut off every machine on that project. We haven't verified this |
| OAuth client | Cloud Console, Google Auth Platform, Clients | Delete the client | That client stops working. It can be restored for about 30 days ([Google help](https://support.google.com/cloud/answer/15549257)) |
| Cloud project | Cloud Console | Delete the project | The project enters a 30-day pending deletion |

**To cut off one machine:** remove its local token, then delete its client.

**To cut off everything:** remove the connection on the account, then delete the clients or the whole project.

In our test, deleting the project and its clients left the connection still listed on the account. It had to be removed separately.
