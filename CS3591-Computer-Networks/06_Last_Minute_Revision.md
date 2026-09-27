---
tags:
  - CS3591
  - computer-networks
  - revision
  - last-minute
aliases:
  - Last Minute Revision
---

# Last-Minute Revision Sheet

> [!WARNING] Use this in the final 24 hours
> Everything here is a **condensation** of [[CS3591_Units_1_and_2_Study_Material]]. If you have a number or a formula on this page that you cannot explain, go back to the main file.

**Related:** [[05_2_Mark_Questions]] · [[07_Formulas_and_Port_Numbers]] · [[02_Master_Diagrams]] · [[01_15_Mark_Question_Bank]]

---
---

# UNIT I

## Unit I — 20 most important definitions

| # | Term | Definition |
|---|---|---|
| 1 | **Data communication** | The exchange of data (0s and 1s) between two devices via a transmission medium such as a wire cable. |
| 2 | **Protocol** | A set of rules governing data communications — an agreement between the communicating devices. |
| 3 | **Jitter** | Variation in the packet arrival time; uneven delay in delivering audio or video packets. |
| 4 | **Network** | The interconnection of a set of devices capable of communication. |
| 5 | **Link** | A communications pathway that transfers data from one device to another. |
| 6 | **Physical topology** | The geometric representation of the relationship of all links and nodes to one another. |
| 7 | **Mesh topology** | Every device has a dedicated point-to-point link with every other device. |
| 8 | **Star topology** | Every device has a dedicated point-to-point link with a central controller (hub). |
| 9 | **Bus topology** | One long backbone cable links all devices; nodes join it by drop lines and taps. |
| 10 | **Ring topology** | Each device links to its neighbour; a signal passes in **one direction** device to device. |
| 11 | **Tree topology** | A variation of the star with a **primary hub** and **secondary hubs**. |
| 12 | **Hybrid topology** | A combination of two or more topologies. |
| 13 | **Internetwork** | Two or more connected networks; a **private internet** if owned by one organisation. |
| 14 | **Protocol layering** | Using a set of protocols to create a hierarchy of rules for handling a difficult task. |
| 15 | **OSI model** | An ISO standard, seven separate but related layers, for understanding and designing network architecture. |
| 16 | **TCP/IP suite** | A protocol suite developed **prior to** the OSI model; 5 layers (originally 4). |
| 17 | **Socket** | A communication endpoint identified by a **socket address** (IP address + port number). |
| 18 | **HTTP** | A protocol used mainly to access data on the World Wide Web; TCP **port 80**. |
| 19 | **FTP** | The standard mechanism provided by TCP/IP for copying a file from one host to another. |
| 20 | **DNS** | An Internet service that translates domain names into IP addresses. |
| — | **SNMP** | A framework for managing devices in an Internet using the TCP/IP protocol suite. |
| — | **SMTP** | The Internet standard protocol for transferring e-mail messages between mail systems. |
| — | **MIME** | Multipurpose Internet Mail Extensions — lets e-mail carry non-text content. |
| — | **MIB / SMI** | MIB names managed objects and defines their types; SMI defines the rules for naming, typing and encoding them. |

## Unit I — 15 important differences

| # | Compare | The one-line answer |
|---|---|---|
| 1 | Simplex vs half-duplex | Simplex is unidirectional; half-duplex allows both but **not at the same time**. |
| 2 | Half-duplex vs full-duplex | Half-duplex alternates; full-duplex is **simultaneous**, sharing/dividing the channel. |
| 3 | Point-to-point vs multipoint | Point-to-point is a **dedicated** link for **two** devices; multipoint is **more than two** sharing one link. |
| 4 | LAN vs WAN | LAN: limited size, connects **hosts**, privately owned. WAN: wide span, connects **connecting devices**, **leased**. |
| 5 | OSI vs TCP/IP | 7 layers vs 5 (originally 4); OSI is a **model**, TCP/IP is an **implementable suite**. |
| 6 | Active vs passive hub | Active hub = **repeater, regenerates the signal**. Passive hub = **physical connection only**. |
| 7 | Mesh vs star | Mesh: $n(n-1)/2$ links, $n-1$ ports, robust, private, costly. Star: $n$ links, 1 port, cheap, hub is a single point of failure. |
| 8 | Bus vs ring | Bus: one backbone, **shared**, a break stops everything. Ring: closed loop, **unidirectional**, a break disables the network (dual ring fixes it). |
| 9 | HTTP vs FTP | HTTP: **one** connection, **port 80**. FTP: **two** connections, **ports 20 and 21**. |
| 10 | HTTP vs SMTP | HTTP messages are read by **programs** and delivered **immediately**; SMTP messages are read by **humans** and are **stored** then delivered. |
| 11 | SMTP vs POP3/IMAP | SMTP is the **MTA** (transfers mail); POP3 and IMAP are **MAAs** (access the mailbox). |
| 12 | Primary vs secondary DNS server | Primary **creates, maintains and updates** the zone file; secondary **transfers and stores** it and never updates it. |
| 13 | Recursive vs iterative resolution | Recursive: the server returns the **final answer**. Iterative: each server returns a **referral**. |
| 14 | SNMP vs SMI vs MIB | SNMP = **packet format and operations**; SMI = **naming and typing rules**; MIB = **the named objects and their types**. |
| 15 | Programming vs network management | **Syntax → SMI; declaration/definition → MIB; coding → SNMP.** |

