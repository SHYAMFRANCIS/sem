---
tags:
  - CS3591
  - computer-networks
  - unit-1
  - unit-2
  - exam-notes
  - complete-notes
  - index
  - 15-mark
  - question-bank
  - diagrams
  - mermaid
  - comparison-tables
  - 2-mark
  - revision
  - last-minute
  - formulas
  - port-numbers
  - exam-traps
aliases:
  - CS3591 Complete Notes
  - Computer Networks Units I and II - complete
  - CS3591 Units 1 and 2
  - Computer Networks Units I and II
  - CS3591 Index
---

# CS3591 – Computer Networks

> [!abstract] UNIT I – INTRODUCTION AND APPLICATION LAYER  +  UNIT II – TRANSPORT LAYER
> Complete exam-oriented study material.
> Source: *UNIT 1 INTRODUCTION AND APPLICATION LAYER.pdf* and *UNIT 2 TRANSPORT LAYER.pdf* (Dept. of AI & DS, CS3591, Version 2, 2023-2024).

---

**What's inside this note**

| Part | Contents |
|---|---|
| **PART 1** | [[#UNIT I – INTRODUCTION AND APPLICATION LAYER]] — 14 topics: data communication, networks, physical structures, topologies, categories, protocol layering, OSI, TCP/IP, sockets, HTTP, FTP, e-mail, DNS, SNMP |
| **PART 2** | [[#UNIT II – TRANSPORT LAYER]] — 16 topics: transport layer, ports, socket addresses, encapsulation, multiplexing, error control, UDP, TCP, connection management, flow control, error control, congestion control, DECbit, RED, SCTP, QoS |
| **PART 3** | [[#PART 3 · RANKED POTENTIAL 15-MARK QUESTIONS AND 12 FULL EXAM ANSWERS]] |
| **PART 4** | [[#PART 4 · MASTER COMPUTER NETWORKS DIAGRAMS (53)]] |
| **PART 5** | [[#PART 5 · MASTER COMPARISON TABLES (15)]] |
| **PART 6** | [[#PART 6 · 2-MARK / SHORT-ANSWER REVISION (152 QUESTIONS)]] |
| **PART 7** | [[#PART 7 · LAST-MINUTE REVISION SHEET]] |
| **PART 8** | [[#PART 8 · IMPORTANT FORMULAS, PORT NUMBERS AND EXAM MISTAKES]] |
| **PART 9** | [[#PART 9 · STUDY MAP, SOURCE-GAP REGISTER AND FIGURE MAPPING]] — priority ladders, must-draw list, PDF figure → diagram map, source-gap register, 14-day plan |
> [!NOTE] The 7 split files are still in this folder
> The companion notes `00_Index.md`, `01_15_Mark_Question_Bank.md`, `02_Master_Diagrams.md`, `03_Comparison_Tables.md`, `05_2_Mark_Questions.md`, `06_Last_Minute_Revision.md` and `07_Formulas_and_Port_Numbers.md` remain alongside this file, each holding one part of the material on its own for faster loading. **This note is complete and self-contained** — you never need to open them.


## How to read this file

> [!IMPORTANT] How this material is labelled
> - Plain text = taken from the **PDF notes** of CS3591 (Unit 1 / Unit 2).
> - Text inside a `> **Additional Reference**` callout = standard textbook content, added because the PDF has little or no coverage of that topic. **Never claim it came from the PDF.**
> - The PDFs contain **figures as images**. They have been rebuilt as Mermaid diagrams from the caption and surrounding text. Each diagram is marked with the PDF figure it represents.

> [!TIP] How to maximise marks in a 15-mark answer
> 1. **Definition first** (2 marks) — use the textbook sentence, not your own words.
> 2. **Diagram second** (3 marks) — one clean labelled diagram beats three paragraphs.
> 3. Then: components/fields → working → example → advantages → limitations → applications.
> 4. Finish with a **comparison table** if the topic invites one, and a one-line conclusion.
> 5. Write the **exact terminology** of the notes — *logical connection, port number, socket address, encapsulation, demultiplexing, datagram, segment, cwnd, rwnd, TSN, SI, SSN, MIB, SMI*. Examiners award marks for keyword use.

> [!IMPORTANT] Parts 4–9 restate this material
> Parts 4–9 (master diagrams, comparison tables, 2-mark questions, last-minute revision, formulas) **summarise and tabulate** what Parts 1–3 already teach, and they add a handful of standard reference port numbers and DNS record types. Anything in those parts that is **not** traceable to the PDFs is `Additional Reference`, exactly as it is labelled in Parts 1–2.
> [!WARNING] Three topics have no body text in the Unit 2 PDF
> **DECbit, RED and Quality of Service** appear only in the Unit 2 introductory outline, so those three sections are written almost entirely as `Additional Reference`. The PDF also finishes on a bare *Half-close* figure caption — though a complete *Half-Close* section appears earlier (p21) and is used here. Learn these three topics from this file, not from the PDF.

---

## Table of contents


> [!TIP] **362 entries.** Every link below is a same-note jump — click any line to land on it.
> The 13-section template headings inside each 15-mark answer (`1. Introduction`, `2. Definition`, …) are deliberately omitted to keep this list readable.

- [[#UNIT I – INTRODUCTION AND APPLICATION LAYER]]
  - [[#1. Data Communication]]
    - [[#1.1 Definition]]
    - [[#1.2 The four characteristics]]
    - [[#1.3 Components of a data communication system]]
    - [[#1.4 Data representation]]
    - [[#1.5 Data flow — Simplex, Half-Duplex, Full-Duplex]]
  - [[#2. Computer Networks]]
    - [[#2.1 Definition]]
    - [[#2.2 Network criteria]]
  - [[#3. Physical Structures]]
    - [[#3.1 Links and connections]]
    - [[#3.2 Point-to-point connection]]
    - [[#3.3 Multipoint connection]]
    - [[#3.4 Physical topology]]
  - [[#4. Network Topologies]]
    - [[#4.1 Mesh Topology]]
    - [[#4.2 Star Topology]]
    - [[#4.3 Bus Topology]]
    - [[#4.4 Ring Topology]]
    - [[#4.5 Tree Topology]]
    - [[#4.6 Hybrid Topology]]
    - [[#4.7 Topology Comparison Table]]
  - [[#5. Network Categories]]
    - [[#5.1 Overview]]
    - [[#5.2 Local Area Network (LAN)]]
    - [[#5.3 Wide Area Network (WAN)]]
    - [[#5.4 Metropolitan Area Network (MAN)]]
    - [[#5.5 Internetwork (Internet)]]
    - [[#5.6 LAN vs MAN vs WAN]]
  - [[#6. Protocol Layering]]
    - [[#6.1 Concept]]
    - [[#6.2 Why layering is used]]
    - [[#6.3 Layered communication]]
  - [[#7. OSI Model (15-mark topic)]]
    - [[#7.1 Definition and purpose]]
    - [[#7.2 The seven layers]]
    - [[#7.3 Layer-by-layer functions]]
    - [[#7.4 Encapsulation and decapsulation]]
    - [[#7.5 OSI Layer quick revision table]]
    - [[#7.6 Advantages of the OSI model]]
    - [[#7.7 Limitations of the OSI model]]
  - [[#8. TCP/IP Protocol Suite]]
    - [[#8.1 Architecture]]
    - [[#8.2 Layers and protocols]]
    - [[#8.3 OSI vs TCP/IP comparison]]
  - [[#9. Sockets]]
  - [[#10. HTTP (15-mark topic)]]
    - [[#10.1 Definition]]
    - [[#10.2 Client–server model and architecture]]
    - [[#10.3 HTTP Vs FTP and HTTP Vs SMTP (from the PDF)]]
    - [[#10.4 Format of request and response messages]]
    - [[#10.5 Request line]]
    - [[#10.6 Status line]]
    - [[#10.7 Headers]]
    - [[#10.8 Persistent and non-persistent connections]]
    - [[#10.9 Request/response sequence (PDF's worked example)]]
    - [[#10.10 HTTP workflow]]
    - [[#10.11 Advantages / limitations / applications]]
  - [[#11. FTP]]
    - [[#11.1 Definition]]
    - [[#11.2 Components]]
    - [[#11.3 Why two connections]]
    - [[#11.4 Control connection — two steps]]
    - [[#11.5 Data connection]]
    - [[#11.6 File transfer operations]]
    - [[#11.7 Advantages / limitations / applications]]
  - [[#12. Electronic Mail]]
    - [[#12.1 Introduction]]
    - [[#12.2 Architecture and components]]
    - [[#12.3 The four architectural scenarios (from the PDF)]]
    - [[#12.4 What is mail?]]
    - [[#12.5 User agents]]
    - [[#12.6 Push versus pull]]
    - [[#12.7 The four protocols: SMTP, POP3, IMAP, MIME]]
    - [[#12.8 MIME]]
    - [[#12.9 Complete e-mail workflow (sequence diagram)]]
    - [[#12.10 Advantages / limitations / applications]]
  - [[#13. DNS (15-mark topic)]]
    - [[#13.1 Need for DNS]]
    - [[#13.2 The PDF's six-step example]]
    - [[#13.3 Flat vs hierarchical name space]]
    - [[#13.4 Domain name space]]
    - [[#13.5 Labels, FQDN, PQDN, domains]]
    - [[#13.6 Distribution of the name space]]
    - [[#13.7 DNS on the Internet]]
    - [[#13.8 Name resolution]]
    - [[#13.9 DNS resolution sequence (iterative)]]
    - [[#13.10 DNS messages]]
    - [[#13.11 DNS advantages / limitations / applications]]
  - [[#14. SNMP]]
    - [[#14.1 Definition and purpose]]
    - [[#14.2 Managers and agents]]
    - [[#14.3 The three components of Internet management: SNMP, SMI, MIB]]
    - [[#14.4 Comparing computer programming and network management]]
    - [[#14.5 SNMP workflow]]
    - [[#14.6 Advantages / limitations / applications]]
- [[#UNIT II – TRANSPORT LAYER]]
  - [[#1. Transport Layer]]
    - [[#1.1 Position in the TCP/IP suite]]
    - [[#1.2 The logical connection]]
    - [[#1.3 Process-to-process communication]]
    - [[#1.4 Transport-layer services]]
    - [[#1.5 Connectionless and connection-oriented services]]
    - [[#1.6 The three transport-layer protocols]]
  - [[#2. Port Numbers]]
    - [[#2.1 Purpose]]
    - [[#2.2 Client and server port numbers]]
    - [[#2.3 IANA port number ranges]]
    - [[#2.4 Well-known ports appearing in these notes]]
  - [[#3. Socket Addresses]]
  - [[#4. Encapsulation and Decapsulation]]
    - [[#4.1 Encapsulation (sender site)]]
    - [[#4.2 Decapsulation (receiver site)]]
    - [[#4.3 The nesting of headers]]
  - [[#5. Multiplexing and Demultiplexing]]
    - [[#5.1 Definitions]]
    - [[#5.2 Multiplexing — many to one]]
    - [[#5.3 Demultiplexing — one to many]]
  - [[#6. Error Control]]
    - [[#6.1 Why error control is needed]]
    - [[#6.2 Sequence numbers]]
    - [[#6.3 Acknowledgment, timer and retransmission]]
    - [[#6.4 Complete error-control workflow]]
    - [[#6.5 The four problems and the mechanism for each]]
  - [[#7. UDP (15-mark topic)]]
    - [[#7.1 Definition]]
    - [[#7.2 Characteristics]]
    - [[#7.3 Datagram format]]
    - [[#7.4 Checksum calculation]]
    - [[#7.5 UDP services]]
    - [[#7.6 Applications of UDP]]
    - [[#7.7 Advantages / limitations]]
  - [[#8. TCP (15-mark topic)]]
    - [[#8.1 Definition]]
    - [[#8.2 TCP services]]
    - [[#8.3 Stream delivery service]]
    - [[#8.4 Sending and receiving buffers]]
    - [[#8.5 Segments]]
    - [[#8.6 Segment format]]
    - [[#8.7 Encapsulation of a TCP segment]]
    - [[#8.8 TCP features — sequence number and acknowledgment number]]
    - [[#8.9 Advantages / limitations / applications]]
  - [[#9. TCP Connection Management (highest-priority topic)]]
    - [[#9.1 Connection-oriented service]]
    - [[#9.2 The states (FSM)]]
    - [[#9.3 Connection establishment — the three-way handshake]]
    - [[#9.4 Data transfer]]
    - [[#9.5 Connection termination — three-way handshaking]]
    - [[#9.6 Half-close]]
  - [[#10. TCP Flow Control]]
    - [[#10.1 Why flow control is needed]]
    - [[#10.2 The receiver buffer and rwnd]]
    - [[#10.3 The sliding window]]
    - [[#10.4 Sender / receiver relationship]]
    - [[#10.5 Flow control in one diagram]]
  - [[#11. TCP Error Control]]
    - [[#11.1 The mechanisms]]
    - [[#11.2 The four problems]]
    - [[#11.3 TCP error-control workflow]]
    - [[#11.4 Retransmission strategies (Additional Reference)]]
  - [[#12. TCP Congestion Control (15-mark topic)]]
    - [[#12.1 Congestion and its cause]]
    - [[#12.2 Congestion policies]]
    - [[#12.3 Slow start — exponential increase]]
    - [[#12.4 Congestion avoidance — additive increase]]
    - [[#12.5 Fast recovery]]
    - [[#12.6 The complete congestion-control picture]]
    - [[#12.7 Flow control vs congestion control]]
  - [[#13. DECbit]]
    - [[#13.1 Purpose]]
    - [[#13.2 How it works]]
    - [[#13.3 Congestion indication and sender response]]
    - [[#13.4 Advantages / limitations]]
  - [[#14. RED - Random Early Detection]]
    - [[#14.1 Purpose]]
    - [[#14.2 Key idea — the average queue size]]
    - [[#14.3 Marking versus dropping]]
    - [[#14.4 Advantages / limitations]]
  - [[#15. SCTP]]
    - [[#15.1 Definition and characteristics]]
    - [[#15.2 SCTP services]]
    - [[#15.3 Three identifiers: TSN, SI, SSN]]
    - [[#15.4 Multistreaming]]
    - [[#15.5 Multihoming]]
    - [[#15.6 Packet format]]
    - [[#15.7 Association establishment — the four-way handshake]]
  - [[#16. Quality of Service (QoS)]]
    - [[#16.1 Definition and need]]
    - [[#16.2 QoS parameters]]
    - [[#16.3 Techniques used to provide QoS]]
    - [[#16.4 How QoS works end to end]]
    - [[#16.5 Network requirements for QoS]]
    - [[#16.6 QoS applications]]
  - [[#17. Unit II Summary — TCP vs UDP vs SCTP]]
- [[#PART 3 · RANKED POTENTIAL 15-MARK QUESTIONS AND 12 FULL EXAM ANSWERS]]
  - [[#UNIT I — Ranked potential 15-mark questions]]
  - [[#UNIT II — Ranked potential 15-mark questions]]
- [[#15-Mark Answers — UNIT I]]
  - [[#1. Explain the OSI Reference Model in detail]]
  - [[#2. Explain the TCP/IP protocol suite and compare it with the OSI model]]
  - [[#3. Explain network topologies in detail (Mesh, Star, Bus, Ring, Tree)]]
  - [[#4. Explain DNS in detail]]
  - [[#5. Explain HTTP in detail]]
  - [[#6. Explain electronic mail architecture and the protocols SMTP, POP3, IMAP and MIME]]
  - [[#7. Explain FTP architecture and operation]]
- [[#15-Mark Answers — UNIT II]]
  - [[#1. Explain TCP connection management (establishment and termination)]]
  - [[#2. Explain TCP congestion control (congestion window, slow start, congestion avoidance)]]
  - [[#3. Explain TCP in detail]]
  - [[#4. Explain UDP in detail]]
  - [[#5. Compare TCP and UDP]]
  - [[#6. Explain SCTP in detail]]
  - [[#7. Explain TCP flow control using the sliding-window mechanism]]
  - [[#8. Explain transport-layer error control]]
  - [[#9. Explain the congestion-avoidance mechanisms DECbit and RED]]
- [[#PART 4 · MASTER COMPUTER NETWORKS DIAGRAMS (53)]]
- [[#UNIT I DIAGRAMS]]
  - [[#D1. Data communication model (5 components)]]
  - [[#D2. Simplex]]
  - [[#D3. Half-duplex]]
  - [[#D4. Full-duplex]]
  - [[#D5. Point-to-point connection]]
  - [[#D6. Multipoint connection]]
  - [[#D7. Mesh topology]]
  - [[#D8. Star topology]]
  - [[#D9. Bus topology]]
  - [[#D10. Ring topology]]
  - [[#D11. Tree topology]]
  - [[#D12. Hybrid topology (star backbone with three bus networks)]]
  - [[#D13. LAN, MAN and WAN]]
  - [[#D14. OSI model — the seven layers]]
  - [[#D15. TCP/IP model]]
  - [[#D16. OSI vs TCP/IP mapping]]
  - [[#D17. Socket communication]]
  - [[#D18. HTTP request / response]]
  - [[#D19. FTP architecture]]
  - [[#D20. E-mail architecture]]
  - [[#D21. DNS hierarchy]]
  - [[#D22. DNS resolution]]
  - [[#D23. SNMP architecture]]
- [[#UNIT II DIAGRAMS]]
  - [[#D24. Transport layer — the logical connection]]
  - [[#D25. Port numbering]]
  - [[#D26. Socket address]]
  - [[#D27. Encapsulation]]
  - [[#D28. Decapsulation]]
  - [[#D29. Multiplexing (many to one)]]
  - [[#D30. Demultiplexing (one to many)]]
  - [[#D31. Error control]]
  - [[#D32. UDP datagram format]]
  - [[#D33. TCP segment format]]
  - [[#D34. TCP three-way handshake]]
  - [[#D35. TCP data transfer]]
  - [[#D36. TCP connection termination]]
  - [[#D37. TCP flow control (sliding window)]]
  - [[#D38. TCP error control]]
  - [[#D39. TCP congestion control]]
  - [[#D40. DECbit]]
  - [[#D41. RED — Random Early Detection]]
  - [[#D42. SCTP packet format]]
  - [[#D43. SCTP multistreaming]]
  - [[#D44. SCTP multihoming]]
  - [[#D45. Quality of Service]]
- [[#Supplementary diagrams]]
  - [[#S1. OSI layered communication (peer-to-peer)]]
  - [[#S2. TCP finite state machine]]
  - [[#S3. Process-to-process communication]]
  - [[#S4. Internetwork (two offices)]]
  - [[#S5. FTP file-transfer operations]]
  - [[#S6. DNS message structure]]
  - [[#S7. UDP checksum calculation]]
  - [[#S8. TCP buffers and segments]]
- [[#PART 5 · MASTER COMPARISON TABLES (15)]]
  - [[#T1. Simplex vs Half-Duplex vs Full-Duplex]]
  - [[#T2. Point-to-Point vs Multipoint]]
  - [[#T3. Mesh vs Star vs Bus vs Ring]]
  - [[#T4. LAN vs MAN vs WAN]]
  - [[#T5. OSI vs TCP/IP]]
  - [[#T6. HTTP vs FTP]]
  - [[#T7. SMTP vs POP3 vs IMAP]]
  - [[#T8. TCP vs UDP]]
  - [[#T9. Connectionless vs Connection-Oriented]]
  - [[#T10. UDP vs TCP vs SCTP]]
  - [[#T11. Flow Control vs Congestion Control]]
  - [[#T12. DECbit vs RED]]
  - [[#T13. HTTP methods (bonus)]]
  - [[#T14. IANA port ranges (bonus)]]
  - [[#T15. Transport-layer protocols at a glance (bonus)]]
- [[#PART 6 · 2-MARK / SHORT-ANSWER REVISION (152 QUESTIONS)]]
- [[#UNIT I — 2-Mark Questions]]
  - [[#Unit I — Definitions]]
  - [[#Full forms]]
  - [[#Unit I — Differences (one line each)]]
  - [[#Protocols and their purposes]]
  - [[#Unit I — Port numbers and key numbers]]
  - [[#Key terminology]]
- [[#UNIT II — 2-Mark Questions]]
  - [[#Unit II — Definitions]]
  - [[#Unit II — Differences (one line each)]]
  - [[#Unit II — Port numbers and key numbers]]
  - [[#Key terminology and procedures]]
  - [[#Fastest-possible recall: the eight numbers]]
- [[#PART 7 · LAST-MINUTE REVISION SHEET]]
- [[#UNIT I]]
  - [[#Unit I — 20 most important definitions]]
  - [[#Unit I — 15 important differences]]
  - [[#Unit I — 15 important facts]]
  - [[#Unit I — 10 diagrams to memorise]]
  - [[#Unit I — 10 protocols and their purposes]]
- [[#UNIT II]]
  - [[#Unit II — 20 most important definitions]]
  - [[#Unit II — 15 important differences]]
  - [[#Unit II — 15 important facts]]
  - [[#Unit II — 10 diagrams to memorise]]
  - [[#Important TCP / UDP / SCTP facts]]
  - [[#Unit I — Important port numbers]]
  - [[#Unit I — Important formulas]]
  - [[#Final rapid revision checklist]]
    - [[#I know the numbers]]
    - [[#I know the ports]]
    - [[#I can draw]]
    - [[#I can state the key lines]]
    - [[#I know what is NOT in the PDF]]
- [[#PART 8 · IMPORTANT FORMULAS, PORT NUMBERS AND EXAM MISTAKES]]
  - [[#1. All formulas]]
    - [[#1.1 Mesh topology]]
    - [[#1.2 Star topology]]
    - [[#1.3 Other topologies]]
    - [[#1.4 Transport-layer windows]]
    - [[#1.5 Congestion control]]
    - [[#1.6 Sequence numbers]]
    - [[#1.7 UDP size limits]]
    - [[#1.8 DNS geometry]]
    - [[#1.9 Session-layer checkpoint example]]
  - [[#2. All port numbers]]
    - [[#2.1 Port number space]]
    - [[#2.2 Ports explicitly named in the notes]]
    - [[#2.3 Additional reference ports]]
  - [[#3. All header sizes and field widths]]
    - [[#3.1 UDP header — 8 bytes]]
    - [[#3.2 TCP header — 20 to 60 bytes]]
    - [[#3.3 SCTP general header — 12 bytes]]
    - [[#3.4 SCTP identifiers]]
    - [[#3.5 Comparison of header overhead]]
    - [[#3.6 Sequence numbers consumed by control segments]]
  - [[#4. Common exam mistakes]]
    - [[#Unit I mistakes]]
    - [[#Unit II mistakes]]
  - [[#5. Terminology that must match the notes]]
  - [[#6. If you remember nothing else, remember these ten lines]]
- [[#PART 9 · STUDY MAP, SOURCE-GAP REGISTER AND FIGURE MAPPING]]
  - [[#Study priority ladders]]
    - [[#Unit I — prepare in this order]]
    - [[#Unit II — prepare in this order]]
    - [[#If you get one 15-mark question from each unit]]
  - [[#Diagrams you must be able to draw]]
  - [[#Source-gap register (read this before you revise)]]
  - [[#Figure-mapping table (PDF figure → diagram in this material)]]
    - [[#Unit I figures]]
    - [[#Unit II figures]]
  - [[#How to revise with this material]]

---

# UNIT I – INTRODUCTION AND APPLICATION LAYER

**Unit I contents in the PDF**

> Data Communication – Networks – Network Types – Protocol Layering – TCP/IP Protocol Suite – OSI Model – Introduction to Sockets – Application Layer protocols: HTTP – FTP – Email protocols (SMTP – POP3 – IMAP – MIME) – DNS – SNMP

**Syllabus sections:** [[#1. Data Communication]] · [[#2. Computer Networks]] · [[#3. Physical Structures]] · [[#4. Network Topologies]] · [[#5. Network Categories]] · [[#6. Protocol Layering]] · [[#7. OSI Model  (15-mark topic)]] · [[#8. TCP/IP Protocol Suite]] · [[#9. Sockets]] · [[#10. HTTP  (15-mark topic)]] · [[#11. FTP]] · [[#12. Electronic Mail]] · [[#13. DNS  (15-mark topic)]] · [[#14. SNMP]]

---

## 1. Data Communication

### 1.1 Definition

> **Data Communication is the exchange of data (in the form of 0's and 1's) between two devices (computers) via some form of the transmission medium such as a wire cable.**

- Communication can be **local** or **remote**.
- *Telecommunication* (tele = Greek for "far") includes telephony, telegraphy and television — communication **at a distance**.
- *Data* = information presented in whatever form is agreed upon by the parties creating and using the data.

> [!IMPORTANT] Four characteristics of effectiveness
> Forouzan lists **exactly four**: Delivery, Accuracy, Timeliness, Jitter. Write all four in the answer — a candidate who writes "reliability" instead of "jitter" loses a mark.

### 1.2 The four characteristics

**a) Delivery** — The system must deliver data to the correct destination. Data must be received by the intended device or user **and only by** that device or user.

**b) Accuracy** — The system must deliver the data accurately. Data that have been altered in transmission and left uncorrected are **unusable**.

**c) Timeliness** — The system must deliver data in a timely manner. **Data delivered late are useless.**

**d) Jitter** — Jitter refers to the **variation in the packet arrival time**. It is the uneven delay in the delivery of audio or video packets.

> [!TIP] Memory tip for jitter
> "Jitter = **J**ittery arrival of real-time media." Jitter only matters for **audio and video**, which is why it appears as a separate criterion instead of being merged into timeliness.

### 1.3 Components of a data communication system

A data communications system has **five** components.

| # | Component | Meaning | Examples |
|---|---|---|---|
| 1 | **Message** | The information (data) to be communicated | text, numbers, pictures, audio, video |
| 2 | **Sender** | Device that sends the data message | computer, workstation, telephone handset, video camera |
| 3 | **Receiver** | Device that receives the message | computer, workstation, telephone handset, television |
| 4 | **Transmission Medium** | Physical path along which the message travels | twisted-pair wire, coaxial cable, fibre-optic cable, radio waves |
| 5 | **Protocol** | Set of rules governing data communications; an **agreement** between the communicating devices | TCP/IP, HTTP, SMTP |

```mermaid
flowchart LR
    subgraph SRC["SENDER SIDE"]
        MSG["1. Message<br/>(data: text, image, audio, video)"]
        SND["2. Sender<br/>(transmitter)"]
        MSG --> SND
    end
    MED["3. Transmission Medium<br/>(twisted pair / coaxial / fibre / radio waves)"]
    subgraph DST["RECEIVER SIDE"]
        RCV["4. Receiver"]
        OUT["Message delivered to the user"]
        RCV --> OUT
    end
    SND --> MED
    MED --> RCV
    PRO["5. Protocol<br/>(rules agreed by sender and receiver)"]
    PRO -.->|"governs"| SND
    PRO -.->|"governs"| RCV
```

> [!NOTE] Data communication model figure
> The PDF presents this as a five-component figure (message, sender, medium, receiver, protocol). Rebuilt above for clarity.

### 1.4 Data representation

Information today comes in text, numbers, images, audio and video forms. **Each form is represented by a bit pattern.**

**Text**
- Represented as a bit pattern — a sequence of bits (0s or 1s).
- Different sets of bit patterns represent text symbols. Each set is a **code**; the process is called **coding**.
- The prevalent coding system today is **Unicode**, which uses **32 bits** to represent a symbol or character in any language in the world.
- **ASCII** (American Standard Code for Information Interchange) constitutes the **first 127 characters** in Unicode and is also referred to as **Basic Latin**.

**Numbers**
- Also represented by bit patterns, but a code such as ASCII is **not** used; the number is directly converted to a **binary number** to simplify mathematical operations.

**Images**
- An image is a **matrix of pixels**; each pixel is a small dot. Pixel size depends on the **resolution**.
- Each pixel is assigned a bit pattern; the size and value depend on the image.
- Pure black-and-white image → **1-bit** pattern is enough.
- Gray scale: to show four levels of gray, use **2-bit** patterns — `00` black, `01` dark gray, `10` light gray, `11` white.
- **RGB** method — each colour is a combination of three primaries: red, green, blue; the intensity of each is measured and a bit pattern assigned.
- **YCM** method — colour is a combination of yellow, cyan and magenta.

**Audio**
- Recording or broadcasting of sound or music.
- Audio is by nature **continuous, not discrete**. Even with a microphone converting voice to an electric signal, the result is a continuous signal.

**Video**
- Recording or broadcasting of a picture or movie.
- Either **continuous** (a TV camera) or a **combination of discrete images** arranged to convey motion.

| Data type | Nature | Representation |
|---|---|---|
| Text | Discrete | Unicode (32 bits); ASCII = first 127 chars |
| Numbers | Discrete | Direct binary conversion |
| Images | Discrete | Matrix of pixels, RGB or YCM |
| Audio | **Continuous** | Sampled from a continuous signal |
| Video | Continuous or discrete | Sequence of images conveying motion |

### 1.5 Data flow — Simplex, Half-Duplex, Full-Duplex

Communication between two devices can be **simplex**, **half-duplex** or **full-duplex**.

#### Simplex

- Communication is **unidirectional**, as on a one-way street.
- Only **one** of the two devices on a link can transmit; the other can only receive.
- The entire capacity of the channel is used to send data in one direction.
- **Example:** keyboards and traditional monitors.
  - The keyboard can only introduce input.
  - The monitor can only accept output.

```mermaid
flowchart LR
    A["Keyboard<br/>(sender only)"] -->|"One-way signal<br/>whole channel used"| B["Monitor<br/>(receiver only)"]
```

#### Half-Duplex

- Each station can both transmit **and** receive, but **not at the same time**.
- When one device is sending, the other can only receive, and vice versa.
- Like a **one-lane road** with traffic allowed in both directions — cars going the other way must wait.
- The **entire capacity** of the channel is taken over by whichever device is transmitting at that moment.
- **Example:** walkie-talkies and CB (citizens band) radios.
- Used where there is no need for communication in both directions at the same time.

```mermaid
flowchart LR
    A["Station A<br/>(Tx + Rx)"] <-->|"Only one direction at a time"| B["Station B<br/>(Tx + Rx)"]
```

#### Full-Duplex

- Both stations can transmit and receive **simultaneously**.
- Like a **two-way street** with traffic flowing in both directions at the same time.
- Signals in one direction **share** the capacity of the link with signals in the other direction. Sharing happens in two ways:
  1. the link contains **two physically separate transmission paths**, one for sending and one for receiving; or
  2. the capacity of the channel is **divided** between signals travelling in both directions.
- **Example:** the telephone network — both people can talk and listen at the same time.
- The capacity of the channel must be divided between the two directions.

```mermaid
flowchart LR
    A["Station A"] -->|"Path 1: A to B"| B["Station B"]
    A -->|"Path 2: B to A (simultaneous)"| B
```

#### Comparison table — Simplex vs Half-Duplex vs Full-Duplex

| Feature | Simplex | Half-Duplex | Full-Duplex |
|---|---|---|---|
| Direction | Unidirectional | Both, but alternating | Both, simultaneously |
| Both devices transmit? | Only one | Yes, but **not at the same time** | Yes, at the same time |
| Channel capacity | Entire capacity for one direction | Entire capacity taken over by the current transmitter | Capacity **shared/ divided** between directions |
| Real-life analogy | One-way street | One-lane road | Two-way street |
| Example | Keyboard → monitor | Walkie-talkie, CB radio | Telephone network |
| When used | Output-only devices | Intermittent two-way talk | Continuous two-way conversation |

> [!WARNING] Common exam trap
> "Can a half-duplex device send **and** receive?" → **Yes, but never simultaneously.** If a student says "half-duplex is unidirectional", the answer is wrong.

---

## 2. Computer Networks

### 2.1 Definition

> **A network is the interconnection of a set of devices capable of communication.**

- A **device** can be a **host** (or **end system**): large computer, desktop, laptop, workstation, cellular phone, security system.
- A device can also be a **connecting device**:
  - **Router** — connects the network to other networks
  - **Switch** — connects devices together
  - **Modem** (modulator–demodulator) — changes the form of data
- Devices are connected using **wired or wireless** transmission media such as cable or air.

```mermaid
flowchart LR
    H1["Host<br/>(end system)"] --- SW["Switch"]
    H2["Host"] --- SW
    SW --- RT["Router"]
    RT --- MD["Modem"]
    RT -.->|"to another network"| WAN(["WAN / Internet"])
```

### 2.2 Network criteria

A network must meet a certain number of criteria. The most important are **performance, reliability and security**.

**Performance** — can be measured in many ways:
- **Transit time** — the amount of time required for a message to travel from one device to another.
- **Response time** — the elapsed time between an inquiry and a response.
- Depends on: the number of users, the type of transmission medium, the capabilities of the connected hardware, and the efficiency of the software.
- Performance is often evaluated by two networking metrics: **throughput** and **delay**.

**Reliability** — measured by:
- the **frequency of failure**
- the **time it takes a link to recover from a failure**
- the network's **robustness in a catastrophe**

**Security** — network security issues include:
- protecting data from **unauthorized access**
- protecting data from **damage** and **development** *(as worded in the notes)*
- implementing **policies and procedures for recovery** from breaches and data losses

| Criterion | Sub-measures | Notes wording |
|---|---|---|
| Performance | transit time, response time; throughput and delay | "data delivered late are useless" |
| Reliability | failure frequency, recovery time, robustness | "network robustness in a catastrophe" |
| Security | unauthorised access, damage, recovery policy | "policies and procedures for recovery" |

---

## 3. Physical Structures

### 3.1 Links and connections

- A network is **two or more devices connected through links**.
- A **link** is a communications pathway that transfers data from one device to another.
- For communication to occur, two devices must be connected to some **same link at the same time**.
- There are **two** possible types of connections: **point-to-point** and **multipoint**.

| Type of connection | Meaning |
|---|---|
| **Point-to-Point** | Single transmitter and receiver |
| **Multipoint** | Multiple recipients of a single transmission |

### 3.2 Point-to-point connection

- Provides a **dedicated link** between two devices.
- The **entire capacity** of the link is reserved for transmission between those two devices.
- Most point-to-point connections use an actual length of wire or cable; other options such as **microwave or satellite** links are also possible.
- **Example:** changing television channels by infrared remote control is a point-to-point connection between the remote control and the television's control system.

```mermaid
flowchart LR
    A["Device A<br/>(transmitter)"] ==>|"Dedicated link<br/>entire capacity reserved"| B["Device B<br/>(receiver)"]
```

### 3.3 Multipoint connection

- A multipoint (also called **multi-drop**) connection is one in which **more than two** specific devices share a single link.
- In a multipoint environment the capacity of the channel is **shared**, either **spatially** or **temporally**.
  - **Spatially shared** — several devices can use the link simultaneously.
  - **Timeshared** — users must take turns.

```mermaid
flowchart TB
    A["Source device"] -->|"Single link (shared capacity)"| L1["Main cable / link"]
    L1 --> D1["Device 1"]
    L1 --> D2["Device 2"]
    L1 --> D3["Device 3"]
    L1 --> D4["Device n"]
```

### 3.4 Physical topology

- **Physical topology** = the way in which a network is **laid out physically**.
- Two or more devices connect to a **link**; two or more links form a **topology**.
- The topology is the **geometric representation** of the relationship of all the links and linking devices (usually called **nodes**) to one another.
- There are **four basic topologies**: **mesh, star, bus and ring** (the notes later add **tree** and **hybrid** as a variation/combination).

> [!NOTE] Node vs link vs topology
> **Link** = pathway between two devices · **Node** = a device in the topology · **Topology** = the geometric arrangement of all links and nodes. Exam questions often test exactly this distinction.

---

## 4. Network Topologies

### 4.1 Mesh Topology

**Definition** — Every device has a **dedicated point-to-point link with every other device** in the network. *Dedicated* means the link carries traffic only between the two devices it connects.

**Formulas (from the PDF)**

$$
\text{Number of links} = \frac{n(n-1)}{2}
\qquad
\text{Number of I/O ports per device} = n - 1
$$

**Worked example (n = 5, exactly as in the PDF)**

$$
\text{Links} = \frac{5(5-1)}{2} = \frac{5 \times 4}{2} = \frac{20}{2} = 10 \text{ links}
$$

$$
\text{I/O ports per device} = n - 1 = 5 - 1 = 4 \text{ ports}
$$

> [!TIP] How to explain the formula in the exam
> "Each of the *n* devices must connect to the other *n − 1* devices, giving *n(n − 1)* **link-ends**. Since every physical link is shared by **two** devices (a duplex point-to-point link consumes one port on each end), the number of links is *n(n − 1) / 2*."

```mermaid
graph TD
    A(("A<br/>4 I/O ports")) --- B(("B"))
    A --- C(("C"))
    A --- D(("D"))
    A --- E(("E"))
    B --- C
    B --- D
    B --- E
    C --- D
    C --- E
    D --- E
```

**Advantages**
- **No traffic problem** — dedicated links guarantee each connection carries its own data load, eliminating traffic problems that occur when links are shared.
- **Robust** — if one link fails, it will not affect the entire system.
- **Privacy / security** — every message travels along a dedicated line, so only the intended recipient sees it.
- **Easy fault identification and isolation** — traffic can be routed to avoid links with suspected problems; the network manager can discover the precise location of the fault, which aids finding its cause and solution.

**Disadvantages**
- Amount of **cable required is high**.
- **I/O ports** are costly.
- **Hardware cost is high**.
- **Installation and reconfiguration is difficult**.
- For these reasons a mesh topology is usually implemented in a **limited fashion**.

**Application** — a practical example is the connection of **telephone regional offices** in which each regional office needs to be connected to every other regional office.

---

### 4.2 Star Topology

**Definition** — Every device has a **dedicated point-to-point link with a central controller called a hub**.

**Working**
- Devices are **not** directly linked to one another.
- Unlike mesh, a star topology **does not allow direct traffic between devices**.
- A node that wants to send data to another node sends the data to the **central hub**, which **relays** it to the desired node.

**Formulas (from the PDF)**

$$
\text{Number of links} = n
\qquad
\text{I/O ports per device} = 1
$$

**Worked example (n = 5, as in the PDF)** → 5 links, one I/O port per device.

```mermaid
flowchart TB
    H(("Central Hub / Switch"))
    H --- N1["Node 1"]
    H --- N2["Node 2"]
    H --- N3["Node 3"]
    H --- N4["Node 4"]
    N5["Node 5"] --- H
    N1 -->|"data to hub"| H
    H -->|"relayed to Node 5"| N5
```

**Advantages**
- **Easy installation and reconfiguration** — each device needs only one link and one I/O port to connect it to any number of others.
- **Less expensive** than mesh; amount of cabling required is less (one link per device, one I/O port).
- **Robust and easy fault identification/isolation** — if one link fails only that link is affected; all other links remain active. As long as the hub is working it can be used to monitor link problems and bypass defective links.
- **Easy to add and modify the network** without disturbing the rest — additions, moves and deletions involve only one connection between that device and the hub.

**Disadvantages**
- The whole topology **depends on a single point — the hub**. If the hub goes down, the whole system is dead.
- Although a star requires far less cable than a mesh, each node must be linked to a central hub; for this reason **more cabling may be required in a star than in some other topologies** such as ring or bus.

**Application** — the star topology is used in **Local-Area Networks (LAN)**.

> [!IMPORTANT] Star vs Mesh — the one-line answer
> Both use **n links per n devices** (star: n; mesh: n(n−1)/2). Star has **1 I/O port per device**; mesh needs **n − 1**. Star is cheaper and easier to maintain; mesh is more robust and private.

---

### 4.3 Bus Topology

**Definition** — Bus topology provides a **multipoint connection**. One long cable acts as the **backbone** to link all devices in the network. Nodes connect to the bus by **drop lines** and **taps**.

**Key terms (as defined in the PDF)**

- **Backbone** — the single long cable that links all the devices.
- **Drop line** — a connection running between the device and the main cable.
- **Tap** — a connector that either splices into the main cable or **punctures the sheathing** of a cable to create a contact with the metallic core.

```mermaid
flowchart TB
    BB(("Backbone cable (single long cable)"))
    BB --- T1["Tap"] --- D1["Device 1"]
    T1 --- DL1["Drop line"] --- N1["Node 1"]
    BB --- T2["Tap"] --- D2["Device 2"]
    BB --- T3["Tap"] --- D3["Device 3"]
    BB --- T4["Tap"] --- D4["Device n"]
    S1["Signal source"] --> BB
    BB --> R1["Signal reaches all taps;<br/>only the addressed node accepts it"]
```

**Advantages**
- **Less cable** required compared with mesh and star — the backbone cable can be laid along the most efficient path, then connected to the nodes by drop lines of various lengths.
- **Cost effective** compared with mesh and star.
- **Easy installation** — a bus is usually designed to be optimally efficient at installation.

**Disadvantages**
- **Heavy traffic** on the single backbone.
- **Reconfiguration and fault isolation are difficult**; it is difficult to add new devices.
- **Degradation in quality** — signal gets reflected back to the origin and can cause degradation in quality. For this reason there is a **limit on the number of taps** a bus can support and on the **distance between those taps**.
- **Backbone modification or replacement** — adding new devices may require modification or replacement of the backbone.
- **Noise** — a damaged area reflects signals back in the direction of the origin, creating noise in both directions.
- **A fault or break in the bus cable makes the whole system fail to operate.**

**Application** — bus topology was one of the first topologies used in early LAN design. **Traditional Ethernet LANs can use a bus topology.**

> [!WARNING] "Limited taps" reason
> Examiners often ask *why* a bus has a limit on taps. The PDF's answer is **signal reflection / degradation**, not bandwidth. Quote it exactly: *"signal gets reflected back to origin … limit on the number of taps … and on the distance between those taps."*

---

### 4.4 Ring Topology

**Definition** — Each device has a **dedicated point-to-point link with a neighbouring device**.

**Working**
- A signal is passed along the ring in **one direction** from device to device until it reaches the destination.
- Each device has a **repeater** which **regenerates the signal**.

```mermaid
flowchart LR
    N1(("Node 1<br/>repeater")) -->|"one direction"| N2(("Node 2<br/>repeater"))
    N2 --> N3(("Node 3<br/>repeater"))
    N3 --> N4(("Node 4<br/>repeater"))
    N4 -->|"signal returns to start"| N1
```

**Advantages**
- **Easy installation and reconfiguration** — each device is linked only to its immediate neighbours (physically or logically); adding or removing a device requires changing only **two** connections.
- **Fault isolation is simple.**

**Disadvantages**
- **Unidirectional traffic.**
- **A break in the ring can disable the entire network.**
- Remedy noted in the PDF: **dual-ring topology**.

**Application** — ring topology was prevalent when **IBM introduced its Local-Area Network**. Today, the need for higher-speed LANs has made this topology **less popular**.

> [!TIP] Ring + repeater exam tip
> "Why does a ring need a repeater at every node?" → A signal weakens as it travels; each device's **repeater regenerates** the signal so that it can reach the next node with sufficient strength. The PDF's tree-topology notes also state that an **active** hub **regenerates the signal**.

---

### 4.5 Tree Topology

**Definition** — A **variation of the star** topology. It has **two types of hub**:

| Hub type | Nature | Function | Notes |
|---|---|---|---|
| **Primary Hub** | **Active** | **Repeater** — **regenerates the signal** | Supports **long distances** |
| **Secondary Hub** | **Active / Passive** | An **active** hub repeats; a **passive hub** simply provides a **physical connection** | Acts as a branch point |

```mermaid
flowchart TB
    P(("Primary Hub<br/>(ACTIVE - repeater,<br/>regenerates signal, long distances)"))
    S1(("Secondary Hub<br/>(ACTIVE)"))
    S2(("Secondary Hub<br/>(PASSIVE - physical connection only)"))
    P --- S1
    P --- S2
    S1 --- A1["Node A"]
    S1 --- A2["Node B"]
    S2 --- B1["Node C"]
    S2 --- B2["Node D"]
```

**Application** — the notes give **Cable TV Technology** as the example.

> [!IMPORTANT] Active vs passive hub (1-mark favourite)
> - **Active hub / repeater** → **regenerates** the signal (and can extend distance).
> - **Passive hub** → only provides a **physical connection**; it does **not** regenerate.
> - **Bridge/switch** (Unit I LAN section) → **recognises the destination address** and guides the packet to its destination without sending it to all other hosts.

---

### 4.6 Hybrid Topology

**Definition** — A combination of **two or more** different topologies. The physical layer notes list hybrid as one of the possible physical topologies.

**The PDF's example** — *"A hybrid topology: A Star backbone with three bus networks."*

```mermaid
flowchart TB
    H(("Star backbone<br/>(central hub)"))
    B1(("Bus network 1")) --- N1["Nodes"]
    B2(("Bus network 2")) --- N2["Nodes"]
    B3(("Bus network 3")) --- N3["Nodes"]
    H --- B1
    H --- B2
    H --- B3
```

> [!NOTE] Why organisations end up with hybrid
> A hybrid is usually the **result of growth**: a site starts with one simple topology, then adds segments of a different topology as it expands. The PDF's example (star backbone + bus segments) combines the star's **central control** with the bus's **low cabling cost**.

---

### 4.7 Topology Comparison Table

| Feature | Mesh | Star | Bus | Ring |
|---|---|---|---|---|
| **Structure** | Every device linked to every other device | All devices linked to a central hub/switch | All devices on one common backbone cable | Each device linked to two neighbours, forming a closed loop |
| **Links (n devices)** | $n(n-1)/2$ | $n$ | $n-1$ drop lines on 1 backbone | $n$ |
| **I/O ports per device** | $n-1$ | 1 | 1 (plus a tap) | 2 |
| **Cost** | Highest (cable + hardware) | Moderate | Lowest | Low–moderate |
| **Reliability** | Very high — one link failure does not affect the system | Low if hub fails; otherwise per-link | **Very low** — a cable break stops everything | Low — a break can disable the entire network (dual ring improves it) |
| **Fault isolation** | Easy — traffic can be routed away from a suspect link | Easy — only the failed link is affected | **Difficult** | Simple |
| **Scalability** | Poor — grows as $n^2$ | Good — add one device = one connection | **Difficult** — may need new backbone | Easy — change only two connections |
| **Installation** | Difficult and expensive | Easy | Easy (optimally efficient) | Easy |
| **Data flow direction** | Point-to-point between any pair | Always via the central device | Shared, broadcast along the backbone | **Unidirectional** |
| **Typical application** | Telephone regional offices | **LANs** | Traditional Ethernet LANs | IBM LAN (token ring); now less popular |

> [!IMPORTANT] Commonly asked derivation
> **"Which topology scales worst and why?"** → Mesh. Adding the *n*-th device requires *n − 1* new links and *n − 1* new ports on the existing devices; cost grows **quadratically**, not linearly.


---

## 5. Network Categories

### 5.1 Overview

| Category | Character |
|---|---|
| **LAN** — Local Area Network | **Short distances**; designed to provide local interconnectivity |
| **WAN** — Wide Area Network | **Long distances**; provides connectivity over large areas |
| **MAN** — Metropolitan Area Network | Provides connectivity over areas such as a **city** or a **campus** |

### 5.2 Local Area Network (LAN)

- A LAN is usually **privately owned** and connects some hosts in a **single office, building or campus**.
- A LAN can be as simple as **two PCs and a printer** in a home office, or it can extend throughout a company and include **audio and video** devices.
- Each host in a LAN has an **identifier — an address** — that uniquely defines the host in the LAN.
- A packet sent by a host to another host carries **both the source host's and the destination host's addresses**.
- **Then:** all hosts were connected through a **common cable**, so a packet sent from one host was received by all hosts; the intended recipient kept it and the others **dropped** it.
- **Today:** most LANs use a **smart connecting switch**, which recognises the **destination address** of the packet and guides it to its destination without sending it to all other hosts. The switch **alleviates traffic** and allows **more than one pair** to communicate at the same time if there is no common source and destination among them.
- The definition of a LAN **does not define a minimum or maximum** number of hosts.

```mermaid
flowchart LR
    subgraph OLD["Earlier LAN: common cable"]
        A1["Host A"] --> C(("Common cable"))
        A2["Host B"] --> C
        A3["Host C"] --> C
    end
    subgraph NEW["Modern LAN: switch"]
        B1["Host A"] --> S(("Switch<br/>reads destination address"))
        B2["Host B"] --> S
        B3["Host C"] --> S
        S --> B1
        S --> B3
    end
```

### 5.3 Wide Area Network (WAN)

- A WAN is also an **interconnection of devices capable of communication**, but there are differences from a LAN:

| Aspect | LAN | WAN |
|---|---|---|
| **Size** | Normally limited in size — an office, a building or a campus | Wider geographical span — a town, a state, a country, or even the world |
| **What it interconnects** | Interconnects **hosts** | Interconnects **connecting devices** such as switches, routers or modems |
| **Ownership** | Normally **privately owned** by the organization that uses it | Normally **created and run by communication companies** and **leased** by an organization |

Two distinct examples of WANs today: **point-to-point WANs** and **switched WANs**.

- **Point-to-point WAN** — a network that connects **two** communicating devices through a transmission medium (cable or air).
- **Switched WAN** — a network with **more than two ends**; used in the **backbone of global communication** today. It is a **combination of several point-to-point WANs connected by switches**.

```mermaid
flowchart LR
    subgraph P2P["Point-to-point WAN (2 ends)"]
        L1["LAN A"] --- R1["Router"] -- "leased link (cable or air)" --- R2["Router"] --- L2["LAN B"]
    end
    subgraph SW["Switched WAN (more than two ends)"]
        LA["LAN A"] --- RA["Router"] --- SWA(("Switch"))
        SWA --- RB["Router"] --- LB["LAN B"]
        SWA --- RC["Router"] --- LC["LAN C"]
    end
```

### 5.4 Metropolitan Area Network (MAN)

- Provides connectivity over areas such as a **city** or a **campus**.
- Sits **between a LAN and a WAN** in terms of geographical span.

### 5.5 Internetwork (Internet)

- Today it is very rare to see a LAN or a WAN in isolation; they are connected to one another.
- When **two or more networks are connected**, they make an **internetwork**, or **internet**.
- **PDF example:** an organisation has two offices, one on the east coast and one on the west coast. Each office has a LAN. To allow communication between offices, management leases a **point-to-point dedicated WAN** from a service provider (e.g. a telephone company) and connects the two LANs → the company now has an **internetwork**, or **private internet** (lowercase i).
- **Routing behaviour in the PDF's example:**
  - Host in the west-coast office sends a message to another host **in the same office** → the **router blocks** the message, the **switch directs** it to the destination.
  - Host on the west coast sends a message to a host on the **east coast** → **router R1 routes** the packet to **router R2** and the packet reaches the destination.

```mermaid
flowchart LR
    subgraph WEST["West-coast office (LAN)"]
        W1["Host W1"] --- SWW(("Switch"))
        W2["Host W2"] --- SWW
        R1["Router R1"] --- SWW
    end
    subgraph EAST["East-coast office (LAN)"]
        SWE(("Switch")) --- R2["Router R2"]
        SWE --- E1["Host E1"]
    end
    R1 ==>|"leased point-to-point WAN"| R2
    SWW -.->|"same-office traffic: switch delivers"| W2
    SWW -->|"inter-office traffic: routed via R1 and R2"| R2
```

### 5.6 LAN vs MAN vs WAN

| Feature | LAN | MAN | WAN |
|---|---|---|---|
| **Full form** | Local Area Network | Metropolitan Area Network | Wide Area Network |
| **Geographic span** | Single building, office or campus | A city or a large campus | Town, state, country or the world |
| **Ownership** | Privately owned by one organisation | Usually a single organisation or city-wide operator | Leased from **communication companies** |
| **Devices interconnected** | **Hosts** | Hosts and connecting devices | **Connecting devices** — routers, switches, modems |
| **Typical speed** | Highest (Mbps–Gbps) | Moderate | Lowest, long-distance links |
| **Error rate** | Lowest | Moderate | Highest |
| **Example** | Office Ethernet LAN | City-wide cable or metro Ethernet network | Internet, leased line between two cities |

---

## 6. Protocol Layering

### 6.1 Concept

> **The idea of using a set of protocols to create a hierarchy of rules for handling a difficult task.**

- In data communication and networking, a **protocol** defines the rules that **both the sender and receiver and all intermediate devices** need to follow in order to communicate effectively.
- When communication is **simple**, we may need only **one simple protocol**.
- When communication is **complex**, we may need to **divide the task between different layers**, in which case we need **a protocol at each layer** — this is called **protocol layering**.

### 6.2 Why layering is used

- **Modularity** — each layer performs one well-defined job and can be replaced independently.
- **Interoperability** — different vendors' systems can talk as long as each layer obeys the standard.
- **Abstraction** — a layer uses only the services of the layer below and offers services to the layer above.
- **Easier maintenance** — a change in one layer does not force a rewrite of the others.

### 6.3 Layered communication

```mermaid
flowchart TB
    subgraph H1["Host 1"]
        direction TB
        A7["7. Application"] <--> A6["6. Presentation"] <--> A5["5. Session"] <--> A4["4. Transport"] <--> A3["3. Network"] <--> A2["2. Data Link"] <--> A1["1. Physical"]
    end
    subgraph H2["Host 2"]
        direction TB
        B1["1. Physical"] <--> B2["2. Data Link"] <--> B3["3. Network"] <--> B4["4. Transport"] <--> B5["5. Session"] <--> B6["6. Presentation"] <--> B7["7. Application"]
    end
    A1 ==>|"Actual bit transmission over the medium"| B1
```

> [!IMPORTANT] What the figure shows — write this in the answer
> 1. On **one host**, layers talk to **adjacent** layers only.
> 2. **Peer layers on different hosts** (Application↔Application, Transport↔Transport) are the ones that logically exchange data — this is **peer-to-peer communication**.
> 3. The **only real physical transmission** happens at layer 1 between the two hosts.

---

## 7. OSI Model (15-mark topic)

### 7.1 Definition and purpose

> **The OSI (Open Systems Interconnection) model is an ISO standard that covers all aspects of network communications.** It was first introduced in the **late 1970s**.

- **ISO is the organisation; OSI is the model.**
- An **open system** is a set of protocols that allows any two different systems to communicate **regardless of their underlying architecture**.
- **Purpose** — to show how to facilitate communication between different systems **without requiring changes to the logic of the underlying hardware and software**.
- The OSI model is **not a protocol**; it is a **model for understanding and designing a network architecture** that is flexible, robust and interoperable.
- It is a **layered framework** for the design of network systems and consists of **seven separate but related layers**, each defining a part of the process of moving information across a network.

### 7.2 The seven layers

The seven **ordered** layers: **physical (1), data link (2), network (3), transport (4), session (5), presentation (6), application (7)**.

**Organisation of the layers** — the seven layers belong to three subgroups:
- **Layers 1, 2, 3 — network support layers.** They deal with the physical aspects of moving data from one device to another (electrical specifications, physical connections, physical addressing, transport timing and reliability).
- **Layers 5, 6, 7 — user support layers.** They allow **interoperability among unrelated software systems**.
- **Layer 4 — the transport layer — links the two subgroups** and ensures that what the lower layers have transmitted is in a form the upper layers can use.

**Implementation note** — the upper OSI layers are almost always implemented in **software**; lower layers are a combination of **hardware and software**, except the **physical layer**, which is **mostly hardware**.

```mermaid
flowchart TB
    subgraph U["USER SUPPORT LAYERS (mostly software)"]
        L7["<b>7 Application</b><br/>Services to the user: HTTP, FTP, SMTP, DNS, SNMP"]
        L6["<b>6 Presentation</b><br/>Translation, encryption, compression"]
        L5["<b>5 Session</b><br/>Dialog control, synchronisation"]
    end
    L4["<b>4 Transport</b> — links the two subgroups<br/>Process-to-process delivery, segmentation, flow & error control (TCP, UDP, SCTP)"]
    subgraph N["NETWORK SUPPORT LAYERS (hardware + software)"]
        L3["<b>3 Network</b><br/>Logical addressing, routing (IP)"]
        L2["<b>2 Data Link</b><br/>Framing, physical addressing, access control"]
        L1["<b>1 Physical</b> — mostly hardware<br/>Bits, signals, data rate, topology, transmission mode"]
    end
    L7 <--> L6
    L6 <--> L5
    L5 <--> L4
    L4 <--> L3
    L3 <--> L2
    L2 <--> L1
```

### 7.3 Layer-by-layer functions

#### Layer 1 — Physical layer
The layer most closely associated with the **physical connection between devices**. It coordinates the functions required to transmit a **bit stream over a physical medium**. It deals with the **electrical and mechanical specification of the interface and medium**, and defines the procedures and functions that physical devices and interfaces must perform for transmission to occur.

- **Physical characteristics of interfaces and medium** — defines the characteristics of the interface between the devices and the medium, and the **type of transmission medium**.
- **Representation of bits** — the data consists of a **stream of bits (0s and 1s) with no interpretation**; bits must be **encoded into signals** (electrical or optical). Defines the **type of encoding**.
- **Data rate** — the transmission rate is the **number of bits sent each second**; also defined by the physical layer.
- **Synchronisation of bits** — sender and receiver must use the same bit rate and must be **synchronised at bit level** (sender and receiver clocks must be synchronised).
- **Line configuration** — **point-to-point** (dedicated link) or **multipoint** (shared link).
- **Physical topology** — mesh, star, ring, bus or hybrid.
- **Transmission mode** — **simplex, half-duplex or full-duplex**.

#### Layer 2 — Data link layer
Responsible for moving **frames from one hop (node) to the next**. It transforms the physical layer — a **raw transmission facility** — into a **reliable link**, and makes the physical layer appear **error-free** to the network layer.

- **Framing** — divides the stream of bits received from the network layer into manageable units called **frames**.
- **Physical addressing** — adds a header to define the sender and/or receiver; if the frame is for a system outside the sender's network, the receiver address is the address of the **device that connects the network to the next one**.
- **Flow control** — if the receiver absorbs data more slowly than the sender produces it, flow control prevents the receiver being overwhelmed.
- **Error control** — adds reliability by detecting and retransmitting **damaged or lost frames**, and recognises **duplicate frames**. Error control is normally achieved through a **trailer** added to the end of the frame.
- **Access control** — when two or more devices share a link, determines **which device has control of the link** at any given time.
- **Hop-to-hop delivery.**

#### Layer 3 — Network layer
Responsible for **source-to-destination delivery** of a packet, possibly across **multiple networks (links)**. The data link layer oversees delivery between two systems on the **same** network; the network layer ensures each packet gets from its point of origin to its **final destination**.

- **Logical addressing** — physical addressing is local; if a packet crosses the network boundary, a new addressing system is needed. The network layer adds a header containing the **logical addresses** of the sender and receiver.
- **Routing** — connecting devices (**routers or switches**) route or switch packets to their destination in an **internetwork**.

#### Layer 4 — Transport layer
Responsible for the delivery of a **message from one process to another**.

- **Service-point addressing** — computers run several programs at once, so the header must include a **service-point address (port address)**. *"The network layer gets each packet to the correct computer; the transport layer gets the entire message to the correct process on that computer."*
- **Segmentation and reassembly** — a message is divided into transmittable **segments**, each with a **sequence number**, enabling correct reassembly and replacement of lost packets.
- **Connection control** — connectionless or connection-oriented; after data transfer the connection is terminated.
- **Flow control** — end-to-end rather than across a single link.
- **Error control** — process-to-process; the whole message must arrive without error (damage, loss or duplication). Error correction is usually achieved by **retransmission**.

#### Layer 5 — Session layer
The **Network Dialog Controller**. Responsible for **Dialog Control and Synchronization**; establishes, maintains and synchronises interaction between communicating systems.

- **Dialog control** — allows two systems to enter a dialog, in **half-duplex** (one way at a time) or **full-duplex** (two ways at a time) mode.
- **Synchronization** — allows a process to add **checkpoints (synchronisation points)** to a data stream. *PDF example:* a system sending a file of **2000 pages** should insert a checkpoint after every **100 pages**; if a crash happens during page 523, only pages **501 to 523** need to be resent.

#### Layer 6 — Presentation layer
Responsible for **Translation, Compression and Encryption**. Concerned with the **syntax and semantics** of the information exchanged between two systems.

- **Translation** — different computers use different encoding systems; the sender's presentation layer changes the information from its **sender-dependent format into a common format**, and the receiver's changes the common format into its **receiver-dependent format**.
- **Encryption** — the sender transforms the original information (**plain text → cipher text**); **decryption** reverses it.
- **Compression** — reduces the number of bits; particularly important for **multimedia** (text, audio, video).

#### Layer 7 — Application layer
Enables the user — human **or software** — to **access the network**. Provides user interfaces and support for services such as **electronic mail, remote file access and transfer, shared database management** and other distributed information services.

Services provided (as listed in the PDF):
- **Network virtual terminal** — a software version of a physical terminal allowing a user to log on to a remote host; the remote host believes it is talking to one of its own terminals.
- **File transfer, access and management** — access remote files, retrieve files, manage or control remote files.
- **Mail services** — the basis for e-mail forwarding and storage.
- **Directory services** — distributed database sources and access for global information about various objects and services.
- The PDF's figure shows three application services: **X.400** (message handling), **X.500** (directory services) and **FTAM** (file transfer, access and management).

### 7.4 Encapsulation and decapsulation

**Encapsulation** (sender side, top-down): as data moves down the layers, each layer **adds its own header** — and the data link layer also adds a **trailer**.

**Decapsulation** (receiver side, bottom-up): as data moves up, each layer **removes its own header** and passes the rest upward.

```mermaid
flowchart TD
    A["Application data"] -->|"+ Layer 7/6/5 headers"| B["+ Layer 4 header → <b>Segment</b>"]
    B -->|"+ Layer 3 header"| C["+ Layer 3 header → <b>Packet / IP datagram</b>"]
    C -->|"+ Layer 2 header"| D["+ Layer 2 <b>header + trailer</b> → <b>Frame</b>"]
    D -->|"Layer 1: encode to signals"| E["<b>Bits</b> on the transmission medium"]
```

```mermaid
flowchart TD
    E2["<b>Bits</b> received"] -->|"Layer 1: decode"| D2["<b>Frame</b> — remove header and trailer"]
    D2 --> C2["<b>Packet</b> — remove network header"]
    C2 --> B2["<b>Segment</b> — remove transport header"]
    B2 --> A2["<b>Application data</b> delivered to the process"]
```

> [!IMPORTANT] The "onion" idea
> Encapsulation is **adding headers on the way down**; decapsulation is **removing them on the way up**. The name is the giveaway — *en-capsulation* puts a capsule around the data, *de-capsulation* takes it off.

### 7.5 OSI Layer quick revision table

| Layer | Main function | PDU | Example protocol / service |
|---|---|---|---|
| 7 Application | Access to network services by user applications | Data | HTTP, FTP, SMTP, DNS, SNMP |
| 6 Presentation | Translation, encryption, compression | Data | (encoding, cipher) |
| 5 Session | Dialog control, synchronisation/checkpoints | Data | (session services) |
| 4 Transport | Process-to-process delivery; segmentation; connection, flow and error control | **Segment** | **TCP, UDP, SCTP** |
| 3 Network | Logical addressing and routing; source-to-destination delivery | **Packet** | **IP** (with ARP, RARP, ICMP, IGMP) |
| 2 Data Link | Framing, physical addressing, access control, hop-to-hop delivery | **Frame** | (LAN technologies) |
| 1 Physical | Bits, signals, data rate, media, topology, transmission mode | **Bit** | (media & signalling standards) |

> [!NOTE] About the PDU column
> The unit 1 notes use the words **frame** (data link), **packet** (network) and **segment** (transport) explicitly. The upper three layers do not name a PDU in the notes; the conventional term "data" is used.

### 7.6 Advantages of the OSI model

- **Modularity** — each layer has a single well-defined responsibility.
- **Interoperability** — allows heterogeneous systems from different vendors to communicate.
- **Ease of maintenance and upgrading** — one layer can be changed without touching the others.
- **Clear documentation** — the model is a universal vocabulary for network engineers.
- **Foundation for standards** — protocols are specified per layer.
- **Separation of hardware and software concerns** — the upper layers are software, the physical layer is hardware.

### 7.7 Limitations of the OSI model

- **Not a protocol and not an implementation** — it only describes what should happen, not how.
- **Layer boundaries are not always clean in practice** — real protocols often span layers.
- **Not itself a network** — it cannot be implemented to replace a real protocol suite.
- **Functionality is duplicated across models** — TCP/IP performs some jobs (e.g. part of session duty) inside a single layer, so OSI over-specifies some layers.
- **Introduced before the protocols it was to describe** — hence TCP/IP (older) and OSI (newer) do not align.

---

## 8. TCP/IP Protocol Suite

### 8.1 Architecture

- The **TCP/IP protocol suite was developed prior to the OSI model**, therefore the layers in TCP/IP **do not exactly match** those in the OSI model.
- The **original** TCP/IP suite was defined as having **four layers**: **host-to-network, internet, transport, application**.
- When **compared to OSI**, we say TCP/IP is made of **five layers**: **physical, data link, network, transport, application**.
  - The **host-to-network** layer ≈ the **combination of the physical and data link** layers.
  - The **internet** layer ≈ the **network** layer.
  - The **application** layer roughly does the job of the **session, presentation and application** layers, with the **transport** layer in TCP/IP taking care of **part of the duties of the session layer**.
- The **first four layers** provide physical standards, network interfaces, internetworking and transport functions that correspond to the **first four layers of the OSI model**. The **three topmost OSI layers** are represented in TCP/IP by a **single layer called the application layer**.

```mermaid
flowchart TB
    subgraph TCPIP["TCP/IP suite (5 layers as compared with OSI)"]
        A["Application layer<br/>Performs the duties of OSI layers 7, 6, 5 (and part of layer 4)"]
        T["Transport layer<br/>TCP - UDP - SCTP"]
        N["Network (Internet) layer<br/>IP, with ARP, RARP, ICMP, IGMP"]
        D["Data link layer<br/>TCP/IP defines no specific protocol"]
        P["Physical layer<br/>TCP/IP defines no specific protocol"]
    end
    A --> T --> N --> D --> P
```

### 8.2 Layers and protocols

| TCP/IP layer | Content from the PDF |
|---|---|
| **Application** | HTTP, FTP, SMTP, POP3, IMAP, MIME, DNS, SNMP |
| **Transport** | **TCP** (Transmission Control Protocol), **UDP** (User Datagram Protocol), **SCTP** (Stream Control Transmission Protocol) |
| **Network / Internet** | Main protocol: **IP** (Internetworking Protocol). Supporting protocols: **ARP, RARP, ICMP, IGMP** |
| **Data link** | TCP/IP **does not define any specific protocol**; it supports all standard and proprietary protocols |
| **Physical** | TCP/IP **does not define any specific protocol**; a network in a TCP/IP internetwork can be a **LAN or a WAN** |

### 8.3 OSI vs TCP/IP comparison

| # | OSI | TCP/IP |
|---|---|---|
| 1 | Developed **after** the protocols it describes (late 1970s) | Developed **before** the OSI model |
| 2 | 7 layers | **5 layers** (4 in the original definition: host-to-network, internet, transport, application) |
| 3 | **ISO** standard | **Practical / de facto** standard, built on the DARPA (ARPANET) work |
| 4 | Separate **session, presentation, application** layers | All three merged into a single **application** layer; transport layer does part of the session duty |
| 5 | Separate **physical and data link** layers | Combined as **host-to-network** (or physical + data link) |
| 6 | Protocol-independent model | Built around the protocols (IP, TCP, UDP) |
| 7 | Reference model for **understanding and designing** architectures | Actual **implementable suite** that runs on the Internet |
| 8 | Transport layer protocols: TCP, UDP, SCTP | Same transport protocols: TCP, UDP, SCTP |
| 9 | Network layer: IP (concept) | Network layer: **IP** with ARP, RARP, ICMP, IGMP |
| 10 | Strict separation of duties between adjacent layers | Layers often merge duties, e.g. ICMP/DHCP handled in application layer |

> [!IMPORTANT] The classic one-liner
> "**OSI is a reference model; TCP/IP is a protocol suite.** OSI has 7 layers, TCP/IP has 5 (4 originally); the top three OSI layers are merged into TCP/IP's application layer, and the bottom two OSI layers are merged into TCP/IP's host-to-network layer."

---

## 9. Sockets

> [!NOTE] Coverage in the PDF
> The Unit 1 outline lists **"Introduction to Sockets"** but the notes contain **no socket body text** beyond the outline. The socket address concept *is* fully covered in the Unit 2 PDF. The rest of this section is therefore `Additional Reference`.

> **Additional Reference**

A **socket** is an abstraction for the **endpoint of a communication**. In the TCP/IP suite an endpoint is identified by a **socket address**, which is the combination of an **IP address** and a **port number**.

- **IP address** identifies the **host** (interface) on the network.
- **Port number** identifies the **process** (running program) on that host.
- **Socket address = IP address + Port number** — e.g. `192.168.1.10:8080`.

- **Client program (socket)** — creates a socket, then requests a connection to a server.
- **Server program (socket)** — always starts with a socket bound to a **well-known port**, then waits for a client connection.
- When a client requests a service, the client **sends data to the destination socket address**; the reply comes from the **server socket address**, which the client also learns.

```mermaid
sequenceDiagram
    participant A as Client process
    participant CS as Client socket<br/>(IP + ephemeral port)
    participant SS as Server socket<br/>(IP + well-known port)
    participant B as Server process
    A->>CS: request service
    CS->>SS: TCP connection to server socket address
    SS->>B: accept and deliver
    B-->>SS: reply
    SS-->>CS: data + sender socket address
    CS-->>A: deliver to client process
```

> [!TIP] Exam tip
> **"Why is a port number needed at all if we have an IP address?"** → Because a host runs many programs simultaneously. The IP address finds the *computer*; the port number finds the *process* inside that computer. Together they identify a communication endpoint uniquely.


---

## 10. HTTP (15-mark topic)

### 10.1 Definition

> The **Hypertext Transfer Protocol (HTTP)** is a protocol used mainly to **access data on the World Wide Web**.

- HTTP transfers **text data, hypertext, audio, video**, etc.
- HTTP is an **application-layer** protocol of the TCP/IP suite.
- HTTP uses the services of **TCP on well-known port 80**.
- HTTP uses **ASCII characters**.
- A client can directly connect to a server using **TELNET**, which logs into port 80 (the notes' example of typing a request by hand).

> [!WARNING] Port typo in the PDF
> The notes state *"A client can directly connect to a server using TELNET, which logs into port 80."* **TELNET is port 23**; port 80 is HTTP. Write the TELNET example as *"TELNET to port 80, then type the HTTP request line manually"* only if you quote the slide — but give port **23** for TELNET in any table you write.

### 10.2 Client–server model and architecture

- **Client** — the browser; sends a **request message**.
- **Server** — the web server; replies with a **response message**.
- **HTTP transaction**: the client sends a request message; the server sends a response message.

```mermaid
flowchart LR
    U["User"] --> B["Browser<br/>(HTTP client)"]
    B -->|"HTTP request message<br/>port 80 over TCP"| S["Web server<br/>(HTTP server)"]
    S -->|"HTTP response message"| B
    B --> U
```

### 10.3 HTTP Vs FTP and HTTP Vs SMTP (from the PDF)

**HTTP vs FTP**

| Similarities | Differences |
|---|---|
| HTTP also **transfers files** like FTP | HTTP uses only **one TCP connection** to transfer data between client and server |
| HTTP also uses the services of **TCP** | HTTP uses TCP on well-known **port 80**; FTP uses **two** TCP connections — a **data connection** and a **control connection** |

**HTTP vs SMTP**

| Similarities | Differences |
|---|---|
| HTTP transfers data in a format **like SMTP messages** | HTTP messages are **interpreted by the HTTP server and client**, not by humans; SMTP messages are **read and interpreted by humans** |
| — | HTTP messages are **delivered immediately**; SMTP messages are **stored and delivered** |

> [!IMPORTANT] One-line summary from the PDF
> **"HTTP functions as a combination of FTP and SMTP."**

### 10.4 Format of request and response messages

Each message is made of **four sections**.

**Request message** = **request line** + **header lines** + **blank line** + sometimes a **body**.

**Response message** = **status line** + **header lines** + **blank line** + sometimes a **body**.

> The other three sections have the **same names** in both messages, but the similarities are only in the names; they may have **different contents**.

```mermaid
flowchart TB
    subgraph REQ["REQUEST MESSAGE"]
        R1["<b>Request line</b><br/>method URL version"]
        R2["Header lines"]
        R3["Blank line"]
        R4["Body (sometimes)"]
        R1 --- R2 --- R3 --- R4
    end
    subgraph RSP["RESPONSE MESSAGE"]
        S1["<b>Status line</b><br/>version status-code status-phrase"]
        S2["Header lines"]
        S3["Blank line"]
        S4["Body (sometimes)"]
        S1 --- S2 --- S3 --- S4
    end
```

### 10.5 Request line

Three fields separated by **one space**: **method**, **URL**, **version**.

#### Methods (HTTP/1.1)

| Method | Meaning (as per the PDF) |
|---|---|
| **GET** | Most of the time the client uses GET to send a request. In this case the **body of the message is empty** |
| **HEAD** | Used when the client needs only **some information** about the web page from the server, such as the **last time it was modified**. Can also be used to **test the validity of a URL** |
| **PUT** | The **inverse of GET**; allows the client to **post a new web page** on the server (if permitted) |
| **POST** | Like PUT, but used to **send information to the server to be added to the web page or to modify the web page** |

#### URL components

| Part | Purpose |
|---|---|
| **Protocol** | Protocol used to retrieve the document |
| **Host** | Host identifier — the **IP address** of the server or the **unique name** given to the server |
| **Port** | A **16-bit integer**, normally predefined for the client–server application |
| **Path** | Identifies the **location and the name of the file** in the underlying operating system; lists directories from top to bottom followed by the file name |

### 10.6 Status line

- First line of a response message; **three fields separated by spaces** and terminated by a **carriage return and line feed (CRLF)**.
- **Version** — currently 1.1.
- **Status code** — defines the status of the request.
- **Status phrase** — explains the status code **in text form**.

#### Status code classes

| Range | Meaning |
|---|---|
| **1xx** | Informational only |
| **2xx** | Successful request |
| **3xx** | **Redirect** the client to another URL |
| **4xx** | Error **at the client site** |
| **5xx** | Error **at the server site** |

### 10.7 Headers

The header contains additional information exchanged between the client and the server; it can be **one or more header lines**.

| Header type | Contains | Present in |
|---|---|---|
| **General headers** | Information about the message | **Both** request and response |
| **Request headers** | Client's configuration and client's document format | **Request message only** |
| **Response headers** | Server's configuration and special information about the request | **Response message only** |
| **Entity headers** | Information about the **body** of the message | **Response** and some **request** messages |

### 10.8 Persistent and non-persistent connections

- **HTTP version 1.1 specifies a persistent connection by default.**
- In a **persistent connection**, the server **leaves the connection open** for more requests after sending a response. The server can close the connection **at the request of a client** or if a **time-out has been reached**.
- In a **non-persistent connection**, one TCP connection carries **one request–response pair** and is then closed.

```mermaid
flowchart TB
    subgraph NP["Non-persistent (HTTP 1.0 behaviour)"]
        C1["Client"] -->|"open TCP"| S1["Server"]
        S1 -->|"request 1 / response 1<br/>then close"| C1
        C1 -->|"open TCP again"| S1
        S1 -->|"request 2 / response 2<br/>then close"| C1
    end
    subgraph P["Persistent (default in HTTP 1.1)"]
        C2["Client"] -->|"open TCP once"| S2["Server"]
        S2 -->|"response 1"| C2
        C2 -->|"request 2 on same connection"| S2
        S2 -->|"response 2"| C2
        S2 -->|"close on client request or timeout"| C2
    end
```

### 10.9 Request/response sequence (PDF's worked example)

**Example 1 — retrieving a document**

- The **GET** method is used to retrieve an image with the path **`/usr/bin/image1`**.
- The request line shows the **method (GET)**, the **URL**, and the **HTTP version (1.1)**.
- The header has **two lines** showing that the client can accept images in **GIF or JPEG** format.
- The request does **not** have a body.
- The response contains the **status line** and **four lines of header** defining the **date**, **server**, **MIME version** and **length of the document**.
- The **body of the document** follows the header.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as HTTP server (port 80)
    C->>S: GET /usr/bin/image1 HTTP/1.1
    Note right of C: Header accepts GIF or JPEG<br/>No body in the request
    S-->>C: HTTP/1.1 200 OK
    Note right of S: Status line + 4 header lines<br/>(date, server, MIME version, length)
    S-->>C: Body = the image document
```

**Example 2 — sending data to the server**

- The **POST** method is used.
- The request line shows the method (POST), the URL and HTTP version 1.1.
- There are **four lines of headers**. The **request body** contains the input information.
- The response contains the status line and four lines of headers.
- The **created document, a CGI document**, is included as the body.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as HTTP server
    C->>S: POST /cgi-bin/form HTTP/1.1
    Note right of C: 4 header lines + request body (input information)
    S-->>C: Status line + 4 header lines
    S-->>C: Body = created CGI document
```

**TELNET example** — the client connects (logs in), the next three lines show the request: the first is the **request line (GET method)**, the second is the **header (defining the host)**, the third is a **blank terminating the request**. The server response is **seven lines starting with the status line**; the blank line at the end terminates the response. A file of **14,230 lines** is received after the blank line.

### 10.10 HTTP workflow

```mermaid
flowchart TD
    A["User types a URL in the browser"] --> B["DNS resolves the host name<br/>to an IP address (Unit I §13)"]
    B --> C["Browser opens a TCP connection<br/>to the server on port 80"]
    C --> D["Client sends the HTTP request:<br/>request line + headers + blank line + optional body"]
    D --> E["Server processes the request<br/>and may consult the file system / database"]
    E --> F["Server sends the HTTP response:<br/>status line + headers + blank line + optional body"]
    F --> G["Browser renders the document"]
    G -->|"Is the connection still open?<br/>(persistent in HTTP 1.1)"| H["Reuse the same TCP connection<br/>for the next request"]
    H --> D
    G -->|"Connection closed by client or timeout"| I["End of transaction"]
```

### 10.11 Advantages / limitations / applications

**Advantages**
- Simple, stateless, request–response model; universally supported by browsers.
- Persistent connections (HTTP 1.1) reduce the cost of opening repeated TCP connections.
- Works over TCP on a well-known port (80), so it passes through most firewalls.

**Limitations**
- Each object requires a separate request in the non-persistent model → overhead.
- Traditionally **stateless** — the protocol itself keeps no server-side state between requests.
- The notes' comparative limitation: HTTP is interpreted by programs, not humans, and delivers immediately rather than storing and later delivering (the SMTP contrast).

**Applications** — accessing and transferring data on the **World Wide Web**: retrieving documents, images, audio and video.

## 11. FTP

### 11.1 Definition

> **File Transfer Protocol (FTP) is the standard mechanism provided by TCP/IP for copying a file from one host to another.**

- Transferring files from one computer to another is one of the most common tasks in a networking environment; the **greatest volume of data exchange on the Internet today is due to file transfer**.
- FTP uses the services of **TCP** and needs **two TCP connections**:
  - **Well-known port 20** — data connection
  - **Well-known port 21** — control connection
- Before transferring, problems must be solved:
  - the two systems may use **different file name conventions**;
  - the two systems may have **different ways to represent text and data**;
  - the two systems may have **different directory structures**.
  - All of these have been solved by FTP in a simple and elegant approach.

### 11.2 Components

**FTP client has three components**
1. **User interface**
2. **Client control process**
3. **Client data transfer process**

**FTP server has two components**
1. **Server control process**
2. **Server data transfer process**

- **Control connection** is made between the **control processes**; it is **maintained during the entire interactive FTP session**.
- **Data connection** is made between the **data transfer processes**; it is **opened and then closed for each file transferred**.

### 11.3 Why two connections

- **Separation of commands and data transfer makes FTP more efficient.**
- **Commands are very simple** — only a line of command or a line of response at a time; therefore the **control connection uses very simple rules of communication**.
- The **data connection** needs **more complex rules** due to the **variety of data types transferred**.

```mermaid
flowchart TB
    subgraph C["FTP CLIENT"]
        CU["User interface"] --> CC["Client control process"]
        CD["Client data transfer process"]
    end
    subgraph S["FTP SERVER"]
        SC["Server control process"]
        SD["Server data transfer process"]
    end
    CC <==>|"CONTROL CONNECTION<br/>port 21 (well-known)<br/>stays open for the whole session"| SC
    CD <==>|"DATA CONNECTION<br/>port 20 (well-known)<br/>opened and closed for each file"| SD
```

### 11.4 Control connection — two steps

1. The server issues a **passive open** on the **well-known port 21** and waits for a client.
2. The client uses an **ephemeral port** and issues an **active open**.

- The control connection **remains open** during the entire process.
- The **service type** used by the IP protocol is **minimise delay**, because this is an **interactive connection between a human user and a server** — the user types commands and expects responses without significant delay.

```mermaid
sequenceDiagram
    participant S as FTP server
    participant C as FTP client
    S->>S: Passive open on well-known port 21, wait
    C->>C: Choose an ephemeral port
    C->>S: Active open to port 21
    Note over C,S: CONTROL CONNECTION ESTABLISHED<br/>Remains open for the whole session<br/>Service type: minimise delay (interactive)
```

### 11.5 Data connection

To transfer files through the data connection, the client must define:
1. the **type of file** to be transferred,
2. the **structure of the data**, and
3. the **transmission mode**.

#### File type

| Type | Notes |
|---|---|
| **ASCII file** | Text file |
| **EBCDIC file** | Extended Binary Coded Decimal Interchange Code file |
| **Image file** | Binary file |

#### Data structure

| Structure | Description |
|---|---|
| **File structure** (default) | **No structure** — a continuous stream of bytes |
| **Record structure** | The file is divided into **records**; can be used **only with text files** |
| **Page structure** | The file is divided into **pages**, each page having a **page number and a page header**; pages can be stored and accessed **randomly or sequentially** |

#### Transmission mode

| Mode | Description |
|---|---|
| **Stream mode** (default) | Data are delivered from FTP to TCP as a **continuous stream of bytes** |
| **Block mode** | Data can be delivered in **blocks**; **each block is preceded by a 3-byte header** — the first byte is the **block descriptor**, the next two bytes define the **size of the block in bytes** |
| **Compressed mode** | Third mode listed in the notes |

### 11.6 File transfer operations

File transfer in FTP means one of **three** things:
- **Retrieving a file** (server → client)
- **Storing a file** (client → server)
- **Directory listing** (server → client)

```mermaid
flowchart TD
    A["Client sends a command over the<br/>CONTROL connection (port 21)"] --> B{"Command type"}
    B -->|"RETR"| C["Retrieve a file<br/>server to client"]
    B -->|"STOR"| D["Store a file<br/>client to server"]
    B -->|"LIST"| E["Directory listing<br/>server to client"]
    C --> F["Client requests the data port:<br/>type, structure, transmission mode"]
    D --> F
    E --> F
    F --> G["DATA connection opened (port 20)<br/>file transferred / list sent"]
    G --> H["DATA connection closed"]
    H --> I["CONTROL connection remains open<br/>for the next command"]
```

### 11.7 Advantages / limitations / applications

**Advantages**
- Two-connection design keeps the **control channel interactive and simple** while the data channel handles complex data types.
- Efficient for **large transfers** (the PDF notes UDP "is not usually used for a process such as FTP that needs to send bulk data").
- Solves heterogeneity of file names, text representation and directory structures.

**Limitations**
- **Two TCP connections** per session → more overhead than HTTP's single connection.
- **Control and data are on different ports** (21 and 20), which is often blocked by firewalls.
- Security depends on additional mechanisms (the notes compare FTP's TCP usage with HTTP's, and note that "the greatest volume of data exchange" happens here, not that it is secure).

**Applications** — bulk file transfer between hosts, publishing and downloading files, and any application needing file upload/download.

## 12. Electronic Mail

### 12.1 Introduction

- One of the most popular Internet services is **Electronic Mail (e-mail)**.
- **SMTP** is an **internet standard protocol** used for transferring electronic mail messages from one computer to another. It specifies **how two mail systems interact** and **the format of control messages** they exchange to transfer mail.
- Email is used for sending messages that include **text, audio, video** to one or more recipients.
- E-mail is considered a **one-way transaction**.

### 12.2 Architecture and components

The architecture consists of several components:
- **User Agent (UA)**
- **Message Transfer Agent (MTA): SMTP**
- **Message Access Agent (MAA): POP and IMAP**

**User agents**
- Prepare the message and **enclose it in an envelope**.

**Mail transfer agent**
- **Transfers the mail across the Internet**.

### 12.3 The four architectural scenarios (from the PDF)

| Scenario | Situation | Components needed |
|---|---|---|
| **1st** | Sender and receiver are on the **same system** | Only **two user agents** |
| **2nd** | Sender and receiver are on **different systems** | **Two UAs + a pair of MTAs** (client and server) |
| **3rd** | Sender is connected to the mail server via a **LAN or WAN** | **Two UAs + two pairs of MTAs** (client and server) |
| **4th** | **Both** sender and receiver are connected to the mail server via a LAN or WAN | **Two UAs + two pairs of MTAs + a pair of MAAs** — *the most common situation today* |

### 12.4 What is mail?

- **Mail is a text file.**
- **Envelope** — sender address, receiver address, other information.
- **Message** —
  - **Mail header** — defines the sender, the receiver, the **subject** of the message and some other information.
  - **Mail body** — contains the **actual information** in the message.

```mermaid
flowchart TB
    subgraph MAIL["MAIL (text file)"]
        ENV["<b>Envelope</b><br/>sender address<br/>receiver address<br/>other information"]
        subgraph MSG["<b>Message</b>"]
            HDR["<b>Mail header</b><br/>sender, receiver, subject, other info"]
            BODY["<b>Mail body</b><br/>actual information in the message"]
            HDR --- BODY
        end
        ENV --- MSG
    end
```

### 12.5 User agents

- **Command-driven** user agents: **mail, pine, elm**.
- **GUI-based** user agents: **Eudora, Outlook, Netscape**.
- Services of a user agent: preparing the message, creating the envelope, accessing and managing the mailbox.

### 12.6 Push versus pull

- **Push** — the sender's mail server **pushes** the message to the receiver's mail server.
- **Pull** — the receiver's agent **pulls** the message from the mail server using a **message access agent** (POP3 or IMAP).

```mermaid
flowchart LR
    subgraph PUSH["Push (server to server)"]
        A1["Sender MUA"] -->|"SMTP submit"| B1["Sender mail server"]
        B1 -->|"SMTP across the Internet"| C1["Receiver mail server"]
    end
    subgraph PULL["Pull (agent fetches mail)"]
        C2["Receiver mail server"] -->|"POP3 / IMAP"| D2["Receiver MUA"]
    end
```

### 12.7 The four protocols: SMTP, POP3, IMAP, MIME

| Protocol | Full name | Role in the architecture | Direction |
|---|---|---|---|
| **SMTP** | Simple Mail Transfer Protocol | **Message Transfer Agent (MTA)** — transfers mail across the Internet between mail servers and from the user agent to the mail server | Client → server, server → server |
| **POP3** | Post Office Protocol version 3 | **Message Access Agent (MAA)** — accesses the mailbox | Client pulls from server |
| **IMAP4** | Internet Message Access Protocol version 4 | **Message Access Agent (MAA)** — accesses the mailbox, richer than POP3 | Client pulls from server |
| **MIME** | Multipurpose Internet Mail Extensions | **Extends the format** of e-mail so that it can carry **non-text** data (images, audio, video) | Applies to the message format |

> [!NOTE] Terminology discipline
> In the PDF's e-mail section, **POP** and **IMAP** together are the **Message Access Agents**; the slide is titled *"POP3 and IMAP4"*. Do not call SMTP a message access agent.

### 12.8 MIME

- The Unit 1 notes contain a slide set covering: **MIME header**, **data types and subtypes in MIME**, and **content-transfer-encoding**.
- **MIME header** — the extra header fields that describe the non-text content so the receiving mail agent knows how to handle it.
- **Data types and subtypes** — MIME classifies content into a small number of top-level **data types**, each with a number of **subtypes** (for example, a text type with subtypes for plain text and HTML, and a multipart type used to combine different body parts).
- **Content-transfer-encoding** — defines how the body bytes are encoded so that a mail system which can only handle 7-bit text can carry 8-bit binary data.

> **Additional Reference** — for the classic values used in answers:
> Top-level MIME types: **text, image, audio, video, application, message, multipart**.
> Common content-transfer-encoding values: **7bit, 8bit, binary, quoted-printable, base64**.

### 12.9 Complete e-mail workflow (sequence diagram)

```mermaid
sequenceDiagram
    participant A as Sender MUA
    participant C1 as Sender mail server<br/>(SMTP)
    participant C2 as Receiver mail server<br/>(SMTP)
    participant B as Receiver MUA<br/>(POP3 / IMAP)
    A->>A: Compose message, fill envelope<br/>(From, To, Subject, headers, body)
    A->>C1: Submit mail using SMTP
    Note right of A: Push: the sender hands the message<br/>to the sender's mail server
    C1->>C2: SMTP transfer across the Internet
    Note right of C1: Message is stored on the receiver's<br/>mail server until it is collected
    B->>C2: POP3 or IMAP request (pull)
    C2-->>B: Message(s) delivered
    Note right of B: POP3 typically retrieves and removes;<br/>IMAP keeps mail on the server and supports<br/>folders and selective fetching
```

### 12.10 Advantages / limitations / applications

**Advantages**
- Fast, asynchronous, and cheap compared with a telephone conversation.
- Supports **text, audio and video** through MIME.
- Mail is **stored** on the server, so the receiver can read it whenever the recipient is online.

**Limitations**
- Considered a **one-way transaction** (as stated in the PDF).
- Delivery is **not guaranteed instantly**; SMTP mail is stored and delivered, whereas HTTP messages are delivered immediately.
- Requires **two protocols** on the receiving side (SMTP for the transfer, POP3/IMAP for the access), which complicates configuration.

**Applications** — personal and organisational correspondence, automated notifications, and any person-to-person or application-to-person messaging over the Internet.

## 13. DNS (15-mark topic)

### 13.1 Need for DNS

- TCP/IP uses the **IP address** to identify a host in the Internet. An IP address uniquely identifies the **connection** of a host to the Internet.
- **Names are easy to remember**; people prefer to use names instead of numeric addresses.
- Therefore the Internet needs a **directory system** that can **map a name to an address**.
- Names must be **unique** because the addresses are unique.
- TCP/IP uses a **DNS client** and a **DNS server** to map a name to an address.
- **DNS is an internet service that translates domain names into IP addresses.** Every time you use a domain name, a DNS service must translate the name into an IP address.

### 13.2 The PDF's six-step example

*A user wants to use a file transfer client to access the file transfer server running on a remote host. The user knows only the file transfer server name, such as **`afilesource.com`**. However, the TCP/IP suite needs the **IP address** of the file transfer server to make the connection.*

1. The user passes the **host name** to the **file transfer client**.
2. The file transfer client passes the host name to the **DNS client**.
3. Each computer, after being **booted**, knows the address of **one DNS server**. The DNS client sends a message to a DNS server with a **query** that gives the file transfer server name, using the known IP address of the DNS server.
4. The DNS server **responds with the IP address** of the desired file transfer server.
5. The DNS server passes the IP address to the **file transfer client**.
6. The file transfer client now uses the received IP address to access the file transfer server.

### 13.3 Flat vs hierarchical name space

A name space that maps each address to a unique name can be organised in two ways: **flat** or **hierarchical**.

| Name space | Description | Disadvantage / advantage |
|---|---|---|
| **Flat** | A **name is assigned to an address**; a name is a **sequence of characters without structure** | **Cannot be used in a large system such as the Internet** because it must be **centrally controlled** to avoid ambiguity and duplication; names must be carefully selected from a name space with complete control over the binding between names and IP addresses |
| **Hierarchical** | Each name is made of **several parts**: the first part can define the nature of the organisation, the second the **name of the organisation**, the third the **departments** in the organisation, and so on | Scales to the Internet — implemented as a **domain name space** |

### 13.4 Domain name space

- Names are defined in an **inverted-tree structure with the root at the top**.
- The tree can have only **128 levels: level 0 (root) to level 127**.

```mermaid
flowchart TB
    ROOT["Root (level 0, null label)"]
    ROOT --> TLD["Top-level domain<br/>(generic or country)"]
    TLD --> S["Second-level domain<br/>(organisation name)"]
    S --> SUB["Subdomain<br/>(department)"]
    SUB --> H["Host name<br/>afilesource.com"]
    ROOT -.-> C["Country domain<br/>e.g. us"]
    C --> C2["National designation<br/>e.g. ca.us."]
```

### 13.5 Labels, FQDN, PQDN, domains

| Term | Definition |
|---|---|
| **Label** | Each node in the tree has a label, a **string with a maximum of 63 characters**. The **root label is a null string** |
| **FQDN** — fully qualified domain name | A label terminated by a **null string**; contains the **full name of a host**, containing **all labels from the most specific node up to the root** |
| **PQDN** — partially qualified domain name | A label **not** terminated by a null string; starts from a node but **does not reach the root** |
| **Domain** | A **subtree** of the domain name space; the name of the domain is the name of the **node at the top of the subtree** |

- Domain names are always read **from the node, up to the root**. The **last label is the label of the root (null)**.

### 13.6 Distribution of the name space

- The information in the domain name space must be **stored**, but it is very inefficient and unreliable to have just one computer store such a huge amount of information.
- The information is **distributed among computers called DNS servers**.
- The **root** creates as many **domains (subtrees)** as there are **first-level nodes**; DNS allows domains to be divided further into smaller **sub-domains**.
- Each server can be **responsible (authoritative)** for either a large or a small domain.
- Hence there is a **hierarchy of servers in the same way that there is a hierarchy of names**; the **root server contains the whole tree**.

#### Zones, primary and secondary servers

- Since the complete domain name hierarchy cannot be stored on a single server, it is divided among many servers. What a server is **responsible for, or has authority over, is called a zone**.
- **Primary server** — stores a file about the zone for which it is an authority; **creates, maintains and updates** the zone file; stores the zone file on a local disk.
- **Secondary server** — **transfers the complete information** about a zone from another server (primary or secondary) and stores the file on its local disk. It **neither creates nor updates** the zone files; if updating is required it must be done by the primary server, which sends the updated version to the secondary.
- A primary server loads all information from the **disk file**; the secondary server loads all information **from the primary server**.
- When the secondary downloads information from the primary it is called a **zone transfer**.

```mermaid
flowchart TB
    R(("Root server<br/>contains the whole tree"))
    R --> G(("Generic TLD server"))
    R --> C(("Country TLD server"))
    G --> A1(("Authoritative server<br/>zone: example.com<br/><b>primary</b>")) 
    A1 -.->|"zone transfer"| A2(("Secondary copy<br/>loads from primary"))
    C --> B1(("Authoritative server<br/>zone: in<br/><b>primary</b>"))
    B1 -.->|"zone transfer"| B2(("Secondary copy"))
```

### 13.7 DNS on the Internet

On the Internet the domain name space (tree) is divided into **three sections**: **Generic Domains, Country Domains and the Inverse Domain**.

**Generic domains**
- Define registered hosts according to their **generic behaviour**.
- The first level in the generic domains section allows **14 possible labels**.
- Each node in the tree defines a domain, which is an **index to the domain name space database**.

**Country domains**
- Use **two-character country abbreviations** (e.g., `us` for United States).
- Second labels can be **organisational**, or they can be more specific **national designations**. The United States, for example, uses **state abbreviations as a subdivision of `us`** (e.g., `ca.us`).
- **The address `uci.ca.us` can be translated to University of California, Irvine, in the state of California in the United States.**

**Inverse domains**
- Used for **address-to-name mapping** (the reverse direction of resolution).

### 13.8 Name resolution

- **Mapping a name to an address is called name-address resolution.**
- A host that needs to map an address to a name, or a name to an address, calls a DNS client called a **resolver**. The resolver accesses the **closest DNS server** with a mapping request.
- If the server **has the information**, it satisfies the resolver.
- Otherwise, it either **refers the resolver to other servers**, or **asks other servers** to provide the information.
- After the resolver receives the mapping, it **interprets the response** to see whether it is a real resolution or an error, and finally **delivers the result to the process that requested it**.
- A resolution can be either **recursive** or **iterative**.

| Type | Behaviour |
|---|---|
| **Recursive resolution** | The resolver asks one server; that server is responsible for obtaining the full answer, contacting other servers on the client's behalf, and finally returning the final answer |
| **Iterative resolution** | The local server returns the **best answer it currently has** — often a **referral** to a server closer to the answer — and the resolver repeats the query with the next server until it gets the final answer |

### 13.9 DNS resolution sequence (iterative)

```mermaid
sequenceDiagram
    participant H as Host (application<br/>e.g. FTP client)
    participant R as Resolver<br/>(DNS client)
    participant L as Local DNS server
    participant RO as Root DNS server
    participant T as TLD DNS server
    participant A as Authoritative DNS server
    H->>R: 1. Need address of afilesource.com
    R->>L: 2. Query: afilesource.com ?
    L->>RO: 3. Query afilesource.com ?
    RO-->>L: 4. Referral: ask the .com TLD server
    L->>T: 5. Query afilesource.com ?
    T-->>L: 6. Referral: ask the authoritative server
    L->>A: 7. Query afilesource.com ?
    A-->>L: 8. Answer: IP address of afilesource.com
    L-->>R: 9. Response with the IP address
    R-->>H: 10. Deliver the IP address to the application
    Note over H,A: FTP client can now open a connection to the server
```

### 13.10 DNS messages

- DNS has **two types of message: query and response**. Both types have the **same format**.
- The **query message** consists of a **header** and **question records**.
- The **response message** consists of a **header, question records, answer records, authoritative records and additional records**.
- DNS can use the services of **UDP or TCP using well-known port 53**.

```mermaid
flowchart TB
    subgraph Q["QUERY MESSAGE"]
        QH["Header"] --- QQ["Question section<br/>(question records)"]
    end
    subgraph RS["RESPONSE MESSAGE"]
        RH["Header"] --- RQ["Question section<br/>(question records)"]
        RQ --- RA["Answer section<br/>(resource records)"]
        RA --- RAA["Authority section<br/>(resource records)"]
        RAA --- RAR["Additional section<br/>(resource records)"]
    end
    Q -.->|"same format"| RS
```

**Types of records** — there are **two types of records** used in DNS:
- **Question records** — used in the **question section** of the query and response messages.
- **Resource records** — used in the **answer, authoritative and additional information sections** of the response message.

> **Additional Reference** — record types normally quoted: **A** (host name → IP address), **AAAA** (IPv6), **PTR** (IP → name, inverse), **CNAME** (alias), **MX** (mail exchange), **NS** (name server), **SOA** (start of authority).

### 13.11 DNS advantages / limitations / applications

**Advantages**
- Replaces memorised numeric addresses with **human-readable names**.
- **Hierarchical and distributed**, so no single machine holds the whole database.
- Supports **load distribution** through multiple addresses and mail-exchange redirection.

**Limitations**
- Adds **latency** — a name must be resolved before any connection can be made.
- Depends on **at least one reachable DNS server**; misconfiguration makes a host unreachable even though the IP address is correct.
- Cache staleness — a cached record may point to an old address.

**Applications** — Web browsing (HTTP host names), e-mail (MX records), file transfer, and any application that identifies a host by name.

---

## 14. SNMP

### 14.1 Definition and purpose

> **SNMP is a framework for managing devices in an internet using the TCP/IP protocol suite.** It provides a set of fundamental operations for **monitoring and maintaining** an internet.

- SNMP uses the concept of **manager and agent**: a **manager**, usually a host, **controls and monitors** a set of **agents**, usually routers or servers.
- SNMP is an **application-level protocol** in which a few **manager stations** control a set of **agents**.
- The protocol is designed at the **application level** so that it can monitor devices made by **different manufacturers** and installed on **different physical networks**.
- The Unit 2 notes list **SNMP** among the applications for which **UDP** is suitable.

```mermaid
flowchart TB
    M(("MANAGER<br/>(host running the SNMP client program)"))
    subgraph AG["AGENTS (managed devices)"]
        A1(("Agent<br/>router or host running<br/>the SNMP server program"))
        A2(("Agent<br/>router or host"))
        A3(("Agent<br/>router or host"))
    end
    M -->|"SNMP requests:<br/>read / change values"| A1
    M --> A2
    M --> A3
    A1 -->|"Values from the agent database<br/>and trap / warning"| M
    A2 --> M
    A3 --> M
    DB[("Agent database:<br/>performance information")].- A1
```

### 14.2 Managers and agents

- A management station, called a **manager**, is a **host that runs the SNMP client program**.
- A managed station, called an **agent**, is a **router (or a host) that runs the SNMP server program**.
- Management is achieved through **simple interaction** between a manager and an agent.
- The **agent keeps performance information in a database**; the **manager has access to the values in the database**.
- The manager can also **make the router perform certain actions**.

**Management with SNMP is based on three basic ideas:**
1. A manager **checks an agent** by requesting information that reflects the **behaviour of the agent**.
2. A manager **forces an agent to perform a task** by **resetting values** in the agent database.
3. An agent **contributes to the management process** by **warning the manager of an unusual situation**.

### 14.3 The three components of Internet management: SNMP, SMI, MIB

| Protocol | Role (exact wording from the PDF) |
|---|---|
| **SNMP** | **Defines the format of the packets** exchanged between a manager and an agent. It **reads and changes the status of objects** (values of variables) in SNMP packets. Acts like **program coding** — it stores, changes and interprets the values of objects |
| **SMI** (Structure of Management Information) | Defines the **general rules for naming objects**, **defining object types** (including range and length), and **showing how to encode objects and values**. Acts like the **syntax of a programming language** |
| **MIB** (Management Information Base) | For each entity to be managed, defines the **number of objects**, **names them according to the rules defined by SMI**, and **associates a type to each named object**. Creates a set of objects for each entity **in a manner similar to that of a database — mostly metadata, names and types without values**. Acts like **object declaration and definition** |

**Why the object hierarchy needs SMI** — the objects in SNMP form a **hierarchical structure** (an object may have a **parent** object and some **child objects**), and part of a name can be **inherited from the parent**. SMI answers: what **types** of objects are handled, whether **simple or structured types** are handled, **how many simple types** are available, the **sizes**, the **ranges**, and **how each type is encoded**.

### 14.4 Comparing computer programming and network management

| In computer programming | In network management | Protocol |
|---|---|---|
| Rules are defined by the **syntax of the language** | Rules are defined the same way | **SMI** |
| Objects must be **declared and defined** in each specific program; this creates objects using predefined types and **allocates memory locations** | Names each object and defines the type of objects | **MIB** |
| Statements are written to **store values in variables** and change them if needed | **Stores, changes and interprets the values of objects** already declared by MIB, according to the rules defined by SMI | **SNMP** |

### 14.5 SNMP workflow

```mermaid
sequenceDiagram
    participant M as Manager
    participant A as Agent
    participant D as Agent database (MIB objects)
    M->>A: 1. Read request for object values
    A->>D: Fetch current values
    D-->>A: Values
    A-->>M: Response with values (behaviour of the agent)
    M->>A: 2. Write request - set / reset values
    A->>D: Store new value
    D-->>A: Acknowledgement
    A-->>M: Acknowledgement (task performed)
    Note over A,M: 3. Agent-initiated: agent warns the manager<br/>of an unusual situation
    A-->>M: Trap / warning
```

### 14.6 Advantages / limitations / applications

**Advantages**
- **Application-level and vendor-neutral** — can monitor devices from different manufacturers on different physical networks.
- Very **lightweight** — suitable over UDP, so management traffic does not consume heavy transport resources.
- Standardised triad: SNMP + SMI + MIB makes managed objects **self-describing**.

**Limitations**
- **Manager-centric** — most operations are polled; a small number of events are agent-initiated.
- **Simple**, so it offers limited security; the notes make no claim about authentication.
- Object model is **metadata only** — MIB defines names and types, not values.

**Applications** — network **monitoring and maintenance**: fault discovery, performance statistics collection, configuration change and control of routers, switches and servers. The Unit 2 notes also list SNMP as a typical **UDP** application.


---


---

# UNIT II – TRANSPORT LAYER

**Unit II contents in the PDF**

> Introduction – Transport-Layer Protocols: **UDP** – **TCP**: Connection Management – **Flow control** – **Congestion Control** – **Congestion avoidance (DECbit, RED)** – **SCTP** – **Quality of Service**

**Unit II contents in the syllabus:** [[#1. Transport Layer]] · [[#2. Port Numbers]] · [[#3. Socket Addresses]] · [[#4. Encapsulation and Decapsulation]] · [[#5. Multiplexing and Demultiplexing]] · [[#6. Error Control]] · [[#7. UDP  (15-mark topic)]] · [[#8. TCP  (15-mark topic)]] · [[#9. TCP Connection Management  (highest-priority topic)]] · [[#10. TCP Flow Control]] · [[#11. TCP Error Control]] · [[#12. TCP Congestion Control  (15-mark topic)]] · [[#13. DECbit]] · [[#14. RED - Random Early Detection]] · [[#15. SCTP]] · [[#16. Quality of Service (QoS)]]

> [!WARNING] Source limits in the Unit 2 PDF
> - **DECbit, RED and Quality of Service appear only in the introductory outline** — there is no body text for them. Those three sections are written as `Additional Reference`.
> - The Unit 2 PDF **ends on a bare figure caption reading "Half-close"** (p33), but it *does* contain a full **Half-Close** body section earlier (p21), which the notes below use. **Correction to an earlier version of this material:** the TCP header field list is genuine **body text on p15–16** (source port 16, destination port 16, sequence 32, acknowledgment 32, header length 4, six control bits, window 16, checksum 16, urgent pointer 16, options up to 40 bytes) — only the header *layout* and the flag *names* are figures. The **well-known-port table is a figure only** (p9).
> - Everything else below (port ranges, socket addresses, encapsulation, multiplexing, error control, UDP, TCP, connection management, congestion control, SCTP) **is** in the PDF.

---

## 1. Transport Layer

### 1.1 Position in the TCP/IP suite

- The **transport layer is located between the application layer and the network layer**.
- It provides **process-to-process communication** between two application layers, one at the **local host** and the other at the **remote host**.
- The transport layer is responsible for **providing services to the application layer**; it **receives services from the network layer**.

### 1.2 The logical connection

- Communication is provided using a **logical connection**: the two application layers, which can be located in **different parts of the globe**, assume there is an **imaginary direct connection** through which they can send and receive messages.
- **PDF example:** Alice's host in the **Sky Research Company** creates a logical connection with Bob's host in the **Scientific Books Company** at the transport layer. The two companies communicate at the transport layer **as though there is a real connection** between them.
- **Only the two end systems (Alice's and Bob's computers) use the services of the transport layer**; all intermediate routers use **only the first three layers**.

```mermaid
flowchart TB
    subgraph E1["End system 1 - Alice's host<br/>(Sky Research Company)"]
        A1["Application layer"] --> A2["Transport layer"] --> A3["Network layer"] --> A4["Data link layer"] --> A5["Physical layer"]
    end
    subgraph R1["Intermediate router"]
        B1["Network layer"] --> B2["Data link layer"] --> B3["Physical layer"]
    end
    subgraph E2["End system 2 - Bob's host<br/>(Scientific Books Company)"]
        C1["Physical layer"] --> C2["Data link layer"] --> C3["Network layer"] --> C4["Transport layer"] --> C5["Application layer"]
    end
    A5 ==>|"Logical connection exists only between<br/>the two end systems"| C1
    R1 -.->|"routers use only the first three layers"| B3
```

> [!IMPORTANT] The single sentence that wins the mark
> "Only the two end systems use the transport layer; **all intermediate routers use only the first three layers.**"

### 1.3 Process-to-process communication

- The **first duty** of a transport-layer protocol is to provide **process-to-process communication**.
- A **process** is an **application-layer entity (running program)** that uses the services of the transport layer.
- The **network layer** is responsible for communication at the **computer level (host-to-host communication)** and can deliver a message only to the **destination computer**. However, this is an **incomplete delivery** — the message still needs to be handed to the **correct process**. This is where the transport layer takes over.

```mermaid
flowchart LR
    subgraph NL["Network layer delivers host-to-host (INCOMPLETE)"]
        A["Host A"] --> R["Router"] --> B["Host B"]
    end
    B --> P1["Process 1"]
    B --> P2["Process 2"]
    B --> P3["Process 3"]
    TL["<b>Transport layer completes the job:<br/>delivers to the correct PROCESS</b>"] -.->|"selects P2"| P2
```

### 1.4 Transport-layer services

| Service | Purpose |
|---|---|
| **Process-to-process communication** | Delivering the message to the appropriate process (uses **port numbers**) |
| **Connection management** | Connectionless or connection-oriented service |
| **Flow control** | Preventing a fast sender from overwhelming a slow receiver |
| **Error control** | Detecting corruption, loss and duplication; retransmission |
| **Congestion control** | Keeping the offered load below the network's capacity |
| **Multiplexing / demultiplexing** | Sharing one link among many processes, and separating at the destination |

### 1.5 Connectionless and connection-oriented services

- A transport-layer protocol can provide **two types of service**:
  - **Connectionless** — the sender sends packets to the receiver **without any connection establishment**.
  - **Connection-oriented** — the client and the server **first establish a connection** between themselves.

| Feature | Connectionless | Connection-oriented |
|---|---|---|
| Setup | **None** | Connection must be **established first** |
| Each packet | Treated as an **independent packet** | Sent over a **logical path** |
| Delivery | No guarantee | **Reliable, ordered** delivery |
| Example in the suite | **UDP** | **TCP, SCTP** |

### 1.6 The three transport-layer protocols

| Protocol | Nature | When to use it (PDF wording) |
|---|---|---|
| **UDP** | **Unreliable, connectionless** | Used for its **simplicity and efficiency** in applications where **error control can be provided by the application-layer process** |
| **TCP** | **Reliable, connection-oriented** | Can be used in **any application where reliability is important** |
| **SCTP** | **Combines the features of UDP and TCP** | Connection-oriented and reliable like TCP, but **not byte-stream oriented** — it is **message-oriented** like UDP. It can provide a **multi-stream service** using multiple network-layer connections. Suitable for an application that needs **reliability and at the same time needs to remain connected, even if a failure occurs in one network-layer connection** |

```mermaid
flowchart TB
    subgraph TN["Transport layer"]
        U["<b>UDP</b><br/>Connectionless, unreliable<br/>Message-oriented"]
        T["<b>TCP</b><br/>Connection-oriented, reliable<br/>Byte-stream oriented"]
        S["<b>SCTP</b><br/>Connection-oriented, reliable<br/>Message-oriented + multistreaming + multihoming"]
    end
    A["Application layer"] --> TN
    TN --> N["Network layer (IP)"]
```

---

## 2. Port Numbers

### 2.1 Purpose

- A transport-layer protocol usually has several responsibilities. One is to create **process-to-process communication**; these protocols use **port numbers** to accomplish this.
- **Port numbers provide end-to-end addresses at the transport layer** and allow **multiplexing and demultiplexing** at this layer, **just as IP addresses do at the network layer**.
- The **destination IP address defines the host** among the different hosts in the world. After the host has been selected, the **port number defines one of the processes** on this host.
- In the TCP/IP protocol suite, **port numbers are integers between 0 and 65,535 (16 bits)**.

### 2.2 Client and server port numbers

- A process on the local host, called a **client**, needs services from a process usually on the remote host, called a **server**.
- A remote computer can run **several server programs at the same time**, just as several local computers can run one or more client programs at the same time.
- For communication we must define **local host, local process, remote host, and remote process**. Local and remote hosts are defined using **IP addresses**; to define the processes we need a second identifier — the **port number**.

**Client port — ephemeral**
- The client program defines itself with a port number called the **ephemeral port number**.
- *Ephemeral* means **"short-lived"**, used because the life of a client is normally short.
- An ephemeral port number is recommended to be **greater than 1023** for some client/server programs to work properly.
- **PDF example:** the *daytime* client process can use an ephemeral (temporary) port number, **52,000**, to identify itself.

**Server port — well-known**
- The server process must also define itself with a port number, but this number **cannot be chosen randomly**.
- If the server assigned a random number, the client process wanting to use its services **would not know the port number**.
- One solution would be to send a special packet and request the port number — but this **creates more overhead**. TCP/IP therefore uses **universal port numbers for servers**, called **well-known port numbers**.
- **Exceptions:** there are also clients assigned well-known port numbers (e.g. the daytime client is itself a well-known client program).
- **PDF example:** the daytime **server** process must use the well-known (permanent) port number **13**.
- **Every client process knows the well-known port number** of the corresponding server process.

### 2.3 IANA port number ranges

| Range | Class | Who controls it | Use |
|---|---|---|---|
| **0 – 1023** | **Well-known ports** | Assigned and controlled by **ICANN** | Standard server processes (HTTP 80, FTP 21, DNS 53) |
| **1024 – 49,151** | **Registered ports** | **Not** assigned or controlled by ICANN; they can only be **registered with ICANN to prevent duplication** | Registered applications |
| **49,152 – 65,535** | **Dynamic (or private) ports** | **Neither controlled nor registered** | Used as **temporary or private** port numbers, e.g. ephemeral client ports |

```mermaid
flowchart TB
    subgraph R1["0 - 1023  WELL-KNOWN PORTS<br/>Assigned and controlled by ICANN"]
        P1["HTTP 80<br/>FTP 21<br/>DNS 53"]
    end
    subgraph R2["1024 - 49151  REGISTERED PORTS<br/>Not controlled by ICANN; registered to prevent duplication"]
        P2["Application-specific registrations"]
    end
    subgraph R3["49152 - 65535  DYNAMIC / PRIVATE PORTS<br/>Neither controlled nor registered"]
        P3["Ephemeral / temporary ports<br/>(PDF example: daytime client uses 52000)"]
    end
    R1 --> R2 --> R3
```

> [!IMPORTANT] Exam-ready comparison
> - **Well-known** = *permanently assigned* to a standard service, controlled by **ICANN**, 0–1023.
> - **Registered** = *not controlled* by ICANN but **registered** so that numbers are not duplicated, 1024–49,151.
> - **Dynamic/private** = *free for temporary use*, e.g. client ephemeral ports, 49,152–65,535.
> - Total port number space = **0 to 65,535 = 16 bits**.

### 2.4 Well-known ports appearing in these notes

| Port | Service | Where it appears |
|---|---|---|
| **80** | HTTP | Unit 1 §10 — "HTTP uses the services of TCP on well-known port 80" |
| **20** | FTP **data** connection | Unit 1 §11 |
| **21** | FTP **control** connection | Unit 1 §11 |
| **53** | **DNS** (over UDP or TCP) | Unit 1 §13 — "DNS can use the services of UDP or TCP using the well-known port 53" |
| **13** | Daytime **server** (well-known example) | Unit 2 §2 |
| **52,000** | Daytime **client** ephemeral example | Unit 2 §2 |

> **Additional Reference** — other standard ports normally quoted in transport-layer answers: **25** SMTP, **110** POP3, **143** IMAP, **23** TELNET, **161/162** SNMP, **67/68** DHCP, **520** RIP, **179** BGP. The Unit 2 notes include a "well-known ports used with UDP and TCP" **figure**; these additional values are not in the extractable text and are provided for completeness only.

---

## 3. Socket Addresses

- A transport-layer protocol in the TCP suite needs **both the IP address and the port number, at each end, to make a connection**.
- **The combination of an IP address and a port number is called a socket address.**
- The **client socket address defines the client process uniquely**, just as the **server socket address defines the server process uniquely**.

$$
\text{Socket address} = \text{IP address} + \text{Port number}
$$

```mermaid
flowchart LR
    subgraph CS["Client socket address"]
        C1["IP address<br/>finds the client host"] --- C2["Port number<br/>finds the client process"]
    end
    subgraph SS["Server socket address"]
        S1["IP address<br/>finds the server host"] --- S2["Port number<br/>finds the server process"]
    end
    CS -->|"a TCP connection needs both ends"| SS
```

```mermaid
flowchart TB
    H1["Client host"] --> A1["IP 192.168.1.10"]
    A1 --> A2["Port 52000<br/>(ephemeral)"]
    A2 --> X["<b>Client socket address<br/>192.168.1.10 : 52000</b>"]
    H2["Server host"] --> B1["IP 93.184.216.34"]
    B1 --> B2["Port 80<br/>(well-known)"]
    B2 --> Y["<b>Server socket address<br/>93.184.216.34 : 80</b>"]
    X --> CONN["Connection identified by<br/>the PAIR of socket addresses"]
    Y --> CONN
```

> [!TIP] Exam tip
> **"What is the difference between an IP address and a socket address?"** → An IP address identifies only the **host/interface**. A socket address adds the **port number** and therefore identifies a specific **process (endpoint)** uniquely, which is what the transport layer needs for process-to-process delivery.

---

## 4. Encapsulation and Decapsulation

### 4.1 Encapsulation (sender site)

- To send a message from one process to another, the transport-layer protocol **encapsulates and decapsulates** messages.
- **Encapsulation happens at the sender site.** When a process has a message to send, it passes the message to the transport layer **along with a pair of socket addresses** and some other pieces of information, which depend on the transport-layer protocol.
- The transport layer receives the data and **adds the transport-layer header**.
- The packets at the transport layer in the Internet are called **user datagrams, segments, or packets**, depending on which transport-layer protocol is used. In general discussion, transport-layer payloads are referred to as **packets**.

### 4.2 Decapsulation (receiver site)

- **Decapsulation happens at the receiver site.** When the message arrives at the destination transport layer, the **header is dropped**, and the transport layer **delivers the message to the process running at the application layer**.
- The **sender socket address is passed to the process** in case it needs to respond to the message received.

### 4.3 The nesting of headers

| Layer | Unit added | Resulting unit (PDU) |
|---|---|---|
| Application | — | **Application data / message** |
| Transport | **Transport header** | **Segment** (TCP) or **user datagram** (UDP) |
| Network | **IP header** | **Packet / IP datagram** |
| Data link | **Header + trailer** | **Frame** |
| Physical | Bits encoded into signals | **Bits on the medium** |

```mermaid
flowchart TD
    A["<b>Application data</b>"] --> B["<b>Segment</b> / user datagram<br/>= application data + transport header"]
    B --> C["<b>Packet</b> (IP datagram)<br/>= segment + IP header"]
    C --> D["<b>Frame</b><br/>= packet + data-link header + trailer"]
    D --> E["<b>Bits</b><br/>= frame encoded into electrical or optical signals"]
    E --> F(["Transmission medium"])
```

```mermaid
flowchart TD
    F2(["Transmission medium"]) --> E2["<b>Bits</b> received"]
    E2 --> D2["<b>Frame</b> — layer 2 removes header and trailer"]
    D2 --> C2["<b>Packet</b> — layer 3 removes the IP header"]
    C2 --> B2["<b>Segment</b> / user datagram — layer 4 removes the transport header"]
    B2 --> A2["<b>Application data</b> delivered to the correct process<br/>(sender socket address is also passed)"]
```

> [!IMPORTANT] Remember the order
> Encapsulation: **data → segment → packet → frame → bits**. Decapsulation is the **exact reverse**. The transport layer is the one that turns a *process-level message* into a *packet the network can carry*, and it is the one that turns that packet back into a message for the right process.

---

## 5. Multiplexing and Demultiplexing

### 5.1 Definitions

- Whenever an entity **accepts items from more than one source**, this is referred to as **multiplexing (many-to-one)**.
- Whenever an entity **delivers items to more than one source**, this is referred to as **demultiplexing (one-to-many)**.
- **The transport layer at the source performs multiplexing; the transport layer at the destination performs demultiplexing.**

### 5.2 Multiplexing — many to one

```mermaid
flowchart LR
    P1["Process 1"] --> S1["Sending transport layer<br/>adds its own header<br/>(multiplexing)"]
    P2["Process 2"] --> S1
    P3["Process 3"] --> S1
    S1 --> N["One IP packet / one network link"]
    N --> R1["Receiving transport layer<br/>(demultiplexing)"]
    R1 --> Q1["Process 1"]
    R1 --> Q2["Process 2"]
    R1 --> Q3["Process 3"]
```

### 5.3 Demultiplexing — one to many

At the destination, the transport layer reads the **destination port number** in the incoming header and delivers the payload **only** to the matching process. Ports on the same host are what make this possible.

```mermaid
flowchart TB
    IN(["Incoming packets from the network"]) --> T{"Destination port number<br/>in the header?"}
    T -->|"80"| W["Web server process"]
    T -->|"21"| F["FTP control process"]
    T -->|"53"| D["DNS server process"]
    T -->|"52000"| C["The client process that owns that ephemeral port"]
```

| Direction | Meaning | Where it happens |
|---|---|---|
| **Multiplexing** | **Many → one** — several processes share one link/port | At the **source** transport layer |
| **Demultiplexing** | **One → many** — one incoming stream is delivered to the right process among many | At the **destination** transport layer |

> [!TIP] Exam phrase
> "Port numbers provide end-to-end addresses at the transport layer and allow **multiplexing and demultiplexing** at this layer, **just as IP addresses do at the network layer**." — use this exact analogy; it earns the mark for the relationship between ports and IP addresses.

---

## 6. Error Control

### 6.1 Why error control is needed

- On the Internet, the underlying **network layer (IP) is unreliable**, so we need to make the transport layer **reliable** if the application requires reliability.
- **Reliability can be achieved by adding error control services to the transport layer.**

**Error control at the transport layer is responsible for:**
1. **Detecting and discarding corrupted packets.**
2. **Keeping track of lost and discarded packets and resending them.**
3. **Recognising duplicate packets and discarding them.**
4. **Buffering out-of-order packets until the missing packets arrive.**

```mermaid
flowchart TB
    Q1["1. Corruption"] --> F["Error control<br/>at the transport layer"]
    Q2["2. Loss / discard"] --> F
    Q3["3. Duplication"] --> F
    Q4["4. Out-of-order delivery"] --> F
    F --> R1["Detect and discard corrupted packets"]
    F --> R2["Track lost packets and resend"]
    F --> R3["Recognise and discard duplicates"]
    F --> R4["Buffer out-of-order packets until the gap is filled"]
```

### 6.2 Sequence numbers

- Error control requires that the sending transport layer knows **which packet is to be resent** and the receiving transport layer knows **which packet is a duplicate**, or **which packet has arrived out of order**. This can be done if the **packets are numbered**.
- A **sequence number field** is added to the transport-layer packet to hold the number of the packet.
- When a packet is **corrupted or lost**, the receiving transport layer can inform the sending transport layer to **resend** that packet **using the sequence number**.
- The receiver can also **detect duplicate packets if two received packets have the same sequence number**.
- **Out-of-order packets can be recognised by observing gaps in the sequence numbers.**
- Packets are numbered sequentially, but a limit is needed. If the header allows **$m$ bits** for the sequence number, the sequence numbers range from **0 to $2^m - 1$**.

$$
\text{Sequence number range} = 0 \ldots (2^{m} - 1)
$$

### 6.3 Acknowledgment, timer and retransmission

- Both positive and negative signals can be used for error control, but the notes discuss only **positive signals**, which are more common at the transport layer.
- The receiver can send an **acknowledgment (ACK)** for **each of a collection of packets** that have arrived safe and sound, and can simply **discard the corrupted packets**.
- The sender can **detect lost packets if it uses a timer**. When a packet is sent, the sender **starts a timer**. **If an ACK does not arrive before the timer expires, the sender resends the packet.**
- **Duplicate packets can be silently discarded** by the receiver.
- **Out-of-order packets** can either be **discarded** (to be treated as lost packets by the sender) or **stored until the missing one arrives**.

### 6.4 Complete error-control workflow

```mermaid
flowchart TD
    A["Sender numbers the data and<br/>adds a sequence number to each packet"] --> B["Sender transmits the packet"]
    B --> C["Sender STARTS A TIMER for this packet"]
    C --> D{"Packet corrupted?"}
    D -->|"Yes - detected by the checksum"| E["Receiver DISCARDS the packet<br/>(no ACK is sent)"]
    E --> F["Timer expires - no ACK received"]
    D -->|"No"| G{"Sequence number is a duplicate?"}
    G -->|"Yes"| H["Receiver silently DISCARDS the duplicate"]
    H --> I["Sender's timer may expire -<br/>sender resends; receiver discards again"]
    G -->|"No"| J{"Is there a GAP in the sequence numbers?"}
    J -->|"Yes - out of order"| K["Receiver BUFFERS the out-of-order packet<br/>until the missing packet arrives"]
    J -->|"No - in order"| L["Receiver sends an <b>ACK</b><br/>for the packet"]
    K --> L
    L --> M["ACK reaches the sender before the timer expires"]
    M --> N["Timer is stopped; packet is purged from the buffer"]
    F --> O["Sender RESENDS the packet"]
    O --> D
```

### 6.5 The four problems and the mechanism for each

| Problem | Detection mechanism | Action |
|---|---|---|
| **Corruption** | **Checksum** | Receiver **discards** the packet silently |
| **Loss** | **Timer expires** without an ACK | Sender **resends** |
| **Duplication** | **Same sequence number** seen twice | Receiver **silently discards** the duplicate |
| **Out-of-order** | **Gap** observed in the sequence numbers | Receiver **buffers** until the missing packet arrives (or discards, treating it as lost) |

> [!IMPORTANT] Distinguish this from flow control
> **Error control** answers *"did the data arrive intact, once, and in order?"*. **Flow control** answers *"is the receiver able to accept more right now?"*. Both are transport-layer duties; see [[#10. TCP Flow Control]].


---

## 7. UDP (15-mark topic)

### 7.1 Definition

> The **User Datagram Protocol (UDP)** is a **connectionless, unreliable** transport protocol.

- It **does not add anything to the services of IP** except to provide **process-to-process communication instead of host-to-host communication**.
- It requires **little overhead** and offers **fast delivery**.
- The UDP packet is called a **user datagram**.
- UDP has **no flow- or error-control mechanism**; its only attempt at error control is the **checksum**.
- A user datagram is **encapsulated in the data field of an IP datagram**.
- UDP uses **multiplexing and demultiplexing** to handle outgoing and incoming user datagrams.

### 7.2 Characteristics

- **Connectionless** — each user datagram sent by UDP is an **independent datagram**; there is **no relationship** between different user datagrams.
- **Unreliable** — no acknowledgment, no retransmission, no order guarantee.
- **Message-oriented** — each datagram carries a discrete message; message boundaries are preserved.
- **Multiplexing / demultiplexing** via **socket addresses**.
- **Small header** (8 bytes) → low overhead and fast delivery.
- Supports **multicasting** (embedded in UDP software, **not** in TCP software).

### 7.3 Datagram format

- UDP packets, called **user datagrams**, have a **fixed-size header of 8 bytes made of four fields, each of 2 bytes**.

| # | Field | Size | Purpose |
|---|---|---|---|
| 1 | **Source port number** | 16 bits (2 bytes) | Port number of the **sending** process |
| 2 | **Destination port number** | 16 bits (2 bytes) | Port number of the **receiving** process |
| 3 | **Length** | 16 bits (2 bytes) | **Total length of the user datagram = header + data** |
| 4 | **Checksum** | 16 bits (2 bytes) | Optional error-detection field covering pseudoheader + header + data |

- The 16 bits of the length field can define a total length of **0 to 65,535 bytes**. However, the total length must be **less**, because a UDP user datagram is stored inside an IP datagram whose total length is 65,535 bytes.
- The **length covers the header and the data together** — it is not the data length alone.

```mermaid
flowchart TB
    subgraph UDP["UDP datagram - header 8 bytes (4 fields x 2 bytes) + data"]
        direction LR
        F1["<b>Source Port</b><br/>16 bits"]
        F2["<b>Destination Port</b><br/>16 bits"]
        F3["<b>Length</b><br/>16 bits"]
        F4["<b>Checksum</b><br/>16 bits (optional)"]
        DATA["<b>Data</b><br/>(payload from the application)"]
    end
    F1 --- F2 --- F3 --- F4
    F4 --- DATA
    UDP --> IP["Encapsulated in the DATA field of an <b>IP datagram</b>"]
```

| Field | Bytes | Bits |
|---|---|---|
| Source port | 2 | 16 |
| Destination port | 2 | 16 |
| Length | 2 | 16 |
| Checksum | 2 | 16 |
| **Header total** | **8** | **64** |

### 7.4 Checksum calculation

- The UDP **checksum calculation includes three sections**:
  1. a **pseudoheader**,
  2. the **UDP header**,
  3. **data coming from the application layer**.

- The **pseudoheader** is the part of the header of the **IP packet** in which the user datagram is to be encapsulated, **with some fields filled with 0s**.

```mermaid
flowchart LR
    A["<b>1. Pseudoheader</b><br/>(IP header fields, some filled with 0s)"] --- B["<b>2. UDP header</b><br/>8 bytes"] --- C["<b>3. Application data</b>"] --> S["Sum all words<br/>and take the one's complement"]
```

> [!IMPORTANT] Size limits that come straight from the notes
> - **Total length field:** 0 – 65,535 bytes, but the real maximum is smaller because the whole datagram must fit in an IP datagram.
> - **Maximum message a process can send using UDP:** **65,507 bytes** = 65,535 − 8 (UDP header) − 20 (IP header).
> - Only processes sending **short messages (less than 65,507 bytes)** can use UDP.

### 7.5 UDP services

**Process-to-process communication**
- UDP provides process-to-process communication using **socket addresses** — a combination of **IP addresses and port numbers**.

**Connectionless service**
- Each user datagram is an **independent datagram**; there is **no relationship** between different user datagrams.
- The user datagrams are **not numbered**.

**Flow control**
- UDP is a very simple protocol. There is **no flow control**, and hence **no window mechanism**. The **receiver may overflow** with incoming messages.

**Error control**
- There is **no error-control mechanism in UDP except the checksum**. This means the **sender does not know if a message has been lost or duplicated**. When the receiver detects an error through the checksum, the **user datagram is silently discarded**.

**Congestion control**
- Since UDP is a **connectionless** protocol, it **does not provide congestion control**.

**Encapsulation and decapsulation**
- To send a message from one process to another, the UDP protocol **encapsulates and decapsulates** messages.

### 7.6 Applications of UDP

| Application | Why UDP suits it (PDF wording) |
|---|---|
| **Simple request–response** processes | Little concern for flow and error control. *Not* usually used for a process such as **FTP** that needs to send bulk data |
| **Processes with internal flow- and error-control** | e.g. **TFTP (Trivial File Transfer Protocol)** includes flow and error control, so it can easily use UDP |
| **Multicasting** | Multicasting capability is **embedded in the UDP software** but **not** in the TCP software |
| **Management processes** | e.g. **SNMP** |
| **Route updating protocols** | e.g. **RIP (Routing Information Protocol)** |
| **Interactive real-time applications** | Applications that **cannot tolerate uneven delay** between sections of a received message |

### 7.7 Advantages / limitations

**Advantages**
- **Very small header** (8 bytes) → low overhead.
- **No connection setup** → no delay before the first byte.
- **Fast delivery**; datagrams are sent independently, so a lost datagram does not block later ones.
- Supports **broadcast and multicast**; useful for real-time and management traffic.

**Limitations**
- **Unreliable** — no acknowledgment, retransmission, or ordering.
- **No flow control** — the receiver can overflow.
- **No congestion control** — a UDP source can flood the network.
- **Short messages only** (< 65,507 bytes) — not suitable for bulk data such as FTP.
- Message size and boundaries are not negotiable; fragmentation may occur if the datagram is too large for the path.

## 8. TCP (15-mark topic)

### 8.1 Definition

> **Transmission Control Protocol (TCP) is a connection-oriented, reliable protocol.**

- **Connection-oriented** — TCP creates a **virtual connection** between two TCPs to send data. TCP explicitly defines **connection establishment, data transfer, and connection teardown** phases to provide a connection-oriented service.
- **Reliable** — to achieve this goal, TCP uses **checksum** (for error detection), **retransmission** of lost or corrupted packets, **cumulative and selective acknowledgments**, and **timers**. In addition, TCP uses **flow and error control** mechanisms at the transport level.

### 8.2 TCP services

| Service | Explanation (from the PDF) |
|---|---|
| **Process-to-process communication** | Using **port numbers** |
| **Stream delivery service** | TCP allows the sending process to deliver data as a **stream of bytes** and the receiving process to obtain data as a **stream of bytes** |
| **Full-duplex communication** | Data can flow in **both directions at the same time**; each endpoint has its own **sending and receiving buffer** |
| **Multiplexing and demultiplexing** | Like UDP, at sender and receiver respectively — but a **connection must be established for each pair of processes** |
| **Connection-oriented service** | Three phases: establish → exchange data → terminate |
| **Reliable service** | Uses an **acknowledgment mechanism** to check the safe and sound arrival of data |
| **Encapsulation** | A TCP segment encapsulates data from the application; the segment is encapsulated in an **IP datagram**, which in turn is encapsulated in a **frame** at the data-link layer |

### 8.3 Stream delivery service

- TCP is a **stream-oriented protocol** (unlike UDP).
- The sending process **produces (writes to)** the stream; the receiving process **consumes (reads from)** it.
- TCP creates an environment in which the two processes seem to be connected by an **imaginary "tube"** that carries their bytes across the Internet.
- There are **no message boundaries** — the receiver does not see the sender's message boundaries, only a byte stream.

```mermaid
flowchart LR
    A["Sending process<br/>writes bytes"] --> B["Send buffer<br/>(circular array of 1-byte locations)"]
    B --> C["Network: TCP segments"]
    C --> D["Receive buffer<br/>(circular array)"]
    D --> E["Receiving process<br/>reads bytes"]
    A -.->|"imaginary 'tube' of bytes"| E
```

### 8.4 Sending and receiving buffers

- Because the sending and receiving processes may **not write or read data at the same rate**, TCP needs **buffers** for storage.
- There are **two buffers** — the **sending buffer** and the **receiving buffer**, **one for each direction**.
- One way to implement a buffer is a **circular array of 1-byte locations**.

**Sending buffer — three types of chambers**
| Chamber | Contents |
|---|---|
| **White section** | **Empty** chambers that can be filled by the sending process (the producer) |
| **Coloured area** | Bytes that have been **sent but not yet acknowledged**; the TCP sender **keeps these bytes in the buffer until it receives an acknowledgment** |
| **Shaded area** | Bytes **to be sent** by the sending TCP |

**Receiving buffer — two areas**
| Area | Contents |
|---|---|
| **White area** | **Empty** chambers to be filled by bytes **received from the network** |
| **Coloured sections** | **Received bytes** that can be **read by the receiving process** |

```mermaid
flowchart TB
    subgraph SB["Sending buffer (circular)"]
        direction LR
        S1["Empty chambers<br/>(to be filled by the process)"] --- S2["Bytes to be sent<br/>(shaded)"] --- S3["Sent but NOT acknowledged<br/>(kept until ACK)"]
    end
    SEG["TCP segments are created<br/>from the bytes in the buffer"] --> IP["IP datagram"]
    subgraph RB["Receiving buffer (circular)"]
        direction LR
        R1["Empty chambers<br/>(to be filled from the network)"] --- R2["Received bytes<br/>(readable by the process)"]
    end
```

### 8.5 Segments

- At the transport layer, TCP groups a number of bytes together into a packet called a **segment**.
- TCP adds a **header** to each segment (for control purposes) and delivers the segment to the **network layer** for transmission.
- Segments are **encapsulated in an IP datagram** and transmitted.
- The segment consists of a **header of 20 to 60 bytes**, followed by data from the application program. The header is **20 bytes if there are no options** and **up to 60 bytes if it contains options**.

### 8.6 Segment format

```mermaid
flowchart TB
    subgraph TCP["TCP segment - header 20 to 60 bytes + data"]
        direction TB
        R1["<b>Row 1</b>  Source Port Address (16 bits)  /  Destination Port Address (16 bits)"]
        R2["<b>Row 2</b>  Sequence Number (32 bits)"]
        R3["<b>Row 3</b>  Acknowledgment Number (32 bits)"]
        R4["<b>Row 4</b>  Header Length (4 bits)  /  Reserved  /  Control flags (8 bits)  /  Window Size (16 bits)"]
        R5["<b>Row 5</b>  Checksum (16 bits)  /  Urgent Pointer (16 bits)"]
        R6["<b>Row 6</b>  Options (0 to 40 bytes) — optional"]
        R7["<b>Data</b> from the application program"]
    end
    R1 --- R2 --- R3 --- R4 --- R5 --- R6 --- R7
```

| Field | Size | Purpose |
|---|---|---|
| **Source port address** | 16 bits | Port number of the application program in the host that is **sending** the segment |
| **Destination port address** | 16 bits | Port number of the application program in the host that is **receiving** the segment |
| **Sequence number** | 32 bits | Number assigned to the **first byte of data** contained in this segment. Numbering starts with a **randomly generated number** |
| **Acknowledgment number** | 32 bits | Defines the **number of the next byte** a party **expects to receive**. The acknowledgment number is **cumulative** |
| **Header length** | 4 bits | Number of **4-byte words** in the TCP header; the header length can be between **20 and 60 bytes** |
| **Reserved / Control (flags)** | 1 bit + 8 bits | **Six control bits or flags**; one or more can be set at a time. They enable **flow control, connection establishment and termination, connection abortion, and the mode of data transfer** |
| **Window size** | 16 bits (rwnd) | Defines the **window size of the sending TCP in bytes** |
| **Checksum** | 16 bits | Error detection. **Mandatory in TCP** (optional in UDP). The same **pseudoheader** is added; for TCP the value of the **protocol field is 6** |
| **Urgent pointer** | 16 bits | Valid **only if the urgent flag is set**; used when the segment contains **urgent data** |
| **Options** | 0 – 40 bytes | Up to **40 bytes of optional information** |
| **Data** | variable | Data from the application program |

> [!NOTE] About the flag values
> The Unit 2 notes show a figure of the **six control bits (flags)** but do not list their names as extractable text. The standard six — **URG, ACK, PSH, RST, SYN, FIN** — are provided below as `Additional Reference`, since the notes state only that there are **six** and that they enable flow control, connection establishment and termination, connection abortion and the mode of data transfer.

> **Additional Reference** — the six TCP flags:

| Flag | Full form | Purpose |
|---|---|---|
| **URG** | Urgent | Urgent pointer is meaningful |
| **ACK** | Acknowledgment | The acknowledgment number field is meaningful |
| **PSH** | Push | Deliver the data to the receiving application immediately |
| **RST** | Reset | Abort the connection abnormally |
| **SYN** | Synchronize | Used in connection establishment; **consumes one sequence number** |
| **FIN** | Finish | No more data from the sender; used in connection termination; **consumes one sequence number** |

### 8.7 Encapsulation of a TCP segment

```mermaid
flowchart TB
    A["<b>Application data</b>"] --> B["+ <b>TCP header</b> (20-60 bytes) → <b>Segment</b>"]
    B --> C["+ <b>IP header</b> → <b>IP datagram / packet</b>"]
    C --> D["+ <b>Data-link header and trailer</b> → <b>Frame</b>"]
    D --> E["<b>Physical layer</b>: bits on the medium"]
```

### 8.8 TCP features — sequence number and acknowledgment number

- **Sequence number** — the value in the sequence number field of a segment defines the **number assigned to the first data byte** contained in that segment.
- **Acknowledgment number** — the value in the acknowledgment field defines the **number of the next byte a party expects to receive**. The acknowledgment number is **cumulative**.

> [!IMPORTANT] Two rules about sequence numbers in control segments (from the PDF)
> - A **SYN segment cannot carry data, but it consumes one sequence number** because it needs to be acknowledged.
> - A **SYN + ACK segment cannot carry data but does consume one sequence number**.
> - An **ACK segment, if carrying no data, consumes no sequence number**.
> - A **FIN segment consumes one sequence number if it does not carry data**.
> - A **FIN + ACK segment consumes one sequence number if it does not carry data**.

### 8.9 Advantages / limitations / applications

**Advantages**
- **Reliable** delivery with checksum, retransmission, cumulative and selective ACKs, and timers.
- **Connection-oriented** — the connection is explicitly established and torn down.
- **Flow control** protects the receiver.
- **Congestion control** protects the network.
- **Full-duplex** with independent buffers in each direction.

**Limitations**
- **Byte-stream oriented** — no message boundaries; the application must do its own framing.
- **Header of 20 to 60 bytes** and connection setup cost → more overhead than UDP.
- **Head-of-line blocking** — a lost segment holds up the bytes behind it.
- Connection state consumes memory on both ends.

**Applications** — HTTP, FTP, e-mail (SMTP), Telnet, SSH, and anything else where **reliability is important**.

---

## 9. TCP Connection Management (highest-priority topic)

### 9.1 Connection-oriented service

> **TCP is connection-oriented.** As discussed before, a connection-oriented transport protocol **establishes a logical path between the source and destination**. All the segments belonging to a message are then **sent over this logical path**.

- When a process at site A wants to send to and receive data from another process at site B, **three phases** occur:
  1. The two TCPs **establish a logical connection** between them.
  2. Data are **exchanged in both directions**.
  3. The connection is **terminated**.
- **TCP transmits data in full-duplex mode.** When two TCPs in two machines are connected, they are able to **send segments to each other simultaneously**. This implies that **each party must initialise communication and get approval from the other party before any data are transferred**.

### 9.2 The states (FSM)

- All connections **start in the CLOSED state**; as the connection progresses it moves **from state to state** according to the arcs. Each arc is **labelled with a tag of the form event/action**.
- When the server opens a connection it first invokes a **passive open** on TCP, which causes TCP to move to the **LISTEN** state.
- Later, the **client does an active open**, which causes its end of the connection to **send a SYN segment** to the server and to move to the **SYN-SENT** state.
- When the SYN segment arrives at the server, it moves to the **SYN-RCVD** state and responds with a **SYN + ACK** segment.
- The arrival of this segment causes the **client to move to the ESTABLISHED state** and to send an **ACK** back to the server.
- When this ACK arrives, the **server finally moves to the ESTABLISHED state**.
- TCP is specified as a **finite state machine (FSM)**.

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: server passive open
    LISTEN --> SYN_RCVD: SYN segment arrives / reply with SYN+ACK
    CLOSED --> SYN_SENT: client active open / send SYN
    SYN_SENT --> SYN_RCVD: receive SYN+ACK
    SYN_RCVD --> ESTABLISHED: receive ACK
    ESTABLISHED --> CLOSE_WAIT: receive FIN / send ACK
    CLOSE_WAIT --> LAST_ACK: application closes / send FIN
    LAST_ACK --> CLOSED: receive FIN+ACK / send ACK
    ESTABLISHED --> ESTABLISHED: data transfer
```

### 9.3 Connection establishment — the three-way handshake

> **The connection establishment in TCP is called three-way handshaking.**

- The process starts with the **server**. The server program tells its TCP that it is ready to accept a connection — this request is called a **passive open**.
- The **client** program issues a request for an **active open**: a client that wishes to connect to an open server tells its TCP to connect to a particular server.

**Step 1 — the client sends the first segment (SYN)**
- Only the **SYN flag** is set. This segment is for **synchronization of sequence numbers**.
- The client chooses a **random number** as the first sequence number and sends it to the server. This is the **initial sequence number (ISN)**.
- The SYN segment is a **control segment and carries no data**; however, **it consumes one sequence number** because it needs to be acknowledged.

**Step 2 — the server sends the second segment (SYN + ACK)**
- **Two flag bits** are set: **SYN and ACK**. This segment has a **dual purpose**:
  1. it is a **SYN segment for communication in the other direction** — the server uses it to initialise a sequence number for numbering the bytes it sends to the client;
  2. it **acknowledges the receipt of the client's SYN** by setting the **ACK flag** and displaying the **next sequence number it expects to receive** from the client.
- Because the segment contains an acknowledgment, it also needs to define the **receive window size, rwnd** (to be used by the client).
- Since it plays the role of a SYN segment, it **needs to be acknowledged**; therefore it **consumes one sequence number**.

**Step 3 — the client sends the third segment (ACK)**
- It is just an **ACK segment**. It acknowledges the receipt of the second segment with the **ACK flag** and the **acknowledgment number** field.
- An ACK segment, **if carrying no data, consumes no sequence number**.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over S: Server: passive open → LISTEN
    Note over C: Client: active open → SYN-SENT
    C->>S: 1. SYN  seq = x (ISN)<br/>SYN flag only, no data, consumes 1 sequence number
    S->>C: 2. SYN + ACK  seq = y, ack = x + 1<br/>advertises rwnd; consumes 1 sequence number
    C->>S: 3. ACK  ack = y + 1<br/>carries no data, consumes no sequence number
    Note over C,S: CONNECTION ESTABLISHED<br/>(full-duplex; each side may send immediately)
```

```mermaid
flowchart TD
    A["Server: TCP passive open<br/>state = LISTEN"] --> B["Client: TCP active open<br/>state = SYN-SENT"]
    B --> C["<b>1. Client sends SYN</b><br/>seq = ISN (random), no data,<br/>consumes 1 sequence number"]
    C --> D["<b>2. Server replies SYN + ACK</b><br/>its own ISN + ack = client ISN + 1<br/>advertises rwnd; consumes 1 sequence number"]
    D --> E["<b>3. Client sends ACK</b><br/>ack = server ISN + 1,<br/>consumes no sequence number"]
    E --> F["<b>4. Client state → ESTABLISHED</b>"]
    F --> G["<b>5. Server receives ACK → ESTABLISHED</b>"]
    G --> H["Full-duplex data transfer begins"]
```

> [!IMPORTANT] Why three segments and not two?
> Each side must **choose its own ISN** and must **receive confirmation that the other's ISN arrived correctly** before it can trust the connection. Two segments would let each side know the other's number but would leave each side unsure whether its own SYN was received. The third ACK resolves that uncertainty — and, as a bonus, it is the segment in which the client can finally advertise its own **rwnd** to the server.

### 9.4 Data transfer

- Once the connection is established, **data are exchanged in both directions** (full-duplex).
- Each segment carries a **sequence number** and an **acknowledgment number**; the acknowledgment number is **cumulative**.
- The **window size (rwnd)** in every segment tells the peer how much it can currently accept — this is what makes **flow control** possible.
- Reliability is provided by the **acknowledgment mechanism**, the **checksum**, and **retransmission** by the sender's **timer**.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Segment 1  seq = 1000, data 1000 bytes<br/>rwnd advertised
    S-->>C: ACK  ack = 2000 (cumulative)
    C->>S: Segment 2  seq = 2000
    S-->>C: ACK  ack = 3000
    Note over S: Segment 2 lost - no ACK arrives
    Note over C: Timer expires → retransmit Segment 2
    C->>S: Retransmitted Segment 2  seq = 2000
    S-->>C: ACK  ack = 3000
```

### 9.5 Connection termination — three-way handshaking

- **Either of the two parties** involved in exchanging data (client or server) **can close the connection**, although it is **usually initiated by the client**.

**Step 1 — the client sends a FIN segment**
- After receiving a **close command** from the client process, the client TCP sends a segment with the **FIN flag** set.
- The FIN segment **can include the last chunk of data** sent by the client, or it can be just a control segment.
- If it is only a control segment, it **consumes only one sequence number** because it needs to be acknowledged.

**Step 2 — the server sends a FIN + ACK segment**
- The server TCP, after receiving the FIN, **informs its process** and sends a segment that **confirms receipt of the FIN** and at the same time **announces the closing of the connection in the other direction**.
- This segment **can also contain the last chunk of data from the server**. If it does not carry data, it **consumes only one sequence number**.

**Step 3 — the client sends an ACK segment**
- The client TCP sends the last segment to **confirm receipt of the FIN** from the server.
- It contains the acknowledgment number, which is **one plus the sequence number received in the FIN segment** from the server.
- This segment **cannot carry data and consumes no sequence numbers**.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: 1. FIN  (may carry the last data chunk)<br/>if control only, consumes 1 sequence number
    S-->>C: 2. ACK  (ack = client FIN seq + 1)
    S-->>C: 3. FIN + ACK  (may carry the last data chunk)<br/>closes the server-to-client direction
    C->>S: 4. ACK  ack = server FIN seq + 1<br/>carries no data, consumes no sequence number
    Note over C,S: CONNECTION CLOSED in both directions
    Note over C,S: The PDF describes this as <b>three-way handshaking</b> in three steps — FIN, then FIN+ACK, then ACK (Unit 2 p20). The server's ACK and its FIN are drawn as two arrows here so that the acknowledgment of the client's FIN is visible; the PDF folds them into a single FIN+ACK segment.
```

> [!TIP] "Three-way handshake" appears twice
> The notes use the same name for **both** connection establishment and connection termination. In the exam, if the question says *"connection termination using three-way handshaking"*, the diagram must show **FIN → ACK → FIN+ACK → ACK** (four arrows, three parties' messages exchanged in three steps). Do not reuse the SYN diagram.

### 9.6 Half-close

- In TCP, **one end can stop sending data while still receiving data**. This is called a **half close**.
- **Either the server or the client** can issue a half-close request. It can occur when the **server needs all the data before processing can begin**.
- **PDF example — sorting:** when the client sends data to be sorted, the server needs to **receive all the data before sorting can start**. The client, after sending all data, can **close the connection in the client-to-server direction**. However, the **server-to-client direction must remain open** to return the sorted data. The server, after receiving the data, still needs time for sorting, so its **outbound direction must remain open**.
- **Sequence:** the client half-closes by sending a **FIN**; the server **accepts the half-close by sending an ACK**; the server can still send data; when the server has sent all processed data it sends a **FIN**, which is acknowledged by an **ACK** from the client.
- **After half-closing**, data can travel from the server to the client and acknowledgments from the client to the server. **The client cannot send any more data to the server.**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: All data to be sorted
    C->>S: FIN (client half-closes: it can send no more data)
    S-->>C: ACK (server accepts the half-close)
    Note over S: Server sorts; client-to-server direction is CLOSED<br/>but server-to-client direction stays OPEN
    S-->>C: Sorted data
    S->>C: FIN (server has sent everything)
    C-->>S: ACK
    Note over C,S: Connection fully closed
```

> [!NOTE] Source boundary
> The Unit 2 PDF **finishes on a bare figure caption reading "Half-close"** (p33). The *Half-Close* body text used above comes from **p21** of the same PDF, so this section is PDF-derived — not added. The topics that genuinely have **no** PDF body text are **DECbit, RED and Quality of Service**, each written as `Additional Reference`.


---

## 10. TCP Flow Control

> [!NOTE] Coverage in the PDF
> The Unit 2 outline lists **Flow control**, and the notes supply its two anchors: the **window size field** ("defines the window size of the sending TCP in bytes", i.e. **rwnd**) and the statement that *"the cwnd variable and the rwnd variable together define the size of the send window in TCP… the actual size of the window is the minimum of these two."* The sliding-window mechanism itself is written here as `Additional Reference`.

> **Additional Reference**

### 10.1 Why flow control is needed

- The **sending process** may be much faster than the **receiving process**. If the sender keeps transmitting at full speed, the receiver's **buffer will overflow** and data will be lost.
- **Flow control** is the technique that matches the **rate of the sender** to the **rate of the receiver**, so that the receiver is never overwhelmed.
- It is a **receiver-driven** mechanism: the receiver advertises its capacity, and the sender must not exceed it.
- This is a **receiver-based** control, so a **slow receiver** cannot cause congestion for others; it only limits the sender.

```mermaid
flowchart LR
    S["Sender process<br/>(fast)"] --> SB["Send buffer"]
    SB -->|"segments, but only up to rwnd"| R["Receiver"]
    R --> RB["Receive buffer<br/>may overflow if unchecked"]
    RB -->|"advertises rwnd in every ACK"| S
```

### 10.2 The receiver buffer and rwnd

- The receiver has a fixed-size **receive buffer**. Bytes arriving from the network fill it; the **receiving process** reads them out at its own pace.
- While writing ACKs, the receiver advertises the **number of free buffer locations** — the **receive window, rwnd**.
- The sender interprets the received rwnd as: *"you may send me at most this many more bytes."*

| Concept | Meaning |
|---|---|
| **rwnd** (receive window) | Free space available in the receiver's buffer; protects the **receiver** from a fast sender |
| **cwnd** (congestion window) | Amount the sender is allowed to have in flight due to **network congestion**; protects the **network** |
| **Send window** | $\text{Send window} = \min(\text{rwnd},\ \text{cwnd})$ — *stated directly in the PDF* |

### 10.3 The sliding window

- The sender maintains a **window** of bytes it is permitted to send without waiting for individual ACKs.
- The window **slides forward** as ACKs are received; bytes that are acknowledged leave the window and new bytes may be sent in their place.
- Using a **cumulative acknowledgment**, the ACK number tells the sender the **next byte expected**, so all bytes before that point are considered received.

```mermaid
flowchart TB
    direction LR
    W["Sender's window<br/>(bytes that may be sent)"] --- SND["<b>Sent, not yet ACKed</b><br/>1 2 3 4 5 6 7 8"] --- UNS["<b>Can still be sent</b><br/>9 10 11 12 13"] --- NOT["<b>Cannot be sent yet</b><br/>14 15 16 17 18"]
    ACK["ACK 9 arrives<br/>(cumulative)"] --> SLIDE["Window slides forward:<br/>1-8 leave the window, 14-18 become sendable"]
```

```mermaid
flowchart TD
    A["Sender has bytes to send"] --> B["Read the peer's rwnd<br/>(advertised in the last ACK)"]
    B --> C["Read the peer's cwnd<br/>(congestion-based)"]
    C --> D["Send window = min(rwnd, cwnd)"]
    D --> E{"Number of unacknowledged<br/>bytes < send window?"}
    E -->|"Yes"| F["<b>Send the segment</b>"] --> G["Start the retransmission timer"]
    E -->|"No"| H["<b>Do NOT send</b> - wait for an ACK<br/>(the receiver is the bottleneck)"]
    H --> I["ACK arrives from the receiver<br/>window slides forward"]
    I --> B
    G --> I
```

> [!IMPORTANT] The sentence to memorise
> "The **cwnd** and the **rwnd** variables together define the size of the send window. The first is related to the **congestion in the middle (network)**; the second is related to the **congestion at the end**. The **actual size of the window is the minimum of these two**." — *this is verbatim from the Unit 2 notes and is a guaranteed-mark line.*

### 10.4 Sender / receiver relationship

| Role | Action |
|---|---|
| **Receiver** | Fills its buffer from the network; **advertises rwnd** in every segment it sends; reads data out at its own pace |
| **Sender** | Reads the advertised rwnd; limits in-flight data to $\min(\text{rwnd}, \text{cwnd})$; **slides the window** as ACKs arrive; **retransmits** on timer expiry |
| **Both** | Use the **cumulative acknowledgment** so the window can move as one unit |

### 10.5 Flow control in one diagram

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    Note over R: Receive buffer has 4 free slots
    R-->>S: ACK  ack = 1000, rwnd = 4 (in segments)
    S->>R: Segment seq 1000
    S->>R: Segment seq 2000
    S->>R: Segment seq 3000
    S->>R: Segment seq 4000
    Note over S: Window full - sender must stop<br/>(4 bytes/segments allowed, all in flight)
    R-->>S: ACK ack = 5000, rwnd = 2
    S->>R: Segment seq 5000
    S->>R: Segment seq 6000
    Note over S: Window full again - sender waits
    R-->>S: ACK ack = 7000, rwnd = 4
    S->>S: Window slides forward
```

---

## 11. TCP Error Control

> [!NOTE] Coverage in the PDF
> TCP's reliability is explicitly stated in the notes: *"TCP uses **checksum** (for error detection), **retransmission of lost or corrupted packets**, **cumulative and selective acknowledgments**, and **timers**"*, and *"TCP is a reliable transport protocol. It uses an **acknowledgment mechanism** to check the safe and sound arrival of data."* The detailed mechanisms are written here as `Additional Reference`, anchored on those statements.

> **Additional Reference**

### 11.1 The mechanisms

| Mechanism | Role |
|---|---|
| **Checksum** | Detects **corruption** in transit (the checksum is **mandatory** in TCP; the same pseudoheader is used, with the **protocol field = 6**) |
| **Sequence number** | Lets the receiver detect **loss**, **duplication** and **out-of-order** arrival, and lets the sender know exactly what to retransmit |
| **Acknowledgment (cumulative)** | Confirms receipt; the acknowledgment number is the **next byte expected**, so one ACK can confirm many segments |
| **Timer** | Detects **loss**: if the ACK has not arrived before the timer expires, the segment is **retransmitted** |
| **Duplicate detection** | The receiver silently discards a segment whose sequence number has already been received |
| **Out-of-order handling** | The receiver **buffers** a segment that arrives early, or **discards** it (so that the sender treats it as lost) |

### 11.2 The four problems

| Problem | How TCP detects it | TCP response |
|---|---|---|
| **Corrupted segment** | **Checksum** mismatch | **Discard** it; do not ACK. The sender's timer will cause retransmission |
| **Lost segment** | A **gap** in the sequence numbers, or **timer expiry** | **Retransmit** |
| **Duplicated segment** | Sequence number already seen | **Silently discard** |
| **Out-of-order segment** | Sequence number ahead of the expected one | **Buffer** until the gap is filled, or discard |

### 11.3 TCP error-control workflow

```mermaid
flowchart TD
    A["Application data<br/>(a byte stream)"] --> B["TCP adds header:<br/>sequence number + acknowledgment number + checksum"]
    B --> C["Segment sent"] --> D["<b>START the retransmission timer</b>"]
    D --> E["Segment arrives at the receiver"]
    E --> F{"<b>Checksum OK?</b>"}
    F -->|"No - corrupted"| G["<b>Discard silently</b><br/>no ACK is sent"]
    G --> N["Timer expires at the sender"] --> O["<b>Retransmit</b> the segment"] --> E
    F -->|"Yes"| H{"Expected sequence number?"}
    H -->|"Duplicate"| I["<b>Silently discard</b><br/>(but re-send the ACK)"]
    I --> J["ACK delivered to sender"] --> P["<b>Timer stopped</b> - delivery confirmed"]
    H -->|"Out of order - ahead of expected"| K["<b>Buffer</b> the segment<br/>until the missing one arrives"] --> L["Send a duplicate ACK with the expected number"] --> N
    H -->|"In order"| M["<b>Deliver to the application</b><br/>and send a cumulative ACK"] --> J
```

### 11.4 Retransmission strategies (Additional Reference)

| Strategy | Meaning |
|---|---|
| **Cumulative acknowledgment** | The ACK number is the **next byte expected**; a single ACK confirms **all** bytes before it |
| **Selective acknowledgment (SACK)** | The receiver reports the blocks it has **actually received**, so the sender need not resend them |

> [!NOTE] Why SACK matters
> With only cumulative ACKs, the loss of one segment forces retransmission of everything after it — this is the **head-of-line blocking** problem. SACK, mentioned in the PDF alongside cumulative ACK as a TCP reliability mechanism, allows the sender to resend **only the missing segments**.

---

## 12. TCP Congestion Control (15-mark topic)

### 12.1 Congestion and its cause

- **Congestion in a network** occurs if the **load on the network** — the number of packets sent to the network — is **greater than the capacity of the network** — the number of packets the network can handle.
- **Congestion control** refers to the mechanisms and techniques that **control the congestion and keep the load below the capacity**.
- To control the number of segments to transmit, TCP uses a variable called the **congestion window, cwnd**, whose size is **controlled by the congestion situation in the network**.
- **cwnd and rwnd together define the size of the send window** (see [[#10. TCP Flow Control]]).

$$
\text{Actual window size} = \min(\text{rwnd},\ \text{cwnd})
$$

```mermaid
flowchart TD
    A["Senders increase their sending rate"] --> B["Load on the network increases"]
    B --> C{"Load > capacity<br/>of the network?"}
    C -->|"Yes"| D["<b>CONGESTION</b><br/>queues grow, delay rises,<br/>packets are dropped"]
    C -->|"No"| E["Network operates within capacity"]
    D --> F["Congestion control reduces cwnd<br/>and slow-starts it back up"]
    F --> C
```

### 12.2 Congestion policies

> **TCP's general policy for handling congestion is based on three algorithms: slow start, congestion avoidance, and fast recovery.**

```mermaid
flowchart LR
    A["<b>Slow start</b><br/>Exponential increase<br/>cwnd = cwnd + 1 per ACK"] --> B["<b>Congestion avoidance</b><br/>Additive increase<br/>cwnd = cwnd + 1/cwnd per ACK"]
    B --> C["<b>Fast recovery</b><br/>After a loss, halve cwnd<br/>and resume quickly"]
    A -.->|"ssthresh reached, or loss detected"| B
    B -.->|"loss detected"| A
    B -.-> C
```

### 12.3 Slow start — exponential increase

- The slow-start algorithm is based on the idea that the size of the congestion window (**cwnd**) starts with **one maximum segment size (MSS)**.
- The sender starts with **cwnd = 1**, meaning it can send only one segment.
- After the first ACK arrives, the acknowledged segment is **purged from the window**, leaving one empty slot. The window size is **also increased by 1**, because the arrival of an acknowledgment is a **good sign that there is no congestion**. The window is now **2**.
- After sending two segments and receiving two individual ACKs, the window becomes **4**, and so on.

$$
\text{If an ACK arrives:}\quad \text{cwnd} = \text{cwnd} + 1
$$

- In terms of **round-trip times (RTTs)**, the growth rate is **exponential in each round trip time** — a very aggressive approach.
- **A slow start cannot continue indefinitely.** There must be a **threshold** to stop this phase. The sender keeps track of a variable named **ssthresh (slow-start threshold)**. **When the size of the window in bytes reaches this threshold, slow start stops and the next phase starts.**
- **Delay and acknowledgments:** the slow-start strategy is slower with **delayed acknowledgments**. For each ACK, cwnd is increased by only 1; hence if two segments are acknowledged **cumulatively**, cwnd increases by only 1, not 2. The growth is still exponential, but **not a power of 2** — with one ACK for every two segments it is a power of **1.5**.

```mermaid
flowchart LR
    A["cwnd = 1<br/>(1 MSS)"] -->|"1 ACK"| B["cwnd = 2"]
    B -->|"2 ACKs"| C["cwnd = 4"]
    C -->|"4 ACKs"| D["cwnd = 8"]
    D -->|"8 ACKs"| E["cwnd = 16"]
    E --> F{"cwnd reached ssthresh?"}
    F -->|"No - keep growing exponentially"| G["Slow start continues"]
    G --> H["cwnd = 32"]
    F -->|"Yes"| I["Switch to <b>congestion avoidance</b><br/>(additive increase)"]
```

| RTT | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| cwnd after ACK (slow start) | 1 | 2 | 4 | 8 | 16 | 32 |

### 12.4 Congestion avoidance — additive increase

- If we continue with the slow-start algorithm, cwnd increases **exponentially**. To **avoid congestion before it happens**, this exponential growth must be slowed down.
- TCP defines another algorithm, **congestion avoidance**, which increases cwnd **additively instead of exponentially**.
- When cwnd reaches the **slow-start threshold**, with **cwnd = i**, the slow-start phase stops and the **additive phase** begins. In this algorithm, **each time the whole "window" of segments is acknowledged, the window is increased by one**. A window is the number of segments transmitted during one RTT.
- **Worked example from the PDF:** the sender starts with **cwnd = 4** → can send only four segments. After **four ACKs** arrive, the acknowledged segments are purged, leaving one extra empty slot, so the window size is increased by 1 → the window is now **5**. After sending five segments and receiving five ACKs, the window becomes **6**, and so on.

$$
\text{If an ACK arrives:}\quad \text{cwnd} = \text{cwnd} + \frac{1}{\text{cwnd}}
$$

- The size of the window increases only **1/cwnd portion of MSS (in bytes)**. In other words, **all segments in the previous window should be acknowledged to increase the window by 1 MSS**.
- In terms of RTTs, the growth rate is **linear in each round-trip time** — much more conservative than slow start.
- **Lost acknowledgments may create a deadlock if they are not properly handled.**

```mermaid
flowchart LR
    A["cwnd = 4"] -->|"4 ACKs"| B["cwnd = 5"]
    B -->|"5 ACKs"| C["cwnd = 6"]
    C -->|"6 ACKs"| D["cwnd = 7"]
    D -->|"7 ACKs"| E["cwnd = 8"]
    E --> F["<b>Congestion detected</b><br/>(loss / timeout)"]
    F --> G["Set ssthresh = cwnd / 2<br/>cwnd = 1 - restart slow start"]
```

| RTT | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| cwnd after ACK (congestion avoidance) | 4 | 5 | 6 | 7 | 8 | 9 |

### 12.5 Fast recovery

> **Additional Reference** — the third policy named in the PDF. On a loss detected by **three duplicate ACKs** (a probable retransmission rather than a timeout), the sender treats the congestion as mild: it **halves** the window (ssthresh = cwnd/2) and continues in congestion avoidance from the new value instead of restarting from 1. On a **timeout**, the full slow start is repeated because the loss is treated as severe.

### 12.6 The complete congestion-control picture

```mermaid
flowchart TD
    S["Connection established"] --> SL["<b>SLOW START</b><br/>cwnd = 1 MSS<br/>cwnd = cwnd + 1 per ACK<br/>(exponential growth)"]
    SL --> T{"cwnd >= ssthresh ?"}
    T -->|"No"| SL
    T -->|"Yes"| CA["<b>CONGESTION AVOIDANCE</b><br/>cwnd = cwnd + 1/cwnd per ACK<br/>(additive growth)"]
    CA --> L{"Loss detected?"}
    L -->|"3 duplicate ACKs"| FR["<b>FAST RECOVERY</b><br/>ssthresh = cwnd/2, cwnd = ssthresh<br/>remain in congestion avoidance"]
    L -->|"Timeout / severe loss"| SS["<b>SLOW START again</b><br/>ssthresh = cwnd/2, cwnd = 1 MSS"]
    FR --> CA
    SS --> SL
    CA --> MIN["<b>Send window = min(rwnd, cwnd)</b><br/>rwnd protects the receiver;<br/>cwnd protects the network"]
    FR --> MIN
    SS --> MIN
```

### 12.7 Flow control vs congestion control

| Aspect | Flow control | Congestion control |
|---|---|---|
| **Protects** | The **receiver** | The **network** |
| **Cause of the problem** | Receiver is **slow** | Network is **overloaded** |
| **Governing variable** | **rwnd** (receive window) | **cwnd** (congestion window) |
| **Who advertises it** | The **receiver** | The **sender itself**, based on its own observations of loss and delay |
| **Appears in** | The **window size** field of every TCP segment | The sender's internal state (not a header field) |
| **Combined effect** | The sender may send at most | $\min(\text{rwnd},\ \text{cwnd})$ |

> [!IMPORTANT] One line for the exam
> "**rwnd protects the receiver, cwnd protects the network, and the actual send window is the minimum of the two.**"

---

## 13. DECbit

> [!WARNING] Not covered in the PDF
> **DECbit** appears only in the Unit 2 introductory outline ("Congestion avoidance (DECbit, RED)"). The following is standard textbook content, provided so that you can answer this announced question.

> **Additional Reference**

### 13.1 Purpose

- **DECbit** is a **congestion-avoidance mechanism** developed for the Digital Equipment Corporation (DEC) network.
- Its purpose is to let **routers** tell the **source hosts** that **congestion exists** in the network, and to let the source hosts then reduce their sending rates.
- It is therefore a **feedback mechanism**: the *router measures* congestion, sets one bit, and the *host reacts*.

### 13.2 How it works

1. A **router detects congestion** when its **output queue becomes full** (or exceeds a threshold).
2. The router sets a bit in the header of every packet it forwards while congestion persists. This bit is called the **DECbit**; it travels with the packet back toward the **source**.
3. The **source host** examines the DECbit in the packets it receives.
   - If the bit is **1** (congestion signalled), the host treats the path as congested and **reduces** its transmission rate.
   - If the bit is **0** (no congestion), the host **increases** its rate.

```mermaid
flowchart LR
    H["Source host"] -->|"packets"| R1["Router: output queue NOT full<br/>DECbit = 0"]
    R1 --> R2["Router: output queue FULL<br/>DECbit = 1 in the header"]
    R2 --> H
    H --> D{"Inspect the DECbit"}
    D -->|"1 = congestion"| DEC["<b>DECREASE</b> the sending rate"]
    D -->|"0 = no congestion"| INC["<b>INCREASE</b> the sending rate"]
```

### 13.3 Congestion indication and sender response

| Value of DECbit | Meaning at the router | Action at the source |
|---|---|---|
| **0** | No congestion | **Increase** the transmission rate |
| **1** | Congestion — the router's queue is full | **Decrease** the transmission rate |

> [!TIP] Memory aid
> **DECbit = 1 means "slow down"**, **DECbit = 0 means "speed up"** — the bit tells the sender what the *network* is experiencing.

### 13.4 Advantages / limitations

**Advantages**
- Very **simple** — only one bit per packet, no extra messages.
- Congestion is signalled by the entity that actually experiences it (the router).
- The source slows down **before** packets are dropped, so it prevents rather than merely reacts.

**Limitations**
- Signals congestion only **after** a queue has begun to fill.
- The **bit travels with the packet**, so the feedback is **delayed** by the round-trip time; the source may have already sent a burst.
- The signal refers to **one direction / one path**; it does not locate the exact congested link.
- A modern IP packet header has no standard DECbit field, so it is now mainly of **historical/architectural interest**.

---

## 14. RED - Random Early Detection

> [!WARNING] Not covered in the PDF
> **RED** appears only in the Unit 2 introductory outline. The following is standard textbook content.

> **Additional Reference**

### 14.1 Purpose

- RED is a **queue-management algorithm for routers**, designed by Sally Floyd and Van Jacobson.
- It aims to keep the **average queue size low** so that **queues do not fill up and cause long delay or packet loss**.
- It manages congestion **before** the queue overflows, and it does so by **dropping or marking a few packets probabilistically** rather than by throwing away a whole TCP connection's worth of traffic.

### 14.2 Key idea — the average queue size

- The queue length fluctuates rapidly, so RED computes the **average queue size** over time using a **low-pass filter** (an exponentially weighted moving average), together with the **number of idle packets** to compensate for periods when the queue was empty.
- Three thresholds are compared against the average queue size:

| Threshold | Meaning |
|---|---|
| **min_th** (minimum threshold) | Below this, **no packet is dropped or marked** |
| **max_th** (maximum threshold) | Above this, **all packets are dropped or marked** |
| **Between min_th and max_th** | Packets are **randomly dropped or marked**, with probability **p** increasing linearly from 0 at min_th to 1 at max_th |

```mermaid
flowchart TD
    A["Incoming packet arrives at the router"] --> B["Update the <b>average queue size</b><br/>(low-pass filter + idle count)"]
    B --> C{"Compare average with min_th"}
    C -->|"avg &lt; min_th"| D["<b>Queue not yet long:<br/>admit the packet</b>"]
    C -->|"avg &gt; max_th"| E["<b>Queue too long:<br/>DROP (or mark) the packet</b>"]
    C -->|"min_th &lt;= avg &lt;= max_th"| F["<b>Randomly drop or mark<br/>with probability p</b>"]
    F --> G["p increases linearly<br/>from 0 at min_th to 1 at max_th"]
```

```mermaid
flowchart LR
    subgraph Q["Average queue size"]
        L["Short<br/>avg &lt; min_th"] --- M["Acceptance region<br/>min_th ≤ avg ≤ max_th"] --- H["Congestion region<br/>avg &gt; max_th"]
    end
    L --> L1["p = 0<br/>no drops"]
    M --> M1["p rises from 0 to 1<br/>probability p of drop/mark"]
    H --> H1["p = 1<br/>every packet dropped/marked"]
    M1 -.->|"marked packet arrives at the source<br/>treated as if congestion occurred"| S["TCP source reduces cwnd"]
    H1 -.-> S
```

### 14.3 Marking versus dropping

| Method | How it works |
|---|---|
| **Drop** | The router **discards** the packet. TCP then detects the loss (missing ACK / timeout) and reduces cwnd. |
| **Mark** | The router **sets a bit in the packet's header and forwards it** ("congestion experienced"). The source is told **immediately** — a form of **Explicit Congestion Notification (ECN)**. |

> [!IMPORTANT] Why "random early" detection is fair
> Because only *some* connections lose a packet, TCP's congestion control reduces the rate of only *those* connections, rather than penalising every flow equally. Dropping *randomly and early* is thus much fairer — and much gentler on the network — than waiting until the queue overflows and dropping a large block of packets at once.

### 14.4 Advantages / limitations

**Advantages**
- Keeps the **average queue low** → low delay, high throughput.
- **Signals congestion early**, before queues overflow and before massive loss.
- **Fair** — random selection means all connections are affected proportionally to the traffic they send.
- Works with ECN to give a **positive** signal instead of losing data.

**Limitations**
- The **three thresholds and p** must be tuned to the router's capacity; wrong values either cause premature drops or allow the queue to fill.
- The average is an **estimate** — it reacts slowly when the number of active flows changes rapidly.
- If a large burst arrives, the average may not react in time, and the queue can still overflow.
- Congestion is still detected at a **single bottleneck link**; the technique does not locate or fix the congested path.

---

## 15. SCTP

### 15.1 Definition and characteristics

> **SCTP is a message-oriented, reliable protocol that combines the good features of UDP and TCP to create a better protocol for multimedia communication.**

- SCTP provides additional services that are **not provided by UDP or TCP**, such as **multiple-stream** and **multihoming** services.
- SCTP is a **connection-oriented** protocol, in which a connection is called an **association**.
- SCTP provides **flow control, error control and congestion control**.
- SCTP is **normally suitable for any application that needs reliability and at the same time needs to remain connected, even if a failure occurs in one network-layer connection**.

| Feature | SCTP |
|---|---|
| **Connection model** | Connection-oriented, but the connection is called an **association** |
| **Service style** | **Message-oriented** (like UDP) — *not* byte-stream oriented |
| **Reliability** | Reliable (like TCP) — acknowledgment mechanism to check safe and sound arrival |
| **Multistreaming** | Several streams in one association; if one is blocked, the others still deliver |
| **Multihoming** | Multiple IP addresses at each end |
| **Full duplex** | Data can flow in **both directions at the same time**; each end has a send and receive buffer |
| **Unit** | TCP has **segments**; SCTP has **packets** |
| **Checksums** | **32-bit CRC-32** (larger than the 16-bit checksum of UDP, TCP and IP) |

### 15.2 SCTP services

| Service | Explanation |
|---|---|
| **Process-to-process communication** | Like UDP or TCP, SCTP provides process-to-process communication |
| **Multiple-stream service** | SCTP allows a multi-stream service in each connection (an **association**). **If one of the streams is blocked, the other streams can still deliver their data** |
| **Multihoming** | The association allows **multiple IP addresses for each end**; when one path fails, **another interface can be used for data delivery without interruption** — very helpful for real-time payloads such as **Internet telephony** |
| **Full-duplex communication** | Data can flow in both directions at the same time; each SCTP has a sending and a receiving buffer |
| **Connection-oriented service** | Like TCP, but the connection is called an **association** |
| **Reliable service** | Like TCP, it uses an **acknowledgment mechanism** to check the safe and sound arrival of data |

### 15.3 Three identifiers: TSN, SI, SSN

| Identifier | Full form | Size | Purpose |
|---|---|---|---|
| **TSN** | **Transmission Sequence Number** | 32 bits | **Numbers the data chunks**. The TSN in SCTP plays a role **analogous to the sequence number in TCP**. It is a **cumulative** number identifying the **association** |
| **SI** | **Stream Identifier** | **16 bits, starting from 0** | **Defines the stream**. Each data chunk must carry the SI in its header so that on arrival it can be **properly placed in its stream** |
| **SSN** | **Stream Sequence Number** | 16 bits | **Defines the chunk within a stream**, so that data is delivered to the appropriate stream **in the proper order** |

- **Data chunks are identified by three items: TSN, SI and SSN.**
- TCP has **segments**; SCTP has **packets**.
- In SCTP, **control information and data information are carried in separate chunks**.
- **Only DATA chunks consume TSNs; DATA chunks are the only chunks that are acknowledged.**
- In SCTP, **acknowledgment numbers are used to acknowledge only data chunks**; control chunks are acknowledged by **other control chunks** if necessary.
- The **SCTP acknowledgment (SACK)** reports the **cumulative TSN**, the **TSN of the last data chunk received in order**, and **selective TSNs** that have been received.

```mermaid
flowchart LR
    C1["<b>DATA chunk</b><br/>TSN = 9001<br/>SI = 0<br/>SSN = 5"] --> A(("SCTP association"))
    C2["<b>DATA chunk</b><br/>TSN = 9002<br/>SI = 1<br/>SSN = 0"] --> A
    C3["<b>DATA chunk</b><br/>TSN = 9003<br/>SI = 1<br/>SSN = 1"] --> A
    A --> S0["<b>Stream 0</b> (SI=0)<br/>ordered by SSN within the stream"]
    A --> S1["<b>Stream 1</b> (SI=1)"]
```

### 15.4 Multistreaming

- SCTP allows a **multi-stream service in each connection** (an **association**).
- **If one of the streams is blocked, the other streams can still deliver their data.**

```mermaid
flowchart TB
    A(("SCTP association<br/>single TCP-like connection")) --> S0["<b>Stream 0</b> (SI = 0)"]
    A --> S1["<b>Stream 1</b> (SI = 1)"]
    A --> S2["<b>Stream 2</b> (SI = 2)"]
    S1 --> B1["<b>BLOCKED</b> - a chunk is missing<br/>and the receiver cannot deliver in order"]
    S0 --> G0["<b>Still delivering</b> - unaffected by the block in stream 1"]
    S2 --> G2["<b>Still delivering</b> - unaffected by the block in stream 1"]
```

> [!IMPORTANT] Why SCTP needs multistreaming — the classic failure
> In **TCP**, all data shares **one byte stream**. If a chunk is lost, **every byte behind it is held up** (head-of-line blocking) — a stalled video stream would freeze a text chat running in the same TCP connection. In **SCTP**, the lost chunk blocks **only its own stream (SI)**, so the other streams continue normally.

### 15.5 Multihoming

- An SCTP **association allows multiple IP addresses for each end**. The sending and receiving host can define **multiple IP addresses** at each end of an association.
- In this **fault-tolerant approach**, when **one path fails, another interface can be used for data delivery without interruption**.
- This fault-tolerant feature is very helpful when sending and receiving a **real-time payload such as Internet telephony**.

```mermaid
flowchart TB
    subgraph C["Client host"]
        CI1["IP address 1<br/>(network A)"]
        CI2["IP address 2<br/>(network B)"]
    end
    subgraph S["Server host"]
        SI1["IP address 1<br/>(network X)"]
        SI2["IP address 2<br/>(network Y)"]
    end
    CI1 <-.->|"path 1"| SI1
    CI1 <-.->|"path 2"| SI2
    CI2 <-.->|"path 3"| SI2
    CI2 <-.->|"path 4"| SI1
    NOTE["<b>The client and the server can make an association using<br/>four different pairs of IP addresses.</b><br/>In current implementations only ONE pair is chosen for<br/>normal communication; the alternative is used if the<br/>main choice FAILS."]
    CI1 --- NOTE
    NOTE --- SI1
```

> [!WARNING] The catch
> The PDF is explicit: *"in the current implementations of SCTP, only **one pair of IP addresses can be chosen for normal communication**; the alternative is used if the main choice fails."* Write both sentences — the four possible pairs **and** the one-pair-at-a-time rule.

### 15.6 Packet format

- An SCTP packet has a **mandatory general header** and a set of blocks called **chunks**.
- There are **two types of chunks**: **control chunks** and **data chunks**.
  - A **control chunk** controls and maintains the association.
  - A **data chunk** carries user data.
- **In a packet, the control chunks come before the data chunks.**

#### General header — four fields

| Field | Size | Purpose |
|---|---|---|
| **Source port number** | 16 bits | Same as in UDP or TCP |
| **Destination port number** | 16 bits | Same as in UDP or TCP |
| **Verification tag (VT)** | **32 bits** | **Matches a packet to an association.** It prevents a packet from a **previous association** from being mistaken as a packet in this association. It serves as an **identifier for the association** and is **repeated in every packet during the association** |
| **Checksum** | **32 bits** | The size is **increased from 16 bits** (in UDP, TCP and IP) to **32 bits** in SCTP, to allow the use of the **CRC-32** checksum |

```mermaid
flowchart TB
    subgraph SCTPP["SCTP packet = mandatory general header + chunks"]
        direction TB
        H1["<b>Source port number</b> (16 bits)"]
        H2["<b>Destination port number</b> (16 bits)"]
        H3["<b>Verification tag</b> (32 bits)<br/>matches the packet to an association"]
        H4["<b>Checksum</b> (32 bits, CRC-32)"]
        K1["<b>CONTROL chunks</b> (e.g. INIT, INIT ACK, COOKIE ECHO, COOKIE ACK, SACK)"]
        K2["<b>DATA chunks</b> (user data, with TSN, SI, SSN)"]
    end
    H1 --- H2 --- H3 --- H4 --- K1 --- K2
    K1 -.->|"control chunks come BEFORE data chunks"| K2
```

#### Chunk layout

- Control information or user data is carried in **chunks**, which have a **common layout**. The **first three fields are common to all chunks**; the **information field** depends on the **type** of chunk.
- The **type field can define up to 256 types of chunks**. Only a few have been defined so far; **the rest are reserved for future use**.

> **Additional Reference** — the common chunk header is **Type (8 bits)**, **Flags (8 bits)**, **Length (16 bits)**, followed by the chunk-specific **value/information** field. The types quoted in the PDF are **INIT, INIT ACK, COOKIE ECHO, COOKIE ACK, DATA** and **SACK**.

### 15.7 Association establishment — the four-way handshake

- **Association establishment in SCTP requires a four-way handshake.** A process, normally a **client**, wants to establish an association with another process, normally a **server**.
- Association establishment is **initiated by the client (active open)**.

**Step 1 — the client sends an INIT chunk**
- The **verification tag (VT) of this packet is 0**, because **no verification tag has yet been defined for this direction (client to server)**.
- The INIT chunk includes an **initiation tag** to be used for packets from the **other direction (server to client)**, defines the **initial TSN** for this direction, and **advertises a value for rwnd**.
- rwnd is normally advertised in a **SACK** chunk; it is done here because SCTP allows a **DATA chunk in the third and fourth packets**, so **the server must be aware of the available client buffer size**.
- **Note that no other chunks can be sent with the first packet.**

**Step 2 — the server sends an INIT ACK chunk**
- The **verification tag is the value of the initial tag field in the INIT chunk**.
- This chunk **initiates the tag to be used in the other direction**, **defines the initial TSN** for data flow from server to client, and **sets the server's rwnd** — defined to allow the client to send a **DATA chunk with the third packet**.
- The INIT ACK also **sends a cookie** that **defines the state of the server at this moment** (this is the state-saving purpose of the cookie).

**Step 3 — the client sends a COOKIE ECHO chunk**
- A very simple chunk that **echoes, without change, the cookie** sent by the server.
- SCTP **allows the inclusion of data chunks in this packet**.

**Step 4 — the server sends a COOKIE ACK chunk**
- Acknowledges the receipt of the **COOKIE ECHO** chunk.
- SCTP **allows the inclusion of data chunks in this packet**.

**Rules:**
- **No other chunk is allowed** in a packet carrying an **INIT** or **INIT ACK** chunk.
- A **COOKIE ECHO** or **COOKIE ACK** chunk **can carry data chunks**.
- In SCTP, **only DATA chunks consume TSNs**, and **DATA chunks are the only chunks that are acknowledged**.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: 1. INIT<br/>VT = 0 (no tag yet for this direction)<br/>initiation tag, initial TSN, rwnd<br/>no other chunk allowed in this packet
    S->>C: 2. INIT ACK<br/>VT = the initiation tag from INIT<br/>its own initiation tag, initial TSN, server rwnd<br/>plus a COOKIE holding the server state
    C->>S: 3. COOKIE ECHO<br/>echoes the cookie unchanged<br/>DATA chunks may be included
    S->>C: 4. COOKIE ACK<br/>acknowledges the COOKIE ECHO<br/>DATA chunks may be included
    Note over C,S: ASSOCIATION ESTABLISHED
```

> [!TIP] Why four and not three?
> The fourth exchange carries the **COOKIE ECHO / COOKIE ACK** pair. The cookie lets the **server remember the state of the association without keeping per-connection state in memory**, so a stateless server can complete the handshake — this is why SCTP's handshake is one message longer than TCP's.

---

## 16. Quality of Service (QoS)

> [!WARNING] Not covered in the PDF
> **Quality of Service** appears only in the Unit 2 introductory outline. The following is standard textbook content.

> **Additional Reference**

### 16.1 Definition and need

- **Quality of Service (QoS)** is a set of **mechanisms and techniques** that provide a **different level of service to different types of traffic** sharing the same network resources.
- QoS is needed because a network carries **mixed traffic** — voice, video, data, file transfer — and a single, undifferentiated treatment would let a bulk transfer **destroy** the quality of a real-time conversation.
- **Internetworking creates the problem**: an IP network is a **best-effort** network, meaning **no guarantee of delay, bandwidth, delay variation (jitter) or reliability** is made.

### 16.2 QoS parameters

| Parameter | Meaning | Why it matters for real-time media |
|---|---|---|
| **Bandwidth** | Capacity of the link in bits per second | A 1080p video stream needs a sustained megabit per second; if the link cannot supply it, quality drops |
| **Delay** | Time taken for a packet to travel source → destination | Interactive voice needs a small **end-to-end delay** (a conversation breaks down above roughly 150 ms one-way) |
| **Delay jitter** | **Variation** in the delay of successive packets | Jitter causes stuttering audio and unsteady video; it must be smoothed by a playout buffer |
| **Reliability / loss** | Fraction of packets that arrive | **Loss** in a real-time stream is often more damaging than a short delay |
| **Burstiness** | Whether traffic arrives in a steady flow or in bursts | Burst traffic can overflow queues even when the average rate is acceptable |

> [!IMPORTANT] The five names to write
> **Bandwidth, delay, jitter, reliability and burstiness.** The Unit 1 notes use the term **jitter** — *"the variation in the packet arrival time … the uneven delay in the delivery of audio or video packets"* — so keep that wording.

### 16.3 Techniques used to provide QoS

| Technique | Idea |
|---|---|
| **FIFO queueing** | Packets are served in arrival order — no differentiation; a queue can be completely filled by one flow |
| **Priority queueing (PQ)** | Several queues, one per priority; a high-priority queue is served first. Simple, but can **starve** the low-priority queues |
| **Weighted fair queueing (WFQ)** | Each flow gets a **weight**; bandwidth is shared **in proportion to the weight**, giving **approximated isolation** between flows |
| **Random early detection (RED)** | Averages the queue size and **drops or marks packets early**, before the queue overflows — see [[#14. RED - Random Early Detection]] |
| **Traffic shaping** | Buffers traffic at the edge to smooth bursts and enforce a rate |
| **Admission control** | Decides whether a **new flow may start**; if the network is already loaded, the flow is refused rather than degrading everything |

### 16.4 How QoS works end to end

```mermaid
flowchart LR
    A["Application generates traffic<br/>(voice, video, data)"] --> B["<b>Classification / marking</b><br/>which class does this flow belong to?"]
    B --> C["<b>Policing / shaping</b><br/>is the flow within its profile?"]
    C -->|"Yes - within profile"| D["<b>Queuing & scheduling</b><br/>PQ or WFQ gives it the share<br/>its class deserves"]
    C -->|"No - exceeds profile"| E["<b>Marked as droppable or shaped</b><br/>(or denied by admission control)"]
    D --> F["<b>Network with finite capacity</b><br/>bandwidth, delay, jitter and loss<br/>are now controlled per class"]
    F --> G["Playout buffer at the receiver<br/>absorbs jitter"]
    G --> H["Acceptable quality of service"]
```

### 16.5 Network requirements for QoS

| Requirement | Explanation |
|---|---|
| **Resource reservation** | Capacity (bandwidth, buffers, processing) must be **reserved** in advance for a flow that needs a guarantee |
| **Classification and marking** | Every packet must be identifiable as belonging to a class, usually from the **header fields** |
| **Policing** | The edge router checks that a flow respects the profile it declared |
| **Shaping and queuing** | Inside the network, packets are queued and scheduled according to their class |
| **Admission control** | A new flow is admitted only if enough resources remain for the flows already admitted |
| **Monitoring and feedback** | Queues must be observed (as in RED) and, where possible, congestion fed back to the source (as with ECN / DECbit) |

### 16.6 QoS applications

| Application | QoS requirement |
|---|---|
| **Interactive voice (VoIP, Internet telephony)** | Very low **delay** and **jitter**; tolerates small loss; needs a reserved minimum bandwidth |
| **Video conferencing** | Low delay, **high and sustained bandwidth**, low jitter |
| **Streaming audio / video** | Sustained bandwidth; **delay is less critical** because it can be buffered, so it is more tolerant than live traffic |
| **Web browsing and file transfer (FTP)** | **No special QoS** requirement; best-effort service is adequate |
| **Interactive shell (Telnet)** | Low **response time** |

> [!IMPORTANT] The distinction that earns marks
> **Real-time, interactive** traffic (voice, live video) needs QoS because **late data is useless** (Unit 1). **Stored, buffered** traffic (streaming, file transfer) can tolerate delay and is served best-effort.

---

## 17. Unit II Summary — TCP vs UDP vs SCTP

| Feature | UDP | TCP | SCTP |
|---|---|---|---|
| **Connection** | Connectionless | Connection-oriented | Connection-oriented (**association**) |
| **Reliability** | Unreliable | **Reliable** | **Reliable** |
| **Service style** | Message-oriented | **Byte-stream oriented** | **Message-oriented** |
| **Units** | User **datagram** (8-byte header) | **Segment** (20–60-byte header) | **Packet** (12-byte header + chunks) |
| **Numbering** | Datagrams are **not numbered** | 32-bit **sequence number** + cumulative **acknowledgment number** | **TSN** + **SI** + **SSN** |
| **Acknowledgment** | None | **Cumulative and selective** | **SACK**; only DATA chunks acknowledged |
| **Flow control** | **None** | Yes, **rwnd** | Yes |
| **Error control** | **Checksum only** (optional) | **Checksum** (mandatory) + retransmission + timers | Yes |
| **Congestion control** | **None** | **cwnd**, slow start, congestion avoidance, fast recovery | Yes |
| **Checksum size** | 16 bits | 16 bits | **32 bits (CRC-32)** |
| **Multistreaming** | No | No (one byte stream) | **Yes** |
| **Multihoming** | No | No | **Yes** (multiple IP addresses per end) |
| **Multicast** | **Yes** | No | — |
| **Connection setup** | None | **3-way handshake** | **4-way handshake** with cookie |
| **Typical use** | DNS, SNMP, RIP, TFTP, real-time media | HTTP, FTP, e-mail, Telnet, SSH | Multimedia, Internet telephony, signalling gateways |


---

# PART 3 · RANKED POTENTIAL 15-MARK QUESTIONS AND 12 FULL EXAM ANSWERS

> [!WARNING] Read this first
> These are **potential** questions and **study priorities**, not predictions. **No question is guaranteed.** Nothing here is taken from a past paper; the ranking reflects syllabus weight and how much content the source notes contain.

---

## UNIT I — Ranked potential 15-mark questions

| Rank | Potential 15-Mark Question | Topic | Priority |
|---|---|---|---|
| **1** | **Explain the OSI Reference Model in detail. Describe the functions of all seven layers with a neat diagram.** | OSI | 🔴 Very High |
| **2** | **Explain the TCP/IP protocol suite and compare it with the OSI model.** | Protocol layering | 🔴 Very High |
| **3** | **Explain network topologies in detail – Mesh, Star, Bus, Ring and Tree topology with advantages, disadvantages and applications.** | Topologies | 🔴 Very High |
| **4** | **Explain DNS in detail. Describe domain name space, hierarchy of name servers, name resolution, DNS messages and resource records.** | DNS | 🔴 Very High |
| **5** | **Explain HTTP in detail with request/response messages, request line, status line, headers, methods and persistent connections.** | HTTP | 🔴 Very High |
| **6** | **Explain electronic mail architecture and the protocols SMTP, POP3, IMAP and MIME.** | E-mail | 🔴 High |
| **7** | **Explain FTP architecture and operation. Describe the control connection, data connection, file types, data structures and transmission modes.** | FTP | 🔴 High |
| **8** | **Explain SNMP and its network-management architecture, including SNMP, SMI and MIB.** | SNMP | 🟠 High |
| **9** | **Explain data communication components, characteristics and the different modes of data flow.** | Data communication | 🟠 High |
| **10** | **Explain different categories of networks – LAN, MAN, WAN and internetworks.** | Network categories | 🟠 High |
| **11** | **Explain physical network structures, point-to-point and multipoint connections, and physical topology.** | Physical structures | 🟡 Medium |
| **12** | **Explain data representation and transmission modes: simplex, half-duplex and full-duplex.** | Data representation | 🟡 Medium |
| **13** | **Explain encapsulation and decapsulation in a layered model, and the interaction between peer layers.** | Layering | 🟡 Medium |
| **14** | **Explain sockets, IP address, port number, socket address and client/server communication.** | Sockets | 🟡 Medium |

---

## UNIT II — Ranked potential 15-mark questions

| Rank | Potential 15-Mark Question | Topic | Priority |
|---|---|---|---|
| **1** | **Explain TCP connection management in detail. Describe connection establishment and connection termination using suitable diagrams.** | Connection management | 🔴 Very High |
| **2** | **Explain TCP congestion control in detail. Describe the congestion window, slow start and congestion avoidance.** | Congestion control | 🔴 Very High |
| **3** | **Explain TCP in detail. Discuss its services, segment format, sequence number, acknowledgment number, flow/error control and connection management.** | TCP | 🔴 Very High |
| **4** | **Explain UDP in detail. Describe UDP services, datagram format, checksum calculation and applications.** | UDP | 🔴 Very High |
| **5** | **Compare TCP and UDP with respect to connection, reliability, flow control, error control, congestion control, overhead and applications.** | TCP vs UDP | 🔴 Very High |
| **6** | **Explain SCTP in detail. Discuss its features, multistreaming, multihoming, association establishment and packet format.** | SCTP | 🔴 High |
| **7** | **Explain TCP flow control using the sliding-window mechanism.** | Flow control | 🔴 High |
| **8** | **Explain the congestion-avoidance mechanisms DECbit and RED.** | DECbit / RED | 🔴 High |
| **9** | **Explain transport-layer services including process-to-process communication, port numbers, socket addresses, encapsulation/decapsulation and multiplexing/demultiplexing.** | Transport services | 🟠 High |
| **10** | **Explain transport-layer error control using sequence numbers, acknowledgments, timers and retransmission.** | Error control | 🟠 High |
| **11** | **Explain Quality of Service (QoS) and the requirements for providing QoS in computer networks.** | QoS | 🟠 High |
| **12** | **Explain connection-oriented and connectionless transport services with suitable examples.** | Services | 🟡 Medium |
| **13** | **Explain port numbers, well-known/registered/dynamic ranges and socket addresses with a suitable table.** | Ports | 🟡 Medium |

---

# 15-Mark Answers — UNIT I

## 1. Explain the OSI Reference Model in detail

**Full notes:** [[#7. OSI Model (15-mark topic)]]

### 1. Introduction
Networks are complex systems in which a message must be transformed at every stage — into bits, signals, frames, packets, segments, and finally back into usable data. Handling all of that in one monolithic design would be unmaintainable. The OSI model solves this by dividing network communication into **seven separate but related layers**.

### 2. Definition
> The **Open Systems Interconnection (OSI) model** is an **ISO standard** covering all aspects of network communications, first introduced in the **late 1970s**. An **open system** is a set of protocols that allows any two different systems to communicate **regardless of their underlying architecture**.

- **ISO is the organisation; OSI is the model.**
- It is **not a protocol**; it is a **model for understanding and designing** a flexible, robust and interoperable network architecture.

### 3. Core concept — protocol layering
A protocol defines the rules that the sender, the receiver and all intermediate devices must follow. When communication is simple one protocol may suffice; when it is complex the task is **divided among layers**, each with its own protocol. Layers have **three** defining behaviours: each layer **performs its own function**, **uses the services of the layer below**, and **offers services to the layer above**.

### 4. Architecture — the seven layers
Layers **1–3 are network support layers** (physical aspects of moving data: electrical specifications, physical connections, physical addressing, transport timing and reliability). Layers **5–7 are user support layers** (interoperability among unrelated software systems). **Layer 4 links the two subgroups.** Upper layers are almost always **software**; lower layers are hardware + software, except the **physical layer, which is mostly hardware**.

```mermaid
flowchart TB
    subgraph U["USER SUPPORT LAYERS (software)"]
        L7["7 Application - network services to the user"]
        L6["6 Presentation - translation, encryption, compression"]
        L5["5 Session - dialog control, synchronisation"]
    end
    L4["4 Transport - links the two subgroups; process-to-process delivery"]
    subgraph N["NETWORK SUPPORT LAYERS (hardware + software)"]
        L3["3 Network - logical addressing, routing"]
        L2["2 Data Link - framing, physical addressing, access control"]
        L1["1 Physical - bits, signals, data rate, media, topology, mode"]
    end
    L7 <--> L6 <--> L5 <--> L4 <--> L3 <--> L2 <--> L1
```

### 5. Components — function of every layer

| Layer | Function (as per the notes) |
|---|---|
| **1 Physical** | Physical characteristics of interfaces and medium; representation of **bits**; **data rate**; **bit synchronisation**; line configuration (point-to-point / multipoint); physical topology; **transmission mode** (simplex / half-duplex / full-duplex) |
| **2 Data link** | **Framing**; **physical addressing**; **flow control**; **error control** (detect and retransmit damaged or lost frames, recognise duplicates — via a **trailer**); **access control**; **hop-to-hop delivery** |
| **3 Network** | **Logical addressing**; **routing**; source-to-destination delivery across multiple links |
| **4 Transport** | **Service-point addressing (port address)**; **segmentation and reassembly**; **connection control**; **flow control** (end-to-end); **error control** (process-to-process, by retransmission) |
| **5 Session** | **Dialog control** (half-duplex or full-duplex); **synchronisation** via checkpoints — e.g. a checkpoint every 100 pages of a 2000-page file, so only pages 501–523 need resending after a crash |
| **6 Presentation** | **Translation** (sender-dependent ↔ common format); **encryption** (plain text → cipher text); **compression** |
| **7 Application** | Access to the network for user or software: **network virtual terminal**, **file transfer/access/management**, **mail services**, **directory services** (X.400, X.500, FTAM in the notes' figure) |

### 6. Working — encapsulation and decapsulation

```mermaid
flowchart TD
    A["Application data"] --> B["+ Layers 7/6/5 headers"]
    B --> C["+ Layer 4 header → <b>Segment</b>"]
    C --> D["+ Layer 3 header → <b>Packet</b>"]
    D --> E["+ Layer 2 header and trailer → <b>Frame</b>"]
    E --> F["Layer 1: bits encoded into signals"]
```

Decapsulation is the exact reverse: the receiver removes the trailer, then the layer-2 header, the layer-3 header and the layer-4 header, in that order, until the application data is delivered.

### 7. Workflow
`Sender application → L7/L6/L5 add headers → L4 adds transport header (segment) → L3 adds IP header (packet) → L2 adds header + trailer (frame) → L1 sends bits → receiver reverses the process`.

### 8. Packet / PDU format
| Layer | PDU | Header added |
|---|---|---|
| 7/6/5 | Data | session/presentation headers |
| 4 | **Segment** | transport header |
| 3 | **Packet** | network header |
| 2 | **Frame** | header + **trailer** |
| 1 | **Bit** | none — encoded as signals |

### 9. Example
A 2000-page file transfer with a **checkpoint after every 100 pages**: if the system crashes while sending page 523, only **pages 501 to 523** must be resent — pages before 501 need not be resent. (PDF example, session-layer synchronisation.)

### 10. Advantages
Modularity · interoperability between heterogeneous systems · easier maintenance and upgrading · a universal vocabulary for documentation · per-layer protocol standardisation · separation of hardware from software concerns.

### 11. Limitations
Not a protocol and not an implementation · layer boundaries are not always clean in real protocols · functionality is duplicated relative to TCP/IP · it was introduced **before** the protocols it was meant to describe, so TCP/IP (older) and OSI (newer) do not align · it cannot itself be implemented to carry traffic.

### 12. Applications
Used as the **reference model** for teaching, for comparing protocols, for troubleshooting (identify the failing layer), and for designing new protocol suites. Real implementations group its seven layers into fewer — which is what TCP/IP does.

### 13. Comparison and conclusion
| Layer | OSI | Typical TCP/IP grouping |
|---|---|---|
| 7/6/5 | separate | **Application** |
| 4 | Transport | **Transport** |
| 3 | Network | **Internet** |
| 2/1 | separate | **Host-to-network** (or Link) |

**Conclusion:** The OSI model remains the standard vocabulary of networking because it isolates each function of communication in its own layer, making networks understandable, teachable, maintainable and interoperable.

---

## 2. Explain the TCP/IP protocol suite and compare it with the OSI model

**Full notes:** [[#8. TCP/IP Protocol Suite]]

### 1. Introduction
A protocol suite is a set of protocols working together. Two models organise the protocols of the Internet: the **OSI reference model** (a theoretical ISO standard) and the **TCP/IP protocol suite** (the practical standard on which the Internet actually runs). Comparing them shows where each protocol actually sits.

### 2. Definition / origin
- The **TCP/IP protocol suite was developed prior to the OSI model**, therefore its layers **do not exactly match** those of the OSI model.
- The **original** suite was defined with **four layers**: **host-to-network, internet, transport, application**.
- Compared with OSI, we say it has **five layers**: **physical, data link, network, transport, application**.

### 3. Core concept — the layer correspondence
- The **host-to-network** layer ≈ the **combination of the physical and data link** layers.
- The **internet** layer ≈ the **network** layer.
- The **application** layer roughly does the job of the **session, presentation and application** layers, with the **transport** layer taking care of **part of the duties of the session layer**.
- The **first four layers** correspond to the **first four layers of OSI**; the **three topmost OSI layers** are represented in TCP/IP by a **single application layer**.

```mermaid
flowchart TB
    OSI7["OSI 7 Application"] --> M1["<b>TCP/IP Application</b>"]
    OSI6["OSI 6 Presentation"] --> M1
    OSI5["OSI 5 Session"] --> M1
    OSI4["OSI 4 Transport"] --> M2["<b>TCP/IP Transport</b><br/>TCP - UDP - SCTP"]
    OSI3["OSI 3 Network"] --> M3["<b>TCP/IP Internet</b><br/>IP + ARP, RARP, ICMP, IGMP"]
    OSI2["OSI 2 Data Link"] --> M4["<b>TCP/IP Host-to-network</b>"]
    OSI1["OSI 1 Physical"] --> M4
```

### 4. Architecture — the five layers and their protocols
| TCP/IP layer | Protocols / content |
|---|---|
| Application | HTTP, FTP, SMTP, POP3, IMAP, MIME, DNS, SNMP |
| Transport | **TCP**, **UDP**, **SCTP** |
| Network (Internet) | **IP** as the main protocol, supported by **ARP, RARP, ICMP, IGMP** |
| Data link | **No specific protocol defined** — supports all standard and proprietary protocols |
| Physical | **No specific protocol defined** — a TCP/IP network can be a **LAN or a WAN** |

### 5. Working
Data from an application is passed down the stack, gaining a transport header (segment), then an IP header (packet), then a data-link header and trailer (frame), and is transmitted as bits. At the destination each layer removes its own header. TCP/IP's practical difference from OSI is that the application layer absorbs the session, presentation and application duties, and the link layer is not standardised at all.

### 6. OSI vs TCP/IP comparison table
| # | OSI | TCP/IP |
|---|---|---|
| 1 | Developed **after** the protocols it describes (late 1970s) | Developed **before** the OSI model |
| 2 | **7 layers** | **5 layers** (originally 4: host-to-network, internet, transport, application) |
| 3 | An **ISO standard** | A **practical, de facto** standard |
| 4 | Separate **session, presentation, application** layers | All three merged into a single **application** layer; transport does part of the session duty |
| 5 | Separate **physical and data link** layers | Combined as **host-to-network** |
| 6 | Protocol-independent model | Built **around** the protocols (IP, TCP, UDP) |
| 7 | Reference model for **understanding and designing** | Actual **implementable suite** that runs the Internet |
| 8 | Transport protocols: TCP, UDP, SCTP | Same: TCP, UDP, SCTP |
| 9 | Network layer: IP (concept) | Network layer: **IP with ARP, RARP, ICMP, IGMP** |
| 10 | Strict separation of duties between adjacent layers | Layers often merge duties (ICMP, DHCP handled at the application layer) |

### 7. Example
A browser requests a page: the **application layer** creates an HTTP request; the **transport layer** (TCP) adds the segment header with port **80**; the **internet layer** (IP) adds the IP header and the destination address resolved earlier by **DNS**; the **host-to-network layer** adds the frame header and trailer and sends the bits. Note that in OSI terms, session and presentation duties were performed inside the TCP/IP application layer.

### 8. Advantages
- **Actually implemented** — it runs the Internet, so it is directly examinable and testable.
- **Platform independent** and **vendor neutral**.
- **Flexible at the link layer** — it works over LANs, WANs, Wi-Fi and any proprietary medium.

### 9. Limitations of TCP/IP as a model
- **Layers do not align cleanly with OSI**, so the two are not directly comparable.
- The application layer is **too broad** — it hides session and presentation duties.
- The **host-to-network layer is undefined**, so interoperability depends on the underlying technology.

### 10. Applications
Every Internet service: web, e-mail, file transfer, DNS, network management. The suite is the protocol stack of TCP/IP-based LANs and WANs.

### 11. Conclusion
OSI is the **reference model**; TCP/IP is the **working protocol suite**. OSI has 7 layers, TCP/IP has 5 (4 originally); the top three OSI layers collapse into TCP/IP's application layer, and the bottom two collapse into its host-to-network layer.

---

## 3. Explain network topologies in detail (Mesh, Star, Bus, Ring, Tree)

**Full notes:** [[#4. Network Topologies]]

### 1. Introduction
The **physical topology** is the way a network is laid out physically. Two or more devices connect to a **link**; two or more links form a **topology**. The topology determines cost, reliability, fault isolation and scalability, so it is one of the most frequently examined design decisions.

### 2. Definitions
- **Mesh** — every device has a **dedicated point-to-point link with every other device**.
- **Star** — every device has a dedicated point-to-point link with a **central controller (hub)**.
- **Bus** — one long **backbone cable** links all devices; nodes join it by **drop lines** and **taps**.
- **Ring** — each device has a dedicated point-to-point link with its **neighbouring device**; the signal travels in **one direction**.
- **Tree** — a **variation of the star** with a **primary hub** and **secondary hubs**.
- **Hybrid** — a **combination of two or more** topologies.

### 3. Core concept — links and ports
| Topology | Links for *n* devices | I/O ports per device |
|---|---|---|
| Mesh | $\dfrac{n(n-1)}{2}$ | $n-1$ |
| Star | $n$ | 1 |
| Bus | one backbone + $(n-1)$ drop lines | 1 plus a tap |
| Ring | $n$ | 2 |
| Tree | $n$ (roughly) | 1 plus hub ports |

### 4. Diagrams

**Mesh**
```mermaid
graph TD
    A(("A")) --- B(("B"))
    A --- C(("C"))
    A --- D(("D"))
    A --- E(("E"))
    B --- C
    B --- D
    B --- E
    C --- D
    C --- E
    D --- E
```

**Star**
```mermaid
flowchart TB
    H(("Central hub / switch"))
    H --- N1["Node 1"]
    H --- N2["Node 2"]
    H --- N3["Node 3"]
    H --- N4["Node 4"]
    N5["Node 5"] --- H
```

**Bus**
```mermaid
flowchart TB
    BB(("Backbone cable"))
    BB --- T1["Tap"] --- D1["Drop line"] --- N1["Node 1"]
    BB --- T2["Tap"] --- D2["Drop line"] --- N2["Node 2"]
    BB --- T3["Tap"] --- D3["Drop line"] --- N3["Node 3"]
    BB --- T4["Tap"] --- N4["Node n"]
    S["Signal source"] --> BB
```

**Ring**
```mermaid
flowchart LR
    N1(("Node 1<br/>repeater")) --> N2(("Node 2<br/>repeater"))
    N2 --> N3(("Node 3<br/>repeater"))
    N3 --> N4(("Node 4<br/>repeater"))
    N4 --> N1
```

**Tree**
```mermaid
flowchart TB
    P(("Primary hub<br/>ACTIVE - repeater,<br/>regenerates signal"))
    S1(("Secondary hub<br/>ACTIVE"))
    S2(("Secondary hub<br/>PASSIVE - physical connection only"))
    P --- S1
    P --- S2
    S1 --- A1["Node A"]
    S1 --- A2["Node B"]
    S2 --- B1["Node C"]
```

**Hybrid (the PDF's example: a star backbone with three bus networks)**
```mermaid
flowchart TB
    H(("Star backbone"))
    H --- B1(("Bus network 1"))
    H --- B2(("Bus network 2"))
    H --- B3(("Bus network 3"))
    B1 --- N1["Nodes"]
    B2 --- N2["Nodes"]
    B3 --- N3["Nodes"]
```

### 5. Working and the mesh formula
For **n** devices, each device must connect to the other **n − 1** devices, giving **n(n − 1) link-ends**. Every physical link consumes one port at each of its two ends, so

$$\text{Links}=\frac{n(n-1)}{2}, \qquad \text{I/O ports per device}=n-1$$

**Worked example (n = 5, from the PDF):**
$$\text{Links}=\frac{5(5-1)}{2}=\frac{5\times4}{2}=\frac{20}{2}=10 \text{ links}, \qquad \text{I/O ports}=5-1=4$$

### 6. Advantages / disadvantages (per topology)

| Topology | Advantages | Disadvantages |
|---|---|---|
| **Mesh** | No traffic problem; robust; privacy/security; easy fault identification and isolation | High cable requirement; high I/O port count; high hardware cost; installation and reconfiguration difficult; usually implemented in a limited fashion |
| **Star** | Easy installation and reconfiguration; less expensive than mesh; robust; easy fault identification/isolation; easy to add and modify | Depends on a **single point** — if the hub fails the whole system is dead; more cabling than ring or bus |
| **Bus** | Least cable; cost effective; easy installation | Heavy traffic; reconfiguration and fault isolation difficult; **signal reflection degrades quality**, so the number of taps and the distance between taps are limited; backbone may need replacement; a cable fault stops the whole system |
| **Ring** | Easy installation and reconfiguration (only two connections change); simple fault isolation | Unidirectional traffic; **a break in the ring can disable the entire network** (remedy: dual ring) |
| **Tree** | Combines the star's central control with hierarchical expansion; active primary hub regenerates the signal for long distances | Inherits the star's single-point dependency at each hub; more complex cabling |
| **Hybrid** | Combines the advantages of several topologies; scales well | Complex to design, cable and maintain; a fault in a shared backbone affects many nodes |

### 7. Applications
| Topology | Application named in the PDF |
|---|---|
| **Mesh** | Connection of **telephone regional offices** |
| **Star** | **Local-Area Networks (LAN)** |
| **Bus** | **Traditional Ethernet LANs** |
| **Ring** | **IBM's Local-Area Network** (token ring); now less popular due to the need for higher-speed LANs |
| **Tree** | **Cable TV technology** |
| **Hybrid** | A **star backbone with three bus networks** |

### 8. Topology comparison table
| Feature | Mesh | Star | Bus | Ring |
|---|---|---|---|---|
| **Structure** | Every device to every other device | All devices to a central hub | All devices on one backbone | Closed loop of neighbours |
| **Links** | $n(n-1)/2$ | $n$ | one backbone + drop lines | $n$ |
| **Cost** | Highest | Moderate | Lowest | Low–moderate |
| **Reliability** | Very high | Hub is a single point of failure | Very low | Low (break disables the network) |
| **Fault isolation** | Easy | Easy | Difficult | Simple |
| **Scalability** | Poor ($n^2$ growth) | Good | Difficult | Easy |
| **Installation** | Difficult | Easy | Easy | Easy |
| **Typical application** | Telephone regional offices | LANs | Traditional Ethernet | IBM LAN |

### 9. Conclusion
No topology is best in the abstract. **Mesh** maximises robustness and privacy but scales quadratically; **star** is the practical LAN choice; **bus** is cheapest but has a single point of failure; **ring** is simple but fragile; **tree** scales hierarchistically; **hybrid** is what most real networks become through growth.

---

## 4. Explain DNS in detail

**Full notes:** [[#13. DNS (15-mark topic)]]

### 1. Introduction
People remember names; routers need numbers. DNS is the directory service that bridges the two, and it is the first thing that must work before any web page, e-mail or FTP transfer can begin.

### 2. Definition
> **DNS is an internet service that translates domain names into IP addresses.** Every time you use a domain name, a DNS service must translate the name into an IP address.

- TCP/IP uses IP addresses to identify hosts; an IP address uniquely identifies the **connection** of a host to the Internet.
- Names are easier to remember, so the Internet needs a **directory system that maps a name to an address**.
- Names must be **unique** because addresses are unique.
- TCP/IP uses a **DNS client** and a **DNS server** to map a name to an address.

### 3. Core concept — flat vs hierarchical name space
- A **flat** name space assigns a name to an address; the name is a **sequence of characters without structure**. It **cannot be used in a large system such as the Internet** because it must be **centrally controlled** to avoid ambiguity and duplication.
- A **hierarchical** name space makes each name from several parts: nature of the organisation, name of the organisation, departments, and so on. This is implemented as the **domain name space** — an **inverted tree with the root at the top**, with only **128 levels (level 0 root to level 127)**.

```mermaid
flowchart TB
    ROOT["Root (level 0, null label)"]
    ROOT --> TLD["Top-level domain"]
    TLD --> S["Second-level domain (organisation)"]
    S --> SUB["Subdomain (department)"]
    SUB --> H["Host name"]
```

### 4. Components
| Term | Definition |
|---|---|
| **Label** | Each node's label — a string with a **maximum of 63 characters**; the **root label is a null string** |
| **FQDN** | A label terminated by a null string; contains the **full name of a host**, all labels from the most specific node to the root |
| **PQDN** | A label **not** terminated by a null string; starts at a node but **does not reach the root** |
| **Domain** | A **subtree** of the name space, named after the **node at the top of the subtree** |
| **Zone** | What a server is **responsible for / has authority over** |
| **Primary server** | Stores the zone file, **creates, maintains and updates** it, on a local disk |
| **Secondary server** | **Transfers** the complete zone information from another server; **neither creates nor updates** zone files |
| **Zone transfer** | The download of zone information from the primary by the secondary |
| **Resolver** | The **DNS client** that maps a name to an address or an address to a name |

### 5. Working — the PDF's six-step example
*A user knows only the file transfer server name **`afilesource.com``, but the TCP/IP suite needs the **IP address**.*
1. The user passes the host name to the **file transfer client**.
2. The file transfer client passes the host name to the **DNS client**.
3. Each computer, after being **booted**, knows the address of **one DNS server**. The DNS client sends a message to a DNS server with a **query** giving the file transfer server name, using the known IP address of the DNS server.
4. The DNS server **responds with the IP address** of the desired file transfer server.
5. The DNS server passes the IP address to the file transfer client.
6. The file transfer client now uses the received IP address to access the server.

### 6. Resolution workflow (iterative)

```mermaid
sequenceDiagram
    participant H as Host (application)
    participant R as Resolver
    participant L as Local DNS server
    participant RO as Root DNS server
    participant T as TLD DNS server
    participant A as Authoritative server
    H->>R: 1. Need the address of afilesource.com
    R->>L: 2. Query
    L->>RO: 3. Query
    RO-->>L: 4. Referral - ask the .com TLD server
    L->>T: 5. Query
    T-->>L: 6. Referral - ask the authoritative server
    L->>A: 7. Query
    A-->>L: 8. Answer - the IP address
    L-->>R: 9. Response
    R-->>H: 10. Deliver the IP address to the application
```

| Type | Behaviour |
|---|---|
| **Recursive** | The resolver asks one server; that server obtains the full answer and returns the final result |
| **Iterative** | Each server returns the **best answer it has**, usually a **referral** to a server closer to the answer, and the resolver repeats the query |

### 7. DNS on the Internet — three sections
- **Generic domains** — registered hosts by **generic behaviour**; the first level allows **14 possible labels**; each node is an **index** to the name space database.
- **Country domains** — **two-character country abbreviations** (e.g. `us`); the United States uses **state abbreviations as a subdivision** of `us` (e.g. `ca.us`). **`uci.ca.us` = University of California, Irvine, California, United States.**
- **Inverse domains** — used for **address-to-name** mapping.

### 8. Message format
- Two message types: **query** and **response**; both have the **same format**.
- **Query** = header + **question records**.
- **Response** = header + question records + **answer records** + **authoritative records** + **additional records**.
- **Two types of records**: **question records** (question section) and **resource records** (answer, authoritative and additional sections).
- DNS can use **UDP or TCP** on **well-known port 53**.

| Section | Contents |
|---|---|
| Header | Flags and counts |
| Question | Question records — the name and type being asked about |
| Answer | Resource records — the answer |
| Authority | Resource records — which server is authoritative |
| Additional | Resource records — extra information such as glue |

### 9. Example
`uci.ca.us` → *country domain* (`us`) → *national designation* (`ca`) → *organisation* (`uci`). Resolving it returns the IP address of the University of California, Irvine host.

### 10. Advantages
Human-readable names · hierarchical and **distributed**, so no single machine holds the whole database · supports **load distribution** and **mail exchange redirection** · independent of the physical network.

### 11. Limitations
Adds **latency** to every first connection · depends on a **reachable DNS server**; a DNS misconfiguration makes a host unreachable even when its IP address is correct · **cached records can be stale**.

### 12. Applications
Web browsing (HTTP host names), **e-mail** (MX records), FTP, and any application that identifies a host by name.

### 13. Conclusion
DNS is the Internet's naming backbone: a **hierarchical, distributed, cached** directory that converts names into addresses using **queries**, **referrals** and **authoritative answers** over **UDP or TCP port 53**.

---

## 5. Explain HTTP in detail

**Full notes:** [[#10. HTTP (15-mark topic)]]

### 1. Introduction
Every web page you open is fetched by HTTP. It is the protocol that turns a URL typed by a human into a document rendered by a browser, and it is a textbook example of a simple **client–server request/response** protocol.

### 2. Definition
> The **Hypertext Transfer Protocol (HTTP)** is a protocol used mainly to **access data on the World Wide Web**. It transfers text data, hypertext, audio and video.

- It is an **application-layer** protocol, uses the services of **TCP on well-known port 80**, and **uses ASCII characters**.
- A client can even connect directly to a server with **TELNET** and type the request by hand.

### 3. Architecture
**Client** (browser) sends a **request message**; **server** (web server) returns a **response message**. This exchange is the **HTTP transaction**.

```mermaid
flowchart LR
    U["User"] --> B["Browser (HTTP client)"]
    B -->|"HTTP request over TCP port 80"| S["Web server (HTTP server)"]
    S -->|"HTTP response"| B
```

### 4. Message format — four sections
**Request** = **request line** + header lines + **blank line** + sometimes a **body**.
**Response** = **status line** + header lines + **blank line** + sometimes a **body**.
The other three sections have the **same names** in both, but their **contents differ**.

```mermaid
flowchart TB
    subgraph REQ["REQUEST"]
        R1["<b>Request line</b><br/>method URL version"] --- R2["Header lines"] --- R3["Blank line"] --- R4["Body (sometimes)"]
    end
    subgraph RSP["RESPONSE"]
        S1["<b>Status line</b><br/>version status-code status-phrase"] --- S2["Header lines"] --- S3["Blank line"] --- S4["Body (sometimes)"]
    end
```

### 5. Request line, URL and status line
- **Request line** — three fields separated by one space: **method**, **URL**, **version**.
- **URL parts** — **protocol** (used to retrieve the document), **host** (IP address or unique name), **port** (a **16-bit integer**, normally predefined), **path** (location and name of the file, directories top to bottom, then the file name).
- **Status line** — three fields separated by spaces, terminated by **CRLF**: **version**, **status code**, **status phrase** (the code explained in text form).

| Method | Meaning |
|---|---|
| **GET** | Most commonly used; the **body of the message is empty** |
| **HEAD** | Client needs only **some information** about the page (e.g. the **last time it was modified**); also used to **test the validity of a URL** |
| **PUT** | The **inverse of GET**; allows the client to **post a new web page** on the server (if permitted) |
| **POST** | Like PUT, but used to **send information to the server to be added to or modify the web page** |

| Status range | Meaning |
|---|---|
| **1xx** | Informational only |
| **2xx** | **Successful request** |
| **3xx** | **Redirect** the client to another URL |
| **4xx** | Error **at the client site** |
| **5xx** | Error **at the server site** |

### 6. Header types
| Header type | Contains | Present in |
|---|---|---|
| **General** | Information about the message | **Both** messages |
| **Request** | Client's configuration and document format | **Request only** |
| **Response** | Server's configuration and special information about the request | **Response only** |
| **Entity** | Information about the **body** | **Response** and some **request** messages |

### 7. Persistent vs non-persistent connections
- **HTTP version 1.1 specifies a persistent connection by default.**
- In a **persistent connection** the server **leaves the connection open** for more requests after sending a response, and closes it **at the client's request** or on **time-out**.
- In a **non-persistent** connection, one TCP connection carries one request–response pair.

```mermaid
flowchart TB
    subgraph P["Persistent (HTTP 1.1 default)"]
        C1["Client"] -->|"one TCP connection"| S1["Server"]
        S1 -->|"response 1"| C1
        C1 -->|"request 2 on the same connection"| S1
        S1 -->|"response 2"| C1
        S1 -->|"closed on client request or timeout"| C1
    end
    subgraph N["Non-persistent"]
        C2["Client"] -->|"open"| S2["Server"]
        S2 -->|"request / response, then close"| C2
        C2 -->|"open again"| S2
    end
```

### 8. Request/response sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant S as HTTP server (port 80)
    C->>S: GET /usr/bin/image1 HTTP/1.1
    Note right of C: Header accepts GIF or JPEG<br/>No body in the request
    S-->>C: HTTP/1.1 200 OK
    Note right of S: Status line + 4 header lines<br/>(date, server, MIME version, length)
    S-->>C: Body = the image document
```

```mermaid
sequenceDiagram
    participant C as Client
    participant S as HTTP server
    C->>S: POST /cgi-bin/form HTTP/1.1
    Note right of C: 4 header lines + request body
    S-->>C: Status line + 4 header lines
    S-->>C: Body = created CGI document
```

### 9. Example
- **GET example** — retrieve an image with the path **`/usr/bin/image1`**. The request line shows the method (**GET**), the URL and version (**1.1**). The header has **two lines** showing the client accepts **GIF or JPEG**. The request has **no body**. The response has a status line and **four header lines** giving the **date, server, MIME version and length**, followed by the **body**.
- **TELNET example** — the next three lines are the **request line (GET)**, the **header (defining the host)** and a **blank terminating the request**. The server response is **seven lines starting with the status line**, terminated by a blank line; a file of **14,230 lines** follows.

### 10. Advantages
Simple and stateless request/response model · universally supported · persistent connections in 1.1 cut connection overhead · works over TCP on a well-known port so it passes most firewalls · carries text, hypertext, audio and video.

### 11. Limitations
Non-persistent mode needs a separate TCP connection per object · the protocol keeps **no state** between requests (sessions must be tracked by cookies) · less suited than SMTP for messages that must be **stored and delivered later**.

### 12. Comparison with FTP and SMTP
| | HTTP | FTP | SMTP |
|---|---|---|---|
| Connections | **One** TCP connection | **Two** (control + data) | — |
| Port | **80** | **20** and **21** | — |
| Interpretation | By **programs**, not humans | — | By **humans** |
| Delivery | **Immediate** | — | **Stored and delivered** |

> The notes conclude: **"HTTP functions as a combination of FTP and SMTP."**

### 13. Applications and conclusion
HTTP is used to access and transfer data on the **World Wide Web** — pages, images, audio and video. **Conclusion:** HTTP's strength is its simplicity: a fixed four-section message, a small set of methods, five classes of status code, and persistent connections in version 1.1 — all of which make it trivially cacheable and universally implemented.

---

## 6. Explain electronic mail architecture and the protocols SMTP, POP3, IMAP and MIME

**Full notes:** [[#12. Electronic Mail]]

### 1. Introduction
E-mail is one of the most popular Internet services. It is a **store-and-forward** system: a message is handed to a mail server, which delivers it to another mail server, where it waits until the recipient collects it. Three protocols make that work — **SMTP** moves mail, **POP3/IMAP** retrieve it, and **MIME** lets it carry more than plain text.

### 2. Definition
- **SMTP is an internet standard protocol used for transferring electronic mail messages from one computer to another.** It specifies **how two mail systems interact** and **the format of control messages** they exchange to transfer mail.
- Email is used for messages that include **text, audio, video** to one or more recipients, and is considered a **one-way transaction**.

### 3. Architecture components
| Component | Full name | Role |
|---|---|---|
| **UA** | **User Agent** | **Prepares the message and encloses it in an envelope** |
| **MTA** | **Message Transfer Agent — SMTP** | **Transfers the mail across the Internet** |
| **MAA** | **Message Access Agent — POP and IMAP** | **Accesses the mailbox** on behalf of the user agent |

**User agents** — command-driven: **mail, pine, elm**; GUI-based: **Eudora, Outlook, Netscape**.

### 4. The four architectural scenarios
| Scenario | Situation | Components needed |
|---|---|---|
| 1 | Sender and receiver on the **same system** | **Two UAs** |
| 2 | Sender and receiver on **different systems** | **Two UAs + a pair of MTAs** |
| 3 | Sender connected to the mail server via **LAN or WAN** | **Two UAs + two pairs of MTAs** |
| 4 | **Both** sender and receiver connected via LAN/WAN | **Two UAs + two pairs of MTAs + a pair of MAAs** — *the most common situation today* |

### 5. Format of a mail
- **Mail is a text file.**
- **Envelope** — sender address, receiver address, other information (used for transport).
- **Message** — **mail header** (sender, receiver, subject and other information) and **mail body** (the actual information).

```mermaid
flowchart TB
    ENV["<b>Envelope</b><br/>sender address, receiver address,<br/>other information"] --- MSG
    subgraph MSG["<b>Message</b>"]
        HDR["<b>Mail header</b> - sender, receiver, subject"]
        BODY["<b>Mail body</b> - the actual information"]
    end
```

### 6. Push versus pull
- **Push** — the sender's mail server pushes the message to the receiver's mail server (**SMTP**).
- **Pull** — the receiver's agent pulls the message from the mail server using a **message access agent** (**POP3 / IMAP4**).

### 7. The protocols compared
| Protocol | Full name | Category | Function |
|---|---|---|---|
| **SMTP** | Simple Mail Transfer Protocol | **MTA** | Transfers mail between mail servers, and from the user agent to the sender's mail server |
| **POP3** | Post Office Protocol version 3 | **MAA** | Downloads mail from the receiver's mail server to the user agent |
| **IMAP4** | Internet Message Access Protocol version 4 | **MAA** | Accesses mail on the server with richer folder and message-state support |
| **MIME** | Multipurpose Internet Mail Extensions | Format extension | Allows e-mail to carry **non-text** content and defines the **content-transfer-encoding** |

### 8. Complete workflow

```mermaid
sequenceDiagram
    participant A as Sender MUA
    participant C1 as Sender mail server (SMTP)
    participant C2 as Receiver mail server (SMTP)
    participant B as Receiver MUA (POP3 / IMAP)
    A->>A: Compose the message; fill the envelope<br/>(From, To, Subject, headers, body)
    A->>C1: Submit mail using SMTP
    C1->>C2: SMTP transfer across the Internet
    Note right of C1: The message is stored until collected
    B->>C2: POP3 or IMAP request (pull)
    C2-->>B: Message(s) delivered
```

### 9. MIME detail
- **MIME header** — extra header fields describing the non-text content.
- **Data types and subtypes** — content is classified into a small number of top-level **data types**, each with **subtypes**.
- **Content-transfer-encoding** — how the body bytes are encoded so a text-only mail system can carry binary data.
- *Additional Reference:* top-level types **text, image, audio, video, application, message, multipart**; encodings **7bit, 8bit, binary, quoted-printable, base64**.

### 10. Advantages
Fast, asynchronous and cheap · supports text, audio and video through MIME · mail is **stored** on the server, so the recipient reads it whenever they are online · one message can go to **multiple recipients**.

### 11. Limitations
Considered a **one-way transaction** · delivery is **not instant** (mail is stored and delivered, unlike HTTP's immediate delivery) · requires **two protocols** on the receiving side, complicating configuration · no built-in strong authentication or encryption in the base protocol.

### 12. Applications
Personal and organisational correspondence, notifications, mailing lists, and any application-to-person messaging over the Internet.

### 13. Conclusion
E-mail's architecture separates three jobs cleanly: **SMTP** moves mail, **POP3/IMAP** retrieve it, and **MIME** decides what it may contain. Mastering that split — and the four architectural scenarios — is the whole of the topic.

---

## 7. Explain FTP architecture and operation

**Full notes:** [[#11. FTP]]

### 1. Introduction
Transferring files from one computer to another is one of the most common tasks in networking, and the **greatest volume of data exchange on the Internet today is due to file transfer**. FTP is the standard mechanism provided by TCP/IP for copying a file from one host to another.

### 2. Definition
> **File Transfer Protocol (FTP) is the standard mechanism provided by TCP/IP for copying a file from one host to another.**

- FTP uses the services of **TCP** and needs **two TCP connections**:
  - **Well-known port 20** — the **data** connection
  - **Well-known port 21** — the **control** connection
- Problems FTP solves: the two systems may use **different file name conventions**, **different ways to represent text and data**, and **different directory structures**.

### 3. Why two connections
- **Separation of commands and data transfer makes FTP more efficient.**
- **Commands are very simple** — a line of command or a line of response at a time — so the **control connection uses very simple rules**.
- The **data connection** needs **more complex rules** because of the **variety of data types transferred**.

### 4. Components and connections
**Client (3 components):** user interface · client control process · client data transfer process.
**Server (2 components):** server control process · server data transfer process.

| Connection | Between | Ports | Lifetime |
|---|---|---|---|
| **Control** | control processes | **21** | **Maintained during the entire interactive FTP session** |
| **Data** | data transfer processes | **20** | **Opened and then closed for each file transferred** |

```mermaid
flowchart TB
    subgraph C["FTP CLIENT"]
        CU["User interface"] --> CC["Client control process"]
        CD["Client data transfer process"]
    end
    subgraph S["FTP SERVER"]
        SC["Server control process"]
        SD["Server data transfer process"]
    end
    CC <==>|"CONTROL CONNECTION - port 21 - stays open"| SC
    CD <==>|"DATA CONNECTION - port 20 - per file"| SD
```

### 5. Control connection — the two steps
1. The server issues a **passive open** on the **well-known port 21** and waits for a client.
2. The client uses an **ephemeral port** and issues an **active open**.

- The control connection **remains open** during the entire process.
- The service type is **minimise delay**, because it is an **interactive connection between a human user and a server**.

### 6. Data connection — the three things the client must define
| Aspect | Options |
|---|---|
| **File type** | **ASCII file** · **EBCDIC file** · **image file** |
| **Data structure** | **File structure** (default — no structure, a continuous stream of bytes) · **Record structure** (divided into records; **only with text files**) · **Page structure** (divided into pages, each with a page number and page header; stored and accessed randomly or sequentially) |
| **Transmission mode** | **Stream mode** (default — continuous stream of bytes) · **Block mode** (data delivered in blocks, **each block preceded by a 3-byte header**: 1 **block descriptor** + 2 bytes for the **size of the block**) · **Compressed mode** |

### 7. File transfer operations
File transfer in FTP means one of **three** things: **retrieving a file** (server → client), **storing a file** (client → server), and **directory listing** (server → client).

```mermaid
flowchart TD
    A["Command sent over the CONTROL connection (port 21)"] --> B{"Command"}
    B -->|RETR| C["Retrieve a file (server to client)"]
    B -->|STOR| D["Store a file (client to server)"]
    B -->|LIST| E["Directory listing (server to client)"]
    C --> F["Client defines file type, structure and mode"]
    D --> F
    E --> F
    F --> G["DATA connection opened (port 20); data transferred"]
    G --> H["DATA connection closed"]
    H --> I["CONTROL connection remains open for the next command"]
```

### 8. Advantages
Two-connection design keeps the **control channel interactive and simple** while the data channel handles complex data types · efficient for **bulk transfer** · solves heterogeneity of file names, text representation and directory structures · the well-known ports make it easy to identify and firewall.

### 9. Limitations
**Two TCP connections** per session — more overhead than HTTP's single connection · control and data use **different ports** (21 and 20), which is often blocked by firewalls · commands are short lines, so many round trips are needed for a session with many small operations.

### 10. Applications
Bulk file transfer between hosts, publishing and downloading files, mirroring of repositories, and any application needing reliable upload or download of large files.

### 11. Comparison with HTTP
| Aspect | HTTP | FTP |
|---|---|---|
| TCP connections | **One** | **Two** (control + data) |
| Ports | **80** | **20** (data), **21** (control) |
| Design intent | Accessing web resources | Bulk file transfer |
| Message interpretation | By programs | Commands and responses read by a user interface |
| Data types / modes | One general body format | ASCII / EBCDIC / image; file, record or page structure; stream, block or compressed mode |

### 12. Conclusion
FTP's identity lies in its **two-connection architecture** and its explicit negotiation of **file type, data structure and transmission mode**. Remember **21 (control)**, **20 (data)**, and the fact that the control connection **outlives** every data connection.


---
tags:
  - CS3591
  - computer-networks
  - 15-mark
  - unit-2
aliases:
  - Unit 2 15 Mark Answers
---

# 15-Mark Answers — UNIT II

---

## 1. Explain TCP connection management (establishment and termination)

**Full notes:** [[#9. TCP Connection Management (highest-priority topic)]]

### 1. Introduction
> **TCP is connection-oriented.** A connection-oriented transport protocol **establishes a logical path between the source and destination**, and all the segments belonging to a message are then sent over this logical path.

TCP transmits data in **full-duplex mode**, so each party must **initialise communication and get approval from the other party before any data are transferred**.

### 2. Connection-oriented service — the three phases
1. The two TCPs **establish a logical connection** between them.
2. Data are **exchanged in both directions**.
3. The connection is **terminated**.

### 3. States (finite state machine)
All connections **start in CLOSED**. Each arc is labelled with a **tag of the form event/action**.

- The server performs a **passive open** → **LISTEN**.
- The client performs an **active open**, sends a **SYN** → **SYN-SENT**.
- The server receives the SYN → **SYN-RCVD**, and replies with **SYN + ACK**.
- The client receives SYN+ACK → **ESTABLISHED**, and sends an **ACK**.
- The server receives the ACK → **ESTABLISHED**.

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: server passive open
    LISTEN --> SYN_RCVD: SYN arrives / reply SYN+ACK
    CLOSED --> SYN_SENT: client active open / send SYN
    SYN_SENT --> SYN_RCVD: receive SYN+ACK
    SYN_RCVD --> ESTABLISHED: receive ACK
    ESTABLISHED --> CLOSE_WAIT: receive FIN / send ACK
    CLOSE_WAIT --> LAST_ACK: application closes / send FIN
    LAST_ACK --> CLOSED: receive FIN / send ACK
```

### 4. Connection establishment — the three-way handshake
> **The connection establishment in TCP is called three-way handshaking.**

**Step 1 — the client sends a SYN segment.** Only the **SYN flag** is set. It is for **synchronization of sequence numbers**. The client chooses a **random number** as its first sequence number — the **initial sequence number (ISN)** — and sends it to the server. The SYN is a **control segment and carries no data**, but **it consumes one sequence number** because it must be acknowledged.

**Step 2 — the server sends a SYN + ACK segment.** **Two flags** (SYN and ACK), giving it a **dual purpose**:
1. it is a **SYN for communication in the other direction** — the server initialises its own sequence numbering for the bytes it sends to the client;
2. it **acknowledges the client's SYN** by setting the **ACK flag** and showing the **next sequence number it expects to receive**.

Because the segment contains an acknowledgment it must also define the **receive window size, rwnd**, for the client to use. Since it plays the role of a SYN it must be acknowledged, so it **consumes one sequence number**.

**Step 3 — the client sends an ACK segment.** It acknowledges receipt of the second segment using the **ACK flag** and the **acknowledgment number** field. An ACK segment **carrying no data consumes no sequence number**.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over S: passive open → LISTEN
    Note over C: active open → SYN-SENT
    C->>S: 1. SYN  seq = x (ISN)<br/>SYN flag only, no data, consumes 1 sequence number
    S->>C: 2. SYN + ACK  seq = y, ack = x + 1<br/>advertises rwnd; consumes 1 sequence number
    C->>S: 3. ACK  ack = y + 1<br/>no data, consumes no sequence number
    Note over C,S: CONNECTION ESTABLISHED (full duplex)
```

```mermaid
flowchart TD
    A["Server: passive open → LISTEN"] --> B["Client: active open → SYN-SENT"]
    B --> C["1. Client sends SYN<br/>seq = ISN, no data,<br/>consumes 1 sequence number"]
    C --> D["2. Server replies SYN + ACK<br/>own ISN, ack = client ISN + 1,<br/>advertises rwnd, consumes 1 sequence number"]
    D --> E["3. Client sends ACK<br/>ack = server ISN + 1,<br/>consumes no sequence number"]
    E --> F["Client → ESTABLISHED"]
    F --> G["Server receives ACK → ESTABLISHED"]
    G --> H["Full-duplex data transfer begins"]
```

> **Why three segments?** Each side must choose its own ISN and must receive confirmation that the other's ISN arrived correctly. Two segments would leave each side unsure whether its own SYN was received; the third ACK resolves that, and it is also where the client finally advertises its own **rwnd**.

### 5. Data transfer
Data are exchanged in **both directions**. Every segment carries a **sequence number** and a **cumulative acknowledgment number**, and advertises the **window size (rwnd)**. Reliability comes from the **acknowledgment mechanism**, the **checksum** and **retransmission by timer**.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Segment 1  seq = 1000
    S-->>C: ACK ack = 2000 (cumulative)
    C->>S: Segment 2  seq = 2000
    Note over S: Segment 2 lost - no ACK arrives
    Note over C: Timer expires → retransmit
    C->>S: Retransmitted Segment 2
    S-->>C: ACK ack = 3000
```

### 6. Connection termination — three-way handshaking
**Either party** can close the connection, although it is **usually initiated by the client**.

**Step 1 — the client sends a FIN segment.** After receiving a close command from its process, the client TCP sends a segment with the **FIN flag** set. The FIN may include the **last chunk of data**, or it may be just a control segment. If it is only a control segment it **consumes only one sequence number** because it must be acknowledged.

**Step 2 — the server sends a FIN + ACK segment.** The server TCP, after receiving the FIN, **informs its process** and sends a segment that **confirms receipt of the FIN** and at the same time **announces the closing of the connection in the other direction**. It can also carry the **last chunk of data from the server**; if it carries no data it **consumes only one sequence number**.

**Step 3 — the client sends an ACK segment.** It **confirms receipt of the FIN** and contains an acknowledgment number that is **one plus the sequence number received in the FIN segment** from the server. It **cannot carry data and consumes no sequence numbers**.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: 1. FIN (may carry the last data chunk)<br/>if control only, consumes 1 sequence number
    S-->>C: 2. ACK (ack = client FIN seq + 1)
    S-->>C: 3. FIN + ACK (may carry the last data chunk)
    C->>S: 4. ACK  ack = server FIN seq + 1<br/>no data, consumes no sequence number
    Note over C,S: CONNECTION CLOSED in both directions
    Note over C,S: The PDF describes this as <b>three-way handshaking</b> in three steps — FIN, then FIN+ACK, then ACK (Unit 2 p20). The server's ACK and its FIN are drawn as two arrows here so that the acknowledgment of the client's FIN is visible; the PDF folds them into a single FIN+ACK segment.
```

### 7. Half-close
- One end can **stop sending data while still receiving data** — a **half close**. Either side may request it; it occurs when **the server needs all the data before processing can begin**.
- **PDF example — sorting:** the client sends data to be sorted, so the client, after sending all data, closes the **client-to-server** direction. The **server-to-client** direction must remain open to return the sorted data. The client half-closes with a **FIN**; the server **accepts with an ACK** and can still send data; when the server has sent everything it sends a **FIN**, acknowledged by an **ACK** from the client.
- After half-closing, data travels server → client and acknowledgments client → server. **The client cannot send any more data.**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: All data to be sorted
    C->>S: FIN (client half-closes)
    S-->>C: ACK (server accepts the half-close)
    S-->>C: Sorted data
    S->>C: FIN
    C-->>S: ACK
    Note over C,S: Connection fully closed
```

### 8. Sequence-number accounting (high-yield table)
| Segment | Carries data? | Sequence numbers consumed |
|---|---|---|
| **SYN** | No | **1** |
| **SYN + ACK** | No | **1** |
| **ACK** (no data) | No | **0** |
| **FIN** (control only) | No | **1** |
| **FIN + ACK** (no data) | No | **1** |
| **ACK** terminating the close | No | **0** |

### 9. Advantages
Guarantees both ends agree on initial sequence numbers before any data moves · **full duplex** from the first data segment · flow control parameters (**rwnd**) are exchanged during the handshake · clean, acknowledged teardown prevents data loss at close.

### 10. Limitations
Three segments of **overhead** before any data · a lost SYN causes a **retry with exponential backoff** · the connection occupies state and buffers on both hosts for its whole life · a single TCP connection's failure kills all of its streams (this is what SCTP's multistreaming fixes).

### 11. Applications
Every reliable TCP service: **HTTP, FTP control and data, SMTP, Telnet, SSH**.

### 12. Comparison: establishment vs termination
| | Establishment | Termination |
|---|---|---|
| Flag used | **SYN** | **FIN** |
| Messages | **3** (SYN, SYN+ACK, ACK) | **3 steps / 4 segments** (FIN, ACK, FIN+ACK, ACK) |
| States used | CLOSED, LISTEN, SYN-SENT, SYN-RCVD, ESTABLISHED | ESTABLISHED, CLOSE_WAIT, LAST_ACK, CLOSED |
| Sequence numbers consumed | SYN and SYN+ACK each consume 1 | each FIN consumes 1 |
| Window advertised | Yes (**rwnd** in SYN+ACK and ACK) | Not required |

### 13. Conclusion
Connection management is what makes TCP "reliable" in the sense that matters — not just retransmitting bytes, but **agreeing on a starting point, exchanging flow-control credit, and closing both directions in an orderly, acknowledged way**. Learn the three diagrams (SYN, FIN, half-close) and the sequence-number accounting table, and this question is secure.

---

## 2. Explain TCP congestion control (congestion window, slow start, congestion avoidance)

**Full notes:** [[#12. TCP Congestion Control (15-mark topic)]]

### 1. Introduction
Flow control protects the **receiver**; congestion control protects the **network**. Without congestion control, a set of fast senders can fill every queue in the Internet and collapse throughput for everyone.

### 2. Congestion and its cause
- **Congestion in a network may occur if the load on the network — the number of packets sent to the network — is greater than the capacity of the network — the number of packets a network can handle.**
- **Congestion control** refers to the mechanisms and techniques that **control the congestion and keep the load below the capacity**.
- TCP uses a **congestion window, cwnd**, whose size is **controlled by the congestion situation in the network**.

### 3. Core concept — cwnd, rwnd and the send window
> The **cwnd** variable and the **rwnd** variable together define the size of the send window in TCP. The first is related to the **congestion in the middle (network)**; the second is related to the **congestion at the end**. The **actual size of the window is the minimum of these two.**

$$
\text{Actual window size}=\min(\text{rwnd},\ \text{cwnd})
$$

```mermaid
flowchart TD
    A["Senders increase their rate"] --> B{"Load > capacity?"}
    B -->|"No"| C["Network healthy"]
    B -->|"Yes"| D["<b>CONGESTION</b><br/>queues grow, delay rises, packets dropped"]
    D --> E["TCP detects loss / delay and reduces cwnd"]
    E --> F["Slow start grows cwnd again,<br/>carefully"]
    F --> B
```

### 4. Congestion policies
> **TCP's general policy for handling congestion is based on three algorithms: slow start, congestion avoidance, and fast recovery.**

```mermaid
flowchart LR
    A["<b>Slow start</b><br/>cwnd = cwnd + 1 per ACK<br/>exponential"] --> B["<b>Congestion avoidance</b><br/>cwnd = cwnd + 1/cwnd per ACK<br/>additive"] --> C["<b>Fast recovery</b><br/>halve cwnd and continue<br/>instead of restarting"]
```

### 5. Slow start — exponential increase
- The size of the congestion window **starts with one maximum segment size (MSS)**. The sender starts with **cwnd = 1** and can send only one segment.
- After the first ACK arrives, the acknowledged segment is **purged from the window**, leaving one empty slot; the window size is **also increased by 1**, because the arrival of an acknowledgment is a **good sign that there is no congestion in the network**. The window is now **2**.
- After sending two segments and receiving two individual ACKs, the window becomes **4**, and so on.

$$
\text{If an ACK arrives:}\quad \text{cwnd}=\text{cwnd}+1
$$

- In terms of RTTs the growth is **exponential** — a very aggressive approach.
- **A slow start cannot continue indefinitely.** The sender keeps a variable called **ssthresh (slow-start threshold)**. **When the window size in bytes reaches this threshold, slow start stops and the next phase starts.**
- **Delayed acknowledgments** make slow start slower: for each ACK, cwnd increases by only 1, so if two segments are acknowledged **cumulatively** cwnd increases by 1, not 2. The growth is still exponential but **not a power of 2** — with one ACK for every two segments it is a power of **1.5**.

```mermaid
flowchart LR
    A["cwnd = 1"] -->|"1 ACK"| B["cwnd = 2"] -->|"2 ACKs"| C["cwnd = 4"] -->|"4 ACKs"| D["cwnd = 8"] -->|"8 ACKs"| E["cwnd = 16"]
    E --> F{"cwnd >= ssthresh?"}
    F -->|"No"| G["Keep growing exponentially"]
    F -->|"Yes"| H["Switch to <b>congestion avoidance</b>"]
```

| RTT | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| cwnd (slow start) | 1 | 2 | 4 | 8 | 16 | 32 |

### 6. Congestion avoidance — additive increase
- To **avoid congestion before it happens**, the exponential growth must be slowed down.
- **Congestion avoidance** increases cwnd **additively instead of exponentially**. When cwnd reaches the **slow-start threshold**, the slow-start phase stops and the additive phase begins. **Each time the whole "window" of segments is acknowledged, the window is increased by one.** A *window* is the number of segments transmitted during one RTT.
- **Worked example from the PDF:** start with **cwnd = 4** → send four segments. After **four ACKs** arrive, the acknowledged segments are purged, leaving one extra empty slot, so the window increases by 1 → **cwnd = 5**. After five ACKs → **6**, and so on.

$$
\text{If an ACK arrives:}\quad \text{cwnd}=\text{cwnd}+\frac{1}{\text{cwnd}}
$$

- The window increases by only a **1/cwnd portion of MSS**; **all segments in the previous window must be acknowledged to increase the window by 1 MSS**.
- Growth in terms of RTTs is **linear** — much more conservative than slow start.
- **Lost acknowledgments may create a deadlock if they are not properly handled.**

```mermaid
flowchart LR
    A["cwnd = 4"] -->|"4 ACKs"| B["cwnd = 5"] -->|"5 ACKs"| C["cwnd = 6"] -->|"6 ACKs"| D["cwnd = 7"] -->|"7 ACKs"| E["cwnd = 8"]
    E --> F["<b>Congestion detected</b>"] --> G["ssthresh = cwnd / 2<br/>cwnd = 1 - restart slow start"]
```

| RTT | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| cwnd (congestion avoidance) | 4 | 5 | 6 | 7 | 8 | 9 |

### 7. Fast recovery
*(Additional Reference — named in the PDF's policy list but not explained there.)* On a loss detected by **three duplicate ACKs** — a probable retransmission rather than a timeout — the congestion is treated as mild: the sender **halves** the window (**ssthresh = cwnd/2**) and continues in **congestion avoidance** from the new value instead of restarting from 1. On a **timeout**, full **slow start** is repeated because the loss is treated as severe.

### 8. Complete workflow

```mermaid
flowchart TD
    S["Connection established"] --> SL["<b>SLOW START</b><br/>cwnd = 1 MSS<br/>cwnd = cwnd + 1 per ACK"]
    SL --> T{"cwnd >= ssthresh?"}
    T -->|"No"| SL
    T -->|"Yes"| CA["<b>CONGESTION AVOIDANCE</b><br/>cwnd = cwnd + 1/cwnd per ACK"]
    CA --> L{"Loss detected?"}
    L -->|"3 duplicate ACKs"| FR["<b>FAST RECOVERY</b><br/>ssthresh = cwnd/2<br/>cwnd = ssthresh, stay in avoidance"]
    L -->|"Timeout"| SS["<b>SLOW START again</b><br/>ssthresh = cwnd/2, cwnd = 1 MSS"]
    FR --> CA
    SS --> SL
    CA --> MIN["<b>Send window = min(rwnd, cwnd)</b>"]
    FR --> MIN
    SS --> MIN
```

### 9. Comparison table — slow start vs congestion avoidance
| Aspect | Slow start | Congestion avoidance |
|---|---|---|
| **Growth type** | **Exponential** | **Additive (linear)** |
| **Update rule** | $\text{cwnd}=\text{cwnd}+1$ per ACK | $\text{cwnd}=\text{cwnd}+1/\text{cwnd}$ per ACK |
| **Starts from** | **1 MSS** | The **ssthresh** value at which slow start stopped |
| **cwnd per RTT** | 1 → 2 → 4 → 8 → 16 | +1 per RTT |
| **Stopping condition** | **cwnd reaches ssthresh** | Continues until **congestion is detected** |
| **Purpose** | Ramp up quickly on an idle/new path | Probe capacity **without** overrunning it |
| **Effect of delayed ACKs** | Grows as a power of **1.5** instead of 2 | Slower, but still one MSS per full window |

### 10. Advantages
Keeps the **average queue low**, so latency stays low while throughput is high · **self-tuning** — no configuration of the network is needed · reacts automatically to loss and to the **end-to-end signals** the source can observe · complements receiver-side **flow control**, protecting the network as well as the receiver.

### 11. Limitations
TCP infers congestion from **packet loss and delay increase** — an assumption that is weaker on wireless links or with high-bandwidth paths where loss is not caused by congestion · **cwnd is a sender-local estimate**; routers are not told directly (that is what DECbit, RED and ECN are for) · recovery after a timeout is slow, which is why **fast recovery** exists · the global optimum is not achieved; TCP is **greedy and distributed**, not optimal.

### 12. Applications
Any **reliable TCP transfer** — HTTP, FTP, e-mail — where the sending rate must be matched to the available capacity of the path.

### 13. Conclusion
Congestion control is the sum of two growth rules and one reaction rule: **grow exponentially (slow start), grow additively (congestion avoidance), and back off on loss (fast recovery)** — all bounded by the receiver's **rwnd** through $\min(\text{rwnd}, \text{cwnd})$. Learn the two update formulas and the two cwnd tables; they are the marks.

---

## 3. Explain TCP in detail

**Full notes:** [[#8. TCP (15-mark topic)]]

### 1. Definition
> **Transmission Control Protocol (TCP) is a connection-oriented, reliable protocol.**

- **Connection-oriented** — TCP creates a **virtual connection** between two TCPs to send data, and explicitly defines **connection establishment, data transfer and connection teardown** phases.
- **Reliable** — TCP uses **checksum** (error detection), **retransmission** of lost or corrupted packets, **cumulative and selective acknowledgments**, and **timers**. It also uses **flow and error control** at the transport level.

### 2. TCP services
| Service | Explanation |
|---|---|
| **Process-to-process communication** | Using **port numbers** |
| **Stream delivery service** | The sending process delivers data as a **stream of bytes**; the receiving process obtains a **stream of bytes** |
| **Full-duplex communication** | Data can flow in **both directions at the same time**; each endpoint has its own sending and receiving buffer |
| **Multiplexing / demultiplexing** | Performed at sender and receiver respectively — but a **connection must be established for each pair of processes** |
| **Connection-oriented service** | establish → exchange → terminate |
| **Reliable service** | Uses an **acknowledgment mechanism** to check safe and sound arrival |
| **Encapsulation** | Segment → IP datagram → **frame** at the data link layer |

### 3. Stream delivery and buffers
- TCP is **stream-oriented**: there are **no message boundaries**. It creates an environment in which the two processes seem connected by an **imaginary "tube"** that carries their bytes across the Internet. The sender **writes to** the stream; the receiver **reads from** it.
- Because the two processes need not read and write at the same rate, TCP keeps **two buffers** — a **sending buffer** and a **receiving buffer**, **one for each direction** — often implemented as a **circular array of 1-byte locations**.

**Sending buffer** — three chambers: **empty** (filled by the process), **bytes to be sent** (shaded), and **bytes sent but not yet acknowledged** (kept until the ACK arrives).
**Receiving buffer** — two areas: **empty** (filled from the network) and **received bytes** (readable by the process).

```mermaid
flowchart LR
    A["Sending process<br/>writes bytes"] --> SB["<b>Send buffer</b><br/>empty  /  to be sent  /  sent-not-ACKed"]
    SB --> SEG["<b>Segments</b> created from the buffer bytes"]
    SEG --> IPD["<b>IP datagram</b>"]
    IPD --> FR["<b>Frame</b>"]
    FR --> RB["<b>Receive buffer</b><br/>empty  /  received bytes"]
    RB --> B["Receiving process<br/>reads bytes"]
```

### 4. Segments and segment format
- TCP groups a number of bytes into a packet called a **segment**, adds a **header** for control purposes, and hands it to the network layer.
- The segment consists of a **header of 20 to 60 bytes** followed by data from the application program — **20 bytes if there are no options**, **up to 60 bytes if it contains options**.

```mermaid
flowchart TB
    subgraph TCP["TCP segment - header 20 to 60 bytes + data"]
        R1["Source Port (16)  /  Destination Port (16)"]
        R2["Sequence Number (32)"]
        R3["Acknowledgment Number (32)"]
        R4["Header Length (4)  /  Reserved  /  Control flags (8)  /  Window Size (16)"]
        R5["Checksum (16)  /  Urgent Pointer (16)"]
        R6["Options (0 to 40 bytes) - optional"]
        R7["<b>Data from the application program</b>"]
    end
    R1 --- R2 --- R3 --- R4 --- R5 --- R6 --- R7
```

| Field | Size | Purpose |
|---|---|---|
| **Source port address** | 16 bits | Port of the sending program |
| **Destination port address** | 16 bits | Port of the receiving program |
| **Sequence number** | 32 bits | Number assigned to the **first byte of data** in this segment; numbering starts with a **randomly generated number** |
| **Acknowledgment number** | 32 bits | The **next byte** a party **expects to receive**; **cumulative** |
| **Header length** | 4 bits | Number of **4-byte words** in the header; **20–60 bytes** |
| **Control (flags)** | 8 bits | **Six control bits**; enable flow control, connection establishment and termination, connection abortion, and the mode of data transfer |
| **Window size (rwnd)** | 16 bits | Window size of the sending TCP **in bytes** |
| **Checksum** | 16 bits | Error detection; **mandatory** in TCP. Same pseudoheader is added, with the **protocol field = 6** |
| **Urgent pointer** | 16 bits | Valid **only if the urgent flag is set** |
| **Options** | 0–40 bytes | Up to 40 bytes of optional information |
| **Data** | variable | Application data |

### 5. Sequence and acknowledgment numbers
- **Sequence number** — the number assigned to the **first data byte** contained in the segment.
- **Acknowledgment number** — the number of the **next byte expected**; **cumulative**.
- Control-segment accounting: **SYN consumes 1**, **SYN+ACK consumes 1**, an **ACK with no data consumes 0**, a **FIN with no data consumes 1**, and a **FIN+ACK with no data consumes 1**.

### 6. Connection management (summary)
- **Three-way handshake** to establish: **SYN → SYN+ACK → ACK**; states **CLOSED → LISTEN / SYN-SENT → SYN-RCVD → ESTABLISHED**.
- **Three-way handshaking** to terminate: **FIN → ACK → FIN+ACK → ACK**; either party may initiate, usually the client.
- **Half-close** — one end stops sending while still receiving (e.g. a client sending data to be sorted).

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN  seq = x
    S->>C: SYN+ACK  seq = y, ack = x+1
    C->>S: ACK  ack = y+1
    Note over C,S: ESTABLISHED - full-duplex data transfer
    C->>S: FIN
    S-->>C: ACK
    S->>C: FIN+ACK
    C->>S: ACK
    Note over C,S: CLOSED
```

### 7. Flow and error control
- **Flow control** — the receiver advertises **rwnd**; the sender may not exceed $\min(\text{rwnd},\ \text{cwnd})$. See [[#7. Explain TCP flow control using the sliding-window mechanism]].
- **Error control** — **checksum, sequence number, cumulative acknowledgment, timer and retransmission**; duplicates are discarded and out-of-order segments buffered. See [[#8. Explain transport-layer error control]].
- **Congestion control** — **cwnd**, slow start, congestion avoidance, fast recovery. See [[#2. Explain TCP congestion control (congestion window, slow start, congestion avoidance)]].

### 8. Advantages
Reliable, ordered, exactly-once delivery · full duplex · connection-oriented so both ends agree before data moves · flow control protects the receiver and congestion control protects the network · works for any application needing reliability.

### 9. Limitations
**Byte-stream oriented**, so the application must do its own message framing · header of **20–60 bytes** plus three-way-handshake overhead · **head-of-line blocking** — a lost segment holds up everything behind it · connection state consumes memory on both ends · all data shares a single stream (SCTP fixes this with multistreaming).

### 10. Applications
**HTTP, FTP, SMTP (e-mail), Telnet, SSH** and any application where reliability is important.

### 11. Comparison with UDP
| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | **Reliable** | Unreliable |
| Delivery | Byte **stream** | **Message** (datagram) boundaries preserved |
| Header | **20–60 bytes** | **8 bytes** |
| Ordering | In order guaranteed | Not guaranteed |
| Acknowledgment | Cumulative + selective | None (checksum only) |
| Flow control | Yes (rwnd) | No |
| Congestion control | Yes (cwnd) | No |
| Multicast | No | **Yes** |
| Applications | HTTP, FTP, e-mail | DNS, SNMP, RIP, TFTP, real-time media |

### 12. Conclusion
TCP is the **reliable, connection-oriented, byte-stream** member of the transport-layer trio. Its identity is carried by four things: the **20–60-byte segment header**, the **send/receive buffers**, the **three-way handshake**, and the **$\min(\text{rwnd},\text{cwnd})$ window** that makes both flow and congestion control possible.

---

## 4. Explain UDP in detail

**Full notes:** [[#7. UDP (15-mark topic)]]

### 1. Definition
> The **User Datagram Protocol (UDP)** is a **connectionless, unreliable** transport protocol.

- It **does not add anything to the services of IP** except to provide **process-to-process communication instead of host-to-host communication**.
- It requires **little overhead** and offers **fast delivery**.
- The UDP packet is called a **user datagram**; it is **encapsulated in the data field of an IP datagram**.
- UDP uses **multiplexing and demultiplexing** to handle outgoing and incoming user datagrams.
- UDP has **no flow- or error-control mechanism**; its only attempt at error control is the **checksum**.

### 2. Characteristics
**Connectionless** — each user datagram is **independent**; there is **no relationship** between different datagrams, and they are **not numbered**. **Unreliable** — no acknowledgment, no retransmission, no ordering. **Message-oriented** — message boundaries are preserved. **Low overhead** — 8-byte header. **Multicast-capable** — multicasting is embedded in the UDP software but not in the TCP software.

### 3. Datagram format
UDP packets have a **fixed-size header of 8 bytes made of four fields, each of 2 bytes**.

```mermaid
flowchart TB
    subgraph UDP["UDP datagram - 8-byte header (4 x 16 bits) + data"]
        direction LR
        F1["<b>Source Port</b><br/>16 bits"]
        F2["<b>Destination Port</b><br/>16 bits"]
        F3["<b>Length</b><br/>16 bits"]
        F4["<b>Checksum</b><br/>16 bits (optional)"]
        DATA["<b>Data</b>"]
    end
    F1 --- F2 --- F3 --- F4
    F4 --- DATA
    UDP --> IP["Encapsulated in the DATA field of an <b>IP datagram</b>"]
```

| Field | Bytes | Bits | Purpose |
|---|---|---|---|
| **Source port number** | 2 | 16 | Port of the sending process |
| **Destination port number** | 2 | 16 | Port of the receiving process |
| **Length** | 2 | 16 | **Total length = header + data**; the 16 bits can express **0 to 65,535 bytes**, but must be less because the datagram is stored in an IP datagram of total length 65,535 bytes |
| **Checksum** | 2 | 16 | Optional error-detection field |

### 4. Checksum calculation
Three sections are summed: the **pseudoheader**, the **UDP header**, and the **data coming from the application layer**. The **pseudoheader** is the relevant part of the header of the **IP packet** in which the user datagram is to be encapsulated, **with some fields filled with 0s**.

```mermaid
flowchart LR
    A["<b>1. Pseudoheader</b> (IP header fields, some filled with 0s)"] --- B["<b>2. UDP header</b> (8 bytes)"] --- C["<b>3. Application data</b>"] --> S["Sum the words and take the one's complement"]
```

### 5. UDP services
- **Process-to-process communication** using **socket addresses** (IP address + port number).
- **Connectionless service** — every datagram is independent.
- **Flow control** — **none**, and hence **no window mechanism**; the **receiver may overflow**.
- **Error control** — **none except the checksum**; the **sender does not know if a message has been lost or duplicated**, and a datagram that fails the checksum is **silently discarded**.
- **Congestion control** — **none**, because UDP is connectionless.
- **Encapsulation and decapsulation** — performed to send a message from one process to another.

### 6. Applications
| Application | Why it suits UDP |
|---|---|
| **Simple request–response** processes | Little concern for flow and error control. *Not* used for bulk data such as **FTP** |
| **Processes with internal flow and error control** | e.g. **TFTP** includes flow and error control, so it can easily use UDP |
| **Multicasting** | Capability embedded in the **UDP** software, **not** in the TCP software |
| **Management processes** | e.g. **SNMP** |
| **Route updating protocols** | e.g. **RIP** |
| **Interactive real-time applications** | Applications that **cannot tolerate uneven delay** between sections of a received message |

### 7. Advantages
**8-byte header** → minimal overhead · **no connection setup** → no setup delay · **fast delivery**, and a lost datagram does not block later ones · supports **broadcast and multicast** · natural for **short request–response** and **real-time** traffic.

### 8. Limitations
**Unreliable** — no acknowledgment, retransmission or ordering · **no flow control**, so the receiver can overflow · **no congestion control**, so a UDP source can flood the network · messages must be **shorter than 65,507 bytes** ($65{,}535 - 8 - 20$) · no connection state, so there is no built-in resumption or identity.

### 9. Example
A **DNS query** for `afilesource.com` is a single UDP datagram sent to **port 53**; the response comes back in one datagram. If it were lost, the client would simply re-query — exactly the behaviour DNS wants.

### 10. Comparison with TCP and SCTP
| Feature | UDP | TCP | SCTP |
|---|---|---|---|
| Connection | **None** | Connection-oriented | Connection-oriented (**association**) |
| Reliability | **None** | **Reliable** | **Reliable** |
| Service style | **Message** | **Byte stream** | **Message** |
| Header | **8 bytes** | 20–60 bytes | 12-byte header + chunks |
| Numbering | **None** | Sequence + cumulative ACK | **TSN, SI, SSN** |
| Flow / congestion control | **None / None** | **Yes / Yes** | Yes / Yes |
| Checksum | 16 bits, optional | 16 bits, mandatory | **32 bits (CRC-32)** |
| Multistreaming / multihoming | No / No | No / No | **Yes / Yes** |
| Multicast | **Yes** | No | — |
| Use | DNS, SNMP, RIP, TFTP, real-time | HTTP, FTP, e-mail | Multimedia, Internet telephony |

### 11. Conclusion
UDP trades every reliability guarantee for **speed and simplicity**. Its whole design is four 16-bit fields: **source port, destination port, length and checksum**. Whenever a question asks "why would an application choose UDP?", the answer is almost always one of **short messages, real-time tolerance of jitter, multicast, or reliability already provided by the application**.

---

## 5. Compare TCP and UDP

**Full notes:** [[#17. Unit II Summary — TCP vs UDP vs SCTP]]

### 1. Introduction
Both are transport-layer protocols in the TCP/IP suite, sitting between the application and network layers. The difference between them is a single design decision: **does the transport layer itself guarantee delivery, or is that left to the application?**

### 2. Definitions
- **UDP** — a **connectionless, unreliable** transport protocol; adds only **process-to-process communication** to IP.
- **TCP** — a **connection-oriented, reliable** protocol; a **byte-stream** service with flow control, error control and congestion control.

### 3. Architecture comparison

```mermaid
flowchart TB
    subgraph A["Application layer"]
        X1["HTTP / FTP / SMTP<br/>(need reliability)"]
        X2["DNS / SNMP / RIP / TFTP<br/>(need speed)"]
    end
    X1 --> T["<b>TCP</b><br/>connection-oriented, reliable, byte stream,<br/>8 KB+ headers, handshakes, windows"]
    X2 --> U["<b>UDP</b><br/>connectionless, unreliable, message-oriented,<br/>8-byte header, no handshakes"]
    T --> N["Network layer (IP)"]
    U --> N
```

### 4. Master comparison table

| Feature | TCP | UDP |
|---|---|---|
| **Connection** | **Connection-oriented** — connection established by a 3-way handshake before data, and terminated at the end | **Connectionless** — each datagram is independent; **no** connection setup |
| **Reliability** | **Reliable** — checksum (mandatory), retransmission, cumulative and selective ACKs, timers | **Unreliable** — **checksum only** (and it is optional); corrupted datagrams are silently discarded |
| **Ordering** | **In-order delivery guaranteed** via sequence numbers; out-of-order segments are buffered | **No ordering guarantee**; a datagram may arrive after a later one |
| **Acknowledgment** | **Cumulative and selective ACKs**; ACK field in every segment | **None** — the sender is not told whether a datagram arrived |
| **Flow control** | **Yes** — receiver advertises **rwnd**; sender limited to $\min(\text{rwnd},\text{cwnd})$ | **No** — no window mechanism; the **receiver may overflow** |
| **Error control** | **Yes** — detects corruption, loss, duplication and out-of-order; retransmits | **Checksum only**; the sender does not know about loss or duplication |
| **Congestion control** | **Yes** — **cwnd**, slow start, congestion avoidance, fast recovery | **No** — because it is connectionless |
| **Header size** | **20 to 60 bytes** (20 with no options, up to 60 with options) | **8 bytes** — four 16-bit fields |
| **Overhead** | **High** — handshakes, per-segment header, ACKs, retransmissions | **Very low** — one small header per datagram |
| **Communication** | **Full-duplex**, connection-oriented, byte-stream oriented, reliable | **Connectionless**, message-oriented, one-way datagrams |
| **Unit** | **Segment** | **User datagram** |
| **Multicast / broadcast** | **Not supported** | **Supported** (multicast capability embedded in UDP software) |
| **Message boundaries** | **None** — the receiver sees a byte stream | **Preserved** — each datagram is a discrete message |
| **Applications** | **HTTP, FTP, e-mail (SMTP), Telnet, SSH** — anywhere reliability is important | **DNS, SNMP, RIP, TFTP, DHCP, real-time audio/video (voice, VoIP)** |

### 5. Worked example of the difference
- **Using TCP (HTTP):** the client sends a request; the server's ACK confirms arrival. If the ACK is lost, the sender's timer expires and the segment is **retransmitted**. The data always arrives, in order.
- **Using UDP (a real-time voice call):** a voice packet that is late is **useless** — retransmitting it would arrive after the moment has passed. The application therefore prefers to **drop** it and move on. This is exactly the PDF's statement that UDP suits *"interactive real-time applications that cannot tolerate uneven delay between sections of a received message."*

### 6. Advantages of TCP
Guaranteed, ordered, exactly-once delivery · full duplex · protects both the **receiver** (flow control) and the **network** (congestion control) · suitable for large transfers.

### 7. Advantages of UDP
Minimal overhead and header · no setup delay · fast delivery with no head-of-line blocking · supports **multicast** · natural for short request–response and for applications that already provide their own reliability (e.g. **TFTP**).

### 8. Limitations of each
- **TCP** — byte-stream (no message boundaries), larger header, handshake cost, head-of-line blocking, per-connection state.
- **UDP** — unreliable, no flow control, no congestion control, message-size limit of 65,507 bytes, no security or authentication.

### 9. When to choose which — decision list
| Requirement | Choose |
|---|---|
| All data must arrive intact and in order (web, file transfer, e-mail) | **TCP** |
| Small request–response lookups (DNS) | **UDP** |
| Real-time voice or video where late data is useless | **UDP** |
| One-to-many delivery to many receivers | **UDP** (multicast) |
| The application already does its own error control (TFTP) | **UDP** |
| Protect a slow receiver | **TCP** |
| Protect the network from a flooding source | **TCP** |

### 10. SCTP, for completeness
**SCTP** combines the two: it is **connection-oriented and reliable** like TCP, but **message-oriented** like UDP, and it adds **multistreaming** and **multihoming**, which neither TCP nor UDP has. Its checksum is **32 bits (CRC-32)** rather than 16.

### 11. Conclusion
TCP and UDP are not competing technologies; they are **two answers to one question**. If the answer must be "deliver every byte, in order, and protect everyone along the way", use **TCP**. If the answer is "deliver now, cheaply, and let the application decide what to do about loss", use **UDP**. Learn the comparison table above by heart — it is one of the highest-value tables in the whole syllabus.


---

## 6. Explain SCTP in detail

**Full notes:** [[#15. SCTP]]

### 1. Definition
> **SCTP is a message-oriented, reliable protocol that combines the good features of UDP and TCP to create a better protocol for multimedia communication.**

It provides additional services that UDP and TCP do not: **multiple-stream** and **multihoming** services. It is **connection-oriented**, in which a connection is called an **association**, and it provides **flow control, error control and congestion control**. It suits any application that needs reliability and at the same time must **remain connected even if a failure occurs in one network-layer connection**.

### 2. Characteristics
| Characteristic | SCTP |
|---|---|
| Connection model | Connection-oriented — the connection is called an **association** |
| Service style | **Message-oriented** (like UDP), **not** byte-stream oriented |
| Reliability | **Reliable** — uses an acknowledgment mechanism |
| Unit | TCP has **segments**; SCTP has **packets** |
| Communication | **Full duplex** — each end has a sending and a receiving buffer |
| Checksum | **32-bit CRC-32**, larger than the 16-bit checksum of UDP, TCP and IP |
| Control vs data | Carried in **separate chunks**; control chunks come **before** data chunks |

### 3. The three identifiers — TSN, SI, SSN
| Identifier | Size | Purpose |
|---|---|---|
| **TSN** — Transmission Sequence Number | 32 bits | Numbers the **data chunks**; plays a role **analogous to the TCP sequence number**; **cumulative**, identifying the association |
| **SI** — Stream Identifier | **16 bits, starting from 0** | **Defines the stream**; carried in the data chunk header so it can be placed in the right stream on arrival |
| **SSN** — Stream Sequence Number | 16 bits | **Defines the chunk within a stream**, so it is delivered in the proper order |

- Only **DATA chunks consume TSNs**; **DATA chunks are the only chunks that are acknowledged**. Control chunks are acknowledged by other control chunks if necessary.
- The **SACK** reports the **cumulative TSN**, the **TSN of the last data chunk received in order**, and **selective TSNs** received.

### 4. Multistreaming
SCTP allows a **multi-stream service in each connection (an association)**. **If one of the streams is blocked, the other streams can still deliver their data.**

```mermaid
flowchart TB
    A(("SCTP association")) --> S0["Stream 0 (SI = 0)"]
    A --> S1["Stream 1 (SI = 1)"]
    A --> S2["Stream 2 (SI = 2)"]
    S1 --> B1["BLOCKED - a chunk is missing"]
    S0 --> G0["Still delivering"]
    S2 --> G2["Still delivering"]
```

### 5. Multihoming
An SCTP association allows **multiple IP addresses for each end**. When **one path fails, another interface can be used for data delivery without interruption** — very helpful for real-time payloads such as **Internet telephony**.

```mermaid
flowchart TB
    subgraph C["Client - two IP addresses"]
        CI1["IP 1 (network A)"]
        CI2["IP 2 (network B)"]
    end
    subgraph S["Server - two IP addresses"]
        SI1["IP 1 (network X)"]
        SI2["IP 2 (network Y)"]
    end
    CI1 <-.->|"path 1"| SI1
    CI1 <-.->|"path 2"| SI2
    CI2 <-.->|"path 3"| SI2
    CI2 <-.->|"path 4"| SI1
```

> The client and the server can make an association using **four different pairs of IP addresses**. However, in current implementations **only one pair is chosen for normal communication**; the alternative is used **if the main choice fails**.

### 6. Packet format
An SCTP packet has a **mandatory general header** and a set of blocks called **chunks**: **control chunks** (control and maintain the association) and **data chunks** (carry user data).

| Field | Size | Purpose |
|---|---|---|
| Source port number | 16 bits | Same as UDP or TCP |
| Destination port number | 16 bits | Same as UDP or TCP |
| **Verification tag** | **32 bits** | **Matches a packet to an association**; prevents a packet from a **previous association** being mistaken as one in this association; repeated in **every packet** |
| **Checksum** | **32 bits** | Increased from **16 bits** (UDP, TCP, IP) to allow **CRC-32** |

- Chunks have a **common layout**: the **first three fields are common to all chunks** (type, flags, length) and the **information field** depends on the type.
- The **type field can define up to 256 types of chunks**; only a few are defined, the rest are **reserved for future use**.

```mermaid
flowchart TB
    H1["Source port number (16 bits)"]
    H2["Destination port number (16 bits)"]
    H3["Verification tag (32 bits)"]
    H4["Checksum (32 bits, CRC-32)"]
    K1["CONTROL chunks<br/>INIT - INIT ACK - COOKIE ECHO - COOKIE ACK - SACK"]
    K2["DATA chunks<br/>user data with TSN, SI and SSN"]
    H1 --- H2 --- H3 --- H4 --- K1 --- K2
```

### 7. Association establishment — the four-way handshake
**Initiated by the client (active open).**

**Step 1 — the client sends an INIT chunk.** The **verification tag is 0** because no tag has been defined for this direction yet. The INIT includes an **initiation tag** for the other direction, defines the **initial TSN**, and advertises **rwnd** (so the server knows the client's buffer size, because DATA may be carried in the third and fourth packets). **No other chunk may be sent with the first packet.**

**Step 2 — the server sends an INIT ACK chunk.** The **verification tag is the value of the initial tag field in the INIT**. It initiates the tag for the other direction, defines the **initial TSN** for server-to-client data, sets the **server's rwnd** so the client can send a DATA chunk in the third packet, and **sends a cookie** holding the server's state.

**Step 3 — the client sends a COOKIE ECHO chunk** — echoes the cookie **without change**; **DATA chunks may be included**.

**Step 4 — the server sends a COOKIE ACK chunk**; **DATA chunks may be included**.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: 1. INIT (VT = 0; initiation tag, initial TSN, rwnd)
    S->>C: 2. INIT ACK (VT = the tag from INIT;<br/>own tag, initial TSN, rwnd, plus a COOKIE)
    C->>S: 3. COOKIE ECHO (echoes the cookie; DATA allowed)
    S->>C: 4. COOKIE ACK (DATA allowed)
    Note over C,S: ASSOCIATION ESTABLISHED
```

**Rules:** no other chunk is allowed in a packet carrying **INIT** or **INIT ACK**; **COOKIE ECHO** and **COOKIE ACK** may carry data chunks; only **DATA** consumes TSNs and only **DATA** is acknowledged.

### 8. Advantages
Reliable **and** message-oriented (UDP's strength) · **multistreaming** removes TCP's cross-stream head-of-line blocking · **multihoming** survives a path failure — ideal for **Internet telephony** · **32-bit CRC-32** gives stronger error detection · the **cookie** allows a **stateless** server to complete the handshake.

### 9. Limitations
**Four** handshake messages instead of three · the **cookie** must be carried end to end and the server must reconstruct state from it · **only one IP pair is used normally**, so multihoming is a failover feature rather than load sharing · **message-oriented** means the application cannot get a byte stream without adding its own framing.

### 10. Applications
**Multimedia communication, Internet telephony, real-time payload delivery, and signalling gateways** that need reliability without a single point of failure.

### 11. Conclusion
SCTP is the answer to "why can't I get UDP's messages and TCP's reliability on one connection?" It adds exactly three things TCP lacks — **message orientation, multiple independent streams, and multiple paths** — and its **four-way handshake with a cookie** is what makes the last of those stateless.

---

## 7. Explain TCP flow control using the sliding-window mechanism

**Full notes:** [[#10. TCP Flow Control]]

### 1. Why flow control is needed
The **sending process may be much faster than the receiving process**. If the sender keeps transmitting at full speed, the receiver's **buffer will overflow** and data will be lost. Flow control matches the **rate of the sender** to the **rate of the receiver**. It is a **receiver-driven** mechanism, so a **slow receiver** cannot cause congestion for others — it only limits the sender.

### 2. The receiver buffer and rwnd
- The receiver has a **fixed-size receive buffer**; bytes arriving from the network fill it and the **receiving process reads them out at its own pace**.
- While sending ACKs, the receiver advertises the **number of free buffer locations** — the **receive window, rwnd**.
- The sender interprets it as: *"you may send me at most this many more bytes."*

| Concept | Meaning |
|---|---|
| **rwnd** | Free space in the receiver's buffer; protects the **receiver** |
| **cwnd** | Amount the sender may have in flight due to **network congestion**; protects the **network** |
| **Send window** | $\min(\text{rwnd},\ \text{cwnd})$ — stated directly in the notes |

### 3. The sliding window
- The sender maintains a **window of bytes it may send without waiting for individual ACKs**.
- The window **slides forward** as ACKs are received; acknowledged bytes leave and new bytes may take their place.
- With a **cumulative acknowledgment**, the ACK number is the **next byte expected**, so one ACK confirms many segments.

```mermaid
flowchart TB
    W["Sender's window"] --> SND["Sent, not yet ACKed<br/>1 2 3 4 5 6 7 8"]
    SND --> UNS["Can still be sent<br/>9 10 11 12 13"]
    UNS --> NOT["Cannot be sent yet<br/>14 15 16 17 18"]
    ACK["ACK 9 arrives (cumulative)"] --> SLIDE["Window slides forward:<br/>1-8 leave; 14-18 become sendable"]
```

### 4. Sender / receiver workflow

```mermaid
flowchart TD
    A["Sender has bytes to send"] --> B["Read the peer's rwnd from the last ACK"]
    B --> C["Read the peer's cwnd"]
    C --> D["Send window = min(rwnd, cwnd)"]
    D --> E{"Unacknowledged bytes < send window?"}
    E -->|"Yes"| F["Send the segment and start the timer"]
    E -->|"No"| G["Do NOT send - the receiver is the bottleneck"]
    G --> H["ACK arrives; the window slides forward"] --> B
    F --> H
```

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    R-->>S: ACK  ack = 1000, rwnd = 4
    S->>R: Segment seq 1000
    S->>R: Segment seq 2000
    S->>R: Segment seq 3000
    S->>R: Segment seq 4000
    Note over S: Window full - the sender must stop
    R-->>S: ACK ack = 5000, rwnd = 2
    S->>R: Segment seq 5000
    S->>R: Segment seq 6000
    R-->>S: ACK ack = 7000, rwnd = 4
    Note over S: Window slides forward
```

### 5. Advantages
Prevents **receiver buffer overflow** · improves **throughput** by allowing **pipelining** (many segments in flight) rather than stop-and-wait · self-adapting — the window shrinks and grows automatically with the receiver's buffer · complements congestion control, protecting the network as well.

### 6. Limitations
It only protects against a **slow receiver**, not a **congested network** — that is cwnd's job · the window is **byte-granular**, so the sender must buffer acknowledged data until the app reads it · a **zero window** (receiver buffer full) needs a **window probe** to avoid deadlock · the receiver must reserve buffer space for out-of-order segments.

### 7. Comparison with congestion control
| Aspect | Flow control | Congestion control |
|---|---|---|
| Protects | The **receiver** | The **network** |
| Variable | **rwnd** | **cwnd** |
| Advertised by | The **receiver** | The **sender itself** |
| Appears in | The **window size field** of each segment | The sender's **internal state** |
| Combined | $\min(\text{rwnd},\text{cwnd})$ | |

### 8. Applications
Every TCP transfer — HTTP, FTP, e-mail — whenever the receiver's speed differs from the sender's.

### 9. Conclusion
Flow control is one sentence and one formula: **the receiver advertises how much room it has, and the sender never exceeds the smaller of that room and its own congestion allowance.** Learn $\text{window}=\min(\text{rwnd},\text{cwnd})$ and the sliding-window picture and the topic is done.

---

## 8. Explain transport-layer error control

**Full notes:** [[#6. Error Control]] · [[#11. TCP Error Control]]

### 1. Why error control is needed
On the Internet the **network layer (IP) is unreliable**, so reliability must be added at the transport layer when the application requires it. TCP achieves this with **checksum**, **retransmission of lost or corrupted packets**, **cumulative and selective acknowledgments**, and **timers**.

### 2. The four responsibilities
1. **Detecting and discarding corrupted packets.**
2. **Keeping track of lost and discarded packets and resending them.**
3. **Recognising duplicate packets and discarding them.**
4. **Buffering out-of-order packets until the missing packets arrive.**

### 3. Mechanism 1 — sequence numbers
A **sequence number field** is added to the packet. Corrupted or lost packets can then be identified and resent; **duplicates are detected when two received packets have the same sequence number**; and **out-of-order packets are recognised by observing gaps**. Because the number must fit in the header, if the header allows $m$ bits the range is **0 to $2^m-1$**.

### 4. Mechanism 2 — acknowledgment and timer
- The receiver sends an **ACK** for a collection of packets that have **arrived safe and sound**, and **silently discards** corrupted packets.
- The sender **starts a timer** when it sends a packet. **If an ACK does not arrive before the timer expires, the sender resends the packet.**
- **Duplicates are silently discarded**; out-of-order packets are **discarded (treated as lost)** or **stored until the missing one arrives**.

### 5. Complete workflow

```mermaid
flowchart TD
    A["Number the data; add a sequence number to each packet"] --> B["Transmit the packet"]
    B --> C["START the timer"]
    C --> D{"Corrupted?"}
    D -->|"Yes"| E["Discard silently; no ACK"] --> F["Timer expires"] --> G["Resend"] --> D
    D -->|"No"| H{"Duplicate?"}
    H -->|"Yes"| I["Silently discard"] --> J["Timer may expire; resend; discarded again"] --> F
    H -->|"No"| K{"Gap in the sequence numbers?"}
    K -->|"Yes - out of order"| L["Buffer until the missing packet arrives"]
    K -->|"No - in order"| M["Send ACK"]
    L --> M
    M --> N["ACK arrives before the timer expires"] --> O["Stop the timer; purge the packet"]
```

### 6. Table of the four problems
| Problem | Detection | Action |
|---|---|---|
| **Corruption** | **Checksum** | Discard silently; the sender's timer causes retransmission |
| **Loss** | **Timer expiry** / sequence gap | **Retransmit** |
| **Duplication** | **Same sequence number** | **Silently discard** |
| **Out-of-order** | **Gap** in the sequence numbers | **Buffer** (or discard and treat as lost) |

### 7. TCP-specific notes
- The **checksum is mandatory** in TCP; the same pseudoheader is used, with the **protocol field = 6**.
- The acknowledgment number is **cumulative**; **SACK** additionally reports the specific blocks received, avoiding the retransmission of data already received.
- Because ACKs are cumulative, a lost segment causes **head-of-line blocking** until it is retransmitted.

### 8. Advantages
Turns the unreliable IP layer into a **reliable** service · detects **all four** of the classic transmission problems · **cumulative ACKs** make acknowledgments cheap (one ACK per window rather than per segment) · **timers** recover loss without any extra signalling from the receiver.

### 9. Limitations
Retransmission of a lost segment **delays everything behind it** (head-of-line blocking) · **duplicate ACKs** are indistinguishable from network reordering without extra mechanisms · the **timer value must be guessed**; too short causes spurious retransmissions, too long slows recovery · positive-only signals mean the receiver must **wait for a timer** when a segment is lost rather than sending a negative acknowledgment.

### 10. Applications
Any application requiring reliable delivery — **HTTP, FTP, SMTP, Telnet, SSH**. UDP deliberately omits all of this.

### 11. Conclusion
Error control = **numbering + acknowledging + timing**. Numbering lets both ends see loss, duplication and reordering; acknowledgment confirms safe arrival; the timer is what turns a missing acknowledgment into a retransmission. Memorise the four problems and their four mechanisms as a 2×2 table and this is a short answer.

---

## 9. Explain the congestion-avoidance mechanisms DECbit and RED

> [!WARNING] Not covered in the Unit 2 PDF
> DECbit and RED appear only in the Unit 2 introductory outline ("Congestion avoidance (DECbit, RED)"). The following is standard textbook content.

**Full notes:** [[#13. DECbit]] · [[#14. RED - Random Early Detection]]

### 1. Congestion and the need for avoidance
**Congestion occurs when the load on the network exceeds its capacity.** Congestion control keeps the load below capacity; **congestion avoidance** is the part that acts **before** the network is overloaded, using **feedback from the routers** rather than waiting for packet loss.

### 2. DECbit — purpose
DECbit was developed for the **Digital Equipment Corporation** network. Its purpose is to let **routers tell the source hosts that congestion exists** in the network, and to let the source hosts **reduce their sending rates**.

### 3. DECbit — working
1. A **router detects congestion** when its **output queue becomes full**.
2. It **sets a bit in the header** of every packet it forwards while congestion persists.
3. The **source host** inspects the bit in the packets it receives: **1 → decrease** the rate; **0 → increase** the rate.

```mermaid
flowchart LR
    H["Source host"] -->|"packets"| R1["Router: queue NOT full<br/>DECbit = 0"]
    R1 --> R2["Router: queue FULL<br/>DECbit = 1"]
    R2 --> H
    H --> D{"Inspect the DECbit"}
    D -->|"1 = congestion"| DEC["DECREASE the rate"]
    D -->|"0 = no congestion"| INC["INCREASE the rate"]
```

| DECbit | Meaning | Source action |
|---|---|---|
| **0** | No congestion | **Increase** the transmission rate |
| **1** | Congestion — queue full | **Decrease** the transmission rate |

### 4. RED — purpose
**Random Early Detection** (Floyd and Jacobson) is a **queue-management algorithm for routers**. It keeps the **average queue size low** so that queues do not fill and cause long delay or packet loss, and it does so by **dropping or marking a few packets probabilistically** rather than throwing away a whole connection's worth of traffic.

### 5. RED — working
The router computes the **average queue size** with a **low-pass filter** plus the **count of idle packets**, and compares it with three thresholds.

```mermaid
flowchart TD
    A["Packet arrives"] --> B["Update the average queue size<br/>(low-pass filter + idle count)"]
    B --> C{"Compare with min_th"}
    C -->|"avg < min_th"| D["Admit the packet - p = 0"]
    C -->|"avg > max_th"| E["DROP or MARK every packet - p = 1"]
    C -->|"between the thresholds"| F["Randomly drop or mark with probability p"]
    F --> G["p rises linearly from 0 at min_th to 1 at max_th"]
    E -.->|"the source loses a packet or sees an ECN mark<br/>and reduces cwnd"| S["Congestion is controlled before the queue overflows"]
    F -.-> S
```

| Threshold / value | Meaning |
|---|---|
| **min_th** | Below this average, **no packet is dropped or marked** |
| **max_th** | Above this average, **all packets are dropped or marked** |
| **p** | Probability of dropping/marking, rising **linearly from 0 at min_th to 1 at max_th** |

**Drop versus mark:** dropping discards the packet so TCP detects the loss; **marking** sets a bit (**ECN**) and forwards the packet, telling the source **immediately**.

### 6. Comparison
| Aspect | DECbit | RED |
|---|---|---|
| Kind | A **feedback bit** in packets | A **queue-management algorithm** in the router |
| Trigger | The queue **is full** | The **average queue** is growing |
| Action | Set a **bit** in the header | **Drop or mark** packets with probability p |
| Source response | Reads the bit → **increase/decrease rate** | Sees **loss** (or ECN mark) → **reduces cwnd** |
| Parameters | None | **min_th, max_th, p** |
| Feedback delay | **High** — one round trip | **Low** — loss is immediate |
| Fairness | Tells every source the same thing | **Fair** — random, proportional to traffic |
| Status | No standard field in the modern IP header | In wide use, with ECN as its modern successor |

### 7. Advantages of both
**DECbit** — extremely simple (one bit, no extra messages); the entity that experiences congestion reports it; the source slows down **before** packets are dropped.
**RED** — keeps the **average queue low**, so delay stays low while throughput stays high; **signals early**, before queues overflow and before massive loss; **fair**, because only some connections lose packets, so only those reduce their rate; works with **ECN** to give a positive signal instead of losing data.

### 8. Limitations
**DECbit** — signals congestion only after a queue has begun to fill; the bit **lags** by a round-trip time; the IP header has no standard DECbit field, so it is now mainly of historical interest.
**RED** — the three parameters **must be tuned** to the router's capacity (wrong values either drop prematurely or allow the queue to fill); the average is an **estimate** that reacts slowly when the number of active flows changes rapidly; a sudden large burst can still overflow the queue; it manages a **single bottleneck link** and does not locate the congested path.

### 9. Applications
Used in **routers at congestion points** in IP networks to protect the network before loss occurs; DECbit historically in DECnet; RED in routers and, via **ECN**, in today's Internet endpoints.

### 10. Conclusion
Both are **congestion-avoidance** techniques because they act on the **symptom (a filling queue) before it becomes loss**. DECbit solves it with **one bit of feedback**; RED solves it with **probabilistic early drop or mark based on the average queue size**. Between them they prefigure the whole modern idea — **let the routers tell the senders what is happening, and let the senders throttle themselves.**


---

# PART 4 · MASTER COMPUTER NETWORKS DIAGRAMS (53)

> [!TIP] How to use this file
> Every diagram is numbered so you can refer to it from an answer. Practise **redrawing** each one from memory on blank paper, then check it against the version here. All diagrams are **Mermaid**, so they render inside Obsidian, GitHub and VS Code.

**Full notes:** [[CS3591_Units_1_and_2_Study_Material]] · **Questions:** [[#PART 3 · RANKED POTENTIAL 15-MARK QUESTIONS AND 12 FULL EXAM ANSWERS]]

---

# UNIT I DIAGRAMS

## D1. Data communication model (5 components)

```mermaid
flowchart LR
    subgraph SRC["SENDER SIDE"]
        MSG["1. Message<br/>(data: text, image, audio, video)"]
        SND["2. Sender<br/>(transmitter)"]
        MSG --> SND
    end
    MED["3. Transmission Medium<br/>(twisted pair / coaxial / fibre / radio waves)"]
    subgraph DST["RECEIVER SIDE"]
        RCV["4. Receiver"]
        OUT["Message delivered to the user"]
        RCV --> OUT
    end
    SND --> MED
    MED --> RCV
    PRO["5. Protocol<br/>(rules agreed by sender and receiver)"]
    PRO -.->|"governs"| SND
    PRO -.->|"governs"| RCV
```

**Labels to write:** message, sender, receiver, transmission medium, protocol.

## D2. Simplex

```mermaid
flowchart LR
    A["Keyboard<br/>(sender only)"] -->|"One-way signal<br/>whole channel used"| B["Monitor<br/>(receiver only)"]
```

## D3. Half-duplex

```mermaid
flowchart LR
    A["Station A<br/>(Tx + Rx)"] <-->|"Only one direction at a time"| B["Station B<br/>(Tx + Rx)"]
```

## D4. Full-duplex

```mermaid
flowchart LR
    A["Station A"] -->|"Path 1: A to B"| B["Station B"]
    A -->|"Path 2: B to A (simultaneous)"| B
```

## D5. Point-to-point connection

```mermaid
flowchart LR
    A["Device A<br/>(transmitter)"] ==>|"Dedicated link<br/>entire capacity reserved"| B["Device B<br/>(receiver)"]
```

## D6. Multipoint connection

```mermaid
flowchart TB
    A["Source device"] -->|"Single link (shared capacity)"| L1["Main cable / link"]
    L1 --> D1["Device 1"]
    L1 --> D2["Device 2"]
    L1 --> D3["Device 3"]
    L1 --> D4["Device n"]
```

## D7. Mesh topology

```mermaid
graph TD
    A(("A<br/>4 I/O ports")) --- B(("B"))
    A --- C(("C"))
    A --- D(("D"))
    A --- E(("E"))
    B --- C
    B --- D
    B --- E
    C --- D
    C --- E
    D --- E
```

**Formula:** links $= \tfrac{n(n-1)}{2}$, I/O ports per device $= n-1$. For $n=5$: **10 links**, **4 ports**.

## D8. Star topology

```mermaid
flowchart TB
    H(("Central Hub / Switch"))
    H --- N1["Node 1"]
    H --- N2["Node 2"]
    H --- N3["Node 3"]
    H --- N4["Node 4"]
    N5["Node 5"] --- H
    N1 -->|"data to hub"| H
    H -->|"relayed to Node 5"| N5
```

**Formula:** links $= n$, I/O ports per device $= 1$.

## D9. Bus topology

```mermaid
flowchart TB
    BB(("Backbone cable"))
    BB --- T1["Tap"] --- D1["Drop line"] --- N1["Node 1"]
    BB --- T2["Tap"] --- D2["Drop line"] --- N2["Node 2"]
    BB --- T3["Tap"] --- D3["Drop line"] --- N3["Node 3"]
    BB --- T4["Tap"] --- N4["Node n"]
    S["Signal source"] --> BB
    BB --> R["Signal travels along the backbone;<br/>a tap splices or punctures the sheathing<br/>to reach the metallic core"]
```

**Terms to label:** backbone, drop line, tap.

## D10. Ring topology

```mermaid
flowchart LR
    N1(("Node 1<br/>repeater")) -->|"one direction"| N2(("Node 2<br/>repeater"))
    N2 --> N3(("Node 3<br/>repeater"))
    N3 --> N4(("Node 4<br/>repeater"))
    N4 -->|"signal returns to start"| N1
```

## D11. Tree topology

```mermaid
flowchart TB
    P(("Primary Hub<br/>ACTIVE - repeater,<br/>regenerates signal,<br/>long distances"))
    S1(("Secondary Hub<br/>ACTIVE"))
    S2(("Secondary Hub<br/>PASSIVE - physical connection only"))
    P --- S1
    P --- S2
    S1 --- A1["Node A"]
    S1 --- A2["Node B"]
    S2 --- B1["Node C"]
    S2 --- B2["Node D"]
```

## D12. Hybrid topology (star backbone with three bus networks)

```mermaid
flowchart TB
    H(("Star backbone"))
    H --- B1(("Bus network 1"))
    H --- B2(("Bus network 2"))
    H --- B3(("Bus network 3"))
    B1 --- N1["Nodes"]
    B2 --- N2["Nodes"]
    B3 --- N3["Nodes"]
```

## D13. LAN, MAN and WAN

```mermaid
flowchart TB
    subgraph LANZ["LAN - single building / office / campus"]
        L1["Hosts interconnected<br/>privately owned"]
    end
    subgraph MANZ["MAN - a city or a large campus"]
        M1["Connectivity across a metropolitan area"]
    end
    subgraph WANZ["WAN - town, state, country or the world"]
        W1["Interconnects connecting devices:<br/>routers, switches, modems<br/>leased from communication companies"]
    end
    LANZ -->|"geographic span increases"| MANZ
    MANZ --> WANZ
    W1 --- W2["Point-to-point WAN: two ends<br/>Switched WAN: more than two ends,<br/>used in the backbone of global communication"]
```

## D14. OSI model — the seven layers

```mermaid
flowchart TB
    subgraph U["USER SUPPORT LAYERS (mostly software)"]
        L7["<b>7 Application</b><br/>HTTP, FTP, SMTP, DNS, SNMP"]
        L6["<b>6 Presentation</b><br/>Translation, encryption, compression"]
        L5["<b>5 Session</b><br/>Dialog control, synchronisation"]
    end
    L4["<b>4 Transport</b> - links the two subgroups<br/>Process-to-process delivery, segmentation,<br/>connection / flow / error control (TCP, UDP, SCTP)"]
    subgraph N["NETWORK SUPPORT LAYERS (hardware + software)"]
        L3["<b>3 Network</b><br/>Logical addressing, routing (IP)"]
        L2["<b>2 Data Link</b><br/>Framing, physical addressing, access control"]
        L1["<b>1 Physical</b> - mostly hardware<br/>Bits, signals, data rate, media,<br/>topology, transmission mode"]
    end
    L7 <--> L6
    L6 <--> L5
    L5 <--> L4
    L4 <--> L3
    L3 <--> L2
    L2 <--> L1
```

## D15. TCP/IP model

```mermaid
flowchart TB
    A["<b>Application layer</b><br/>Performs the duties of OSI layers 7, 6, 5<br/>(and part of layer 4)<br/>HTTP, FTP, SMTP, DNS, SNMP"]
    T["<b>Transport layer</b><br/>TCP - UDP - SCTP"]
    N["<b>Network / Internet layer</b><br/>IP, supported by ARP, RARP, ICMP, IGMP"]
    D["<b>Data link layer</b><br/>TCP/IP defines no specific protocol"]
    P["<b>Physical layer</b><br/>TCP/IP defines no specific protocol"]
    A --> T --> N --> D --> P
```

## D16. OSI vs TCP/IP mapping

```mermaid
flowchart TB
    OSI7["OSI 7 Application"] --> M1["<b>TCP/IP Application</b>"]
    OSI6["OSI 6 Presentation"] --> M1
    OSI5["OSI 5 Session"] --> M1
    OSI4["OSI 4 Transport"] --> M2["<b>TCP/IP Transport</b>"]
    OSI3["OSI 3 Network"] --> M3["<b>TCP/IP Internet</b>"]
    OSI2["OSI 2 Data Link"] --> M4["<b>TCP/IP Host-to-network</b><br/>(or physical + data link)"]
    OSI1["OSI 1 Physical"] --> M4
```

## D17. Socket communication

```mermaid
sequenceDiagram
    participant A as Client process
    participant CS as Client socket<br/>(IP + ephemeral port)
    participant SS as Server socket<br/>(IP + well-known port)
    participant B as Server process
    A->>CS: request service
    CS->>SS: TCP connection to the server socket address
    SS->>B: accept and deliver
    B-->>SS: reply
    SS-->>CS: data + sender socket address
    CS-->>A: deliver to the client process
```

## D18. HTTP request / response

```mermaid
flowchart TB
    subgraph REQ["REQUEST MESSAGE - four sections"]
        R1["<b>Request line</b><br/>method  URL  version"] --- R2["Header lines<br/>(General / Request / Entity)"] --- R3["Blank line"] --- R4["Body (sometimes)"]
    end
    subgraph RSP["RESPONSE MESSAGE - four sections"]
        S1["<b>Status line</b><br/>version  status-code  status-phrase"] --- S2["Header lines<br/>(General / Response / Entity)"] --- S3["Blank line"] --- S4["Body (sometimes)"]
    end
```

```mermaid
sequenceDiagram
    participant C as Client
    participant S as HTTP server (port 80)
    C->>S: GET /usr/bin/image1 HTTP/1.1<br/>Header: accepts GIF or JPEG
    S-->>C: HTTP/1.1 200 OK<br/>date, server, MIME version, length
    S-->>C: Body = the image document
```

## D19. FTP architecture

```mermaid
flowchart TB
    subgraph C["FTP CLIENT"]
        CU["User interface"] --> CC["Client control process"]
        CD["Client data transfer process"]
    end
    subgraph S["FTP SERVER"]
        SC["Server control process"]
        SD["Server data transfer process"]
    end
    CC <==>|"CONTROL CONNECTION<br/>well-known port 21<br/>passive open by the server,<br/>active open by the client<br/>remains open for the whole session"| SC
    CD <==>|"DATA CONNECTION<br/>well-known port 20<br/>opened and closed for each file"| SD
```

## D20. E-mail architecture

```mermaid
flowchart TB
    subgraph S["SENDER SIDE"]
        UA1["Sender MUA<br/>User Agent"] -->|"SMTP submit"| MTA1["Sender mail server<br/>(Message Transfer Agent)"]
    end
    MTA1 ==>|"SMTP across the Internet"| MTA2["Receiver mail server<br/>(MTA)"]
    subgraph R["RECEIVER SIDE"]
        MAA["Message Access Agent<br/>POP3 or IMAP4"] --> UA2["Receiver MUA<br/>User Agent"]
    end
    MTA2 -->|"pull"| MAA
    MIME["<b>MIME</b><br/>extends the message format so that<br/>non-text content (image, audio, video) can be carried"]
    MIME -.-> UA1
    MIME -.-> UA2
```

## D21. DNS hierarchy

```mermaid
flowchart TB
    ROOT["<b>Root</b> (level 0, null label)<br/>root server contains the whole tree"]
    ROOT --> GEN["<b>Generic domains</b><br/>registered hosts by generic behaviour<br/>14 possible labels at the first level"]
    ROOT --> CTRY["<b>Country domains</b><br/>two-character abbreviations, e.g. us"]
    CTRY --> C2["National designation<br/>e.g. ca.us"]
    GEN --> S["Second-level domain<br/>(organisation)"]
    S --> SUB["Subdomain<br/>(department)"]
    SUB --> H["Host name<br/>afilesource.com"]
    INV["<b>Inverse domain</b><br/>address to name"] -.-> ROOT
```

```mermaid
flowchart TB
    R(("Root server")) --> A(("Primary server<br/>zone: example.com<br/>creates and updates the zone file"))
    A -.->|"zone transfer"| B(("Secondary server<br/>loads the file from the primary;<br/>does not create or update it"))
```

## D22. DNS resolution

```mermaid
sequenceDiagram
    participant H as Host (application)
    participant R as Resolver (DNS client)
    participant L as Local DNS server
    participant RO as Root DNS server
    participant T as TLD DNS server
    participant A as Authoritative DNS server
    H->>R: 1. Need the address of afilesource.com
    R->>L: 2. Query
    L->>RO: 3. Query
    RO-->>L: 4. Referral - ask the .com TLD server
    L->>T: 5. Query
    T-->>L: 6. Referral - ask the authoritative server
    L->>A: 7. Query
    A-->>L: 8. Answer - the IP address
    L-->>R: 9. Response
    R-->>H: 10. Deliver the IP address
```

## D23. SNMP architecture

```mermaid
flowchart TB
    M(("<b>MANAGER</b><br/>a host running the SNMP client program"))
    subgraph AG["AGENTS (managed stations)"]
        A1(("Agent<br/>router or host running the SNMP server program"))
        A2(("Agent<br/>router or host"))
    end
    M -->|"1. read request for object values"| A1
    M -->|"2. write request - set / reset values"| A1
    A1 -->|"values, and traps / warnings"| M
    DB[("Agent database of<br/>performance information")] --- A1
    SMI["<b>SMI</b><br/>rules for naming objects,<br/>defining types, encoding"] -.-> MIB["<b>MIB</b><br/>names objects, defines their types<br/>(metadata only)"]
    SNMPP["<b>SNMP</b><br/>defines the packet format;<br/>reads and changes object values"] -.-> M
```

---
---

# UNIT II DIAGRAMS

## D24. Transport layer — the logical connection

```mermaid
flowchart TB
    subgraph E1["End system 1 - Alice's host"]
        A1["Application"] --> A2["<b>Transport layer</b>"] --> A3["Network"] --> A4["Data link"] --> A5["Physical"]
    end
    subgraph R1["Intermediate router - first three layers only"]
        B1["Network"] --> B2["Data link"] --> B3["Physical"]
    end
    subgraph E2["End system 2 - Bob's host"]
        C1["Physical"] --> C2["Data link"] --> C3["Network"] --> C4["<b>Transport layer</b>"] --> C5["Application"]
    end
    A5 ==>|"The logical connection exists only between the two end systems"| C1
```

## D25. Port numbering

```mermaid
flowchart TB
    subgraph R1["0 - 1023  WELL-KNOWN PORTS<br/>Assigned and controlled by ICANN"]
        P1["HTTP 80<br/>FTP 21<br/>DNS 53<br/>Daytime server 13"]
    end
    subgraph R2["1024 - 49151  REGISTERED PORTS<br/>Not controlled by ICANN; registered to prevent duplication"]
        P2["Application-specific registrations"]
    end
    subgraph R3["49152 - 65535  DYNAMIC / PRIVATE PORTS<br/>Neither controlled nor registered"]
        P3["Ephemeral / temporary ports<br/>e.g. the daytime client uses 52000"]
    end
    R1 --> R2 --> R3
```

## D26. Socket address

```mermaid
flowchart LR
    subgraph CS["Client socket address"]
        C1["IP address<br/>finds the client host"] --- C2["Port number<br/>finds the client process"]
    end
    subgraph SS["Server socket address"]
        S1["IP address<br/>finds the server host"] --- S2["Port number<br/>finds the server process"]
    end
    CS -->|"A connection needs both ends"| SS
```

## D27. Encapsulation

```mermaid
flowchart TD
    A["<b>Application data</b>"] --> B["+ <b>Transport header</b> → <b>Segment</b> / user datagram"]
    B --> C["+ <b>Network header</b> → <b>Packet</b> / IP datagram"]
    C --> D["+ <b>Data-link header and trailer</b> → <b>Frame</b>"]
    D --> E["<b>Bits</b> on the transmission medium"]
```

## D28. Decapsulation

```mermaid
flowchart TD
    E2["<b>Bits</b> received"] --> D2["<b>Frame</b> — remove header and trailer"]
    D2 --> C2["<b>Packet</b> — remove the network header"]
    C2 --> B2["<b>Segment</b> — remove the transport header"]
    B2 --> A2["<b>Application data</b> delivered to the correct process"]
```

## D29. Multiplexing (many to one)

```mermaid
flowchart LR
    P1["Process 1"] --> S1["Sending transport layer<br/>adds its own header<br/>(MULTIPLEXING)"]
    P2["Process 2"] --> S1
    P3["Process 3"] --> S1
    S1 --> N["One network link"]
    N --> R1["Receiving transport layer"]
    R1 --> Q1["Process 1"]
    R1 --> Q2["Process 2"]
    R1 --> Q3["Process 3"]
```

## D30. Demultiplexing (one to many)

```mermaid
flowchart TB
    IN(["Incoming packets"]) --> T{"Destination port number<br/>in the header?"}
    T -->|"80"| W["Web server process"]
    T -->|"21"| F["FTP control process"]
    T -->|"53"| D["DNS server process"]
    T -->|"52000"| C["The client process owning that ephemeral port"]
```

## D31. Error control

```mermaid
flowchart TD
    A["Number the data; add a sequence number to each packet"] --> B["Transmit the packet"]
    B --> C["<b>START the timer</b>"]
    C --> D{"Corrupted?"}
    D -->|"Yes"| E["<b>Discard</b> silently"] --> F["Timer expires"] --> G["<b>Resend</b>"] --> D
    D -->|"No"| H{"Duplicate?"}
    H -->|"Yes"| I["<b>Silently discard</b>"] --> J["Timer may expire → resend → discarded again"] --> F
    H -->|"No"| K{"Gap in sequence numbers?"}
    K -->|"Yes - out of order"| L["<b>Buffer</b> until the missing packet arrives"]
    K -->|"No - in order"| M["<b>Send ACK</b>"]
    L --> M
    M --> N["ACK arrives before the timer expires"] --> O["<b>Stop the timer</b>; purge the packet"]
```

## D32. UDP datagram format

```mermaid
flowchart TB
    subgraph UDPH["UDP header - 8 bytes, four fields of 2 bytes each"]
        direction LR
        F1["<b>Source Port</b><br/>16 bits"]
        F2["<b>Destination Port</b><br/>16 bits"]
        F3["<b>Length</b><br/>16 bits"]
        F4["<b>Checksum</b><br/>16 bits (optional)"]
    end
    DATA["<b>Data</b> from the application"]
    F4 --- DATA
    DATA --> IP["Placed in the data field of an <b>IP datagram</b>"]
```

**Field table**

| Field | Bytes | Bits | Purpose |
|---|---|---|---|
| Source port number | 2 | 16 | Port of the sending process |
| Destination port number | 2 | 16 | Port of the receiving process |
| Length | 2 | 16 | **Header + data**; 0–65,535 bytes but less in practice |
| Checksum | 2 | 16 | Optional; covers pseudoheader + header + data |

## D33. TCP segment format

```mermaid
flowchart TB
    subgraph TCPH["TCP segment - header 20 to 60 bytes + data"]
        R1["<b>Row 1</b>  Source Port (16 bits)   /   Destination Port (16 bits)"]
        R2["<b>Row 2</b>  Sequence Number (32 bits)"]
        R3["<b>Row 3</b>  Acknowledgment Number (32 bits)"]
        R4["<b>Row 4</b>  Header Length (4)  /  Reserved (4)  /  Control flags (8)   /   Window Size (16 bits)"]
        R5["<b>Row 5</b>  Checksum (16 bits)   /   Urgent Pointer (16 bits)"]
        R6["<b>Row 6</b>  Options (0 to 40 bytes) - optional"]
        R7["<b>Data</b> from the application program"]
    end
    R1 --- R2 --- R3 --- R4 --- R5 --- R6 --- R7
```

**Field table**

| Field | Bits | Bytes | Purpose |
|---|---|---|---|
| Source port address | 16 | 2 | Port of the sending program |
| Destination port address | 16 | 2 | Port of the receiving program |
| Sequence number | 32 | 4 | Number of the **first data byte**; starts from a random number |
| Acknowledgment number | 32 | 4 | **Next byte expected**; cumulative |
| Header length | 4 | 0.5 | Number of 4-byte words; header 20–60 bytes |
| Reserved | 4 | 0.5 | — |
| Control flags | 8 | 1 | Six control bits (URG, ACK, PSH, RST, SYN, FIN) |
| Window size (rwnd) | 16 | 2 | Window size of the sending TCP in bytes |
| Checksum | 16 | 2 | Mandatory; pseudoheader with protocol field = 6 |
| Urgent pointer | 16 | 2 | Valid only if the urgent flag is set |
| Options | 0–320 | 0–40 | Optional information |

## D34. TCP three-way handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over S: passive open → LISTEN
    Note over C: active open → SYN-SENT
    C->>S: 1. SYN  seq = x (ISN)<br/>SYN flag only, no data, consumes 1 sequence number
    S->>C: 2. SYN + ACK  seq = y, ack = x + 1<br/>advertises rwnd, consumes 1 sequence number
    C->>S: 3. ACK  ack = y + 1<br/>no data, consumes no sequence number
    Note over C,S: CONNECTION ESTABLISHED (full duplex)
```

## D35. TCP data transfer

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Segment seq = 1000, rwnd advertised
    S-->>C: ACK ack = 2000 (cumulative)
    C->>S: Segment seq = 2000
    Note over S: Segment 2 lost - no ACK arrives
    Note over C: Timer expires → retransmit
    C->>S: Retransmitted segment seq = 2000
    S-->>C: ACK ack = 3000
```

## D36. TCP connection termination

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: 1. FIN  (may carry the last data chunk)<br/>control-only FIN consumes 1 sequence number
    S-->>C: 2. ACK  (ack = client FIN seq + 1)
    S-->>C: 3. FIN + ACK  (may carry the last data chunk)
    C->>S: 4. ACK  ack = server FIN seq + 1<br/>no data, consumes no sequence number
    Note over C,S: CONNECTION CLOSED
```

**Half-close variant**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: All data to be sorted
    C->>S: FIN (client half-closes)
    S-->>C: ACK (server accepts)
    S-->>C: Sorted data
    S->>C: FIN
    C-->>S: ACK
```

## D37. TCP flow control (sliding window)

```mermaid
flowchart TB
    W["Sender's window"] --> SND["<b>Sent, not yet ACKed</b><br/>1 2 3 4 5 6 7 8"]
    SND --> UNS["<b>Can still be sent</b><br/>9 10 11 12 13"]
    UNS --> NOT["<b>Cannot be sent yet</b><br/>14 15 16 17 18"]
    ACK["ACK 9 arrives (cumulative)"] --> SLIDE["<b>Window slides forward</b><br/>1-8 leave; 14-18 become sendable"]
```

```mermaid
flowchart TD
    A["Read the peer's rwnd (advertised in the last ACK)"] --> B["Read the peer's cwnd"]
    B --> C["<b>Send window = min(rwnd, cwnd)</b>"]
    C --> D{"Unacknowledged bytes < send window?"}
    D -->|"Yes"| E["<b>Send the segment</b> and start the timer"]
    D -->|"No"| F["<b>Do not send</b> - the receiver is the bottleneck"]
    F --> G["ACK arrives; window slides forward"] --> A
    E --> G
```

## D38. TCP error control

```mermaid
flowchart TD
    A["Application data"] --> B["Add sequence number, acknowledgment number and checksum"]
    B --> C["Segment sent"] --> D["<b>Start the retransmission timer</b>"]
    D --> E{"Checksum OK?"}
    E -->|"No"| F["<b>Discard silently</b> - no ACK"] --> N["Timer expires"] --> O["<b>Retransmit</b>"] --> E
    E -->|"Yes"| G{"Expected sequence number?"}
    G -->|"Duplicate"| H["<b>Silently discard</b>, re-send the ACK"] --> P["Timer stopped"]
    G -->|"Out of order"| I["<b>Buffer</b> until the gap is filled;<br/>send a duplicate ACK"] --> N
    G -->|"In order"| J["<b>Deliver to the application</b> and send a cumulative ACK"] --> P
```

## D39. TCP congestion control

```mermaid
flowchart TD
    S["Connection established"] --> SL["<b>SLOW START</b><br/>cwnd = 1 MSS<br/>cwnd = cwnd + 1 per ACK (exponential)"]
    SL --> T{"cwnd >= ssthresh?"}
    T -->|"No"| SL
    T -->|"Yes"| CA["<b>CONGESTION AVOIDANCE</b><br/>cwnd = cwnd + 1/cwnd per ACK (additive)"]
    CA --> L{"Loss detected?"}
    L -->|"3 duplicate ACKs"| FR["<b>FAST RECOVERY</b><br/>ssthresh = cwnd/2, stay in avoidance"]
    L -->|"Timeout"| SS["<b>SLOW START again</b><br/>ssthresh = cwnd/2, cwnd = 1 MSS"]
    FR --> CA
    SS --> SL
    CA --> MIN["<b>Send window = min(rwnd, cwnd)</b><br/>rwnd protects the receiver; cwnd protects the network"]
```

```mermaid
flowchart LR
    A["cwnd = 1"] -->|"1 ACK"| B["2"] -->|"2 ACKs"| C["4"] -->|"4 ACKs"| D["8"] -->|"8 ACKs"| E["16"] -->|"16 ACKs"| F["32"]
    F -.->|"ssthresh reached"| G["Switch to additive increase"]
```

## D40. DECbit

```mermaid
flowchart LR
    H["Source host"] -->|"packets"| R1["Router: output queue NOT full<br/>DECbit = 0"]
    R1 --> R2["Router: output queue FULL<br/>DECbit = 1 set in the header"]
    R2 --> H
    H --> D{"Inspect the DECbit"}
    D -->|"1 = congestion"| DEC["<b>DECREASE</b> the sending rate"]
    D -->|"0 = no congestion"| INC["<b>INCREASE</b> the sending rate"]
```

## D41. RED — Random Early Detection

```mermaid
flowchart TD
    A["Packet arrives at the router"] --> B["Update the <b>average queue size</b><br/>(low-pass filter + idle-packet count)"]
    B --> C{"Compare the average with min_th"}
    C -->|"avg &lt; min_th"| D["<b>Admit the packet</b> - p = 0"]
    C -->|"avg &gt; max_th"| E["<b>DROP or MARK every packet</b> - p = 1"]
    C -->|"between the thresholds"| F["<b>Randomly drop or mark</b> with probability p"]
    F --> G["p rises linearly from 0 at min_th to 1 at max_th"]
    E -.->|"a TCP source that loses a packet<br/>reduces cwnd"| S["Congestion is controlled<br/>before the queue overflows"]
    F -.-> S
```

```mermaid
flowchart LR
    L["Short<br/>avg &lt; min_th"] --- M["Acceptance region"] --- H["Congestion region<br/>avg &gt; max_th"]
    M -.->|"marked packet + ECN"| S["Source reduces cwnd"]
    H -.-> S
```

## D42. SCTP packet format

```mermaid
flowchart TB
    subgraph SCTPP["SCTP packet = mandatory general header + chunks"]
        H1["<b>Source port number</b> (16 bits)"]
        H2["<b>Destination port number</b> (16 bits)"]
        H3["<b>Verification tag</b> (32 bits)<br/>matches the packet to an association"]
        H4["<b>Checksum</b> (32 bits, CRC-32)"]
        K1["<b>CONTROL chunks</b> - INIT, INIT ACK,<br/>COOKIE ECHO, COOKIE ACK, SACK"]
        K2["<b>DATA chunks</b> - user data carrying TSN, SI and SSN"]
    end
    H1 --- H2 --- H3 --- H4 --- K1 --- K2
    K1 -.->|"control chunks come BEFORE data chunks"| K2
```

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: 1. INIT (VT = 0; initiation tag, initial TSN, rwnd)<br/>no other chunk allowed
    S->>C: 2. INIT ACK (VT = the initiation tag from INIT;<br/>own tag, initial TSN, rwnd, plus a COOKIE)
    C->>S: 3. COOKIE ECHO (echoes the cookie unchanged; DATA may be included)
    S->>C: 4. COOKIE ACK (DATA may be included)
    Note over C,S: ASSOCIATION ESTABLISHED
```

## D43. SCTP multistreaming

```mermaid
flowchart TB
    A(("SCTP association<br/>one connection")) --> S0["<b>Stream 0</b> (SI = 0)"]
    A --> S1["<b>Stream 1</b> (SI = 1)"]
    A --> S2["<b>Stream 2</b> (SI = 2)"]
    S1 --> B1["<b>BLOCKED</b> - a chunk is missing"]
    S0 --> G0["<b>Still delivering</b>"]
    S2 --> G2["<b>Still delivering</b>"]
    NOTE["<b>Only the blocked stream stalls.<br/>This is SCTP's answer to TCP's<br/>head-of-line blocking.</b>"] -.-> S1
```

## D44. SCTP multihoming

```mermaid
flowchart TB
    subgraph C["Client host - two IP addresses"]
        CI1["IP address 1 (network A)"]
        CI2["IP address 2 (network B)"]
    end
    subgraph S["Server host - two IP addresses"]
        SI1["IP address 1 (network X)"]
        SI2["IP address 2 (network Y)"]
    end
    CI1 <-.->|"path 1"| SI1
    CI1 <-.->|"path 2"| SI2
    CI2 <-.->|"path 3"| SI2
    CI2 <-.->|"path 4"| SI1
    NOTE["<b>Four different pairs of IP addresses are possible.</b><br/>In current implementations only one pair is chosen<br/>for normal communication; the alternative is used<br/>if the main choice fails."]
    CI1 --- NOTE
    NOTE --- SI1
```

## D45. Quality of Service

```mermaid
flowchart LR
    A["Application traffic<br/>(voice, video, data)"] --> B["<b>Classification / marking</b><br/>which class does this flow belong to?"]
    B --> C["<b>Policing / shaping</b><br/>is the flow within its declared profile?"]
    C -->|"Yes"| D["<b>Queuing and scheduling</b><br/>priority or weighted fair queueing"]
    C -->|"No"| E["Marked droppable, shaped,<br/>or denied by admission control"]
    D --> F["<b>Finite-capacity network</b><br/>bandwidth, delay, jitter and loss<br/>controlled per class"]
    F --> G["<b>Playout buffer</b> absorbs jitter"]
    G --> H["Acceptable quality of service"]
```

---

# Supplementary diagrams

## S1. OSI layered communication (peer-to-peer)

```mermaid
flowchart TB
    subgraph H1["Host 1"]
        direction TB
        A7["7 Application"] <--> A6["6 Presentation"] <--> A5["5 Session"] <--> A4["4 Transport"] <--> A3["3 Network"] <--> A2["2 Data Link"] <--> A1["1 Physical"]
    end
    subgraph H2["Host 2"]
        direction TB
        B1["1 Physical"] <--> B2["2 Data Link"] <--> B3["3 Network"] <--> B4["4 Transport"] <--> B5["5 Session"] <--> B6["6 Presentation"] <--> B7["7 Application"]
    end
    A1 ==>|"Actual bit transmission over the medium"| B1
```

## S2. TCP finite state machine

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> LISTEN: server passive open
    LISTEN --> SYN_RCVD: SYN arrives / reply SYN+ACK
    CLOSED --> SYN_SENT: client active open / send SYN
    SYN_SENT --> SYN_RCVD: receive SYN+ACK
    SYN_RCVD --> ESTABLISHED: receive ACK
    ESTABLISHED --> CLOSE_WAIT: receive FIN / send ACK
    CLOSE_WAIT --> LAST_ACK: application closes / send FIN
    LAST_ACK --> CLOSED: receive FIN+ACK / send ACK
```

## S3. Process-to-process communication

```mermaid
flowchart LR
    subgraph NL["Network layer - host to host (INCOMPLETE)"]
        A["Host A"] --> R["Router"] --> B["Host B"]
    end
    B --> P1["Process 1"]
    B --> P2["Process 2"]
    B --> P3["Process 3"]
    TL["<b>Transport layer completes the job:<br/>delivers to the correct PROCESS</b>"] -.->|"selects P2"| P2
```

## S4. Internetwork (two offices)

```mermaid
flowchart LR
    subgraph WEST["West-coast office (LAN)"]
        W1["Host W1"] --- SWW(("Switch"))
        W2["Host W2"] --- SWW
        R1["Router R1"] --- SWW
    end
    subgraph EAST["East-coast office (LAN)"]
        SWE(("Switch")) --- R2["Router R2"]
        SWE --- E1["Host E1"]
    end
    R1 ==>|"leased point-to-point WAN"| R2
    SWW -.->|"same-office traffic: the switch delivers"| W2
    SWW -->|"inter-office traffic: routed via R1 and R2"| R2
```

## S5. FTP file-transfer operations

```mermaid
flowchart TD
    A["Command over the CONTROL connection (port 21)"] --> B{"Command"}
    B -->|RETR| C["Retrieve a file (server to client)"]
    B -->|STOR| D["Store a file (client to server)"]
    B -->|LIST| E["Directory listing (server to client)"]
    C --> F["Define file type, data structure and transmission mode"]
    D --> F
    E --> F
    F --> G["DATA connection opened (port 20); transfer occurs"]
    G --> H["DATA connection closed"]
    H --> I["CONTROL connection remains open"]
```

## S6. DNS message structure

```mermaid
flowchart TB
    subgraph Q["QUERY MESSAGE"]
        QH["Header"] --- QQ["Question section<br/>(question records)"]
    end
    subgraph RS["RESPONSE MESSAGE"]
        RH["Header"] --- RQ["Question section"]
        RQ --- RA["Answer section<br/>(resource records)"]
        RA --- RAA["Authority section<br/>(resource records)"]
        RAA --- RAR["Additional section<br/>(resource records)"]
    end
    Q -.->|"both have the same format"| RS
```

## S7. UDP checksum calculation

```mermaid
flowchart LR
    A["<b>1. Pseudoheader</b><br/>IP header fields, some filled with 0s"] --- B["<b>2. UDP header</b><br/>8 bytes"] --- C["<b>3. Application data</b>"] --> S["Sum the words;<br/>take the one's complement"]
```

## S8. TCP buffers and segments

```mermaid
flowchart TB
    subgraph SB["Sending buffer (circular array of 1-byte locations)"]
        S1["Empty chambers<br/>(filled by the process)"] --- S2["Bytes to be sent<br/>(shaded)"] --- S3["Sent but NOT acknowledged<br/>(kept until the ACK)"]
    end
    SEG["<b>Segments</b> created from the bytes in the buffer"] --> IPD["<b>IP datagram</b>"] --> FRM["<b>Frame</b>"]
    subgraph RB["Receiving buffer"]
        R1["Empty chambers<br/>(filled from the network)"] --- R2["Received bytes<br/>(readable by the process)"]
    end
```

---

> [!NOTE] Diagram checklist for the exam
> **Draw these 45 from memory before the exam.** Everything else on this page is a bonus. If you can produce D14 (OSI), D16 (OSI vs TCP/IP), D7 (mesh), D19 (FTP), D22 (DNS resolution), D33 (TCP header), D34 (handshake), D36 (termination) and D39 (congestion control) unaided, you have secured the diagrams portion of almost any possible question.


---

# PART 5 · MASTER COMPARISON TABLES (15)

> [!TIP] How to use a comparison table in a 15-mark answer
> Write the table with a row per feature and the two (or three) protocols as columns. Add **one sentence of justification under each row** — a bare table scores half of what an annotated table scores.

**Related:** [[CS3591_Units_1_and_2_Study_Material]] · [[#PART 3 · RANKED POTENTIAL 15-MARK QUESTIONS AND 12 FULL EXAM ANSWERS]] · [[#PART 7 · LAST-MINUTE REVISION SHEET]]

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
| **Origin** | Digital Equipment Corporation | Floyd and Jacobson (LBNL / UC Berkeley) |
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


---

# PART 6 · 2-MARK / SHORT-ANSWER REVISION (152 QUESTIONS)

> [!TIP] The 2-mark formula
> **One precise sentence.** Define the term, then add the single most distinguishing fact (a number, a port, a formula, or a "unlike X" clause). Anything longer wastes time.

**Related:** [[CS3591_Units_1_and_2_Study_Material]] · [[#PART 8 · IMPORTANT FORMULAS, PORT NUMBERS AND EXAM MISTAKES]]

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


---

# PART 7 · LAST-MINUTE REVISION SHEET

> [!WARNING] Use this in the final 24 hours
> Everything here is a **condensation** of [[CS3591_Units_1_and_2_Study_Material]]. If you have a number or a formula on this page that you cannot explain, go back to the main file.

**Related:** [[#PART 6 · 2-MARK / SHORT-ANSWER REVISION (152 QUESTIONS)]] · [[#PART 8 · IMPORTANT FORMULAS, PORT NUMBERS AND EXAM MISTAKES]] · [[#PART 4 · MASTER COMPUTER NETWORKS DIAGRAMS (53)]] · [[#PART 3 · RANKED POTENTIAL 15-MARK QUESTIONS AND 12 FULL EXAM ANSWERS]]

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
- [ ] **DECbit, RED and QoS** are outline-only in the Unit 2 notes — revise from [[#13. DECbit]], [[#14. RED - Random Early Detection]] and [[#16. Quality of Service (QoS)]]
- [ ] **Detailed socket**, **flow-control mechanism** and **error-control mechanism** are also thin in the source


---

# PART 8 · IMPORTANT FORMULAS, PORT NUMBERS AND EXAM MISTAKES

**Related:** [[CS3591_Units_1_and_2_Study_Material]] · [[#PART 7 · LAST-MINUTE REVISION SHEET]]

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
| 2905 | UDP | **SCTP** |
| 9899 | TCP | **SCTP/TLS** |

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

### Unit I mistakes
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

### Unit II mistakes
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
| 20 | Omitting **bandwidth, delay, jitter, reliability and burstiness** from the QoS parameters | Those five are the standard QoS parameters (the PDFs have no QoS body text, so treat this list as `Additional Reference`) |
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


---

# PART 9 · STUDY MAP, SOURCE-GAP REGISTER AND FIGURE MAPPING

> [!abstract] What this folder is
> Complete exam-oriented study material for **CS3591 Computer Networks**, covering **UNIT I – Introduction and Application Layer** and **UNIT II – Transport Layer**.
> Built entirely from the two course PDFs of the Dept. of AI & DS (CS3591, Version 2, 2023-2024). Nothing from Units III–V is included.

## Study priority ladders

> [!WARNING] These are **study priorities, not predictions**
> No question is guaranteed. The ladders simply order topics by how much syllabus weight they carry and how much content exists for them.

### Unit I — prepare in this order
| # | Topic | Why |
|---|---|---|
| 1 | **OSI Model** | 7 layers, PDUs, encapsulation — the single most-asked Unit I topic |
| 2 | **TCP/IP Protocol Suite + OSI comparison** | Pairs naturally with OSI in one question |
| 3 | **Network Topologies** | Six topologies with formulas, advantages, applications — a guaranteed long answer |
| 4 | **DNS** | Hierarchy, resolution, messages, records — very rich |
| 5 | **HTTP** | Message format, methods, status codes, persistent connections |
| 6 | **Email protocols + MIME** | SMTP / POP3 / IMAP / MIME plus the four architecture scenarios |
| 7 | **FTP** | Two-connection architecture, file types, structures, modes |
| 8 | **SNMP + SMI + MIB** | Manager/agent model and the three-protocol cooperation |
| 9 | **LAN / MAN / WAN** | Quick comparison answer |
| 10 | **Data communication + modes of transmission** | Definitions and the four characteristics |

### Unit II — prepare in this order
| # | Topic | Why |
|---|---|---|
| 1 | **TCP Connection Management** | 3-way handshake + termination + half-close, all diagrammed in the PDF |
| 2 | **TCP Congestion Control** | cwnd, slow start, congestion avoidance, fast recovery — the PDF's richest Unit II section |
| 3 | **TCP (complete)** | Services, segment format, buffers, stream delivery |
| 4 | **UDP** | Datagram format, checksum, applications, limitations |
| 5 | **TCP vs UDP** | The standard comparison answer |
| 6 | **SCTP** | Multistreaming, multihoming, 4-way handshake, chunks |
| 7 | **TCP Flow Control** | rwnd, sliding window, min(rwnd, cwnd) |
| 8 | **DECbit + RED** | ⚠️ Not in the PDF — learn only from this material |
| 9 | **QoS** | ⚠️ Not in the PDF — learn only from this material |
| 10 | **Transport-layer services** | Ports, socket addresses, encapsulation, multiplexing, error control |

### If you get one 15-mark question from each unit
> **Unit I:** OSI Model → TCP/IP + comparison → DNS → Topologies → HTTP → Email + MIME → FTP
> **Unit II:** TCP Connection Management → TCP Congestion Control → TCP → UDP → TCP vs UDP → SCTP → Flow Control → DECbit + RED

---

## Diagrams you must be able to draw

> [!TIP] Rule
> If you can draw it quickly and label the parts, you can get 3 marks out of 15 on most questions. Practise these with a pen, not on screen.

**Unit I:** OSI 7-layer model · TCP/IP architecture · OSI vs TCP/IP mapping · Mesh · Star · Bus · Ring · Tree · Hybrid · LAN/switch · Internetwork · HTTP request/response · FTP control + data connections · E-mail architecture · DNS hierarchy · DNS resolution · SNMP manager/agent

**Unit II:** Transport-layer logical connection · Port-number ranges · Socket address · Encapsulation / decapsulation · Multiplexing / demultiplexing · Error control · UDP datagram format · TCP segment format · TCP 3-way handshake · TCP data transfer · TCP connection termination · TCP half-close · Sliding window / rwnd · cwnd slow-start vs congestion-avoidance · SCTP multistreaming · SCTP multihoming · SCTP 4-way association · QoS

All 45 are collected in [[#PART 4 · MASTER COMPUTER NETWORKS DIAGRAMS (53)]].

---

## Source-gap register (read this before you revise)

> [!IMPORTANT] What the PDFs contain and what they do not

| Topic | Status in the PDF | How this material handles it |
|---|---|---|
| Data communication, networks, criteria, physical structures, topologies, categories | ✅ Full body text | Written from the PDF |
| Protocol layering, OSI model (7 layers, all functions) | ✅ Full body text | Written from the PDF |
| TCP/IP suite, OSI vs TCP/IP | ✅ Full body text | Written from the PDF |
| HTTP, FTP, E-mail, DNS, SNMP/SMI/MIB | ✅ Full body text | Written from the PDF (header/record **tables were images** — field sizes for DNS and SNMP records are not in the text) |
| Unit II: transport layer, ports, socket address, encapsulation, multiplexing, error control | ✅ Full body text | Written from the PDF |
| Unit II: UDP, TCP, connection management, congestion control, SCTP | ✅ Full body text | Written from the PDF |
| **Sockets (detailed)** | ⚠️ Outline only in Unit 1 | Marked `Additional Reference` |
| **TCP flow control (mechanism)** | ⚠️ Only the window-size field and the min(rwnd, cwnd) line | Marked `Additional Reference` |
| **TCP error control (mechanism)** | ⚠️ Only the reliability sentence | Marked `Additional Reference` |
| **DECbit** | ❌ Outline only | Fully `Additional Reference` |
| **RED** | ❌ Outline only | Fully `Additional Reference` |
| **Quality of Service** | ❌ Outline only | Fully `Additional Reference` |
| **Fast recovery** | ❌ Named in the congestion-policy list, not explained | `Additional Reference` |
| **TCP flag names** | ⚠️ Figure only ("6 control bits") | Table provided as `Additional Reference` |
| **Well-known port table** | ⚠️ Figure only | Values from the text (13, 20, 21, 53, 80) + labelled extras |
| **DNS message / record field sizes** | ⚠️ Figures only | Field sizes not invented; only the record *types* are discussed |

> [!WARNING] Three Unit 2 topics have no body text in the source
> **DECbit, RED and Quality of Service** appear only in the Unit 2 introductory outline. The PDF also finishes on a bare *"Half-close"* figure caption (p33), although a complete *Half-Close* section appears earlier at p21 and **is** used. **SCTP itself is fully covered by the PDF** — the earlier version of this register wrongly implied otherwise.

---

## Figure-mapping table (PDF figure → diagram in this material)

The PDFs contain their diagrams as **embedded images**. Each was rebuilt as a Mermaid diagram from its caption and the surrounding text.

### Unit I figures
| PDF page | Figure / topic | Rebuilt as |
|---|---|---|
| p2–3 | Components of a data communication system | §1.3 five-component model |
| p4 | Simplex | §1.5 simplex |
| p5 | Half-duplex | §1.5 half-duplex |
| p6 | Full-duplex | §1.5 full-duplex |
| p7–8 | Point-to-point connection | §3.2 |
| p8 | Multipoint connection | §3.3 |
| p9 | Mesh topology (5 devices) | §4.1 |
| p10–11 | Star topology | §4.2 |
| p12–13 | Bus topology (backbone, drop line, tap) | §4.3 |
| p14 | Ring topology | §4.4 |
| p12–13 | Tree topology / cable TV (primary + secondary hub) | §4.5 |
| p14 | "A hybrid topology: A Star backbone with three bus networks" | §4.6 |
| p16 | LAN: common cable vs switch | §5.2 |
| p16 | Point-to-point WAN and Switched WAN | §5.3 |
| p18 | Internetwork (east-coast / west-coast offices) | §5.5 |
| p22 | Position of the physical layer | §7.3 layer 1 |
| p23 | Relationship of the data link layer | §7.3 layer 2 |
| p25 | Relationship of the network layer | §7.3 layer 3 |
| p26 | Reliable process-to-process delivery | §7.3 layer 4 + §1.3 of Unit II |
| p27 | Session layer relationship | §7.3 layer 5 |
| p28 | Presentation layer relationship | §7.3 layer 6 |
| p29–30 | Application layer relationship | §7.3 layer 7 |
| p31 | Seven layers of the OSI model | §7.2 seven-layer diagram |
| p31 | An exchange of data using the OSI model | §7.4 encapsulation / decapsulation |
| p32 | The interaction between layers in the OSI model | §6.3 layered communication |
| p33 | Format of request and response messages | §10.4 four-section diagram |
| p34–35 | Request line, URL, status line, status codes | §10.5, §10.6 |
| p36–37 | Header types | §10.7 |
| p38–39 | HTTP examples (GET / POST / TELNET) | §10.9 sequence diagrams |
| p41 | FTP control connection | §11.4 |
| p42 | FTP data connection | §11.5 |
| p44–45 | Four e-mail scenarios | §12.3 |
| p45 | Push versus pull in e-mail | §12.6 |
| p46 | Format of an e-mail (envelope, header, body) | §12.4 |
| p47 | MIME header; data types and subtypes | §12.8 |
| p48 | Content-transfer-encoding; SMTP commands and responses | §12.8 |
| p49–50 | POP3 and IMAP4; command/response exchange | §12.9 |
| p50 | Example of using the DNS service | §13.2 |
| p52 | Domain names and labels | §13.4 |
| p53 | Distribution of the name space | §13.6 |
| p54 | Hierarchy of name servers; zones and domains; primary and secondary | §13.6 |
| p55–57 | Generic domains, country domains, inverse domains | §13.7 |
| p57–58 | Recursive and iterative resolution | §13.8 |
| p58–59 | Query and response messages; header format; types of records | §13.10 |
| p59 | Managers and agents | §14.2 |
| p60 | Management components (SNMP, SMI, MIB) | §14.3 |
| p61 | Comparing computer programming and network management | §14.4 |

### Unit II figures
| PDF page | Figure / topic | Rebuilt as |
|---|---|---|
| p2 | Logical connection (Alice / Bob) | Unit II §1.2 |
| p8 | Position of UDP, TCP and SCTP in the TCP/IP suite | Unit II §1.6 |
| p9 | Some well-known ports used with UDP and TCP | Unit II §2.4 |
| p9–10 | User datagram packet format | Unit II §7.3 |
| p10 | Pseudoheader for checksum calculation | Unit II §7.4 |
| p12 | Sending and receiving buffers | Unit II §8.4 |
| p13 | TCP segments | Unit II §8.5–8.6 |
| p15 | Description of the flags in the control field | Unit II §8.6 (flag table) |
| p17 | TCP transition diagram (FSM) | Unit II §9.2 |
| p18–19 | Connection establishment — three-way handshake | Unit II §9.3 |
| p20 | Connection termination — three-way handshaking | Unit II §9.5 |
| p21 | Half-close | Unit II §9.6 |
| p25–26 | SCTP multihoming | Unit II §15.5 |
| p27 | Comparison between a TCP segment and an SCTP packet | Unit II §15.3 |
| p28 | SCTP packet format | Unit II §15.6 |
| p29 | Types of chunks | Unit II §15.6 (chunk layout) |
| p29–30 | An SCTP association; association establishment | Unit II §15.7 |
| p31–33 | A TCP connection; data transfer; connection termination | Unit II §9.3–9.5 |

---

## How to revise with this material

1. **Day 1–2** — read Unit I §1–5 (concepts, topologies, categories) and draw the six topologies from memory.
2. **Day 3–4** — OSI + TCP/IP, then reproduce the OSI↔TCP/IP mapping table without looking.
3. **Day 5–6** — HTTP, FTP, E-mail, DNS, SNMP; reproduce one request/response and one DNS resolution sequence.
4. **Day 7–8** — Unit II §1–6 (services, ports, encapsulation, multiplexing, error control).
5. **Day 9–11** — UDP, TCP, connection management, congestion control, SCTP. Rehearse the three-way handshake and the termination sequence.
6. **Day 12** — DECbit, RED, QoS from this material only (not in the PDF).
7. **Day 13** — [[#PART 3 · RANKED POTENTIAL 15-MARK QUESTIONS AND 12 FULL EXAM ANSWERS]] and write two full 15-mark answers in timed conditions.
8. **Day 14** — [[#PART 7 · LAST-MINUTE REVISION SHEET]] and [[#PART 6 · 2-MARK / SHORT-ANSWER REVISION (152 QUESTIONS)]].

> [!TIP] Marks per minute budget
> A 15-mark answer in roughly 35–40 minutes should contain: 1 definition paragraph, 1 large labelled diagram, 2 small diagrams, 2–3 tables, and 8–12 bullet points. Write the **diagram first** if you are running short of time — it is the fastest mark-per-second item on the page.
