# AWS Direct Connect and VIFs: From the Physical Wire to the Routing Table

> A lesson plan that builds from basics to advanced topics. One example runs through the whole thing: a single DX connection → multiple VIFs → BGP → VPC.

---

## 0. Diagnosis: Where the Confusion Comes From

Looking back at the order of the questions, a few sticking points stand out. They share one root cause: **concepts from different layers were being understood as if they lived on the same layer.**

| Your question                                                              | The real question behind it                           | Root cause                                                       |
| -------------------------------------------------------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------- |
| "Do Private and Public VIFs both connect to the VGW?"                      | What is the far end of a VIF?                         | Treating the "link" and the "gateway" as the same thing          |
| "Can a Public VIF connect to the VGW of a S2S VPN?"                        | Then why can a Public VIF reach a VGW?                | Not separating "reachable via a path" from "directly attached"   |
| "The VGW itself has no public IP, right?"                                  | Who actually owns the IPs?                            | Unclear which entities have addresses                            |
| "So a VGW on a Private VIF only has a private address?" → "I don't get it" | How do BGP addresses relate to application addresses? | **Control plane and data plane not separated**                   |
| "Is the Private VIF → VGW leg also managed by AWS?"                        | Which segments am I responsible for?                  | Unclear responsibility boundary                                  |
| "Why can BGP run one session per VLAN?"                                    | How does one wire carry multiple sessions?            | **Unclear relationship between Layer 2 (VLAN) and Layer 3 (IP)** |
| "Aren't subinterfaces a concept on the DX router?"                         | Which side is the subinterface on?                    | Not realizing a link has **two ends**                            |
| "How does my on-prem device know which VLAN to use?"                       | Who decides which tag to apply?                       | Unclear ordering of routing decision vs. L2 encapsulation        |
| "So each subinterface has its own BGP table?"                              | What actually provides isolation?                     | **Equating a session with a routing table**                      |
| "How does the DX router know where to route traffic to the VPN endpoint?"  | Where does my job end?                                | Unclear boundary between your routing and AWS's internal routing |

So this lesson is organized **by layer**: **physical → Layer 2 (VLAN) → Layer 3 (subinterface/IP) → control plane (BGP) → routing table (VRF)**. Each layer answers exactly one question. At the end, a packet's full journey ties all the layers together.

---

## 1. The Big Picture: See the Whole Path First

```
On-prem server → Your router ══ DX link ══ AWS DX router ── AWS backbone ── Gateway (VGW/DXGW/TGW) → VPC
                 |<--- You --->|   (DX Location)   |<------------- AWS-managed ------------->|
```

Start with three roles:

- **Your router (Customer Router)**: on your side; you configure everything on it
- **AWS DX router**: sits in a DX Location (a third-party colocation facility); owned by AWS
- **Gateway**: the entry point to the VPC — VGW, DXGW, or TGW

Everything that follows explains **how each segment of this path gets built.**

---

## 2. Layer 1: The Physical Connection

**Question: How does a wire get from your device to an AWS device?**

- You (or a carrier) run a circuit to the **DX Location**
- AWS gives you an **LOA-CFA** (Letter of Authorization – Connecting Facility Assignment) that states which rack and port the AWS device is on
- The facility performs a **cross-connect** based on the LOA-CFA, patching your equipment to the AWS port with fiber

Two connection types:

| Type                 | Source                                               | How many VIFs                                            |
| -------------------- | ---------------------------------------------------- | -------------------------------------------------------- |
| Dedicated Connection | 1G/10G/100G port ordered directly from AWS           | Many (roughly 50 Private/Public combined; fewer Transit) |
| Hosted Connection    | Sub-rate connection provisioned through a DX Partner | **Only 1**                                               |

> 📌 **There are no IPs at this layer.** The physical layer is just fiber and ports.
>
> (Quota numbers change; check the AWS documentation.)

---

## 3. Layer 2: VLANs — Cutting One Wire into Many

**Question: How can one physical wire carry several independent logical connections at once?**

The answer is **802.1Q VLANs**. Each Ethernet frame carries a VLAN tag (1–4094). When a device sees the tag, it knows which logical wire the frame belongs to.

```
One physical fiber
 ├─ VLAN 101 ── logical link A
 ├─ VLAN 102 ── logical link B
 └─ VLAN 103 ── logical link C
```

