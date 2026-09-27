---
tags:
  - CS3591
  - computer-networks
  - 2-mark
aliases:
  - 2 Mark Questions
---

# 2-Mark / Short-Answer Revision

> [!TIP] The 2-mark formula
> **One precise sentence.** Define the term, then add the single most distinguishing fact (a number, a port, a formula, or a "unlike X" clause). Anything longer wastes time.

**Related:** [[CS3591_Units_1_and_2_Study_Material]] · [[07_Formulas_and_Port_Numbers]]

---

# UNIT I — 2-Mark Questions

## Unit I — Definitions

| # | Question | Answer |
|---|---|---|
| 1 | What is data communication? | The exchange of data (in the form of 0s and 1s) between two devices via a transmission medium such as a wire cable. |
| 2 | What is a protocol? | A set of rules that govern data communications; an agreement between the communicating devices. |
| 3 | What is jitter? | The variation in the packet arrival time — the uneven delay in the delivery of audio or video packets. |
| 4 | What is a network? | The interconnection of a set of devices capable of communication. |
| 5 | What is a link? | A communications pathway that transfers data from one device to another. |
| 6 | What is physical topology? | The way a network is laid out physically — the geometric representation of the relationship of all links and nodes to one another. |
| 7 | What is a drop line? | A connection running between the device and the main cable in a bus topology. |
| 8 | What is a tap? | A connector that splices into the main cable or punctures its sheathing to create a contact with the metallic core. |
| 9 | What is a backbone? | The single long cable in a bus topology that links all the devices in the network. |
| 10 | What is an internetwork? | Two or more connected networks; called a **private internet** (lowercase i) when owned by one organisation. |
| 11 | What is an open system? | A set of protocols that allows any two different systems to communicate regardless of their underlying architecture. |
| 12 | What is a socket? | An endpoint of a communication, identified by a socket address (IP address + port number). |
| 13 | What is MIME? | Multipurpose Internet Mail Extensions — the format extension that lets e-mail carry non-text content and defines content-transfer-encoding. |
| 14 | What is MIB? | Management Information Base — names the objects of a managed entity, defines their types and relationships; metadata only, without values. |
| 15 | What is SMI? | Structure of Management Information — the general rules for naming objects, defining object types (range and length) and showing how to encode objects and values. |
| 16 | What is an FQDN? | A fully qualified domain name — a label terminated by a null string, containing all labels from the most specific node up to the root. |
| 17 | What is a zone in DNS? | What a DNS server is **responsible for, or has authority over**. |
| 18 | What is a resolver? | The DNS client that maps a name to an address (or an address to a name). |

## Full forms

| # | Question | Answer |
|---|---|---|
| 19 | Expand OSI. | **Open Systems Interconnection** — an ISO standard model, first introduced in the late 1970s. |
| 20 | Expand HTTP. | **Hypertext Transfer Protocol** — used mainly to access data on the World Wide Web. |
| 21 | Expand FTP. | **File Transfer Protocol** — the standard mechanism provided by TCP/IP for copying a file from one host to another. |
| 22 | Expand SMTP. | **Simple Mail Transfer Protocol** — the Internet standard protocol for transferring e-mail between mail systems. |
| 23 | Expand POP3. | **Post Office Protocol version 3** — a message access agent. |
| 24 | Expand IMAP. | **Internet Message Access Protocol** (version 4) — a message access agent. |
| 25 | Expand DNS. | **Domain Name System** — an Internet service that translates domain names into IP addresses. |
| 26 | Expand SNMP. | **Simple Network Management Protocol** — a framework for managing devices in an Internet using the TCP/IP protocol suite. |
| 27 | Expand LAN / MAN / WAN. | **Local Area Network** / **Metropolitan Area Network** / **Wide Area Network**. |
| 28 | Expand ASCII. | **American Standard Code for Information Interchange** — the first 127 characters in Unicode, also called Basic Latin. |
| 29 | Expand ARP / RARP / ICMP / IGMP. | **Address Resolution / Reverse Address Resolution / Internet Control Message / Internet Group Management** protocols — the four protocols that support IP at the network layer. |
| 30 | Expand TFTP. | **Trivial File Transfer Protocol** — includes its own flow and error control, so it can easily use UDP. |

## Unit I — Differences (one line each)

