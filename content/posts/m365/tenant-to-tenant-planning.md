---
title: "Tenant-to-Tenant Microsoft 365 Migration, Part 1: Planning and Tooling"
date: 2025-12-09T09:00:00-08:00
description: "What I did before moving a single mailbox in a post-acquisition Microsoft 365 tenant consolidation: inventory, cleanup, backup, tool choices, and picking a pilot."
draft: false
theme: default
hero: images/site/custom-hero.jpg
menu:
  sidebar:
    name: T2T Migration – Planning
    identifier: t2t-migration-planning
    parent: m365
    weight: 30
tags: ["Microsoft 365", "Tenant Migration", "Teams", "SharePoint Online", "Exchange Online", "ShareGate", "BitTitan", "M&A"]
categories: ["Microsoft 365"]
---

## Overview

A few months after finishing a Google Workspace to Exchange Online cutover, I got the next big project: our company had been acquired, and our Microsoft 365 tenant needed to fold into the parent company's tenant. Mailboxes, OneDrive, SharePoint sites, Teams, groups, distribution lists, and all the Power Automate flows that quietly depend on them.

A tenant-to-tenant (T2T) migration is mostly a planning and communication project with a data copy in the middle. This post covers the planning half. [Part 2](/posts/m365/tenant-to-tenant-cutover/) covers the sync and cutover.

## 1. Inventory Everything, Then Inventory It Again

You can't size a migration, pick tools, or build a schedule without knowing what exists. I gathered:

- **Users and licenses.** Who's active, who's a contractor, which licenses map to what in the destination.
- **Mailboxes.** User, shared, and resource mailboxes, sizes, archive status, and delegations.
- **Groups and Teams.** Microsoft 365 groups, Teams (including private and shared channels), security groups, and distribution lists.
- **SharePoint sites and OneDrive.** Size, item count, last activity, external sharing.
- **Guests.** Every B2B guest account and which Teams/sites they can reach.
- **Automation.** Power Automate flows, Forms, Planner plans, and anything with a connection tied to a user or tenant URL.
- **DNS and mail flow.** Domains, connectors, relays, and third-party services that send as our domain.

Most of this can come from the admin center usage reports plus a few Graph PowerShell exports. A generic example for Teams activity:

```powershell
Connect-MgGraph -Scopes 'Reports.Read.All'

# Teams activity for the last 180 days (CSV)
Get-MgReportTeamActivityDetail -Period 'D180' -OutFile .\teams-activity.csv

# SharePoint site usage (CSV)
Get-MgReportSharePointSiteUsageDetail -Period 'D180' -OutFile .\spo-site-usage.csv
```

> Tip: tenant report settings may hide user and site names by default. Turn concealment off temporarily (with approval) or your reports will be full of hashes.

## 2. Clean Up Before You Copy

Every stale object you migrate is something you'll have to explain and support in the new tenant. Before tool licensing was even finalized, I:

- **Removed stale guest users** who hadn't signed in for months
- **Offboarded departed staff** fully (licenses, mailboxes converted or removed)
- **Archived or deleted dead Teams and sites**, after checking with owners
- **Consolidated duplicate distribution lists**
- **Documented every Power Automate flow** with its owner, trigger, and connections

The activity reports made the cleanup conversations easy: "this Team hasn't had a message in 14 months" settles most debates.

## 3. Back Up the Source Tenant First

Microsoft's retention isn't a backup, and a migration is exactly the kind of event where something goes sideways. Before any migration tool touched production data, I set up a **third-party backup of the source tenant** (Exchange, OneDrive, SharePoint, Teams). If a sync overwrote something, or a site got deleted too early, I had an independent copy to restore from.

## 4. Pick Tools by Workload

No single tool did everything well for us, so I split by workload:

| Workload | Tool type | Notes |
|---|---|---|
| Mailboxes | Mailbox migration service (e.g., BitTitan MigrationWiz) | Pre-stage, then delta sync before cutover |
| SharePoint / Teams / OneDrive | Content migration tool (e.g., ShareGate) | Handles Teams channels, permissions, metadata |
| Backup / rollback | Third-party M365 backup (e.g., CloudAlly) | Independent copy of the source |

Microsoft also has native cross-tenant mailbox and OneDrive migration options. They're worth evaluating, but they come with licensing and prerequisite requirements. Check them against your timeline and the destination tenant's policies.

Running the content migration tool **on a VM inside the destination organization's environment** kept throughput up and avoided another layer of firewall and proxy surprises.

## 5. Agree on Identity and Naming Up Front

Most of the decisions that matter in a T2T are about the destination, not the source:

- **UPN and primary SMTP format** in the destination
- **How the source domain moves.** A domain can only be verified in one tenant at a time, so plan the remove-and-add window carefully.
- **Group and Team naming policies** in the destination, which may rename things on creation
- **Conditional Access and device policies** users will land in on day one
- **License mapping.** What each user gets, and who pays

These decisions belonged to the parent company's IT team as much as to me. I set up recurring migration meetings with them early and kept a shared decision log. It saved us from re-arguing the same questions every week.

## 6. Choose a Real Pilot

A pilot of IT-only accounts proves very little. I picked a **small set of real Teams and groups**: a mix of large and small, with private channels, guests, and at least one Power Automate dependency. Then I ran them end to end, including the user experience after cutover.

The pilot surfaced the issues that mattered:

- Private channel memberships that needed post-migration fixes
- Flows that pointed at the old tenant's SharePoint URLs
- Guests who needed to be re-invited from the destination tenant

## Lessons Learned

- **Inventory is the project.** The copy is the easy part.
- **Clean up first.** Migrating junk costs tool licenses, sync time, and support tickets.
- **Back up the source before the first sync.** You'll sleep better.
- **Make the destination decisions early, with the destination team.** Naming, identity, and policies drive everything else.
- **Pilot with real, messy data.** That's where the problems are.
