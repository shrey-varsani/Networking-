# 09 — Subnet Design Scenarios

## 1. Simple Explanation

Designing subnets for a real cloud application combines everything from previous lessons: choosing a non-overlapping CIDR hierarchy, sizing every subnet with **AWS's 5 reserved IPv4 addresses (`-5`)** in mind, and leaving room to grow without wasting structure.

---

## 2. Why It Exists / What Problem It Solves

Real production outages rarely come from memorizing definitions—they come from choosing a `/27` where 30 instances run, overlapping two subnet CIDRs, or running out of IPs during a traffic spike. Walking through complete design scenarios builds production-ready judgment.

---

## 3. How It Works (Design Rules Checklist)

Before finalizing any AWS VPC subnet plan, check five rules:
1. **Use `-5` for AWS capacity** (never `-2`).
2. **Add growth headroom** (typically 2× current peak if address space allows—plus remember load balancers, NAT Gateways, and rolling deploy instances also consume IPs).
3. **Align every CIDR to its block size** (`0, 64, 128, 192` for `/26`; `0, 128` for `/25`, etc.).
4. **Verify zero overlaps** by comparing start and end IPs of every subnet.
5. **Group logically** (e.g., public vs private, AZ-A vs AZ-B, web vs app vs db).

---

## 4. Real-World Design Scenarios & Solutions

### Scenario 1 — Small Application (3 Tiers)

**Requirements:**
- Web tier: `20` instances
- Application tier: `30` instances
- Database tier: `10` instances
- VPC CIDR: `10.0.0.0/24` (or larger; shown here inside `10.0.0.0/24` to practice tight sizing)

**Capacity check & subnet plan:**

| Tier | Needed IPs | Why Smaller CIDR Fails? | Chosen CIDR | IP Range | Total IPs | AWS Usable (`-5`) | Spare IPs |
|---|---:|---|---|---|---:|---:|---:|
| **Web** | `20` | `/28` gives only `11` usable | `10.0.0.0/26` | `10.0.0.0` – `10.0.0.63` | `64` | **`59`** | `39` |
| **App** | `30` | `/27` gives only `27` usable (**too small!**) | `10.0.0.64/26` | `10.0.0.64` – `10.0.0.127` | `64` | **`59`** | `29` |
| **Database** | `10` | `/28` gives `11` usable (only `1` spare — risky!) | `10.0.0.128/27` | `10.0.0.128` – `10.0.0.159` | `32` | **`27`** | `17` |

- **Remaining free space inside `10.0.0.0/24`:** `10.0.0.160` – `10.0.0.255` (`96` IPs free — cleanly fits `10.0.0.160/27` and `10.0.0.192/26`).
- **Zero overlaps:** `.0–.63`, `.64–.127`, `.128–.159`.
- **Key lesson:** Even though the App tier needs 30 instances and a `/27` has `32` *total* IPs, AWS reserves `5` → only `27` usable, forcing a `/26`.

---

### Scenario 2 — Medium Application (VPC `10.0.0.0/16`)

**Requirements:**
- Web subnet: `100` EC2 instances
- Application subnet: `150` EC2 instances
- Database subnet: `40` EC2 instances
- VPC CIDR: `10.0.0.0/16` (`65,536` total IPs)

**Solution (clean, non-overlapping with headroom):**

| Tier | Needed IPs | Minimum Tight CIDR | Chosen CIDR | IP Range | Total IPs | AWS Usable (`-5`) | Spare IPs |
|---|---:|---|---|---|---|---:|---:|
| **Web** | `100` | `/25` (`123` usable) | `10.0.1.0/24` | `10.0.1.0` – `10.0.1.255` | `256` | **`251`** | `151` |
| **Application** | `150` | `/24` (`251` usable — `/25` only gives `123`!) | `10.0.2.0/24` | `10.0.2.0` – `10.0.2.255` | `256` | **`251`** | `101` |
| **Database** | `40` | `/26` (`59` usable — `/27` only gives `27`!) | `10.0.3.0/26` | `10.0.3.0` – `10.0.3.63` | `64` | **`59`** | `19` |

*(If you expect database replicas or multi-node growth inside the same VPC, giving the DB tier `10.0.3.0/24` is equally valid inside a huge `/16` VPC and avoids ever resizing later.)*

- **Zero overlaps:** `10.0.1.0–255`, `10.0.2.0–255`, `10.0.3.0–63`.
- **Total allocated:** `576` IPs out of `65,536` (~`0.88%` used — massive room left for growth).

---

### Scenario 3 — Multi-AZ Architecture (Public & Private Across 2 AZs)

**Goal:** High-availability web + app + database architecture across **AZ-A** and **AZ-B** inside VPC `10.10.0.0/16`, supporting ~100–200 resources per subnet tier over time.

```mermaid
flowchart TB
    subgraph VPC["VPC: 10.10.0.0/16"]
        subgraph AZA["AZ-A"]
            PubA["Public AZ-A: 10.10.0.0/24 (251 usable)"]
            AppA["Private App AZ-A: 10.10.10.0/24 (251 usable)"]
            DbA["Private DB AZ-A: 10.10.20.0/24 (251 usable)"]
        end
        subgraph AZB["AZ-B"]
            PubB["Public AZ-B: 10.10.1.0/24 (251 usable)"]
            AppB["Private App AZ-B: 10.10.11.0/24 (251 usable)"]
            DbB["Private DB AZ-B: 10.10.21.0/24 (251 usable)"]
        end
    end
```