| # | Question | Answer |
|---|---|---|
| 31 | Simplex vs half-duplex? | Simplex is **unidirectional** (only one device transmits); half-duplex allows both to transmit and receive but **not at the same time**. |
| 32 | Half-duplex vs full-duplex? | Half-duplex alternates between the two devices; full-duplex allows **simultaneous** transmission, sharing or dividing the channel capacity. |
| 33 | Point-to-point vs multipoint? | Point-to-point has a **dedicated** link for exactly **two** devices; multipoint has **more than two** devices **sharing** a single link. |
| 34 | LAN vs WAN? | A LAN is **limited in size** and interconnects **hosts**, and is **privately owned**; a WAN spans a **town to the world**, interconnects **connecting devices**, and is normally **leased from communication companies**. |
| 35 | OSI vs TCP/IP? | OSI is a **7-layer ISO reference model**; TCP/IP is a **5-layer (originally 4) practical protocol suite** whose top three OSI layers merge into its application layer. |
| 36 | HTTP vs FTP? | HTTP uses **one** TCP connection on **port 80**; FTP uses **two** connections — a control connection on **21** and a data connection on **20**. |
| 37 | SMTP vs POP3/IMAP? | SMTP is the **Message Transfer Agent** that moves mail; POP3 and IMAP are **Message Access Agents** that retrieve it. |
| 38 | Active vs passive hub? | An **active** hub is a **repeater** that **regenerates** the signal; a **passive hub** only provides a **physical connection**. |
| 39 | Primary vs secondary DNS server? | The **primary** creates, maintains and updates the zone file from a local disk file; the **secondary** transfers the information from another server and **neither creates nor updates** it. |
| 40 | Recursive vs iterative resolution? | In **recursive** resolution the server obtains the full answer and returns it; in **iterative** resolution each server returns a **referral** to a closer server. |

## Protocols and their purposes

| # | Question | Answer |
|---|---|---|
| 41 | What does TCP do? | Provides a **reliable, connection-oriented, byte-stream** service with flow control, error control and congestion control. |
| 42 | What does UDP do? | Provides **process-to-process** delivery over IP with **very little overhead and fast delivery**, but no reliability. |
| 43 | What does IP do? | Provides **source-to-destination** delivery of packets, with **logical addressing** and **routing**. |
| 44 | What port does HTTP use? | **Well-known port 80**, over TCP. |
| 45 | What ports does FTP use? | **21 for the control connection** and **20 for the data connection**. |
| 46 | What port does DNS use? | **Well-known port 53**, over **UDP or TCP**. |
| 47 | What are the three transport-layer protocols? | **UDP** (connectionless, unreliable), **TCP** (connection-oriented, reliable) and **SCTP** (combines the features of UDP and TCP). |
| 48 | Which five protocols define TCP/IP management? | **SNMP, SMI and MIB** cooperate, with SMTP/DNS also part of the application layer. *(Exact PDF answer: "management on the Internet is done through the cooperation of three protocols: SNMP, SMI, and MIB.")* |

## Unit I — Port numbers and key numbers

| # | Question | Answer |
|---|---|---|
| 49 | Range of port numbers? | **0 to 65,535**; a port number is **16 bits**. |
| 50 | Well-known port range? | **0 to 1023**, assigned and controlled by **ICANN**. |
| 51 | Registered port range? | **1024 to 49,151**; not controlled by ICANN, only registered to prevent duplication. |
| 52 | Dynamic / private port range? | **49,152 to 65,535**; neither controlled nor registered; used for temporary or private ports. |
| 53 | The four characteristics of data communication? | **Delivery, accuracy, timeliness, jitter.** |
| 54 | Length of a label in DNS? | A maximum of **63 characters**; the root label is a **null string**. |
| 55 | How many levels can the DNS tree have? | Only **128 levels — level 0 (root) to level 127**. |
| 56 | How many labels does the first level of generic domains allow? | **14** possible labels. |
| 57 | What is the maximum file size example in session synchronisation? | A **2000-page** file with a checkpoint every **100 pages**; after a crash at page 523 only pages **501 to 523** need resending. |
| 58 | How many user agents are there in e-mail? | **Two** — the sender's and the receiver's. |

## Key terminology

