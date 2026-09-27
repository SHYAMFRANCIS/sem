---
tags:
  - CS3591
  - computer-networks
  - comparison-tables
aliases:
  - Comparison Tables
---

# Master Comparison Tables

> [!TIP] How to use a comparison table in a 15-mark answer
> Write the table with a row per feature and the two (or three) protocols as columns. Add **one sentence of justification under each row** — a bare table scores half of what an annotated table scores.

**Related:** [[CS3591_Units_1_and_2_Study_Material]] · [[01_15_Mark_Question_Bank]] · [[06_Last_Minute_Revision]]

---

## T1. Simplex vs Half-Duplex vs Full-Duplex

| Feature | Simplex | Half-Duplex | Full-Duplex |
|---|---|---|---|
| **Direction** | Unidirectional | Both, but alternating | Both, simultaneously |
| **Both devices transmit?** | Only one | Yes, but **not at the same time** | Yes, at the same time |
| **Channel capacity** | Entire capacity used for one direction | Entire capacity taken over by whichever device transmits | Capacity **shared or divided** between the two directions |
| **Paths needed** | One | One | **Two physically separate paths**, or a shared channel |
| **Real-life analogy** | One-way street | One-lane road | Two-way street |
| **Example** | Keyboard → monitor | Walkie-talkie, CB radio | Telephone network |
| **When used** | Output-only devices | Intermittent two-way talk | Continuous two-way conversation |

---

## T2. Point-to-Point vs Multipoint

| Feature | Point-to-Point | Multipoint (multi-drop) |
|---|---|---|
| **Devices on the link** | Exactly **two** | **More than two** |
| **Link** | **Dedicated** to those two devices | **Shared** among the devices |
| **Capacity** | **Entire capacity reserved** for the pair | **Shared spatially or temporally** |
| **Sharing modes** | — | **Spatially shared** (simultaneous) or **timeshared** (take turns) |
| **Media options** | Wire/cable, **microwave**, **satellite** | Usually a common cable |
| **Example** | Infrared remote control → television | All hosts on a common bus cable |

---

## T3. Mesh vs Star vs Bus vs Ring

| Feature | Mesh | Star | Bus | Ring |
|---|---|---|---|---|
| **Structure** | Every device linked to every other device | All devices linked to a central hub/switch | All devices on one common backbone | Each device linked to two neighbours, forming a loop |
| **Links (n devices)** | $n(n-1)/2$ | $n$ | one backbone + $(n-1)$ drop lines | $n$ |
| **I/O ports per device** | $n-1$ | 1 | 1 plus a tap | 2 |
| **Cost** | **Highest** (cable + hardware) | Moderate | **Lowest** | Low–moderate |
| **Reliability** | **Very high** — one link failure does not affect the system | Hub is a single point of failure | **Very low** — a break stops everything | Low — a break can disable the network (dual ring helps) |
| **Fault isolation** | **Easy** | **Easy** | **Difficult** | Simple |
| **Scalability** | **Poor** — grows as $n^2$ | Good — one connection per device | Difficult | Easy — change two connections |
| **Installation** | Difficult and expensive | Easy | Easy | Easy |
| **Data flow** | Point-to-point between any pair | Always **via the central device** | Broadcast along the backbone | **Unidirectional** |
| **Typical application** | Telephone regional offices | **LANs** | Traditional Ethernet LANs | IBM LAN; now less popular |

---

## T4. LAN vs MAN vs WAN

| Feature | LAN | MAN | WAN |
|---|---|---|---|
| **Full form** | Local Area Network | Metropolitan Area Network | Wide Area Network |
| **Geographic span** | Single building, office or campus | A **city** or a large campus | Town, state, country or the world |
| **Ownership** | Privately owned by one organisation | Usually one organisation or a city-wide operator | **Leased from communication companies** |
| **Devices interconnected** | **Hosts** | Hosts and connecting devices | **Connecting devices** — routers, switches, modems |
| **Typical speed** | Highest | Moderate | Lowest, long-distance links |
| **Error rate** | Lowest | Moderate | Highest |
| **Example** | Office Ethernet LAN | City-wide metro network | The Internet; a leased line between two cities |

**Also in the notes: point-to-point WAN vs switched WAN**

| Feature | Point-to-point WAN | Switched WAN |
|---|---|---|
| **Ends** | Exactly **two** communicating devices | **More than two ends** |
| **Built from** | A transmission medium (cable or air) between two devices | **Several point-to-point WANs connected by switches** |
| **Role today** | Connecting two sites (leased lines) | **Backbone of global communication** |

---

## T5. OSI vs TCP/IP

