---
tags:
  - CS3591
  - computer-networks
  - diagrams
  - mermaid
aliases:
  - Master Diagrams
---

# Master Computer Networks Diagrams

> [!TIP] How to use this file
> Every diagram is numbered so you can refer to it from an answer. Practise **redrawing** each one from memory on blank paper, then check it against the version here. All diagrams are **Mermaid**, so they render inside Obsidian, GitHub and VS Code.

**Full notes:** [[CS3591_Units_1_and_2_Study_Material]] · **Questions:** [[01_15_Mark_Question_Bank]]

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
