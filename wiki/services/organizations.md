---
title: AWS Organizations
type: service
tags: [iam_accounts_and_aws_organisations, organizations, governance]
certs: [aws-saa]
updated: 2026-12-11
---

# AWS Organizations

AWS Organizations lets an enterprise manage **many AWS accounts as a single unit**: one consolidated bill, shared volume discounts and [Savings Plan / Reserved Instance benefits](../patterns/cost-optimization.md), centralized policy guardrails, and a single sign-in path that uses [IAM roles](iam.md#iam-roles) to switch between accounts. It is the answer to almost every SAA exam question about "we have many AWS accounts and want to…".

When a question wants the *whole* well-architected multi-account environment stood up automatically — landing zone, foundational accounts, SSO, guardrails, and account provisioning — the answer is [AWS Control Tower](control-tower.md), which orchestrates Organizations (and turns SCPs into preventative guardrails) on top of this foundation. The dependency is one way: Organizations works without Control Tower, but Control Tower always runs on an organization. Once Control Tower manages an OU, change its SCPs, OUs, and enrolled accounts through Control Tower; editing them here causes [drift](control-tower.md#drift-changing-managed-resources-outside-control-tower).

## Core Architecture

![AWS Organizations overview: management account, root container, OUs, consolidated billing, SCPs](../assets/organization-infographic.png)

| Element                      | What it is                                                                                                                              |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Standard account**         | An AWS account not part of any organization                                                                                             |
| **Management account**       | The account that *creates* the organization. Pays all bills (a.k.a. **payer account**). Formerly called "master."                       |
| **Member account**           | Any other account in the org — either invited (and accepted) or created directly within the org                                         |
| **Root container**           | The top-level container holding all accounts and OUs. Not the same as the AWS account root user                                         |
| **Organizational Unit (OU)** | A nested container of accounts and/or other OUs — groups accounts by business unit, function, or environment (prod/dev/shared services) |

> [!warning] Gotcha
> "Root" is overloaded in AWS. The **Organizations root** is a container at the top of the org tree. The **account root user** is the email-based super-admin of a single AWS account. They are unrelated.

## Hierarchy

```text
Organization
└── Root container
    ├── OU: Production
    │   ├── Account A (member)
    │   └── Account B (member)
    ├── OU: Development
    │   └── Account C (member)
    └── Account M (management — payer)
```

OUs can be nested, allowing complex structures (per-business-unit OU containing per-environment sub-OUs, etc.). [Service Control Policies](#service-control-policies-scps) attach at the root, OU, or account level and apply down the tree.

## Consolidated Billing

The most-tested benefit:

- **Single monthly bill** to the management account; member accounts lose their individual billing methods.
- **Volume discounts** on tiered services (S3 storage, data transfer) aggregate across all accounts — 10 accounts each using 10 TB get billed as one 100 TB customer.
- **Reserved Instance and Savings Plan benefits** are **pooled and shared** across the organization by default (the management account can disable RI/SP sharing per account if desired). An unused RI in account A automatically applies to matching usage in account B.
- See [Cost Optimization](../patterns/cost-optimization.md) for the full SP/RI/Spot picture.

> [!tip] Exam Tip
> When a question describes multiple AWS accounts needing to **maximize Reserved Instance / Savings Plan utilization** or hit higher volume-discount tiers, the answer is **AWS Organizations with consolidated billing** — even if SCPs and governance never come up.

## Account Management

| Action                              | How it works                                                                                                      |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Invite an existing account**      | Org sends an invite; the invited account must accept. Useful for absorbing acquisitions or pre-existing accounts. |
| **Create a new account in the org** | Just provide a unique email — no invite/accept step. New accounts are members from creation.                      |
| **Move an account between OUs**     | Drag-and-drop in console or `move-account` API call. Account is unaffected; only its SCP inheritance changes.     |
| **Remove a member account**         | Account becomes standard again. Must have its own payment method and tax/contact info before leaving.             |

Organizations also gives other services an organization-wide deployment target. CloudFormation [StackSets](../patterns/cloudformation-multi-stack.md#stacksets) with service-managed permissions deploy one template to every account in an OU, and can deploy it automatically to accounts that join the OU later.

## Identity Workflow — Role Switching

Member accounts should generally **not have their own IAM users**. Best practice:

1. Designate a single **login account** — typically the management account or a dedicated "identity" member account.
2. Users log in there using IAM users or — at scale — [identity federation](../concepts/identity-and-access.md#identity-federation) (SAML / corporate IdP).
3. To work in a member account, the user **assumes a [cross-account role](iam.md#when-to-use-roles)** in that account using `sts:AssumeRole`.
4. The console exposes this as a one-click **"Switch Role"** experience.

When you create a new account inside an organization, AWS automatically provisions an IAM role in it, named **`OrganizationAccountAccessRole`** by default, that grants full administrative permissions in the member account to the management account. IAM users and roles in the management account (not its root user) still need permission to call `sts:AssumeRole` on that role before they can switch in; see [IAM — Cross-account access](iam.md#cross-account-access) for why the trust policy's `:root` principal means the account, not the root user. Accounts invited into the organization do not get the role automatically; it can be created manually. [AWS: Access member accounts](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_access.html), [AWS: OrganizationAccountAccessRole](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_access-cross-account-role.html).

See [IAM Roles → Cross-account access](iam.md#cross-account-access) for the underlying mechanics.

### OrganizationAccountAccessRole vs IAM Identity Center

Both give a person temporary credentials for an IAM role in a member account, so neither needs an IAM user there. They differ in where the person's identity lives and how the person is allowed into the role. For centralized human access across accounts, AWS recommends IAM Identity Center (formerly AWS SSO). [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html).

| Aspect                                   | `OrganizationAccountAccessRole`                                                                | IAM Identity Center                                                                                                                                                                                                                                        |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Where the person's identity lives        | An IAM user or role in the management account                                                  | One identity source per organization: the Identity Center directory (the default), Active Directory, or an external IdP such as Okta or Microsoft Entra ID                                                                                                 |
| Where the member-account role comes from | Organizations creates it in accounts it creates; invited accounts need it created manually     | Assigning a user or group with a **permission set** to an account makes Identity Center create a role named `AWSReservedSSO_<permission-set-name>_<unique-suffix>` there; removing every assignment of that permission set in the account deletes the role |
| Who can enter the role                   | Management-account principals that IAM policies you write allow to call `sts:AssumeRole` on it | Identity Center users assigned the permission set for that account. Permission sets don't support custom trust policies; AWS points to account access manager when you need one                                                                            |
| Permissions                              | One role with full administrative permissions                                                  | One role per permission set, built from AWS managed, customer managed, or inline policies, with an optional permissions boundary. One permission set can be assigned to many accounts, and a user can have several                                         |
| How the person signs in                  | Sign in to the management account, then use **Switch Role**                                    | Sign in to the AWS access portal and choose an account and role. The AWS CLI retrieves and refreshes temporary credentials while the portal session is active                                                                                              |
| Who manages the role                     | You, in IAM                                                                                    | Identity Center: it creates, updates, and deletes the role as permission sets and assignments change. AWS does not say whether a manual change in IAM is blocked or overwritten, so manage the role through the permission set                             |

Sources for the table: [OrganizationAccountAccessRole](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_access-cross-account-role.html), [access member accounts](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_access.html), [Identity Center identity sources](https://docs.aws.amazon.com/singlesignon/latest/userguide/manage-your-identity-source.html), [permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html), [referencing permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/referencingpermissionsets.html), [getting role credentials](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtogetcredentials.html).

Role sessions from a permission set last one hour by default, configurable up to 12 hours. [AWS: Set session duration](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtosessionduration.html). The organization's Identity Center instance lives in the management account, and its administration can be delegated to a member account. [AWS: Delegated administration](https://docs.aws.amazon.com/singlesignon/latest/userguide/delegated-admin.html). AWS does not document what the `AWSReservedSSO_` roles' trust policies name or which STS operation creates their sessions, so this page does not state them. If other principals need this access, create your own IAM role whose trust policy names the `AWSReservedSSO_` role ARN, as in AWS's custom trust policy example, instead of changing the Identity Center role. [AWS: Referencing permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/referencingpermissionsets.html).

> [!warning] Gotcha
> An `AWSReservedSSO_` role's name includes a unique suffix. If every assignment is removed and a later assignment recreates the role, it gets a **different suffix**, so a policy that names the old role ARN, such as a KMS key policy, no longer matches. [AWS: Referencing permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/referencingpermissionsets.html).

## Service Control Policies (SCPs)

SCPs are **JSON policy documents** that define **permission boundaries** on AWS accounts. They are AWS Organizations' primary governance lever — used to enforce things like "no one in this OU can disable [CloudTrail](cloudtrail.md)" or "production accounts may only operate in `us-east-1` and `eu-west-1`."

![SCP overview: hierarchy/inheritance, management-account exemption, deny-list vs allow-list, intersection-with-IAM-policies model](../assets/organization-scp-infographic.png)

### The Cardinal Rule: SCPs Restrict, They Never Grant

This is the single most-tested SCP fact:

- An SCP **defines the maximum** of what an account/identity *can* do.
- It does **not** grant permissions on its own, it is for controlling what permission can be granted to an AWS account — to grant permissions, a principal still needs an IAM identity policy that explicitly allows the action.
- **Effective permissions = intersection of (SCP allows) ∩ (Identity policy allows)**.

A user with `AdministratorAccess` in an account whose SCP forbids `s3:*` cannot use S3. The SCP ceiling wins.

![Venn diagram of identity policies (left) and SCPs (right) — effective permissions exist only in the overlap. Left-only region: identity policy allows but is beyond what the SCP allows → denied. Right-only region: SCP allows but no identity policy grants it → denied.](../assets/iam-policy-scp-replationship.png)

The two failure modes the diagram makes explicit:

- **Identity policy allows, SCP doesn't** → denied (the SCP ceiling).
- **SCP allows, no identity policy grants it** → denied (SCPs never grant).

### Attachment Hierarchy and Inheritance

SCPs can attach at three levels and **inherit downward**:

| Attachment                   | Affects                                                           |
| ---------------------------- | ----------------------------------------------------------------- |
| **Organization root**        | Every account in the organization (except the management account) |
| **Organizational Unit (OU)** | Every account in that OU plus all nested OUs                      |
| **Individual account**       | Only that account                                                 |

The effective SCP at any account is the **stack of every SCP along the path** from the root down to (and including) the account.

### Management Account Is Exempt

> [!warning] Gotcha
> **SCPs do not apply to the management account, ever.** A `Deny *` attached at the root has no effect on it. This is by design — AWS guarantees the management account remains able to administer the organization — but it means you cannot use SCPs to lock down the payer.
>
> The practical consequence: **never run production workloads in the management account.** Keep it for billing and org administration; deploy real resources in member accounts where SCPs actually take effect.

### Effect on the Root User

The account **root user** is a special principal that **cannot be restricted by IAM identity policies**. But SCPs **can** indirectly limit it — because SCPs restrict the *account's* allowed actions, the root user can only do things the SCP still permits. This is one of the few mechanisms in AWS that bounds the root user at all.

### Service-Linked Roles Are Not Restricted

SCPs "do not affect any service-linked role" ([AWS: SCPs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)). AWS services that integrate with Organizations act through their [service-linked roles](iam.md#service-linked-roles), so an SCP cannot block those actions. Actions done with ordinary IAM roles, including service roles passed to a service with [`iam:PassRole`](iam.md#passing-a-role-with-iampassrole), are still restricted.

### Deny List vs Allow List

Two ways to structure SCPs:

| Model                                | How it works                                                                                                                             | Trade-off                                                                                                       |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Deny list (default, recommended)** | Keep the default **`FullAWSAccess`** SCP that allows everything; add explicit `Deny` statements to block specific services or conditions | Low admin overhead; new AWS services are automatically permitted as they launch                                 |
| **Allow list**                       | Remove `FullAWSAccess`; attach explicit `Allow` statements naming each permitted service                                                 | More secure but high overhead — every new AWS service has to be added; easy to accidentally block needed access |

When you enable SCPs, AWS automatically attaches a default SCP named **`FullAWSAccess`** to the root, every OU, and every account. This is what makes the org default-permissive — remove it (selectively, at one level) to switch to an allow-list at that scope.

### SCP Policy Evaluation

Same three-tier evaluation as IAM, applied to the SCP-stack:

1. **Explicit Deny anywhere → denied.**
2. **Explicit Allow + no Deny → allowed by the SCP layer.**
3. **No matching Allow → implicit deny.**

Then the result is **intersected with the identity policy's allow set** for the final effective permission.

> [!tip] Exam Tip
> Memorize the **intersection diagram**: effective permissions are the overlap between what the **IAM identity policy allows** and what the **SCP allows**. Anything outside that overlap is denied — whether the SCP says nothing or the identity policy says nothing.

### Typical Uses

- Restrict member accounts to one or more **specific regions** (compliance / data residency)
- Forbid disabling **[CloudTrail](cloudtrail.md)**, **[GuardDuty](guardduty.md)**, **[Config](config.md)**
- Block **IAM user creation** to force federation
- Cap **EC2 instance sizes** in non-prod OUs
- Deny use of **root user access keys**, root login outside MFA, etc.

## Resource Control Policies (RCPs)

An SCP limits what **principals** in member accounts can do. A resource control policy (RCP) limits what can be done **to resources** in member accounts. [AWS: Resource control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html). An RCP applies to every request for a covered resource, whether the caller belongs to your organization or not, and that includes root users. That makes RCPs the tool for organization-wide rules such as "no one outside our organization may read our S3 buckets." An SCP cannot enforce that, because it never applies to principals in other organizations.

RCPs follow the same rules as SCPs:

- **They never grant.** An RCP only sets the maximum permissions. An identity-based or resource-based policy must still allow the request.
- **The management account is exempt.** RCPs don't affect resources in the management account.
- **[Service-linked roles](iam.md#service-linked-roles) are exempt.** RCPs cannot restrict them.
- **Coverage is per service.** Only the services listed on the RCP documentation page support RCPs.

### Management-Account Principals and Member Resources

SCPs can't restrict a role in the management account that acts on member-account resources, so pair them with RCPs. This applies when the role calls the resource directly, because a resource-based policy such as an S3 bucket policy or KMS key policy grants the management account access. The role is then still a management-account principal, so no SCP applies to it. An RCP is scoped by the account that owns the resource, and AWS says it applies "regardless of whether the principals belong to the same organizations or not," so an RCP on the member account restricts this access. AWS does not give this case as an example; the conclusion follows from the wording of the SCP and RCP pages (inference). [AWS: Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html); [AWS: Resource control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html); both checked 2026-12-11. Two limits apply:

- If the role first assumes a role in the member account, such as [`OrganizationAccountAccessRole`](#identity-workflow--role-switching) or Control Tower's `AWSControlTowerExecution`, the session is a member-account principal, and that account's SCPs apply.
- RCPs cover only the services AWS lists, such as S3, KMS, STS, SQS, Secrets Manager, and DynamoDB, but not EC2 itself. They do not restrict service-linked roles or AWS managed KMS keys.

## Declarative Policies

[Control Tower](control-tower.md#axis-2-functional-type) uses RCPs, along with SCPs and declarative policies, to implement some preventive controls. A declarative policy is a third kind of organization policy. It sets a service configuration across the organization, such as blocking public internet access to VPC resources. [AWS: Declarative policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_declarative.html). Whether declarative policies cover the management account is unclear: AWS's Organizations concepts page says in one sentence that a declarative policy attached to the root applies to the management account and in the next that it does not, so this page makes no claim either way (checked 2026-12-11; [AWS: Organizations concepts](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_getting-started_concepts.html)).

## Integrating Other AWS Services

**Trusted access** lets a supported AWS service perform tasks in your organization and its accounts on your behalf. Services such as [Control Tower](control-tower.md), [AWS Config](config.md), and [AWS Backup](aws-backup.md) need it to work across the organization. [AWS: Using Organizations with other AWS services](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrate_services.html). Many services also let the management account register a member account as their **delegated administrator**. That account then manages the service for the whole organization, so day-to-day security tooling such as [GuardDuty](guardduty.md) does not have to run from the management account.

## Resilience and Scope

- AWS Organizations is a **global** service tied to the management account.
- The organization itself has no regional component; SCPs and account structure apply everywhere automatically.

## Common Exam Patterns

| Symptom in question                                                      | Answer                                                                                      |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| "Many accounts, want one bill"                                           | Consolidated billing via Organizations                                                      |
| "Maximize RI / Savings Plan utilization across accounts"                 | Organizations (benefits pool automatically)                                                 |
| "Centralize identity, avoid IAM users in every account"                  | Login account + cross-account role assumption + federation                                  |
| "Prevent accounts from using a forbidden region / disabling CloudTrail"  | SCP attached at the OU                                                                      |
| "Restrict the management account itself"                                 | **Trick** — SCPs do not apply to the management account; move workloads to a member account |
| "Block access to our resources from principals outside the organization" | **RCP**, which governs resources in member accounts regardless of who calls                 |

## References

- [IAM Roles — Cross-account access](iam.md#cross-account-access)
- [Identity and Access — Identity Federation](../concepts/identity-and-access.md#identity-federation)
- [Cost Optimization patterns](../patterns/cost-optimization.md)
- [AWS Organizations Documentation](https://docs.aws.amazon.com/organizations/)
- [AWS Organizations: Access member accounts](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_access.html) (checked 2026-12-09)
- [AWS Organizations: Resource control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html) (checked 2026-12-09; scope and supported services rechecked 2026-12-11)
- [AWS Organizations: Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) (checked 2026-12-11)
- [AWS Organizations: Terminology and concepts](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_getting-started_concepts.html) (declarative policies and the management account; checked 2026-12-11)
- [AWS Organizations: Declarative policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_declarative.html) (checked 2026-12-09)
- [AWS Organizations: Using Organizations with other AWS services](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_integrate_services.html) (checked 2026-12-09)
- [AWS Organizations: OrganizationAccountAccessRole](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_access-cross-account-role.html) (checked 2026-12-09)
- [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) (checked 2026-12-09)
- IAM Identity Center user guide: [identity sources](https://docs.aws.amazon.com/singlesignon/latest/userguide/manage-your-identity-source.html), [permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html), [referencing permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/referencingpermissionsets.html), [getting role credentials](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtogetcredentials.html), [session duration](https://docs.aws.amazon.com/singlesignon/latest/userguide/howtosessionduration.html), [delegated administration](https://docs.aws.amazon.com/singlesignon/latest/userguide/delegated-admin.html) (all checked 2026-12-09)
- Source: `raw/aws-cert-study-notes/aws-solution-architect/organization.md`
- Source: `raw/aws-cert-study-notes/aws-solution-architect/organization_scp.md`
