---
title: "Tagging EC2 and EBS So the AWS Bill Finally Makes Sense"
date: 2025-06-24T09:00:00-07:00
description: "A small, enforceable tag schema for an inherited AWS account, plus the CLI one-liners I used to find what was untagged, what was always running, and what nobody owned."
draft: false
theme: default
hero: images/site/custom-hero.jpg
menu:
  sidebar:
    name: EC2 Tagging for Billing
    identifier: ec2-tagging-for-billing
    parent: aws
    weight: 10
tags: ["AWS", "EC2", "EBS", "Cost Optimization", "FinOps", "Tagging", "AWS CLI"]
categories: ["AWS"]
---

## Overview

I inherited an AWS account that had grown the way most small-company accounts do. Developers launched instances when they needed them, named them whatever made sense at the time, and moved on. The monthly bill was one big EC2 line item, and nobody could say which servers were production, which were someone's test box from two years ago, or which ones actually needed to run 24/7.

Before I could cut anything, I needed to know what I had. That meant tags.

## 1. Keep the Schema Small

Tag schemas that try to capture everything get ignored. I settled on five keys:

| Key | Example values | Why |
|---|---|---|
| `Name` | `web-prod-01` | Humans need to read the console |
| `Environment` | `prod`, `dev`, `test`, `demo` | Separates "must not touch" from "probably safe" |
| `Owner` | team or role, not a person | People leave; roles don't |
| `Schedule` | `AlwaysOn`, `OfficeHours`, `OnDemand` | Drives start/stop automation and right-sizing |
| `Purpose` | free text, short | The "what is this?" answer |

`Schedule` turned out to be the most valuable one. It also became the hook I used later for patching and monitoring: anything tagged `AlwaysOn` gets the Systems Manager agent, CloudWatch alarms, and backups.

## 2. Find What Isn't Tagged

The AWS CLI and a JMESPath query are enough to build the initial worklist:

```bash
# EC2 instances missing an Environment tag
aws ec2 describe-instances \
  --query 'Reservations[].Instances[?!not_null(Tags[?Key==`Environment`].Value | [0])].[InstanceId, State.Name, InstanceType, LaunchTime]' \
  --output table

# Every running instance with its launch time, oldest first
aws ec2 describe-instances \
  --filters Name=instance-state-name,Values=running \
  --query 'sort_by(Reservations[].Instances[], &LaunchTime)[].[InstanceId, InstanceType, LaunchTime, Tags[?Key==`Name`].Value | [0]]' \
  --output table
```

The second query was the eye-opener. Several "temporary" instances had been running for years.

## 3. Don't Forget the Volumes

EC2 tags don't automatically flow to EBS volumes that already exist, and EBS storage was a meaningful share of the bill. Once an instance was tagged, I copied its tags down to its attached volumes:

```bash
#!/usr/bin/env bash
# Copy Environment/Owner/Schedule tags from each instance to its attached EBS volumes
for id in $(aws ec2 describe-instances --query 'Reservations[].Instances[].InstanceId' --output text); do
  tags=$(aws ec2 describe-tags \
    --filters "Name=resource-id,Values=$id" "Name=key,Values=Environment,Owner,Schedule" \
    --query 'Tags[].{Key:Key,Value:Value}' --output json)
  [ "$tags" = "[]" ] && continue
  vols=$(aws ec2 describe-volumes \
    --filters "Name=attachment.instance-id,Values=$id" \
    --query 'Volumes[].VolumeId' --output text)
  for v in $vols; do
    aws ec2 create-tags --resources "$v" --tags "$tags"
  done
done
```

For new launches, turn on **"Tag volumes and network interfaces"** in the launch template, or set it in your infrastructure code, so this stays fixed.

While I was in there, I also looked for **unattached volumes** (`status=available`). Those are pure waste, and nobody notices them because no instance appears to be running.

## 4. Make the Tags Show Up in Billing

Tags do nothing for the bill until you **activate them as cost allocation tags** in the Billing console. After activation, they take up to a day to appear in Cost Explorer, and they only apply going forward. Do this on day one of the project, not at the end.

With `Environment` and `Schedule` active, I could finally group the EC2 spend and answer the questions management actually asked:

- How much is production vs. development?
- How much are we spending on servers that only need to run during business hours?
- Which owners have the biggest footprint?

## 5. Turn Visibility Into Savings

With a clean inventory, the cost conversations got easy:

- **Stop or terminate** `dev`/`test` instances nobody claimed after a two-week notice.
- **Right-size** the `AlwaysOn` instances that were clearly over-provisioned, based on CloudWatch CPU and memory.
- **Model commitments** (Reserved Instances / Savings Plans) only for the steady `AlwaysOn` baseline. Committing to capacity you're about to delete is how you lock in waste.
- **Delete unattached volumes** after snapshotting anything questionable.

I wrote up the findings with an estimated monthly savings for each item and let the business pick what to act on first. That framing ("here's the money, here's the risk") worked much better than "we should clean up AWS."

## Lessons Learned

- **Five tags you enforce beat twenty tags you don't.**
- **`Schedule` pays for itself.** It feeds cost reports, start/stop automation, patching, and monitoring scope.
- **Activate cost allocation tags immediately.** They aren't retroactive.
- **Tag owners by role, not by name.** Half of my "unknown owner" resources belonged to people who'd already left.
