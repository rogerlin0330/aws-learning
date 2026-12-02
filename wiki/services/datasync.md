---
title: AWS DataSync
type: service
tags: [datasync, data-transfer, migration, hybrid-storage, agent, location, task, enhanced-mode, basic-mode, nfs, smb, hdfs, s3, efs, fsx, bandwidth-limit, scheduling, data-verification, privatelink, direct-connect, snowball]
certs: [aws-saa]
updated: 2026-12-01
---

# AWS DataSync

AWS DataSync is a managed online transfer service that copies file and object data into AWS, out of AWS, and between AWS storage services. AWS describes it as "a secure, reliable, high-speed file transfer service" ([AWS: What is DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html), checked 2026-12-01). You tell it where to read, where to write, and how to copy. It then runs the copy as a repeatable job, handling parallelism, retries, metadata, encryption, and checks that the data arrived intact.

Before DataSync, getting large datasets into AWS usually meant scripted uploads (rsync, `aws s3 sync`, custom tools) or shipping a physical device. DataSync replaces the scripts with a managed job that can run once for a migration or on a schedule for ongoing copies.

AWS lists four kinds of use ([AWS: What is DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html)):

- **Migration.** Move file shares, object stores, or Hadoop data into [S3](s3.md), [EFS](efs.md), or [Amazon FSx](fsx.md).
- **Archiving cold data.** Copy data straight into low-cost [S3 storage classes](s3.md#storage-classes) such as S3 Glacier Flexible Retrieval or Deep Archive, and free up on-premises storage.
- **Replication.** Keep a copy in S3, EFS, or FSx for disaster recovery or business continuity.
- **Data processing.** Copy data into AWS for processing, and copy results back out.

DataSync is a copy tool, not a storage system. When a task finishes, the data sits in the destination, and on-premises applications do not see AWS storage through it. That is the main difference from [AWS Storage Gateway](storage-gateway.md), covered in [DataSync vs other transfer options](#datasync-vs-other-transfer-options).

## Architecture

![DataSync architecture from the lecture: on the left, a corporate premises with SAN/NAS storage reached over NFS or SMB by a DataSync agent, which runs on a virtualization platform such as VMware and talks to the AWS DataSync endpoint. In the middle, encryption in transit (TLS), schedules that make transfers run during or avoid specific time periods, and a bandwidth limit in MiB/s to reduce customer impact. On the right, in us-east-1, the DataSync endpoint writes to S3 storage classes and to EFS and FSx for Windows File Server inside a VPC. A note says locations define the source or destination for syncing data to or from AWS, for example S3, EFS, FSx, NFS, SMB](../assets/datasync-architecture.png)

The lecture's architecture shows the on-premises case:

1. A company has a SAN or NAS holding data it wants in AWS.
2. You deploy the **DataSync agent** as a VM on the company's virtualization platform. The agent mounts the storage over **NFS or SMB** and reads (or writes) the files.
3. The agent sends the data over TLS to the **DataSync service endpoint** in an AWS Region.
4. DataSync writes the data to the destination: an S3 bucket in a chosen storage class, an EFS file system, or an FSx file system.
5. A **schedule** decides when the copy runs, and a **bandwidth limit** caps how much of the link it uses.

The slide's destinations (S3, EFS, FSx for Windows File Server) were the list when the lecture was recorded. [Locations](#locations) has the current list, which is much longer.

Transfers work in both directions. A task can copy from AWS back to an on-premises NFS or SMB share, for example to return processed results, and the agent then writes rather than reads.

## Components

AWS defines four building blocks ([AWS: How DataSync transfers work](https://docs.aws.amazon.com/datasync/latest/userguide/how-datasync-transfer-works.html)):

| Component      | AWS definition                                                                                            | In practice                                                                                      |
| -------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Agent          | "A virtual machine (VM) appliance that DataSync uses to read from and write to storage during a transfer" | Runs near storage that AWS cannot reach directly, such as an on-premises NFS share               |
| Location       | "Where you're copying data from or to"                                                                    | An NFS or SMB share, an S3 bucket and prefix, an EFS file system, and so on                      |
| Task           | "Describes a DataSync transfer": a source and destination location plus how to copy                       | Holds the options: what to include, bandwidth limit, schedule, metadata, verification, task mode |
| Task execution | "An individual run of a DataSync transfer task"                                                           | Each scheduled or manual run; you can watch progress and see errors per run                      |

The lecture calls a task a "job": it defines what is synced, how quickly, from where, and to where. Every task has exactly two locations, a source and a destination.

### When you need an agent

The lecture says you install an agent on-premises, which is the usual exam scenario. An agent is needed only when DataSync cannot reach the storage itself ([AWS: Do I need an agent?](https://docs.aws.amazon.com/datasync/latest/userguide/do-i-need-datasync-agent.html), checked 2026-12-01):

| Transfer                                                                                       | Agent?                                    |
| ---------------------------------------------------------------------------------------------- | ----------------------------------------- |
| On-premises NFS, SMB, HDFS, or self-managed object storage to or from AWS storage              | Yes                                       |
| Between AWS storage services (S3, EFS, FSx) in the same account, same Region or across Regions | No                                        |
| S3 and another AWS storage service across accounts                                             | No                                        |
| Between AWS storage services across accounts when neither end is S3                            | Yes                                       |
| EFS or FSx to or from another cloud's storage                                                  | Yes                                       |
| Another cloud's object storage to or from S3                                                   | No in Enhanced mode; Basic mode needs one |

For on-premises storage, the agent runs on VMware ESXi, Linux KVM, Microsoft Hyper-V, or Red Hat OpenShift Virtualization. It can also run on EC2 as an AMI, for example to copy between a self-managed file server in AWS and EFS ([AWS: Agent requirements](https://docs.aws.amazon.com/datasync/latest/userguide/agent-requirements.html)). Basic and Enhanced mode use different agents (see [Task modes](#task-modes-basic-and-enhanced)). An Enhanced agent VM needs 8 vCPUs and 32 GB of RAM. A Basic agent needs 4 vCPUs and 32 GB, or 64 GB for more than 20 million files.

Older agent hosting options are gone. AWS Snowcone, which could ship with the agent preinstalled, was discontinued on 2024-11-12 ([AWS: Snow device updates](https://aws.amazon.com/blogs/storage/aws-snow-device-updates/)). DataSync's document history records that DataSync stopped supporting Snowball Edge on the same date ([AWS: DataSync document history](https://docs.aws.amazon.com/datasync/latest/userguide/doc-history.html)).

## Locations

A location is one end of a transfer. DataSync currently supports ([AWS: DataSync FAQs](https://aws.amazon.com/datasync/faqs/); [AWS: Other cloud storage transfers](https://docs.aws.amazon.com/datasync/latest/userguide/transferring-other-cloud-storage.html), checked 2026-12-01):

- **On-premises or self-managed:** NFS shares, SMB shares, Hadoop Distributed File System (HDFS), and self-managed object storage with an S3-compatible API.
- **AWS:** Amazon S3 (including S3 on Outposts), Amazon EFS, and Amazon FSx for Windows File Server, Lustre, OpenZFS, and NetApp ONTAP.
- **Other clouds:** Google Cloud Storage, Azure Blob Storage (including Data Lake Storage Gen2), Azure Files, and S3-compatible object storage such as Wasabi, Cloudflare R2, Backblaze B2, and Oracle Cloud Object Storage.

The lecture describes NFS as common with Linux and Unix systems and SMB as common in Windows environments, which is why most NAS devices offer one or both.

Two Region rules apply ([AWS: Working with locations](https://docs.aws.amazon.com/datasync/latest/userguide/working-with-locations.html)). For a cross-Region transfer, one of the two locations must be in the Region where the task runs. Agent-based locations (NFS, SMB, HDFS, object storage) cannot be used across Regions. In practice, you create the task in the Region where the agent is activated. The lecture's example of copying EFS to EFS in another Region works without an agent.

## How a Transfer Runs

Each task execution moves through three phases ([AWS: How DataSync transfers work](https://docs.aws.amazon.com/datasync/latest/userguide/how-datasync-transfer-works.html)):

1. **Prepare.** DataSync lists the source and destination and compares contents and metadata to find what differs. Files that are unchanged, unreadable, or archived without being restored are skipped.
2. **Transfer.** DataSync copies the differing data and metadata, in parallel, using its own transfer protocol rather than plain NFS or SMB across the WAN.
3. **Verify.** DataSync checks the data at the destination (see [Data integrity](#data-integrity-and-verification)).

In Basic mode these phases run one after another, so a large dataset spends a long time listing before any data moves. In Enhanced mode they overlap: each object is transferred as soon as it is prepared, and verified as it lands.

DataSync can copy files that are open. A file that the server has **locked** is skipped and logged as an error, which matters when copying live application data. Plan a final pass after the application stops writing.

### Incremental copies and deletes

The lecture lists incremental transfers as a key feature. The **transfer mode** option sets this ([AWS: Configuring metadata and transfer options](https://docs.aws.amazon.com/datasync/latest/userguide/configure-metadata.html)):

- **Transfer only data that has changed** (the usual choice). After the first full copy, each run copies only data and metadata that differ between source and destination.
- **Transfer all data.** Copies everything without comparing.

So a migration is typically one long initial run, then several short incremental runs while the source is still in use, and a final run at cut-over. DataSync compares timestamps to detect changes, which is why AWS says copying timestamps is required "when you need to run a task more than once".

By default, files deleted from the source stay at the destination ("keep deleted files"). If you turn that off, DataSync removes destination files that are no longer at the source, which makes the destination a mirror. You cannot combine deleting with "transfer all data".

### Metadata

The lecture stresses that DataSync keeps metadata such as permissions and timestamps, which a plain object upload loses. Task options control what is copied ([AWS: Configuring metadata and transfer options](https://docs.aws.amazon.com/datasync/latest/userguide/configure-metadata.html)):

- **POSIX:** ownership (UID and GID), permissions, and access and modification times.
- **Windows (SMB, FSx for Windows, FSx for ONTAP):** the file owner and NTFS access control lists (DACLs, and optionally SACLs). The account DataSync uses needs the matching Windows rights.
- **Objects:** S3 object tags and user metadata.

When the destination is S3, which has no file-system permissions, DataSync stores timestamps and POSIX permissions in **S3 user metadata** on each object ([AWS: DataSync FAQs](https://aws.amazon.com/datasync/faqs/)). Copying the data back to a file system later can restore them.

## Data Integrity and Verification

The lecture's example is medical records and scans: data arriving in AWS must match the original. DataSync "always performs integrity checks on your data during a transfer" ([AWS: How DataSync transfers work](https://docs.aws.amazon.com/datasync/latest/userguide/how-datasync-transfer-works.html)). It computes a checksum of the data and metadata at the source and compares it with a checksum of the same data at the destination ([AWS: Configuring data verification](https://docs.aws.amazon.com/datasync/latest/userguide/configure-data-verification-options.html)).

A separate option controls verification after the copy:

| Option                       | What it checks                                 | Notes                                                                                                                       |
| ---------------------------- | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Verify only transferred data | Data and metadata copied in this run           | AWS's recommended option; the only one in Enhanced mode                                                                     |
| Verify all data              | The whole source against the whole destination | Basic mode's default; slow for large datasets; not available for S3 Glacier Flexible Retrieval or Deep Archive destinations |
| Don't verify                 | Nothing after the transfer                     | In-transit integrity checks still run                                                                                       |

Verification failures report causes such as checksum or metadata mismatches, or files added or removed during the run, which usually means the source changed while it was being copied.

## Task Modes: Basic and Enhanced

The lecture predates task modes. Every task now has one, chosen at creation and not changeable afterwards ([AWS: Choosing a task mode](https://docs.aws.amazon.com/datasync/latest/userguide/choosing-task-mode.html), checked 2026-12-01):

|                     | Basic mode                                                                                 | Enhanced mode                        |
| ------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------ |
| Phases              | Prepare, transfer, and verify run in sequence                                              | Phases run in parallel               |
| Files per execution | Quota: 50 million (on-premises or other cloud to AWS) or 25 million (between AWS services) | "Virtually unlimited"                |
| Verification        | Verifies all data by default                                                               | Verifies only transferred data       |
| Agent               | Basic agent                                                                                | Enhanced agent (more CPU)            |
| Logs                | Unstructured                                                                               | Structured JSON                      |
| Location support    | All location types                                                                         | All except S3 on Outposts            |
| Price               | Per GB                                                                                     | Per GB plus a fee per task execution |

The lecture's "50 million files per job" is the Basic mode quota, and it is adjustable ([AWS: DataSync quotas](https://docs.aws.amazon.com/datasync/latest/userguide/datasync-limits.html)).

Enhanced mode launched on 2024-10-30 for transfers between S3 locations ([AWS: DataSync document history](https://docs.aws.amazon.com/datasync/latest/userguide/doc-history.html)) and has grown since:

- **2025-12-12:** on-premises NFS and SMB file servers to and from S3 ([AWS What's New](https://aws.amazon.com/about-aws/whats-new/2025/12/aws-datasync-scalability-performance-on-premises-file-transfers/)).
- **2026-07-28:** EFS, FSx for Lustre, HDFS, Azure Blob Storage, and self-managed object storage, plus Enhanced agents on Hyper-V ([AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-datasync-hdfs-azure-blob-hyper-v/)).
- **2026-10-13 and 2026-10-29:** NFS 4.2, then every FSx file system type, plus Enhanced agents on Red Hat OpenShift Virtualization ([AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/10/datasync-enhanced-fsx-openshift/)).

The FAQ still describes Enhanced mode as covering only S3, other clouds to S3, and NFS or SMB to S3. The task mode page and document history are newer, so this page follows them.

## Performance and Bandwidth

The lecture says each agent handles 10 Gbps, around 100 TB a day, and that you add agents for more. The 100 TB figure checks out: 10 Gbps for 24 hours is about 108 TB. AWS now states the limit **per task**, not per agent, and neither figure can be raised ([AWS: DataSync quotas](https://docs.aws.amazon.com/datasync/latest/userguide/datasync-limits.html), checked 2026-12-01):

| Quota                                 | Value            |
| ------------------------------------- | ---------------- |
| Throughput per task, with an agent    | 10 Gbps          |
| Throughput per task, without an agent | 5 Gbps           |
| Tasks per account per Region          | 100 (adjustable) |
| Agents per location                   | Up to 4          |

Adding agents (up to four per location) helps one task reach its limit on a large dataset ([AWS: Do I need an agent?](https://docs.aws.amazon.com/datasync/latest/userguide/do-i-need-datasync-agent.html)). Going beyond 10 Gbps in total means splitting the dataset across several tasks, for example by folder. That second point is inference from the per-task quota, not an AWS sizing rule. In practice the source storage's read speed or the WAN link is usually the bottleneck long before the quota.

DataSync also **compresses data in flight** between the agent and AWS ([AWS: DataSync FAQs](https://aws.amazon.com/datasync/faqs/)). The task's "bytes compressed" counter shows how much actually crossed the network ([AWS: Performance counters](https://docs.aws.amazon.com/datasync/latest/userguide/transfer-performance-counters.html)). Data that is already compressed (video, archives) gains little.

### Bandwidth limits and schedules

A bulk copy can saturate the company's internet or Direct Connect link and slow everything else. The lecture's answer is a **bandwidth limit**, set in **MiB/s** per task ([AWS: Configuring bandwidth](https://docs.aws.amazon.com/datasync/latest/userguide/configure-bandwidth.html)). You can change it on a running execution, and the console says the new limit takes effect within 60 seconds. One pattern is to run at a low limit during business hours and raise it overnight.

A **schedule** runs the task automatically, so copies can happen only at night or at weekends ([AWS: Scheduling tasks](https://docs.aws.amazon.com/datasync/latest/userguide/task-scheduling.html)):

- Schedules use cron or rate expressions, for example `rate(12 hours)`.
- A task cannot run more often than **once an hour**, so DataSync is not a real-time replication tool.
- DataSync may disable a schedule automatically if the task keeps failing with the same error.

## Networking and Security

The agent connects to a **DataSync service endpoint** in the Region. There are four types: public, FIPS, VPC (AWS PrivateLink), and FIPS VPC ([AWS: Choosing a service endpoint](https://docs.aws.amazon.com/datasync/latest/userguide/choose-service-endpoint.html)). "An agent can only use one type of endpoint", so you choose when you activate it.

- **Public endpoint:** traffic goes over the internet, or over a [Direct Connect public VIF](direct-connect.md#public-vifs). The agent needs outbound TCP 443, plus TCP 80 only while you activate it from a browser ([AWS: Network requirements](https://docs.aws.amazon.com/datasync/latest/userguide/datasync-network.html)).
- **VPC endpoint:** a [VPC interface endpoint](vpc-interface-endpoints.md) keeps agent traffic on private addresses, reached from on-premises over a [Site-to-Site VPN](site-to-site-vpn.md) or a Direct Connect private or transit VIF. The agent needs TCP 1024–1064 to the endpoint for control traffic and TCP 443 to the task's network interfaces for data. If a location has several agents, they must all use the same endpoint and subnet.

Data between the agent and AWS is encrypted with mutual TLS 1.3 ([AWS: Encryption in transit](https://docs.aws.amazon.com/datasync/latest/userguide/encryption-in-transit.html)). The hops from the agent to the on-premises storage and from DataSync to the destination use each storage system's own security, such as SMB encryption or S3 server-side encryption. For S3 locations, DataSync reads and writes with an IAM role you provide, and data at rest is encrypted according to the bucket's settings.

## DataSync vs Other Transfer Options

The lecture says exam questions about DataSync rarely test its features. They ask whether DataSync or another method fits.

| Need                                                                                             | Better fit                                                                      | Why                                                                                                                                                                                                                                                                                                |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Copy large file or object datasets online, once or on a schedule, with metadata and verification | **DataSync**                                                                    | Managed, incremental, scheduled, throttled copies                                                                                                                                                                                                                                                  |
| On-premises applications keep using AWS storage through NFS, SMB, or iSCSI                       | [Storage Gateway](storage-gateway.md)                                           | Ongoing access with a local cache, not a copy job                                                                                                                                                                                                                                                  |
| Move existing data into AWS, then keep on-premises access to it                                  | DataSync, then S3 File Gateway                                                  | AWS's FAQ suggests this pairing                                                                                                                                                                                                                                                                    |
| Not enough bandwidth to move the data in a reasonable time                                       | Offline transfer                                                                | Snowball Edge for existing customers only, since 2025-11-07; AWS points new customers to DataSync, AWS Data Transfer Terminal, or Partner solutions ([AWS: Snowball Edge availability change](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html)) |
| An application uploads to S3 from far away                                                       | [S3 Transfer Acceleration](s3.md#s3-transfer-acceleration) and multipart upload | Speeds up the application's own S3 API calls                                                                                                                                                                                                                                                       |
| Partners send files over SFTP, FTPS, or FTP                                                      | AWS Transfer Family                                                             | Managed protocol endpoints, not bulk copy                                                                                                                                                                                                                                                          |
| Migrate a database and keep replicating changes                                                  | [DMS](dms.md)                                                                   | Understands database engines and change data capture                                                                                                                                                                                                                                               |

To estimate whether online transfer is realistic, divide the data by the link speed you can spare. At 1 Gbps fully used, 100 TB takes about nine days. Over a busy 100 Mbps link it takes months.

> [!warning] Gotcha
> The lecture says Snowball and Snowball Edge are not appropriate when you need an electronic method, which is still true. But it presents them as the standard offline alternative. Snowcone was discontinued on 2024-11-12, and Snowball Edge has been open only to existing customers since 2025-11-07. Older exam questions may still offer Snowball for "too much data for the link"; for new designs, AWS steers customers to DataSync first.

## Pricing

You pay per GB copied. Enhanced mode adds a fee for each task execution. The pricing page's worked examples for US East (Ohio) use $0.0125 per GB for Basic mode, and $0.015 per GB plus $0.55 per execution for Enhanced mode ([AWS: DataSync pricing](https://aws.amazon.com/datasync/pricing/), checked 2026-12-01; the rate tables did not load, so rates for other Regions were not checked).

Other charges come from the services involved:

- S3 requests (LIST, HEAD, GET, PUT, COPY), storage in the destination, and KMS calls.
- Data transfer out of AWS when copying to on-premises or another cloud, and inter-Region transfer for cross-Region copies.
- PrivateLink charges for a VPC endpoint (only control traffic passes through it).

S3 request charges can exceed the per-GB fee when copying many small files, because each file needs at least one request. That follows from S3 request pricing; the DataSync pricing page lists request charges but does not compare them.

## Exam Recap

> [!tip] Exam Tip
>
> - **Keywords for DataSync:** online transfer of large amounts of file or object data; NFS or SMB to S3, EFS, or FSx; keep permissions and timestamps; verify data; incremental, scheduled, or bandwidth-limited transfers; both directions.
> - **Agent on-premises** reads NFS or SMB (also HDFS or object storage) and sends data over TLS to the DataSync endpoint. Transfers between AWS storage services need no agent, even across Regions.
> - **Components:** a **task** (the job) joins two **locations** (source and destination); an **agent** is needed only for storage AWS cannot reach.
> - **Throttle** with a bandwidth limit in MiB/s; **schedule** no more than hourly. DataSync is not real-time replication.
> - **Over Direct Connect:** a public VIF to the public endpoint, or a private VIF or VPN to a VPC interface endpoint.
> - **DataSync copies; Storage Gateway gives ongoing access.** Migrate with DataSync, then use File Gateway if on-premises users still need the files.
> - **Not enough bandwidth** points to offline transfer in older questions (Snowball), but Snowball Edge is closed to new customers since 2025-11-07.

## References

- Adrian Cantrill, AWS Certified Solutions Architect – Associate (SAA-C03): "AWS DataSync" lesson ([Learn Cantrill](https://learn.cantrill.io/))
- [AWS: What is DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html) (checked 2026-12-01)
- [AWS: How DataSync transfers work](https://docs.aws.amazon.com/datasync/latest/userguide/how-datasync-transfer-works.html) (components, phases, locked files; checked 2026-12-01)
- [AWS: Do I need a DataSync agent?](https://docs.aws.amazon.com/datasync/latest/userguide/do-i-need-datasync-agent.html) (checked 2026-12-01)
- [AWS: Agent requirements](https://docs.aws.amazon.com/datasync/latest/userguide/agent-requirements.html) (hypervisors, VM sizes; checked 2026-12-01)
- [AWS: Choosing a task mode](https://docs.aws.amazon.com/datasync/latest/userguide/choosing-task-mode.html) (checked 2026-12-01)
- [AWS: Working with locations](https://docs.aws.amazon.com/datasync/latest/userguide/working-with-locations.html) and [Other cloud storage transfers](https://docs.aws.amazon.com/datasync/latest/userguide/transferring-other-cloud-storage.html) (checked 2026-12-01)
- [AWS: Configuring metadata and transfer options](https://docs.aws.amazon.com/datasync/latest/userguide/configure-metadata.html) (checked 2026-12-01)
- [AWS: Configuring data verification](https://docs.aws.amazon.com/datasync/latest/userguide/configure-data-verification-options.html) (checked 2026-12-01)
- [AWS: Configuring bandwidth](https://docs.aws.amazon.com/datasync/latest/userguide/configure-bandwidth.html) and [Scheduling tasks](https://docs.aws.amazon.com/datasync/latest/userguide/task-scheduling.html) (checked 2026-12-01)
- [AWS: DataSync quotas](https://docs.aws.amazon.com/datasync/latest/userguide/datasync-limits.html) (checked 2026-12-01)
- [AWS: Network requirements](https://docs.aws.amazon.com/datasync/latest/userguide/datasync-network.html) and [Choosing a service endpoint](https://docs.aws.amazon.com/datasync/latest/userguide/choose-service-endpoint.html) (checked 2026-12-01)
- [AWS: Encryption in transit](https://docs.aws.amazon.com/datasync/latest/userguide/encryption-in-transit.html) (mTLS 1.3; checked 2026-12-01)
- [AWS: Performance counters](https://docs.aws.amazon.com/datasync/latest/userguide/transfer-performance-counters.html)
- [AWS: DataSync document history](https://docs.aws.amazon.com/datasync/latest/userguide/doc-history.html) (Enhanced mode history, Snowball Edge support ended, Discovery removed; checked 2026-12-01)
- AWS What's New: [Enhanced mode for on-premises file transfers (2025-12-12)](https://aws.amazon.com/about-aws/whats-new/2025/12/aws-datasync-scalability-performance-on-premises-file-transfers/), [HDFS, Azure Blob, and Hyper-V (2026-07-28)](https://aws.amazon.com/about-aws/whats-new/2026/07/aws-datasync-hdfs-azure-blob-hyper-v/), [FSx for Windows, ONTAP, and OpenShift (2026-10-29)](https://aws.amazon.com/about-aws/whats-new/2026/10/datasync-enhanced-fsx-openshift/)
- [AWS: DataSync FAQs](https://aws.amazon.com/datasync/faqs/) (locations, S3 metadata, compression, Storage Gateway pairing; partly read, checked 2026-12-01)
- [AWS: DataSync pricing](https://aws.amazon.com/datasync/pricing/) (worked examples only; checked 2026-12-01)
- [AWS: Snowball Edge availability change](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html) and [AWS: Snow device updates](https://aws.amazon.com/blogs/storage/aws-snow-device-updates/) (Snowcone discontinued 2024-11-12; Snowball Edge for existing customers only from 2025-11-07)
