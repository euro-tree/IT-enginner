# Service Desk Analyst Use Case Manual

**Hybrid Technology Partners | Helpdesk Support Role | Autotask PSA**

*A practical, step-by-step guide showing how each responsibility of the role works in day-to-day service delivery.*

## 1. Purpose and How to Use This Guide

This manual turns the responsibilities of the Helpdesk Support role into clear, repeatable use cases. Each use case explains what triggers the work, who is involved, the steps to follow, what to do when things go wrong, and how to know the work was done well.

Use it as a training reference for new starters, a quality benchmark for team leads, and a quick refresher for experienced analysts.

**Note:** Timeframes, priority levels and escalation contacts shown in this guide are examples. Align them with the SLAs and procedures configured in your Autotask PSA environment.

## 2. Role Summary

The Helpdesk Support Analyst is the first point of contact for users of Hybrid Technology Partners IT platforms. The role covers five core areas:

| # | Responsibility | Use Case |
| --- | --- | --- |
| 1 | Initial helpdesk support, logging and timely resolution in Autotask PSA | UC-01 |
| 2 | Investigation, root cause diagnosis and resolution with users, staff and vendors | UC-02 |
| 3 | Ownership, progress monitoring and escalation | UC-03 |
| 4 | Consistent delivery of high-quality service to all clients | UC-04 |
| 5 | Assisting with hardware and software installs and upgrades | UC-05 |

**Support channels:** Remote assistance, telephone support, email/portal requests, and on-site visits where applicable.

## 3. UC-01: Provide Initial Helpdesk Support and Log All Calls in Autotask PSA

**Objective:** Ensure every user contact is captured, categorised and progressed to resolution within agreed timeframes.

**Trigger:** A user contacts the helpdesk by phone, email, portal or in person, or a monitoring alert creates an incident.

**Actors:** End user, Helpdesk Analyst. Supporting: Team Lead, Autotask PSA.

**Preconditions:**

- Analyst is logged into Autotask PSA and the phone/remote tools are available.
- Client and contact records are current in Autotask.

**Main flow:**

1. **Greet and identify.** Welcome the user, confirm their name, company and a callback number or email.
2. **Create or open the ticket.** Log a new ticket before troubleshooting begins. Never work an issue without a ticket.
3. **Capture the details.** Record the issue description, affected device or application, error messages, when it started, and the business impact.
4. **Categorise and prioritise.** Select the correct Issue Type, Sub-Issue Type, Queue and Priority based on impact and urgency.
5. **Attempt first-contact resolution.** Use known fixes, the knowledge base and previous similar tickets.
6. **Connect remotely if needed.** With the user’s consent, start a remote assistance session and note this in the ticket.
7. **Set expectations.** Tell the user what will happen next and when they can expect an update.
8. **Update and close.** Log all actions taken, confirm the user is satisfied, record time spent and set the correct resolution and status.

**Alternative flows:**

- *User cannot be reached:* Make and log at least two contact attempts, send a written follow-up and set the ticket to the appropriate waiting status.
- *Issue needs a site visit:* Log the reason, agree a time with the user and schedule the visit in Autotask.
- *Duplicate or related ticket exists:* Link the tickets and update the primary ticket.

**Outputs:** A complete ticket with accurate classification, clear notes, time entries and a documented resolution.

**Success criteria:**

- 100% of calls and requests have a ticket.
- Tickets are responded to and resolved within SLA.
- Notes are clear enough for another analyst to take over without calling the user.

## 4. UC-02: Investigate, Diagnose Root Cause and Resolve IT Issues

**Objective:** Fix the underlying cause of an issue rather than only the symptoms, working with users, colleagues and third-party vendors as needed.

**Trigger:** A ticket is not resolved by a known fix, or the same issue recurs.

**Actors:** End user, Helpdesk Analyst, other technical staff, third-party vendors (for example ISP, software or hardware suppliers).

**Main flow:**