**A VIF (Virtual Interface) is one of these logical links**, identified on the wire by a VLAN ID.

Key points:
- You (or the Partner) choose the VLAN ID when creating the VIF; it must be unique on that connection
- A VLAN is only a **Layer 2 tag**; it has no derivation relationship with any IP address

---

## 4. Layer 3: Subinterfaces — Giving the Logical Link an IP

**Question: Now that we have logical links, how do we turn them into "ports" that can carry IP?**

### 4.1 What a subinterface is

On a single physical port, you create multiple **logical ports with IPs**, one per VLAN:

```
Te0/0/0                 ← physical port: no IP, acts as a trunk
 ├─ Te0/0/0.101  VLAN 101  169.254.11.2/30
 ├─ Te0/0/0.102  VLAN 102  203.0.113.2/30
 └─ Te0/0/0.103  VLAN 103  169.254.13.2/30
```

Analogy: it is the same idea as `interface vlan 100` (an SVI) on a Layer 3 switch, or "router-on-a-stick" — **one VLAN maps to one Layer 3 interface.**

### 4.2 Key point: both ends of the link have a subinterface

A logical link is like a network cable — **it has two ends**:

```
Your router                                      AWS DX router
Te0/0/0.101  169.254.11.2   ←── VLAN 101 ──→   x.101  169.254.11.1
Te0/0/0.102  203.0.113.2    ←── VLAN 102 ──→   x.102  203.0.113.1
Te0/0/0.103  169.254.13.2   ←── VLAN 103 ──→   x.103  169.254.13.1
```

- **AWS side**: created automatically when you create the VIF in the console; you never see it
- **Your side**: you configure it manually on your own router
- **The VLAN ID must match on both ends**, or Layer 2 won't come up

### 4.3 When the VLAN tag is added

The tag is added when **the subinterface encapsulates the outbound frame**, which happens **after** the routing decision:

```
Outbound: route lookup → egress interface .101 → ARP → build Ethernet header + tag 101 → send out physical port
Inbound:  physical port receives tag 101 → hand to .101 → strip header and tag → route lookup → forward
```

> 📌 The VLAN tag exists only on the wire **between your router and the AWS DX router.**

---

## 5. Control Plane vs. Data Plane: BGP Addresses Are Not Application Addresses

**Question: What is the 169.254.x.x on a VIF actually for?**

This is the easiest point to confuse. Start with one core idea:

|                | Control plane                                                       | Data plane                                      |
| -------------- | ------------------------------------------------------------------- | ----------------------------------------------- |
| What it does   | Two routers **negotiate routes**: "here are the networks behind me" | **Carries application traffic**                 |
| Addresses used | BGP peer IPs (e.g. 169.254.11.1/.2)                                 | Application IPs (e.g. 10.10.5.10 → 172.31.1.20) |
| Protocol       | BGP (TCP 179)                                                       | Ordinary IP packets                             |

### 5.1 BGP peer IPs

When you create a VIF, there are two fields:
- **Amazon router peer IP**: the address of the AWS-side subinterface
- **Your router peer IP**: the address of your-side subinterface

They sit in the same small subnet (e.g. a /30) and are **used only to establish the BGP session.**

### 5.2 Analogy

> The two routers are two gate guards, and 169.254 is the number of their walkie-talkies. They use the walkie-talkies to tell each other "these are the people (networks) living on my side."
> The vehicles actually passing through use their own license plates (application IPs), which have nothing to do with the walkie-talkie numbers.

```
Control plane: 169.254.11.2 ←BGP→ 169.254.11.1
               "I have 10.10.0.0/16"   "I have 172.31.0.0/16"

Data plane:    10.10.5.10 ─────────────→ 172.31.1.20
```

### 5.3 Where peer IPs come from

| VIF type          | Peer IP                                                                   |
| ----------------- | ------------------------------------------------------------------------- |
| Private / Transit | Specify your own, or leave blank and AWS auto-assigns from 169.254.0.0/16 |
| Public            | Must be public IPs — your own, or requested from AWS                      |

Where to find them: the VIF details page in the console; **Actions → Download router configuration** (generates a vendor config with every parameter filled in); or the CLI `describe-virtual-interfaces` fields `amazonAddress` / `customerAddress`.

