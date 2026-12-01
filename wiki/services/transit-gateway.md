---
title: AWS Transit Gateway
type: service
tags: [transit-gateway, tgw, networking, hybrid-networking, transitive-routing, hub-and-spoke, vpc-attachment, vpn-attachment, direct-connect-gateway, transit-vif, tgw-peering, route-tables, appliance-mode, aws-ram, vpc-peering, ecmp, allowed-prefixes, asn]
certs: [aws-saa]
updated: 2026-11-30
---

# AWS Transit Gateway

AWS Transit Gateway (TGW) is a **Regional network hub**. VPCs, VPN connections, Direct Connect, and other transit gateways connect to it, and it routes traffic between them. AWS describes it as "a Regional virtual router" that "scales elastically based on the volume of network traffic" ([AWS: how transit gateways work](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html)).

Its value is **transitive routing**. [VPC peering](vpc-peering.md) connects exactly two VPCs, and A–B plus B–C does not give A–C. A transit gateway routes between **any** of its attachments, so each network connects once, to the hub, instead of to every other network. That turns a full mesh into hub and spoke.

Like an internet gateway or a virtual private gateway, it is a **network gateway object**: you create it, it has no instances to manage, and AWS says transit gateways "are highly available by design," so you do not need a second one in a Region for availability ([AWS: design best practices](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-best-design-practices.html)). Its availability across AZs still depends on how you attach VPCs (see [VPC attachments](#vpc-attachments)).

For where it fits in AWS networking, see [Direct Connectivity vs Transit Routing](../concepts/networking.md#direct-connectivity-vs-transit-routing).

## The Problem: a Full Mesh

![The problem. Four VPCs, AEM-A to AEM-D, are joined by six VPC peering connections in a full mesh. Each VPC also has VPN tunnels to two customer gateways, CGW1 and CGW2, at the corporate office, shown as many red and blue lines. Side notes: full mesh, complex, lots of admin overhead; scales badly, the more sites or VPNs the faster the growth in connections to manage](../assets/transit-gateway-problem.png)

The lecture's example company, Aussie Mart, has four VPCs and a corporate office, and wants every network to reach every other network with high availability.

- **VPC to VPC.** Peering is not transitive, so four VPCs need a full mesh of **six** peering connections. In general, n VPCs need n(n − 1)/2.
- **Office to VPCs.** VPN routing is not transitive either, so each VPC needs its own [Site-to-Site VPN](site-to-site-vpn.md) to the office: a virtual private gateway per VPC and two tunnels each, **eight tunnels** to one customer gateway.
- **High availability.** That single customer gateway is a single point of failure. A second customer gateway, ideally on a separate internet line in a separate building, needs its own four VPN connections: **eight more tunnels**.

That is six peering connections and sixteen tunnels for five networks. Every new VPC or site adds connections to every existing network, so the work grows much faster than the network does.

## The Solution: One Hub

![The solution. VPC-A to VPC-D each connect to a single transit gateway through VPC attachments, configured with a subnet in each AZ where service is required. The transit gateway has VPN attachments to CGW1 and CGW2 at the corporate office, a link to a Direct Connect gateway (TGW can integrate with a Direct Connect gateway using a transit VIF), and a peering attachment, cross-Region and same or cross-account, to another transit gateway. A note says TGW supports multiple route tables allowing complex routing architectures](../assets/transit-gateway-solution.png)

With a transit gateway:

- Each VPC has **one VPC attachment**. All four can reach each other through the hub.
- Each customer gateway has **one VPN connection to the transit gateway**, which becomes the AWS-side VPN endpoint. Two customer gateways give **four tunnels** in total, with the same high availability as before, and every VPC can reach the office.
- A **Direct Connect gateway attachment** adds Direct Connect links, and a **peering attachment** connects another transit gateway in another Region or account.

Adding a VPC now means adding one attachment, not a connection to every existing network.

## Attachments

An **attachment** connects one network to the transit gateway. Current types ([AWS: What is a transit gateway?](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html), checked 2026-11-29):

| Attachment                 | Connects                                                                                                                                                   |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **VPC**                    | A VPC in the same Region, through one subnet per AZ                                                                                                        |
| **VPN**                    | A [Site-to-Site VPN](site-to-site-vpn.md) connection; the transit gateway is the AWS endpoint. A **VPN Concentrator** attachment carries many small sites. |
| **Direct Connect gateway** | [Direct Connect](direct-connect.md) through a **transit VIF** to a Direct Connect gateway                                                                  |
| **Peering**                | Another transit gateway, in the same or another Region and the same or another account, or an AWS Cloud WAN core network                                   |
| **Connect**                | An SD-WAN or third-party appliance, using GRE tunnels and BGP over an existing VPC or Direct Connect attachment                                            |
| **Client VPN**             | An [AWS Client VPN](client-vpn.md) endpoint                                                                                                                |
| **Network function**       | AWS Network Firewall, or a Gateway Load Balancer for [inspection appliances](elb.md)                                                                       |

### VPC attachments

When you attach a VPC, you choose **one subnet in each Availability Zone** the transit gateway should use. The transit gateway places a network interface in each of those subnets, and they become the entry and exit points for transit gateway traffic ([AWS: VPC attachments](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpc-attachments.html)).

> [!warning] Gotcha: an AZ without an attachment subnet is cut off
> "Any resources in Availability Zones where there is no transit gateway attachment cannot reach the transit gateway" ([AWS: VPC attachments](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpc-attachments.html)). Choose a subnet in every AZ that has workloads.

- **Routes in the VPC are your job.** The VPC's subnet route tables need routes to the other networks (for example, other VPC CIDRs or on-premises prefixes) with the transit gateway as the target. Attaching the VPC does not add them.
- **Dedicated attachment subnets.** AWS recommends a separate small subnet, such as a `/28`, for each attachment, with one open network ACL for all those subnets. Apply NACLs to the workload subnets instead ([AWS: design best practices](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-best-design-practices.html)).
- **No overlapping CIDRs.** A transit gateway does not route between VPCs with identical or overlapping CIDRs. The new VPC's routes are not propagated ([AWS: VPC attachments](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpc-attachments.html)).
- **Appliance mode.** For a central inspection VPC with stateful firewalls, appliance mode keeps both directions of a flow in the same AZ, so the same appliance sees the request and the reply.
- **Security group referencing.** When enabled, a security group can reference a group in another VPC attached to the **same** transit gateway, inbound rules only. It does not work across transit gateway peering.

## Route Tables

A transit gateway routes with its own route tables, separate from the VPC route tables.

- A **default route table** is created with the transit gateway. By default, every new attachment is **associated** with it and **propagates** its routes to it, so all attachments can reach each other: full connectivity with no extra work.
- **Association:** each attachment is associated with exactly **one** route table. That table decides where traffic **arriving from** the attachment goes.
- **Propagation:** an attachment can propagate its routes into **one or more** route tables. A VPC propagates its CIDRs; VPN and Direct Connect attachments propagate the routes learned through BGP.
- **Static routes** are added by hand and win over a propagated route for the same destination. **Blackhole routes** drop matching traffic.
- **Peering attachments do not propagate.** Routes towards a peer must be static.

Source: [AWS: how transit gateways work](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html), checked 2026-11-29.

With **several route tables** you can build segmented designs. For example, production and development VPCs each associate with their own route table, a shared-services VPC propagates into both, and production and development never see each other's routes. AWS also recommends keeping the number of route tables as low as the design allows ([AWS: design best practices](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-best-design-practices.html)).

## Peering and Global Networks

Peering attachments connect transit gateways to build a network across Regions and accounts. Cross-Region traffic travels on the AWS global network, giving more predictable latency than the internet, and it is encrypted ([AWS: transit gateway peering](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-peering.html)).

> [!note] Peering also works within a Region
> The lecture's slides describe peering with "different regions ... same or cross account." AWS also supports peering two transit gateways **in the same Region**: "You can peer both intra-Region and inter-Region transit gateways" ([AWS: transit gateway peering](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-peering.html), checked 2026-11-29).

- **Static routes only.** Peering attachments do not support dynamic routing or BGP, so add routes that point to the peering attachment by hand. They also do not support ECMP.
- **One peering attachment** between any two transit gateways.
- Give each peered transit gateway a **unique ASN**.

For a managed global network with dynamic routing between Regions, AWS offers **AWS Cloud WAN**, which can also peer with transit gateways.

## Sharing Across Accounts

A transit gateway can be **shared with other AWS accounts using AWS Resource Access Manager (RAM)**. After the share is accepted, the other accounts attach their own VPCs to it. The **auto accept shared attachments** option decides whether those attachments are accepted automatically or wait for the owner to approve them ([AWS: transit gateways](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-transit-gateways.html); [AWS: create a transit gateway](https://docs.aws.amazon.com/vpc/latest/tgw/create-tgw.html)). This is the usual design in a multi-account [AWS Organizations](organizations.md) setup: a network account owns the transit gateway, and workload accounts attach to it.

## Hybrid Connectivity Through a Transit Gateway

A transit gateway is also the more capable AWS end for hybrid links:

- **Site-to-Site VPN.** Many VPCs share one VPN. A transit gateway supports features a virtual private gateway does not: **ECMP** across tunnels (with BGP), **Large Bandwidth Tunnels**, **Accelerated VPN**, and IPv6 tunnels. See [VGW vs Transit Gateway](site-to-site-vpn.md#virtual-private-gateway-vs-transit-gateway).
- **Direct Connect.** A **transit VIF** connects to a **Direct Connect gateway**, which associates with up to six transit gateways in any Regions. See [Direct Connect gateway](direct-connect.md#direct-connect-gateway).
- **Private IP VPN.** An IPsec VPN over a transit VIF using only private addresses needs a transit gateway. See [Private IP VPN over a transit VIF](direct-connect.md#private-ip-vpn-over-a-transit-vif).
- **Client VPN.** A Client VPN endpoint associated with a transit gateway gives remote users every network the transit gateway can route to. See [VPC Association or Transit Gateway](client-vpn.md#vpc-association-or-transit-gateway).

AWS recommends BGP for VPN attachments and route propagation for Direct Connect gateway and BGP VPN attachments ([AWS: design best practices](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-best-design-practices.html)).

To **encrypt** traffic between on-premises and a transit gateway over Direct Connect, there are two options: a Site-to-Site VPN to the transit gateway's public VPN endpoints over a **public VIF**, or **Private IP VPN** over a **transit VIF**. See [VPNs over Direct Connect](direct-connect.md#encryption-macsec-and-vpns-over-direct-connect).

### What on-premises learns through a Direct Connect gateway

The BGP session on a transit VIF runs between your router and the **Direct Connect gateway**, not the transit gateway. What your router learns depends on the Direct Connect gateway's **allowed prefixes** for each transit gateway association, not on the attached VPCs ([AWS: allowed prefixes](https://docs.aws.amazon.com/directconnect/latest/UserGuide/allowed-to-prefixes.html), checked 2026-11-30):

- **Only the allowed prefixes are advertised.** For a transit gateway association, "only the allowed prefixes entered will be advertised to on-premises," and they appear to come from the Direct Connect gateway's ASN. VPC CIDRs are not advertised automatically.
- **They are advertised exactly as entered.** An allowed prefix of `10.0.0.0/24` is advertised as `10.0.0.0/24`, even if the VPC is `10.0.0.0/16`. So you can advertise one summary, such as `10.0.0.0/8`, for many VPCs.
- **A virtual private gateway association is different.** There the allowed list is only a filter, and the VPC CIDR is what is advertised.
- AWS advertises at most **200 prefixes** per transit gateway association on a transit VIF ([AWS: Direct Connect quotas](https://docs.aws.amazon.com/directconnect/latest/UserGuide/limits.html)).

In the other direction, the on-premises routes learned over the transit VIF reach the transit gateway through the Direct Connect gateway attachment. Propagate that attachment into the transit gateway route tables that need them.

**ASNs.** The Direct Connect gateway and the transit gateway need **different ASNs**: if both use the default 64512, the association fails. Transit gateways in different Regions behind one Direct Connect gateway each need a **unique ASN** ([AWS: create a VIF](https://docs.aws.amazon.com/directconnect/latest/UserGuide/create-vif.html); [AWS: transit gateway associations](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-transit-gateways.html)). Your router's ASN must differ from the Direct Connect gateway's.

## Performance and Limits

From [AWS: transit gateway quotas](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html), checked 2026-11-29:

| Item                                                                     | Value                                                                                                                         |
| ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| Bandwidth per VPC, Direct Connect gateway, or peering attachment, per AZ | Up to 100 Gbps in each direction                                                                                              |
| Packets per second per attachment, per AZ                                | Up to 7,500,000                                                                                                               |
| VPN bandwidth                                                            | Per tunnel, as for any [Site-to-Site VPN](site-to-site-vpn.md#bandwidth-and-performance); ECMP spreads traffic across tunnels |
| MTU between VPCs, Direct Connect, Connect, and peering                   | 8,500 bytes                                                                                                                   |
| MTU over VPN                                                             | 1,500 bytes                                                                                                                   |
| Transit gateways per account per Region                                  | 5                                                                                                                             |
| Attachments per transit gateway                                          | 5,000                                                                                                                         |
| Route tables per transit gateway                                         | 20                                                                                                                            |
| Total routes per transit gateway                                         | 10,000                                                                                                                        |
| Peering attachments per transit gateway                                  | 50                                                                                                                            |

## Transit Gateway vs VPC Peering

|                                           | VPC peering                                                                                   | Transit gateway                                               |
| ----------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Topology                                  | One-to-one; full mesh for many VPCs                                                           | Hub and spoke                                                 |
| Transitive routing                        | No                                                                                            | Yes                                                           |
| On-premises connectivity shared with VPCs | No                                                                                            | Yes (VPN, Direct Connect)                                     |
| Bandwidth                                 | "No single point of failure for communication or a bandwidth bottleneck"                      | Up to 100 Gbps per attachment per AZ                          |
| Cost                                      | No charge to create it; data transfer within one AZ is free, across AZs or Regions is charged | Per attachment-hour plus per GB processed, plus data transfer |
| Security group references                 | Same-Region peers                                                                             | Same transit gateway, when enabled; not across peering        |
| Best for                                  | A few VPCs, or high-volume traffic between two VPCs                                           | Many VPCs, shared hybrid links, central inspection            |

Sources: [AWS: VPC peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html), [AWS: Transit Gateway pricing](https://aws.amazon.com/transit-gateway/pricing/), [AWS: transit gateway quotas](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html). The two can be combined: peer the few VPC pairs that exchange heavy traffic and route the rest through a transit gateway.

## Pricing

Two charges, from AWS's US East (Ohio) example on the [pricing page](https://aws.amazon.com/transit-gateway/pricing/), checked 2026-11-29:

- **Attachment-hours:** $0.05 per attachment per hour, billed whether or not traffic flows. The VPC owner pays for VPC attachments, the transit gateway owner for VPN and Connect attachments, and the Direct Connect gateway owner for Direct Connect attachments.
- **Data processing:** $0.02 per GB sent **into** the transit gateway from a VPC, Direct Connect, VPN, or Network Firewall attachment. Data arriving from a peering attachment is not charged again for processing.

Normal data transfer charges, such as inter-Region transfer across a peering attachment, apply on top.

## Exam Recap

> [!tip] Exam Tip
>
> - **"Many VPCs", "hub and spoke", "transitive routing", "simplify a full mesh", "share a VPN or Direct Connect with many VPCs"** points to **Transit Gateway**.
> - **VPC peering is not transitive; Transit Gateway is.**
> - Transit gateway is **Regional** and highly available. **VPC attachments** need **a subnet in each AZ** you use; AZs without one cannot reach it.
> - Attachments: **VPC**, **VPN**, **Direct Connect gateway** (transit VIF), **peering**, **Connect** (SD-WAN), Client VPN, network function.
> - **Route tables:** a default table gives full connectivity; extra tables, association, and propagation create **isolated segments**. **Blackhole** routes drop traffic.
> - **Peering:** same or different Region, same or different account, **static routes only**.
> - **Share across accounts** with **AWS RAM**.
> - **More VPN bandwidth** with ECMP across tunnels needs a **transit gateway** and BGP. **Private IP VPN** over Direct Connect needs a **transit gateway**.
> - **Overlapping VPC CIDRs** cannot be routed through a transit gateway.
> - **Direct Connect to a transit gateway:** on-premises learns only the Direct Connect gateway's **allowed prefixes**, not the VPC CIDRs. The two gateways need different ASNs.
> - **Cost:** per attachment-hour plus per GB processed. For heavy traffic between two VPCs, **peering** has no processing charge.

## References

- Adrian Cantrill, AWS Certified Solutions Architect – Associate (SAA-C03): "AWS Transit Gateway (TGW)"
- [AWS: What is a transit gateway?](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html) (checked 2026-11-29)
- [AWS: how transit gateways work](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html)
- [AWS: transit gateways](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-transit-gateways.html)
- [AWS: create a transit gateway](https://docs.aws.amazon.com/vpc/latest/tgw/create-tgw.html)
- [AWS: VPC attachments](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-vpc-attachments.html)
- [AWS: transit gateway peering](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-peering.html)
- [AWS: transit gateway design best practices](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-best-design-practices.html)
- [AWS: transit gateway quotas](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html)
- [AWS: Transit Gateway pricing](https://aws.amazon.com/transit-gateway/pricing/) (checked 2026-11-29)
- [AWS: VPC peering](https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html)
- [AWS: Private IP VPN with Direct Connect](https://docs.aws.amazon.com/vpn/latest/s2svpn/private-ip-dx.html)
- [AWS: Direct Connect allowed prefixes](https://docs.aws.amazon.com/directconnect/latest/UserGuide/allowed-to-prefixes.html) (checked 2026-11-30)
- [AWS: Direct Connect transit gateway associations](https://docs.aws.amazon.com/directconnect/latest/UserGuide/direct-connect-transit-gateways.html) (checked 2026-11-30)
- [AWS: create a Direct Connect VIF](https://docs.aws.amazon.com/directconnect/latest/UserGuide/create-vif.html) (ASN rules; checked 2026-11-30)
- [AWS: Direct Connect quotas](https://docs.aws.amazon.com/directconnect/latest/UserGuide/limits.html)