1. **Define the problem.** Confirm what is happening, what should be happening, and what has changed recently.
2. **Gather evidence.** Check logs, event viewers, alerts, device status, recent changes and network connectivity.
3. **Isolate the scope.** Determine whether it affects one user, a group, a site or the whole client.
4. **Form and test hypotheses.** Work from the simplest and most likely cause to the most complex, changing one thing at a time.
5. **Apply the fix.** Implement the resolution, using change control where the fix has wider impact.
6. **Verify with the user.** Confirm the issue is resolved and normal work can continue.
7. **Document the root cause.** Record the cause, the fix and any preventive action in the ticket.
8. **Share knowledge.** Create or update a knowledge base article when the issue is likely to recur.

**Working with third-party vendors:**

- Log a vendor reference number in the ticket.
- Provide the vendor with the evidence already gathered to avoid repeated questions.
- Keep the user informed of vendor progress and chase at agreed intervals.

**Alternative flows:**

- *Root cause cannot be confirmed:* Apply a workaround, record it clearly and raise a problem ticket for further investigation.
- *Multiple users report the same fault:* Treat it as a potential major incident and escalate per UC-03.

**Success criteria:**

- Root cause is recorded on all non-trivial tickets.
- Repeat incidents trend down.
- Vendor engagement is tracked and does not stall.

## 5. UC-03: Take Ownership, Monitor Progress and Escalate

**Objective:** Make sure no ticket is left unattended and that issues beyond the analyst’s scope reach the right people quickly.

**Trigger:** A ticket approaches an SLA threshold, requires skills or authority beyond Level 1, or has high business impact.

**Actors:** Helpdesk Analyst, Team Lead, Level 2/3 engineers, Service Manager, client contact.

**Ownership principles:**

- The analyst who takes a ticket owns it until it is resolved or formally handed over.
- Handover is not complete until the receiving person accepts it and the ticket notes are updated.
- The user always has one named person to contact about their issue.

**Main flow:**

1. **Review your queue.** Check your open tickets and SLA timers at the start of each shift and regularly throughout the day.
2. **Update on a schedule.** Provide the user with progress updates at the agreed frequency, even if there is no change.
3. **Decide whether to escalate.** Escalate when the issue is outside your skills or access, SLA is at risk, impact is widening, or the user is a VIP or the issue is critical.
4. **Prepare the escalation.** Include a short summary, steps already taken, evidence collected, business impact, and the user’s availability.
5. **Hand over properly.** Assign the ticket in Autotask, notify the receiving engineer directly for urgent items, and note the escalation reason and time.
6. **Stay involved.** Follow progress, keep the user updated and verify the final resolution.
7. **Close the loop.** Confirm resolution with the user and complete the ticket.

**Example escalation tiers (adapt to your procedure):**

| Situation | Action |
| --- | --- |
| Complex technical fault beyond Level 1 | Escalate to Level 2 engineer via Autotask |
| Multiple users or sites affected | Notify Team Lead immediately and treat as a major incident |
| SLA breach risk | Inform Team Lead and update the client proactively |
| Security concern (for example suspected phishing or malware) | Follow the security incident procedure and notify the designated lead |
| Complaint or dissatisfied client | Inform Team Lead and Service Manager |

**Success criteria:**

- No ticket goes without an update beyond the agreed period.
- Escalations contain enough information that the receiving engineer does not need to start again.
- Few or no SLA breaches caused by delayed escalation.

## 6. UC-04: Deliver Consistent, High-Quality Service to All Clients

**Objective:** Give every client the same professional, reliable experience regardless of who handles the ticket.

**Trigger:** Every interaction with a client user.

**Service standards:**

- **Communication:** Be polite, clear and non-technical where possible. Avoid jargon and never blame the user.
- **Accuracy:** Log precise information and follow documented procedures.
- **Timeliness:** Respond and resolve within SLA and keep users informed.
- **Security:** Verify user identity before password resets or access changes, and protect client data.
- **Professionalism:** Represent Hybrid Technology Partners positively on every call, visit and email.

