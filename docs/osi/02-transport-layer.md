# 02 — Transport Layer (Layer 4)

## What Layer 4 Does

The **Transport Layer (Layer 4)** manages **end-to-end communication between applications (processes)** running on different devices.

Think of it this way:
- **Layer 3 (Network)** uses **IP addresses** to deliver a packet to the right **computer/server** (like delivering mail to the right apartment building).
- **Layer 4 (Transport)** uses **port numbers** to deliver that data to the right **application** running on that computer (like delivering mail to the right apartment number).

Depending on the protocol chosen (TCP or UDP), Layer 4 also handles:
- Breaking application data into smaller chunks (**segments** in TCP, **datagrams** in UDP) and reassembling them on arrival.
- Connection establishment and termination (TCP).
- Reliability, ordering, and retransmission of lost packets (TCP).
- Low-overhead, fast delivery without connection setup (UDP).

---

## Port Numbers and Why They Are Needed

A single server often runs several services at the same time—for example, a web server, SSH for remote administration, and a database. Because all of them share the same IP address, the operating system needs a way to separate incoming and outgoing traffic for each program. That is the job of a **port number**.

Together, an **IP address + port number** (for example, `10.0.1.15:8080`) identifies a specific network endpoint (a **socket**).

### Port Number Range (`0–65535`)

A port number is a **16-bit unsigned integer**, giving $2^{16} = 65,536$ possible ports numbered from **`0` to `65535`**:

| Range | Category | Purpose |
|---|---|---|
| `0–1023` | **Well-Known Ports** | Reserved for standard system services (HTTP, HTTPS, SSH, DNS, FTP, etc.) |
| `1024–49151` | **Registered Ports** | Assigned to user applications and vendor software (e.g., MySQL `3306`, PostgreSQL `5432`, alternative HTTP `8080`) |
| `49152–65535` | **Dynamic / Ephemeral Ports** | Temporarily chosen by a client's OS as the **source port** for outbound connections |

### Common Service Ports

| Protocol / Use Case | Default Port | Transport Protocol | Notes |
|---|---:|---|---|
| **FTP** | `20` / `21` | TCP | `20` transfers file data; `21` sends control commands |
| **SSH** | `22` | TCP | Secure remote shell access and administration |
| **SMTP** | `25` | TCP | Sending email between mail servers |
| **DNS** | `53` | UDP (and TCP) | Translates domain names to IP addresses; TCP is used for large responses or zone transfers |
| **HTTP** | `80` | TCP | Unencrypted web traffic |
| **HTTPS** | `443` | TCP | Encrypted web traffic (HTTP over TLS) |
| **MySQL** | `3306` | TCP | Default MySQL / MariaDB database port |
| **PostgreSQL** | `5432` | TCP | Default PostgreSQL database port |
| **Alternative App Port** | `8080` | TCP | Common default port for custom web apps, APIs, and development servers (e.g., Spring Boot) |

> **Tip:** Default ports are conventions, not strict hardware rules. You can configure a server to listen on another port—as long as clients know which port to connect to and firewalls allow it.

---

## TCP vs UDP

Layer 4 provides two main transport protocols because different applications have different priorities: **reliability** vs **speed and low overhead**.

| Feature | TCP (Transmission Control Protocol) | UDP (User Datagram Protocol) |
|---|---|---|
| **Connection** | Connection-oriented (uses a 3-way handshake) | Connectionless (sends immediately, no handshake) |
| **Reliability** | Reliable (acknowledgments and retransmission) | Best-effort (no delivery guarantee) |
| **Ordering** | Guarantees packets arrive in the exact order sent | No ordering guarantee |
| **Error recovery** | Detects errors and retransmits lost/corrupted segments | Discards corrupted datagrams; app must handle loss if needed |
| **Header overhead** | Larger (20 bytes minimum) | Smaller (8 bytes) |
| **Speed / latency** | Slightly slower due to handshake and checks | Faster with lower latency |
| **PDU name** | Segment | Datagram |
| **Common uses** | HTTP/HTTPS, SSH, FTP, SMTP, MySQL, PostgreSQL | DNS lookups, video/voice calls, live streaming, online gaming |

---

## TCP Three-Way Handshake

Before TCP transfers any application data, the client and server perform a **three-way handshake** to confirm both sides are reachable and ready to track data reliably using **sequence** and **acknowledgment** numbers.

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Note over Client,Server: TCP Three-Way Handshake
    Client->>Server: 1. SYN (requests connection, sends initial sequence number)
    Server-->>Client: 2. SYN-ACK (acknowledges client SYN, sends server sequence number)
    Client->>Server: 3. ACK (acknowledges server SYN — connection established)
    Note over Client,Server: Data transfer can now begin (e.g., HTTP request)
