---
layout: single
title: "Cyber Roundup: 110 Major Incidents in December, Sorted by Critical Infrastructure Sector"
date: 2026-12-31 07:00:00 -0500
categories: [roundup]
tags: [critical-infrastructure, ai-security, data-breach]
author_profile: true
---

**TL;DR:** I counted 110 organizations with major cyber incidents disclosed in December, and solid public evidence ties four of them to ARTEX. Find your sector, then make sure you can name the entry point and the tool when your turn comes. Citrix Endpoint Management and SonicWall SMA 1000 owners have work to do today.

Government took the most hits in December. Finance and IT came next.

I sorted the month's named victims into CISA's 16 critical infrastructure sectors. To make the list, an organization needed lost operations, 100,000 or more people exposed, an SEC filing, stolen money, or stolen credentials or sensitive systems. The count is global, and it's a floor.

| Sector | Major incidents | ARTEX: strong evidence | ARTEX: possible | AI cited, no tool named |
|---|---|---|---|---|
| Government (includes schools) | 27 | 1 | 0 | 6 |
| Financial Services | 20 | 0 | 0 | 5 |
| Information Technology | 19 | 2 | 1 | 2 |
| Healthcare | 12 | 1 | 0 | 0 |
| Commercial Facilities | 6 | 0 | 0 | 1 |
| Critical Manufacturing | 6 | 0 | 1 | 0 |
| Energy | 6 | 0 | 0 | 0 |
| Food and Agriculture | 5 | 0 | 1 | 0 |
| Transportation | 4 | 0 | 0 | 0 |
| Communications | 2 | 0 | 0 | 0 |
| Emergency Services | 1 | 0 | 0 | 0 |
| Nuclear | 1 | 0 | 0 | 0 |
| Water | 1 | 0 | 0 | 0 |
| Chemical, Dams, Defense Industrial Base | 0 | 0 | 0 | 0 |
| **Total** | **110** | **4** | **3** | **14** |

Zero means I found no named victim. SOCRadar reported code execution at three defense suppliers and didn't name them.

**Most likely ARTEX:**
- **Named by the victim:** Orlando Health, Ivanti and Polish host cyber_Folks.
- **Attacker's own logs:** the US Justice Department's emergency alert system. Gambit Security found the evidence on an ARTEX server.
- **Possible:** Frappe Cloud says the tool was "similar to ARTEX." The crew claiming DoorDash says it used ARTEX. Microsoft calls the DEUTZ tooling a potential ARTEX derivative, with low confidence.

Infrawatch also counts 65 US government bodies hit through NemesIIS and says the actor likely used ARTEX. I left that campaign out of the table.

**AI, tool unknown:** Allstate, Principal, Greece's DIAS payment network, Wyoming, Maryland and Kansas lead this group. Don't write ARTEX in your report until somebody shows you logs.

The other 89 have no public AI evidence. Some of those victims will find it later. LG Energy Solution still lost 15 plants, and Orlen still lost fuel payments.

**ARTEX tally: 17 reports since December 21.** Monday's table had eight. New or missed: Unit 42, Rapid7, Lupovis, RED Security, Eye Security, Hudson Rock, Etugen, BI.ZONE and Elastic.

**Before the ball drops:**
1. **Citrix Endpoint Management:** attackers stole customer credentials on Christmas Eve through a bug on CISA's KEV list since November 18. Rotate every key, certificate and password stored there.
2. **SonicWall SMA 1000:** CISA confirms exploitation of CVE-2026-152654, and the federal deadline is today. Move to 12.4.3-04052 and check for compromise.
3. **Everyone:** pull 90 days of web, VPN and identity logs into storage an attacker can't reach. Without them, you'll be the next victim who can't name the entry point.
