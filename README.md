# IT Support Troubleshooting Toolkit

A practical first-line support toolkit: how I triage a ticket, work a Windows problem methodically, decide when to escalate, and write notes the next engineer can actually use.

> **Honesty note:** the sample tickets in this repository are fictional and written to demonstrate method. The approach reflects my real experience — extensive first-line troubleshooting for staff in the UK and abroad, CompTIA A+ Core 1 and Core 2 *training* completed (not yet certified), and an MSc in Cyber Security in progress at the University of Central Lancashire (to May 2027). I do not claim hands-on Active Directory, Intune or ServiceNow experience.

## Scenario
A small organisation's helpdesk gets the usual mix: a laptop that will not connect to Wi-Fi before a client call, Outlook stuck "Trying to connect", a printer queue jammed for a whole team, and one user reporting something that sounds like a phishing email. First-line support has to fix what it can quickly, protect the user from making things worse, and escalate the rest with evidence — not just forward the problem.

## Method
1. **Triage first, fix second.** Confirm who is affected, business impact, urgency, and whether it is one user or many. A single-user inconvenience and a team-wide outage get different priorities even if the symptoms look similar.
2. **Reproduce and isolate.** Can I see the fault? Is it the device, the account, the network, or the application? Change one variable at a time.
3. **Work the checklist.** Start with the boring causes — power, cables, restart, updates pending, storage full, wrong network — before reaching for advanced fixes.
4. **Document as I go.** Symptoms, checks done, results, and exact error messages. Good notes are what make an escalation useful and a repeat fault recognisable.
5. **Escalate with evidence.** If it is beyond first line, hand over impact, scope, what was tried, and what I suspect — see the escalation guide.
6. **Close the loop.** Confirm with the user that it works, explain what happened in plain English, and record the resolution so the next person benefits.

## Artefacts in this repository
| File | What it shows |
| --- | --- |
| [`windows-troubleshooting-checklist.md`](windows-troubleshooting-checklist.md) | Structured checks for common Windows faults: no power/boot, network, performance, application, printing and account issues |
| [`ticket-triage-template.md`](ticket-triage-template.md) | The questions I ask and fields I capture on every ticket, with priority guidance |
| [`escalation-guide.md`](escalation-guide.md) | When to escalate, to whom, and the handover note format |
| [`sample-tickets.csv`](sample-tickets.csv) | 12 fictional tickets showing triage, category, priority and resolution notes |
| [`diagnostic_summary.py`](diagnostic_summary.py) | Safe, read-only Python script that prints a paste-into-ticket system summary |
| [`sample-output.md`](sample-output.md) | Example output from the diagnostic script |

## What I learned
- The fastest fix is usually a good first five minutes: impact, scope and exact error text prevent most wasted effort.
- "It doesn't work" is a starting point, not a diagnosis. Users describe symptoms; my job is to turn them into testable faults.
- Security and support overlap constantly. A suspicious email, an unexpected MFA prompt or a "helpful" caller asking for a password is a support ticket *and* a security event — document it and escalate it as both.
- Writing the resolution down properly takes a minute and saves the next engineer twenty.

## How this maps to roles
- **IT Support / Service Desk Analyst:** triage, prioritisation, Windows troubleshooting, ticket quality, user communication.
- **SOC / Security Analyst (entry level):** recognising security-relevant tickets, preserving evidence, escalating with context.
- **GRC / IT Audit:** consistent process, documented decisions, and evidence that controls (e.g. incident handling) operate in practice.

## About me
Favour Gbubemi Atselefun — MSc Cyber Security, University of Central Lancashire (2027); BSc Software Engineering, Babcock University. Cybersecurity internship at Milaha, Qatar (Jan–Jun 2024), documenting and tracking 50+ security incidents. Based in Preston; open to Manchester and London.
