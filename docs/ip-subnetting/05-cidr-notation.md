# 05 — CIDR Notation & Prefix Lengths

## 1. Simple Explanation

**CIDR** stands for **Classless Inter-Domain Routing**. It is the compact slash notation written after an IP address—like `10.0.1.0/24`—to show how many leading bits belong to the **network portion**.

The number after `/` is the **prefix length**.

---

## 2. Why It Exists / What Problem It Solves

Traditional Class A/B/C addressing forced organizations into rigid jumps (`254`, `65,534`, or `~16.7 million` hosts), burning through IPv4 addresses and bloating internet routing tables.

CIDR solved both problems:
- **Right-sized allocation:** Assign `/26` (64 IPs), `/24` (256 IPs), `/20` (4,096 IPs), or any prefix length that actually fits the need.
- **Shorter notation:** Writing `/26` is faster and less error-prone than `255.255.255.192`.
- **Route summarization:** Contiguous subnets can be grouped into one shorter route prefix (for example, `10.0.0.0/16` covers all `10.0.x.x` subnets).

---

## 3. How It Works

### Meaning of Common Prefix Lengths

Since IPv4 has **32 bits total**:

```text
Host bits            = 32 - prefix_length
Total IPv4 addresses = 2^(32 - prefix_length)
```

| CIDR | Subnet Mask | Network Bits | Host Bits | Total IPv4 Addresses | Traditional Usable (`-2`) |
|---|---|---:|---:|---:|---:|
| `/8` | `255.0.0.0` | 8 | 24 | `16,777,216` | `16,777,214` |
| `/16` | `255.255.0.0` | 16 | 16 | `65,536` | `65,534` |
| `/20` | `255.255.240.0` | 20 | 12 | `4,096` | `4,094` |
| `/24` | `255.255.255.0` | 24 | 8 | `256` | `254` |
| `/25` | `255.255.255.128` | 25 | 7 | `128` | `126` |
| `/26` | `255.255.255.192` | 26 | 6 | `64` | `62` |
| `/27` | `255.255.255.224` | 27 | 5 | `32` | `30` |
| `/28` | `255.255.255.240` | 28 | 4 | `16` | `14` |
| `/30` | `255.255.255.252` | 30 | 2 | `4` | `2` |

*(Quick mental pattern: increasing the prefix by **`+1`** **halves** the subnet size; decreasing by **`-1`** **doubles** it.)*

### Total Addresses vs Usable Addresses

In an **ordinary IPv4 subnet**, two addresses are traditionally reserved:
1. **Network address** (all host bits `0`) — identifies the subnet itself.
2. **Broadcast address** (all host bits `1`) — reaches every host in the subnet at once.

So traditional usable host count = `2^(32 - prefix_length) - 2`.

> **Cloud exception:** AWS VPCs reserve **5** IPv4 addresses per subnet (not 2) and restrict VPC/subnet prefixes to `/16`–`/28`. See [08-aws-vpc-subnetting.md](./08-aws-vpc-subnetting.md).

### Special Prefix: `/32` and `0.0.0.0/0`
- **`10.0.1.5/32`:** `2^(32-32) = 1` address — targets **one exact IPv4 host** (commonly used in firewall/Security Group rules, e.g., SSH allowed from your exact IP).
- **`0.0.0.0/0`:** Zero bits must match — matches **every IPv4 address** (used for default routes and "anywhere" firewall rules).

---

## 4. Real-World Scenarios

### Scenario A — Selecting a VPC CIDR
A company creates a production AWS VPC and chooses `10.10.0.0/16` (`65,536` total IPs). It is small enough to leave most of `10.0.0.0/8` free for future VPCs (`dev` = `10.20.0.0/16`, `staging` = `10.30.0.0/16`), yet large enough to hold dozens of `/24` subnets.

### Scenario B — Allocating Address Space Across Departments
An office IT team owns `172.16.0.0/20` (`4,096` IPs). Rather than putting everyone in one flat network, they assign `/24` blocks (`256` IPs each) per team:
- Engineering: `172.16.0.0/24`
- Finance: `172.16.1.0/24`
- Guest Wi-Fi: `172.16.2.0/24`

### Scenario C — Choosing the Right Subnet Size for a Service
A small bastion or utility tier only needs ~8 servers. Picking `/24` (`256` IPs) is wasteful if space is tight, whereas `/28` (`16` total / `14` traditional usable / `11` AWS usable) fits tightly—or `/27` (`32` total / `27` AWS usable) leaves healthy growth room.

---

## 5. AWS / Cloud Engineering Relevance

- Every AWS resource that accepts an IP range uses CIDR: VPCs, subnets, route table destinations, Security Groups, and Network ACLs.
- Always double-check whether a rule uses `/32` (single IP) vs `/24` (256 IPs) vs `/0` (the entire internet). One wrong prefix length in a Security Group can accidentally expose a service worldwide.

---

## 6. Common Mistakes & Misconceptions

- **"A bigger prefix number means a bigger subnet."** Backward! `/28` (16 IPs) is *much smaller* than `/16` (65,536 IPs) because more bits are locked to the network.
- **"Writing `/24` when you mean one single IP in a Security Group."** A single IP is `/32`, not `/24`.
- **"Forgetting that AWS cannot create `/30` or `/8` VPC subnets."** AWS VPC CIDRs and subnets must be between **`/16` and `/28`**.
- **"Confusing total addresses with usable addresses."** Always verify whether you need raw total, traditional `-2`, or AWS `-5`.

---

## 7. Short Practical Exercise

1. How many **total** IPv4 addresses are in a `/27`, a `/25`, and a `/20`?
2. What prefix length is equivalent to subnet mask `255.255.255.240`?
3. Which CIDR notation represents **only** the single IP `203.0.113.45`?

<details>
<summary>Show Answers</summary>

1. `/27` = $2^5 =$ **`32`** · `/25` = $2^7 =$ **`128`** · `/20` = $2^{12} =$ **`4,096`**
2. `240` = `11110000` (4 ones) → `24 + 4 =` **`/28`**
3. **`203.0.113.45/32`**

</details>

---

**Previous:** [04-subnet-masks.md](./04-subnet-masks.md) | **Next:** [06-subnetting-fundamentals.md — Subnetting Fundamentals](./06-subnetting-fundamentals.md)