## Unit I — 15 important facts

1. A data communication system has **five** components.
2. Effectiveness depends on **four** characteristics: delivery, accuracy, timeliness, jitter.
3. **Unicode uses 32 bits**; ASCII is the **first 127 characters** of Unicode and is also called **Basic Latin**.
4. An image is a **matrix of pixels**; four gray levels need a **2-bit** pattern; colour uses **RGB** or **YCM**.
5. Audio is **continuous, not discrete**; video may be continuous or a **combination of discrete images**.
6. In **full-duplex** the channel capacity must be **divided or shared** between the two directions.
7. Mesh for $n=5$: **10 links**, **4 I/O ports per device**.
8. In a bus, a **tap punctures the sheathing** to contact the metallic core; the **limit on taps exists because of signal reflection**.
9. A **primary hub is active and regenerates the signal** (long distances); a **passive hub** only provides a physical connection.
10. Only **the two end systems** use the transport layer; intermediate routers use **only the first three layers**.
11. HTTP 1.1 specifies a **persistent connection by default**; HTTP messages have **four sections**.
12. FTP has **three components on the client** and **two on the server**; the control connection uses **port 21**, the data connection **port 20**.
13. SMTP clients and servers have **two main components**: a **user agent** (prepares the message, encloses it in an envelope) and a **mail transfer agent** (transfers mail across the Internet).
14. The DNS tree can have only **128 levels (0 to 127)**, and a label is a maximum of **63 characters**.
15. DNS uses **UDP or TCP on well-known port 53**; the notes' generic domain section allows **14** first-level labels.

## Unit I — 10 diagrams to memorise

| # | Diagram | Minimum labels needed |
|---|---|---|
| 1 | **OSI seven layers** | All 7 layer names + "network support (1–3)", "user support (5–7)", "transport links them" |
| 2 | **OSI vs TCP/IP mapping** | 7 → 5; 7/6/5 → Application; 4 → Transport; 3 → Internet; 2/1 → Host-to-network |
| 3 | **Encapsulation / decapsulation** | data → segment → packet → frame → bits, and the reverse |
| 4 | **Mesh** | 5 nodes, 10 links, formula $n(n-1)/2$ |
| 5 | **Star** | Central hub, $n$ links, 1 I/O port, no direct device-to-device traffic |
| 6 | **Bus** | Backbone, drop line, tap, signal source, receivers |
| 7 | **Ring** | Nodes with repeaters, one-directional flow, break disables the network |
| 8 | **Tree** | Primary hub (active/repeater), secondary hub (active or passive), nodes |
| 9 | **HTTP request/response** | Request line = method/URL/version; status line = version/code/phrase; four sections |
| 10 | **DNS resolution sequence** | Host → Resolver → Local → Root → TLD → Authoritative → back to host |

## Unit I — 10 protocols and their purposes

| Protocol | Purpose | Port |
|---|---|---|
| **HTTP** | Accessing data on the **World Wide Web** | 80 |
| **FTP** | **Copying a file** from one host to another | 20, 21 |
| **SMTP** | **Transferring e-mail** between mail systems | — |
| **POP3** | **Retrieving mail** from the server (MAA) | — |
| **IMAP4** | **Accessing mail on the server** with richer support (MAA) | — |
| **MIME** | Extending the mail **format** for non-text content | — |
| **DNS** | Translating **domain names to IP addresses** | 53 |
| **SNMP** | **Monitoring and maintaining** devices in an Internet | — |
| **TCP** | **Reliable, connection-oriented, byte-stream** delivery | — |
| **UDP** | **Process-to-process** delivery with **minimum overhead** | — |
| **SCTP** | Reliable **and** message-oriented, with **multistreaming and multihoming** | — |
| **IP** | **Source-to-destination** delivery with **logical addressing and routing** | — |
| **ARP / RARP / ICMP / IGMP** | The four protocols supporting IP at the network layer | — |

