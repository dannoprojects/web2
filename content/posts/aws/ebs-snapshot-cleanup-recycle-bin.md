---
title: "Deleting Years of EBS Snapshots and AMIs Safely with Recycle Bin"
date: 2026-12-08T09:00:00-08:00
description: "How I removed hundreds of orphaned snapshots and dozens of unused AMIs (about $750/month) without fear, using EBS Recycle Bin as a safety net, and why the safety net got used."
draft: false
theme: default
hero: images/site/custom-hero.jpg
menu:
  sidebar:
    name: Snapshot Cleanup + Recycle Bin
    identifier: ebs-snapshot-cleanup-recycle-bin
    parent: aws
    weight: 40
tags: ["AWS", "EBS", "AMI", "Recycle Bin", "Cost Optimization", "FinOps", "AWS CLI", "Cost Anomaly Detection"]
categories: ["AWS"]
---

## Overview

Snapshot storage is the AWS charge nobody looks at. Every "just in case" snapshot, every AMI baked for a project that ended, every snapshot left behind when an AMI was deregistered: it all quietly adds up, month after month.

When I finally broke our bill down, EBS snapshots were a surprisingly large line. The inventory came to **hundreds of snapshots and a few dozen AMIs**, many older than anyone currently on staff. Deleting them was obviously right. Deleting the *wrong* one would be a very bad day.

The answer was **EBS Recycle Bin**.

## 1. Turn On Recycle Bin Before Deleting Anything

Recycle Bin lets you set retention rules so that deleted snapshots and deregistered AMIs are **kept recoverable for a set period** instead of disappearing immediately. I created region-level rules for both resource types with **30 days** of retention:

```bash
# Region-wide retention for deleted EBS snapshots
aws rbin create-rule \
  --resource-type EBS_SNAPSHOT \
  --retention-period RetentionPeriodValue=30,RetentionPeriodUnit=DAYS \
  --description "30-day safety net for deleted snapshots"

# Region-wide retention for deregistered AMIs
aws rbin create-rule \
  --resource-type EC2_IMAGE \
  --retention-period RetentionPeriodValue=30,RetentionPeriodUnit=DAYS \
  --description "30-day safety net for deregistered AMIs"
```

Two notes:

- Snapshots in Recycle Bin **still cost money** at standard rates. The savings start when retention expires.
- An AMI restored from Recycle Bin needs its **snapshots restored too**. Keep both rules aligned.

## 2. Build the Inventory

I split everything into three buckets:

1. **AMIs** and the snapshots that back them
2. **Snapshots not referenced by any AMI** (orphans)
3. **Snapshots created by AWS Backup**, which are managed by lifecycle and left alone

Finding orphans is a set difference:

```bash
# Snapshot IDs referenced by AMIs we own
aws ec2 describe-images --owners self \
  --query 'Images[].BlockDeviceMappings[].Ebs.SnapshotId' --output text \
  | tr '\t' '\n' | sort -u > ami-snaps.txt

# All snapshots we own (excluding AWS Backup-managed ones)
aws ec2 describe-snapshots --owner-ids self \
  --query 'Snapshots[?!(Tags[?Key==`aws:backup:source-resource`])].[SnapshotId]' --output text \
  | sort -u > all-snaps.txt

# Orphans: owned snapshots not used by any AMI
comm -23 all-snaps.txt ami-snaps.txt > orphan-snaps.txt
wc -l orphan-snaps.txt
```

For AMIs, I listed each one with its creation date and checked whether any **launch template, Auto Scaling group, or documented process** referenced it.

## 3. Ask the People Who Might Care

Some of those AMIs were developer "golden images" for test environments that only get launched a few times a year. Before the cleanup, I sent the developers a short list: AMI name, date, size, and a deadline. Anything claimed got a `Keep` tag and an owner. Anything unclaimed was fair game.

## 4. Delete in Order: AMIs, Then Snapshots

You can't delete a snapshot while a registered AMI still uses it. The order is:

1. **Deregister AMIs** (they go to Recycle Bin)
2. **Delete their backing snapshots** (also to Recycle Bin)
3. **Delete orphan snapshots**

I did this in batches over a few days and kept every ID in a log file, which made the next part easy.

## 5. Yes, Someone Needed One Back

About a week later, a developer went to launch one of the infrequently-used test environments, and the launch failed. The AMI it depended on had been on the cleanup list. It hadn't been claimed, because the person who knew about it was out that week.

With Recycle Bin, the fix took minutes:

```bash
aws rbin list-resources --resource-type EC2_IMAGE
aws ec2 restore-image-from-recycle-bin --image-id ami-0123456789abcdef0
aws ec2 restore-snapshot-from-recycle-bin --snapshot-id snap-0123456789abcdef0
```

Without it, that would have been a rebuild from scratch. This is the whole argument for turning Recycle Bin on *before* the cleanup.

## 6. Keep It From Growing Back

The cleanup saved roughly **$750 a month**. To keep that from creeping back:

- **AWS Backup lifecycle rules** handle routine snapshots now, so there are no more manual "just in case" snapshots.
- **Snapshot Block Public Access** is enabled account-wide. A cleanup is a good time to fix exposure too.
- **CloudWatch Logs retention** is set to 90 days on log groups that were set to "never expire," and unused log groups were removed.
- **AWS Budgets** sends a monthly alert, and **Cost Anomaly Detection** flags unusual spikes by service.
- **Cost allocation tags** are active, so new spend shows up with an owner and environment.

## Lessons Learned

- **Enable Recycle Bin first.** It turns a scary deletion into a reversible one.
- **Delete AMIs before snapshots**, and log every ID.
- **Ask the developers**, then still expect one surprise.
- **Fix the process, not just the pile.** Lifecycle rules and anomaly alerts keep the savings from evaporating.
