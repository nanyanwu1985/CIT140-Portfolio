# CIT-140 Final Briefing Transcript — Clockwork Archive of Orison Keep

**Presenter:** Nzubechi Anyanwu  
**Project:** Clockwork Archive of Orison Keep — Proposed Systems Design (Approach B)

---

### Slide 1: Problem & Scope
Hi, I’m Nzubechi Anyanwu, presenting my proposed systems design for the Clockwork Archive of Orison Keep. Right now, staff can send an archive request to a runner before checking the reference code or destination. Clerks copy paper slips into a spreadsheet using row numbers, with no required-field checks and messy free-text status updates. That wastes time looking for requests or fixing mistakes later, and we don’t have past speed or error numbers. This design covers intake at the desk through delivery to the keeper or return for clarification—not getting archive items, payments, or fixing machines.

### Slide 2: Proposed Final Design (Approach B)
I propose Approach B, a small request interface shown as a design plan, not a live or approved tool. In Step 1, the clerk logs the ID and six fields and checks the directory: CK-042 is East Records and CK-087 is West Records. Complete requests become Ready, and missing or mismatched ones go to Awaiting Clarification. In Step 2, corrections get added without erasing the old entry, and the clerk checks the directory again before Ready. In Step 3, the runner sees only delivery details—no requester contact—and sets status to In Delivery. In Step 4, the keeper confirms receipt to set Received, and Step 5 gives a desk continuity log if the system or register is down.

### Slide 3: Safeguards & Actual Finding
Here you can see safeguards K-01 through K-04 marked on the steps they protect. Pointing to K-01 in Step 1 and K-04a in Step 2: K-01 stops a request from becoming Ready until required fields and the directory match, and K-04a keeps old entries and forces a re-check after a correction. In Review 3 for E01 (Q-242), the request had unknown code CK-099 and a blank destination, so it stayed in Awaiting Clarification. After CK-042 and East Records were added, the old CK-099 note stayed in the history, and re-checking Step 1 moved it to Ready in this static design review.

### Slide 4: Transition & What Remains Untested
During transition, normal archive service has to keep running, the current directory stays the source of truth, and contact details stay at the desk. Implementation, training, and support are not approved yet, and we don’t have cost, time-saved numbers, vendor contracts, or automatic directory sync. Also, a static review cannot test live software speed, busy hours, or real human error rates. We still need to check directory updates, staff privacy habits, backup if a keeper is out, keyboard navigation and plain text in AT-06, and a live tabletop test with staff.

### Slide 5: Recommendation & Next Decision
I recommend Approach B with safeguards K-01 through K-04 for transition planning because it fits AR-01 through AR-06 and protects records and privacy. As the systems analyst, I’m proposing the design, not approving or launching it myself. Next, service lead Iona Venn will review this plan and open questions, and then the Archive Council decides if an operational change can go ahead. Thanks.