---
tags:
  - CS3591
  - computer-networks
  - formulas
  - port-numbers
  - exam-traps
aliases:
  - Formulas and Port Numbers
---

# Important Formulas, Port Numbers and Exam Traps

**Related:** [[CS3591_Units_1_and_2_Study_Material]] · [[06_Last_Minute_Revision]]

---

## 1. All formulas

### 1.1 Mesh topology

$$
\text{Number of physical (duplex) links}=\frac{n(n-1)}{2}
$$

$$
\text{Number of I/O ports required per device}=n-1
$$

**Why:** each of the *n* devices connects to the other *n − 1* devices, giving *n(n − 1)* link-ends; each physical link consumes one port at each of its two ends, so the count is halved.

| n | Links $\tfrac{n(n-1)}{2}$ | I/O ports per device $n-1$ |
|---|---|---|
| 2 | 1 | 1 |
| 3 | 3 | 2 |
| 4 | 6 | 3 |
| **5** | **10** | **4** |
| 6 | 15 | 5 |
| 7 | 21 | 6 |
| 8 | 28 | 7 |
| 10 | 45 | 9 |
| 20 | 190 | 19 |
| 50 | 1225 | 49 |

### 1.2 Star topology

$$
\text{Number of physical links}=n \qquad \text{I/O ports per device}=1
$$

For $n = 5$: **5 links, one I/O port per device**.

### 1.3 Other topologies

| Topology | Links for *n* devices | Ports per device |
|---|---|---|
| Mesh | $\tfrac{n(n-1)}{2}$ | $n-1$ |
| Star | $n$ | 1 |
| Bus | 1 backbone $+$ $(n-1)$ drop lines | 1 + a tap |
| Ring | $n$ | 2 |
| Tree | $n$ (one per node) | 1 + hub ports |

### 1.4 Transport-layer windows

$$
\text{Actual send window}=\min(\text{rwnd},\ \text{cwnd})
$$

*rwnd* protects the **receiver**; *cwnd* protects the **network**.

### 1.5 Congestion control

$$
\text{Slow start:}\quad \text{cwnd}=\text{cwnd}+1 \quad\text{(per ACK)}
$$

$$
\text{Congestion avoidance:}\quad \text{cwnd}=\text{cwnd}+\frac{1}{\text{cwnd}} \quad\text{(per ACK)}
$$

Growth over round trips:

| RTT | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| **Slow start (cwnd)** | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
| **Congestion avoidance (cwnd)** | 4 | 5 | 6 | 7 | 8 | 9 | 10 |

With **delayed acknowledgments** (one ACK per two segments) slow start grows as a power of **1.5**, not 2.

### 1.6 Sequence numbers

If the header allows $m$ bits:

$$
\text{Sequence number range}=0 \ldots (2^{m}-1)
$$

| Header field for the sequence number | Range |
|---|---|
| 8 bits | 0 – 255 |
| 16 bits | 0 – 65,535 |
| 32 bits (TCP) | 0 – 4,294,967,295 |

### 1.7 UDP size limits

$$
\text{Maximum UDP application data}=65{,}535-8-20=65{,}507\ \text{bytes}
$$

(65,535 total − 8-byte UDP header − 20-byte IP header)

### 1.8 DNS geometry

- Maximum **label** length: **63 characters**
- Tree levels: **128** (level **0** root to level **127**)
- Generic TLD section: **14** possible first-level labels
- Country domains: **2-character** abbreviations

### 1.9 Session-layer checkpoint example

- File of **2000 pages**, checkpoint every **100 pages**
- Crash while sending page **523** → resend only pages **501 to 523**

---

## 2. All port numbers

### 2.1 Port number space

| Range | Class | Control | Use |
|---|---|---|---|
| **0 – 1023** | **Well-known** | Assigned and controlled by **ICANN** | Standard server processes |
| **1024 – 49,151** | **Registered** | Not controlled by ICANN; **registered** to prevent duplication | Registered applications |
| **49,152 – 65,535** | **Dynamic / private** | Neither controlled nor registered | **Temporary or private** ports, e.g. client ephemeral ports |

