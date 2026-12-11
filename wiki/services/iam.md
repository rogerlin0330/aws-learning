---
title: IAM — Identity and Access Management
type: service
tags: [iam_accounts_and_aws_organizations, iam, identity, security]
certs: [aws-saa, aws-aip]
updated: 2026-12-10
---

# IAM — Identity and Access Management

IAM is AWS's **Identity Provider (IDP)**: it handles [authentication and authorization](../concepts/identity-and-access.md) — who you are and what you can do. It is a **global** service, not region-specific.

## Core Concepts

- IAM manages: **users**, **groups**, **roles**, and **policies**.
- IAM sits above the network layer — it controls *what actions* are permitted on *which resources*, independent of [VPC](vpc.md) or region boundaries.

## IAM Users

- Represent a **long-term identity**: a human, application, or service account that needs persistent AWS access.
- Username is required; password is optional (some users only need CLI access via access keys, not console access).
- **Access Keys** are the CLI/API equivalent of a username+password:
  - Access Key ID = username
  - Secret Access Key = password (never share this)
- Use **named profiles** in the AWS CLI to manage multiple IAM users across accounts:

  ```shell
  aws configure --profile iamadmin-general
  aws configure --profile iamadmin-production
  aws s3 ls --profile iamadmin-general
  ```

