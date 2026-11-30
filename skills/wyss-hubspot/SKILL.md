---
name: wyss-hubspot
description: Work in the Wyss HubSpot account through Wyss Apps - "log a note on Jane Doe's contact about today's call", "find everyone at Moderna in HubSpot", "create a deal for the Ingber licensing talk", "which BD deals have gone quiet", "add these 12 people to the Gala list", "make me a follow-up task for Friday", "update the company's industry". Reads and changes contacts, companies, deals, tickets, notes, calls, meetings, tasks, lists, properties and marketing through the hubspot_read and hubspot_write tools, with Wyss Apps' own HubSpot key. Use for anything in HubSpot.
---

# HubSpot

The instructions for this live on the Wyss Apps server, so they are current and the same in
every assistant. Before the first HubSpot call, call `wyss_guide` with topic `hubspot` (once
per conversation) and follow it. Where it differs from anything else, including an older copy
or your memory, the guide wins.

If `wyss_guide` fails, its message says the one thing to do (token, VPN, access, plugin
update): repeat it and stop. If the Wyss Apps tools are missing altogether, use the
`wyss-setup` skill.

No `hubspot_read` / `hubspot_write` among your tools, or the guide is refused for access:
"HubSpot through Claude needs the HubSpot for Claude tool in Wyss Apps; ask Matthew Laubach for
it." Stop.
