---
name: wyss-costing-changes
description: Do the payroll costing changes, attended or unattended - "run the costing changes", "scheduled run of the costing changes", "keepalive for the costing changes", "rehearse the costing changes", "what costing changes are waiting", "did Rebecca's change go in", "did HMS reply about Perelman". Keys the pending changes into PeopleSoft one at a time in the person's own Chrome (Claude in Chrome), in a single PeopleSoft tab, with a scripted fill: each is left ready for their Save, and its backup is filed once saved before the next is keyed. A chart string Wyss Apps does not know ("why is this one held", "is this fund valid", "check this coding") is checked against the Harvard Chart of Accounts Validator and released when Harvard accepts it. A job another school costs (HMS department, SEAS) is routed instead: the form goes to that school's payroll contact as an Outlook draft the person sends, and their reply is filed as the backup. The person signs in once and clicks Save (or Send); nothing else. Use for anything about costing changes, re-costing someone's payroll, the PeopleSoft entry queue, or Beth's queue.
---

# Costing changes

The instructions for this live on the Wyss Apps server, so they are current and the same in
every assistant. In every mode (present run, scheduled run, keepalive, rehearsal, question),
first call `wyss_guide` with topic `costing_changes` and follow it. Where it differs from
anything else, including an older copy or your memory, the guide wins.

What stays on this computer:

- **The PeopleSoft script** the guide loads is `${CLAUDE_PLUGIN_ROOT}/lib/peoplesoft.js`: read
  that file and evaluate the whole of it in the one PeopleSoft tab whenever the guide says to
  load the script.
- **When `wyss_guide` fails.** "Not reachable" or a dropped connection is often a blip: wait a
  minute and call it again, up to 3 times. Still failing: in a present run, repeat the message's
  one fix (token, VPN, plugin update) and stop; in a scheduled run or keepalive, print one line
  ("Wyss Apps not reachable; nothing keyed.") and stop. Refused for access: "You do not have the
  Costing Changes tool in Wyss Apps; ask Matthew Laubach." If the Wyss Apps tools are missing
  altogether, use the `wyss-setup` skill.
