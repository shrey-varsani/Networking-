# 03 — Network Layer (Layer 3)

## What Layer 3 Does

The **Network Layer (Layer 3)** enables devices located on **different networks** to find and communicate with each other. It has two core jobs:

1. **Logical addressing:** Assigning **IP addresses** so every device can be identified across networks—not just on the local cable or Wi-Fi.
2. **Routing:** Choosing the path (next hop) that a **packet** should take across one or more **routers** to reach its destination network.

Unlike Layer 2 MAC addresses (which only work inside a single local network), IP addresses have a **network portion** and a **host portion**—similar to a postal code and a street number. That hierarchy is what makes global routing possible.

---

## IPv4 and IPv6

**IP (Internet Protocol)** is the core Layer 3 protocol. There are two versions in use:

| Feature | IPv4 | IPv6 |
|---|---|---|
| **Address length** | **32 bits** (4 bytes) | **128 bits** (16 bytes) |
| **Total addresses** | About **4.3 billion** ($2^{32}$) | About **$3.4 \times 10^{38}$** ($2^{128}$) |
| **Format** | Four decimal numbers separated by dots | Eight groups of 4 hexadecimal digits separated by colons |
| **Example** | `192.168.1.10`, `10.0.2.25` | `2001:0db8:85a3:0000:0000:8a2e:0370:7334` (shortened: `2001:db8:85a3::8a2e:370:7334`) |
| **Why it exists** | Original internet addressing scheme | Created because IPv4 public addresses were running out |

In IPv6 shortening, leading zeros in a group can be dropped, and one consecutive run of all-zero groups can be replaced with `::`.

---

## IPv4 Structure

An **IPv4 address** is **32 bits** long, divided into **four 8-bit groups called octets**, separated by dots (dotted-decimal notation):

- Each octet contains **8 bits**.
- In binary, 8 bits range from `00000000` (`0`) to `11111111` (`255`).
- Therefore, **each octet in a valid IPv4 address ranges from `0` to `255`**.

Example breakdown of `192.168.1.10`:

| Octet | Decimal | Binary (8 bits) |
|---:|---:|---|
| 1st | `192` | `11000000` |
| 2nd | `168` | `10101000` |
| 3rd | `1` | `00000001` |
| 4th | `10` | `00001010` |

> **Invalid example:** `192.168.300.5` is invalid because `300` exceeds the maximum value (`255`) of an 8-bit octet.

---

## Private vs Public IP Addresses

Because there are only ~4.3 billion IPv4 addresses—far fewer than the number of phones, laptops, sensors, and cloud servers in the world—IPv4 divides addresses into two groups:

- **Public IP addresses:** Globally unique and routable across the public internet. Assigned by ISPs, registries, or cloud providers (for example, `93.184.216.34`).
- **Private IP addresses:** Reserved for internal networks (homes, offices, AWS VPCs). They are **not directly routable on the public internet**, so thousands of different organizations can safely reuse the exact same private range inside their own networks.

### The Three Private IPv4 Ranges (RFC 1918)

| CIDR Range | First Address | Last Address | Total Addresses | Typical Use |
|---|---|---|---:|---|
| `10.0.0.0/8` | `10.0.0.0` | `10.255.255.255` | 16,777,216 | Large enterprise networks, cloud VPCs (e.g., AWS) |
| `172.16.0.0/12` | `172.16.0.0` | `172.31.255.255` | 1,048,576 | Medium corporate networks, Docker default networks, AWS default VPCs (`172.31.0.0/16`) |
| `192.168.0.0/16` | `192.168.0.0` | `192.168.255.255` | 65,536 | Home routers and small office networks |

> **Watch out for `172.x.x.x`:** Only `172.16.0.0` through `172.31.255.255` are private. Addresses like `172.15.0.1` or `172.32.0.1` are **public** IPs.

---

## Subnet Masks and CIDR Notation

An IP address alone does not tell a device which part identifies the **network** and which part identifies the **host** inside that network. That boundary is defined by a **subnet mask**.

### Subnet Masks

A subnet mask is a 32-bit value made of consecutive `1`s (network bits) followed by consecutive `0`s (host bits):

- Example: `255.255.255.0` = `11111111.11111111.11111111.00000000`
  - First **24 bits** (`255.255.255`) = **network portion**
  - Last **8 bits** (`0`) = **host portion**

When a device sends a packet, it compares the destination IP against its own IP using the subnet mask:
- **Same network part?** Send it directly on the local network (Layer 2).
- **Different network part?** Forward it to the **default gateway** (router).

### CIDR Notation and Prefix Lengths

