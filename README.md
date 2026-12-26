# RDP over Tailscale on a GitHub Actions runner

A Windows runner that you can reach over RDP through a private Tailscale
network. Read the warning first.

## Warning: this use of GitHub Actions breaks GitHub's terms

GitHub's Terms for Additional Products and Features say that Actions
"should not be used for ... Use as a remote desktop or to provision remote
desktop services headless or otherwise", and that misuse "may result in ...
disabling of repositories created to run Actions in a way that violates these
Terms, or in some cases, suspension or termination of your GitHub account."

So this repository is not a free Windows machine. A 6-hour session is a
demo, not a service. If you need a Windows box you keep, rent a Windows VPS or
use a cloud free trial (Azure for Students, AWS free tier, Google Cloud
trial).

## What the workflow does

1. Checks that the four secrets exist.
2. Turns on Remote Desktop, creates the local user from `RDP_USER` /
   `RDP_PASS`, puts it in `Remote Desktop Users` and `Administrators`,
   restarts the Terminal Services service and confirms 3389 is listening.
3. Installs Tailscale and joins your tailnet with `TS_AUTHKEY`. The node is
   named `rdp-<run id>`, so sessions never collide.
4. Installs rclone, writes `RCLONE_CONF`, and restores
   `gdrive:rdp-backup/Workspace` into `C:\Workspace`, which also appears on
   the Public desktop as `MyFiles`.
5. Prints the Tailscale IP. No credentials are ever printed.
6. Keeps the job alive for `session_minutes` (default 180, max 330) and copies
   `C:\Workspace` back to Google Drive every 10 minutes.
7. Always runs a final backup and `tailscale logout`, even if a step failed.

## Secrets

Set these under Settings > Secrets and variables > Actions:

| Secret | What it is |
| --- | --- |
| `RDP_USER` | Local Windows username to create, e.g. `yuki` |
| `RDP_PASS` | Its password. 12+ characters, upper, lower, digit, symbol |
| `TS_AUTHKEY` | Tailscale auth key. Make it **reusable** and **ephemeral** |
| `RCLONE_CONF` | The whole text of an `rclone.conf` that defines a remote named `gdrive` |

Use an ephemeral auth key: the device is then removed from the tailnet when the
session ends, instead of piling up dead `rdp-...` nodes.

The rclone remote must be named `gdrive`, because the backup target is
`gdrive:rdp-backup/Workspace`. Build the config with
`rclone config` on your own PC, then paste the file contents into the secret.

## Running it

1. Actions > RDP over Tailscale (Windows runner) > Run workflow.
2. Set `session_minutes`, then start it. The job can sit queued for a while;
   the session clock starts when the job starts, not when you click.
3. Open the run log, step 4, and copy the Tailscale IP.
4. Connect with Remote Desktop to that IP as `RDP_USER`.
5. When you are done, cancel the run. Do not leave it running to the timeout.

## Limits

- 6 hours is the hard maximum for one job on a GitHub-hosted runner; this file
  uses 350 minutes so the cleanup step still gets to run.
- Everything outside `C:\Workspace` is gone when the job ends. Nothing
  persists on the machine itself.
- There is one session at a time (`concurrency`), and the queue is shared with
  everyone else on GitHub.