> 📌 **The DX router has no "router IP" you need to know.** All you need is each VIF's Amazon peer IP.

---

## 6. The Three VIF Types: Where Each Logical Link Leads

**Question: Once a VIF is built, what's on the other end?**

| VIF         | Destination                                                  | Purpose                                               | MTU        |
| ----------- | ------------------------------------------------------------ | ----------------------------------------------------- | ---------- |
| **Private** | **VGW** (one VPC) or **DXGW** (multiple VGWs across Regions) | Reach private IPs in a VPC                            | Up to 9001 |
| **Public**  | **No gateway** — connects straight to AWS public prefixes    | Reach public endpoints such as S3, and AWS public IPs | 1500       |
| **Transit** | **DXGW → TGW** only                                          | Multi-account, multi-VPC architectures                | Up to 8500 |

Key points:
- **Each VIF is exactly one type, and the type can't be changed after creation**
- A single Dedicated Connection can carry VIFs of different types at the same time
- On a Public VIF the AWS-side ASN is Amazon's 7224; on Private/Transit it's the ASN you set on the VGW/DXGW

> ❌ Common misconception: "Private and Public VIFs both connect to the VGW"
> ✅ Only a Private VIF attaches to a VGW (or DXGW); a Public VIF attaches to no gateway.

---

## 7. Who Has an IP: VGW, VPN, and the Public VIF

**Question: Why does a Public VIF seem to "connect to the VGW" too?**

### 7.1 The VGW itself has no IP

A VGW is a **logical router / front door** for the VPC. It has no public IP and no private IP.

### 7.2 S2S VPN IPs belong to the VPN Connection

When you create an S2S VPN Connection and attach it to a VGW (or TGW):
- AWS creates **2 managed VPN Endpoints** behind the scenes (Tunnel 1/2, in different AZs)
- Each Endpoint has one **Outside IP (public IP)**
- The Endpoint → VGW link is **managed internally by AWS**
- Delete the VPN Connection and both IPs are released

```
On-prem CGW ──IPsec──> Endpoint1 (public IP A) ─┐
            ──IPsec──> Endpoint2 (public IP B) ─┴─> VGW ──> VPC
```

Each tunnel also has a pair of **Inside IPs** (169.254.x.x) used to run BGP inside the tunnel. They play the same role as the peer IPs on a VIF — control plane only.

### 7.3 Public VIF + VPN

The Endpoints' Outside IPs are AWS public addresses, and a Public VIF advertises AWS public prefixes to you. So:

```
On-prem CGW → DX link → Public VIF → VPN Endpoint public IP → IPsec decrypt → VGW → VPC
```

- Benefit: traffic rides the dedicated link instead of the internet, and it's encrypted with IPsec (DX itself is not encrypted)
- What it really is: the Public VIF **only provides a path to the Endpoint**; it does not attach to the VGW
- Extra benefit: a Public VIF reaches the AWS global backbone, so your local DX can reach VPN Endpoints in **other Regions** (e.g. from a DX in Sydney to a VGW/TGW in us-east-1)

#### 7.3.1 How does the DX router know where the Endpoint is? — Not your job

The VPN Endpoint's Outside IP is an **AWS public address**. The AWS DX router is part of AWS's network and already knows how to reach these addresses through AWS internal routing — the same way it knows where S3's IPs are.

```
Your router ──(your job: send the packet out the Public VIF subinterface)──> AWS DX router ──(AWS's job)──> VPN Endpoint
```

You only need to make sure of one thing: **packets destined for the Endpoint IP leave through the Public VIF subinterface.** Your router learns that route automatically via BGP on the Public VIF. Once the packet reaches the DX router, AWS handles the rest.

#### 7.3.2 Two layers of BGP — don't mix them up

|                  | Outer BGP                                                                                                                          | Inner BGP                                             |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| Where            | On the Public VIF                                                                                                                  | Inside the IPsec tunnel                               |
| Between          | Your router ↔ AWS DX router                                                                                                        | Your CGW ↔ VPN Endpoint/VGW                           |
| Addresses        | Public VIF peer IPs (public)                                                                                                       | Tunnel Inside IPs (169.254.x.x)                       |
| What's exchanged | **Public prefixes**: AWS advertises prefixes containing the Endpoint IPs; you advertise the prefix containing your CGW's public IP | **Application networks**: VPC CIDR ↔ on-prem networks |
| Purpose          | Lets the two tunnel ends **find each other**                                                                                       | Lets application traffic **know to use the tunnel**   |

