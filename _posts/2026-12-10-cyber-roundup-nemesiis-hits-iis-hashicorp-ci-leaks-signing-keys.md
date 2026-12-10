---
layout: single
title: "Cyber Roundup: NemesIIS Hits 400 Servers, HashiCorp's CI Leaks Signing Keys"
date: 2026-12-10 07:00:00 -0500
categories: [roundup]
tags: [zero-day, supply-chain, patch-tuesday]
author_profile: true
---

**TL;DR:** Attackers have code execution on hundreds of IIS servers through NemesIIS, and HashiCorp's release signing credentials may be in someone else's hands. Patch and restart every .NET Framework IIS box today, then pin your Terraform providers and pause auto-upgrades until HashiCorp finishes rotating keys.

NemesIIS is the patch that can't wait for your change window. CVE-2026-142748 (CVSS 9.8) gives an unauthenticated attacker code execution on classic ASP.NET apps on IIS with one crafted request. Microsoft fixed it in a record December Patch Tuesday of more than 1,300 flaws. Huntress counts about 400 compromised servers across 200 organizations. VulnCheck sees 2.2 million exposed IIS/ASP.NET hosts, including 111,000 Exchange servers. The bug lives in the .NET Framework runtime, so third-party apps built on it carry the exposure too. Huntress hands you a cheap hunt: the IIS worker spawning `vbc.exe` twice per request.

Following Monday's report on the Exchange OWA zero-day, CISA has added CVE-2026-145693 to KEV. On-prem Exchange owners now face two live bugs on one box.

Your security stack is the attack surface again. F5 confirmed exploitation of CVE-2026-145717, unauthenticated code execution in BIG-IP APM with a VDI profile. Cisco confirmed attacks on CVE-2026-131530, where a crafted email header yields root on Secure Email Gateway. Federal deadlines for both land Saturday. Ivanti's CVSS 10.0 ITSM flaw, CVE-2026-126124, drew attempts one day after the patch. I've watched teams patch laptops in 48 hours while the email gateway sat on a quarterly cycle because "it's an appliance."

HashiCorp owns the supply chain story. Attackers used two HashiCorp automation accounts to push secret-stealing branches to 12 repositories, including Vault and the AWS, Azure and Google Cloud Terraform providers. Nothing merged. In the Google provider repo, a malicious job still wrote release and signing credentials into downloadable workflow artifacts, and GitHub can't say who grabbed them. This extends our November 30 thread on stolen GitHub tokens at 1Password and SAP. The target has moved from developer accounts to the bots that ship releases.

Identity infrastructure took a hit too. CrowdStrike says an LLM-assisted attacker breached Apereo CAS at three logistics and insurance firms through a September SpEL injection bug that has no CVE. The haul: about 9,000 TOTP seeds plus SAML and JWT signing keys. A stolen seed generates valid MFA codes until you re-enroll. A password reset changes nothing.

Fortra revoked every Cobalt Strike license key after what it calls an AI-driven attack. Red teams need 4.13.1 before their next engagement.

One hunting note. The HashiCorp IOC 84.75.40[.]249 and the Apereo IOC 84.75.40[.]95 share a /24. That proves nothing on its own. Search for the range anyway.

**This week:**
1. Patch and restart every IIS server running .NET Framework apps. Hunt for `w3wp.exe` spawning `vbc.exe`.
2. Patch F5 APM and the Cisco SEG anti-spam engine (3.13.3-118) before Saturday.
3. Pin Terraform providers with lock files, pause auto-upgrades, and search logs for HashiCorp's IOCs.
4. Running Apereo CAS? Patch, re-enroll every TOTP seed, and rotate SAML and JWT signing keys.
