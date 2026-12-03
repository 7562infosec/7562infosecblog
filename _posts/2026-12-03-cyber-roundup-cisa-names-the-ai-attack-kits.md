---
layout: single
title: "Cyber Roundup: CISA Names the AI Attack Kits, NSA Moves the Quantum Clock"
date: 2026-12-03 07:00:00 -0500
categories: [roundup]
tags: [ai-security, iran, cisa-kev]
author_profile: true
---

**TL;DR:** CISA now names five AI attack frameworks hitting government networks, and Iran's CyberAv3ngers is rewriting PLC logic at US water utilities. Pull exposed OT off the internet, patch HFS, WP Rocket, and TeamCity, and decide who can kill an account after hours before the holiday freeze.

CISA put names on the AI attack tooling. Its advisory lists Artex, Cairn, CyberStrikeAI, HexStrike AI, and PentAGI behind incidents at federal, state, and critical infrastructure targets. Our last two roundups covered Bell Canada, the European Commission, and the Swiss intrusions. What's new: formal guidance and more government victims. Canada pulled its NEXCOL military export permit system offline after weeks of unauthorized activity. The UK is investigating a suspected AI-driven breach at the Department for Work and Pensions. Microsoft documented an ISP intrusion where CyberStrikeAI planted web shells on three peer servers in 13 minutes.

CISA's core finding matters more than the tool list. These frameworks bring no new techniques. They bring speed and scale against the same exposed services and weak credentials. The FBI's "Countershift" guidance gets the response right: decide in advance who can disable an account or isolate a host. If that authority waits on a ticket, a 13-minute intrusion finishes before triage starts.

Iran's CyberAv3ngers has moved past defacing HMIs. Unit 42 now sees the group pulling project files and deleting PLC logic across multiple vendors at US and UK water and energy operators. Its infrastructure ran a LiteLLM config talking to Claude. Every victim had a controller reachable from the internet. AI helps them find those devices faster. Removing the exposure takes your device off the list.

NSA told National Security System owners to accelerate post-quantum migration after frontier AI labs privately disclosed cryptographic findings. Anthropic published a quantum attack on the lattice math under ML-KEM and ML-DSA, and 21 reviewing cryptographers called it impractical. NSA, CISA, and the UK NCSC agree deployed crypto holds today. The pressure comes from harvest-now, decrypt-later. You can't migrate what you haven't inventoried, and most shops I've worked with can't name every place a signing key lives.

Docker Sandboxes CVE-2026-136998 extends last week's developer tooling thread. An updated agent kit could redirect injected API keys to an attacker without a new prompt. Upgrade to 0.55.0. An approval bound to a name instead of a hash is a standing grant.

The patch queue:
- Rejetto HFS CVE-2026-61500: KEV deadline is today. GreyNoise saw it used as a relay against Check Point management servers.
- WP Rocket CVE-2026-125812: exploited, fixed in 3.24.2.
- TeamCity CVE-2026-136858 (CVSS 9.1) and HPE Networking Central CVE-2026-137285 (CVSS 10.0).

**This week:** Run your external attack surface tool against your own IP space for PLCs, HMIs, and engineering workstations, and put anything you find behind a VPN today. Then write down who holds after-hours authority to disable accounts and isolate hosts, and test that call before the change freeze.