Total: **0 to 65,535 = 16 bits.**

### 2.2 Ports explicitly named in the notes

| Port | Service | Where it appears |
|---|---|---|
| **13** | Daytime **server** (well-known) | Unit 2 §2 |
| **20** | FTP **data** connection | Unit 1 §11 |
| **21** | FTP **control** connection | Unit 1 §11 |
| **53** | **DNS** (over UDP or TCP) | Unit 1 §13 |
| **80** | **HTTP** | Unit 1 §10 |
| **52,000** | Daytime **client** ephemeral example (dynamic range) | Unit 2 §2 |

### 2.3 Additional reference ports

> **Additional Reference** — not stated in the extractable text of the notes. The Unit 2 notes include a "well-known ports used with UDP and TCP" **figure**; these standard values complete it.

| Port | Protocol | Service |
|---|---|---|
| 20 / 21 | TCP | FTP data / control |
| 22 | TCP | SSH |
| 23 | TCP | TELNET |
| 25 | TCP | SMTP |
| 53 | UDP / TCP | DNS |
| 67 / 68 | UDP | DHCP server / client |
| 69 | UDP | TFTP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 143 | TCP | IMAP |
| 161 / 162 | UDP | SNMP (agent) / SNMP (traps) |
| 179 | TCP | BGP |
| 443 | TCP | HTTPS |
| 520 | UDP | RIP |
| 33434 / 3401 | UDP | **SCTP** (well-known SCTP ports) |

---

## 3. All header sizes and field widths

### 3.1 UDP header — 8 bytes

| Field | Bits | Bytes |
|---|---|---|
| Source port number | 16 | 2 |
| Destination port number | 16 | 2 |
| Length | 16 | 2 |
| Checksum | 16 | 2 |
| **Total** | **64** | **8** |

### 3.2 TCP header — 20 to 60 bytes

| Field | Bits | Bytes |
|---|---|---|
| Source port address | 16 | 2 |
| Destination port address | 16 | 2 |
| Sequence number | 32 | 4 |
| Acknowledgment number | 32 | 4 |
| Header length | 4 | 0.5 |
| Reserved | 4 | 0.5 |
| Control (flags) | 8 | 1 |
| Window size | 16 | 2 |
| Checksum | 16 | 2 |
| Urgent pointer | 16 | 2 |
| **Subtotal (no options)** | **160** | **20** |
| Options | 0 – 320 | 0 – 40 |
| **Maximum total** | **480** | **60** |

### 3.3 SCTP general header — 12 bytes

| Field | Bits | Bytes |
|---|---|---|
| Source port number | 16 | 2 |
| Destination port number | 16 | 2 |
| Verification tag | 32 | 4 |
| Checksum (CRC-32) | 32 | 4 |
| **Total** | **96** | **12** |

### 3.4 SCTP identifiers

| Identifier | Size | Identifies |
|---|---|---|
| **TSN** | 32 bits | The **data chunk** within the association (cumulative) |
| **SI** | 16 bits (starts at 0) | The **stream** |
| **SSN** | 16 bits | The **chunk within a stream** |

### 3.5 Comparison of header overhead

| Protocol | Header size | Relative to UDP |
|---|---|---|
| **UDP** | **8 bytes** | 1× |
| **SCTP** | **12 bytes** (+ chunks) | 1.5× |
| **TCP** | **20–60 bytes** | 2.5× – 7.5× |

### 3.6 Sequence numbers consumed by control segments

| Segment | Carries data? | Sequence numbers consumed |
|---|---|---|
| SYN | No | **1** |
| SYN + ACK | No | **1** |
| ACK (no data) | No | **0** |
| FIN (control only) | No | **1** |
| FIN + ACK (no data) | No | **1** |
| ACK closing the connection | No | **0** |
| SCTP INIT / INIT ACK | No | 0 (no DATA chunk) |
| SCTP COOKIE ECHO / COOKIE ACK | May carry DATA | 0 (no DATA chunk) |
| SCTP **DATA** chunk | Yes | **1 TSN** |

---

## 4. Common exam mistakes

