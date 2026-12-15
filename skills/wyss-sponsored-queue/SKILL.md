---
name: wyss-sponsored-queue
description: Clear the sponsored queue from chat - "clear the sponsored queue", "review the sponsored queue", "work the sponsored queues", "what is in the pending queue", "classify the new grants", "check the awarded grants", "which grants still need a funding source or funder type". Shows the grants waiting on the Sponsored Queues page in a review card with the best guess for each blank already selected (funder type from the sponsor, platform from the faculty member's other projects, the Wyss project the grant belongs to) and the reason; the person fixes what is wrong, clicks Save, and Claude saves those grants. Use for anything about the pending or awarded queue of sponsored projects, or classifying grants.
---

# Sponsored queue

The instructions for this live on the Wyss Apps server, so they are current and the same in
every assistant. Before listing the queue, call `wyss_guide` with topic `sponsored_queue` (once
per conversation) and follow it. Where it differs from anything else, including an older copy
or your memory, the guide wins.

If `wyss_guide` fails, its message says the one thing to do (token, VPN, access, plugin
update): repeat it and stop. If the Wyss Apps tools are missing altogether, use the
`wyss-setup` skill.

The review card comes from `wyss_guide(topic: "sponsored_queue_card")`, as the guide says.