| # | Question | Answer |
|---|---|---|
| 59 | What are the seven OSI layers? | **Physical, data link, network, transport, session, presentation, application.** |
| 60 | What are the four basic topologies? | **Mesh, star, bus and ring** (the notes add **tree** as a variation of star and **hybrid** as a combination). |
| 61 | What are the three subgroups of the OSI layers? | **Layers 1–3 network support layers**, **layers 5–7 user support layers**, and **layer 4 (transport) linking the two subgroups.** |
| 62 | What are the five layers of TCP/IP? | **Application, transport, network (internet), data link, physical** — originally four: host-to-network, internet, transport, application. |
| 63 | What is encapsulation? | At the sender, the transport layer **adds the transport-layer header** to the message before passing it to the network layer. |
| 64 | What is decapsulation? | At the receiver, the **header is dropped** and the message is delivered to the process, along with the **sender socket address**. |
| 65 | What is the PDU of the data link layer? | A **frame**. |
| 66 | What is the PDU of the network layer? | A **packet** (IP datagram). |
| 67 | What is the PDU of the transport layer? | A **segment** (TCP) or a **user datagram** (UDP). |
| 68 | What is the PDU of the physical layer? | A **bit** — a stream of 0s and 1s with no interpretation. |
| 69 | What are the four status code ranges in HTTP? | **1xx informational, 2xx successful, 3xx redirect, 4xx client error, 5xx server error.** |
| 70 | What are the four HTTP request methods? | **GET, HEAD, PUT, POST.** |
| 71 | What are the four types of HTTP header? | **General, request, response, entity.** |
| 72 | What are the two types of DNS records? | **Question records** (question section) and **resource records** (answer, authoritative and additional sections). |
| 73 | What are the two types of DNS message? | **Query and response** — both have the **same format**. |
| 74 | What are the three sections of the DNS domain name space on the Internet? | **Generic domains, country domains, and the inverse domain.** |
| 75 | What is the three basic idea of SNMP management? | A manager **checks** an agent, a manager **forces** an agent to perform a task, and an agent **warns** the manager of an unusual situation. |
| 76 | What are the five components of a data communication system? | **Message, sender, receiver, transmission medium, protocol.** |
| 77 | What are the three phases of a connection-oriented TCP service? | **Establish the connection, exchange data in both directions, terminate the connection.** |
| 78 | What are the three file types FTP can transfer? | **ASCII file, EBCDIC file, image file.** |
| 79 | What are the three data structures FTP can use? | **File structure** (default), **record structure**, **page structure.** |
| 80 | What are the three FTP transmission modes? | **Stream mode** (default), **block mode**, **compressed mode.** |
| 81 | What are the three things FTP's file transfer means? | **Retrieving** a file, **storing** a file, and **directory listing.** |
| 82 | What is HTTP vs SMTP in one line? | HTTP messages are **interpreted by programs and delivered immediately**; SMTP messages are **read by humans and stored before delivery**. |
| 83 | What does a point-to-point connection reserve? | The **entire capacity of the link** for transmission between the two devices. |
| 84 | What is a hybrid topology? | A **combination of two or more topologies** — the notes' example is a **star backbone with three bus networks**. |

---
---

# UNIT II — 2-Mark Questions

## Unit II — Definitions

| # | Question | Answer |
|---|---|---|
| 1 | What is the transport layer? | The layer **between the application layer and the network layer** that provides **process-to-process communication**. |
| 2 | What is a logical connection? | An **imaginary direct connection** that the two application layers assume exists between them, however far apart they are. |
| 3 | What is a port number? | A **16-bit integer (0–65,535)** that identifies a process and enables multiplexing and demultiplexing. |
| 4 | What is a socket address? | The **combination of an IP address and a port number**; it uniquely identifies a process. |
| 5 | What is a user datagram? | A **UDP packet**, with a **fixed 8-byte header** of four 16-bit fields. |
| 6 | What is a segment? | The unit TCP creates by grouping a number of stream bytes, with a header of **20 to 60 bytes**. |
| 7 | What is an association in SCTP? | The name SCTP uses for a **connection**, chosen to emphasise **multihoming**. |
| 8 | What is a pseudoheader? | Part of the **IP packet header** used for checksum calculation, **with some fields filled with 0s**; it is not part of the UDP or TCP header. |
| 9 | What is TSN? | **Transmission Sequence Number** — numbers the data chunks in SCTP, playing a role **analogous to the TCP sequence number**. |
| 10 | What is SI? | **Stream Identifier** — a **16-bit number starting from 0** that tells which stream a data chunk belongs to. |
| 11 | What is SSN? | **Stream Sequence Number** — identifies a **data chunk within a stream**, so it is delivered in the proper order. |
| 12 | What is the verification tag? | A **32-bit field** in the SCTP general header that **matches a packet to an association** and prevents a packet from a previous association being mistaken for one in this association. |
| 13 | What is an ISN? | **Initial Sequence Number** — the **randomly generated** first sequence number a side chooses and sends in its SYN. |
| 14 | What is congestion? | A situation in which the **load on the network** exceeds **the capacity of the network**. |
| 15 | What is congestion control? | The mechanisms and techniques that **control congestion and keep the load below the capacity**. |
| 16 | What is QoS? | A set of mechanisms that provide a **different level of service to different types of traffic** sharing the same network resources. |

