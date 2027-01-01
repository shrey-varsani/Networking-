# 07 — Step-by-Step Subnet Calculations

## 1. Simple Explanation

Subnet calculation is a repeatable **5-step math recipe** that takes *any* IPv4 address + CIDR prefix (like `192.168.1.70/26`) and finds its:
1. Subnet mask and **interesting octet**
2. **Block size** (how big each subnet jump is)
3. **Network address** (start of the block)
4. **Broadcast address** (end of the block)
5. **Total IPs** and **usable host range**

You do **not** need to memorize giant tables—once you learn the block size trick and binary AND, you can solve any IPv4 subnet problem in under 30 seconds.

---

## 2. Why It Exists / What Problem It Solves

Cloud and DevOps engineers frequently receive a single IP address from logs or alerts (e.g., `10.0.2.25/27`) and must immediately know:
- Which subnet contains this IP?
- Where does that subnet start and end?
- Does it overlap with another CIDR block?
- How many hosts can fit inside it?

---

## 3. How It Works (The 5-Step Method)

### Step 1 — Find the Host Bits & Total Addresses
```text
Host bits       = 32 - prefix_length
Total addresses = 2^(host bits)
Usable (trad.)  = Total addresses - 2
```

### Step 2 — Identify the Interesting Octet & Subnet Mask
The **interesting octet** is the octet where the subnet mask is neither `255` nor `0` (or the 4th octet for `/24`–`/32`):
- `/8`–`/15` → 2nd octet
- `/16`–`/23` → 3rd octet
- `/24`–`/32` → 4th octet

### Step 3 — Calculate the Block Size
```text
Block size = 256 - (mask value in the interesting octet)
```
Equivalently, in binary, the block size is the **place value of the last `1` bit** in the mask!

| Prefix (4th Octet) | Mask | Block Size (`256 - mask`) | Subnet Starts in 4th Octet |
|---|---|---:|---|
| `/24` | `255.255.255.0` | `256` | `0` |
| `/25` | `255.255.255.128` | `128` | `0, 128` |
| `/26` | `255.255.255.192` | `64` | `0, 64, 128, 192` |
| `/27` | `255.255.255.224` | `32` | `0, 32, 64, 96, 128, 160, 192, 224` |
| `/28` | `255.255.255.240` | `16` | `0, 16, 32, 48, ... , 240` |
| `/30` | `255.255.255.252` | `4` | `0, 4, 8, 12, ... , 252` |

### Step 4 — Find Network & Broadcast Addresses
- **Network address:** Find the largest multiple of `block size` that is **≤** the IP's interesting octet (and set any octets to the right to `0`).
  - *Cross-check with binary:* `IP AND Mask` produces the exact same network address.
- **Broadcast address:** `(next subnet start) - 1` in the interesting octet (and set any octets to the right to `255`).

### Step 5 — Find the Usable Host Range
- **First usable host (traditional):** `Network address + 1`
- **Last usable host (traditional):** `Broadcast address - 1`

*(For AWS VPCs, subtract 5 reserved IPs instead of 2—see [08-aws-vpc-subnetting.md](./08-aws-vpc-subnetting.md).)*

---

## Detailed Worked Examples

### Example 1 — `192.168.1.10/24`

1. **Host bits & total IPs:** `32 - 24 = 8` → $2^8 =$ **`256` total** (`256 - 2 =` **`254` traditional usable**).
2. **Subnet mask:** `24` ones = `255.255.255.0`. Interesting octet = **4th octet** (entire octet is host bits).
3. **Block size:** `256 - 0 = 256` (single block spanning `0–255`).
4. **Network address (block size & binary AND):**
   - Multiple of `256` ≤ `10` is **`0`** → **`192.168.1.0`**
   - Binary AND check on 4th octet:
     ```text
     IP   (10): 00001010
     Mask  (0): 00000000
     AND   (0): 00000000  → 192.168.1.0
     ```
5. **Broadcast & usable host range:**
   - Broadcast: `256 - 1 = 255` → **`192.168.1.255`**
   - Traditional usable range: **`192.168.1.1` – `192.168.1.254`** (`254` hosts)

---

### Example 2 — `192.168.1.70/26`

1. **Host bits & total IPs:** `32 - 26 = 6` → $2^6 =$ **`64` total** (`64 - 2 =` **`62` traditional usable**).
2. **Subnet mask:** `26` ones = `24` ones + `2` ones in the 4th octet (`11000000` = `128 + 64 = 192`) → **`255.255.255.192`**.
3. **Block size:** `256 - 192 =` **`64`** → blocks start at `0, 64, 128, 192`.
4. **Network address (block size & binary AND):**
   - Which multiple of `64` holds `70`? `64 ≤ 70 < 128` → **`64`** → **`192.168.1.64`**
   - Binary AND check on 4th octet:
     ```text
     IP   (70): 01000110   (64 + 4 + 2)
     Mask(192): 11000000   (128 + 64)
     AND  (64): 01000000   → 192.168.1.64
     ```
5. **Broadcast & usable host range:**
   - Next subnet starts at `64 + 64 = 128`, so broadcast is `128 - 1 = 127` → **`192.168.1.127`**
   - Traditional usable range: **`192.168.1.65` – `192.168.1.126`** (`62` hosts)

