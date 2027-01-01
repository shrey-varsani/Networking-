# 10 — Practice Problems (24 Questions)

Work through these **24 graded problems** before expanding the collapsible answer section at the end.

- **Beginner (Q1–Q8):** IPv4 basics, binary conversion, private vs public, masks, CIDR totals.
- **Intermediate (Q9–Q16):** Network/broadcast/usable host calculations, bitwise AND, subnet splitting, overlap detection.
- **AWS & Design Scenarios (Q17–Q24):** AWS 5 reserved IPs, IP exhaustion, Multi-AZ VPC design, overlap troubleshooting.

---

## Beginner (Q1–Q8)

1. **IPv4 validity:** Which of the following IPv4 addresses are **invalid**, and why?
   `10.0.1.255`, `192.168.256.1`, `172.16.0.0`, `12.34.-5.6`, `192.0.2.10`
2. **Binary conversion:** Convert the decimal IPv4 address `192.168.10.5` into 32-bit binary (4 octets).
3. **Binary to decimal:** Convert `10101100.00010000.00000100.00100001` into dotted-decimal IPv4 notation.
4. **Private vs Public:** Identify which of these addresses are **private (RFC 1918)** and which are **public**:
   `10.200.5.1`, `172.15.255.10`, `172.31.10.4`, `172.32.0.1`, `192.168.0.1`, `192.169.0.1`
5. **Subnet mask ↔ CIDR:** Convert these subnet masks to CIDR prefix lengths:
   a) `255.255.255.0` b) `255.255.255.192` c) `255.255.240.0` d) `255.255.255.252`
6. **CIDR → Subnet mask:** Write the dotted-decimal subnet mask for `/25`, `/27`, and `/28`.
7. **Total IPv4 addresses:** Using $2^{32 - \text{prefix}}$, calculate the **total** number of IPv4 addresses in `/24`, `/26`, `/27`, `/28`, and `/30`.
8. **IPv6 compression:** Shorten `2001:0db8:0000:0000:0042:0000:0000:0100` correctly using IPv6 rules.

---

## Intermediate (Q9–Q16)

9. **Network address (Bitwise AND):** Use binary AND to find the network address of `192.168.5.138` with subnet mask `255.255.255.192`.
10. **Full `/24` breakdown:** For `10.10.5.77/24`, find the network address, broadcast address, traditional usable host range, and traditional usable host count.
11. **Full `/26` breakdown:** For `192.168.12.200/26`, find the block size, network address, broadcast address, and traditional usable host range.
12. **Full `/27` breakdown:** For `172.16.4.55/27`, find the block size, network address, broadcast address, and traditional usable host range.
13. **Same subnet check:** Are `10.0.1.50/26` and `10.0.1.70/26` in the **same** subnet? What if both were `/25` instead?
14. **Mask ambiguity:** Why can you **not** determine whether `10.0.1.10` and `10.0.2.10` share a subnet without knowing the subnet mask/prefix length?
15. **Dividing a network:** If you split `10.0.0.0/20` into equal `/24` subnets, how many subnets do you get, and what are the first two and the last `/24` subnet CIDRs?
16. **Overlap detection:** Do `192.168.1.0/25` and `192.168.1.64/26` overlap? Prove it by listing both IP ranges.

---

## AWS & Design Scenarios (Q17–Q24)

17. **AWS reserved IPs:** In AWS subnet `10.0.3.128/26`, list the **5 specific IPv4 addresses** reserved by AWS and state how many usable IPs remain.
18. **AWS vs traditional math:** Why can a `/27` subnet hold **30** hosts in a traditional textbook network, but only **27** usable private IPv4 addresses inside an AWS VPC?
19. **AWS IP exhaustion:** A DevOps engineer tries to launch **14** EC2 instances into a `10.0.5.0/28` subnet in AWS. What happens, and what is the smallest prefix length that solves it?
20. **Tier sizing (AWS):** You need to place **45** application servers in a single AWS subnet. Between `/25`, `/26`, and `/27`, which is the **smallest** valid subnet, and how many spare AWS usable IPs remain?
21. **Multi-AZ design:** Design **4 non-overlapping subnets** inside VPC `10.20.0.0/16` (1 public and 1 private subnet in AZ-A; 1 public and 1 private subnet in AZ-B), each supporting at least **100** AWS usable IPs.
22. **Invalid AWS subnet CIDR:** Why does AWS reject creating a subnet with CIDR `10.0.1.0/30` **and** reject `10.0.1.50/26`?
23. **Fixing overlapping VPC subnets:** A teammate tried to create `10.0.10.0/24` and `10.0.10.128/25` in the same VPC and received an overlap error. Give **two** valid ways to fix the design.
24. **Production IP exhaustion fix:** An Auto Scaling group in `10.0.8.0/27` hits `InsufficientFreeAddressesInSubnet` during peak traffic. Explain why you cannot simply expand `10.0.8.0/27` to `/24` in place, and outline the exact recovery steps.

---

## Solutions

<details>
<summary>Show All 24 Answers & Explanations</summary>

### Beginner (Q1–Q8)

1. **Invalid:** `192.168.256.1` (`256 > 255`, exceeds 8-bit max) and `12.34.-5.6` (octets cannot be negative). The other three (`10.0.1.255`, `172.16.0.0`, `192.0.2.10`) have valid octets `0–255`.
2. `192`=`11000000`, `168`=`10101000`, `10`=`00001010`, `5`=`00000101` → **`11000000.10101000.00001010.00000101`**
3. `10101100`=`172`, `00010000`=`16`, `00000100`=`4`, `00100001`=`33` → **`172.16.4.33`**
4. **Private:** `10.200.5.1` (`10.0.0.0/8`), `172.31.10.4` (`172.16.0.0/12`), `192.168.0.1` (`192.168.0.0/16`).
   **Public:** `172.15.255.10`, `172.32.0.1`, `192.169.0.1`.