```

1. **SYN (Synchronize):** The client sends a `SYN` segment asking to start a connection and shares its starting sequence number.
2. **SYN-ACK (Synchronize-Acknowledge):** The server replies with `SYN-ACK`, confirming it received the client's request and sending its own starting sequence number.
3. **ACK (Acknowledge):** The client sends an `ACK` back. Both sides now agree on sequence numbers, and the connection is **ESTABLISHED**.

Without this handshake, the client wouldn't know if the server is online and listening on the target port, and neither side could track missing bytes accurately.

---

## Reliability, Ordering, and Retransmission in TCP

Networks are imperfect—packets can be dropped, delayed, or take different paths and arrive out of order. TCP solves these problems automatically so application developers do not have to:

- **Connection establishment:** Verifies both sides are ready before sending data.
- **Sequence numbers:** Every segment carries a number indicating its exact position in the byte stream. If Segment 3 arrives before Segment 2, the receiver holds Segment 3 and reassembles them in order (`1, 2, 3`).
- **Acknowledgments (ACKs):** The receiver tells the sender which bytes were successfully received.
- **Retransmission:** If the sender does not receive an ACK within a timeout (or learns a segment is missing), it **retransmits** the lost segment.

UDP intentionally skips all of this so it does not stall waiting for lost packets.

---

## Practical Examples: When to Use TCP vs UDP

### When to Choose TCP
Use TCP whenever **missing or out-of-order data breaks the result**:
- **Loading a web page (HTTP/HTTPS):** Missing HTML tags or scrambled scripts would break the page.
- **SSH (`22`):** A missing character in a remote shell command could run the wrong command.
- **File transfers (FTP `20`/`21`):** Every single byte of a file must arrive intact and in order.
- **Database queries (MySQL `3306`, PostgreSQL `5432`):** Incomplete SQL statements or lost query rows would corrupt application behavior.

### When to Choose UDP
Use UDP whenever **speed and low latency matter more than retransmitting an old packet**:
- **DNS lookups (`53`):** Queries are tiny single messages; resending the whole query after a moment is much faster than running a TCP handshake every time.
- **Live video/voice calls & streaming:** Waiting to retransmit a dropped video frame from 1 second ago causes awkward pauses—it is better to move on to the newest frame.
- **Fast-paced online gaming:** A player's position from half a second ago is already outdated by the time a retransmission arrives.

---

## Cloud Relevance: Security Groups, Firewalls, and Exposing Ports

In cloud environments like AWS, Layer 4 ports are the primary way you control **who can reach what**:

- **Security Groups & Firewall Rules:** A firewall rule typically specifies **protocol + port + source IP/CIDR**.
  - Example: Allow **inbound TCP port `443`** from `0.0.0.0/0` so public users can visit a website securely.
  - Example: Restrict **inbound TCP port `22` (SSH)** to only your own office/admin IP instead of the entire internet.
- **Database Access Isolation:** Never expose database ports like **MySQL (`3306`)** or **PostgreSQL (`5432`)** to `0.0.0.0/0` (the public internet). Instead, allow inbound `3306`/`5432` **only from the application server's Security Group or private subnet**.
- **Principle of Least Privilege:** Keep every port closed by default and only open the exact ports your application genuinely requires.

---

## Practical Example: Spring Boot Application on Port `8080`

Imagine you deploy a **Spring Boot** backend API on an AWS EC2 instance running inside a VPC, and it connects to a **PostgreSQL** database on another server. By default, Spring Boot listens on **TCP port `8080`**.

```mermaid
flowchart LR
    User["User / Client Browser"]
    App["Spring Boot EC2 Server (Listening on TCP 8080)"]
    DB["PostgreSQL Database (Listening on TCP 5432)"]

    User -- "Inbound TCP 8080 (Allowed by App SG)" --> App
    App -- "Outbound -> Inbound TCP 5432 (Allowed by DB SG from App SG only)" --> DB
```

To make this setup work safely:
1. **Spring Boot server startup:** The app binds to port `8080` on the instance. If you forgot to start the app, clients receive **Connection refused** (nothing is listening on TCP `8080`).
2. **Application Security Group:** Allows **inbound TCP `8080`** from the intended client source (in development, your IP or testers; in production, typically an internet-facing load balancer or reverse proxy on port `443` forwarding traffic to port `8080`). If this rule is missing, the request simply **times out** (firewall drops packets silently).
3. **Database Security Group:** Allows **inbound TCP `5432` only from the Spring Boot server's Security Group** (or private subnet IP range), blocking direct public access.
4. **Debugging takeaway:**
   - **Connection timed out** → Usually a Security Group, firewall, or routing issue blocking packets.
   - **Connection refused** → Packets reached the server, but no process is listening on that port (e.g., Spring Boot stopped or bound to a different port).

---

**Previous:** [01-osi-model.md — The OSI Model](./01-osi-model.md) | **Next:** [03-network-layer.md — Network Layer (Layer 3)](./03-network-layer.md)
