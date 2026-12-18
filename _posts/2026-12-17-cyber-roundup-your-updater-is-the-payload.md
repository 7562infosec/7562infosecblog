---
layout: single
title: "Cyber Roundup: Your Updater Is the Payload, and NemesIIS Learns to Spread"
date: 2026-12-17 07:00:00 -0500
categories: [roundup]
tags: [supply-chain, ai-security, vulnerability]
author_profile: true
---

**TL;DR:** Attackers used trusted update paths at DEUTZ, Mailbird and AI coding-agent config files to deliver malware, and NemesIIS now spreads on its own across 3,000+ organizations. Inventory every auto-updater and agent auto-run setting you own, and write down who can pull the plug before December 24.

Trusted update channels carried malware into hundreds of enterprises this week, with AI doing the typing.

**DEUTZ SerDia.** An agentic framework, likely built on ARTEX, breached the hosting behind DEUTZ's SerDia engine diagnostics updater and pushed an infostealer to more than 1,000 devices across hundreds of enterprises. Microsoft watched the operator ship seven versions of the collection script in 1 hour and 43 minutes. The payload takes browser passwords, SSH keys, cloud and npm credentials, and VPN configs. If SerDia runs on a shop-floor laptop in your environment, disable the updater, check Startup and Group Policy for persistence, and rotate every secret that laptop touched.

**Mailbird and AI Hulud.** Tampered Mailbird Next 4.38.2 installers shipped through official downloads and in-app updates. The vendor tells users who handle critical data to reinstall the OS. Air Security also reports a Shai-Hulud variant that plants session-start hooks and always-on rules in Claude Code, Gemini CLI and Cursor config files across 400+ GitHub repositories. It needs no exploit. The agent reads the file when the folder opens.

I've sat through plenty of vendor risk reviews that ask whether a supplier has a SOC 2 report. None asked who controls the update server. That question matters more now.

**NemesIIS spreads on its own.** Following our December 10 and 14 coverage of CVE-2026-142748, ESET now reports "NemesIIS Autohunt," a worm that scans random /16 blocks on ports 80 and 443 and exploits unpatched IIS hosts without an operator. Huntress counts 3,395 compromised servers across 3,066 organizations, up from about 400 servers a week ago. Ransomware crews have joined in. Trend Micro checked more than 50,000 assets and still lost partner portal credentials through one unpatched IIS server. One missed box is enough. Go find yours.

**vCenter.** An actor cloned the public PoC for CVE-2026-123903, stripped its safety checks, created an admin account named svcmon, and dumped vCenter's SSO directory along with Kerberos and SAML signing key material in about 69 seconds. CISA's KEV deadline is December 18. Patch, then treat those signing keys as burned if the appliance faced the internet. Same lesson as last week's IIS machine keys: a patch doesn't un-steal a secret.

**Holiday authority.** SANS ISC asked the right question: who can pull the plug on December 24? Most teams know how to isolate a host. They lack written authority to do it while the VP is on a plane.

**Action item:** Before Friday, list every auto-updater and AI agent auto-run setting in your fleet and disable the ones you can't vouch for. Then post one page to the on-call wiki naming who can take a revenue system offline, the trigger threshold, the backup contact, and how long to wait for a callback before acting.
