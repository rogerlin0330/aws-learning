# AWS Mental Model: Gateways vs. Endpoints

## 1. What is AWS Storage Gateway?

**AWS Storage Gateway** is a hybrid cloud storage service that deploys a virtual or hardware appliance on-premises, enabling local applications to seamlessly access and cache AWS cloud storage (such as **Amazon S3**, **S3 Glacier**, and **EBS**) using standard storage protocols (**NFS**, **SMB**, **iSCSI**, and **Virtual Tape Library / VTL**).

---

## 2. Mental Model: Gateways vs. Endpoints

From the perspective of **AWS Public Zone vs. VPC (Private Zone)** and external networks (on-premises / external Autonomous Systems), the distinction between **Endpoints** and **Gateways** can be organized cleanly into two core concepts:

### VPC Endpoints (Private Internal Channels)

* **Core Role:** Provides a **private internal connection** between a **VPC** and the **AWS Public Zone** (or another VPC's private service via AWS PrivateLink), keeping traffic off the public internet.
* **Two Implementations:**
  * **VPC Gateway Endpoint:** Still an Endpoint at its core. It is called a "Gateway" only because of how it is implemented—by adding a target entry to a **Route Table** (similar to a gateway).
  * **VPC Interface Endpoint:** Implemented by placing an **Elastic Network Interface (ENI)** directly inside a subnet.

---

### AWS Gateways (Boundary Entry/Exit Points & Protocol Translators)

Services named "Gateway" in AWS are not limited to connecting to external Autonomous Systems. They fall into **three distinct categories**:

| Category                      | Representative Services                                            | Primary Role                                                                                                                                                                                                                                                                                   |
| :---------------------------- | :----------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **External Network Gateways** | Internet Gateway (IGW), NAT Gateway, Virtual Private Gateway (VGW) | Connects a VPC to the public internet or to on-premises networks / external AS via Site-to-Site VPN or Direct Connect (DX).                                                                                                                                                                    |
| **Multi-Network Hubs**        | Transit Gateway (TGW)                                              | Acts as a regional network router that interconnects **multiple VPCs** as well as on-premises networks.                                                                                                                                                                                        |
| **Protocol Translators**      | **Storage Gateway**, API Gateway                                   | Operates above pure network routing. Storage Gateway runs on-premises (as a VM or hardware appliance) to translate local storage protocols (SMB, NFS, iSCSI, VTL) into AWS API calls (S3, EBS). Its underlying network traffic still travels over the public internet, VPN, or Direct Connect. |

---

## 3. Summary

> **Endpoints** are private internal entrances connecting a **VPC to the AWS Public Zone** without using the public internet.  
> **Gateways** are either **routing hubs across network boundaries** (VPC-to-VPC, VPC-to-Internet, VPC-to-On-Premises) or **protocol translators** bridging different systems.