**CIDR (Classless Inter-Domain Routing)** is a compact way to write the subnet mask by counting how many leading `1` bits belong to the network—called the **prefix length**—and writing it after a slash (`/`).

- `192.168.1.0/24` means the first **24 bits** are fixed for the network (equivalent to subnet mask `255.255.255.0`).
- `10.0.0.0/16` means the first **16 bits** are fixed for the network (equivalent to subnet mask `255.255.0.0`).

---

## Subnet Size Calculations

Because IPv4 has **32 bits total**, the number of remaining **host bits** is `32 - prefix_length`:

```text
Total IPv4 addresses = 2^(32 - prefix_length)
Usable host addresses (traditional subnet) = 2^(32 - prefix_length) - 2
```

For ordinary IPv4 subnets, **2 addresses are traditionally reserved** and cannot be assigned to hosts:
1. **Network address** (all host bits `0`) — identifies the subnet itself.
2. **Broadcast address** (all host bits `1`) — reaches every device in the subnet at once.

### Key Prefix Sizes

| CIDR | Subnet Mask | Host Bits (`32 - prefix`) | Total Addresses | Usable Hosts (Traditional `- 2`) |
|---|---|---:|---:|---:|
| `/16` | `255.255.0.0` | 16 | `65,536` | `65,534` |
| `/20` | `255.255.240.0` | 12 | `4,096` | `4,094` |
| `/24` | `255.255.255.0` | 8 | `256` | `254` |
| `/25` | `255.255.255.128` | 7 | `128` | `126` |
| `/26` | `255.255.255.192` | 6 | `64` | `62` |
| `/28` | `255.255.255.240` | 4 | `16` | `14` |
| `/30` | `255.255.255.252` | 2 | `4` | `2` |

> **Remember:** A **larger prefix number** (like `/26` or `/30`) means more bits are locked to the network, leaving fewer host bits and therefore a **smaller** subnet.

### Quick Check: Why Every `/+1` Halves the Subnet
- `/24` has `256` total addresses.
- `/25` borrows 1 bit from hosts → half as many addresses: `128`.
- `/26` borrows 2 bits from hosts → quarter as many addresses: `64`.

---

## Dividing a `/20` Network Into Sixteen `/24` Subnets

Suppose you own the `/20` block `10.0.0.0/20` (`4,096` total addresses, spanning `10.0.0.0` to `10.0.15.255`) and want to split it into `/24` subnets (`256` addresses each).

There are two easy ways to see why you get **16 subnets**:

1. **Bit math:** Moving from `/20` to `/24` borrows `24 - 20 = 4` bits for subnetting. With 4 bits, you can form $2^4 = 16$ unique subnet combinations.
2. **Address count math:** `4,096 total addresses ÷ 256 addresses per /24 = 16 subnets`.

Resulting subnets for `10.0.0.0/20`:

```text
Subnet  1: 10.0.0.0/24    (10.0.0.0   – 10.0.0.255)
Subnet  2: 10.0.1.0/24    (10.0.1.0   – 10.0.1.255)
Subnet  3: 10.0.2.0/24    (10.0.2.0   – 10.0.2.255)
...
Subnet 16: 10.0.15.0/24   (10.0.15.0  – 10.0.15.255)
```

Notice that the **total** address count (`16 × 256 = 4,096`) does not change—only how the block is partitioned into smaller, manageable subnets.

---

## Network Address, Broadcast Address, and Usable Hosts

Let's inspect a single `/24` subnet: `192.168.1.0/24` (mask `255.255.255.0`):

| Role | Address | Notes |
|---|---|---|
| **Network address** | `192.168.1.0` | First address (host bits all `0`). Identifies the subnet itself; cannot be assigned to a host. |
| **First usable host** | `192.168.1.1` | Often assigned to the default gateway (router) in home/office networks. |
| **Last usable host** | `192.168.1.254` | Highest ordinary assignable host IP. |
| **Broadcast address** | `192.168.1.255` | Last address (host bits all `1`). Sends to every host on the subnet; cannot be assigned to a host. |

- **Total addresses:** `256`
- **Traditional usable host addresses:** `254` (`192.168.1.1` – `192.168.1.254`)

---

## Why Subnetting Matters

Instead of placing every server, laptop, and database into one huge flat network, **subnetting** splits a large network into smaller purpose-built segments:

- **Security & isolation:** Databases sit in a private subnet separate from public-facing web servers, making it easier to enforce strict traffic rules.
- **Organization:** Each tier, team, or environment gets a predictable IP block (e.g., `10.0.1.0/24` for web servers, `10.0.10.0/24` for databases).
- **Smaller broadcast domains:** Less unnecessary local broadcast chatter across unrelated devices.
- **Efficient IP usage:** You can allocate a `/24` for a growing application tier and a `/28` or `/30` for a tiny link instead of wasting thousands of addresses.

