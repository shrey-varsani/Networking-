# 08 — AWS VPC Subnetting

## 1. Simple Explanation

An **AWS VPC (Virtual Private Cloud)** is your own logically isolated private network inside AWS. You assign it a private IPv4 CIDR block (between **`/16` and `/28`**), then slice it into **subnets**—each placed inside a single **Availability Zone (AZ)**—to host EC2 instances, databases, and load balancers.

---

## 2. Why It Exists / What Problem It Solves

Without a VPC, cloud resources would share a flat network with no isolation, custom routing, or control over IP ranges. VPC subnetting gives you:
- Complete control over private IP ranges (`10.x.x.x`, `172.16–31.x.x`, `192.168.x.x`).
- Isolation between **public** entry points and **private** backends/databases.
- High availability by spreading subnets across **multiple Availability Zones**.

---

## 3. How It Works

### VPC CIDR & Non-Overlapping Subnet Rules
- **Allowed IPv4 prefix lengths:** **`/16`** (`65,536` IPs) down to **`/28`** (`16` IPs).
- **Subnet bounds:** Every subnet CIDR must fit *completely inside* the VPC CIDR.
- **No overlap:** Two subnets inside the same VPC can **never** share any IP addresses.
- **One AZ per subnet:** A subnet lives in exactly one Availability Zone (e.g., `ap-south-1a` or `us-east-1a`).

### Public vs Private Subnets
The difference is determined by the subnet's **route table**, *not* by its IP address:
- **Public subnet:** Has a route for `0.0.0.0/0` pointing to an **Internet Gateway (IGW)** (used for load balancers, public web servers, NAT Gateways).
- **Private subnet:** Has **no** direct route to an Internet Gateway (used for app servers, internal APIs, and databases).

### AWS-Reserved IPv4 Addresses (5 per Subnet!)

> **Critical distinction:** In an *ordinary* IPv4 subnet, **2** addresses are traditionally reserved (network + broadcast). **In every AWS VPC subnet, AWS reserves 5 IPv4 addresses**—the **first 4** and the **last 1**.

Using subnet `10.0.2.0/27` (`10.0.2.0` – `10.0.2.31`, `32` total IPs) as an example:

| Address | Reserved By AWS For |
|---|---|
| `10.0.2.0` | **Network address** |
| `10.0.2.1` | **VPC router** |
| `10.0.2.2` | **Amazon-provided DNS server** (always VPC base `+ 2`) |
| `10.0.2.3` | **Future use** by AWS |
| `10.0.2.31` | **Network broadcast address** (AWS does not support broadcast in VPCs, but still reserves this address) |

```text
AWS Usable IPv4 Addresses = 2^(32 - prefix_length) - 5
```

| Subnet CIDR | Total IPs | Traditional Usable (`-2`) | **AWS Usable (`-5`)** |
|---|---:|---:|---:|
| `/16` | `65,536` | `65,534` | **`65,531`** |
| `/20` | `4,096` | `4,094` | **`4,091`** |
| `/24` | `256` | `254` | **`251`** |
| `/25` | `128` | `126` | **`123`** |
| `/26` | `64` | `62` | **`59`** |
| `/27` | `32` | `30` | **`27`** |
| `/28` | `16` | `14` | **`11`** |

### AWS Subnet IP Exhaustion & Capacity Planning
In AWS, **not only EC2 instances** consume subnet IPs—so do Load Balancer nodes, RDS databases, NAT Gateways, and container tasks (via ENIs). If a subnet runs out of free IPs, AWS **cannot launch** new resources into it, and **you cannot expand an existing subnet's CIDR in place**. Plan comfortably ahead!

---

## 4. Real-World Scenarios

### Scenario 1 — Basic VPC (Non-Overlapping Subnets)

```text
VPC:            10.0.0.0/16  (10.0.0.0 – 10.0.255.255 | 65,536 total IPs)
Public Subnet:  10.0.1.0/24  (10.0.1.0 – 10.0.1.255   | 251 AWS usable IPs)
Private Subnet: 10.0.2.0/24  (10.0.2.0 – 10.0.2.255   | 251 AWS usable IPs)
```

**Why these are valid:**
- Both `/24` blocks sit strictly inside `10.0.0.0/16`.
- Their 3rd octets differ (`1` vs `2`), so their IP ranges (`10.0.1.0–255` and `10.0.2.0–255`) share zero addresses.
- Over `65,000` IPs remain unused inside `10.0.0.0/16` for future subnets.

### Scenario 2 — Multi-AZ Architecture (4 Non-Overlapping Subnets)