> [!WARNING] Read this section twice. Each item below is a real way to lose a mark.

### Unit I

| # | Mistake | The correct fact |
|---|---|---|
| 1 | Writing **"reliability"** as one of the four characteristics of data communication | The four are **delivery, accuracy, timeliness, jitter** |
| 2 | Saying **half-duplex is unidirectional** | Half-duplex is **two-way but never simultaneous** |
| 3 | Claiming a star topology needs **$n-1$ links** | Star needs **$n$ links** and **1 I/O port**; $n-1$ belongs to **mesh** |
| 4 | Forgetting that a bus **tap punctures the sheathing** | A tap either **splices** into the cable or **punctures the sheathing** to contact the metallic core |
| 5 | Explaining the bus tap limit as "bandwidth" | It is **signal reflection causing degradation of quality** |
| 6 | Saying a **passive hub amplifies** the signal | A passive hub only provides a **physical connection**; an **active** hub/repeater **regenerates** the signal |
| 7 | Writing that routers use all seven layers | **Only the two end systems** use the transport layer; routers use **only the first three layers** |
| 8 | Saying TCP/IP has five layers *and* four layers in the same breath without qualifying | The suite was **originally 4** (host-to-network, internet, transport, application); it is **5** when compared with OSI |
| 9 | Omitting the **trailer** in the data link layer | The data link layer adds a **header AND a trailer**; error control is normally achieved through the **trailer** |
| 10 | Writing the PDU of the transport layer as "packet" for TCP | TCP's PDU is a **segment**; UDP's is a **user datagram** |
| 11 | Saying HTTP messages are read by humans | HTTP messages are **interpreted by programs**; **SMTP** messages are read by humans |
| 12 | Forgetting that HTTP 1.1 is **persistent by default** | HTTP **1.1** specifies a **persistent connection by default** |
| 13 | Giving FTP's data port as 21 | **21 = control**, **20 = data** |
| 14 | Calling POP3 a message transfer agent | POP3 and IMAP are **message access agents**; SMTP is the **message transfer agent** |
| 15 | Saying a **primary** DNS server receives its file from a secondary | The **primary loads from its local disk file**; the **secondary loads from the primary** (a **zone transfer**) |
| 16 | Writing that a zone is a subtree | A **domain** is a subtree; a **zone** is what a server is **authoritative for** |
| 17 | Omitting **MIME** from the e-mail answer | MIME is the **format extension** that allows non-text content |
| 18 | Writing that SNMP "defines the object names" | **SNMP** defines the **packet format**; **SMI** defines naming and typing rules; **MIB** defines the objects and types |
| 19 | Omitting the **14 generic TLD labels** fact | The first level of the generic section allows **14** possible labels |
| 20 | Writing the TELNET port as 80 because the slide says so | **TELNET is port 23**. The slide's "port 80" refers to the HTTP service being typed into |

### Unit II