The DX router only sees encrypted IPsec packets; **it can't see and doesn't take part in the inner BGP.**

#### 7.3.3 What you do vs. what AWS does

| Task                                                                                                                          | Owner                                                                      |
| ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Advertise AWS public prefixes (including Endpoint IPs) to you                                                                 | AWS (automatic)                                                            |
| Forward from the DX router to the Endpoint                                                                                    | AWS (automatic)                                                            |
| Create the VPN Endpoints and assign Outside IPs                                                                               | AWS (automatic when the VPN Connection is created)                         |
| Create the Customer Gateway (CGW public IP + ASN) and the VPN Connection (attached to VGW/TGW)                                | You                                                                        |
| **Advertise the prefix containing your CGW's public IP** on the Public VIF (usually a public prefix you own, verified by AWS) | **You** — without it, the Endpoint's return traffic goes over the internet |
| Configure the IPsec tunnels and inner BGP                                                                                     | You                                                                        |
| Enable route propagation in the VPC route table                                                                               | You                                                                        |

#### 7.3.4 Making sure traffic uses DX

- **Outbound**: the Endpoint prefixes learned over the Public VIF are more specific than your default route (0.0.0.0/0 → ISP), so longest-prefix match **naturally sends traffic over DX**
- **Return**: advertise your CGW prefix on the Public VIF; if the same prefix is also advertised to the internet, advertise a more specific prefix over DX
- **Propagation scope**: tag advertised prefixes with BGP communities — `7224:9100` = local Region, `7224:9200` = continent, `7224:9300` = global. Reaching a VPN in another Region needs a wider scope
- **Filtering**: AWS advertises a large number of public prefixes over a Public VIF. If you only want the VPN to use DX, use a prefix-list to accept only the prefixes containing the Endpoints
- **Adding an internet VPN as backup**: select the path in the **inner** BGP (AS-path prepend on the backup tunnel, or adjust local-preference on your side)

### 7.4 Advanced: Private IP VPN

You can build a VPN over **Transit VIF → DXGW → TGW** where the Outside IPs are **private addresses** from the TGW CIDR, so no Public VIF is needed. TGW only.

### 7.5 Summary: comparing the two "front doors"

|             | The entry point you connect to                                 | Beyond the entry point      |
| ----------- | -------------------------------------------------------------- | --------------------------- |
| S2S VPN     | VPN Endpoint (public IP, IPsec)                                | AWS-managed → VGW           |
| Private VIF | AWS DX router in the DX Location (dedicated link + VLAN + BGP) | AWS backbone, managed → VGW |

> 📌 Same idea in both cases: **you're responsible up to AWS's entry point; everything past it belongs to AWS.**

---

## 8. A Packet's Complete Journey

Tie all the layers together. Scenario: on-prem server `10.10.5.10` reaches EC2 `172.31.1.20` in a VPC over a Private VIF (VLAN 101).

**What has already happened (control plane)**
The BGP session on `.101` is up, and the router has learned:
```
172.31.0.0/16  via 169.254.11.1  (Te0/0/0.101)
```

**Outbound**

| Step | Where         | What happens                                                                                                 | Layer       |
| ---- | ------------- | ------------------------------------------------------------------------------------------------------------ | ----------- |
| 1    | Server        | Destination isn't local, so it sends to the default gateway. **The server knows nothing about VLANs or AWS** | L3          |
| 2    | Your router   | Route lookup → next hop 169.254.11.1 → egress interface `.101`                                               | L3          |
| 3    | Your router   | ARP on `.101` for the next hop's MAC                                                                         | L2          |
| 4    | Your router   | Build the Ethernet header and insert **tag 101**                                                             | L2          |
| 5    | Fiber         | Frame crosses the cross-connect to the AWS DX router                                                         | L1          |
| 6    | AWS DX router | Tag 101 identifies it as your Private VIF                                                                    | L2          |
| 7    | AWS backbone  | Forward to DXGW/VGW → VPC route table → EC2                                                                  | AWS-managed |

**The core chain:**
```
Destination IP → route lookup → next hop → matching subinterface → VLAN tag
```

The return path is the reverse: AWS tags the frame 101 → your router hands it to `.101` → strips the tag → route lookup → sends to the server.

