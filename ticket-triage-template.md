# Ticket triage template

Copy, paste, fill in. The goal: anyone picking this ticket up knows the impact, the facts, and what has already been tried — without ringing the user to ask the same questions again.

## Template

```text
Ticket ID:
Date/time logged:
Reported by: (name, team, contact)
Channel: (phone / email / walk-up / portal)

SUMMARY (one line, symptom not guess):
e.g. "Laptop connects to Wi-Fi but no internet since 09:10"

IMPACT
- Who is affected: (one user / team of N / site-wide)
- What they cannot do:
- Deadline or business event affected:
- Workaround available? (yes/no, what)

SYMPTOMS & FACTS
- Exact error message:
- Started when:
- Recent changes: (updates, password, desk move, new software)
- Works for others / on another device?
- Frequency: (constant / intermittent / once)

CHECKS DONE (with results)
1.
2.
3.

CATEGORY: (network / hardware / application / account / printing / security / access request / other)
PRIORITY: (P1–P4, see guide)
SECURITY RELEVANT? (yes/no — if yes, incident route followed?)
ASSIGNED TO / ESCALATED TO:
NEXT UPDATE DUE:
RESOLUTION (cause + fix + user confirmation):
```

## Priority guide

| Priority | Meaning | Examples | Response aim |
| --- | --- | --- | --- |
| **P1 — Critical** | Many users down or a core service unavailable; business stopped | Site network down, email down for all staff, suspected ransomware | Immediate; escalate now, update frequently |
| **P2 — High** | A team blocked, or one user with a hard deadline and no workaround | Finance team cannot access the finance system at month-end | Same day, ahead of routine queue |
| **P3 — Medium** | One user affected, workaround exists or no deadline pressure | Outlook slow, printer fault with another printer nearby | Normal queue, 1–2 business days |
| **P4 — Low** | Request, question, or cosmetic issue | Software install request, how-to question | Scheduled; batch where sensible |

Rules of thumb:
- Priority = impact × urgency, not how loudly it is reported — but always acknowledge fast and explain the queue honestly.
- Anything security-relevant (phishing clicked, unexpected MFA, lost device) jumps the queue and follows the incident route as well as the ticket.
- If scope grows ("actually the whole floor has this"), re-triage and raise priority; link the tickets rather than duplicating effort.

## Good ticket notes vs bad ticket notes

**Weak:** "Fixed laptop issue. User happy."

**Useful:** "User could join Wi-Fi but had 169.254.x.x address (no DHCP lease). Forgot/rejoined network — no change. Hotspot test worked, so device adapter OK. Colleague on same AP also affected → escalated to network team with AP location (Floor 2, near lift) and both MAC addresses. User working via hotspot meanwhile; update due 14:00."
