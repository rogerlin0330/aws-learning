---
title: AWS Control Tower
type: service
tags: [iam_accounts_and_aws_organisations, control-tower, governance]
certs: [aws-saa]
updated: 2026-12-09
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

The [CloudFormation](cloudformation.md) work is largely done with [StackSets](../patterns/cloudformation-multi-stack.md#stacksets), which deploy the same baseline template as a stack in every enrolled account and Region.

> [!warning] Gotcha
> **IAM Identity Center is the product formerly known as AWS SSO.** The exam may use either name — treat them as the same service. Likewise, AWS has rebranded **"guardrails" as "controls"** in the console; older material (and many exam questions) still says guardrails. Same thing.

## The Four Parts You Must Distinguish

These four terms are the backbone of the topic:

1. **Landing Zone** — the multi-account environment itself. This is what most people *mean* when they say "Control Tower." Everything else surrounds it.
2. **Guardrails (Controls)** — rules that detect or mandate standards across accounts.
3. **Account Factory** — automation that creates, modifies, and deletes accounts in a standardized way.
4. **Dashboard** — single-page oversight of the entire organization.

## Reading the Architecture Diagram

![AWS Control Tower architecture: the whole canvas is the Landing Zone; the Management Account (top-left) runs Control Tower, which drives CloudFormation and Config robots; Account Factory provisions baselined accounts (top-right) behind an SCP guardrail barrier; Federated and Internal identities funnel through IAM Identity Center SSO; the Security/Foundational OU holds the Audit account (SNS + CloudWatch) and Log Archive account (Config + CloudTrail)](../assets/control-tower.png)

Read the diagram in three passes — context bar (top), main objects (center), footer accounts (bottom):

- **The whole canvas is the Landing Zone.** Top-left is the **Management Account** — the account you create Control Tower *from*, exactly like the management account in [Organizations](organizations.md#core-architecture). Top-right are the **Account Factory provisioned accounts**, the fleet the factory churns out.
- **Identities feed in from the left.** Two arrows — **Federated ID** (your existing corporate identity store) and **Internal ID** (identities living in Identity Center) — both point at the **SSO** icon. All identity types funnel through IAM Identity Center for single sign-on.
- **Center — Management Account internals.** Control Tower sits at the top and orchestrates everything, fanning out **CloudFormation** and **Config** (drawn as robots) to do the automation work. **AWS Organizations** provides the structure underneath, with arrows up to the two default OUs: **Custom OU** (default name *Sandbox*) and **Foundational OU** (default name *Security*).
- **The guardrails barrier.** The yellow-and-black hazard strip across the provisioned-accounts region **is** the guardrails. The **SCP** label next to it is a reminder that **preventative guardrails are implemented via Service Control Policies**.
- **Provisioned accounts (top-right)** inherit an **Account Baseline** and a **Network Baseline** — the cookie-cutter configs every new account gets, including non-overlapping VPC IP addressing.
- **Footer — the two foundational accounts**, both living inside the Foundational/Security OU: the **Audit Account** (SNS + CloudWatch) and the **Log Archive Account** (Config + CloudTrail).

## Landing Zone

The landing zone is the feature that lets *anyone* stand up a well-architected multi-account environment. It is **built from** Organizations, AWS Config, CloudFormation, IAM Identity Center, CloudWatch, and SNS — orchestration, not reinvention.

- **Home region:** the region you initially deploy Control Tower into. You can explicitly **allow or deny** other regions, but the **home region is always available and cannot be denied**.
- **Default OU structure:**
  - **Foundational OU** (default name *Security*) — holds the **Audit** and **Log Archive** accounts.
  - **Custom OU** (default name *Sandbox*) — testing and less-rigid workloads.
- You can add more OUs and accounts, including **nested OUs**, to model real-world structures.
- **Identity:** IAM Identity Center provides SSO and supports **federation** with existing identity stores.
- **Self-service provisioning:** end users can provision new accounts through **Service Catalog**.

Landing zone version 4.0, released on November 17, 2025, makes this structure less fixed. A Security OU is no longer required, but the hub accounts must share one OU. You choose which of the AWS Config, CloudTrail, Security Roles, and AWS Backup integrations to turn on. Turning off the Config integration also requires turning off Security Roles, IAM Identity Center, and Backup. A controls-only option sets up a minimal landing zone with basic Organizations integration. It is meant for organizations that already have their own Organizations setup and mainly want Control Tower's managed controls. [AWS: Control Tower 2025 release notes](https://docs.aws.amazon.com/controltower/latest/userguide/2025-all.html). The course material and the description above cover the full landing zone with all integrations enabled.

### The Two Foundational Accounts

| Account         | Purpose                                                                        | Key services                                                                                            | Access model                                                         |
| --------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **Log Archive** | Central, isolated store of logging data for **all enrolled accounts**          | AWS Config + [CloudTrail](cloudtrail.md) logs                                                           | Secure, **read-only** archive; access must be **explicitly granted** |
| **Audit**       | Visibility into audit/governance data; home for **third-party auditing tools** | SNS (governance/security change notifications), [CloudWatch](cloudwatch.md) (landing-zone-wide metrics) | Granted to users needing audit/governance visibility                 |

> [!tip] Exam Tip
> "Isolated, **read-only** store of CloudTrail/Config logs from every account" → **Log Archive account**. "Notifications of governance/security policy changes" or "home for third-party audit tooling" → **Audit account**.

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

Course material describes preventive guardrails as SCPs only. Current Control Tower also implements preventive controls with resource control policies (RCPs) and declarative policies. [AWS: Preventive controls](https://docs.aws.amazon.com/controltower/latest/controlreference/preventive-controls.html); [AWS: Declarative-policy controls launch](https://aws.amazon.com/about-aws/whats-new/2024/12/aws-control-tower-managed-controls-declarative-policies/). An SCP limits what principals in member accounts can do. An RCP limits what anyone can do to resources in member accounts. A declarative policy fixes a service configuration, such as blocking public access to VPC resources. All three are Organizations policy types attached at the OU. A preventive control therefore reaches every account in that OU, including accounts not enrolled in Control Tower.

> [!warning] Gotcha
> **Preventative guardrails STOP things (SCP). Detective guardrails only IDENTIFY things after the fact (Config).** Detective is *not* blocking — it reports, it does not prevent. Mnemonic: **P**reventative = **P**olicy (SCP) and *Prohibits*; **D**etective = config **D**rift *Discovery*.

> [!tip] Exam Tip
> A modern addition you may see: **proactive controls**, implemented via **CloudFormation hooks**, block non-compliant resources *at deploy time* — before they are even created. For SAA the core distinction remains **preventative (SCP) vs detective (Config)**; treat proactive as a third, deploy-time variant if it appears.

## Account Factory

Automated account provisioning — a "team of robots" that creates, modifies, or deletes AWS accounts on demand.

- **Who can provision:** cloud administrators **or end users** with the right permissions — true self-service.
- **Guardrails auto-applied:** any defined guardrails are automatically attached to newly provisioned accounts.
- **Admin grant:** the provisioning user (or anyone you nominate) can be granted **admin rights** over the new account, within parameters you define.
- **Standardized config (cookie-cutter):** every account ships with baseline **account + network** configuration — for example, **VPC IP addressing chosen to avoid overlap**, essential at scale.
- **Lifecycle:** accounts can be long-running or short-lived, and can later be **closed or repurposed**.
- **Interfaces:** Control Tower console, **Service Catalog**, or **APIs** — so it can wire into your SDLC (spin up accounts for a build stage, client demos, or testing).

> [!tip] Exam Tip
> Trigger phrase: "self-service, standardized, automated AWS account creation with guardrails pre-applied" → **Account Factory**.

## Control Tower vs Organizations

Organizations is the base service, and Control Tower is built on it. The dependency only goes one way. Organizations works on its own. Control Tower always runs on an organization: during setup it either creates a new organization or uses an existing one. [AWS: Govern existing organizations](https://docs.aws.amazon.com/controltower/latest/userguide/importing-existing.html). Organizations provides the tools: the account tree, organization policies, consolidated billing, and [trusted access](organizations.md#integrating-other-aws-services) for other services. You decide how to structure and use them. Control Tower applies a standard design built from those same tools.

|                       | [AWS Organizations](organizations.md)                                   | AWS Control Tower                                                                                                    |
| --------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **What it is**        | The account-grouping and policy *primitive*                             | An *orchestration layer* that builds a governed environment on top of Organizations                                  |
| **Depends on**        | Nothing; usable on its own                                              | An organization, which it creates during setup or adopts                                                             |
| **You get**           | Root, OUs, member accounts, consolidated billing, organization policies | A pre-built landing zone: default OUs, foundational accounts, SSO, baselines, guardrails, dashboard                  |
| **Policies**          | You write SCPs and other policies and attach them yourself              | You enable controls from a managed catalog; Control Tower creates the SCPs, RCPs, Config rules, or hooks behind them |
| **Account creation**  | Console, CLI, or API; you configure each new account                    | Account Factory, with baselines and controls applied automatically                                                   |
| **Logging and audit** | You set up organization trails and Config yourself                      | Centralized in the Log Archive and Audit accounts during setup                                                       |
| **Flexibility**       | High; any structure you design                                          | More opinionated; resources it manages should be changed through Control Tower                                       |
| **Effort**            | You assemble governance yourself                                        | Well-architected by default                                                                                          |

Use Organizations alone when you mainly need consolidated billing and a few SCPs. Use Control Tower when you want a standardized, governed multi-account environment without assembling the logging accounts, SSO, controls, and account provisioning yourself. You are not choosing one instead of the other, because Control Tower always uses Organizations.

### Bringing an Existing Organization Under Control Tower

You can set up a landing zone in an organization you already run. Existing OUs and accounts then appear in Control Tower but are not governed until you **register** each OU. Registering an OU enrolls its accounts. Control Tower adds the `AWSControlTowerExecution` role to each account that is not yet enrolled and enables the mandatory controls on the OU and its accounts. An OU can be registered if it has at most 1,000 accounts. If some accounts fail to enroll, **Re-register OU** retries them. [AWS: Govern existing organizations](https://docs.aws.amazon.com/controltower/latest/userguide/importing-existing.html).

### Drift: Changing Managed Resources Outside Control Tower

Control Tower does not lock Organizations. You can still change OUs, accounts, and policies in the Organizations console or API. If the change touches something Control Tower manages, Control Tower reports it as **drift**. [AWS: Types of governance drift](https://docs.aws.amazon.com/controltower/latest/userguide/governance-drift.html). Common causes:

- Moving an enrolled account to another OU, or removing it from the organization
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
- **Default OUs:** Foundational/**Security** (holds Audit + Log Archive) and Custom/**Sandbox**.
- **Log Archive** = isolated, **read-only**, explicitly-granted store of Config + CloudTrail logs for all enrolled accounts. **Audit** = governance/security change notifications (SNS) + landing-zone-wide monitoring (CloudWatch) + third-party audit tooling.
- **Guardrails, two axes:** enforcement (**mandatory / strongly recommended / elective**) and type (**preventative = Organizations policy (SCP, and now also RCP or declarative policy), stops; detective = Config rules, flags only**; proactive = CloudFormation hooks, blocks at deployment).
- **Account Factory** = self-service automated account provisioning, guardrails auto-applied, cookie-cutter account + network baselines (non-overlapping VPC IPs), via console / Service Catalog / API.
- Identities (**Federated + Internal**) both flow through **IAM Identity Center** for SSO and federation.
- **Dependency is one way:** Organizations works alone; Control Tower always runs on an organization (creates one or adopts an existing one, whose OUs you **register** to enroll their accounts).
- **Drift:** editing Control Tower's SCPs, OUs, or enrolled accounts directly in Organizations causes drift; repair with **Reset** (landing zone settings) or **Re-register OU**. Add your own rules as separate SCPs.

## References

- [AWS Organizations](organizations.md) — the underlying account/SCP primitive
- [IAM](iam.md) and [Identity and Access](../concepts/identity-and-access.md) — IAM Identity Center, federation
- [CloudTrail](cloudtrail.md) and [CloudWatch](cloudwatch.md) — logging and monitoring in the foundational accounts
- [Resource Scope](../concepts/resource-scope.md) — global vs regional governance
- [AWS Control Tower Documentation](https://docs.aws.amazon.com/controltower/)
- AWS docs checked 2026-12-09:
  - [Govern existing organizations](https://docs.aws.amazon.com/controltower/latest/userguide/importing-existing.html)
  - [Types of governance drift](https://docs.aws.amazon.com/controltower/latest/userguide/governance-drift.html)
  - [Resolve drift with Reset and Re-register](https://docs.aws.amazon.com/controltower/latest/userguide/resolve-drift.html)
  - [AWS Organizations guidance for Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/orgs-guidance.html)
  - [Preventive controls](https://docs.aws.amazon.com/controltower/latest/controlreference/preventive-controls.html)
  - [Mandatory controls](https://docs.aws.amazon.com/controltower/latest/controlreference/mandatory-controls.html)
  - [Control Tower release notes, January 2025 to present](https://docs.aws.amazon.com/controltower/latest/userguide/2025-all.html) (landing zone 4.0)
  - [Control Tower managed controls using declarative policies (What's New, December 2024)](https://aws.amazon.com/about-aws/whats-new/2024/12/aws-control-tower-managed-controls-declarative-policies/)
- Source: `raw/aws-cert-study-notes/aws-solution-architect/control_tower_101.md`
- Source: user-supplied chat summary comparing Control Tower and Organizations (2026-12-09), checked against the AWS docs above
