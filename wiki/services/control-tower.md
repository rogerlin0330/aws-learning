---
title: AWS Control Tower
type: service
tags: [iam_accounts_and_aws_organizations, control-tower, governance]
certs: [aws-saa]
updated: 2026-12-11
---

# AWS Control Tower

AWS Control Tower's core job is the **quick and easy setup of a multi-account environment that is well-architected by default**. The single most important mental model: **Control Tower does not reinvent the wheel — it orchestrates other AWS services.** It is best thought of as **"[AWS Organizations](organizations.md) with superpowers"** — an evolution of Organizations that layers automation, sensible defaults, and ongoing governance on top.

For the SAA exam a **high-level conceptual understanding** is enough: know what each component does and which underlying service it drives. You do not need hands-on depth.

> [!tip] Exam Tip
> Trigger phrase: "quickly set up a **secure, well-architected, multi-account** environment with governance baked in" → **Control Tower**, not raw [Organizations](organizations.md). Organizations gives you the account structure and SCPs; Control Tower automates standing up the *whole* well-architected environment around them.

## What Control Tower Orchestrates

Control Tower is a thin orchestration layer over services covered elsewhere in this wiki:

| Service                                                                                                  | Role inside Control Tower                                                                                               |
| -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **[AWS Organizations](organizations.md)**                                                                | The multi-account structure — OUs and [Service Control Policies (SCPs)](organizations.md#service-control-policies-scps) |
| **[IAM Identity Center](../concepts/identity-and-access.md#identity-federation)** (formerly **AWS SSO**) | Single sign-on and identity federation across every account                                                             |
| **CloudFormation**                                                                                       | Implements the automation — creates the stacks that build your environment                                              |
| **[AWS Config](config.md)**                                                                              | Detective guardrails / compliance checks (Config rules)                                                                 |
| **[CloudWatch](cloudwatch.md), [CloudTrail](cloudtrail.md), SNS**                                        | Centralized monitoring, auditing, and notifications                                                                     |
| **Service Catalog**                                                                                      | Front-end for self-service account provisioning (Account Factory)                                                       |

The [CloudFormation](cloudformation.md) work is largely done with [StackSets](../patterns/cloudformation-multi-stack.md#stacksets), which deploy the same baseline template as a stack in every enrolled account and Region. The lecture's practical advice: expect to see stacks and StackSets created by Control Tower in your accounts, and leave them alone. They are how Control Tower keeps accounts on the baseline; see [The Baseline StackSets](#the-baseline-stacksets) for what each one sets up.

> [!warning] Gotcha
> **IAM Identity Center is the product formerly known as AWS SSO.** The exam may use either name — treat them as the same service. Likewise, AWS has rebranded **"guardrails" as "controls"** in the console; older material (and many exam questions) still says guardrails. Same thing.

### The Baseline StackSets

AWS describes the mechanism this way: Control Tower uses CloudFormation StackSets to set up resources in your accounts, and it deploys one stack instance per account and Region ([AWS: How AWS Control Tower works](https://docs.aws.amazon.com/controltower/latest/userguide/how-control-tower-works.html)). The StackSets live in the management account. When Account Factory creates an account, or when you enroll an account or register an OU, Control Tower adds stack instances for that account in each governed Region. Each account therefore starts with the same Config, notification, and role setup. In the target account, each instance appears as a stack named `StackSet-<StackSet name>-<ID>`.

Two roles carry out the deployment. This is the self-managed model described under [StackSets permissions](../patterns/cloudformation-multi-stack.md#permissions), with Control Tower's own role names; AWS documents the roles but does not name the model (inference):

1. **`AWSControlTowerStackSetRole`** in the management account is the administration role. CloudFormation assumes it to deploy stack sets in the accounts Control Tower manages. Its trust policy allows only `cloudformation.amazonaws.com`, and its inline policy allows only `sts:AssumeRole` on `arn:aws:iam::*:role/AWSControlTowerExecution` ([AWS: Using identity-based policies for AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/access-control-managing-permissions.html)).
2. **`AWSControlTowerExecution`** in each enrolled account is the execution role. Through it, CloudFormation creates the stack's resources in that account. AWS's template for adding the role by hand trusts the management account and attaches `AdministratorAccess` ([AWS: About enrolling existing accounts](https://docs.aws.amazon.com/controltower/latest/userguide/enroll-account.html)).

`AWSControlTowerExecution` must be present in every enrolled account. Control Tower creates it during landing zone setup for the special accounts and at creation for Account Factory accounts. When you register an OU, the `StackSet-AWSControlTowerExecutionRole` stack adds it to each account in the OU. To enroll a single existing account from the console, you create the role yourself first; auto-enrollment does not need it (see [Enrolling Accounts Created or Invited in Organizations](#enrolling-accounts-created-or-invited-in-organizations)). Control Tower removes the role when you unenroll an account ([AWS: The AWSControlTowerExecution role, explained](https://docs.aws.amazon.com/controltower/latest/userguide/awscontroltowerexecution.html)).

Most of these StackSet names start with `AWSControlTowerBP-`. AWS does not expand "BP"; it probably stands for blueprint, AWS's term for the baseline templates that Control Tower applies to accounts (inference). The main StackSets in landing zone 4.0, from AWS's lists of resources created in each account ([AWS: Resources in the service integration accounts](https://docs.aws.amazon.com/controltower/latest/userguide/shared-account-resources.html), [AWS: Resource considerations for Account Factory](https://docs.aws.amazon.com/controltower/latest/userguide/account-factory-considerations.html)):

| StackSet                                     | Deployed to                                                | What it sets up                                                                                                                                                                                                  |
| -------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AWSControlTowerBP-BASELINE-CONFIG`          | Every enrolled account                                     | Turns on [AWS Config](config.md): the `aws-controltower-BaselineConfigRecorder` recorder and its delivery channel                                                                                                |
| `AWSControlTowerBP-BASELINE-CLOUDWATCH`      | Every enrolled account                                     | The `aws-controltower-NotificationForwarder` Lambda function, deployed as a Lambda application with this StackSet's name                                                                                         |
| `AWSControlTowerBP-BASELINE-ROLES`           | Every enrolled account, including the two special accounts | The execution roles that the audit account uses, `aws-controltower-AdministratorExecutionRole` and `aws-controltower-ReadOnlyExecutionRole`; see [The Two Foundational Accounts](#the-two-foundational-accounts) |
| `AWSControlTowerBP-BASELINE-SERVICE-ROLES`   | Every enrolled account                                     | Service roles for the baseline resources; AWS does not list which roles                                                                                                                                          |
| `AWSControlTowerLoggingResources`            | Log archive (CloudTrail administrator) account             | The central CloudTrail log bucket, `aws-controltower-cloudtrail-logs-*` in landing zone 4.0, and an S3 access-log bucket; see the note below the table                                                           |
| `AWSControlTowerSecurityResources`           | Audit (Config aggregator) account                          | `aws-controltower-AuditAdministratorRole` and `aws-controltower-AuditReadOnlyRole`                                                                                                                               |
| `AWSControlTowerBP-SECURITY-TOPICS`          | Audit account                                              | SNS topics for aggregated notifications, such as `aws-controltower-AggregateSecurityNotifications`                                                                                                               |
| `AWSControlTowerBP-CONFIG-CENTRAL-S3-BUCKET` | Audit account, landing zone 4.0 and later                  | The AWS Config log bucket, `aws-controltower-config-logs-*`                                                                                                                                                      |

The log archive bucket names need care. AWS's resource list still names `aws-controltower-logs-*` and `aws-controltower-s3-access-logs-*`. In a landing zone 4.0 checked on 2026-12-11, the organization trail wrote to `aws-controltower-cloudtrail-logs-<log archive account ID>-<suffix>` instead (see the screenshot under [The Trail AWS Control Tower Creates](cloudtrail.md#the-trail-aws-control-tower-creates)). This matches the 4.0 release note that CloudTrail now has its own S3 buckets ([AWS: Control Tower 2025 release notes](https://docs.aws.amazon.com/controltower/latest/userguide/2025-all.html)), so the names on AWS's list probably come from earlier landing zones (inference). The name of the 4.0 access-log bucket was not checked.

AWS lists the resources each account receives, but only the roles page says which StackSet creates which role. The other entries in the third column match resources to StackSets by name (inference).

Not everything goes through StackSets:

- **CloudTrail.** `AWSControlTowerBP-BASELINE-CLOUDTRAIL` is not deployed in landing zone 3.0 and later. Control Tower uses one organization trail, `aws-controltower-BaselineCloudTrail`, in the management account instead.
- **Detective controls.** Since June 2025, Control Tower deploys them as service-linked AWS Config rules directly in enrolled accounts, not through StackSets.
- **Management account resources.** The SCPs for preventive controls and the IAM Identity Center groups and permission sets are created in the management account, not by the baseline StackSets.

## The Four Parts You Must Distinguish

These four terms are the backbone of the topic:

1. **Landing Zone** — the ==🟡multi-account environment itself==. This is what most people *mean* when they say "Control Tower." Everything else surrounds it.
2. **Guardrails (Controls)** — rules that detect or mandate standards across accounts.
3. **Account Factory** — automation that creates, modifies, and deletes accounts in a standardized way.
4. **Dashboard** — single-page oversight of the entire organization.

## Reading the Architecture Diagram

![AWS Control Tower architecture: the whole canvas is the Landing Zone; the Management Account (top-left) runs Control Tower, which drives CloudFormation and Config robots; Account Factory provisions baselined accounts (top-right) behind a guardrail barrier fed by Config (detective) and SCP (preventive) arrows; Federated and Internal identities funnel through IAM Identity Center SSO; the Security/Foundational OU holds the Audit account (SNS + CloudWatch) and Log Archive account (Config + CloudTrail)](../assets/control-tower.png)

Read the diagram in three passes — context bar (top), main objects (center), footer accounts (bottom):

- **The whole canvas is the Landing Zone.** Top-left is the **Management Account** — the account you create Control Tower *from*, exactly like the management account in [Organizations](organizations.md#core-architecture). Top-right are the **Account Factory provisioned accounts**, the fleet the factory churns out.
- **Identities feed in from the left.** Two arrows — **Federated ID** (your existing corporate identity store) and **Internal ID** (identities living in Identity Center) — both point at the **SSO** icon. All identity types funnel through IAM Identity Center for single sign-on.
- **Center — Management Account internals.** Control Tower sits at the top and orchestrates everything, fanning out **CloudFormation** and **Config** (drawn as robots) to do the automation work. **AWS Organizations** provides the structure underneath, with arrows up to the two default OUs: **Custom OU** (default name *Sandbox*) and **Foundational OU** (default name *Security*).
- **The guardrails barrier.** The yellow-and-black hazard strip across the provisioned-accounts region **is** the guardrails. Two orange arrows hit it, one for each guardrail type. The arrow from the **Config** icon is the **detective guardrails**, implemented as [AWS Config rules](config.md#config-rules). The arrow from the Custom OU, labeled **SCP**, is the **preventative guardrails**, implemented via Service Control Policies.
- **Provisioned accounts (top-right)** inherit an **Account Baseline** and a **Network Baseline**, the cookie-cutter configuration every new account gets. The baseline makes accounts consistent; it does not by itself give each account a unique VPC range (see [Account Factory](#account-factory)).
- **Footer — the two foundational accounts**, both living inside the Foundational/Security OU: the **Audit Account** (SNS + CloudWatch) and the **Log Archive Account** (Config + CloudTrail). Landing zone 4.0 renamed them and moved AWS Config logs; see [The Two Foundational Accounts](#the-two-foundational-accounts).

The diagram is the course's 2022-era slide. It shows the full landing zone with every integration enabled and uses the account names from before landing zone 4.0.

## Landing Zone

The landing zone is the feature that lets *anyone* stand up a well-architected multi-account environment. It is **built from** Organizations, AWS Config, CloudFormation, IAM Identity Center, CloudWatch, and SNS — orchestration, not reinvention.

- **Home region:** the region you initially deploy Control Tower into (the lecture's example is `us-east-1`). You can explicitly **allow or deny** other regions, but the **home region is always available and cannot be denied**. Denying Regions is itself a control: the Region deny control is an elective control with preventive guidance. Some global services, such as IAM and Organizations, are exempt from it. [AWS: Region deny control](https://docs.aws.amazon.com/controltower/latest/userguide/region-deny.html).
- **Default OU structure:**
  - **Foundational OU** (default name *Security*) — holds the **Audit** and **Log Archive** accounts.
  - **Custom OU** (default name *Sandbox*) — testing and less-rigid workloads.
- You can add more OUs and accounts, including **nested OUs**, to model real-world structures.
- **Identity:** IAM Identity Center provides SSO and supports **federation** with existing identity stores.
- **Self-service provisioning:** end users can provision new accounts through **Service Catalog**.

Landing zone version 4.0, released on November 17, 2025, makes this structure less fixed. A Security OU is no longer required, but the hub accounts must share one OU. You choose which of the AWS Config, CloudTrail, Security Roles, and AWS Backup integrations to turn on. Turning off the Config integration also requires turning off Security Roles, IAM Identity Center, and Backup. A controls-only option sets up a minimal landing zone with basic Organizations integration. It is meant for organizations that already have their own Organizations setup and mainly want Control Tower's managed controls. [AWS: Control Tower 2025 release notes](https://docs.aws.amazon.com/controltower/latest/userguide/2025-all.html). The course material and the description above cover the full landing zone with all integrations enabled.

### The Two Foundational Accounts

The course calls these the **Log Archive** and **Audit** accounts, and AWS called them *shared accounts* until landing zone 4.0. AWS now calls them, together with the management account, *special accounts*, with new default names: the log archive account is the **CloudTrail administrator** account and the audit account is the **Config aggregator** account. [AWS: Special accounts](https://docs.aws.amazon.com/controltower/latest/userguide/special-accounts.html). The jobs are the same; the main change is where AWS Config logs are stored.

| Course name (4.0 name)                     | Purpose                                                                            | What it holds                                                                                                                                                                                          | Access                                                                                                                                         |
| ------------------------------------------ | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Log Archive** (CloudTrail administrator) | Central, isolated store of logs for **all accounts in the landing zone**           | A central S3 bucket of [CloudTrail](cloudtrail.md) logs. Before 4.0 the bucket also held [AWS Config](config.md) logs                                                                                  | Restricted to compliance and investigation teams; AWS says the logs cannot be changed                                                          |
| **Audit** (Config aggregator)              | Visibility into audit and governance data; home for **third-party auditing tools** | SNS topics for configuration events, aggregated security notifications, and drift; [CloudWatch](cloudwatch.md) for landing-zone-wide metrics. In 4.0, also the dedicated S3 bucket for AWS Config logs | Restricted to security and compliance teams, which get auditor (read-only) and administrator (full-access) cross-account roles to all accounts |

The lecture calls the log archive a "secure, read-only archive" that you must explicitly grant access to. AWS's wording is that access should be restricted and the logs cannot be changed. Read "read-only" as "logs are protected from change", not as a particular IAM setup.

==🟡The audit account reaches other accounts only through code.== The `StackSet-AWSControlTowerSecurityResources` stack creates two roles in it, and the access works as a chain of role assumptions ([AWS: Roles and trust relationships for the audit account](https://docs.aws.amazon.com/controltower/latest/userguide/roles-how.html)). The policies below are copied from that page for the administrator chain. The read-only chain is the same, with `ReadOnly` in place of `Administrator` in each role name.

1. You deploy a [Lambda](lambda.md) function in the audit account and set `aws-controltower-AuditReadOnlyRole` or `aws-controltower-AuditAdministratorRole` as its execution role. The trust policy of both roles allows only the Lambda service to assume them, so a function is the only way to use them. Trust policy of `aws-controltower-AuditAdministratorRole`:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": { "Service": "lambda.amazonaws.com" },
         "Action": "sts:AssumeRole"
       }
     ]
   }
   ```

2. Each of these two roles has an inline policy that allows `sts:AssumeRole` on its matching execution role in any Control-Tower-enrolled account (`arn:aws:iam::*:role/aws-controltower-ReadOnlyExecutionRole` or `.../aws-controltower-AdministratorExecutionRole`). Both roles also have the AWS managed policy `AWSLambdaExecute`. Inline policy `AssumeRole-aws-controltower-AuditAdministratorRole`:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": ["sts:AssumeRole"],
         "Resource": ["arn:aws:iam::*:role/aws-controltower-AdministratorExecutionRole"]
       }
     ]
   }
   ```

3. In each enrolled account, the execution role accepts (trusts) only its matching audit role and cannot be assumed from the console. Through it, the function reads resources (read-only) or makes changes with administrator permissions (administrator) in that account. Trust policy of `aws-controltower-AdministratorExecutionRole`, where `<audit-account-id>` is the audit account's ID:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": {
           "AWS": "arn:aws:iam::<audit-account-id>:role/aws-controltower-AuditAdministratorRole"
         },
         "Action": "sts:AssumeRole"
       }
     ]
   }
   ```

The four roles side by side:

| Role                                          | Where it exists                                                                                                                                                                           | Trusted principal                                              | Permissions                                                                                                                                                            |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `aws-controltower-AuditAdministratorRole`     | Audit account; created by `StackSet-AWSControlTowerSecurityResources`                                                                                                                     | Lambda service                                                 | `AWSLambdaExecute`; inline `sts:AssumeRole` on `aws-controltower-AdministratorExecutionRole` in any account                                                            |
| `aws-controltower-AuditReadOnlyRole`          | Audit account; same stack                                                                                                                                                                 | Lambda service                                                 | `AWSLambdaExecute`; inline `sts:AssumeRole` on `aws-controltower-ReadOnlyExecutionRole` in any account                                                                 |
| `aws-controltower-AdministratorExecutionRole` | Each account enrolled with Control Tower, including the audit account but not the management account (per the 2023 AWS blog post); created by `StackSet-AWSControlTowerBP-BASELINE-ROLES` | `aws-controltower-AuditAdministratorRole` in the audit account | `AdministratorAccess` (blog; the AWS page says only "administrator permissions")                                                                                       |
| `aws-controltower-ReadOnlyExecutionRole`      | Same as above                                                                                                                                                                             | `aws-controltower-AuditReadOnlyRole` in the audit account      | `ReadOnlyAccess` (blog). AWS notes it can read the contents of S3 objects across the organization, while the `SecurityAudit` managed policy gives metadata access only |

AWS notes that the audit account does not let you sign in to other accounts manually. The "blog" entries in the table come from a 2023 AWS blog post, which also explains why the management account is left out: security teams do not usually need the account that holds governance and billing ([AWS blog: Use AWS Lambda with AWS Control Tower Audit account to inspect your multi-account setup](https://aws.amazon.com/blogs/mt/use-aws-lambda-with-aws-control-tower-audit-account-to-inspect-your-multi-account-setup/)).

The documentation page describes the role chain but gives no example functions. The same blog post walks through one: a function that finds **dangling DNS records**, meaning public [Route 53](route53.md) A records that still point to Elastic IP addresses the organization no longer owns. Someone else who later gets that IP address receives the subdomain's traffic. The function works like this:

1. It lists the organization's accounts. The Organizations API is available only in the management account by default, so the post registers the audit account as a delegated administrator and adds `organizations:ListAccounts` to `aws-controltower-AuditReadOnlyRole`. Control Tower guardrails block changes to the audit roles, so the post makes that change through the `AWSControlTowerExecution` role in the management account.
2. It assumes `aws-controltower-ReadOnlyExecutionRole` in each account, skipping the management account.
3. It lists the public hosted zones and their non-alias A records, then calls the EC2 `DescribeAddresses` API for each IP address. An error means the account no longer owns that address.
4. It writes a report to S3. The post notes that the function could instead delete the record with `ChangeResourceRecordSets` by using the administrator role.

The post was published in January 2023 and uses the older audit and log archive names. Its step 1 says to assume `aws-controltower-AuditAdministratorRole` for changes; in the role chain above, that role is the function's execution role, and the role it assumes in each account is `aws-controltower-AdministratorExecutionRole`. The delegated-administrator and role-policy steps in step 1 were not checked against current Control Tower drift behavior.

The post lists other uses: finding which account owns a public IP address, counting the accounts where Security Hub or GuardDuty is turned on, enabling VPC Flow Logs in every account, and listing gp2 [EBS](ebs.md) volumes that could move to gp3. Event-driven remediation is another fit, though the post does not cover it (inference): a Security Hub or [AWS Config](config.md) finding matches an [EventBridge](eventbridge.md) rule, which invokes a function that uses the administrator role in the affected account to fix the resource.

> [!warning] Gotcha
> "Only Lambda can assume these roles" does not keep people out. Anyone in the audit account who has `lambda:CreateFunction` and `iam:PassRole` on `aws-controltower-AuditAdministratorRole` can deploy code that runs with administrator permissions in every enrolled account except the management account. Changing the code of a function that already uses the role needs only `lambda:UpdateFunctionCode`, with no pass at all. Restrict these permissions in the audit account; see [Passing a Role with `iam:PassRole`](iam.md#passing-a-role-with-iampassrole).

> [!tip] Exam Tip
> "Isolated store of CloudTrail/Config logs from every account, protected from change" → **Log Archive account**. "Notifications of governance/security policy changes" or "home for third-party audit tooling" → **Audit account**. Newer material may use the 4.0 names, **CloudTrail administrator** and **Config aggregator**, for the same two accounts.

## Guardrails (Controls)

**Guardrails are rules for multi-account governance.** They are classified along **two independent axes** — don't conflate them.

### Axis 1 — Enforcement level

| Level                    | Behavior                                     |
| ------------------------ | -------------------------------------------- |
| **Mandatory**            | Always applied; you cannot turn them off     |
| **Strongly recommended** | AWS strongly advises enabling                |
| **Elective**             | Optional; for niche or specific requirements |

Control Tower enables the mandatory controls when you register an OU. Landing zone 4.0 changed the mandatory set. It removed several CloudTrail and Log Archive controls that protected resources older landing zones deployed, and added controls for the new CloudTrail and Config integrations. [AWS: Mandatory controls](https://docs.aws.amazon.com/controltower/latest/controlreference/mandatory-controls.html).

### Axis 2: Functional type

| Type             | Mechanism                                                                                                                                                             | What it does                                                        | States                             |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- | ---------------------------------- |
| **Preventative** | AWS Organizations policies: [SCPs](organizations.md#service-control-policies-scps), [RCPs](organizations.md#resource-control-policies-rcps), and declarative policies | **Stops** disallowed actions before they happen                     | Enforced / Not enabled             |
| **Detective**    | [AWS Config rules](config.md#config-rules)                                                                                                                            | **Identifies / flags** non-compliant config after the fact          | Clear / In violation / Not enabled |
| **Proactive**    | [CloudFormation](cloudformation.md) hooks                                                                                                                             | **Blocks** non-compliant resources at deployment, before they exist | —                                  |

Examples — *preventative:* deny use of certain regions; disallow S3 bucket-policy changes in landing-zone accounts. *Detective:* check whether CloudTrail is enabled; check whether any EC2 instance has a public IPv4 address.

The lecture frames the two types around **drift from your governance standards**: detective controls detect accounts that have drifted, and preventive controls stop the drift from happening at all. That is different from the Control Tower [drift](#drift-changing-managed-resources-outside-control-tower) described below, which is about someone changing Control Tower's own resources. The state names in the table come from the course. The AWS pages checked on 2026-12-10 did not list current status values, so treat them as course terms.

Course material describes preventive guardrails as SCPs only. Current Control Tower also implements preventive controls with resource control policies (RCPs) and declarative policies. [AWS: Preventive controls](https://docs.aws.amazon.com/controltower/latest/controlreference/preventive-controls.html); [AWS: Declarative-policy controls launch](https://aws.amazon.com/about-aws/whats-new/2024/12/aws-control-tower-managed-controls-declarative-policies/). An SCP limits what principals in member accounts can do. An RCP limits what anyone can do to resources in member accounts. A declarative policy fixes a service configuration, such as blocking public access to VPC resources. All three are Organizations policy types attached at the OU. A preventive control therefore reaches every account in that OU, including accounts not enrolled in Control Tower.

Because these controls are Organizations policies, Organizations' rules about whom they cover apply. SCPs and RCPs never affect the management account, even when attached at the root, so preventive controls built on them never protect it; keep workloads out of it ([Organizations: Management Account Is Exempt](organizations.md#management-account-is-exempt)). SCPs also can't restrict a management-account role that acts directly on member-account resources, which is a gap RCPs fill; see [Management-Account Principals and Member Resources](organizations.md#management-account-principals-and-member-resources).

> [!warning] Gotcha
> **Preventative guardrails STOP things (SCP). Detective guardrails only IDENTIFY things after the fact (Config).** Detective is *not* blocking — it reports, it does not prevent. Mnemonic: **P**reventative = **P**olicy (SCP) and *Prohibits*; **D**etective = config **D**rift *Discovery*.

> [!tip] Exam Tip
> A modern addition you may see: **proactive controls**, implemented via **CloudFormation hooks**, block non-compliant resources *at deploy time* — before they are even created. For SAA the core distinction remains **preventative (SCP) vs detective (Config)**; treat proactive as a third, deploy-time variant if it appears.

## Account Factory

Automated account provisioning — a "team of robots" that creates, modifies, or deletes AWS accounts on demand.

- **Who can provision:** cloud administrators **or end users** with the right permissions — true self-service.
- **Guardrails auto-applied:** any defined guardrails are automatically attached to newly provisioned accounts.
- **Admin grant:** the provisioning user (or anyone you nominate) can be granted **admin rights** over the new account, within parameters you define.
- **Standardized config (cookie-cutter):** every account ships with baseline **account + network** configuration that you define once, so accounts follow your organization's settings without manual setup.
- **Lifecycle:** accounts can be long-running or short-lived, and can later be **closed or repurposed**. AWS lists update, unenroll, and close as the operations on accounts created through Account Factory. [AWS: Account Factory](https://docs.aws.amazon.com/controltower/latest/userguide/account-factory.html).
- **Interfaces:** the Account Factory page in the Control Tower console, the **Service Catalog** console, or the Service Catalog `ProvisionProduct` API. New accounts are created through an interaction of Control Tower, Organizations, and Service Catalog. [AWS: About AWS accounts in Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/accounts.html). The API route lets you wire account creation into your SDLC: an account for a build stage, a client demo, or a test run. Account Factory for Terraform (AFT) is a separate AWS option for driving the same process from Terraform pipelines.

### The Network Baseline and VPC Overlap

The lecture says the network baseline "could be" configured to avoid addressing overlap between accounts, and the course slide and earlier versions of this page made that a definite feature. AWS's documentation says otherwise. Account Factory creates one VPC in each new account from a single network configuration you set for **all** new Account Factory accounts, with a default range of `172.31.0.0/16`. Subnets inside one VPC don't overlap, but AWS warns that "subnet IP address ranges in the VPCs of all your provisioned accounts could overlap." You can also choose to create accounts with no VPC. When it provisions an account from the console, Control Tower also deletes the AWS default VPC in the governed Regions. [AWS: Configure Account Factory VPC settings](https://docs.aws.amazon.com/controltower/latest/userguide/configuring-account-factory-with-VPC-settings.html); [AWS: Control Tower and VPCs](https://docs.aws.amazon.com/controltower/latest/userguide/vpc-concepts.html).

> [!warning] Gotcha
> A standard network baseline does not give each account a unique range. With the default settings, every Account Factory VPC uses the same CIDR. Overlapping ranges can't be connected with [VPC peering](vpc-peering.md), so if accounts will be connected, plan unique ranges yourself before you provision them.

> [!tip] Exam Tip
> Trigger phrase: "self-service, standardized, automated AWS account creation with guardrails pre-applied" → **Account Factory**.

## Dashboard

The dashboard is the fourth part of Control Tower: one console page for the whole landing zone. AWS describes it as showing provisioned accounts, enabled preventive and detective controls, and noncompliant resources organized by account and OU. [AWS: What is AWS Control Tower?](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html). Detective controls report through it, so it is where you see which accounts are in violation.

## Control Tower vs Organizations

Organizations is the base service, and Control Tower is built on it. The dependency only goes one way. Organizations works on its own. Control Tower always runs on an organization: during setup it either creates a new organization or uses an existing one. [AWS: Govern existing organizations](https://docs.aws.amazon.com/controltower/latest/userguide/importing-existing.html). Organizations provides the tools: the account tree, organization policies, consolidated billing, and [trusted access](organizations.md#integrating-other-aws-services) for other services. You decide how to structure and use them. Control Tower applies a standard design built from those same tools.

|                       | [AWS Organizations](organizations.md)                                   | AWS Control Tower                                                                                                    |
| --------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **What it is**        | The account-grouping and policy *primitive*                             | An *orchestration layer* that builds a governed environment on top of Organizations                                  |
| **Depends on**        | Nothing; usable on its own                                              | An organization, which it creates during setup or adopts                                                             |
| **You get**           | Root, OUs, member accounts, consolidated billing, organization policies | A pre-built landing zone: default OUs, foundational accounts, SSO, baselines, guardrails, dashboard                  |
| **Policies**          | You write SCPs and other policies and attach them yourself              | You enable controls from a managed catalog; Control Tower creates the SCPs, RCPs, Config rules, or hooks behind them |
| **Account creation**  | Console, CLI, or API; you configure each new account                    | Account Factory, with baselines and controls applied automatically                                                   |
| **Logging and audit** | You set up organization trails and Config yourself                      | Centralized in the Log Archive and Audit accounts (4.0: CloudTrail administrator and Config aggregator) during setup |
| **Flexibility**       | High; any structure you design                                          | More opinionated; resources it manages should be changed through Control Tower                                       |
| **Effort**            | You assemble governance yourself                                        | Well-architected by default                                                                                          |

Use Organizations alone when you mainly need consolidated billing and a few SCPs. Use Control Tower when you want a standardized, governed multi-account environment without assembling the logging accounts, SSO, controls, and account provisioning yourself. You are not choosing one instead of the other, because Control Tower always uses Organizations.

### Bringing an Existing Organization Under Control Tower

You can set up a landing zone in an organization you already run. Existing OUs and accounts then appear in Control Tower but are not governed until you **register** each OU. Registering an OU enrolls its accounts. Control Tower adds the `AWSControlTowerExecution` role to each account that is not yet enrolled and enables the mandatory controls on the OU and its accounts. An OU can be registered if it has at most 1,000 accounts. If some accounts fail to enroll, **Re-register OU** retries them. [AWS: Govern existing organizations](https://docs.aws.amazon.com/controltower/latest/userguide/importing-existing.html).

### Enrolling Accounts Created or Invited in Organizations

Accounts made with [Account Factory](#account-factory) are enrolled when they are created. An account that you create in the Organizations console or API, or invite into the organization, becomes a member of the organization but is not enrolled. Control Tower lists it as **Not enrolled**, and it gets no baseline StackSets and no detective controls. If it is in a registered OU, the OU's preventive controls still apply to it, because they are Organizations policies attached to the OU (see [Guardrails](#guardrails-controls)). You can enroll the account later. The steps below follow the AWS enrollment pages checked on 2026-12-11. They were not run in an account.

#### Step 1: Bring the Account into the Organization

- **Create it in Organizations.** The new account starts in the organization root. Organizations creates `OrganizationAccountAccessRole` in it, which lets the management account sign in to it (see [Organizations: role switching](organizations.md#identity-workflow--role-switching)).
- **Invite an existing account.** The account owner must accept the invitation. An invited account does not get `OrganizationAccountAccessRole`, so for the setup in Step 2 you sign in to the account itself.

#### Step 2: Prepare the Account

1. **Remove AWS Config resources.** The account must not have an AWS Config configuration recorder or delivery channel; delete them before enrolling. [AWS Config](config.md) recorders are Regional, so check every Region that Control Tower governs. [AWS: Prerequisites for enrollment](https://docs.aws.amazon.com/controltower/latest/userguide/enrollment-prerequisites.html).
2. **Check Regions and STS.** If the home Region is an opt-in Region, enable it in the account first. AWS STS must not be disabled in the home Region or in any Region that Control Tower supports. [AWS: Enroll an existing account](https://docs.aws.amazon.com/controltower/latest/userguide/quick-account-provisioning.html); [AWS: Account auto-enrollment](https://docs.aws.amazon.com/controltower/latest/userguide/account-auto-enrollment.html).
3. **Check the destination OU's SCPs.** Enrollment fails if the OU's SCPs block resources that the baseline has to create. [AWS: Enroll an existing account](https://docs.aws.amazon.com/controltower/latest/userguide/quick-account-provisioning.html).
4. **Create `AWSControlTowerExecution`, but only for option A in Step 3.** Registering an OU and auto-enrollment add the role themselves. Sign in to the account: through `OrganizationAccountAccessRole` for a created account, or directly for an invited one. Create a role named exactly `AWSControlTowerExecution`, attach the `AdministratorAccess` managed policy, and use this trust policy with the management account's ID ([AWS: Prerequisites for enrollment](https://docs.aws.amazon.com/controltower/latest/userguide/enrollment-prerequisites.html)). AWS also offers a CloudFormation template that creates the role ([AWS: About enrolling existing accounts](https://docs.aws.amazon.com/controltower/latest/userguide/enroll-account.html)).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::<management-account-id>:root" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

#### Step 3: Enroll the Account

There are three ways to enroll. All of them put the account in a registered OU.

| Option                         | Use it when                                                         | Needs `AWSControlTowerExecution` first |
| ------------------------------ | ------------------------------------------------------------------- | -------------------------------------- |
| **A. Enroll in the console**   | You enroll one account                                              | Yes                                    |
| **B. Auto-enrollment**         | You want accounts moved in Organizations to be enrolled from now on | No                                     |
| **C. Register or re-register** | Several accounts share one OU                                       | No; registering the OU adds it         |

**Option A: enroll one account in the console** ([AWS: Enroll an existing account](https://docs.aws.amazon.com/controltower/latest/userguide/quick-account-provisioning.html)):

1. Sign in to the management account as a user with the `AWSServiceCatalogEndUserFullAccess` policy and administrator permissions, not as the root user. The principal must also be added to the **AWS Control Tower Account Factory Portfolio** in Service Catalog.
2. Open the Control Tower **Organization** page, and choose **Accounts only** in the list at the upper right.
3. Select the account and choose **Enroll** from the **Actions** menu. You can also open the account's details page and choose **Enroll account**.
4. Choose a registered OU, choose **Enroll account**, confirm the reminder about the execution role, and choose **Enroll**.
5. The account shows **Enrolling**, then **Enabled** when enrollment succeeds.

The console offers **Enroll** only when the landing zone is not in [drift](#drift-changing-managed-resources-outside-control-tower).

**Option B: turn on auto-enrollment** ([AWS: Account auto-enrollment](https://docs.aws.amazon.com/controltower/latest/userguide/account-auto-enrollment.html); [AWS: Configure auto-enrollment](https://docs.aws.amazon.com/controltower/latest/userguide/configure-auto-enroll.html); [AWS: What's New, November 2025](https://aws.amazon.com/about-aws/whats-new/2025/11/aws-control-tower-automatic-enrollment)):

1. Check that the landing zone runs version 3.1 or later.
2. Turn on auto-enrollment on the landing zone **Settings** page, or call `UpdateLandingZone` with `RemediationTypes` set to `Inheritance Drift`. It is opt-in; you can turn it on at any time after setup.
3. Move the account into a registered OU with the Organizations console, the Organizations `MoveAccount` API, or the Control Tower console. Control Tower enrolls it with the new OU's baselines and controls. This takes from a few minutes to several hours, depending on how many accounts are moving.

With auto-enrollment on, moving an account between registered OUs swaps the old OU's baselines and controls for the new OU's. Moving it to the root or to an unregistered OU unenrolls it. The setting covers only moves made after you turn it on and does not fix drift from earlier moves. It also does not create, change, or terminate Service Catalog provisioned products.

**Option C: register or re-register the OU** ([AWS: Govern existing organizations](https://docs.aws.amazon.com/controltower/latest/userguide/importing-existing.html)):

- If the account's OU is not registered yet, choose **Register OU** in Control Tower. It adds `AWSControlTowerExecution` to every **Not enrolled** account in the OU and enrolls them, for OUs with up to 1,000 accounts.
- If the OU is already registered, choose **Re-register OU** after the accounts meet the prerequisites. It enrolls the accounts not yet enrolled and retries ones that failed. It also updates every account in the OU to the current landing zone, so it takes longer than option A for a single account.

#### Step 4: Check What Enrollment Changed

When the account shows **Enabled**, enrollment has done the following ([AWS: About enrolling existing accounts](https://docs.aws.amazon.com/controltower/latest/userguide/enroll-account.html)):

- Deployed the [baseline StackSets](#the-baseline-stacksets) to the account.
- Applied the OU's mandatory controls.
- Turned on AWS Config to record all resources in the account, and added the Config rules for the detective controls.
- If the landing zone uses the CloudTrail integration, the organization trail now covers the account. Delete any trail of the account's own, or you may pay for both.

Enrolling an existing account does not create a VPC and does not delete existing VPCs, including the default VPC. Account Factory, by contrast, creates a VPC and deletes the default VPC (see [The Network Baseline and VPC Overlap](#the-network-baseline-and-vpc-overlap)).

> [!warning] Gotcha
> With auto-enrollment off, moving an account into a registered OU in Organizations does not enroll it. The account gets the OU's preventive policies but no baselines or detective controls. Enroll it with option A or C, or turn on auto-enrollment before you move accounts. AWS's auto-enrollment page says such moves no longer show inheritance drift once the feature is on, which suggests they show it when it is off (inference).

### Drift: Changing Managed Resources Outside Control Tower

Control Tower does not lock Organizations. You can still change OUs, accounts, and policies in the Organizations console or API. If the change touches something Control Tower manages, Control Tower reports it as **drift**. [AWS: Types of governance drift](https://docs.aws.amazon.com/controltower/latest/userguide/governance-drift.html). Common causes:

- Moving an enrolled account to another OU, or removing it from the organization. With [auto-enrollment](#enrolling-accounts-created-or-invited-in-organizations) on, a move between registered OUs re-enrolls the account in the new OU instead.
- Editing or detaching an SCP that Control Tower created for a registered OU
- Deleting the foundational OU, or disabling Control Tower's trusted access in Organizations
- Changing the RCP or declarative policy behind a control

To repair drift, choose **Reset** on the Landing zone settings page. Reset requires landing zone version 3.1 or later. **Re-register OU** fixes some OU-level drift. It restores the OU's preventive-control SCPs to their default definitions and updates its accounts to the current landing zone. For drift on a single control, call the `ResetEnabledControl` API. [AWS: Resolve drift with Reset and Re-register](https://docs.aws.amazon.com/controltower/latest/userguide/resolve-drift.html).

AWS's guidance is not to modify or detach the SCPs Control Tower creates. For your own rules, create new SCPs in Organizations and attach them to the OU next to Control Tower's. [AWS: Organizations guidance for Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/orgs-guidance.html).

> [!warning] Gotcha
> Drift detection does not cover everything Control Tower relies on. Changes to the `FullAWSAccess` SCP are **not** reported as drift, even though AWS warns they can break Control Tower functionality in unpredictable ways. [AWS: Organizations guidance for Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/orgs-guidance.html).

## Resilience and Scope

Control Tower is governed from the **management account** and operates across the regions you enable; the **home region is always available**. Like Organizations, its account structure and guardrails apply org-wide. See [Resource Scope](../concepts/resource-scope.md) for the global/regional picture.

## Exam Recap — Rapid Fire

- **Control Tower = orchestration**, not a new engine. It drives Organizations, IAM Identity Center, CloudFormation, Config, CloudWatch, CloudTrail, SNS, and Service Catalog.
- **Four parts:** Landing Zone, Guardrails, Account Factory, Dashboard.
- **Landing Zone** = the multi-account environment; has a **home region** (always available; other regions can be allowed/denied).
- **Default OUs:** Foundational/**Security** (holds Audit + Log Archive) and Custom/**Sandbox**. Landing zone 4.0 no longer requires a Security OU.
- **Log Archive** (4.0: **CloudTrail administrator**) = isolated, access-restricted store of logs from every account that can't be changed; CloudTrail logs, plus Config logs before 4.0. **Audit** (4.0: **Config aggregator**) = governance/security change notifications (SNS) + landing-zone-wide monitoring (CloudWatch) + third-party audit tooling + programmatic read-only and admin cross-account roles; in 4.0 it also holds the Config log bucket.
- **Guardrails, two axes:** enforcement (**mandatory / strongly recommended / elective**) and type (**preventative = Organizations policy (SCP, and now also RCP or declarative policy), stops; detective = Config rules, flags only**; proactive = CloudFormation hooks, blocks at deployment).
- **Account Factory** = self-service automated account provisioning, guardrails auto-applied, cookie-cutter account + network baselines, via console / Service Catalog / API. The baseline VPC range is the same for every account by default (`172.31.0.0/16`), so VPCs **can overlap** unless you plan ranges.
- Identities (**Federated + Internal**) both flow through **IAM Identity Center** for SSO and federation.
- **Dependency is one way:** Organizations works alone; Control Tower always runs on an organization (creates one or adopts an existing one, whose OUs you **register** to enroll their accounts).
- **Accounts created or invited in Organizations are not enrolled** until you enroll them: **Enroll** in the console (needs `AWSControlTowerExecution` first), **Register / Re-register OU**, or **auto-enrollment** (landing zone 3.1+, opt-in; moving the account into a registered OU enrolls it).
- **Drift:** editing Control Tower's SCPs, OUs, or enrolled accounts directly in Organizations causes drift; repair with **Reset** (landing zone settings) or **Re-register OU**. Add your own rules as separate SCPs.

## References

- [AWS Organizations](organizations.md) — the underlying account/SCP primitive
- [IAM](iam.md) and [Identity and Access](../concepts/identity-and-access.md) — IAM Identity Center, federation
- [CloudTrail](cloudtrail.md) and [CloudWatch](cloudwatch.md) — logging and monitoring in the foundational accounts
- [Resource Scope](../concepts/resource-scope.md) — global vs regional governance
- [AWS Control Tower Documentation](https://docs.aws.amazon.com/controltower/)
- AWS docs checked 2026-12-11 (enrolling accounts created or invited in Organizations):
  - [Enroll an existing account](https://docs.aws.amazon.com/controltower/latest/userguide/quick-account-provisioning.html) (console steps and permissions)
  - [Prerequisites for enrollment](https://docs.aws.amazon.com/controltower/latest/userguide/enrollment-prerequisites.html)
  - [Enroll an account manually](https://docs.aws.amazon.com/controltower/latest/userguide/enroll-manually.html) (creating the execution role)
  - [Account auto-enrollment](https://docs.aws.amazon.com/controltower/latest/userguide/account-auto-enrollment.html)
  - [Optionally configure auto-enrollment for accounts](https://docs.aws.amazon.com/controltower/latest/userguide/configure-auto-enroll.html)
  - [AWS Control Tower supports automatic enrollment of accounts (What's New, November 2025)](https://aws.amazon.com/about-aws/whats-new/2025/11/aws-control-tower-automatic-enrollment)
- AWS docs checked 2026-12-10:
  - [Special accounts](https://docs.aws.amazon.com/controltower/latest/userguide/special-accounts.html) (4.0 names and log buckets)
  - [Programmatic roles and trust relationships for the audit account](https://docs.aws.amazon.com/controltower/latest/userguide/roles-how.html) (role policies and trust relationships)
  - [How AWS Control Tower works](https://docs.aws.amazon.com/controltower/latest/userguide/how-control-tower-works.html) (StackSets and stack instances)
  - [Resources in the service integration accounts](https://docs.aws.amazon.com/controltower/latest/userguide/shared-account-resources.html) (baseline StackSets by account and landing zone version)
  - [Resource considerations for Account Factory](https://docs.aws.amazon.com/controltower/latest/userguide/account-factory-considerations.html) (resources in member accounts)
  - [Using identity-based policies (IAM policies) for AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/access-control-managing-permissions.html) (`AWSControlTowerStackSetRole`)
  - [The AWSControlTowerExecution role, explained](https://docs.aws.amazon.com/controltower/latest/userguide/awscontroltowerexecution.html)
  - [About enrolling existing accounts](https://docs.aws.amazon.com/controltower/latest/userguide/enroll-account.html) (execution role template)
  - [Configure Account Factory VPC settings](https://docs.aws.amazon.com/controltower/latest/userguide/configuring-account-factory-with-VPC-settings.html)
  - [Overview of AWS Control Tower and VPCs](https://docs.aws.amazon.com/controltower/latest/userguide/vpc-concepts.html)
  - [Region deny control](https://docs.aws.amazon.com/controltower/latest/userguide/region-deny.html)
  - [Account Factory](https://docs.aws.amazon.com/controltower/latest/userguide/account-factory.html)
  - [About AWS accounts in Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/accounts.html)
  - [What is AWS Control Tower?](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html) (dashboard, control types and guidance)
- AWS docs checked 2026-12-09:
  - [Govern existing organizations](https://docs.aws.amazon.com/controltower/latest/userguide/importing-existing.html)
  - [Types of governance drift](https://docs.aws.amazon.com/controltower/latest/userguide/governance-drift.html)
  - [Resolve drift with Reset and Re-register](https://docs.aws.amazon.com/controltower/latest/userguide/resolve-drift.html)
  - [AWS Organizations guidance for Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/orgs-guidance.html)
  - [Preventive controls](https://docs.aws.amazon.com/controltower/latest/controlreference/preventive-controls.html)
  - [Mandatory controls](https://docs.aws.amazon.com/controltower/latest/controlreference/mandatory-controls.html)
  - [Control Tower release notes, January 2025 to present](https://docs.aws.amazon.com/controltower/latest/userguide/2025-all.html) (landing zone 4.0)
  - [Control Tower managed controls using declarative policies (What's New, December 2024)](https://aws.amazon.com/about-aws/whats-new/2024/12/aws-control-tower-managed-controls-declarative-policies/)
- Sushanth Mangalore and Ganesh Prabhu, [Use AWS Lambda with AWS Control Tower Audit account to inspect your multi-account setup](https://aws.amazon.com/blogs/mt/use-aws-lambda-with-aws-control-tower-audit-account-to-inspect-your-multi-account-setup/), AWS Cloud Operations Blog, 16 January 2023; read 2026-12-10
- Adrian Cantrill, AWS Certified Solutions Architect – Associate (SAA-C03): "AWS Control Tower 101" lesson ([Learn Cantrill](https://learn.cantrill.io/)); transcribed and slides reviewed 2026-12-10
- Source: `raw/aws-cert-study-notes/aws-solution-architect/control_tower_101.md`
- Source: user-supplied chat summary comparing Control Tower and Organizations (2026-12-09), checked against the AWS docs above