| Subnet Name | AZ | Type | CIDR | IP Range | AWS Usable (`-5`) |
|---|---|---|---|---|---:|
| `public-aza` | AZ-A | Public | `10.10.0.0/24` | `10.10.0.0` – `10.10.0.255` | `251` |
| `public-azb` | AZ-B | Public | `10.10.1.0/24` | `10.10.1.0` – `10.10.1.255` | `251` |
| `private-app-aza` | AZ-A | Private | `10.10.10.0/24` | `10.10.10.0` – `10.10.10.255` | `251` |
| `private-app-azb` | AZ-B | Private | `10.10.11.0/24` | `10.10.11.0` – `10.10.11.255` | `251` |
| `private-db-aza` | AZ-A | Private | `10.10.20.0/24` | `10.10.20.0` – `10.10.20.255` | `251` |
| `private-db-azb` | AZ-B | Private | `10.10.21.0/24` | `10.10.21.0` – `10.10.21.255` | `251` |

- **Why this layout works well:**
  - All 6 subnets are **strictly non-overlapping**.
  - Notice the numbering convention: `0–9` = public, `10–19` = private app, `20–29` = private DB (even = AZ-A, odd = AZ-B). Adding a 3rd AZ (`AZ-C`) later simply uses `.2`, `.12`, and `.22`!
  - Combined capacity across 2 AZs for each tier is **`502` AWS usable IPs**.

---

### Scenario 4 — Diagnosing & Fixing Subnet IP Exhaustion

**Situation:** An Auto Scaling group running EC2 instances in private subnet `10.0.2.0/27` fails to launch new instances during a peak sale event.

**Step-by-step diagnosis:**
1. **Check subnet capacity:** `10.0.2.0/27` has `32` total IPs − `5` AWS reserved = **`27` usable IPs**.
2. **Check AWS metrics / console:** Inspect the subnet's **Available IPv4 addresses** count (it shows `0` or near `0`).
3. **Check *all* IP consumers:** Count not only EC2 instances, but also load balancer ENIs, NAT Gateways, and instances currently terminating/launching during rolling updates.

**How to fix it (remember: AWS cannot resize a subnet CIDR in place!):**
1. **Pick a new, larger non-overlapping CIDR** inside the VPC (e.g., `10.0.20.0/24` → `251` AWS usable IPs).
2. **Create the new subnet** in the **same AZ** and attach the same route table as the old private subnet.
3. **Attach the new subnet** to the Auto Scaling group (and load balancer if applicable).
4. **Gradually rotate workloads** into the new subnet (and retire the old `/27` once empty).

---

### Scenario 5 — Overlapping CIDRs (Why They Fail)

**Problem:** A developer tries to add both of these subnets inside the same VPC:

```text
Subnet A: 10.0.1.0/24     → 10.0.1.0   – 10.0.1.255   (256 IPs)
Subnet B: 10.0.1.128/25   → 10.0.1.128 – 10.0.1.255   (128 IPs)
```

**Why AWS rejects this:**
Every single IP address in Subnet B (`10.0.1.128` through `10.0.1.255`) is **already inside Subnet A**. If a packet arrived for `10.0.1.200`, the VPC router would not have an unambiguous single subnet for it.

```text
Subnet A (/24): [ 10.0.1.0 ........ 10.0.1.127 | 10.0.1.128 ........ 10.0.1.255 ]
Subnet B (/25):                                [ 10.0.1.128 ........ 10.0.1.255 ]  <-- OVERLAP!
```

**Two valid fixes:**
- **Option 1 (keep Subnet A as `/24`):** Move Subnet B to a separate range, e.g. **`10.0.2.0/25`** (`10.0.2.0` – `10.0.2.127`).
- **Option 2 (split the `/24` cleanly before creating):** Use **`10.0.1.0/25`** (`10.0.1.0` – `10.0.1.127`) and **`10.0.1.128/25`** (`10.0.1.128` – `10.0.1.255`). Zero overlap!

---

## 5. AWS / Cloud Engineering Relevance

- Clean CIDR conventions (like reserving ranges per tier and per AZ) save hours during incidents and make Terraform modules easy to reuse across `dev`, `staging`, and `prod` environments.
- Always check **VPC-wide** CIDR plans before creating subnets so future VPC peering or VPN connections stay overlap-free too.

---

## 6. Common Mistakes & Misconceptions

- **"Sizing subnets for *today's* exact instance count with zero buffer."** Rolling deployments temporarily double instances, causing sudden IP exhaustion.
- **"Putting a whole `/24` and a `/25` inside the same third octet without checking overlap."** Always compare `[start IP, end IP]` ranges.
- **"Forgetting to place HA subnets in different Availability Zones."** Two `/24` subnets in the *same* AZ provide zero AZ failure protection.

---

## 7. Short Practical Exercise

You have a VPC `172.16.0.0/16` and need **two private app subnets** across **AZ-A** and **AZ-B**, each able to host **50 EC2 instances** (with AWS `-5` applied).
1. What is the **smallest** valid subnet prefix length for each AZ?
2. Propose two non-overlapping subnet CIDRs and show their start/end IPs and AWS usable counts.

<details>
<summary>Show Answers</summary>

1. **`/26`** (`64 - 5 = 59` AWS usable IPs ≥ 50; `/27` only provides `27`, which is too small).
2. Example valid design:
   - AZ-A: `172.16.10.0/26` (`172.16.10.0` – `172.16.10.63` | **`59` AWS usable**)
   - AZ-B: `172.16.10.64/26` (`172.16.10.64` – `172.16.10.127` | **`59` AWS usable**)
   *(Or for generous future growth inside a `/16` VPC: `172.16.10.0/24` and `172.16.11.0/24`.)*

</details>

---

**Previous:** [08-aws-vpc-subnetting.md](./08-aws-vpc-subnetting.md) | **Next:** [10-practice-problems.md — Practice Problems (24 Questions)](./10-practice-problems.md)
