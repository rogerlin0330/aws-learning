---
title: AWS Client VPN
type: service
tags: [client-vpn, vpn, openvpn, tls, remote-access, split-tunnel, authorization-rules, transit-gateway, vpc-peering, nat-gateway, cloudwatch, hybrid-networking, high-availability]
certs: [aws-saa]
updated: 2026-11-28
---

# AWS Client VPN

AWS Client VPN gives **individual devices**, such as laptops and desktops, private access to a [VPC](vpc.md) and anything routable from it. [Site-to-Site VPN](site-to-site-vpn.md) connects whole networks, like an office, to AWS. Client VPN connects people, one device at a time, usually from wherever they happen to be.

It is a **managed implementation of OpenVPN**. You could run your own OpenVPN server on [EC2](ec2.md), in the same way you could install your own database on EC2. Client VPN is to OpenVPN what [RDS](rds.md) is to a database engine: AWS runs it, scales it, and keeps it available. Each client session is an encrypted **TLS** connection ([AWS: What is Client VPN?](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is.html)). This is different from the [IPsec](../concepts/ipsec-vpn.md) tunnels that Site-to-Site VPN uses.

Because it is OpenVPN-based, any device that can run OpenVPN client software is supported. AWS provides its own desktop client (AWS VPN Client), but a standard OpenVPN client also works with the endpoint's configuration file. Some features, such as SAML sign-in and Client Route Enforcement, need the AWS-provided client ([AWS: What is Client VPN?](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is.html)).

For how this fits with the rest of AWS networking, see [Hybrid Connectivity](../concepts/networking.md#hybrid-connectivity-vpn-and-bgp).

## Components

| Component               | What it is                                                                                                                                                                  |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Client VPN endpoint** | The resource clients connect to. It holds the settings: client CIDR, authentication, server certificate, route table, authorization rules, split tunnel, logging, and port. |
| **Target network**      | What the endpoint is associated with: one or more **subnets in one VPC**, or a **transit gateway**. Clients cannot connect until there is at least one association.         |
| **Client VPN ENI**      | A network interface AWS places in each associated subnet. Client traffic enters the VPC through it.                                                                         |
| **Client CIDR**         | The range from which connected clients get their VPN IP addresses                                                                                                           |
| **Route table**         | The endpoint's own routes: which destinations are reachable, and through which associated subnet                                                                            |
| **Authorization rules** | Which destination networks each client, or group of users, may reach                                                                                                        |
| **Client**              | A device running the AWS VPN Client or another OpenVPN-based client                                                                                                         |

Sources: [AWS: How Client VPN works](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/how-it-works.html), [AWS: target networks](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-target.html).

## Architecture

![Client VPN architecture. Client 1 and Client 2 use a client VPN CIDR of 10.18.0.0/16 and connect over encrypted links to the Client VPN endpoint. The endpoint authenticates them against an identity provider, sends connection logs to CloudWatch Logs and metrics to CloudWatch, and pushes its Client VPN route table to each client. The endpoint reaches VPC-A (10.16.0.0/16) through a Client VPN ENI in a private subnet. From that ENI, traffic can go to a NAT gateway in a public subnet and then through an internet gateway to the public internet, or across a VPC peering connection to EC2 instances in VPC-B (10.17.0.0/16)](../assets/client-vpn-architecture.png)

The lecture's example has clients in `10.18.0.0/16`, VPC-A at `10.16.0.0/16` with a private and a public subnet, and VPC-B at `10.17.0.0/16` with a private subnet. The route-table icons on the slide show `172.16.x.x` entries; they are placeholders and do not match the example's addresses.

1. **Create the endpoint.** Choose a client CIDR, a server certificate, an authentication method, and optionally connection logging.
2. **Associate target networks.** Pick subnets in VPC-A. AWS creates a Client VPN ENI in each one. You can pick **only one subnet per Availability Zone**, and AWS recommends at least **two subnets in different AZs** for availability ([AWS: target networks](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-target.html)). Billing starts with the first association.
3. **Routes.** Associating a subnet adds a route for the **whole VPC CIDR** to the endpoint's route table automatically. Add other routes by hand, such as one for VPC-B or `0.0.0.0/0` for the internet.
4. **Authorization rules.** Grant access to each destination network. The lecture does not mention this step, but it is required: **an endpoint starts with no authorization rules**, so a route on its own lets no one through ([AWS: What is Client VPN?](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is.html)). The console's quick-create option adds a rule for the VPC CIDR for you ([AWS: create an endpoint](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-endpoint-create.html)).
5. **Security groups.** The endpoint's ENIs carry security groups (the VPC's default security group unless you choose others). Resources in the VPC must allow traffic from them.