| # | Mistake | The correct fact |
|---|---|---|
| 1 | Saying TCP provides **message-oriented** service | TCP is **byte-stream oriented**; **UDP and SCTP** are message-oriented |
| 2 | Saying the UDP checksum is **mandatory** | It is **optional in UDP** and **mandatory in TCP** |
| 3 | Writing the UDP length field as the **data length only** | Length covers **header + data** |
| 4 | Answering 65,535 bytes as the max UDP message | Max **application data** is **65,507 bytes** (65,535 − 8 − 20) |
| 5 | Writing the UDP header as **4 bytes** or **20 bytes** | **8 bytes** — four fields of 2 bytes |
| 6 | Saying the TCP header is always **20 bytes** | It is **20 to 60 bytes** (20 with no options, up to 60 with options) |
| 7 | Saying the acknowledgment number is "the last byte received" | It is the **next byte expected**, and it is **cumulative** |
| 8 | Saying a SYN carries data / consumes no sequence number | A SYN **carries no data** and **consumes one** sequence number |
| 9 | Saying an ACK consumes a sequence number | An **ACK carrying no data consumes none** |
| 10 | Mixing up the two three-way handshakes | **Establishment = SYN / SYN+ACK / ACK**. **Termination = FIN / ACK / FIN+ACK / ACK** |
| 11 | Swapping rwnd and cwnd | **rwnd protects the receiver; cwnd protects the network**; window = min(rwnd, cwnd) |
| 12 | Writing slow start as `cwnd = cwnd + 1/cwnd` | Slow start is **exponential** (`+1` per ACK); **congestion avoidance** is additive (`+1/cwnd` per ACK) |
| 13 | Forgetting ssthresh | Slow start **stops when cwnd reaches ssthresh**, then congestion avoidance begins |
| 14 | Saying fast recovery is part of the PDF's explanation | It is **named** in the PDF's three-algorithm list but **not explained** there |
| 15 | Claiming SCTP has four streams for multihoming | Multihoming gives **multiple IP addresses**; **four possible pairs**, but **only one pair is used normally** |
| 16 | Saying all SCTP chunks are acknowledged | **Only DATA chunks are acknowledged**; only DATA chunks **consume TSNs** |
| 17 | Writing the SCTP checksum as 16 bits | SCTP uses a **32-bit CRC-32**; UDP, TCP and IP use 16 bits |
| 18 | Saying DECbit is a router queue algorithm | DECbit is a **single feedback bit** set by a router; **RED** is the queue-management algorithm |
| 19 | Quoting the wrong RED thresholds | **min_th** (no drops below), **max_th** (all dropped above), **p** rising linearly between them |
| 20 | Omitting **bandwidth, delay, jitter, reliability and burstiness** from the QoS parameters | Those are the five parameters the notes support |
| 21 | Saying the ephemeral port must be less than 1023 | An ephemeral port is recommended to be **greater than 1023** |
| 22 | Swapping the IANA ranges | **0–1023** well-known (ICANN), **1024–49,151** registered, **49,152–65,535** dynamic |
| 23 | Forgetting that routers use only **three** layers | In the transport-layer figure, **all intermediate routers use only the first three layers** |
| 24 | Writing the DNS tree as having unlimited depth | The tree has only **128 levels: level 0 (root) to level 127** |

---

## 5. Terminology that must match the notes

Use these words, not synonyms.

| Instead of | Write |
|---|---|
| duplex mode, two-way | **full-duplex** |
| one-at-a-time | **half-duplex** |
| multi-drop | **multipoint (also called multi-drop)** |
| hub controller | **central controller (hub)** |
| backplane | **backbone** |
| cable connector | **tap** (splices or punctures the sheathing) |
| amplifier | **repeater** (regenerates the signal) |
| network connection | **internetwork**, or **private internet** |
| protocol stack | **protocol suite** |
| port address | **service-point address (port address)** |
| acknowledgement (UK) | **acknowledgment (ACK)** — the notes use "acknowledgment" |
| congestion window / receive window | **cwnd** / **rwnd** |
| slow start threshold | **ssthresh (slow-start threshold)** |
| email | **e-mail** |
| e-mail address | **envelope** (addresses) + **message** (header + body) |

---

## 6. If you remember nothing else, remember these ten lines

1. Only the **two end systems** use the transport layer; routers use **only the first three layers**.
2. Mesh = **$n(n-1)/2$ links, $n-1$ ports**; star = **$n$ links, 1 port**.
3. Data communication effectiveness = **delivery, accuracy, timeliness, jitter**.
4. HTTP has **four sections**; **1.1 is persistent**; **port 80**.
5. FTP = **two connections**; **21 control (whole session), 20 data (per file)**.
6. DNS tree = **128 levels**, labels **63 characters**, **port 53**, **UDP or TCP**.
7. UDP header = **8 bytes, 4 × 16 bits**; max app data **65,507 bytes**.
8. TCP header = **20–60 bytes**; ACK is **cumulative** and the **next byte expected**.
9. **SYN consumes 1**, **SYN+ACK consumes 1**, **bare ACK consumes 0**, **FIN consumes 1**.
10. **Actual window = min(rwnd, cwnd)**; slow start **exponential (+1)**, congestion avoidance **additive (+1/cwnd)**.
