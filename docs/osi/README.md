# Networking Learning Roadmap — OSI Model & Core Layers

A structured learning guide covering computer networking fundamentals, the OSI Model, the Transport Layer (Layer 4), and the Network Layer (Layer 3), written with practical examples and Cloud Engineering context.

---

## What Is Computer Networking?

Computer networking is the practice of connecting two or more computing devices—such as laptops, servers, databases, and routers—so they can exchange data and share resources over wired or wireless links.

To make communication reliable between devices built by different vendors and running different operating systems, networks rely on shared rules called **protocols** (for example, IP, TCP, HTTP, and DNS).

---

## Why Networking Matters for Cloud & DevOps Engineers

Even in managed cloud environments like AWS, applications still communicate over networks. Understanding how traffic moves helps you design, secure, and troubleshoot real systems:

- **Application connectivity:** Knowing how IP addresses, subnets, routing, and ports connect a client, load balancer, backend service, and database.
- **Security by design:** Writing minimal firewall and Security Group rules instead of opening all ports to the internet.
- **Cloud architecture:** Planning non-overlapping CIDR blocks for VPCs and isolating workloads across separate subnets.
- **Faster troubleshooting:** Narrowing down whether an outage is caused by DNS resolution, a blocked port, a missing route, or an application crash instead of guessing.
- **Cost and reliability:** Understanding traffic paths helps reduce unnecessary cross-network hops and build resilient deployments.

---

## Lesson Index

| # | Document | Focus | Status |
|---|---|---|---|
| 01 | [01-osi-model.md](./01-osi-model.md) | The 7 OSI layers, protocols, encapsulation/decapsulation, and a full web request walkthrough | Completed |
| 02 | [02-transport-layer.md](./02-transport-layer.md) | Ports, TCP vs UDP, three-way handshake, Security Groups, and Spring Boot on port `8080` | Completed |
| 03 | [03-network-layer.md](./03-network-layer.md) | IPv4/IPv6, private ranges, subnet masks, CIDR math, default gateways, routing tables, and AWS VPCs | Completed |
| 04 | [04-revision-notes.md](./04-revision-notes.md) | Quick reference cheat sheet, common pitfalls, and a self-assessment quiz | Completed |

> Looking for the repository overview? Return to the [root README](../../README.md).

---

## The Seven OSI Layers at a Glance

| Layer | Name | Data Unit (PDU) | Core Responsibility | Common Protocols / Examples |
|---:|---|---|---|---|
| **7** | Application | Data | Interfaces directly with user-facing apps and defines message formats | HTTP, HTTPS, DNS, FTP, SSH, SMTP |
| **6** | Presentation | Data | Translates, compresses, and encrypts/decrypts data | TLS/SSL, JSON, UTF-8, JPEG, gzip |
| **5** | Session | Data | Establishes, manages, and terminates communication sessions | NetBIOS, RPC, SIP |
| **4** | Transport | Segment (TCP) / Datagram (UDP) | End-to-end delivery, port addressing, and optional reliability | TCP, UDP, ports (`80`, `443`, `22`, `8080`) |
| **3** | Network | Packet | Logical addressing and routing packets across networks | IPv4, IPv6, ICMP, routers |
| **2** | Data Link | Frame | Local node-to-node delivery, framing, and error detection | Ethernet, Wi-Fi (802.11), MAC addresses, switches |
| **1** | Physical | Bits | Transmits raw `0`s and `1`s over physical media | Copper cables, fiber optics, radio waves |

---

## Learning Progress

### Completed Topics

- [x] Purpose of computer networking and layered communication
- [x] OSI Model (all 7 layers, PDUs, protocols, encapsulation & decapsulation)
- [x] Transport Layer (Layer 4): ports, common service ports, TCP vs UDP, three-way handshake, firewall/Security Group basics
- [x] Network Layer (Layer 3): IPv4 & IPv6, private IPv4 ranges, subnet masks, CIDR sizing, default gateway, routing tables, AWS VPC/subnet basics
- [x] Revision notes and self-assessment quiz

### Upcoming Topics

- [ ] Data Link Layer (Layer 2) in depth: MAC addresses, switches, ARP, and VLANs
- [ ] DNS in depth: record types (`A`, `AAAA`, `CNAME`, `MX`, `TXT`) and recursive resolution
- [ ] HTTP/HTTPS internals: methods, status codes, headers, and TLS handshake
- [ ] NAT, Internet Gateways, Route Tables, and AWS VPC hands-on labs
- [ ] Network troubleshooting tools: `ping`, `traceroute`, `dig`, `curl`, `ss`/`netstat`, and packet inspection
