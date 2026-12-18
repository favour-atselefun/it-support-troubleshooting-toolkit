# Windows troubleshooting checklist (first line)

Work top to bottom within the relevant section. Change one thing at a time, note the result, and stop when the fault is fixed — then confirm with the user.

## 0. Every ticket, first five minutes
- [ ] Who is affected — one user, a team, or everyone? Since when?
- [ ] Business impact: what can they not do, and is there a deadline?
- [ ] Exact error message / screenshot (ask the user to read it verbatim).
- [ ] What changed recently — updates, new software, moved desk, new password?
- [ ] Has it ever worked? Does it work for a colleague / on another device?
- [ ] Restart tried? (A full restart, not sleep/wake.)

## 1. No power / will not boot
- [ ] Charger connected, correct wattage, LED on the device/charger?
- [ ] Try a known-good socket and charger; remove docking station from the chain.
- [ ] Hold power button 15–30 seconds (drain residual power), then try again.
- [ ] External monitor connected? Display may be routed there (Win + P).
- [ ] BIOS/UEFI screen reachable? Note any beep codes or error text exactly.
- [ ] If data is at risk or hardware fault is suspected: stop, do not open the device, escalate with notes.

## 2. Network / Wi-Fi / internet
- [ ] Airplane mode off; Wi-Fi adapter enabled; correct network selected.
- [ ] Forget and rejoin the network; re-enter credentials carefully.
- [ ] Does another device work on the same network? Does this device work on a phone hotspot? (Isolates device vs network.)
- [ ] Wired option available? Test with a cable if possible.
- [ ] IP address assigned? (Settings → Network, or `ipconfig`.) A 169.254.x.x address means no DHCP lease.
- [ ] DNS test: can they reach a site by name vs not at all? Note results.
- [ ] VPN involved? Disconnect VPN and retest; check VPN client status/messages.
- [ ] Captive portal (hotel/café Wi-Fi) needs a browser sign-in page?

## 3. Slow performance
- [ ] Restart first — check uptime in Task Manager.
- [ ] Task Manager: CPU, memory, disk pinned? Which process?
- [ ] Storage nearly full? Check free space; clear obvious temp/recycle items with the user's agreement.
- [ ] Windows Update pending or mid-install? Let it finish, then restart.
- [ ] Too many startup apps? Note them; disable only with agreement/policy.
- [ ] Malware scan status current? Unexpected pop-ups or browser redirects → treat as security, escalate.
- [ ] Thermal: vents blocked, fan constantly loud? Note and escalate if hardware suspected.

## 4. Application faults (Office, browser, line-of-business)
- [ ] Exact error text and when it appears (launch, open file, save, send).
- [ ] One file/document or all? One user or everyone?
- [ ] Sign out/in of the app; check account shown is the user's work account.
- [ ] Updates pending for the app? Restart the app, then the device.
- [ ] Browser: try a private/incognito window (rules out cache/extensions); try a second browser.
- [ ] Outlook "Trying to connect": check network first, then cached mode/OST size indicators, then escalate with profile details — do not delete profiles on first line without guidance.
- [ ] Permissions error: confirm the user should have access and who owns the resource; route access requests through the proper approval path, never share credentials.

## 5. Printing
- [ ] Correct printer selected? Paper, toner, jam, error lights?
- [ ] Print queue stuck? Note the stuck job; clear only with care for other users' jobs.
- [ ] Test page from the device; can a colleague print to the same printer?
- [ ] Network printer: is it reachable/powered; has its IP or location changed?
- [ ] Driver recently changed? Note version; escalate rather than installing random drivers from the web.

## 6. Account / sign-in
- [ ] Caps Lock, keyboard layout, correct username/domain?
- [ ] Password recently changed — other devices still using the old one and locking the account?
- [ ] MFA prompt unexpected or not arriving? **Unexpected MFA prompts the user did not initiate = possible compromise: advise deny, document, escalate as security.**
- [ ] Locked out: follow the organisation's unlock/identity-verification process exactly; never bypass verification because the caller sounds convincing.
- [ ] Never ask for or accept a user's password. Ever.

## 7. Suspected phishing / security concern
- [ ] Tell the user: do not click further, do not reply, do not delete the message yet.
- [ ] Capture sender address, subject, time, and whether anything was clicked or credentials entered.
- [ ] If credentials were entered or an attachment ran: escalate immediately as a security incident, advise password change through official channels.
- [ ] Report through the organisation's phishing/reporting route and log the ticket with the facts.

## Closing every ticket
- [ ] User confirms the fix works (or agrees the workaround/next step).
- [ ] Resolution notes: cause, fix, anything to watch for.
- [ ] Category/priority accurate; link related tickets if it is a repeat.
- [ ] Plain-English summary to the user: what happened, what I did, what to do if it recurs.
