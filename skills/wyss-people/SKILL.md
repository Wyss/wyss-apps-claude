---
name: wyss-people
description: Look up one Wyss person and get everything Wyss Apps knows about them, read the way the asker works - HR (appointment, job, union, who they report to, costing and the grants it pays from, funding that runs out before the appointment, costing-change requests) or sponsored research (the grants they are named on vs the grants charged, effort, related projects). "who is Jane Doe", "look up Don Ingber", "when does his appointment end", "who does she report to", "is he a supervisor", "what union is she in", "how is Rebecca Perelman costed", "which grants pay for her", "when does her funding run out", "does her costing need to move", "has her costing changed", "what effort does he have on the R01", "is she charged to the grants she is named on", "what is Christina Lewis working on", "what's the HUID for ...". Presents it as one person card. Use whenever someone asks about a specific person at the Wyss; for "who works on <topic>" use wyss-projects (search_people) instead.
---

# Wyss people (one person, everything)

The instructions for this live on the Wyss Apps server, so they are current and the same in
every assistant. Before the first person card, call `wyss_guide` with topic `people` (once per
conversation) and follow it. Where it differs from anything else, including an older copy or
your memory, the guide wins.

If `wyss_guide` fails, its message says the one thing to do (token, VPN, access, plugin
update): repeat it and stop. If the Wyss Apps tools are missing altogether, use the
`wyss-setup` skill.
