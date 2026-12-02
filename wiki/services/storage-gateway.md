---
title: AWS Storage Gateway
type: service
tags: [storage-gateway, hybrid-storage, s3-file-gateway, fsx-file-gateway, volume-gateway, cached-volumes, stored-volumes, tape-gateway, vtl, iscsi, nfs, smb, ebs-snapshots, s3, s3-glacier, data-center-extension, migration, disaster-recovery]
certs: [aws-saa]
updated: 2026-12-01
---

# AWS Storage Gateway

AWS Storage Gateway lets on-premises servers use AWS storage through protocols they already speak. You run a gateway near those servers. To the servers it looks like an ordinary file server, an iSCSI disk array, or an iSCSI tape library. Behind the scenes it keeps a local cache (or, in one mode, the whole dataset) on local disks and stores the data in [S3](s3.md), the S3 Glacier classes, or [EBS](ebs.md) snapshots. For how its gateway types map to block, file, and object storage, see [Storage Fundamentals](../concepts/storage.md#hybrid-storage-aws-storage-gateway).

The course frames it as a bridge for four jobs:

- **Data center extension.** On-premises storage is full, so new capacity comes from AWS while servers keep using local protocols.
- **Backup and disaster recovery.** Volumes or files stay usable on-premises, and a copy builds up in AWS, where it can be restored.
- **Tape replacement.** Backup software keeps writing to "tapes", but the tapes are virtual and stored in S3 and S3 Glacier.
- **Migration.** Data moves into AWS gradually, while systems keep running on-premises.

Storage Gateway gives servers ongoing access to AWS storage. When the goal is to copy a dataset into AWS once, or on a schedule, [AWS DataSync](datasync.md) is the copy tool; AWS suggests migrating existing data with DataSync and then using S3 File Gateway if on-premises users still need the files.

You choose the gateway type when you create the gateway, so the decision is architectural: which protocol the servers need, and whether the primary copy of the data should live on-premises or in AWS.

## Where the Gateway Runs

The gateway is software. AWS supplies it as a virtual machine image for VMware ESXi, Microsoft Hyper-V, Linux KVM, and Nutanix AHV, and as an AMI for EC2 ([AWS: Tape Gateway requirements](https://docs.aws.amazon.com/storagegateway/latest/tgw/Requirements.html), checked 2026-11-30). Only S3 File Gateway, cached Volume Gateway, and Tape Gateway can run on EC2; **stored volumes cannot**, because their whole point is to keep the primary data on on-premises disks ([AWS: Volume Gateway on EC2](https://docs.aws.amazon.com/storagegateway/latest/vgw/ec2-gateway-common.html)). [On-premises or on EC2](#on-premises-or-on-ec2) explains when each placement fits.

AWS also sold a physical Storage Gateway Hardware Appliance. It has not been sold since 2025-05-12, and existing appliances are supported until May 2028 ([AWS: Hardware Appliance](https://docs.aws.amazon.com/storagegateway/latest/tgw/hardware-appliance.html)). The lectures still mention it as an option; treat it as legacy.

Each gateway uses two kinds of local disk:

| Local disk    | Purpose                                                                                                                                     |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Cache storage | Holds recently read and written data so servers get local-network performance, and durably holds data that is still waiting to upload       |
| Upload buffer | A staging area for data on its way to AWS, uploaded asynchronously over an encrypted connection (Volume and Tape Gateway; not File Gateway) |

Stored volumes replace the cache with **local storage** that holds the full volumes. For Tape Gateway, AWS lists cache disks of 150 GiB to 64 TiB and an upload buffer of 150 GiB to 2 TiB ([AWS: Tape Gateway quotas](https://docs.aws.amazon.com/storagegateway/latest/tgw/resource-gateway-limits.html)).

### On-premises or on EC2

A Storage Gateway belongs on the **same side as the servers that use it**. In the usual case those servers are on-premises, so the gateway runs on-premises too, and every scenario in the lectures (data center extension, backup, tape replacement, migration) assumes that.

The reason is the cache. The gateway gives servers local-network performance because reads and writes hit its local cache and upload to AWS asynchronously in the background. NFS, SMB, and iSCSI are chatty, latency-sensitive protocols built for a LAN. If on-premises servers used a gateway on EC2, every one of those requests would cross the VPN or Direct Connect link, and the cache would sit on the far side of the WAN, where it no longer helps. This is reasoning from how the gateway works; AWS's EC2 deployment pages do not discuss on-premises clients.

A gateway on EC2 fits when the servers using it are **also in AWS**. The lectures' examples are:

- **Disaster recovery.** The site is lost, so a backup server and a Tape Gateway on EC2 retrieve archived tapes and restore from them, or EC2 applications use cached volumes.
- **After a migration.** The physical tape library is gone, but old tape backups must stay readable, so the backup server and Tape Gateway run on EC2.

AWS does not list use cases on its EC2 deployment pages; these come from the course. Its security group guidance points the same way: the gateway's security group "should not allow incoming connections from the outside internet" and should allow "only instances within the gateway security group to communicate with the gateway" ([AWS: S3 File Gateway requirements](https://docs.aws.amazon.com/filegateway/latest/files3/Requirements.html), checked 2026-11-30). Data transfer from the Storage Gateway service to a gateway on EC2 in the same Region is also free ([AWS: Storage Gateway pricing](https://aws.amazon.com/storagegateway/pricing/)).

On EC2, you build both network paths yourself:

| Path                   | What you configure                                                                                                                                                                                                                                                                                                                                                                                                           |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Clients to the gateway | Security group rules from the client instances: TCP/UDP 2049, 111, and 20048 for NFS (111 and 20048 for NFSv3 only); TCP 445 for SMB (the port table also lists 139 for SMBv2); TCP 3260 for iSCSI ([AWS: S3 File Gateway on EC2](https://docs.aws.amazon.com/filegateway/latest/files3/ec2-gateway-file.html); [AWS: Volume Gateway on EC2](https://docs.aws.amazon.com/storagegateway/latest/vgw/ec2-gateway-common.html)) |
| Activation             | TCP 80 from the host whose browser activates the gateway, used only during activation; close it afterward                                                                                                                                                                                                                                                                                                                    |
| Gateway to AWS         | A path to the Storage Gateway service endpoint (and S3, for S3 File Gateway): a public IP or NAT gateway, or VPC interface endpoints. See [How the Gateway Reaches AWS](#how-the-gateway-reaches-aws)                                                                                                                                                                                                                        |

An on-premises gateway needs only the third path to cross the WAN; its clients reach it over the local network.

### Gateway software versions

Older gateways run on Amazon Linux 2. AWS replaced those images with Amazon Linux 2023 versions (S3 File Gateway 1.x to 2.x, Tape and Volume Gateway 2.x to 3.x). New activations of AL2 gateways have been restricted since 2026-01-05, and AL2 gateways stopped receiving software updates and support on 2026-06-30. They keep working and the data stays in AWS, but the move is a migration to a new gateway VM, not an in-place upgrade ([AWS: AL2 to AL2023 migration](https://docs.aws.amazon.com/storagegateway/latest/vgw/al2-to-al2023-migration.html), checked 2026-11-30).

## How the Gateway Reaches AWS

All gateway types talk to the **Storage Gateway service endpoint** over HTTPS (TCP 443). The lectures show it as a public endpoint, reached over the internet or a [Direct Connect public VIF](direct-connect.md#public-vifs). Standard, dual-stack (IPv4 and IPv6), and FIPS endpoints are available ([AWS: Tape Gateway requirements](https://docs.aws.amazon.com/storagegateway/latest/tgw/Requirements.html)).

For a private path, you activate the gateway with a [VPC interface endpoint](vpc-interface-endpoints.md) for Storage Gateway, reached from on-premises over a [Site-to-Site VPN](site-to-site-vpn.md) or a Direct Connect private or transit VIF. S3 File Gateway also uploads to S3, so a fully private design adds an S3 interface endpoint. That endpoint path needs extra TCP ports (1026–1028, 1031, and 2222) open to the endpoint. [Gateways vs Endpoints](../concepts/networking.md#gateways-vs-endpoints) walks through that design.

## Choosing a Gateway Type

| Gateway type                | What servers see                                  | Primary copy of the data                                | Typical use                                                                    |
| --------------------------- | ------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------ |
| S3 File Gateway             | NFS or SMB file shares                            | Your S3 bucket, one object per file                     | File storage extension, getting files into S3 for other AWS services, backups  |
| Tape Gateway                | iSCSI tape library: media changer and tape drives | AWS-managed S3; archived tapes in S3 Glacier classes    | Replacing physical tape without changing backup software                       |
| Volume Gateway, stored mode | iSCSI block volumes                               | On-premises local storage; EBS snapshots in AWS         | Full-disk backup, disaster recovery, migration; low-latency access to all data |
| Volume Gateway, cached mode | iSCSI block volumes                               | AWS-managed S3; frequently used data cached on-premises | Extending block storage capacity into AWS                                      |
| FSx File Gateway            | SMB file shares                                   | Amazon FSx for Windows File Server                      | Closed to new customers since 2024-10-28                                       |

The course's rule of thumb holds up: if a question says **volumes**, start with Volume Gateway; **tapes**, Tape Gateway; **files**, NFS, or SMB, File Gateway. Within Volume Gateway, the deciding question is whether the site needs more capacity (cached) or a copy of local data in AWS (stored).

## S3 File Gateway

![S3 File Gateway: SMB and NFS clients at AEM Premises use file shares on a gateway, which also integrates with Active Directory. The gateway talks over HTTPS to the public endpoint, and files are mapped 1:1 as S3 objects in Standard, Standard-IA, One Zone-IA, or Intelligent-Tiering. Notes say SMB shares can integrate with Active Directory for file authorisation and lifecycle policies can automatically control storage classes](../assets/storage-gateway-s3-file-gateway.png)

S3 File Gateway presents **file shares** over NFS (v3 and v4.1) or SMB (v2 and v3) and stores each file as an object in an S3 bucket in your account ([AWS: What is S3 File Gateway](https://docs.aws.amazon.com/filegateway/latest/files3/what-is-file-s3.html)). Unlike Volume and Tape Gateway, the bucket is yours and readable with the S3 API: files written through the share appear as ordinary objects, and objects added to the bucket can appear in the share.

### Bucket shares and file-to-object mapping

![Bucket share architecture at A4L Premises: Srv1 uses SMB to FileShare1 and Srv2 uses NFS to FileShare2, with Active Directory for SMB authentication, on File Gateway 1 with a cache. Files such as /winkie.jpg and /omgwow/roffle.png map to objects such as s3://a4l-fileshare1/omgwow/roffle.png. Notes say S3 objects are visible as on-premises files, a bucket share is an AWS S3 bucket plus an on-premises file share, 10 bucket shares per file gateway (now 50), primary data is held in S3, and the bucket integrates with AWS services such as Lambda](../assets/storage-gateway-file-bucket-share.png)

The course calls a file share linked to a bucket a **bucket share**. The path of each file becomes the object key: `/omgwow/roffle.png` on the share becomes the key `omgwow/roffle.png` in the bucket, the same way S3 represents folders through key prefixes (see [flat namespace](s3.md#flat-namespace--there-are-no-folders)).

- **One bucket per share.** Each share connects to one bucket. Several shares can use the same bucket, but each must use its own non-overlapping prefix, which cannot be changed after the share is created ([AWS: Create an NFS file share](https://docs.aws.amazon.com/filegateway/latest/files3/CreatingAnNFSFileShare.html)).
- **Shares per gateway.** The old lecture slide says 10; AWS raised it to **50** in 2023 ([AWS: Storage Gateway quotas](https://docs.aws.amazon.com/general/latest/gr/sg.html); [What's New, 2023](https://aws.amazon.com/about-aws/whats-new/2023/01/amazon-s3-file-gateway-maximum-file-shares-gateway-10-50/)).
- **Largest file.** 5 TB; larger writes fail ([Storage Gateway FAQs](https://aws.amazon.com/storagegateway/faqs/)).
- **Authentication.** SMB shares can use Active Directory (on-premises, or [AWS Managed Microsoft AD](directory-service.md#aws-managed-microsoft-ad)) for user authentication and file permissions; NFS shares use client allow lists and squash settings.
- **Caching.** The primary copy is in S3; the gateway's local cache holds recently read and written data so most access runs at local-network speed.

Because the data is in your bucket, anything that reads S3 can use it: [S3 event notifications](s3.md#event-notifications) that trigger [Lambda](lambda.md), [Athena](athena.md) queries, analytics, or another Region through replication.

### Several sites on one bucket

![Multiple contributors: File Gateway 1 at A4L Premises and File Gateway 2 at A4L Premises 2 both present the same files from s3://a4l-fileshare1. Notes say use the NotifyWhenUploaded API to notify other gateways when objects are changed, and File Gateway doesn't support object locking, so use read-only mode on other shares or tightly control file access](../assets/storage-gateway-file-multiple-contributors.png)

Two or more sites can each run a gateway that presents the same bucket. Writes flow up to S3 automatically, but nothing flows back down automatically by default. Each gateway lists files from its own cached view of the bucket, so a file written at site 1 is invisible at site 2 until site 2 refreshes ([AWS: Monitoring S3 File Gateway](https://docs.aws.amazon.com/filegateway/latest/files3/monitoring-file-gateway.html)).

- **NotifyWhenUploaded** asks the gateway to send an event, through [EventBridge](eventbridge.md), once a set of written files has fully uploaded to S3.
- **RefreshCache** tells a gateway to re-list the bucket so new or changed objects appear on its share. A common design runs RefreshCache on site 2 when site 1's upload event arrives.
- **Automated cache refresh** is a per-share setting: after a TTL expires, opening a directory refreshes it. AWS warns that TTLs under 30 minutes can hurt gateway performance ([AWS: Create an NFS file share](https://docs.aws.amazon.com/filegateway/latest/files3/CreatingAnNFSFileShare.html)). The lectures predate this setting and say there is no automatic refresh.

The bigger limit is concurrency. File Gateway has **no file locking or coherency across gateways**. If two sites edit the same file, the last upload wins and the other change is lost. AWS does not support multiple writers to one bucket and recommends a single writer, with the other shares set to read-only ([AWS whitepaper: Bucket shares with multiple contributors](https://docs.aws.amazon.com/whitepapers/latest/file-gateway-hybrid-cloud-storage-architectures/bucket-shares-with-multiple-contributors.html); [Storage Gateway FAQs](https://aws.amazon.com/storagegateway/faqs/)). Read-only shares only stop writes through that share; nothing stops a writable share elsewhere from changing the same objects.

> [!warning] Gotcha
> The lecture says File Gateway "doesn't support object locking." It means **file locking** between writers. **S3 Object Lock** is a different feature, write-once-read-many retention on objects, and File Gateway can use buckets that have [Object Lock](s3.md#object-lock) turned on.

### Replication and lifecycle

![Multiple contributors and replication: two premises with File Gateway 1 and File Gateway 2 write to s3://a4l-fileshare1 in us-east-1, which uses cross-Region replication to s3://a4l-backup in us-west-1](../assets/storage-gateway-file-replication.png)

Standard S3 features work on the bucket behind a share. The lecture shows [cross-Region replication](s3.md#replication) to a bucket in another Region as cheap multi-Region disaster recovery. That works, but AWS warns that S3 Versioning, cross-Region replication, or rsync-style uploads through File Gateway "can have significant cost implications" ([AWS: Create an NFS file share](https://docs.aws.amazon.com/filegateway/latest/files3/CreatingAnNFSFileShare.html)). The gateway uploads changed files, and metadata changes (owner, timestamp, permissions) replace whole objects, so every change can create a new version and a new replicated copy.

![Lifecycle with File Gateway: files at A4L Premises map to objects in s3://catpicsbackups, which lifecycle rules move from S3 Standard to S3 Standard-IA after 30 days and to S3 Glacier after 90 days](../assets/storage-gateway-file-lifecycle.png)

[Storage classes](s3.md#storage-classes) are where the old lecture needs the most correction ([AWS: Using storage classes with S3 File Gateway](https://docs.aws.amazon.com/filegateway/latest/files3/storage-classes.html), checked 2026-11-30):

- A share writes new objects in one default class: **S3 Standard**, Intelligent-Tiering, Standard-IA, or One Zone-IA. For the two IA classes, AWS recommends writing to Standard and using a [lifecycle rule](s3.md#lifecycle-configuration) to transition, because IA classes have a 30-day minimum and the gateway rewrites objects when metadata changes.
- Lifecycle rules can move objects to S3 Glacier Flexible Retrieval or Deep Archive, as the lecture shows. The file then stays listed on the share, but **reading or updating it fails with an I/O error** until the object is restored to S3. The gateway reports these as `InaccessibleStorageClass` errors.
- **S3 Glacier Instant Retrieval is not supported**, and Intelligent-Tiering's archive tiers should not be used for data accessed through a share.

So lifecycle-to-Glacier fits data that is finished with, such as old backups, not files people still open.

## Tape Gateway (VTL)

### Traditional tape backup

![Traditional tape backup: at A4L Premises a backup server connects over iSCSI to a tape library's media changer and tape drives. Equipment (tapes, software, library) has CAPEX and OPEX costs. Only tapes physically in the library can be used for backups and restores; tapes move offsite when not in active use, and transport takes time and money. Offsite tape storage is often managed by a third party](../assets/storage-gateway-traditional-tape-backup.png)

Large backups still often go to tape. A common format is LTO (Linear Tape-Open). The lecture quotes LTO-9 at 24 TB native and 60 TB compressed; the shipping LTO-9 cartridge holds **18 TB native, 45 TB compressed**, and LTO-10 holds 30 TB native ([IBM: LTO-9 data cartridge](https://www.ibm.com/products/lto-9-tape-media); [Blocks and Files: LTO-10](https://www.blocksandfiles.com/tape/2025/05/30/latest-generation-lto-10-tape-arrives-at-spectra-logic/1593183)). Tape is sequential, so a drive must wind to the data to read it, and data is written or read as a whole rather than updated in place.

The parts of a tape system are:

- **Tape drive.** Reads or writes the one tape inside it.
- **Media changer** (also called a loader or robot). Moves tapes between drives and slots.
- **Library.** One or more drives, one or more changers, and slots for tapes not in a drive.
- **Shelf.** Anywhere that is not the library, usually an offsite store.

The backup server connects to the library over iSCSI and sees the drives and the media changer as devices. Only tapes in the library can be written or restored. Tapes not in use go offsite for safety, often to a third party, and moving them costs time and money on top of buying and running the equipment.

### How Tape Gateway replaces it

![Tape Gateway: at AEM Premises a backup server connects over iSCSI to a gateway that presents a media changer and tape drive. The gateway uses HTTPS to the public endpoint. Active tapes are stored in S3; archived or exported tapes are stored in the virtual tape shelf (VTS) in S3 Glacier Flexible Retrieval or Deep Archive. Virtual tape 100 GiB to 15 TiB; 1 PiB total storage across 1,500 virtual tapes](../assets/storage-gateway-tape-gateway.png)

Tape Gateway pretends to be an iSCSI tape library. Each gateway has one **virtual tape library (VTL)** with one media changer and **10 tape drives**, which the backup software sees as iSCSI devices ([AWS: How Tape Gateway works](https://docs.aws.amazon.com/storagegateway/latest/tgw/StorageGatewayConcepts.html)). The backup software needs little change beyond pointing at the gateway. AWS publishes a tested list of backup applications, including Veeam, Veritas NetBackup and Backup Exec, Commvault, and IBM Storage Protect ([AWS: Tape Gateway requirements](https://docs.aws.amazon.com/storagegateway/latest/tgw/Requirements.html)).

1. Backups write to the gateway's cache and upload buffer at local-network speed.
2. The gateway uploads the data asynchronously to virtual tapes in the VTL, which AWS stores in S3 that it manages.
3. When the backup software ejects (exports) a tape, the gateway moves it to the **virtual tape shelf (VTS)**, the archive, backed by **S3 Glacier Flexible Retrieval or S3 Glacier Deep Archive** in the gateway's Region.
4. Archived tapes cannot be read directly. To read one, you retrieve it back into a gateway's VTL: typically within 3–5 hours from Flexible Retrieval and within 12 hours from Deep Archive ([AWS: How Tape Gateway works](https://docs.aws.amazon.com/storagegateway/latest/tgw/StorageGatewayConcepts.html)).

Limits ([AWS: Tape Gateway quotas](https://docs.aws.amazon.com/storagegateway/latest/tgw/resource-gateway-limits.html), checked 2026-11-30):

| Quota                         | Value                 |
| ----------------------------- | --------------------- |
| Virtual tape size             | 100 GiB to **15 TiB** |
| Tapes in a gateway's VTL      | 1,500, or 1 PiB total |
| Tapes and capacity in archive | No limit              |

> [!warning] Gotcha
> The older Tape lecture says virtual tapes go up to 5 TiB and explains this as the S3 object size limit. The current maximum is **15 TiB**, as the newer combined lecture says, so that explanation no longer applies; AWS does not document how a tape is laid out in S3.

Tape Gateway fits three cases from the lecture: keep the existing backup software but drop the physical library and offsite transport; add capacity to a backup system that is running out of tape; or migrate to AWS while keeping old tape backups readable, by running the backup server and a Tape Gateway on EC2.

## Volume Gateway

Volume Gateway presents **iSCSI block volumes**, the same thing a SAN presents. Servers format them with a file system and use them like local disks; the course compares them to [EBS](ebs.md) volumes running on-premises. iSCSI is a SAN (block) protocol, while NAS devices share files over NFS or SMB; the lecture lumps the two together. Like any block device, a volume is attached to one server at a time unless the servers run a cluster-aware file system; the slide's "single connection per volume unless servers are clustered" reflects that general rule rather than a documented Storage Gateway limit.

Both modes take point-in-time **snapshots that are stored as EBS snapshots**. They are incremental, and you can restore them as a new gateway volume or, for snapshots up to 16 TiB, as an EBS volume for EC2 ([AWS: How Volume Gateway works](https://docs.aws.amazon.com/storagegateway/latest/vgw/StorageGatewayConcepts.html)).

### Stored mode

![Volume Gateway (Stored): at AEM Premises an app server uses iSCSI to reach a gateway with local storage and an upload buffer. Primary data is stored on-premises; backup data is asynchronously replicated over HTTPS to the Storage Gateway endpoint, and the AWS side creates EBS snapshots that can be used to create standard EBS volumes, ideal for migrations. Volumes are made available via iSCSI, single connection per volume unless servers are clustered. 16 TiB per volume, 32 volumes max, 512 TiB total](../assets/storage-gateway-volume-stored.png)

In stored mode, the **primary copy of every volume lives on the gateway's local storage**. Writes go to local disk and to the upload buffer, which uploads them asynchronously to AWS. The data is kept as EBS snapshots.

The lectures describe this as continuous, automatic backup. More precisely, AWS gives each stored volume a **default snapshot schedule of once a day**, which you cannot remove; you can change it to every 1, 2, 4, 8, 12, or 24 hours, or take one-time snapshots ([AWS: Scheduling snapshots](https://docs.aws.amazon.com/storagegateway/latest/vgw/SchedulingSnapshot.html)). Your recovery point objective in AWS is therefore set by the snapshot schedule, not by the upload alone.

What stored mode gives you:

- **Full-disk backups** of servers in AWS, as EBS snapshots.
- **Disaster recovery and migration.** Snapshots can become EBS volumes attached to EC2 instances, so a copy of an on-premises server's disks can be brought up in AWS.
- **Local-network performance** for all data, because everything is local.

What it does **not** give you is more capacity. Every byte presented to servers needs a byte of local disk. The course stresses this as the main exam trap.

Limits: up to **32 volumes** per gateway, each up to **16 TiB**, for **512 TiB** per gateway ([AWS: Volume Gateway quotas](https://docs.aws.amazon.com/storagegateway/latest/vgw/resource-gateway-limits.html)). The older lecture says "TB"; AWS states these figures in TiB.

### Cached mode

![Volume Gateway (Cached): at AEM Premises an app server uses iSCSI to reach a gateway with cache storage and an upload buffer. Primary data is stored in AWS and frequently accessed data is cached locally, ideal for extending storage into AWS. Over HTTPS, the Storage Gateway endpoint stores primary data on S3-backed volumes in an AWS-managed bucket, and snapshots are stored as standard EBS snapshots. 32 TiB per volume, 32 volumes max, 1 PiB total capacity](../assets/storage-gateway-volume-cached.png)

In cached mode, the **primary copy lives in AWS** and the gateway keeps only frequently used data in its local cache. Servers still see full-size local volumes, but most of the bytes are in AWS. This is **data center extension**: a site that has run out of rack space or disk can present far more storage than it holds.

The data sits in S3 that AWS manages. It is visible in the Storage Gateway console but **not as objects in any bucket you own**: you cannot read it with the S3 API or the S3 console, which also makes sense because it is raw block data, not files ([AWS: How Volume Gateway works](https://docs.aws.amazon.com/storagegateway/latest/vgw/StorageGatewayConcepts.html)). Cached volumes get no default snapshot schedule; you add one if you want EBS snapshots ([AWS: Scheduling snapshots](https://docs.aws.amazon.com/storagegateway/latest/vgw/SchedulingSnapshot.html)).

Limits: up to **32 volumes** per gateway, each up to **32 TiB**, for **1,024 TiB (1 PiB)** per gateway. A snapshot of a cached volume larger than 16 TiB can be restored to a gateway volume but not to an EBS volume ([AWS: Volume Gateway quotas](https://docs.aws.amazon.com/storagegateway/latest/vgw/resource-gateway-limits.html)).

> [!warning] Gotcha
> The lectures say a cached gateway can run with "almost none" of the data local, for example 100 GB of cache in front of hundreds of terabytes. Data that is not in the cache comes from AWS at WAN speed, so the cache must hold the **working set**. AWS's sizing guidance is a cache of at least 20% of the existing file store, larger than the upload buffer ([AWS: How Volume Gateway works](https://docs.aws.amazon.com/storagegateway/latest/vgw/StorageGatewayConcepts.html)).

### Stored vs cached

| Question                          | Stored mode                       | Cached mode                             |
| --------------------------------- | --------------------------------- | --------------------------------------- |
| Where is the primary copy?        | On-premises local storage         | AWS-managed S3                          |
| Does it add on-premises capacity? | No                                | Yes; only the cache is local            |
| Latency for all data              | Local-network                     | Local for cached data; WAN for the rest |
| Backups in AWS                    | EBS snapshots, default once a day | EBS snapshots on a schedule you add     |
| Volume / gateway maximum          | 16 TiB / 512 TiB                  | 32 TiB / 1 PiB                          |
| Runs on EC2                       | No                                | Yes                                     |

> [!warning] Gotcha
> Neither mode writes to EBS **volumes**. Stored data stays on-premises, cached data sits in AWS-managed S3, and only the snapshots are EBS snapshots, which you can restore to EBS volumes.

## FSx File Gateway

FSx File Gateway presents SMB shares backed by an [Amazon FSx for Windows File Server](../concepts/storage.md#file-storage) file system, with a local cache for low-latency access from branch offices. It has not been available to new customers since 2024-10-28 ([AWS: What is FSx File Gateway](https://docs.aws.amazon.com/filegateway/latest/filefsxw/what-is-file-fsxw.html)), and the lectures do not cover it.

## Pricing

Storage Gateway pricing combines the storage it uses in AWS (S3, S3 Glacier classes, or EBS snapshot storage), requests, data written to AWS by the gateway, and data transferred out. The data-written charge is capped per gateway per month (US$125 according to the pricing page's footnote), and the first 100 GB written per account is free. Data transfer out from the service to a gateway running on EC2 in the same Region is free. Rates vary by Region and gateway type; the pricing tables did not load for this check, so no per-GB rates are quoted here ([AWS: Storage Gateway pricing](https://aws.amazon.com/storagegateway/pricing/), checked 2026-11-30).

## Exam Recap

> [!tip] Exam Tip
>
> - **Keywords pick the gateway type:** volumes or iSCSI block storage means **Volume Gateway**; tapes, VTL, or existing backup software means **Tape Gateway**; files, NFS, or SMB means **S3 File Gateway**.
> - **Volume stored:** primary data on-premises, low latency, backups as EBS snapshots for disaster recovery and migration. **Does not add capacity.**
> - **Volume cached:** primary data in AWS-managed S3, frequently used data cached locally. **Data center extension.**
> - **Tape Gateway:** virtual tapes in S3; ejected tapes archived to S3 Glacier Flexible Retrieval or Deep Archive; unlimited archive.
> - **S3 File Gateway:** each file is an object in **your** bucket, so S3 events, Lambda, Athena, lifecycle, and replication all apply. Volume and Tape data is **not** readable through the S3 API.
> - **Several sites on one bucket:** use NotifyWhenUploaded and RefreshCache (or automated cache refresh) to show new files; there is **no file locking**, so keep one writer.
> - **Ongoing access vs a one-off copy:** Storage Gateway lets on-premises servers keep working with data stored in AWS, through a local file share, volume, or tape library, while [DataSync](datasync.md) only copies data from one location to another, once or on a schedule; nothing keeps using it once the copy finishes.
> - **Place the gateway on the same side as the servers that use it**, which normally means on-premises. A gateway on EC2 (not possible for stored volumes) serves clients in AWS, such as disaster recovery or reading old tapes after a migration.
> - The gateway reaches AWS over the internet, a Direct Connect public VIF, or privately through a VPC interface endpoint.

## References

- Adrian Cantrill, AWS Certified Solutions Architect – Associate (SAA-C03): "AWS Storage Gateway" (newer combined lesson), and the earlier three-part series "Storage Gateway – Volume", "Storage Gateway – Tape (VTL) Mode", and "Storage Gateway – File Mode"
- [AWS: How Volume Gateway works](https://docs.aws.amazon.com/storagegateway/latest/vgw/StorageGatewayConcepts.html) (checked 2026-11-30)
- [AWS: Volume Gateway quotas](https://docs.aws.amazon.com/storagegateway/latest/vgw/resource-gateway-limits.html) (checked 2026-11-30)
- [AWS: Scheduling Volume Gateway snapshots](https://docs.aws.amazon.com/storagegateway/latest/vgw/SchedulingSnapshot.html) (checked 2026-11-30)
- [AWS: How Tape Gateway works](https://docs.aws.amazon.com/storagegateway/latest/tgw/StorageGatewayConcepts.html) (checked 2026-11-30)
- [AWS: Tape Gateway quotas](https://docs.aws.amazon.com/storagegateway/latest/tgw/resource-gateway-limits.html) (checked 2026-11-30)
- [AWS: Tape Gateway requirements](https://docs.aws.amazon.com/storagegateway/latest/tgw/Requirements.html) (hosts, ports, endpoints, tested backup software; checked 2026-11-30)
- [AWS: S3 File Gateway requirements](https://docs.aws.amazon.com/filegateway/latest/files3/Requirements.html) (port table, EC2 security group guidance; checked 2026-11-30)
- [AWS: Deploy an EC2 host for S3 File Gateway](https://docs.aws.amazon.com/filegateway/latest/files3/ec2-gateway-file.html) and [Volume Gateway on EC2](https://docs.aws.amazon.com/storagegateway/latest/vgw/ec2-gateway-common.html) (client ports; cached volumes only; checked 2026-11-30)
- [AWS: What is S3 File Gateway](https://docs.aws.amazon.com/filegateway/latest/files3/what-is-file-s3.html) (checked 2026-11-30)
- [AWS: Create an NFS file share](https://docs.aws.amazon.com/filegateway/latest/files3/CreatingAnNFSFileShare.html) (prefixes, cache refresh TTL, versioning and replication cost warning; checked 2026-11-30)
- [AWS: Using storage classes with S3 File Gateway](https://docs.aws.amazon.com/filegateway/latest/files3/storage-classes.html) (checked 2026-11-30)
- [AWS: Monitoring S3 File Gateway](https://docs.aws.amazon.com/filegateway/latest/files3/monitoring-file-gateway.html) (NotifyWhenUploaded, RefreshCache; checked 2026-11-30)
- [AWS whitepaper: Bucket shares with multiple contributors](https://docs.aws.amazon.com/whitepapers/latest/file-gateway-hybrid-cloud-storage-architectures/bucket-shares-with-multiple-contributors.html)
- [AWS: Storage Gateway endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/sg.html) (50 file shares per gateway; checked 2026-11-30)
- [AWS What's New: S3 File Gateway increases file shares per gateway from 10 to 50](https://aws.amazon.com/about-aws/whats-new/2023/01/amazon-s3-file-gateway-maximum-file-shares-gateway-10-50/)
- [AWS: Storage Gateway FAQs](https://aws.amazon.com/storagegateway/faqs/) (checked 2026-11-30)
- [AWS: Storage Gateway pricing](https://aws.amazon.com/storagegateway/pricing/) (checked 2026-11-30)
- [AWS: Storage Gateway Hardware Appliance](https://docs.aws.amazon.com/storagegateway/latest/tgw/hardware-appliance.html)
- [AWS: What is FSx File Gateway](https://docs.aws.amazon.com/filegateway/latest/filefsxw/what-is-file-fsxw.html)
- [AWS: AL2 to AL2023 migration](https://docs.aws.amazon.com/storagegateway/latest/vgw/al2-to-al2023-migration.html) (checked 2026-11-30)
- [IBM: LTO-9 data cartridge](https://www.ibm.com/products/lto-9-tape-media); [Blocks and Files: LTO-10 arrives](https://www.blocksandfiles.com/tape/2025/05/30/latest-generation-lto-10-tape-arrives-at-spectra-logic/1593183)