---
---

# UNIT II

## Unit II — 20 most important definitions

| # | Term | Definition |
|---|---|---|
| 1 | **Transport layer** | The layer **between the application and network layers**, providing **process-to-process** communication. |
| 2 | **Logical connection** | An **imaginary direct connection** the two application layers assume exists, however far apart they are. |
| 3 | **Process** | An **application-layer entity (running program)** that uses the transport layer. |
| 4 | **Port number** | A **16-bit integer (0–65,535)** giving end-to-end addresses and enabling multiplexing/demultiplexing. |
| 5 | **Socket address** | **IP address + port number**; it defines a process uniquely. |
| 6 | **Encapsulation** | The sender's transport layer **adds the transport-layer header** to the message. |
| 7 | **Decapsulation** | The receiver's transport layer **drops the header** and delivers the message to the process. |
| 8 | **Multiplexing** | Accepting items from **more than one source** (**many to one**); done at the source. |
| 9 | **Demultiplexing** | Delivering items to **more than one source** (**one to many**); done at the destination. |
| 10 | **Error control** | Detecting corruption, resending loss, discarding duplicates, buffering out-of-order packets. |
| 11 | **User datagram** | A **UDP packet** with a fixed **8-byte** header. |
| 12 | **Segment** | TCP's unit: a header of **20 to 60 bytes** plus application data. |
| 13 | **Stream delivery** | TCP delivers an **imaginary tube of bytes**; there are **no message boundaries**. |
| 14 | **Three-way handshake** | Connection establishment: **SYN → SYN+ACK → ACK**. |
| 15 | **Half-close** | One end stops sending while still receiving; e.g. sending data to be sorted. |
| 16 | **Congestion window (cwnd)** | The variable that limits segments in flight according to **network congestion**. |
| 17 | **Receive window (rwnd)** | The receiver's advertised **free buffer space**, in bytes. |
| 18 | **Association** | SCTP's name for a connection, emphasising **multihoming**. |
| 19 | **TSN / SI / SSN** | **Transmission Sequence Number** (chunk, association-wide) / **Stream Identifier** (which stream) / **Stream Sequence Number** (which chunk within the stream). |
| 20 | **Quality of Service** | Mechanisms that give **different levels of service to different types of traffic** sharing the same resources. |
| — | **Multistreaming** | Several streams inside one association; a **blocked** stream does not stall the others. |
| — | **Multihoming** | Multiple IP addresses per end, so another interface can be used **without interruption** if a path fails. |
| — | **Slow start** | Congestion window grows **exponentially**: `cwnd = cwnd + 1` per ACK. |
| — | **Congestion avoidance** | Window grows **additively**: `cwnd = cwnd + 1/cwnd` per ACK. |
| — | **DECbit** | A router-set **header bit** telling the source to **decrease** its rate. |
| — | **RED** | A queue-management algorithm that **drops or marks** packets based on the **average queue size**. |

## Unit II — 15 important differences

| # | Compare | The one-line answer |
|---|---|---|
| 1 | UDP vs TCP — reliability | Unreliable vs **reliable** (checksum, retransmission, ACKs, timers). |
| 2 | UDP vs TCP — connection | **Connectionless** vs **connection-oriented** (3-way handshake). |
| 3 | UDP vs TCP — header | **8 bytes** vs **20–60 bytes**. |
| 4 | UDP vs TCP — service style | **Message** vs **byte stream**. |
| 5 | UDP vs TCP — flow/congestion control | **Neither** vs **both**. |
| 6 | UDP vs TCP — multicast | UDP **yes**, TCP **no**. |
| 7 | Multiplexing vs demultiplexing | **Many to one** at the source vs **one to many** at the destination. |
| 8 | Flow control vs congestion control | Protects the **receiver (rwnd)** vs the **network (cwnd)**. |
| 9 | Slow start vs congestion avoidance | **Exponential** vs **additive**; stopped by **ssthresh**. |
| 10 | Connectionless vs connection-oriented | No setup, independent packets vs **logical path established first**. |
| 11 | TCP vs SCTP — service style | **Byte stream** vs **message-oriented**. |
| 12 | TCP vs SCTP — streams | One stream vs **multistreaming** (no cross-stream head-of-line blocking). |
| 13 | TCP vs SCTP — addressing | Single path vs **multihoming** with multiple IP addresses. |
| 14 | TCP vs SCTP — setup | **3-way** handshake vs **4-way** handshake with a **cookie**. |
| 15 | TCP vs SCTP — checksum | **16-bit** vs **32-bit CRC-32**. |
| — | DECbit vs RED | A **feedback bit** set when the queue is full vs an **early drop/mark** algorithm using the **average queue size**. |

