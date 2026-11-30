---
layout: post
title: "Diode Collab vs Threema (Threema Work): Which Encrypted Team Chat Fits Your Team?"
description: Compare Threema and Threema Work with Diode Collab for encrypted team chat without a phone number, including Swiss hosting, OnPrem, files, and private access.
date: 2026-11-30 09:00:00 +0100
categories: [Diode, Security]
tags: [Diode, Diode Collab, Threema, Encryption, E2EE, Privacy, Collaboration, Slack Alternative]
author: MNJR
image: assets/img/blog/diode-collab-vs-threema.jpg
---

## Diode Collab vs Threema (Threema Work): Which Encrypted Team Chat Fits Your Team?

Choose Threema, and for an organization choose [Threema Work](https://threema.com/en/products/work), when the team wants a mature Swiss end-to-end encrypted messenger: familiar apps, voice and video calls, a management cockpit, MDM rollout, and a self-hosted path in [Threema OnPrem](https://threema.com/en/products/onprem). Choose Diode Collab when the team wants messaging, file sharing, and ZTNA-style private access in one app, with keys on the devices, no phone number, no chat, files, accounts, or personal data on a Diode server, and no central chat server to install. Threema is the stronger dedicated messenger. Diode Collab is the closer fit when the workspace itself should stay off a vendor server.

Threema Work is already encrypted team chat, so a “Threema alternative for teams” or a “Threema Work vs” search comes down to the operating model: a Swiss server-routed messenger with an admin console, or a local-first workspace that also covers files and internal access. If Slack is the starting point, read the [encrypted Slack alternative](/blog/encrypted-slack-alternative) guide. For signup without a number, see [Messaging App Without a Phone Number](/blog/messaging-app-without-a-phone-number). Nearby comparisons: [Diode Collab vs Wire](/blog/diode-collab-vs-wire), [Diode Collab vs Signal](/blog/diode-collab-vs-signal), and [Diode Collab vs Element](/blog/diode-collab-vs-element).

## Diode Collab vs Threema at a Glance

| Category | Diode Collab | Threema / Threema Work |
| --- | --- | --- |
| Primary fit | Chat, files, and private access, with no vendor-held workspace | Swiss end-to-end encrypted messenger; Work for organizations |
| Architecture | Devices in Zones. No central chat server to self-host | Servers forward messages. OnPrem moves that stack onto your servers |
| Key custody | Keys stay on team devices | Private key on the device. Server stores the public key and assigns the ID |
| Chat | Encrypted team chat in Zones | End-to-end encrypted one-to-one and group chat |
| Calls | Plans center on messaging, files, and remote access | Voice, video, and group calls |
| Files | File collaboration on Team and Business | Media and documents in the messenger. SecureShare is listed as upcoming |
| Remote access | Equipment access and regional tunnels on Business | A messenger. Internal access is a separate tool |
| Identity | No phone number or email required | Random Threema ID. No phone number required. Work admins issue credentials |
| Hosting | No Diode server holding chat, files, accounts, or PII | Work: Threema’s servers in Switzerland. OnPrem: yours |
| Administration | Zone roles and membership | Management cockpit, ID revoke, MDM/EMM rollout |
| Membership | Blockchain proofs only. Messages and files stay off the chain | Threema IDs and the Work subscription |
| Pricing | Group $3, Team $10, Business $15 per user monthly. Yearly $2.50, $8.50, $12.50 | From CHF 3 per user per month. OnPrem on request |

## What Threema and Threema Work Actually Are

Threema is a paid secure messenger from Threema GmbH in Pfäffikon, Schwyz. The company’s [press portrait](https://threema.com/assets/8-press/press_text_portrait_en.pdf) says the app has been available since 2012 and the company was founded in 2014. The consumer app is a one-time purchase whose store price [varies by country](https://threema.com/en/pricing), so this article does not quote one figure.

[Threema Work](https://threema.com/en/products/work) is the hosted product for organizations. [Threema OnPrem](https://threema.com/en/products/onprem) is that product on servers you run. Threema says the app, console, and feature set are in essence the same. The [cryptography whitepaper](https://threema.com/assets/documents/threema-cryptography-whitepaper.pdf) (26 June 2026) describes an end-to-end layer the server cannot strip, plus a transport layer to the servers. The [Work security FAQ](https://threema.com/en/products/work) names NaCl, Curve25519, and XSalsa20, and says Threema supports perfect forward secrecy.

## Where Threema Wins

### Calls, audits, and a product people already know

The Work page describes group chats, voice and video calls, polls, an off-hours policy, and reactions. Diode Collab’s published plans center on messaging, files, and remote access.

Threema’s [audit FAQ](https://threema.com/en/faq/code-audit) lists a 2026 review of the mobile apps by Assured Security Consultants, a 2024 Cure53 review of the new desktop app, a 2023 analysis of the Ibex protocol by the University of Erlangen-Nuremberg, a 2020 Cure53 audit, and a 2019 audit by Münster University of Applied Sciences, plus a bug bounty. That list is a record of review.

In December 2022, Swiss broadcaster [SRF](https://www.srf.ch/news/wirtschaft/10-jahre-threema-threema-gruender-unsere-daten-gehen-niemanden-etwas-an) described Threema’s audience as concentrated in German-speaking Europe. The press portrait, citing March 2024, says more than 12 million people use the service, including about three million across 8,000 companies, authorities, schools, and organizations on Threema Work. Named examples include Mercedes-Benz Group, ADAC, and the Swiss federal administration. Threema publishes no separate DACH total, and this article has no newer official headcount.

### No phone number, and open-source clients

Threema’s [ID FAQ](https://threema.com/en/faq/threema-id) says identity does not depend on a phone number. The [whitepaper](https://threema.com/assets/documents/threema-cryptography-whitepaper.pdf) says the app creates the key pair on the device, the server stores the public key, and the server assigns a random eight-character ID from A–Z and 0–9. The private key stays on the device. [Linking a phone number or email is optional](https://threema.com/en/faq/privacy-protection). Without an ID export or a Threema Safe backup, Threema says the ID cannot be recovered from a phone number.

Work is still administered. The [administrator introduction](https://threema.com/docs/work/threema_work_admin_introduction_en.pdf) says an admin creates a username and password so someone can activate the app. Staff can join without a personal mobile number, and they still receive credentials. The [open-source page](https://threema.com/en/why-threema/open-source) publishes the Android, iOS, desktop, and web clients under AGPL-3.0. Android reproducible builds are described as experimental. A license check blocks new IDs in a self-compiled app. The chat server is not in that list.

### Swiss servers, a cockpit, OnPrem, and offline delivery

Threema says Work runs on its own servers in Switzerland, in a Zurich data center run by a colocation partner it describes as ISO 27001-certified, and it describes the service as GDPR-compliant.

The [management cockpit](https://threema.com/en/products/work/management-cockpit) is why many companies pick Work: add users, see who has not activated, revoke an ID when someone leaves, push settings, and read anonymized usage statistics. [Work’s support pages](https://threema.com/en/support/work) describe rollout by hand or through MDM/EMM (Android Enterprise and Apple Managed App Configuration), including Microsoft Intune. Professional customers can manage users through an API.

OnPrem is the self-hosted stack: your servers, air-gapped operation, and a closed system with no link to external messengers. Threema recommends it from 200 users, with a three-year minimum, priced on request (end-user licenses, a server license, and a setup fee). White-labeling is listed there. Work is recommended above 15 users, with a one-year minimum.

Threema’s Work FAQ says servers act as a switch and delete a message once it is delivered. The whitepaper says one-to-one media is deleted after download, and group media can remain for up to 14 days. Someone who is offline still gets the message later. On Diode Collab, delivery waits if no device that holds the Zone is reachable. SecureShare, browser-guest conferencing, EasyConnect, TrustCircles, and AiBridge are listed as upcoming, so they are outside this comparison.

## Where Diode Collab Wins

### Files and private access beside the chat

Threema moves files inside the conversation. Diode Collab’s [pricing page](/pricing/) splits the paid product the other way. Group is messaging. Team adds file collaboration, a sync policy, backup against accidental deletion, and team markdown docs. Business adds secure equipment access, regional tunnels, and custom endpoints. You still secure the devices and the system on the far side of a tunnel.

### No vendor copy, and no chat server to run

Chat, files, accounts, and PII do not sit on a Diode server. Keys stay on the devices in the Zone, so the team owns device protection and recovery. Threema’s servers store public keys, assign IDs, and hold undelivered ciphertext. Threema says those servers cannot read message contents.

A **Zone** is the perimeter for a team, a project, or a partner. The blockchain stores proofs of membership. Messages and files stay off the chain. Joining does not require a phone number, an email address, or a directory account, and there is no chat server to install. Teams that want that server in their own building should look at OnPrem, or at a Matrix homeserver as in [Diode Collab vs Element](/blog/diode-collab-vs-element). A new Zone can start on the free Nomad plan, described in the [free plan article](/blog/free-slack-alternative).

## Pricing Comparison

The yearly column is the monthly per-user price on annual billing.

| Plan | Monthly per user | Yearly per user / month |
| --- | ---: | ---: |
| **Group** | $3 | $2.50 |
| **Team** | $10 | $8.50 |
| **Business** | $15 | $12.50 |

Group is messaging. Team adds member file collaboration. Business adds secure equipment access and regional tunnels. Install from the [download page](/download/).

Threema’s [Work cost FAQ](https://threema.com/en/faq/work-costs) says licences start at CHF 3 per user per month. The [pricing page](https://threema.com/en/pricing) lists Core at 3 and Professional at 5 per user per month, and its CHF, EUR, and USD selector shows those same numerals. This article quotes the FAQ’s CHF 3. Core caps at 200 users, with stated availability of 99.5% and support within 24 hours. Professional drops the cap, adds Threema Broadcast, an administration API, and premium support, and lists 99.9% availability with a 6-hour response. Schools, NGOs, and other educational institutions can get terms from CHF 12 per user per year. OnPrem is quoted separately, and a free trial exists; confirm both on Threema’s site. Work’s minimum term on the comparison table is one year. OnPrem’s is three.

## When to Choose Threema

- You want a finished end-to-end encrypted messenger, including voice and video calls.
- The team is in the DACH region, or already uses Threema, and a familiar client matters.
- Reviewers want open-source clients and a public audit list.
- Admins need a cockpit: provision users, revoke an ID, push settings, and deploy with Intune or another MDM.
- Messages must arrive while the recipient is offline.
- You want Threema’s Swiss hosting, or you will run OnPrem, including an air-gapped network.
- A central switch that stores public keys and undelivered ciphertext is acceptable.

See also [Diode Collab vs Wire](/blog/diode-collab-vs-wire) and [Diode Collab vs Signal](/blog/diode-collab-vs-signal).

## When to Choose Diode Collab

- Chat, files, accounts, and PII must stay off a vendor server, and you do not want to run a chat server.
- Keys should stay on team devices, with membership as a Zone proof.
- A phone number or an email address should not be required.
- Encrypted files (Team or Business) or ZTNA-style access (Business) belong in the same app as chat.
- The group can own endpoints and recovery. If no device that holds the Zone is reachable, delivery waits.

Threema remains the stronger fit for calls, an MDM cockpit, a published audit list, and a client many people in Germany, Austria, and Switzerland already know.

## Frequently Asked Questions

### Is Threema end-to-end encrypted?

Threema says yes, for messages and calls. Private keys stay on devices. Servers still store public keys, assign IDs, and hold undelivered messages, and group media can remain for up to 14 days. See the [whitepaper](https://threema.com/assets/documents/threema-cryptography-whitepaper.pdf) and the [audit list](https://threema.com/en/faq/code-audit).

### Does Threema require a phone number?

No. The consumer app uses a random Threema ID, and linking a number or email is optional. Work also supports use without a phone number, and an admin still issues credentials. Diode Collab requires neither a phone number nor an email address. See [Messaging App Without a Phone Number](/blog/messaging-app-without-a-phone-number).

### How do the Threema products differ?

The consumer app is the paid personal messenger. Work is the hosted organization product, from CHF 3 per user per month, with the cockpit. OnPrem is that product on your servers, priced on request, with a three-year minimum and a closed network. Confirm the contract on [threema.com](https://threema.com/en/products/work).

### Does Diode Collab store chat on a server?

No. Chat, files, accounts, and PII stay off a Diode server. Keys stay on team devices, and the blockchain holds membership proofs, not the conversation. Plan for a lost device.

### Which fits a Threema alternative for teams, or an encrypted Slack alternative?

Choose Threema Work for calls, MDM, and optional self-hosting. Choose Diode Collab for chat, files, and private access without a central chat server or a phone number. Neither reproduces Slack’s app directory. Start with the [encrypted Slack alternative](/blog/encrypted-slack-alternative) guide.

### Is Diode Collab ISO, SOC 2, HIPAA, or GDPR certified?

No. It does not publish those certifications. Threema’s statements about Swiss hosting and GDPR describe Threema’s service.

### Can Threema Work keep a server copy for e-discovery?

Threema deletes delivered messages from its servers and keeps contents end-to-end encrypted, which is a poor match for a plaintext export. Confirm the current behavior with Threema if retention is a requirement.

## Try Diode Collab

For a Swiss messenger with calls, a cockpit, and OnPrem, use Threema’s [pricing page](https://threema.com/en/pricing) and [Work pages](https://threema.com/en/products/work). For device-held keys, Zones, encrypted files, and ZTNA-style access in one app, review [Diode Collab pricing](/pricing/) and [download Diode Collab](/download/).

<div class="story__buttons">
  <a href="/pricing/" class="btn" target="">View Pricing</a>
  <a href="/download/" class="btn" target="">Download Diode Collab</a>
</div>
