# 04 — Revision Notes & Self-Assessment Quiz

A compact reference sheet covering everything documented in lessons 01–03.

---

## Key Definitions

- **Protocol:** A shared set of rules that defines how devices format, send, receive, and interpret data.
- **OSI Model:** A 7-layer conceptual reference model that separates network communication into manageable responsibilities.
- **Encapsulation / Decapsulation:** Wrapping data with layer headers (and a Layer 2 trailer) while moving down the sender's stack, and stripping them off while moving up the receiver's stack.
- **PDU (Protocol Data Unit):** The name of a unit of data at a given layer (`Data`, `Segment`/`Datagram`, `Packet`, `Frame`, `Bits`).
- **Port Number:** A 16-bit number (`0–65535`) at Layer 4 that identifies a specific application or process on a host.
- **Socket:** An IP address combined with a port number (e.g., `10.0.1.15:8080`).
- **IP Address:** A logical Layer 3 address used to identify devices across networks and route packets.
- **Octet:** One 8-bit group (`0–255`) inside a 32-bit IPv4 address.
- **Subnet Mask:** A 32-bit mask that separates the network portion of an IPv4 address from the host portion.
- **CIDR:** Compact prefix notation (e.g., `/24`) showing how many leading bits belong to the network.
- **Network Address:** First address in a subnet (host bits all `0`); identifies the subnet itself.
- **Broadcast Address:** Last address in a subnet (host bits all `1`); targets all devices on the subnet.
- **Default Gateway:** The local router IP used as the exit hop when sending packets outside your own subnet.
- **Routing Table:** A router's lookup table mapping destination CIDR prefixes to next hops or targets using **Longest Prefix Match**.
- **Security Group:** A cloud firewall (e.g., in AWS) that allows or restricts traffic by protocol, port, and source/destination.

---

## Common Protocols and Ports

| Protocol / Service | Port | Transport | Purpose |
|---|---:|---|---|
| **FTP** | `20` / `21` | TCP | File transfer (`20` data, `21` control) |
| **SSH** | `22` | TCP | Secure remote terminal access |
| **SMTP** | `25` | TCP | Email transfer between servers |
| **DNS** | `53` | UDP / TCP | Domain name to IP address resolution |
| **HTTP** | `80` | TCP | Unencrypted web traffic |
| **HTTPS** | `443` | TCP | Encrypted web traffic (TLS) |
| **MySQL** | `3306` | TCP | MySQL / MariaDB database connections |
| **PostgreSQL** | `5432` | TCP | PostgreSQL database connections |
| **Alt. Web / App** | `8080` | TCP | Common default for custom APIs and apps (e.g., Spring Boot) |

Port ranges: **Well-Known** `0–1023` | **Registered** `1024–49151` | **Dynamic / Ephemeral** `49152–65535`.

---

## OSI Layers Quick Reference

| Layer | Name | PDU | Responsibility | Example |
|---:|---|---|---|---|
| **7** | Application | Data | App-level communication rules | HTTP, HTTPS, DNS, SSH, FTP, SMTP |
| **6** | Presentation | Data | Translation, encoding, compression, encryption | TLS/SSL, JSON, UTF-8, gzip |
| **5** | Session | Data | Establish, manage, close sessions | NetBIOS, RPC, SIP |
| **4** | Transport | Segment / Datagram | Process-to-process delivery, ports, reliability | TCP, UDP |
| **3** | Network | Packet | Logical addressing and routing | IPv4, IPv6, ICMP, routers |
| **2** | Data Link | Frame | Local hop-to-hop delivery, MAC addressing, error detection | Ethernet, Wi-Fi, ARP, switches |
| **1** | Physical | Bits | Raw `0`s and `1`s on physical media | Copper cable, fiber, radio waves |

---

## TCP vs UDP Cheat Sheet

| Aspect | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (`SYN` → `SYN-ACK` → `ACK`) | Connectionless |
| Reliability & Ordering | Guaranteed (sequence numbers, ACKs, retransmission) | Best-effort, no ordering guarantee |
| Header Size | 20 bytes minimum | 8 bytes |
| Priority | Accuracy / completeness | Speed / low latency |
| Examples | HTTP/HTTPS, SSH, FTP, SMTP, MySQL, PostgreSQL | DNS lookups, live streaming, VoIP, gaming |

---

## Private IPv4 Ranges (RFC 1918)

| CIDR Block | Range | Total Addresses |
|---|---|---:|
| `10.0.0.0/8` | `10.0.0.0` – `10.255.255.255` | `16,777,216` |
| `172.16.0.0/12` | `172.16.0.0` – `172.31.255.255` | `1,048,576` |
| `192.168.0.0/16` | `192.168.0.0` – `192.168.255.255` | `65,536` |

---

## CIDR and Subnet Reference Table

Formulas for IPv4:
- **Total addresses** = $2^{32 - \text{prefix}}$
- **Traditional usable hosts** = $2^{32 - \text{prefix}} - 2$ (reserves network + broadcast address)
- **AWS VPC subnet note:** AWS reserves **5** IPs per subnet (first 4 + last 1), so subtract 5 instead of 2 in AWS.

