---
layout: single
title: "Cyber Roundup: Attackers Mint Their Own Keys Inside Your Entra Tenant"
date: 2026-12-24 07:00:00 -0500
categories: [roundup]
tags: [identity, cloud-security, zero-day]
author_profile: true
---

**TL;DR:** Attackers used credentials stolen from Ivanti's cloud service desk to plant their own app secrets in customer Entra tenants. Export your Entra logs today, then remove every app credential added since December 17 that nobody on your team can explain.

The cyber world is a dumpster fire, and the Christmas nightmares never stop. It's been back to back to back major incidents with round-the-clock response. My team is feeling it, and I've heard the same from others. Hackers are bored, and they've unwrapped shiny new ARTEX installs for Christmas to play with and cause havoc. When will it slow down?

Not this week. The latest mess has a nasty twist: rotating the stolen key leaves the attacker's new key in place.

**Ivanti.** Attackers reached a database of customer-supplied integration credentials, and Ivanti pulled its ITSM cloud offline Monday. Microsoft tracks the actor as Storm-3429 and says an agentic offensive framework ran the campaign. Ivanti named the tool: ARTEX. The actor signed in as the Ivanti integration, added secrets and certificates to other apps in the same tenants, then logged in with them. Some of those secrets run until December 2028. The actor also searched mailboxes for "password," "secret" and "VPN," so credentials sitting in email need rotation too.

The clock matters. Entra's free tier keeps sign-in and audit logs for seven days. Evidence from December 17 ages out today.

**Click and Dicker Data.** Huntress found stolen Click (formerly ClickDimensions) app secrets abused across 18 tenants. In one, the attacker added six new secrets to three apps. Attackers also breached the Microsoft partner environments at Australian distributor Dicker Data and got into several of the 62 tenancies it manages. They got past MFA with Temporary Access Passes, then created admin accounts. Both incidents list the same three IP ranges: 38.179.74[.]0/24, 149.126.93[.]0/24 and 154.64.155[.]0/24. I haven't seen either company link the two. Hunt for the ranges anyway. Microsoft's published Ivanti indicators don't include them, so run both lists.

**ScyllaDB.** An attacker stole credentials from an exposed build tool. ScyllaDB deleted them from Jenkins, and the attacker came back Saturday with the same credentials because the issuing services still accepted them. Eleven customers had data read. Deleting your copy of a secret revokes nothing. Kill it at the issuer.

Vendor risk questionnaires ask whether a supplier encrypts data at rest. Ask which of your credentials they hold and how fast you can revoke them. If nobody can answer in an hour, you have a compliance file and no control.

ARTEX changes the patch math too. Those medium-severity vulns with no public PoC, the ones we wrote off as needing a sophisticated attacker, are now within everyone's reach. "Medium, no known exploit" stopped being a reason to wait.

**Patch before you log off:**
- **ServiceNow CVE-2026-138442** (CVSS 9.3): unauthenticated code execution, exploited as a zero-day. ServiceNow updated hosted instances. Self-hosted owners patch their own, and the KEV deadline is tomorrow.
- **Trellix HX:** three critical flaws, with zero-day exploitation confirmed. Attackers took over the appliance that manages your endpoint agents. Check for compromise, then patch.
- **Quantum CatDV CVE-2026-156441** (CVSS 9.1): attackers create their own admin accounts. Move to 10.8.1 or take it offline. KEV deadline is December 26.
- **Windows SMB CVE-2026-126983:** no patch and no known exploitation. Require SMB encryption where you can.

**Before you leave today:**
1. Export Entra sign-in, audit and Graph activity logs from December 17 forward.
2. List every app credential, owner and permission added since then. Remove what nobody can explain.
3. Revoke every secret you gave Ivanti ITSM or Click at the issuer.
4. Disable Temporary Access Pass creation for anyone who doesn't need it this week.
