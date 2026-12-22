---
layout: single
title: "Cyber Roundup: Patched Edge Boxes Still Hold Intruders, and 1Password's Breach Began With a Coding Test"
date: 2026-12-21 07:00:00 -0500
categories: [roundup]
tags: [cisa-kev, supply-chain, ics]
author_profile: true
---

**TL;DR:** Cisco ASA/FTD, Barracuda ESG, PingAM and Mitel MiCollab are all under active exploitation, and 1Password's breach traced back to a fake recruiter's coding test. Hunt for persistence on edge devices back to October, and lock release tags to your release automation.

Four edge and identity products hit CISA's KEV catalog this week. Patching won't clean up any of them.

Cisco disclosed CVE-2026-131524, a 10.0 bug in the ASA and FTD VPN web server that gives an unauthenticated attacker root. Cisco saw exploitation in November. The fix shipped in the September hardening releases, which protects you from new attempts and does nothing about anyone who got in first. Four companion flaws hitting SSL VPN tunnel groups on LDAP, RADIUS or LOCAL auth need separate updates.

Barracuda has its third exploited ESG flaw since November. Attackers used CVE-2026-151754 to get root, delete logs and plant persistence. The November patches don't cover it, and Barracuda says patching won't undo the attacker's changes.

Add PingAM CVE-2026-133146, with no public fix and default self-registration as the exposure, plus all eight Mitel MiCollab flaws on a three-day KEV clock. SonicWall also reports suspected exploitation attempts against SMA 1000 (CVE-2026-152654). Restrict the management interface and block inbound SSH until you upgrade.

I've watched this play out too many times. The ticket closes when the version number changes. The intruder who landed three weeks earlier stays. Scope each of these as a compromise assessment.

**Following our December 14 mention of the November GitHub token thefts**, 1Password published its postmortem. A fake fintech recruiter ran a live coding challenge. The developer cloned a malicious repo onto a personal device, which opened SSH into their corporate Linux laptop. The attacker took a GitHub CLI OAuth token, found a hard-coded AWS key and GitHub App private keys, then pushed a malicious release tag that auto-deployed to production. 1Password rolled it back in 24 minutes. Their own gap list will look familiar: tokens usable from any network, deploy workflows gated looser than PR review, repo secrets readable from any branch. Redis disclosed the same pattern this week, with attackers abusing GitHub Actions to expose secrets.

**Following our December 3 report on CyberAv3ngers tampering with water utility PLCs**, Dragos has named the tooling. Turntag is two Python scripts, about 400 lines, likely LLM-assisted. It changed set values on roughly 300 internet-reachable Rockwell CompactLogix controllers. It needs no vulnerability and no credentials. It speaks the native protocol. Dragos tracks the operator as Struvite and ties the campaign to intrusions at more than 100 US water utilities. Reconnaissance resumed in late November.

**This week:**
1. Pull ASA/FTD and ESG logs back to October and hunt for planted files, new accounts and gaps in logging. A version check proves nothing.
2. Restrict `release/` tag creation to release automation and bind GitHub tokens to corporate network ranges.
3. Search Censys for your own PLC addresses before Struvite does.
