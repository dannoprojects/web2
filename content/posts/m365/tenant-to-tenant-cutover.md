---
title: "Tenant-to-Tenant Microsoft 365 Migration, Part 2: Sync, Cutover, and the Things That Broke"
date: 2026-03-10T09:00:00-07:00
description: "Syncing roughly 270 Teams sites, running delta passes up to cutover, cleaning up licenses, and fixing the Power Automate flows that broke when the tenant name changed."
draft: false
theme: default
hero: images/site/custom-hero.jpg
menu:
  sidebar:
    name: T2T Migration – Cutover
    identifier: t2t-migration-cutover
    parent: m365
    weight: 20
tags: ["Microsoft 365", "Tenant Migration", "Teams", "SharePoint Online", "ShareGate", "Power Automate", "Entra ID", "M&A"]
categories: ["Microsoft 365"]
---

## Overview

[Part 1](/posts/m365/tenant-to-tenant-planning/) covered inventory, cleanup, backup, and tool choices for folding our Microsoft 365 tenant into the parent company's tenant after an acquisition. This post covers execution: the initial content sync, keeping things current until cutover, and the cleanup afterward. That includes the class of breakage I didn't fully expect.

## 1. Initial Sync: Big, Boring, and Early

With the migration tool installed on a VM in the destination environment, I ran the **initial sync of roughly 270 Teams and their SharePoint sites**, plus the standalone sites.

What helped:

- **Batching by size.** Small Teams went in large batches. The handful of very large sites each got their own job, so one slow site didn't hold up everything else.
- **Running during off-hours.** Throttling is real on both tenants, and the source tenant still had to be usable.
- **Saving every job report.** Warnings about unsupported items, skipped files, and permission mapping showed up there first, and I needed them later.

Expect the initial sync to take far longer than the delta passes. That's the point: get the heavy copy out of the way well before cutover.

## 2. Remediate What You Pre-Staged

Before content can land, the destination objects have to exist: users, groups, Teams, and sites. Some of these had been pre-staged weeks earlier, and by sync time a few had drifted:

- Display names changed by destination naming policies
- Group owners missing because the user hadn't been licensed yet
- Sites created with default sharing settings stricter than the source

I worked through those before the delta passes. Fixing them after cutover means fixing them while users are watching.

## 3. Delta Syncs Up to Cutover

Between the initial copy and cutover, I ran **incremental (delta) syncs** on a schedule, tightening the interval as cutover approached. I also kept a short list of sites that were actively changing and synced those more often. On cutover night, the final delta was small and fast because most of the work had already been done.

The same pattern applied to mailboxes: pre-stage the bulk, run deltas, then a final pass after the MX change.

## 4. Cutover Day Checklist

My cutover runbook, condensed:

1. Freeze changes in the source: communicate it, and set sites to read-only where possible.
2. Run the final mailbox and content deltas.
3. Move the domain (remove from source, verify in destination), then update MX/SPF/DKIM/autodiscover.
4. Switch users' licenses and sign-in to the destination accounts.
5. Verify mail flow both ways with message traces.
6. Spot-check a set of Teams, private channels, and OneDrive accounts.
7. Send the "what changed for you" guide.

I kept the source tenant's backup running through the stabilization period. It was cheap insurance.

## 5. License and Directory Cleanup

After cutover, the destination directory needed tidying:

- **License cleanup.** Removing duplicate or leftover licenses from staging, and making sure contractors and shared mailboxes weren't consuming paid seats.
- **User properties.** Department, office, manager, and job title, so dynamic groups and the org chart worked.
- **Dynamic distribution lists.** Rebuilding the membership rules to use attributes that exist and are populated in the new tenant.

A generic Graph PowerShell check I used repeatedly to find licensed accounts that shouldn't be:

```powershell
Connect-MgGraph -Scopes 'User.Read.All'

Get-MgUser -All -Property DisplayName,UserPrincipalName,AccountEnabled,AssignedLicenses,UserType |
  Where-Object { $_.AssignedLicenses.Count -gt 0 -and (-not $_.AccountEnabled -or $_.UserType -eq 'Guest') } |
  Select-Object DisplayName, UserPrincipalName, AccountEnabled, UserType,
                @{n='Licenses';e={$_.AssignedLicenses.Count}}
```

## 6. The Breakage I Didn't See Coming: Tenant Names

Data migration tools move content. They don't rewrite the assumptions baked into automation.

A few weeks after cutover, a contracts **approval flow quietly stopped working**. The cause: the flow referenced SharePoint URLs and connections tied to the **old tenant name**. Since then I've seen the same pattern in:

- Power Automate flows with hard-coded site URLs or list GUIDs
- Approval flows whose connections were owned by a user in the old tenant
- A "create a Team" request flow that relied on group-creation permissions the destination tenant restricts
- Bookmarks, OneNote links, and Office documents with embedded links to old URLs

The fix for each flow was straightforward: re-point the site and list, re-create the connections under a service or owner account in the new tenant, and test. Finding them was the hard part. If I did this again, I would:

- Export the list of **every flow and its connections** before cutover (I had most of them from the planning phase; "most" wasn't enough)
- **Search flow definitions for the old tenant URL** immediately after cutover
- Assign every business-critical flow a **co-owner** who is not a single user

## 7. Conditional Access Surprises

Landing in a larger organization's tenant meant landing under its **Conditional Access policies**. A couple of staff working from countries outside the allowed list were blocked on day one. We handled these with time-boxed, documented exceptions approved by the destination security team. Make sure those users know about it *before* cutover.

## Lessons Learned

- **Front-load the heavy sync.** Make cutover night all about deltas.
- **Fix pre-staged objects before the deltas**, not after users arrive.
- **Automation is where T2T migrations fail quietly.** Inventory flows and connections, and search for the old tenant URL afterward.
- **You inherit the destination's security posture.** Review CA and device policies with real user scenarios beforehand.
- **Keep the source backup running** until the last "where did my file go?" ticket is closed.