```mermaid
flowchart TB
    subgraph VPC["VPC: 10.0.0.0/16"]
        subgraph AZA["Availability Zone A"]
            PubA["Public Subnet AZ-A: 10.0.1.0/24 (251 AWS usable)"]
            PriA["Private Subnet AZ-A: 10.0.10.0/24 (251 AWS usable)"]
        end
        subgraph AZB["Availability Zone B"]
            PubB["Public Subnet AZ-B: 10.0.2.0/24 (251 AWS usable)"]
            PriB["Private Subnet AZ-B: 10.0.11.0/24 (251 AWS usable)"]
        end
    end
```

| Subnet | AZ | CIDR | IP Range | AWS Usable IPs |
|---|---|---|---|---:|
| Public AZ-A | AZ-A | `10.0.1.0/24` | `10.0.1.0` – `10.0.1.255` | `251` |
| Public AZ-B | AZ-B | `10.0.2.0/24` | `10.0.2.0` – `10.0.2.255` | `251` |
| Private AZ-A | AZ-A | `10.0.10.0/24` | `10.0.10.0` – `10.0.10.255` | `251` |
| Private AZ-B | AZ-B | `10.0.11.0/24` | `10.0.11.0` – `10.0.11.255` | `251` |

Grouping public ranges near `.1–.2` and private ranges near `.10–.11` makes route tables and logs easy to scan while guaranteeing zero overlap.

### Scenario 3 — AWS IP Exhaustion

```text
Subnet:                 10.0.2.0/27
Total addresses:        32
AWS reserved addresses: 5  (.0, .1, .2, .3, .31)
Available addresses:    27 (.4 through .30)
```

**Why 29 EC2 instances cannot all receive private IPv4 addresses here:**
- An *ordinary* textbook calculation subtracts `2` (`32 - 2 = 30`), making it look like 29 instances should fit.
- Inside AWS, **5** addresses are reserved, leaving only **`27` usable private IPv4 addresses**.
- Launching 29 instances leaves **2 instances short** (`29 > 27`), causing AWS to fail the extra launches with an insufficient free IP address error.
- **Fix:** Use at least a **`/26`** (`64 - 5 = 59` AWS usable IPs) for this workload.

---

## 5. AWS / Cloud Engineering Relevance

- When sizing **any** AWS subnet (EC2, RDS, ALB, NAT Gateway, EKS/ECS), always calculate with **`- 5`**, never `- 2`, and leave extra headroom for scaling and rolling deployments.
- Even if a subnet only runs 10 servers today, allocating a **`/24`** inside a `/16` VPC is standard best practice because VPC private IPs are free—and fixing an exhausted subnet later requires recreating or adding subnets.

---

## 6. Common Mistakes & Misconceptions

- **"Using `- 2` instead of `- 5` when sizing AWS subnets."** This exact mistake causes real outages on `/27` and `/28` subnets.
- **"Thinking a `/24` subnet gives you 254 IPs in AWS."** It gives **251** usable IPs (`256 - 5`).
- **"Trying to create a `/30` VPC subnet for 2 hosts."** AWS rejects anything smaller than **`/28`**.
- **"Assuming you can resize an existing subnet's CIDR later."** You cannot—you must create a new, larger subnet instead.
- **"Calling a subnet 'public' just because of its name or IP range."** A subnet is only public if its route table sends `0.0.0.0/0` to an Internet Gateway.

---

## 7. Short Practical Exercise

1. How many **AWS usable IPv4 addresses** are available in a `/28` subnet?
2. Which **5** specific addresses does AWS reserve in `10.0.4.64/26` (`10.0.4.64` – `10.0.4.127`)?
3. Can you launch **60** EC2 instances into a single `/26` subnet in AWS? Explain why or why not.

<details>
<summary>Show Answers</summary>

1. `16 - 5 =` **`11` AWS usable IPv4 addresses**.
2. `10.0.4.64` (network), `10.0.4.65` (VPC router), `10.0.4.66` (DNS), `10.0.4.67` (future use), and `10.0.4.127` (broadcast).
3. **No.** A `/26` has `64` total IPs − `5` AWS reserved = **`59` usable IPs**. One instance (`60 - 59 = 1`) cannot get a private IPv4 address. Use a `/25` (`123` usable) or `/24` (`251` usable) instead.

</details>

---

**Previous:** [07-subnet-calculations.md](./07-subnet-calculations.md) | **Next:** [09-subnet-design-scenarios.md — Subnet Design Scenarios](./09-subnet-design-scenarios.md)
