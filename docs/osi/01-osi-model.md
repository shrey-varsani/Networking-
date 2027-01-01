# 01 — The OSI Model

## What Is the OSI Model and Why Does It Exist?

The **OSI (Open Systems Interconnection) Model** is a conceptual framework developed by ISO that divides network communication into **seven distinct layers**.

Without a layered model, every application developer would have to worry about Wi-Fi radio signals, cable voltages, IP routing, and encryption all inside the same program. Splitting networking into layers solves this problem through **separation of concerns**:

- **Modularity:** Each layer has one clear job and only interacts with the layer directly above and below it. You can switch from Ethernet to Wi-Fi (Layers 1–2) without rewriting your web browser (Layer 7).
- **Interoperability:** Different vendors can build hardware and software that work together as long as they follow the same standards at each layer.
- **Structured troubleshooting:** Engineers can pinpoint problems step by step (for example, confirming Layer 1 link status before debugging Layer 7 HTTP errors).

> **Note:** The OSI Model is a *reference model* used for learning, design, and communication. In practice, the modern internet runs on the more compact TCP/IP model, which combines some upper layers—but engineers still constantly say "Layer 3 routing," "Layer 4 load balancer," or "Layer 7 firewall" using OSI layer numbers.

---

## The Seven Layers of the OSI Model

```mermaid
flowchart TB
    L7["Layer 7 — Application (Data)"]
    L6["Layer 6 — Presentation (Data)"]
    L5["Layer 5 — Session (Data)"]
    L4["Layer 4 — Transport (Segment / Datagram)"]
    L3["Layer 3 — Network (Packet)"]
    L2["Layer 2 — Data Link (Frame)"]
    L1["Layer 1 — Physical (Bits)"]

    L7 --> L6 --> L5 --> L4 --> L3 --> L2 --> L1
```

### Layer 7 — Application
- **Responsibility:** Provides network services directly to software applications that interact with users or APIs. It defines the rules for how applications format and exchange requests and responses.
- **Common protocols & examples:** HTTP, HTTPS, DNS, FTP, SSH, SMTP.
- **Practical example:** A browser sending `GET /index.html HTTP/1.1`, or an email client handing a message to an SMTP server.
- **Why it isn't the app itself:** Chrome and Postman are *applications*; HTTP is the Layer 7 *protocol* they use.

### Layer 6 — Presentation
- **Responsibility:** Acts as the translator of the network. It converts data into a standard format, handles **character encoding** and **compression**, and performs **encryption/decryption** so the receiving system can safely understand the data.
- **Common technologies & examples:** TLS/SSL (encryption concepts), UTF-8 / ASCII (encoding), JSON / XML (formatting), JPEG / PNG (media formats), gzip (compression).
- **Practical example:** Encrypting HTTP traffic before it travels across the public internet so eavesdroppers cannot read passwords or tokens.

### Layer 5 — Session
- **Responsibility:** Opens, maintains, coordinates, and closes logical **sessions** (conversations) between two applications—keeping track of which messages belong to which conversation and helping recover from interruptions.
- **Common protocols & examples:** NetBIOS, RPC (Remote Procedure Call), SIP (VoIP call signaling).
- **Practical note:** In modern web applications, developers rarely interact with Layer 5 directly because application protocols like HTTP and TLS manage session state internally.

### Layer 4 — Transport
- **Responsibility:** Delivers data between specific **applications/processes** on the sender and receiver using **port numbers**. Depending on the protocol, it can also provide connection setup, message ordering, and retransmission of lost data.
- **Data unit (PDU):** **Segment** (TCP) or **Datagram** (UDP).
- **Common protocols & examples:** TCP, UDP.
- **Practical example:** Ensuring a browser request goes to port `443` on a web server while an SSH session goes to port `22` on the same machine.
- *Covered in detail in [02-transport-layer.md](./02-transport-layer.md).*