## Unit II — Differences (one line each)

| # | Question | Answer |
|---|---|---|
| 17 | UDP vs TCP — reliability? | UDP is **unreliable** (checksum only); TCP is **reliable** (checksum, retransmission, cumulative and selective ACKs, timers). |
| 18 | UDP vs TCP — connection? | UDP is **connectionless**; TCP is **connection-oriented** and needs a **3-way handshake**. |
| 19 | UDP vs TCP — header size? | **8 bytes** vs **20 to 60 bytes**. |
| 20 | UDP vs TCP — service style? | UDP is **message-oriented**; TCP is **byte-stream oriented** with no message boundaries. |
| 21 | Multiplexing vs demultiplexing? | Multiplexing **accepts items from more than one source (many to one)**; demultiplexing **delivers items to more than one source (one to many)**. |
| 22 | Multicast vs unicast? | **Multicast** sends to many receivers who join a group; it is **embedded in UDP software but not in TCP software**. |
| 23 | Flow control vs congestion control? | Flow control protects the **receiver (rwnd)**; congestion control protects the **network (cwnd)**; the actual window is **min(rwnd, cwnd)**. |
| 24 | Slow start vs congestion avoidance? | Slow start grows **exponentially** with `cwnd = cwnd + 1` per ACK; congestion avoidance grows **additively** with `cwnd = cwnd + 1/cwnd` per ACK. |
| 25 | TCP vs SCTP — service style? | TCP is **byte-stream oriented**; SCTP is **message-oriented**, like UDP. |
| 26 | TCP vs SCTP — streams? | TCP has a **single byte stream**; SCTP has **multistreaming**, so a blocked stream does not stall the others. |
| 27 | TCP vs SCTP — checksum? | Both use 16 bits, but SCTP uses a **32-bit CRC-32** checksum. |
| 28 | Connection-oriented vs connectionless? | In a connectionless service packets are sent **without any connection establishment**; in a connection-oriented service the client and server **first establish a connection**. |
| 29 | Retransmission vs duplicate discard? | Retransmission is the **sender's** action on timer expiry; duplicate discard is the **receiver's** action when the same sequence number arrives twice. |
| 30 | Selective vs cumulative acknowledgment? | **Cumulative** confirms everything up to the next byte expected; **selective** (SACK) reports the specific blocks actually received. |

## Unit II — Port numbers and key numbers

| # | Question | Answer |
|---|---|---|
| 31 | UDP header size? | **8 bytes**, made of **four fields of 2 bytes each**. |
| 32 | UDP length field? | **16 bits**, giving the **total length of the user datagram (header + data)**; theoretically 0–65,535 bytes. |
| 33 | Maximum UDP message size? | **65,507 bytes** = 65,535 − 8 (UDP header) − 20 (IP header). |
| 34 | TCP header size? | **20 to 60 bytes** — 20 with no options, up to 60 with options. |
| 35 | TCP sequence number size? | **32 bits** — the number assigned to the **first data byte** of the segment. |
| 36 | TCP acknowledgment number size? | **32 bits** — the **next byte expected**; **cumulative**. |
| 37 | TCP window size field? | **16 bits**, giving the window size **in bytes** (rwnd). |
| 38 | TCP checksum size? | **16 bits**, and **mandatory**; the pseudoheader's **protocol field is 6**. |
| 39 | SCTP verification tag size? | **32 bits**, repeated in every packet during the association. |
| 40 | SCTP checksum size? | **32 bits (CRC-32)**, increased from the 16 bits used in UDP, TCP and IP. |
| 41 | SCTP SI size? | **16 bits, starting from 0**. |
| 42 | SCTP chunk type field? | Can define up to **256 types of chunks**; only a few are defined, the rest are reserved. |
| 43 | FTP ports? | **20 (data)** and **21 (control)**; HTTP is **80**; DNS is **53**. |
| 44 | Sequence numbers consumed by SYN / SYN+ACK / ACK? | **1 / 1 / 0** respectively. |
| 45 | Sequence numbers consumed by FIN / FIN+ACK? | **1 each** if they carry no data. |

