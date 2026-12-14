---
layout: post
title: "Secure Team Chat for Journalists: An Encrypted Slack Alternative for Newsrooms"
description: A newsroom needs encrypted team chat with keys on devices and no server holding the messages. Diode Collab is built for investigative teams.
date: 2026-12-14 09:00:00 +0100
categories: [Diode, Security]
tags: [Diode, Diode Collab, Slack, Privacy, Encryption, E2EE, Collaboration, Journalism]
author: MNJR
image: assets/img/blog/secure-team-chat-for-journalists.jpg
---

## Secure Team Chat for Journalists: An Encrypted Slack Alternative for Newsrooms

Secure team chat for journalists is a desk tool. An investigations team has to coordinate, pass drafts, and add a freelancer or a stringer for one story, and that record should not sit in a vendor's mailbox. The requirement is an encrypted Slack alternative for newsrooms. Messages and files are end-to-end encrypted. The keys stay on the devices of the people in the room. No server holds the message content. That is what secure messaging for a journalists' team has to do. [Diode Collab](https://collab.diode.io/) is built for that job. A Zone is the perimeter. Signup is a username plus device keys. Chat and files sit in one app. On the [pricing page](/pricing/), Group is $3/user/mo, Team is $10/user/mo, and Business is $15/user/mo.

## What the desk actually does in chat

**Story coordination.** The desk runs on short messages: who is calling whom, which document just landed, which line still needs a second source, when counsel should read the draft. That traffic is the story before it is a story. It belongs with the people on the story. A company-wide channel that sales, HR, and a parent company can open is the wrong room.

**Drafts and files.** Notes, transcripts, photo sets, and a draft that is not ready for the CMS move with the conversation. Group is messaging: admins upload files, and members can use them, but members cannot add files. Team is shared drafts: member file collaboration, a sync policy, backup against accidental deletion, and team markdown docs. See [Pricing and plans](https://app.docs.diode.io/docs/features/pricing-and-plans/) and [Secure file sharing](https://app.docs.diode.io/docs/using/secure-file-sharing/).

**Freelancers and stringers.** A stringer needs into one story, often for a week, and then out. A separate Zone for that story is the trust boundary. They join with a username, not a personal phone number, so a SIM registration is not the staff list. Removing them stops later messages. A copy already on their phone stays, which is why that phone was never in the desk's other rooms.

**People who are not engineers.** A contributor should install an app, pick a username, and enter a room an editor already created, without standing up a server, a database, or a VPN first.

## Two ways a chat log leaves the newsroom

**A legal process aimed at the vendor.** If the provider holds the messages, a valid demand has something to take. Slack's [data request policy](https://slack.com/trust/data-request/user-data-request-policy) says Slack discloses customer data under valid legal process and requires a warrant, or the local equivalent, for contents. It notifies the customer unless the law prohibits notice. The [overview](https://slack.com/trust/data-requests) counts messages, posts, files, and direct messages as content. With Enterprise Key Management, that production could be encrypted, depending on customer settings. Default Slack is still a vendor-held archive. [Slack's security write-up](https://slack.com/resources/why-use-slack/security-at-slack) says client traffic uses TLS and data at rest is encrypted with keys Slack stores. See [Is Slack end-to-end encrypted?](/blog/is-slack-end-to-end-encrypted) and [Can Slack read my messages?](/blog/can-slack-read-my-messages).

Diode Collab keeps keys on members' devices and does not store messages, files, or a profile of phone numbers and email addresses on a server. The [About](/about/) page describes the on-chain record as proofs of membership. Message bodies and files are not written there. A copy someone already exported, or a phone a court can reach, is still exposed. The vendor is not holding the desk's text.

**An export by the organization that owns the workspace.** On Slack, the newsroom is often the customer. [Slack's export guide](https://slack.com/help/articles/204897248-Guide-to-Slack-import-and-export-tools) is the map, and [Can your boss read your Slack DMs?](/blog/can-my-boss-read-my-slack-messages) walks the plans. On Business+ and Enterprise, once Slack has approved the export, an owner can download private channels and direct messages. On Free and Pro, public-channel export is routine. An export of private channels and DMs is a separate application, which Slack rejects unless the owner shows valid legal process, the members' consent, or a requirement or right under applicable law.

That tooling fits HR, a harassment inquiry, or a hold. An investigation that has to stay out of a company archive, a parent-company Discovery feed, or a later owner's ZIP needs a tool with no owner export. A freelancer in the company Slack sits inside the export. A Diode Collab admin sets membership and roles, and removal stops later delivery. There is no owner download of a direct message the admin never joined. People in the conversation can still read, screenshot, or forward it, and a managed laptop can still be inspected.

If counsel needs a searchable legal hold, eDiscovery, or a vendor certificate, keep the tool that provides them. Diode Collab does not publish ISO, SOC 2, HIPAA, or GDPR certifications. See the [encrypted Slack alternative](/blog/encrypted-slack-alternative) guide, the [self-custody Slack alternative](/blog/self-custody-slack-alternative), and [Diode Collab vs Slack](/blog/diode-collab-vs-slack).

## A device in the field, or at a border

End-to-end encryption keeps the vendor out of the text. It stops helping once someone has the unlocked device, because the local copy is on that device. Lock the screen. If the phone is taken, remove that member the same day so later messages stop, and treat what was already on the device as exposed. A border check is the same situation: the device you carry can be looked at. Before the trip:

- Leave one newsroom machine on, including a Linux or Raspberry Pi build from the [download page](/download/). Delivery waits if no device that holds the Zone is reachable. The [how it works](/how-it-works/) page describes relays that carry ciphertext so devices can find each other. The relay is not a backup of plaintext. On the same network, devices can direct-connect, as the [product page](/products/collab/) describes for people in one office.
- Put the traveler in that story's Zone only. A look at the phone reaches the history that phone had synced.
- On Team or Business, set file sync to download on demand so a thin link, or a handset, does not pull the whole archive. The [plans doc](https://app.docs.diode.io/docs/features/pricing-and-plans/) lists that option.
- Write down device recovery before anyone leaves. Diode cannot rebuild the chat from a vendor database.

These are logistics. A locked app does not defeat a lawful inspection of an unlocked phone.

## When another tool is the better choice

**Signal, for a source.** Use it for one reporter and one person who can install a messenger. Signal's [registration article](https://support.signal.org/hc/en-us/articles/360007318691-Register-a-phone-number) says the app uses your number. [Usernames](https://support.signal.org/hc/en-us/articles/6829998083994-Phone-Number-Privacy-and-Usernames-Deeper-Dive) hide that number from other people, and signup still requires one, aside from an Android beta covered in [Diode Collab vs Signal](/blog/diode-collab-vs-signal). Signal has no team drives and no story Zone a stringer leaves on Friday. Diode Collab signup without a phone number is in [Messaging App Without a Phone Number](/blog/messaging-app-without-a-phone-number).

**SecureDrop, for an anonymous tip.** [SecureDrop](https://docs.securedrop.org/en/stable/what_is_securedrop.html) is the Freedom of the Press Foundation's open-source submission system. The newsroom installs it and an unknown source sends documents over Tor. An anonymous source belongs there, not in a Zone of known colleagues. Journalist review, including an air-gapped viewing station, is a separate workflow. Diode Collab does not replace it. After a tip arrives, coordination among reporters is team chat.

**Slack, when the ecosystem is the requirement.** Stay if you depend on integrations, company-wide search, retention, exports, or eDiscovery, and you accept that Slack processes the workspace. A newsroom Slack can run the rest of the building. It is a weak system for the story that should not be in an owner export. See [Diode Collab vs Slack](/blog/diode-collab-vs-slack).

**Wire, for managed encryption, including calls.** Wire's [security page](https://wire.com/en/security) says messages, calls, and files are end-to-end encrypted and that only participants can decrypt them. Hosted Wire is a service Wire operates, and devices sync through it. On-premises exists and takes operations work. Diode Collab's published plans center on messaging, files, and remote access. See [Diode Collab vs Wire](/blog/diode-collab-vs-wire).

**Element, when you want federation or a server you run.** Synapse docs define [federation](https://element-hq.github.io/synapse/latest/federate.html) as users on different servers sharing a room, which requires those servers to reach yours. A homeserver still handles accounts, routing, media, and metadata. [Element Server Suite](https://element.io/en/server-suite) is the self-hosted and managed path. That is a different job from device-held keys with no chat server to install. See [Diode Collab vs Element](/blog/diode-collab-vs-element).

**Threema Work, for a Swiss messenger with calls.** [Threema Work](https://threema.com/en/products/work) is end-to-end encrypted chat for organizations, with voice and video, and no phone number required. The private key stays on the device. Threema's servers forward messages. Choose it when calls, a management cockpit, and delivery while someone is offline matter more than shared drafts and tunnels in the same app. See [Diode Collab vs Threema](/blog/diode-collab-vs-threema).

**Mattermost, when IT should run the server.** Mattermost's [architecture](https://docs.mattermost.com/deployment-guide/application-architecture) is clients talking to one server that stores messages, accounts, and files, self-hosted or on Mattermost Cloud. Integrations and compliance export exist because that server holds the history. Diode Collab has no matching dump of message bodies. See [Diode Collab vs Mattermost](/blog/diode-collab-vs-mattermost).

Field teams using the same Zone pattern can read [Secure Slack alternative for NGOs](/blog/secure-slack-alternative-for-ngos).

## Onboarding a contributor who is not technical

Do this before the stringer is on a plane. The steps follow Diode's docs.

1. Install from the [download page](/download/) on the editor's laptop, the contributor's phone, and one machine that stays in the newsroom. Create a username. Write down device recovery. Diode cannot rebuild history from a vendor database.
2. [Create a Zone](https://app.docs.diode.io/docs/using/create-a-zone/) for the story, from the plus on the Zone bar. The desk and a one-week crew should not share a room if the crew must be removable on Friday.
3. Invite a known person by account name. The [add-a-member](https://app.docs.diode.io/docs/using/add-a-team-member-or-additional-device/) doc says one existing member must be online, because the invite is not sitting in a vendor inbox. For several contributors, enable an [invite code](https://app.docs.diode.io/docs/using/invite-codes/), send it on a channel you already trust, and disable it after they join. While it is on, anyone with the code can enter.
4. Set [roles](https://app.docs.diode.io/docs/using/manage-team-member-roles/) before they see files. Someone In Moderation cannot see files, channels, or member direct messages. They can follow broadcast channels and message an Admin or the Owner. Confirm who they are, then give a normal role in that story's Zone only. People In Moderation are not billed. Remove someone under Zone settings, Team Members, to stop new access. A copy already on their phone remains.
5. On Team, use download-on-demand sync so a field phone pulls a file when someone opens it. Business adds secure equipment access and regional tunnels for an internal system. Chat does not require Business.

## Pricing

Pricing is per user per month. Each card on the [pricing page](/pricing/) is labeled /user/mo. The yearly column is the monthly price on annual billing.

| Plan | Monthly per user | Yearly per user / month |
| --- | --- | --- |
| **Group** | $3 | $2.50 |
| **Team** | $10 | $8.50 |
| **Business** | $15 | $12.50 |

Group is messaging, with private channels, an admin role, invitation codes, and private drives. Team adds member file collaboration, a sync policy, file backup, and markdown docs. Business adds secure equipment access and regional tunnels. Messages and files are end-to-end encrypted on every paid plan. There is no seat cap, and no admin download of other people's direct messages. Channel and link limits are on the pricing page. A new Zone can start on free Nomad, described in the [free plan article](/blog/free-slack-alternative). A newsroom belongs on a paid plan.

## Frequently Asked Questions

### What should journalists use for secure team chat?

A tool the operator cannot read, with a room per story and no phone number on the account. Diode Collab is that shape, at $3, $10, or $15 per user each month. Use Signal for a source, and SecureDrop for an anonymous tip.

### Can a newsroom Slack admin export an investigation?

On Business+ and Enterprise, an approved export can include private channels and direct messages. On Free and Pro, Slack reviews a full export against legal process, consent, or a legal right. See [Can your boss read your Slack DMs?](/blog/can-my-boss-read-my-slack-messages).

### Do freelancers need a phone number on Diode Collab?

They need a username and a device. Signal's default account is a phone number.

### What if a phone is seized or checked at a border?

Treat that phone's content as exposed and remove the member so later messages stop. Leave a newsroom machine on, and keep the traveler in the story Zone only.

### Is Diode Collab ISO, SOC 2, HIPAA, or GDPR certified?

No. It does not publish those certifications. Judge device-held keys, the lack of a vendor message store, and your own lost-device process.

## Next steps

Rooms alone can start on Group. Shared drafts want Team. Reaching an internal system wants Business.

1. Review [pricing](/pricing/) for Group ($3), Team ($10), and Business ($15) per user each month.
2. [Download Diode Collab](/download/) on the devices people will carry, plus one machine that stays in the newsroom.
3. Create a Zone for one story, invite the first usernames, turn off any invite code you no longer need, and remove a test member before a contributor is in the field.

<div class="story__buttons">
  <a href="/pricing/" class="btn" target="">View Pricing</a>
  <a href="/download/" class="btn" target="">Download Diode Collab</a>
</div>