### Layer 3 — Network
- **Responsibility:** Handles **logical addressing** (IP addresses) and **routing**—figuring out the best path to move data across multiple interconnected networks from source to destination.
- **Data unit (PDU):** **Packet**.
- **Common protocols & technologies:** IPv4, IPv6, ICMP (used by `ping`), routers.
- **Practical example:** A home router forwarding your packet across ISP routers toward a server hosted in AWS.
- *Covered in detail in [03-network-layer.md](./03-network-layer.md).*

### Layer 2 — Data Link
- **Responsibility:** Moves data between **directly connected devices on the same local network** (hop to hop). It uses hardware **MAC addresses**, groups bits into **frames**, and detects transmission errors on the local link.
- **Data unit (PDU):** **Frame**.
- **Common protocols & technologies:** Ethernet (IEEE 802.3), Wi-Fi (IEEE 802.11), ARP (maps IP to MAC), network switches.
- **Practical example:** Your laptop sending a frame over Wi-Fi to your home router using the router's MAC address as the local next hop.

### Layer 1 — Physical
- **Responsibility:** Transmits the raw stream of binary **bits (`0`s and `1`s)** as electrical voltages, pulses of light, or radio waves across a physical medium.
- **Data unit (PDU):** **Bits**.
- **Common technologies & examples:** Twisted-pair copper cables (Cat5e/Cat6), fiber-optic cables, Wi-Fi radio frequencies, hubs, repeaters, Network Interface Cards (NICs).
- **Practical example:** An unplugged Ethernet cable or weak Wi-Fi signal breaks communication at Layer 1.

---

## Summary Table: Protocols, Devices, and PDUs

| Layer | PDU | Key Protocols / Formats | Key Devices / Hardware |
|---:|---|---|---|
| **7 — Application** | Data | HTTP, HTTPS, DNS, FTP, SSH, SMTP | Application servers, L7 load balancers |
| **6 — Presentation** | Data | TLS/SSL, JSON, UTF-8, gzip, JPEG | — (handled in software/TLS terminators) |
| **5 — Session** | Data | NetBIOS, RPC, SIP | — (handled in software) |
| **4 — Transport** | Segment / Datagram | TCP, UDP | L4 load balancers, stateful firewalls |
| **3 — Network** | Packet | IPv4, IPv6, ICMP | Routers, L3 switches |
| **2 — Data Link** | Frame | Ethernet, Wi-Fi (802.11), ARP | Switches, wireless access points |
| **1 — Physical** | Bits | Electrical, optical, radio signals | Cables, fiber, NICs, hubs, repeaters |

---

## Encapsulation and Decapsulation

Data does not jump straight from your browser to a cable. As it moves **down** the sender's OSI stack, each layer wraps the data from the layer above with its own **header** (control information such as ports, IP addresses, or MAC addresses). Layer 2 also adds a **trailer** for error checking. This wrapping process is called **encapsulation**.

When the bits arrive at the receiver, the process runs in **reverse**—moving **up** the stack. Each layer reads and strips off its own header/trailer and passes the remaining payload up to the next layer. This unwrapping process is called **decapsulation**.

```mermaid
flowchart LR
    subgraph Sender["Sender (Encapsulation: Top to Bottom)"]
        S7["L7-L5: Data"]
        S4["L4: TCP Header | Data (Segment)"]
        S3["L3: IP Header | TCP Header | Data (Packet)"]
        S2["L2: MAC Header | IP Header | TCP Header | Data | FCS (Frame)"]
        S1["L1: 01011010... (Bits)"]
        S7 --> S4 --> S3 --> S2 --> S1
    end

    subgraph Receiver["Receiver (Decapsulation: Bottom to Top)"]
        R1["L1: 01011010... (Bits)"]
        R2["L2: Strip MAC Header & FCS (Frame)"]
        R3["L3: Strip IP Header (Packet)"]
        R4["L4: Strip TCP Header (Segment)"]
        R7["L7-L5: Data"]
        R1 --> R2 --> R3 --> R4 --> R7
    end

    S1 -- "Physical Link / Network" --> R1
```

