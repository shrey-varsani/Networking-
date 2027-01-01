# IP Addressing & Subnetting — Cloud Engineering Guide

A practical, hands-on reference for IP addressing, CIDR, subnet calculations, and AWS VPC subnet design. Built as a long-term knowledge base for Cloud Engineering, AWS, and DevOps learning.

---

## Introduction

Every packet moving across a home Wi-Fi network, corporate LAN, or AWS VPC relies on **IP addressing** to know *where* it came from and *where* it is going, and **subnetting** to divide large address blocks into organized, secure, appropriately sized networks.

Mastering these fundamentals lets you calculate subnet boundaries from scratch, spot overlapping CIDRs before deployment, and avoid IP exhaustion in production cloud environments.

---

## Why This Matters for Cloud & DevOps Engineers

- **AWS VPC design:** Every VPC and subnet starts with a CIDR block decision that is painful to change later.
- **No overlapping CIDRs:** Subnets in the same VPC—and connected VPCs/on-premises networks—cannot overlap.
- **Capacity planning:** Launching EC2 instances, containers, or load balancers fails if a subnet runs out of AWS-available IPv4 addresses.
- **Security boundaries:** Separating web, application, and database tiers into public and private subnets makes routing and firewall rules clean and auditable.
- **Faster troubleshooting:** Recognizing whether two IPs share a subnet immediately explains many connectivity and routing failures.

---

## Document Index

| # | Document | Focus | Status |
|---|---|---|---|
| 01 | [01-ip-addressing.md](./01-ip-addressing.md) | Logical addressing, IPv4 vs IPv6, public vs private IPs, RFC 1918 ranges | Completed |
| 02 | [02-ipv4.md](./02-ipv4.md) | 32-bit structure, octets, binary conversion, network/host portions, classful context | Completed |
| 03 | [03-ipv6.md](./03-ipv6.md) | 128-bit hex addresses, shortening rules, address types, dual-stack & AWS VPCs | Completed |
| 04 | [04-subnet-masks.md](./04-subnet-masks.md) | Subnet masks, binary form, bitwise AND, network address lookup | Completed |
| 05 | [05-cidr-notation.md](./05-cidr-notation.md) | CIDR prefixes (`/8`–`/30`), address count formula, total vs usable IPs | Completed |
| 06 | [06-subnetting-fundamentals.md](./06-subnetting-fundamentals.md) | Network, broadcast, and host roles; dividing large networks cleanly | Completed |
| 07 | [07-subnet-calculations.md](./07-subnet-calculations.md) | Step-by-step block size, binary AND, and worked examples (`/24`, `/26`, `/27`) | Completed |
| 08 | [08-aws-vpc-subnetting.md](./08-aws-vpc-subnetting.md) | VPC CIDRs, public/private & Multi-AZ subnets, AWS 5 reserved IPs, IP exhaustion | Completed |
| 09 | [09-subnet-design-scenarios.md](./09-subnet-design-scenarios.md) | Five real-world design exercises with complete non-overlapping solutions | Completed |
| 10 | [10-practice-problems.md](./10-practice-problems.md) | 24 graded practice problems (beginner → AWS scenarios) with collapsible answers | Completed |

> Related guide: [OSI Model & Core Layers](../osi/README.md) · [Repository Home](../../README.md)

---

## Learning Roadmap

```mermaid
flowchart LR
    A["01–03: IP Addressing, IPv4 & IPv6"] --> B["04–05: Subnet Masks & CIDR"]
    B --> C["06–07: Subnetting & Calculations"]
    C --> D["08–09: AWS VPC & Design Scenarios"]
    D --> E["10: Practice Problems"]
```

Follow the files in order on your first pass, then use [05-cidr-notation.md](./05-cidr-notation.md), [07-subnet-calculations.md](./07-subnet-calculations.md), and this table as a quick desk reference.

---

## Quick-Reference CIDR Table

| CIDR | Subnet Mask | Host Bits | Total IPv4 | Traditional Usable (`-2`) | AWS VPC Usable (`-5`) |
|---|---|---:|---:|---:|---:|
| `/16` | `255.255.0.0` | 16 | `65,536` | `65,534` | `65,531` |
| `/20` | `255.255.240.0` | 12 | `4,096` | `4,094` | `4,091` |
| `/24` | `255.255.255.0` | 8 | `256` | `254` | `251` |
| `/25` | `255.255.255.128` | 7 | `128` | `126` | `123` |
| `/26` | `255.255.255.192` | 6 | `64` | `62` | `59` |
| `/27` | `255.255.255.224` | 5 | `32` | `30` | `27` |
| `/28` | `255.255.255.240` | 4 | `16` | `14` | `11` |
| `/30` | `255.255.255.252` | 2 | `4` | `2` | *Not allowed in AWS* |

> AWS VPCs support subnet prefix lengths from `/16` to `/28` and reserve **5** IPv4 addresses per subnet (distinct from the traditional **2** reserved addresses for network and broadcast). See [08-aws-vpc-subnetting.md](./08-aws-vpc-subnetting.md).

---

## Progress Checklist

### Completed in This Guide

- [x] IP addressing fundamentals, logical addressing, public vs private ranges
- [x] IPv4 structure, binary conversion, network vs host portions, classful history
- [x] IPv6 structure, compression, address types, dual-stack & AWS basics
- [x] Subnet masks, binary AND, and calculating network addresses
- [x] CIDR notation, prefix lengths, and address count formulas
- [x] Subnetting fundamentals (network, broadcast, usable hosts, segmentation)
- [x] Step-by-step subnet calculations with worked examples
- [x] AWS VPC subnetting, 5 reserved IPs, Multi-AZ layout, and IP exhaustion
- [x] End-to-end subnet design scenarios and overlap resolution
- [x] 24 practice problems with solutions

### Topics to Study Later

- [ ] Route tables, Internet Gateways, NAT Gateways, and VPC routing mechanics in depth
- [ ] VPC Peering, Transit Gateway, and multi-VPC CIDR planning across AWS accounts
- [ ] Kubernetes / EKS pod and service CIDR planning
- [ ] Dynamic IP assignment with DHCP in depth
- [ ] Hands-on Terraform / AWS CLI scripts to build and inspect subnets
