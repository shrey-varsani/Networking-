# 06 — Subnetting Fundamentals

## 1. Simple Explanation

**Subnetting** is the practice of dividing a single large IP network into two or more smaller, independent networks called **subnets**.

Think of a large office floor partitioned into separate rooms (web room, app room, database room)—each room gets its own door (router interface), its own capacity, and its own access rules.

---

## 2. Why It Exists / What Problem It Solves

Putting every server, laptop, and database into one huge flat network causes three real problems:
1. **Wasted address space:** Allocating a massive block to a tiny group leaves thousands of IPs stranded.
2. **Poor security boundaries:** Public-facing web servers sit side by side with private databases, making isolation harder.
3. **Excessive broadcast traffic:** Local broadcast messages reach every device on the flat subnet instead of staying contained in a small segment.

Subnetting solves all three by carving large blocks into right-sized, isolated pieces.

---

## 3. How It Works

### Anatomy of an Ordinary IPv4 Subnet

Every ordinary IPv4 subnet (e.g., `192.168.1.0/24`) contains three distinct roles:

| Role | Example (`192.168.1.0/24`) | Binary Host Bits | Assignable to a Host? |
|---|---|---|---|
| **Network address** | `192.168.1.0` | All `0`s (`00000000`) | No — identifies the subnet |
| **Host addresses** | `192.168.1.1` – `192.168.1.254` | Mixed `0`s and `1`s | Yes (`254` traditional usable hosts) |
| **Broadcast address** | `192.168.1.255` | All `1`s (`11111111`) | No — reaches every host in the subnet |

- **Total addresses:** `256`
- **Traditional usable host addresses:** `256 - 2 = 254`

### How Borrowing Bits Divides a Network

To split a network into smaller subnets, you **borrow host bits** from the right and give them to the network prefix on the left:
- Borrowing **1 bit** → $2^1 = 2$ subnets (each half the original size)
- Borrowing **2 bits** → $2^2 = 4$ subnets (each quarter size)
- Borrowing **4 bits** → $2^4 = 16$ subnets

**Example — Splitting `192.168.1.0/24` into four `/26` subnets:**

```mermaid
flowchart TB
    Root["192.168.1.0/24 (256 total IPs)"]
    S1["192.168.1.0/26 (.0 – .63)"]
    S2["192.168.1.64/26 (.64 – .127)"]
    S3["192.168.1.128/26 (.128 – .191)"]
    S4["192.168.1.192/26 (.192 – .255)"]
    Root --> S1
    Root --> S2
    Root --> S3
    Root --> S4
```

Total IPs stay identical (`4 × 64 = 256`), while usable host addresses change slightly because *each* subnet now has its own network and broadcast reservations (`4 × 62 = 248` traditional usable hosts).

---

## 4. Real-World Scenarios

### Scenario A — Separating Web, App, and Database Servers
An e-commerce company puts web servers in `10.0.1.0/24`, API/app servers in `10.0.2.0/24`, and databases in `10.0.3.0/24`. Firewall rules allow web → app on port `8080` and app → database on port `5432`, blocking direct web → database access.

### Scenario B — Dividing a Company Network by Department
A growing office splits `172.16.10.0/24` into four `/26` subnets (`62` traditional usable hosts each):
- Engineering: `172.16.10.0/26`
- Operations: `172.16.10.64/26`
- Finance: `172.16.10.128/26`
- Guests: `172.16.10.192/26`

Guest laptops are isolated from internal finance systems without needing separate buildings.

### Scenario C — Creating Public and Private AWS Subnets
Inside a `10.0.0.0/16` VPC, you carve out `10.0.1.0/24` as a **public subnet** (routed to an Internet Gateway for load balancers) and `10.0.2.0/24` as a **private subnet** (no direct internet inbound route, holding backend servers and databases).

---

## 5. AWS / Cloud Engineering Relevance

- Subnetting is how you build **multi-tier** (web/app/db) and **Multi-AZ** architectures inside a VPC.
- In AWS, subnets are tied to a single **Availability Zone (AZ)**, so spreading workloads across AZ-A and AZ-B always requires separate, non-overlapping subnets.
- Keep unallocated CIDR space in your VPC so you can add new subnets (for containers, staging, or new AZs) without running out of room.

---

## 6. Common Mistakes & Misconceptions

- **"Assigning the network or broadcast address to a server."** In ordinary IPv4 subnets, `.0` and `.255` (for a `/24`) are reserved and cannot be assigned to normal hosts.
- **"Splitting a `/24` into smaller subnets keeps the exact same usable host count."** False—each new subnet requires its own reserved addresses (2 in ordinary IPv4; 5 in AWS VPCs), slightly reducing total usable hosts.
- **"Subnets inside one VPC can overlap as long as they're in different AZs."** False—every subnet CIDR inside a VPC must be strictly unique and non-overlapping.

---

## 7. Short Practical Exercise

You have `10.0.10.0/24` and need to split it into **2 equal subnets**.
1. What is the new CIDR prefix length?
2. Write the network address, broadcast address, and traditional usable host range for **both** subnets.

<details>
<summary>Show Answers</summary>

1. Borrow 1 bit (`2^1 = 2` subnets) → **`/25`** (`128` total IPs each).
2. - Subnet 1: `10.0.10.0/25` — Network: `10.0.10.0`, Broadcast: `10.0.10.127`, Usable: `10.0.10.1` – `10.0.10.126` (`126` hosts)
   - Subnet 2: `10.0.10.128/25` — Network: `10.0.10.128`, Broadcast: `10.0.10.255`, Usable: `10.0.10.129` – `10.0.10.254` (`126` hosts)

</details>

---

**Previous:** [05-cidr-notation.md](./05-cidr-notation.md) | **Next:** [07-subnet-calculations.md — Step-by-Step Subnet Calculations](./07-subnet-calculations.md)