**Main flow:**

1. Follow the standard ticket and communication process for every client.
2. Apply client-specific notes and procedures held in Autotask (for example approvals, key contacts and known environments).
3. Use knowledge base articles and approved scripts for consistent answers.
4. At closure, confirm the outcome with the user and note any feedback.
5. Review customer satisfaction results and ticket audits with the Team Lead.
6. Act on feedback to improve notes, documentation and personal practice.

**Quality checklist for each ticket:**

- [ ] Correct client, contact and asset selected
- [ ] Clear title and detailed description
- [ ] Accurate category and priority
- [ ] Actions and time logged as work progresses
- [ ] User updated and resolution confirmed
- [ ] Knowledge article created or updated if applicable

**Success criteria:**

- Positive customer satisfaction scores.
- Passing ticket quality audits.
- Consistent adherence to documented processes across the team.

## 7. UC-05: Assist with Hardware and Software Installs and Upgrades

**Objective:** Support the agreed delivery of installs and upgrades on client sites with minimal disruption.

**Trigger:** An approved project or change request involving new or upgraded hardware, software or infrastructure.

**Actors:** Helpdesk Analyst, Project or Senior Engineer, client contact, vendors.

**Preconditions:**

- The plan is agreed and approved, including scope, schedule and rollback steps.
- Required equipment, licences and access are available.
- The client has been notified of timings and any expected downtime.

**Main flow:**

1. **Review the plan.** Understand your assigned tasks, timeline and dependencies before the work day.
2. **Prepare.** Check equipment, software versions, licences, drivers and documentation. Confirm backups exist where applicable.
3. **Notify.** Confirm timings with the client contact and inform affected users.
4. **Carry out the work.** Install or upgrade as directed, follow the build or change documentation and record deviations.
5. **Test.** Verify that devices, applications and connections work as expected, and complete the test checklist.
6. **Hand over to users.** Show users any changes that affect them and confirm they can work normally.
7. **Update documentation.** Record assets, configurations, serial numbers and settings in Autotask and relevant documentation.
8. **Close out.** Log time, complete tickets or project tasks and report any issues to the lead engineer.

**Alternative flows:**

- *Unexpected failure during upgrade:* Stop, follow the rollback plan, notify the lead engineer and update the client.
- *Out-of-scope request on site:* Do not agree to extra work informally. Raise a new ticket or request for approval.

**Success criteria:**

- Work completed on schedule with minimal user disruption.
- All assets and configurations are correctly documented.
- No unresolved post-install issues.

## 8. Appendix A: Ticket Note Template

Use a consistent structure so any analyst can pick up the ticket:

- **Issue:** What the user reported and the business impact.
- **Findings:** What was checked and what was discovered.
- **Actions taken:** Steps performed, in order, including remote sessions.
- **Current status:** Resolved, waiting on user, waiting on vendor, escalated.
- **Next step:** What happens next, who owns it and when.
- **Root cause and resolution:** Completed at closure.

## 9. Appendix B: Daily Helpdesk Routine

1. Check your Autotask queue and SLA timers.
2. Respond to new and urgent tickets first.
3. Update waiting tickets that are due for follow-up.
4. Review items nearing SLA breach with the Team Lead.
5. Log time and update notes throughout the day, not only at the end.
6. Hand over unresolved critical tickets clearly at shift end.

## 10. Appendix C: Key Terms

| Term | Meaning |
| --- | --- |
| PSA | Professional Services Automation. Autotask is the ticketing and service management platform. |
| SLA | Service Level Agreement. The agreed response and resolution targets. |
| First-contact resolution | Issue resolved during the first interaction with the user. |
| Root cause | The underlying reason an issue occurred. |
| Escalation | Transferring or raising an issue to a more senior or specialised resource. |
| Major incident | A high-impact issue affecting many users or critical services. |