### Clients behave like resources in the VPC

The lecture's key point is that you treat connected clients as if they were **running inside the VPC**. They need the same gateways any VPC resource would:

- **Internet access through the VPC** needs a route to `0.0.0.0/0` in the endpoint route table, an authorization rule for `0.0.0.0/0`, and a working internet path from the associated subnet. The lecture puts the Client VPN ENI in a private subnet, so that path is a [NAT gateway](vpc.md#nat--nat-gateway) and an internet gateway. AWS's own scenario instead uses a **public** associated subnet with a route to an internet gateway and no NAT gateway ([AWS: How Client VPN works](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/how-it-works.html)). Both designs work.
- **Access to VPC-B** needs a [VPC peering](vpc-peering.md) connection, routes and security groups on both sides as usual, and (in split-tunnel mode) a route for `10.17.0.0/16` in the endpoint route table plus an authorization rule for it. AWS's scenario says those last two steps are needed only in split-tunnel mode, and that in full-tunnel mode "access to the peered VPC is allowed by default" ([AWS: How Client VPN works](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/how-it-works.html)). Adding them explicitly, as the lecture does, also works in full-tunnel mode.

In a VPC association, AWS translates the client's source address to the IP of the Client VPN ENI (source NAT) before the traffic reaches the VPC ([AWS: What is Client VPN?](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is.html)). VPC resources see the ENI's address, not `10.18.x.x`. That is why security group rules usually reference the endpoint's security group, and why return traffic needs no route to the client CIDR.

> [!note] Peering does not share gateways
> VPC peering is not transitive. Clients reach VPC-B because the endpoint's ENI is in VPC-A and the peering connection links VPC-A to VPC-B. Clients cannot use VPC-B's NAT gateway or internet gateway through that peering connection. See [Direct Connectivity vs Transit Routing](../concepts/networking.md#direct-connectivity-vs-transit-routing).

### Client CIDR rules

- The size must be between **/22 and /12** ([AWS: best practices](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is-best-practices.html)).
- It must not overlap the associated VPC, the target subnets, or any route on the endpoint.
- It **cannot be changed** after the endpoint is created.
- AWS reserves part of the range for its own availability model. It recommends a range with **twice the number of addresses** you need for concurrent connections.

Each associated subnet must be at least a /27 with at least 20 free IP addresses ([AWS: target networks](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-target.html)).

## VPC Association or Transit Gateway

An endpoint uses **one association type or the other**, never both. AWS's documentation says you cannot mix VPC subnet associations and transit gateway associations on one endpoint ([AWS: Client VPN with Transit Gateway](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-tgw.html)).

|                                | VPC subnet association                                      | Transit gateway association                                                     |
| ------------------------------ | ----------------------------------------------------------- | ------------------------------------------------------------------------------- |
| What clients reach             | The VPC, and what it can route to (peering, NAT, and so on) | Everything routable through the transit gateway                                 |
| Scope                          | All subnets in **one VPC**, at most one per AZ              | One transit gateway in the same Region (shareable across accounts with AWS RAM) |
| Source address seen by targets | The Client VPN ENI's IP (source NAT)                        | The client's own VPN IP (no source NAT)                                         |
| Return routes                  | Not needed                                                  | VPCs must route the client CIDR back to the transit gateway                     |
| Authorization                  | Network-based and security-group-based rules                | Network-based only; security groups are not supported                           |
| Route propagation              | Associated VPC CIDR added automatically                     | Routes added by hand; no automatic propagation                                  |

Source: [AWS: Client VPN with Transit Gateway](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-tgw.html). A [transit gateway](transit-gateway.md) association is the better fit when clients need many VPCs; a VPC association with peering grows awkward as the number of VPCs rises.

## Authentication and Authorization

Every endpoint needs a **server certificate in AWS Certificate Manager**, whatever the client authentication method ([AWS: client authentication](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/client-authentication.html)). Clients then authenticate with one of these, or a permitted combination:

| Method                 | How it works                                                                                                                                                                   | Groups in authorization rules                |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------- |
| **Mutual certificate** | Each client presents a certificate signed by a CA you upload to ACM. Revoke clients with a certificate revocation list.                                                        | No: rules can only grant access to all users |
| **Active Directory**   | Users sign in with directory credentials, through [AWS Directory Service](directory-service.md) (AWS Managed Microsoft AD or AD Connector). MFA works if the directory has it. | Yes                                          |
| **SAML 2.0 federated** | Users sign in through a SAML identity provider. MFA works if the identity provider has it. Needs the AWS-provided client.                                                      | Yes                                          |

You can combine mutual certificate authentication with Active Directory or with SAML. Both checks must then pass ([AWS: client authentication](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/client-authentication.html)).

**Authorization rules** come after authentication. Each rule names a destination network and either "all users" or a directory or identity-provider group. With an optional **client connect handler**, a Lambda function runs after authentication and can deny a connection based on your own logic, such as device checks; it has 30 seconds to answer ([AWS: connection authorization](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/connection-authorization.html)).

## Full Tunnel and Split Tunnel

By default, an endpoint runs in **full-tunnel** mode. Each connecting client receives a `0.0.0.0/0` route that sends **all** of its traffic, including ordinary internet browsing, through the VPN ([AWS: split-tunnel](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/split-tunnel-vpn.html)).

![Split tunnel on Client VPN. The diagram is the architecture slide again, with numbered notes. 1: By default all traffic is routed via Client VPN. 2: Split tunnel means the Client VPN routes are added to the client's existing routes. 3: This allows efficient access to local networks or the public internet, avoiding the VPN tunnel. A banner says split tunnel is not the default and must be enabled, or else all data goes through the tunnel. Client 2 now reaches the public internet directly, and Client 1 and Client 2 talk to each other directly on their local network](../assets/client-vpn-split-tunnel.png)

In **split-tunnel** mode, the client receives only the routes in the endpoint's route table, **added** to its existing routes rather than replacing its default route. Traffic for the VPC goes through the tunnel. Everything else, such as internet browsing or a printer on the home network, uses the device's normal connection.

|                             | Full tunnel (default)                                                                                     | Split tunnel                         |
| --------------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| Routes pushed to the client | `0.0.0.0/0` through the VPN                                                                               | Only the endpoint's routes           |
| Internet traffic            | Through the VPC, so it needs a NAT or internet gateway path and an authorization rule                     | Directly from the device             |
| Cost                        | Internet traffic is billed as AWS data transfer out, plus NAT gateway processing if a NAT gateway is used | Internet traffic adds no AWS charges |
| Visibility and control      | All client traffic passes through AWS                                                                     | Internet traffic bypasses AWS        |

You can switch split tunnel on or off for an existing endpoint, but doing so resets every active connection ([AWS: modify an endpoint](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-endpoint-modify.html)). AWS does not recommend adding `0.0.0.0/0` to the route table of a split-tunnel endpoint ([AWS: split-tunnel](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/split-tunnel-vpn.html)).

### Local network access

The lecture says that in full-tunnel mode clients cannot reach anything on their local network, and that two clients on the same LAN talk to each other through the VPN. AWS's documentation is more specific:

- AWS advises keeping client LANs in the standard private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, or `169.254.0.0/16`) "if you require LAN access during VPN connections." For a LAN outside those ranges, the endpoint pushes the OpenVPN directive `redirect-gateway block-local`, which forces all LAN traffic into the VPN ([AWS: best practices](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is-best-practices.html)). The page does not spell out full-tunnel behavior for a LAN inside those ranges.
- With **Client Route Enforcement** turned on, full-tunnel clients cannot reach local network resources. AWS suggests split tunnel when LAN access is needed ([AWS: Client Route Enforcement](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-cre.html)).
- **Client-to-client traffic through the VPN is not automatic.** It needs a route for the client CIDR with the target `local`, plus authorization rules ([AWS: How Client VPN works](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/how-it-works.html)).

So the safe statement is the lecture's conclusion: if users need to reach local devices or the internet without going through AWS, turn on split tunnel.

**Client Route Enforcement** (AWS VPN Client 5.2.0 or later) watches the device's main routing table while connected and corrects routes that would send traffic around the tunnel, such as routes added by the user or by other software ([AWS: Client Route Enforcement](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-cre.html)).

## Monitoring and Logging

The slide says connection logs are stored in CloudWatch Logs and metrics in CloudWatch. Only the metrics are automatic:

- **Connection logging is optional.** You turn it on per endpoint and point it at an existing CloudWatch Logs log group. It records connection attempts, results, failure reasons, and when each connection ended ([AWS: connection logging](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-with-connection-logs.html)).
- **Metrics** go to the `AWS/ClientVPN` namespace every five minutes, per endpoint. They include `ActiveConnectionsCount`, `AuthenticationFailures`, `IngressBytes`, `EgressBytes`, `CrlDaysToExpiry`, and, for SAML, `IdpCertDaysToExpiry` ([AWS: CloudWatch metrics](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/monitoring-cloudwatch.html)).

## Other Features

- **Ports and transport:** TCP or UDP on port 443 (default) or 1194. UDP is the default, and the transport cannot be changed after creation ([AWS: What is Client VPN?](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is.html)).
- **Session timeout:** 8, 10, 12, or 24 hours, default 24 ([AWS: CreateClientVpnEndpoint](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateClientVpnEndpoint.html)).
- **Self-service portal:** users with Active Directory or SAML sign-in can download the client and configuration file themselves. Mutual certificate users cannot ([AWS: best practices](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is-best-practices.html)).
- **Login banner:** text shown when a session starts, up to 1,400 characters ([AWS: create an endpoint](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-endpoint-create.html)).
- **IPv6:** endpoints can be IPv4-only, IPv6-only, or dual-stack, chosen at creation ([AWS: IPv6 considerations](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/ipv6-considerations.html)).

## Pricing

The lecture's two billing elements are correct ([AWS: VPN pricing](https://aws.amazon.com/vpn/pricing/)):

1. **Endpoint association hours.** An hourly fee for each associated subnet (target network), charged while the association exists, whether or not anyone is connected. Billing begins with the first association, not when the endpoint is created.
2. **Connection hours.** An hourly fee for each active client connection.

AWS's US East (Ohio) example, checked 2026-11-28, uses **$0.10 per association-hour** and **$0.05 per connection-hour**. One association with 10 users connected for an hour costs $0.60.

The lecture explains the per-subnet fee by the ENI that each association places in the subnet. That is the lecture's reasoning; AWS's pricing simply bills each association. Two associations for availability double that part of the bill. Also count data transfer out, CloudWatch Logs, a Lambda client connect handler, and public IPv4 charges when the endpoint ENIs get Elastic IP addresses in a VPC with an internet gateway ([AWS: What is Client VPN?](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is.html)).

## Quotas

Default quotas, checked 2026-11-28 ([AWS: Client VPN quotas](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/limits.html)):

- 5 Client VPN endpoints per Region (adjustable)
- Concurrent connections per endpoint grow with the number of associated subnets: 7,000 with one, 36,500 with two, up to 126,000 with five (adjustable)
- 200 authorization rules per endpoint and 100 routes per target association (adjustable)
- 10 concurrent operations, such as subnet associations, per endpoint (not adjustable)

AWS also states a baseline bandwidth of 50 Mbps per user connection ([AWS: best practices](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is-best-practices.html)).

## Client VPN vs Site-to-Site VPN

|                   | Client VPN                                                   | [Site-to-Site VPN](site-to-site-vpn.md)                |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------------------ |
| Connects          | Individual devices                                           | Whole networks                                         |
| Protocol          | OpenVPN over TLS                                             | [IPsec](../concepts/ipsec-vpn.md) (IKE)                |
| Who authenticates | Each user or device (certificate, Active Directory, or SAML) | The two gateways (pre-shared key or certificate)       |
| AWS side          | Endpoint with ENIs in VPC subnets, or a transit gateway      | Virtual private gateway, transit gateway, or Cloud WAN |
| Customer side     | VPN client software                                          | A router or firewall with a public IP                  |
| Routing           | Endpoint route table pushed to clients                       | Static routes or [BGP](../concepts/bgp.md)             |
| Billing           | Association-hours plus connection-hours                      | Connection-hours                                       |

Both give private IP connectivity to VPC resources over an encrypted tunnel across the public internet.

## Exam Recap

> [!tip] Exam Tip
>
> - **Remote employees** or **individual laptops** need private access to a VPC: **Client VPN**. An office or data center: Site-to-Site VPN.
> - Client VPN is **managed OpenVPN**. Any OpenVPN client works, as does the AWS VPN Client.
> - An endpoint associates with subnets in **one VPC** (one subnet per AZ; use two or more for HA), **or** with a **transit gateway**, never both.
> - **Billing:** per associated subnet per hour, plus per connection per hour.
> - **Authentication:** mutual certificates, Active Directory (Directory Service), or SAML federation. **Authorization rules** then decide which networks users can reach.
> - Clients act like resources in the VPC: internet access needs a NAT gateway or internet gateway path, and another VPC needs peering or a transit gateway, plus routes on the endpoint.
> - **Split tunnel is not the default.** By default, all client traffic goes through the VPN. Enable split tunnel so only VPC traffic uses the tunnel and internet or local traffic goes direct.

> [!warning] Gotcha
> A route in the endpoint route table does not grant access. Without a matching **authorization rule**, clients cannot reach that network.

## References

- Adrian Cantrill, AWS Certified Solutions Architect – Associate (SAA-C03): "AWS Client VPN"
- [AWS: What is Client VPN?](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is.html)
- [AWS: How Client VPN works](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/how-it-works.html)
- [AWS: Client VPN best practices](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is-best-practices.html)
- [AWS: target networks](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-target.html)
- [AWS: Client VPN with Transit Gateway](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-tgw.html)
- [AWS: client authentication](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/client-authentication.html)
- [AWS: connection authorization (client connect handler)](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/connection-authorization.html)
- [AWS: split-tunnel on Client VPN endpoints](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/split-tunnel-vpn.html)
- [AWS: Client Route Enforcement](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-cre.html)
- [AWS: create a Client VPN endpoint](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-endpoint-create.html)
- [AWS: modify a Client VPN endpoint](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-endpoint-modify.html)
- [AWS: connection logging](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/cvpn-working-with-connection-logs.html)
- [AWS: CloudWatch metrics for Client VPN](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/monitoring-cloudwatch.html)
- [AWS: IPv6 considerations](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/ipv6-considerations.html)
- [AWS: Client VPN quotas](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/limits.html)
- [AWS: CreateClientVpnEndpoint API reference](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateClientVpnEndpoint.html)
- [AWS: VPN pricing](https://aws.amazon.com/vpn/pricing/)
