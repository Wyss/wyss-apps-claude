---
name: wyss-setup
description: Check that Wyss Apps is set up in this assistant (Claude or Codex) for this person and fix what is not - "check my setup", "am I connected to Wyss Apps", "is this working", "what can I do here", the first message after installing the plugin, or any time a Wyss Apps tool fails with a token, VPN or access message. Verifies that the session runs on the computer, the token and the person's tool access, the browser tool for PeopleSoft (Claude in Chrome: costing changes and time off) and the Microsoft 365 connector (calendar, for meeting prep), tells them the one thing to fix, then shows what they can ask.
---

# Setup check

Run the checks in order, say only what failed and how to fix it, and end with what the person
can do now. Never paste the whole setup guide; the setup page holds it:
`https://wigt.med.harvard.edu/tools/claude_access`. In Codex there is no plugin: the fixes are
in the Codex block on that page (replace the `Bearer` value, restart Codex).

The connection check stays in this skill, because a broken connection cannot fetch anything
from Wyss Apps. Everything after it comes from the server.

## 1. Wyss Apps connection

Call `whoami`.

| Result | Say |
|---|---|
| Answers with a name and tools | "Connected to Wyss Apps as <name>." (one line; then go on). If `plugin.update_available` is true, add its `plugin.update` line: the plugin is behind and the person should update it (Cowork: Customize, Plugins, Wyss Apps, Update), then quit and reopen the Claude desktop app: the new version reaches new chats only after that restart. |
| Error "No Wyss Apps token" | "The token file is missing. Open <setup page> and click Create token file; the file lands in your Downloads folder and the plugin moves it into place by itself. Then say check again." (A download older than a day is ignored: ask them to make a fresh one. If downloads are blocked, the page shows a one-line command for their computer under the new token.) |
| Error "refused the token (401)" | "The token has expired or was revoked. Open <setup page> and click Create token file. Then say check again." The plugin replaces the old token with the fresh download on that next call. |
| Error "refused this account (403)" | "Your Wyss Apps account does not have the AI Assistant tool yet. Ask Matthew Laubach (matthew.laubach@wyss.harvard.edu) to add it." |
| Error "Cannot reach Wyss Apps" or "Wyss Apps is not reachable from this computer right now" | Ask whether they are on the VPN. Off it: "Wyss Apps is only reachable on the Harvard network or VPN. Connect to the VPN, then say check again." (no restart). Already on it: Claude is running in the cloud, which never has the VPN: "In the Claude desktop app open Settings, then Capabilities, and under Where Claude works turn on Only on this computer, then start a new chat and say check again." |
| The only Wyss Apps tool is `wyss_apps_status` | The chat started off the VPN on a computer that had never connected. "Connect to the VPN, then say check again." Call `wyss_apps_status`; once it answers, the full tool list loads (if it does not, start a new chat). |
| Error "This Wyss Apps plugin is too old" | Give the update steps from the message, then "quit and reopen the Claude desktop app, and start a new chat" (an update without the restart still runs the old version). |
| The `wyss-apps` tools are not there at all | Two causes; say both. (a) Claude is running in the cloud, where the plugin cannot run: "In the Claude desktop app open Settings, then Capabilities, and under Where Claude works turn on Only on this computer, then start a new chat." (b) The plugin is not installed or enabled: "Open Customize, then Plugins, Add, Add marketplace, paste `https://github.com/Wyss/wyss-apps-claude`, install wyss-apps and enable it, then start a new chat." On Windows, "Add marketplace" is only offered when Git for Windows is installed: if it is missing, "open PowerShell, run `winget install --id Git.Git -e --source winget`, accept the prompts, restart Claude; if Windows asks for admin rights you do not have, ask Wyss IT to install Git for Windows." On a Mac the server is `wyss-apps`; on Windows `wyss-apps-win`; the other one shows as failed, which is expected. |

Stop after a failed check; the person fixes it and asks again.

## 2. The rest, from Wyss Apps

When `whoami` answers, call `wyss_guide` with topic `setup` and follow it from its check 2
(check 1 has just passed; do not call `whoami` again). It has the Claude in Chrome and
Microsoft 365 checks and the examples of what to ask, fitted to this person's tools.