---

## 9. A Session Is Not a Routing Table: VRF

**Question: Will routes learned from multiple VIFs interfere with each other?**

### 9.1 Correcting an intuition

- ✅ Each subinterface (each peer-IP pair) has **its own BGP session**
- ❌ Each subinterface does **not** automatically get its own routing table

More precisely: **one peer-IP pair = one session.** A VIF running both IPv4 and IPv6 has two sessions.

### 9.2 Without VRF: all routes go into one table

```
.101 learns 172.31.0.0/16       ─┐
.102 learns AWS public prefixes ─┼─→ one global routing table
.103 learns 10.20.0.0/16        ─┘
```

Where a packet came in from doesn't matter; the router looks up the destination IP in this single table. Public and Private routes get mixed together, and traffic may take the wrong path.

### 9.3 With VRF: one table per VRF

**VRF = Virtual Routing and Forwarding**: it creates multiple logical routers inside one physical router, each with its own routing table, isolated from one another by default.

```
.101 → VRF AWS-PRIVATE  → routing table A
.102 → VRF AWS-PUBLIC   → routing table B
.103 → VRF AWS-TRANSIT  → routing table C
```

Note: if you use VRFs, **your on-prem LAN interfaces must also be placed in the matching VRF** (or you configure route leaking). Otherwise server traffic lands in the global table and finds no AWS routes.

Simple environments with only a Private VIF usually skip VRFs; route filtering (prefix-list / route-map) is enough.

> 📌 The AWS DX router isolates every VIF by design (multi-tenant), so you don't need to worry about that side.

---

## 10. Full Configuration Example (Cisco IOS-XE)

VLANs, subinterfaces, peer IPs, BGP, and VRFs all in one place:

```
! Physical port: trunk, no IP
interface TenGigabitEthernet0/0/0
 no ip address
 mtu 9100

! Private VIF
interface TenGigabitEthernet0/0/0.101
 encapsulation dot1Q 101                     ← must match the VLAN in the AWS console
 vrf forwarding AWS-PRIVATE                  ← routing-table isolation
 ip address 169.254.11.2 255.255.255.252     ← Your router peer IP
 mtu 9001

! Public VIF
interface TenGigabitEthernet0/0/0.102
 encapsulation dot1Q 102
 vrf forwarding AWS-PUBLIC
 ip address 203.0.113.2 255.255.255.252

! Transit VIF
interface TenGigabitEthernet0/0/0.103
 encapsulation dot1Q 103
 vrf forwarding AWS-TRANSIT
 ip address 169.254.13.2 255.255.255.252
 mtu 8500

router bgp 65000
 address-family ipv4 vrf AWS-PRIVATE
  neighbor 169.254.11.1 remote-as 64512      ← Amazon peer IP + DXGW/VGW ASN
  neighbor 169.254.11.1 password xxxx        ← MD5
  network 10.10.0.0 mask 255.255.0.0         ← advertise on-prem network
 address-family ipv4 vrf AWS-PUBLIC
  neighbor 203.0.113.1 remote-as 7224        ← Amazon public ASN
  neighbor 203.0.113.1 password xxxx
  network 198.51.100.0 mask 255.255.255.0    ← your own public prefix
 address-family ipv4 vrf AWS-TRANSIT
  neighbor 169.254.13.1 remote-as 64512
  neighbor 169.254.13.1 password xxxx
  network 10.20.0.0 mask 255.255.0.0
```

---

## 11. Responsibility Boundary

| Segment                                   | Owner            | What you need to do                                        |
| ----------------------------------------- | ---------------- | ---------------------------------------------------------- |
| Circuit from your site to the DX Location | You / carrier    | Order the circuit or use a DX Partner                      |
| Cross-connect                             | You / facility   | Submit the LOA-CFA                                         |
| Your router                               | **You**          | Subinterfaces, VLANs, peer IPs, BGP, VRFs, route filtering |
| AWS DX router and its subinterfaces       | AWS              | Nothing (configured automatically when you create the VIF) |
| DX router → backbone → VGW/DXGW/TGW       | AWS              | Nothing                                                    |
| VPC route tables / security groups        | You (inside AWS) | Route propagation, allow rules                             |

---

## 12. Misconceptions at a Glance

