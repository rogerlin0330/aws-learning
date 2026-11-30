---
title: AWS Direct Connect
type: service
tags: [direct-connect, dx, hybrid-networking, dx-location, cross-connect, loa-cfa, hosted-connection, virtual-interface, vif, private-vif, public-vif, transit-vif, direct-connect-gateway, bgp, vlan, resilience, high-availability, resiliency-toolkit, lag, macsec, vpn, private-ip-vpn, transit-gateway]
certs: [aws-saa]
updated: 2026-11-29
---

# AWS Direct Connect

AWS Direct Connect (DX) is a **private physical network connection** between your network and AWS. Instead of crossing the public internet, your traffic travels over a physical fiber link from your router to an AWS router in a **Direct Connect location**, and from there over AWS's own network into an AWS Region.

It is the other main way, besides [AWS Site-to-Site VPN](site-to-site-vpn.md), to connect an on-premises network to AWS. The two make opposite tradeoffs:

| | Site-to-Site VPN | Direct Connect |
| --- | --- | --- |
| Path | The public internet | A private physical link |
| Setup time | Minutes to hours, all software | Days to months, because cables and ports are involved |
| Latency | Varies with the internet path | Low and consistent |
| Bandwidth | 1.25 Gbps per tunnel (5 Gbps with Large Bandwidth Tunnels) | 1, 10, 100, or 400 Gbps per dedicated port |
| Encryption | Always ([IPsec](../concepts/ipsec-vpn.md)) | **None by default**; add MACsec or a VPN |
| Resilience | Two tunnels in different AZs by default | **None by default**; you design it |

Three ideas explain most of how Direct Connect behaves:

1. **It is physical.** What you buy from AWS is a **port**. Cables, cross connects, and routers must then be arranged around it, and each of them can fail.
2. **It is divided logically into virtual interfaces (VIFs).** Each VIF is a VLAN with its own [BGP](../concepts/bgp.md) session, and its type decides what it reaches: VPCs (private), AWS public services (public), or transit gateways (transit).
3. **It is not encrypted and not resilient unless you make it so.** Both are design work layered on top.

