---
layout: single
title: "Cyber Roundup: AI Agents Find the Zero-Days, Your Vendors Hand Over the Keys"
date: 2026-11-23 07:00:00 -0500
categories: [roundup]
tags: [ai-security, supply-chain, zero-day]
author_profile: true
---

**TL;DR:** Attackers now point autonomous AI agents at your applications and walk in through your vendors' credentials. Patch vCenter and BIG-IP this week, then inventory every credential a third party holds in your environment and rotate the ones nobody owns.

Autonomous AI attack tooling moved from research demo to working toolkit this week. In August I wrote about the first near-autonomous AI intrusion against a government target. Three months later, Amazon reports a China-linked actor ran the open-source Cairn pentesting framework to find a zero-day in MONAI Label, a medical imaging application, and take over the server. Bell Canada says an "agentic" attacker stole enterprise customer data on November 17. The European Commission pulled services offline to contain an AI-assisted attack. Symantec watched attackers fire 41 AI-written PowerShell modules in about three minutes against an African stock exchange.

Three minutes. Count the steps between your EDR alert and a human making a containment call. If that path runs past 15 minutes, the agent finishes before your ticket gets assigned. Automated containment for high-confidence detections is now a baseline requirement.

The second pattern is the vendor. N-able confirmed attackers breached one of its servers and knocked Mail Assure and SpamExperts offline worldwide, with possible credential theft. Attackers used stolen credentials to breach Rackspace Spot and read Kubernetes secrets in customer clusters. JPMorgan Chase, Visa, and Mastercard all pointed at third-party providers after the n0n extortion crew leaked customer data. KPMG Canada confirmed an outsider accessed client tax files. I've run vendor-risk programs in financial services. The annual questionnaire never catches this. Knowing which secrets each vendor holds, and rotating them the day that vendor discloses, does.

Microsoft also confirmed attackers exploited a flaw in Entra Connect Health to pull administrator email addresses and tenant configuration. That is target selection for the next phishing wave against your admins.

On patching, Broadcom fixed a vCenter authentication bypass that a China-nexus group Dark Reading calls "Armory Castle" has exploited since September. This is a different bug from the vCenter traversal flaw we covered in August. The lesson repeats: nation-states treat vCenter as a priority target. F5 shipped emergency fixes for five critical BIG-IP flaws, and researchers disclosed NGINX2Root, five unauthenticated RCE bugs in NGINX Open Source and NGINX Plus.

The FBI is investigating an apparent breach of the National Crime Information Center, its second reported compromise in two months. If the agency running the national criminal justice database can't hold its perimeter, retire the "we're too small to be a target" argument.

Your move this week: patch vCenter, BIG-IP, and NGINX, then hunt vCenter logs back to September 1. Next, export every service account, API key, and OAuth grant held by a third party. Any credential without a named owner and a rotation date gets rotated before Friday.
