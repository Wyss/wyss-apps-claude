---
name: wyss-job-postings
description: Fill or check a Wyss job posting in SmartRecruiters (Careers@Harvard) - "post this job", "fill the SmartRecruiters posting for the Procurement Assistant", "here is the APEX position request, set up the job ad", "check posting 004562SR against the SOP", "is this ad ready for review", "fix the in-person line on 004353SR". Takes the APEX position request (PDF, file path or pasted text), opens the job in the person's own Chrome (Claude in Chrome), writes the four Job Ad sections to the Wyss posting SOP, sets the Job Details fields and the hiring team, saves without publishing, checks the result line by line and, on the person's go, sets Ready for Review and sends it to the recruiter for approval. Use for anything about a SmartRecruiters job posting, job ad, requisition or the posting SOP.
---

# Job postings (SmartRecruiters)

The instructions for this live on the Wyss Apps server, so they are current and the same for
everyone. Before opening SmartRecruiters, call `wyss_guide` with topic `job_postings` (once per
conversation) and follow it. Where it differs from anything else, including an older copy of
the SOP or your memory, the guide wins.

What stays on this computer:

- **The position request.** When the person attaches the PDF or gives a file path, read the
  whole file yourself before the first browser step. The request never goes to Wyss Apps.
- **The browser.** This runs in the person's own Chrome through Claude in Chrome, where they
  are signed in to SmartRecruiters. Do not use another browser tool for it.

If `wyss_guide` fails, its message says the one thing to do (token, VPN, access, plugin
update): repeat it and stop. If the Wyss Apps tools are missing altogether, use the
`wyss-setup` skill. Refused for access: "Job postings are set up for the HR team in Wyss Apps;
ask Matthew Laubach." Stop.
