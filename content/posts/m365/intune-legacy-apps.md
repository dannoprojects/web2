---
title: "Getting Stubborn Legacy Apps Into Intune and Company Portal"
date: 2026-12-16T09:00:00-08:00
description: "Lessons from packaging old line-of-business and developer tools as Win32 apps in Intune: install context, detection rules, Defender and Java surprises, and getting new laptops to arrive Autopilot-ready."
draft: false
theme: default
hero: images/site/custom-hero.jpg
menu:
  sidebar:
    name: Legacy Apps in Intune
    identifier: intune-legacy-apps
    parent: m365
    weight: 10
tags: ["Intune", "Win32 Apps", "Company Portal", "Autopilot", "Microsoft Defender", "PowerShell", "Endpoint Management"]
categories: ["Microsoft 365"]
---

## Overview

Office, browsers, and VPN clients are easy in Intune. The interesting work is the long tail: the desktop reporting tool that needs a specific Java runtime and an Office add-in, the developer toolchain built on an old Unix-compatibility layer, the database client that ships as an installer with no silent switches documented anywhere.

Before Intune, every one of these was a remote session with a user and twenty minutes of clicking. My goal was to get each one into **Company Portal** so users could install it themselves, and to get **new laptops to arrive ready**, with no imaging and no shipping a box to me first.

## 1. Know Your Install Context

The first decision for every Win32 app is **System vs. User** install context, and it explains most of the failures I saw:

- **System** installs run as `NT AUTHORITY\SYSTEM`. Good for machine-wide software, but `%APPDATA%`, `HKCU`, and mapped drives point at the SYSTEM profile, not the user's.
- **User** installs run as the signed-in user, without admin rights. Good for per-user add-ins and config, but they fail on anything that writes to `Program Files` or `HKLM`.

Several of my legacy apps needed **both**: a machine-wide runtime plus a per-user add-in or config file. The clean answer was **two apps with a dependency**: a System-context app for the runtime and a User-context app for the add-in, which depends on the first one.

## 2. Wrap Installers in PowerShell

Few legacy installers behave well on their own. I wrapped each one in a small script that logs everything, so a failed install leaves evidence behind:

```powershell
# install.ps1 - generic Win32 wrapper
$ErrorActionPreference = 'Stop'
$log = "$env:ProgramData\IntuneAppLogs\$(Split-Path $PSScriptRoot -Leaf)-install.log"
New-Item -ItemType Directory -Path (Split-Path $log) -Force | Out-Null
Start-Transcript -Path $log -Append

try {
    $p = Start-Process -FilePath "$PSScriptRoot\setup.exe" `
                       -ArgumentList '/quiet /norestart' `
                       -Wait -PassThru
    Write-Output "Installer exit code: $($p.ExitCode)"
    exit $p.ExitCode
}
catch {
    Write-Error $_
    exit 1
}
finally {
    Stop-Transcript
}
```

Package it with the **Microsoft Win32 Content Prep Tool** (`IntuneWinAppUtil.exe`) and set the install command to:

```
%SystemRoot%\sysnative\WindowsPowerShell\v1.0\powershell.exe -ExecutionPolicy Bypass -File .\install.ps1
```

The `sysnative` path matters. The Intune Management Extension can launch 32-bit processes, and without it, your script may land in the wrong registry view or Program Files folder.

## 3. Write Detection Rules That Mean "Working"

The default "MSI product code" or "file exists" detection tells you the installer ran. It doesn't tell you the app works. For the trickier apps I used a **custom detection script** that checks what really matters:

```powershell
# detect.ps1 - exit 0 with output = detected; no output = not detected
$exe     = 'C:\Program Files\VendorApp\app.exe'
$minVer  = [version]'12.2.1.4'

if (Test-Path $exe) {
    $ver = [version](Get-Item $exe).VersionInfo.FileVersion
    if ($ver -ge $minVer) { Write-Output "Detected $ver"; exit 0 }
}
exit 0   # no output => not detected
```

Versioned detection also makes **supersedence** work cleanly when the next release comes out.

## 4. Expect Security Tools to Have Opinions

One reporting tool installed fine but failed every time a user opened a preview. Defender event logs showed **attack surface reduction rules** blocking an Office application from launching the Java child process the add-in depended on. The fix wasn't to turn off protection. It was a **narrowly scoped exclusion policy**, assigned only to a group of the users who needed that tool, and documented with the reason.

Similarly, BitLocker's "deny write to removable drives" policy and developer workflows don't always agree. Handle these with **group-scoped exceptions** rather than weakening the baseline for everyone.

## 5. Developer Toolchains Are Apps Too

Our developers relied on an older Unix-compatibility toolchain and a legacy source-control client. These used to be "ask IT to remote in and install it." I packaged them as:

- A **base toolchain app** (System context) with a pinned package set
- A **client app** that depends on it
- A **user setup step** for per-user configuration and credentials, documented with screenshots in a Company Portal user guide

I also adjusted the **PowerShell execution policy** for the developer device group only, so their scripts could run without opening that up company-wide.

## 6. Make New Laptops Autopilot-Ready from the Vendor

Packaging is only half the story. The other half is getting a new device into Intune without me touching it. I worked with our hardware vendor to:

- **Standardize on one or two laptop configurations**, so drivers and apps were predictable
- **Register devices to Autopilot at the time of purchase**, including setting up vendor registration consent for each region we buy in
- **Ship laptops directly to new hires**, who sign in and get the required apps automatically

The result: unbox, connect to Wi-Fi, sign in, wait for the Enrollment Status Page, start working.

## 7. Automate the Publishing

After the fifth app, I stopped clicking through the portal and scripted the publishing steps with Microsoft Graph: look up whether an app already exists, upload the new content version, and update assignments. Graph's Intune endpoints occasionally return **403 or throttling errors**, so the script retries with backoff and checks permissions instead of failing halfway.

## Lessons Learned

- **System vs. User context explains most failures.** Split apps when you need both.
- **Log every install** to `ProgramData`. Future you will need it.
- **Detection rules should prove the app works**, not just that an installer ran.
- **Scope exceptions to groups.** Never weaken the baseline for one app.
- **Autopilot from the vendor** turns onboarding from a project into a shipping label.