| ❌ Misconception                                              | ✅ Correct understanding                                                                                                                   |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Private and Public VIFs both connect to the VGW              | Only Private connects to VGW/DXGW; Public attaches to no gateway                                                                          |
| Public VIF + VPN means the Public VIF is attached to the VGW | The Public VIF only provides a path to the VPN Endpoint's public IP                                                                       |
| The VGW has a public IP                                      | The VGW has no IP; the public IPs belong to the VPN Connection's Endpoints                                                                |
| I need to tell the DX router how to reach the VPN Endpoint   | Endpoint IPs are AWS public addresses; the DX router already knows them, and AWS handles it                                               |
| On a Public VIF, AWS advertising routes is enough            | You must also advertise your CGW's public prefix, or return traffic goes over the internet                                                |
| VPN over a Public VIF has only one layer of BGP              | Outer (Public VIF, public prefixes) + inner (inside the tunnel, application networks); the DX router only participates in the outer layer |
| 169.254 is the VGW's private address                         | It's the BGP peer IP on the VIF, used only for the control plane                                                                          |
| A VIF's IP is derived from the DX router IP + VLAN           | VLAN and IP are two independent parameters                                                                                                |
| Subinterfaces only exist on the DX router                    | Both ends of the link have subinterfaces, and the VLAN IDs must match                                                                     |
| On-prem servers need to know which VLAN to use               | Servers only know their gateway; the router picks the subinterface from the routing table, and the subinterface applies the tag           |
| Each subinterface comes with its own routing table           | A subinterface only carries a BGP session; separate routing tables require VRFs                                                           |
| A VIF has only one BGP session                               | One peer-IP pair = one session; IPv4 + IPv6 means two                                                                                     |

---

## 13. Self-Check Questions

1. Can a Hosted Connection run a Private VIF and a Public VIF at the same time?
2. After deleting and recreating an S2S VPN Connection, what needs to change on the on-prem CGW?
3. Your router's `.101` is configured for VLAN 101, but the VIF in the AWS console is VLAN 110. What happens?
4. Without VRFs, running a Private VIF and a Public VIF together — what could go wrong?
5. On a Private VIF, do 169.254.11.1 and 172.31.1.20 belong to the control plane or the data plane?
6. You want encrypted access to a VPC over the dedicated link, using a TGW. What are the two options?
7. With VPN over a Public VIF, which BGP layer is the VPC CIDR learned through? Can the DX router see that route?
8. After setting up VPN over a Public VIF, a packet capture shows the Endpoint's return traffic coming in over the ISP link. What was most likely missed?

<details>
<summary>Answers</summary>

1. No. A Hosted Connection can have only 1 VIF.
2. Update the two Outside IPs (tunnel peer addresses), and usually the PSKs and Inside IPs too — the IPs belong to the VPN Connection and change when it's recreated.
3. Layer 2 doesn't come up: the tags don't match, so frames aren't recognized, BGP never establishes, and the VIF stays down.
4. AWS public prefixes learned on the Public VIF get mixed into the same table as the Private routes, which can send traffic down the wrong path or leak routes that shouldn't be advertised.
5. 169.254.11.1 is a BGP peer IP — control plane. 172.31.1.20 is an application destination — data plane.
6. ① Public VIF + S2S VPN (to the TGW VPN Endpoint's public IPs); ② Private IP VPN over Transit VIF → DXGW → TGW.
7. It's learned through the inner BGP (inside the IPsec tunnel). The DX router can't see it; it only sees encrypted IPsec packets.
8. The prefix containing the CGW's public IP wasn't advertised on the Public VIF, so AWS could only return traffic over the internet.

</details>

---

## 14. One-Page Summary

```
L1 Physical:   one fiber + a cross-connect (LOA-CFA); no IPs
L2 VLAN:       802.1Q tags split one wire into multiple VIFs
L3 Subif:      one IP-bearing logical port per VLAN, on both ends of the link
Control plane: one BGP session per peer-IP pair, used only to exchange routes
Routing table: shared global table by default; VRFs provide isolation
Destinations:  Private→VGW/DXGW, Transit→DXGW→TGW, Public→AWS public space
VPN+PubVIF:    outer BGP finds the Endpoint (AWS forwards); inner BGP exchanges application networks
Boundary:      you own the path up to AWS's entry point; AWS manages everything past it
```