## Unit II — 15 important facts

1. Only the **two end systems** use the transport layer; **intermediate routers use only the first three layers**.
2. Port numbers are **16 bits, 0 to 65,535**; the destination IP address defines the **host**, the port number defines the **process**.
3. An **ephemeral port** is recommended to be **greater than 1023**; the daytime client example uses **52,000** and the daytime server uses **13**.
4. IANA ranges: **well-known 0–1023 (ICANN controlled)**, **registered 1024–49,151**, **dynamic 49,152–65,535**.
5. **Encapsulation**: data → segment (transport header) → packet (IP header) → frame (header **and trailer**) → bits.
6. **Error control** duties: discard corrupted, resend lost, discard duplicates, buffer out-of-order.
7. If the header allows **$m$ bits** for the sequence number, the range is **0 to $2^m-1$**.
8. **UDP length covers header + data**; max UDP application message is **65,507 bytes**; checksum is **optional** in UDP and **mandatory** in TCP.
9. **TCP header** = source port, destination port, sequence number, acknowledgment number, header length, control, window size, checksum, urgent pointer, options (**up to 40 bytes**).
10. The **acknowledgment number is cumulative** and the sequence number refers to the **first byte of data** in the segment.
11. **SYN consumes 1** sequence number, **SYN+ACK consumes 1**, an **ACK with no data consumes 0**; a **FIN with no data consumes 1**.
12. Only the **first and third** handshake segments matter for the state machine: client **SYN-SENT**, server **SYN-RCVD**, then both **ESTABLISHED**.
13. **Actual window = min(rwnd, cwnd)** — rwnd protects the **receiver**, cwnd protects the **network**.
14. In SCTP, **only DATA chunks consume TSNs** and **only DATA chunks are acknowledged**; control chunks are acknowledged by other control chunks.
15. SCTP general header = source port, destination port, **32-bit verification tag**, **32-bit CRC-32 checksum**; **control chunks come before data chunks**.

## Unit II — 10 diagrams to memorise

| # | Diagram | Minimum labels needed |
|---|---|---|
| 1 | **Transport-layer logical connection** | End system 1, intermediate router (**3 layers only**), end system 2, logical connection |
| 2 | **Port number ranges** | 0–1023 well-known, 1024–49,151 registered, 49,152–65,535 dynamic |
| 3 | **Socket address** | Client IP + port, server IP + port, "both ends needed" |
| 4 | **Encapsulation / decapsulation** | Data → Segment → Packet → Frame → Bits, and the reverse |
| 5 | **Multiplexing / demultiplexing** | Many processes → one link; one link → correct process by **port number** |
| 6 | **Error control** | Corrupt → discard; loss → timer → resend; duplicate → discard; out-of-order → buffer |
| 7 | **UDP header** | Source port, destination port, length, checksum — all **16 bits**; total **8 bytes** |
| 8 | **TCP segment** | All ten fields with sizes, plus the data |
| 9 | **3-way handshake + termination** | SYN/SYN+ACK/ACK and FIN/ACK/FIN+ACK/ACK with sequence-number consumption |
| 10 | **Congestion control** | Slow start (exponential) → ssthresh → congestion avoidance (additive) → loss → fast recovery |
| — | **SCTP multistreaming** | Association with streams 0, 1, 2; stream 1 **blocked**, others still delivering |
| — | **SCTP multihoming** | 2 client IPs × 2 server IPs = 4 possible pairs; **only one pair used normally** |

## Important TCP / UDP / SCTP facts