For how Direct Connect fits with VPNs, BGP, and VPC routing, see [Hybrid Connectivity](../concepts/networking.md#hybrid-connectivity-vpn-and-bgp).

## Physical Architecture

![Direct Connect architecture. In the middle, a Direct Connect location, not owned by AWS but a large regional data centre where AWS has space and equipment, contains an AWS Direct Connect cage with the AWS DX routers (DX endpoints) and a DX port, and a customer or comms partner cage with optional infrastructure and a customer or partner DX router. A cross connect links the AWS port to the customer or partner port. On the right, the business premises has a customer premises router or firewall, and a comms provider can extend the DX port there if you have no space or equipment at the DX location; VLAN1 (private) and VLAN2 (public) run over that extension. On the left, the AWS Region ap-southeast-2 holds a VPC with EC2 and RDS behind a virtual private gateway, reached by a private VIF, and the AWS public zone with SQS, an Elastic IP, and S3, reached by a public VIF](../assets/direct-connect-architecture.png)

A connection involves three places:

| Place | What is there |
| --- | --- |
| **AWS Region** | AWS's infrastructure, for example `ap-southeast-2`. Each Region is connected to its Direct Connect locations by redundant high-speed links, which you can treat as always available. |
| **Direct Connect location** | A large data center, usually in a major metro area, that AWS **does not own**. AWS rents space there for its **AWS Direct Connect cage**, which holds the **AWS DX routers** (the DX endpoints). Large customers may rent their own cage; otherwise a **communications partner** has one. |
| **Business premises** | Your office or data center, with a **customer premises router** or firewall |

The pieces that join them:

- **DX port.** When you order a dedicated connection, AWS allocates a port on one of its DX routers. That is all AWS provides: "a Direct Connect which is ordered directly from AWS doesn't actually provide a connection of any kind. It's just a port."
- **Cross connect.** A single fiber cable, inside the Direct Connect location, from the AWS port to a port on **your** router or a **partner's** router in the same building.
- **Extension (last mile).** If your router is not in the Direct Connect location, a carrier or partner extends the link from there to your premises. This is often the slowest part to arrange, taking weeks or months if cables must be laid.

### Dedicated and hosted connections

The lecture describes **dedicated connections**, ordered from AWS. There is a second model, **hosted connections**, provisioned by an AWS Direct Connect Partner ([AWS: dedicated connections](https://docs.aws.amazon.com/directconnect/latest/UserGuide/dedicated_connection.html); [AWS: hosted connections](https://docs.aws.amazon.com/directconnect/latest/UserGuide/hosted_connection.html), checked 2026-11-29):

| | Dedicated connection | Hosted connection |
| --- | --- | --- |
| Ordered from | AWS (console or API) | A Direct Connect Partner; you then accept it in your account |
| Speeds | 1, 10, 100, or 400 Gbps; cannot be changed after the request | 50 Mbps to 25 Gbps (1 Gbps and above only from some partners; 25 Gbps only where 100 Gbps is offered) |
| Port | A whole physical port for you | Capacity on the partner's connection. AWS polices it: traffic above the rate is dropped. |
| Virtual interfaces | Up to 50 private or public VIFs, plus up to 4 transit VIFs (51 in total) | **1** VIF |
| MACsec | Supported on 10, 100, and 400 Gbps at selected locations | Not supported |

A hosted connection suits a smaller organization without equipment at a Direct Connect location, or one that needs less than 1 Gbps.

### Ordering a dedicated connection

1. **Request the connection** at a chosen Direct Connect location and port speed. AWS can take up to 72 business hours to review the request and provision the port ([AWS: dedicated connections](https://docs.aws.amazon.com/directconnect/latest/UserGuide/dedicated_connection.html)).
2. **Download the LOA-CFA** (Letter of Authorization and Connecting Facility Assignment). It authorizes you, or your network provider, to have a cross connect made to the AWS port.
3. **Order the cross connect** from the data center operator, directly if you have equipment there, or through your partner if you do not. The LOA-CFA expires after **90 days** if the cross connect is not completed; you can download it again ([AWS: requesting cross connects](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Colocation.html)).
4. **Arrange the extension** to your premises if needed.
5. **Create virtual interfaces** and configure BGP on your router.

> [!warning] Gotcha: billing starts before you use it
> Port-hour billing starts when the port is active **or 90 days after the LOA-CFA was issued, whichever comes first** ([AWS: dedicated connections](https://docs.aws.amazon.com/directconnect/latest/UserGuide/dedicated_connection.html)). Delete a port you no longer plan to connect.

### Network requirements

Your equipment must use **single-mode fiber** with the matching transceiver (1000BASE-LX for 1 Gbps, 10GBASE-LR for 10 Gbps, 100GBASE-LR4 for 100 Gbps, 400GBASE-LR4 for 400 Gbps), support **802.1Q VLAN** encapsulation end to end, and support **BGP with MD5 authentication**. Bidirectional Forwarding Detection (BFD) is optional and speeds up failure detection ([AWS: What is Direct Connect?](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html), checked 2026-11-29).

## Virtual Interfaces

A connection is a physical pipe. **Virtual interfaces** divide it logically. Each VIF is a separate **802.1Q VLAN** with its own **BGP session** between your router and AWS, so one physical connection can carry both private and public traffic, as the VLAN1 and VLAN2 labels on the diagram show. AWS requires an MD5 key on every DX BGP session; see [BGP authentication in AWS](../concepts/bgp.md#bgp-authentication-in-aws).

| VIF type | Connects to | Reaches | Addressing |
| --- | --- | --- | --- |
| **Private VIF** | A **virtual private gateway** on one VPC, or a **Direct Connect gateway** | VPC resources by private IP. Directly to a VGW: one VPC in the same Region. Through a Direct Connect gateway: VPCs in many Regions and accounts. | Private |
| **Public VIF** | The AWS network edge | **All AWS public IP addresses and services, in all public Regions**, but not the rest of the internet | Public IPs; you advertise public prefixes you own |
| **Transit VIF** | A **Direct Connect gateway** associated with **transit gateways** | Everything attached to those [transit gateways](transit-gateway.md) | Private |

Sources: [AWS: What is Direct Connect?](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html), [AWS: virtual interfaces](https://docs.aws.amazon.com/directconnect/latest/UserGuide/WorkingWithVirtualInterfaces.html), checked 2026-11-29.

> [!note] A public VIF is global, not just the local Region
> The lecture's diagram shows the public VIF reaching the public zone of the Region next to the Direct Connect location. AWS's documentation goes further: "With a public virtual interface you can connect to all AWS public IP addresses and services globally" ([AWS: What is Direct Connect?](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html)). It still gives **no internet access**: "You do not have access to non-Amazon prefixes" ([AWS: virtual interfaces](https://docs.aws.amazon.com/directconnect/latest/UserGuide/WorkingWithVirtualInterfaces.html)). Reaching the internet over Direct Connect would need a proxy or other appliance, as the lecture says.

**Jumbo frames.** A private VIF supports an MTU of 1500 or **9001**; a transit VIF supports 1500 or **8500** ([AWS: virtual interfaces](https://docs.aws.amazon.com/directconnect/latest/UserGuide/WorkingWithVirtualInterfaces.html)).

**Route limits.** A private or transit VIF accepts 100 IPv4 and 100 IPv6 routes from you by default (up to 1,000 with prefix controls). A public VIF accepts up to 1,000. If you advertise more, the BGP session goes idle and the VIF goes down ([AWS: quotas](https://docs.aws.amazon.com/directconnect/latest/UserGuide/limits.html)). Summarize your prefixes.

## Direct Connect Gateway

A private VIF attached straight to a virtual private gateway reaches **one VPC in one Region**. A **Direct Connect gateway** removes that limit. It is a **global** resource: it is created in your account but does not live in any Region or VPC ([AWS: Direct Connect gateways](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-gateways-intro.html), checked 2026-11-29).

- **Private VIF to a Direct Connect gateway** reaches up to **20 virtual private gateways**, in any Region and account (except China Regions).
- **Transit VIF to a Direct Connect gateway** reaches up to **6 transit gateways**, again in any Region. This is how one Direct Connect connection serves transit gateways in several Regions.
- A Direct Connect gateway can also associate with an AWS Cloud WAN core network.
- **Cross-account:** the gateway owner accepts association proposals from other accounts and controls the **allowed prefixes** advertised to on-premises.

> [!warning] Gotcha: a Direct Connect gateway is not a transit router between VPCs
> VPCs associated with the same Direct Connect gateway cannot send traffic to each other through it: AWS "does not allow gateway associations that are on the same Direct Connect gateway to send traffic to each other" ([AWS: Direct Connect gateways](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-gateways-intro.html)). It connects on-premises to VPCs. For VPC-to-VPC routing, use a [transit gateway](transit-gateway.md) or [VPC peering](vpc-peering.md).

## Performance

Direct Connect gives **low and consistent latency** because traffic does not cross the public internet. At best it is a single cable; at worst, a few private links. It also gives the **highest hybrid bandwidth**: up to 400 Gbps per dedicated port, and because the port is yours, you are likely to reach its full speed. A VPN, by contrast, spends processing on encryption and crosses a shared internet path.

To combine ports, a **link aggregation group (LAG)** bundles up to four dedicated connections below 100 Gbps, or two at 100 or 400 Gbps, into one logical connection using LACP. All connections must have the same speed and terminate on the **same AWS device**, and they run active/active. A **minimum links** setting takes the whole LAG down if too few connections remain ([AWS: LAGs](https://docs.aws.amazon.com/directconnect/latest/UserGuide/lags.html)). Because every member ends on one device in one location, a LAG adds bandwidth and protects against a single cable or port failing, but **not** against losing that device or location.

## Resilience and High Availability

Direct Connect is often used for mission-critical connectivity, yet a single connection has **no built-in resilience**. The lecture's main point: Direct Connect "is a physical technology. And so, it is not resilient in any way unless you architect it that way."

### No resilience: a single connection

![No resilience. An AWS Region connects to a Direct Connect location over redundant high-speed links. Inside the location, one AWS DX router has a single cross connect to one customer or provider DX router, which is extended to one customer premises router. Warning icons mark the single points of failure: the DX location, the DX router, the cross connect, the customer DX router, the extension, the customer premises, and the customer router](../assets/direct-connect-resilience-none.png)

One connection means one port on one AWS DX router in one Direct Connect location, one cross connect, one customer DX router, one extension, and one customer premises router. The lecture counts **seven single points of failure**:

1. The Direct Connect location (power failure, up to natural disasters)
2. The AWS DX router
3. The cross connect, which is just a cable
4. The customer or provider DX router
5. The extension to your premises, often a cable under a road
6. The customer premises
7. The customer premises router

The lecture notes this is how most people provision Direct Connect, often assuming it is resilient like many other AWS services.

### OK resilience: two connections in one location

![OK resilience. Two AWS DX routers in one Direct Connect location each have a cross connect to their own customer DX router, extended to two customer premises routers at a single customer premises. The design survives a hardware failure in one path. Single points of failure remain at the DX location, the customer premises, and potentially the extension link path; if the telco uses the same cable path between the locations, it is a hidden single point of failure](../assets/direct-connect-resilience-ok.png)

Order two connections at the same location, on **separate AWS devices**, each cross-connected to its own customer DX router and extended to its own premises router. This survives a failed router or extension in one path. It still fails if the **Direct Connect location** or the **customer premises** is lost.

> [!warning] Gotcha: the hidden single point of failure
> Two extensions between the same two buildings may follow the **same physical cable route**. The lecture describes both cables entering a building under the same sidewalk and both being cut by the same roadworks. Ask the carrier for physically diverse paths.

This matches AWS's **Development and test** model: "separate connections that terminate on separate devices in one location." It protects against device failure, not location failure ([AWS: Resiliency Toolkit](https://docs.aws.amazon.com/directconnect/latest/UserGuide/resiliency_toolkit.html)).

### Better resilience: two locations

![Better resilience. The AWS Region connects to DX Location 1 and DX Location 2. Each location has one AWS DX router cross-connected to one customer DX router, extended to Customer Premises 1 and Customer Premises 2 respectively. The design protects against the failure of a location or hardware and continues at a reduced resiliency level; an outage happens only if an entire location fails and then a router in the other location or the corresponding customer premises also fails](../assets/direct-connect-resilience-better.png)

Use **two Direct Connect locations**, each with one connection, ideally extended to **two separate customer premises** far apart. Either location, or either premises, can fail. An outage needs a whole location to fail **and** hardware in the remaining path to fail.

The lecture maps this to AWS's **High resiliency** model, "two single connections to multiple locations," which is behind the **99.9%** SLA tier ([AWS: Resiliency Toolkit](https://docs.aws.amazon.com/directconnect/latest/UserGuide/resiliency_toolkit.html)). AWS's model is about Direct Connect locations; the second customer premises is the lecture's addition, and a good one, because otherwise your own building is the single point of failure.

### Great resilience: two locations, two connections each

![Great resilience. The AWS Region connects to DX Location 1 and DX Location 2. Each location has two AWS DX routers, each cross-connected to its own customer DX router, and each pair is extended to two routers at Customer Premises 1 or Customer Premises 2. HA labels mark every layer: the two locations, the pairs of routers inside each location, the extensions, the two customer premises, and the pairs of customer routers](../assets/direct-connect-resilience-great.png)

Two locations, with **two connections on separate devices in each**, extended to two routers at each of two customer premises. Any one location can fail and one path in the other can still fail. Because the extensions start and end in different buildings, they naturally follow different routes.

This is AWS's **Maximum resiliency** model, "separate connections that terminate on separate devices in more than one location," required for the **99.99%** SLA tier ([AWS: Resiliency Toolkit](https://docs.aws.amazon.com/directconnect/latest/UserGuide/resiliency_toolkit.html)).

### Resiliency Toolkit and SLA

| Lecture tier | AWS Resiliency Toolkit model | Protects against | SLA |
| --- | --- | --- | --- |
| No resilience | (none) | Nothing | Single-connection credits only; AWS does not recommend this for production |
| OK | Development and test | Device failure in one location | Not covered by the multi-site tiers |
| Better | High resiliency | Fiber cut or device failure, and loss of one location | 99.9% |
| Great | Maximum resiliency | Device, connectivity, and complete location failure | 99.99% |

The **Resiliency Toolkit** in the console walks you through ordering connections for a chosen model and places them on separate AWS devices. Its **failover testing** feature brings down a BGP session for a set time so you can confirm traffic moves to your redundant VIFs ([AWS: Resiliency Toolkit](https://docs.aws.amazon.com/directconnect/latest/UserGuide/resiliency_toolkit.html)).

> [!note] The SLA has conditions beyond the architecture
> The [Direct Connect SLA](https://aws.amazon.com/directconnect/sla/) (last updated July 24, 2026, checked 2026-11-29) defines a **Multi-Site Non-Redundant** deployment (at least two connections in at least two locations, 99.9%) and a **Multi-Site Redundant** deployment (at least four connections in at least two locations, two per location on unique AWS devices, 99.99%). Both also require an **Enterprise Support** plan, and the 99.99% tier also requires a completed Well-Architected review. Credits apply to port-hour charges, and hosted connections from partners are excluded.

**A cheaper backup.** If a second Direct Connect link is too expensive, a [Site-to-Site VPN](site-to-site-vpn.md#vpn-and-direct-connect) over the internet can be the backup path. With BGP on both, a VPC route table prefers the Direct Connect route for the same prefix and falls back to the VPN ([AWS: route priority](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-route-priority.html)).

## Encryption: MACsec and VPNs over Direct Connect

Direct Connect is private, but it does **not encrypt** your traffic. There are two ways to add encryption, and they do different jobs.

| | MACsec | IPsec VPN over Direct Connect |
| --- | --- | --- |
| Layer | Layer 2 (IEEE 802.1AE) | Layer 3 ([IPsec](../concepts/ipsec-vpn.md)) |
| Scope | **One hop**: between the AWS DX router and the device your cross connect ends on | **From your customer gateway to the AWS VPN endpoint** (virtual private gateway or transit gateway) |
| Speed | Line rate | Limited by tunnel bandwidth (1.25 Gbps per tunnel, 5 Gbps with Large Bandwidth Tunnels) and crypto overhead |
| Requirements | Dedicated connection at 10, 100, or 400 Gbps at a supporting location, and a MACsec-capable device. Not on hosted connections. | Any router that supports IPsec |
| Extra cost | None for MACsec itself | VPN connection-hours |

Sources: [AWS: MACsec](https://docs.aws.amazon.com/directconnect/latest/UserGuide/MACsec.html), [AWS: Site-to-Site VPN quotas](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html), checked 2026-11-29.

MACsec "does not provide end-to-end encryption across multiple sequential Ethernet or other network segments" ([AWS: MACsec](https://docs.aws.amazon.com/directconnect/latest/UserGuide/MACsec.html)). So if a partner's network extends the link to your premises, MACsec on the cross connect does not cover that extension. A VPN does, because it ends on your own router.

> [!note] "End-to-end" means router to AWS endpoint
> The lecture calls a VPN over Direct Connect "end-to-end encryption" from the customer gateway to the transit gateway or virtual private gateway. That is end to end **across the link**. The tunnel ends at the AWS VPN endpoint; traffic from there to an instance in the VPC is not inside IPsec. For encryption all the way to the application, use [TLS](../concepts/tls-https.md) as well.

There are two ways to run a VPN over Direct Connect, depending on the VIF.

### VPN over a public VIF

![VPN using a public VIF. Two AWS Regions, us-east-1 and ap-southeast-2. In ap-southeast-2, a VPC with an EC2 instance sits behind a virtual private gateway whose VPN endpoints have public addressing in the public zone. An encrypted tunnel runs between the customer gateway at the business premises and the AWS VPN endpoint. It can cross the public internet (many hops, variable latency) or the Direct Connect location over a public VIF (direct, low latency). Another link reaches us-east-1. Notes: the VPN tunnel creates a private connection between the customer gateway and an AWS VGW or TGW using a public VIF; VPNs traditionally run over the public internet into the AWS public zone, and VPN plus DX reaches the same public VPN endpoints over a public VIF; a VPN lets you connect to VPCs in remote Regions over the global AWS network](../assets/direct-connect-vpn-public-vif.png)

The AWS endpoints of a normal [Site-to-Site VPN](site-to-site-vpn.md) have **public IP addresses**. A private VIF reaches only private IPs, so it cannot reach them; a **public VIF** can. The VPN configuration is exactly the same as over the internet; only the transit changes. The lecture calls this **transit agnostic**.

- Works with a **virtual private gateway or a transit gateway**.
- Because a public VIF reaches AWS public addresses in every Region, the same public VIF can reach **VPN endpoints in other Regions** across the AWS global network.
- It still uses **public IP addresses**, and a public VIF opens a path between your network and **all** AWS public services ([AWS: Private IP VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/private-ip-dx.html)).

**A common pattern:** start with a VPN over the internet while Direct Connect is being provisioned, which takes minutes rather than weeks. When Direct Connect is ready, keep one VPN over a public VIF as the primary encrypted path and another over the internet as a fully separate backup. Traffic is always encrypted, and the backup shares nothing physical with the primary.

### Private IP VPN over a transit VIF

![VPN using a transit VIF. In ap-southeast-2, a VPC with an EC2 instance is attached to a transit gateway, which has private VPN endpoints. The transit gateway is associated with a Direct Connect gateway (DXGW), also linked to a transit gateway in us-east-1. An encrypted tunnel runs between the customer gateway and the TGW VPN endpoint over a transit VIF through the Direct Connect location. There is no internet path; endpoints are private only. Notes: the VPN terminates on a TGW using private IPs from the TGW CIDR, over a transit VIF and DX gateway, with no public IPs to own and no AWS public prefixes on your router; one DX gateway can be associated with TGWs in multiple Regions; with a transit VIF, VPN plus DX plus TGW uses private IPs only](../assets/direct-connect-vpn-transit-vif.png)

AWS calls this **Private IP VPN**. Every address on the path is private:

1. The [transit gateway](transit-gateway.md) is given a **transit gateway CIDR block** (RFC 1918 or RFC 6598).
2. A **transit VIF** connects to a **Direct Connect gateway**, which is associated with the transit gateway. The TGW CIDR is added to the gateway's allowed prefixes.
3. A Site-to-Site VPN is created on the transit gateway with a **private outside IP**, using the Direct Connect gateway attachment as its transport. Both tunnel ends use private addresses.

Sources: [AWS: Private IP VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/private-ip-dx.html), checked 2026-11-29.

- It **only works with a transit gateway**; a virtual private gateway does not support it.
- No public IPs on your router, no AWS public prefixes, no public VIF, and the endpoints are **not reachable from the internet**.
- Because one Direct Connect gateway can associate with transit gateways in several Regions, it also works **across Regions**.
- It **cannot be your Direct Connect backup**: it depends on Direct Connect to exist.
- It raises route limits compared with Direct Connect alone: 5,000 outbound and 1,000 inbound routes instead of 200 and 100 ([AWS: Private IP VPN](https://docs.aws.amazon.com/vpn/latest/s2svpn/private-ip-dx.html)).

## Pricing

You pay for **port hours**, whether or not data flows, and for **data transfer out** of AWS. Data transfer **in** is free at all locations. Examples from the [pricing page](https://aws.amazon.com/directconnect/pricing/), checked 2026-11-29:

| Item | Example rate |
| --- | --- |
| Dedicated port, 1 / 10 / 100 / 400 Gbps | $0.30 / $2.25 / $22.50 / $85.00 per hour (all locations except Japan) |
| Hosted connection, 50 Mbps to 25 Gbps | $0.03 to $6.20 per hour, by capacity |
| Data transfer out, US East (Ohio) to a nearby US location | $0.02 per GB |
| Data transfer in | $0.00 |

Partner, carrier, and data center charges (cross connects, extensions, rack space) are separate and often significant.

## Quotas

Selected defaults, checked 2026-11-29 ([AWS: Direct Connect quotas](https://docs.aws.amazon.com/directconnect/latest/UserGuide/limits.html)):

| Quota | Value |
| --- | --- |
| Private or public VIFs per dedicated connection | 50 (not adjustable) |
| Transit VIFs per dedicated connection | 4 |
| VIFs per hosted connection | 1 |
| Routes from you per BGP session, private or transit VIF | 100 per address family (up to 1,000 with prefix controls) |
| Routes from you per BGP session, public VIF | 1,000 (not adjustable) |
| Prefixes from AWS per transit gateway association, transit VIF | 200 |
| Direct Connect gateways per account | 200 |
| Virtual private gateways per Direct Connect gateway | 20 |
| Transit gateways per Direct Connect gateway | 6 |
| Connections per LAG | 4 below 100 Gbps, 2 at 100 or 400 Gbps |

## Exam Recap

> [!tip] Exam Tip
>
> - **"Consistent latency", "high bandwidth", "dedicated private link", "does not use the internet"** points to Direct Connect. **"Quick", "encrypted", "hours not weeks"** points to a VPN.
> - Direct Connect takes **weeks or months**. Need connectivity now? Start with a **Site-to-Site VPN**, then add Direct Connect.
> - **Not encrypted by default.** Encryption: **VPN over Direct Connect** (end to end across the link) or **MACsec** (one hop, dedicated 10/100/400 Gbps only).
> - **Not resilient by default.** HA needs **multiple connections on separate devices in multiple locations**. 99.99% = Maximum resiliency (2 locations, 2 connections each); 99.9% = High resiliency (2 locations). A **VPN** is the low-cost backup.
> - **Private VIF** = VPCs (VGW, or a **Direct Connect gateway** for many Regions/accounts). **Public VIF** = AWS public services in **all Regions**, **no internet**. **Transit VIF** = **transit gateways** through a Direct Connect gateway.
> - **Direct Connect gateway** is **global**, but it does **not** route VPC to VPC.
> - **VPN without public IPs over Direct Connect** = **Private IP VPN** (transit VIF, Direct Connect gateway, **transit gateway** only).
> - **Cost:** port hours plus data transfer **out**; inbound is free.
> - **Hosted connection** = sub-1 Gbps or no presence at a Direct Connect location; ordered through a partner, one VIF.

## References

- Adrian Cantrill, AWS Certified Solutions Architect – Associate (SAA-C03): "Direct Connect (DX) Concepts"
- Adrian Cantrill, AWS Certified Solutions Architect – Associate (SAA-C03): "Direct Connect (DX) Resilience and HA"
- Adrian Cantrill, AWS Certified Solutions Architect – Associate (SAA-C03): "Direct Connect (DX) VPNs"
- [AWS: What is Direct Connect?](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html) (checked 2026-11-29)
- [AWS: dedicated connections](https://docs.aws.amazon.com/directconnect/latest/UserGuide/dedicated_connection.html)
- [AWS: hosted connections](https://docs.aws.amazon.com/directconnect/latest/UserGuide/hosted_connection.html)
- [AWS: requesting cross connects](https://docs.aws.amazon.com/directconnect/latest/UserGuide/Colocation.html)
- [AWS: virtual interfaces](https://docs.aws.amazon.com/directconnect/latest/UserGuide/WorkingWithVirtualInterfaces.html)
- [AWS: Direct Connect gateways](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-gateways-intro.html)
- [AWS: link aggregation groups](https://docs.aws.amazon.com/directconnect/latest/UserGuide/lags.html)
- [AWS: Resiliency Toolkit](https://docs.aws.amazon.com/directconnect/latest/UserGuide/resiliency_toolkit.html)
- [AWS: MACsec](https://docs.aws.amazon.com/directconnect/latest/UserGuide/MACsec.html)
- [AWS: Direct Connect quotas](https://docs.aws.amazon.com/directconnect/latest/UserGuide/limits.html)
- [AWS: Direct Connect SLA](https://aws.amazon.com/directconnect/sla/) (last updated 2026-07-24; checked 2026-11-29)
- [AWS: Direct Connect pricing](https://aws.amazon.com/directconnect/pricing/) (checked 2026-11-29)
- [AWS: Private IP VPN with Direct Connect](https://docs.aws.amazon.com/vpn/latest/s2svpn/private-ip-dx.html)
- [AWS whitepaper: Direct Connect + Site-to-Site VPN](https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect-site-to-site-vpn.html)
- [AWS: Site-to-Site VPN route priority](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-route-priority.html)
