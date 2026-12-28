---
layout: single
title: "Cyber Roundup: Quiet Holidays Are for Families. Responders Got Eight ARTEX Reports in Seven Days"
date: 2026-12-28 07:00:00 -0500
categories: [roundup]
tags: [ai-security, nation-state, identity]
author_profile: true
---

**TL;DR:** Eight ARTEX reports landed between December 21 and 27, covering a hospital system, a SaaS vendor, chipmakers, banks and governments on three continents. The agents keep winning on missing MFA and exposed credentials. Close every password-only login before New Year's Eve.

Quiet holidays are for our families, not for incident responders. Check out the ARTEX reports from the last seven days alone.

| Date | Who reported it | What they found |
|---|---|---|
| Dec 21 | Okta | Chipmakers, US regulators, telecoms and media targeted across nine sectors |
| Dec 21 | Hunt.io | 130 US and European defense and aerospace firms on one operator's list: 42 tested, 26 with findings |
| Dec 21-22 | Ivanti | ITSM cloud pulled offline. Hundreds of customers reported attempts |
| Dec 23 | Microsoft | 19.25 million records exported from one financial institution in nine minutes, per the attacker's own log |
| Dec 23 | SOCRadar | 51 US government organizations probed or attacked. Code execution at three defense suppliers |
| Dec 23 | Australian government | At least 60 organizations targeted in recent weeks. The cyber security minister calls ARTEX "the principal vector" |
| Dec 23-25 | Orlando Health | IT systems offline since December 20, staff on paper through Christmas |
| Dec 27 | Singapore police and CSA | Recent breaches involved AI tools including ARTEX |

Read the dates with care. These are disclosures. Most of the intrusions behind them ran in the fall. Ivanti and Orlando Health were live fires this month.

**The scale:**
- **17,800** hosts tied to ARTEX on December 21, per SOCRadar.
- **3,577** ARTEX consoles exposed to the internet on December 23, per Censys data.
- **2, 8, 28:** confirmed ARTEX source IPs hitting VulnCheck's sensors in October, November and the first half of December.

**Now the number that should calm you down.** SOCRadar counted 51 government organizations probed or attacked. It lists one as compromised and two more with unauthorized access. In Okta's cases, every successful password login hit an account where policy didn't require MFA. ARTEX is loud, tireless and cheap. It wins where we left a door open.

Following our December 24 Ivanti coverage, Orlando Health is the case to watch. It began reloading Epic yesterday. It hasn't said how the attacker got in or whether patient data left. "ARTEX did it" is a tool name, not a root cause. Demand the entry point.

**Three non-ARTEX fires for tonight's on-call:**
- **Ansible Galaxy** is offline after a breach. Lava Security dates it to December 7. Verify every collection you pulled since then.
- **HaloPSA:** attacks began 12 hours after a public exploit. Self-hosted owners need 2.250.115.
- **PaperCut NG/MF:** zero-days under attack. Block internet access. Fixes 26.0.8 and 25.0.15 are due at 6 PM Eastern.

**Before New Year's Eve:**
1. Pull every account and app that can sign in with a password alone. Require MFA or disable it.
2. Rotate any API key, client secret or token that has touched a repo, ticket or mailbox.
3. Alert on one session that switches operating systems within seconds. Okta saw agents do it.
4. Give your on-call lead written authority to isolate a host without a callback.

Then send your responders home for a night. They've earned it.