| # | OSI | TCP/IP |
|---|---|---|
| 1 | Developed **after** the protocols it describes (late 1970s) | Developed **before** the OSI model |
| 2 | **7 layers** | **5 layers** (originally **4**: host-to-network, internet, transport, application) |
| 3 | An **ISO standard** | A **practical, de facto** standard |
| 4 | Separate **session, presentation, application** layers | All three merged into a single **application** layer; the transport layer takes part of the session duty |
| 5 | Separate **physical and data link** layers | Combined as **host-to-network** |
| 6 | Protocol-independent model | Built **around** the protocols (IP, TCP, UDP) |
| 7 | Reference model for understanding and designing | An **implementable suite** that runs the Internet |
| 8 | Transport: TCP, UDP, SCTP | Transport: **TCP, UDP, SCTP** |
| 9 | Network: IP (as a concept) | Network: **IP** with **ARP, RARP, ICMP, IGMP** |
| 10 | Strict separation of duties between adjacent layers | Layers often merge duties |

---

## T6. HTTP vs FTP

| Feature | HTTP | FTP |
|---|---|---|
| **Full form** | Hypertext Transfer Protocol | File Transfer Protocol |
| **Purpose** | Access data on the **World Wide Web** | Copy a file from one host to another |
| **TCP connections** | **One** | **Two** — a control connection and a data connection |
| **Ports** | **80** | **20 (data)** and **21 (control)** |
| **Similarity** | Both transfer files and both use the services of **TCP** | — |
| **Connection lifetime** | Persistent by default in HTTP 1.1 | Control connection lasts the **whole session**; data connection is **per file** |
| **Negotiated before transfer** | Nothing | **File type**, **data structure**, **transmission mode** |
| **Message interpretation** | Interpreted by programs, not humans | Commands and responses read through a user interface |
| **Delivery** | **Immediate** | Stored and streamed per file |

---

## T7. SMTP vs POP3 vs IMAP

| Feature | SMTP | POP3 | IMAP4 |
|---|---|---|---|
| **Full form** | Simple Mail Transfer Protocol | Post Office Protocol version 3 | Internet Message Access Protocol version 4 |
| **Category** | **MTA** — Message Transfer Agent | **MAA** — Message Access Agent | **MAA** — Message Access Agent |
| **Function** | **Transfers mail across the Internet** between mail servers | Retrieves mail from the receiver's server | Accesses mail on the server with richer folder and state support |
| **Direction** | Client → server and **server → server (push)** | Client **pulls** | Client **pulls** |
| **Where mail lives after download** | — | Typically downloaded to the client | Normally **stays on the server** |
| **Used by** | Sender's user agent, and the mail servers | Receiver's user agent | Receiver's user agent |
| **Also note** | MIME is the **format extension** that lets e-mail carry non-text content — it is not a mail-transfer protocol | — | — |

**User agents in the notes:** command-driven — **mail, pine, elm**; GUI-based — **Eudora, Outlook, Netscape**.

---

## T8. TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| **Connection** | **Connection-oriented** — 3-way handshake before data | **Connectionless** — no setup |
| **Reliability** | **Reliable** — checksum, retransmission, cumulative and selective ACKs, timers | **Unreliable** — checksum only (optional) |
| **Ordering** | **In-order delivery guaranteed** | Not guaranteed |
| **Acknowledgment** | **Cumulative and selective** | **None** |
| **Flow control** | **Yes** — **rwnd**; send window = min(rwnd, cwnd) | **No** — no window; receiver may overflow |
| **Error control** | **Yes** — detects corruption, loss, duplication, out-of-order | **Checksum only** |
| **Congestion control** | **Yes** — cwnd, slow start, congestion avoidance, fast recovery | **No** |
| **Header size** | **20 to 60 bytes** | **8 bytes** (4 × 16 bits) |
| **Overhead** | **High** | **Very low** |
| **Communication** | **Full duplex**, connection-oriented, **byte-stream** | Connectionless, **message-oriented** |
| **Unit** | Segment | User datagram |
| **Checksum** | 16 bits, **mandatory** | 16 bits, **optional** |
| **Numbering** | 32-bit sequence number + cumulative acknowledgment | **Not numbered** |
| **Multicast** | **No** | **Yes** |
| **Message boundaries** | **None** | **Preserved** |
| **Applications** | **HTTP, FTP, e-mail, Telnet, SSH** | **DNS, SNMP, RIP, TFTP, DHCP, real-time voice/video** |

---

## T9. Connectionless vs Connection-Oriented

| Feature | Connectionless | Connection-oriented |
|---|---|---|
| **Setup** | **None** | Connection is **established first** |
| **Handling of packets** | Each segment is treated as an **independent packet** | All segments are sent over a **logical path** |
| **Delivery** | No guarantee | **Reliable, ordered** delivery |
| **Examples** | **UDP** | **TCP**, **SCTP** |
| **Overhead** | Very low | Higher (handshake, state, ACKs) |
| **Latency to first byte** | Immediate | After the handshake completes |
| **Advantage** | Fast, simple, stateless | Safe for bulk and critical data |

---

## T10. UDP vs TCP vs SCTP