Why is this design useful? Intermediate devices only need to inspect the headers for the layers they care about:
- A **switch** reads the **Layer 2** header (MAC address) to forward frames on the local network.
- A **router** strips Layer 2, reads the **Layer 3** header (destination IP address), decides the next hop, and builds a *new* Layer 2 frame for the next link.
- Only the **final destination** host unwraps Layer 4 through Layer 7 to deliver the data to the receiving application.

---

## How Data Travels From Sender to Receiver

At a high level, every network transfer follows this cycle:

1. **Application creates data:** The sender's app prepares a message (for example, an HTTP request).
2. **Encapsulation on the sender:** Layers 7 → 1 format, encrypt (if enabled), segment with ports, address with IP addresses, frame with MAC addresses, and convert to raw bits.
3. **Transit across the local link and internet:** Switches forward frames locally using MAC addresses; routers forward packets across networks using IP addresses. At each router hop, the **IP addresses stay the same** (end-to-end), while the **MAC addresses change** to match the next hop on each local link.
4. **Decapsulation on the receiver:** Layers 1 → 7 receive the bits, verify the frame, check the destination IP, route to the process listening on the destination port, decrypt if needed, and hand the clean data to the destination application.

---

## Practical Example: Accessing `https://example.com`

Suppose you type `https://example.com` into your browser and press Enter.

1. **Find the server's IP (DNS — Layer 7/4/3):** Your device sends a DNS query (typically UDP port `53`) to resolve `example.com` into an IP address (for example, `93.184.216.34`).
2. **Establish a connection (Layer 4 & 6):** Your browser opens a TCP connection to destination port `443` (using a three-way handshake) and negotiates TLS encryption so the request is protected.
3. **Build the HTTP request (Layer 7):** Your browser creates `GET / HTTP/1.1` for `example.com`.
4. **Encapsulate the request (Layers 6 → 1):**
   - **Layer 6:** Encrypts the HTTP request with TLS.
   - **Layer 4:** Adds a TCP header with a temporary source port (e.g., `52340`) and destination port `443`.
   - **Layer 3:** Adds an IP header with your source IP (e.g., `192.168.1.25`) and destination IP (`93.184.216.34`).
   - **Layer 2:** Adds an Ethernet/Wi-Fi header with your device's MAC address and your home router's MAC address (plus trailer/FCS).
   - **Layer 1:** Transmits the bits over Wi-Fi or Ethernet.
5. **Cross the internet (Layers 1–3):** Your router forwards the packet through ISP routers until it reaches `example.com`'s server.
6. **Server decapsulates and responds (Layers 1 → 7 → 1):** The server strips headers layer by layer, reads the `GET /` request, builds an HTTP `200 OK` response containing the HTML page, encapsulates it back down the stack, and sends it to your browser's IP and port `52340`.
7. **Render the page:** Your browser decapsulates the response, decrypts it, and displays the website.

---

## Cloud Engineering Relevance

Understanding OSI layers directly maps to everyday AWS and DevOps tasks:

- **Layer 3 (Network):** Configuring VPC CIDR blocks, subnets, and route tables.
- **Layer 4 (Transport):** Writing AWS Security Group rules that allow specific TCP/UDP ports (e.g., `443`, `22`, `5432`) and using Network Load Balancers.
- **Layer 7 (Application):** Routing HTTP paths (`/api`, `/login`) with an Application Load Balancer or reverse proxy (such as Nginx).

Knowing *which layer* a component works at helps you diagnose failures quickly—if a server is reachable via Layer 3 (`ping`) but returns "Connection refused" on port `8080`, the issue is at Layer 4 or above (firewall rule or service not listening), not Layer 1–3.

---

**Next:** [02-transport-layer.md — Transport Layer (Layer 4)](./02-transport-layer.md)
