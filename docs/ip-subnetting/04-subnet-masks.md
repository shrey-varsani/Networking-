# 04 — Subnet Masks & Bitwise AND

## 1. Simple Explanation

A **subnet mask** is a 32-bit number paired with an IPv4 address that acts like a stencil—marking which bits identify the **network** (`1`s) and which bits identify the **host** (`0`s).

```text
IP Address:      192.168.1.10
Subnet Mask:     255.255.255.0
Network Address: 192.168.1.0
```

---

## 2. Why It Exists / What Problem It Solves

**Two IP addresses alone are never enough to tell whether they belong to the same subnet.**

For example, consider `10.0.1.5` and `10.0.2.5`:
- With subnet mask `255.255.255.0` (`/24`), they are in **different** subnets (`10.0.1.0` vs `10.0.2.0`)—traffic must go through a router.
- With subnet mask `255.255.0.0` (`/16`), they are in the **same** subnet (`10.0.0.0`)—they are treated as local neighbors.

The subnet mask (or equivalent [CIDR prefix](./05-cidr-notation.md)) removes all ambiguity so an operating system knows whether to send traffic directly on the local link or forward it to its **default gateway**.

---

## 3. How It Works

### Binary Representation of a Subnet Mask

A valid IPv4 subnet mask always consists of **contiguous `1` bits on the left** (network portion), followed by **contiguous `0` bits on the right** (host portion). You can never mix `1`s after a `0`.

```text
Subnet Mask: 255      . 255      . 255      . 0
Binary:      11111111 . 11111111 . 11111111 . 00000000
             |<------- 24 network bits ----->|<- 8 host ->|
```

Common octet values in subnet masks:

| Decimal | 8-Bit Binary |
|---:|---|
| `0` | `00000000` |
| `128` | `10000000` |
| `192` | `11000000` |
| `224` | `11100000` |
| `240` | `11110000` |
| `248` | `11111000` |
| `252` | `11111100` |
| `254` | `11111110` |
| `255` | `11111111` |

### Bitwise AND Operation

Computers find the **network address** by performing a **bitwise AND** between each bit of the IP address and the corresponding bit of the subnet mask:
- `1 AND 1 = 1`
- `1 AND 0 = 0`
- `0 AND 1 = 0`
- `0 AND 0 = 0`

In plain English: wherever the mask has a **`1`**, keep the IP bit; wherever the mask has a **`0`**, force the result to **`0`**.

**Worked Example:** `192.168.1.10` with mask `255.255.255.0`

```text
IP Address:      192.168.1.10   → 11000000.10101000.00000001.00001010
Subnet Mask:     255.255.255.0  → 11111111.11111111.11111111.00000000
                                  ----------------------------------- (AND)
Network Address: 192.168.1.0    → 11000000.10101000.00000001.00000000
```

### Relationship Between Subnet Masks and CIDR

A subnet mask and a CIDR prefix length describe the **exact same boundary**—CIDR simply counts how many `1` bits appear in the mask:
- `255.255.255.0` has 24 leading `1`s → **`/24`**
- `255.255.255.192` has 26 leading `1`s → **`/26`**
- `255.255.0.0` has 16 leading `1`s → **`/16`**

---

## 4. Real-World Scenarios

### Scenario A — Checking If Two Computers Are in the Same Subnet
- PC A: `192.168.1.20` with mask `255.255.255.192` (`/26`) → network `192.168.1.0`
- PC B: `192.168.1.80` with mask `255.255.255.192` (`/26`) → network `192.168.1.64`

Even though both start with `192.168.1`, the `/26` mask puts them in **different** subnets (`0–63` vs `64–127`), so they need a router to communicate.

### Scenario B — Diagnosing an Incorrect Subnet Mask
A server at `10.0.1.50` is accidentally configured with mask `255.255.255.0` (`/24`) instead of `255.255.0.0` (`/16`). It tries to send packets to `10.0.2.15` via the default gateway instead of directly, causing unexpected routing asymmetry or failures when the gateway rejects local hairpin traffic.

### Scenario C — Configuring a Network Interface on Linux
When inspecting a Linux server with `ip addr`, you see CIDR format such as:

```text
inet 10.0.1.15/24 brd 10.0.1.255 scope global eth0
```

Here `/24` is shorthand for subnet mask `255.255.255.0`. Older tools (like `ifconfig`) display `netmask 255.255.255.0` explicitly—both describe the exact same setting.

---

## 5. AWS / Cloud Engineering Relevance

- When creating an AWS subnet you enter CIDR notation (`10.0.1.0/24`), and the VPC automatically computes the underlying mask (`255.255.255.0`).
- Inside Linux EC2 instances, Docker networks, and on-premises firewall configs, you frequently switch between dotted-decimal masks (`255.255.255.192`) and CIDR (`/26`)—being fluent in both prevents costly misconfigurations.

---

## 6. Common Mistakes & Misconceptions

- **"Guessing a subnet from two IPs without knowing the mask."** Never possible—`192.168.1.10` and `192.168.1.70` are in the same `/24` but *different* `/26` subnets.
- **"Creating a mask with gaps in the `1`s (like `255.0.255.0`)."** Invalid—mask `1` bits must always be contiguous from the left.
- **"Confusing the subnet mask with the network address."** `255.255.255.0` is the *mask*; `192.168.1.0` is the *network address* produced by applying it.

---

## 7. Short Practical Exercise

Compute the **network address** using bitwise AND:

1. IP: `10.0.1.135`, Subnet Mask: `255.255.255.128`
2. IP: `172.16.45.200`, Subnet Mask: `255.255.240.0`
3. Are `192.168.1.50` and `192.168.1.70` in the same subnet if both use `255.255.255.192`?

<details>
<summary>Show Answers</summary>

1. `135` (`10000111`) AND `128` (`10000000`) = `128` (`10000000`) → **`10.0.1.128`**
2. `45` (`00101101`) AND `240` (`11110000`) = `32` (`00100000`); last octet AND `0` = `0` → **`172.16.32.0`**
3. **No.** `50 AND 192 = 0` (`192.168.1.0/26`) while `70 AND 192 = 64` (`192.168.1.64/26`).

</details>

---

**Previous:** [03-ipv6.md](./03-ipv6.md) | **Next:** [05-cidr-notation.md — CIDR Notation & Prefix Lengths](./05-cidr-notation.md)