## Key terminology and procedures

| # | Question | Answer |
|---|---|---|
| 46 | What is the three-way handshake? | Connection establishment in TCP: **SYN → SYN+ACK → ACK**. |
| 47 | What is half-close? | One end **stops sending data while still receiving data**; e.g. a client that has sent all the data to be sorted closes only the client-to-server direction. |
| 48 | What is a control connection in FTP? | The connection between the **control processes** on **port 21**, maintained for the **entire interactive session**. |
| 49 | What is a data connection in FTP? | The connection between the **data transfer processes** on **port 20**, **opened and closed for each file transferred**. |
| 50 | What is persistent HTTP? | The server **leaves the connection open** for more requests after sending a response; it closes on a **client request** or on **time-out**. Default in **HTTP 1.1**. |
| 51 | What is a block header in FTP block mode? | A **3-byte header** — the first byte is the **block descriptor**, the next two bytes give the **size of the block in bytes**. |
| 52 | What are the four responsibilities of transport-layer error control? | **Detect and discard corrupted packets**; **keep track of lost packets and resend them**; **recognise duplicates and discard them**; **buffer out-of-order packets**. |
| 53 | What is the sequence-number range for *m* bits? | **0 to $2^{m}-1$**. |
| 54 | What is the four-way handshake in SCTP? | **INIT → INIT+ACK → COOKIE ECHO → COOKIE ACK**. |
| 55 | Which SCTP chunks may carry data? | **COOKIE ECHO** and **COOKIE ACK** may carry data chunks; **no other chunk is allowed** in a packet carrying INIT or INIT ACK. |
| 56 | Which SCTP chunks consume TSNs? | **Only DATA chunks**, and DATA chunks are the **only** chunks that are acknowledged. |
| 57 | What is multihoming? | An SCTP association allows **multiple IP addresses for each end**, so another interface can be used **without interruption** if one path fails. |
| 58 | What is multistreaming? | Multiple **streams inside one association**; if one stream is **blocked**, the other streams can still deliver their data. |
| 59 | What is slow-start threshold (ssthresh)? | The value at which, when the window size in bytes **reaches** it, **slow start stops** and the next phase begins. |
| 60 | What is fast recovery? | On a loss detected by **three duplicate ACKs**, the sender **halves** the window and continues in congestion avoidance instead of restarting slow start. |
| 61 | What is DECbit? | A **single bit** set by a router in a packet header when its queue is full, telling the **source to decrease** its rate. |
| 62 | What is RED? | **Random Early Detection** — a queue-management algorithm that uses the **average queue size** to **drop or mark** packets **before** the queue overflows. |
| 63 | What are the RED thresholds? | **min_th** (below it, no drops), **max_th** (above it, all packets dropped/marked), and probability **p** rising linearly between them. |
| 64 | What is the QoS parameter list? | **Bandwidth, delay, jitter, reliability (loss) and burstiness.** |
| 65 | What is a TFTP? | **Trivial File Transfer Protocol** — it includes its own **flow and error control**, so it can easily use UDP. |
| 66 | What is the actual send window formula? | **min(rwnd, cwnd)**. |
| 67 | What is the slow-start update rule? | **cwnd = cwnd + 1** when an ACK arrives. |
| 68 | What is the congestion-avoidance update rule? | **cwnd = cwnd + 1/cwnd** when an ACK arrives. |

---
---

## Fastest-possible recall: the eight numbers

| Number | What it is |
|---|---|
| **0 – 65,535** | Port number space (16 bits) |
| **0 – 1023** | Well-known ports (ICANN controlled) |
| **1024 – 49,151** | Registered ports |
| **49,152 – 65,535** | Dynamic / private ports |
| **8 bytes** | UDP header (4 × 16 bits) |
| **20 to 60 bytes** | TCP header |
| **65,507 bytes** | Maximum UDP application data (65,535 − 8 − 20) |
| **63 characters** | Maximum DNS label length |
