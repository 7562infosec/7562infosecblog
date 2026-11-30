---
layout: single
title: "Cyber Roundup: Stolen GitHub Tokens Open 1Password and SAP, Drupal's Patch Leaks"
date: 2026-11-30 07:00:00 -0500
categories: [roundup]
tags: [supply-chain, developer-tooling, vulnerability]
author_profile: true
---

**TL;DR:** Attackers walked into 1Password and SAP through employee GitHub access, and Drupal's first patch left a gap now under active exploitation. Audit every write token on your code platform this week and confirm Drupal sites run 10.6.23, 11.3.23 or 11.4.14 with update.php completed.

Your source code platform is the new front door. Two security-critical vendors proved it in the same week.

1Password disclosed that an attacker used a compromised employee GitHub account to push malicious code and pull customer records and internal source. The company says vaults stayed sealed. A day later SAP confirmed an incident after suspicious GitHub activity, and Der Spiegel reports the attackers used stolen employee tokens to copy and alter source code. Add Apiiro's finding that North Korea-linked PolinRider poisoned more than 7,600 GitHub repositories, and the pattern is clear. Adversaries want commit rights, not domain admin.

I've sat on enough incident bridges to know where this goes. The SOC watches Entra sign-ins and EDR alerts. Nobody watches the personal access token with org-wide scope and no expiration date. Those tokens live on laptops, in CI variables and in scripts nobody remembers writing. When one leaks, the attacker inherits a developer's trust in your build pipeline.

The consumer side taught the same lesson. Attackers compromised SoftwareOK's official download page and updater, so users who did everything right installed a Python RAT alongside Q-Dir and DesktopOK. "Only download from the vendor" stopped working as a control.

Drupal shows why "patched" is a claim you verify. Attackers are exploiting CVE-2026-136716, a site takeover flaw that slipped past the installer fix for CVE-2026-132165. Teams that closed the first ticket and moved on are exposed. Update to 10.6.23, 11.3.23 or 11.4.14, then run update.php. The code update alone doesn't finish the job.

Linux admins get homework too. NFS2ROOT (CVE-2026-99362) is a pre-auth heap overflow in the kernel NFS server, rated CVSS 9.8, reachable with one TCP connection to port 2049. If nfsd answers anything outside a trusted segment, firewall it today and patch the kernel this week.

Following last week's report on agent-driven intrusions at Bell Canada and the European Commission, Swiss authorities now confirm AI-assisted attacks breached four of five targets, including two critical infrastructure operators. Accenture separately ties exploitation of Mitel MiCollab zero-days, before Mitel published its advisory, to a suspected AI-assisted extortion crew. Your patch window used to be measured in weeks. Plan for hours.

Here's the action item. Pull your GitHub or GitLab org audit log for the past 30 days. Inventory every PAT and OAuth app with write access. Revoke anything without an expiration date, move to SSO-bound fine-grained tokens, and require signed commits on release branches. Then check your Drupal and NFS exposure before the holiday change freeze locks you out.
