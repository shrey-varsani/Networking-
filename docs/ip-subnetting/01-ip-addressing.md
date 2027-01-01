# 01 — IP Addressing Fundamentals

## 1. Simple Explanation

An **IP (Internet Protocol) address** is a unique numerical label assigned to a device (or network interface) so it can send and receive data over a network—much like a mailing address identifies where to deliver a letter.

It operates at **Layer 3 (Network Layer)** of the [OSI Model](../osi/01-osi-model.md) and is called a **logical address** because it is assigned by software/configuration and can change when a device moves to another network (unlike a hardware MAC address burned into a network card).

---

## 2. Why It Exists / What Problem It Solves

Devices on the same cable or Wi-Fi can reach each other using local hardware addresses (MAC addresses), but MAC addresses have no hierarchy—you cannot use them to route across millions of networks worldwide.

IP addresses solve two core problems:
- **Identification:** Distinguishing one host or network interface from another.
- **Reachability across networks:** Grouping devices into logical networks so routers can forward traffic across the internet or between cloud subnets.

---

## 3. How It Works

Every packet carries two IP addresses in its Layer 3 header:
- **Source IP:** Who sent the packet (so the receiver knows where to reply).
- **Destination IP:** Who should receive the packet.

### IPv4 vs IPv6 (Quick Overview)

| Feature | IPv4 | IPv6 |
|---|---|---|
| Size | **32 bits** | **128 bits** |
| Format | Dotted-decimal (`192.168.1.10`) | Hexadecimal (`2001:db8::1`) |
| Address space | ~4.3 billion ($2^{32}$) | ~$3.4 \times 10^{38}$ ($2^{128}$) |
| Deep dive | [02-ipv4.md](./02-ipv4.md) | [03-ipv6.md](./03-ipv6.md) |

### Public vs Private IP Addresses

Because ~4.3 billion IPv4 addresses are not enough for every device on Earth, IPv4 splits addresses into:

- **Public IP addresses:** Globally unique and routable on the public internet. Assigned by ISPs, registries, or cloud providers (for example, `93.184.216.34`).
- **Private IP addresses:** Reserved for internal networks (homes, offices, AWS VPCs). They are **not routable directly on the public internet**, so countless organizations can reuse the same private ranges simultaneously without conflict.

### Private IPv4 Ranges (RFC 1918)

| CIDR Range | Address Span | Total Addresses | Common Use |
|---|---|---:|---|
| `10.0.0.0/8` | `10.0.0.0` – `10.255.255.255` | `16,777,216` | Corporate networks, custom AWS VPCs |
| `172.16.0.0/12` | `172.16.0.0` – `172.31.255.255` | `1,048,576` | Mid-sized networks, Docker bridges, default AWS VPCs (`172.31.0.0/16`) |
| `192.168.0.0/16` | `192.168.0.0` – `192.168.255.255` | `65,536` | Home Wi-Fi and small office LANs |

---

## 4. Real-World Scenarios

### Scenario A — Laptop and Phone on Home Wi-Fi
Your home router hands out private IPv4 addresses from `192.168.1.0/24` (for example, laptop `192.168.1.15`, phone `192.168.1.22`). Because both share the same local network, they talk directly inside your home while sharing the router's single **public IP** to reach the internet.

### Scenario B — Company Assigning Private IPs to Internal Servers
A company runs internal HR apps, build servers, and databases on `10.20.x.x` addresses inside its office network. Employees reach them privately without exposing those servers directly to the public internet—saving public IPv4 addresses and shrinking the attack surface.

### Scenario C — Two AWS EC2 Instances Communicating
Inside an AWS VPC (`10.0.0.0/16`), an application EC2 instance (`10.0.1.10`) calls a database EC2 instance (`10.0.2.25`). Communication stays on AWS's internal private network using private IPs—neither instance needs a public IP to talk to the other.

```mermaid
flowchart LR
    App["EC2 App Server (10.0.1.10)"] -- "Private IP traffic inside VPC" --> DB["EC2 Database (10.0.2.25)"]
```

---

## 5. AWS / Cloud Engineering Relevance

- **Private IPs by default:** Every EC2 instance receives a private IPv4 address from its subnet's CIDR block so internal services communicate privately and cheaply.
- **Public IPs only where needed:** Attach public IPs only to entry points (or better, internet-facing load balancers). Keeping databases private protects them from direct internet scanning.
- **Planning for interconnection:** If you ever connect two AWS VPCs or link a VPC to an office network, their private IP ranges must not overlap—choosing distinct blocks from `10.0.0.0/8` up front avoids painful migrations later.

---

## 6. Common Mistakes & Misconceptions

- **"A device's IP address never changes."** False—IPs are logical and often assigned dynamically. Even an EC2 public IP can change when stopped and started (unless a static Elastic IP is attached).
- **"Private IPs work over the public internet."** False—internet routers drop RFC 1918 private destinations.
- **"Every `172.x.x.x` address is private."** False—only `172.16.0.0` through `172.31.255.255` are private. `172.15.0.1` and `172.32.0.1` are public.
- **"One device = one IP."** False—a device with multiple network interfaces (e.g., Wi-Fi + Ethernet, or a server with an internal and public interface) can hold multiple IPs simultaneously.

---

## 7. Short Practical Exercise

Classify each IPv4 address as **Private** (and state which RFC 1918 range it belongs to) or **Public**:

1. `10.14.200.5`
2. `172.15.10.2`
3. `172.24.0.9`
4. `192.168.100.44`
5. `192.169.1.10`
6. `8.8.8.8`

<details>
<summary>Show Answers</summary>

1. **Private** (`10.0.0.0/8`)
2. **Public** (`172.15.x.x` is below `172.16.0.0`)
3. **Private** (`172.16.0.0/12`)
4. **Private** (`192.168.0.0/16`)
5. **Public** (`192.169.x.x` is outside `192.168.0.0/16`)
6. **Public** (Google Public DNS)

</details>

---

**Next:** [02-ipv4.md — IPv4 Structure & Binary](./02-ipv4.md)