---

## Default Gateway

A **default gateway** is the IP address of the router on your **local subnet** that acts as the exit door whenever you need to reach an IP address outside your own subnet.

**Practical example:**
- Your laptop has IP `192.168.1.25/24` and default gateway `192.168.1.1`.
- If you connect to a local printer at `192.168.1.50`, your laptop sees it matches `192.168.1.0/24` and sends traffic **directly** on the local network (no router needed).
- If you visit `93.184.216.34` on the internet, it does **not** match `192.168.1.0/24`. Your laptop sends the packet to `192.168.1.1` (the default gateway), which forwards it onward toward the destination.

Without a default gateway, a device can only talk to other devices inside its own subnet.

---

## How a Router Uses a Routing Table

Every router stores a **routing table**—a list of known destination networks (CIDR prefixes) and where to send packets for each one (**next hop** or **target**).

When a packet arrives, the router:
1. Reads the **destination IP address** in the Layer 3 header.
2. Checks the routing table for matching prefixes.
3. Picks the **most specific match** (called **Longest Prefix Match**—a `/24` match beats a `/16` match, which beats the catch-all default route `0.0.0.0/0`).
4. Forwards the packet to the matched next hop or interface.

### Example Routing Table

| Destination | Target / Next Hop | Meaning |
|---|---|---|
| `10.0.0.0/16` | `local` | Traffic staying inside the local VPC stays internal |
| `10.20.0.0/16` | `Router-B (10.0.0.2)` | Specific route to another connected office/network |
| `0.0.0.0/0` | `Internet Gateway / ISP Router` | **Default route** — catches all other IPv4 destinations |

```mermaid
flowchart LR
    Host["App Server (10.0.1.15/24)"]
    R1["Router / VPC Route Table"]
    DB["DB Subnet (10.0.10.20/24)"]
    Net["Internet (93.184.216.34)"]

    Host -- "Packet" --> R1
    R1 -- "Matches 10.0.0.0/16 -> local" --> DB
    R1 -- "Matches 0.0.0.0/0 -> Internet Gateway" --> Net
```

Notice that `0.0.0.0/0` means "zero bits must match"—so **every** IPv4 address matches it, making it the fallback route only when no more specific route exists.

---

## Cloud Examples: AWS VPCs and Subnets

An **AWS VPC (Virtual Private Cloud)** is your own isolated private network inside AWS. You assign it a private CIDR block (often from `10.0.0.0/8` or `172.16.0.0/12`), then divide it into **subnets** for different roles and availability zones.

### Sample Two-Tier VPC Design (`10.0.0.0/16` = 65,536 total IPs)

```text
VPC: 10.0.0.0/16
├── Public Subnet  (AZ-a): 10.0.1.0/24   (256 total IPs) — Web / Load Balancer
├── Public Subnet  (AZ-b): 10.0.2.0/24   (256 total IPs) — Web / Load Balancer
├── Private Subnet (AZ-a): 10.0.10.0/24  (256 total IPs) — App / Spring Boot
├── Private Subnet (AZ-b): 10.0.11.0/24  (256 total IPs) — App / Spring Boot
├── Private Subnet (AZ-a): 10.0.20.0/24  (256 total IPs) — Database (PostgreSQL / MySQL)
└── Private Subnet (AZ-b): 10.0.21.0/24  (256 total IPs) — Database (PostgreSQL / MySQL)
```

Why split it this way?
- **Public subnets** have a route for `0.0.0.0/0` pointing to an **Internet Gateway**, allowing public-facing entry points (like a web server or load balancer) to talk to the internet.
- **Private subnets** do *not* expose application or database servers directly to the internet, reducing attack surface.
- **Room to grow:** Most of the `10.0.0.0/16` block remains unused so new subnets can be added later without redesigning IP ranges.

> **Important AWS Detail (Reserved IPs):** While an *ordinary* IPv4 `/24` subnet reserves **2** addresses (network + broadcast → **254** usable hosts), **AWS reserves 5 IP addresses** in every VPC subnet (the first 4 and the last 1). For example, in `10.0.1.0/24`, AWS reserves `.0` (network), `.1` (VPC router), `.2` (DNS), `.3` (future use), and `.255` (broadcast), leaving **251 usable IPs**.

---

**Previous:** [02-transport-layer.md — Transport Layer (Layer 4)](./02-transport-layer.md) | **Next:** [04-revision-notes.md — Revision Notes & Quiz](./04-revision-notes.md)
