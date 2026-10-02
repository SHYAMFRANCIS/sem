# CCS334 – BIG DATA ANALYTICS
## Complete Exam-Ready Study Material

> **How this document was built:** 5 parallel workers each read one PDF verbatim as primary source.
> Terminology, classifications, examples preserved. No invented definitions/algorithms/syntax.
> Where a syllabus topic is not in its PDF, the exact line
> `Not sufficiently covered in the provided material.` is used.
> Never treat the priority ranks as exam predictions.

---

# SOURCE ↔ SYLLABUS AUDIT (read first — explains file-name vs content mismatch)

| Syllabus unit | File read | What the file actually contains | Verdict |
|---|---|---|---|
| UNIT I – Understanding Big Data | `UNIT 1 UNDERSTANDING BIG DATA.pdf` | Big Data intro, 3 V's (Volume/Velocity/Variety; FIG says 5 V's), convergence trends, unstructured data, industry examples, web analytics, applications, 10 Big Data technologies, Hadoop ecosystem overview, cloud+big data, Mobile BI, crowdsourcing, inter/trans firewall analytics, Talend open source | Covered. Veracity/Value: not sufficiently covered (FIG title only). |
| UNIT II – NoSQL | `UNIT II NOSQL DATA MANAGEMENT.pdf` | NoSQL intro, SQL vs NoSQL, 4 features, aggregates + E-commerce JSON, Key-Value + DynamoDB, Document + Tom example, Column-Family + keyspace, Graph + RDF/semantic, schemaless/MongoDB, materialized views, distribution models, consistency/CAP/quorums, Cassandra architecture + data modeling (hotel Q1–Q9, Nv/St sizing) | Covered in depth |
| UNIT III – HDFS / Hadoop storage (as per syllabus) | `BDA Unit III Notes.pdf` (Secs 3.1–3.12) | MapReduce workflows + log example, MRUnit, test data/LocalJobRunner, anatomy 10-phase, Classic MapReduce, YARN, failures, job scheduling, shuffle/sort, task execution, MapReduce types (map vs reduce tasks), input formats (8), output formats (8) | Syllabus topics HDFS Architecture, Cassandra–Hadoop Integration, Hadoop Streaming, File-Based Data Structures: **Not sufficiently covered in the provided material.** Actual content below is the PDF's MapReduce core (kept for exam value). |
| UNIT IV – MapReduce/YARN (as per syllabus) | `unit-4 notes.pdf` (Secs 4.1–5.15) | HBase + data model + Java API, Pig + Pig Latin + Grunt + data model, Hive + data types/file formats + HiveQL DDL/DML/queries | Syllabus YARN/Shuffle-detail/Types/Scheduling: **Not sufficiently covered in the provided material** (only 3-phase map/shuffle/reduce + word count). HBase/Pig/Hive detail kept here because that is what the file holds. |
| UNIT V – HBase/Pig/Hive (as per syllabus) | `unit_5 notes.pdf` (Secs 5.1–5.11) | Streaming + real-time analytics, batch vs streaming, Estuary cases, frameworks, Kafka/Spark/Flink, MQ vs EDA, RTO/MPC, data manipulation + Iris code, streaming query optimisation + DSMS | Syllabus HBase/Pig/Hive/HiveQL: **Not sufficiently covered in the provided material.** Streaming content kept here as the file's actual value. |

**Exam-safe lines to write if asked a gap topic:**
- HDFS / Cassandra–Hadoop / Hadoop Streaming / File structures (from Unit-III file): *"As per the provided Unit-III notes (Secs 3.1–3.12), these are not covered; the notes detail MapReduce workflows, YARN, scheduling, shuffle/sort, task execution and I/O formats."*
- YARN / 8-stage shuffle / MapReduce types / job scheduling detail (from unit-4 file): *"As per the provided Unit-IV notes, MapReduce consists of map, shuffle and reduce phases (Sec 5.6.1) with the Mary word-count (Sec 5.6.2); detailed YARN/shuffle internals/scheduling are not covered."*
- HBase / Pig / Hive / HiveQL syntax (from unit_5 file): *"Not sufficiently covered in the provided material — no verifiable syntax in the PDF; do not invent."* (Full HBase/Pig/Hive material lives in the UNIT-IV section of this document, sourced from `unit-4 notes.pdf`.)

---

# ONE-PAGE MEMORY MAP

```
BIG DATA ANALYTICS (CCS334)
|
+-- UNIT I (UNIT 1 pdf): V's(3 defined, FIG=5) | 10 Technologies | Hadoop ecosystem
|   | Cloud+BigData | Mobile BI | Crowdsourcing(8 steps) | Inter/Trans Firewall+SIEM
|   | Web Analytics(4 stages) | Unstructured(4 forms) | Talend+Hadoop open source
|
+-- UNIT II (UNIT II pdf): NoSQL(NoREL/Strozz98) | SQLvsNoSQL | 4 features
|   | Aggregates(KV/Doc/Col/Graph) | Schemaless | MV | Distribution(single/shard/master/P2P/RF3)
|   | Consistency/CAP/quorums | Cassandra(ring, commit->mem->SSTable, Q1-Q9, Nv/St)
|
+-- UNIT III FILE = MapReduce core (BDA Unit III pdf 3.1-3.12):
|   | Workflows+log example | MRUnit | LocalJobRunner | Anatomy(10) | Classic(JT/TT)
|   | YARN(RM/NM/AM/Container) | Failures | Scheduling(FCFS/Fair/Capacity) | Shuffle/Sort
|   | Task execution | Input(8)/Output(8) formats
|
+-- UNIT IV FILE = HBase/Pig/Hive (unit-4 notes pdf):
|   | HBase(cells/regions/Java API) | Pig(DAG, TOKENIZE, Grunt, UDF) | Hive(metastore, partitions, HiveQL)
|
+-- UNIT V FILE = Streaming (unit_5 notes pdf 5.1-5.11):
    | Streaming 6-step | Real-time 5 stages | Batch vs Stream | Kafka/Kinesis/PubSub/EventHubs
    | Flink/KafkaStreams/Spark+checkpoint | MDA vs EDA | RTO/MPC | CRUD/Iris | DSMS(7)
```

---

---

# UNIT I – UNDERSTANDING BIG DATA
> Source: `UNIT 1 UNDERSTANDING BIG DATA.pdf`. Veracity/Value = FIG title only.

<subagent sessionID="ses_f03df8814ffeEgQ4WJIB11px4l" state="completed">
# CCS334 BIG DATA ANALYTICS — UNIT I: UNDERSTANDING BIG DATA
> Complete exam-ready study material. Source-only: `UNIT 1 UNDERSTANDING BIG DATA.pdf`. Terminology, classifications and examples preserved from source. No definitions/algorithms/examples invented. No source code/commands appear in the PDF to preserve verbatim.

---

# Topic 1 — Introduction to Big Data (Sec. 1)

## 1. Introduction
Data science is the study of data analysis by advanced technology (Machine Learning, Artificial Intelligence, Big data). It processes a huge amount of structured, semi-structured, and unstructured data to extract insight meaning, from which one pattern can be designed that will be useful to take a decision for grabbing the new business opportunity, the betterment of product/service, and ultimately business growth. Data science is the process to make sense of Big data / huge amount of data that is used in business.

## 2. Definition
> Big data refers to large and complex sets of data that exceed the processing capacity of traditional database management tools and techniques. It involves collecting, storing, and analyzing vast amounts of information from various sources to gain valuable insights and make informed decisions. The term "big data" encompasses three main dimensions known as the three V's: volume, velocity, and variety.

## 3. Core Concept
Traditional database management tools and techniques are insufficient. Organizations collect, store and analyze vast information (structured + unstructured) ranging from terabytes to petabytes and beyond. Data streams in real-time or near real-time from sensors, social media platforms, website clickstreams, and financial transactions. Primary goal: extract meaningful insights and knowledge from vast data.

## 4. Architecture / Components / Fields
| Component | Description |
|---|---|
| Collect | Collect vast amounts of information from various sources |
| Store | Store massive volumes (terabytes to petabytes and beyond) |
| Analyze | Analyze using distributed computing, cloud computing, data mining, machine learning, artificial intelligence |
| Insight | Extract meaningful insights, hidden patterns, trends, correlations |
| Decide | Improve decision-making, competitive advantages, customer experience, operations, new products/services |

## 5. Working (step-by-step)
1. Collect vast information from various sources.
2. Store massive volumes (terabytes to petabytes and beyond).
3. Ingest/process high-velocity real-time / near real-time streams.
4. Analyze with distributed computing, cloud computing, data mining, machine learning, artificial intelligence.
5. Extract valuable insights, hidden patterns, trends, correlations.
6. Apply to decision-making, competitive advantage, customer experience, operations, innovative products/services.

## 6. Algorithm / Procedure
No formal algorithm in source. Procedure (source-supported):
1. Collect → 2. Store → 3. Process (efficient real-time systems) → 4. Analyze (specialized tools/techniques) → 5. Gain insights → 6. Make informed decisions.

## 7. Workflow / Architecture Diagram (ASCII with arrows, exam-reproducible)
```
[Sensors | Social Media | Clickstreams | Financial Transactions]
        |
        v
[COLLECT & STORE: Massive Volumes, TB to PB+]
        |
        v
[ANALYZE: Distributed Computing / Cloud / Data Mining / ML / AI]
        |
        v
[INSIGHTS: Patterns, Trends, Correlations]
        |
        v
[DECISIONS: Opportunity, Product/Service, Growth]
```
### Diagram Explanation
Sources generate huge data → stored at TB–PB+ scale → analyzed with the five listed technologies → insights extracted → decisions for opportunity, product/service betterment, business growth.

## 8. Example
Structured data (e.g., databases, spreadsheets); unstructured data (e.g., social media posts, images, videos). Sources: sensors, social media platforms, website clickstreams, financial transactions.

## 9. Advantages (numbered)
1. Extract meaningful insights and knowledge from vast data.
2. Improve decision-making processes.
3. Gain competitive advantages.
4. Enhance customer experiences.
5. Optimize operations.
6. Develop innovative products and services.
7. Uncover hidden patterns, trends, correlations.

## 10. Disadvantages / Limitations (numbered)
Source calls these challenges:
1. Requires scalable infrastructure.
2. Requires robust data management.
3. Requires data privacy and security measures.
4. Requires skilled professionals capable of handling and interpreting data.
5. High-velocity data requires efficient ingest/process/analyze systems.
6. Varied data requires specialized tools and techniques.

## 11. Applications (source-supported only)
General statement in source: immense opportunities across various industries to uncover hidden patterns, trends, correlations. Specific industries are covered separately in Topic 5 and Topic 7.

## 12. Comparison
| Aspect | Structured (source) | Unstructured (source) |
|---|---|---|
| Examples | Databases, spreadsheets | Social media posts, images, videos |
| Scale | Terabytes to petabytes and beyond | Terabytes to petabytes and beyond |
| Handling | Traditional tools exceeded at scale | Needs specialized tools/techniques |

## 13. Important Exam Points
- Quote definition phrase: "exceed the processing capacity of traditional database management tools and techniques".
- Three V's names: volume, velocity, variety.
- Volume range: terabytes to petabytes and beyond.
- Velocity sources: sensors, social media, clickstreams, financial transactions.
- Analysis tools: distributed computing, cloud computing, data mining, machine learning, artificial intelligence.
- Four challenges: infrastructure, management, privacy/security, skilled professionals.

## 14. Conclusion (short exam-ready)
Big data = collect, store and analyze vast data beyond traditional tools to gain insights for decisions and strategic advantage, facing infrastructure, management, privacy and skill challenges.

---

# Topic 2 — V's of Big Data: Volume, Velocity, Variety (FIG 1. 5 V's OF BIGDATA)

## 1. Introduction
Source FIG 1 is titled "5 V's OF BIGDATA". The text defines three main dimensions known as the three V's: volume, velocity, and variety. Veracity and Value are named only by the figure title.

## 2. Definition
- **Volume:** Big data involves handling massive volumes of data.
- **Velocity:** Big data is generated at an unprecedented speed.
- **Variety:** Big data comes in diverse formats and types.
- **Veracity, Value:** Not sufficiently covered in the provided material.

## 3. Core Concept
- **Volume:** With technology advances, collect/store vast structured (databases, spreadsheets) and unstructured (social posts, images, videos) data; size terabytes to petabytes and beyond.
- **Velocity:** Data streams in real-time or near real-time from sensors, social media platforms, website clickstreams, financial transactions; needs efficient systems capable of ingesting, processing, analyzing in real-time.
- **Variety:** Structured (relational databases), semi-structured (XML, JSON), unstructured (emails, audio recordings); plus text, images, videos, geospatial data; needs specialized tools and techniques.
- **Veracity, Value:** Not sufficiently covered in the provided material.

## 4. Architecture / Components / Fields
| Component | Description |
|---|---|
| Volume — How much? | Massive volumes; structured + unstructured; terabytes to petabytes and beyond |
| Velocity — How fast? | Unprecedented speed; real-time / near real-time; sensors, social, clickstreams, financial transactions; efficient ingest/process/analyze systems |
| Variety — What form? | Relational databases; XML, JSON; emails, audio; text, images, videos, geospatial; specialized tools/techniques |
| Veracity | Not sufficiently covered in the provided material. |
| Value | Not sufficiently covered in the provided material. |

## 5. Working (step-by-step)
1. Measure Volume: check if data is terabytes to petabytes and beyond.
2. Measure Velocity: check if generated real-time / near real-time from listed sources.
3. Measure Variety: classify as structured / semi-structured (XML, JSON) / unstructured (emails, audio) plus text/images/videos/geospatial.
4. Conclude traditional tools exceeded; select efficient real-time systems (velocity) and specialized tools (variety).

## 6. Algorithm / Procedure
No formal algorithm in source. Procedure:
1. Classify data by Volume → 2. by Velocity → 3. by Variety → 4. Map requirement (storage scale / real-time system / specialized tools).

## 7. Workflow / Architecture Diagram (ASCII with arrows, exam-reproducible)
```
              BIG DATA (3 V's defined; FIG says 5)
              /        |          \
   VOLUME (How much)  VELOCITY (How fast)  VARIETY (What form)
   TB -> PB+          Real-time /          Structured: relational DB
   Structured +       Near real-time       Semi: XML, JSON
   Unstructured       Sensors/Social/      Unstruct: emails, audio
                      Clickstream/Finance  + text/image/video/geo
                      Needs efficient      Needs specialized
                      real-time systems    tools
   [Veracity, Value: Not sufficiently covered in the provided material.]
```
### Diagram Explanation
Three pillars answer how much / how fast / what form, each with source examples and its handling requirement. Figure claims 5 V's but text explains only 3 — flag this gap in exam.

## 8. Example
Volume: databases + spreadsheets + social posts + images + videos at TB–PB+. Velocity: sensors, social platforms, clickstreams, financial transactions. Variety: relational databases; XML, JSON; emails, audio recordings; text, images, videos, geospatial data.

## 9. Advantages (numbered)
Not listed separately for V's in source. Use Topic 1 advantages (insights, decisions, advantage). Do not invent V-wise advantages.

## 10. Disadvantages / Limitations (numbered)
1. Volume exceeds traditional tools.
2. Velocity demands efficient real-time ingest/process/analyze systems.
3. Variety demands specialized tools and techniques.

## 11. Applications (source-supported only)
Not listed V-wise in source. General: justify why big data tools are needed across industries (see Topics 5, 7).

## 12. Comparison
| V | Key Question | Source Phrase / Requirement |
|---|---|---|
| Volume | How much? | Massive; TB to PB+; structured + unstructured |
| Velocity | How fast? | Unprecedented; real-time / near real-time; efficient systems |
| Variety | What form? | Relational; XML/JSON; emails/audio; text/image/video/geo; specialized tools |
| Veracity | — | Not sufficiently covered in the provided material. |
| Value | — | Not sufficiently covered in the provided material. |

## 13. Important Exam Points
- FIG title "5 V's OF BIGDATA" vs text explaining only 3 — must mention.
- Exact semi-structured examples: XML, JSON.
- Exact unstructured examples: emails, audio recordings.
- Extra variety sources: text, images, videos, geospatial data.
- Velocity system phrase: "ingesting, processing, and analyzing data in real-time".
- Veracity/Value: write the exact insufficient-coverage sentence.

## 14. Conclusion (short exam-ready)
Volume, velocity, variety describe scale, speed and diversity that exceed traditional tools, requiring massive storage, efficient real-time systems and specialized techniques.

---

# Topic 3 — Convergence of Key Trends (Sec. 1.1–1.1.3)

## 1. Introduction
The convergence of key trends refers to the intersection and integration of multiple significant developments or factors that collectively shape and influence society, technology, and business. When trends converge they create new opportunities, challenges, and transformations. Organizations and individuals must identify and adapt to stay competitive, drive innovation, address emerging challenges.

## 2. Definition
> Convergence = intersection + integration of multiple significant developments collectively shaping society, technology, business; producing opportunities, challenges, transformations.

## 3. Core Concept
Source gives five pairs:
1. IoT and Big Data (Sec. 1.1.1, first bullet).
2. Artificial Intelligence (AI) and Automation (Sec. 1.1.1, second bullet).
3. Cloud Computing and Edge Computing (Sec. 1.1.1, third bullet).
4. Data Privacy and Ethics (Sec. 1.1.2).
5. Renewable Energy and Sustainable Technologies (Sec. 1.1.3).

## 4. Architecture / Components / Fields
| Component | Description |
|---|---|
| IoT + Big Data | IoT = interconnected physical objects embedded with sensors + network connectivity; generates vast data; collect/analyze real-time streams |
| AI + Automation | ML + NLP + automation; automate repetitive tasks, improve decisions, personalized services |
| Cloud + Edge | Cloud = scalable on-demand resources/services; Edge = real-time processing, low-latency complement; distribute tasks central cloud ↔ local edge |
| Privacy + Ethics | GDPR (General Data Protection Regulation) + public awareness → robust privacy measures + ethical guidelines for collection, storage, usage |
| Renewable + Sustainable | Renewable generation + energy storage + smart grids + energy-efficient tech → clean energy, mitigate climate change |

## 5. Working (step-by-step)
1. IoT devices generate vast real-time data → big data collects/analyzes → operational efficiency, predictive maintenance, personalized experiences.
2. Integrate AI (ML, NLP) with automation → automate repetitive tasks → improve decisions, personalized services.
3. Distribute tasks between centralized cloud servers and local edge devices → optimize performance and efficiency.
4. Adopt GDPR-aligned robust measures + ethical guidelines for collection/storage/usage.
5. Integrate renewable generation, storage, smart grids, efficient tech → sustainable power generation/consumption.

## 6. Algorithm / Procedure
No formal algorithm in source. Procedure: Identify converging pair → state mechanism → state outcome (as in table Sec. 4).

## 7. Workflow / Architecture Diagram (ASCII with arrows, exam-reproducible)
```
[IoT: sensors+connectivity] ----> [Big Data real-time analyze] --> Efficiency / Predictive Maintenance / Personalization
[AI: ML+NLP] + [Automation] --> Automate Repetitive / Better Decisions / Personalized Services
[Cloud: on-demand scale] <-> [Edge: real-time/low-latency] --> Distributed Tasks --> Performance + Efficiency
[Concerns + GDPR + Awareness] --> Robust Measures + Ethical Guidelines (collect/store/use)
[Renewable + Storage + Smart Grids + Efficient Tech] --> Sustainable / Climate Mitigation
        |
        v
   CONVERGENCE OUTCOME: Opportunities + Challenges + Transformations
```
### Diagram Explanation
Each pair converges through its mechanism to its listed outcome; together they illustrate transformative change requiring adaptation for competitiveness and innovation.

## 8. Example
IoT physical objects with sensors; ML and NLP; scalable on-demand cloud; GDPR; renewable generation + storage systems + smart grids + energy-efficient technologies.

## 9. Advantages (numbered)
1. Enhanced operational efficiency (IoT + big data).
2. Predictive maintenance.
3. Personalized experiences/services.
4. Automated repetitive tasks.
5. Improved decision-making.
6. Optimized performance and efficiency (cloud + edge).
7. Protected user information and responsible data practices.
8. Sustainable, environmentally friendly power.

## 10. Disadvantages / Limitations (numbered)
Source gives only general point: convergence creates challenges and requires adaptation. Per-trend limitations: Not sufficiently covered in the provided material beyond that general statement.

## 11. Applications (source-supported only)
Revolutionizing various industries; staying competitive, driving innovation, addressing emerging challenges in an interconnected world. Specific outcomes per pair as in Sec. 5.

## 12. Comparison
| Pair | Roles | Result (source) |
|---|---|---|
| IoT + Big Data | Devices generate → analyze streams | Efficiency, predictive maintenance, personalization |
| AI + Automation | ML/NLP + automation | Automate, decide, personalize |
| Cloud + Edge | On-demand + low-latency | Distribute, optimize performance/efficiency |
| Privacy + Ethics | Concerns + GDPR + awareness | Robust measures, ethical guidelines |
| Renewable + Sustainable | Generation + storage + grids + efficient tech | Sustainable, climate mitigation |

## 13. Important Exam Points
- Definition wording: intersection and integration.
- Sec. 1.1.1 holds three pairs; 1.1.2 privacy; 1.1.3 renewable.
- IoT definition: interconnected physical objects embedded with sensors and network connectivity.
- AI keywords: machine learning, natural language processing.
- Edge reason: increasing need for real-time processing and low-latency applications.
- GDPR expansion: General Data Protection Regulation.
- Closing line: identify/adapt to stay competitive, drive innovation.

## 14. Conclusion (short exam-ready)
Convergence of IoT/big data, AI/automation, cloud/edge, privacy/ethics, renewable/sustainable creates transformative opportunities and challenges demanding adaptation.

---

# Topic 4 — Unstructured Data (Sec. 1.2)

## 1. Introduction
Unstructured data does not have a predefined data model or organized structure, making it hard to fit into traditional relational databases or spreadsheets. Traditional analysis struggles with it; advanced techniques are needed. Harnessing it is increasingly important for insights and data-driven decisions.

## 2. Definition
> Unstructured data refers to data that does not have a predefined data model or organized structure... does not conform to a fixed schema or set of rules. Unlike structured data, which is organized into tables and follows a specific format.

## 3. Core Concept
Challenge = complexity + difficulty deriving insights. Four forms + four handling technology groups (see Sec. 4).

## 4. Architecture / Components / Fields
| Component | Description |
|---|---|
| Text | Documents, emails, social media posts, customer reviews, articles; natural language, unformatted text, mix of languages |
| Multimedia | Images, videos, audio recordings, presentations; no inherent structured info; not directly searchable/analyzable without processing |
| Web Data | HTML pages, web logs, web scraping outputs, web content; requires parsing and extraction |
| Sensor Data | Sensors, IoT devices, scientific instruments; measurements/readings/observations; lacks standardized format; needs preprocessing |
| NLP | Tokenization, sentiment analysis, named entity recognition, topic modeling, text classification |
| Image/Video Processing | Computer vision + deep learning; extract features, recognize objects, detect patterns, understand visual content |
| Text Mining + IR | Keyword extraction, entity extraction, document clustering, summarization + query-based retrieval of relevant documents |
| Data Lake + NoSQL | Data lakes = large repositories storing vast raw volumes; NoSQL = document databases or graph databases for efficient management |

## 5. Working (step-by-step)
1. Identify form (text / multimedia / web / sensor).
2. Note challenge (no schema, not fittable, not searchable, needs parsing/preprocessing).
3. Apply matching technique: NLP for text; vision/deep learning for multimedia; mining/retrieval for text queries; lake + NoSQL for storage/management.
4. Derive meaning/features/information.
5. Gain insights, make data-driven decisions, leverage hidden info.

## 6. Algorithm / Procedure
No formal algorithm in source. Procedure: Classify form → state complexity → apply listed technique with its sub-processes → store in lake/NoSQL → extract value.

## 7. Workflow / Architecture Diagram (ASCII with arrows, exam-reproducible)
```
[Text: docs/emails/posts/reviews/articles]
[Multimedia: images/videos/audio/presentations]
[Web: HTML/logs/scraping]  --> [CHALLENGE: No schema, not fittable, not searchable]
[Sensor: IoT/measurements]         |
                                   v
                 [NLP: tokenize/sentiment/NER/topic/classify]
                 [Vision + Deep Learning: features/objects/patterns]
                 [Mining: keyword/entity/cluster/summary + IR queries]
                 [Store: Data Lake (raw) + NoSQL (document/graph)]
                                   |
                                   v
                 [INSIGHTS + Data-driven Decisions]
```
### Diagram Explanation
Four forms enter the complexity barrier; four technique groups process and store them; output is meaning, features and retrievable information for decisions.

## 8. Example
Mixed-language customer reviews; images needing object recognition; HTML pages and web logs needing parsing; IoT measurements needing preprocessing.

## 9. Advantages (numbered)
1. Gain insights from hidden info in unstructured sources.
2. Make data-driven decisions.
3. Leverage valuable information otherwise unusable.

## 10. Disadvantages / Limitations (numbered)
1. Complexity and difficulty deriving insights.
2. Does not fit relational databases/spreadsheets.
3. Multimedia not directly searchable without processing.
4. Web data needs parsing/extraction.
5. Sensor data lacks standard format, needs preprocessing.
6. Traditional methods struggle.

## 11. Applications (source-supported only)
Source's general line: gain insights, make data-driven decisions, leverage hidden valuable information. Specific techniques applied to text, visual content, retrieval, storage.

## 12. Comparison
| Aspect | Structured | Unstructured |
|---|---|---|
| Model | Predefined, tables, fixed schema/format | No predefined model, no fixed schema/rules |
| Storage | Relational databases, spreadsheets | Data lakes (raw volumes) + NoSQL document/graph |
| Analysis | Traditional methods work | Needs NLP, vision/deep learning, mining/retrieval |
| Examples | Tables | Text, multimedia, web, sensor as above |

## 13. Important Exam Points
- Definition contrast wording (predefined model / fixed schema vs tables/specific format).
- Four forms with verbatim examples.
- NLP five items: tokenization, sentiment, NER, topic modeling, classification.
- Vision keywords: computer vision, deep learning, features/objects/patterns.
- Mining four + IR: keyword/entity/clustering/summarization + retrieve by query.
- Lake definition: large repositories of vast raw data. NoSQL: document or graph.

## 14. Conclusion (short exam-ready)
Unstructured text, multimedia, web and sensor data lack schema and need NLP, vision, mining/retrieval plus lake/NoSQL storage to unlock hidden value.

---

# Topic 5 — Industry Examples of Big Data (Sec. 1.3–1.3.6)

## 1. Introduction
Big data impacts industries by enabling insights, better decisions, operational efficiency. Ability to harness unstructured data is increasingly important. Virtually every sector benefits.

## 2. Definition
Source defines by use, not single sentence: successful application of collecting/analyzing multi-source large diverse data to improve decisions, efficiency, experience in each industry.

## 3. Core Concept
Each industry = collect multi-source data → analyze behavior/patterns → optimize operations/decisions/experience. Six industries with fixed sources and outcomes (see Sec. 4).

## 4. Architecture / Components / Fields
| Component | Description |
|---|---|
| Retail & E-commerce (1.3.1) | Sources: transaction records, customer reviews, website clickstreams, social media, demographic info. Analyze behavior, preferences, buying patterns. Outcomes: personalize marketing, optimize inventory, improve supply chain, enhance shopping experience |
| Healthcare & Life Sciences (1.3.2) | Sources: EHR, medical imaging, genomic data, wearables, real-time monitoring. Outcomes: accurate diagnoses, disease patterns, personalized treatment, outcomes + drug discovery, clinical trials, population health |
| Financial Services (1.3.3) | Actors: banks, insurance, investment. Inputs: transactional data, customer behavior, market trends, social sentiments. Outcomes: assess risk, detect fraud, improve experience, data-driven decisions, personalized products, predictive risk models |
| Manufacturing & Supply Chain (1.3.4) | IoT sensors in machinery, equipment, vehicles (real-time). Outcomes: optimize production, quality control, streamline supply; identify bottlenecks, predict maintenance, optimize inventory, just-in-time production |
| Energy & Utilities (1.3.5) | Smart meters, IoT devices, sensor networks (consumption, grid performance, equipment health, real-time). Outcomes: optimize production/distribution, monitor stability, efficiency; find wastage, reduce cost, predict failures, demand-response |
| Transportation & Logistics (1.3.6) | GPS, telematics, traffic sensors, weather forecasts (real-time). Outcomes: optimize routes, fleet, fuel, delivery + demand forecasting, supply optimization, predictive maintenance |

## 5. Working (step-by-step)
1. Collect industry-specific multi-source data (as per table).
2. Analyze behavior/patterns/performance.
3. Apply to optimization/personalization/prediction.
4. Improve experience, efficiency, decisions.

## 6. Algorithm / Procedure
No formal algorithm in source. Procedure per industry: Sources → Analysis target → Outcomes/keywords (memorize verbatim).

## 7. Workflow / Architecture Diagram (ASCII with arrows, exam-reproducible)
```
Retail: [Transactions|Reviews|Clickstreams|Social|Demographics] --> [Behavior/Preference/Patterns] --> [Personalize|Inventory|Supply|Experience]
Health: [EHR|Imaging|Genomic|Wearables|Monitoring] --> [Diagnosis/Patterns/Personalized] --> [Outcomes|Drugs|Trials|Population]
Finance:[Transactions|Behavior|Market|Sentiments] --> [Risk/Fraud/Decisions] --> [Personalized|Predictive Models]
Mfg:    [IoT Machinery/Equipment/Vehicles real-time] --> [Bottlenecks/Maintenance/Inventory] --> [Just-in-Time|Quality|Streamlined Supply]
Energy: [Smart Meters|IoT|Sensors real-time] --> [Consumption/Grid/Health] --> [Wastage/Cost/Failures|Demand-Response|Stability]
Transp: [GPS|Telematics|Traffic|Weather real-time] --> [Routes/Fleet/Fuel/Delivery] --> [Forecasting|Optimization|Maintenance]
```
### Diagram Explanation
Each line is an exam-reproducible 3-stage chain: fixed sources → analysis focus → fixed outcomes. Underline keywords: genomic, sentiments, just-in-time, demand-response, telematics.

## 8. Example
Retail clickstreams + reviews → personalized campaigns; Healthcare genomic + imaging → personalized treatment; Finance sentiments → fraud/risk; Manufacturing IoT → just-in-time; Energy smart meters → demand-response; Transport GPS + weather → route planning.

## 9. Advantages (numbered)
1. Understand behavior/preferences/patterns.
2. Personalize marketing/products/treatment.
3. Optimize inventory, supply, production, routes, energy.
4. Improve diagnoses, outcomes, experiences.
5. Predict maintenance/failures/demand/risks.
6. Reduce costs, wastage, fuel, downtime, congestion.

## 10. Disadvantages / Limitations (numbered)
Not listed industry-wise in source. Use general Topic 1 challenges (infrastructure, management, privacy/security, skills). Do not invent industry limitations.

## 11. Applications (source-supported only)
The six industries themselves are the applications. Additional detail under Topic 7.

## 12. Comparison
| Industry | Signature Sources | Signature Keywords |
|---|---|---|
| Retail | Transactions, reviews, clickstreams, social, demographics | Personalize, inventory, supply |
| Healthcare | EHR, imaging, genomic, wearables, monitoring | Diagnosis, personalized, drugs, population |
| Finance | Transactions, behavior, market, sentiments | Fraud, risk, personalized, predictive |
| Manufacturing | IoT machinery/equipment/vehicles | Bottlenecks, maintenance, just-in-time |
| Energy | Smart meters, IoT, sensors | Wastage, stability, demand-response |
| Transport | GPS, telematics, traffic, weather | Route, fleet, fuel, forecasting |

## 13. Important Exam Points
- Five sources per retail/healthcare; memorize lists verbatim.
- Finance actors: banks, insurance, investment firms.
- Manufacturing keyword: just-in-time production.
- Energy keyword: demand-response programs.
- Transport keyword: telematics systems.
- Healthcare keyword: genomic data, population health management.

## 14. Conclusion (short exam-ready)
Six industries show same pattern: multi-source real-time data → analysis → personalization, optimization, prediction and efficiency.

---

# Topic 6 — Web Analytics (Sec. 2)

## 1. Introduction
Web analytics tracks website usage and user behavior to understand engagement, optimize design, improve online presence and make data-driven decisions.

## 2. Definition
> Web analytics refers to the collection, measurement, analysis, and reporting of data related to website usage and user behavior. It involves tracking and analyzing website performance to understand visitor interactions, optimize website design, and improve overall online presence.

## 3. Core Concept
Four key components: Data Collection → Data Measurement → Data Analysis → Reporting and Visualization. Four values: Performance Optimization, Marketing Effectiveness, User Behavior Analysis, Conversion Optimization.

## 4. Architecture / Components / Fields
| Component | Description |
|---|---|
| Data Collection | Collect visitors, actions, interactions via tracking codes, cookies, log files. Data: page views, time per page, click-through rates, referral sources, geo, device |
| Data Measurement | Quantify to metrics: unique visitors, page views, bounce rates, conversion rates, avg session duration, goal completions. Shows engagement, performance, marketing effectiveness |
| Data Analysis | Uncover patterns, trends, correlations; understand behavior, popular content, marketing, performance. Techniques: segmentation, cohort analysis, funnel analysis, A/B testing, conversion attribution modeling |
| Reporting & Visualization | KPIs, graphs, charts, tables; customized dashboards, automated reporting; monitor progress, track trends, informed decisions |
| Value 1: Performance Optimization | Identify strengths/weaknesses; optimize design, UX, content; improve engagement, conversions, reduce bounce |
| Value 2: Marketing Effectiveness | Analyze referral sources, keywords, campaign performance; evaluate efforts, allocate to successful channels; measure ROI; data-driven decisions |
| Value 3: User Behavior Analysis | How users navigate, pages visited, actions taken; preferences, popular content, tailor marketing to needs |
| Value 4: Conversion Optimization | Analyze conversion process; find barriers/opportunities; track CTA, checkout, forms; optimize conversions and revenue |

## 5. Working (step-by-step)
1. Collect via codes/cookies/logs (views, time, click-through, referrals, geo, device).
2. Measure to metrics (visitors, views, bounce, conversion, session duration, goals).
3. Analyze (segmentation, cohort, funnel, A/B, attribution) for patterns/trends/correlations.
4. Report via KPI/graphs/dashboards/automated reports.
5. Optimize performance, marketing, behavior targeting, conversions.

## 6. Algorithm / Procedure
No formal algorithm in source. Procedure = 4-component pipeline + 4 values as above.

## 7. Workflow / Architecture Diagram (ASCII with arrows, exam-reproducible)
```
[COLLECT: tracking codes / cookies / log files]
  page views, time/page, click-through, referrals, geo, device
        |
        v
[MEASURE: unique visitors, page views, bounce, conversion, session duration, goals]
        |
        v
[ANALYZE: segmentation, cohort, funnel, A/B testing, attribution modeling]
  patterns / trends / correlations
        |
        v
[REPORT: KPIs, graphs/charts/tables, dashboards, automated reporting]
        |
        v
[OPTIMIZE: Performance | Marketing (ROI) | Behavior | Conversion (CTA/checkout/forms)]
```
### Diagram Explanation
Linear pipeline: raw interactions → quantified metrics → advanced analyses → visual reports → four optimization uses. Each stage's items must be listed verbatim.

## 8. Example
Referral/keyword/campaign data → allocate resources to most successful channels and measure ROI; CTA/checkout/form tracking → identify barriers → improve conversion rates and revenue.

## 9. Advantages (numbered)
1. Optimize design, UX, content; increase engagement and conversions; reduce bounce.
2. Evaluate marketing; allocate to best channels; measure ROI.
3. Understand navigation, popular content, preferences; tailor strategies.
4. Find conversion barriers/opportunities; optimize CTA/checkout/forms and revenue.

## 10. Disadvantages / Limitations (numbered)
Not sufficiently covered in the provided material as limitations of web analytics. Tool names for web analytics: Not sufficiently covered in the provided material.

## 11. Applications (source-supported only)
Performance optimization, marketing effectiveness, user behavior analysis, conversion optimization (as above).

## 12. Comparison
| Metric / Technique | Use (source) |
|---|---|
| Page views / unique visitors | Volume of engagement |
| Time per page / session duration | Depth of engagement |
| Bounce rate | Weakness signal |
| Conversion rate / goal completions | Success / revenue |
| Segmentation / cohort | Group-based patterns |
| Funnel analysis | Conversion-process barriers |
| A/B testing | Compare variants |
| Attribution modeling | Credit marketing channels |
| KPI / dashboard | Monitor, track trends |

## 13. Important Exam Points
- Definition four verbs: collection, measurement, analysis, reporting.
- Collection methods: tracking codes, cookies, log files.
- Six metrics + advanced five techniques (segmentation, cohort, funnel, A/B, attribution).
- Report items: KPIs, graphs/charts/tables, customized dashboards, automated reporting.
- Four values with keywords: bounce, ROI, CTA/checkout/forms.

## 14. Conclusion (short exam-ready)
Web analytics collects/measures/analyzes/reports usage data through metrics and advanced analyses to optimize performance, marketing, behavior understanding and conversions.

---

# Topic 7 — Big Data Applications (Sec. 2.1–2.1.4)

## 1. Introduction
Big data applications encompass wide uses across industries. Source lists prominent applications; they are a fraction and will expand as technology advances and more data is generated.

## 2. Definition
Source defines by enumeration: personalized marketing, fraud/security, healthcare, smart cities, supply chain, financial risk, energy/sustainability, sentiment/social, predictive maintenance, scientific research.

## 3. Core Concept
Each application = analyze large/real-time volumes → patterns/anomalies → personalize, detect/prevent, optimize, predict, discover.

## 4. Architecture / Components / Fields
| Component | Description |
|---|---|
| Personalized Marketing & CX | Insights into behavior, preferences, buying patterns → personalize campaigns, targeted ads, recommendations, enhance experiences |
| Fraud Detection & Security | Patterns/anomalies in large real-time volumes → detect/prevent fraud in transactions, insurance, cybersecurity; improve security, protect sensitive info |
| Healthcare Analytics | Patient data, EHR, imaging, genomic → diagnosis accuracy, personalized treatment, resource allocation, medical research |
| Smart Cities & Urban Planning (2.1.1) | Transport patterns, energy consumption, waste management, citizen sentiment → optimize infrastructure, reduce congestion, enhance safety, quality of life |
| Supply Chain Optimization (2.1.2a) | Inventory levels, demand patterns, supplier performance, logistics → efficient inventory, demand forecasting, route optimization, real-time monitoring |
| Financial Analysis & Risk (2.1.2b) | Market trends, customer data, large financial volumes → investment decisions, risk ID, fraud detection, regulatory compliance |
| Energy & Sustainability (2.1.3a) | Monitor usage → find inefficiencies → optimize consumption, manage grids, optimize renewables, conservation |
| Sentiment & Social Monitoring (2.1.3b) | Social platforms, user-generated content, sentiment → reputation management, market research, sentiment analysis, marketing strategies |
| Manufacturing & Predictive Maintenance (2.1.4a) | Sensor data, equipment performance → predict failures in advance → optimize schedules, reduce downtime, efficiency |
| Scientific Research (2.1.4b) | Research data, simulations, experiments → patterns, discoveries → genomics, climate science, astronomy, particle physics |

## 5. Working (step-by-step)
1. Gather domain volumes (transactions, EHR, sensors, social, research data).
2. Analyze in large volumes / real-time for patterns/anomalies.
3. Apply: personalize, detect/prevent, diagnose, plan, forecast, optimize, infer.
4. Improve decisions, safety, efficiency, compliance, discovery.

## 6. Algorithm / Procedure
No formal algorithm in source. Procedure per application: Inputs → Analysis mechanism → Outputs (table above).

## 7. Workflow / Architecture Diagram (ASCII with arrows, exam-reproducible)
```
[Behavior/Transactions/Social] --> [Patterns/Anomalies real-time] --> [Personalize Ads/Recommend + Detect Fraud/Protect]
[Patient/EHR/Imaging/Genomic] --> [Diagnosis/Personalized/Allocation] --> [Outcomes + Research]
[Transport/Energy/Waste/Sentiment] --> [Urban Analysis] --> [Infrastructure/Congestion/Safety/QoL]
[Inventory/Demand/Supplier/Logistics] --> [Forecast/Route/Monitor] --> [Efficient Supply Chain]
[Market/Customer/Financial Volumes] --> [Risk/Investment/Fraud] --> [Decisions + Compliance]
[Usage/Grids/Renewables] --> [Inefficiency Hunt] --> [Conservation + Optimized Generation]
[Sensor/Equipment] --> [Advance Failure ID] --> [Schedule Optimize, Less Downtime]
[Research/Simulations/Experiments] --> [Pattern Discovery] --> [Genomics/Climate/Astronomy/Physics]
```
### Diagram Explanation
Each chain preserves source inputs → mechanism → outcomes. For 15 marks, expand any 4–5 chains fully with verbatim items.

## 8. Example
Targeted ads + recommendations; real-time fraud in transactions/insurance/cybersecurity; personalized treatment; congestion reduction; route optimization + real-time supply monitoring; renewables optimization; advance equipment-failure ID; genomics/climate/astronomy/physics discoveries.

## 9. Advantages (numbered)
1. Personalize campaigns, ads, products, treatment.
2. Detect/prevent fraud, improve security.
3. Improve diagnosis accuracy and resource allocation.
4. Optimize infrastructure, supply, energy, manufacturing.
5. Forecast demand, manage risk, ensure compliance.
6. Reduce downtime, congestion, inefficiencies.
7. Accelerate research and discoveries.

## 10. Disadvantages / Limitations (numbered)
Not listed application-wise in source. Use general challenges (Topic 1, Sec. 10). Do not invent.

## 11. Applications (source-supported only)
The ten items above are the applications. Note additions vs Topic 5: resource allocation (healthcare), regulatory compliance + investment decisions (finance), four science fields.

## 12. Comparison
Only when meaningful: Topic 5 (industry examples) vs Topic 7 (applications) overlap but Topic 7 adds resource allocation, compliance/investment, renewables/conservation, four science fields. Otherwise no separate comparison table needed.

## 13. Important Exam Points
- Must memorize four science fields: genomics, climate science, astronomy, particle physics.
- Finance adds: investment decisions + regulatory compliance (beyond Topic 5).
- Healthcare adds: resource allocation.
- Fraud triad: financial transactions, insurance claims, cybersecurity.
- Smart-city quad: transportation, energy, waste, citizen sentiment.
- Supply-chain quad: inventory, demand, supplier, logistics.

## 14. Conclusion (short exam-ready)
Ten prominent applications show one logic: large/real-time analysis → personalization, protection, optimization, prediction and discovery, with more to come.

---

# Topic 8 — Big Data Technologies (Sec. 2.3–2.3.10) [SYLLABUS]

## 1. Introduction
Big data technologies are wide tools, frameworks, platforms designed to handle and process large volumes effectively. Field evolves; new technologies emerge for specific challenges and advanced processing. Ten key technologies listed.

## 2. Definition
Source defines each technology by purpose + components/examples (see Sec. 4). Overall: tools/frameworks/platforms for effective large-volume handling, processing, analysis.

## 3. Core Concept
Distributed storage/processing (Hadoop, Spark), flexible scale storage (NoSQL, warehousing), real-time streams, ML/AI models, visual exploration, cloud managed infra, ETL preparation, governance/security.

## 4. Architecture / Components / Fields
| Component | Description |
|---|---|
| Hadoop (2.3.1) | Apache open-source; distributed processing + storage across clusters; HDFS for distributed storage + MapReduce for parallel processing; structured + unstructured |
| Spark (2.3.2) | Apache open-source; speed + versatility; in-memory processing; real-time streaming, ML, graph, batch; languages Scala, Java, Python, R |
| NoSQL (2.3.3) | Not Only SQL; unstructured + semi-structured at scale; flexible schemas, horizontal scalability, high availability. E.g., MongoDB, Cassandra, Redis, HBase |
| Data Warehousing (2.3.4) | Efficient storage + querying for large datasets; aggregate multi-source for BI/reporting. E.g., Amazon Redshift, Google BigQuery, Apache Hive |
| Stream Processing (2.3.5) | Real-time processing of streaming sources: sensor data, social feeds, log files. E.g., Apache Kafka, Apache Flink, Apache Storm; real-time ingestion, processing, event-driven analytics |
| ML and AI (2.3.6) | Build/deploy ML models at scale. E.g., TensorFlow, scikit-learn, PyTorch; predictive analytics, anomaly detection, NLP, advanced analysis |
| Data Visualization (2.3.7) | Present/explore insights visually. E.g., Tableau, Power BI, D3.js; interactive dashboards, charts, graphs; understand patterns/trends |
| Cloud Computing (2.3.8) | Scalable infra/services. E.g., AWS, Azure, GCP; managed: Amazon EMR, Azure HDInsight, Google Dataproc; simplify deployment/management |
| Data Integration and ETL (2.3.9) | Extract, Transform, Load; movement/transformation across systems/sources. E.g., Apache NiFi, Talend, Informatica; ingestion, cleansing, transformation for analysis |
| Data Governance and Security (2.3.10) | Governance, privacy, security: encryption, access controls, masking, anonymization, auditing; compliance + protect sensitive data |

## 5. Working (step-by-step)
1. Store/process distributed volumes via Hadoop (HDFS + MapReduce) / Spark (in-memory).
2. Store flexible-scale data in NoSQL / warehouses for BI.
3. Ingest/process streams real-time via Kafka/Flink/Storm with event-driven analytics.
4. Build/deploy ML/AI models (TensorFlow/sklearn/PyTorch) for prediction/anomaly/NLP.
5. Visualize via Tableau/Power BI/D3.js dashboards/charts.
6. Run on cloud (AWS/Azure/GCP + EMR/HDInsight/Dataproc).
7. Prepare data via ETL (NiFi/Talend/Informatica): ingest, cleanse, transform.
8. Govern/protect via encryption/access/masking/anonymization/auditing.

## 6. Algorithm / Procedure
No formal algorithm in source. Procedure = ordered stack above: Store/Process → Flexible Store → Stream → Model → Visualize → Cloud-host → ETL-prepare → Govern.

## 7. Workflow / Architecture Diagram (ASCII with arrows, exam-reproducible)
```
[Sources: Sensors/Social/Logs/DBs]
        |
        v
[INGEST + PREPARE: ETL NiFi/Talend/Informatica (cleanse/transform)]
        |
        v
[STORE: HDFS / NoSQL Mongo-Cassandra-Redis-HBase / Warehouse Redshift-BigQuery-Hive]
        |
   +----+----+
   |         |
[Batch: MapReduce]  [Speed: Spark in-memory Scala/Java/Python/R]
   |         |
[Streams real-time: Kafka/Flink/Storm (event-driven)]
        |
        v
[ANALYZE: ML/AI TensorFlow/sklearn/PyTorch (predict/anomaly/NLP)]
        |
        v
[VISUALIZE: Tableau/PowerBI/D3 (dashboards/charts/graphs)]
        |
  [CLOUD: AWS-EMR / Azure-HDInsight / GCP-Dataproc]
  [GOVERN: encrypt/access/mask/anonymize/audit -> compliance]
```
### Diagram Explanation
Bottom-to-top exam chain: ETL prepares → distributed/NoSQL/warehouse stores → batch/speed/stream engines process → ML analyzes → visualization presents, all on managed cloud under governance controls.

## 8. Example
Hadoop HDFS + MapReduce on clusters; Spark streaming/ML/graph/batch in Scala/Java/Python/R; MongoDB/Cassandra/Redis/HBase; Redshift/BigQuery/Hive for BI; Kafka/Flink/Storm on sensor/social/log streams; TensorFlow/sklearn/PyTorch; Tableau/Power BI/D3.js; AWS-EMR, Azure-HDInsight, GCP-Dataproc; NiFi/Talend/Informatica; encryption/masking/anonymization/auditing.

## 9. Advantages (numbered)
1. Handle/process large volumes effectively.
2. Distributed storage + parallel/in-memory speed.
3. Flexible schemas, horizontal scale, high availability.
4. Efficient storage/querying for BI/reporting.
5. Real-time ingestion and event-driven analytics.
6. At-scale prediction, anomaly detection, NLP.
7. Visual understanding of patterns/trends.
8. Scalable managed cloud, simplified deployment.
9. Clean analysis-ready data via ETL.
10. Compliance and sensitive-data protection.

## 10. Disadvantages / Limitations (numbered)
Not listed technology-wise in source. Use general challenges: scalable infra, robust management, privacy/security, skilled professionals, evolving field needing new tech. Do not invent per-tool drawbacks.

## 11. Applications (source-supported only)
Structured + unstructured processing; streaming/ML/graph/batch; BI/reporting; sensor/social/log event analytics; predictive/anomaly/NLP; dashboards; managed cloud big-data; ETL preparation; regulated sensitive-data handling.

## 12. Comparison
| Tech | Purpose | Source Examples |
|---|---|---|
| Hadoop | Distributed store + process | HDFS, MapReduce |
| Spark | In-memory speed | Scala, Java, Python, R |
| NoSQL | Flexible scale | MongoDB, Cassandra, Redis, HBase |
| Warehouse | Aggregate for BI | Redshift, BigQuery, Hive |
| Stream | Real-time events | Kafka, Flink, Storm |
| ML/AI | Models at scale | TensorFlow, scikit-learn, PyTorch |
| Visual | Dashboards | Tableau, Power BI, D3.js |
| Cloud | Managed infra | EMR, HDInsight, Dataproc |
| ETL | Cleanse/prepare | NiFi, Talend, Informatica |
| Governance | Protect/comply | Encrypt, access, mask, anonymize, audit |

Cloud mapping must memorize: AWS–EMR, Azure–HDInsight, GCP–Dataproc.

## 13. Important Exam Points
- Hadoop = HDFS (storage) + MapReduce (parallel); structured + unstructured.
- Spark = in-memory; four workloads: streaming, ML, graph, batch; four languages.
- NoSQL expansion: Not Only SQL; three properties: flexible schemas, horizontal scalability, high availability; four examples.
- Warehouse three + purpose: aggregate for BI/reporting.
- Stream three + three source types: sensor, social feeds, log files.
- ML three + three tasks: predictive, anomaly, NLP.
- Visual three + three outputs: dashboards, charts, graphs.
- ETL expansion: Extract, Transform, Load.
- Governance five: encryption, access controls, masking, anonymization, auditing.

## 14. Conclusion (short exam-ready)
Ten technologies form the ecosystem: distributed/speed storage-processing, flexible warehouses, real-time streams, at-scale ML, visual dashboards on managed cloud with ETL preparation and governance protection.

---

# Topic 9 — Introduction to Hadoop and Hadoop Ecosystem (Sec. 3–3.9)

## 1. Introduction
Hadoop is an open-source framework providing distributed storage and processing for big data. Initially developed by Doug Cutting and Mike Cafarella in 2005, inspired by Google's MapReduce and Google File System (GFS) papers. Designed for large structured + unstructured volumes across clusters of commodity hardware. Popular for scalability, fault-tolerance, cost-effectiveness. Ecosystem extends functionality and keeps evolving.

## 2. Definition
> Hadoop = open-source distributed storage + processing system for big data across commodity-hardware clusters. Core = HDFS + MapReduce + YARN + Common; extended by Hive, Pig, HBase, Spark, Kafka.

## 3. Core Concept
Fault-tolerant distributed storage (replication), parallel processing (map filter-transform, reduce aggregate), shared resource management (concurrent engines), plus SQL-like, scripting, NoSQL, in-memory and streaming extensions.

## 4. Architecture / Components / Fields
| Component | Description |
|---|---|
| HDFS (3.1) | Hadoop Distributed File System; high-throughput access across machines; fault-tolerant via replication across nodes; optimized for large files + streaming data |
| MapReduce (3.2) | Programming model + processing engine; parallelizable algorithms across cluster; Map phase: filter + transform; Reduce phase: aggregate processed data |
| YARN (3.3) | Yet Another Resource Negotiator; resource management layer; manages resources + schedules tasks; runs MapReduce, Spark, Flink concurrently → versatile, efficient |
| Hadoop Common (3.4) | Libraries + utilities used by other components; Java libraries + configuration files to run Hadoop |
| Hive (3.5) | Data warehouse infra on Hadoop; query/analyze with SQL-like HiveQL; familiar for SQL users |
| Pig (3.6) | High-level data-flow scripting language; complex transformations; abstracts MapReduce implementation |
| HBase (3.7) | Distributed column-oriented NoSQL on Hadoop; real-time read/write on large datasets; scalable, fault-tolerant |
| Spark (3.8) | Fast general-purpose processing, integrable with Hadoop; in-memory; iterative algorithms + interactive analysis |
| Kafka (3.9) | Distributed streaming platform; publish/subscribe streams of records; scalable, fault-tolerant real-time feeds/events |

## 5. Working (step-by-step)
1. Store data in HDFS with replication across nodes.
2. YARN manages resources and schedules tasks.
3. Map phase filters/transforms splits in parallel.
4. Reduce phase aggregates processed data.
5. Use Hive (HiveQL) / Pig (scripts) / HBase (real-time R/W) / Spark (in-memory iterative) / Kafka (pub/sub streams) as needed on same cluster.

## 6. Algorithm / Procedure
No formal algorithm in source. MapReduce procedure: Map (filter + transform, parallel) → Reduce (aggregate). Ecosystem procedure: choose interface by need (HiveQL for SQL users, Pig for complex flows, HBase for real-time NoSQL, Spark for iterative/interactive, Kafka for streams).

## 7. Workflow / Architecture Diagram (ASCII with arrows, exam-reproducible)
```
[Commodity Hardware Cluster]
        |
[Common: Java libs + Config] --> supports all
        |
[HDFS: Store large files/streaming, Replicate N1->N2->N3 (fault-tolerant)]
        |
[YARN: Manage Resources + Schedule (MapReduce | Spark | Flink concurrent)]
        |
[Map: Filter + Transform (parallel splits)] --> [Reduce: Aggregate] --> [Result]
        |
[ECOSYSTEM on HDFS+YARN:]
  Hive (HiveQL SQL-like) | Pig (data-flow scripts, hides MapReduce)
  HBase (column NoSQL, real-time R/W) | Spark (in-memory iterative/interactive)
  Kafka (pub/sub streaming, fault-tolerant)
```
### Diagram Explanation
Common underpins; HDFS stores/replicates; YARN schedules concurrent engines; Map→Reduce processes; five ecosystem tools reuse the same storage/resource base for warehouse, scripting, NoSQL, speed and streaming needs.

## 8. Example
Large files + streaming data in HDFS; Map filtering/transforming then Reduce aggregating; YARN running MapReduce + Spark + Flink together; HiveQL queries; Pig transformation scripts; HBase real-time access; Spark iterative analysis; Kafka record streams.

## 9. Advantages (numbered)
Source closing: 1. Scalability. 2. Fault-tolerance (replication). 3. Cost-effectiveness (commodity hardware). Plus: 4. High-throughput access. 5. Large-file/streaming optimization. 6. Concurrent multi-engine versatility/efficiency. 7. Familiar SQL via HiveQL. 8. Simplified MapReduce via Pig. 9. Real-time scalable NoSQL. 10. In-memory iterative speed. 11. Scalable streaming.

## 10. Disadvantages / Limitations (numbered)
Hadoop-specific limitations: Not sufficiently covered in the provided material. Use only general big-data challenges (Topic 1, Sec. 10). Do not invent.

## 11. Applications (source-supported only)
Processing/analyzing large structured + unstructured data; large-file/streaming processing; parallelizable algorithms; concurrent multi-engine clusters; warehouse SQL queries; complex transformations; real-time NoSQL access; iterative/interactive analysis; real-time feeds/events.

## 12. Comparison
| Tool | Type / Language | Use / Keyword |
|---|---|---|
| HDFS | Distributed FS | Store, replicate, large/streaming |
| MapReduce | Model + engine | Map filter-transform → Reduce aggregate |
| YARN | Resource negotiator | Manage + schedule, concurrent engines |
| Common | Libs + config | Java + config |
| Hive | Warehouse + HiveQL | SQL-like, familiar |
| Pig | Data-flow scripting | Complex transforms, abstracts MapReduce |
| HBase | Column NoSQL | Real-time R/W, scalable/fault-tolerant |
| Spark | In-memory framework | Iterative + interactive, integrable |
| Kafka | Streaming pub/sub | Records, real-time, scalable/fault-tolerant |

## 13. Important Exam Points
- History: Doug Cutting + Mike Cafarella, 2005, MapReduce + GFS papers, commodity hardware.
- YARN expansion: Yet Another Resource Negotiator; concurrent trio: MapReduce, Spark, Flink.
- Map = filter + transform; Reduce = aggregate.
- Common = Java libraries + configuration files.
- HiveQL spelling; Pig abstracts implementation; HBase column-oriented; Spark in-memory iterative/interactive; Kafka publish/subscribe records.
- Closing trio: scalable, fault-tolerant, cost-effective.

## 14. Conclusion (short exam-ready)
HDFS stores/replicates, MapReduce maps/reduces, YARN shares resources, Common supports, with Hive/Pig/HBase/Spark/Kafka extending to SQL, scripting, NoSQL, speed and streaming.

---

# Topic 10 — Cloud Computing and Big Data (Sec. 4)

## 1. Introduction
Cloud and big data are closely intertwined with significant mutual impact. Cloud gives scalable/flexible infrastructure for storing, processing, analyzing big data; big-data tech leverages massive cloud-generated data.

## 2. Definition
Source defines by relationship: cloud = scalable/flexible/on-demand infra without limits; big data = efficient large-dataset processing on that infra via Hadoop/Spark/Flink, analytics and ML services.

## 3. Core Concept
Five relationship points: Storage/Scalability, Processing Power, Elasticity/Cost, Integration/Analytics, ML/AI.

## 4. Architecture / Components / Fields
| Component | Description |
|---|---|
| Storage & Scalability | AWS, Azure, GCP; Amazon S3, Azure Blob Storage, Google Cloud Storage; virtually unlimited, easily scaled; store/access without infra limits |
| Processing Power | Substantial compute on-demand; Hadoop, Spark, Flink on cloud; distributed capabilities for big-data workloads; high-performance resources |
| Elasticity & Cost | Scale up/down with demand; valuable as volume/requirements vary; pay-as-you-go, pay for consumed resources; no upfront infra; cost-effective, easily adjusted |
| Integration & Analytics | Unified ingest/prepare/analyze; sources: databases, IoT devices, external APIs; distributed frameworks; AWS Athena, Azure Synapse Analytics, Google Big Query (source: Big Query); query without managing infra |
| ML & AI | AWS SageMaker, Azure Machine Learning, Google Cloud AI Platform; build/train with large datasets, deploy at scale, predict on incoming data; efficient via cloud compute/scale |

## 5. Working (step-by-step)
1. Store large volumes in S3/Blob/GCS without limits.
2. Process with cloud-deployed Hadoop/Spark/Flink distributed compute.
3. Scale up/down with demand on pay-as-you-go.
4. Ingest from DBs/IoT/APIs into unified platform; prepare/analyze; query via Athena/Synapse/BigQuery.
5. Build/train/deploy ML models via SageMaker/Azure ML/Cloud AI Platform; predict on incoming data.

## 6. Algorithm / Procedure
No formal algorithm in source. Procedure = five-point sequence above.

## 7. Workflow / Architecture Diagram (ASCII with arrows, exam-reproducible)
```
[Sources: Databases | IoT Devices | External APIs]
        |
        v
[STORE: S3 / Blob Storage / Google Cloud Storage (unlimited, scalable)]
        |
        v
[PROCESS: Hadoop / Spark / Flink on Cloud (distributed, on-demand HPC)]
        |
        v
[ANALYZE: Athena / Synapse Analytics / Big Query (no infra to manage)]
        |
        v
[LEARN: SageMaker / Azure ML / Cloud AI Platform (train/deploy/predict)]
        |
  [ELASTICITY: Scale up/down + Pay-as-you-go, no upfront]
```
### Diagram Explanation
Sources → unlimited cloud store → distributed processing → serverless-style querying → at-scale ML, with elasticity/cost control wrapping all stages.

## 8. Example
S3/Blob/GCS for unlimited store; Hadoop/Spark/Flink on cloud; Athena/Synapse/BigQuery queries; SageMaker/Azure ML/Cloud AI Platform training and prediction on incoming data.

## 9. Advantages (numbered)
1. Virtually unlimited scalable storage.
2. On-demand high-performance compute.
3. Elasticity with demand variation.
4. Pay-as-you-go, no upfront, cost-effective.
5. Unified integration/preparation/analysis.
6. Powerful querying without managing infra.
7. Efficient at-scale ML training/deployment/prediction.

## 10. Disadvantages / Limitations (numbered)
Not listed for cloud-big data in source. Use general challenges only. Do not invent.

## 11. Applications (source-supported only)
Big-data storage/processing/analysis in cloud; varying-volume workloads; multi-source integration; large-dataset querying; large-dataset model training/deployment/prediction.

## 12. Comparison
| Type | AWS | Azure | GCP |
|---|---|---|---|
| Storage | S3 | Blob Storage | Cloud Storage |
| Managed big data | EMR | HDInsight | Dataproc |
| Analytics | Athena | Synapse Analytics | Big Query |
| ML | SageMaker | Machine Learning | AI Platform |

## 13. Important Exam Points
- Intertwined phrasing; cloud without infrastructure limitations.
- Storage trio exact names; processing trio Hadoop/Spark/Flink.
- Elasticity + pay-as-you-go + no upfront.
- Ingest trio: databases, IoT devices, external APIs.
- Analytics trio + ML trio exact names; memorize cloud mapping table.

## 14. Conclusion (short exam-ready)
Cloud provides unlimited, elastic, pay-as-you-go store/process/query/learn infra that makes big-data workloads efficient and cost-effective.

---

# Topic 11 — Mobile Business Intelligence / Mobile BI (Sec. 4.1)

## 1. Introduction
Mobile BI delivers BI tools, analytics and insights to mobile devices (smartphones, tablets) for on-the-go access, analysis, reporting and decisions. It leverages touch interfaces, location services, real-time data access for timely relevant information.

## 2. Definition
> Mobile Business Intelligence refers to delivery of business intelligence tools, analytics, and insights to mobile devices such as smartphones and tablets, enabling access/analysis/reports/decisions while on the go with touch, location, real-time capabilities.

## 3. Core Concept
Eight aspects/benefits (see Sec. 4). Reduces dependency on static/delayed reports; enables faster data-driven agile action.

## 4. Architecture / Components / Fields
| Component | Description |
|---|---|
| 1. Data Accessibility | Access anytime, anywhere; real-time / near real-time on mobile; decide on go without desktop/office tie |
| 2. Interactive Data Visualization | Interactive, visually appealing charts, graphs, dashboards optimized for mobile; touch gestures, zooming, filtering; deeper trends/performance insights |
| 3. Collaboration & Sharing | Share reports, dashboards, analytics with colleagues; collaborative decisions; right info to right stakeholders |
| 4. Alerts & Notifications | Personalized alerts on thresholds/events; proactive critical-metric/anomaly notices; immediate action on change |
| 5. Location Intelligence | Location-based services; context-aware insights; location-specific data, spatial analysis, maps; location-based/geographic decisions |
| 6. Offline Capabilities | Access/interact without internet; uninterrupted critical info despite connectivity limits |
| 7. Security & Data Governance | Authentication, encryption, access controls; IT policies, regulatory compliance; prioritize security |
| 8. Enhanced Productivity | Faster data-driven decisions; agility; less static/delayed dependence; prompt response to challenges/opportunities |

## 5. Working (step-by-step)
1. Access real-time data anytime/anywhere on mobile.
2. Explore via touch/zoom/filter charts/graphs/dashboards.
3. Share with colleagues/stakeholders.
4. Receive threshold/event alerts; act immediately.
5. Use location/maps/spatial analysis for geographic decisions.
6. Continue offline when disconnected.
7. Enforce auth/encryption/access + governance/compliance.
8. Decide faster and respond promptly.

## 6. Algorithm / Procedure
No formal algorithm in source. Procedure = eight aspects in source order.

## 7. Workflow / Architecture Diagram (ASCII with arrows, exam-reproducible)
```
[Backend BI / Real-time Data]
        |
        v
[MOBILE APP: Smartphone/Tablet]
  Access (anytime/anywhere) -> Visualize (charts/graphs/dashboards, touch/zoom/filter)
  -> Share (colleagues/stakeholders) -> Alert (thresholds/events)
  -> Locate (services/maps/spatial) -> Offline (no internet OK)
  -> Secure (auth/encrypt/access + governance) -> Productive (fast/agile)
        |
        v
[Decision-maker On The Go: Timely Action]
```
### Diagram Explanation
Backend feeds mobile app offering eight capabilities in order; outcome is timely, collaborative, location-aware decisions independent of office/connectivity.

## 8. Example
Touch/zoom/filter dashboards; shared reports; threshold anomaly alerts; maps/spatial analysis; offline access; authentication/encryption/access controls.

## 9. Advantages (numbered)
The eight aspects are the advantages (accessibility, visualization, collaboration, alerts, location, offline, security/governance, productivity).

## 10. Disadvantages / Limitations (numbered)
Not listed for Mobile BI in source. Implied need: mobile-screen optimization, security/governance enforcement. Do not invent drawbacks.

## 11. Applications (source-supported only)
On-the-go decisions; business trend/performance analysis; collaborative decision-making; critical-metric monitoring; location-based/geographic decisions; uninterrupted field access.

## 12. Comparison
No meaningful comparison table in source for Mobile BI. Contrast to remember: static/delayed desktop reports vs real-time/interactive mobile insights (source phrasing: reduces dependency on static reports or delayed information).

## 13. Important Exam Points
- Devices: smartphones, tablets. Leverages: touch, location, real-time.
- Eight headings in order; visualization items: charts, graphs, dashboards; gestures: touch, zooming, filtering.
- Alerts trigger: predefined thresholds or events.
- Security triple: authentication, encryption, access controls + IT governance/compliance.
- Productivity phrase: reduces dependency on static reports or delayed information.

## 14. Conclusion (short exam-ready)
Mobile BI puts accessible, visual, shareable, alerting, location-aware, offline-capable, secure BI in hand for faster on-the-go data-driven decisions.

---

# Topic 12 — Crowdsourcing Analytics (Sec. 5–5.1.2) [SYLLABUS]

## 1. Introduction
Crowdsourcing analytics gathers data, insights and analysis from a large group via open call / online platform, leveraging collective intelligence/expertise of a diverse crowd to solve complex problems, make predictions, generate insights.

## 2. Definition
> Crowdsourcing analytics refers to practice of gathering data, insights, and analysis from a large group of individuals/contributors, often through open call or online platform, leveraging collective intelligence and expertise of diverse crowd to solve problems, predict, generate insights.

## 3. Core Concept
Crowd = experts, enthusiasts, general public via online platforms, social media, specialized communities. Contributions = experiences, opinions, research findings, labeling/categorizing tasks. Processing = statistical analysis, machine learning, NLP or other computational methods per problem/data.

## 4. Architecture / Components / Fields
| Component | Description |
|---|---|
| 1. Problem Definition | Define problem/question: challenges, ideas, research, data analysis |
| 2. Crowd Engagement | Invite diverse backgrounds (experts, enthusiasts, public) via platforms/social/communities |
| 3. Data Collection | Contribute experiences, opinions, findings, labeling/categorizing tasks |
| 4. Data Aggregation | Aggregate + curate; organize, categorize, clean for quality/relevance |
| 5. Analysis & Processing | Stats, ML, NLP, computational methods per problem/data |
| 6. Insights & Results | Informed decisions, new perspectives, patterns/trends, hypothesis validation, complex solutions |
| 7. Validation & Evaluation | Check accuracy, reliability, usefulness via expert review, peer validation, benchmark comparison |
| 8. Communication & Feedback | Communicate to participants/stakeholders/public; encourage feedback/discussion; learning community; refine future initiatives |

## 5. Working (step-by-step)
Eight steps in source order as in table above (Problem → Engagement → Collection → Aggregation → Analysis → Insights → Validation → Communication/Feedback).

## 6. Algorithm / Procedure
No formal algorithm in source. Procedure = eight-step crowdsourcing pipeline. Validation via expert/peer/benchmark; refinement via feedback loop.

## 7. Workflow / Architecture Diagram (ASCII with arrows, exam-reproducible)
```
[PROBLEM: challenges/ideas/research/data]
        |
        v
[CROWD: experts/enthusiasts/public via platforms/social/communities]
        |
        v
[COLLECT: experiences/opinions/findings/labeling/categorizing]
        |
        v
[AGGREGATE: organize/categorize/clean/curate]
        |
        v
[ANALYZE: statistics / ML / NLP / computational]
        |
        v
[INSIGHTS: decisions/perspectives/patterns/hypotheses/solutions]
        |
        v
[VALIDATE: expert review / peer validation / benchmark]
        |
        v
[COMMUNICATE + FEEDBACK -> refine future]
```
### Diagram Explanation
Linear eight-stage pipeline with curation before analysis and validation after insights, closing in a feedback learning loop for future initiatives.

## 8. Example
Open call for ideas/research/data; labeling/categorizing tasks; experiences/opinions/findings contributions; stats/ML/NLP processing; expert/peer/benchmark validation.

## 9. Advantages (numbered)
Benefits (5.1.1), six:
1. Diverse perspectives (viewpoints, experiences, expertise).
2. Scalability and efficiency (simultaneous large engagement, faster collect/analyze/solve vs traditional).
3. Cost-effectiveness (broader pool vs in-house/external experts).
4. Innovation and creativity (out-of-box, new ideas).
5. Rapid iteration (multiple solutions, faster solving/innovation).
6. Engagement and community building (relationships, long-term collaboration).

## 10. Disadvantages / Limitations (numbered)
Challenges (5.1.2), four:
1. Quality control (large diverse crowd; needs validation/QA mechanisms).
2. Bias and noise (background/expertise diversity; needs careful analysis/validation).
3. Intellectual property and privacy (rights, privacy, confidentiality in collection/processing).
4. Motivation and incentives (sustain participation; needs incentives/recognition/rewards).

## 11. Applications (source-supported only)
Solving specific challenges, generating new ideas, conducting research, analyzing data; predictions; informed decisions; patterns/trends; hypothesis validation; complex problem-solving.

## 12. Comparison
| Aspect | Benefit | Challenge (mirror) |
|---|---|---|
| Diversity | Diverse perspectives | Bias/noise |
| Scale | Simultaneous, faster | Quality control at scale |
| Cost | Cheaper than in-house | Needs incentives/recognition |
| Creativity | New ideas, rapid iteration | IP/privacy handling |
| Community | Engagement, collaboration | Sustain motivation |

## 13. Important Exam Points
- Crowd trio + channels: experts/enthusiasts/public; platforms/social/communities.
- Contribution quad: experiences, opinions, findings, labeling/categorizing.
- Processing trio: statistical analysis, machine learning, natural language processing.
- Aggregation verbs: organizing, categorizing, cleaning (quality/relevance).
- Validation trio: expert review, peer validation, benchmark comparison.
- Six benefits + four challenges verbatim; counts matter (6 vs 4).

## 14. Conclusion (short exam-ready)
Crowdsourcing moves problem → diverse crowd → collected/curated data → stats/ML/NLP → validated insights → shared/feedback, gaining diversity/scale/cost/creativity with quality/bias/IP/motivation controls.

---

# Topic 13 — Inter and Trans Firewall Analytics (Sec. 5.2–5.2.3) [SYLLABUS: source term preserved]

## 1. Introduction
Note: syllabus says "Internet and Firewall Analytics"; source heading is "INTER AND TRANS FIREWALL ANALYTICS" — use source term. It is analysis/monitoring of network traffic and security events between/across multiple firewalls in organizational infrastructure to understand behavior, detect threats, ensure security.

## 2. Definition
> Inter and trans firewall analytics refers to analysis and monitoring of network traffic and security events occurring between or across multiple firewalls, by collecting/analyzing multi-firewall data to gain behavior insights, detect threats, secure network.

## 3. Core Concept
Collect multi-firewall traffic/logs/events → behavior analysis → ML/anomaly/signature threat detection → real-time response → compliance/policy check → optimization → visualization → SIEM integration for holistic view.

## 4. Architecture / Components / Fields
| Component | Description |
|---|---|
| 1. Data Collection | Collect/aggregate traffic data, logs, security events from multiple firewalls: incoming/outgoing connections, protocols, IPs, ports, application-level traffic |
| 2. Network Behavior Analysis | Analyze patterns/behaviors; monitor inter-firewall flows; detect anomalies, suspicious activities; understand segment/entity communication |
| 3. Threat Detection & Prevention | ML, anomaly detection, signature-based analysis; identify malicious activities, intrusion attempts, exfiltration, unauthorized access across boundaries |
| 4. Incident Response | Real-time / near real-time visibility, events/alerts across devices; quickly respond, investigate, mitigate |
| 5. Compliance & Policy Enforcement | Ensure security policies + regulatory requirements; assess alignment, identify violations, remedial actions |
| 6. Traffic Optimization & Performance | Insights into performance/optimization; identify bottlenecks, optimize routing, improve efficiency via inter-firewall flow monitoring |
| 7. Visualization & Reporting | Visualizations, dashboards, reports; meaningful actionable format; understand behavior, trends, informed security/optimization decisions |
| 8. SIEM Integration | Integrate with Security Information and Event Management; correlate firewall + other device/log data; holistic threat detection/response |

## 5. Working (step-by-step)
1. Collect/aggregate multi-firewall connections/protocols/IPs/ports/app traffic.
2. Analyze inter-firewall flows for anomalies/patterns.
3. Detect/prevent via ML/anomaly/signature (intrusion/exfiltration/unauthorized).
4. Respond real-time: investigate/mitigate.
5. Check compliance/policy; remediate violations.
6. Optimize routing/bottlenecks/efficiency.
7. Present dashboards/reports.
8. Correlate in SIEM for holistic view.

## 6. Algorithm / Procedure
No formal algorithm in source. Procedure = eight functions above; detection via machine learning, anomaly detection, signature-based analysis.

## 7. Workflow / Architecture Diagram (ASCII with arrows, exam-reproducible)
```
[FW1 + FW2 + ... : IPs/Ports/Protocols/App Traffic, In/Out Connections, Logs/Events]
        |
        v
[COLLECT + AGGREGATE]
        |
        v
[BEHAVIOR: flows/patterns/anomalies] --> [THREAT: ML/anomaly/signature (intrusion/exfiltration/unauthorized)]
        |                                           |
        v                                           v
[RESPONSE real-time: detect/investigate/mitigate]  [COMPLIANCE: policy/regulatory, violations->remedy]
        |                                           |
        v                                           v
[OPTIMIZE: bottlenecks/routing/efficiency] --> [VISUALIZE: dashboards/reports] --> [SIEM correlate -> HOLISTIC]
```
### Diagram Explanation
Multi-firewall data aggregates once, then branches to behavior/threat/response/compliance/optimization, converging to visual reports and SIEM-correlated holistic security.

## 8. Example
Incoming/outgoing connections with IPs/ports/protocols/app traffic; anomaly vs segment patterns; intrusion/exfiltration/unauthorized detection; bottleneck/routing optimization; SIEM correlation with other logs.

## 9. Advantages (numbered)
Benefits (5.2.1), five:
1. Enhanced security (detect/prevent bypass threats between firewalls).
2. Improved incident response (real-time visibility, faster detect/investigate/respond).
3. Compliance and policy enforcement across entire infrastructure.
4. Network optimization (traffic insights, bottlenecks, efficiency).
5. Holistic security view (comprehensive behavior, comprehensive approach).

## 10. Disadvantages / Limitations (numbered)
Challenges (5.2.3), three (note: Sec. 5.2.2 missing in source):
1. Data volume and scalability (significant data; storage/processing/scalability challenges).
2. Data integration (different devices/log sources; needs integration mechanisms + standardization for accuracy).
3. Complexity (complex topologies, diverse configs, wide protocols).

## 11. Applications (source-supported only)
Network behavior understanding; threat detection/prevention; incident response; compliance/policy enforcement; traffic optimization/performance monitoring; security reporting; SIEM-correlated holistic defense.

## 12. Comparison
| Function | Focus | Output |
|---|---|---|
| Behavior | Flows, patterns, anomalies | Suspicious/communication insight |
| Threat | ML/anomaly/signature | Block intrusion/exfiltration/unauthorized |
| Response | Real-time alerts | Investigate/mitigate |
| Compliance | Policy/regulatory | Violation → remedy |
| Optimization | Bottlenecks/routing | Efficiency |
| Reporting/SIEM | Dashboards + correlation | Trends + holistic view |

## 13. Important Exam Points
- Preserve "Inter and Trans" (not Internet); note missing Sec. 5.2.2.
- Collection quintet: connections, protocols, IPs, ports, app traffic.
- Detection trio: machine learning, anomaly detection, signature-based.
- Threat quad: malicious activities, intrusion attempts, exfiltration, unauthorized access.
- Response phrase: real-time or near real-time.
- SIEM expansion: Security Information and Event Management.
- Five benefits + three challenges counts.

## 14. Conclusion (short exam-ready)
Inter/trans analytics aggregates multi-firewall traffic to analyze behavior, detect threats, respond real-time, enforce compliance, optimize traffic and present SIEM-correlated holistic security despite volume/integration/complexity challenges.

---

# Topic 14 — Open Source Technologies: Talend (Sec. 6) + Hadoop Open-Source [SYLLABUS]

## 1. Introduction
Talend is a popular open-source data integration and data management platform with comprehensive tools to integrate, cleanse, transform, manage data. Supports cloud-based and on-premises deployments; unified platform for integration, quality, MDM, governance. Community-driven model with pre-built components/connectors/templates; commercial editions add support/features/scalability. Hadoop (Topic 9) is the other open-source framework in this unit (Apache open-source, Doug Cutting/Mike Cafarella 2005).

## 2. Definition
> Talend = open-source unified data integration/management platform for ETL, quality, MDM, big-data/cloud/real-time integration and governance. Hadoop = Apache open-source distributed storage/processing framework (see Topic 9).

## 3. Core Concept
Extract/transform/load from various sources to target/warehouse in batch + real-time/streaming; ensure accuracy/consistency via quality rules; single trusted master view via MDM; connect Hadoop/Spark/NoSQL and AWS/Azure/GCP; enforce policies/lineage/compliance; visual collaboration + monitoring/scheduling.

## 4. Architecture / Components / Fields
| Component | Description |
|---|---|
| Data Integration | Powerful scalable ETL: extract, transform, load from various sources to target/warehouse; batch + real-time patterns |
| Data Quality | Rules, profiling, cleanse/standardize, resolve anomalies/duplicates; accurate, consistent, reliable |
| Master Data Management (MDM) | Manage/govern master data (customer, product, supplier); single trusted view across systems; consistency/accuracy |
| Big Data Integration | Connectors/components for Hadoop, Spark, NoSQL; process/integrate large structured + unstructured volumes |
| Cloud Integration | Connectors/adapters for AWS, Azure, GCP; seamless on-premises + cloud sources/apps |
| Real-time Integration | Streaming from IoT devices, social media streams in near real-time; process/analyze streaming data |
| Data Governance | Policies, metadata, lineage tracking, regulatory compliance |
| Ecosystem & Connectivity | Rich connectors/adapters: databases, file formats, web services, ERP, CRM, more |
| Collaboration | User-friendly visual environment; graphical workflows/transformations/mappings; developers + analysts collaborate |
| Monitoring & Management | Track execution/performance, schedule/automate workflows, manage resources |
| Model | Community open-source + commercial editions with enterprise support/scalability |

## 5. Working (step-by-step)
1. Extract from DBs/files/web/ERP/CRM/cloud/IoT/Hadoop/Spark/NoSQL via connectors.
2. Profile; apply quality rules; cleanse/standardize; resolve anomalies/duplicates.
3. Transform/map via visual workflows.
4. Load to target/warehouse; handle batch + real-time/streaming.
5. Create single trusted master (customer/product/supplier) via MDM.
6. Enforce governance (policy/metadata/lineage/compliance).
7. Monitor/schedule/automate jobs; manage resources.

## 6. Algorithm / Procedure
No formal algorithm in source. Procedure = ETL + Quality + MDM + Governance pipeline above in batch and real-time modes.

## 7. Workflow / Architecture Diagram (ASCII with arrows, exam-reproducible)
```
[Sources: DBs/Files/Web/ERP/CRM + Cloud AWS/Azure/GCP + IoT/Social Streams + Hadoop/Spark/NoSQL]
        |
        v
[TALEND UNIFIED PLATFORM]
  ETL (Extract->Transform->Load, batch + real-time)
  Quality (profile/cleanse/standardize/deduplicate)
  MDM (customer/product/supplier single trusted view)
  Govern (policy/metadata/lineage/compliance)
  Visual workflows + Connectors/adapters
        |
        v
[Targets: Warehouse / Systems / Apps / Cloud] + [Monitor/Schedule/Automate]
  (Community open-source + Commercial enterprise)
```
### Diagram Explanation
Diverse sources enter one unified visual platform where ETL, quality, MDM and governance operate together for batch and streaming, feeding warehouses/apps under monitored scheduled execution.

## 8. Example
ETL to warehouse; profiling/cleansing/standardizing; customer/product/supplier single view; Hadoop/Spark/NoSQL connectors; AWS/Azure/GCP adapters; IoT/social near-real-time streams; ERP/CRM connections; pre-built components/templates.

## 9. Advantages (numbered)
1. Comprehensive unified platform.
2. Scalable batch + real-time/streaming.
3. Accurate/consistent/reliable data via quality.
4. Single trusted master view.
5. Big-data and cloud ready.
6. Near real-time streaming.
7. Governance/compliance with lineage.
8. Rich connectivity (DBs/files/web/ERP/CRM).
9. Visual developer-analyst collaboration.
10. Monitoring/scheduling/automation.
11. Community components + enterprise option.

## 10. Disadvantages / Limitations (numbered)
Not listed for Talend in source. Do not invent. General open-source consideration in source is only that commercial editions add support/features/scalability for larger organizations.

## 11. Applications (source-supported only)
Data integration, quality, MDM, governance; batch + real-time ETL; big-data (Hadoop/Spark/NoSQL) integration; cloud (AWS/Azure/GCP) integration; streaming (IoT/social); ERP/CRM connectivity.

## 12. Comparison
| Aspect | Talend (open-source platform) | Hadoop (open-source framework) |
|---|---|---|
| Type | Integration/management platform | Distributed storage/processing + ecosystem |
| Core | ETL, quality, MDM, governance | HDFS, MapReduce, YARN, Common |
| Connects | DBs/files/web/ERP/CRM/cloud/big-data | Clusters, Hive/Pig/HBase/Spark/Kafka |
| Modes | Batch + real-time, on-prem + cloud | Distributed clusters, commodity HW |
| Model | Community + commercial enterprise | Apache open-source (see Topic 9) |

## 13. Important Exam Points
- Phrase: "popular open-source data integration and data management platform".
- ETL expansion + batch + real-time.
- Quality verbs: profiling, cleanse/standardize, anomalies/duplicates.
- MDM trio: customer, product, supplier; "single, trusted view".
- Big-data trio: Hadoop, Spark, NoSQL. Cloud trio: AWS, Azure, GCP.
- Streaming examples: IoT devices, social media streams, near real-time.
- Governance quad: policies, metadata, lineage, compliance.
- Connectivity: databases, file formats, web services, ERP, CRM.
- Hadoop open-source facts (Topic 9) to cite for "open source technologies".

## 14. Conclusion (short exam-ready)
Talend + Hadoop are the unit's open-source pillars: Talend unifies ETL/quality/MDM/governance across batch, streaming, big-data and cloud sources; Hadoop provides distributed store/process base.

---

# UNIT I — Potential 15-Mark Questions (ranked; never guaranteed)

| Rank | Potential 15-Mark Question | Priority |
|---|---|---|
| 1 | Explain Big Data Technologies in detail with examples and a neat architecture. | Very High |
| 2 | Explain Hadoop architecture with its core components and ecosystem tools (HDFS, MapReduce, YARN, Hive, Pig, HBase, Spark, Kafka) with diagrams. | Very High |
| 3 | Explain the V's of Big Data (Volume, Velocity, Variety) with examples. Clarify Veracity/Value coverage in source. | Very High |
| 4 | Explain Crowdsourcing Analytics: 8-step process, benefits and challenges with workflow diagram. | High |
| 5 | Explain Inter and Trans Firewall Analytics: functions, benefits, challenges with architecture diagram and SIEM role. | High |
| 6 | Explain Cloud Computing and Big Data relationship (storage, processing, elasticity, analytics, ML/AI) with pipeline diagram. | High |
| 7 | Explain Web Analytics components and values (collection, measurement, analysis, reporting) with pipeline diagram. | High |
| 8 | Explain Unstructured Data: types and handling techniques (NLP, vision, mining/IR, lake/NoSQL) with diagram. | Medium-High |
| 9 | Explain Big Data Applications across domains with inputs-mechanism-outputs. | Medium-High |
| 10 | Explain Mobile Business Intelligence: 8 aspects with mobile architecture diagram. | Medium |
| 11 | Explain Convergence of Key Trends (IoT, AI, Cloud/Edge, Privacy, Renewable) with outcomes. | Medium |
| 12 | Explain Open Source Technologies with reference to Talend (and Hadoop): components and uses. | Medium |
| 13 | Explain Industry Examples of Big Data (retail, health, finance, manufacturing, energy, transport) with sources and outcomes. | Medium |

## Q1 (Very High): Big Data Technologies
- **Question:** Explain Big Data Technologies in detail with examples and a neat architecture.
- **Answer Structure (chain):** Intro (handle large volumes) → 10 techs × purpose + components + examples → stack diagram (ETL→Store→Process→Analyze→Visualize + Cloud/Govern) → comparison table → closing (evolving field).
- **Must-Draw Diagram:** Topic 8 Sec. 7 ASCII stack with cloud/governance band.
- **Must-Remember Keywords:** HDFS + MapReduce; in-memory; Not Only SQL; Redshift/BigQuery/Hive; Kafka/Flink/Storm; TensorFlow/scikit-learn/PyTorch; Tableau/Power BI/D3.js; EMR/HDInsight/Dataproc; NiFi/Talend/Informatica; encrypt/access/mask/anonymize/audit.
- **Must-Write Points:** Each tech's verbatim examples; Spark 4 workloads + 4 languages; stream 3 source types; ETL expansion; cloud mapping AWS-EMR/Azure-HDInsight/GCP-Dataproc; governance 5 controls.

## Q2 (Very High): Hadoop + Ecosystem
- **Question:** Explain Hadoop architecture with core components and ecosystem tools with diagrams.
- **Answer Structure (chain):** History (Cutting/Cafarella 2005, MapReduce+GFS, commodity HW) → 4 core (HDFS/MapReduce/YARN/Common) → Map→Reduce steps → ecosystem 5 (Hive/Pig/HBase/Spark/Kafka) → layered diagram + ecosystem fan → closing trio (scalable, fault-tolerant, cost-effective).
- **Must-Draw Diagram:** Topic 9 Sec. 7 layered + ecosystem fan.
- **Must-Remember Keywords:** Doug Cutting, Mike Cafarella, 2005, MapReduce + GFS, commodity hardware; replication; filter+transform → aggregate; Yet Another Resource Negotiator; HiveQL; data-flow scripting; column-oriented; in-memory iterative/interactive; pub/sub records.
- **Must-Write Points:** YARN concurrent trio; Common Java+config; HDFS large/streaming; Hive familiar SQL; Pig abstracts MapReduce; HBase real-time R/W; Spark integrable; Kafka scalable/fault-tolerant.

## Q3 (Very High): V's of Big Data
- **Question:** Explain the V's of Big Data with examples.
- **Answer Structure (chain):** FIG vs text note (5 vs 3) → define 3 → each V + examples + requirement → 3-pillar diagram → table → Veracity/Value insufficient sentence → closing.
- **Must-Draw Diagram:** Topic 2 Sec. 7 three pillars + gap note.
- **Must-Remember Keywords:** TB–PB+; unprecedented, real-time/near real-time; relational, XML/JSON, emails/audio, text/image/video/geo; ingest/process/analyze; specialized tools.
- **Must-Write Points:** Volume examples (DB/sheets + social/image/video); velocity sources (sensors/social/clickstream/finance); variety triple split; exact insufficient sentence for Veracity/Value.

## Q4 (High): Crowdsourcing Analytics
- **Question:** Explain Crowdsourcing Analytics: process, benefits and challenges with workflow diagram.
- **Answer Structure (chain):** Define (open call, collective intelligence) → crowd + contributions + processing → 8 steps → pipeline diagram → 6 benefits → 4 challenges → closing.
- **Must-Draw Diagram:** Topic 12 Sec. 7 eight-stage pipeline with validate + feedback loop.
- **Must-Remember Keywords:** experts/enthusiasts/public; platforms/social/communities; experiences/opinions/findings/labeling; stats/ML/NLP; organize/categorize/clean; expert/peer/benchmark.
- **Must-Write Points:** Aggregation verbs; processing trio; validation trio; 6 vs 4 counts verbatim.

## Q5 (High): Inter and Trans Firewall Analytics
- **Question:** Explain Inter and Trans Firewall Analytics with architecture, benefits and challenges.
- **Answer Structure (chain):** Define (between/across firewalls; preserve term; note missing 5.2.2) → collection items → 8 functions → architecture diagram → 5 benefits → 3 challenges → SIEM + holistic close.
- **Must-Draw Diagram:** Topic 13 Sec. 7 aggregate → behavior/threat/response/compliance/optimize → visualize → SIEM.
- **Must-Remember Keywords:** connections/protocols/IPs/ports/app traffic; ML/anomaly/signature; intrusion/exfiltration/unauthorized; real-time/near real-time; bottlenecks/routing; SIEM expansion.
- **Must-Write Points:** Collection quintet; detection trio; threat quad; 5 benefits + 3 challenges counts.

## Q6 (High): Cloud and Big Data
- **Question:** Explain the relationship between Cloud Computing and Big Data with pipeline diagram.
- **Answer Structure (chain):** Intertwined intro → 5 points (store/process/elasticity/analytics/ML) with service names → pipeline diagram → cloud mapping table → closing.
- **Must-Draw Diagram:** Topic 10 Sec. 7 sources → store → process → analyze → learn + elasticity band.
- **Must-Remember Keywords:** S3/Blob/GCS unlimited; Hadoop/Spark/Flink; pay-as-you-go no upfront; Athena/Synapse/BigQuery; SageMaker/Azure ML/Cloud AI Platform; DBs/IoT/APIs.
- **Must-Write Points:** Exact service names; elasticity reason (volume varies); query without managing infra; predict on incoming data.

## Q7 (High): Web Analytics
- **Question:** Explain Web Analytics components and business values with pipeline diagram.
- **Answer Structure (chain):** Define (collect/measure/analyze/report) → 4 components with items → metrics + 5 techniques → pipeline diagram → 4 values → closing.
- **Must-Draw Diagram:** Topic 6 Sec. 7 collect → measure → analyze → report → optimize.
- **Must-Remember Keywords:** codes/cookies/logs; bounce/conversion/session/goals; segmentation/cohort/funnel/A-B/attribution; KPI/dashboards/ROI; CTA/checkout/forms.
- **Must-Write Points:** Collection data six; measurement six; analysis five; report four; values four with keywords.

## Q8 (Medium-High): Unstructured Data
- **Question:** Explain Unstructured Data types and handling techniques.
- **Answer Structure (chain):** Define + contrast structured → 4 forms → challenge → 4 technique groups with sub-items → diagram → table → importance close.
- **Must-Draw Diagram:** Topic 4 Sec. 7 forms → challenge → 4 techniques → insights.
- **Must-Remember Keywords:** No schema; tokenize/sentiment/NER/topic/classify; vision/DL; keyword/entity/cluster/summary + IR; lake raw + doc/graph; parsing/preprocessing.
- **Must-Write Points:** Form examples verbatim; NLP five; lake definition; NoSQL doc/graph.

---

# Important 2-Mark Questions

| Question | Answer |
|---|---|
| Define Big Data. | Large complex data exceeding traditional DB tools; collect/store/analyze vast info for insights/decisions; three dimensions volume, velocity, variety. |
| Define Data Science (source). | Study of data analysis by ML, AI, Big Data; processes huge structured/semi/unstructured data to extract insight meaning for patterns/decisions, opportunity, product/service, growth. |
| What is Volume? | Handling massive volumes; structured (DB, sheets) + unstructured (social, images, videos); TB to PB+. |
| What is Velocity? | Generated at unprecedented speed, real-time/near real-time from sensors, social, clickstreams, financial transactions; needs efficient ingest/process/analyze systems. |
| What is Variety? | Diverse formats: structured (relational DB), semi-structured (XML, JSON), unstructured (emails, audio) + text/images/videos/geospatial; needs specialized tools. |
| What are Veracity and Value in source? | Not sufficiently covered in the provided material. (FIG says 5 V's, text explains 3.) |
| Define IoT (source). | Interconnected physical objects embedded with sensors and network connectivity. |
| Why Edge Computing? | Increasing need for real-time processing and low-latency applications; distribute tasks with central cloud. |
| Expand GDPR. | General Data Protection Regulation. |
| Define Unstructured Data. | No predefined model/structure, no fixed schema/rules; hard to fit into relational DB/spreadsheets. |
| Name 4 unstructured forms. | Text, multimedia, web data, sensor data. |
| What is a Data Lake? | Large repository capable of storing vast volumes of raw data. |
| Which NoSQL types for unstructured? | Document databases, graph databases. |
| Name NLP processes (source). | Tokenization, sentiment analysis, NER, topic modeling, classification. |
| Define Web Analytics. | Collection, measurement, analysis, reporting of website usage + user behavior. |
| Name web collection methods. | Tracking codes, cookies, log files. |
| Name web metrics. | Unique visitors, page views, bounce rates, conversion rates, avg session duration, goal completions. |
| Name advanced web analyses. | Segmentation, cohort analysis, funnel analysis, A/B testing, conversion attribution modeling. |
| Expand ETL. | Extract, Transform, Load. |
| Expand NoSQL. | Not Only SQL. |
| Name NoSQL examples (tech sec). | MongoDB, Cassandra, Redis, HBase. |
| Name stream frameworks. | Apache Kafka, Apache Flink, Apache Storm. |
| Name ML frameworks. | TensorFlow, scikit-learn, PyTorch. |
| Name visualization tools. | Tableau, Power BI, D3.js. |
| Name cloud + managed mapping. | AWS–EMR, Azure–HDInsight, GCP–Dataproc; AWS S3, Azure Blob, Google Cloud Storage. |
| Who developed Hadoop, when, inspired by? | Doug Cutting and Mike Cafarella, 2005, Google MapReduce + GFS papers. |
| Expand YARN. | Yet Another Resource Negotiator. |
| What do Map and Reduce do? | Map: filter + transform; Reduce: aggregate. |
| What is HiveQL? | SQL-like language of Hive for querying on Hadoop, familiar for SQL users. |
| What is Pig? | High-level data-flow scripting for complex transformations, abstracts MapReduce. |
| What is HBase? | Distributed column-oriented NoSQL on Hadoop, real-time R/W, scalable/fault-tolerant. |
| Spark advantage? | In-memory, fast general-purpose, iterative algorithms + interactive analysis. |
| Kafka function? | Distributed streaming pub/sub of records, scalable/fault-tolerant real-time feeds/events. |
| Name cloud analytics services. | AWS Athena, Azure Synapse Analytics, Google Big Query. |
| Name cloud ML services. | AWS SageMaker, Azure Machine Learning, Google Cloud AI Platform. |
| What is Mobile BI? | Delivery of BI tools/analytics/insights to smartphones/tablets for on-the-go decisions. |
| Name Mobile BI security triple. | Authentication, encryption, access controls (+ governance/compliance). |
| Define Crowdsourcing Analytics. | Gathering data/insights/analysis from large group via open call/platform using collective intelligence. |
| Name crowdsourcing validation trio. | Expert review, peer validation, benchmark comparison. |
| Define Inter/Trans Firewall Analytics. | Analysis/monitoring of traffic + security events between/across multiple firewalls. |
| Expand SIEM. | Security Information and Event Management. |
| What is Talend? | Popular open-source data integration/management platform for ETL, quality, MDM, governance. |
| Expand MDM + examples. | Master Data Management; customer, product, supplier single trusted view. |
| Which Hadoop/Spark/NoSQL does Talend connect? | Apache Hadoop, Spark, NoSQL databases. |
| Which clouds does Talend connect? | AWS, Azure, GCP. |

---

# Viva Q&A

### Q1. What are the three V's?
**Answer:** Volume, Velocity, Variety.

### Q2. Figure says 5 V's but text explains how many?
**Answer:** Three; Veracity and Value are not sufficiently covered in the provided material.

### Q3. Volume range?
**Answer:** Terabytes to petabytes and beyond.

### Q4. Velocity sources?
**Answer:** Sensors, social media, clickstreams, financial transactions.

### Q5. Semi-structured examples?
**Answer:** XML, JSON.

### Q6. Tools to analyze big data?
**Answer:** Distributed computing, cloud computing, data mining, machine learning, artificial intelligence.

### Q7. Four big-data challenges?
**Answer:** Scalable infrastructure, robust management, privacy/security, skilled professionals.

### Q8. Hadoop founders/year/inspiration?
**Answer:** Doug Cutting and Mike Cafarella, 2005, MapReduce + GFS papers.

### Q9. HDFS vs MapReduce vs YARN?
**Answer:** HDFS stores/replicates; MapReduce maps (filter-transform) then reduces (aggregate); YARN manages/schedules concurrent engines.

### Q10. Hive vs Pig?
**Answer:** Hive = warehouse + HiveQL SQL-like; Pig = data-flow scripting abstracting MapReduce.

### Q11. HBase type?
**Answer:** Distributed column-oriented NoSQL, real-time read/write.

### Q12. Spark vs Kafka?
**Answer:** Spark = in-memory iterative/interactive processing; Kafka = pub/sub streaming records.

### Q13. Cloud mapping?
**Answer:** AWS-EMR, Azure-HDInsight, GCP-Dataproc; Athena/Synapse/BigQuery; SageMaker/Azure ML/Cloud AI Platform.

### Q14. Crowdsourcing steps count?
**Answer:** Eight: problem, crowd, collect, aggregate, analyze, insights, validate, communicate/feedback.

### Q15. Firewall detection techniques?
**Answer:** Machine learning, anomaly detection, signature-based analysis.

### Q16. SIEM use?
**Answer:** Correlate firewall + other logs for holistic threat detection/response.

### Q17. Talend MDM trio?
**Answer:** Customer, product, supplier single trusted view.

### Q18. Mobile BI offline value?
**Answer:** Uninterrupted access without internet.

---

# Diagrams You Created (list)
1. Big data collect-store-analyze-insight-decide chain.
2. Three V pillars + Veracity/Value gap note.
3. Convergence five pairs → outcomes.
4. Unstructured forms → challenge → four techniques → insights.
5. Six industry 3-stage chains (retail/health/finance/mfg/energy/transport).
6. Web analytics four-stage pipeline + optimize.
7. Big-data applications multi-chain map.
8. Big-data technologies stack + cloud/governance.
9. Hadoop layered + ecosystem fan.
10. Cloud pipeline sources → store → process → analyze → learn + elasticity.
11. Mobile BI backend → eight capabilities → on-the-go decision.
12. Crowdsourcing eight-stage pipeline with validate/feedback.
13. Inter/trans firewall aggregate → functions → visualize → SIEM.
14. Talend unified platform sources → ETL/quality/MDM/govern → targets.

</subagent>

---

# UNIT II – NOSQL DATA MANAGEMENT
> Source: `UNIT II NOSQL DATA MANAGEMENT.pdf`.

<subagent sessionID="ses_f03df8812ffe7hK5kjYcta5nUm" state="completed">
# CCS334 BIG DATA ANALYTICS — UNIT II: NoSQL DATA MANAGEMENT
## Exam-Ready Study Material (Source-Only)
> Primary source only: `UNIT II NOSQL DATA MANAGEMENT.pdf`
> Rule: terminology, classifications, examples preserved. Simplified language, same meaning.
> Where source is thin, stated exactly as: `Not sufficiently covered in the provided material.`
> No invented code, formulas, levels, or syntax.

---

# Topic 1: Introduction to NoSQL
## 1. Introduction
NoSQL arose for distributed data stores with massive storage needs, big data and real-time web apps. Firms like Twitter, Facebook, Google amass gigabytes of user data every day. Growth in cloud, big data, mobile and web applications demands speed and scalability.
## 2. Definition
> NoSQL Database is a non-relational data management system that does not require a schema. It doesn't require any joins and is simple to scale.
> NoSQL = "Not Only SQL" or "Not SQL". Source notes better term would be "NoREL". Coined in 1998 by Carl Strozz.
> It is an approach enabling storage and querying outside traditional RDBMS structures. It can store RDBMS data, but stores it differently, e.g., within one data structure such as JSON document.
> Collection of systems that may hold structured, semi-structured, unstructured and polymorphic data.
## 3. Core Concept
- No tabular compulsion; house data in one structure e.g., JSON document.
- No schema required → rapid scalability for large, typically unstructured sets.
- Distributed database: information copied/stored on various remote or local servers → availability and reliability; if some data goes offline, rest continues.
- Choice relational vs non-relational is largely contextual, varies by use case.
- Popular for performance and ease of use.
## 4. Architecture / Components / Fields
| Element | Source Description |
|---|---|
| Data types | Structured, semi-structured, unstructured, polymorphic |
| Storage form | One structure e.g., JSON document, not typical tables |
| Schema | Not required |
| Joins | Not required |
| Distribution | Copies on various servers, remote or local |
| Guarantee | Availability, reliability; part offline, rest runs |
| Users cited | Twitter, Facebook, Google |
## 5. Working (step-by-step)
1. Generate large volumes at high speed, unstructured/disparate.
2. Store without predefined schema in non-relational structures e.g., JSON.
3. Copy/distribute across multiple servers.
4. Scale by adding servers; serve big data and real-time web apps.
5. Select RDBMS vs NoSQL contextually by use case.
## 6. Algorithm / Procedure
Not sufficiently covered in the provided material.
## 7. Workflow / Architecture Diagram (ASCII, exam-reproducible)
```
[Massive structured/semi/unstructured/polymorphic]
        |
        v
[NoSQL store: JSON document, NO schema, NO joins]
        |
        v
[Copies on Server1 / Server2 / Server3 (remote/local)]
        |
        v
[If one offline -> rest runs = Available + Reliable + Scalable]
```
### Diagram Explanation
Data of all 4 types enters schemaless, join-free store, replicated over servers. Failure of part does not stop DB. This gives speed/scalability for cloud/big data/mobile/web.
## 8. Example (prefer PDF example)
- Twitter, Facebook, Google amassing gigabytes daily.
- JSON document housing data instead of relational tables.
- Distributed copies on remote/local servers; one part offline, rest runs.
## 9. Advantages (numbered)
1. No schema required.
2. No joins required.
3. Simple to scale.
4. Rapid scalability for large/unstructured sets.
5. Distributed availability and reliability.
6. Speed and scalability for cloud/big data/mobile/web.
7. Performance and ease of use.
## 10. Disadvantages / Limitations (numbered)
Not sufficiently covered in the provided material.
## 11. Applications (source-supported only)
1. Distributed data stores with massive storage requirements.
2. Big data applications.
3. Real-time web apps.
4. Modern web applications in nearly every industry needing large volumes at high speed with quick scale-up.
## 12. Comparison (table only when meaningful)
| Aspect | RDBMS (from source) | NoSQL |
|---|---|---|
| Language | SQL syntax to store/retrieve | Not Only SQL / Not SQL / NoREL |
| Structure | Typical tabular | One structure e.g., JSON |
| Schema | Required | Not required |
| Data | Relational tables | Same data stored differently; structured/semi/unstructured/polymorphic |
| Choice | — | Contextual by use case |
## 13. Important Exam Points
- Exact phrases: non-relational, no schema, no joins, simple to scale.
- Names: Not Only SQL / Not SQL / NoREL; Carl Strozz 1998.
- 4 data kinds: structured, semi-structured, unstructured, polymorphic.
- JSON document example.
- Distributed definition + offline line.
- Contextual choice; does not automatically replace SQL.
- Companies + gigabytes daily; cloud/big data/mobile/web.
## 14. Conclusion
NoSQL stores all data types without schema/joins in structures like JSON, distributed over servers for available, reliable, rapid scaling in big-data/real-time era.

---

# Topic 2: NoSQL vs SQL
## 1. Introduction
To understand NoSQL, source traces history: hierarchical → relational + SQL → need for faster/disparate large sets e.g., e-commerce → NoSQL flexible alternative. NoSQL does not replace SQL.
## 2. Definition
- SQL: Structured Query Language, programming language for retrieving specific information from a database.
- Hierarchical DBMS: tree-like structure for tables; organized large quantities but complex, often proprietary, limited discovery.
- RDBMS: arranged data in tables; SQL connects tables by merging on common fields.
- NoSQL: non-relational alternative, eliminates need for connecting tables; built-in sharding and high availability ease horizontal scaling.
## 3. Core Concept
Retail orders example: customer/order/product tables managed separately, joined via unique common key e.g., Customer ID or Order ID. Great for quick store/retrieve but requires significant memory. Adding memory in SQL only vertical, limited to hardware → limits storage/retrieval.
NoSQL: if single server insufficient, divide workload across 2+ servers → horizontal scale.
## 4. Architecture / Components / Fields
| Element | SQL side | NoSQL side |
|---|---|---|
| Model | Tables: Customer, Order, Product | Non-relational, no connecting tables |
| Link | Join on Customer ID / Order ID | Eliminated |
| Bottleneck | Significant memory; vertical only | Divide across 2+ servers |
| Capability | Sharding not built-in | Built-in sharding + high availability |
## 5. Working (step-by-step)
1. Hierarchical: tree tables, limited.
2. Relational: tables + SQL joins on common fields.
3. Load grows (e-commerce, large disparate sets).
4. SQL hits vertical hardware limit.
5. NoSQL shards workload horizontally over servers.
## 6. Algorithm / Procedure
Not sufficiently covered in the provided material.
## 7. Workflow / Architecture Diagram (ASCII, exam-reproducible)
```
SQL RELATIONAL:
[Customer Table] + [Order Table] + [Product Table]
        -- JOIN on CustomerID / OrderID --> Result
        Scale: VERTICAL only [Bigger HW] (limited)

NoSQL:
[Non-relational store, NO connecting tables]
        -- built-in sharding + HA --> [S1 | S2 | S3...]
        Scale: HORIZONTAL (divide workload)
```
### Diagram Explanation
SQL joins 3 tables via IDs but cannot go beyond one machine's hardware. NoSQL removes joins, splits data/queries across servers.
## 8. Example (prefer PDF example)
Managing retail orders: Customer data + Order data + Product data joined by Customer ID / Order ID. Vertical vs dividing across two or more servers.
## 9. Advantages (numbered)
Source lists NoSQL advantages relative to SQL:
1. More flexible than SQL for faster/disparate large sets.
2. Eliminates connecting tables.
3. Built-in sharding.
4. High availability.
5. Horizontal scaling across 2+ servers.
## 10. Disadvantages / Limitations (numbered)
1. SQL limitation: only vertical scaling, hardware-limited storage/retrieval; significant memory for joins.
2. NoSQL does not replace SQL — complements it (source explicit).
## 11. Applications (source-supported only)
- E-commerce applications needing faster/disparate use of large sets (source example).
- Retail order management (illustrative, not NoSQL-only claim).
## 12. Comparison (table only when meaningful)
| Aspect | SQL (Relational) | NoSQL |
|---|---|---|
| Structure | Tables | Non-relational |
| Access | Join on common fields | No connecting tables |
| Example keys | Customer ID, Order ID | — |
| Memory | Significant | Workload divided |
| Scaling | Vertical only, HW-limited | Horizontal via sharding + HA |
| Relation | — | Alternative, by no means replaces SQL |
| History | From hierarchical limits | For e-commerce flexibility |
## 13. Important Exam Points
- Chain: hierarchical tree (complex/proprietary/limited) → RDBMS tables + SQL merge → e-commerce → NoSQL.
- Retail IDs verbatim.
- Vertical vs horizontal wording.
- Sharding definition: workload divided across 2+ servers.
- "By no means replaced" line.
## 14. Conclusion
SQL joins tables vertically-limited; NoSQL eliminates joins, adds sharding/HA for horizontal growth, as complement not replacement.

---

# Topic 3: Key Features of NoSQL — Scalability, Availability, Flexibility
## 1. Introduction
Source lists 4 main features explaining why NoSQL fits big/cloud/mobile growth.
## 2. Definition
- Horizontal Scaling: add nodes to share loads; add hardware as data grows, preserve scalability.
- Performance: increase by adding different server.
- Flexible Schema: not same schema as SQL; same collection documents need not share fields/types.
- High Availability: unlike relational using primary-secondary for fetching, NoSQL uses master place architecture [source phrase preserved].
## 3. Core Concept
Scalability = horizontal nodes, not bigger single machine. Flexibility = varying fields/types per document. Availability = master place vs primary-secondary. Performance = add server.
## 4. Architecture / Components / Fields
| Feature | Meaning in source |
|---|---|
| Horizontal Scaling | Nodes share loads |
| Performance | Add different server → increase |
| Flexible Schema | Same collection, different fields/types allowed |
| High Availability | Master place architecture vs primary + secondary |
## 5. Working (step-by-step)
1. Data grows → add nodes/hardware, loads shared.
2. Need speed → add different server.
3. Varying data → store varying fields/types in same collection.
4. Need uptime → serve via master place, not primary-secondary fetch.
## 6. Algorithm / Procedure
Not sufficiently covered in the provided material.
## 7. Workflow / Architecture Diagram (ASCII, exam-reproducible)
```
[Data growth] --> [Add Node N+1, share load] --> Scalable
[Need speed]  --> [Add different Server] --> Performance up
[Varied docs] --> [Coll C: Doc1{A,B} Doc2{A,C,D}] --> Flexible
[Fetch] --> [Rel: Primary+Secondary] vs [NoSQL: master place] --> HA
```
### Diagram Explanation
Growth handled by nodes, speed by servers, variety by flexible collection, uptime by master-place design.
## 8. Example (prefer PDF example)
Document in same collection need not have same set of fields and data type (source example pattern, instantiated later by Tom/Donna docs).
## 9. Advantages (numbered)
1. Horizontal scale by nodes.
2. Preserve scalability while adding hardware.
3. Performance via added server.
4. Flexible schema for varied docs.
5. High availability via master place.
## 10. Disadvantages / Limitations (numbered)
Not sufficiently covered in the provided material.
## 11. Applications (source-supported only)
Not sufficiently covered in the provided material.
## 12. Comparison (table only when meaningful)
| Aspect | SQL per source | NoSQL per source |
|---|---|---|
| Scale | Vertical | Horizontal nodes share |
| Performance | — | Add server |
| Schema | Same schema required | Flexible, varying fields/types |
| Availability fetch | Primary + secondary nodes | Master place architecture |
## 13. Important Exam Points
- Memorize 4 headings verbatim.
- Flexible phrase: same collection different fields/types.
- Master place vs primary-secondary contrast.
- Horizontal = nodes share loads.
## 14. Conclusion
Four features — horizontal nodes, add-server performance, flexible varying schema, master-place availability — define NoSQL fit for scale.

---

# Topic 4: Aggregate Data Models — Overview and Building Steps
## 1. Introduction
Aggregate orientation suits scaling out because aggregate is natural distribution unit. Source defines aggregates then 4 types then E-commerce build steps.
## 2. Definition
> Aggregate means a collection of objects treated as a unit. In NoSQL, aggregate is collection of data interacting as a unit. These units form boundaries for ACID operations.
## 3. Core Concept
- Aggregates can reside on any machine; retrieval brings whole aggregate.
- Do not support ACID transactions; sacrifice one ACID property.
- Help OLAP operations.
- High efficiency if transactions/interactions within same aggregate.
- Types: (i) Key-Value, (ii) Document, (iii) Column-Family, (iv) Graph-Based. Figs 2.1.2.1–2.1.2.5.
## 4. Architecture / Components / Fields
| Model | Access/Structure per source | Uses per source |
|---|---|---|
| Key-Value | Key/ID; secure/encrypted decrypted with Key | Session, schema-less profiles, preferences/cart |
| Document | Parts of aggregates; inflexible way; XML/JSON/BSON with restrictions | E-commerce, CMS, Blogging/Analytics |
| Column-Family | Big-table/column-store; two-level map: L1 keys=row ID, L2=columns | Counters, expiring usage, heavy writes |
| Graph | Nodes+edges; huge complex multidimensional interconnections | Social, fraud, Networks/IT |
## 5. Working (step-by-step)
E-commerce build:
1. Take domain with customer + order mains.
2. Customer holds billing addresses; order holds items, shipping, payments; payment holds billing address.
3. Copy whole address wherever needed — single logical address appears 3 times.
4. No predefined format; boundaries depend on manipulation need.
5. If customer + all orders together → single aggregate; if single order at a time → separate per order. Content-specific.
## 6. Algorithm / Procedure
Source-supported procedure above; no formal pseudocode. Preserve JSON verbatim (see Example). Formal algorithm: Not sufficiently covered in the provided material.
## 7. Workflow / Architecture Diagram (ASCII, exam-reproducible)
```
[CUSTOMER agg: id/name/billingAddress]
        |
        +-- [ORDER agg: id/items/shipping/payment+billingAddress]
Address copied 3x: customer.billing + order.shipping + payment.billing

OPTION A (single): {Customer + ALL orders} together
OPTION B (separate): {Customer} + {Order99} + {Order100}...
Rule: access together -> single; access singly -> separate
```
### Diagram Explanation
Address denormalized by copying. Boundary decision driven by read pattern, not normalization.
## 8. Example (prefer PDF example)
Source E-commerce JSON preserved verbatim:
```json
{
"customer": {
"id": 1,
"name": "Martin",
"billingAddress": [{"city": "Chicago"}],
"orders": [
{
"id":99,
"customerId":1,
"orderItems":[
{
"productId":27,
"price": 32.45,
"productName": "NoSQL Distilled"
}
],
"shippingAddress":[{"city":"Chicago"}],
"orderPayment":[
{
"ccinfo":"1000-1000-1000-1000",
"txnId":"abelif879rft",
"billingAddress": {"city": "Chicago"}
}]
}]
}
}
```
UML Fig 2.1.2.6 referenced; values: Martin/Chicago/99/27/32.45/NoSQL Distilled/1000…/abelif879rft.
## 9. Advantages (numbered)
1. Easier management over clusters (aggregate on any machine).
2. Whole aggregate retrieved together.
3. OLAP easily performed.
4. High efficiency when within same aggregate.
## 10. Disadvantages / Limitations (numbered)
1. Do not support ACID; sacrifice one property.
2. Boundary design content-specific, no predefined format (design burden).
## 11. Applications (source-supported only)
- OLAP operations.
- E-commerce customer/order storage (illustrative).
- Per-model uses in table §4.
## 12. Comparison (table only when meaningful)
| Model | How accessed | Structure | Best for |
|---|---|---|---|
| KV | Key/encrypted | Key→aggregate | Session/profiles/cart |
| Document | Parts, inflexible | XML/JSON/BSON | E-comm/CMS/Blog |
| Column | Two-level row+cols | Big-table | Counters/expiring/heavy-write |
| Graph | Nodes+edges | Multidimensional | Social/fraud/Net-IT |
## 13. Important Exam Points
- Definition + ACID boundary + sacrifice one + OLAP + within-efficient.
- 4 types + figure numbers.
- Two-level map wording for column.
- 3× address copy + single vs separate rule.
- JSON values exact.
## 14. Conclusion
Aggregates are distribution/ACID-boundary units; 4 models differ by access/structure; E-commerce shows copy-everywhere + query-driven boundaries.

---

# Topic 5: Key-Value Data Model
## 1. Introduction
Simplest aggregate; hash table of unique keys + pointers; highly partitionable; DynamoDB example; only key queryable.
## 2. Definition
> Contains key/ID used to access/fetch aggregates corresponding to key. Data secure/encrypted, decrypted with Key.
> Nonrelational using simple key-value method; collection of pairs where key = unique identifier. Keys/values anything simple to compound. Highly partitionable, horizontal at unmatched scales.
## 3. Core Concept
- Hash table: unique keys + pointers to values.
- Values: scalar e.g., integers OR complex e.g., JSON, lists, BLOB; also int/string/JSON doc/array.
- Excellent performance, optimizable.
- No query language; only add/remove pairs (some vendors sophisticated).
- Values cannot be queried/searched; only key queryable.
- DynamoDB allocates extra partitions when partition full.
## 4. Architecture / Components / Fields
| Field | Source detail |
|---|---|
| Key | Unique identifier, e.g., URL, user/session ID |
| Value | Integer, string, JSON doc, array, list, BLOB, compound |
| Access | Retrieve if exists; Delete if exists; Set/Update/Replace |
| Scaling | Extra DynamoDB partitions on full |
| Query | Key only |
| Figs | 2.2.1.1 DynamoDB pairs, 2.2.1.2 example DB, 2.2.1.3 simple store |
## 5. Working (step-by-step)
1. Key hashes to partition holding value.
2. Set/Update value for key.
3. Retrieve by key if present.
4. Delete by key if present.
5. If partition full, DynamoDB adds partitions.
## 6. Algorithm / Procedure
Source minimum ops (no invented pseudocode):
- Retrieving value if stored for given key.
- Deleting value if stored for given key.
- Setting/updating/replacing value for given key.
## 7. Workflow / Architecture Diagram (ASCII, exam-reproducible)
```
[Key: URL / SessionID / UserID] --hash--> [Partition P1|P2]
        Value: int | string | JSON | List | BLOB
Query: KEY ONLY (values NOT searchable)
[Partition full] --> [DynamoDB allocates additional partition]
```
### Diagram Explanation
Key locates value via hash; any value type allowed; growth adds partitions; search by value not allowed.
## 8. Example (prefer PDF example)
- Webpage with URL as key, webpage content as value.
- Shopping-cart contents, product categories, e-commerce details.
- DynamoDB key-value pairs figure.
## 9. Advantages (numbered)
1. Simple key-value method.
2. Excellent performance, optimizable.
3. Highly partitionable, unmatched horizontal scale.
4. Fast in-memory access for small continuous reads/writes, volatile data.
5. Efficient for basic info, simple CRUD, quick lookups.
## 10. Disadvantages / Limitations (numbered)
1. No query language (add/remove only).
2. Values cannot be queried/searched, only key.
3. Suited to infrequent updates/simple queries, not complex manipulation (source WHEN).
## 11. Applications (source-supported only)
WHEN (4): large small continuous R/W; basic info (customer/profile/config); infrequent updates/simple queries/CRUD; volatile fast in-memory.
USE CASES (5):
1. Large-scale session management (tokens/preferences/temp, concurrent users).
2. Cache to accelerate responses (reduce expensive queries).
3. Personal user data (profile/preferences).
4. Recommendations/personalized lists (revenue/engagement).
5. MMOG player sessions (simultaneous real-time).
## 12. Comparison (table only when meaningful)
| Aspect | Key-Value | Relational |
|---|---|---|
| Unit | Key→Value unique | Tables + joins |
| Values | int/string/JSON/array/List/BLOB | Fixed schema types |
| Query | Key only, no language | SQL |
| Scale | Highly partitionable/DynamoDB | Vertical |
## 13. Important Exam Points
- Hash + pointers; scalar vs complex list.
- Key-only line; Retrieve/Delete/Set wording.
- DynamoDB partition line.
- 4 WHEN + 5 cases names.
- Figs numbers.
## 14. Conclusion
Key-Value is hash-keyed, any-value, key-only searchable, partition-scalable store for sessions/cache/personalization/gaming.

---

# Topic 6: Document Data Model and Document Databases
## 1. Introduction
Record = document about one object + metadata; field-value pairs; JSON/BSON/XML; collections with flexible schema; CRUD via API; maps to OOP objects.
## 2. Definition
> Document is record in document database, typically about one object + related metadata. Stores field-value pairs; values string/number/date/array/object. Formats JSON, BSON, XML.
> Collection is group of documents, typically similar contents; flexible — not all same fields; some provide validation to lock down.
## 3. Core Concept
- Flexible schema, dynamic self-describing; vary/modify anytime, avoid migrations; optional validation.
- Distributed/resilient: horizontal cheaper than vertical + replication.
- Query via API/language by ID or field values; indexes increase read performance.
- Intuitive: no decompose/joins/ORM; together-stored → less code, higher performance.
- JSON ubiquitous: lightweight, language-independent, human-readable, superset of rich objects/key-value/tables/geo/time-series/graph nodes-edges.
## 4. Architecture / Components / Fields
| Component | Source |
|---|---|
| Document | Field-value, object+metadata |
| Formats | JSON, BSON, XML |
| Collection | e.g., users; Tom + Donna varying |
| Schema | Flexible; optional validation |
| Query | API CRUD by ID/field + indexes |
| Scale | Distributed horizontal + replication |
| Relational mapping | Users + Likes FK→ID (1-many) + Businesses FK→ID vs embed |
## 5. Working (step-by-step)
CRUD:
1. Create document with unique identifier.
2. Read by ID or field values (add indexes for speed).
3. Update whole or part.
4. Delete from DB.
## 6. Algorithm / Procedure
CRUD procedure above only. Formal algorithm: Not sufficiently covered in the provided material.
## 7. Workflow / Architecture Diagram (ASCII, exam-reproducible)
```
[Object+Metadata] -> [Doc JSON/BSON/XML field-value]
        -> [Collection users: Tom doc, Donna doc (different fields)]
        -> [API: Create(ID) Read(ID/field+index) Update(whole/part) Delete]
        -> [Distributed + Replicated]

Contrast:
REL: Users <-FK- Likes, Users <-FK- Businesses (JOIN)
DOC: User doc embeds likes[] + businesses[] together (NO JOIN)
```
### Diagram Explanation
Docs grouped flexibly, accessed by API, scaled horizontally. Relational splits likes/businesses requiring joins; document embeds together.
## 8. Example (prefer PDF example)
Tom JSON preserved verbatim:
```json
{
 "_id": 1,
 "first_name": "Tom",
 "email": "tom@example.com",
 "cell": "765-555-5555",
 "likes": [
 "fashion",
 "spas",
 "shopping"
 ],
 "businesses": [
 {
 "name": "Entertainment 1080",
 "partner": "Jean",
 "status": "Bankrupt",
 "date_founded": {
 "$date": "2012-05-19T04:00:00Z"
 }
 }
 ]
}
```
Collection `users`; Donna added with different fields (Donna fields: Not sufficiently covered in the provided material). Relational: Likes table FK→Users ID; Businesses FK→Users ID.
## 9. Advantages (numbered)
1. Ubiquitous, intuitive, rapid development (maps to OOP).
2. Flexible schema adapts to requirement change.
3. Rich APIs/query languages.
4. Distributed horizontal + resilient via replication.
5. No decompose/joins/ORM; less code, higher performance.
6. JSON lightweight/independent/readable/superset.
7. Avoid disruptive migrations.
## 10. Disadvantages / Limitations (numbered)
1. Many do not support multi-document ACID transactions.
2. Mitigation: 80%-90% apps won't need multi-document; MongoDB supports multi-document ACID (source).
## 11. Applications (source-supported only)
- E-commerce platforms.
- Content management systems.
- Blogging and Analytics platforms.
- General-purpose database (source strengths conclusion).
## 12. Comparison (table only when meaningful)
| Aspect | Document | Relational |
|---|---|---|
| Model | Field-value, maps to objects | Rows, decompose across tables |
| Joins | None, together-stored | Expensive joins + ORM |
| Format | JSON/BSON/XML superset | Tables |
| Schema | Dynamic, vary, optional validation | Predefined, migrations |
| Query | API ID/field + index | SQL |
| Scale | Horizontal + replication | Primary-secondary/vertical per source |
| Transactions | Many lack multi-doc; MongoDB has; 80-90% no need | ACID across tables |
## 13. Important Exam Points
- Field-value types list; JSON/BSON/XML.
- Collection + Tom values + Donna varying + validation line.
- CRUD 4 lines + indexes.
- 4 features + 3 differentiators.
- Likes/Businesses FK sketch.
- Weakness % + MongoDB line.
## 14. Conclusion
Documents embed related data flexibly as JSON, queried by API, scaled horizontally — intuitive general-purpose alternative where multi-doc ACID rarely needed.

---

# Topic 7: Column-Family / Column-Oriented Data Model
## 1. Introduction
Big-table style column stores; two-level map; vertical organization vs horizontal rows; for analytics/big data; keyspace container.
## 2. Definition
> Column family is big-table style model referred as column stores. Also called two-level map with two-level aggregate: first level keys = row identifier to select aggregate; second level = columns.
> Row key = first column per family, identifier. Then column key (name) + value + timestamp of entry/modification.
> Keyspace holds entire NoSQL store, similar role as schema for relational, but schemaless with design + attributes.
## 3. Core Concept
- Relational fixed rows+columns; wide-column dynamic, each column stored separately; related joined into families stored separately.
- Row-store reads whole rows wasting memory for few-column analytics; column reads only needed columns.
- Same-type columns compress better → faster; aggregates e.g., total yearly sales quickly.
- Missing column does not exist (not NULL); same name lives per row only.
- Types: Standard vs Super (see table).
## 4. Architecture / Components / Fields
| Field | Meaning |
|---|---|
| Keyspace | Entire store container (≈ schema but schemaless) |
| Column family | Cluster of related columns |
| Row Key (L1) | Identifier selecting aggregate |
| Column Key/Name (L2) | Identifies column within row, enables querying |
| Value + Timestamp | Data + entry/modify trace |
| Standard family | Table-like: key=row key → columns by names |
| Super family | Array of columns; super name→several columns; related supers under one row = view across tables for one identifier |
| Products | MariaDB (MySQL fork robust/scalable), Cassandra (heavy loads, highly available), HBase, Hypertable, Druid (analytics); Outbrain, Spotify, Facebook |
## 5. Working (step-by-step)
1. Row Key selects row/aggregate (L1).
2. Column Key selects column within row (L2).
3. Read Value + Timestamp.
4. Related columns grouped into family, families stored separately.
5. Varying rows: different column counts/names/types per row.
## 6. Algorithm / Procedure
Workflow chain above only. Formal algorithm: Not sufficiently covered in the provided material.
## 7. Workflow / Architecture Diagram (ASCII, exam-reproducible)
```
ROW STORE (horizontal): [ID|Name|City] read ALL even if need City only
COLUMN STORE (vertical): City[...] Price[...] read ONE column only

WIDE-COLUMN:
Keyspace
  └─ Family Orders
       ├─ Row99: {productName, price+TS} (no discount = absent, NOT NULL)
       └─ Row100:{productName, discount+TS}
Chain: RowKey(L1) -> ColumnKey(L2) -> Value + Timestamp
```
### Diagram Explanation
Needed columns read directly with compression; absent ≠ NULL; families isolate I/O; keyspace scopes store.
## 8. Example (prefer PDF example)
- Total sales for year aggregation.
- Bigtable lexicographic rows, reversed domains `com.martinfowler` co-locating pages (from distribution section, same mechanism).
- Row99 vs Row100 differing columns illustration above (pattern from source description).
## 9. Advantages (numbered)
1. Scalability: spread over hundreds of machines, massively parallel processing.
2. Compression: good compression, saves storage; infinitely scalable.
3. Very responsive: minimal load, fast queries for big-data/analytics.
## 10. Disadvantages / Limitations (numbered)
1. OLTP inefficient vs OLAP; designed to analyze not update; often RDBMS in backend.
2. Incremental loads inefficient: scan columns→rows→overwrite.
3. Row-specific queries slow: extra scan to locate scattered records; frequent use defeats purpose/performance.
## 11. Applications (source-supported only)
Analytics; data warehouses; high performance/intensive querying; systems maintaining counters; services with expiring usage; heavy write requests.
## 12. Comparison (table only when meaningful)
| Aspect | Row Store | Column Store |
|---|---|---|
| Layout | Horizontal | Vertical, family-separate |
| Schema | Fixed, NULLs | Dynamic, missing=nonexistent |
| Read | Whole row | Needed columns |
| Best | OLTP/row queries | OLAP/aggregate/big-data |
| Key | PK | Row+Column+Timestamp |
| Container | Schema/Table | Keyspace/Family |
| Scale | Vertical | Parallel scale-out |

| Standard | Super |
|---|---|
| Table-like key→columns | Array view-across-tables for one identifier |
## 13. Important Exam Points
- Two-level map wording; Row/Column/Timestamp order.
- Keyspace ≈ schema but schemaless.
- Standard vs Super definitions.
- 3 adv / 3 dis verbatim.
- Product names + platforms.
- Missing ≠ NULL.
## 14. Conclusion
Column families store columns vertically with row+column+timestamp keys in keyspaces for compressed, parallel analytics — poor for OLTP/row lookups.

---

# Topic 8: Graph-Based Data Model (incl. Semantic / RDF)
## 1. Introduction
Focuses on relationships; nodes + first-class edges; overcomes JOIN overhead; usually alongside traditional DBs; semantic RDF adds inference/ontologies.
## 2. Definition
> Graph stores data in nodes connected by edges. Widely used for huge complex multidimensional aggregates with many interconnections.
> Element stored as node e.g., person in social graph; connections = links/relationships first-class directly stored. Relational links implied via data.
> Semantic graph = RDF triplestore integrating heterogeneous sources, linking datasets, inferring new knowledge; relationship-centered analytics/discovery.
## 3. Core Concept
- Optimized to capture/search connections, overcoming multi-table JOIN overhead.
- Very few systems survive solely on graph → run alongside traditional DBs.
- Uses: fraud, social, knowledge graphs; also social interconnections, fraud, Networks/IT.
- Semantic: massive schema-less real-time; no whole-schema change for new source (vs relational anew); ontologies = rich semantic schema; flexible + logical models without changing data (best of both).
## 4. Architecture / Components / Fields
| Element | Description |
|---|---|
| Node | Entity e.g., person |
| Edge/Link | First-class relationship directly stored |
| Relational contrast | Implied links, JOINs |
| Semantic triple | Subject–Predicate–Object + ontology rule → inferred triple |
| Ontology | Rich semantic schema, logical models without data change |
## 5. Working (step-by-step)
1. Model entities as nodes.
2. Store relationships as edges directly.
3. Traverse edges for fraud/social/knowledge queries (real-time).
4. Semantic: ingest heterogeneous sources without schema change → link → infer via ontology.
## 6. Algorithm / Procedure
Not sufficiently covered in the provided material.
## 7. Workflow / Architecture Diagram (ASCII, exam-reproducible)
```
GRAPH: (Martin)-FRIEND->(Pramod); (Martin)-BOUGHT->(Book:NoSQL Distilled)
RELATIONAL: Users JOIN Orders JOIN Products (costly multi-JOIN)

SEMANTIC:
Subject --Predicate--> Object
        + Ontology rule ==> Inferred triple (new knowledge)
```
### Diagram Explanation
Graph traverses stored edges; relational reconstructs via joins. Semantic adds rules to derive triples without remodeling data.
## 8. Example (prefer PDF example)
- Person node in social media graph.
- Fraud detection, social interconnections, Networks/IT operations.
- Heterogeneous integration without changing whole schema.
## 9. Advantages (numbered)
1. Agile, workable structures.
2. Explicit representation of relationships.
3. Real-time output results.
4. Semantic: integrates heterogeneous sources, infers knowledge, no schema-change cost.
## 10. Disadvantages / Limitations (numbered)
1. No standard query language; platform-dependent.
2. Unprofessional for transactional-based systems.
3. Small user base, difficult support.
## 11. Applications (source-supported only)
1. Fraud detection.
2. Digital asset management (scalable track of assets).
3. Network management (alert admin about problems).
4. Context-aware services (e.g., traffic updates).
5. Real-time recommendation engines (better UX).
6. Social networking interconnections; Networks/IT operations; knowledge graphs.
## 12. Comparison (table only when meaningful)
| Aspect | Graph | Relational |
|---|---|---|
| Links | First-class stored edges | Implied via data, JOIN |
| Structure | Agile, explicit | Rigid |
| Speed | Real-time traversal | JOIN overhead |
| Language/Base | No standard, small | Standard SQL, large |
| Deployment | Alongside traditional; best single-server per §2.4.2.1 | Single/distributed |
| Transactions | Graph DBs tend to support ACID like relational (per Consistency section) | ACID |
## 13. Important Exam Points
- Node/edge first-class vs implied.
- JOIN overhead + alongside line.
- RDF triplestore + heterogeneous + inference + ontology best-of-both.
- 3 adv / 3 dis / 5 apps verbatim.
- Single-server preference for graph.
- ACID nuance for graph vs aggregates.
## 14. Conclusion
Graphs store relationships directly for real-time connected analytics, extended by semantic ontologies — powerful alongside relational, weak for pure transactional/standard support.

---

# Topic 9: Schemaless Databases
## 1. Introduction
RDBMS enforces schema at write for performance/quality but truncates undefined details. Schemaless e.g., MongoDB stores natural varying JSON docs, schema in app code.
## 2. Definition
> Traditional RDBMS well-defined via schema (tables/rows/views/indexes/relationships) enforced at write. Schemaless e.g., MongoDB has no up-front constraints; each document created with partial schema to aid retrieval; formal schema applied in app code protecting raw data for rapid transformation.
> Any formatted or not data in non-tabular NoSQL; system namespace has explicit collections+indexes; collections implicit/explicit; indexes explicit.
## 3. Core Concept
- JSON-style docs with varying fields/types per field.
- No truncation: each item own document + partial schema, raw untouched.
- Relational: non-conforming metadata truncated/removed at write, unrecoverable.
- Future-proof: accept unused types; grow with needs.
## 4. Architecture / Components / Fields
| Element | Schemaless | RDBMS contrast |
|---|---|---|
| Constraint | No up-front | Enforced at write |
| Document | Varying fields/types | Heavily formatted to table |
| Schema location | Partial per doc + formal in app | In DB |
| Namespace | Explicit collections+indexes | Tables/rows/views/indexes/relationships |
| Creation | Collections implicit/explicit; indexes explicit | Predefined |
## 5. Working (step-by-step)
1. Save item as own JSON doc with its fields.
2. Keep raw untouched with partial schema.
3. Apply formal rules in app code.
4. Transform rapidly as needs change; add nodes to scale.
## 6. Algorithm / Procedure
Not sufficiently covered in the provided material.
## 7. Workflow / Architecture Diagram (ASCII, exam-reproducible)
```
RDBMS WRITE: Record --schema--> TRUNCATE non-conforming (LOST forever)
SCHEMALESS: Doc1{likes[]} Doc2{cell,businesses[]} -> stored raw in users
            + App-code schema protects/transforms
            Types: any; Scale: add nodes
```
### Diagram Explanation
Relational strips to fit; schemaless preserves raw varying docs, discipline moved to application.
## 8. Example (prefer PDF example)
Collection with varying sets/fields/types (pattern like Tom vs Donna); MongoDB namespace collections/indexes.
## 9. Advantages (numbered)
1. Greater flexibility over data types; any type for unstructured analytics.
2. No predefined schemas; future-proof growth.
3. No truncation; every detail available.
4. Suitable for real-time analytics (IoT sensor readings) and ML/AI automated actions.
5. Enhanced scalability/flexibility: graph/wide-table choice, query/report/model however, add nodes.
## 10. Disadvantages / Limitations (numbered)
Not sufficiently covered in the provided material.
## 11. Applications (source-supported only)
Big-data analytics on unstructured; real-time IoT; machine learning / artificial intelligence operations.
## 12. Comparison (table only when meaningful)
| Aspect | RDBMS | Schemaless (MongoDB) |
|---|---|---|
| Schema | Enforced, truncate | Partial per doc, raw preserved |
| Definition | Predefine + migrations | Dynamic self-describing |
| Uniformity | Uniform | Varying |
| Loss | Truncated at write unrecoverable | No truncation |
## 13. Important Exam Points
- Enforced-at-write vs app-code line.
- Partial schema + truncation loss lines.
- JSON varying + namespace rules.
- 5 benefits headings.
- MongoDB as example.
## 14. Conclusion
Schemaless preserves raw varying data with app-level schema for flexible, future-proof, real-time/ML-ready scaling.

---

# Topic 10: Materialized Views
## 1. Introduction
Precomputed DB object caching query results to cut repeated parse/validate/plan/optimize/execute cost, especially large DB/small result or frequent access.
## 2. Definition
> Materialized view contains results derived from query; replica of target master from particular moment; precomputed, periodically caches results.
> View = virtual relation acting as actual, NOT logical model part; tuples NOT stored, generated each access; only query stored; unlimited custom virtual.
> Materialized = results STORED. SQL provides no standard; vendors custom extensions. Maintenance = keeping updated.
## 3. Core Concept
- Forms: local copy of remote data; join product; aggregate-function summary/summary.
- First by Oracle, every version from 8i; also PostgreSQL, SQL Server, Sybase SQL Anywhere, Big Query.
- Modeling: Forward (generate SQL), Reverse (import+parse+relationships), Complete Compare (sync model↔DB); box with rounded corners; relationship references columns.
- Naming: `<MaterializedViewColumnName>:<SourceTableName>.<SourceColumnName>` for refs; `<MaterializedViewColumnName>:<expression>` for expressions; default = source name until edited; drag creates col+relationship; delete source deletes MV cols; migrate via on-diagram/Views editor.
## 4. Architecture / Components / Fields
| Item | Detail |
|---|---|
| View | Virtual, recomputed, query stored |
| MV | Stored snapshot, fast stale |
| Maintenance 3 | Immediate; On-access; Periodic |
| Cost saved | CPU/memory/opportunity |
| Support | Oracle 8i+, PostgreSQL, SQL Server, Sybase, BigQuery |
| Limits | Read-only; no keys/constraints/triggers/articles |
## 5. Working (step-by-step)
Maintenance choice:
1. Immediate: base update → MV now.
2. On-access: query → refresh then return.
3. Periodic: timer every N refreshes.
## 6. Algorithm / Procedure
Maintenance procedure above only. CREATE syntax commands: Not sufficiently covered in the provided material. (Source shows placeholders without code.)
## 7. Workflow / Architecture Diagram (ASCII, exam-reproducible)
```
BASE: Employees + Departments
[VIEW: virtual, recompute each access = slow fresh]
[MV: stored snapshot = fast stale + storage/refresh cost]
MAINT: Immediate | On-access | Periodic
```
### Diagram Explanation
View always fresh but costly; MV trades freshness for speed, refreshed by 3 policies.
## 8. Example (prefer PDF example)
- Employees + Departments → employees of particular department.
- Total sales + total revenue → revenue per sale in real-time.
## 9. Advantages (numbered)
1. Improve performance by precomputing expensive operations.
2. Increase speed on very large databases.
3. Efficiently execute expensive queries/parts.
4. Useful when frequently accessed or base huge/result small (saves computation).
5. In memory updated only when necessary → reduces overall costs.
## 10. Disadvantages / Limitations (numbered)
1. Not every database supports.
2. Read-only.
3. Cannot create keys, constraints, triggers, articles.
4. Storage cost + updation overheads.
5. Staleness between refreshes (implied by replica-moment + maintenance).
## 11. Applications (source-supported only)
Frequent-access queries; huge base/small result; remote-copy, join, aggregate-summary reuse.
## 12. Comparison (table only when meaningful)
| Aspect | View | Materialized View |
|---|---|---|
| Storage | Virtual, not stored | Stored/precomputed |
| Stored | Query only | Result |
| Freshness/Cost | Fresh costly | Fast stale + storage/refresh |
| Standard | Standard concept | No SQL standard, vendor extension |
## 13. Important Exam Points
- Replica-moment + 3 content types.
- View vs MV storage lines.
- 3 maintenance names.
- Pros/cons verbatim + Oracle 8i list.
- Naming conventions + rounded box + drag/delete rules.
- CREATE gap — do not invent.
## 14. Conclusion
MVs store query replicas for fast reuse at storage/refresh cost, maintained immediately, on-access or periodically.

---

# Topic 11: Distribution Models — Single, Sharding, Master-Slave, Peer-to-Peer, Combined
## 1. Introduction
Driver: run on large cluster. Scale-up (bigger server) difficult/expensive → scale-out (cluster) appealing. Aggregate natural unit. Benefits at complexity cost; not unless compelling.
## 2. Definition
> Replication: same data copied over multiple nodes. Sharding: different data on different nodes. Orthogonal: use either/both. Forms: master-slave and peer-to-peer. Order: single → master-slave → sharding → peer-to-peer.
## 3. Core Concept
- Single Server: simplest, most recommended; one machine all R/W; eliminates complexities; easy ops/reasoning. Graph best single; if mostly aggregates, single doc/KV worthwhile. Quote: if we can get away without distributing, always single.
- Sharding: different users→different nodes; 10 servers →10% each; clump together-accessed (aggregate unit); place near physical access (Boston→eastern US DC); even load; sequential together; Bigtable lexicographic + reversed `com.martinfowler`; historic app logic → now auto-sharding (DB allocates+routes). Improves read+write (vs replication+caching mostly reads) → horizontal write scale. Alone little resilience; node fail = shard unavailable; only its users suffer but missing bad; commodity → likelier fail → alone likely decreases resilience. Intended-shard DBs cluster from start; others start single, shard when clearly out of headroom.
- Master-Slave: one master/primary authoritative updates, slaves/secondaries sync. Read-intensive scale (add slaves route reads; limited by master propagation; poor heavy-write). Read resilience (master fail→slaves reads; writes blocked till restore/new master; replica speeds recovery; hot backup even without scale). Election manual (configure) vs automatic (elect, auto appoint on fail). Need separate R/W paths (separate connections, often unsupported); test by disabling writes. Dark side inconsistency: different slaves different values; worst cannot read own write; hot-backup loss if not propagated.
- Peer-to-Peer: no master, all equal accept writes; any loss still access. Ride failures, add nodes → performance. Biggest consistency; write-write conflict same record simultaneously; read inconsistency transient, inconsistent writes forever.
- Combined: master-slave+sharding = multiple masters overall, each item single master (master for some/slave for others or dedicated). P2P+sharding common for column-family; 10s/100s nodes; start replication factor 3, each shard on 3 nodes; fail → rebuild on others.
## 4. Architecture / Components / Fields
| Model | Topology | Helps | Weakness |
|---|---|---|---|
| Single | 1 machine | Simplicity | No scale |
| Sharding | Different data per node | Read+write | Resilience down alone |
| Master-Slave | Master→Slaves fan-out | Reads, hot backup | Master bottleneck/SPOF, heavy-write poor |
| P2P | Mesh all R+W | Reads+writes, any fail survives | Permanent write-write |
| Combined | Shards × replicas; RF=3 | Both | Complexity |
## 5. Working (step-by-step)
1. Prefer single if model fits.
2. For read scale: add slaves, route reads to slaves.
3. For write scale: shard aggregates by access/locality/load.
4. For full resilience: P2P mesh + sharding RF=3.
5. Test R/W separation; elect/appoint masters.
## 6. Algorithm / Procedure
Not sufficiently covered in the provided material. (No formal election/repair pseudocode; only steps above.)
## 7. Workflow / Architecture Diagram (ASCII, exam-reproducible)
```
SINGLE: Client -> [Single Server all R/W]

SHARDING: Users A,B -> N1 Shard1 (Boston/east)
          Users C,D -> N2 Shard2 (west)  10 nodes =10% each

MASTER-SLAVE: writes->[MASTER]--replicate-->[S1][S2]; reads->M/S1/S2

P2P MESH: [P1]<->[P2]<->[P3] all R+W, client any node

COMBINED RF=3: Shard1 on N1,N2,N3; Shard2 on N2,N3,N4 ...
```
### Diagram Explanation
Single central; sharding splits by user/locality; master fans out; P2P meshes; combined replicates each shard thrice.
## 8. Example (prefer PDF example)
- Boston orders→eastern US data center.
- `com.martinfowler` reversed-domain co-location.
- 10 servers 10% each.
- Hot backup: all to master, slave standby.
- RF=3 column-family cluster.
## 9. Advantages (numbered)
1. Larger data capacity.
2. Greater read/write traffic handling.
3. More availability vs slowdowns/breakages.
4. Sharding: read+write scale; auto-sharding ease.
5. Master-slave: read scale + read resilience + fast recovery.
6. P2P: survive any node, easy add for performance.
## 10. Disadvantages / Limitations (numbered)
1. Cluster complexity; not unless compelling.
2. Sharding alone decreases resilience; partial missing.
3. Master bottleneck/SPOF; heavy-write poor; inconsistency lag; lost updates.
4. P2P permanent write-write conflicts.
5. Need separate R/W paths; election/config burden.
## 11. Applications (source-supported only)
- Read-intensive datasets (master-slave).
- Write-heavy horizontal scale (sharding/P2P).
- Graph mostly single-server; aggregate doc/KV single when suitable.
- Column-family P2P+sharding clusters.
## 12. Comparison (table only when meaningful)
| Aspect | Replication | Sharding |
|---|---|---|
| Data | Same many nodes | Different different nodes |
| Helps | Reads/availability | Reads+writes |
| Resilience | Up | Alone down |
| Combine | Orthogonal | Orthogonal |

| Master-Slave | Peer-to-Peer |
|---|---|
| One writer | All writers |
| Read scale | Read+write scale |
| Bottleneck+SPOF | No SPOF |
| Read resilience/hot backup | Full resilience |
| Transient lag | + permanent write-write |
| Manual/auto election | Equal weight |
## 13. Important Exam Points
- Scale-up vs scale-out wording; orthogonal line.
- Single preference quote + graph best.
- 10%/Boston/`com.martinfowler`/auto wordings.
- Hot backup, election, R/W paths, RF=3.
- Write-write forever vs transient read.
## 14. Conclusion
Distribute by copying (replication) and/or splitting (sharding); single when possible, master for reads, sharding/P2P for writes, RF=3 combined for large column stores — all at consistency/complexity cost.

---

# Topic 12: Consistency, CAP, Relaxing Consistency/Durability, Quorums
## 1. Introduction
Biggest RDBMS→cluster change is consistency thinking. RDBMS strong; NoSQL CAP + eventual; tunable per operation; handle gracefully.
## 2. Definition
> Consistency level amid concurrent R/W. Unlike ACID, prioritize scalability/availability/partition tolerance per CAP (Consistency, Availability, Partition Tolerance). Many offer tunable per-operation balance vs performance.
> Availability (CAP): if you can talk to node, it can R+W. Partition tolerance: survive breakages splitting cluster into partitions unable to communicate = split brain. Single-server = CA (no partition; one node can't partition; if up available).
## 3. Core Concept
- Update: Martin+Pramod phone write-write conflict; server serializes e.g., alphabetical Martin then Pramod; without control Martin lost update (Pramod based on pre-Martin applied after). Pessimistic = prevent via write locks single client; Pramod sees Martin first. Optimistic = let occur detect+sort via conditional update test; Martin succeeds, Pramod fails→re-read/retry. Both need consistent serialization; P2P may order differently → different peer values.
- Read/Eventual: after write not immediately propagated; delay reconcile; shortly-after may be stale until converge; with time + no further writes all converge; depends network/load/impl. Uses: social likes/comments order; analytical big-data delay ok; collaborative concurrent edits.
- Logical: different items make sense together. RDBMS via transactions. "NoSQL no transactions" mostly wrong: mainly aggregate-oriented; graph supports ACID like relational. Aggregates atomic within single aggregate (e.g., order+delivery+line items in one order safe). Across aggregates → inconsistency window (time of inconsistent reads). SimpleDB usually <1s.
- Replication 5: Strong (all sync, any read most recent like ACID; high latency, low availability on partition/fail); Eventual (temp out-of-sync async converge, stale; better availability/performance); Causal (middle; causally related same order all replicas; unrelated may differ); Session (consistent within same session; across sessions may differ); Read-your-writes (client sees own writes immediately).
- Relaxing: less strict for scale/availability/performance at temp inconsistency cost. CAP impossible all 3 amid partitions → sacrifice strong for availability+partition tolerance.
- Durability: mostly in-memory + periodic flush → responsive; crash loses since last flush.
- Quorums: minimum nodes/replicas in R/W for consistency+availability tolerating failures/partitions; primarily replicated DBs. Read: Strong Read all → most recent but higher latency; Eventual Read subset → stale but better availability/latency. Write: Strict/Synchronous all acknowledge → strong but higher latency; Sloppy/Asynchronous subset → higher availability/lower latency eventual. Choice by model/fault tolerance/C-A-P trade-offs.
## 4. Architecture / Components / Fields
| Type | Options |
|---|---|
| Update control | Pessimistic locks vs Optimistic conditional |
| Read | Eventual converge (<1s e.g.) |
| Logical scope | Single-aggregate atomic; graph ACID |
| Replication 5 | Strong/Eventual/Causal/Session/Read-your-writes |
| CAP | C-A-P; split-brain; single=CA |
| Quorums | Read Strong/Eventual; Write Strict/Sloppy |
## 5. Working (step-by-step)
1. Serialize concurrent writes (single order).
2. Lock (pessimistic) or test-and-retry (optimistic).
3. Propagate async; allow window (<1s typical cited).
4. Read may be stale; converge with time.
5. Tune Strong vs Eventual, Strict vs Sloppy per operation.
## 6. Algorithm / Procedure
Pessimistic vs Optimistic steps + Immediate/On-access/Periodic analog for MV (not quorum math). Quorum math formulas (W+R>N etc.), formal CAP proof: Not sufficiently covered in the provided material.
## 7. Workflow / Architecture Diagram (ASCII, exam-reproducible)
```
UPDATE: Martin+ Pramod read old phone --> both write diff format
        --serialize Martin then Pramod--> Pramod overwrites (LOST)
        Fix: LOCK (prevent) OR CONDITIONAL TEST (detect+retry)

SPLIT-BRAIN: [N1--N2] X break X [N3--N4] => Group A || Group B
SINGLE = CA (can't partition)

QUORUM KNOB: STRONG(all) accurate+slow <--tunable--> EVENTUAL(subset) fast+stale
```
### Diagram Explanation
Concurrent writes need ordering; partitions force CAP choice; quorum size trades accuracy for speed/availability.
## 8. Example (prefer PDF example)
- Martin/Pramod telephone formats, alphabetical serialization, lost update.
- Social likes/comments, big-data analytics, collaborative edits.
- Order total written, delivery not yet → mismatch (logical).
- Replicas different values figure; SimpleDB <1s.
## 9. Advantages (numbered)
1. Tunable per-operation balance.
2. Better availability/performance via eventual/sloppy/subset.
3. Causal/session/read-your-writes middle options.
4. Single-aggregate atomicity without global transactions.
## 10. Disadvantages / Limitations (numbered)
1. Temporary inconsistency/staleness; cannot read own write worst case.
2. P2P different order → divergent values; inconsistent writes forever.
3. Strong costs latency/availability on partition/fail.
4. In-memory flush risks loss since flush.
5. Must design app to handle gracefully.
## 11. Applications (source-supported only)
Social platforms; analytical big-data processing; collaborative editing — where immediate cross-replica sameness not critical.
## 12. Comparison (table only when meaningful)
| Strong | Eventual |
|---|---|
| Immediate all | Converge (<1s cited) |
| High latency, low availability on partition | Low latency, high availability |
| Integrity critical | Social/analytics/collab |

| Pessimistic | Optimistic |
|---|---|
| Locks prevent | Conditional detect+retry |
## 13. Important Exam Points
- CAP expansion + availability/partition wordings + CA.
- Martin/Pramod + lost + pessimistic/optimistic.
- Eventual definition + 3 uses.
- Logical single-atomic/graph ACID/<1s.
- 5 replication models distinctions (causal vs session vs read-your-writes).
- Flush loss; Strong/Eventual + Strict/Sloppy.
- No invented formulas.
## 14. Conclusion
Relax strong consistency/durability via tunable quorums for scale/availability, accepting windows/staleness handled by app logic.

---

# Topic 13: Cassandra — Architecture, Data Model, Keyspaces, Partitioning, Replication, Consistency, Fault Tolerance
## 1. Introduction
Popular distributed NoSQL for scalability, fault tolerance, HA; large data across commodity nodes; flexible schema; excellent R/W; wide-column/distributed multi-dimensional map; Java, Apache; Dynamo + Bigtable roots; Facebook origin; users Facebook/Twitter/Cisco/Rackspace/eBay/Netflix; for time-series/real-time where RDBMS fails.
## 2. Definition
> Open-source wide-column NoSQL to handle large data across many commodity servers with high availability, no single point of failure.
> Design goal: big-data workloads across nodes without SPOF. Peer-to-peer all nodes same role independent yet interconnected; any node accepts R/W regardless of location; down node → others serve.
> Implements Dynamo-style replication (Amazon Dynamo) + more powerful column-family model (Google Bigtable). Created at Facebook. Column-oriented.
## 3. Core Concept
8 features:
1. Distributed: hash on PK partitions, subset per node, add nodes horizontal.
2. Column Families (Tables): analogous tables, different columns per row, no fixed schema.
3. Composite Keys: multi-col PK → multi-dim querying flexibility.
4. Columns/Rows: multiple columns, different names/types same family, unique PKs hash-distributed.
5. Wide Rows: unlimited columns → large data, high-speed R/W.
6. Consistency Levels: tunable R/W balance vs performance.
7. No SPOF: replicated multiple nodes → withstand failures.
8. Secondary Indexes: non-PK queries efficient.
## 4. Architecture / Components / Fields
| Term | Source |
|---|---|
| Node | Basic component where data stored, e.g., IP 10.0.0.7 keyspace→tables |
| Data Centre | Collection nodes `DC=N1+N2+N3` |
| Cluster | Collection DCs `C=DC1+DC2+DC3` (duplicated in source) |
| Hierarchy | Table/keyspace ⊂ Node ⊂ DC ⊂ Cluster |
| Keyspace | Holds entire store (≈ schema but schemaless); Node holds keyspace→tables |
| Table | Column family |
| Row/Column | Row Key + Column Key + Value + Timestamp; varying per row |
| Partitioning | Hash function on primary key → token → node; subset per node |
| Replication | Dynamo-style, no SPOF; copies multiple nodes; RF=3 good start (from combined section) |
| Consistency | Tunable levels for R/W (exact ONE/QUORUM/ALL: Not sufficiently covered in the provided material; source gives CONSISTENCY TWO example) |
| Fault tolerance | Any node serves; down served elsewhere; replica speeds recovery |
| Coordinator | Node accepting client request for operation |
## 5. Working (step-by-step)
Read (3):
1. Direct: coordinator → one replica.
2. Digest: contact replicas per consistency e.g., CONSISTENCY TWO = any two nodes in DC acknowledge.
3. Read Repair background if inconsistent → push most recent.
Write (3):
1. Dump into commit log first (durability).
2. Insert into table + MemTable in-memory till full.
3. Threshold → flush to SSTable disk.
## 6. Algorithm / Procedure
Read Direct→Digest→Repair + Write Commit→MemTable→SSTable only. Exact CQL/level pseudocode: Not sufficiently covered in the provided material.
## 7. Workflow / Architecture Diagram (ASCII, exam-reproducible)
```
RING: [N1]==[N2]==[N3]==[N4]==(back to N1) equal, no master
PK --hash--> token --> Owner Node + replicas next N
Any node = Coordinator accepts R/W

HIERARCHY: Table/keyspace ⊂ Node[10.0.0.7] ⊂ DC=N1+N2+N3 ⊂ C=DC1+DC2+DC3

READ: Client->Coordinator --Direct A; --Digest B,C (TWO); --Repair if mismatch
WRITE: Client->Coordinator->Commit Log->MemTable--(threshold)-->SSTable
```
### Diagram Explanation
Hash distributes; all peers equal; reads reconcile via digest/repair; writes persist via log/memory/flush.
## 8. Example (prefer PDF example)
- Node 10.0.0.7; DC/N1+N2+N3; C/DC1+DC2+DC3.
- CONSISTENCY TWO = any two nodes acknowledge.
- Commit→MemTable→SSTable figure.
## 9. Advantages (numbered)
1. Scalable (add nodes, hash partitions).
2. Fault-tolerant, no SPOF, P2P any serves.
3. Consistent (source lists as point) + tunable.
4. Column-oriented wide rows unlimited.
5. Flexible no fixed schema; composite keys; secondary indexes.
6. High availability, excellent R/W, low-latency massive scale.
7. Commodity servers, Dynamo+Bigtable proven roots.
## 10. Disadvantages / Limitations (numbered)
Not sufficiently covered in the provided material.
## 11. Applications (source-supported only)
1. Real-time big-data workloads.
2. Time-series management.
3. High-velocity device consumption/analysis.
4. Media streaming (music/movies).
5. Social media unstructured input/analysis.
6. Online retail carts/transactions.
7. Real-time analytics.
8. Online gaming messaging.
9. SaaS web-services apps.
10. Online portals e.g., healthcare provider/patient.
11. Most write-intensive systems.
## 12. Comparison (table only when meaningful)
| Aspect | RDBMS | Cassandra |
|---|---|---|
| Model | Normalized joins fixed | Wide-column multi-dim, families flexible |
| Scale | Vertical CA | Horizontal hash |
| Failure | SPOF possible | No SPOF P2P any serves |
| Design | Relational | Dynamo+Bigtable, Facebook, Apache Java |
| Schema | Fixed | Flexible, wide rows, composite, secondary index |

| Read | Write |
|---|---|
| Direct+Digest+Repair | Commit→MemTable→SSTable |
| Most-recent across replicas | Saved+buffered+persisted |
## 13. Important Exam Points
- Dynamo/Bigtable/Facebook/Java/Apache/no-SPOF/P2P lines.
- 8 features names.
- Node/DC/Cluster formulas + coordinator.
- Read/Write 3 steps + TWO meaning.
- 11 apps list.
- Users 6 names.
- Level names gap.
## 14. Conclusion
Cassandra hashes PKs over equal peers with column families, tunable reads/writes via log/memory/tables, replicated for scale/HA/write-heavy real-time use.

---

# Topic 14: Cassandra Data Modeling — Query-Driven, Sizing, Bucketing, Tools
## 1. Introduction
RDBMS normalized FKs/joins table-driven; Cassandra query-driven: access patterns/queries determine structure → table per query. Hotel reservation domain illustrates concept→queries→logical→physical→evaluate→refine.
## 2. Definition
> Data modeling = identifying entities + relationships. Cassandra modeling query-driven; queries determine organization then tables.
> Analysis considers Partition Size, Data Redundancy, Disk space, Lightweight Transactions (LWT).
## 3. Core Concept
Domain: hotels/guests/rooms/rates/availability/reservations/POIs (parks/museums/galleries/monuments)/geolocation maps/mashups/distances. RDBMS join tables: hotels-POI, rooms-amenities, rooms-availability, guests-rooms via reservation (many-many).
Queries:
- Q1 near-POI hotels; Q2 hotel info name/location; Q3 POIs near hotel; Q4 available room date range; Q5 rate+amenities.
- Q6 by confirmation; Q7 by hotel/date/guest; Q8 all by guest; Q9 guest details.
Workflow boxes unlock next via keys (e.g., view-near-POI → hotel key → Q2; book → reservation → later queries).
Logical: table per query e.g., `hotels_by_poi`; naming `primary_by_related`; PK = partition K + clustering C↑/C↓ for uniqueness/sort; determines volume/disk/read speed; extra attrs; static if same per partition; K/C symbols; lines = supported queries.
Physical: CQL types basic/collections/UDTs; extra UDTs simplify; keyspace/static/secondary visuals; size+test+adjust; Chebotko diagrams.
## 4. Architecture / Components / Fields
| Stage | Output |
|---|---|
| Conceptual | Hotels/guests/rooms/POI/geo |
| Queries | Q1-Q9 + workflow |
| Logical | Table-per-query K/C/static |
| Physical | CQL/UDT/keyspace/index |
| Evaluate | Nv/St |
| Refine | Bucket/shard |
| Tools | Hackolade/CQL+Chebotko; Kashlev automates + patterns; DevCenter schema/run/trace (no longer actively supported); IDE IntelliJ/NetBeans; Warning JDBC/ODBC-as-SQL |
## 5. Working (step-by-step)
Logical:
1. Name `primary_by_related` e.g., hotels_by_poi.
2. Add partition K from query attrs + clustering C↑/C↓ for uniqueness/sort.
3. Add extra attrs; mark static if per-partition constant.
Physical: assign CQL types/collections/UDTs; designate keyspace/static/index; size/test/adjust.
Refine: if too large add col to PK or sharding key (app logic); or bucket e.g., month int.
## 6. Algorithm / Procedure
Source formulas preserved verbatim:
```
Nv=Nr(Nc−Npk−Ns)+Ns
```
Nv cells/partition; Ns static; Nr rows; Nc cols; Npk PK cols; per-row = Nc−Npk−Ns.
St: sum partition-key (ck) + static (cs) + [clustering (cc)+regular (cr) ×Nr] + metadata (Nv×tavg≈8B timestamps etc., sizeOf()=CQL bytes). Exact St rendered image: Not sufficiently covered in the provided material.
Worked `available_rooms`: no static 0; clustering date 4B + room short 2B =6B; regular bool 1B →7B×73,000=511,000B 0.51MB; metadata 73k×8=0.58MB; total small fits single node, no strain (Cassandra 3.0+; varies custom timestamp/TTL).
Naming:
```
<MaterializedViewColumnName>: <SourceTableName>.<SourceColumnName>
<MaterializedViewColumnName> : <expression>
```
Default = source name until edited.
## 7. Workflow / Architecture Diagram (ASCII, exam-reproducible)
```
Concept(hotels/guests/rooms/POI/geo) -> Q1-Q9 + Workflow boxes/keys
  -> Logical table-per-query K/C/static (hotels_by_poi)
  -> Physical CQL/UDT/keyspace/index
  -> Evaluate Nv/St (73k ->0.51+0.58MB)
  -> Refine: add date to PK (too small) OR bucket month int (moderate)

ORIGINAL: Partition=Hotel (huge) vs BUCKETED: Partition=Hotel+Month (moderate)
```
### Diagram Explanation
Queries drive tables; keys control partition size; sizing math validates fit; bucketing balances too-large vs too-small.
## 8. Example (prefer PDF example)
- `hotels_by_poi` naming.
- Available_rooms 73k math above.
- Add date to PK → per-hotel-per-date much smaller maybe too small, consecutive days separate nodes.
- Bucket month int partially duplicative of date but groups without too-large.
- Links: `https://cassandra.apache.org/doc/latest/cassandra/data_modeling/intro.html` + `https://cassandra.apache.org/doc/latest/cassandra/getting_started/drivers.html` (code: Not sufficiently covered in the provided material; Lumify named-only: Not sufficiently covered in the provided material).
## 9. Advantages (numbered)
1. Query-driven fits read patterns; touch single/minimum partitions.
2. K/C/static/UDT/index expressiveness.
3. Sizing prevents oversize; bucketing controls distribution.
4. Tools automate/validate/trace.
## 10. Disadvantages / Limitations (numbered)
1. Wide partitions may hit built-in limits.
2. Sharding key needs extra app logic; bucket duplicates data (month vs date).
3. Too-small partitions scatter consecutive days across nodes.
## 11. Applications (source-supported only)
Hotel reservation shopping + booking workflow (Q1-Q9) illustrative.
## 12. Comparison (table only when meaningful)
| Relational | Cassandra |
|---|---|
| Normalized+FK+joins, table-driven | Query-driven table-per-query, denormalized K/C/static/UDT/index, partition-aware |

| CQL-native tools | JDBC/ODBC-as-SQL |
|---|---|
| Reinforce best practices | Avoid; treats as relational SQL |
## 13. Important Exam Points
- RDBMS vs query-driven line; 4 analysis items.
- Q1-Q9 wordings; hotels_by_poi; K/C↑↓/static.
- Nv formula + symbol meanings + 73k numbers.
- Bucket vs shard wordings.
- 4 tools + DevCenter unsupported + JDBC warning + 2 URLs.
## 14. Conclusion
Model queries first into K/C tables, validate with Nv/St, bucket to fit single node — tool-assisted, CQL-native.

---

# Potential 15-Mark Questions — UNIT II

| Rank | Potential 15-Mark Question | Priority |
|---|---|---|
| 1 | Explain NoSQL definition, characteristics and key features with distributed concept and JSON example. | Very High |
| 2 | Compare SQL vs NoSQL with retail example, scaling, sharding and history. | Very High |
| 3 | Explain Aggregate Data Models (4 types) with E-commerce build steps, JSON and single vs separate rule. | Very High |
| 4 | Explain Key-Value model: hash, ops, DynamoDB, WHEN (4) and use cases (5). | Very High |
| 5 | Explain Document model/databases: collections, CRUD, Tom example vs relational, 4 features, 3 differentiators, strengths/weakness. | Very High |
| 6 | Explain Column-Family/Column-store: two-level map, keyspace, workflow, Standard vs Super, 3 adv/3 dis, products. | Very High |
| 7 | Explain Graph (+Semantic/RDF/ontology) with nodes/edges vs JOIN, 3 adv/3 dis, 5 apps. | Very High |
| 8 | Explain Schemaless databases (MongoDB): partial schema, truncation, namespace, 5 benefits with comparison. | High |
| 9 | Explain Distribution models: single, sharding, master-slave, P2P, combined (RF=3) with diagrams. | Very High |
| 10 | Explain Consistency, CAP, relaxing consistency/durability, quorums with Martin/Pramod and 5 replication models. | Very High |
| 11 | Explain Cassandra architecture/data model: 8 features, Node/DC/Cluster, partitioning/replication, read/write paths, 11 applications. | Very High |
| 12 | Explain Cassandra query-driven modeling: Q1-Q9, hotels_by_poi, K/C/static, Nv/St sizing, bucketing, tools. | High |
| 13 | Explain Materialized Views: view vs MV, 3 maintenance, pros/cons, naming, Oracle 8i support. | Medium |

*Do NOT claim any will definitely appear.*

---

# High / Very High 15-Mark Question-wise Answer Plans

## Q1 — NoSQL definition/features/distributed/JSON
- **Answer Structure chain:** NoREL/Strozz98 + 4 data kinds → JSON/no-schema/no-joins → distributed copies/offline line → contextual choice → 4 features (nodes-share/server-perf/flexible/master-place) → cloud/big/mobile/web closing + distributed diagram.
- **Must-Draw Diagram:** Massive → JSON no-schema → S1/S2/S3 → available/reliable.
- **Must-Remember Keywords:** NoREL, Carl Strozz 1998, polymorphic, JSON document, distributed remote/local, contextual, master place.
- **Must-Write Points:** Gigabyte Twitter/Facebook/Google; same data stored differently; part offline rest runs; performance/ease.

## Q2 — SQL vs NoSQL retail/scaling/history
- **Answer Structure chain:** Hierarchical tree limits → RDBMS tables+SQL merge → e-commerce need → retail Customer/Order/Product + IDs + memory → vertical HW limit → NoSQL no-tables + sharding/HA horizontal 2+ → not replaces.
- **Must-Draw Diagram:** JOIN IDs vertical vs shard S1|S2 horizontal.
- **Must-Remember Keywords:** tree-like proprietary, CustomerID/OrderID, significant memory, vertical HW-limited, built-in sharding+HA, divide across 2+.
- **Must-Write Points:** History chain; IDs verbatim; complement line.

## Q3 — Aggregates 4 types + E-commerce JSON
- **Answer Structure chain:** Aggregate unit/ACID-boundary/any-machine/sacrifice-one/OLAP/within-efficient → 4-row table (access/structure/uses + figs) → build 5 steps (mains/contents/3×/no-format/single-vs-separate) → JSON verbatim → rule.
- **Must-Draw Diagram:** Customer+Order with 3× address; single vs separate options.
- **Must-Remember Keywords:** unit, ACID boundary, OLAP, two-level map, nodes+edges, 3× address, content-specific.
- **Must-Write Points:** Martin/Chicago/99/27/32.45/NoSQL Distilled/ccinfo/txnId; Figs 2.1.2.1-6.

## Q4 — Key-Value hash/DynamoDB/WHEN/cases
- **Answer Structure chain:** Key/encrypted → hash+pointer scalar/complex → key-only/no-language → Retrieve/Delete/Set → DynamoDB extra partitions → 4 WHEN → 5 cases → hash diagram.
- **Must-Draw Diagram:** Key-hash→Partition→int/string/JSON/List/BLOB; full→new partition.
- **Must-Remember Keywords:** unique identifier, hash table pointers, BLOB, only key queryable, DynamoDB partitions, volatile in-memory, MMOG/cache.
- **Must-Write Points:** URL→webpage; Figs 2.2.1.1-3.

## Q5 — Document collections/CRUD/Tom vs relational
- **Answer Structure chain:** Field-value JSON/BSON/XML → collection users Tom/Donna varying+validation → CRUD ID/field+index → 4 features → 3 vs (intuitive/JSON/flexible) → FK sketch → strengths/weakness 80-90%+MongoDB → embed vs FK diagram.
- **Must-Draw Diagram:** Doc embeds likes[]+businesses[] vs Users←FK Likes/Businesses.
- **Must-Remember Keywords:** _id Tom Entertainment 1080 Jean Bankrupt $date, flexible, maps to objects, superset, self-describing, MongoDB multi-doc.
- **Must-Write Points:** Tom JSON verbatim; CRUD whole/part; indexes; horizontal cheaper than vertical.

## Q6 — Column two-level/keyspace/Standard-Super
- **Answer Structure chain:** Big-table two-level L1-row L2-cols → RowKey→ColumnKey→Value+TS → keyspace≈schema schemaless + missing≠NULL → vertical/compression/total-sales → Standard vs Super → 3/3 → products/platforms.
- **Must-Draw Diagram:** Row vs column read; RowKey→ColumnKey→Value+TS chain; Row99/100 differing.
- **Must-Remember Keywords:** two-level map, Row Key identifier, timestamp, keyspace, Standard table-like, Super array/view, MariaDB/Cassandra/HBase, compression/MPP.
- **Must-Write Points:** Total sales year; absent≠NULL; OLAP not OLTP.

## Q7 — Graph/semantic nodes/edges
- **Answer Structure chain:** Nodes/person + first-class edges vs implied JOIN overhead → alongside + single-server best → semantic heterogeneous+inference+ontology/no-remodel → 3/3 → 5 apps → nodes vs JOIN + triple diagrams.
- **Must-Draw Diagram:** (Martin)-FRIEND->(Pramod); Subject-Predicate-Object + rule → inferred.
- **Must-Remember Keywords:** first-class, JOIN overhead, alongside, RDF triplestore, heterogeneous, ontology best-of-both, agile/explicit/real-time.
- **Must-Write Points:** Fraud/social/knowledge; 5 apps names; graph ACID nuance.

## Q9 — Distribution single/shard/master/P2P/RF3
- **Answer Structure chain:** Scale-up vs scale-out + orthogonal + single-preferred/graph-best → sharding 10%/Boston/com.martinfowler/auto + read+write vs resilience-loss → master read-scale/hot-backup/election/R-W-paths/lag → P2P equal/write-write-forever → combined multi-master + RF=3 → 4 diagrams.
- **Must-Draw Diagram:** Shard nodes; master fan-out; P2P mesh; RF=3 shards.
- **Must-Remember Keywords:** orthogonal, 10 servers 10%, eastern US, com.martinfowler lexicographic, auto-sharding, hot backup, manual/auto election, replication factor 3, write-write forever.
- **Must-Write Points:** Step-up vs from-start; test disabling writes.

## Q10 — Consistency/CAP/quorums Martin/Pramod
- **Answer Structure chain:** CAP tunable → Martin/Pramod lost + pessimistic locks vs optimistic conditional + serialization/P2P diverge → eventual + 3 uses → logical single-atomic/graph-ACID/<1s → 5 models → split-brain CA + flush-loss → Strong/Eventual + Strict/Sloppy knob.
- **Must-Draw Diagram:** Overwrite timeline; split-brain; all vs subset knob.
- **Must-Remember Keywords:** write-write conflict, lost update, conditional update, eventual converge, inconsistency window SimpleDB <1s, split brain, Strong/Eventual/Causal/Session/Read-your-writes, Strict/Sloppy.
- **Must-Write Points:** Alphabetical example; no invented W+R>N.

## Q11 — Cassandra 8 features/Node-DC-Cluster/R-W/11 apps
- **Answer Structure chain:** Dynamo+Bigtable/Facebook/Java/P2P-no-SPOF ring → 8 features (hash/families/composite/cols/wide/tunable/no-SPOF/index) → Node 10.0.0.7/DC/Cluster/coordinator → Read Direct/Digest TWO/Repair → Write commit/Mem/SSTable → 11 apps → ring+hierarchy+paths diagrams.
- **Must-Draw Diagram:** Ring hash+replicas; hierarchy; read fan-out; write pipeline.
- **Must-Remember Keywords:** wide-column multi-dim map, hash PK, column families=tables, wide rows unlimited, tunable, secondary indexes, coordinator, CONSISTENCY TWO, MemTable SSTable, 6 users.
- **Must-Write Points:** Any node serves; down→others; Dynamo replication + Bigtable model.

## Q12 — Cassandra modeling Q1-Q9/sizing/bucketing/tools
- **Answer Structure chain:** Normalized vs query-driven → hotel domain + join tables → Q1-Q5 shopping + Q6-Q9 reservations + workflow keys → logical hotels_by_poi K/C↑↓/static → physical CQL/UDT/keyspace → Nv/St 73k 0.51+0.58MB → bucket month vs date-PK → tools + JDBC warning + links.
- **Must-Draw Diagram:** Concept→Q→Logical→Physical→Size→Refine; original vs bucketed partitions.
- **Must-Remember Keywords:** hotels_by_poi primary_by_related, K C↑ C↓ static, collections UDTs, Nv=Nr(Nc-Npk-Ns)+Ns, date 4B short 2B bool 1B 73000, Hackolade Chebotko Kashlev DevCenter unsupported.
- **Must-Write Points:** Single/minimum partitions; month duplicative but moderate; consecutive-days scatter.

---

# Important 2-Mark Questions

| # | Question | One-line Answer (source) |
|---|---|---|
| 1 | Expand NoSQL? | Not Only SQL / Not SQL; better NoREL |
| 2 | Who/when coined? | Carl Strozz, 1998 |
| 3 | 4 data kinds? | Structured, semi-structured, unstructured, polymorphic |
| 4 | Example structure? | JSON document |
| 5 | Distributed meaning? | Copied on various remote/local servers; part offline rest runs |
| 6 | Vertical vs horizontal? | Vertical HW-limited single; horizontal divide across 2+ via sharding+HA |
| 7 | Sharding? | Different data on different nodes |
| 8 | Replication? | Same data copied multiple nodes |
| 9 | 4 features? | Horizontal nodes-share; add-server perf; flexible varying; master place HA |
| 10 | Flexible schema? | Same collection docs need not share fields/types |
| 11 | Aggregate? | Collection treated as unit; ACID boundary |
| 12 | 4 aggregates? | Key-Value, Document, Column-Family, Graph |
| 13 | Single vs separate? | Together→single; singly→separate; content-specific |
| 14 | KV ops 3? | Retrieve / Delete / Set-Update-Replace if exists |
| 15 | Values queryable? | No, only key |
| 16 | Value types? | Integer, string, JSON doc, array, list, BLOB |
| 17 | DynamoDB scale? | Allocates extra partitions when full |
| 18 | Document formats? | JSON, BSON, XML |
| 19 | Collection? | Group of similar docs; flexible; optional validation |
| 20 | CRUD? | Create ID; Read ID/field+index; Update whole/part; Delete |
| 21 | MongoDB ACID? | Supports multi-doc ACID; 80-90% apps need not use |
| 22 | Keyspace? | Holds entire store; like schema but schemaless |
| 23 | Two-level map? | L1 row ID + L2 columns |
| 24 | Standard vs Super? | Table-like vs array/view-across-tables |
| 25 | Row vs column best? | Row OLTP; column OLAP/analytics |
| 26 | Missing vs NULL? | Missing does not exist, not NULL |
| 27 | RDF? | Semantic triplestore heterogeneous+inference |
| 28 | Ontology? | Rich semantic schema; logical models without changing data |
| 29 | Partial schema? | Per-doc schema aiding retrieval; formal in app code |
| 30 | Truncation? | Relational strips non-conforming at write unrecoverable; schemaless preserves |
| 31 | View vs MV? | Virtual recomputed vs stored precomputed |
| 32 | MV maintenance 3? | Immediate, on-access, periodic |
| 33 | MV naming? | `<MV>:<Table>.<Col>` / `<MV>:<expr>` |
| 34 | Oracle MV? | First, every version from 8i |
| 35 | Hot backup? | All to master, slave standby replica |
| 36 | RF=3? | Each shard on 3 nodes (P2P+sharding start) |
| 37 | Write-write vs read? | Write permanent forever; read transient |
| 38 | Inconsistency window? | Time of inconsistent reads; SimpleDB usually <1s |
| 39 | Session vs read-your-writes? | Session consistent within session; read-your-writes own writes immediate |
| 40 | Single=CA? | Consistency+Availability, no partition; one node can't partition |
| 41 | Strict vs sloppy? | All acknowledge vs subset; strong-slow vs available-fast |
| 42 | Cassandra roots? | Dynamo replication + Bigtable model; Facebook; Java Apache |
| 43 | Users 4? | Facebook, Twitter, Cisco, Rackspace, eBay, Netflix (any) |
| 44 | Wide row? | Unlimited columns per row |
| 45 | Coordinator? | Node accepting client request |
| 46 | Read 3? | Direct, Digest (e.g., TWO), Read Repair |
| 47 | Write order? | Commit log → MemTable → SSTable flush |
| 48 | Q1-Q5? | Near-POI hotels; hotel info; POIs near hotel; available room; rate+amenities |
| 49 | Q6-Q9? | By confirmation; by hotel/date/guest; all by guest; guest details |
| 50 | Nv? | `Nv=Nr(Nc−Npk−Ns)+Ns` |
| 51 | Bucketing? | Add month int to PK for moderate partitions |
| 52 | Chebotko tool? | Hackolade |
| 53 | DevCenter status? | No longer actively supported |
| 54 | JDBC warning? | Some use JDBC/ODBC as relational SQL — ensure native CQL |

---

# Viva Q&A (short, direct)

- **Does NoSQL replace SQL?** No, complements; choice contextual.
- **Why only key queryable in KV?** Hash-keyed; values not indexed/searched per source.
- **Why no joins in docs?** Together-stored embeds; avoids decompose/joins/ORM.
- **Why missing ≠ NULL in columns?** Absent columns simply don't exist per row.
- **Why graph + relational combo?** Few survive solely on graph; JOIN overhead vs transactional need.
- **When single-server preferred?** Always if get away; graph obvious; aggregate doc/KV easier dev.
- **Why sharding alone decreases resilience?** Node fail = shard unavailable; commodity likelier fail.
- **Why P2P write-write forever?** Two places same record simultaneously; reads transient, writes permanent.
- **Why CAP availability special?** Means talk-to-node ⇒ can R+W, not general uptime.
- **What triggers Read Repair?** Inconsistency across replicas; pushes most recent background.
- **When MemTable flush?** Reaches threshold → SSTable.
- **Why table-per-query?** Touch single/minimum partitions for speed.
- **When bucket?** Wide partitions near limits; month groups without too-large/too-small.
- **CONSISTENCY TWO?** Any two nodes in DC acknowledge.
- **Why SimpleDB <1s matters?** Example short inconsistency window.

---

# Diagrams List (practice hand-draw with labels)

1. NoSQL distributed (copies, offline→runs).
2. SQL JOIN IDs vertical vs NoSQL shard horizontal.
3. 4-feature boxes (nodes/perf/flexible/master-place).
4. Aggregate single vs separate + 3× address.
5. KV hash→partition + full→new partition; key-only note.
6. Doc embed vs FK JOIN.
7. Row horizontal vs column vertical + RowKey→ColumnKey→Value+TS.
8. Standard vs Super (table vs array-view).
9. Nodes-edges vs JOIN + RDF triple + ontology inference.
10. Varying docs (RDBMS truncate vs schemaless raw).
11. View virtual vs MV stored + Immediate/On-access/Periodic.
12. Scale-up bigger vs scale-out shards; Boston/east; `com.martinfowler`.
13. Master fan-out (writes→M→S; reads→M/S).
14. P2P mesh all R+W; RF=3 shards.
15. Split-brain + Single=CA.
16. Strong(all) vs Eventual(subset) knob; Strict vs Sloppy.
17. Cassandra ring (equal, no master, hash+replicas).
18. Node-DC-Cluster hierarchy + 10.0.0.7.
19. Read Direct/Digest/Repair path.
20. Write Commit→Mem→SSTable path.
21. Modeling flow Concept→Q→Logical→Physical→Size→Refine.
22. Original huge vs bucketed moderate partitions.

</subagent>

---

# UNIT III (FILE CONTENT) – MAPREDUCE CORE
> Source: `BDA Unit III Notes.pdf` Secs 3.1-3.12. Syllabus HDFS/Cassandra-Hadoop/Streaming/File-structures: Not sufficiently covered in the provided material. Below = what the PDF actually holds.

<subagent sessionID="ses_f03df880fffebSbade8WnWnqj9" state="completed">
# CCS334 BIG DATA ANALYTICS — UNIT III: Exam-Ready Study Material
> **Source:** `/mnt/d/sem/bda/BDA Unit III Notes.pdf` (Sections 3.1–3.12 only)
> **Syllabus-fidelity note:** The syllabus lists HDFS Architecture, Cassandra–Hadoop Integration, Hadoop Streaming, File-Based Data Structures. These are checked against the PDF below. All detailed notes that follow are ONLY from what the PDF supports. Terminology and examples are preserved. Language is simplified without changing meaning. Source code is preserved verbatim in fenced blocks.

---

# SYLLABUS TOPIC 1: HDFS Architecture (NameNode, DataNode, Secondary NameNode/checkpointing, blocks, replication, rack awareness, read/write operation, fault tolerance, data locality, advantages, limitations, applications)

Not sufficiently covered in the provided material.

# SYLLABUS TOPIC 2: Cassandra–Hadoop Integration (architecture, components, data flow, integration mechanism, MapReduce interaction, use cases, advantages/limitations)

Not sufficiently covered in the provided material.

# SYLLABUS TOPIC 3: Hadoop Streaming (definition, architecture, working, I/O, mapper, reducer, workflow, examples, advantages, limitations)

Not sufficiently covered in the provided material.

# SYLLABUS TOPIC 4: File-Based Data Structures (all structures in PDF: organization, working, applications, comparisons)

Not sufficiently covered in the provided material.

> **What the PDF actually contains (and what is detailed below for 15-mark depth):** 3.1 MapReduce Workflows, 3.2 Unit tests with MRUnit, 3.3 Test data and local tests, 3.4 Anatomy of MapReduce job run, 3.5 Classic MapReduce, 3.6 YARN, 3.7 Failures in classic MapReduce and YARN, 3.8 Job Scheduling, 3.8 Shuffle and Sort, 3.9 Task Execution, 3.10 MapReduce types, 3.11 Input Formats, 3.12 Output Formats.

---

# Topic 3.1: MapReduce Workflows

## 1. Introduction
MapReduce is designed to simplify development of large-scale, distributed, fault-tolerant data processing applications. MapReduce is foremost a way of writing applications. Developers write jobs consisting primarily of a map function and a reduce function, and the framework handles parallelizing work, scheduling parts of job on worker machines, monitoring for and recovering from failures.

## 2. Definition
MapReduce is a batch data processing programming model and framework where users write a client application that submits one or more jobs containing user-supplied map and reduce code plus a job configuration file to a cluster of machines. The framework breaks the job into tasks, schedules tasks, monitors health, and retries failed tasks. User-provided code is invoked by the framework rather than the other way around — like Java application servers invoking servlets on HTTP request.

## 3. Core Concept
Developers are shielded from complex repetitious code (socket programming, threading, synchronization, retries, handling enormous data) and focus on algorithms and business logic. Map functions operate on one record at a time (record is abstract — line of file or row from relational database) and produce intermediate key-value pairs. Reduce function operates on intermediate pairs, processing all values with same key together. These primitives implement filtering, projection, grouping, aggregation. Tasks do not communicate explicitly and do not share state, so they execute in parallel on separate machines: share-nothing system.

## 4. Architecture / Components / Fields
| Component | Role (as per PDF) |
|---|---|
| Client application | Any type (command line to services); submits job via framework APIs; contains developer code + configuration (input/output datasets) |
| Job | Map function + reduce function + job configuration (controls execution aspects) |
| Master process (jobtracker in Hadoop MapReduce) | Accepts submissions over network; clients may or may not run on cluster node |
| Input format | Splits input dataset into chunks called input splits for parallel processing; Hadoop comes with small library for common file formats |
| Partitioner (default: hash partitioner) | Assigns each intermediate key to partition: hash(key) modulo number of reducers |
| Map task | Runs user map function on each record in one input split; executed in parallel; queued if more tasks than capacity |
| Reduce task | Runs shuffle/sort then user reduce function; each produces separate output file |
| Input/Output datasets | Usually one or more files on distributed filesystem; job processes input dataset and usually outputs one as well |

## 5. Working
Four distinct stages in order: client job submission, map task execution, shuffle and sort, reduce task execution. Job submission over network to jobtracker. Framework splits input into input splits. For each split, a map task runs map function on each record, producing zero or more intermediate key-values. Framework sorts each map output by key. Each key assigned to partition. Shuffle/sort enforces reducer guarantees, then reducers run and write separate output files (usually HDFS).

## 6. Algorithm / Procedure
PDF does not give a numbered algorithm; procedure preserved as stages:
1. Client submits job (map + reduce + config) via APIs.
2. InputFormat splits input into input splits.
3. Map task per split executes map function per record → intermediate key-values, sorted by key, logically partitioned.
4. Shuffle and sort: reducers copy partition data, group, sort.
5. Reduce function aggregates per key → separate output file per reducer.

## 7. Workflow / Architecture Diagram + Diagram Explanation
```
             +-------------------+
             | Client Application|
             | map() + reduce()  |
             | + job config      |
             +--------+----------+
                      | job submission (network)
                      v
             +--------+----------+
             |   JobTracker      | (master)
             +--------+----------+
                      | split input -> input splits (InputFormat)
                      v
        +------------------------+
        |  MAP TASK EXECUTION    | (parallel on workers)
        | split1 -> map() -> KV  |
        | split2 -> map() -> KV  |
        | split3 -> map() -> KV  |
        +-----------+------------+
                    | sort by key + partition (hash mod R)
                    v
        +------------------------+
        |   SHUFFLE AND SORT     | (by reducers)
        | copy + group same key  |
        | sort keys              |
        +-----------+------------+
                    v
        +------------------------+
        | REDUCE TASK EXECUTION  |
        | reducer1 -> part-00000 |
        | reducer2 -> part-00001 |
        +-----------+------------+
                    v
              Output (HDFS files)
```
**Diagram Explanation:** Client submits job. JobTracker accepts it. Input divided into splits. Map tasks run in parallel on workers. Their outputs sorted and logically partitioned. Reducers fetch their partition from all workers, group and sort, then run reduce function, each writing `part-<XXXXX>` file.

## 8. Example
Log processing: count all events of each severity within time window. Assume 100 GB logs in directory in HDFS. Sample records:
```
2012-02-13 00:23:54-0800 [INFO - com.company.app1.Main] Application started!
2012-02-13 00:32:02-0800 [WARN - com.company.app1.Main] Something hinky is going down...
2012-02-13 00:32:19-0800 [INFO - com.company.app1.Main] False alarm. No worries.
2012-02-13 09:00:00-0800 [DEBUG - com.company.app1.Main] coffee units remaining:zero - triggering coffee time.
2012-02-13 09:00:00-0800 [INFO - com.company.app1.Main] Good morning. It's coffee time.
```
Map function (verbatim):
```
function map(key, value) {
// Example key: 12345 - the byte offset in the file (not really interesting).
// Example value: 2012-02-13 00:23:54-0800 [INFO - com.company.app1.Main]
// Application started!
// Do the nasty record parsing to get dateTime, severity,
// className, and message.
(dateTime, severity, className, message) = parseRecord(value);
// If the date is today...
if (dateTime.date() == '2012-02-13') {
// Emit the severity and the number 1 to say we saw one of these records.
emit(severity, 1);
}
}
```
Intermediate (sorted, order differs from input):
```
DEBUG, 1
INFO, 1
INFO, 1
INFO, 1
WARN, 1
```
Logical clustered input to reducers:
```
# Logical data input to reducer assigned partition 1: INFO, [ 1, 1, 1 ]
# Logical data input to reducer assigned partition 2: DEBUG, [ 1 ] / WARN, [ 1 ]
```
Reduce function (verbatim):
```
function reduce(key, iterator<values>) {
// Initialize a total event count.totalEvents = 0;
// For each value (a number one)...foreach (value
in values) {
// Add the number one to the total.totalEvents +=
value;
}
// Emit the severity (the key) and the total events we saw.
// Example key: INFO
// Example value: 3 emit(key,
totalEvents);
}
```
Reducer output:
```
# Reducer for partition 1:
INFO, 3
# Reducer for partition 2:
DEBUG, 1
WARN, 1
```
SQL equivalent view (verbatim): logs as table with schema:
```
CREATE TABLE logs (
EVENT_DATE DATE,
SEVERITY VARCHAR(8),
SOURCE VARCHAR(128),MESSAGE
VARCHAR(1024)
)
```
```
SELECT SEVERITY,COUNT(*)
FROM logs GROUP BY SEVERITY WHERE EVENT_DATE = '2012-02-13'GROUP BY SEVERITY
ORDER BY SEVERITY
```
PDF notes: ignoring formatting difference; data is same.

## 9. Advantages
Per PDF features:
1. Simplicity of development — no socket/threading/retry handling; functional one-record-at-a-time.
2. Scale — add machines, no application change; parallel separate machines.
3. Automatic parallelization and distribution — framework splits job into tasks, executes on workers/slaves.
4. Fault tolerance — failure is norm not exception; re-execution of failed tasks; task either completes or fails completely; lost tasks rescheduled elsewhere.

## 10. Disadvantages
PDF lists as “not a silver bullet”:
1. Batch system — minutes/hours, full-table-scan optimized; underwhelms for low-latency random-access OLTP; not relational database killer.
2. Overly simplistic — limits optimizations when developer knows special data property; wall-clock faster but less efficient; sledgehammer/wrecking-ball analogy.
3. Too low-level vs SQL — writing map+reduce for basic query functionality is overkill; higher-level languages atop MapReduce exist.
4. Not all algorithms parallelizable — shared state/dependent variables (e.g., training many ML models, shortest-path in graphs); mythical-man-month / nine-women-baby analogy.

## 11. Applications
Filtering, projection, grouping, aggregation; application log processing example (count events per severity per date); large-scale workloads; full-table-scan style operations on files on distributed filesystem.

## 12. Comparison
Not sufficiently covered in the provided material.

## 13. Important Exam Points
- Interface: map(key,value)→list(key,value); reduce(key, iterator values)→output.
- Input format turns each line into value + byte offset as key.
- Map output sorted by key; same key may repeat.
- Hash partitioner: hash(key) mod num-reducers; guarantees all INFO in same partition.
- Reducer guarantees: sees all values for key; key processed by exactly one reducer; keys in sorted order.
- Output files named `part-<XXXXX>` from zero.
- Servlet/container analogy; share-nothing; task is unit of work.

## 14. Conclusion
MapReduce simplifies large-scale distributed programming via simple map/reduce interface plus automatic splitting, scheduling, fault tolerance. Four-stage workflow with log-count example shows filtering in map and aggregation in reduce. It excels at batch scans but not OLTP, not always efficient, low-level vs SQL, and unsuitable for non-parallelizable algorithms.

---

# Topic 3.2: Unit Tests with MRUnit

## 1. Introduction
MRUnit is a popular testing framework designed specifically for testing MapReduce jobs in Apache Hadoop ecosystem. It validates correctness without full-scale cluster.

## 2. Definition
MRUnit provides APIs that simulate MapReduce execution environment, allowing unit tests for mapper and reducer functions plus integration tests for entire job logic, efficiently without full Hadoop cluster.

## 3. Core Concept
Test mapper with MapDriver and reducer with ReduceDriver. Create input key-values, set expected output key-values, run via `runTest`, compare actual vs expected. Run with JUnit or TestNG. Catch issues early for quality/reliability across scenarios and edge cases.

## 4. Architecture / Components / Fields
| Component | Role |
|---|---|
| MRUnit library (JAR) | Added to build path or via Maven/Gradle |
| MapDriver | Tests map function; `withInput` sets input; `withOutput` sets expected mapper output |
| ReduceDriver | Tests reduce function; `withInputKey` + `withInputValue` set reducer input; `withOutput` sets expected output |
| runTest method | Executes test, compares actual vs expected |
| JUnit / TestNG | Preferred runner to execute unit tests |

## 5. Working
Set up MRUnit → write mapper/reducer tests (input pairs + expected pairs) → run with JUnit/TestNG via runTest → validate match/mismatch; success if match, else indicates logic issue. Test various scenarios, edge cases, data inputs.

## 6. Algorithm / Procedure
As per PDF:
1. Set Up MRUnit (include JAR via build path/Maven/Gradle).
2. Write Unit Tests (MapDriver with withInput/withOutput; ReduceDriver with withInputKey/withInputValue/withOutput).
3. Run Unit Tests (JUnit/TestNG + runTest).
4. Validate Results (match = success; mismatch = potential issue).

## 7. Workflow / Architecture Diagram + Diagram Explanation
```
 [Developer code: map(), reduce()]
                |
                v
 [MRUnit: MapDriver / ReduceDriver]
  withInput / withInputKey+Value
  withOutput (expected)
                |
                v
 [JUnit/TestNG + runTest]
                |
        +-------+--------+
        |                |
   Match=Pass      Mismatch=Fail->fix logic
```
**Explanation:** Without cluster, MRUnit simulates execution. Inputs and expected outputs are set explicitly. Runner compares actual vs expected.

## 8. Example
Mapper test: input key-value (e.g., byte offset + log line) → expected (severity,1) e.g., `INFO,1`. Reducer test: input key `INFO` + values `[1,1,1]` → expected `INFO,3`. PDF does not give literal MRUnit Java code; only API method names above.

## 9. Advantages
Not sufficiently covered in the provided material.

## 10. Disadvantages
Not sufficiently covered in the provided material.

## 11. Applications
Testing mapper/reducer functions, integration tests for entire job logic, edge cases and data inputs before cluster submission.

## 12. Comparison
Not sufficiently covered in the provided material.

## 13. Important Exam Points
- MRUnit = Hadoop MapReduce unit testing; no cluster needed.
- MapDriver: withInput, withOutput. ReduceDriver: withInputKey, withInputValue, withOutput. runTest.
- Setup via JAR/Maven/Gradle; run via JUnit/TestNG.

## 14. Conclusion
MRUnit enables early, efficient validation of MapReduce logic by simulating execution and comparing expected vs actual outputs, improving reliability before production-cluster run.

---

# Topic 3.3: Test Data and Local Tests

## 1. Introduction
Test data is data used for testing/validating correctness and efficiency before production-cluster run. Local tests run jobs on single machine or small local cluster to check logic, functionality, performance without full distributed resources.

## 2. Definition
Test data: small sample datasets representing various scenarios and edge cases job should handle. Local tests: execution on development machine or small local Hadoop cluster with limited resources, e.g., via Apache Hadoop’s LocalJobRunner simulating distributed processing on single machine.

## 3. Core Concept
Prepare covering different input patterns including corner cases for robustness. Iterate quickly locally, catch bugs/logic issues before production submission. Include unit/integration testing of mapper/reducer and performance testing on smaller datasets to gauge scalability/efficiency, identify bottlenecks, optimize.

## 4. Architecture / Components / Fields
| Component | Role |
|---|---|
| Test data (sample datasets) | Covers scenarios, edge/corner cases, input patterns |
| Development machine / small local cluster | Limited-resource local run |
| LocalJobRunner | Simulates MapReduce execution on single machine |
| Unit tests | Each component (mapper/reducer) performs as expected |
| Integration tests | Components interact correctly |
| Performance testing | Bottlenecks, scalability, efficiency on small data before large cluster |
| Production Hadoop cluster | Larger datasets/resources; final submission after local pass |

## 5. Working
Prepare test data → local testing (LocalJobRunner) → unit/integration testing → performance testing/optimization → submit to production cluster for larger datasets. Essential for early detection and efficient at-scale performance.

## 6. Algorithm / Procedure
1. Test Data Preparation (small samples, corner cases).
2. Local Testing (dev machine/small cluster, quick iteration).
3. Unit + Integration Testing (mapper/reducer correctness, interaction).
4. Performance Testing (small-data bottlenecks, scalability gauge).
5. Production submission after pass.

## 7. Workflow / Architecture Diagram + Diagram Explanation
```
[Test data: samples + corners]
              |
              v
[Local run: LocalJobRunner on 1 machine]
  -> unit test -> integration test -> perf test
              |
        Pass? No -> fix & iterate quickly
              | Yes
              v
[Production Hadoop cluster: large data]
```
**Explanation:** Local loop avoids costly cluster runs; only after local correctness + performance requirements met is job submitted to substantial production resources.

## 8. Example
Small log sample (e.g., few INFO/WARN/DEBUG lines of 2012-02-13) used to verify filtering/counting logic locally before 100 GB production run.

## 9. Advantages
Not sufficiently covered in the provided material.

## 10. Disadvantages
Not sufficiently covered in the provided material.

## 11. Applications
Robustness/correctness validation, quick iteration, bottleneck identification, scalability estimation before large-scale processing.

## 12. Comparison
Not sufficiently covered in the provided material.

## 13. Important Exam Points
- Test data must cover different patterns + corner cases.
- LocalJobRunner mimics distributed env on single machine.
- Local → unit/integration → performance → production.
- Production has much more substantial data/resources.

## 14. Conclusion
Test data plus local tests (especially LocalJobRunner) ensure logic, interaction, and performance are verified cheaply and quickly, preventing production-scale failures and inefficiency.

---

# Topic 3.4: Anatomy of MapReduce Job Run

## 1. Introduction
Anatomy describes several phases and components working together to process large-scale data in distributed environment, with monitoring and fault-tolerant retries.

## 2. Definition
Step-by-step execution from job submission via CLI/API through initialization, splitting, mapper/reducer assignment and execution, shuffle/sort, output writing, to completion, coordinated by ResourceManager/JobTracker and NodeManagers/TaskTrackers.

## 3. Core Concept
Input divided into input splits (by InputFormat), each processed independently by mapper generating intermediate pairs. Shuffle/sort groups same-key values sorted. Reducers aggregate per key to final output in HDFS/other storage. Failed tasks retried on other nodes.

## 4. Architecture / Components / Fields
| Component | Role |
|---|---|
| Client (CLI/API) | Submits job |
| ResourceManager (YARN) / JobTracker (older) | Receives request, verifies config/resources, assigns mapper/reducer tasks, monitors, retries |
| InputFormat | Determines reading/dividing input into splits |
| Input splits | Independently processed units; one per mapper |
| NodeManagers (YARN) / TaskTrackers (older) | Execute mapper/reducer tasks by applying user map/reduce functions |
| Shuffle/sort | Transfers, groups same key, sorts by keys |
| HDFS / other storage + output directory | Stores reducer output |

## 5. Working
Submission → initialization/resource check → splitting → mapper assignment → map execution (intermediate KV) → shuffle/sort → reducer assignment → reduce execution (final output) → output writing → completion; continuous monitoring/retries.

## 6. Algorithm / Procedure
Verbatim 10 steps:
1. Job Submission (client via CLI/API).
2. Job Initialization (ResourceManager/JobTracker verifies config/resources).
3. Splitting Input Data (InputFormat → input splits).
4. Mapper Task Assignment (to NodeManagers/TaskTrackers).
5. Map Task Execution (user map → intermediate KV).
6. Shuffle and Sort (transfer, group same key, sort).
7. Reducer Task Assignment.
8. Reduce Task Execution (user reduce → final output).
9. Output Writing (to output directory in HDFS/other).
10. Job Completion (all tasks success → output available).

## 7. Workflow / Architecture Diagram + Diagram Explanation
```
Client -> ResourceManager/JobTracker
            |
     InputFormat splits
            |
   Mapper assignment -> NodeManagers/TaskTrackers
            |
     map() -> intermediate KV
            |
     Shuffle+Sort (group+sort by key)
            |
   Reducer assignment -> NodeManagers/TaskTrackers
            |
     reduce() -> final output
            |
     HDFS output dir -> Job Complete
     (monitor + retry failed tasks throughout)
```
**Explanation:** Central authority assigns tasks; workers execute functions; shuffle bridges map and reduce; monitoring ensures fault tolerance.

## 8. Example
Same log-count job follows these 10 steps: splits of 100 GB logs → mappers emit (severity,1) → shuffle groups INFO [1,1,1] → reducers emit INFO,3 etc. to HDFS.

## 9. Advantages
Not sufficiently covered in the provided material.

## 10. Disadvantages
Not sufficiently covered in the provided material.

## 11. Applications
Large-scale data processing/analysis in distributed environment.

## 12. Comparison
Not sufficiently covered in the provided material.

## 13. Important Exam Points
- YARN names vs older names: ResourceManager↔JobTracker; NodeManager↔TaskTracker.
- Input splits processed independently.
- Reducers process values sorted per key.
- Output to HDFS output directory.
- Fault tolerance via retry on other nodes.

## 14. Conclusion
Ten-phase anatomy shows clear separation of submission, splitting, parallel map/reduce execution linked by shuffle/sort, with centralized monitoring and retries guaranteeing successful large-scale processing.

---

# Topic 3.5: Classic MapReduce (Hadoop 1.x)

## 1. Introduction
Classic MapReduce is original implementation in Apache Hadoop ecosystem, introduced with Hadoop 1.x, foundation for large-scale distributed processing.

## 2. Definition
Classic MapReduce with two major components: JobTracker (central coordinator for submissions, scheduling, resource allocation) and TaskTracker (per-node executor monitoring progress and reporting status).

## 3. Core Concept
Client submits to JobTracker; JobTracker divides into map/reduce tasks, schedules across TaskTrackers; TaskTrackers execute in parallel; JobTracker manages shuffle/sort; reducers aggregate to final output. Foundation for massive datasets but with single-point-of-failure, scalability, small-job overhead limits, later fixed by YARN enabling Tez/Spark/Flink.

## 4. Architecture / Components / Fields
| Component | Role |
|---|---|
| JobTracker | Central coordinator; receives submissions; divides into tasks; schedules; allocates resources; manages shuffle/sort |
| TaskTracker (per node) | Executes assigned map/reduce tasks; monitors progress; reports to JobTracker |

## 5. Working
Submit → divide into map+reduce → schedule across TaskTrackers → parallel execution (map→intermediate KV) → JobTracker-managed shuffle/sort by keys → reduce (aggregate) → final output.

## 6. Algorithm / Procedure
1. Client submitted job to JobTracker.
2. JobTracker divided into map/reduce tasks, scheduled across TaskTrackers.
3. TaskTrackers executed in parallel.
4. Map tasks generated intermediate KV.
5. JobTracker managed shuffle/sort.
6. Reduce tasks aggregated → final output.

## 7. Workflow / Architecture Diagram + Diagram Explanation
```
        Client
          | submit
          v
     +-----------+
     |JobTracker | (single master)
     +-----+-----+
           | divide + schedule
     +-----+-----+-----------+
     |           |           |
 TaskTracker TaskTracker TaskTracker (each node)
 map/reduce  map/reduce  map/reduce
     |           |           |
     +-----+-----+-----------+
           | shuffle+sort (JobTracker)
           v
     Reduce -> Final output
```
**Explanation:** Single JobTracker coordinates all; every node has TaskTracker worker. Parallel map then centrally managed shuffle then reduce.

## 8. Example
Log-count job under classic model: JobTracker splits 100 GB logs, TaskTrackers emit (severity,1), shuffle groups, reducers output INFO,3 etc.

## 9. Advantages
Made massive-dataset processing possible efficiently; foundation for distributed processing in Hadoop.

## 10. Disadvantages
Single point of failure (JobTracker), scalability challenges, overhead in task startup for small jobs (per PDF; details in 3.7).

## 11. Applications
Large-scale distributed data processing of massive datasets in Hadoop 1.x.

## 12. Comparison
Classic vs YARN: classic couples resource management + scheduling in JobTracker; YARN (Hadoop 2.x) decouples them, enabling multi-model (Tez/Spark/Flink), better performance/fault tolerance/interactive/iterative support.

## 13. Important Exam Points
- Hadoop 1.x = Classic; Hadoop 2.x = YARN.
- JobTracker = central; TaskTracker = per-node.
- Limitations motivated YARN.
- YARN enables beyond-MapReduce models.

## 14. Conclusion
Classic MapReduce established distributed processing via JobTracker/TaskTracker but its centralized design limited scalability/reliability, necessitating YARN evolution.

---

# Topic 3.6: YARN (Yet Another Resource Negotiator)

## 1. Introduction
YARN is resource management layer in Apache Hadoop for distributed storage/processing of large datasets, introduced as major architectural change in Hadoop 2.x to enable multi-tenancy, flexibility, scalability. Before YARN, MapReduce was only framework tightly integrated with resource management.

## 2. Definition
YARN manages and allocates resources (CPU, memory, etc.) across various applications on Hadoop cluster, decoupling resource management from job scheduling and allowing Spark, Flink, HBase, etc., to coexist simultaneously each getting share.

## 3. Core Concept
Central ResourceManager tracks/allocates/monitors; per-node NodeManagers manage node resources, request/report; per-application ApplicationMaster negotiates resources and coordinates tasks/containers; Container = slice of resources (CPU/memory) isolated to run specific task, managed by NodeManager.

## 4. Architecture / Components / Fields
| Component | Role |
|---|---|
| ResourceManager | Central authority; tracks available resources; allocates per requirements; monitors NodeManagers; handles scheduling |
| NodeManager (per node) | Manages node resources; requests resources; reports usage to ResourceManager |
| ApplicationMaster (per application, e.g., MapReduce job) | Negotiates with ResourceManager; coordinates tasks/containers for app |
| Container | Resource slice (CPU/memory) for specific task; isolated; managed by NodeManager |

## 5. Working
NodeManagers report/request to ResourceManager. For each app, ApplicationMaster negotiates resources, coordinates containers on nodes. Multiple engines share same cluster with resource shares. More versatile multi-tenancy.

## 6. Algorithm / Procedure
Not sufficiently covered in the provided material.

## 7. Workflow / Architecture Diagram + Diagram Explanation
```
              +-----------------+
              | ResourceManager | (central)
              +--------+--------+
              / request|allocate \
             /  report | monitor  \
   NodeManager  NodeManager  NodeManager (per node)
   [Containers] [Containers] [Containers]
            \      |      /
             ApplicationMaster (per app: MapReduce/Spark/Flink/HBase)
             coordinates tasks+containers
```
**Explanation:** ResourceManager centrally allocates; NodeManagers host isolated Containers; each application’s ApplicationMaster negotiates and coordinates its own tasks, allowing many frameworks concurrently.

## 8. Example
Same cluster simultaneously runs MapReduce job, Spark job, Flink job, HBase — each with own ApplicationMaster getting resource share via ResourceManager.

## 9. Advantages
Versatility, multi-tenancy, flexibility, scalability; supports engines beyond MapReduce; improved capabilities/efficiency; coexistence with resource shares.

## 10. Disadvantages
See 3.7 failures (ResourceManager SPOF, ApplicationMaster/NodeManager failures, fairness/starvation, oversubscription).

## 11. Applications
Resource management for MapReduce, Spark, Flink, HBase, Tez and other distributed apps on same Hadoop cluster.

## 12. Comparison
YARN vs Classic: decouples resource management from scheduling; removes JobTracker bottleneck/SPOF design; enables non-MapReduce models.

## 13. Important Exam Points
- Expand YARN; Hadoop 2.x change.
- Four components + Container definition (CPU/memory slice, isolated).
- Before YARN: only MapReduce, tight integration.
- Enables Spark/Flink/HBase/Tez coexistence.

## 14. Conclusion
YARN transforms Hadoop into flexible multi-tenant platform by centralizing resource arbitration while delegating per-application coordination to ApplicationMasters running in isolated Containers.

---

# Topic 3.7: Failures in Classic MapReduce and YARN

## 1. Introduction
Both classic MapReduce and YARN have limitations and potential failure points affecting availability, performance, fairness.

## 2. Definition
Common failures: classic — JobTracker SPOF, scalability bottleneck, small-job startup overhead, imperfect data locality; YARN — ResourceManager SPOF, ApplicationMaster failure (single app), NodeManager failure (redistribution overhead), fairness/queue starvation, resource oversubscription/degradation.

## 3. Core Concept
Central coordinators remain vulnerable; distribution/redistribution costs time/traffic; sharing requires proper queue/limit config; newer Tez/Spark/Flink plus YARN advances aim to improve management, fault tolerance, performance.

## 4. Architecture / Components / Fields
| Failure | Effect |
|---|---|
| Classic: JobTracker fail | Entire cluster unavailable; all running/pending jobs impacted |
| Classic: Scalability | JobTracker scheduling/resource load bottleneck as jobs/scale grow |
| Classic: Small-job startup | Relatively high framework startup overhead → delays/inefficiency |
| Classic: Data locality | Not always perfect; cross-network transfer → traffic + slower execution |
| YARN: ResourceManager fail | Cluster-wide resource management/execution impacted |
| YARN: ApplicationMaster fail | Specific application it manages fails |
| YARN: NodeManager fail | Tasks redistributed to healthy nodes → overhead/delays |
| YARN: Fairness/queue starvation | Misconfigured sharing lets some apps/queues dominate; others starve |
| YARN: Oversubscription | Demand > available or no limits → degradation |

## 5. Working
If master/coordinator fails, availability lost. If worker fails, reschedule elsewhere. If sharing misconfigured, dominance/starvation. If demand exceeds capacity, performance degrades. Mitigation via newer frameworks and continuous YARN development.

## 6. Algorithm / Procedure
Not sufficiently covered in the provided material.

## 7. Workflow / Architecture Diagram + Diagram Explanation
```
Classic: [JobTracker X] -> ALL jobs/nodes blocked
YARN: [ResourceManager X] -> no allocation/scheduling
      [AppMaster X] -> that app only fails
      [NodeManager X on node N] -> tasks move to healthy nodes (cost)
      [Queues: A dominates] -> B starves
      [Demand > Capacity] -> slowdown
```
**Explanation:** Diagram shows blast radius: central = cluster-wide; per-app/per-node = localized but with redistribution cost; config = fairness; capacity = degradation.

## 8. Example
NodeManager failure on one node: ResourceManager redistributes its tasks to healthy nodes, adding overhead and possible delays before completion.

## 9. Advantages
Not sufficiently covered in the provided material.

## 10. Disadvantages
As listed in section 4 (this topic is itself disadvantages/failures).

## 11. Applications
Not sufficiently covered in the provided material.

## 12. Comparison
Classic vs YARN failures: both have central SPOF (JobTracker vs ResourceManager); classic adds scalability + small-job overhead + locality imperfection; YARN adds per-app/per-node failure modes plus sharing/oversubscription governance issues.

## 13. Important Exam Points
- Memorize 4 classic + 5 YARN points verbatim for 15-mark answers.
- Distinguish blast radius: JobTracker/ResourceManager = cluster; ApplicationMaster = app; NodeManager = node redistribution.
- Remedy: Tez/Spark/Flink + YARN evolution.

## 14. Conclusion
Understanding distinct failure modes guides proper YARN queue/limit configuration and adoption of more efficient frameworks to make large-scale processing more reliable and efficient.

---

# Topic 3.8A: Job Scheduling

## 1. Introduction
Job scheduling determines when/how MapReduce jobs execute on Hadoop cluster, allocating resources efficiently considering data locality, available resources, priorities, fairness.

## 2. Definition
Scheduler allocates resources (i.e., containers) to mapper/reducer tasks, scheduling on nodes based on locality, resources, cluster conditions, monitoring status and rescheduling failures for fault tolerance and completion. Configurable algorithms: FCFS, Fair Scheduler, Capacity Scheduler, custom.

## 3. Core Concept
Split input → schedule tasks where data already present to minimize network transfer → execute via TaskTrackers/NodeManagers → monitor/report to JobTracker/ResourceManager → reschedule failures → write to HDFS. In YARN, ResourceManager + ApplicationMaster provide flexible scalable scheduling beyond MapReduce.

## 4. Architecture / Components / Fields
| Component | Role |
|---|---|
| Client interface | Submission |
| Input splits | Determines number of map tasks |
| Job scheduler | Allocates containers; considers locality/resources |
| TaskTrackers / NodeManagers | Execute; monitor; report success/failure/in-progress |
| JobTracker / ResourceManager + ApplicationMaster (YARN) | Scheduling + resource management |
| Algorithms | FCFS, Fair, Capacity, custom (choice depends on workload, requirements, objectives) |

## 5. Working
Submission → splitting → task scheduling (locality-aware) → execution → monitoring/failure handling (reschedule elsewhere) → completion (results to HDFS/other).

## 6. Algorithm / Procedure
1. Job Submission (client interface).
2. Job Splitting (input splits → map task count).
3. Task Scheduling (containers on nodes by locality/resources).
4. Data Locality (assign where data present; reduce traffic, improve performance).
5. Task Execution (TaskTrackers/NodeManagers).
6. Monitoring/Failure Handling (report; reschedule failures).
7. Completion (all tasks success → HDFS/other).
8. Scheduler choice (FCFS/Fair/Capacity/custom).
9. YARN roles (ResourceManager + ApplicationMaster).

## 7. Workflow / Architecture Diagram + Diagram Explanation
```
Submit -> Split (N splits = N maps)
          |
   Scheduler: locality + resources + priority/fairness
   (FCFS / Fair / Capacity)
          |
   Containers on nodes (data-local if possible)
          |
   Execute -> Monitor -> if fail reschedule elsewhere
          |
   Complete -> HDFS
```
**Explanation:** Scheduler optimizes placement for locality while balancing resources/fairness; failure loop ensures completion.

## 8. Example
Scheduling map tasks on nodes already storing their input split avoids fetching 100 GB logs over network, improving log-count job performance.

## 9. Advantages
Reduces network traffic, improves performance via locality; efficient resource use; fault tolerance; fairness/priority handling; flexible YARN multi-app support.

## 10. Disadvantages
Not sufficiently covered in the provided material.

## 11. Applications
Running MapReduce (and beyond, via YARN) efficiently on clusters with varying workloads and objectives.

## 12. Comparison
FCFS vs Fair vs Capacity vs custom: choice depends on workload nature, resource requirements, performance objectives (PDF does not detail each algorithm beyond names).

## 13. Important Exam Points
- Data locality = assign where data present.
- N splits = N map tasks.
- Containers = allocated resource unit.
- Monitored statuses: success/failure/in-progress.
- YARN: ResourceManager + ApplicationMaster critical.

## 14. Conclusion
Scheduling links splitting, locality-aware placement, execution, and retry into efficient, fault-tolerant completion, with algorithm choice tuned to workload goals.

---

# Topic 3.8B: Shuffle and Sort

## 1. Introduction
Crucial intermediate phase between Map and Reduce where mapper-produced data is transferred and rearranged for reducers. Resource-intensive; efficient handling significantly impacts performance; newer Tez/Spark/Flink optimize it further.

## 2. Definition
Shuffle: partition mapper key-values by hash and send to appropriate reducer node (redistribution). Sort: on reducer nodes, sort pairs by keys so all values with same key grouped together for sequential per-key processing.

## 3. Core Concept
Objectives: data redistribution (same key → same reducer, simplifying reduction), data locality (move data close to reducers, avoid unnecessary network transfer when already present), data sorting (ascending/descending by keys for aggregation/operations). Performed by reduce tasks before user reduce function.

## 4. Architecture / Components / Fields
| Component | Role |
|---|---|
| Mapper output (key-values) | Partitioned by hash values |
| Shuffle transfer | Sends to appropriate reducer node |
| Sort | Groups same-key values; orders keys |
| Reducer sequential processing | Aggregation/operations per key |

## 5. Working
Each mapper outputs KV → partitioned by key hash → sent to reducer nodes (shuffle) → sorted by keys (sort) → reducer processes all values of each key sequentially.

## 6. Algorithm / Procedure
1. Shuffle (partition by hash, send to reducer).
2. Sort (ascending/descending, group same key).
Objectives: redistribution, locality, sorting.

## 7. Workflow / Architecture Diagram + Diagram Explanation
```
Map1 KV \               / Reducer A (partition 1)
Map2 KV --shuffle-->   sort by key -> group -> reduce()
Map3 KV /               \ Reducer B (partition 2)
```
**Explanation:** Many mappers’ partitions copied to assigned reducer, combined into complete sorted list, then reduce function runs per key.

## 8. Example
INFO [1,1,1] grouped to one reducer, DEBUG [1], WARN [1] to another, sorted, then counted to INFO,3 etc.

## 9. Advantages
Simplifies reduction, exploits locality, enables sequential per-key aggregation.

## 10. Disadvantages
Can be resource-intensive and time-consuming at large scale; requires optimization.

## 11. Applications
Grouping/aggregation preparation for any MapReduce reduce phase; critical for count/group-by style jobs.

## 12. Comparison
Classic MapReduce vs Tez/Spark/Flink: newer frameworks introduce more efficient optimized shuffle/sort handling (PDF states without details).

## 13. Important Exam Points
- Shuffle = transfer/redistribute; Sort = order/group.
- All same-key values → same reducer.
- Three objectives verbatim: redistribution, locality, sorting.
- Reducers do shuffle/sort before user code.

## 14. Conclusion
Shuffle and sort enforces grouping and ordering guarantees that let reducers aggregate correctly; its efficiency dictates overall MapReduce performance.

---

# Topic 3.9: Task Execution

## 1. Introduction
Task execution is process of executing map and reduce tasks on Hadoop cluster; critical part of overall pipeline; proper cluster config, locality, resource use significantly impact time.

## 2. Definition
Map task execution: assign mappers to TaskTrackers/NodeManagers, apply user map to input split → intermediate KV, then shuffle/sort. Reduce task execution: assign reducers, apply user reduce to shuffled/sorted data → final output to HDFS/other. Monitored with rescheduling for fault tolerance.

## 3. Core Concept
Number of mappers determined by input splits + cluster config. Both phases parallel across nodes. Intermediate transfer via shuffle/sort bridges phases. JobTracker/ResourceManager monitors and reschedules failures.

## 4. Architecture / Components / Fields
| Component | Role |
|---|---|
| Input split | One per mapper; determines mapper count |
| JobTracker/ResourceManager | Assigns mappers/reducers; monitors; reschedules |
| TaskTracker/NodeManager | Executes map/reduce functions |
| Shuffle/sort | Groups/processes by keys between phases |
| HDFS/other storage | Output destination |

## 5. Working
Input split → assignment → map function → intermediate KV → shuffle/sort → reducer assignment → reduce function → output writing; monitoring throughout; completion when all succeed.

## 6. Algorithm / Procedure
1. Map: Input Split → Assignment → Execution (map → intermediate KV) → Shuffle/Sort.
2. Reduce: Assignment → Execution (reduce → final output).
3. Output Writing (HDFS/other).

## 7. Workflow / Architecture Diagram + Diagram Explanation
```
Input splits (N)
  | assign
  v
[Map workers parallel] -> KV
  |
  v
Shuffle+Sort
  |
  v
[Reduce workers parallel] -> Output -> HDFS
  (monitor + retry throughout)
```
**Explanation:** Parallel map, centralized shuffle, parallel reduce, with assignment/monitoring by master and execution by workers.

## 8. Example
Log job: mappers process splits → (severity,1); shuffle groups; reducers output (INFO,3) etc. to HDFS.

## 9. Advantages
Not sufficiently covered in the provided material.

## 10. Disadvantages
Not sufficiently covered in the provided material.

## 11. Applications
Large-scale data processing/analysis where optimal performance needs locality and resource efficiency.

## 12. Comparison
Not sufficiently covered in the provided material.

## 13. Important Exam Points
- Mapper count from splits + config.
- User-defined map vs reduce functions at respective phases.
- Output stored in HDFS/other specified system.
- Efficiency via config, locality, resources.

## 14. Conclusion
Task execution operationalizes the MapReduce pipeline: parallel maps, grouped shuffle, parallel reduces, reliably completed via monitoring and retries.

---

# Topic 3.10: MapReduce Types (Map Tasks and Reduce Tasks)

## 1. Introduction
Two primary task types work together in distributed environment; framework auto-manages distribution; fault-tolerant via retries; advanced frameworks add shuffle/merge etc.

## 2. Definition
Map tasks: process input data, generate intermediate key-values (one split each, via user map, parallel). Reduce tasks: process intermediate pairs (shuffled/sorted, grouped same key, via user reduce, parallel) to final output. Counts: maps from splits+config; reduces from user/job config.

## 3. Core Concept
Input splits → independent maps → intermediate KV → shuffle/sort by keys → grouped sorted data → reduces aggregate concurrently. Failures retried on other nodes.

## 4. Architecture / Components / Fields
| Type | Input | Function | Output | Parallelism |
|---|---|---|---|---|
| Map | One input split | User map transforms | Intermediate KV | Across nodes |
| Reduce | Grouped sorted intermediate (same key together) | User reduce aggregates/processes | Final output | Across nodes |

## 5. Working
Divide → parallel maps → shuffle/sort → parallel reduces; distribution automatic; failures retried.

## 6. Algorithm / Procedure
Not sufficiently covered in the provided material.

## 7. Workflow / Architecture Diagram + Diagram Explanation
```
Splits -> [Map][Map][Map] (parallel)
            | KV
            v
      Shuffle+Sort (group same key)
            |
            v
        [Reduce][Reduce] (parallel) -> Final
```
**Explanation:** Maps fan-out, shuffle regroups by key, reduces fan-in per key group.

## 8. Example
Maps emit (INFO,1) repeatedly; shuffle groups INFO [1,1,1]; reduce sums to INFO,3.

## 9. Advantages
Efficient large-dataset processing via parallelism; fault tolerance.

## 10. Disadvantages
Not sufficiently covered in the provided material.

## 11. Applications
Large-scale distributed processing/analysis; newer Tez/Spark/Flink extend with extra task types for flexibility/optimization.

## 12. Comparison
Classic MapReduce (map+reduce only) vs Tez/Spark/Flink (additional shuffle/merge etc. for performance/resource use).

## 13. Important Exam Points
- Map: one split each; Reduce: one key-group each.
- Reducer count configurable.
- Automatic distribution + retry.

## 14. Conclusion
Map and reduce tasks separate transformation from aggregation, linked by shuffle/sort, enabling parallel fault-tolerant scaling.

---

# Topic 3.11: Input Formats

## 1. Introduction
Input formats define how input data is read and processed by mappers. Hadoop provides built-ins for different data/file types; each determines splitting, reading, passing to mappers. Proper selection impacts performance/efficiency.

## 2. Definition
InputFormat determines how to read/divide input data for mappers. Choice depends on nature of input and job requirements.

## 3. Core Concept
Different formats handle text lines, key-value lines, binary SequenceFiles, fixed line counts, small-file combining, DB via JDBC, Avro, or custom via InputFormat interface.

## 4. Architecture / Components / Fields
| Format | Working |
|---|---|
| TextInputFormat (default) | Reads line-by-line; key=byte offset, value=text line |
| KeyValueTextInputFormat | Each line key+value separated by delimiter (tab/comma); separate input records |
| SequenceFileInputFormat | Reads Hadoop SequenceFile (binary efficient KV); passes keys/values |
| NLineInputFormat | Fixed number of lines as single input record; for fixed-structure like logs |
| CombineTextInputFormat | Combines small files into larger splits; fewer mappers; efficiency for small files |
| DBInputFormat | Reads from relational DB via JDBC; processes DB tables directly |
| AvroKeyInputFormat / AvroKeyValueInputFormat | Reads Avro (compact efficient binary) files |
| Custom Input Formats | Implement InputFormat interface for uncovered formats; customize reading/passing |

## 5. Working
Select format → it splits/reads accordingly → mappers receive records as defined above.

## 6. Algorithm / Procedure
Not sufficiently covered in the provided material.

## 7. Workflow / Architecture Diagram + Diagram Explanation
```
Input data/files/DB/Avro
   | choose InputFormat
   v
Splits + Records (line / KV / Sequence / N-lines / combined / DB rows / Avro / custom)
   |
   v
Mappers (key,value per record)
```
**Explanation:** Format controls split granularity and record→(key,value) mapping fed to map function.

## 8. Example
Text logs with TextInputFormat: key=12345 (offset), value=`2012-02-13 00:23:54... Application started!`.

## 9. Advantages
Not sufficiently covered in the provided material.

## 10. Disadvantages
Not sufficiently covered in the provided material.

## 11. Applications
Text processing (default), KV text, binary SequenceFiles, fixed-structure logs, small-file workloads, DB-direct jobs, Avro compact data, specialized formats via custom.

## 12. Comparison
Text (line) vs KeyValue (delimited line) vs Sequence (binary) vs NLine (fixed N) vs Combine (merged small) vs DB (JDBC) vs Avro (binary compact) vs Custom (user-defined) — choose by data type/structure/efficiency need.

## 13. Important Exam Points
- Default = TextInputFormat (offset, line).
- Delimiter e.g., tab/comma.
- SequenceFile = binary efficient KV.
- Combine solves small-file mapper explosion.
- DB via JDBC; Avro compact binary; Custom implements InputFormat.

## 14. Conclusion
InputFormat selection aligns reading/splitting with data characteristics, directly affecting correctness and job efficiency.

---

# Topic 3.12: Output Formats

## 1. Introduction
Output formats define how reducer output is written to storage after processing. Hadoop provides built-ins for different storage/data needs; each determines organization/writing to output location. Proper selection ensures efficient organization and easy downstream processing.

## 2. Definition
OutputFormat determines how final output data is organized/written to output location. Choice depends on desired output format and storage system.

## 3. Core Concept
Options cover text lines, binary SequenceFiles, KV text, multi-directory multi-format, discard, DB via JDBC, Avro, or custom via OutputFormat interface.

## 4. Architecture / Components / Fields
| Format | Working |
|---|---|
| TextOutputFormat (default) | Text; each KV as line, key/value separated by delimiter (usually tab/comma) |
| SequenceFileOutputFormat | Binary SequenceFile storing KV efficiently; large-scale storage |
| KeyValueTextOutputFormat | KV text file; each line key+value separated by delimiter |
| MultipleOutputFormat | Multiple output directories each different format; single job multiple output types simultaneously |
| NullOutputFormat | Discards reducer output; for processing without output need |
| DBOutputFormat | Writes directly to relational DB via JDBC |
| AvroKeyOutputFormat / AvroKeyValueOutputFormat | Writes Avro data files |
| Custom Output Formats | Implement OutputFormat interface for uncovered formats; customize writing/storing |

## 5. Working
Reducers produce KV → chosen format writes to output location as specified (text/binary/multi/none/DB/Avro/custom).

## 6. Algorithm / Procedure
Not sufficiently covered in the provided material.

## 7. Workflow / Architecture Diagram + Diagram Explanation
```
Reducer KV output
   | choose OutputFormat
   v
Text / Sequence / KV-text / Multiple dirs / Null(discard) / DB / Avro / Custom
   |
   v
Output location (e.g., HDFS)
```
**Explanation:** Format controls serialization and destination layout, e.g., separate `part-*` text lines vs binary vs DB rows.

## 8. Example
Default job output: lines `INFO, 3`, `DEBUG, 1`, `WARN, 1` in `part-00000`, `part-00001` via TextOutputFormat.

## 9. Advantages
Not sufficiently covered in the provided material.

## 10. Disadvantages
Not sufficiently covered in the provided material.

## 11. Applications
Text outputs, efficient binary storage, KV text, multi-type simultaneous outputs, no-output processing jobs, DB persistence, Avro outputs, specialized needs via custom.

## 12. Comparison
Text (default line) vs Sequence (binary efficient) vs KV-text vs Multiple (multi-dir/format) vs Null (discard) vs DB (JDBC) vs Avro vs Custom — choose by desired format/storage/downstream use.

## 13. Important Exam Points
- Default = TextOutputFormat (tab/comma).
- Multiple = different formats/dirs simultaneously.
- Null = discard when no output needed.
- DB via JDBC; Custom implements OutputFormat.

## 14. Conclusion
OutputFormat selection ensures final output is efficiently organized and readily consumable by other systems.

---

# Required Diagrams — Syllabus Fidelity Check
| Requested Diagram | Status per PDF |
|---|---|
| HDFS architecture | Not sufficiently covered in the provided material. |
| HDFS read | Not sufficiently covered in the provided material. |
| HDFS write | Not sufficiently covered in the provided material. |
| Cassandra-Hadoop integration | Not sufficiently covered in the provided material. |
| Hadoop Streaming workflow | Not sufficiently covered in the provided material. |
| MapReduce workflow / Anatomy / Classic / YARN / Shuffle-Sort / Task execution / Input-Output | Provided above (ASCII, exam-reproducible). |

# Potential 15-Mark Questions Table (ONLY from PDF)
| # | Question | Priority |
|---|---|---|
| Q1 | Explain MapReduce programming model, its features and four stages with log-processing example (map/reduce code, partitioner, output files). | Very High |
| Q2 | Explain anatomy of MapReduce job run (10 phases) with ResourceManager/JobTracker and NodeManager/TaskTracker roles. | Very High |
| Q3 | Explain Classic MapReduce (JobTracker/TaskTracker) workflow and its limitations; how YARN overcomes them. | Very High |
| Q4 | Explain YARN architecture: ResourceManager, NodeManager, ApplicationMaster, Container with multi-tenancy. | High |
| Q5 | Explain failures in classic MapReduce and YARN. | High |
| Q6 | Explain job scheduling in MapReduce: steps, data locality, schedulers (FCFS/Fair/Capacity). | High |
| Q7 | Explain Shuffle and Sort phase: shuffle, sort, three objectives, guarantees to reducers. | Very High |
| Q8 | Explain task execution (map and reduce) and output writing. | High |
| Q9 | Explain Map tasks vs Reduce tasks. | Medium-High |
| Q10 | Explain Input Formats (8 types) and Output Formats (8 types) with selection criteria. | High |
| Q11 | Explain unit testing with MRUnit and test data/local tests (LocalJobRunner) with procedure. | Medium |
| Q12 | Discuss why MapReduce is not a silver bullet (4 limitations) with SQL equivalent example. | High |

## Answer Structure Chains + Must-Draw + Keywords + Must-Write (High/Very High only)

**Q1 — MapReduce model + stages + example:**
- Chain: Definition (container/servlet analogy) → 4 features (simplicity/scale/auto-parallel/fault tolerance) → Job contents (map+reduce+config) → 4 stages → InputFormat/splits → map (filter, emit severity,1) → sort+hash partitioner → Shuffle guarantees (3) → reduce (sum) → part-files → SQL equivalence → limitations note.
- Must-Draw: 4-stage workflow diagram (Client→JobTracker→Maps→Shuffle→Reduces→HDFS).
- Keywords: share-nothing, input splits, InputFormat, hash partitioner (hash mod R), byte offset, intermediate KV, sorted, part-<XXXXX>.
- Must-Write: map/reduce verbatim logic, intermediate `INFO [1,1,1]→INFO,3`, three reducer guarantees, output filenames.

**Q2 — Anatomy (10 phases):**
- Chain: Submission (CLI/API) → Initialization (verify config/resources) → Splitting (InputFormat) → Mapper assignment → Map execution → Shuffle/sort → Reducer assignment → Reduce execution → Output writing (HDFS) → Completion + monitoring/retries throughout.
- Must-Draw: 10-step pipeline with ResourceManager/JobTracker → NodeManagers/TaskTrackers branching.
- Keywords: ResourceManager/JobTracker, NodeManager/TaskTracker, input splits, intermediate KV, sorted per key, output directory.
- Must-Write: YARN vs older names mapping; one split per mapper; failed-task retry.

**Q3 — Classic + limitations → YARN:**
- Chain: Classic definition (Hadoop 1.x) → JobTracker (central) + TaskTracker (per-node) table → 6-step workflow → Limitations (SPOF/scale/small-job/locality) → YARN (2.x) decoupling → Tez/Spark/Flink enablement.
- Must-Draw: JobTracker→multiple TaskTrackers→shuffle→reduce diagram.
- Keywords: JobTracker, TaskTracker, single point of failure, Hadoop 1.x vs 2.x.
- Must-Write: Roles table; limitation list; YARN as remedy.

**Q4 — YARN:**
- Chain: Expansion + Hadoop 2.x motive (before: only MapReduce tight integration) → 4 components table → Container definition → Negotiation/coordination flow → Multi-tenancy example (Spark/Flink/HBase coexist).
- Must-Draw: ResourceManager↔NodeManagers/Containers + per-app ApplicationMaster diagram.
- Keywords: ResourceManager, NodeManager, ApplicationMaster, Container (CPU/memory slice, isolated).
- Must-Write: Central vs per-node vs per-app responsibilities; multi-tenancy benefit.

**Q5 — Failures:**
- Chain: Classic 4 failures → YARN 5 failures → blast-radius comparison → Mitigation (Tez/Spark/Flink + YARN evolution).
- Must-Draw: Blast-radius sketch (central vs app vs node vs queue vs capacity).
- Keywords: SPOF, bottleneck, startup overhead, locality, redistribution overhead, fairness/starvation, oversubscription.
- Must-Write: 4+5 lists verbatim with effects.

**Q6 — Job Scheduling:**
- Chain: Definition → 7 steps + scheduler types → locality explanation → monitoring/retry → YARN roles.
- Must-Draw: Submit→Split→Schedule (FCFS/Fair/Capacity)→Containers (local)→Execute→Monitor→HDFS.
- Keywords: containers, input splits = map count, data locality, FCFS/Fair/Capacity, success/failure/in-progress.
- Must-Write: Locality benefit (reduce traffic); algorithm choice factors.

**Q7 — Shuffle and Sort:**
- Chain: Position (between Map/Reduce, by reducers) → Shuffle (partition/send) → Sort (group/order) → 3 objectives → 3 reducer guarantees → cost note + newer frameworks.
- Must-Draw: Many maps→shuffle→sort→grouped reducers diagram.
- Keywords: redistribution, locality, sorting, hash partition, grouped same key, sequential.
- Must-Write: Objectives + guarantees verbatim; INFO grouping example.

**Q8 — Task Execution:**
- Chain: Map (split→assign→map→KV→shuffle) → Reduce (assign→reduce→output) → Output writing → Monitoring; efficiency factors (config/locality/resources).
- Must-Draw: Splits→parallel Maps→Shuffle→parallel Reduces→HDFS with monitor loop.
- Keywords: input splits, user-defined map/reduce, TaskTracker/NodeManager, HDFS.
- Must-Write: Mapper count rule; parallel + retry points.

**Q10 — Input/Output Formats:**
- Chain: Definitions → 8+8 tables (working) → Selection criteria (nature/requirements, performance) → Examples (offset, part-files, small-file, DB-JDBC, Avro, custom interfaces).
- Must-Draw: Format-choice → splits/records → mappers; reducer KV → format → HDFS.
- Keywords: TextInputFormat default (offset/line), KeyValue, SequenceFile binary, NLine, Combine small files, DBInputFormat JDBC, Avro, Custom InputFormat/OutputFormat; TextOutputFormat default, Multiple, Null discard, DBOutputFormat.
- Must-Write: Both tables; delimiter notes; Combine purpose; Null purpose; Multiple purpose.

**Q12 — Not silver bullet:**
- Chain: Batch assumption (minutes/hours, scans, not OLTP) → simplistic (limits optimization, sledgehammer) → low-level vs SQL (overkill, higher languages) → non-parallelizable (shared state, ML/graph, nine-women analogy) + SQL equivalence.
- Must-Draw: Optional SQL-vs-MapReduce side-by-side.
- Keywords: batch, OLTP, full-table scan, SQL, shared state, mythical-man-month.
- Must-Write: 4 points + CREATE TABLE + SELECT verbatim; formatting disclaimer.

# Important 2-Mark Questions Table (ONLY from PDF)
| Question | Short Answer |
|---|---|
| Define MapReduce. | Jobs of map+reduce + config submitted to cluster; framework splits, schedules, monitors, retries. |
| What are 4 MapReduce features? | Simplicity, scale (share-nothing), auto parallelization/distribution, fault tolerance. |
| What are 4 MapReduce stages? | Client submission, map execution, shuffle/sort, reduce execution. |
| What is input split? | Chunk of input dataset processed in parallel; one per map task; by InputFormat. |
| What is partitioner? Default? | Assigns key to partition; default hash partitioner: hash(key) mod num-reducers. |
| State 3 reducer guarantees. | Sees all values for key; key by exactly one reducer; keys in sorted order. |
| Output file naming? | `part-<XXXXX>` from zero, one per reducer, usually HDFS. |
| What is MRUnit? | Testing framework simulating MapReduce env; no cluster needed. |
| MapDriver vs ReduceDriver methods? | Map: withInput/withOutput; Reduce: withInputKey/withInputValue/withOutput; runTest. |
| What is test data? | Small samples covering scenarios/edge/corner cases. |
| What is LocalJobRunner? | Simulates MapReduce on single machine for local tests. |
| Expand YARN. | Yet Another Resource Negotiator; Hadoop 2.x resource layer. |
| YARN 4 components? | ResourceManager, NodeManager, ApplicationMaster, Container. |
| What is Container? | Slice of CPU/memory for specific task; isolated; managed by NodeManager. |
| JobTracker vs TaskTracker? | Central coordinator vs per-node executor (Classic, Hadoop 1.x). |
| ResourceManager vs NodeManager? | Central allocator/monitor vs per-node resource manager (YARN). |
| Classic limitation SPOF? | JobTracker failure → entire cluster unavailable. |
| YARN ApplicationMaster failure effect? | Only that application fails. |
| Name schedulers. | FCFS, Fair Scheduler, Capacity Scheduler, custom. |
| What is data locality? | Assign tasks where data already present to cut network traffic. |
| Shuffle vs Sort? | Shuffle redistributes Partitions to reducers; Sort orders/groups by key. |
| 3 Shuffle objectives? | Redistribution, locality, sorting. |
| Default Input/Output Format? | TextInputFormat / TextOutputFormat. |
| TextInputFormat key/value? | Key=byte offset, value=text line. |
| CombineTextInputFormat use? | Combines small files into larger splits; fewer mappers. |
| DBInput/OutputFormat via? | JDBC to/from relational DB. |
| NullOutputFormat use? | Discards output when no output needed. |
| MultipleOutputFormat use? | Multiple dirs/formats simultaneously. |
| Custom formats via? | Implement InputFormat / OutputFormat interface. |

# Viva Q&A (short, direct, ONLY from PDF)
- **Map function input/output?** Key-value in (offset, line); zero or more intermediate KV out.
- **Reduce input?** Key + iterator of values (e.g., INFO,[1,1,1]).
- **Why sort map output?** To group same keys for reducers.
- **Hash partition benefit?** Same key always same partition/reducer.
- **JobTracker role?** Accept submissions, divide, schedule, manage shuffle.
- **YARN multi-tenancy means?** Spark/Flink/HBase/MapReduce share same cluster with shares.
- **Small-job problem in classic?** High startup overhead → delays.
- **Queue starvation cause?** Misconfigured sharing; some apps dominate resources.
- **Oversubscription result?** Performance degradation.
- **Local test benefit?** Quick iteration, early bug/performance catch before production.

# Diagrams List (exam-reproducible, ONLY from PDF)
1. MapReduce 4-stage workflow (Client→JobTracker→Maps→Shuffle→Reduces→HDFS).
2. Map phase overview (splits→parallel maps→sorted partitioned KV).
3. Shuffle/sort + reduce (fetch partitions→combine sorted→reduce→part-files).
4. Anatomy 10-phase pipeline.
5. Classic MapReduce (JobTracker→TaskTrackers).
6. YARN (ResourceManager↔NodeManagers/Containers + ApplicationMaster).
7. Failure blast-radius sketch.
8. Job scheduling (locality-aware + scheduler choice + retry loop).
9. Task execution (parallel maps→shuffle→parallel reduces).
10. Input-format selection → records → mappers.
11. Reducer KV → output-format → HDFS.

</subagent>
# UNIT IV (FILE CONTENT) – HBASE / PIG / HIVE
> Source: `unit-4 notes.pdf`. Syllabus YARN/8-stage shuffle/Types/Scheduling detail: Not sufficiently covered in the provided material (only Sec 5.6.1 3-phase + Sec 5.6.2 Mary word-count).

> Scope note: This file covers ONLY what is in `unit-4 notes.pdf` (UNIT IV file: Secs 4.1–5.15, HBase + Pig + Hive/HiveQL). YARN internals, 8-stage shuffle detail, scheduler Types (FIFO/Capacity/Fair) and Scheduling detail: Not sufficiently covered in the provided material. Map/shuffle/reduce below is the source's 3-phase version only (Sec 5.6.1). Word-count below is the source's Sec 5.6.2 Mary example only.

---

# PART A — HBASE (Secs 4.1, 4.2, 4.3, 4.31, 4.4/5.4.1–5.4.3, 5.5)

## A1. Intro
HBase is part of the Apache Hadoop ecosystem (Sec 4.1). It is built on top of Apache Hadoop and works with HDFS, Hive, MapReduce and Apache Spark. The source presents HBase first (Sec 4.1), then data model (Sec 4.2), implementation (Sec 4.3), clients (Sec 4.31), examples (Sec 4.4 / numbered 5.4.1–5.4.3 in source), and praxis (Sec 5.5).

## A2. Definition
Source definition (Sec 4.1, verbatim substance):

> HBase is an open-source, distributed, non-relational, and scalable NoSQL database system built on top of Apache Hadoop. It provides real-time read and write access to large datasets, making it suitable for handling massive amounts of structured or semi-structured data. HBase is modeled after Google's Bigtable and is often used for applications that require low-latency access to vast amounts of data.

Additional source points:
- Query language used in HBase is not SQL-based like traditional relational databases, but it offers filtering and scanning capabilities to retrieve data based on row keys and column values.
- HBase provides a Java API for data manipulation and can also be accessed using HBase Shell or other client libraries.

## A3. Core Concept
- Column-family based storage, column-oriented database.
- Sparse tables: no fixed schema; different rows can have different columns; columns added on the fly without affecting other rows.
- Row keys sorted in lexicographic order; efficient range scans.
- Multiple versions per cell, timestamped; historical tracking.
- Distributed by regions; regions split dynamically; data replicated across nodes; fault tolerance and high availability.
- Eventual consistency (source wording): all read and write operations are guaranteed to eventually return the most recent data, but may not be immediately consistent across all nodes.
- Linear/horizontal scalability: add more nodes as data grows.
- Schema-on-design care: row key design, column family layout and access patterns are essential for performance and scalability.

## A4. Architecture / Components tables (HMaster / RegionServer / ZooKeeper / HDFS + data-model objects)

### A4.1 System components (source-only)

| Component | Source statement |
|---|---|
| HDFS (Hadoop Distributed File System) | HBase is built on top of Apache Hadoop; HDFS must be properly configured and running before HBase; HDFS data directory is a configuration item; HBase data ultimately rests on HDFS; backup can use HDFS snapshot feature. |
| ZooKeeper | One of the HBase daemons; configured via ZooKeeper quorum (hbase-site.xml etc.); works together with HMaster and RegionServers to manage data storage and distribution. |
| HMaster | One of the HBase daemons; works together with RegionServers and ZooKeeper to manage data storage and distribution; started on cluster nodes via Start HBase Services. |
| RegionServer | One of the HBase daemons; each region is stored on a separate region server; regions redistributed across cluster on failure; monitor node status and data distribution; region splitting and compacting are maintenance tasks. |
| Client layer (Java API / Shell / REST / Thrift / Async / MR / Spark) | Interact via HBase shell for simple operations or programming languages (Java, Python, other supported languages) using client libraries; CRUD, scan, table admin, filtering. See Sec A12. |
| Regions (data partitioning unit) | Each region is a subset of table data; stored on separate region server; as data grows HBase dynamically splits regions to distribute data evenly. |

### A4.2 Data-model objects (Sec 4.2)

| Object | Source definition |
|---|---|
| Table | HBase database consists of one or more tables; each table identified by unique name and contains rows; sparse, no fixed schema. |
| Row Key | Each row uniquely identified by row key; used to store and retrieve data; generally sorted in lexicographic order; typically strings or binary data; efficient row key design is crucial. |
| Column Family | Groups of related columns; each table can have one or more column families; must be defined when creating table; once defined, number of column families cannot be changed; all rows share same set of families, though not necessarily same columns. |
| Column (qualifier) | Columns within a family identified by unique names; can be added/removed dynamically per row without affecting other rows; addressed using column family + column qualifier (name). |
| Version | Multiple versions of a cell for given row + family + qualifier; each version timestamped; versioned and historically tracked; by default retains only most recent version, configurable. |
| Cell | Basic unit of data storage; combination of row key + column family + column qualifier + timestamp + value; row key + family + qualifier together called "cell address" or "cell key". |
| Region | Table divided into regions to enable scalability and distribution; subset of table data; each region stored on separate region server; dynamically split as data grows. |

Key features table (Sec 4.1.1):

| Feature | Source wording |
|---|---|
| Column-Family Based Storage | Tables consist of rows and column families; families can have multiple columns; each column can have multiple versions; efficient storage/retrieval of sparse data. |
| Linear Scalability | Designed to scale horizontally across multiple nodes; add more nodes as data grows. |
| High Availability | Replicating data across multiple nodes; on node failure data retrieved from replicas, maintaining integrity and availability. |
| Consistency | Eventual consistency; all read/write operations guaranteed to eventually return most recent data; may not be immediately consistent across all nodes. |
| Fault Tolerance | Handles node failures by replicating data and redistributing regions across cluster; ensures durability. |
| Data Model | Column-oriented; each row key associated with multiple families; each family can contain multiple columns; stored sorted by row keys; efficient range scans. |
| Integration with Hadoop Ecosystem | Part of Hadoop ecosystem; works seamlessly with HDFS, Hive, MapReduce, Apache Spark. |

## A5. Working — 9 steps (Sec 4.3 HBase implementation, source order)
1. Set Up a Hadoop Cluster: HBase is built on Hadoop, so need working Hadoop cluster; install Hadoop on each node; ensure HDFS is properly configured and running.
2. Install HBase: Download latest version from Apache HBase website; extract package on each node of Hadoop cluster.
3. Configure HBase: Customize hbase-site.xml, hbase-env.sh, hbase-default.xml based on cluster requirements, such as specifying ZooKeeper quorum, HDFS data directory, and other HBase settings.
4. Start HBase Services: Start services on each node; daemons include HMaster, RegionServers, ZooKeeper, which work together to manage data storage and distribution.
5. Design the Data Model: Determine tables, row keys, column families, columns to store data; careful consideration of access patterns and performance requirements is crucial.
6. Create HBase Tables: Using HBase shell or APIs, create tables with defined data model; specify column families and other table properties during creation.
7. Interact with HBase: Use HBase shell for simple operations or programming languages like Java, Python or other supported languages with client libraries (e.g., HBase Java API); perform CRUD, scan data, interact programmatically.
8. Monitor and Maintain the Cluster: Regularly monitor health and performance using monitoring tools provided with HBase; watch cluster metrics, node status, data distribution; perform region splitting and compacting to optimize storage.
9. Backup and Disaster Recovery: Implement backup/DR strategy for node failures or critical issues; consider Hadoop HDFS snapshot feature or external backup solutions.

Source caution: "It's important to note that implementing HBase can be complex, especially in large-scale production environments. It's advisable to refer to the official Apache HBase documentation and seek expert guidance when deploying HBase in a production environment."

## A6. Procedure ( охватывает Table create + Put + Get + Scan procedure from source examples)
- Procedure uses HBase Java API: initialize configuration → create connection → get Table object → Put/Get/Scan → close scanner/table/connection.
- Table creation: specify table name via TableName.valueOf; obtain Table handle; add data with Put(rowkey) + addColumn(family, qualifier, value); retrieve with Get(rowkey) + Result.getValue(family, qualifier); range scan with Scan + withStartRow/withStopRow + getScanner loop.
- Shell alternative (procedure mention only): HBase Shell provides basic CRUD, scanning, table administration commands; useful for quick testing and prototyping.
- Praxis procedure (Sec 5.5): design model → create/manage tables via Java API or shell → ingest (Bulk Load or Kafka + Kafka Connector) → retrieve via CRUD on row key/family/qualifier → secondary indexing (Coprocessors or external indexing) → versioning via timestamps → bulk/incremental processing via Hadoop/Spark → fault tolerance via replication.

## A7. ASCII diagram — Client -> HMaster -> RegionServers -> Regions -> HDFS + table layout + explanation

### A7.1 Cluster path (source-derived, no invented internals)
```
                 +----------------+
                 |     Client     |
                 | Java API/Shell |
                 | REST / Thrift |
                 | Async / MR /   |
                 | Spark          |
                 +-------+--------+
                         |
                         v
                    +----+-----+
                    | HMaster  |<-----> ZooKeeper (quorum)
                    +----+-----+       (manage storage +
                         |             distribution together)
                         v
          +-------------------------------+
          |         RegionServers         |
          +------+------+--------+--------+
                 |      |        |
              Region Region   Region   (each region = subset
              Server Server   Server    of table; separate
                 |      |        |       server; dynamic split;
                 v      v        v       redistribute on failure)
          +--------------------------------+
          |              HDFS              |
          | (configured + running; data   |
          |  directory; snapshot backup)  |
          +--------------------------------+
```

Explanation (source-only):
- Client connects via libraries/shell; HMaster + RegionServers + ZooKeeper work together to manage storage and distribution.
- Tables divided into regions; each region stored on separate region server; splits distribute evenly as data grows.
- Replication across nodes gives HA and fault tolerance; on failure data retrieved from replicas and regions redistributed.
- HDFS is the underlying distributed file system; must be running before HBase.

### A7.2 Table layout (logical view from Sec 4.2)
```
Table: my_table
Row Key  | Column Family cf1                | (other families...)
         | col1 (versions t1,t2...)         |
---------+----------------------------------+----------------
row1     | value1 (@latest timestamp)       |
row2     | value2 (@latest timestamp)       |
         |                                  |
Cell = row key + family + qualifier + timestamp + value
Example cell address/key = ("row1", "cf1", "col1")
```

Explanation:
- All rows share same families, not necessarily same columns; columns added dynamically per row.
- Versions timestamped; default retains most recent only unless configured.
- Rows sorted lexicographically by row key → efficient range scans (Scan with start/stop row).
- Sparse: no fixed schema; missing columns simply absent, not NULL-stored.

## A8. Verbatim Java init + put/get + scan code blocks (Secs 5.4.1–5.4.3 as numbered in source)

### A8.1 Initializing HBase Configuration (Sec 5.4.1)
```java
import org.apache.hadoop.hbase.HBaseConfiguration;
import org.apache.hadoop.hbase.client.Connection;
import org.apache.hadoop.hbase.client.ConnectionFactory;
public class HBaseExample {
 public static void main(String[] args) {
 try {
 // Initialize HBase configuration
 org.apache.hadoop.conf.Configuration config = HBaseConfiguration.create();
 // Create HBase connection
 Connection connection = ConnectionFactory.createConnection(config);
 // Use the connection for HBase operations
 // Don't forget to close the connection when done
 connection.close();
 } catch (Exception e) {
 e.printStackTrace();
 }
 }
}
```

### A8.2 Creating a table and adding data + retrieve (Sec 5.4.2)
```java
import org.apache.hadoop.hbase.TableName;
import org.apache.hadoop.hbase.client.Admin;
import org.apache.hadoop.hbase.client.Put;
import org.apache.hadoop.hbase.client.Table;
public class HBaseExample {
 public static void main(String[] args) {
 try {
 // Initialize HBase configuration and create a connection (as shown in the previous example)
 // Create an HBase table
 TableName tableName = TableName.valueOf("my_table");
 Table table = connection.getTable(tableName);
 // Add data to the table
 Put put1 = new Put("row1".getBytes());
 put1.addColumn("cf1".getBytes(), "col1".getBytes(), "value1".getBytes());
 table.put(put1);
 Put put2 = new Put("row2".getBytes());
 put2.addColumn("cf1".getBytes(), "col1".getBytes(), "value2".getBytes());
 table.put(put2);
 // Retrieve data from the table
 Get get = new Get("row1".getBytes());
 Result result = table.get(get);
 byte[] value = result.getValue("cf1".getBytes(), "col1".getBytes());
 System.out.println("Value for row1: " + new String(value));
 // Don't forget to close the table when done
 table.close();
 connection.close();
 } catch (Exception e) {
 e.printStackTrace();
 }
 }
}
```

### A8.3 Scanning data (Sec 5.4.3)
```java
import org.apache.hadoop.hbase.client.ResultScanner;
import org.apache.hadoop.hbase.client.Scan;
import org.apache.hadoop.hbase.util.Bytes;
public class HBaseExample {
 public static void main(String[] args) {
 try {
 // Initialize HBase configuration and create a connection (as shown in the first example)
 // Create an HBase table
 TableName tableName = TableName.valueOf("my_table");
 Table table = connection.getTable(tableName);
 // Define the scan range
 Scan scan = new Scan();
 scan.withStartRow(Bytes.toBytes("row1"));
 scan.withStopRow(Bytes.toBytes("row3"));
 // Retrieve data using the scan
 ResultScanner scanner = table.getScanner(scan);
 for (Result result : scanner) {
 byte[] value = result.getValue(Bytes.toBytes("cf1"), Bytes.toBytes("col1"));
 System.out.println("Value: " + new String(value));
 }
 // Don't forget to close the scanner and table when done
 scanner.close();
 table.close();
 connection.close();
 } catch (Exception e) {
 e.printStackTrace();
 }
 }
}
```
Source closing line: "These are some basic examples of how to interact with HBase using the HBase Java API."

## A9. Advantages
- Real-time read/write access to large datasets.
- Handles massive structured/semi-structured data; sparse storage efficient.
- Linear/horizontal scalability across nodes.
- High availability via replication; fault tolerance via replication + region redistribution; durability.
- Sorted row keys → efficient range scans; filtering/scanning by row key and column values.
- Column-family design: dynamic columns per row; multiple timestamped versions.
- Ecosystem integration: HDFS, Hive, MapReduce, Spark; bulk/incremental processing via Hadoop/Spark.
- Multiple access paths: Java API, Shell, REST, Thrift, Async, MR/Spark integration.
- Monitoring tools, splitting/compacting for optimization; snapshot/external backup options.

## A10. Limitations (source-only; do not invent beyond source)
- Query language is not SQL-based like RDBMS; only filtering/scanning on row keys and column values.
- Eventual consistency: may not be immediately consistent across all nodes.
- Column families must be defined at table creation; number of families cannot be changed once defined (columns dynamic, families not).
- By default retains only most recent version (history needs explicit configuration).
- Implementation can be complex, especially large-scale production; needs official docs + expert guidance.
- Secondary indexing on non-row-key attributes is not native; requires Coprocessors or external indexing (praxis).
- YARN/scheduler/8-stage shuffle internals: Not sufficiently covered in the provided material.

## A11. Applications (source use cases + praxis)
- Time-series data storage.
- Sensor data storage.
- IoT applications.
- Real-time analytics.
- Other scenarios where low-latency access to large-scale data is crucial.
- Praxis uses: data modeling per access patterns; table creation/management; batch ingestion (Bulk Load) and real-time ingestion (Kafka + Kafka Connector); CRUD retrieval; secondary indexing; versioned history; bulk/incremental analytics via Hadoop/Spark; replicated fault tolerance.

## A12. Comparison HBase vs RDBMS + clients

### A12.1 HBase vs RDBMS (only contrasts stated or directly implied in source)

| Aspect | HBase (source) | RDBMS / traditional (source contrast) |
|---|---|---|
| Type | Open-source, distributed, non-relational, scalable NoSQL; modeled after Bigtable | Relational databases (SQL-based) |
| Schema | Sparse; no fixed schema; different rows different columns; add columns on fly | Fixed schema implied by contrast (source says HBase tables don't require fixed schema) |
| Data organization | Column-family/column-oriented; families fixed at creation, columns dynamic; versions timestamped | Row-oriented tables with SQL rows (contrast only; detail: Not sufficiently covered in the provided material.) |
| Key & order | Row key unique, lexicographically sorted; efficient range scans | Not sufficiently covered in the provided material. |
| Query | Not SQL-based; filtering/scanning on row keys and column values; no Hive-style row-level SQL (Hive has no row-level insert/update/delete per Sec 5.13) | SQL-based like traditional RDBMS |
| Consistency | Eventual consistency | Immediate consistency implied as contrast, but RDBMS properties: Not sufficiently covered in the provided material. |
| Scale/availability | Horizontal scale, replication, HA, fault tolerance, region splits | Not sufficiently covered in the provided material. |

### A12.2 HBase clients (Sec 4.31)

| Client | Source description |
|---|---|
| HBase Java API | Primary and most commonly used; comprehensive classes/methods; table creation, insertion, retrieval, filtering, admin; most popular for Java apps. |
| HBase Shell | CLI bundled with HBase; simple commands; basic CRUD, scanning, table admin; quick testing/prototyping. |
| HBase REST API | RESTful web service; HTTP GET/PUT/POST/DELETE + JSON/XML; suitable for web/mobile over web. |
| HBase Thrift API | Cross-language via Thrift framework; Java/Python/Ruby/C++ etc. via common interface; for non-Java languages. |
| HBase Async API | Asynchronous Java client; non-blocking; concurrent ops; high-performance async access. |
| HBase MapReduce Integration | MR jobs read from and write back to HBase; for large-scale processing of HBase-resident data. |
| HBase Spark Integration | Spark apps read/write HBase directly; real-time processing/analytics. |

Selection guidance (source): Java apps → Java API; web apps → REST API; other languages → Thrift/language clients; consider language + requirements.

## A13. Exam Points
- Definition sentence: open-source/distributed/non-relational/scalable NoSQL on Hadoop; Bigtable-modeled; real-time read/write; low-latency vast data.
- 7 features: family storage, linear scale, HA, eventual consistency, fault tolerance, column-oriented sorted keys, ecosystem integration.
- 7 model objects: table/rowkey/family/column/version/cell/region + cell address/key triple + timestamp.
- Families fixed at creation (number unchangeable); columns dynamic per row; default one version.
- Regions: subset per server; dynamic split; redistribute on failure.
- Daemons: HMaster, RegionServers, ZooKeeper; config files hbase-site.xml/hbase-env.sh/hbase-default.xml; ZK quorum + HDFS dir.
- 9 implementation steps in order.
- Java: HBaseConfiguration.create → ConnectionFactory.createConnection → TableName.valueOf("my_table") → Put + addColumn("cf1","col1","value1/value2") → Get("row1") → Result.getValue → Scan withStartRow("row1")/withStopRow("row3") + getScanner loop; close scanner/table/connection.
- Praxis 8 bullets: modeling, creation/management, ingestion (Bulk Load/Kafka), retrieval CRUD, secondary indexing (Coprocessors), versioning, bulk/incremental (Hadoop/Spark), fault tolerance/replication.
- Clients 7: Java/Shell/REST/Thrift/Async/MR/Spark.
- Not SQL-based; filtering/scanning on keys/values; complex in production → docs + expert.

## A14. Conclusion
HBase (source view) gives real-time, low-latency, scalable, fault-tolerant NoSQL storage on Hadoop/HDFS for massive sparse data via column-family/versioned/region-distributed design, accessed by Java API/Shell and other clients, with careful row-key/family design and cluster monitoring; praxis applies model, tables, ingestion, retrieval, indexing, versioning and Hadoop/Spark processing to real use cases (time-series/sensor/IoT/analytics).

---

# PART B — PIG (Secs 5.6–5.10)

## B1. Definition (Intro)
- Pig provides an engine for executing data flows in parallel on Hadoop (Sec 5.6).
- Includes language Pig Latin for expressing data flows; operators for traditional data ops (join, sort, filter, etc.) plus user functions for reading/processing/writing.
- Apache open source project; free to download as source/binary, use, contribute, and under Apache License use in products and change as seen fit.
- Pig Latin is a dataflow language (not control-flow): describes how data from one or more inputs is read, processed, stored to one or more outputs in parallel.
- No if statements or for loops; focuses on data flow (procedural/object-oriented languages describe control flow with data flow as side effect).
- Pig uses MapReduce to execute all processing: compiles Pig Latin scripts into series of one or more MapReduce jobs then executes.

## B2. DAG (directed acyclic graph)
- Source (Sec 5.6.3): mathematically precise, Pig Latin script describes a DAG where edges are data flows and nodes are operators that process data.
- Flows can be simple linear (word count) or complex workflows with multiple inputs joined and data split into multiple streams for different operators.
- Job DAG section in Pig statistics describes how data flowed between MapReduce jobs.

## B3. Map / Shuffle / Reduce — 3-phase only (Sec 5.6.1)
Source 3 phases only; 8-stage shuffle detail: Not sufficiently covered in the provided material.
- Map phase: operate on each record separately.
- Shuffle phase (after map): data collected by user-chosen key and distributed to different machines for reduce; every record for given key goes to same reducer.
- Reduce phase: presented each key with all records containing that key, in parallel on many machines; after processing each group, reducer can write output.
- HDFS role: Pig reads input from HDFS by default, uses HDFS for intermediate data between MR jobs, writes output to HDFS; HDFS breaks files into large blocks, distributes across nodes, multiple copies so no data lost on machine failure.
- YARN / scheduler types / 8-stage breakdown: Not sufficiently covered in the provided material.

## B4. Mary word-count (MapReduce hello world + Pig) — verbatim + line explanations

### B4.1 MR hello world substance (Sec 5.6.2)
Counts times each word appears. Map: read each line, split each word, output word + 1. Shuffle: use word as key, hash to reducers. Reduce: sum counts per word + write word with count.
Input (nursery rhyme):
```
Mary had a little lamb
its fleece was white as snow
and everywhere that Mary went
the lamb was sure to go.
```

### B4.2 Pig counts Mary and her lamb (Example 5.6-1, verbatim)
```pig
-- Load input from the file named Mary, and call the single
-- field in the record 'line'.
input = load 'mary' as (line);
-- TOKENIZE splits the line into a field for each word.
-- flatten will take the collection of records returned by
-- TOKENIZE and produce a separate record for each one, calling the single
-- field in the record word.
words = foreach input generate flatten(TOKENIZE(line)) as word;
-- Now group them together by each word.
grpd = group words by word;
-- Count them.
cntd = foreach grpd generate group, COUNT(words);
-- Print out the results.
dump cntd;
```
Line explanations (source-based):
- `input = load 'mary' as (line);` — load file Mary, single field line.
- `words = foreach input generate flatten(TOKENIZE(line)) as word;` — TOKENIZE splits line per word; flatten produces separate record per word, field word.
- `grpd = group words by word;` — group together by each word.
- `cntd = foreach grpd generate group, COUNT(words);` — count per group.
- `dump cntd;` — print results to screen (triggers execution; Pig waits for store/dump, with syntax/semantic checks before).

## B5. Group-then-join: SQL vs Pig Latin — verbatim
Task: group one table on key then join with second table. SQL needs subquery or temp table because joins happen before grouping.

Example 5.6-2 Group then join in SQL (verbatim):
```sql
CREATE TEMP TABLE t1 AS
SELECT customer, sum(purchase) AS total_purchases
FROM transactions
GROUP BY customer;
SELECT customer, total_purchases, zipcode
FROM t1, customer_profile
WHERE t1.customer = customer_profile.customer;
```

Example 5.6-3 Group then join in Pig Latin (verbatim):
```pig
-- Load the transactions file, group it by customer, and sum their total purchases
txns = load 'transactions' as (customer, purchase);
grouped = group txns by customer;
total = foreach grouped generate group, SUM(txns.purchase) as tp;
-- Load the customer_profile file
profile = load 'customer_profile' as (customer, zipcode);
-- join the grouped and summed transactions and customer_profile data
answer = join total by group, profile by customer;
-- Write the results to the screen dump answer;
```
Note: last line in source runs together as `dump answer;` after comment; Pig executes on dump/store.

Comparison point (Sec 5.6.4): Pig Latin is procedural version of SQL. SQL describes what question, not how; oriented around one question; needs subqueries/temp tables for multi-step. Pig designed for long series of ops; no inverted subqueries or temp-table worry.

## B6. Top-5 Pig Latin (Example 5.6.4) — verbatim + line explanations
Task: given user data + click data, find five pages most visited by users 18–25.

```pig
Users = load 'users' as (name, age);
Fltrd = filter Users by age >= 18 and age <= 25;
Pages = load 'pages' as (user, url);
Jnd = join Fltrd by name, Pages by user;
Grpd = group Jnd by url;
Smmd = foreach Grpd generate group, COUNT(Jnd) as clicks;
Srtd = order Smmd by clicks desc;
Top5 = limit Srtd 5;
store Top5 into 'top5sites';
```
Line explanations (source wording):
- `Users = load 'users' as (name, age);` — loads users, two fields name/age, alias Users.
- `Fltrd = filter Users by age >= 18 and age <= 25;` — passes records age 18–25 inclusive; discards others; named Fltrd.
- `Pages = load 'pages' as (user, url);` — loads pages, fields user/url, named Pages.
- `Jnd = join Fltrd by name, Pages by user;` — joins Fltrd and Pages on Fltrd.name = Pages.user; finds all URLs each user visited.
- `Grpd = group Jnd by url;` — collects by URL; per url value one record with collection of all records having that url.
- `Smmd = foreach Grpd generate group, COUNT(Jnd) as clicks;` — counts records per URL; now know visits by 18–25 per URL.
- `Srtd = order Smmd by clicks desc;` — sorts on count descending; largest first.
- `Top5 = limit Srtd 5;` + `store Top5 into 'top5sites';` — keep top five; store back to HDFS file top5sites.

## B7. Compilation — logical -> physical -> MR (Sec 5.10.1.3 Explain)
- Pig transforms script to MapReduce jobs via stages: parsing + semantic checking → logical plan → optimized logical plan → physical plan → MapReduce plan.
- Logical plan: describes logical operators Pig will use; some optimizations done. Example script (`divs=load; grpd=group; avgdiv=foreach; store`) creates Load, CoGroup, ForEach, Store; flow bottom-to-top (Load at bottom); lines show flow; each operator has schema; CoGroup/ForEach have expressions; ForEach has projection (field 0 group) + UDF org.apache.pig.builtin.AVG. (Figs 5.10.2–5.10.3 in source.)
- Physical plan: physical operators without MR reference; load/store functions resolved; CoGroup replaced by Local Rearrange + Global Rearrange + Package. Local Rearrange prepares data for shuffle by setting key; Global Rearrange stands in for shuffle; Package sits in reduce and directs records to proper bag. (Figs 5.10.4–5.10.5.)
- MapReduce plan: walk physical plan for operators requiring new reduce (anywhere Local Rearrange + Global Rearrange + Package); apply physical optimizations; pipeline broken into map/combine/reduce; Global Rearrange gone (was shuffle stand-in); AVG split into Initial (map) + Intermediate (combiner) + Final (reduce); if multiple MR jobs, all shown. (Figs 5.10.6–5.10.7.)
- Explain usage: explain alias (shows plan Pig would use if stored that relation) or explain whole script in Grunt; helpful for optimization/debugging.

## B8. Grunt commands (Sec 5.7)
- Grunt is Pig's interactive shell; enter Pig Latin interactively + shell for HDFS.
- Enter: `pig -x local` → prompt `grunt>`; omit `-x local` with cluster config in PIG_CLASSPATH → Grunt interacts with HDFS on cluster. History/editing + Tab completion for commands (e.g., kil→kill) but not filename completion. Exit via `quit` or Ctrl-D.
- Entering scripts: Pig won't execute until store or dump, but does syntax/semantic checks; reenter same alias to correct (last instance taken). Example error `Invalid alias: symbl` then corrected to `symbol` (source example uses `dividends`/`A` alias illustration).
- HDFS via `fs`: all `hadoop fs` shell commands available (v0.5+), accessed via `fs` with dash, e.g. `fs -ls`. Unix-like: chgrp/chmod/chown/cp/du/ls/mkdir/mv/rm/stat. Special: `cat filename` (to stdout; on directory applies per file); `copyFromLocal localfile hdfsfile` (serial); `copyToLocal hdfsfile localfile` (serial); `rmr filename` (= rm -r, use with caution). Pre-0.5 Grunt had own cat/cd/copyFromLocal/copyToLocal/cp/ls/mkdir/mv/pwd/rm (=Hadoop rmr)/rmf; as of 0.8 still available but deprecated except cd/pwd in favor of hadoop fs; 0.8 adds `sh` for local shell (as `fs` for HDFS).
- Controlling Pig/MR:
  1. `kill jobid` — kill MR job; output lists IDs; JobTracker GUI also lists; other independent MR jobs continue; to kill all, terminate Pig (Ctrl-C / kill, not kill -9) then kill remaining MR jobs.
  2. `exec [[-param param_name = param_value]] [[-param_file filename]] script` — execute script; aliases not imported into Grunt; for testing.
  3. `run [[-param param_name = param_value]] [[-param_file filename]] script` — execute in current shell; aliases available; commands in history.

## B9. Data model — scalars / complex / nulls / schema / casts (Sec 5.8)

### B9.1 Scalar types (java.lang classes except bytearray)
1. int — java.lang.Integer; 4-byte signed; e.g. `42`.
2. long — java.lang.Long; 8-byte signed; `5000000000L`.
3. float — java.lang.Float; 4 bytes; `3.14f` or `6.022e23f` with f.
4. double — java.lang.Double; 8 bytes; `2.71828` or `6.626e-34`.
5. chararray — java.lang.String; single quotes e.g. `'fred'`; backslash codes `\t` `\n`; unicode `\u` + 4 hex (e.g. Ctrl-A `\u0001`).
6. bytearray — blob/bytes; DataByteArray wrapping byte[]; no constant form.

### B9.2 Complex types
1. Maps — chararray→element (any Pig type incl. complex); key=index, value=element; unknown value assumed bytearray, resolved at runtime. Constant: brackets + hash + comma, e.g. `['name'#'bob','age'#55]`.
2. Tuple — fixed-length ordered collection, any types mixed; analogous to SQL row (fields=columns); refer by position. Constant: parentheses + commas, e.g. `('bob', 55)`.
3. Bag — unordered collection of tuples; no positional reference; schema optional but describes all tuples; constant braces + comma-separated tuples, e.g. `{('bob', 55), ('sally', 52), ('john', 25)}`; can mimic set via 1-field tuples; can spill to disk, limited by local disk when grouping large bags.

### B9.3 Nulls
- Any type can be null = value unknown (missing, error, etc.), unlike procedural null (unset/invalid pointer); affects ops.

### B9.4 Schema
- Lax: uses schema if available for checks/optimization, else processes with best guesses.
- Explicit on load:
```pig
dividends = load 'NYSE_dividends' as
(exchange:chararray, symbol:chararray, date:chararray, dividend:float);
```
Extra fields truncated; fewer padded with nulls. Without types assumed bytearray:
```pig
dividends = load 'NYSE_dividends' as (exchange, symbol, date, dividend);
```
- Complex schema optional: can declare tuple without fields or tuple with 3 int columns.
- Loader-supplied schema (HCatalog/HCatLoader or data-embedded):
```pig
mdata = load 'mydata' using HCatLoader();
cleansed = filter mdata by name is not null;
```
Pig adapts if castable (int→long ok, else error).
- No-schema inference examples (verbatim):
```pig
--no_schema.pig
daily = load 'NYSE_daily';
calcs = foreach daily generate $7 / 1000, $3 * 100.0, SUBSTRING($0, 0, 1), $6 - $3;
```
`$7/1000`→int-castable; `$3*100.0`→double; `$0` in chararray func→chararray; `$6-$3` numeric-only `-`→guess double (safe; int representable as float, not reverse; but float slower/lossy so cast if ints).
```pig
--no_schema_filter
daily = load 'NYSE_daily';
fltrd = filter daily by $6 > $3;
```
`>` valid on numeric/chararray/bytearray → no guess → treated as bytearray (byte-to-byte compare).
```pig
--unintended_walks.pig
player = load 'baseball' as (name:chararray, team:chararray,
 pos:bag{t:(p:chararray)}, bat:map[]);
unintended = foreach player generate bat#'base_on_balls' - bat#'ibbs';
```
Map values unknown → assume double; if actually ints, adapt runtime cast int→double but output still double.
Schema known after foreach; lost when mingled with no-schema (contagious):
```pig
--no_schema_join.pig
divs = load 'NYSE_dividends' as (exchange, stock_symbol, date, dividends);
daily = load 'NYSE_daily';
jnd = join divs by stock_symbol, daily by $1;
```
Join schema unknown because daily unknown.

### B9.5 Casts
Explicit Java-like `(type)value`, same syntax as schemas:
```pig
--unintended_walks_cast.pig
player = load 'baseball' as (name:chararray, team:chararray,
 pos:bag{t:(p:chararray)}, bat:map[]);
unintended = foreach player generate (int)bat#'base_on_balls' - (int)bat#'ibbs';
```
Allowed casts table (Fig 5.8.2 in source; substance): casts to bytearray never allowed (unknown binary rep); casts from bytearray to any allowed; casts to/from complex not allowed except from bytearray. Bytearray→other needs load function (ASCII vs Java-serialized vs BCD unknown); UDF-returned bytearray has no loader → cast corner case.
Implicit: Pig widens to avoid precision loss, e.g.:
```pig
--total_trade_estimate.pig
daily = load 'NYSE_daily' as (exchange:chararray, symbol:chararray,
 date:chararray, open:float, high:float, low:float, close:float,
 volume:int, adj_close:float);
rough = foreach daily generate volume * close;
```
→ `(float)volume * close`. Rules: int+long→long; int/long+float→float; int/long/float+double→double; no implicit numeric↔chararray.

## B10. Relational operations (Sec 5.9.4.4)
- load/store/dump basics:
```pig
divs = load '/data/examples/NYSE_dividends';
divs = load 'NYSE_dividends' using HBaseStorage();
divs = load 'NYSE_dividends' using PigStorage(',');
divs = load 'NYSE_dividends' as (exchange, symbol, date, dividends);
store processed into '/data/examples/processed';
store processed into 'processed' using HBaseStorage();
store processed into 'processed' using PigStorage(',');
dump processed;
```
Defaults: HDFS tab-delimited via PigStorage; relative paths from HDFS home `/users/yourlogin`; full URL e.g. `hdfs://nn.acme.com/data/examples/NYSE_dividends`; PigStorage/TextLoader support globs (Fig 5.9.1). dump to screen for debugging/prototyping/ad hoc; ≤0.7 format longs L/floats F, maps `[]` tuples `()` bags `{}`.
- foreach (per-record expressions, constants/field refs `$n`, arithmetic, bincond `?:`, map `#`, tuple `.`, UDFs, naming):
```pig
A = load 'input' as (user:chararray, id:long, address:chararray, phone:chararray, preferences:map[]);
B = foreach A generate user, id;
prices = load 'NYSE_daily' as (exchange, symbol, date, open, high, low, close, volume, adj_close);
gain = foreach prices generate close - open;
gain2 = foreach prices generate $6 - $3;
```
Null viral: `x + null = null`. Bincond e.g. `2 == 2 ? 1 : 4`→1; null test→null; mismatched branch types→error. Map `bat#'batting_average'`; tuple `t.x, t.$1`. UDF e.g. `UPPER(symbol)`, `SUM(upped.dividends)`. Naming: `describe sym;` → `sym: {symbol: chararray}` etc.
- filter (predicate == != > >= < <= on scalars; == != on maps/tuples; arithmetic precedence; chararray `matches` regex):
```pig
divs = load 'NYSE_dividends' as (exchange:chararray, symbol:chararray, date:chararray, dividends:float);
startswithcm = filter divs by symbol matches 'CM.*';
```
- group (different from SQL; collects same key; multi-key parentheses; `all`):
```pig
daily = load 'NYSE_daily' as (exchange, stock);
grpd = group daily by stock;
cnt = foreach grpd generate group, COUNT(daily);
daily = load 'NYSE_daily' as (exchange, stock);
grpd = group daily by stock;
store grpd into 'by_group';
daily = load 'NYSE_daily' as (exchange, stock, date, dividends);
grpd = group daily by (exchange, stock);
avg = foreach grpd generate group, AVG(daily.dividends);
daily = load 'NYSE_daily' as (exchange, stock);
grpd = group daily all;
cnt = foreach grpd generate COUNT(daily);
```
`group all` key is chararray literal `all`. describe multi-key shows `group:(exchange:bytearray,stock:bytearray)`.
- order (total order across partitions; single reducer implication in Hive section, but Pig source: total order means sorted per partition + partition n > partition n-1):
```pig
daily = load 'NYSE_daily' as (exchange:chararray, symbol:chararray, date:chararray, open:float, high:float, low:float, close:float, volume:int, adj_close:float);
bydate = order daily by date;
bydatensymbol = order daily by date, symbol;
```
- distinct (whole records):
```pig
daily = load 'NYSE_daily' as (exchange:chararray, symbol:chararray);
uniq = distinct daily;
```
- join (workhorse; keys per input; preserves `relation::field`; outer; multi-inner same keys; self via double load):
```pig
daily = load 'NYSE_daily' as (exchange, symbol, date, open, high, low, close, volume, adj_close);
divs = load 'NYSE_dividends' as (exchange, symbol, date, dividends);
jnd = join daily by symbol, divs by symbol;
jnd = join daily by (symbol, date) left outer, divs by (symbol, date);
A = load 'input1' as (x, y);
B = load 'input2' as (u, v);
C = load 'input3' as (e, f);
alpha = join A by x, B by u, C by e;
divs1 = load 'NYSE_dividends' as (exchange:chararray, symbol:chararray, date:chararray, dividends);
divs2 = load 'NYSE_dividends' as (exchange:chararray, symbol:chararray, date:chararray, dividends);
jnd = join divs1 by symbol, divs2 by symbol;
increased = filter jnd by divs1::date < divs2::date and divs1::dividends < divs2::dividends;
```
- limit/sample/parallel:
```pig
divs = load 'NYSE_dividends';
first10 = limit divs 10;
some = sample divs 0.1;
bysymbl = group daily by symbol parallel 10;
```
Sample 0.1=10%; parallel controls reduce-side parallelism only for group/order/distinct/join/limit/cogroup/cross.

## B11. UDF — register / define (Secs 5.9.4.4-13–17)
- Power via UDFs; ≤0.7 Java classes; Piggybank user-contributed (not in Pig JAR, register manually).
- Register JAR:
```pig
register 'your_path_to_piggybank/piggybank.jar';
divs = load 'NYSE_dividends' as (exchange:chararray, symbol:chararray, date:chararray, dividends:float);
backwards = foreach divs generate org.apache.pig.piggybank.evaluation.string.Reverse(symbol);
```
Tells Pig to include JAR in Hadoop job.
- Python UDFs (script in current dir, jython):
```pig
register 'production.py' using jython as bballudfs;
players = load 'baseball' as (name:chararray, team:chararray, pos:bag{t:(p:chararray)}, bat:map[]);
nonnull = filter players by bat#'slugging_percentage' is not null and bat#'on_base_percentage' is not null;
calcprod = foreach nonnull generate name, bballudfs.production((float)bat#'slugging_percentage', (float)bat#'on_base_percentage');
```
- Define alias + ctor args:
```pig
register 'your_path_to_piggybank/piggybank.jar';
define reverse org.apache.pig.piggybank.evaluation.string.Reverse();
divs = load 'NYSE_dividends' as (exchange:chararray, symbol:chararray, date:chararray, dividends:float);
backwards = foreach divs generate reverse(symbol);
```
- Static Java via invokers (InvokeForInt/Long/Float/Double/String; public static, args int/long/float/double/String/arrays, return int/long/float/double/String; no overload on return):
```pig
define hex InvokeForString('java.lang.Integer.toHexString', 'int');
divs = load 'NYSE_daily' as (exchange, symbol, date, open, high, low, close, volume, adj_close);
nonnull = filter divs by volume is not null;
inhex = foreach nonnull generate symbol, hex((int)volume);
```

## B12. Describe / Explain / Illustrate (Sec 5.10.1)
- Syntax highlighting/checking: editor packages (Fig 5.10.1); `-c`/`-check` parses + semantic checks; `-dryrun` checks syntax, expands macros/imports, param substitution.
- Describe (schema of relation, multiple allowed):
```pig
divs = load 'NYSE_dividends' as (exchange:chararray, symbol:chararray, date:chararray, dividends:float);
trimmed = foreach divs generate symbol, dividends;
grpd = group trimmed by symbol;
avgdiv = foreach grpd generate group, AVG(trimmed.dividends);
describe trimmed;
describe grpd;
describe avgdiv;
```
Outputs:
```
trimmed: {symbol: chararray,dividends: float}
grpd: {group: chararray,trimmed: {(symbol: chararray,dividends: float)}}
avgdiv: {group: chararray,double}
```
- Explain (plan Pig would use if stored alias; or whole script in Grunt `bin/pig -x local -e 'explain -script explain.pig'`):
```pig
divs = load 'NYSE_dividends' as (exchange, symbol, date, dividends);
grpd = group divs by symbol;
avgdiv = foreach grpd generate group, AVG(divs.dividends);
store avgdiv into 'average_dividend';
```
See B7 stages/figs.
- Illustrate (sample run for debugging large data):
```pig
divs = load 'NYSE_dividends' as (e:chararray, s:chararray, d:chararray, div:float);
recent = filter divs by d > '2009-01-01';
trimmd = foreach recent generate s, div;
grpd = group trimmd by s;
avgdiv = foreach grpd generate group, AVG(trimmd.div);
illustrate avgdiv;
```
(Fig 5.10.8 output in source.)
- Pig statistics (summary StartedAt/FinishedAt; Job Stats per MR job Input/Output/Counters/spills; Job DAG flow) from stats.pig example; JobTracker web `http://jt.acme.com:50030/jobtracker.jsp`; per-job maps/reduces/counters; debugging tips (local mode, logs on screen, attach debugger to local process, turn off features Fig 5.10.12); PigUnit (pigunit.pig + PigTest assertOutput, pigunit.jar via `ant jar pigunit-jar`).

Pig Latin preliminaries (source, exam-worthy):
- Alias permanent; reuse allowed but not recommended (`A=load; A=filter; A=foreach` loses track).
- Names start alphabetic, then alnum/`_`, ASCII only.
- Case: keywords insensitive (`LOAD`=load); relations/fields and UDFs sensitive (`A`≠`a`, `COUNT`≠`count`).
- Comments: `--` single-line, `/* */` multiline.
```pig
A = load 'foo'; --this is a single-line comment
/*
* This is a multiline comment.
*/
B = load /* a comment in the middle */'bar';
```

## B13. Advantages incl. Pig vs MapReduce
- Standard ops provided (join/filter/group by/order by/union etc.); MR provides group by directly (shuffle+reduce) and order by indirectly, filter/projection trivially in map, but join not provided (user-written).
- Complex nontrivial impls: handles skew (records per key rarely even) with join/order by rebalancing in some cases.
- Analyzable data flow: MR map/reduce internals opaque, no optimization/check; Pig analyzes script and understands flow.
- Type system: MR none (flexible but unchecked); Pig has types → pre/runtime error checks.
- Lower cost to write/maintain than Java MR (Top5 example vs Java).
- Comparing query vs dataflow (B5) advantage for pipelines.

## B14. Limitations + Exam Points + Conclusion
- Limitations (source-implied): no control-flow (no if/for); PigUnit jar not in standard dist (build needed); spills to disk when bags large (memory limits); deprecated Grunt cmds may be removed; local vs cluster differences; illustration/local testing needed for long jobs; YARN/scheduling/8-stage detail: Not sufficiently covered in the provided material.
- Exam Points: definition+open source; HDFS default + intermediate; 3-phase map/shuffle/reduce; DAG edges/nodes; Mary script verbatim; group-join SQL vs Pig; Top5 8 lines + store; logical (CoGroup) → physical (Local/Global/Package) → MR (map/combine/reduce, AVG split); Grunt fs/kill/exec/run; scalars 6 + complex 3 + nulls + schema/casts; relational ops list; register/define/invokers; describe/explain/illustrate.
- Conclusion: Pig Latin expresses parallel dataflows compiled to MR on HDFS, with Grunt + types + UDFs + diagnostics making multi-step analytics cheaper than hand-written MR.

---

# PART C — HIVE (Secs 5.11–5.15)

## C1. Intro / Definition
Hive is a data warehousing and SQL-like data processing tool on Apache Hadoop (Sec 5.11). Developed by Facebook to simplify querying/analyzing large-scale datasets in HDFS or compatible storage.

## C2. Key features / Core concept
- HiveQL: SQL-like language for complex transformations/analytics in familiar syntax.
- Schema on Read: applied when read, not ingested; handles semi/unstructured efficiently.
- Metastore: typically RDBMS-backed; stores tables/columns/partitions metadata; understands structure and optimizes execution.
- Partitioning/Bucketing: organizes into smaller parts; improves performance.
- Ecosystem: integrates HDFS, HBase, Spark.
- Extensibility: custom UDFs/UDAs for specialized ops.
- Optimization: query optimization, predicate pushdown, join optimization.
- For SQL-familiar analysts/engineers; abstracts distributed complexity; focus on analysis.
- Via CLI or Hive-connectivity tools; queries translated to MR (or Tez/Spark) on cluster.
- Batch-oriented; not best for real-time/interactive → SparkSQL/Impala more suitable.

## C3. Data types
### C3.1 Primitive
- TINYINT 1-byte (-128..127); SMALLINT 2-byte (-32768..32767); INT/INTEGER 4-byte; BIGINT 8-byte; FLOAT 4-byte; DOUBLE 8-byte; BOOLEAN; STRING variable; CHAR fixed; VARCHAR variable with max; DATE 'YYYY-MM-DD'; TIMESTAMP 'YYYY-MM-DD HH:MM:SS.sss'.
### C3.2 Complex
- ARRAY ordered same-type; MAP key-value (keys/values can differ); STRUCT named fields different types (like record); UNIONTYPE union of multiple types.

## C4. File formats
- TextFile: default, plain text, human-readable, not space-efficient for large.
- SequenceFile: binary, large datasets, better compression + ser/de; widely used in Hadoop.
- ORC (Optimized Row Columnar): columnar, better compression + query performance; efficient per-column retrieval.
- Parquet: columnar, efficient compression/encoding; common with Spark.
- Avro: serialization with schema evolution; binary + JSON-like schema; compact/versatile.
- RCFile (Record Columnar File): columnar, row groups, reduces overhead reading unneeded columns.
- Choice: ORC/Parquet for large analytical (compression/columnar); TextFile for small/human-readable.

## C5. DDL overview (HiveQL Data Definition)
HiveQL is Hive query language. Hive offers no support for row-level inserts, updates, deletes. Hive doesn't support transactions. DDL for creating/altering/dropping databases, tables, views, functions, indexes (Sec 5.13 intro).

Per-command tables below give Purpose / Syntax / Explanation / Example / Effect. VIEW/FUNCTION/INDEX detail: Not sufficiently covered in the provided material (source names them in intro but gives DATABASE/TABLE/partition/storage/ALTER/DROP detail only).

## C6. DDL — DATABASE (per-command)

| Item | Content (source) |
|---|---|
| Purpose (CREATE DATABASE) | Catalog/namespace of tables; default DB used if unspecified. |
| Syntax | `CREATE DATABASE [IF NOT EXISTS] <name> [COMMENT '...'] [LOCATION 'path'];` + `SCHEMA` keyword interchangeable with `DATABASE`; `SHOW DATABASES;` `DESCRIBE DATABASE <db>;` `USE <db>;` `DROP DATABASE [IF EXISTS] <db> [RESTRICT\|CASCADE];` |
| Explanation | IF NOT EXISTS avoids error; LOCATION overrides default warehouse dir; COMMENT descriptive; DESCRIBE shows comment + directory; USE sets working DB (like cd); DROP default RESTRICT requires tables dropped first, CASCADE drops with tables. |
| Example (verbatim) | See code block C6E |
| Effect | New dir under warehouse; SHOW lists default/financials/human_resources; DESCRIBE shows location `hdfs://master-server/user/hive/warehouse/financials.db` (pseudo-distributed localhost; local mode `file:///user/hive/warehouse/financials.db`); USE changes SHOW TABLES scope; DROP removes DB (CASCADE with tables). |

```sql
-- C6E verbatim
CREATE DATABASE financials;
CREATE DATABASE IF NOT EXISTS financials;
CREATE DATABASE human_resources;
SHOW DATABASES;
-- default
-- financials
-- human_resources
CREATE DATABASE financials LOCATION '/my/preferred/directory';
CREATE DATABASE financials COMMENT 'Holds all financial tables';
DESCRIBE DATABASE financials;
-- financials Holds all financial tables
-- hdfs://master-server/user/hive/warehouse/financials.db
USE financials;
SHOW TABLES;
DROP DATABASE IF EXISTS financials;
DROP DATABASE IF EXISTS financials CASCADE;
```

ALTER DATABASE (verbatim):
```sql
ALTER DATABASE financials SET DBPROPERTIES ('edited-by' = 'Joe Dba');
```
Purpose: set key-value DBPROPERTIES. Explanation: no other metadata changeable (name/dir). Effect: adds/updates property; no delete/unset way.

## C7. DDL — TABLE (CREATE / Managed / External / LIKE / Partitioned / Storage / DROP)

### C7.1 CREATE TABLE — Purpose/Syntax/Explanation/Example/Effect

Purpose: SQL-like with extensions for location/formats.

Example (verbatim, mydb.employees with COMMENT/TBLPROPERTIES/LOCATION):
```sql
CREATE TABLE IF NOT EXISTS mydb.employees (
name STRING COMMENT 'Employee name',
salary FLOAT COMMENT 'Employee salary',
subordinates ARRAY<STRING> COMMENT 'Names of subordinates',
deductions MAP<STRING, FLOAT>
COMMENT 'Keys are deductions names, values are percentages',
address STRUCT<street:STRING, city:STRING, state:STRING, zip:INT>
COMMENT 'Home address')
COMMENT 'Description of the table'
TBLPROPERTIES ('creator'='me', 'created_at'='2012-01-02 10:00:00', ...)
LOCATION '/user/hive/warehouse/mydb.db/employees';
```
Explanation: IF NOT EXISTS; DB-qualified name; per-column COMMENT; table COMMENT; TBLPROPERTIES creator/created_at; LOCATION explicit. Hive auto-adds `last_modified_by` (username) and `last_modified_time` (epoch seconds).
Effect + inspection (verbatim):
```sql
USE mydb;
SHOW TABLES;
-- employees
-- table1
-- table2
USE default;
SHOW TABLES IN mydb;
-- employees
DESCRIBE EXTENDED mydb.employees;
-- name string Employee name
-- salary float Employee salary
-- subordinates array<string> Names of subordinates
-- deductions map<string,float> Keys are deductions names, values are percentages
-- address struct<street:string,city:string,state:string,zip:int> Home address
-- Detailed Table Information Table(tableName:employees, dbName:mydb, owner:me, ...
-- location:hdfs://master-server/user/hive/warehouse/mydb.db/employees,
-- parameters:{creator=me, created_at='2012-01-02 10:00:00',
-- last_modified_user=me, last_modified_time=1337544510,
-- comment:Description of the table, ...}, ...)
DESCRIBE mydb.employees.salary;
-- salary float Employee salary
```
Single-column DESCRIBE + EXTENDED adds nothing.

### C7.2 Managed Tables
Purpose: Hive controls lifecycle (internal). Effect: DROP deletes metadata + data.

### C7.3 External Tables
Purpose: read existing files not owned by Hive; DROP deletes metadata only.

```sql
CREATE EXTERNAL TABLE IF NOT EXISTS stocks (
exchange STRING,
symbol STRING,
ymd STRING,
price_open FLOAT,
price_high FLOAT,
price_low FLOAT,
price_close FLOAT,
volume INT,
price_adj_close FLOAT)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ','
LOCATION '/data/stocks';
```
Explanation: EXTERNAL + required LOCATION (comma-delimited in /data/stocks); Hive does not own data.
Effect check:
```
... tableType:MANAGED_TABLE)
... tableType:EXTERNAL_TABLE)
```
via `DESCRIBE EXTENDED tablename` near Detailed Table Information end.
Copy schema only:
```sql
CREATE EXTERNAL TABLE IF NOT EXISTS mydb.employees3
LIKE mydb.employees
LOCATION '/path/to/data';
```

### C7.4 Partitioned, Managed Tables
Purpose: partition by country then state; changes storage to subdirs; partition filters prune.

```sql
CREATE TABLE employees (
name STRING,
salary FLOAT,
subordinates ARRAY<STRING>,
deductions MAP<STRING, FLOAT>,
address STRUCT<street:STRING, city:STRING, state:STRING, zip:INT>
)
PARTITIONED BY (country STRING, state STRING);
```
Effect dirs:
```
.../employees/country=CA/state=AB
.../employees/country=CA/state=BC
.../employees/country=US/state=AL
.../employees/country=US/state=AK
```
Base dir still `hdfs://master_server/user/hive/warehouse/mydb.db/employees`.
Inspection:
```sql
SHOW PARTITIONS employees;
-- Country=CA/state=AB
-- country=CA/state=BC
-- ...
-- country=US/state=AL
-- country=US/state=AK
DESCRIBE EXTENDED employees;
-- name string,
-- salary float,
-- ...
-- address struct<...>,
-- country string,
-- state string
-- Detailed Table Information...
-- partitionKeys:[FieldSchema(name:country, type:string, comment:null),
-- FieldSchema(name:state, type:string, comment:null)],
```
Load into partition:
```sql
LOAD DATA LOCAL INPATH '${env:HOME}/california-employees'
INTO TABLE employees
PARTITION (country = 'US', state = 'CA');
```
WHERE on partition values = partition filters.

### C7.5 External Partitioned Tables
```sql
CREATE EXTERNAL TABLE IF NOT EXISTS log_messages (
hms INT,
severity STRING,
server STRING,
process_id INT,
message STRING)
PARTITIONED BY (year INT, month INT, day INT)
ROW FORMAT DELIMITED FIELDS TERMINATED BY '\t';
```
Archive procedure (verbatim substance):
```sql
-- hadoop distcp /data/log_messages/2011/12/02 s3n://ourbucket/logs/2011/12/02
ALTER TABLE log_messages PARTITION(year = 2011, month = 12, day = 2)
SET LOCATION 's3n://ourbucket/logs/2011/01/02';
-- hadoop fs -rmr /data/log_messages/2011/01/02
```
Explanation: copy partition to S3 (distcp), ALTER partition LOCATION to S3, remove HDFS copy; keeps new in HDFS, old cheap on S3.
```sql
SHOW PARTITIONS log_messages;
-- year=2011/month=12/day=31
-- year=2012/month=1/day=1
-- year=2012/month=1/day=2
```

### C7.6 Customizing Storage Formats
Default `STORED AS TEXTFILE`; overload delimiters; alternatives SEQUENCEFILE/RCFILE binary+compression; input format class e.g. `org.apache.hadoop.mapred.TextInputFormat`; SerDe handles parsing; output format for query outputs; `ROW FORMAT SERDE` + `WITH SERDEPROPERTIES`; `STORED AS INPUTFORMAT ... OUTPUTFORMAT ...` must specify both.
```sql
CREATE TABLE employees (
name STRING,
salary FLOAT,
subordinates ARRAY<STRING>,
deductions MAP<STRING, FLOAT>,
address STRUCT<street:STRING, city:STRING, state:STRING, zip:INT>
)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY '\001'
COLLECTION ITEMS TERMINATED BY '\002'
MAP KEYS TERMINATED BY '\003'
LINES TERMINATED BY '\n'
STORED AS TEXTFILE;
```
TEXTFILE = alphanumeric incl. international, nonprinting terminators by default, each line one record.

### C7.7 DROP TABLE
```sql
DROP TABLE IF EXISTS employees;
```
IF EXISTS optional (error if missing without); managed deletes metadata+data.

## C8. DDL — ALTER (per-variant Purpose/Syntax/Explanation/Example/Effect)

### C8.1 Rename
```sql
ALTER TABLE log_messages RENAME TO logmsgs;
```
Metadata only.

### C8.2 Add / Move / Drop Partition
```sql
ALTER TABLE log_messages ADD IF NOT EXISTS
PARTITION (year = 2011, month = 1, day = 1) LOCATION '/logs/2011/01/01'
PARTITION (year = 2011, month = 1, day = 2) LOCATION '/logs/2011/01/02'
PARTITION (year = 2011, month = 1, day = 3) LOCATION '/logs/2011/01/03'
...;
ALTER TABLE log_messages PARTITION(year = 2011, month = 12, day = 2)
SET LOCATION 's3n://ourbucket/logs/2011/01/02';
ALTER TABLE log_messages DROP IF EXISTS PARTITION(year = 2011, month = 12, day = 2);
```
SET LOCATION does not move/delete old data. DROP removes partition metadata (managed data handling per table type).

### C8.3 Change Column (rename/reposition/type/comment)
```sql
ALTER TABLE log_messages
CHANGE COLUMN hms hours_minutes_seconds INT
COMMENT 'The hours, minutes, and seconds part of the timestamp'
AFTER severity;
```

### C8.4 Add Columns (append before partition cols)
```sql
ALTER TABLE log_messages ADD COLUMNS (
app_name STRING COMMENT 'Application name',
session_id LONG COMMENT 'The current session id');
```

### C8.5 Replace Columns (remove all, set new)
```sql
ALTER TABLE log_messages REPLACE COLUMNS (
hours_mins_secs INT COMMENT 'hour, minute, seconds from timestamp',
severity STRING COMMENT 'The message severity'
message STRING COMMENT 'The rest of the message');
```
Effectively renames hms, removes server/process_id from metadata only.

### C8.6 Table Properties (add/modify, not remove)
```sql
ALTER TABLE log_messages SET TBLPROPERTIES (
'notes' = 'The process id is no longer captured; this column is always NULL');
```

### C8.7 Storage Properties (fileformat/serde)
```sql
ALTER TABLE log_messages
PARTITION(year = 2012, month = 1, day = 1)
SET FILEFORMAT SEQUENCEFILE;
ALTER TABLE table_using_JSON_storage
SET SERDEPROPERTIES (
'prop3' = 'value3',
'prop4' = 'value4');
```

## C9. DDL — VIEW / FUNCTION / INDEX (gap-flagged)
- Source Sec 5.13 intro lists views, functions, indexes as DDL targets, but provided material gives no Purpose/Syntax/Example for them.
- VIEW: Not sufficiently covered in the provided material.
- FUNCTION (UDF/UDA): Not sufficiently covered in the provided material (beyond Sec 5.11 extensibility mention).
- INDEX: Not sufficiently covered in the provided material.
- Do not invent syntax; exam should cite DATABASE/TABLE/partition/storage/ALTER/DROP only.

## C10. DML — Loading / Inserting / Dynamic partitions / CTAS / Exporting (Secs 5.14.1–5.14.5 verbatim)

```sql
-- 5.14.1 bulk load into managed (partition created if missing, files copied)
LOAD DATA LOCAL INPATH '${env:HOME}/california-employees'
OVERWRITE INTO TABLE employees
PARTITION (country = 'US', state = 'CA');

-- 5.14.2 insert from query (OVERWRITE replaces partition/table; INTO appends)
INSERT OVERWRITE TABLE employees
PARTITION (country = 'US', state = 'OR')
SELECT * FROM staged_employees se
WHERE se.cnty = 'US' AND se.st = 'OR';

-- 5.14.3 dynamic partition (infer country/state from last two SELECT cols)
INSERT OVERWRITE TABLE employees
PARTITION (country, state)
SELECT ..., se.cnty, se.st
FROM staged_employees se;

-- 5.14.4 CTAS (schema from SELECT)
CREATE TABLE ca_employees
AS SELECT name, salary, address
FROM employees
WHERE se.state = 'CA';

-- 5.14.5 export (copy dirs if formatted, else INSERT DIRECTORY; fields as strings)
INSERT OVERWRITE LOCAL DIRECTORY '/tmp/ca_employees'
SELECT name, salary, address
FROM employees
WHERE se.state = 'CA';

FROM staged_employees se
INSERT OVERWRITE DIRECTORY '/tmp/or_employees'
SELECT * WHERE se.cty = 'US' and se.st = 'OR'
INSERT OVERWRITE DIRECTORY '/tmp/ca_employees'
SELECT * WHERE se.cty = 'US' and se.st = 'CA'
INSERT OVERWRITE DIRECTORY '/tmp/il_employees'
SELECT * WHERE se.cty = 'US' and se.st = 'IL';
```
Notes: Hive has no row-level ops, only bulk; can write files directly to correct dirs; OVERWRITE vs INTO; LOCAL vs HDFS URI e.g. `hdfs://master server/tmp/ca_employees`; multiple inserts to dirs; reducers determine file count; limited output customization without custom OUTPUTFORMAT. Dynamic partition properties Fig 5.14.1 in source.

## C11. HiveQL Queries — SELECT / WHERE / GROUP / HAVING / LIMIT / Aggregates / Partitions (Sec 5.15 verbatim selections)

```sql
SELECT name, salary FROM employees;
-- John Doe 100000.0
-- Mary Smith 80000.0
SELECT e.name, e.salary FROM employees e;
SELECT name, subordinates FROM employees;
-- John Doe ["Mary Smith","Todd Jones"]
SELECT name, deductions FROM employees;
-- John Doe {"Federal Taxes":0.2,"State Taxes":0.05,"Insurance":0.1}
SELECT name, subordinates[0] FROM employees;
-- John Doe Mary Smith / Todd Jones NULL (nonexistent -> NULL, 0-based)
SELECT name, deductions["State Taxes"] FROM employees;
-- John Doe 0.05
SELECT name, address.city FROM employees;
-- John Doe Chicago
SELECT symbol, `price.*` FROM stocks;
-- AAPL 195.69 197.88 194.0 194.12 194.12 ...

SELECT upper(name), salary, deductions["Federal Taxes"],
round(salary * (1 - deductions["Federal Taxes"])) FROM employees;

SELECT count(*), avg(salary) FROM employees;
-- 4 77500.0
SET hive.map.aggr=true;
SELECT count(*), avg(salary) FROM employees;

SELECT explode(subordinates) AS sub FROM employees;
-- Mary Smith / Todd Jones / Bill King (empty -> none; alias required)
SELECT parse_url_tuple(url, 'HOST', 'PATH', 'QUERY') as (host, path, query)
FROM url_table;

SELECT upper(name), salary, deductions["Federal Taxes"],
round(salary * (1 - deductions["Federal Taxes"])) FROM employees
LIMIT 2;
-- JOHN DOE 100000.0 0.2 80000

SELECT upper(name), salary, deductions["Federal Taxes"] as fed_taxes,
round(salary * (1 - deductions["Federal Taxes"])) as salary_minus_fed_taxes
FROM employees LIMIT 2;

FROM (
SELECT upper(name), salary, deductions["Federal Taxes"] as fed_taxes,
round(salary * (1 - deductions["Federal Taxes"])) as salary_minus_fed_taxes
FROM employees
) e
SELECT e.name, e.salary_minus_fed_taxes
WHERE e.salary_minus_fed_taxes > 70000;

SELECT name, salary,
CASE
WHEN salary < 50000.0 THEN 'low'
WHEN salary >= 50000.0 AND salary < 70000.0 THEN 'middle'
WHEN salary >= 70000.0 AND salary < 100000.0 THEN 'high'
ELSE 'very high'
END AS bracket FROM employees;

SELECT * FROM employees;
SELECT * FROM employees
WHERE country = 'US' AND state = 'CA'
LIMIT 100;
set hive.exec.mode.local.auto=true;

SELECT * FROM employees
WHERE country = 'US' AND state = 'CA';

SELECT name, address.street FROM employees WHERE address.street LIKE '%Ave.';
-- John Doe 1 Michigan Ave.
SELECT name, address.city FROM employees WHERE address.city LIKE 'O%';
SELECT name, address.street FROM employees WHERE address.street LIKE '%Chi%';
SELECT name, address.street
FROM employees WHERE address.street RLIKE '.*(Chicago|Ontario).*';

SELECT year(ymd), avg(price_close) FROM stocks
WHERE exchange = 'NASDAQ' AND symbol = 'AAPL'
GROUP BY year(ymd);
-- 1984 25.578625440597534 ...

SELECT year(ymd), avg(price_close) FROM stocks
WHERE exchange = 'NASDAQ' AND symbol = 'AAPL'
GROUP BY year(ymd)
HAVING avg(price_close) > 50.0;

SELECT name, salary FROM employees
WHERE cast(salary AS FLOAT) < 100000.0;
SELECT (2.0*cast(cast(b as string) as double)) from src;
```
- Arithmetic: same-type no coercion; mixed promotes smaller to wider (Fig 5.15.1).
- Functions: round/floor/ceil for DOUBLE→BIGINT preferred over cast (Figs 5.15.2–5.15.5); aggregates count/avg etc. (Fig 5.15.3); table-generating explode/parse_url_tuple (Fig 5.15.4); strings/maps/arrays/JSON/timestamps (Fig 5.15.5).
- Local-mode avoidance: `SELECT *` dumps directly; WHERE only on partition keys (±LIMIT) without MR; else `hive.exec.mode.local.auto=true` attempts local; otherwise MR.
- WHERE alias gotcha: cannot use SELECT alias in WHERE (error `Invalid table alias or column reference 'salary_minus_fed_taxes'`); use nested SELECT.
- Predicates Fig 5.15.6; float gotcha `>0.2` returns 0.2 rows due to types; BINARY (v0.8+) only BINARY→STRING cast.

## C12. Joins + ORDER vs SORT vs DISTRIBUTE vs CLUSTER + Sampling + UNION

### C12.1 Joins (only equi-joins)
```sql
-- Inner
SELECT a.ymd, a.price_close, b.price_close
FROM stocks a JOIN stocks b ON a.ymd = b.ymd
WHERE a.symbol = 'AAPL' AND b.symbol = 'IBM';
SELECT s.ymd, s.symbol, s.price_close, d.dividend
FROM stocks s JOIN dividends d ON s.ymd = d.ymd AND s.symbol = d.symbol
WHERE s.symbol = 'AAPL';
-- Left outer (keeps left, NULL for missing right)
SELECT s.ymd, s.symbol, s.price_close, d.dividend
FROM stocks s LEFT OUTER JOIN dividends d ON s.ymd = d.ymd AND s.symbol = d.symbol
WHERE s.symbol = 'AAPL';
-- Outer gotcha (filtering right WHERE turns outer to inner)
SELECT s.ymd, s.symbol, s.price_close, d.dividend
FROM stocks s LEFT OUTER JOIN dividends d ON s.ymd = d.ymd AND s.symbol = d.symbol
WHERE s.symbol = 'AAPL'
AND s.exchange = 'NASDAQ' AND d.exchange = 'NASDAQ';
-- Right outer
SELECT s.ymd, s.symbol, s.price_close, d.dividend
FROM dividends d RIGHT OUTER JOIN stocks s ON d.ymd = s.ymd AND d.symbol = s.symbol
WHERE s.symbol = 'AAPL';
-- Full outer
SELECT s.ymd, s.symbol, s.price_close, d.dividend
FROM dividends d FULL OUTER JOIN stocks s ON d.ymd = s.ymd AND d.symbol = s.symbol
WHERE s.symbol = 'AAPL';
-- Left semi (left rows with right match, no right cols)
SELECT s.ymd, s.symbol, s.price_close
FROM stocks s LEFT SEMI JOIN dividends d ON s.ymd = d.ymd AND s.symbol = d.symbol;
-- Cartesian (no ON)
SELECTS * FROM stocks JOIN dividends;
-- Map-side (small tables cached, streamed largest, no reduce)
SELECT /*+ MAPJOIN(d) */ s.ymd, s.symbol, s.price_close, d.dividend
FROM stocks s JOIN dividends d ON s.ymd = d.ymd AND s.symbol = d.symbol
WHERE s.symbol = 'AAPL';
```
Optimizations: same ON key across 3 tables → single MR job; last table assumed largest, buffered others, stream last.

### C12.2 ORDER vs SORT vs DISTRIBUTE vs CLUSTER
```sql
SELECT s.ymd, s.symbol, s.price_close
FROM stocks s
ORDER BY s.ymd ASC, s.symbol DESC;

SELECT s.ymd, s.symbol, s.price_close
FROM stocks s
SORT BY s.ymd ASC, s.symbol DESC;

SELECT s.ymd, s.symbol, s.price_close
FROM stocks s
DISTRIBUTE BY s.symbol
SORT BY s.symbol ASC, s.ymd ASC;
-- 1984-09-07 AAPL 26.5 ...

SELECT s.ymd, s.symbol, s.price_close
FROM stocks s
CLUSTER BY s.symbol;
-- shorthand when same cols, ascending: DISTRIBUTE BY x SORT BY x ASC
```
- ORDER BY total ordering via single reducer (slow on large); SORT BY local per-reducer ordering; DISTRIBUTE BY controls reducer division (key-value); CLUSTER BY = DISTRIBUTE+SORT same cols ascending.

### C12.3 Sampling
```sql
SELECT * from numbers TABLESAMPLE(BUCKET 3 OUT OF 10 ON rand()) s;
-- e.g. 2 / 4
SELECT * FROM numbersflat TABLESAMPLE(0.1 PERCENT) s;
CREATE TABLE numbers_bucketed (number int) CLUSTERED BY (number) INTO 2 BUCKETS;
SET hive.enforce.bucketing=true;
INSERT OVERWRITE TABLE numbers_bucketed SELECT number FROM numbers;
-- dfs -ls /user/hive/warehouse/mydb.db/numbers_bucketed;
-- .../000000_0 / .../000001_0
```
Bucket on rand() representative; block sampling by percent; bucket-table pruning alternative.

### C12.4 UNION ALL (same cols/types per position)
```sql
SELECT log.ymd, log.level, log.message
FROM (SELECT l1.ymd, l1.level,
l1.message, 'Log1' AS source
FROM log1 l1
UNION ALL
SELECT l2.ymd, l2.level,
l2.message, 'Log2' AS source
FROM log1 l2
) log
SORT BY log.ymd ASC;
```

## C13. Diagrams — Hive flow, partition dirs, map-side vs reduce join

### C13.1 Hive flow (source: CLI → HiveQL → MR/Tez/Spark on Hadoop; metastore + HDFS)
```
+--------+   HiveQL   +------+   MR/Tez/Spark jobs   +---------+
| CLI /  | ---------> | Hive | --------------------> | Hadoop  |
| tools  |            | (metastore: tables/cols/     | cluster |
+--------+            |  partitions; optimizer:     | (HDFS / |
                      |  predicate pushdown, join)  |  HBase /|
                      +------+                       Spark)  |
                             Optimized + HDFS data  +---------+
```

### C13.2 Partition dirs (managed employees; external log_messages)
```
hdfs://.../mydb.db/employees/
  country=CA/state=AB/
  country=CA/state=BC/
  country=US/state=AL/
  country=US/state=AK/
  country=US/state=CA/  <- LOAD DATA ... PARTITION(country='US',state='CA')
```
SHOW PARTITIONS lists them; DESCRIBE EXTENDED shows partitionKeys; WHERE partition = filter.

### C13.3 Map-side vs reduce (common) join
```
Common join:  map (key) -> shuffle -> reduce (join)  [needs reduce]
Map-side:     small tables cached in memory + largest streamed via mappers
              -> join map-side, eliminate reduce  [/*+ MAPJOIN(d) */]
```

## C14. Advantages / Limitations / Exam Points / Conclusion (Hive)
- Advantages: SQL-familiar; schema-on-read for semi/unstructured; metastore optimization; partitioning/bucketing performance; ecosystem (HDFS/HBase/Spark); UDF/UDA extensibility; optimizer (predicate pushdown/join); abstracts distribution.
- Limitations (source): no row-level insert/update/delete; no transactions; only equi-joins; ORDER BY single-reducer slow; batch-oriented, not real-time/interactive (use SparkSQL/Impala); UNION requires same count/types; outer WHERE gotcha; float comparison gotcha; alias not usable in WHERE; VIEW/FUNCTION/INDEX: Not sufficiently covered in the provided material; YARN/scheduling: Not sufficiently covered in the provided material.
- Exam Points: definition + Facebook; 8 features; types primitive/complex; formats 6 with ORC/Parquet columnar; DDL DATABASE/TABLE/partition/storage/ALTER/DROP verbatim; DML LOAD/INSERT/CTAS/DIRECTORY; queries SELECT/WHERE/GROUP/HAVING/LIMIT/JOIN/ORDER-SORT-DISTRIBUTE-CLUSTER/sampling/UNION; MAPJOIN hint; local-mode cases.
- Conclusion: Hive gives SQL-like warehousing on Hadoop via HiveQL→MR/Tez/Spark with metastore/partitions/optimization for batch analytics by SQL users.

---

# PART D — APPENDIX (exam-ready)

## D1. 15-mark table (8 Qs, source-only)

| # | 15-mark Q (source syllabus) | Answer chain (sections to write) | Must-draw |
|---|---|---|---|
| 1 | Explain HBase data model and architecture with suitable example. | A2 def → A3 core → A4 tables (7 objects + 4 components) → A7 diagrams + table layout → A8 Java put/get/scan → A9/A11 | Cluster path + table layout |
| 2 | Describe HBase implementation steps and clients. | A5 9 steps → A6 procedure → A12 clients table → A8 code → caution docs/expert | Cluster path |
| 3 | Discuss HBase praxis with real-world applications. | Sec 5.5 8 praxis bullets → A11 uses → A4 model care → A8 retrieval/versioning | Table layout |
| 4 | Explain Pig Latin dataflow, DAG and 3-phase MapReduce with Mary word-count. | B1/B2 DAG → B3 3-phase (flag 8-stage gap) → B4 Mary verbatim + explanations → B7 compilation | DAG + map-shuffle-reduce |
| 5 | Compare SQL vs Pig Latin (group-join) and Pig vs MapReduce with Top-5 example. | B5 SQL vs Pig verbatim → B6 Top5 verbatim + line meanings → B13 advantages | Pipeline flow |
| 6 | Explain Pig data model, schema/casts, Grunt and UDFs. | B9 scalars/complex/nulls/schema/casts → B8 Grunt → B11 register/define/invokers → B10 ops | Type/schema sketch |
| 7 | Explain Hive architecture, data types, file formats and DDL (databases/tables/partitions/storage/alter/drop). | C1/C2 → C3/C4 → C6–C8 verbatim SQL + Effects | Hive flow + partition dirs |
| 8 | Write HiveQL queries: SELECT/WHERE/GROUP/HAVING/JOIN/ORDER/Sampling/UNION with optimizations. | C10 DML → C11 queries → C12 joins/order-sort/mapjoin/sampling/union → local-mode | Map vs reduce join |

## D2. High / Very High answer chains + Must-Draw + Keywords + Must-Write
- High: HBase model + regions; Pig Mary + Top5; Hive partitions + DDL; Hive joins + ORDER/SORT.
- Very High: HBase 9 steps + Java; Pig logical→physical→MR; Hive DML + sampling/UNION + MAPJOIN.
- Must-Draw: HBase Client→HMaster→RegionServers→Regions→HDFS; HBase table (rowkey/family/qualifier/timestamp/value); Pig DAG + 3-phase; Pig logical/physical/MR blocks; Hive flow; partition dir tree; map-side vs reduce join.
- Keywords: Bigtable; sparse; lexicographic; cell address/key; region split; eventual; HMaster/RegionServer/ZooKeeper/HDFS; DAG edges/nodes; map/shuffle/reduce; TOKENIZE/flatten/group/COUNT; logical/physical/MR; Local/Global/Package; Grunt fs/exec/run; int/long/float/double/chararray/bytearray; map/tuple/bag; register/define; describe/explain/illustrate; HiveQL; schema-on-read; metastore; ORC/Parquet; managed/external; partition filter; MAPJOIN; DISTRIBUTE/SORT/CLUSTER; TABLESAMPLE; UNION ALL.
- Must-Write (verbatim): Java HBaseConfiguration.create + Put("row1","cf1","col1","value1") + Get("row1") + Scan row1→row3; Pig Mary 5 lines; Pig Top5 8 lines + store; Hive CREATE employees (5 cols + partition) + external stocks + ALTER variants + SELECT/JOIN/MAPJOIN + ORDER/SORT/DISTRIBUTE/CLUSTER + sampling/UNION.
- Gaps to flag in exam if asked: YARN internals, 8-stage shuffle, scheduler Types, VIEW/FUNCTION/INDEX syntax: Not sufficiently covered in the provided material.

## D3. 2-mark table (~25)

| # | Q | A (one-two lines, source) |
|---|---|---|
| 1 | HBase full form / type? | Open-source distributed non-relational scalable NoSQL on Hadoop; Bigtable-modeled. |
| 2 | HBase query language? | Not SQL-based; filtering/scanning on row keys/column values. |
| 3 | Column family rule? | Defined at creation; number unchangeable; columns dynamic per row. |
| 4 | Cell? | Row key + family + qualifier + timestamp + value; triple = address/key. |
| 5 | Row key order? | Lexicographic sorted; efficient range scans. |
| 6 | Versions default? | Only most recent unless configured; timestamped. |
| 7 | Region? | Subset per server; dynamic split; redistribute on failure. |
| 8 | Daemons? | HMaster, RegionServers, ZooKeeper (+HDFS). |
| 9 | Config files? | hbase-site.xml, hbase-env.sh, hbase-default.xml; ZK quorum + HDFS dir. |
| 10 | HBase clients (4)? | Java API, Shell, REST, Thrift (+Async/MR/Spark). |
| 11 | Put example? | `Put("row1")+addColumn("cf1","col1","value1")`. |
| 12 | Scan range? | `Scan withStartRow("row1") withStopRow("row3")` + scanner loop. |
| 13 | Pig? | Parallel dataflow engine on Hadoop; language Pig Latin. |
| 14 | DAG? | Edges=data flows, nodes=operators. |
| 15 | 3 phases? | Map per-record; shuffle by key to same reducer; reduce per-key groups. |
| 16 | Mary input? | 4-line rhyme; TOKENIZE+flatten+group+COUNT+dump. |
| 17 | Pig vs SQL? | Procedural how vs declarative what; no subquery/temp-table need. |
| 18 | Grunt? | Interactive shell; `pig -x local`; `quit`/Ctrl-D; waits for store/dump. |
| 19 | Grunt HDFS? | Via `fs` e.g. `fs -ls`; copyFromLocal/copyToLocal serial; rmr recursive. |
| 20 | Scalar types? | int/long/float/double/chararray/bytearray. |
| 21 | Complex types? | map `['k'#'v']`, tuple `('a',1)`, bag `{('a',1)}`. |
| 22 | Register? | `register '...jar'` / `register '...py' using jython as alias`; `define` alias. |
| 23 | describe/explain/illustrate? | Schema / execution plan (logical→physical→MR) / sample run. |
| 24 | Hive? | Warehousing SQL-like on Hadoop; Facebook; HiveQL→MR/Tez/Spark; batch not real-time. |
| 25 | Schema approach? | Schema on read; metastore RDBMS-backed. |
| 26 | Formats? | Text/Sequence/ORC/Parquet/Avro/RCFile; ORC/Parquet columnar large analytics. |
| 27 | Managed vs external? | Managed DROP deletes data; external DROP keeps data (LOCATION required). |
| 28 | Partition e.g.? | `PARTITIONED BY (country,state)` → `country=US/state=CA` dirs; SHOW PARTITIONS. |
| 29 | Joins? | Only equi; inner/left/right/full/semi/cartesian/map-side `/*+ MAPJOIN(d) */`. |
| 30 | ORDER vs SORT? | ORDER total single reducer; SORT local per-reducer; DISTRIBUTE division; CLUSTER shorthand. |

## D4. Viva short
- HBase: Bigtable-model NoSQL, sparse column-family, lexicographic keys, regions split, HA/replication, eventual, Java/Shell/REST/Thrift/Async/MR/Spark, non-SQL filtering/scanning.
- Pig: dataflow/DAG, HDFS default, 3-phase only, Mary/Top5 verbatim, logical (CoGroup) → physical (Rearrange/Package) → MR (map/combine/reduce), Grunt fs/kill/exec/run, types/casts, register/define, describe/explain/illustrate.
- Hive: HiveQL warehousing, schema-on-read, metastore, ORC/Parquet, managed/external, partitions, LOAD/INSERT/CTAS/DIRECTORY, SELECT/WHERE/GROUP/HAVING/JOIN/ORDER-SORT/MAPJOIN/TABLESAMPLE/UNION, batch.
- Gaps: YARN, 8-stage shuffle, scheduler types, VIEW/FUNCTION/INDEX detail: Not sufficiently covered in the provided material.

## D5. Diagrams list (must practice)
1. HBase cluster path Client→HMaster→RegionServers→Regions→HDFS.
2. HBase table layout + cell address.
3. Pig DAG + 3-phase map/shuffle/reduce.
4. Pig compilation logical→physical→MR.
5. Grunt/HDFS interaction sketch.
6. Hive flow CLI→Hive(metastore/optimizer)→Hadoop.
7. Partition directory tree.
8. Map-side vs reduce join.
9. Sampling/UNION flow.

---
*End. Source-only; YARN/8-stage/Types/Scheduling: Not sufficiently covered in the provided material.*

---

# UNIT V (FILE CONTENT) – STREAMING AND REAL-TIME PROCESSING
> Source: `unit_5 notes.pdf`. Syllabus HBase/Pig/Hive/HiveQL: Not sufficiently covered in the provided material (no verifiable syntax in this PDF).

> Scope note: This file covers ONLY what is verifiable in `unit_5 notes.pdf` (Secs 5.1–5.11, STREAMING AND REAL TIME DATA PROCESSING). No HBase/Pig/Hive/HiveQL syntax is invented. Where HBase is named in the PDF (NoSQL list in Sec 5.2), it is reproduced only as a name, not as syntax.

---

# PART A — SYLLABUS COVERAGE AUDIT (source-only)

| Syllabus item | Status in `unit_5 notes.pdf` | Verifiable evidence |
|---|---|---|
| HBase | Not sufficiently covered | Only name-mention in Sec 5.2 Data Storage NoSQL list (MongoDB, Cassandra, HBase). No architecture, no commands, no syntax in this PDF. |
| Pig | Not sufficiently covered | No Pig content found in this PDF. No Latin syntax, no architecture. |
| Hive | Not sufficiently covered | No Hive architecture/content found in this PDF. |
| HiveQL – DDL | Not sufficiently covered | No DDL syntax (CREATE/DESCRIBE etc.) in this PDF. |
| HiveQL – Queries | Not sufficiently covered | No SELECT/JOIN/GROUP BY HiveQL examples in this PDF. |

Rules applied for Part A:
- No invented diagrams/syntax for HBase/Pig/Hive/HiveQL.
- No invented commands, tables, or queries.
- Only verbatim Iris Python block (Sec 5.10) is reproduced as code in this file.

---

# PART B — EXAM-DEPTH CONTENT (15-mark level, source-only)

General exam note (from PDF): Sec 5.9 is explicitly "Techniques for Streaming Data Processing – Refer 5.5". Therefore 5.5 content is answerable for both 5.5 and 5.9.

---

## B1 — STREAMING / STREAMING DATA ARCHITECTURE (Sec 5.1)

### B1.1 Definition (verbatim core)
- "Streaming data is data in motion – a continuous flow of data generated in real-time from various data sources."
- "Streaming data arrives sequentially over time in a continuous fashion rather than in bulk batches."
- "A streaming data architecture is a network of specialized software components designed to" ingest/process/store/analyze/transform/aggregate/enrich (see B1.4).

### B1.2 Key statistics (must-write numbers)
- In 2020: total data generated ~1.7 megabytes per second per person, totaling 44 zettabytes.
- By 2025 (estimate in notes): stream data generated globally ~463 zettabytes.
- Inference in notes: this volume prompted shift from batch to real-time streams.
- Transition noted: from "painstaking integration of Hadoop frameworks toward single-service solutions capable of transforming event Streams from non-traditional data sources into analytics-ready data."

### B1.3 Key Takeaways (5 bullets, verbatim sense)
1. Data streaming is continuous flow essential for 463+ ZB globally.
2. Real-time architectures give competitive advantage through immediate insights.
3. Modern streaming offers superior scalability, pattern detection, ROI vs traditional.
4. Implementation needs careful planning: integration, scalability, consistency challenges.
5. Stream data centers evolving for continuous flows + real-time analytics.

### B1.4 Four purposes of streaming data architecture (must-write list)
1. Ingest massive volumes of real-time data from multiple stream sources.
2. Process raw data as it is generated.
3. Store, analyze, and transform data for immediate business insights.
4. Aggregate and enrich the data before it becomes stale in another data system.

### B1.5 Contrast line (exam sentence)
- "Unlike conventional batch data architectures, streaming solutions handle data flows continuously, enabling real-time analytics that keep organizations competitive in today's fast-paced business environment."

### B1.6 Eight common stream data sources (verbatim list)
1. Server and security logs
2. Data from consumers' mobile devices
3. Data firehose from IoT sensors and connected devices
4. Real-time advertising platforms
5. Social media feeds
6. Changes in the stock market
7. Financial data showing stock price movements
8. Enterprise data from monitoring systems
- Plus generic example line: "sensor reporting current temperature or a user clicking a link on a web page."

### B1.7 Six-step streaming workflow (Sec 5.5, also answers 5.9)
1. Data Generation: raw data continuously generated from stream sources.
2. Ingestion: stream processor captures continuous flow.
3. Processing: pipelines transform, filter, enrich.
4. Analysis: streaming analytics detect patterns, generate insights.
5. Storage: data lake / warehouse store processed data.
6. Action: applications respond, often automated.

### B1.8 ASCII diagram (exam-reproducible)
```
[SOURCES] --> [INGESTION] --> [PROCESSING] --> [ANALYSIS] --> [STORAGE] --> [ACTION]
   |               |                |                |               |            |
e.g. logs     stream processor   transform/      detect patterns  data lake/  automated
mobile/IoT    captures flow      filter/enrich   generate         warehouse   response
ads/social                                        insights        persists
market/finance
monitoring
```

### B1.9 Diagram explanation (how to write in exam)
- Left to right = time order of data-in-motion.
- Sources generate continuously, not in batches.
- Ingestion buffers/captures; Processing cleans/enriches; Analysis extracts value; Storage retains for history + real-time; Action closes loop.
- Label arrow as "continuous flow, sequential over time."

### B1.10 Tools named with this architecture
- Message brokers: Apache Kafka, Amazon Kinesis Data Streams, RabbitMQ.
- Analytics: Amazon Kinesis Data Analytics, Azure Stream Analytics.
- Storage: cloud data lakes / warehouses.

### B1.11 Examples (2-line)
- Temperature sensor stream; web click stream.

### B1.12 Advantages (as per 5.1 Key Takeaways)
- Scalability, pattern detection, ROI, immediate insights, competitiveness.

### B1.13 Challenges (as previewed in 5.1)
- Integration, scalability, data consistency; detailed in B2/B4.

### B1.14 Must-write exam lines + keywords
- Keywords: `data in motion`, `continuous flow`, `sequentially over time`, `44 zettabytes`, `463 zettabytes`, `1.7 MB/s/person`, `ingest/process/store/analyze/aggregate/enrich`, `before it becomes stale`.
- Must-write: definition + 4 purposes + 8 sources + 6 steps + diagram.

---

## B2 — REAL-TIME ANALYTICS / REAL-TIME DATA PROCESSING (Sec 5.2)

### B2.1 Definition (verbatim core)
- "Real-time analytics involves continuously processing and analyzing data immediately as it is collected, enabling instant decision-making and responses."
- "Real-time analytics in Big Data provides the ability to extract useful insights quickly from massive datasets."
- "Analyze data streams as they are generated, rather than relying on historical analysis alone."
- "Logic and mathematics are put into the data, so it can give users a perception for making real-time decisions."
- Finance example: "real-time big data analytics uses data in financial databases to notify trading decisions."

### B2.2 On-demand vs continuous (must-write distinction)
- On-demand: notifies results when user requests it.
- Continuous: renovates/updates users as events happen; can be programmed to answer automatically to certain events.
- Example in notes: real-time web analytics might refurbish/notify administrator if page load goes out of present boundary.

### B2.3 Three customer-analytics examples (with phrasing-quirk flag — see C6, reproduced without correction)
1. "Viewing orders as they happen for better tracing and to identify fashion." [flagged phrasing]
2. "Continually modernize customer activity like page views and shopping cart use to understand user etiquette." [flagged phrasing]
3. "Choose customers with advancement as they shop for items in a store, affecting real-time decisions." [flagged phrasing]

### B2.4 Stage 1 — Data Ingestion (tools: Kafka/RabbitMQ/Kinesis)
- Continuous Data Collection: sensors, IoT, social feeds, transaction logs, app DBs; structured/semi-structured/unstructured.
- Stream Processing (ingest): captured/processed in real-time as it arrives.
- Technologies: Apache Kafka, RabbitMQ, Amazon Kinesis (high-throughput, reliable).

### B2.5 Stage 2 — Data Processing Engines (tools: Flink/Storm/Spark Streaming)
- Stream platforms: Apache Flink, Apache Storm, Spark Streaming — continuous flows, complex event processing, transformations, aggregations, filtering.
- In-Memory Processing: process in memory not disk → low latency.
- Parallel Processing: distribute across nodes/processors.

### B2.6 Stage 3 — Real-Time Querying (tools: Druid/ClickHouse/Redshift Spectrum)
- Low-latency engines: Apache Druid, ClickHouse, Amazon Redshift Spectrum → near-instant results.
- Complex queries: joins, aggregations, window functions, pattern matching.

### B2.7 Stage 4 — Data Storage (tools: InfluxDB/Timescale/OpenTSDB + MongoDB/Cassandra/HBase)
- Time-series DBs: InfluxDB, TimescaleDB, OpenTSDB — optimized for time-stamped points.
- NoSQL: MongoDB, Cassandra, HBase — flexible for unstructured/semi-structured, horizontal scale. [Name-only; no syntax invented.]

### B2.8 Stage 5 — Visualization Tools (tools: Tableau/PowerBI/Grafana/Kibana)
- Dashboards/BI: Tableau, Power BI, Grafana, Kibana — interactive/customizable real-time monitoring.
- Alerts/Notifications: predefined conditions/thresholds → proactive response (failures, breaches, business metrics).

### B2.9 ASCII pipeline diagram (exam-reproducible)
```
Sources --> [INGESTION] --> [PROCESSING ENGINES] --> [QUERY] --> [STORAGE] --> [VISUALIZATION]
sensors      Kafka            Flink / Storm           Druid        InfluxDB      Tableau
IoT          RabbitMQ         Spark Streaming         ClickHouse   Timescale     Power BI
social       Kinesis          in-mem + parallel       Redshift     OpenTSDB      Grafana
logs/DBs                                     Spectrum  Mongo/Cass/HBase  Kibana
                                                 |                     + Alerts
                                          joins/windows/patterns
```

### B2.10 Diagram explanation
- Ingestion = reliable high-throughput capture; Processing = transform/aggregate/filter; Query = low-latency SQL-like ops; Storage = time-series + NoSQL; Visualization = dashboards + alerts.
- Emphasize in-memory + parallel for latency.

### B2.11 Benefits — 8 groups (exam-expandable; prompt asks 7, PDF gives 8 — write all)
1. Immediate Insights: faster decisions, proactive problem solving.
2. Enhanced Operational Efficiency: optimized processes, resource allocation (labor/inventory/energy).
3. Improved Customer Experience: personalized interactions, responsive service.
4. Competitive Advantage: market responsiveness, innovation.
5. Enhanced Risk Management: fraud detection, operational risk management.
6. Improved Financial Performance: revenue optimization (dynamic pricing), cost reduction.
7. Enhanced Collaboration: data-driven culture, transparent ops via dashboards.
8. Regulatory Compliance: real-time monitoring, audit trails.

### B2.12 Challenges — 8 (must-write list)
1. Data Latency: minimize delay despite volume/velocity.
2. Scalability: massive growing volumes, distributed frameworks needed.
3. Data Quality: accuracy; bad data → wrong decisions.
4. Integration Complexity: seamless flow sources→platforms→apps.
5. Resource Intensive: high compute/storage, cost, advanced HW/SW.
6. Data Security: continuous transmission → vulnerable to attacks; privacy.
7. Technical Expertise: need Big Data/data science/integration talent.
8. Cost Implications: infra + tools + HR expensive; weigh benefits vs costs.

### B2.13 Applications — 11 (must-write list)
1. Predictive Maintenance (manufacturing/utilities/transport).
2. Fraud Detection (finance/e-commerce/insurance).
3. Customer Experience Management (retail/hospitality/online).
4. Smart Cities (traffic/transit/safety/environment).
5. Healthcare (vitals, resources, timely interventions).
6. Financial Trading (trends/anomalies/optimal execution).
7. Supply Chain (shipments/inventory/routes).
8. Telecommunications (performance/outages/bandwidth).
9. Energy Management (smart meters/sensors, cost/sustainability).
10. Marketing & Advertising (campaign measure + on-fly adjustment).
11. Retail & E-commerce (inventory/pricing/shopping experience).

### B2.14 Must-write exam lines + keywords
- Keywords: `continuously/immediately`, `on-demand vs continuous`, `Kafka/RabbitMQ/Kinesis`, `Flink/Storm/Spark Streaming`, `in-memory`, `Druid/ClickHouse/Redshift Spectrum`, `InfluxDB/Timescale/OpenTSDB`, `Tableau/PowerBI/Grafana/Kibana`, `latency/scalability/quality/security/cost`.
- Must-write: definition + on-demand/continuous + 5 stages with tools + 8 challenges + 11 apps.

---

## B3 — BATCH vs STREAMING (Sec 5.3)

### B3.1 Batch definition (verbatim)
- "Batch processing refers to the processing of a high volume of data in a batch within a specific time span."
- "It processes large volumes of data all at once."
- "Batch processing is used when data size is known and finite."
- "It takes a little longer time to process data."
- "It requires dedicated staff to handle issues."
- "A batch processor processes data in multiple passes."
- "When data is collected over time and similar data batched/grouped together then in that case batch processing is used."

### B3.2 Stream definition (verbatim)
- "Stream processing refers to processing of continuous stream of data immediately as it is produced."
- "It analyzes streaming data in real time."
- "Stream processing is used when the data size is unknown and infinite and continuous."
- "It takes few seconds or milliseconds to process data."
- "In stream processing data output rate is as fast as data input rate."
- "Stream processor processes data in few passes."
- "When data stream is continuous and requires immediate response then in that case stream processing is used."

### B3.3 Batch challenges (2)
- Debugging difficult, needs dedicated professionals.
- Software + training high initial expense (scheduling/triggering/notification).

### B3.4 Batch advantages (3)
- Efficiency handling large volumes (combine + process at once).
- Reduced costs (mass processing, can run off-hours).
- Simplified error handling (batch audit/correction easy).

### B3.5 Batch disadvantages (2)
- Delayed results (considerable time delay).
- Inflexibility (hard to alter/new inputs until current batch done).

### B3.6 Stream challenges (2)
- Input vs output rate mismatch problem.
- Cope with huge amount + immediate response.

### B3.7 Stream advantages (3)
- Real-Time Processing (outputs results + actions).
- Continuous Data Handling (constant stream analyzed ASAP).
- Scalability (manage data flooding, large-scale).

### B3.8 Stream disadvantages (2)
- Complexity (hard to implement/manage, special skills).
- Higher Costs (more compute vs batch).

### B3.9 Five-point theory difference (exam paragraph form)
1. Approach: batch = large volumes at once offline, scheduled/intervals; stream = real-time continuous, near-real-time results.
2. Latency: batch slower; stream low-latency immediate.
3. Volume: batch suits large historical volumes in batches (easier manage/optimize); stream designed for high volumes in real-time.
4. Complexity: batch less complex (offline batches); stream more complex (real-time, esp. complex apps).
5. Use cases: batch = warehousing/mining/analytics on historical; stream = monitoring/fraud/IoT on generated data.

### B3.10 Twelve-row comparison table (verbatim sense, exam-ready)

| # | Batch Processing | Stream Processing |
|---|---|---|
| 1 | Processing of high volume in batch within specific time span | Processing of continuous stream immediately as produced |
| 2 | Processes large volume all at once | Analyzes streaming data in real time |
| 3 | Data size known and finite | Data size unknown and infinite in advance |
| 4 | Processed in multiple passes | Generally processed in few passes |
| 5 | Takes longer time | Takes few seconds or milliseconds |
| 6 | Input graph static | Input graph dynamic |
| 7 | Analyzed on a snapshot | Analyzed on continuous |
| 8 | Response after job completion | Response immediately |
| 9 | Examples: MapReduce, Spark, GraphX | Examples: spark streaming, S4 (Simple Scalable Streaming System) |
| 10 | Used in payroll/billing, food processing | Used in stock market, e-commerce transactions, social media |
| 11 | Processes in batches/sets, typically stored in DB/file system | Processes in real-time as generated/received |
| 12 | Processes in discrete finite batches/jobs | Processes continuously and incrementally |

### B3.11 Platform examples (must-write)
- Batch: distributed platforms MapReduce, Spark, GraphX.
- Stream: spark streaming, S4.

### B3.12 Domain examples (must-write)
- Batch: payroll and billing system, food processing system.
- Stream: stock market, e-commerce transactions, social media.

### B3.13 ASCII diagram (exam-reproducible)
```
BATCH:  Collect over time --> Group/Batch --> Process (multi-pass, slow) --> Response AFTER job
                             [known finite]   [static graph, snapshot]

STREAM: Source (continuous) --> Process immediately (few passes, ms/sec) --> Response IMMEDIATE
        [unknown infinite]      [dynamic graph, continuous]   output rate ~= input rate
```

### B3.14 Must-write exam lines + keywords
- Keywords: `known finite vs unknown infinite`, `multiple vs few passes`, `static vs dynamic graph`, `snapshot vs continuous`, `after job vs immediate`, `MapReduce/Spark/GraphX vs streaming/S4`.
- Must-write: both verbatim defs + 5-point theory + table + examples.

---

## B4 — APPLICATIONS / ESTUARY CASES (Sec 5.4)

### B4.1 Exam framing line (verbatim sense)
- "Real-time analytics isn't just about building flashy dashboards. It's transforming industries by helping teams make decisions, trigger actions, and deliver experiences in the moment."

### B4.2 Case 1 — E-Commerce: Real-Time Inventory & Promotions (19%)
- Problem: buying out-of-stock → refunds + cart abandonment.
- Solution: Postgres inventory DB → BigQuery via Estuary Flow CDC capture + materialization; <1 sec updates across dashboards/apps/campaigns.
- Impact: availability + pricing personalization reduced cart abandonment by 19%.

### B4.3 Case 2 — SaaS: Live Product Usage Metrics
- Problem: dev tool wanted real-time usage stats (API usage, error rates) inside product.
- Solution: Estuary Flow captured app logs from Kafka, SQL derivations transform, serve to ClickHouse for dashboarding.
- Impact: live tracking, faster response, engagement up, support tickets down. [No % in PDF for this case.]

### B4.4 Case 3 — Finance: Fraud Detection on the Fly (87%)
- Problem: suspicious behavior detected hours late.
- Solution: Flow Postgres captures streamed transactions real-time; derivation with geo/IP/amount logic; webhook to incident platform.
- Impact: blocking 87% fraudulent transactions before completion.

### B4.5 Case 4 — Logistics: Dynamic Route Optimization (14%)
- Problem: couldn't react to delays/traffic.
- Solution: IoT + driver app events via Estuary to Snowflake materialized collection for visualization + ETA recalc.
- Impact: on-time deliveries +14%, cut idle fuel.

### B4.6 Case 5 — ML/AI: Real-Time Feature Stores (6%)
- Problem: stale features → degrading accuracy by training time.
- Solution: Flow derivations compute features real-time, update store <1 sec with latest behavioral data.
- Impact: CTR prediction +6% accuracy, fewer retraining cycles.

### B4.7 Industry taxonomy — 6 industries (bullets for 15-mark expansion)
1. Retail & E-commerce: inventory visibility, live browsing/cart offers, dynamic pricing/flash sales, fraud/checkout monitoring.
2. Healthcare & Life Sciences: IoT patient monitoring, vital anomaly alerts, lab/medication tracking, disease/public-health monitoring.
3. Logistics & Transportation: fleet/ETA, traffic/weather routing, shipment/carrier status, warehouse load balancing.
4. Financial Services: fraud patterns, portfolio/risk live, compliance monitoring, large/irregular trade alerts.
5. SaaS & Software: live engagement dashboards, telemetry for DevOps/SRE, feature usage, in-app personalization/usage pricing.
6. Media & Streaming: viewer analytics/recommendations, ad personalization by session, trend/viral analysis, bandwidth/QoS.

### B4.8 Function taxonomy — 6 functions
1. Personalization: in-session ("People also viewed"), browsing-based recs, real-time feeds.
2. Operational Monitoring: revenue/traffic/system dashboards, KPI alerts (latency/errors/usage), delivery/CI-CD monitoring.
3. Anomaly Detection & Alerting: IoT/log outliers, pre-degradation/fraud alerts, threshold+correlation to cut fatigue.
4. User-Facing Analytics: embedded dashboards, usage metering (API/billing units), transparency (carbon/cost).
5. ML/AI: real-time feature updates, online learning, low-latency serving.
6. Real-Time Feedback Loops: A/B with instant insights, session replay/heatmaps, engagement logic (smart notifications).

### B4.9 Benefits — 6 (Estuary framing, must-write)
1. Faster Smarter Decisions: detect/fix before customers notice; prioritize by current behavior; track KPIs + intervene. Flow: ingest/transform in seconds, fresh dashboards/alerts/models.
2. Automated Intelligence: act autonomously — block fraud in-flight, pause failing ads, reorder low-stock. Flow materializes to APIs/warehouses/messaging, no brittle ETL/polling.
3. Improved UX: dynamic/responsive — adaptive content, live dashboards, mid-session feedback. Flow syncs to ClickHouse/Rockset/flags/engines.
4. Process & Cost Optimization: catch early — line fault before downtime, reroute to save fuel, live cloud usage to stop runaway costs. Flow derivations flag anomalies/rolling aggregates continuously.
5. Competitive Differentiation: better UX→retention; faster iteration→time-to-market; proactive→smarter products. Flow unifies ingest/process/store/deliver.
6. Better ML/AI: stale features hurt; Flow feeds clean/enriched/fresh data to DBs/APIs/feature stores; powers online stores, stream-to-inference, drift monitoring.

### B4.10 Challenges note (verbatim sense)
- "Not plug-and-play. Requires new thinking/patterns, balance speed/accuracy/cost. Many teams start enthusiastic, hit complexity/performance/maintenance bottlenecks."

### B4.11 ASCII case-summary table (exam-reproducible)
```
Case      | Source --> Estuary --> Serve        | Impact
E-comm    | Postgres --CDC--> BigQuery          | -19% abandonment
SaaS      | Kafka logs --SQL--> ClickHouse      | live UX, fewer tickets
Finance   | Postgres stream --fraud--> webhook  | 87% blocked pre-complete
Logistics | IoT/driver --> Snowflake           | +14% on-time, less fuel
ML/AI     | behavior --deriv--> feature store  | +6% CTR accuracy
```

### B4.12 Diagram explanation
- Each case = Problem→Flow capture/derive/materialize→Serve/Act→% impact. Memorize source, Flow role, serving end, %.

### B4.13 Overlap warning (exam tactic)
- B4 benefits/challenges overlap B2 but use Estuary wording when Q mentions Estuary/Flow/use-cases.

### B4.14 Must-write exam lines + keywords
- Keywords: `Estuary Flow`, `CDC`, `materialization`, `derivation`, `ClickHouse/Snowflake/BigQuery`, `19%/87%/14%/6%`, `flashy dashboards` line.
- Must-write: 5 cases with Problem/Solution/Impact + industry + function lists.

---

## B5 — STREAMING DATA FRAMEWORKS / ARCHITECTURE COMPONENTS & PATTERNS (Sec 5.5 + 5.9)

### B5.1 Exam positioning
- Sec 5.9 = "Refer 5.5". So this answer serves both.
- Opening line: shift from legacy data centers to decentralized event-driven; platforms = foundation; mastery = agility/insights/trust stream; balance tech vs business value, not complexity.

### B5.2 Six-step workflow (repeat for 5.9 completeness)
- Generation → Ingestion → Processing → Analysis → Storage → Action (see B1.7).

### B5.3 Component 1 — Message Broker / Stream Processor
- Role: central nervous system.
- Collects raw from producers; converts to standardized formats; enables large-stream writes to consumers.
- Popular: Apache Kafka, Amazon Kinesis Data Streams, RabbitMQ.

### B5.4 Component 2 — Batch and Real-Time ETL Tools
- Transform/structure from multiple brokers before analysis.
- Receives queries from scientists; gathers events from queues; generates results via query application; joins/aggregations/transformations to handle flow.

### B5.5 Component 3 — Streaming Data Storage
- Cloud data lakes: long-term cost-effective for massive events; flexible integration; historical + real-time; separate data from storage layer for efficiency.

### B5.6 Component 4 — Analytics / Serverless Query Engine
- Extract value: query engines (structured), text search (unstructured), streaming analytics (Kinesis Data Analytics, Azure Stream Analytics).

### B5.7 ASCII architecture diagram (exam-reproducible)
```
Producers --> [MESSAGE BROKER] --> [ETL batch+real-time] --> [ANALYTICS/QUERY] --> Apps/Actions
(sources)     Kafka/Kinesis/        joins/aggs/                 Kinesis Analytics   automated
              RabbitMQ              transforms                  Azure Stream      response
                    |                       |                         |
                    v                       v                         v
              standardize              scientist queries          search + SQL
              large writes             events from queues
                                                        [DATA LAKE storage]
                                                        long-term + history
```

### B5.8 Diagram explanation
- Broker decouples producers/consumers; ETL shapes; Query extracts; Lake persists; Action consumes. Mention separation of data/storage.

### B5.9 Four advanced patterns (must-write with examples)
1. Idempotent Producer: unique ID + sequence per producer → prevents duplicates without manual fix.
2. Event Splitter: complex → simpler (e.g., e-commerce order → individual elements) for granular analysis.
3. Event Grouper: aggregate similar, count over time → threshold actions on new data.
4. Claim-Check: large objects (video/image) stored externally, only pointer via bus → bus performance.

### B5.10 Seven-row platform comparison (verbatim sense)

| Feature | Kafka | Kinesis Data | Pub/Sub | Event Hubs |
|---|---|---|---|---|
| Scalability | Horizontal scaling | Auto-scaling | Global auto-scaling | Auto-scaling |
| Integration | Broad ecosystem | AWS services | GCP services | Azure services |
| Data Consistency | Configurable | Built-in | Built-in | Built-in |
| Disaster Recovery | Manual configuration | Automatic | Automatic | Automatic |
| Cost Model | Self-managed costs | Pay-as-you-go | Pay-as-you-go | Flexible tiers |
| Data Volume | Petabytes | Terabytes | Petabytes | Terabytes |
| Ease of Implementation | Moderate complexity | Simplified management | Simplified management | Moderate complexity |

### B5.11 Six best practices (must-write numbered)
1. Start with clear business objectives, not tech for its own sake.
2. Begin with specific use case before expanding.
3. Proper monitoring across all apps.
4. Data governance framework for streaming.
5. Plan schema evolution (structures will change).
6. Build with failure in mind (comprehensive error handling).

### B5.12 Tools recap
- Broker: Kafka/Kinesis/RabbitMQ; ETL: joins/aggs; Storage: lake; Query: Kinesis Analytics/Azure Stream.

### B5.13 Exam paragraph (how to close 15-mark)
- Successful = balance capability + business objective → tangible value, not complexity.

### B5.14 Must-write exam lines + keywords
- Keywords: `central nervous system`, `standardized message formats`, `idempotent/event splitter/grouper/claim-check`, `petabytes vs terabytes`, `schema evolution`, `build with failure in mind`.
- Must-write: 4 components + 4 patterns + 7-row table + 6 practices + diagram.

---

## B6 — FLINK / KAFKA STREAMS / SPARK STRUCTURED STREAMING + CHECKPOINTING (Sec 5.6)

### B6.1 Framing line (verbatim sense)
- "Real-time and near real-time engines process each event as it arrives with minimal delay, typically milliseconds to seconds. Example: fraud detection in banking."

### B6.2 Apache Flink (May 2011 — must-write date)
- Initially released May 2011.
- Framework + distributed engine for stateful computations over unbounded + bounded streams.
- Runs in all common cluster environments, in-memory speed at scale.
- High-throughput low-latency engine + event-time processing + state management.
- Streaming-first, later unified batch+stream interface.

### B6.3 Kafka Streams
- Lightweight stream-processing library for apps/microservices where input/output in Kafka clusters.
- Combines simplicity of standard Java/Scala client apps with Kafka server cluster benefits.
- Low barrier: write/run small app on single machine; scale by adding instances for high-volume prod.

### B6.4 Spark Structured Streaming
- Scalable fault-tolerant engine built on Spark SQL.
- Express streaming same as batch on static data; engine runs incrementally/continuously, updates final result as data arrives.
- Dataset/DataFrame API in Scala, Java, Python, R for aggregations, event-time windows, stream-to-batch joins.

### B6.5 Checkpointing definition (verbatim core)
- "While state stores (or backends) manage where/how state is held during processing, checkpointing ensures state + stream progress are not lost on failure."
- "Periodically saving snapshot of app state + position in input sources at a point in time. On crash, restore from last checkpoint, resume without loss/duplication."

### B6.6 Engine implementations (3 bullets, must-write)
- Spark Structured Streaming (Databricks Runtime): async checkpointing to HDFS/cloud blobs (state + metadata).
- Kafka Streams: changelogs of state updates to special Kafka topics = remote write-ahead log to rebuild local RocksDB on new machine.
- Flink: async distributed snapshots of state backends (like RocksDB) to durable storage (HDFS, S3).

### B6.7 Keywords: RocksDB / HDFS / S3 / changelog (exam highlight)
- RocksDB appears for Kafka Streams local stores + Flink backends.
- Durable: HDFS, S3, cloud blobs; Kafka changelog topics.

### B6.8 ASCII restore diagram (exam-reproducible)
```
RUN:  input offset + state (RocksDB/mem) --periodic--> [CHECKPOINT: HDFS/S3/blobs | Kafka changelog topics]
                                                                          |
FAIL ---------------------------------------------------------------------|
                                                                          v
RECOVER: restore last checkpoint --> rebuild RocksDB/state --> resume from saved offset (no loss/dup)
```

### B6.9 Diagram explanation
- Checkpoint = state + offset snapshot; recovery = reload + replay from offset; async/distributed to avoid blocking.

### B6.10 Comparison mini-table (exam-ready)

| Engine | Type | Language/API | State/Recovery highlight |
|---|---|---|---|
| Flink | Distributed engine, streaming-first | Unified batch/stream | RocksDB snapshots → HDFS/S3, event-time |
| Kafka Streams | Lightweight library | Java/Scala client | Changelog topics → rebuild RocksDB |
| Spark Structured | SQL-based engine | Scala/Java/Python/R DataFrame | Async checkpoints → HDFS/blobs |

### B6.11 Use-case line
- Fraud detection banking (ms–sec); single-machine start → multi-machine scale (Kafka Streams); unified batch/stream (Flink/Spark).

### B6.12 Latency/throughput note
- ms–sec; in-memory speed at scale; high-throughput low-latency (Flink).

### B6.13 Common mistake to avoid
- Do not confuse state backend (where held) with checkpoint (saved snapshot + position).

### B6.14 Must-write exam lines + keywords
- Keywords: `May 2011`, `stateful unbounded/bounded`, `lightweight Java/Scala`, `Spark SQL incremental`, `RocksDB`, `HDFS/S3/changelog`, `without loss/duplication`.
- Must-write: 3 engine paras + checkpoint def + 3 implementations + restore diagram.

---

## B7 — MESSAGE QUEUES & EVENT-DRIVEN ARCHITECTURES (Sec 5.7)

### B7.1 Problem framing (verbatim sense)
- Apps complex → need async/scalability/fault tolerance; request-response struggles with high loads/real-time → bottlenecks/delays/failures; MQ + EDA shine.

### B7.2 Message Queue definition
- "Allows decoupled communication between services by sending messages asynchronously."
- EDA extends it, triggering downstream in real time when events occur.

### B7.3 MDA definition (verbatim core)
- Messages sent/received; designed for reliable delivery; primary goal = communication between parts.

### B7.4 EDA definition (verbatim core)
- Centered on events = something important occurred; components react, often real-time, dynamic responses.

### B7.5 Common line
- Both async communication patterns for scalable decoupled systems.

### B7.6 MDA advantages (4)
- Clear communication structure; sync or async; scalable high-volume; simplifies load distribution.

### B7.7 MDA disadvantages (4)
- Tight sender-receiver coupling; broker mgmt needed; can add latency; not always real-time.

### B7.8 EDA advantages (4)
- Loose coupling; easy extend via new handlers; responsiveness; ideal dynamic/evolving.

### B7.9 EDA disadvantages (4)
- Processing complexity; harder delivery guarantee; needs robust sourcing; ordering hard.

### B7.10 Six-row MDA vs EDA table (verbatim sense)

| Feature | MDA | EDA |
|---|---|---|
| Communication Focus | Message delivery between services | Reaction to events/changes |
| Coupling | Tight (sender→receiver) | Loose between components |
| Real-time Capability | Delayed, not always real-time | Real-time reactions |
| Complexity | Easier to track/manage messages | More complex (event sourcing) |
| Scalability | Scalable high message volume | Scalable + flexible dynamic |
| Delivery Guarantee | Strong guarantees | Harder to guarantee |

### B7.11 Six MDA uses (must-write)
1. Async Communication (order/payment without waiting).
2. Decoupled Systems (microservices independent deploy).
3. Load Balancing (distribute to consumers, e-commerce peaks).
4. Retry Mechanisms (transient failures, finance reliability).
5. Legacy Integration (modern↔legacy via queues).
6. Real-time Notifications (chat/collaboration instant delivery).

### B7.12 Six EDA uses (must-write)
1. Reactive Systems (gaming, user/system actions real-time).
2. Scalability (IoT triggers by environment).
3. Complex Event Processing (fraud in finance).
4. Microservices Coordination (event streams distributed react).
5. Data Pipelines (sensor streams → real-time analytics).
6. Workflow Automation (event-triggered approvals in docs).

### B7.13 ASCII diagram (exam-reproducible)
```
MDA: Sender --message--> [BROKER/QUEUE] --message--> Receiver (tight, tracked, retried)
      |_________________delivery guarantee________________|

EDA: Source --event (something happened)--> [EVENT BUS] --+--> Handler A (react)
                                                          +--> Handler B (extend)
                                                          +--> Handler C (dynamic)
      loose, real-time, ordering/sourcing hard
```

### B7.14 Must-write exam lines + keywords
- Keywords: `decoupled/async`, `reliable delivery vs reaction`, `tight vs loose`, `broker mgmt vs event sourcing/ordering`.
- Must-write: both defs + 6-row table + 4+4 adv/disadv + 6+6 uses.

---

## B8 — REAL-TIME DATA OPTIMIZATION / RTO (Sec 5.8)

### B8.1 RTO definition 1 (verbatim)
- "Continuous application of optimization techniques to a running process to dynamically adjust its parameters and improve its performance based on real-time data and process constraints."

### B8.2 RTO definition 2 (verbatim)
- "Form of mathematical optimization for dynamic systems where parameters constantly changing. Aims to find optimal control variables minimizing cost Function while satisfying constraints over time horizon. Operates continuously, recalculating as system evolves."

### B8.3 MPC role (must-write)
- Uses advanced algorithms like Model Predictive Control (MPC) to predict future behavior + anticipate changes.
- Runs periodically or on significant changes; solves with system model + sensor feedback; outputs adjusted controls.

### B8.4 How RTO loop works (steps)
- Sense (real-time data) → Predict (model/MPC) → Optimize (min cost + constraints) → Adjust controls → Repeat continuously.

### B8.5 Five applications (must-write, with PDF detail)
1. Industrial Control: chemical/refineries/power → efficiency, cost, quality.
2. Energy Management: smart grids/buildings/transport → min cost/emissions.
3. Network Optimization: traffic/logistics delivery/cloud scheduling → performance/latency.
4. Healthcare: treatment plans, drug delivery, hospital ops → outcomes/cost.
5. Financial Optimization: portfolios/trading/risk → max returns/min losses.

### B8.6 Fig.1 note (no invention)
- PDF references "Fig.1. The five levels of process control and optimization in manufacturing. Time scales shown for each level" — no figure data given; cite title only, do not invent levels.

### B8.7 Systems benefit line
- Operate at optimal efficiency, adapt to changing conditions in real-time.

### B8.8 Cost Function + constraints vocabulary
- Control variables, cost Function, constraints, time horizon, feedback from sensors.

### B8.9 ASCII loop diagram (exam-reproducible)
```
[SENSORS real-time data] --> [MODEL/MPC predict] --> [OPTIMIZER min cost + constraints]
        ^                                                              |
        |______________________________________________________________|
                         adjusted control variables (periodic/event-driven)
```

### B8.10 Diagram explanation
- Continuous recalculation; periodic or event-triggered; model + feedback prevent drift.

### B8.11 Contrast with batch optimization
- Batch = offline one-shot; RTO = online continuous for dynamic params.

### B8.12 Exam examples to quote
- Chemical plant, refinery, power gen; smart grid; delivery routes; drug delivery; trading.

### B8.13 Challenges implied (source-only, no invention)
- Needs model + sensors + periodic solve; dynamic params.

### B8.14 Must-write exam lines + keywords
- Keywords: `continuous/dynamic`, `control variables`, `cost Function`, `constraints/time horizon`, `MPC`, `sensor feedback`, `periodic/significant changes`.
- Must-write: both defs + MPC + loop + 5 apps.

---

## B9 — DATA MANIPULATION (Sec 5.10)

### B9.1 Definition (verbatim)
- "Process of manipulating (creating, arranging, deleting) data points in a given data to get insights much easier."
- "~90% of data unstructured." Fundamental for analysis/mining/prep for ML, informed decisions.

### B9.2 What it involves (3 bullets)
- Creating a database; SQL for structured; NoSQL like MongoDB for unstructured.

### B9.3 Five steps (must-write ordered)
1. Mine + create DB: API/Web Scraping → structure into DB.
2. Preprocess: fix incorrect/missing/outliers; delete rows or mean-fill (numerical only).
3. Arrange: arrange preprocessed for easier analysis.
4. Transform: change datatypes or transpose/rearrange.
5. Analyze: work/view result; visualizations/output column.

### B9.4 Tools (3 with PDF lines)
- MS Excel: popular, huge variety/freedom.
- Power BI: Microsoft, interactive dashboards, can code.
- Tableau: like Power BI + analysis → stunning visualizations.

### B9.5 CRUD — 4 operations (verbatim sense)
- Create: new datapoint/DB; Read: understand where to manipulate; Update: fix missing/wrong for streamlining; Delete: remove missing/erroneous/misclassified rows.

### B9.6 Five operation-ways (must-write)
- Preprocessing (errors/missing/mislabeled early or harms output); Structuring unstructured into tables; Reduce features (optimum subset; PCA, Discrete Wavelet Transform); Clean (delete outliers/unnecessary); Transforming (transpose/rearrange for insight).

### B9.7 Feature-reduction note
- Analysis compute-intensive → discard extra features; techniques PCA, DWT.

### B9.8 Iris code block (VERBATIM — only code allowed in file)
```python
import pandas as pd
df=pd.read_csv("Iris.csv")
print(df.tail())
```
- PDF context lines: "This reads the Iris Dataset and prints the last 5 values of the Dataset." Output captioned "Output of iris Dataset" (figure only, no invented rows).
- Pre-lines: "First of all, Import the data, load it and display it. The Iris dataset is viewed below: Iris Dataset"

### B9.9 Code explanation (exam-safe, no invention)
- `import pandas as pd` = load library; `pd.read_csv("Iris.csv")` = read into DataFrame `df`; `print(df.tail())` = display last 5 rows. Maps to Read step of CRUD + Import/load/display step.

### B9.10 Four use-reasons (must-write)
- Increased Efficiency; Less Room for Error; Easier to Analyze; Fewer chances for unexpected results.
- Context: competitive + digital transformation → right data paramount → easier/faster results.

### B9.11 ASCII flow diagram (exam-reproducible)
```
Mine (API/scrape) --> Create DB --> Preprocess (fix/missing/mean) --> Arrange --> Transform (types/transpose)
   --> Analyze (visualize/output)  [CRUD throughout: Create/Read/Update/Delete]
   Tools: Excel / Power BI / Tableau
```

### B9.12 Diagram explanation
- Linear with CRUD overlay; preprocessing before structuring/cleaning.

### B9.13 No-code/code note
- Tools have no-code/code functionalities (PDF phrase).

### B9.14 Must-write exam lines + keywords
- Keywords: `90% unstructured`, `mine/preprocess/arrange/transform/analyze`, `CRUD`, `PCA/DWT`, `Excel/PowerBI/Tableau`, `Iris tail()`.
- Must-write: def + 5 steps + CRUD + tools + Iris block.

---

## B10 — QUERY OPTIMIZATION FOR STREAMING WORKLOADS (Sec 5.11)

### B10.1 Definition (verbatim core)
- "Specialized area within stream processing focusing on improving performance/efficiency of continuous queries over real-time streams."
- "Unlike batch, must operate with low latency, high throughput, adapt to changing data."

### B10.2 Query parallelism (verbatim core + taxi example)
- "Divides workload by creating multiple processes (or streaming nodes) and executes in parallel. Greatly reduces execution time, less streaming hours needed."
- Alignment rule: inputs/outputs/steps aligned, same partition keys; partitioning by GROUP BY keys.
- Taxi scenario: ride + fare data same partition ID for given cab → parallelism when correlating; record in partition n of ride matches partition n of fare.

### B10.3 ASCII parallelism diagram (exam-reproducible)
```
Ride stream (key=cabID) --+--> Partition n --\
                           matched by key      +--> Join/Correlate in parallel --> Result
Fare stream (key=cabID) --+--> Partition n --/      (same ID => same partition)
GROUP BY keys determine partitioning; misaligned keys = no parallel benefit
```

### B10.4 Four characteristics (must-write)
- Unbounded data (no fixed end); Low latency (fast results); Stateful ops (joins/windows maintain state); Dynamic rates (vary over time).

### B10.5 Seven techniques i–vii (must-write with PDF detail)
i. Operator Reordering: filters/projections early; WHERE before joins/aggs.
ii. Windowing Optimization: right type (tumbling/sliding); incremental to avoid recompute.
iii. State Management: compact structures; TTL to clean old state/save memory.
iv. Join Optimization: time-bounded + watermarked to limit buffering; pre-filter before join.
v. Parallelism & Load Balancing: key partitioning; dynamic operator scaling.
vi. Load Shedding: discard low-priority/late data on overload.
vii. Adaptive Query Execution: modify plans at runtime by skew/latency metrics.

### B10.6 Tools (3 with PDF capabilities)
- Flink: watermarks, incremental windows, adaptive parallelism.
- Spark Structured Streaming: Catalyst optimizer, dynamic scaling.
- Kafka Streams: in-memory state optimize, DSL tuning.

### B10.7 Five metrics (must-write)
- Latency (time to results); Throughput (records/sec); State Size (memory); Backpressure (lag from overload); Skew (imbalance).

### B10.8 DSMS 7 layers (must-write ordered)
- Data Source: sensors/social/finance continuous ingest.
- Ingestion: buffers/routes into pipeline.
- Processing: filtering/aggregating/windowing/joins real-time.
- Storage: persists intermediate/final for durability/analysis.
- Query: SQL-like/API real-time querying/analytics.
- Visualization & Reporting: dashboards/reports.
- Integration: connects downstream BI/ML/warehouses.

### B10.9 ASCII DSMS diagram (exam-reproducible)
```
[DATA SOURCE] --> [INGESTION buffer/route] --> [PROCESSING filter/agg/window/join]
      sensors/social/market                          stateful, parallel
                              --> [STORAGE persist] --> [QUERY SQL/API] --> [VISUALIZE dashboards]
                              --> [INTEGRATION BI/ML/warehouse]
```

### B10.10 Diagram explanation
- Source→Ingest→Process core; Storage for durability; Query for access; Visualize for humans; Integration for downstream.

### B10.11 Exam link to B5/B6
- Parallelism/tools overlap Flink/Spark/Kafka Streams; DSMS = foundational design for continuous queries.

### B10.12 Common phrasing to memorize
- "Unbounded", "watermarked joins", "TTL", "load shedding", "adaptive", "backpressure/skew".

### B10.13 Mini-table: technique → saves what

| Technique | Saves / Fixes |
|---|---|
| Reorder/filter early | Volume |
| Windowing incremental | Recompute |
| TTL/compact | Memory |
| Bounded joins | Buffering |
| Partition/scale | Throughput |
| Shed late/low-priority | Overload lag |
| Adaptive plans | Skew/latency |

### B10.14 Must-write exam lines + keywords
- Keywords: `continuous queries`, `partition keys/GROUP BY`, `taxi partition n`, `tumbling/sliding`, `TTL/watermark`, `Catalyst`, `latency/throughput/state/backpressure/skew`, `DSMS 7 layers`.
- Must-write: def + taxi + 4 chars + 7 techniques + tools + 5 metrics + DSMS + diagram.

---

# PART C — APPENDIX (exam tactics, source-only)

## C1 — Probable 15-mark questions (10, all answerable from PDF)

| # | Question stem | Answer with |
|---|---|---|
| 1 | Explain streaming data architecture with sources, purposes, workflow + diagram. | B1 (44/463 ZB, 4 purposes, 8 sources, 6 steps) |
| 2 | Describe real-time analytics working: 5 stages, tools, benefits, challenges, applications. | B2 (Kafka/Flink/Druid/Influx/Tableau; 8+8+11) |
| 3 | Differentiate batch vs stream processing with definitions, table, examples. | B3 (verbatim defs, 5-point + 12-row, MapReduce vs S4) |
| 4 | Explain real-time analytics applications with Estuary cases + industry/function taxonomy. | B4 (19%/87%/14%/6% + 6+6 taxonomy) |
| 5 | Explain streaming frameworks: components, patterns, platform comparison, best practices. | B5 (broker/ETL/lake/query; 4 patterns; 7-row; 6 practices) |
| 6 | Write notes on Flink, Kafka Streams, Spark Structured Streaming + checkpointing/recovery. | B6 (May 2011, RocksDB, HDFS/S3/changelog + restore diagram) |
| 7 | Compare message-driven vs event-driven architecture with uses. | B7 (6-row + 4+4 adv/disadv + 6+6 uses) |
| 8 | Explain Real-Time Optimization (RTO) with MPC loop + applications. | B8 (2 defs + MPC + 5 apps + loop diagram) |
| 9 | Explain data manipulation steps, CRUD, tools, with Iris example. | B9 (5 steps + CRUD + Excel/BI/Tableau + verbatim code) |
| 10 | Explain query optimization for streaming: parallelism, techniques, metrics, DSMS. | B10 (taxi, 7 techniques, 5 metrics, 7 layers + diagrams) |

## C2 — Priority chains

- High-frequency chains: B3 ↔ B1 ↔ B5 (batch/stream → architecture → frameworks); B2 ↔ B4 (pipeline → Estuary/industry); B6 ↔ B10 (engines/checkpoint ↔ optimization/DSMS); B7 standalone but linkable to brokers (B5); B8 RTO standalone; B9 manipulation + Iris code standalone.
- Very High (if paper stresses real-time): B2 five stages + B4 Estuary %s + B5 components/patterns + B10 DSMS/techniques.
- Must-Draw (practice ASCII until automatic): streaming 6-step; real-time 5-stage; batch-vs-stream; Estuary case table; broker/ETL/lake/query; checkpoint restore; MDA vs EDA; RTO loop; manipulation flow; parallelism taxi; DSMS 7-layer.
- Keywords (underline in answer): data-in-motion, 44 ZB, 463 ZB, on-demand/continuous, in-memory/parallel, snapshot/continuous, static/dynamic graph, CDC/materialization/derivation, central nervous system, idempotent/claim-check, May 2011/RocksDB/HDFS/S3/changelog, tight/loose coupling, MPC/cost Function/constraints, CRUD/PCA/DWT, tumbling/sliding/TTL/watermark/backpressure/skew.
- Must-Write (numbers/%/dates): 1.7 MB/s/person, 44 ZB (2020), 463 ZB (2025 est.), 19% abandonment, 87% fraud blocked, 14% on-time, 6% CTR, May 2011 Flink, ms–sec latency, <1 sec (inventory + feature store), S4 full form.

## C3 — Probable 2-mark questions (~32, one-line answers in PDF)

| # | Q | A (short) |
|---|---|---|
| 1 | 2020 data volume? | 44 ZB; 1.7 MB/s/person |
| 2 | 2025 estimate? | 463 ZB |
| 3 | Streaming data def? | Data in motion, continuous real-time flow |
| 4 | Streaming vs batch arrival? | Sequential continuous vs bulk batches |
| 5 | Two stream examples? | Temp sensor; web click |
| 6 | Name 4 stream sources? | Any 4 of 8 (logs/mobile/IoT/ads/social/market/finance/monitoring) |
| 7 | 4 architecture purposes? | Ingest/process/store-analyze-transform/aggregate-enrich |
| 8 | On-demand vs continuous? | On request vs as events happen/auto |
| 9 | Ingestion tools? | Kafka, RabbitMQ, Kinesis |
| 10 | Processing engines? | Flink, Storm, Spark Streaming |
| 11 | Query engines? | Druid, ClickHouse, Redshift Spectrum |
| 12 | Time-series DBs? | InfluxDB, TimescaleDB, OpenTSDB |
| 13 | NoSQL for streaming? | MongoDB, Cassandra, HBase (name only) |
| 14 | Visualization tools? | Tableau, Power BI, Grafana, Kibana |
| 15 | Batch def key? | High volume in batch, known finite, multi-pass, longer |
| 16 | Stream def key? | Continuous immediate, unknown infinite, few passes, ms/sec |
| 17 | Batch examples? | MapReduce, Spark, GraphX |
| 18 | Stream examples? | Spark streaming, S4 |
| 19 | Batch domains? | Payroll/billing, food processing |
| 20 | Stream domains? | Stock, e-commerce, social |
| 21 | Estuary e-comm %? | 19% less abandonment (Postgres→BigQuery CDC) |
| 22 | Estuary fraud %? | 87% blocked (geo/IP/amount + webhook) |
| 23 | Estuary logistics %? | 14% on-time (IoT→Snowflake) |
| 24 | Estuary ML %? | 6% CTR (Flow derivations <1 sec) |
| 25 | Broker options? | Kafka, Kinesis, RabbitMQ |
| 26 | 4 patterns? | Idempotent, Splitter, Grouper, Claim-Check |
| 27 | Flink release? | May 2011 |
| 28 | Kafka Streams langs? | Java, Scala; input/output in Kafka |
| 29 | Spark Streaming built on? | Spark SQL; Scala/Java/Python/R |
| 30 | Checkpoint def? | Periodic snapshot state+position; resume w/o loss/dup |
| 31 | Recovery stores? | HDFS/S3/blobs; Kafka changelog → RocksDB |
| 32 | MDA vs EDA coupling? | Tight vs loose; delivery vs reaction |
| 33 | RTO full form/tools? | Real-Time Optimization; MPC; min cost + constraints |
| 34 | Manipulation %/ops? | 90% unstructured; CRUD |
| 35 | Iris code output? | Last 5 rows via `tail()` |
| 36 | Windowing types? | Tumbling, sliding; incremental |
| 37 | DSMS layers count? | 7 (source/ingest/process/store/query/visualize/integrate) |

## C4 — Viva / rapid-fire (one-liners)
- Data in motion = ? Continuous real-time sequential flow.
- 44 ZB / 463 ZB = ? 2020 total / 2025 estimate.
- Batch input graph? Static; stream? Dynamic.
- Batch response? After job; stream? Immediate.
- S4 = ? Simple Scalable Streaming System.
- Claim-Check = ? External store + pointer via bus.
- Idempotent = ? ID + sequence prevents duplicates.
- Flink = ? May 2011, stateful unbounded/bounded, event-time.
- RocksDB used by? Kafka Streams local + Flink backend.
- RTO optimizes? Control vars to min cost under constraints via MPC + sensors.
- CRUD = ? Create/Read/Update/Delete.
- PCA/DWT for? Feature reduction.
- Taxi partitions? Same cab → same partition n → parallel join.
- TTL? Expire old state; watermark? Bound joins; shedding? Drop late/low-priority on overload.

## C5 — Diagrams & commands list (exam-reproducible, source-only)
- Diagrams to practice (all ASCII in Part B): B1 6-step; B2 5-stage; B3 batch-vs-stream; B4 case table; B5 broker/ETL/lake/query; B6 checkpoint restore; B7 MDA vs EDA; B8 RTO loop; B9 manipulation flow; B10 taxi parallelism; B10 DSMS 7-layer.
- Commands/code allowed: ONLY Iris block verbatim (B9.8). No HBase/Pig/Hive/HiveQL commands exist in this PDF — do not invent.
- Tables to memorize: B3 12-row; B5 7-row platforms; B6 engine mini-table; B7 6-row MDA/EDA; B10 technique→saves.

## C6 — Phrasing quirks (flagged, NOT corrected — write exam-safe paraphrase alongside)
- Sec 5.2: "to identify fashion." — flagged; likely means "trends/patterns"; keep PDF word only if quoting, otherwise write "trends".
- Sec 5.2: "understand user etiquette." — flagged; likely "behavior/etiquette of use"; exam-safe: "user behavior".
- Sec 5.2: "Choose customers with advancement as they shop" — flagged; opaque; quote only if asked, otherwise describe as "engage/target customers in-store in real time" with flag.
- Sec 5.2: "Continuous renovation users" / "refurbish an administrator" / "present boundary" — flagged; read as "continuously update users" / "notify administrator" / "preset threshold".
- Rule: in exam, prefer standard terms (behavior, trends, notify, threshold) but if quoting PDF, reproduce exactly and add "(sic)" mentally; do not lose marks over quirks.

---
*End — source-only; HBase/Pig/Hive/HiveQL marked Not sufficiently covered per `unit_5 notes.pdf`.*

---

# MASTER COMPARISON TABLES (source-supported only)

| Feature | SQL / Relational | NoSQL (source) |
|---|---|---|
| Structure | Tables, fixed schema, joins on IDs | JSON docs / KV / wide-column / graph, flexible, no joins |
| Scaling | Vertical, hardware-limited | Horizontal nodes share load, sharding + HA |
| Best for | Structured transactions | Big/cloud/mobile/web, large unstructured, real-time |

| Model | Access | Structure | Best for (source) |
|---|---|---|---|
| Key-Value | Key only | hash + any value | Sessions, cache, profiles, MMOG |
| Document | API by ID/field + index | JSON/BSON/XML embed | E-comm, CMS, blogs |
| Column-Family | RowKey(L1) -> ColumnKey(L2) -> Value+TS | Big-table, keyspace | Counters, analytics, heavy writes |
| Graph | Traverse stored edges | Nodes + first-class edges | Social, fraud, networks |

| Map (source) | Reduce (source) |
|---|---|
| Per-record, parallel, filter + transform, emits intermediate KV | Per-key + all values, parallel, aggregates, writes part-files |

| ORDER BY | SORT BY | DISTRIBUTE BY + SORT BY | CLUSTER BY |
|---|---|---|---|
| Total order, single reducer, slow | Local per-reducer order | Control reducer division + sort | Same-cols shorthand, asc only |

| Batch (source) | Stream (source) |
|---|---|
| Known finite, multi-pass, static graph, snapshot, after-completion, MapReduce/Spark/GraphX, payroll/billing | Unknown infinite, few passes, dynamic graph, continuous, immediate, spark streaming/S4, stock/e-comm/social |

| Message-Driven | Event-Driven |
|---|---|
| Reliable delivery, tight coupling, delayed | Reaction to events, loose coupling, real-time |

# MASTER DIAGRAM LIST (practice hand-draw)

1. Big data collect-store-analyze-insight-decide; 2. 3 V pillars + gap; 3. Hadoop layered + ecosystem;
4. Web analytics 4-stage; 5. Crowdsourcing 8-stage; 6. Firewall aggregate->SIEM; 7. Talend unified;
8. NoSQL distributed; 9. SQL JOIN vs NoSQL shard; 10. Aggregate single vs separate;
11. KV hash; 12. Doc embed vs FK; 13. Row vs column + key chain; 14. Graph vs JOIN + RDF triple;
15. MapReduce 4-stage + anatomy 10-phase + Classic JT/TT + YARN RM/NM/AM/Container + shuffle/sort + I/O formats;
16. HBase cluster + table/regions; 17. Pig DAG + compilation; 18. Hive flow + partitions;
19. Streaming 6-step + 5-stage + DSMS 7-layer + checkpoint restore + batch vs stream flows.

# MASTER LAST-MINUTE REVISION

## 1. Important Definitions (quote exact phrases)
- Big data: exceeds traditional DB tools; TB-PB+; sensors/social/clickstream/finance.
- NoSQL: non-relational, no schema, no joins, simple to scale; NoREL; Strozz 1998.
- Aggregate: collection as unit; ACID boundary; sacrifice one.
- Keyspace: entire store, like schema but schemaless. Cell: rowkey+family+qualifier+timestamp+value.
- Streaming: data in motion, continuous sequential. RTO: continuous optimisation via MPC. Checkpoint: snapshot state+position.

## 2. Important 5-Mark Concepts
- 3 V's with examples; 4 NoSQL features; sharding (divide 2+) vs replication (copy);
- Hash partitioner hash mod R; 3 reducer guarantees; part-files; MRUnit drivers;
- LocalJobRunner; Container = CPU/memory slice; FCFS/Fair/Capacity; locality;
- Pig DAG + TOKENIZE/flatten; Grunt fs/kill/exec/run; Hive managed vs external; ORC/Parquet;
- Batch vs stream table; 4 streaming patterns; MDA vs EDA; DSMS 7 layers.

## 3. Important 15-Mark Topics
Very High: Big Data technologies; Hadoop ecosystem; V's; NoSQL intro; SQL vs NoSQL; Aggregates;
KV; Document; Column; Graph; Distribution; Consistency/CAP; Cassandra arch + modeling;
MapReduce workflows + anatomy + classic/YARN + shuffle/sort; Input/Output formats;
HBase model + implementation; Pig + word-count; Pig Latin ops; Hive DDL; Streaming arch + real-time working + batch vs stream.

## 4. Important Architectures
Hadoop layered; YARN; HBase cluster; Hive flow; streaming 5-stage; DSMS 7-layer; Cassandra ring + hierarchy.

## 5. Important Workflows
Crowdsourcing 8-step; firewall 8-function; MapReduce 4-stage / 10-phase; Pig LOAD->STORE;
Hive create->load->query; streaming 6-step Generation->Ingestion->Processing->Analysis->Storage->Action.

## 6. Important Algorithms / Procedures
Map (filter severity,1) -> shuffle group INFO[1,1,1] -> reduce sum INFO,3;
Cassandra read Direct/Digest(TWO)/Repair + write Commit->MemTable->SSTable;
Nv=Nr(Nc-Npk-Ns)+Ns; Pig logical->physical->MR.

## 7. Important Commands / Queries
- Grunt: `pig -x local`, `fs -ls`, `kill/exec/run`, `quit`/Ctrl-D.
- Pig: `load/foreach/filter/group/order/distinct/join/limit/sample/store/dump`, `TOKENIZE`, `COUNT/SUM/AVG`, `parallel 10`, `describe/explain/illustrate`, `register/define`.
- Hive: `CREATE/DESCRIBE/USE/DROP/ALTER DATABASE`, `CREATE (EXTERNAL/PARTITIONED) TABLE`, `SHOW TABLES/PARTITIONS`, `LOAD DATA [LOCAL]`, `INSERT OVERWRITE/INTO`, `CTAS`, `SELECT/explode/parse_url_tuple/CASE/ORDER/SORT/DISTRIBUTE/CLUSTER/TABLESAMPLE/UNION ALL`, `MAPJOIN` hint.
- Python: `pd.read_csv("Iris.csv")`, `df.tail()` = last 5 rows.
- HBase Java: `HBaseConfiguration.create()`, `Put/Get/Scan`, `cf1:col1`, `withStartRow/withStopRow`.

## 8. Frequently Confused Concepts
- Map vs Reduce: per-record transform vs per-key aggregate.
- SQL vs NoSQL: vertical joins vs horizontal shardless; complements, not replaces.
- Row vs Column store: OLTP whole-row vs OLAP needed-columns; missing != NULL.
- Managed vs External Hive: drop deletes data vs keeps data.
- ORDER vs SORT vs DISTRIBUTE vs CLUSTER: total vs local vs division+sort vs shorthand.
- Batch vs Streaming: snapshot after completion vs continuous immediate.
- View vs Materialized view: virtual recompute vs stored snapshot + Immediate/On-access/Periodic.
- Strong vs Eventual: all-sync slow vs subset fast stale; Strict vs Sloppy writes.
- Single vs Shard vs Master-Slave vs P2P: simplicity vs write-scale vs read-scale vs full resilience (RF=3 combined).

---

# OVERALL 15-MARK PRIORITY (academic ranking, not prediction)

| Rank | Unit(file) | Topic | Priority |
|---:|---|---|---|
| 1 | III-file | MapReduce workflows + log example | Very High |
| 2 | IV-file | HBase data model + regions | Very High |
| 3 | IV-file | Pig on Hadoop + Mary word-count | Very High |
| 4 | II | Aggregates + E-commerce JSON | Very High |
| 5 | II | Cassandra architecture + R/W paths | Very High |
| 6 | II | Document model + Tom vs relational | Very High |
| 7 | III-file | Anatomy 10-phase + Classic vs YARN | Very High |
| 8 | III-file | Shuffle and Sort + objectives | Very High |
| 9 | IV-file | Hive DDL (managed/external/partitioned) | Very High |
| 10 | V-file | Streaming architecture + 6-step | Very High |
| 11 | V-file | Real-time 5 stages + benefits/challenges | Very High |
| 12 | V-file | Batch vs Streaming table | Very High |
| 13 | I | Big Data technologies (10) | Very High |
| 14 | I | Hadoop ecosystem | Very High |
| 15 | II | SQL vs NoSQL + distribution + CAP | Very High |
| 16 | IV-file | HiveQL DML + queries + joins | High |
| 17 | I | V's (3 defined + gap note) | High |
| 18 | I | Crowdsourcing / Firewall / Web analytics | High |
| 19 | III-file | Input/Output formats (8+8) | High |
| 20 | V-file | Platforms + Flink/checkpoint + MDA/EDA + DSMS | High |

---

# QUALITY CONTROL (verified before delivery)

[x] All five files covered; syllabus gaps explicitly flagged, not invented.
[x] Definitions / architectures / workings / diagrams / examples / advantages / limitations / applications / comparisons per topic where source supports.
[x] Commands/queries preserved verbatim in fenced blocks (Pig, HiveQL, HBase Java, Iris Python, Grunt).
[x] 15-mark + 2-mark + viva + revision + memory map + priority included per unit and mastered above.
[x] No unsupported info presented as source content; mismatches audited at top.