| CIDR | Subnet Mask | Host Bits | Total Addresses | Traditional Usable Hosts |
|---|---|---:|---:|---:|
| `/16` | `255.255.0.0` | 16 | `65,536` | `65,534` |
| `/20` | `255.255.240.0` | 12 | `4,096` | `4,094` |
| `/24` | `255.255.255.0` | 8 | `256` | `254` |
| `/25` | `255.255.255.128` | 7 | `128` | `126` |
| `/26` | `255.255.255.192` | 6 | `64` | `62` |
| `/28` | `255.255.255.240` | 4 | `16` | `14` |
| `/30` | `255.255.255.252` | 2 | `4` | `2` |

**Quick rule:** Dividing `/20` into `/24` borrows `4` bits → $2^4 = 16$ subnets (`4,096 ÷ 256 = 16`).

---

## Easy-to-Confuse Concepts

- **Bigger CIDR number = smaller subnet:** `/28` (16 IPs) is *much smaller* than `/16` (65,536 IPs) because more bits are locked to the network.
- **Total IPs vs usable host IPs:** A `/24` has **256 total** addresses, **254 usable** in an ordinary IPv4 subnet (network + broadcast reserved), and **251 usable** inside an AWS VPC subnet (5 reserved).
- **MAC address vs IP address:** A MAC address (Layer 2) identifies a device on the *local* link and changes at every router hop. An IP address (Layer 3) stays the same end-to-end across networks to identify the source and final destination.
- **IP address vs Port number:** An IP address finds the **host**; a port number finds the **application** running on that host.
- **`172.16.0.0/12` boundaries:** `172.16.x.x` through `172.31.x.x` are private. `172.15.x.x` and `172.32.x.x` are public.
- **Connection timed out vs Connection refused:**
  - *Timed out* usually means a firewall, Security Group, or missing route dropped the packet.
  - *Refused* means the packet reached the server, but no process is listening on that port.
- **Switch vs Router:** Switches forward Layer 2 **frames** within one local network; routers forward Layer 3 **packets** between different networks.
- **Browser vs HTTP:** Chrome is a user application; HTTP is the Layer 7 **protocol** it speaks.
- **Default gateway vs `0.0.0.0/0`:** `0.0.0.0/0` is the catch-all *destination* entry in a routing table; the default gateway is the *next-hop router* that receives packets matching that route.

---

## Self-Assessment Quiz

Answer each question before expanding the answers below.

1. Which OSI layer is responsible for logical addressing and routing packets across networks?
2. During encapsulation, what happens to the IP addresses versus the MAC addresses when a packet passes through a router?
3. What is the valid range of port numbers, and which transport protocol + port does HTTPS typically use?
4. List the three messages of the TCP three-way handshake in order.
5. Why is UDP commonly used for DNS lookups and live video calls instead of TCP?
6. A Spring Boot API is deployed on EC2 (port `8080`) with a PostgreSQL database (port `5432`). Clients get **Connection refused** on port `8080`, and you also want to secure PostgreSQL. What does the error suggest, and who should be allowed inbound access to port `5432`?
7. Which of these IPv4 addresses are **private**?
   `10.25.0.8`, `172.32.1.5`, `172.20.4.10`, `192.168.50.1`, `192.169.1.1`
8. How many **total** addresses and **traditional usable host** addresses are in a `/26` subnet?
9. Why can a `/20` network be split into exactly sixteen `/24` subnets?
10. In a routing table containing `10.0.0.0/16 -> local` and `0.0.0.0/0 -> Internet Gateway`, where is a packet destined for `10.0.5.12` sent, and why?

<details>
<summary>Show Answers</summary>

1. **Layer 3 — Network Layer.**
2. The **IP addresses remain the same** (end-to-end), while the **MAC addresses change** at every hop to match the next local link.
3. Port numbers range from **`0` to `65535`** (16-bit). HTTPS typically uses **TCP port `443`**.
4. **`SYN` → `SYN-ACK` → `ACK`.**
5. UDP skips the handshake and retransmission overhead, giving lower latency. For tiny DNS queries, simply resending a lost query is faster; for live video, stalling to retransmit an old dropped frame hurts real-time playback.
6. **Connection refused** means traffic reached the instance, so the firewall allowed it—most likely **Spring Boot is not running or not listening on port `8080`**. For PostgreSQL (`5432`), allow inbound traffic **only from the application server's Security Group or private subnet**, never `0.0.0.0/0`.
7. Private: **`10.25.0.8`**, **`172.20.4.10`**, **`192.168.50.1`**. (Public: `172.32.1.5` is outside `172.16.0.0/12`, and `192.169.1.1` is outside `192.168.0.0/16`.)
8. A `/26` has $32 - 26 = 6$ host bits → $2^6 =$ **`64` total addresses**, and `64 - 2 =` **`62` traditional usable host addresses** (excluding network and broadcast addresses).
9. Because `24 - 20 = 4` subnet bits give $2^4 = 16$ subnets (and equivalently, `4,096 ÷ 256 = 16`).
10. It is sent **`local`** inside the VPC because routers choose the **most specific match (Longest Prefix Match)**—`/16` is more specific than the catch-all `/0` default route.

</details>

---

**Previous:** [03-network-layer.md — Network Layer (Layer 3)](./03-network-layer.md) | **Back to Roadmap:** [README.md](./README.md)