5. a) **`/24`** · b) **`/26`** · c) **`/20`** · d) **`/30`**
6. `/25` = **`255.255.255.128`** · `/27` = **`255.255.255.224`** · `/28` = **`255.255.255.240`**
7. `/24` = **`256`** · `/26` = **`64`** · `/27` = **`32`** · `/28` = **`16`** · `/30` = **`4`**
8. **`2001:db8::42:0:0:100`** (or `2001:db8:0:0:42::100` — both compress one run of two zero groups; only **one** `::` is allowed, and trailing zeros in `100` must be kept).

### Intermediate (Q9–Q16)

9. 4th octet: `138` (`10001010`) AND `192` (`11000000`) = `128` (`10000000`) → **`192.168.5.128`**
10. Network: **`10.10.5.0`** | Broadcast: **`10.10.5.255`** | Usable range: **`10.10.5.1` – `10.10.5.254`** (`254` hosts)
11. Block size: `256 - 192 =` **`64`** (`0, 64, 128, 192`). `200` falls in `192..255`.
    Network: **`192.168.12.192`** | Broadcast: **`192.168.12.255`** | Usable: **`192.168.12.193` – `192.168.12.254`** (`62` hosts)
12. Block size: `256 - 224 =` **`32`** (`0, 32, 64, ...`). `55` falls in `32..63`.
    Network: **`172.16.4.32`** | Broadcast: **`172.16.4.63`** | Usable: **`172.16.4.33` – `172.16.4.62`** (`30` hosts)
13. Under `/26`: **No** (`50` is in `10.0.1.0/26`, `70` is in `10.0.1.64/26`).
    Under `/25`: **Yes** (both `50` and `70` fall inside `10.0.1.0/25`, spanning `.0–.127`).
14. Because the subnet mask defines the network/host boundary. Under `/24` they are in **different** subnets (`10.0.1.0/24` vs `10.0.2.0/24`); under `/16` they are in the **same** subnet (`10.0.0.0/16`).
15. `24 - 20 = 4` borrowed bits → $2^4 =$ **`16` subnets** (`4,096 ÷ 256 = 16`).
    First two: **`10.0.0.0/24`**, **`10.0.1.0/24`**. Last: **`10.0.15.0/24`**.
16. **Yes, they overlap.** `192.168.1.0/25` covers `192.168.1.0` – `192.168.1.127`, which completely contains `192.168.1.64/26` (`192.168.1.64` – `192.168.1.127`).

### AWS & Design Scenarios (Q17–Q24)

17. Range is `10.0.3.128` – `10.0.3.191` (`64` total IPs). AWS reserves:
    **`10.0.3.128`** (network), **`10.0.3.129`** (VPC router), **`10.0.3.130`** (DNS), **`10.0.3.131`** (future use), and **`10.0.3.191`** (broadcast).
    Usable IPs remaining: `64 - 5 =` **`59`**.
18. Traditional IPv4 reserves **2** addresses (network + broadcast → `32 - 2 = 30`). AWS VPC subnets reserve **5** addresses (first 4 + last 1 → `32 - 5 = 27`).
19. A `/28` has `16 - 5 =` **`11` AWS usable IPs**, so `14` instances cannot all launch (**3 fail** due to IP exhaustion). Smallest prefix that fits is **`/27`** (`32 - 5 = 27` AWS usable IPs; `/26` gives `59` for growth).
20. **`/26`** (`64 - 5 =` **`59`** AWS usable IPs ≥ 45; `/27` only gives `27`). Spare usable IPs: `59 - 45 =` **`14`**.
21. Example valid non-overlapping plan (each `/24` gives **`251` AWS usable IPs** ≥ 100):
    - Public AZ-A: `10.20.0.0/24` (`10.20.0.0` – `10.20.0.255`)
    - Public AZ-B: `10.20.1.0/24` (`10.20.1.0` – `10.20.1.255`)
    - Private AZ-A: `10.20.10.0/24` (`10.20.10.0` – `10.20.10.255`)
    - Private AZ-B: `10.20.11.0/24` (`10.20.11.0` – `10.20.11.255`)
22. - `10.0.1.0/30`: AWS VPC subnets must be between **`/16` and `/28`** (`/30` is too small).
    - `10.0.1.50/26`: Misaligned! `/26` block size is `64`, so valid starts are `.0`, `.64`, `.128`, `.192` — not `.50`.
23. - **Fix 1:** Keep `10.0.10.0/24` and move the `/25` to a non-overlapping block like **`10.0.11.0/25`**.
    - **Fix 2:** Split the `/24` cleanly into **`10.0.10.0/25`** (`.0–.127`) and **`10.0.10.128/25`** (`.128–.255`).
24. AWS **does not support resizing a subnet's CIDR block in place**. Recovery steps:
    1. Allocate a new, larger non-overlapping CIDR inside the VPC (e.g., `10.0.18.0/24` → `251` usable IPs).
    2. Create the new subnet in the **same AZ** and associate the same route table.
    3. Update the Auto Scaling group (and load balancer, if used) to include the new subnet so new instances launch there.
    4. Migrate remaining workloads off `10.0.8.0/27` and optionally retire the old subnet.

</details>

---

**Previous:** [09-subnet-design-scenarios.md](./09-subnet-design-scenarios.md) | **Back to Guide Home:** [README.md](./README.md)