- **TCP** is byte-stream; **UDP** and **SCTP** are message-oriented.
- **TCP** and **SCTP** are reliable and connection-oriented; **UDP** is neither.
- **Only SCTP** has multistreaming and multihoming.
- **Only UDP** supports multicast.
- UDP's **only** error control is the checksum; TCP's checksum is **mandatory** and uses protocol field **6** in the pseudoheader.
- SCTP's **cookie** in INIT ACK lets a **stateless** server complete the four-way handshake.

## Unit I — Important port numbers

| Port | Service |
|---|---|
| **13** | Daytime **server** (well-known example in the notes) |
| **20** | FTP **data** connection |
| **21** | FTP **control** connection |
| **23** | TELNET *(additional reference; the PDF's TELNET slide wrongly says 80)* |
| **25** | SMTP *(additional reference)* |
| **53** | **DNS** (over UDP or TCP) |
| **80** | **HTTP** |
| **110 / 143** | POP3 / IMAP *(additional reference)* |
| **52,000** | Daytime **client** **ephemeral** example (inside the dynamic range) |
| **161 / 162** | SNMP *(additional reference)* |

## Unit I — Important formulas

$$
\text{Mesh links}=\frac{n(n-1)}{2} \qquad \text{Mesh I/O ports per device}=n-1
$$

$$
\text{Star links}=n \qquad \text{Star I/O ports per device}=1
$$

$$
\text{Send window}=\min(\text{rwnd},\ \text{cwnd})
$$

$$
\text{Slow start:}\quad \text{cwnd}=\text{cwnd}+1 \qquad \text{Congestion avoidance:}\quad \text{cwnd}=\text{cwnd}+\frac{1}{\text{cwnd}}
$$

$$
\text{Sequence number range}=0 \ldots (2^{m}-1)
$$

$$
\text{Maximum UDP application data}=65{,}535-8-20=65{,}507\ \text{bytes}
$$

---
---

## Final rapid revision checklist

Tick these in the last hour. If any box is unticked, revise that item.

### I know the numbers
- [ ] Mesh for 5 devices → **10 links, 4 ports**
- [ ] Star for *n* devices → **n links, 1 port**
- [ ] Port space **0–65,535**, 16 bits
- [ ] Well-known **0–1023**, registered **1024–49,151**, dynamic **49,152–65,535**
- [ ] UDP header **8 bytes**, TCP header **20–60 bytes**
- [ ] Max UDP data **65,507 bytes**
- [ ] DNS label max **63 characters**, tree **128 levels (0–127)**, generic TLDs allow **14** labels
- [ ] File example **2000 pages, checkpoint every 100, resend 501–523**

### I know the ports
- [ ] HTTP **80**, FTP **20 + 21**, DNS **53**, daytime server **13**, daytime client **52,000**

### I can draw
- [ ] OSI seven layers  [ ] OSI vs TCP/IP  [ ] Encapsulation/decapsulation
- [ ] Mesh  [ ] Star  [ ] Bus  [ ] Ring  [ ] Tree
- [ ] HTTP message sections  [ ] DNS resolution sequence  [ ] E-mail workflow
- [ ] UDP header  [ ] TCP segment  [ ] 3-way handshake  [ ] Termination  [ ] Half-close
- [ ] cwnd slow start vs congestion avoidance  [ ] SCTP multistreaming/multihoming

### I can state the key lines
- [ ] "Only the two end systems use the transport layer; all intermediate routers use only the first three layers."
- [ ] "The cwnd and rwnd variables together define the size of the send window… the actual size of the window is the minimum of these two."
- [ ] "Port numbers provide end-to-end addresses at the transport layer… just as IP addresses do at the network layer."
- [ ] "HTTP functions as a combination of FTP and SMTP."
- [ ] "The application layer enables the user, whether human or software, to access the network."
- [ ] "A SYN segment cannot carry data, but it consumes one sequence number."
- [ ] "In SCTP, only DATA chunks consume TSNs; DATA chunks are the only chunks that are acknowledged."

### I know what is NOT in the PDF
- [ ] **DECbit, RED and QoS** are outline-only in the Unit 2 notes — revise from [[CS3591_Units_1_and_2_Study_Material#13. DECbit]], [[CS3591_Units_1_and_2_Study_Material#14. RED - Random Early Detection]] and [[CS3591_Units_1_and_2_Study_Material#16. Quality of Service (QoS)]]
- [ ] **Detailed socket**, **flow-control mechanism** and **error-control mechanism** are also thin in the source
