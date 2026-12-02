---
title: AWS Directory Service
type: service
tags: [directory-service, active-directory, ad-ds, simple-ad, samba, aws-managed-microsoft-ad, ad-connector, hybrid-edition, trusts, workspaces, domain-join, ldap, kerberos, hybrid-identity, windows]
certs: [aws-saa]
updated: 2026-12-02
---

# AWS Directory Service

AWS Directory Service runs a directory for you inside a [VPC](vpc.md), or connects AWS to a directory you already run. A directory is the store of users, groups, and computers that Windows environments sign in against. The course compares it to [RDS](rds.md): RDS removes the work of running a database server, and Directory Service removes the work of running domain controllers.

It matters for two reasons. Some AWS services need a directory before they work at all; Amazon WorkSpaces is the course's example. Windows workloads on [EC2](ec2.md) also join a domain, so users can sign in to them with directory accounts and administrators can manage them centrally. Directory Service gives both a directory that is **registered with AWS**, which is what those services look for.

There are three main directory types, and each fits a different relationship with an on-premises directory:

| Directory type                                        | Where the directory lives                                               | On-premises relationship                                         |
| ----------------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------- |
| [Simple AD](#simple-ad)                               | In AWS; a Samba 4 server, compatible with only part of Active Directory | None. It works on its own                                        |
| [AWS Managed Microsoft AD](#aws-managed-microsoft-ad) | In AWS; real Microsoft Active Directory                                 | Optional trust with an on-premises Active Directory              |
| [AD Connector](#ad-connector)                         | On-premises only; nothing is stored in AWS                              | Required. It forwards every request to the on-premises directory |

Directory Service is a different job from [IAM](iam.md). IAM decides who may call AWS APIs. A directory signs users in to Windows machines, file shares, desktops, and directory-aware applications. The two meet when directory users sign in to the AWS Management Console or [IAM Identity Center](#which-services-use-a-directory), which gives them an IAM role. See [Identity and Access](../concepts/identity-and-access.md#directories-and-active-directory) for how directories fit with federation.

## What a Directory Is

The lecture starts with directories in general:

- A directory stores **objects** about identities and assets: users, groups, computers, servers, and file shares.
- It holds them in a hierarchical **structure**, an inverted tree, which Active Directory calls a **domain**. Several trees can be grouped into a **forest**.
- Directories are common in corporate Windows environments. Laptops, desktops, and servers **join** the directory, so a user can sign in to any of them with one username and password, and IT staff manage identities and devices in one place.
- The most common directory is **Microsoft Active Directory Domain Services (AD DS)**. The best-known open-source alternative is **Samba**, which implements part of Active Directory's behavior. That partial compatibility is why choosing a directory type matters.

## How Directory Service Works

Every directory type has the same basic shape:

- **It is a private service in a VPC.** You choose a VPC and two subnets in **different Availability Zones**, and the directory's domain controllers (or, for AD Connector, its endpoints) sit in those subnets. Anything that uses the directory has to be in that VPC or reach it over private connectivity, such as VPC peering, [Transit Gateway](transit-gateway.md), [Site-to-Site VPN](site-to-site-vpn.md), or [Direct Connect](direct-connect.md) ([AWS: Simple AD prerequisites](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/simple_ad_getting_started.html), checked 2026-12-01).
- **It is highly available within a Region.** Simple AD and AWS Managed Microsoft AD create two domain controllers in different AZs, and AWS replaces a failed one ([AWS: Simple AD](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/directory_simple_ad.html); [AWS: Managed Microsoft AD](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/directory_microsoft_ad.html)).
- **AWS services use it as a registered directory.** AWS services and features that need a directory, such as WorkSpaces and seamless EC2 domain join, ask for a Directory Service directory ID. They do not use a domain controller you run yourself on EC2 unless it is reached through AD Connector or a trust.

The lecture describes three architectures: an **isolated** directory in AWS, a directory in AWS that is **integrated** with an on-premises directory, and a **proxy** back to the on-premises directory. Those map to Simple AD, AWS Managed Microsoft AD, and AD Connector.

## Simple AD

![Simple AD mode: a standalone directory that uses Samba 4, with its directory tree on the left. Inside the VPC, a Simple AD domain controller in AZ-A and another in AZ-B serve Amazon WorkSpaces in each AZ, and virtual desktop users connect to those WorkSpaces. The slide notes it supports up to 500 users (Small) or 5,000 users (Large), integrates with AWS services so EC2 instances can join and WorkSpaces can use it for logins and management, and is not designed to integrate with an existing on-premises directory such as Microsoft AD.](../assets/directory-service-simple-ad.png)

Simple AD is a standalone managed directory "powered by a Samba 4 Active Directory Compatible Server" ([AWS: Simple AD](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/directory_simple_ad.html), checked 2026-12-01). It gives you a basic domain in AWS: users, groups, Kerberos sign-in, and domain join for Windows and Linux EC2 instances. Anything that can join a Samba domain can join it. In the course's slide, Amazon WorkSpaces in two AZs use it for virtual desktop sign-in.

| Size  | Users       | Approximate objects |
| ----- | ----------- | ------------------- |
| Small | Up to 500   | 2,000               |
| Large | Up to 5,000 | 20,000              |

The course's main point is that Simple AD is **meant to be used alone**. It does not support trust relationships, so it cannot connect to an on-premises Active Directory. It is not a full Active Directory either. AWS lists these as unsupported: MFA, trust relationships, schema extensions, PowerShell and the AD PowerShell cmdlets, Active Directory Administrative Center, the AD Recycle Bin, group managed service accounts, DNS dynamic update, FSMO role transfer, and LDAPS on port 636 with a self-signed certificate ([AWS: Simple AD](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/directory_simple_ad.html); [AWS: What is Directory Service](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html), checked 2026-12-01). If an application needs real Microsoft AD features, Simple AD is the wrong choice.

Which services it works with has changed since the lecture. The lecture lists Chime, Connect, QuickSight, RDS, WorkDocs, WorkMail, WorkSpaces, and the console. AWS's current list has WorkSpaces, AWS Quick Sight (formerly Amazon QuickSight), Amazon WorkMail, console sign-in, and WorkDocs. It marks Amazon Chime, Amazon FSx, RDS for SQL Server, RDS for Oracle, and IAM Identity Center as **not supported** ([AWS: Simple AD](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/directory_simple_ad.html), checked 2026-12-01). WorkDocs still appears in the Directory Service docs, but its own admin guide no longer resolves, so treat it as legacy.

> [!warning] Gotcha
> Simple AD is no longer a general-purpose default. AWS's Simple AD page says it "is no longer open to new customers," and the availability notice recommends AWS Managed Microsoft AD or AD Connector instead. The same notice says existing customers "retain full functionality" and "can continue to create new Simple AD directories", and gives no date ([AWS: Simple AD availability change](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/simple-ad-availability-change.html), checked 2026-12-01). The Region table lists Simple AD in only six Regions: us-east-1, us-west-2, eu-west-1, ap-southeast-1, ap-southeast-2, and ap-northeast-1 ([AWS: Region availability](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/regions.html), checked 2026-12-01).

## AWS Managed Microsoft AD

![AWS Managed Microsoft AD: inside the VPC, a Microsoft AD domain controller in AZ-A and another in AZ-B serve Amazon WorkSpaces in each AZ. Both connect over a VPN to an on-premises directory with two domain controllers and its own users. The slide notes it supports applications that require MS AD schema or schema updates; runs full Microsoft AD DS in 2012 R2 mode for Microsoft AD-aware applications in AWS; its primary running location is in AWS, and trust relationships can be created between AWS and on-premises directory systems; and it is resilient if the VPN fails, because services in AWS can still reach the local directory in Directory Service.](../assets/directory-service-managed-microsoft-ad.png)

AWS Managed Microsoft AD is **real Microsoft Active Directory**, not an emulation. AWS runs it "powered by Windows Server 2019," and the getting-started guide says it "operates at the 2016 Forest and Domain functional levels" ([AWS: Managed Microsoft AD](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/directory_microsoft_ad.html); [AWS: getting started](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_getting_started.html), checked 2026-12-01). The slide's "2012 R2 Mode" is course-era wording.

Because it is real AD DS, it supports what Simple AD cannot:

- **Schema extensions** from an LDIF file, which applications such as Microsoft SharePoint and SQL Server-based software may need ([AWS: schema extensions](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_schema_extensions.html)).
- **Trusts** with other Active Directory domains: incoming, outgoing, or two-way, and forest or external trusts ([AWS: trust relationships](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_setup_trust.html), checked 2026-12-01).
- **MFA** through your RADIUS server, **LDAPS**, and seamless domain join for EC2.
- **More domain controllers.** It starts with two in different AZs, and you can add more later.

The edition sets the size:

| Edition    | AWS sizing                                          | Notes                                 |
| ---------- | --------------------------------------------------- | ------------------------------------- |
| Standard   | Up to 5,000 users or about 30,000 directory objects | For small and midsize organizations   |
| Enterprise | Up to 100,000 users or about 500,000 objects        | Required for multi-Region replication |

Sources: [AWS: What is Directory Service](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html), [AWS: Directory Service FAQs](https://aws.amazon.com/directoryservice/faqs/), and [AWS: multi-Region replication](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_configure_multi_region_replication.html), checked 2026-12-01.

It is managed, so you do not get full control of the domain. AWS creates an organizational unit (OU) for your objects, and your Admin account has rights inside that OU only. "AWS has exclusive control of the Domain Administrator and Enterprise Administrator privileged users and groups" ([AWS: Admin account](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_getting_started_admin_account.html), checked 2026-12-01). An application that insists on Domain Admins rights will not run against it.

Two features extend it beyond one VPC:

- **Directory sharing** lets other AWS accounts, in your organization or by handshake, use one directory. For example, they can join their EC2 instances to it. The consuming accounts need network connectivity to the directory's VPC and pay a sharing fee ([AWS: directory sharing](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_directory_sharing.html)). See [Organizations](organizations.md) for the account structure.
- **Multi-Region replication** (Enterprise only) copies the directory to domain controllers in other Regions, so workloads there get a local directory.

### Trusts with an on-premises directory

The lecture's hybrid design keeps the directory's **primary location in AWS**, adds a trust to the on-premises Active Directory, and runs the trust over a VPN or Direct Connect. AWS's trust guide asks only that the networks be connected and the Active Directory ports be open; VPC peering or Transit Gateway also works when the other domain is in AWS.

What a trust is needed for depends on the service. AWS says AWS enterprise apps such as WorkSpaces, Amazon WorkMail, Quick Sight, IAM Identity Center, and the AWS Management Console need a **two-way** trust to let on-premises users sign in. EC2, RDS, and FSx work with a one-way or two-way trust ([AWS: trust relationships](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_setup_trust.html)).

The slide says the design is resilient if the VPN fails, because services in AWS still reach the directory in Directory Service. That holds for **users and computers that live in the AWS directory**. Users from the on-premises domain who sign in through the trust are authenticated by on-premises domain controllers, so their sign-ins should fail until the link returns. This follows from how Active Directory trusts work; AWS's pages do not describe the failure case.

### Hybrid Edition

**Hybrid Edition** is a newer option that the lecture does not cover. It "allows you to extend your existing Active Directory to the AWS Cloud with AWS Managed Microsoft AD." AWS-managed domain controllers join **your existing forest**, and your directory data replicates to them. Users and groups are then the same on both sides, without a separate AWS domain ([AWS: Hybrid Edition](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/aws-hybrid-directory.html), checked 2026-12-01). AWS's pages disagree on trusts: the Hybrid Edition page says it extends the directory "without needing to establish a trust relationship", while the Managed Microsoft AD overview says it "establishes trust relationships between environments." The pricing page's description, domain controllers that are "part of your existing AD forest," supports the first wording.

Hybrid Edition has prerequisites that the other options do not ([AWS: Hybrid Edition prerequisites](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/create_hybrid_directory_prereqs.html), checked 2026-12-01):

- An existing self-managed AD with at least two writable domain controllers, not read-only ones, at the 2012 R2 or 2016 functional level.
- Two [Systems Manager](ssm.md)-managed servers in the existing domain: hybrid nodes on-premises, or EC2 instances if the domain is in AWS.
- A Domain Admins service account stored in [Secrets Manager](secrets-manager.md) and encrypted with a customer managed [KMS](kms.md) key.
- Network connectivity with the Active Directory ports open, including DNS 53, Kerberos 88, LDAP 389, SMB 445, and NTP 123.

## AD Connector

![AD Connector: inside the VPC, an AD Connector endpoint in AZ-A and another in AZ-B sit next to Amazon WorkSpaces. Both connect over a VPN to an on-premises directory with two domain controllers and the users. The slide notes it allows AWS services that need a directory to use an existing on-premises directory; the primary directory is on-premises, and requests from AWS are proxied back to it; it is only a proxy, with no local functionality; and if private connectivity fails, the AD proxy will not function, interrupting service at the AWS side.](../assets/directory-service-ad-connector.png)

AD Connector is "a directory gateway with which you can redirect directory requests to your on-premises Microsoft Active Directory without caching any information in the cloud" ([AWS: AD Connector](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/directory_ad_connector.html), checked 2026-12-01). It is **only a proxy**. AWS services see a registered directory, but every sign-in and lookup is forwarded to your domain controllers. "All of your directory data remains on your domain controllers" ([AWS: AD Connector prerequisites](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/prereq_connector.html)).

It fits the lecture's scenario: you already have Active Directory on-premises and want to use one AWS service that needs a directory, such as WorkSpaces, without building and running a second directory.

What it needs ([AWS: AD Connector prerequisites](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/prereq_connector.html), checked 2026-12-01):

- **Private connectivity** from the VPC to the on-premises network, through a VPN or Direct Connect.
- Two subnets in different AZs, and TCP/UDP 53, 88, and 389 open from both to your DNS servers and domain controllers. MFA through RADIUS also needs port 1812.
- A **service account** in your domain that can read users and groups. It also needs rights to join and create computer objects if you use seamless domain join or WorkSpaces.

Failure is the trade-off. The connector has no copy of the directory, so **if the VPN or Direct Connect link fails, or the on-premises domain controllers are down, sign-ins through AD Connector stop**, and the AWS services that depend on it are interrupted. Compare that with AWS Managed Microsoft AD, whose directory keeps running in AWS.

Other limits:

- **Size is about throughput, not users.** Small is for a low number of operations per second and Large for a moderate to high number. "There are no enforced user or connection limits," and you can add connectors to spread load ([AWS: AD Connector](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/directory_ad_connector.html)). Older material gives 500 and 5,000 user limits for the two sizes.
- **No trusts or sharing.** It does not support Active Directory transitive trusts and cannot be shared with other AWS accounts. Each connector points at one domain ([AWS: AD Connector best practices](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ad_connector_best_practices.html)).
- **No RDS for SQL Server.** Neither AD Connector nor Simple AD is compatible with it ([AWS: What is Directory Service](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html)).

## Choosing a Directory Type

The lecture's rule of thumb was to start with Simple AD, move to Managed Microsoft AD when you need real Active Directory or a trust, and use AD Connector when you want nothing stored in the cloud. The last two still hold. The first does not, because Simple AD is closed to new customers in most cases. AWS's current guidance ([AWS: What is Directory Service](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html); [AWS: AD Connector best practices](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ad_connector_best_practices.html), checked 2026-12-01):

| Requirement                                                                                               | Choose                                           |
| --------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| A directory in AWS for AWS services and Windows workloads, with real AD features or more than 5,000 users | AWS Managed Microsoft AD                         |
| Applications that need Microsoft AD (schema extensions, SharePoint, SQL Server, RDS for SQL Server)       | AWS Managed Microsoft AD                         |
| A trust with an existing on-premises Active Directory                                                     | AWS Managed Microsoft AD                         |
| The existing on-premises forest extended into AWS, with the same users and groups and no second domain    | AWS Managed Microsoft AD Hybrid Edition          |
| AWS services that need a directory, signing in on-premises users, with no directory data in AWS           | AD Connector                                     |
| A low-scale, low-cost, standalone directory (existing Simple AD customers in supported Regions)           | Simple AD                                        |
| Sign-in for a web or mobile application's customers                                                       | Not Directory Service; use [Cognito](cognito.md) |

The resilience difference is the one the course stresses. Managed Microsoft AD keeps its own directory in AWS, so it survives a link failure. AD Connector depends on the link and the on-premises domain controllers.

## Which Services Use a Directory

| Service                                                       | What the directory does                                                                                                                                                                                                                                          |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Amazon WorkSpaces                                             | Signs users in to their virtual desktops. WorkSpaces Personal now also accepts IAM Identity Center and Microsoft Entra ID directories ([AWS: WorkSpaces directories](https://docs.aws.amazon.com/workspaces/latest/adminguide/manage-workspaces-directory.html)) |
| [EC2](ec2.md) (Windows and Linux)                             | Seamless domain join at launch, so directory users can sign in and Group Policy can manage the instance                                                                                                                                                          |
| [RDS](rds.md) for SQL Server                                  | Windows Authentication; needs AWS Managed Microsoft AD or a self-managed AD, not Simple AD or AD Connector                                                                                                                                                       |
| [Amazon FSx for Windows File Server](fsx.md#active-directory) | Authenticates SMB users and applies Windows file permissions; needs AWS Managed Microsoft AD or a self-managed AD, not Simple AD or AD Connector                                                                                                                 |
| IAM Identity Center                                           | Uses directory users and groups as its identity source (Managed Microsoft AD or AD Connector)                                                                                                                                                                    |
| AWS Management Console                                        | Directory users sign in and receive an [IAM role](iam.md#iam-roles)                                                                                                                                                                                              |
| [Client VPN](client-vpn.md)                                   | Active Directory authentication for VPN users (Managed Microsoft AD or AD Connector)                                                                                                                                                                             |

A WorkSpaces gotcha: shared directories are not supported, and WorkSpaces deregisters a directory that has had no WorkSpaces for 30 consecutive days ([AWS: WorkSpaces directories](https://docs.aws.amazon.com/workspaces/latest/adminguide/manage-workspaces-directory.html), checked 2026-12-01).

[Storage Gateway](storage-gateway.md) SMB file shares can also authenticate against Active Directory; that Active Directory can be on-premises or AWS Managed Microsoft AD.

## Pricing

All three types bill per hour while the directory exists. Rates vary by Region, and the pricing tables did not load for this check, so the figures below are the pricing pages' own worked examples ([AWS: Managed Microsoft AD pricing](https://aws.amazon.com/directoryservice/pricing/); [AWS: Simple AD and AD Connector pricing](https://aws.amazon.com/directoryservice/other-directories-pricing/), checked 2026-12-01):

- **AWS Managed Microsoft AD** bills per domain controller-hour. A directory includes two domain controllers, and each added controller costs the same rate. The Enterprise example in US East (Ohio) is $0.20 per domain controller-hour, or $0.40 per hour for the directory. Sharing costs extra per shared account, and Hybrid Edition is $0.65 per hour in US East (N. Virginia). A 30-day trial includes 1,500 domain controller-hours.
- **Simple AD** bills per domain controller-hour too. The US West (Oregon) examples are $0.025 per hour per controller for Small and $0.075 for Large.
- **Simple AD and AD Connector are free with WorkSpaces** while the directory has active users: at least one per month for Small and 100 for Large.

## Exam Recap

> [!tip] Exam Tip
>
> - **Samba, open source, or a cheap standalone directory** points to **Simple AD**. It has no trusts, no MFA, and no schema extensions, and it does not connect to on-premises AD. AWS has closed it to new customers in most cases, so the lecture's advice to start with Simple AD is out of date.
> - **Real Microsoft AD, schema extensions, SharePoint, SQL Server, RDS for SQL Server, or a trust with on-premises AD** points to **AWS Managed Microsoft AD**. Its primary copy is in AWS, so it keeps working if the VPN fails.
> - **Use the existing on-premises directory, store nothing in AWS** points to **AD Connector**. It is only a proxy and needs a VPN or Direct Connect. If that link or the on-premises domain controllers fail, it stops working.
> - Directory Service is private to a VPC and uses two subnets in different AZs. Services such as **WorkSpaces** and seamless **EC2 domain join** need a directory registered with Directory Service.
> - Directory Service is for corporate Windows identities. Sign-in for a web or mobile application's customers is [Cognito](cognito.md). AWS API permissions are [IAM](iam.md).

## References

- Adrian Cantrill, AWS Certified Solutions Architect – Associate (SAA-C03): "AWS Directory Service". The lecture refers to the older SAA-C01 and SAA-C02 exams.
- [AWS: What is AWS Directory Service](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html) (directory types, choosing, edition sizing, Simple AD limits; checked 2026-12-01)
- [AWS: Simple AD](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/directory_simple_ad.html) (Samba 4, sizes, unsupported features and services; checked 2026-12-01)
- [AWS: Simple AD prerequisites](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/simple_ad_getting_started.html) (two subnets in two AZs; checked 2026-12-01)
- [AWS: Simple AD availability change](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/simple-ad-availability-change.html) (checked 2026-12-01)
- [AWS: Directory Service Region availability](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/regions.html) (checked 2026-12-01)
- [AWS: AWS Managed Microsoft AD](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/directory_microsoft_ad.html) (Windows Server 2019, domain controller pair; checked 2026-12-01)
- [AWS: Managed Microsoft AD getting started](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_getting_started.html) (2016 functional levels, RADIUS MFA, IAM Identity Center requirements; checked 2026-12-01)
- [AWS: Managed Microsoft AD Admin account](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_getting_started_admin_account.html) (checked 2026-12-01)
- [AWS: Trust relationships](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_setup_trust.html) (checked 2026-12-01)
- [AWS: Schema extensions](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_schema_extensions.html)
- [AWS: Directory sharing](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_directory_sharing.html) (checked 2026-12-01)
- [AWS: Multi-Region replication](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_configure_multi_region_replication.html) (Enterprise only; checked 2026-12-01)
- [AWS: Hybrid Edition](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/aws-hybrid-directory.html) and [Hybrid Edition prerequisites](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/create_hybrid_directory_prereqs.html) (checked 2026-12-01)
- [AWS: AD Connector](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/directory_ad_connector.html), [AD Connector prerequisites](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/prereq_connector.html), and [AD Connector best practices](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ad_connector_best_practices.html) (checked 2026-12-01)
- [AWS: Directory Service FAQs](https://aws.amazon.com/directoryservice/faqs/) (edition user counts; checked 2026-12-01)
- [AWS: Managed Microsoft AD pricing](https://aws.amazon.com/directoryservice/pricing/) and [Simple AD and AD Connector pricing](https://aws.amazon.com/directoryservice/other-directories-pricing/) (checked 2026-12-01)
- [AWS: Manage directories for WorkSpaces Personal](https://docs.aws.amazon.com/workspaces/latest/adminguide/manage-workspaces-directory.html) (checked 2026-12-01)
- [AWS: What is AWS Quick](https://docs.aws.amazon.com/quicksight/latest/user/welcome.html) (Quick Sight naming; checked 2026-12-01)
