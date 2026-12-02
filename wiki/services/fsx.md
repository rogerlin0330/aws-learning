---
title: Amazon FSx
type: service
tags: [fsx, file-storage, fsx-for-windows, fsx-for-lustre, fsx-for-ontap, fsx-for-openzfs, smb, nfs, lustre, posix, hpc, active-directory, multi-az, shadow-copies, vss, dfs, deduplication, s3, data-repository, lazy-loading, scratch, persistent, intelligent-tiering, backups]
certs: [aws-saa]
updated: 2026-12-02
---

# Amazon FSx

Amazon FSx runs well-known third-party file systems as a managed AWS service. You choose a file system type, a VPC, subnets, capacity, and throughput; AWS runs the file servers, disks, patching, replication, and backups. Clients reach the file system through network interfaces in your [VPC](vpc.md), the same private-networking model as [EFS](efs.md).

The lectures describe it in RDS terms: you consume **file shares** (or a file system), and the servers behind them are hidden. In the block / file / object model of [Storage Fundamentals](../concepts/storage.md#file-storage), every FSx type is **file storage**.

There are four FSx types. AWS maps them to what a customer already runs ([AWS: Choosing an Amazon FSx file system](https://aws.amazon.com/fsx/when-to-choose-fsx/), checked 2026-12-02):

| FSx type                                                    | Pick it for                                               | Protocols                 | Deployment options                    |
| ----------------------------------------------------------- | --------------------------------------------------------- | ------------------------- | ------------------------------------- |
| [FSx for Windows File Server](#fsx-for-windows-file-server) | Microsoft Windows Server file shares                      | SMB 2.0 to 3.1.1          | Single-AZ or Multi-AZ                 |
| [FSx for Lustre](#fsx-for-lustre)                           | Lustre or other parallel file systems (HPC, ML, big data) | Lustre client (POSIX)     | Single-AZ only: scratch or persistent |
| FSx for NetApp ONTAP                                        | NetApp ONTAP or other NAS appliances                      | NFS, SMB, iSCSI, and NVMe | Single-AZ or Multi-AZ                 |
| FSx for OpenZFS                                             | ZFS or other Linux-based file servers                     | NFS 3 to 4.2              | Single-AZ (non-HA or HA) or Multi-AZ  |

The two lectures cover only Windows File Server and Lustre. ONTAP and OpenZFS are listed here so the family is complete. ONTAP is the only FSx type that serves NFS, SMB, and block (iSCSI and NVMe) from one file system ([AWS: What is FSx for ONTAP](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/what-is-fsx-ontap.html)). OpenZFS offers Multi-AZ (HA), Single-AZ (HA), and Single-AZ (non-HA); the HA types fail over "typically within 60 seconds" ([AWS: OpenZFS availability and durability](https://docs.aws.amazon.com/fsx/latest/OpenZFSGuide/availability-durability.html)).

> [!tip] Exam Tip
> The lecture's rule of thumb: **Windows, SMB, Active Directory, DFS, or VSS** means **FSx for Windows File Server**. **Lustre, HPC, POSIX, machine learning, big data, financial modelling, or SageMaker with a high-performance file system** means **FSx for Lustre**. A shared file system for **Linux** with no high-performance or Lustre wording means [EFS](efs.md).

## FSx for Windows File Server

FSx for Windows File Server provides "fully managed Microsoft Windows file servers, backed by a fully native Windows file system" ([AWS: What is FSx for Windows File Server](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/what-is.html), checked 2026-12-02). It is a real Windows file server, not an emulation, so it behaves the way Windows administrators and users expect: NTFS permissions, SMB shares, Active Directory sign-in, shadow copies, DFS, and deduplication.

The lecture places it among the services that improved AWS's support for Windows environments, and frames the main exam decision as **FSx versus EFS**: both are shared network file systems, EFS for Linux over NFS, FSx for Windows over SMB.

### Architecture

![FSx for Windows File Server architecture from the lecture: on the left, a VPC with two Availability Zones, AZ-A and AZ-B, each with two private subnets. One subnet in each AZ holds a Directory Service (DS, Microsoft AD) domain controller and an FSx file server; the other holds Amazon WorkSpaces desktops connected to FSx. Labels say it supports managed or self-managed AD (on-premises), single or Multi-AZ deployment, volume shadow copies (file level versioning), a native Windows file system with de-duplication (sub file), Distributed File System (DFS), KMS at-rest encryption and enforced encryption in transit, and performance of 8 MB/s to 2 GB/s, hundreds of thousands of IOPS, and under 1 ms latency. An arrow from FSx points to the share path \\fs-xxx123.animals4life.org\catpics. On the right, a corporate network connected by VPN or Direct Connect holds four users and the label "Accessed via SMB"](../assets/fsx-windows-architecture.png)

The lecture's example is an Animals4life VPC connected to a corporate network by a VPN or [Direct Connect](direct-connect.md):

1. The VPC has two Availability Zones, each with private subnets.
2. FSx needs Active Directory for its users and permissions, so the design starts with a directory. It can be [AWS Managed Microsoft AD](directory-service.md#aws-managed-microsoft-ad) or an Active Directory the company already runs on-premises.
3. FSx is deployed in one AZ or across two, and joined to that directory.
4. You create a share. Users and services open it with the usual Windows path, `\\<file system DNS name>\<share>`; in the example the share is `catpics`.
5. [Amazon WorkSpaces](directory-service.md#which-services-use-a-directory) virtual desktops in the VPC use the same directory and keep shared files on FSx. On-premises staff open the same share over the VPN or Direct Connect.

The slide's performance figures (8 MB/s to 2 GB/s, hundreds of thousands of IOPS) are out of date. See [Performance and storage](#performance-and-storage).

### Active Directory

A file system must join an Active Directory domain when it is created. The domain provides "user authentication and file- and folder-level access control" ([AWS: Working with Active Directory](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/aws-ad-integration-fsxW.html), checked 2026-12-02). There are two options:

- **AWS Managed Microsoft AD.** A [Directory Service](directory-service.md) directory in AWS. If users live in an on-premises forest, AWS's resource-forest model needs only a one-way forest trust in which the AWS managed forest trusts the corporate forest.
- **Self-managed Active Directory.** FSx joins an Active Directory you run, on-premises or on EC2, directly. This is the lecture's key point for enterprises: you do not need a Directory Service directory at all.

AD Connector and Simple AD are **not** supported ([AWS: Working with Active Directory](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/aws-ad-integration-fsxW.html)). FSx needs a real domain to join, and AD Connector is only a proxy.

> [!warning] Gotcha
> "Integrates with Directory Service" does not mean every Directory Service type. FSx for Windows works with AWS Managed Microsoft AD or a self-managed AD, not AD Connector or Simple AD. The [Directory Service](directory-service.md#which-services-use-a-directory) page lists the other services with the same rule.

### Deployment types and resilience

The lecture says the back end replicates within one AZ even in Single-AZ mode, and Multi-AZ adds full high availability. AWS's current description ([AWS: Availability and durability](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/high-availability-multiAZ.html), checked 2026-12-02):

| Type        | What runs                                                                                     | Failure behavior                                     | Feature differences                                           |
| ----------- | --------------------------------------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------- |
| Single-AZ 1 | One Windows file server and its storage in one AZ                                             | About 30 minutes of downtime during failure recovery | SSD only. The only type that supports **DFS Replication**     |
| Single-AZ 2 | Same, newer generation                                                                        | About 30 minutes of downtime during failure recovery | SSD or HDD                                                    |
| Multi-AZ    | A Windows Server Failover Cluster: a preferred file server in one AZ and a standby in another | Automatic failover, "typically" in under 30 seconds  | SSD or HDD. AWS recommends it "for most production workloads" |

In Multi-AZ, data is "replicated synchronously within each individual AZ and between the two AZs". Failover happens if the AZ fails, the preferred file server fails, or AWS performs planned maintenance. The DNS name does not change, so Windows clients reconnect without changes. Linux clients "do not support automatic DNS-based failover". Multi-AZ needs two subnets in different AZs. You can test a failover by changing the throughput capacity ([AWS: Availability and durability](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/high-availability-multiAZ.html)).

### Performance and storage

You choose storage and throughput separately ([AWS: Performance](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/performance.html), [AWS: Quotas](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/limits.html), checked 2026-12-02):

- **Storage type.** SSD for "the highest-performance and most latency-sensitive workloads", or HDD for general file shares. SSD is 32 GiB to 64 TiB, and HDD is 2,000 GiB to 64 TiB. Capacity can grow but not shrink, and you can change HDD to SSD but not back.
- **Throughput capacity.** This sets the file server's size: its network, memory cache, and disk access. The console offers 32 MBps to 12,288 MBps. The API and CLI still accept 8 and 16 MBps, which AWS describes as "meant for test and development workloads, not for production workloads".
- **Limits by Region.** Up to 2 GBps and 80,000 IOPS in all Regions, and up to 12 GBps and 400,000 IOPS in six Regions: US East (N. Virginia), US East (Ohio), US West (Oregon), Europe (Ireland), Asia Pacific (Tokyo), and Asia Pacific (Singapore).
- **Latency.** "Sub-millisecond" for SSD and cached data, and single-digit milliseconds for HDD disk reads.
- **SSD IOPS.** Automatic mode gives 3 IOPS per GiB; you can provision more, up to 400,000.

SMB Multichannel is supported, so one client can use the file system's full throughput.

### Shadow copies, backups, and restores

The lecture stresses **VSS (Volume Shadow Copy Service)**. Shadow copies are point-in-time snapshots that let users right-click a file or folder in Windows, choose **Previous Versions**, and restore it themselves, without an administrator or the AWS console. In the lecture this makes FSx the answer to "user-driven restores", for example for WorkSpaces users.

Details the lecture leaves out ([AWS: Shadow copies](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/shadow-copies-fsxW.html), checked 2026-12-02):

- Shadow copies are **not enabled by default**. You turn them on and set a schedule.
- By default, they can use up to 10% of the file system's storage and keep up to 20 copies; the maximum is 500, but AWS recommends fewer than 64.
- They use storage only for changed parts of files, and AWS suggests up to three times the throughput you would otherwise need.
- AWS says they "are not a substitute for backups". They live on the same file system.

FSx backups are separate and AWS-side ([AWS: Backups](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/using-backups.html), checked 2026-12-02):

- **Automatic daily backups** are on by default. Retention is 0 to 90 days (the console default is 30), and 0 turns them off.
- **User-initiated backups** never expire, even after the file system is deleted.
- Backups use VSS, so they are file-system-consistent. They are incremental and stored in [S3](s3.md).
- Backups can be copied to another Region. [AWS Backup](aws-backup.md) adds hourly schedules and immutable backups.
- A restore creates a **new file system**. It must use the same deployment type and storage capacity as the original.

### DFS, deduplication, and encryption

- **DFS Namespaces** group shares from several file systems under one path, such as `\\corp.example.com\data`. AWS uses it to scale beyond one file system's 64 TiB "up to hundreds of petabytes", and to spread load across file systems ([AWS: DFS Namespaces](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/using-dfs-namespaces.html)). Namespaces work with every deployment type. **DFS Replication** works only on Single-AZ 1, and AWS points to Multi-AZ for high availability.
- **Data Deduplication** is the Windows Server feature that stores repeated chunks within files only once. AWS quotes typical savings of 50–60% for general-purpose file shares ([AWS: Managing storage](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/using-data-dedup.html)). The space comes back only after the weekly garbage collection job runs.
- **Encryption at rest** is always on, for file systems and backups, using [KMS](kms.md) keys ([AWS: What is FSx for Windows File Server](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/what-is.html)).
- **Encryption in transit** is automatic with SMB Kerberos session keys, and SMB encryption covers SMB 3.0 and later clients. To enforce it, as the slide says, you reject unencrypted access for the whole server or turn on encryption for individual shares with the FSx PowerShell commands ([AWS: Encryption in transit](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/encryption-in-transit.html)).
- **Permissions** use the Windows model: NTFS access control lists on files and folders, managed with the usual Windows tools.

### Clients and network access

SMB 2.0 to 3.1.1 is the only protocol. Windows Server 2016 to 2025 and Windows 11 are supported clients, and so are Linux (with `cifs-utils`) and macOS, through their SMB clients ([AWS: Supported clients](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/supported-fsx-clients.html), checked 2026-12-02). EC2, ECS containers, WorkSpaces, and WorkSpaces Applications (formerly AppStream 2.0) can use it.

As the lecture says, the file system is in your VPC and can be reached from anywhere with private network access to it: [VPC peering](vpc-peering.md), a [Transit Gateway](transit-gateway.md), a [Site-to-Site VPN](site-to-site-vpn.md), or [Direct Connect](direct-connect.md), across accounts and Regions too. [FSx File Gateway](storage-gateway.md#fsx-file-gateway), which cached FSx shares at branch offices, has been closed to new customers since 2024-10-28.

## FSx for Lustre

[Lustre](https://www.lustre.org/) is an open-source **parallel file system** used in high-performance computing. FSx for Lustre runs it as a managed service, with "sub-millisecond latencies, up to multiple TBps of throughput and up to millions of IOPS" ([AWS: What is FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html), checked 2026-12-02). The lecture said "hundreds of gigabytes per second", which has since been raised.

Lustre is for workloads where many compute instances read and write large amounts of data at once: machine learning training, big data, financial modelling, genomics, video rendering, and simulation. Clients are Linux instances with the Lustre client installed. The file system is POSIX-compliant, which the lecture flags as an exam keyword. AWS lists only Linux clients, using Lustre client 2.10, 2.12, or 2.15 depending on the distribution and kernel ([AWS: Lustre client compatibility](https://docs.aws.amazon.com/fsx/latest/LustreGuide/lustre-client-matrix.html)).

### Scratch and persistent

The lecture describes two deployment types. AWS still uses both names ([AWS: Deployment options](https://docs.aws.amazon.com/fsx/latest/LustreGuide/using-fsx-lustre.html), checked 2026-12-02):

|                     | Scratch                                                                    | Persistent                                                                         |
| ------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Use for             | Short-term or temporary processing where only performance matters          | Longer-term storage and workloads that must not lose data                          |
| Replication         | None. "Data isn't replicated and doesn't persist if a file server fails"   | Within the file system's one AZ. Intelligent-Tiering replicates across several AZs |
| File server failure | Not replaced. Clients get "an immediate I/O error" for data on that server | Replaced automatically "within minutes"; clients retry and then succeed            |
| Backups             | Not supported                                                              | Supported, unless the file system is linked to S3                                  |
| Current generations | Scratch 2 (Scratch 1 is legacy)                                            | Persistent 2 (console default) and Persistent 1 (CLI and API only)                 |

The lecture's resilience points still hold:

- **Scratch loses data on hardware failure.** Only data on the failed hardware is lost; the rest of the file system stays available. A larger file system has more servers and disks, so a failure somewhere is more likely.
- **Persistent is highly available within one AZ only.** It "self-heals" by replacing failed hardware without data loss, but an AZ failure can make the data unavailable or lose it. For SSD and HDD file systems, FSx for Lustre has no Multi-AZ option ([AWS: Choosing an Amazon FSx file system](https://aws.amazon.com/fsx/when-to-choose-fsx/)). Lustre stays in one AZ for performance, as the lecture explains.

### S3 data repositories

![FSx for Lustre and S3 from the lecture: an S3 bucket on the left has an arrow to the FSx file system in the middle, labelled "Data is 'Lazy Loaded' from S3 (S3 Linked Repository) into the file system as it's needed". A second arrow from the file system to an S3 bucket on the right is labelled "Data can be exported back to S3 at any point using hsm_archive". Under the file system, a label says it is "where data lives while processing occurs"](../assets/fsx-lustre-s3-data-repository.png)

A common pattern keeps the long-term data in [S3](s3.md) and uses Lustre as the fast working copy:

1. You link the file system to an S3 bucket (a "data repository").
2. The bucket's objects appear as files and directories in the file system straight away, but only their metadata is loaded.
3. When a client first opens a file, FSx copies its content from S3 ("lazy loading"). After that it is read from the file system.
4. Processing runs against the file system, not S3.
5. Results are written back to S3.

The lecture says there is no built-in synchronization, so changes reach S3 only when you run `lfs hsm_archive`. That is no longer the whole picture. A **data repository association (DRA)** links a directory in the file system to an S3 bucket or prefix ([AWS: Linking to S3](https://docs.aws.amazon.com/fsx/latest/LustreGuide/fsx-data-repositories.html), checked 2026-12-02):

- **Automatic import** updates the file system's file listing as objects are created, changed, or deleted in S3. The bucket must be in the same Region.
- **Automatic export** copies files and metadata to S3 as they are created, changed, or deleted in the file system. The bucket can be in another Region.
- **Data repository tasks** run bulk import, export, or release (free space for files already in S3) jobs.
- `sudo lfs hsm_archive <file>` still exports a single file by hand, but AWS now points to automatic export or export tasks ([AWS: Exporting files with HSM commands](https://docs.aws.amazon.com/fsx/latest/LustreGuide/exporting-files-hsm.html)).

DRAs work on Scratch 2, Persistent 1, and Persistent 2. Scratch 1 and Lustre 2.10 file systems use the older import and export paths and have no automatic export. **Intelligent-Tiering file systems cannot link to S3** at all ([AWS: Linking to S3](https://docs.aws.amazon.com/fsx/latest/LustreGuide/fsx-data-repositories.html); [AWS: Older deployment types](https://docs.aws.amazon.com/fsx/latest/LustreGuide/older-deployment-types.html)).

> [!warning] Gotcha
> The file system and the bucket are separate copies, even with a DRA. Automatic import keeps the file listing current, but it does not apply S3 lifecycle expirations. If the import backlog passes 14 days, the DRA stops importing. Exported objects are written to S3 Standard ([AWS: Automatic import](https://docs.aws.amazon.com/fsx/latest/LustreGuide/autoimport-data-repo-dra.html); [AWS: Automatic export](https://docs.aws.amazon.com/fsx/latest/LustreGuide/autoexport-data-repo-dra.html)).

### Architecture and performance

![FSx for Lustre architecture from the lecture: on the left, a VPC with three EC2 client instances. In the middle, an ENI connects them to an FSx for Lustre file system on the right, which has three Lustre file servers, each with an in-memory cache, and storage volumes that replicate in pairs. An S3 bucket is linked to the file system. A red path shows writes going through the ENI to a file server and on to disk, labelled "Writes... disk throughput and IOPS". A green path shows reads from disk, labelled "Read from disk... disk throughput and IOPS". An orange path shows reads served from a file server's memory, labelled "Read from cache... network throughput and IOPS"](../assets/fsx-lustre-architecture.png)

Lustre stores two kinds of data on separate servers ([AWS: Performance](https://docs.aws.amazon.com/fsx/latest/LustreGuide/performance.html), checked 2026-12-02):

- **Metadata** (file names, timestamps, permissions) is on **metadata targets (MDTs)**, served by metadata servers. The slide's "MST" is a typo for MDT. On Persistent 2 you can provision metadata IOPS separately from storage.
- **File data** is striped across many **object storage targets (OSTs)**, served by object storage servers. Spreading one file system across many servers and disks is what makes Lustre fast.

The slide's diagram shows the paths:

1. Clients in your VPC reach the file system's network interfaces. The lecture shows one ENI; AWS says the file system uses one IP address for each metadata server and each storage server ([AWS: Deployment options](https://docs.aws.amazon.com/fsx/latest/LustreGuide/using-fsx-lustre.html)).
2. **Writes** go to a file server and then to disk, so they are limited by the lower of network and disk throughput.
3. **Reads of data not in memory** come from disk, with the same limit.
4. **Reads of recently used data** come from the file server's in-memory cache, so they are limited only by network throughput. HDD and Intelligent-Tiering file systems can add an SSD read cache ([AWS: Deployment options](https://docs.aws.amazon.com/fsx/latest/LustreGuide/using-fsx-lustre.html)).

More storage means more servers, so more throughput and IOPS. AWS recommends EFA (Elastic Fabric Adapter) for file systems above 10 GBps, and EFA clients with NVIDIA GPUDirect Storage can reach the highest per-client throughput ([AWS: Performance](https://docs.aws.amazon.com/fsx/latest/LustreGuide/performance.html)).

### Capacity and throughput

On SSD and HDD file systems, throughput is set **per TiB of storage**, so a larger file system is faster. Current options ([AWS: Deployment options](https://docs.aws.amazon.com/fsx/latest/LustreGuide/using-fsx-lustre.html); [AWS: Increasing storage capacity](https://docs.aws.amazon.com/fsx/latest/LustreGuide/increase-storage-capacity.html), checked 2026-12-02):

| Type         | Storage             | Throughput per TiB                                            | Capacity                                                                                 |
| ------------ | ------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Scratch 2    | SSD                 | 200 MBps baseline, network burst to 1,300                     | 1,200 GiB, then multiples of 2,400 GiB                                                   |
| Persistent 1 | SSD                 | 50, 100, or 200 MBps                                          | 1,200 GiB, then multiples of 2,400 GiB                                                   |
| Persistent 1 | HDD                 | 12 or 40 MBps                                                 | From 6,000 GiB                                                                           |
| Persistent 2 | SSD                 | 125 (EFA only), 250, 500, or 1,000 MBps                       | 1,200 GiB, then multiples of 2,400 GiB (larger steps with EFA)                           |
| Persistent 2 | Intelligent-Tiering | Set separately: 1,000 or 2,000 MBps, then steps of 4,000 MBps | Not provisioned: storage grows and shrinks with the data, and you pay for what is stored |

Bursting works on a credit system, like [EBS](ebs.md) gp2. A file system earns credits while running below its baseline and spends them above it ([AWS: SSD storage performance](https://docs.aws.amazon.com/fsx/latest/LustreGuide/ssd-storage.html)). Persistent 2 at 500 or 1,000 MBps per TiB has no burst. Storage capacity can only increase, at least six hours apart.

**Intelligent-Tiering** moves data between tiers automatically: it stays in Frequent Access while used, moves to Infrequent Access after 30 days without access, and to Archive Instant Access after 90 days. Reads perform the same whichever tier holds the data, and an optional SSD read cache gives sub-millisecond latency ([AWS: Intelligent-Tiering](https://docs.aws.amazon.com/fsx/latest/LustreGuide/intelligent-tiering-file-systems.html)).

### Backups and access

Backups work only on **persistent file systems that are not linked to S3** ([AWS: Backups](https://docs.aws.amazon.com/fsx/latest/LustreGuide/using-backups-fsx.html), checked 2026-12-02). Automatic daily backups keep 0 to 90 days (0 turns them off), and user-initiated backups never expire. Backups are incremental and stored in S3 with 11 nines of durability. A linked S3 bucket is itself the durable copy for scratch and S3-linked file systems.

The file system is private to the VPC. As the lecture says, clients can also reach it from peered VPCs, a Transit Gateway, a VPN, or Direct Connect. From outside the VPC, clients mount it by IP address because its DNS name does not resolve there ([AWS: Mounting from on-premises or another VPC](https://docs.aws.amazon.com/fsx/latest/LustreGuide/mounting-on-premises.html)). The lecture notes you would need a lot of bandwidth to benefit from Lustre's performance over such a link.

Data is encrypted at rest with KMS keys. Data in transit is encrypted automatically from supported EC2 instance types in supported Regions ([AWS: Encryption](https://docs.aws.amazon.com/fsx/latest/LustreGuide/encryption-fsxl.html)).

## Choosing a File Service

| Need                                                                             | Service                               |
| -------------------------------------------------------------------------------- | ------------------------------------- |
| Shared NFS file system for Linux, scaling automatically, across AZs              | [EFS](efs.md)                         |
| Windows file shares over SMB, joined to Active Directory                         | FSx for Windows File Server           |
| Parallel, POSIX, very high throughput for HPC or ML; often working on data in S3 | FSx for Lustre                        |
| NFS, SMB, and iSCSI from one system, or moving from NetApp                       | FSx for NetApp ONTAP                  |
| Moving Linux ZFS or NFS file servers                                             | FSx for OpenZFS                       |
| On-premises servers using S3 through a local NFS or SMB share                    | [S3 File Gateway](storage-gateway.md) |
| Copying file shares into EFS, FSx, or S3                                         | [DataSync](datasync.md)               |

[Kubernetes](../concepts/kubernetes.md) workloads on [EKS](eks.md) can use FSx as persistent volumes, and [AWS Backup](aws-backup.md) can protect every FSx type.

> [!tip] Exam Tip
>
> - **SMB** almost always means FSx for Windows File Server; **NFS for Linux** means EFS. A native Windows file server without the work of running Windows Server on EC2 is FSx for Windows.
> - **VSS / previous versions / user-driven restores** and **DFS** are Windows-only keywords that point to FSx for Windows.
> - **Multi-AZ** is the FSx for Windows high-availability answer. **FSx for Lustre is single-AZ**: scratch has no replication, persistent replicates within one AZ.
> - **Scratch** is for short-term, cheapest, fastest processing. **Persistent** is for long-running work that must survive hardware failure.
> - **Lustre with S3**: data lazy-loads from the linked bucket on first access, and results go back to S3 (automatic export or export tasks; `hsm_archive` in the lecture).

> [!warning] Gotcha — course figures that changed
> Checked against AWS documentation on 2026-12-02:
>
> - **Windows throughput:** the slide's "8 MB/s to 2 GB/s" is now 32 MBps to 12,288 MBps in the console (8 and 16 MBps only through the API or CLI, for test and development). Up to 400,000 IOPS applies only in six Regions; elsewhere the limit is 80,000.
> - **Lustre throughput:** "50, 100, or 200 MB/s per TiB" describes only Persistent 1 SSD. Persistent 2 offers 125 to 1,000 MBps per TiB, and HDD offers 12 or 40.
> - **Lustre sizing:** the lecture's "1.2 TiB minimum" is 1,200 GiB, which is about 1.17 TiB. AWS documents capacity per server, not a fixed 1.17 TiB OST size.
> - **Lustre backups:** the lecture says both deployment types back up to S3 with 0–35 days' retention. Only persistent file systems not linked to S3 support backups, and retention is now 0–90 days.
> - **Lustre and S3:** the lecture says there is no automatic sync and `hsm_archive` exports changes. Data repository associations now add automatic import and export.

## References

- Adrian Cantrill, *AWS Certified Solutions Architect – Associate (SAA-C03)*: lessons "FSx for Windows File Server" and "FSx for Lustre" ([course site](https://learn.cantrill.io/)).
- AWS: [Choosing an Amazon FSx file system](https://aws.amazon.com/fsx/when-to-choose-fsx/) (checked 2026-12-02)
- AWS FSx for Windows File Server User Guide (checked 2026-12-02): [What is FSx for Windows File Server](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/what-is.html), [Availability and durability](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/high-availability-multiAZ.html), [Performance](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/performance.html), [Quotas](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/limits.html), [Working with Active Directory](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/aws-ad-integration-fsxW.html), [Backups](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/using-backups.html), [Shadow copies](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/shadow-copies-fsxW.html), [Managing storage and Data Deduplication](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/using-data-dedup.html), [Encryption in transit](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/encryption-in-transit.html), [DFS Namespaces](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/using-dfs-namespaces.html), [Supported clients](https://docs.aws.amazon.com/fsx/latest/WindowsGuide/supported-fsx-clients.html)
- AWS FSx for Lustre User Guide (checked 2026-12-02): [What is FSx for Lustre](https://docs.aws.amazon.com/fsx/latest/LustreGuide/what-is.html), [Deployment options](https://docs.aws.amazon.com/fsx/latest/LustreGuide/using-fsx-lustre.html), [Performance](https://docs.aws.amazon.com/fsx/latest/LustreGuide/performance.html), [SSD storage performance](https://docs.aws.amazon.com/fsx/latest/LustreGuide/ssd-storage.html), [Intelligent-Tiering](https://docs.aws.amazon.com/fsx/latest/LustreGuide/intelligent-tiering-file-systems.html), [Linking to S3](https://docs.aws.amazon.com/fsx/latest/LustreGuide/fsx-data-repositories.html), [Automatic import](https://docs.aws.amazon.com/fsx/latest/LustreGuide/autoimport-data-repo-dra.html), [Automatic export](https://docs.aws.amazon.com/fsx/latest/LustreGuide/autoexport-data-repo-dra.html), [Exporting files with HSM commands](https://docs.aws.amazon.com/fsx/latest/LustreGuide/exporting-files-hsm.html), [Older deployment types](https://docs.aws.amazon.com/fsx/latest/LustreGuide/older-deployment-types.html), [Increasing storage capacity](https://docs.aws.amazon.com/fsx/latest/LustreGuide/increase-storage-capacity.html), [Backups](https://docs.aws.amazon.com/fsx/latest/LustreGuide/using-backups-fsx.html), [Mounting from on-premises or another VPC](https://docs.aws.amazon.com/fsx/latest/LustreGuide/mounting-on-premises.html), [Lustre client compatibility](https://docs.aws.amazon.com/fsx/latest/LustreGuide/lustre-client-matrix.html), [Encryption](https://docs.aws.amazon.com/fsx/latest/LustreGuide/encryption-fsxl.html)
- AWS: [What is FSx for ONTAP](https://docs.aws.amazon.com/fsx/latest/ONTAPGuide/what-is-fsx-ontap.html), [OpenZFS availability and durability](https://docs.aws.amazon.com/fsx/latest/OpenZFSGuide/availability-durability.html) (checked 2026-12-02)