---

### Example 3 — `10.0.2.25/27`

1. **Host bits & total IPs:** `32 - 27 = 5` → $2^5 =$ **`32` total** (`32 - 2 =` **`30` traditional usable**; **`27` AWS usable**).
2. **Subnet mask:** `27` ones = `24` ones + `3` ones in the 4th octet (`11100000` = `128 + 64 + 32 = 224`) → **`255.255.255.224`**.
3. **Block size:** `256 - 224 =` **`32`** → blocks start at `0, 32, 64, 96, 128, 160, 192, 224`.
4. **Network address (block size & binary AND):**
   - Which multiple of `32` holds `25`? `0 ≤ 25 < 32` → **`0`** → **`10.0.2.0`**
   - Binary AND check on 4th octet:
     ```text
     IP   (25): 00011001   (16 + 8 + 1)
     Mask(224): 11100000   (128 + 64 + 32)
     AND   (0): 00000000   → 10.0.2.0
     ```
5. **Broadcast & usable host range:**
   - Next subnet starts at `0 + 32 = 32`, so broadcast is `32 - 1 = 31` → **`10.0.2.31`**
   - Traditional usable range: **`10.0.2.1` – `10.0.2.30`** (`30` hosts)

---

## Quick Bonus: Block Size in the 3rd Octet (`/20`)

For `10.0.19.45/20`:
- Host bits: `32 - 20 = 12` → $2^{12} = 4,096$ total IPs.
- Mask: `20` ones = `16` + `4` ones in the 3rd octet (`11110000` = `240`) → `255.255.240.0`.
- Block size in **3rd octet**: `256 - 240 = 16` → blocks start at `0, 16, 32, ...`.
- `19` falls in `16..31` → Network: **`10.0.16.0`**, Broadcast: **`10.0.31.255`**.

---

## 4. Real-World Scenarios

### Scenario A — Verifying an Incident Alert IP
An alert fires for host `10.0.4.140` inside a `/26` subnet. Block size is `64` (`0, 64, 128, 192`), so `140` belongs to **`10.0.4.128/26`** (`10.0.4.128` – `10.0.4.191`)—letting you instantly locate its subnet and Security Group/route rules.

### Scenario B — Checking Subnet Alignment Before Creating a Subnet
Someone requests a `/26` subnet starting at `10.0.1.32/26`. Because `/26` has a block size of `64`, valid network addresses in the 4th octet are only `0, 64, 128, 192`—so `32` is **not** a valid `/26` boundary (AWS and routers reject misaligned CIDRs).

### Scenario C — Calculating Broadcast Boundaries for Firewall Logging
Seeing unexpected traffic to `192.168.1.127` in a `/26` subnet? Running the block size math confirms `.127` is the **broadcast address** of `192.168.1.64/26`, not a normal host.

---

## 5. AWS / Cloud Engineering Relevance

- AWS requires every subnet CIDR to align cleanly to its block size boundary (for example, `10.0.1.64/26` is valid; `10.0.1.50/26` is rejected).
- Calculating block boundaries quickly helps you catch CIDR overlaps *before* Terraform or CloudFormation fails mid-deployment.

---

## 6. Common Mistakes & Misconceptions

- **"Using `255 - mask` instead of `256 - mask` for block size."** `256 - mask` gives the block size (`256 - 192 = 64`). Subtract 1 *only* when computing the broadcast address from the next block (`64 + 64 - 1 = 127`).
- **"Thinking broadcast is always `.255`."** Only when the entire 4th octet belongs to hosts (like `/24` or larger). In `/26`, broadcasts are `.63`, `.127`, `.191`, and `.255`.
- **"Forgetting that the 4th octet turns into `.255` for broadcast in `/16`–`/23` subnets."** For `10.0.16.0/20`, the broadcast is `10.0.31.255`, *not* `10.0.31.0`.

---

## 7. Short Practical Exercise

Find the **network address**, **broadcast address**, and **traditional usable host range** for:

1. `10.0.5.100/27`
2. `172.16.8.200/25`
3. `192.168.10.19/28`

<details>
<summary>Show Answers</summary>

1. `10.0.5.100/27` (block size `32`: `0, 32, 64, 96, 128`) → Network: **`10.0.5.96`**, Broadcast: **`10.0.5.127`**, Usable: `10.0.5.97` – `10.0.5.126` (`30` hosts)
2. `172.16.8.200/25` (block size `128`: `0, 128`) → Network: **`172.16.8.128`**, Broadcast: **`172.16.8.255`**, Usable: `172.16.8.129` – `172.16.8.254` (`126` hosts)
3. `192.168.10.19/28` (block size `16`: `0, 16, 32`) → Network: **`192.168.10.16`**, Broadcast: **`192.168.10.31`**, Usable: `192.168.10.17` – `192.168.10.30` (`14` hosts)

</details>

---

**Previous:** [06-subnetting-fundamentals.md](./06-subnetting-fundamentals.md) | **Next:** [08-aws-vpc-subnetting.md — AWS VPC Subnetting](./08-aws-vpc-subnetting.md)