| Feature | UDP | TCP | SCTP |
|---|---|---|---|
| **Connection** | Connectionless | Connection-oriented | Connection-oriented (**association**) |
| **Reliability** | Unreliable | **Reliable** | **Reliable** |
| **Service style** | **Message-oriented** | **Byte-stream oriented** | **Message-oriented** |
| **Unit** | User **datagram** (8-byte header) | **Segment** (20–60-byte header) | **Packet** (12-byte header + chunks) |
| **Numbering** | **None** | 32-bit **sequence number** + cumulative **acknowledgment number** | **TSN** (association) + **SI** (stream) + **SSN** (chunk in stream) |
| **Acknowledgment** | None | Cumulative and selective | **SACK**; only **DATA** chunks acknowledged |
| **Flow control** | **No** | Yes — **rwnd** | Yes |
| **Error control** | Checksum only | Checksum (mandatory) + retransmission + timers | Yes |
| **Congestion control** | **No** | **cwnd**, slow start, congestion avoidance, fast recovery | Yes |
| **Checksum size** | 16 bits | 16 bits | **32 bits (CRC-32)** |
| **Multistreaming** | No | No (one byte stream) | **Yes** |
| **Multihoming** | No | No | **Yes** — multiple IP addresses per end |
| **Multicast** | **Yes** | No | — |
| **Connection setup** | None | **3-way handshake** | **4-way handshake** with a cookie |
| **Verification tag** | — | — | **32-bit**, matches a packet to an association |
| **Typical use** | DNS, SNMP, RIP, TFTP, real-time media | HTTP, FTP, e-mail | Multimedia, Internet telephony |

---

## T11. Flow Control vs Congestion Control

| Aspect | Flow control | Congestion control |
|---|---|---|
| **Protects** | The **receiver** | The **network** |
| **Problem** | The receiver is **slow** | The network is **overloaded** |
| **Definition** | Matching the sender's rate to the receiver's ability to absorb data | Mechanisms that **control congestion and keep the load below the capacity** |
| **Governing variable** | **rwnd** (receive window) | **cwnd** (congestion window) |
| **Who advertises it** | The **receiver** | The **sender itself**, from its own observation of loss and delay |
| **Where it appears** | The **window size field** of every TCP segment | The sender's **internal state** (no header field) |
| **Mechanisms** | Sliding window; stop and wait | **Slow start**, **congestion avoidance**, **fast recovery** |
| **Combined effect** | The sender may send at most | $\min(\text{rwnd},\ \text{cwnd})$ |

---

## T12. DECbit vs RED

| Aspect | DECbit | RED |
|---|---|---|
| **Full form / kind** | A **congestion-avoidance feedback bit** | A **queue-management (congestion-avoidance) algorithm** |
| **Who measures congestion** | A **router**, by inspecting its output queue | A **router**, by computing the **average queue size** |
| **Where it acts** | A **single bit set in the packet header** | **Drops or marks** packets in the router |
| **Signal path** | The bit travels back to the **source host** with the packets | Signalled by **loss** (or by **marking/ECN**) |
| **Source reaction** | **DECbit = 1** → decrease the rate; **DECbit = 0** → increase the rate | TCP sees a **loss** (or an ECN mark) and **reduces cwnd** |
| **Parameters** | None — a single bit | **min_th**, **max_th**, and probability **p** |
| **When it acts** | When the queue **is full** | **Early** — while the queue is still growing, before it overflows |
| **Feedback delay** | **High** — the bit takes a round trip to reach the source | Immediate effect on the sending connections |
| **Fairness** | Every source is told the same thing | **Fair** — random selection penalises flows in proportion to their traffic |
| **Origin** | Digital Equipment Corporation | Floyd and Jacobson (Cisco/UC Berkeley) |
| **Limitation** | The IP header has no standard DECbit field; the bit lags behind reality | Thresholds and p must be **tuned**; averages respond slowly to sudden bursts |

---

## T13. HTTP methods (bonus)

| Method | Purpose | Body |
|---|---|---|
| **GET** | Retrieve a document or object | **Empty** |
| **HEAD** | Get only **some information** about the page (e.g. the last time it was modified); also tests the **validity of a URL** | Empty |
| **PUT** | The **inverse of GET** — post a new web page on the server (if permitted) | Present |
| **POST** | Send information to the server to be **added to or modify** the web page | Present |

## T14. IANA port ranges (bonus)

| Range | Class | Control |
|---|---|---|
| **0 – 1023** | **Well-known** | Assigned and controlled by **ICANN** |
| **1024 – 49,151** | **Registered** | Not controlled by ICANN; registered to prevent duplication |
| **49,152 – 65,535** | **Dynamic / private** | Neither controlled nor registered |

## T15. Transport-layer protocols at a glance (bonus)

| Protocol | Connection | Reliable | Service style | Setup | Use it when |
|---|---|---|---|---|---|
| **UDP** | Connectionless | No | Message (datagram) | None | You need speed and can tolerate loss |
| **TCP** | Connection-oriented | **Yes** | **Byte stream** | 3-way handshake | Every byte must arrive, in order |
| **SCTP** | Connection-oriented (**association**) | **Yes** | Message | 4-way handshake | You need reliability **and** must survive a path failure |
