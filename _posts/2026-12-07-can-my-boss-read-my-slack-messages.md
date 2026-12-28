---
layout: post
title: "Can Your Boss Read Your Slack DMs? (2026 Export Rules)"
description: "Yes on Business+ and Enterprise with approved export; Free and Pro need legal process, consent, or a legal right. See what Slack admins can export."
date: 2026-12-07 09:00:00 +0100
categories: [Diode, Security]
tags: [Diode, Diode Collab, Slack, Privacy, Encryption, E2EE, Collaboration]
author: MNJR
image: assets/img/blog/can-my-boss-read-my-slack-messages.jpg
---

## Can Your Boss Read Your Slack DMs? What Admins Can Export (and What They Can't)

**Yes, on Business+ and Enterprise, once Slack has approved the export.** A workspace owner or an org owner can then download private channels and direct messages, including one-to-one DMs. The title "manager" does not grant that. An ordinary member cannot open a DM they are not in, and neither can a workspace admin. On Free and Pro, owners and admins export public channels as a routine action. An export of private channels and DMs is a separate application. [Slack's guide](https://slack.com/help/articles/204897248-Guide-to-Slack-import-and-export-tools) says Slack rejects it unless the owner shows valid legal process, the members' consent, or a requirement or right under applicable law.

This post is about the employer. Whether Slack the company can process message content is a different question, covered in [Can Slack read my messages?](/blog/can-slack-read-my-messages). The plan rules below are from that guide and from [Export your workspace data](https://slack.com/help/articles/201658943-Export-your-workspace-data). Want team chat with no admin DM export or vendor archive? [Try Diode Collab](/download/)—keys stay on your devices (paid plans from $2.50/user/mo yearly, $3 monthly).

## What an admin can see without exporting

Public channels are open to the company. Owners, admins, and members can join them and read the history, and owners and admins can download those messages on every plan.

Private channels and DMs stay inside the conversation. On Business+ and Enterprise, [channel management tools](https://slack.com/help/articles/360047512554-Use-channel-management-tools) let permitted owners and admins list channels they have not joined: member count, creator, created date, and latest activity. Slack says messages and files from private channels are not viewable there, and people allowed to manage private channels [do not see messages or files](https://slack.com/help/articles/360052445454-Manage-permissions-for-channel-management-tools) in those tools. On Business+, those private-channel actions require an approved export of all channels and conversations. When an owner renames, archives, adds members, or takes another listed action, Slack posts in the channel and names them.

DMs do not appear on that dashboard. The path to DM text is an export or, on Enterprise plans, the Discovery API.

## Which plans can export private channels and DMs

| Capability | Free | Pro | Business+ | Enterprise |
| --- | --- | --- | --- | --- |
| Public-channel messages and file links | Yes | Yes | Yes | Yes |
| Self-serve private channels, DMs, and Slackbot | No | No | After approval | After the tool is granted |
| One-time private and DM export | Apply. Legal test each time | Apply. Legal test, plus Free history limits | Included with self-serve | Included with self-serve |
| Weekly or monthly exports | No | No | After approval | No |
| One member's conversations | No | No | No | Yes. TXT includes files |
| Discovery API for eDiscovery and DLP | No | No | No | Yes |

**Free.** Public exports omit messages older than a year, and file links older than 90 days. An approved full export also omits data older than a year that was already deleted. Slack reviews each application on its own.

**Pro.** Same legal test, one application at a time. What comes back depends on when the workspace left Free, and it omits data older than a year that was deleted before the upgrade.

**Business+.** Owners apply for a self-serve JSON export of public channels, private channels, and DMs: messages and file links. The owner needs employment agreements and corporate policies in place, and each export has to be permitted by law. After approval, a weekly or monthly export covers only that interval. A separate CSV is a channel list for migration, not the messages.

**Enterprise.** These tools sit on Enterprise plans, including Enterprise Grid. Org owners ask Slack to enable them, then export everything, filter by type, member, or workspace, or export one person as JSON or TXT. TXT includes the files. JSON includes file links, and the Discovery API adds direct file downloads. Flagged content and reviewer comments are included when flagging is on.

The ZIP with DMs is the all-channels export. Slack's [guide to reading exports](https://slack.com/help/articles/220556107-How-to-read-Slack-data-exports) lists `dms.json`, `mpims.json` for group DMs, `groups.json` for private channels, a folder per conversation, and member records. A public-only ZIP omits those. It lists canvases shared in public channels. Canvas version history requires the all-conversations export.

In Slack Connect, file links from private shared channels and DMs are included when your own member shared the file. The other company's retention governs what its people sent. Free and Pro owners can also apply to export limited-access Salesforce channels. That request is separate from ordinary DMs.

## Who runs the export, and who is told

Slack's export article lists workspace owners on Free, Pro, and Business+, org owners and org admins on Enterprise, and the Export Admin system role. Admins can export public channels. The private-and-DM application is for workspace owners on Business+ and org owners on Enterprise. On Free, Pro, and Business+, the primary owner must approve it, and Slack's support team emails before the review.

The person who starts the export is emailed when the ZIP is ready. The guide says law and company policy limit how exports are used, and that the law may require the employer to tell staff. The steps describe that email to the requester. They do not describe a notice to the members whose DMs are in the file.

On Enterprise the action is also an audit-log event for org owners and the Audit Logs Admin role ([Audit logs in Slack](https://slack.com/help/articles/360000394286-Audit-logs-in-Slack)). The [action list](https://docs.slack.dev/reference/audit-logs-api/methods-actions-reference/) records `manual_export_started` for a standard or corporate export, plus completion, download, scheduled exports, and single-user exports. Corporate export is the log's name for the broader download.

## Discovery API, DLP, and legal holds

Enterprise org owners can keep a running copy through the [Discovery API](https://slack.com/help/articles/360002079527-A-guide-to-Slacks-Discovery-APIs). The primary org owner or an org owner requests it. Once it is on, every org owner can use it, and only for eDiscovery, archiving, and DLP.

eDiscovery apps are usually read-only. They copy messages and files into a warehouse the company can search, and Slack says members' day-to-day chat is unchanged. DLP apps can read and write. They scan for card numbers, government IDs, and secrets, and they can quarantine or remove content that breaks a company rule. Slack lists partners on that page. Partners differ in which fields they store.

The API can pull history back to the start of the org, including edits and deletions kept by retention or a legal hold: messages, files, canvases, lists, reactions, and Slackbot, as JSON. In Slack Connect it can read shared channels and DMs. Only your org's own messages and files can be edited or deleted through it.

[Legal holds](https://slack.com/help/articles/4401830811795-Create-and-manage-legal-holds) are also Enterprise, for the Legal Holds Admin role. A hold covers all of a member's conversations or only their DMs. Messages and files from everyone in that conversation are kept despite retention and despite edits or deletes. The company reads them from a JSON export or Discovery. Slack does not save a channel that is deleted while on hold. Holds also skip Slack Connect, Slack Sales Home notifications, emoji reactions, and snippet version history.

## Retention, and what delete leaves behind

Paid plans keep data for the life of the workspace unless an owner changes it. Free keeps 90 days or one year, then deletes older data on a rolling basis ([retention settings](https://slack.com/help/articles/203457187-Customize-data-retention-in-Slack)). The policy covers messages, files, canvases, and lists, including pinned items. Deletion runs daily. Owners can set message retention separately for public channels, private channels, and DMs.

Pro and Business+ can keep messages and save edits, keep messages without edit history, or delete on a custom timeline. Saving edits keeps the deletion record. An approved Business+ workspace can remove messages from channels and still export them. An approved Enterprise org can do that for channels and DMs, leaving the copy in JSON. A paid file setting can also keep hand-deleted files available to those exports and to Discovery, for the life of the workspace or a set number of days.

Data past the retention timer is gone. Deleting a channel permanently deletes its messages and revisions, and a legal hold does not save that channel. A copy already in an eDiscovery warehouse stays with that vendor. On paid plans, owners can let members shorten private-channel and DM history, and Business+ and Enterprise admins can set a channel's retention from the management tools. A hold still preserves the conversations it covers.

## What employees should assume

- Public channels are readable by anyone who can join, and exportable on every plan.
- Private channels and DMs are readable by the people in them, who can forward or screenshot. An admin outside the conversation has no in-app view.
- On Business+ and Enterprise, an approved export can pull that text. Discovery may already be archiving it, and a Business+ schedule can repeat weekly or monthly.
- On Free and Pro, the full export is an application Slack reviews against legal process, consent, or a legal right.
- The company chooses owners and who holds the Export Admin role. A manager may have neither.
- Saved edits, export retention, and legal holds keep a deleted message. Deleting the channel is the purge Slack describes.
- Whoever administers a company laptop or phone can inspect that device.

Slack the vendor is another reader, because ordinary Slack messages are not end-to-end encrypted. See [Is Slack end-to-end encrypted?](/blog/is-slack-end-to-end-encrypted) and [Can Slack read my messages?](/blog/can-slack-read-my-messages).

## When the employer needs the archive

Slack's guide names the jobs these tools exist for: a harassment or trade-secret investigation, a financial rule that requires an archive, a court order, and a former employee's GDPR access request. Business+ and Enterprise are the stronger product when the company needs that central history, plus legal holds, eDiscovery, or DLP, and when ticketing, CRM, and workflow apps need message content. [Diode Collab vs Slack](/blog/diode-collab-vs-slack) covers the trade. If a contract or a regulator requires a vendor archive, keep the tool that can produce one.

## How Diode Collab is different

[Diode Collab](https://collab.diode.io/) encrypts messages and files for the people in the conversation. Keys stay on members' devices. There is no server-side store of message content or of account PII. Signup is a username plus device keys. The [About](/about/) page describes the on-chain record as proofs of membership. Message bodies and files are not written there.

A Zone admin manages who can join, which role they have, and when they are removed. Removal stops later delivery to that member. There is no download of DMs the admin never joined, because there is no vendor copy. A person in the DM can read it. A person with the unlocked device can read what it holds. An organization that administers the laptop or phone can still inspect the device. A screenshot or a forward leaves the encryption when a person makes one.

Diode Collab does not publish ISO, SOC 2, or HIPAA certifications. A team that needs one of those certificates, or a searchable legal hold, should use a vendor that provides them. See the [encrypted Slack alternative](/blog/encrypted-slack-alternative) guide and the [self-custody Slack alternative](/blog/self-custody-slack-alternative).

## Pricing

On the [pricing page](/pricing/), each card is labeled /user/mo. The yearly column is the monthly price on annual billing.

| Plan | Monthly per user | Yearly per user / month |
| --- | --- | --- |
| **Group** | $3 | $2.50 |
| **Team** | $10 | $8.50 |
| **Business** | $15 | $12.50 |

Group is messaging, with private channels and an admin role. Team adds file collaboration, a sync policy, file backup, and markdown docs. Business adds secure equipment access and regional tunnels. End-to-end encryption is on every paid plan. None of them adds an admin download of other people's DMs.

## Frequently asked questions

### Can my manager read my Slack DMs?

They can read a DM they are in. An owner on Business+ or Enterprise can be approved to export the rest. On Free and Pro, Slack approves that export for legal process, consent, or a legal right.

### Will I be told if my DMs are exported?

The employer may have a legal duty to tell you. Slack emails the person who ran the export, and on Enterprise writes an audit-log event for owners. The guide does not describe a notice to the members in the file.

### Do deleted messages stay in an export?

On paid plans, often yes: history is kept by default, saving edits keeps the deletion, and an approved export or a legal hold can retain messages hidden in the product. Deleting the channel removes them, hold included.

### Which plan has a self-serve DM export?

Business+ and Enterprise. Free and Pro export public channels unless Slack approves a separate application under the legal test above.

### Can a Diode Collab admin export private messages?

A Zone admin manages membership. There is no server archive of DMs they never joined: keys stay on devices, and Diode does not store message content or account PII. A recipient, a screenshot, or a managed device can still reveal a message.

### Is Diode Collab a fit when the company needs eDiscovery?

Use Slack Enterprise, or another product built to archive chat, when a searchable record is a legal requirement. Diode Collab has no owner export and no Discovery API.

## Next steps

1. Read [pricing](/pricing/) for Group at $3, Team at $10, and Business at $15 per user each month.
2. [Download Diode Collab](/download/) and create a Zone with the people who should hold the keys.

<div class="story__buttons">
  <a href="/pricing/" class="btn" target="">View Pricing</a>
  <a href="/download/" class="btn" target="">Download Diode Collab</a>
</div>
