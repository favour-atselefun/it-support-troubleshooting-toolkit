# Escalation guide

Escalating well is a skill, not a failure. First line's job is to fix what it safely can, protect the user and the data, and hand over everything else with enough evidence that second line can start where I stopped.

## Escalate when…
- The fault needs admin rights, server/network changes, or access I do not hold.
- Hardware failure is suspected (no power after basic checks, disk errors, physical damage, swelling battery — battery issues are a safety issue: stop using, escalate immediately).
- Scope is bigger than one user: multiple reports, a shared service, a whole site.
- It is security-relevant: phishing clicked, credentials entered, unexpected MFA prompts, malware signs, lost/stolen device, suspicious caller asking for passwords or remote access.
- Data loss is possible: deleted files, failing drive, mailbox problems. Stop actions that could overwrite evidence or data.
- I have worked the checklist, isolated the fault as far as first line can, and the next step needs specialist tools or vendor support.
- The user is vulnerable, distressed, or the business impact is escalating — involve a lead early rather than struggling alone.

## Do not…
- Keep guessing for hours while the user waits. Time-box first-line effort; escalate with notes.
- Install software or drivers from random websites, disable security tools "to test", or share credentials.
- Promise timescales on behalf of another team. Give the user the next update time instead.
- Close a ticket as "escalated" with no handover note.

## Handover note format

```text
ESCALATION — Ticket [ID], Priority [P1–P4]
Impact: who/what is affected, deadline, workaround in place.
Symptoms: exact errors, start time, frequency, scope checks.
Isolation done: device vs account vs network vs application — evidence for each.
Checks tried (with results):
Suspected cause / what I need from you:
User contact + availability:
Security relevance: (none / details + incident reference)
Attachments: screenshots, diagnostic summary, logs the user agreed to share.
Next update promised to user: [time]
```

## Who gets what (typical routing)

| Issue | Route to |
| --- | --- |
| Network, Wi-Fi infrastructure, VPN service | Network / infrastructure team |
| Account lockouts beyond process, permissions design | Identity / systems admin (via approved process) |
| Hardware warranty, dead device, battery safety | Hardware / asset team or vendor |
| Suspected compromise, phishing, malware | Security team / incident response — immediately |
| Line-of-business application errors | Application owner / vendor support |
| Repeated same fault for many users | Problem management: link tickets, flag the pattern |

## After escalating
- Tell the user what happens next and when they will hear an update — then make sure the update happens.
- Stay the user's point of contact until the receiving team picks it up.
- When it resolves, record the cause in the ticket. Patterns across tickets are how recurring faults get fixed properly.
