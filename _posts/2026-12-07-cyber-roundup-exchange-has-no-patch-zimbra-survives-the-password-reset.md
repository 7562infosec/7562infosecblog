---
layout: single
title: "Cyber Roundup: Exchange Has No Patch, and Zimbra Survives the Password Reset"
date: 2026-12-07 07:00:00 -0500
categories: [roundup]
tags: [zero-day, cisa-kev, vulnerability]
author_profile: true
---

**TL;DR:** Attackers are exploiting an unpatched Exchange OWA zero-day and a Zimbra flaw that keeps them in a mailbox after the password reset. Confirm the Exchange mitigation is live on every server, audit Zimbra `loginAs` grants, and rotate every Azure APIM Classic secret this week.

Microsoft has no patch for CVE-2026-145693, an Exchange Server zero-day under active attack. A crafted email opened in Outlook Web Access runs JavaScript in the victim's session, and the attacker reads and sends mail as that user without an account on the server. Exchange Online is not affected. Exchange Subscription Edition gets the temporary mitigation Microsoft first shipped in May, delivered through the Emergency Mitigation Service. Exchange 2016 and 2019 get nothing. Microsoft calls them "permanently vulnerable."

Here is the trap. Admins who pulled that mitigation after the July update, or blocked its reapplication, are exposed today. A blocked mitigation does not come back on its own. I have watched teams disable a mitigation to close a help desk ticket about broken calendar printing and never revisit it. Check every server.

Zimbra has a quieter version of the same problem. Rapid7 disclosed nine flaws with public proof-of-concept code, and five have no fix. The worst, CVE-2026-137843, lets an attacker inside a mailbox grant `loginAs` rights to a local account they control. That grant survives password changes and session revocation, and it does not show in the Classic Delegates view. The standard compromised-account playbook (reset, revoke, close the ticket) leaves the attacker inside. Pull mailbox ACLs and remove any `loginAs` grant nobody can explain.

Backup and build infrastructure stayed in the crosshairs. Attackers are exploiting two Veeam Service Provider Console flaws patched in August, including CVE-2026-58073, which hands an unauthenticated attacker a managed agent's credentials. CISA added CVE-2026-87887 in the Acronis Backup plugin for cPanel/WHM and Plesk to KEV, the second exploited Acronis plugin bug since September. And following Thursday's note on JetBrains TeamCity CVE-2026-136858: attackers began exploiting it one day after disclosure. Attackers hit backups first because backups decide whether you pay. Four months of patch lag on a backup console is a decision someone made.

CISA also added Azure API Management Classic flaw CVE-2026-139934 (CVSS 9.8) to KEV. Microsoft fixed it server-side on November 19, so there is nothing to install. That is the dangerous part. The fix does not invalidate secrets an attacker already pulled. Teams will see "patched by vendor," mark the finding closed, and leave stolen keys valid.

One follow-up on last week's quantum story, with a real deadline attached. Starting March 15, 2027, Chrome will show a full-page warning on any site whose certificate chain includes an ECDSA P-256 CA key, intermediates included. That gives you 98 days. Checking the leaf certificate alone misses it.

**This week:**
1. Confirm the Exchange mitigation is active on every Subscription Edition server. Pull 2016 and 2019 OWA off the internet.
2. Audit Zimbra mailbox ACLs for unexplained `loginAs` grants.
3. Rotate every APIM Classic secret and the Key Vault secrets it references.
4. Patch Veeam SPC to 9.3.0.35057 and apply the Acronis plugin hotfix.
5. Inventory full certificate chains for P-256 CA keys.
