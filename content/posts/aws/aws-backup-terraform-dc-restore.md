---
title: "AWS Backup with Terraform, and Actually Testing a Domain Controller Restore"
date: 2026-11-24T09:00:00-08:00
description: "Replacing a homegrown snapshot script with AWS Backup defined in Terraform: tag-based selection, Windows VSS, failure alerts, and an isolated restore test of a domain controller that can't be allowed to talk to production."
draft: false
theme: default
hero: images/site/custom-hero.jpg
menu:
  sidebar:
    name: AWS Backup + DC Restore Test
    identifier: aws-backup-terraform-dc-restore
    parent: aws
    weight: 30
tags: ["AWS", "AWS Backup", "Terraform", "EC2", "Active Directory", "Disaster Recovery", "VSS", "SNS"]
categories: ["AWS"]
---

## Overview

Our EC2 backups were a scheduled task on a Windows server that called the AWS API to snapshot volumes every night. It mostly worked. "Mostly" is a bad word for backups, and there was no alerting when it didn't, no consistent retention, and nobody had ever restored from it on purpose.

I replaced it with **AWS Backup**, defined entirely in **Terraform**, and then did the part that usually gets skipped: an **isolated restore test of our domain controller**.

## 1. Bootstrap Terraform State Properly

Before writing any backup resources, I set up a remote state backend: an S3 bucket with versioning and encryption, plus locking. Backup configuration is exactly the kind of thing you don't want living only in someone's laptop state file.

```hcl
terraform {
  backend "s3" {
    bucket       = "example-terraform-state"
    key          = "backup/terraform.tfstate"
    region       = "us-west-2"
    encrypt      = true
    use_lockfile = true
  }
}
```

## 2. Vault, Plan, and Tag-Based Selection

The core is three resources. Selection is by tag, so anything tagged for backup gets protected automatically, with no list of instance IDs to maintain:

```hcl
resource "aws_backup_vault" "main" {
  name        = "ec2-backup-vault"
  kms_key_arn = aws_kms_key.backup.arn
}

resource "aws_backup_plan" "nightly" {
  name = "ec2-nightly"

  rule {
    rule_name         = "nightly-35d"
    target_vault_name = aws_backup_vault.main.name
    schedule          = "cron(0 9 * * ? *)" # 09:00 UTC = 01:00 Pacific
    start_window      = 60
    completion_window = 360

    lifecycle {
      delete_after = 35
    }
  }

  # Application-consistent snapshots for Windows (VSS)
  advanced_backup_setting {
    resource_type  = "EC2"
    backup_options = { WindowsVSS = "enabled" }
  }
}

resource "aws_backup_selection" "tagged" {
  name         = "backup-tagged-ec2"
  plan_id      = aws_backup_plan.nightly.id
  iam_role_arn = aws_iam_role.backup.arn

  selection_tag {
    type  = "STRINGEQUALS"
    key   = "Backup"
    value = "nightly"
  }
}
```

**Windows VSS** matters for anything running a database or Active Directory. Without it you get crash-consistent snapshots, which is usually fine until the one time it isn't. VSS requires the instance role to have the right SSM permissions and the VSS components to be present on the instance, so verify the first job's status rather than assuming.

## 3. Alert on Failure, Not Success

A nightly "backup succeeded" email trains everyone to ignore it. I wired the vault's notifications to an SNS topic and filtered to the events that need a human:

```hcl
resource "aws_backup_vault_notifications" "main" {
  backup_vault_name   = aws_backup_vault.main.name
  sns_topic_arn       = aws_sns_topic.backup_alerts.arn
  backup_vault_events = ["BACKUP_JOB_FAILED", "RESTORE_JOB_FAILED", "COPY_JOB_FAILED"]
}
```

The topic goes to the shared alerts mailbox, so it doesn't depend on any one person reading their inbox.

## 4. Run Both, Then Retire the Old Script

For the first couple of weeks, I ran AWS Backup **alongside** the old snapshot task and compared results each morning. Once AWS Backup had a clean record (and the restore test below passed), I disabled the old task and **tagged the legacy snapshots with lifecycle tags** so they could age out on a plan instead of being deleted in a panic.

## 5. The Restore Test: Isolation Is Everything

Restoring a **domain controller** into the same network as the production DC is dangerous. A restored DC that comes up and replicates with production can cause **USN rollback** and directory inconsistencies that are much worse than the outage you were testing for.

So the test environment was built to be unreachable:

- A **dedicated VPC** with **no internet gateway, no NAT, no peering, and no VPN attachment**
- A **security group that allows nothing inbound** except management from a single jump host in that same isolated VPC
- **No DHCP options pointing at production DNS**

Then:

1. Restore the latest recovery point into the isolated subnet.
2. Log in through the isolated jump host.
3. Verify the things that matter: AD DS and DNS services start, `dcdiag` runs (expect replication errors, since it has no partners, which is correct), SYSVOL and NETLOGON are shared, and a test account can authenticate locally.
4. Check that the **application database backup** on the same server is present and readable.
5. **Terminate everything** and delete the restored volumes. Record the time each step took.

That last part is your real RTO. Ours was well within what the business expected, and now that's a measured number instead of a hope.

## 6. Write It Down

The restore test turned into a runbook: where the recovery points are, how to stand up the isolated VPC (also in Terraform), the verification checklist, and the cleanup. If I'm not around when it's needed, someone else can follow it.

## Lessons Learned

- **Backups are code now.** Terraform gives you review, history, and a way to rebuild the setup itself.
- **Select by tag.** New servers get protected by being tagged, not by someone remembering.
- **Alert on failures only.**
- **Never restore a DC where it can see production.** Build isolation first, restore second.
- **A backup you haven't restored is a guess.** Time the test; that's your real RTO.