> [!tip] Users vs Roles
> IAM Users = long-term credentials (humans, service accounts). IAM Roles = short-lived temporary credentials — the right choice for [EC2](ec2.md) instances, Lambda functions, and cross-account access. Prefer roles over embedding access keys in code. See [IAM Roles](#iam-roles) below for the full model.

## IAM Groups

An **IAM Group** is a **container of IAM users** that exists purely to simplify permission management — attach a policy once to the group and every member inherits it. A group is **not an identity**: it has no credentials, cannot be logged into, and cannot be referenced by [resource-based policies](#policy-evaluation-and-priority) (only users and roles can).

![IAM Groups overview: groups are organizational containers, users inherit group policies cumulatively with their own, limits and exam pitfalls](../assets/iam-groups-infographic.png)

### Effective Permissions

A user's effective permissions are the **union** of:

- The user's own attached policies (managed + inline)
- Every policy attached to **every group** the user belongs to
- Any applicable resource-based policies

All of these go through the same [evaluation order](#policy-evaluation-and-priority) — any explicit Deny still wins.

### Limits and Rules

| Limit / Rule                           | Value                                              |
| -------------------------------------- | -------------------------------------------------- |
| IAM users per account                  | **5,000** (hard limit)                             |
| Groups a user can belong to            | **10** (hard limit)                                |
| Users per group                        | No limit                                           |
| Groups per account                     | Default **300**, increase via support ticket       |
| Nesting (groups inside groups)         | **Not allowed**                                    |
| Built-in "all users" group             | **Does not exist** — create one yourself if needed |
| Resource policy can reference a group? | **No** — only IAM users and roles                  |
| Group can be logged into?              | **No** — groups have no credentials                |

> [!warning] Gotcha
> Common exam traps: (1) "Add the group to the S3 bucket policy" — **impossible**, resource policies cannot name a group. (2) "Nest the Admins group inside the Engineering group" — **not supported**. (3) "Log in as the DevOps group" — groups have no credentials. (4) Hitting the 10-group-per-user ceiling on accounts with many fine-grained groups.

> [!tip] Exam Tip
> Groups solve **user-management** scale, not identity scale. When the question describes thousands of external users, federation with [roles](#iam-roles) is the answer — groups still don't help past the 5,000-user limit, since each member must be a real IAM user.

## IAM Roles

An **IAM Role** is an AWS identity designed to be **assumed temporarily** by one or more **unknown or numerous principals** — humans, applications, AWS services, or external identities. Roles do not represent a specific person; they represent a *level of access* that a principal can borrow for a limited time.

### Roles vs Users

|                    | IAM User                                  | IAM Role                                                              |
| ------------------ | ----------------------------------------- | --------------------------------------------------------------------- |
| Intended principal | Single, identifiable                      | Multiple or unknown                                                   |
| Lifetime           | Long-term (persistent)                    | Short-term (temporary STS credentials)                                |
| Credentials        | Password / access keys                    | Generated on assume — expire automatically                            |
| Scale ceiling      | Hard limit of **5,000 users per account** | No equivalent per-account ceiling — fits federation, large user bases |
| Mental model       | "This is *me*"                            | "I am *borrowing* this access right now"                              |

When you assume a role, you **become** that role for the credential's lifetime — you do not log in as a user with the role's permissions attached. After the credentials expire, the principal must re-assume the role to get new ones.

### Trust Policy vs Permissions Policy

A role is governed by **two distinct policies**:

| Policy                 | Question it answers                   | Examples of what it lists                                                                                                                                                       |
| ---------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Trust policy**       | *Who* is allowed to assume this role? | IAM users, other roles, AWS services (e.g. `lambda.amazonaws.com`, `ec2.amazonaws.com`), other AWS accounts, federated identity providers (SAML, OIDC, Google/Facebook/Twitter) |
| **Permissions policy** | *What* can the role do once assumed?  | Standard IAM policy: `Action`, `Resource`, `Effect`. Same evaluation rules as for users — see [Policy Evaluation and Priority](#policy-evaluation-and-priority).                |

A principal not listed in the trust policy is denied at the **AssumeRole** step — they never get credentials at all, regardless of what the permissions policy says.

### How AssumeRole Works (STS)

When a role is assumed, AWS's **Security Token Service (STS)** issues short-lived credentials via the `sts:AssumeRole` API:

1. Principal calls `sts:AssumeRole` (or a variant: `AssumeRoleWithSAML`, `AssumeRoleWithWebIdentity`).
2. STS evaluates the role's **trust policy** — is this principal allowed?
3. If allowed, STS returns three values: **Access Key ID**, **Secret Access Key**, and **Session Token**.
4. The principal uses those credentials to call AWS APIs. Every request is authorized against the role's **permissions policy** at call time — so permission changes take effect immediately on in-flight sessions.
5. Credentials expire (typically 15 min – 12 h). To continue, re-assume the role.

#### The Three Credential Values

The three values STS returns ([STS `Credentials` type](https://docs.aws.amazon.com/STS/latest/APIReference/API_Credentials.html)) do different jobs, and a request needs all three.

| Value                 | What it does                                                                                                                                                                                                                                | Sent with each request?                                                                                  |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Access Key ID**     | Identifies the key pair. Temporary STS key IDs start with `ASIA`; long-term IAM user access keys start with `AKIA` ([IAM identifiers](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_identifiers.html#identifiers-unique-ids)). | Yes, in the `Credential` value of the `Authorization` header (or the `X-Amz-Credential` query parameter) |
| **Secret Access Key** | The signing secret. The SDK or CLI uses it to derive the SigV4 signing key and compute the request signature ([Create a signed request](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv-create-signed-request.html)).       | No. It is used only on the client to sign; AWS checks the resulting signature                            |
| **Session Token**     | AWS uses it to validate the temporary credentials ([Use temporary credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_use-resources.html)). AWS does not document what it contains.                           | Yes, as the `X-Amz-Security-Token` header or query parameter (one, not both)                             |

In short, the secret key proves you hold the credentials, and the session token ties them to a valid session. Long-term IAM user access keys have no session token: they are not tied to a session and stay valid until deactivated or deleted. Temporary credentials, by contrast, must include the session token on every call, and in the CLI or SDKs it can be supplied as the `AWS_SESSION_TOKEN` environment variable alongside `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` ([Use temporary credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_use-resources.html)).

> [!warning] Gotcha
> After `aws sts assume-role`, exporting only the access key ID and secret access key is not enough: without `AWS_SESSION_TOKEN`, AWS rejects the requests. Treat the session token as sensitive too. Anyone with all three values can act as the role until the credentials expire; the short lifetime, not secrecy of the token, is what limits the damage.

Because roles are identities, they can also be referenced in **resource policies** (e.g. an S3 bucket policy that grants access to a specific role ARN). Both the role's permissions policy and the resource's policy are evaluated together.

### When to Use Roles

#### AWS service access (e.g. Lambda execution role)

AWS services like Lambda and [EC2](ec2.md) are **not IAM identities** — they have no default permissions of their own. To act on your behalf, the service assumes a role you create:

- The role's **trust policy** trusts the service principal (e.g. `lambda.amazonaws.com`).
- The role's **permissions policy** grants the AWS API actions the workload needs.
- At runtime, the service calls `sts:AssumeRole`, gets temporary credentials, and the workload uses them — no static access keys in code.

AWS calls a role like this a **service role**. Whoever attaches it to the function or instance is *passing* the role to the service and needs `iam:PassRole` permission on it; see [Passing a Role with iam:PassRole](#passing-a-role-with-iampassrole). Some services instead use a **service-linked role** that they create and manage themselves; see [Service-Linked Roles](#service-linked-roles).

This pattern handles unknown-number-of-principals naturally: Lambda might spin up thousands of concurrent execution environments, each assuming the same role independently.

For **EC2** there's one extra wrinkle: a role can't attach to an instance directly — it's wrapped in an **instance profile**, and the profile is what gets attached. The role's temporary credentials are then delivered to the instance through [IMDS](ec2.md#instance-metadata-service-imds). See [EC2 — Instance Roles and Instance Profiles](ec2.md#instance-roles-and-instance-profiles) for the full mechanism (and the credential provider chain that lets the CLI pick them up automatically).

> [!warning] Gotcha
> Never bake long-term IAM user access keys into Lambda code, EC2 user-data, or container images. Use a role instead — temporary credentials, automatic rotation, no secret leakage if code is exposed.

#### Break-glass / emergency access

A **break-glass role** grants elevated permissions for rare emergency situations (3 a.m. incident, service-desk escalation). The principal's day-to-day identity stays read-only or low-privilege; in an emergency they assume the role, the act is logged in [CloudTrail](cloudtrail.md), and credentials expire automatically.

This is far safer than granting permanent admin: privilege escalation becomes a deliberate, auditable event rather than the default state.

#### Identity Federation — corporate IdP

Organizations with an existing identity provider (e.g. Microsoft Active Directory, Okta) integrate it with AWS via roles. Staff log in with their corporate credentials; the IdP issues a SAML assertion; the user (or the console) calls `sts:AssumeRoleWithSAML` to get AWS credentials for a mapped role. Users in a directory registered with [AWS Directory Service](directory-service.md) can also sign in to the console or IAM Identity Center and receive a role; they never become IAM users.

This is essential at scale: the **5,000 IAM users per account** hard limit makes per-employee IAM users impractical for large organizations. With federation, a handful of roles serves an arbitrarily large workforce.

#### Web Identity Federation — mobile/web apps

Apps with millions of end users (ride-share, photo apps) cannot create an IAM user per customer. Instead:

- Users authenticate against an external provider or a [Cognito user pool](cognito.md#user-pools-application-sign-in).
- A [Cognito identity pool](cognito.md#identity-pools-temporary-aws-credentials) can broker the exchange for temporary role credentials; in its enhanced flow, Cognito handles the STS call. Direct STS federation with a supported, trusted provider is another option.
- The role's permissions are typically narrow (e.g. read/write only the user's own DynamoDB rows or S3 prefix).

The app holds temporary credentials at runtime, but no long-term AWS keys need to be embedded in its code. This design scales beyond the 5,000-user limit. If clients only call an application API that validates user pool tokens, they do not need AWS credentials at all.

#### Cross-account access

Roles are the canonical mechanism for granting access between AWS accounts:

- An IAM role lives in account B with a trust policy that trusts account A.
- A user in account A calls `sts:AssumeRole` against the account B role.
- They get credentials that act as identities **inside account B** — resource ownership and billing stay with account B.

When an account is created through [AWS Organizations](organizations.md), Organizations adds an IAM role to the created account, named `OrganizationAccountAccessRole` by default, that grants full administrative permissions in the member account to the management account. IAM users and IAM roles in the management account (including roles that people reach through federation or IAM Identity Center) can switch into the member account without an IAM user there, if their identity policies allow `sts:AssumeRole` on that role. The management account's root user is not the intended caller: AWS states that you can't switch roles in the console while signed in as the root user ([Switch from a user to an IAM role (console)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-console.html)), and root credentials should be kept for the few tasks that require them. Invited accounts do not get the `OrganizationAccountAccessRole` created automatically; it can be created manually. [AWS Organizations: access member accounts](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_access.html), [OrganizationAccountAccessRole](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_access-cross-account-role.html). For human access across many accounts, AWS recommends IAM Identity Center; see [OrganizationAccountAccessRole vs IAM Identity Center](organizations.md#organizationaccountaccessrole-vs-iam-identity-center). [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html).

> [!warning] Gotcha
> The role's trust policy names the management account as `arn:aws:iam::<management-account-id>:root`. That `:root` means **the whole account**, not the root user. The trust policy delegates the decision to the management account, so a caller gets in only if both checks pass: (1) the member account's trust policy trusts the management account, and (2) the caller's own identity policy in the management account allows `sts:AssumeRole` on the role ARN. AWS: "Using the account ARN in the `Principal` element does not limit permissions to only the root user of the account" ([IAM: AWS account principals](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html#principal-accounts)). See also [Resource Policies vs Identity Policies](../concepts/resource-vs-identity-policies.md).

> [!tip] Exam Tip
> External identities — Active Directory users, Google/Facebook accounts, users in other AWS accounts — **cannot directly access AWS resources**. They must assume a role to obtain temporary credentials. Pattern-match this in exam questions: "company has existing AD" or "millions of mobile users" → IAM role + federation, not IAM users.

## Passing a Role with `iam:PassRole`

Many services ask you to choose a role when you configure a resource: the execution role of a Lambda function, the instance profile of an EC2 instance, the stack role of a CloudFormation stack. Choosing it is **passing** the role to the service. Without a check, anyone allowed to create a Lambda function could attach an administrator role to it and run code with more permissions than they have. `iam:PassRole` is that check: the caller needs permission to pass that specific role ([Grant a user permissions to pass a role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html)). The roles being passed are almost always ordinary [service roles](#aws-service-access-eg-lambda-execution-role) that you create. A [service-linked role](#service-linked-roles) is usually not passed at all; see [Service-Linked Roles and `iam:PassRole`](#service-linked-roles-and-iampassrole) for the exception.

- **It is a permission, not an API call.** AWS checks it when the caller makes the service request that names the role, for example `lambda:CreateFunction` with a role ARN. AWS: "no CloudTrail logs are generated for IAM `PassRole`". To audit a pass, look at the [CloudTrail](cloudtrail.md) event that created or changed the resource receiving the role.
- **Scope it to role ARNs.** `"Resource": "*"` lets someone pass any role in the account, including administrator roles.
- **Scope it to a service.** The `iam:PassedToService` condition key limits which service principal the role can be passed to.
- **The console needs to list roles.** To pick a role from a list, the user also needs `iam:ListRoles`, and AWS commonly adds `iam:GetRole` so the user can see the role's details. In AWS's example, `iam:ListRoles` sits in its own statement with `"Resource": "*"`.

Bob's policy below lets him pass one role, and only to Lambda:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::123456789012:role/my-role-for-XYZ",
      "Condition": {"StringEquals": {"iam:PassedToService": "lambda.amazonaws.com"}}
    },
    {
      "Effect": "Allow",
      "Action": "iam:GetRole",
      "Resource": "arn:aws:iam::123456789012:role/my-role-for-XYZ"
    },
    {
      "Effect": "Allow",
      "Action": "iam:ListRoles",
      "Resource": "*"
    }
  ]
}
```

`iam:GetRole` sits in its own statement because only pass-role requests carry the `iam:PassedToService` key; under that condition, `GetRole` would never be allowed. This policy was checked against the IAM documentation only, not run in an account. The lecture's slide grants `iam:ListRoles` and `iam:PassRole` together on one role ARN.

### Role separation

The lecture uses "role separation" for **job** roles, not IAM roles: one group of people creates roles, and another group uses them. A security team writes `my-role-for-XYZ`. Bob, a developer, gets `iam:PassRole` on that role, plus `iam:ListRoles` for the console, but no `iam:CreateRole`, `iam:PutRolePolicy`, or `iam:AttachRolePolicy`. He can configure a service with the role but cannot change what the role allows.

![Lecture slide titled "Service-linked roles - Mgmt.": a red helmet labeled Role has an arrow down into a purple Service icon; Bob has an arrow into the same Service; below, a policy box captioned "PassRole Permissions" allows iam:ListRoles and iam:PassRole on arn:aws:iam::123456789012:role/my-role-for-XYZ, with an arrow from the policy up to Bob](../assets/iam-passrole-lecture-slide.png)

The lecture's slide shows this pattern: the role and Bob both point into the service, and the PassRole policy attached to Bob is what lets him hand the role over. Read it with two corrections. First, the slide is titled "Service-linked roles", but what it shows is passing an ordinary service role such as `my-role-for-XYZ`; a service-linked role is usually assumed by its service with no pass at all (see [Service-Linked Roles and `iam:PassRole`](#service-linked-roles-and-iampassrole)). Second, the slide grants `iam:ListRoles` on the role ARN, while AWS's example grants it on `"*"`, as in Bob's policy above.

The role can hold permissions Bob doesn't have. That is the point of the [CloudFormation stack role](cloudformation.md#stack-roles): Bob can create stacks and pass the stack role, and the role, not Bob, creates the resources. It is also the risk. Whatever the role allows, Bob can do *through* the service, for example by deploying a template or function code that uses those permissions. Keep each passable role narrow, and limit which roles each person can pass.

> [!tip] Exam Tip
> "A developer can create Lambda functions or EC2 instances but gets AccessDenied when choosing a role" means the developer is missing **`iam:PassRole`** on that role. "Let a team deploy without permission to create or edit IAM roles" means pre-created roles plus `iam:PassRole`, for example a CloudFormation stack role. "Stop users from attaching an admin role to their workloads" means scoping `iam:PassRole` to specific role ARNs, optionally with `iam:PassedToService`.

## Service-Linked Roles

Most roles that AWS services use are service roles that **you** create and [pass](#passing-a-role-with-iampassrole) to the service: a Lambda execution role, an [EC2 instance role](ec2.md#instance-roles-and-instance-profiles), a [CloudFormation stack role](cloudformation.md#stack-roles). A **service-linked role** works differently. The service defines it, and the service uses it without anyone handing it over.

![Two ways an AWS service gets a role. Left, a service role that you pass: the security team creates my-role-for-XYZ, which trusts lambda.amazonaws.com; Bob calls CreateFunction with the role ARN; IAM first checks that Bob has iam:PassRole on that role; then Lambda calls sts:AssumeRole on it. A policy snippet grants Bob iam:PassRole on that role ARN with an iam:PassedToService condition of lambda.amazonaws.com. A note says Bob can't create or edit the role, the console also needs iam:ListRoles, and CloudTrail logs CreateFunction, not a PassRole event. Right, a service-linked role that the service owns: Bob calls CreateAutoScalingGroup without naming a role and needs no iam:PassRole; EC2 Auto Scaling creates AWSServiceRoleForAutoScaling under the path /aws-service-role/autoscaling.amazonaws.com/ on first use and assumes it directly. Listed facts: trust and permissions are set by the service and can be viewed, not edited; only the description can be edited; it can be deleted only after its resources are gone; SCPs and RCPs do not restrict it. A red exception box says that if you name a specific service-linked role, such as AWSServiceRoleForAutoScaling_mysuffix, you need iam:PassRole on that role](../assets/iam-service-role-vs-service-linked-role.png)

[Editable Excalidraw source](../assets/iam-service-role-vs-service-linked-role.excalidraw)

### Service Roles vs Service-Linked Roles

AWS defines a service role as "an IAM role that a service assumes to perform actions on your behalf", and a service-linked role as "a type of service role that is linked to an AWS service" ([IAM terms and concepts](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_terms-and-concepts.html)). So every service-linked role is a service role, but the service controls it instead of you.

|                                | Service role                                                          | Service-linked role                                                                                                                                                             |
| ------------------------------ | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Who creates it                 | You                                                                   | The service, automatically or in its setup wizard, or you in IAM, depending on the service                                                                                      |
| Who sets trust and permissions | You                                                                   | The service. "Unless defined otherwise, only that service can assume the roles", and an IAM administrator "can view, but not edit" its permissions                              |
| What you can change            | Anything                                                              | The description. The name cannot change after creation                                                                                                                          |
| Path and name                  | Your choice                                                           | Under `/aws-service-role/<service principal>/`, with a service-defined name such as `AWSServiceRoleForAutoScaling`; some services accept a suffix                               |
| How the service gets it        | You pass it when you configure a resource, which needs `iam:PassRole` | The service assumes it directly. `iam:PassRole` is needed only if you name a specific service-linked role in a request                                                          |
| Deletion                       | Any time; resources that rely on it then lose access                  | Only after the service's resources that use it are deleted                                                                                                                      |
| SCPs and RCPs                  | Apply to it                                                           | Do not restrict it ([SCPs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html), [RCPs](organizations.md#resource-control-policies-rcps)) |
| Examples                       | Lambda execution role, EC2 instance role, CloudFormation stack role   | `AWSServiceRoleForAutoScaling`, [Macie's](macie.md) `AWSServiceRoleForAmazonMacie`, [AWS Config's](config.md) recorder role                                                     |

Sources: [Create a service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create-service-linked-role.html) and [Amazon EC2 Auto Scaling service-linked roles](https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-service-linked-role.html), checked 2026-12-10.

### Service-Linked Role Lifecycle

**Creation.** AWS: "A service might automatically create or delete the role. It might allow you to create, modify, or delete the role as part of a wizard or process in the service. Or it might require that you use IAM to create or delete the role" ([Create a service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create-service-linked-role.html)). For example, EC2 Auto Scaling creates `AWSServiceRoleForAutoScaling` the first time you create an Auto Scaling group. To create one yourself:

```shell
aws iam create-service-linked-role --aws-service-name autoscaling.amazonaws.com
```

**Deletion.** The lecture's one key difference from normal roles is that you can't delete a service-linked role until the service no longer needs it. AWS: "Before you can delete the roles, you must first delete their related resources." `DeleteServiceLinkedRole` does not delete the role immediately. It submits a deletion task and returns a `DeletionTaskId`. If the linked service is still using a resource, the task fails, and `GetServiceLinkedRoleDeletionStatus` returns the reason, usually including the resources that must be deleted first ([DeleteServiceLinkedRole](https://docs.aws.amazon.com/IAM/latest/APIReference/API_DeleteServiceLinkedRole.html)). This protects the service: nobody can break an Auto Scaling group by deleting the role it depends on. Some services recreate their role when needed. Auto Scaling recreates `AWSServiceRoleForAutoScaling` the next time you create a group.

> [!warning] Gotcha
> SCPs "do not affect any service-linked role" ([AWS Organizations: SCPs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)). An SCP that denies an action to every principal in an account does not stop a service from doing that action through its service-linked role. This is deliberate: services that integrate with Organizations depend on those roles. See [Organizations — SCPs](organizations.md#service-control-policies-scps).

### Permissions to Create a Service-Linked Role

Creating a service-linked role is itself an IAM permission. The lecture shows AWS's example policy, which allows an identity to create the service-linked role for one service:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iam:CreateServiceLinkedRole",
      "Resource": "arn:aws:iam::*:role/aws-service-role/SERVICE-NAME.amazonaws.com/SERVICE-LINKED-ROLE-NAME-PREFIX*",
      "Condition": {"StringLike": {"iam:AWSServiceName": "SERVICE-NAME.amazonaws.com"}}
    },
    {
      "Effect": "Allow",
      "Action": ["iam:AttachRolePolicy", "iam:PutRolePolicy"],
      "Resource": "arn:aws:iam::*:role/aws-service-role/SERVICE-NAME.amazonaws.com/SERVICE-LINKED-ROLE-NAME-PREFIX*"
    }
  ]
}
```

The service principal, such as `autoscaling.amazonaws.com`, appears twice: in the role's path inside the `Resource` ARN and in the `iam:AWSServiceName` condition. AWS's documentation warns: "Do not try to guess the service principal, because it is case sensitive and the format can vary across AWS services." Look it up in the service's service-linked role documentation, or in the [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html) table ([Create a service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create-service-linked-role.html)). Deleting a role needs `iam:DeleteServiceLinkedRole` and `iam:GetServiceLinkedRoleDeletionStatus`, and editing the description needs `iam:UpdateRoleDescription`.

### Service-Linked Roles and `iam:PassRole`

The two topics are separate. `iam:PassRole` controls who may hand a role to a service; a service-linked role is normally never handed over, because its service assumes it directly. They meet only when a request names a specific service-linked role. The lecture covers both in one lesson, and its wording blurs that line.

> [!warning] Gotcha
> The lecture describes Bob being able to "take a service linked role and assign it to a service" with PassRole. For most services that is not how service-linked roles work: the service creates the role and assumes it itself, and nobody passes it. `iam:PassRole` is mainly for ordinary service roles (Lambda execution roles, EC2 instance roles, CloudFormation stack roles). It applies to a service-linked role only when a request names a specific one. With EC2 Auto Scaling, if you specify a service-linked role such as a custom-suffix `AWSServiceRoleForAutoScaling_mysuffix` when you create a group, you need `iam:PassRole` on it. If you don't specify a role, the group uses the default `AWSServiceRoleForAutoScaling` and no `iam:PassRole` is needed ([PassRole](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html), checked 2026-12-10).

> [!tip] Exam Tip
> "A role whose permissions are predefined by an AWS service, can't be edited, and can't be deleted while the service uses it" is a **service-linked role**. It does not need `iam:PassRole` unless the request names a specific service-linked role.

## ARNs (Amazon Resource Names)

- Uniquely identify **any resource** in any AWS account.
- Format: `arn:partition:service:region:account-id:resource`
- Examples:
  - `arn:aws:s3:::my-bucket` (S3 is global, no region/account needed)
  - `arn:aws:iam::123456789012:user/alice`
  - `arn:aws:ec2:us-east-1:123456789012:instance/i-1234567890abcdef0`

## IAM Identity Policies

An **identity policy** attaches to an IAM user, group, or role and answers *"what can this identity do?"*. It has no `Principal` element — the identity *is* the implicit principal. AWS's other major policy family — **resource policies** like [S3 bucket policies](s3.md#bucket-policies) and [role trust policies](#trust-policy-vs-permissions-policy) — attach to the *resource* and name the principal explicitly. See [Resource Policies vs Identity Policies](../concepts/resource-vs-identity-policies.md) for how the two combine, including the same-account-union / cross-account-intersection rule.

Every policy is a **JSON document** with one or more statements:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "FullS3Access",
      "Effect": "Allow",
      "Action": ["s3:*"],
      "Resource": ["*"]
    },
    {
      "Sid": "DenySpecificBucket",
      "Effect": "Deny",
      "Action": ["s3:*"],
      "Resource": ["arn:aws:s3:::catgrifs", "arn:aws:s3:::catgrifs/*"]
    }
  ]
}
```

### Statement Fields

| Field      | Description                                             |
| ---------- | ------------------------------------------------------- |
| `Sid`      | Optional statement identifier (recommended)             |
| `Effect`   | `Allow` or `Deny`                                       |
| `Action`   | Single string or array of actions (e.g. `s3:GetObject`) |
| `Resource` | ARN(s) the action applies to                            |

### Policy JSON: Case Sensitivity

Identity policies and [resource policies](../concepts/resource-vs-identity-policies.md) share the same JSON grammar, so these rules apply to both. Different parts of a policy follow different rules — it is **not** uniformly case-sensitive.

**Case-sensitive — must match exactly:**

| Element                 | Required casing | Examples                                                                                                                            |
| ----------------------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Top-level policy keys   | PascalCase      | `Version`, `Statement`, `Sid`, `Effect`, `Principal`, `NotPrincipal`, `Action`, `NotAction`, `Resource`, `NotResource`, `Condition` |
| `Effect` **values**     | PascalCase      | `Allow`, `Deny` — `"allow"` is rejected                                                                                             |
| `Principal` sub-keys    | Specific casing | `AWS`, `Service`, `Federated`, `CanonicalUser`                                                                                      |
| Condition **operators** | PascalCase      | `StringEquals`, `StringEqualsIgnoreCase`, `IpAddress`, `DateGreaterThan`, `Bool`, `ArnLike`, …                                      |

If you write `"effect": "allow"` or `"stringequals": …`, IAM rejects the policy as malformed.

**Case-insensitive at evaluation time, but write in documented casing:**

| Element                                               | Behavior                                                                                                                     |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Action names** (`s3:GetObject`)                     | Matching is case-insensitive — `s3:getobject` evaluates the same — but always write the documented `service:ActionName` form |
| **Condition key names** (`aws:SourceIp`, `s3:prefix`) | The *name* of the key matches case-insensitively; stick to the documented casing                                             |

**Depends on the operator / value:**

| Element                             | Behavior                                                                                                                                                 |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Condition values**                | `StringEquals` is case-sensitive; `StringEqualsIgnoreCase` is not. Choose the operator that matches your intent.                                         |
| **ARNs and resource names**         | Mostly case-sensitive — S3 bucket names are lowercase-only anyway, but object keys, IAM user/role names, KMS aliases, etc. are case-sensitive in the ARN |
| **Tag keys / values in conditions** | Tags are case-sensitive in AWS; pair them with `StringEquals` vs `StringEqualsIgnoreCase` deliberately                                                   |

> [!tip] Exam Tip
> If you see a policy snippet in a question with lowercase `effect`, `allow`, or `stringequals`, the policy is invalid — IAM will not accept it. Element keys and condition operators are PascalCase. ==🟡Action names and condition-key names *match* case-insensitively, but follow the documented casing in real policies==.

## Policy Evaluation and Priority

When multiple statements or policies apply, AWS evaluates them all together:

1. **Explicit Deny** — always wins, regardless of any Allow
2. **Explicit Allow** — grants access if no explicit Deny
3. **Implicit Deny** — default; if nothing explicitly allows, access is denied

![Policy evaluation priority: Explicit Deny → Explicit Allow → Default Deny (Implicit), shown with a JSON policy example where FullAccess Allow and DenyCatBucket Deny coexist](../assets/iam-policy-rule-priority.png)

This applies across all policy sources: user policies, group policies, [resource-based policies](../concepts/resource-vs-identity-policies.md). When a user (e.g. Sally) has multiple policies attached — directly, via a group, or via a resource-based policy — AWS collects all of them and applies the same priority rules across the combined set.

![Multiple IAM policies evaluated together: Sally has Policy 1 and Policy 2 attached directly, belongs to Developers group with Policy 3, and the target resource has its own Resource Policy — all evaluated together](../assets/iam-multiple-policies.png)

See [Identity and Access Concepts](../concepts/identity-and-access.md) for how evaluation works across identity types and SCPs.

> [!tip] Exam Tip
> "Deny overrides Allow" — if any policy in scope has an explicit Deny for an action, the request is denied, full stop.

## Managed vs Inline Policies

### Managed Policies (preferred)

- Reusable — attach to multiple identities
- Update in one place; change propagates to all attached identities
- Two subtypes: **AWS managed** (provided by AWS) and **Customer managed** (you create)

### Inline Policies

- Embedded directly on a single user/group/role
- Used for exceptional, one-off permissions
- Higher management overhead

## IAM vs Network Security

IAM controls *what* you can do (API-level authorization). [VPC](vpc.md) security controls (Security Groups, NACLs) control *network traffic* to your resources. They are complementary, not interchangeable — a resource can be network-reachable but IAM-denied, or IAM-allowed but network-blocked.

## References

- [Identity and Access Concepts](../concepts/identity-and-access.md)
- [Resource Policies vs Identity Policies](../concepts/resource-vs-identity-policies.md)
- [S3 — Bucket Policies](s3.md)
- [VPC — Security Groups & NACLs](vpc.md)
- [EC2 — IAM Roles for instances](ec2.md)
- [AWS IAM Documentation](https://docs.aws.amazon.com/iam/)
- [AWS STS API Reference: Credentials](https://docs.aws.amazon.com/STS/latest/APIReference/API_Credentials.html) (checked 2026-12-08)
- [IAM: Use temporary credentials with AWS resources](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_use-resources.html) (checked 2026-12-08)
- [IAM: Create a signed AWS API request (SigV4)](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv-create-signed-request.html) (checked 2026-12-08)
- [IAM identifiers: unique ID prefixes](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_identifiers.html#identifiers-unique-ids) (checked 2026-12-08)
- [AWS Well-Architected: Break-glass procedures](https://docs.aws.amazon.com/wellarchitected/latest/devops-guidance/ag.sad.5-implement-break-glass-procedures.html)
- [AWS cross-account break-glass example](https://github.com/aws-samples/aws-cross-account-break-glass-example#the-break-glass-user)
- [AWS Organizations: Access member accounts](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_access.html) (checked 2026-12-09)
- [AWS Organizations: OrganizationAccountAccessRole](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_access-cross-account-role.html) (checked 2026-12-09)
- [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) (checked 2026-12-09)
- [IAM: Switch from a user to an IAM role (console)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-console.html) (checked 2026-12-09)
- [IAM JSON policy elements: Principal (AWS account principals)](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.html#principal-accounts) (checked 2026-12-09)
- [IAM: Terms and concepts (service role, service-linked role)](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_terms-and-concepts.html) (checked 2026-12-10)
- [IAM: Create a service-linked role](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create-service-linked-role.html) (checked 2026-12-10)
- [IAM API Reference: DeleteServiceLinkedRole](https://docs.aws.amazon.com/IAM/latest/APIReference/API_DeleteServiceLinkedRole.html) (checked 2026-12-10)
- [IAM: Grant a user permissions to pass a role to an AWS service](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html) (checked 2026-12-10)
- [Amazon EC2 Auto Scaling: Service-linked roles](https://docs.aws.amazon.com/autoscaling/ec2/userguide/autoscaling-service-linked-role.html) (checked 2026-12-10)
- [AWS Organizations: Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) (checked 2026-12-10)
- [AWS services that work with IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html)
- Adrian Cantrill, AWS Certified Solutions Architect – Associate (SAA-C03) ([course](https://learn.cantrill.io/)), IAM lesson: "Service-linked Roles PassRole"
- Source: `raw/aws-cert-study-notes/aws-solution-architect/iam.md`
- Source: `raw/aws-cert-study-notes/aws-solution-architect/iam_users_and_arns.md`
- Source: `raw/aws-cert-study-notes/aws-solution-architect/iam_groups.md`
- Source: `raw/aws-cert-study-notes/aws-solution-architect/iam_identity_policies.md`
- Source: `raw/aws-cert-study-notes/aws-solution-architect/iam_roles.md`
- Source: `raw/aws-cert-study-notes/aws-solution-architect/fundamentals.md`
- Source: `raw/aws-cert-study-notes/aws-solution-architect/iam_service_linked_roles_and_passrole.md`
