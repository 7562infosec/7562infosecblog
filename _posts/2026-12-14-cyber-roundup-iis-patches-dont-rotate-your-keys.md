---
layout: single
title: "Cyber Roundup: IIS Patches Don't Rotate Your Keys, and GitHub's Breach Started in an Editor"
date: 2026-12-14 07:00:00 -0500
categories: [roundup]
tags: [vulnerability, supply-chain, developer-tooling]
author_profile: true
---

**TL;DR:** Microsoft shipped another emergency IIS fix, and a patched server with leaked ASP.NET machine keys stays open to attackers. Rotate machine keys on every internet-facing IIS host, audit VS Code extensions on developer machines, and pull SAML off PAN-OS until the December 16 hotfixes land.

Following Thursday's NemesIIS coverage, the IIS story got worse. Microsoft pushed an out-of-band fix for CVE-2026-105519, a CVSS 8.1 path-equivalence bug already exploited as a zero-day. It hits apps using ASP.NET Forms authentication with config-based access rules on protected endpoints. Censys counts about 72,000 hosts in that configuration. The CISA KEV deadline passed yesterday.

The bigger problem is IIS2Bleed, which exposes ASP.NET machineKey values. Nobody has exploited it yet, but it chains toward RCE. Microsoft's guidance says to check whether machine keys leaked and rotate them. Read that twice. If an attacker pulled your machineKey before you patched, the patch changes nothing. They can still forge ViewState and auth tickets. I've watched teams close the ticket the moment the KB shows installed. That's a checkbox. The incident closes when the stolen secret stops working.

GitHub put numbers on its May breach. Attackers copied about 4,300 internal repositories, 500 more than first reported. The entry point was an employee's Nx Console extension for VS Code, which pulled a malicious auto-update. From there the attacker harvested secrets through workflows in 11 repos. GitHub replaced its Enterprise Server update signing key and paused production deploys for eight hours. TeamPCP claimed it and wants $50,000 for the data. This is a separate incident from the token thefts I covered November 30 and last week's HashiCorp CI compromise. Same pattern, though. Developer laptops and CI runners hold signing keys and deploy tokens, and almost nobody inventories editor extensions.

Palo Alto's CVE-2026-0342 is now under attack. It's an unauthenticated SAML signature validation flaw in PAN-OS, CVSS 8.3. Repeated hits reboot firewalls into maintenance mode, and attackers can make the firewall send requests to internal services. Only devices with an active SAML auth profile are exposed. Some hotfixes shipped December 9. The rest land December 16. KEV deadline is December 24.

Two quicker hits. F5 confirmed exploitation of CVE-2026-144435, an SSRF in its AI Guardrails and AI Red Team products. Your AI security tooling is attack surface too. And German and Ukrainian police took down Chaos ransomware and arrested four. Prosecutors confirm Chaos is the same crew as Royal and BlackSuit, with 670-plus victims. A rebrand is not a new actor. Track the TTPs.

Reports also say attackers breached two US Cyber Command networks. Sourcing is anonymous and nobody has named an actor, so I'm holding commentary until DoD confirms.

**This week:** Rotate ASP.NET machine keys on every internet-facing IIS server, patched or not. Pull a list of VS Code extensions across your developer fleet and disable auto-update for anything off your allowlist. On PAN-OS, swap SAML for an alternate auth profile on GlobalProtect and management interfaces until your hotfix is in.
