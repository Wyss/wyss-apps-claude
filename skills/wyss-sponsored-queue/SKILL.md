---
name: wyss-sponsored-queue
description: Clear the sponsored queue from chat - "clear the sponsored queue", "review the sponsored queue", "work the sponsored queues", "what is in the pending queue", "classify the new grants", "check the awarded grants", "which grants still need a funding source or funder type", "review the closed overrides", "do the Wyss overrides match GMAS". Shows the grants waiting on the Sponsored Queues page a batch at a time with the best guess for each blank (funder type from the sponsor, platform from the faculty member's other projects, the Wyss project the grant belongs to) and the reason; the person says "all yes" or what to change, and Claude saves the batch in one go. The Override Review queue shows closed grants whose Wyss overrides differ from or shadow GMAS, Wyss vs GMAS per line, and the person chooses Use GMAS or Keep override for each. Use for anything about the pending, awarded, missing data or override review queue of sponsored projects, or classifying grants.
---

# Sponsored queue

Call `list_sponsored_queue` straight away (no guide first) and follow the `how_to_present`
in its result. Save each confirmed batch with ONE `update_sponsored_queue_item` call
(`items`, `confirm: true`); its answer carries the next batch. The `wyss_guide` topic
`sponsored_queue` is a reference, only if something is unclear.

If a tool fails, its message says the one thing to do (token, VPN, access, plugin update):
repeat it and stop. If the Wyss Apps tools are missing altogether, use the `wyss-setup` skill.
