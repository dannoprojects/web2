---
title: "Signing Into the AWS Console with Microsoft Entra ID (and Killing Shared IAM Users)"
date: 2026-05-26T09:00:00-07:00
description: "Setting up SAML single sign-on from Microsoft Entra ID to an AWS account with group-based role mapping, plus a simple alarm notification path so the right people actually hear about problems."
draft: false
theme: default
hero: images/site/custom-hero.jpg
menu:
  sidebar:
    name: AWS SSO with Entra ID
    identifier: aws-sso-entra-saml
    parent: aws
    weight: 20
tags: ["AWS", "IAM", "SAML", "Microsoft Entra ID", "SSO", "Conditional Access", "CloudWatch", "SNS"]
categories: ["AWS"]
---

## Overview

Our AWS account still used long-lived IAM users for console access. Some were shared, some belonged to people who had left, and none of them were covered by the MFA and Conditional Access policies we enforced everywhere else through Microsoft Entra ID.

The goal was simple: **sign in to AWS the same way you sign in to everything else**. Entra handles identity, MFA, and device posture. AWS trusts Entra and maps group membership to IAM roles. When someone leaves, disabling their Entra account removes their AWS access too.

This post walks through the single-account SAML setup. At the end, I explain why I'd now start with IAM Identity Center instead.

## 1. Decide on Roles First

Before touching either console, I defined a small set of roles:

| Entra group | AWS IAM role | Access |
|---|---|---|
| `AWS-Admins` | `EntraAdmin` | Administrator (break-glass for the few who need it) |
| `AWS-Operators` | `EntraOperator` | EC2/SSM/CloudWatch operations, no IAM changes |
| `AWS-ReadOnly` | `EntraReadOnly` | ReadOnlyAccess and billing view |

Groups are the only thing anyone should have to touch day to day. Nobody gets assigned to the enterprise app directly.

## 2. Create the Enterprise App in Entra

In Entra ID, add the **AWS Single-Account Access** application from the gallery and configure SAML-based SSO. Download the **Federation Metadata XML**. AWS needs it in the next step.

## 3. Create the SAML Identity Provider and Roles in AWS

In IAM, create a **SAML identity provider** using that metadata file. Then create each role with a trust policy that only allows federation through that provider:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::111122223333:saml-provider/EntraID"
      },
      "Action": "sts:AssumeRoleWithSAML",
      "Condition": {
        "StringEquals": {
          "SAML:aud": "https://signin.aws.amazon.com/saml"
        }
      }
    }
  ]
}
```

Attach the permission policies for each role, and set a **maximum session duration** that matches how people really work. One to four hours is usually enough for console access.

## 4. Map Groups to Roles with Claims

AWS expects a `Role` attribute in the SAML assertion whose value is a pair: the role ARN and the provider ARN, separated by a comma. In the Entra app:

1. Add **app roles** to the app registration, one per AWS role, with a value like:
   `arn:aws:iam::111122223333:role/EntraOperator,arn:aws:iam::111122223333:saml-provider/EntraID`
2. **Assign each Entra group** to the matching app role.
3. Configure claims:
   - `https://aws.amazon.com/SAML/Attributes/Role` → `user.assignedroles`
   - `https://aws.amazon.com/SAML/Attributes/RoleSessionName` → `user.userprincipalname`
   - Optionally `https://aws.amazon.com/SAML/Attributes/SessionDuration`

The `RoleSessionName` claim is what makes CloudTrail useful. Every action shows the person's UPN instead of a generic role session.

## 5. Put Conditional Access in Front of It

Because AWS is now an Entra enterprise app, it gets the same protections as everything else:

- **Require MFA** (phishing-resistant for admins, ideally)
- **Require a compliant or hybrid-joined device** for the admin role
- **Block risky sign-ins** and legacy locations

This was the real win. A shared IAM password can't do any of that.

## 6. Test, Then Retire the IAM Users

I tested each group with a pilot account and confirmed in CloudTrail that the session name showed up correctly. Then, for each existing IAM user:

1. Moved the person to the right Entra group
2. Had them sign in via SSO and confirm they could do their job
3. **Disabled console access and deactivated access keys**, then deleted the user after a quiet period

Any IAM users with access keys used by automation got their own review. Most of them could be replaced with **instance roles** or other short-lived credentials.

## 7. Make Sure Alarms Reach a Human

While I was cleaning up access, I also fixed how we got notified. CloudWatch alarms had been going to a personal mailbox. I created:

- A single **SNS topic** for infrastructure alarms
- A **shared mailbox** in Microsoft 365 subscribed to that topic, with the right people as members

```bash
aws sns create-topic --name infra-alarms
aws sns subscribe \
  --topic-arn arn:aws:sns:us-west-2:111122223333:infra-alarms \
  --protocol email \
  --notification-endpoint aws-alarms@example.com
```

Now when someone joins or leaves, it's a mailbox membership change, not a hunt through alarm configurations.

## In Hindsight: Start with IAM Identity Center

This single-account SAML pattern works and is easy to understand. But it doesn't scale well past one account, and every new role means editing app roles in Entra. Later on, when we needed developer access across more services, I moved to **AWS IAM Identity Center** federated with Entra (with SCIM provisioning). That gives you permission sets, multi-account assignment, and a cleaner user portal.

If you're starting fresh, go straight to Identity Center. If you're stuck with one account and a deadline, the approach above is a perfectly good first step, and the group design carries over unchanged.

## Lessons Learned

- **Design roles and groups before touching consoles.**
- **Always send `RoleSessionName`.** CloudTrail without real names is half as useful.
- **The point is Conditional Access.** SSO is the vehicle; MFA and device posture are the value.
- **Route alarms to a shared mailbox, not a person.**
