---
title: "Active Directory Hygiene When You're Down to One Domain Controller"
date: 2026-12-15T09:00:00-08:00
description: "A practical cleanup checklist for a small, long-lived AD domain: SYSVOL FRS-to-DFSR migration, stale DC metadata and DNS records, a double krbtgt reset, SMB1 and old shares, and removing roles nobody uses."
draft: false
theme: default
hero: images/site/custom-hero.jpg
menu:
  sidebar:
    name: AD Hygiene on a Single DC
    identifier: single-dc-ad-hygiene
    parent: security
    weight: 20
tags: ["Active Directory", "Windows Server", "DFSR", "SYSVOL", "krbtgt", "SMB", "DNS", "Security", "Hardening"]
categories: ["Security"]
---

## Overview

Small companies often end up with an Active Directory domain that's older than most of the staff. Ours had seen several domain controllers come and go, and by the time I took it over, one DC was doing everything. Most identity work had moved to Entra ID, but the domain still mattered: developer tools, file access, a few legacy apps, and VPN all leaned on it.

A single DC is a risk on its own, and backups and a tested restore come first (I covered that in a [previous post](/posts/aws/aws-backup-terraform-dc-restore/)). Once that was in place, it was time to clean up years of accumulated cruft.

## 1. Clean Up After the Departed DCs

Retired DCs that weren't demoted cleanly leave traces behind that cause slow logons, odd replication errors, and DNS confusion.

- **Metadata cleanup.** Remove leftover server objects in AD Sites and Services and any remaining references in `ntdsutil` metadata cleanup.
- **DNS records.** Old DCs leave `A`, `SRV`, `_msdcs`, and `NS` records everywhere. In our case there were dozens.
- **Clients and resolvers.** Check DHCP scopes, static configurations, and any Linux resolvers still pointing at old DC IPs.

A generic way to find SRV records that still point at retired hosts:

```powershell
$zone    = '_msdcs.example.local'
$retired = 'olddc1', 'olddc2'

Get-DnsServerResourceRecord -ZoneName $zone -RRType Srv | Where-Object {
    $target = $_.RecordData.DomainName
    $retired | Where-Object { $target -like "$_*" }
} | Select-Object HostName, @{ n = 'Target'; e = { $_.RecordData.DomainName } }
```

Review the output first, then remove with `Remove-DnsServerResourceRecord`. Re-register the live DC's records with `nltest /dsregdns` and restart the Netlogon service.

## 2. Migrate SYSVOL from FRS to DFSR

If your domain is old enough, SYSVOL may still be replicating with **FRS**, which is deprecated and blocks newer Windows Server versions from being promoted. The migration uses `dfsrmig` and moves through states. Even with a single DC, do every step and verify each one:

```powershell
dfsrmig /getglobalstate
dfsrmig /setglobalstate 1   # Prepared
dfsrmig /getmigrationstate  # wait until all DCs report the state
dfsrmig /setglobalstate 2   # Redirected
dfsrmig /getmigrationstate
dfsrmig /setglobalstate 3   # Eliminated (no going back)
dfsrmig /getmigrationstate
```

After "Eliminated," confirm `SYSVOL_DFSR` is shared as SYSVOL, Group Policy still applies on a client (`gpresult /r`), and remove any **leftover FRS member objects** for long-gone DCs.

## 3. Reset krbtgt (Twice)

The `krbtgt` account's password signs every Kerberos ticket in the domain. If it hasn't been changed in years, anyone who ever compromised the domain could still forge tickets. The safe pattern:

1. Reset the `krbtgt` password once.
2. Wait at least the **maximum ticket lifetime** (10 hours by default) so existing tickets age out.
3. Reset it **again**.

Microsoft publishes a script that handles this and checks replication. With a single DC, replication isn't a concern, but the wait between resets still matters for existing sessions. Schedule it outside business hours, and expect a few services to need a restart.

## 4. Find Out Who Uses the Shares Before Removing Them

Old file shares accumulate, and "I think nobody uses that" isn't evidence. Before removing anything, I turned on **share access auditing** and let it run for a few weeks:

```powershell
# Enable auditing of file share access (Success)
auditpol /set /subcategory:"File Share" /success:enable
```

Then I reviewed **Event ID 5140** (a network share was accessed) to see which shares were actually used, and by whom. Shares with no access over the audit period were removed. Shares with real use were documented, and their permissions were tightened.

## 5. Turn Off SMB1

SMB1 has no business on a modern network. Check first, then disable:

```powershell
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol
Set-SmbServerConfiguration -EnableSMB1Protocol $false -Force
# On Windows Server, remove the feature entirely
Uninstall-WindowsFeature FS-SMB1
```

If something breaks, it's usually an old copier or NAS. Fix that device; don't re-enable SMB1.

## 6. Remove Roles and Accounts Nobody Uses

Every installed role is attack surface. On our DC I found:

- **NPS/RADIUS**, left over from a Wi-Fi/VPN setup that had since moved to SAML. Removed.
- **Old SSH keys and service credentials** for tooling that no longer existed. Removed.
- **Stale privileged accounts**: former admins, test accounts in Domain Admins, service accounts with "password never expires." Disabled first, then deleted after a waiting period.

A quick check for privileged accounts that haven't logged on recently:

```powershell
$groups = 'Domain Admins', 'Enterprise Admins', 'Schema Admins', 'Administrators'

foreach ($g in $groups) {
    Get-ADGroupMember $g -Recursive |
        Where-Object objectClass -eq 'user' |
        Get-ADUser -Properties LastLogonDate, PasswordLastSet, PasswordNeverExpires |
        Select-Object @{ n = 'Group'; e = { $g } }, SamAccountName, Enabled,
                      LastLogonDate, PasswordLastSet, PasswordNeverExpires
} | Sort-Object LastLogonDate
```

## 7. Patch, and Keep Patching

None of the above matters if the DC is months behind on updates. I patched to the current cumulative update, confirmed the backup job ran before and after, and set up monitoring so a missed patch cycle shows up on a dashboard instead of in an audit.

## Lessons Learned

- **Backups and a tested restore come before any AD surgery.**
- **Retired DCs haunt DNS.** Clean the metadata and the records.
- **FRS-to-DFSR is overdue in many small domains**, and it's a prerequisite for upgrading.
- **Reset krbtgt twice, with a wait between.**
- **Audit before you remove.** A few weeks of share access logs beat any amount of guessing.
- **Every role you remove is one less thing to patch and defend.**
