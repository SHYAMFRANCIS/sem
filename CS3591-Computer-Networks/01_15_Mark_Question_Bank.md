---
tags:
  - CS3591
  - computer-networks
  - 15-mark
  - question-bank
aliases:
  - 15 Mark Question Bank
---

# Potential 15-Mark Question Bank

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#7. OSI Model (15-mark topic)]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#8. TCP/IP Protocol Suite]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#4. Network Topologies]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#13. DNS (15-mark topic)]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#10. HTTP (15-mark topic)]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#12. Electronic Mail]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#11. FTP]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#9. TCP Connection Management (highest-priority topic)]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#12. TCP Congestion Control (15-mark topic)]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#8. TCP (15-mark topic)]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#7. UDP (15-mark topic)]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#17. Unit II Summary — TCP vs UDP vs SCTP]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#15. SCTP]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#10. TCP Flow Control]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#6. Error Control]] · [[CS3591_Units_1_and_2_Study_Material#11. TCP Error Control]]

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

**Full notes:** [[CS3591_Units_1_and_2_Study_Material#13. DECbit]] · [[CS3591_Units_1_and_2_Study_Material#14. RED - Random Early Detection]]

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
