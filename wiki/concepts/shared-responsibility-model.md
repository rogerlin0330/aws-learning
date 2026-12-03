---
title: Shared Responsibility Model
type: concept
tags: [shared-responsibility, security, compliance, iaas, paas, saas, cloud-service-models, ec2, rds, lambda, s3, dynamodb, patching, encryption, resilience, backups]
certs: [aws-saa]
updated: 2026-12-02
---

# Shared Responsibility Model

The shared responsibility model is AWS's statement of which parts of security it handles and which parts you handle. AWS summarizes it as security **"of" the cloud** (AWS) versus security **"in" the cloud** (you) ([AWS: Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)). The split is not one fixed line. It moves with every service you choose, so it is worth asking "what does AWS manage here, and what do I?" for each service in this wiki.

## Cloud Service Models: Where the Line Comes From

The model builds on the cloud service models. Picture a system as a stack of layers, from the building at the bottom to the user-facing interface at the top. In each model, the vendor manages the lower layers and the customer manages the rest.

![Cloud service models compared as five columns (On Premises, DC Hosted, IaaS, PaaS, SaaS), each a stack of ten layers from Facilities at the bottom to Interface at the top. Blue layers are managed by the customer and red layers by the vendor. On Premises is all blue. DC Hosted has only Facilities in red. IaaS is red from Facilities up to Hypervisor. PaaS is red up to Runtime. SaaS is red throughout.](../assets/shared-responsibility-cloud-service-models.png)

| Model                  | Vendor manages                                  | Customer manages                                                   | Example                                                |
| ---------------------- | ----------------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------ |
| On premises            | Nothing                                         | Everything, from the building to the interface                     | Your own data center                                   |
| DC hosted (colocation) | Facilities (space, power, cooling)              | Infrastructure and everything above it                             | Renting rack space                                     |
| IaaS                   | Facilities, infrastructure, servers, hypervisor | Operating system, container, runtime, data, application, interface | [EC2](../services/ec2.md)                              |
| PaaS                   | Everything up to and including the runtime      | Data, application, interface                                       | [Lambda](../services/lambda.md) with a managed runtime |
| SaaS                   | Everything; the customer uses the product       | Their data and how they use it                                     | A hosted email or CRM product                          |

The lecture uses this chart to introduce the idea that responsibility is split between the customer and the vendor. In the IaaS column, AWS handles the facilities, the storage and networking infrastructure, the EC2 hosts, and the hypervisor. You manage the operating system and everything above it.

> [!warning] Gotcha
> The SaaS column is all vendor-managed in the slide, but a SaaS customer still owns their accounts, their data, and how they share it. No service model moves the data owner's responsibility for access and data to the vendor.

## Security "of" the Cloud vs "in" the Cloud

The AWS model applies the same idea to the whole platform, from a security point of view.

![Shared Responsibility Model slide. Customer (blue): responsibility for security 'in' the cloud, covering customer data; platform, applications, identity and access management; operating system, network and firewall configuration; and three encryption boxes: client-side data encryption, integrity and authentication; server-side encryption (file system and/or data); networking traffic protection (encryption, integrity, identity). AWS (orange): responsibility for security 'of' the cloud, covering software; compute, storage, database, networking; hardware/AWS global infrastructure; Regions, Availability Zones, edge locations.](../assets/shared-responsibility-model.png)

**AWS: security of the cloud.** AWS protects "the infrastructure that runs all of the services offered in the AWS Cloud", which it describes as "the hardware, software, networking, and facilities that run AWS Cloud services" ([AWS: Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/), checked 2026-12-02). Reading the slide from the bottom up:

1. The global infrastructure: [Regions, Availability Zones, and edge locations](resource-scope.md). You cannot see or control the physical security of these, and you do not need to.
2. The hardware that runs in them.
3. The foundation services: compute, storage, database, and networking.
4. The software that delivers those services, such as the hypervisor and the AWS console and APIs.

**Customer: security in the cloud.** Everything you build or configure on top of those services:

- **Customer data:** classifying it, protecting it, and making sure it is backed up.
- **Platform, applications, and identity and access management:** your application code, and who can do what, through [IAM](../services/iam.md) users, roles, and policies (see [Identity and Access](identity-and-access.md)).
- **Operating system, network, and firewall configuration:** where you have an OS (EC2), patching and hardening it; [security groups and NACLs](../services/vpc.md#security-groups-sg); firewalls inside the guest.
- **Client-side encryption, integrity, and authentication:** data your application encrypts before sending it to AWS.
- **Server-side encryption:** whether and how data is encrypted at rest, and with which keys (see [KMS](../services/kms.md)).
- **Network traffic protection:** TLS certificates on your servers, and encryption between your servers (see [TLS/HTTPS](tls-https.md)).

> [!tip] Exam Tip
> "Of" the cloud is AWS: physical security, hardware, the hypervisor, and the global infrastructure. "In" the cloud is you: data, IAM, guest OS patching, security group rules, and encryption choices. A question about a data center, a host, or the hypervisor points to AWS. A question about who can access the data, or a misconfigured security group or bucket policy, points to you.

## The Line Moves with Each Service

The lecture says you take responsibility "for the operating system upwards". That is true for EC2, the lecture's example, but not for every service. AWS says the customer's share "will be determined by the AWS Cloud services that a customer selects", and that this "determines the amount of configuration work the customer must perform" ([AWS: Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/), checked 2026-12-02). The more AWS manages, the higher the line sits, but some duties never move.

| Service type                     | Example                                                      | AWS manages                                                                                                                                                                                                                                                                                                                                                                    | You manage                                                                                                                                                                                                                                                        |
| -------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Infrastructure (IaaS)            | [EC2](../services/ec2.md#shared-responsibility-iaas-line)    | Facilities, hosts, hypervisor                                                                                                                                                                                                                                                                                                                                                  | Guest OS "including updates and security patches", software on it, VPC and security group configuration, credentials used to connect, and the instance's IAM role ([AWS: Security in EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security.html)) |
| Managed database                 | [RDS](../services/rds.md#shared-responsibility-position)     | Host OS and engine software, backups and replication processes. OS and engine updates are applied in a weekly maintenance window you can choose; required security and reliability patches are applied automatically after their apply date ([AWS: Maintaining a DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.Maintenance.html)) | Security groups, IAM permissions to manage RDS, database users and logins, encryption at rest, and TLS connections ([AWS: Security in RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.html))                                             |
| Abstracted services              | [S3](../services/s3.md), [DynamoDB](../services/dynamodb.md) | Infrastructure, OS, and platform; you only use the service endpoints                                                                                                                                                                                                                                                                                                           | Your data, including encryption options, classifying it, and IAM permissions ([AWS: Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/))                                                                                 |
| Functions with a managed runtime | [Lambda](../services/lambda.md)                              | The OS and runtime. Lambda "keeps managed runtimes and their corresponding container base images up to date with patches" ([AWS: Lambda runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html))                                                                                                                                                          | Function code and libraries, the execution role, and moving to a new major language version when a runtime is deprecated                                                                                                                                          |

Two Lambda cases move part of the line back to you:

- **Custom runtimes:** "You control the runtime contents, patching, and lifecycle, including deprecation" ([AWS: Lambda runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html)).
- **Container images:** AWS updates its Lambda base images, but a deployed image does not change. "To use the updated base image, you must rebuild your container image" and redeploy ([AWS: Create a Lambda function using a container image](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html)).

[RDS Custom](../services/rds.md#shared-responsibility-position) is a useful middle case: AWS owns the hardware, you own optimization, and OS and database patching, backups, high availability, and scaling are shared. Container launch types work the same way. [ECS](../services/ecs.md) or [EKS](../services/eks.md) on EC2 leave the hosts to you, while Fargate moves them to AWS (see [Compute Packaging Changes the Management Line](../overview.md#compute-packaging-changes-the-management-line)).

> [!warning] Gotcha
> "AWS manages it" means AWS manages the service, not your configuration of it. AWS secures the S3 service, but a bucket policy that makes objects public is your mistake. AWS patches the RDS engine, but a security group open to `0.0.0.0/0` on the database port is yours to fix.

### Server-side encryption is your choice, even when AWS does the work

The slide lists server-side encryption under the customer. AWS performs the encryption. Your part is deciding to use it, choosing the type and keys, and controlling access to those keys. Some services now set a secure default. Since January 5, 2023, S3 encrypts all new object uploads with SSE-S3, and this cannot be turned off for new objects. Objects uploaded before then are not encrypted automatically ([AWS: S3 default encryption FAQ](https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-encryption-faq.html), checked 2026-12-02). Choosing SSE-KMS with a customer managed key, and writing its key policy, is still your decision (see [S3 object encryption](../services/s3.md#object-encryption--sse-and-cse)).

## Inherited, Shared, and Customer-Specific Controls

For compliance work, AWS divides IT controls into three groups ([AWS: Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/), checked 2026-12-02):

| Control type      | Meaning                                                                                                 | AWS example                                                                                                                                                                                                                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Inherited         | Controls "a customer fully inherits from AWS"                                                           | Physical and environmental controls                                                                                                                                                                                                                                                            |
| Shared            | Apply to both the infrastructure and customer layers, "in completely separate contexts or perspectives" | **Patch management:** AWS patches the infrastructure; you patch your guest OS and applications. **Configuration management:** AWS configures its infrastructure devices; you configure your guest OS, databases, and applications. **Awareness and training:** each side trains its own staff. |
| Customer-specific | Controls "solely the responsibility of the customer" based on what they deploy                          | Service and communications protection, or zone security (routing or zoning data within specific security environments)                                                                                                                                                                         |

Patching appears in the shared row because both sides patch different things. "Who patches?" depends on which layer is meant.

To find out which controls you inherit, AWS points to third-party audit reports. These reports are available through [AWS Artifact](https://aws.amazon.com/artifact/), and the controls they cover show what is left for you to implement.

## Resilience Follows the Same Split

AWS applies the same idea to availability. AWS is responsible for "resiliency of the cloud", the infrastructure that runs its services. You are responsible for "resiliency in the cloud", and that share again depends on the services you choose ([AWS: Shared Responsibility Model for Resiliency](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/shared-responsibility-model-for-resiliency.html), checked 2026-12-02):

- With EC2, you do all the resilience work: spreading instances across Availability Zones, self-healing with [EC2 Auto Scaling](../services/ec2-auto-scaling.md), and building resilient applications. A single instance is only as resilient as its AZ (see [Resource Scope](resource-scope.md)).
- With S3 or DynamoDB, AWS runs the infrastructure, OS, and platform.
- In both cases, AWS says "you are responsible for managing resiliency of your data including backup, versioning, and replication strategies". This matches the lecture's point that you must make sure your data is backed up. Services such as [AWS Backup](../services/aws-backup.md), [S3 Versioning](../services/s3.md), and [S3 Replication](../services/s3.md) are tools for this, but you still have to configure them.

## Why It Matters

The lecture introduces the model early in the course as a lens rather than a topic to memorize. For each new service, work out which parts AWS manages and which you manage. For example: deploying an EC2 instance into a [VPC](../services/vpc.md) leaves the OS and network rules to you, while deploying an [RDS](../services/rds.md) database inside a VPC leaves the database configuration and network access to you but not the OS.

Exam questions on this topic usually describe a task and ask who owns it. Use these steps:

1. Identify the service and its type (infrastructure, managed, abstracted, or serverless).
2. Find the layer the task belongs to (physical, hypervisor, OS, runtime, application, data, or access).
3. If the layer sits below what the service exposes to you, AWS owns it. Otherwise you do.
4. Data, IAM, and configuration choices always stay with you.

## References

- Adrian Cantrill, AWS Certified Solutions Architect – Associate (SAA-C03): "Shared Responsibility Model" lesson ([Learn Cantrill](https://learn.cantrill.io/)); slides reproduced above
- [AWS: Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) (of vs in the cloud, variation by service, EC2 and S3/DynamoDB examples, inherited/shared/customer-specific controls; checked 2026-12-02)
- [AWS: Shared Responsibility Model for Resiliency](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/shared-responsibility-model-for-resiliency.html) (Disaster Recovery of Workloads on AWS whitepaper; checked 2026-12-02)
- [AWS: Security in Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security.html) (checked 2026-12-02)
- [AWS: Security in Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.html) and [Maintaining a DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.Maintenance.html) (checked 2026-12-02)
- [AWS: Lambda runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html) and [Create a Lambda function using a container image](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html) (managed, custom, and container image patching; checked 2026-12-02)
- [AWS: S3 default encryption FAQ](https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-encryption-faq.html) (SSE-S3 for all new uploads since 2023-01-05; checked 2026-12-02)
- [AWS Artifact](https://aws.amazon.com/artifact/) (third-party audit reports)
