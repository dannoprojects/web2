---
title: "Retiring a Small Office File Server: Moving Shares to SharePoint Online"
date: 2025-05-20T09:00:00-07:00
description: "How I moved a satellite office's mapped drives into SharePoint Online, what I cleaned up first, and the one thing that broke that nobody thinks about: the copier."
draft: false
theme: default
hero: images/site/custom-hero.jpg
menu:
  sidebar:
    name: File Shares to SharePoint
    identifier: file-shares-to-sharepoint
    parent: m365
    weight: 50
tags: ["Microsoft 365", "SharePoint Online", "OneDrive", "Migration", "PowerShell", "File Server"]
categories: ["Microsoft 365"]
---

## Overview

When I took over IT for a small engineering company, one of the first things on my list was the office file server. Departments used mapped drives for daily work, but the data sat on the same box as a domain controller, behind an aging DSL line, with no versioning and only one copy. Remote staff got to it over VPN and hated it.

Microsoft 365 was already licensed, so SharePoint Online was the obvious place to move to. Copying the files wasn't the hard part. What took the work was deciding what deserved to move, flattening years of permission sprawl, and finding the devices and workflows that quietly depended on a UNC path.

This is the order I'd follow again.

## 1. Run a Readiness Check Before You Promise a Date

Before scheduling anything, I ran a readiness pass over every share. SharePoint has a few rules that a Windows file server doesn't care about:

- **Path length.** The full decoded URL has a 400-character limit, and deep folder trees that were fine on a drive letter will break sync clients.
- **Invalid characters and names.** Leading/trailing spaces, names like `CON` or `desktop.ini`, and some legacy characters cause failures.
- **File size and count.** Large libraries work, but OneDrive sync gets unhappy well before SharePoint itself does.
- **Staleness.** A huge share is often mostly untouched data.

A quick PowerShell inventory gave me most of what I needed:

```powershell
# Generic share inventory: long paths, stale files, size by top-level folder
$root      = '\\fileserver\Share'
$staleDays = 730
$cutoff    = (Get-Date).AddDays(-$staleDays)

$files = Get-ChildItem -Path $root -Recurse -File -ErrorAction SilentlyContinue

# Paths likely to be too long once they become SharePoint URLs
$files | Where-Object { $_.FullName.Length -gt 250 } |
    Select-Object FullName, @{n='Length';e={$_.FullName.Length}} |
    Export-Csv .\long-paths.csv -NoTypeInformation

# Files nobody has modified in two years
$files | Where-Object { $_.LastWriteTime -lt $cutoff } |
    Select-Object FullName, LastWriteTime, Length |
    Export-Csv .\stale-files.csv -NoTypeInformation

# Size per top-level folder
Get-ChildItem $root -Directory | ForEach-Object {
    $size = (Get-ChildItem $_.FullName -Recurse -File -ErrorAction SilentlyContinue |
             Measure-Object Length -Sum).Sum
    [pscustomobject]@{ Folder = $_.Name; GB = [math]::Round($size / 1GB, 2) }
} | Sort-Object GB -Descending | Format-Table
```

I took the stale-file report to the department owners and let them decide what to archive. That conversation shrank the migration more than any tool could.

## 2. Map Shares to Sites, Not Folders to Folders

I didn't recreate the drive letter tree one-for-one. Instead:

- **One site (or Team) per department or function**, each with its own owners.
- **Libraries for big buckets**, with folders inside where people really need them.
- **Personal "dumping ground" folders went to each user's OneDrive**, not to a shared site.

The file server had years of one-off NTFS permissions: individual users granted on single subfolders, broken inheritance, and groups nobody could explain. I didn't migrate those permissions. I set up each site with simple Owners/Members/Visitors groups and handled the handful of real exceptions on their own. If a folder truly needed different access, it usually belonged in a different library.

## 3. Migrate, Then Run a Delta Pass

For a small office, Microsoft's free migration tooling was enough. My process:

1. **Initial copy** during business hours, with the share still read/write.
2. **Spot-check** with the department owners, mostly looking at folder structure and a few known files.
3. **Set the share to read-only** on cutover evening.
4. **Run a delta pass** to catch anything changed since the first copy.
5. **Remove the drive mappings** from the logon script/GPO so nobody falls back to the old path out of habit.

Keeping the share read-only for a couple of weeks afterward gave people a safety net without letting new data land in the wrong place.

## 4. Teach "Sync" vs. "Add Shortcut"

Most post-migration tickets weren't about missing files. They were about how people reached them. I wrote a one-page guide covering:

- Opening the library in the browser vs. syncing it with OneDrive
- **Add shortcut to My files**, which is usually the better choice for most users
- How to share a link instead of emailing attachments
- Where the version history lives, so "I overwrote it" becomes a 30-second fix

## 5. Find the Devices That Wrote to the Share

This is the part everyone forgets. The office multifunction copier scanned straight to a folder on the file server. Once I disabled the share, scanning stopped working.

I reconfigured the copier for **scan-to-email**, sending through the Microsoft 365 relay, so scans landed in each user's inbox. While you're at it, look for other things that write to a UNC path:

- Copiers and scanners
- Scheduled tasks and scripts that export reports
- Line-of-business apps with a hard-coded "save to" path
- Backup jobs that pointed at the share

## 6. Decommission Deliberately

Once things had stayed quiet for a while, I:

- Removed the shares and the drive-letter GPO
- Took a final backup of the data and kept it offline for the retention period
- Updated the IT runbook and asset inventory so nobody had to wonder later where the "S: drive" went

## Lessons Learned

- **Run the readiness check before you set a date.** Path length and naming issues are cheap to fix early and painful during cutover.
- **Don't migrate permission sprawl.** Simplify the access model on the way in. It's the only time you'll get a clean slate.
- **Hunt down the machines, not just the people.** The copier was the only real outage, and it was entirely predictable.
- **The real win is versioning.** Once users learned that version history existed, "can you restore this from backup?" tickets basically disappeared.
