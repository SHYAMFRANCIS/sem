# BUSINESS ANALYTICS — MASTER WORKFLOW & DIAGRAM SHEET

> Source policy: strictly from `UNIT I–V NOTES.pdf` in `D:\sem` + chat context. No internet, textbooks, or general knowledge. Every workflow is source-supported; gaps marked `> Source Limitation:`. Filename note: `UNIT III  NOTES .pdf` has a double space — copy verbatim.

Related: [[Unit I]] [[Unit II]] [[Unit III]] [[Unit IV]] [[Unit V]]

## Table of Contents

- [UNIT I — INTRODUCTION TO BUSINESS ANALYTICS](#unit-i--introduction-to-business-analytics)
- [UNIT II — BUSINESS INTELLIGENCE](#unit-ii--business-intelligence)
- [UNIT III — BUSINESS FORECASTING](#unit-iii--business-forecasting)
- [UNIT IV — HR AND SUPPLY CHAIN ANALYTICS](#unit-iv--hr-and-supply-chain-analytics)
- [UNIT V — MARKETING AND SALES ANALYTICS](#unit-v--marketing-and-sales-analytics)
- [MASTER WORKFLOW INDEX](#master-workflow-index)
- [TOP DIAGRAMS TO MEMORIZE](#top-diagrams-to-memorize)
- [15-MARK QUESTIONS → DIAGRAM MAPPING](#15-mark-questions--diagram-mapping)
- [EXAM DRAWING GUIDE](#exam-drawing-guide)
- [DIAGRAM MEMORIZATION CHAINS](#diagram-memorization-chains)
- [30-MINUTE DIAGRAM REVISION](#30-minute-diagram-revision)

---

# UNIT I — INTRODUCTION TO BUSINESS ANALYTICS

## W01. Data-Driven Decision Making (6 steps)

**Unit:** Unit I | **Type:** Process | **Source basis:** UNIT I §1 Analytics — "typical data-driven decision making process" list.

## Workflow

```text
┌──────────────────────┐
│ Identify problem /   │
│ opportunity          │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Identify data        │
│ sources (primary +   │
│ secondary)           │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Pre-process (missing │
│ + incorrect data)    │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Split train /        │
│ validation           │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Build models, pick   │
│ best on validation   │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Implement solution / │
│ decision / product   │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[Identify problem/opportunity] --> B[Identify data sources]
  B --> C[Pre-process data]
  C --> D[Split train/validation]
  D --> E[Build models, pick best]
  E --> F[Implement solution]
```

Steps
1. Identify problem/opportunity — value-creation starting point.
2. Identify sources — primary (own) + secondary (external).
3. Pre-process — fix missing/incorrect data.
4. Split train/validation — validation selects the model.
5. Build + select — best validation performance wins.
6. Implement — solution, decision, or product.

Exam Drawing Version
```
Problem → Sources → Clean → Split → Model → Implement
```

What to Remember
- Validation (not training) picks the model.
- Primary vs secondary sources is an exam favorite.

15-Mark Relevance
- Open any lifecycle answer with W01, then expand into W02.

---

## W02. Business Analytics Lifecycle (6 steps, MOST IMPORTANT)

**Unit:** Unit I | **Type:** Lifecycle | **Source basis:** UNIT I §2 + §2.1 Six Steps in the Business Analytics Lifecycle.

## Workflow

```text
┌──────────────────────┐
│ 1 Identify problem   │
│ (outcome, goals,     │
│ data available?)     │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 2 Explore data       │
│ (gather, cleanse,    │
│ outliers, plots)     │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 3 Analyse (hypothesis│
│ correlation, target  │
│ variable)            │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 4 Predict + optimise │
│ (trees/nets, many    │
│ models, what-if)     │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 5 Decide + evaluate  │
│ (plan, wait, measure)│
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 6 Optimise + update  │
│ (register outcomes,  │
│ improve DB, ROI)     │
└──────────┬───────────┘
           ↓
     (↺ back to 1)
```

```mermaid
flowchart TD
  A[1 Identify problem] --> B[2 Explore data]
  B --> C[3 Analyse]
  C --> D[4 Predict + optimise]
  D --> E[5 Decide + evaluate]
  E --> F[6 Optimise + update]
  F --> A
```

Steps
1. Identify — crisis/need/optimization; expected outcome, sub-goals; what data exists/is it enough?
2. Explore — gather + cleanse; missing data, outliers, new combo variables; time-series plots.
3. Analyse — hypothesis testing, correlation around target variable; slice + compare; actionable insights.
4. Predict + optimise — neural nets/trees; many models at once, most accurate wins; what-if.
5. Decide + evaluate — action plan from target-variable insights; implement, wait, measure vs prediction.
6. Optimise + update — post-implementation tuning or register outcomes; ever-improving DB; ROI check; loop.

Exam Drawing Version
```
Problem → Explore → Analyse → Predict → Decide → Optimise ↺
```

What to Remember
- Outlier removal decides model accuracy.
- Many models → one winner on accuracy.
- Step 6 feeds ROI + future DB.

15-Mark Relevance
- Rank 2 backbone answer; draw full loop, label cleaning/modeling/ROI, add W01 + W03 + W06 as support.

---

## W03. Data Preparation (4 steps, iterative)

**Unit:** Unit I | **Type:** Process/Pipeline | **Source basis:** UNIT I §5–5.2 Acquire → Explore → Cleanse → Transform (explicitly non-linear, revisitable).

## Workflow

```text
┌──────────────────────┐
│ Acquire (SQL, Oracle │
│ SPSS, AWS, Snowflake │
│ Salesforce, Marketo) │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Explore (range/mean/ │
│ SD, profiling,       │
│ anomalies)           │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Cleanse (errors,     │
│ duplicates, outliers │
│ missing, masking)    │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Transform (pivot,    │
│ date formats,        │
│ aggregation)         │
└──────────────────────┘
  (↺ revisit earlier steps)
```

```mermaid
flowchart TD
  A[Acquire] --> B[Explore]
  B --> C[Cleanse]
  C --> D[Transform]
  D -.revisit.-> A
```

Steps
1. Acquire — determine need, gather, consistent access (modern: direct SQL/Oracle/SPSS/AWS/Snowflake/Salesforce/Marketo taps).
2. Explore — quality, distribution, relationships; segment if huge; disqualify hopeless datasets early.
3. Cleanse — entry errors, duplicates/outliers, missing data, mask sensitive (names/addresses).
4. Transform — pivot orientation, date formats, aggregate sales/performance.

Exam Drawing Version
```
Acquire → Explore → Cleanse → Transform (↺ revisit)
```

What to Remember
- Strategy pillars: accessibility (single truth), transparency (auditable), repeatability.
- Poor prep amplifies downstream — validity principle.

15-Mark Relevance
- Rank 13: pair with 7 collection methods; draw 4 boxes + revisit arrow.

---

## W04. Hypothesis Testing (7 steps + sodium working, MOST IMPORTANT)

**Unit:** Unit I | **Type:** Algorithm | **Source basis:** UNIT I §6.4.1 seven steps + food-lab sodium example (μ=250, x̄=274, s=21, n=7, t=3.024 vs 2.447).

## Workflow

```text
┌──────────────────────┐
│ 1 Specify H0 + H1    │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 2 Choose alpha       │
│ (usually 0.05)       │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 3 Choose test        │
│ (t-test)             │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 4 Decision rule      │
│ (reject if t > crit) │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 5 Calculate t from   │
│ sample (= 3.024)     │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 6 Decide (3.024 >    │
│ 2.447 → reject H0)   │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 7 Interpret in       │
│ original context     │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[1 H0 + H1] --> B[2 alpha 0.05]
  B --> C[3 t-test]
  C --> D[4 rule: reject if t gt crit]
  D --> E[5 t = 3.024]
  E --> F[6 reject H0]
  F --> G[7 interpret: significant bias]
```

Steps
1. H0: x̄=250 vs H1: x̄≠250 (two-tailed bias either way).
2. α=0.05 (0.1/0.01 only with justification).
3. Student's t-test, df=n−1=6.
4. Reject H0 if t > 2.447 (`T.INV.2T(0.05,6)`).
5. `t = |x̄−μ|√n/s` = 3.024.
6. 3.024 > 2.447 → reject H0.
7. Mean differs significantly; check outliers/replicates/procedure, repeat to confirm.

Exam Drawing Version
```
H0/H1 → α → t-test → rule → t=3.024 → reject → interpret
```

What to Remember
- `t = |xbar−mu|√n/s`; `W` formula is elsewhere — don't mix.
- Type I = fail a passer; Type II = pass a failer (teacher example).

15-Mark Relevance
- Rank 18: reproduce all 7 steps + numbers + Type I/II + H0/H1 types.

---

## W05. BI Data-Processing Pipeline (visualization staging)

**Unit:** Unit I | **Type:** Pipeline | **Source basis:** UNIT I §1.1 Data visualization staging (GA/ERP/CRM/SCM → API → staging → warehouse).

## Workflow

```text
┌──────────────────────┐
│ Define sources/types │
│ + transforms         │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Source (GA/ERP/CRM/  │
│ SCM)                 │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Stage via API: clean │
│ map standardize      │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Warehouse/DB (rewrite│
│ for tools) → visuals │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[Define sources + transforms] --> B[Source: GA/ERP/CRM/SCM]
  B --> C[Stage: clean/map/standardize]
  C --> D[Warehouse/DB → visuals]
```

Steps
1. Define sources, types, transforms, DB qualities.
2. Source from GA/ERP/CRM/SCM.
3. API to staging; clean/map/standardize to unified format.
4. Load to warehouse/DB; rewrite base language so tools can read.

Exam Drawing Version
```
Sources → Staging (clean/map) → Warehouse → Visuals
```

What to Remember
- Staging = clean + map + standardize.

15-Mark Relevance
- Support diagram for lifecycle + collection/prep answers.

---

## W06. Model Validation (4 elements) + Hold-out vs k-fold

**Unit:** Unit I | **Type:** Process | **Source basis:** UNIT I §8–8.2 four elements + hold-out (3 splits) vs k-fold (k rotations); Excel province validation example.

## Workflow

```text
┌──────────────────────┐
│ Conceptual design    │
│ (coverage, logic)    │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ System validation    │
│ (integration,        │
│ controls)            │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Data validation      │
│ (source accuracy)    │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Process validation   │
│ (governance, output) │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Evaluate: hold-out   │
│ (large) vs k-fold    │
│ (small, k=n = LOO)   │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[Conceptual design] --> B[System validation]
  B --> C[Data validation]
  C --> D[Process validation]
  D --> E{Hold-out or k-fold?}
  E -->|large data| F[Train/Validation/Test split]
  E -->|small data| G[k rotations, leave-one-out if k=n]
```

Steps
1. Conceptual — documented coverage, independent logic challenge.
2. System — integration into business setting, gap controls.
3. Data — source accuracy; bad sources impair risk response.
4. Process — governance/policies sustain output accuracy.
5. Evaluate — hold-out: train (build) / validation (tune+select) / test (unseen future); k-fold: k equal subsets, rotate test set. Excel example: dropdown provinces → warning on NY-vs-NS → audit if ignored.

Exam Drawing Version
```
Concept → System → Data → Process → Hold-out/k-fold
```

What to Remember
- Train fit >> test fit = overfitting; never evaluate on training data.
- Independent validators required.

15-Mark Relevance
- Validation logic sub-question; pair with W02 step 4–5.

---

## W07. Data Interpretation (5 steps) + quant/qual toolkit

**Unit:** Unit I | **Type:** Process | **Source basis:** UNIT I §9 assemble → inputs → sort/filter → conclude → recommend; §9.1 qual sources/methods + quant measures/techniques.

## Workflow

```text
┌──────────────────────┐
│ Assemble (drop       │
│ irrelevant)          │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Identify inputs /    │
│ initial research     │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Sort + filter        │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Conclude (qual:      │
│ content/narrative/   │
│ discourse; quant:    │
│ regression/cohort/   │
│ cluster...)          │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Recommend solution   │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[Assemble data] --> B[Identify inputs]
  B --> C[Sort + filter]
  C --> D[Conclude: qual/quant methods]
  D --> E[Recommend]
```

Steps
1. Assemble needed data, neglect irrelevant.
2. Initial research / most important inputs.
3. Sort + filter.
4. Conclude — qual (observations/groups/docs/interviews → content/narrative/discourse) or quant (mean/median/SD; regression/cohort/predictive/prescriptive/conjoint/cluster).
5. Recommend practical solution.

Exam Drawing Version
```
Assemble → Inputs → Sort → Conclude → Recommend
```

What to Remember
- Median = middle sorted; SD = √variance.

15-Mark Relevance
- Short-answer/viva bridge between modeling and deployment.

---

## W08. Deployment + Iteration Loop

**Unit:** Unit I | **Type:** Lifecycle loop | **Source basis:** UNIT I §10 build → test → revise until satisfied (lean/Agile-compatible).

## Workflow

```text
┌──────────────────────┐
│ Build / create       │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Test (expected vs    │
│ real-time output)    │
└──────────┬───────────┘
           ↓
      ┌────┴────┐
      │Satisfied?│
      └──┬───┬──┘
     No ↓   ↓ Yes
┌──────────┐ ┌──────────┐
│Revise /  │ │Deploy +  │
│improve ↺ │ │implement │
└──────────┘ └──────────┘
```

```mermaid
flowchart TD
  A[Build] --> B[Test: expected vs actual]
  B --> C{Satisfied?}
  C -->|No| D[Revise/improve]
  D --> A
  C -->|Yes| E[Deploy + implement]
```

Steps
1. Build/create.
2. Test in real-time scenario; compare expected vs actual.
3. Revise until satisfied (each cycle nearer goal) or deploy.

Exam Drawing Version
```
Build → Test → Revise ↺ → Deploy
```

What to Remember
- Pros: efficiency, parallel work, early feedback; cons: scope creep, vague timelines.

15-Mark Relevance
- Close any lifecycle answer with this loop + ROI line.

---

# UNIT II — BUSINESS INTELLIGENCE

## W09. Data Warehouse Working (sources → warehouse → BI)

**Unit:** Unit II | **Type:** Architecture/Data-flow | **Source basis:** UNIT II §1 How Data warehouse works (many → one → many).

## Workflow

```text
┌──────────────────────┐
│ Sources: transactional│
│ + relational DBs     │
│ (structured/semi/    │
│ unstructured)        │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Process / transform /│
│ ingest → merge into  │
│ one comprehensive DB │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Central warehouse    │
│ (core of BI)         │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ BI tools / SQL /     │
│ spreadsheets         │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[Transactional + relational sources] --> B[Process/transform/ingest]
  B --> C[Central warehouse]
  C --> D[BI + SQL + spreadsheets]
```

Steps
1. Collect from varied transactional + relational sources.
2. Process/transform/ingest; merge into one comprehensive DB.
3. Store centrally (core of BI, built for analysis/reporting).
4. Consume via BI/SQL/spreadsheets.

Exam Drawing Version
```
Sources → Transform/ingest → Warehouse → BI/SQL
```

What to Remember
- Many → One → Many shape.

15-Mark Relevance
- Rank 3 opener; follow with W10 + W11.

---

## W10. Warehouse Component Pipeline (Load → Warehouse → Query)

**Unit:** Unit II | **Type:** Architecture | **Source basis:** UNIT II §1 Components: Load manager (front) → Warehouse manager → Query manager (backend) → end-user tools.

## Workflow

```text
┌──────────────────────┐
│ Load manager (front) │
│ extract + load +     │
│ transform in         │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Warehouse manager    │
│ (consistency, index/ │
│ views, aggregates,   │
│ merge, backup)       │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Query manager        │
│ (route + schedule    │
│ user queries)        │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ End-user tools:      │
│ reports, query, EIS, │
│ OLAP, mining         │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[Load manager: extract+load] --> B[Warehouse manager: consistency/index/aggregate]
  B --> C[Query manager: route + schedule]
  C --> D[Reports/query/EIS/OLAP/mining]
```

Steps
1. Load (front): extraction + load incl. entry transforms.
2. Warehouse: consistency, indexes/views, denormalization + aggregation, merge, archive/backup.
3. Query (backend): direct to right tables, schedule execution.
4. Tools: reporting, query, app-dev, EIS, OLAP/mining.

Exam Drawing Version
```
Load → Warehouse → Query → Tools
```

What to Remember
- Front = Load; backend = Query; longest list = Warehouse manager.

15-Mark Relevance
- Rank 3 detail block after W09.

---

## W11. Data Mart Architectures (3 versions)

**Unit:** Unit II | **Type:** Architecture (3 versions) | **Source basis:** UNIT II Data Mart types. Appears once; versions differ so kept as A/B/C.

Version A — Dependent (top-down, big orgs)
```
External sources →(ETL)→ Warehouse → extract → Dependent Mart
```
Version B — Independent (bottom-up, small/cheap orgs)
```
External sources → direct extract → Mart first → build Warehouse
```
Version C — Hybrid (1Path + 2Path)
```
1Path: Operational/external → directly → Hybrid Mart
2Path: Warehouse → dependent feed → Hybrid Mart
```

```mermaid
flowchart TD
  S[External sources] -->|ETL| W[Warehouse]
  W -->|top-down| D[Dependent Mart]
  S -->|direct| I[Independent Mart]
  I --> W
  S -->|1Path| H[Hybrid Mart]
  W -->|2Path| H
```

Steps
1. Dependent: warehouse first via ETL, then mart.
2. Independent: mart directly from sources, then warehouse.
3. Hybrid: both paths feed one mart.

Exam Drawing Version
```
A: Sources→WH→Mart | B: Sources→Mart→WH | C: 1Path+2Path→Mart
```

What to Remember
- Top-down = big orgs; bottom-up = small/cheap.
- ETL = Extract → Transform → Load (only expansion source supports — don't elaborate).

15-Mark Relevance
- Rank 3: draw one version fully + name other two.

---

## W12. Knowledge Management (7 steps, MOST IMPORTANT)

**Unit:** Unit II | **Type:** Process | **Source basis:** UNIT II §2 KM process (i)–(vii).

## Workflow

```text
┌──────────────────────┐
│ 1 Identify knowledge │
│ needs (strategy)     │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 2 Determine assets   │
│ (competitors, tech,  │
│ products)            │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 3 Generate (acquire +│
│ learning org)        │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 4 Store (repositories│
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 5 Distribute (access)│
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 6 Utilize (embed in  │
│ products/decisions)  │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 7 Feedback + improve │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[1 Needs] --> B[2 Assets]
  B --> C[3 Generate]
  C --> D[4 Store]
  D --> E[5 Distribute]
  E --> F[6 Utilize]
  F --> G[7 Feedback]
```

Steps
1. Needs for strategy design/implementation.
2. Assets: competitors, suppliers, agencies, products/processes, tech.
3. Generate: acquisition + learning-org conditions (tacit → available).
4. Store in online repositories.
5. Distribute for member access.
6. Utilize embedded in products/decisions.
7. Feedback: asset significance + performance impact → betterment.

Exam Drawing Version
```
Needs → Assets → Generate → Store → Distribute → Utilize → Feedback
```

What to Remember
- Explicit (codified) vs tacit (beliefs/experience); top-management + continuous.

15-Mark Relevance
- Rank 17 core; contrast KM ≠ IT outgrowth (Intranets/Lotus/Exchange = infrastructure).

---

## W13. Simon 4 Stages + MIS/DSS/GDSS mapping (MOST IMPORTANT)

**Unit:** Unit II | **Type:** Decision process | **Source basis:** UNIT II §4 Simon (1960) intelligence → design → choice → implementation (explicitly iterative) + systems-for-decision-support mapping.

## Workflow

```text
┌──────────────────────┐
│ Intelligence (MIS    │
│ finds problem)       │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Design (DSS models   │
│ options)             │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Choice (DSS/GDSS     │
│ selects)             │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Implementation (MIS  │
│ monitors) ↺ iterate  │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[Intelligence: MIS finds problem] --> B[Design: DSS models options]
  B --> C[Choice: DSS/GDSS selects]
  C --> D[Implementation: MIS monitors]
  D -.fails e.g. incentive.-> B
```

Steps
1. Intelligence — discover/understand (MIS detail + exceptions).
2. Design — explore solutions (DSS modeling).
3. Choice — select (DSS data + GDSS electronic group).
4. Implementation — make work + monitor (MIS reports); loop back if fails (sales incentive → check design/support).

Exam Drawing Version
```
Intelligence(MIS) → Design(DSS) → Choice(DSS/GDSS) → Implementation(MIS) ↺
```

What to Remember
- MIS = routine reports (structured); DSS = models+queries (semi); ESS = scorecard senior (unstructured: financial/process/customer/learning); GDSS = simultaneous group input.

15-Mark Relevance
- Rank 8: draw loop + system mapping + one example per decision type (Apple partner / Minneapolis decline / credit extension).

---

## W14. BI Implementation (3 steps) + OLAP layers

**Unit:** Unit II | **Type:** Pipeline + Architecture | **Source basis:** UNIT II §5 BI implementation; OLAP layers + how-OLAP-works (sources → cubes → query).

## Workflow

```text
┌──────────────────────┐
│ Extract heterogeneous│
│ raw data             │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Clean/transform →    │
│ warehouse + cubes    │
│ (dimensions/members/ │
│ pre-summarized)      │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Query / ad-hoc       │
│ reports / analysis   │
└──────────────────────┘
Layers: Source → Access → Engine → Front-end
```

```mermaid
flowchart TD
  A[Extract raw heterogeneous data] --> B[Clean/transform → warehouse + cubes]
  B --> C[Query/ad-hoc/analysis]
```

Steps
1. Extract raw from corporate heterogeneous DBs.
2. Clean/transform → warehouse; link tables, form cubes (dimensions e.g. region/time/customer; members e.g. countries/months; hierarchies; pre-summarized for speed). OLAP layers: Source → Access → Engine (aggregate/reports) → Front-end.
3. User queries/ad-hoc/analysis. Beach-ball example: Florida July vs September + cross-product.

Exam Drawing Version
```
Extract → Warehouse/cubes → Query (+ layers S→A→E→F)
```

What to Remember
- ROLAP (relational SQL, slow detail) / MOLAP (cube, fast, sparse issue) / HOLAP (detail + agg cube).

15-Mark Relevance
- Rank 8/12 bridge: BI pipeline then OLAP ops (W15).

---

## W15. OLAP Operations + Association + OVER pipeline

**Unit:** Unit II | **Type:** Operations/Computation | **Source basis:** UNIT II OLAP ops (drill/roll/slice/dice/pivot); association support/confidence/lift (`{Milk,Diaper}→{Beer}` s=0.4 c=0.67 l=1.11); OVER syntax + 5 staged SQL examples (salaries 3000–7200).

OLAP ops
```
Roll-up: NY/California/London/Tokyo → US/UK/Japan (summarize)
Drill-down: years → months (detail)
Slice: products × cities for one month (2D view)
Dice: selected dims → sub-cube
Pivot: X product/Y location/Z time → X location/Y time/Z product (rotate)
```

Association
```
Support = (X+Y)/total | Confidence = Supp(XY)/Supp(X) | Lift = Conf/Supp(Y)
Worked: s=2/5=0.4, c=2/3=0.67, l=0.4/(0.6×0.6)=1.11; lift>1 stronger; co-occurrence NOT causality
```

OVER pipeline
```
Function(args) OVER ([PARTITION BY] [ORDER BY] [ROW|RANGE])
COUNT per dept → RANK by salary → cumulative SUM → RANK within dept → SUM within dept
```

```mermaid
flowchart TD
  A[Cube: products × location × time] --> B[Roll-up/Drill-down]
  A --> C[Slice/Dice]
  A --> D[Pivot]
```

Steps
1. Cube located at intersections (measure from fact tables).
2. Navigate with 5 ops above.
3. Mine associations with s/c/l.
4. Partition/order/window per-row analytics with OVER.

Exam Drawing Version
```
Cube → Roll/Drill/Slice/Dice/Pivot → s/c/l → OVER
```

What to Remember
- Slice = 2D view; dice = sub-cube; lift>1 = stronger than expected.

15-Mark Relevance
- Rank 12: draw cube + arrows drill-vs-roll + ops table + s/c/l numbers.

> Source Limitation: association denominator 5 vs 3-row displayed table is a source inconsistency — keep numbers as-is.

---

# UNIT III — BUSINESS FORECASTING

## W16. Delphi Method (MOST IMPORTANT)

**Unit:** Unit III | **Type:** Qualitative forecasting workflow | **Source basis:** UNIT III §1.1.1 (confidential panel, 2–3 rounds, convergence).

## Workflow

```text
┌──────────────────────┐
│ Assemble confidential│
│ expert panel         │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Round 1 questionnaire│
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Share anonymized     │
│ opinions             │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Revise estimates     │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Repeat 2–3 rounds →  │
│ converge             │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[Confidential panel] --> B[Round 1 questionnaire]
  B --> C[Share anonymized opinions]
  C --> D[Revise estimates]
  D --> E{Round 2-3 done?}
  E -->|No| C
  E -->|Yes| F[Converge]
```

Steps
1. Confidential panel (identities hidden → unbiased).
2. Round-1 questionnaire.
3. Edited/anonymized sharing (reinforce agreers, sway disagreers).
4. Revise; repeat ≤2–3 rounds → convergence; best for long-range trends.

Exam Drawing Version
```
Panel → Question → Share → Revise → Converge (2–3 rounds)
```

What to Remember
- 10 leading indicators list (weekly hours, claims, new orders, vendor performance, capital orders, permits, S&P 500, money supply, rate spread, Michigan expectations).

15-Mark Relevance
- Judgmental-forecasting core; contrast with time-series/causal table.

---

## W17. Time-Series Classification + MA vs SES (MOST IMPORTANT)

**Unit:** Unit III | **Type:** Forecasting procedure | **Source basis:** UNIT III §1.2 components + §1.3 MA + error metrics + §1.4 SES (`Ft+1=Ft+a(At−Ft)`, F1=F2=A1, 0<a<1).

## Workflow

```text
┌──────────────────────┐
│ At, t=1..T; assume   │
│ past forces continue │
│ (short-range)        │
└──────────┬───────────┘
     ┌─────┴─────┐
     ↓           ↓
┌──────────┐ ┌──────────┐
│ MA: mean │ │ SES: Ft+ │
│ last k   │ │ a(At-Ft) │
│ actuals  │ │ prior Ft │
└────┬─────┘ └────┬─────┘
     └─────┬─────┘
           ↓
┌──────────────────────┐
│ Compare MAD/MSE/RMSE │
│ MAPE on same data    │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[At series; short-range extrapolation] --> B[MA: average last k]
  A --> C[SES: Ft + a x At-Ft]
  B --> D[Compare MAD/MSE/RMSE/MAPE]
  C --> D
```

Steps
1. Series At; stationary (random only) / trend (up-down) / seasonal (fixed repeat: weekends, mornings, gas yearly) / cyclical (multi-year).
2. MA: average last k (large k = smooth/slow; small k = reactive/noisy).
3. SES: F1=F2=A1; large a = observed weight, small a = smoothed past; reflects all past with decreasing weights.
4. DES adds trend; Holt-Winters adds seasonality (additive = stable amplitude; multiplicative = growing/shrinking; α/β/γ level/trend/seasonal). Chart first to choose.
5. Compare via MAD (robust) / MSE (penalizes large) / RMSE (same units) / MAPE (scale-free).

Exam Drawing Version
```
At → MA(k) vs SES(Ft+a·err) → MAD/MSE/RMSE/MAPE
```

What to Remember
- n = forecast values, not data points; no universal best metric.

15-Mark Relevance
- Rank 1 + Rank 14 skeleton: intro → MA → SES → DES/Holt-Winters → metrics → comparison table → XLMiner selection.

> Source Limitation: MA(k)/SES-first-form/DES/Holt-Winters symbolic equations are image-blank; only SES second form + init + roles above are text-supported.

---

## W18. Logic V-Model (customer value working)

**Unit:** Unit III | **Type:** Logic-driven model | **Source basis:** UNIT III §2 V=(R×F×M)/D, W=1/D (Rs + $ worked examples).

## Workflow

```text
┌──────────────────────┐
│ Inputs R (revenue)   │
│ F (frequency) M      │
│ (margin) D (defect)  │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Annual = R×F×M       │
│ (12000 / $120)       │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Lifetime W = 1/D     │
│ (= 3.33 yrs)         │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ V = Annual × W       │
│ (39960 / $400)       │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[R/F/M/D inputs] --> B[Annual = RxFxM]
  B --> C[Lifetime W = 1/D]
  C --> D[V = Annual x W]
```

Steps
1. R×F×M: 5000×6×0.40=12000 (Rs); 50×6×0.40=120 ($).
2. D=0.30 → W=1/0.3=3.33.
3. V=12000×3.33=39960; $120/0.3=400.

Exam Drawing Version
```
R×F×M → ÷D (= ×W) → V
```

What to Remember
- Logic-driven = postulates + business knowledge; data-driven = hidden combos from data (sampling/regression/correlation/forecast/simulation).

15-Mark Relevance
- Must-show working for logic-vs-data-driven answers.

---

## W19. Predictive Modeling (8 steps, MOST IMPORTANT) + model/algorithm catalog

**Unit:** Unit III | **Type:** Modeling procedure | **Source basis:** UNIT III §3–3.5 (8 steps; 5 types; 5 algorithms; Macy's/Johnson Controls examples).

## Workflow

```text
┌──────────────────────┐
│ 1 Clean (outliers,   │
│ missing)             │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 2 Choose parametric/ │
│ nonparametric        │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 3 Preprocess         │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 4 Select training    │
│ subset               │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 5 Train/estimate     │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 6 Goodness-of-fit    │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 7 Validate on unused │
│ data                 │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 8 Predict if         │
│ satisfied            │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[1 Clean] --> B[2 Choose approach]
  B --> C[3 Preprocess]
  C --> D[4 Training subset]
  D --> E[5 Train]
  E --> F[6 Fit check]
  F --> G[7 Validate unused]
  G --> H[8 Predict]
```

Steps
1–8 as above (approach-agnostic: curve/surface, time-series regression, or ML). Types: classification (fraud?) / clustering (credit groups) / forecast (lettuce, calls) / outliers ($1000 washer vs designer clothing) / time-series (stroke admissions). Algorithms: Random Forest (unrelated trees) / GLM (best fit, tipping points) / Gradient Boosted (sequential fix, rankings) / K-Means (fast similarity, red coats) / Prophet (capacity, flexible). Core loop: collect → formulate → predict → validate/revise (real-time capable).

Exam Drawing Version
```
Clean → Approach → Preprocess → Train-split → Train → Fit → Validate → Predict
```

What to Remember
- Macy's Katherine/Julie/Erin/Alex segmentation; Johnson 91% renewals satisfied, 1pp = $13M.

15-Mark Relevance
- Rank 6 backbone; add algorithm table + loop.

---

## W20. Supervised ML (2 steps) + ill-posed 6561/27 proof + bias

**Unit:** Unit III | **Type:** Algorithm/Proof | **Source basis:** UNIT III §4 learn-mapping → predict; mortgage rules; supermarket BBY/ALC/ORG 8 combos → 6561 models → 27 remain (M2/M4/M5 contradict); restriction vs preference bias.

## Workflow

```text
┌──────────────────────┐
│ Learn mapping from   │
│ historical instances │
│ (descriptive→target) │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Predict new instances│
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Proof: 2³=8 combos;  │
│ 3⁸=6561 models;      │
│ 3³=27 remain → ill-  │
│ posed (M2/M4/M5      │
│ disagree)            │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Fix with bias:       │
│ restriction (limit   │
│ set) + preference    │
│ (prefer certain)     │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[Learn mapping from history] --> B[Predict new instances]
  B --> C[Ill-posed proof: 6561 to 27]
  C --> D[Restriction + preference bias]
```

Steps
1. Mortgage: `>3 → default else repay` works on small set; expanded needs `<1.5 repay; >4 default; else AGE<40+industrial → default`.
2. Supermarket: 8 combos, 6561 models, 27 consistent remain; new buyer (baby+alcohol+organic): M2=single, M4=family, M5=couple → consistency = memorization, no learning.
3. Goal = generalize; linear regression (linear + gradient descent) vs ID3 (trees + shallow preference) show bias is prerequisite.

Exam Drawing Version
```
Learn → Predict → 6561→27 → Bias (restrict + prefer)
```

What to Remember
- Ill-posed = no unique solution from sample alone (noise + sparsity).

15-Mark Relevance
- Rank 19: 2 steps + rules + proof + bias + forecasting link.

---

## W21. Forecasting Practice (adjust/combine + causal)

**Unit:** Unit III | **Type:** Operational procedure | **Source basis:** UNIT III Practice of Forecasting + causal variables (hospital spend + over-65 share).

## Workflow

```text
┌──────────────────────┐
│ Statistical forecast │
│ (time-series short;  │
│ regression long)     │
└──────────┬───────────┘
     ┌─────┴─────┐
     ↓           ↓
┌──────────┐ ┌──────────┐
│ Adjust   │ │Independent│
│ for promo│ │judgmental │
│ /disturb │ │+ combine  │
└────┬─────┘ └────┬─────┘
     └─────┬─────┘
           ↓
┌──────────────────────┐
│ Compare to prove     │
│ value-add            │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[Statistical forecast] --> B[Adjust for promos/disturbances]
  A --> C[Independent judgmental + combine]
  B --> D[Compare to prove value]
  C --> D
```

Steps
1. Horizon rule: time-series short/medium; regression long; ~half managers judgmentally adjust.
2. Intangibles stats miss: promos, disturbances, new products, one-time orders.
3. Integrate by adjusting OR averaging independent forecasts.
4. Compare vs judgmental; choice depends on trend/seasonality, n, horizon, forecaster experience.

Exam Drawing Version
```
Stats → Adjust / Combine → Compare
```

What to Remember
- Causal = economic/demographic independents besides time.

15-Mark Relevance
- Practical close for any forecasting answer.

---

# UNIT IV — HR AND SUPPLY CHAIN ANALYTICS

## W22. HRP (4 steps) + DDHR (8 steps, MOST IMPORTANT) + ROI

**Unit:** Unit IV | **Type:** Planning/Analytics workflow | **Source basis:** UNIT IV HRP 4 steps; DDHR 8 steps (top-performer 23% = 17/77, 2019); ROI=(New−Cost)/Cost×100.

## Workflow

```text
┌──────────────────────┐
│ HRP: Supply → Demand │
│ → Forecast → Source  │
│ + implement          │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ DDHR: 1 Read plans   │
│ 2 Scope 3 Primary    │
│ metric (23%)         │
│ 4 Secondary metrics  │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 5 What (anomalies)   │
│ 6 Why (groups/1-1s)  │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 7 Decide + Case +    │
│ ROI 8 Implement +    │
│ measure + value      │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[HRP: supply-demand-forecast-source] --> B[DDHR 1-4: plans/scope/metrics]
  B --> C[DDHR 5-6: What + Why]
  C --> D[DDHR 7-8: decide + ROI + implement]
```

Steps
1. HRP: current supply (numbers/skills/ratings) → future demand (attrition/retire/promo + competitive/resign) → forecast aligned to strategy → source (hire/train/policy + compliance).
2. DDHR 1–4: business plans → scope + gaps/risks → primary (top-performer first-year sales turnover 23%) → secondary.
3. DDHR 5–6: quantify What (hotspots) → explain Why (focus groups/surveys/1-on-1s).
4. DDHR 7–8: decision + 10–15-slide Case for Change + ROI → implement, stabilize, measure, bank value.

Exam Drawing Version
```
Supply→Demand→Forecast→Source | Plans→Metrics→What→Why→ROI→Value
```

What to Remember
- ROI: Net = New − Cost (days × loaded rate); ×100.
- Metrics: revenue/employee, offer acceptance (>85%), training cost, turnover, absenteeism, time-to-fill vs hire.

15-Mark Relevance
- Rank 5 + 15: HRP funnel + DDHR chain + metrics + adaptive training.

---

## W23. Demand Planning (6-step cycle) + SCNet flows

**Unit:** Unit IV | **Type:** Cyclical process + Network | **Source basis:** UNIT IV demand cycle; SCNet material vs information; orange/apple juice chains; SCNet optimization drivers.

## Workflow

```text
┌──────────────────────┐
│ 1 Prep data (real-   │
│ time visibility)     │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 2 Initial forecast   │
│ (stats + outliers)   │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 3 Add market intel   │
│ (labour/weather/     │
│ promos)              │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 4 Reconcile bottom-  │
│ up + top-down        │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 5 Refine (pilot,     │
│ ERP, bias cut)       │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 6 Monitor real-time  │
│ (ML lean inventory)  │
└──────────────────────┘
Flows: Raw→Finished→Customer | Demand→Upstream (share forecasts)
```

```mermaid
flowchart TD
  A[1 Prep] --> B[2 Initial forecast]
  B --> C[3 Market intel]
  C --> D[4 Reconcile]
  D --> E[5 Refine]
  E --> F[6 Monitor]
```

Steps
1–6 as above; portfolio lifecycle + trade promos as aspects. Material: wool/trees/coal → TV/radio/computers → customer (apple: farm→production→users; orange: grove→plant→bottling + oil/paper/labels; HQ/retail internal; distributors/shops external). Information: customer demand backward; sharing cuts waste.

Exam Drawing Version
```
Prep → Forecast → Intel → Reconcile → Refine → Monitor
```

What to Remember
- Empirical (past sales, stable) vs forecast (past + market, seasonal) strategies.

15-Mark Relevance
- Rank 9: cycle wheel + dual-flow arrows + chain example.

---

## W24. Inventory Control (ABC/JIT) + Logistics functions

**Unit:** Unit IV | **Type:** Control methods + Functional decomposition | **Source basis:** UNIT IV ABC percentages; calendar/replenishment/reorder-JIT; logistics 6 functions + inbound/outbound; VW/Schneider/RFID cases.

## Workflow

```text
┌──────────────────────┐
│ ABC: A 10–20%=80%    │
│ strict; B 30–40%=15% │
│ C 50%=5% (sell-out   │
│ replenish)           │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Replenish: calendar  │
│ (fixed dates) / level│
│ (top-up gap) / JIT   │
│ (trigger at minimum) │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Logistics: warehouse │
│ pack transport custom│
│ intermediary reverse │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[ABC classify] --> B[Calendar/level/JIT replenish]
  B --> C[Warehouse/pack/transport/customs/intermediary/reverse]
```

Steps
1. ABC classify + monitor (A rigorous, C on sell-out).
2. Calendar (fixed dates, regular sellers) / level (order = optimal − current; perishables) / JIT (minimum trigger; unpredictable + high storage; needs discipline).
3. Logistics: warehouse design/automation, packages, transport (consolidate lots), customs, intermediaries (minimize), reverse (returns/disposal). Inbound = procurement/storage/transport; outbound = collect/pack/fulfill/distribute. RFID for perishables.

Exam Drawing Version
```
ABC → Calendar/Level/JIT → Warehouse→…→Reverse
```

What to Remember
- Overstock ties WCR/margin; stockout loses customers; levers: alternative suppliers (VW), halve suppliers (Schneider 12k→5k), digital/IoT/AI, de-silo.

15-Mark Relevance
- Rank 9 support: ABC bars + JIT trigger + logistics chain.

---

## W25. HR/SC Predictive Applications (competency + cases)

**Unit:** Unit IV | **Type:** Application workflows | **Source basis:** UNIT IV 9 apps + 6 predictive cases (HP 20%→<10%, Google 100k, BestBuy +$50M, Amazon, Facebook, Nielsen) + descriptive-vs-predictive HR.

## Workflow

```text
┌──────────────────────┐
│ Competency: identify │
│ → map → gaps → train │
│ vs hire              │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Channels / teams /   │
│ attrition NLP /      │
│ adaptive training /  │
│ capacity / anomaly   │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Predict: past who    │
│ left → who leaves in │
│ 12 mo (HP/Google/    │
│ BestBuy...)          │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[Competency: identify-map-gaps-train/hire] --> B[Channels/teams/attrition/training/capacity/anomaly]
  B --> C[Predict: HP/Google/BestBuy/Amazon/Facebook/Nielsen]
```

Steps
1. Competency acquisition chain.
2. Channel analytics, team classification (composition + leadership/dynamics), attrition NLP (Glassdoor/Indeed), adaptive training pace/mode, capacity/utilization, performance (PwC 52%), anomaly (fatigue/accidents).
3. Predictive: HP text-mining 6-month quit warnings; Google hires engine; BestBuy engagement +$50M; Amazon recs; Facebook hiring; Nielsen $1/viewer ratings.

Exam Drawing Version
```
Competency → Apps → Predict (HP/Google/BestBuy)
```

What to Remember
- Descriptive = who left; predictive = who leaves in 12 months.

15-Mark Relevance
- Rank 20: 9 apps + numbers prove value.

---

# UNIT V — MARKETING AND SALES ANALYTICS

## W26. Marketing Analytics Strategy (8-step) + 6 analyses

**Unit:** Unit V | **Type:** Strategy process | **Source basis:** UNIT V §1–1.3 capture → ROI → segregate → nurture → laggards → competitors → advanced → bottom line; 6 analyses (resources/website/social/campaign/link/keyword).

## Workflow

```text
┌──────────────────────┐
│ Capture unified      │
│ metrics (processes + │
│ tech)                │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ ROI vs cost;         │
│ segregate focus;     │
│ nurture → opportunity│
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Cut laggards;        │
│ competitor analysis; │
│ forecast trends      │
│ real-time            │
└──────────────────────┘
Analyses: resources, website (heatmaps/bounce), social sentiments,
campaign lead rates, link authority, keyword volume/CPC/CTR
```

```mermaid
flowchart TD
  A[Capture unified metrics] --> B[ROI vs cost + segregate + nurture]
  B --> C[Cut laggards + competitors + forecast]
```

Steps
1. Unified processes + tech (80% dissatisfied measuring ROI — HBR).
2. Performance vs cost; nurture → opportunity; cut laggards; competitor channels; real-time trend forecast.

Exam Drawing Version
```
Capture → ROI/focus/nurture → Cut/compete/forecast
```

What to Remember
- Dashboard KPIs unify sources; 6 analyses map to channels.

15-Mark Relevance
- Marketing-strategy opener; link to W27.

---

## W27. Mix Modeling vs Attribution + 5Ps + build

**Unit:** Unit V | **Type:** Modeling comparison | **Source basis:** UNIT V §2–2.6 MMM (history → forecast) vs attribution (touchpoints → revenue); 5Ps; goals + alignment build; shampoo/Maggi cases.

## Workflow

```text
┌──────────────────────┐
│ 5Ps: Product Price   │
│ Place Promotion      │
│ People               │
└──────────┬───────────┘
     ┌─────┴─────┐
     ↓           ↓
┌──────────┐ ┌──────────┐
│ MMM:     │ │Attribution│
│ history →│ │touchpoint │
│ forecast │ │values     │
└────┬─────┘ └────┬─────┘
     └─────┬─────┘
           ↓
┌──────────────────────┐
│ Build: goals         │
│ (budgets/campaigns/  │
│ pricing) + align CMO │
│ agencies CRM sales   │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[5Ps] --> B[MMM: history to forecast]
  A --> C[Attribution: touchpoints to revenue]
  B --> D[Goals + alignment]
  C --> D
```

Steps
1. 5Ps wheel. MMM: attribute tactics → predict future from history (proves ROI, budgets, trends, negatives). Attribution: touchpoint values along journey (clicks).
2. Limits: MMM infrequent, no journey/1:1/channel/awareness, costly, B2B-hard; attribution misses touchpoints, click-only, can't prove effectiveness.
3. Build: goals then alignment. Cases: shampoo sachets (Rs 60 resistance → low-price win); Maggi masala/capsicum → garlic/sambar/atta/soupy.

Exam Drawing Version
```
5Ps → MMM vs Attribution → Goals + Align
```

What to Remember
- Mix = budget/ROI; attribution = journey context.

15-Mark Relevance
- Rank 4 core diagram + comparison table.

---

## W28. Seven-Step Sales (MOST IMPORTANT) + implementation

**Unit:** Unit V | **Type:** Business process | **Source basis:** UNIT V §4–4.4 (6.8 stakeholders, 44/22/14/12%, 80% 5 follow-ups, 6–7× retention, 3 closes; implementation 5 steps).

## Workflow

```text
┌──────────────────────┐
│ 1 Prospect (qualify  │
│ need+afford; 6.8     │
│ stakeholders)        │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 2 Prepare (research, │
│ tailored deck)       │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 3 Approach (gift /   │
│ question / sample)   │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 4 Present (listen +  │
│ respond)             │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 5 Objections (44/22/ │
│ 14/12 drop; 80% need │
│ 5 follow-ups)        │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 6 Close (alternative │
│ / inducement /       │
│ urgency)             │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 7 Follow-up (repeat +│
│ referrals; 6–7×      │
│ cheaper retain)      │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[1 Prospect] --> B[2 Prepare]
  B --> C[3 Approach]
  C --> D[4 Present]
  D --> E[5 Handle objections]
  E --> F[6 Close]
  F --> G[7 Follow-up]
```

Steps
1–7 as above. Implementation: understand why → milestones/scoring/handoffs → skills/resources (brochures/cases/whitepapers) → iterate → align CRM/checklists/content/reminders. Plan cadence: annual→quarterly→monthly→weekly; >50% miss quotas without planning.

Exam Drawing Version
```
Prospect → Prepare → Approach → Present → Objections → Close → Follow-up
```

What to Remember
- 3 closes: alternative choice / extra inducement / standing-room urgency.

15-Mark Relevance
- Rank 11: full funnel + numbers + implementation.

---

## W29. Nine-Step Prospecting + awareness funnel

**Unit:** Unit V | **Type:** Prospecting workflow | **Source basis:** UNIT V §4.3 ICP → leads → qualify → contact → qualify → nurture (5 awareness) → offer → objections → close.

## Workflow

```text
┌──────────────────────┐
│ 1 ICP (value to +    │
│ from company)        │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 2 Identify leads     │
│ 3 Qualify (need/     │
│ budget/authority/    │
│ timing)              │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 4 Contact (channel + │
│ trust script)        │
│ 5 Qualify in talk    │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 6 Nurture: unaware → │
│ problem → solution → │
│ product → most aware │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 7 Personalized offer │
│ 8 Overcome (price/   │
│ risk/content/terms)  │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ 9 Close (direct/     │
│ indirect/incentive/  │
│ trial/urgency) → ↺   │
│ nurture if not yet   │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[1 ICP] --> B[2-3 Identify + qualify]
  B --> C[4-5 Contact + qualify]
  C --> D[6 Nurture: 5 awareness stages]
  D --> E[7-8 Offer + objections]
  E --> F[9 Close]
  F -.not yet.-> D
```

Steps
1–9 as above; consumer rights (safety/informed/choose/redress) + dimensions (psychology/sociology/social-psych/cultural-anthro) frame targeting.

Exam Drawing Version
```
ICP → Qualify → Contact → Nurture(5) → Offer → Close ↺
```

What to Remember
- ICP = fictional ideal providing + receiving value.

15-Mark Relevance
- Prospecting/detail answer paired with W28.

---

## W30. Predictive Marketing/Sales (intake → ML → actions)

**Unit:** Unit V | **Type:** Predictive workflow | **Source basis:** UNIT V §7 intake → stats/ML → forecast + next action (decision trees); 7 marketing + 4 sales uses; ICP/LCV; data-quality gate.

## Workflow

```text
┌──────────────────────┐
│ Intake data (more is │
│ better; clean/       │
│ thorough/consistent) │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Stats/ML pattern     │
│ discovery (decision  │
│ tree branches)       │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Forecast + next      │
│ action: look-alike / │
│ next-best / uplift / │
│ churn / LCV / demand │
│ / creatives          │
└──────────────────────┘
```

```mermaid
flowchart TD
  A[Intake clean data] --> B[Stats/ML + decision tree]
  B --> C[Forecast + next-best/uplift/churn/LCV]
```

Steps
1. Intake current + past (cold-start without history; small firms limited).
2. Stats/ML at speed; decision-tree branches = actions + probabilities.
3. Marketing: look-alike long-term buyers, next-best follow-on, lead qualification, uplift (who gets which promo), churn early-intervene (streaming), demand, data-driven creatives. Sales: ICP/personas + scoring, LCV cross (basket) vs up (value/deal), confident launches, multivariable investor forecasts. Control bias; correlation ≠ causality.

Exam Drawing Version
```
Intake → ML/tree → Forecast + action
```

What to Remember
- Cross-sell = additional items; upsell = higher version.

15-Mark Relevance
- Rank 7 + 16: behavior significance + predictive uses with shampoo/Maggi proof.

---

# MASTER WORKFLOW INDEX

| No. | Unit | Workflow | Type | Exam Importance |
|---|---|---|---|---|
| W02 | I | Business Analytics Lifecycle (6) | Lifecycle | 🔥 Very High |
| W04 | I | Hypothesis Testing (7 + sodium) | Algorithm | 🔥 Very High |
| W12 | II | Knowledge Management (7) | Process | 🔥 Very High |
| W13 | II | Simon 4 Stages + systems | Decision | 🔥 Very High |
| W17 | III | MA vs SES + metrics | Forecasting | 🔥 Very High |
| W19 | III | Predictive Modeling (8) | Modeling | 🔥 Very High |
| W22 | IV | HRP (4) + DDHR (8) + ROI | Planning | 🔥 Very High |
| W28 | V | 7-Step Sales | Process | 🔥 Very High |
| W01 | I | Data-Driven Decisions (6) | Process | ⭐ High |
| W03 | I | Data Preparation (4) | Pipeline | ⭐ High |
| W06 | I | Validation + Hold-out/k-fold | Evaluation | ⭐ High |
| W09 | II | Warehouse Working | Architecture | ⭐ High |
| W10 | II | Warehouse Components | Architecture | ⭐ High |
| W11 | II | Mart A/B/C | Architecture | ⭐ High |
| W14 | II | BI 3-step + OLAP layers | Pipeline | ⭐ High |
| W15 | II | OLAP ops + s/c/l + OVER | Operations | ⭐ High |
| W16 | III | Delphi | Forecasting | ⭐ High |
| W18 | III | V-Model working | Model | ⭐ High |
| W20 | III | Supervised ML + 6561/27 | Algorithm | ⭐ High |
| W23 | IV | Demand 6-cycle + SCNet | Cycle/Network | ⭐ High |
| W24 | IV | ABC/JIT + Logistics | Control | ⭐ High |
| W29 | V | 9-Step Prospecting | Process | ⭐ High |
| W30 | V | Predictive Marketing/Sales | Predictive | ⭐ High |
| W05 | I | BI Staging Pipeline | Pipeline | 📘 Moderate |
| W07 | I | Interpretation (5) | Process | 📘 Moderate |
| W08 | I | Deployment Loop | Loop | 📘 Moderate |
| W21 | III | Forecasting Practice | Procedure | 📘 Moderate |
| W25 | IV | HR/SC Applications | Applications | 📘 Moderate |
| W26 | V | Marketing Strategy (8) | Strategy | 📘 Moderate |
| W27 | V | Mix vs Attribution + 5Ps | Comparison | 📘 Moderate |

---

# TOP DIAGRAMS TO MEMORIZE

## Diagram 1 — Lifecycle 6 (W02)
```
Problem → Explore → Analyse → Predict → Decide → Optimise ↺
```
Why: backbone of Unit I; fits any 15-marker intro. Use in: lifecycle, analytics-types, collection/prep answers.

## Diagram 2 — Hypothesis 7 (W04)
```
H0/H1 → α → t-test → rule → t=3.024 → reject → interpret
```
Why: only full numeric working in Unit I. Use in: hypothesis, errors, validation answers.

## Diagram 3 — KM 7 (W12)
```
Needs → Assets → Generate → Store → Distribute → Utilize → Feedback
```
Why: highest-weight Unit II process. Use in: KM, BI, decision-support answers.

## Diagram 4 — Simon 4 (W13)
```
Intelligence(MIS) → Design(DSS) → Choice(DSS/GDSS) → Implementation(MIS) ↺
```
Why: maps systems to stages; iteration example scores. Use in: decision-process, MIS/DSS/ESS/GDSS answers.

## Diagram 5 — Warehouse + Components (W09/W10)
```
Sources → Transform/ingest → Warehouse → BI/SQL
Load → Warehouse → Query → Tools
```
Why: architecture core. Use in: warehouse, mart, BI answers.

## Diagram 6 — Mart A/B/C (W11)
```
A: Sources→WH→Mart | B: Sources→Mart→WH | C: 1Path+2Path→Mart
```
Why: compact version split scores. Use in: mart-types answers.

## Diagram 7 — OLAP ops (W15)
```
Cube → Roll/Drill/Slice/Dice/Pivot (s=0.4 c=0.67 l=1.11)
```
Why: only drawable cube ops + numbers. Use in: OLAP answers.

## Diagram 8 — Delphi (W16)
```
Panel → Question → Share → Revise → Converge (2–3)
```
Why: pure-procedure marks. Use in: judgmental forecasting answers.

## Diagram 9 — MA vs SES (W17)
```
At → MA(k) vs SES(Ft+a·err) → MAD/MSE/RMSE/MAPE
```
Why: comparison + metrics in one. Use in: R1 + R14 answers.

## Diagram 10 — V-Model (W18)
```
R×F×M → ÷D → V (39960 / $400)
```
Why: only Unit III money working. Use in: logic-vs-data answers.

## Diagram 11 — Predictive 8 (W19)
```
Clean → Approach → Preprocess → Train-split → Train → Fit → Validate → Predict
```
Why: Unit III modeling spine. Use in: predictive modeling answers.

## Diagram 12 — ML 6561/27 (W20)
```
Learn → Predict → 6561→27 → Bias (restrict + prefer)
```
Why: proof + vocabulary (ill-posed, generalize). Use in: ML answers.

## Diagram 13 — HRP/DDHR (W22)
```
Supply→Demand→Forecast→Source | Plans→Metrics→What→Why→ROI→Value
```
Why: Unit IV people-analytics spine + 23% case. Use in: HR answers.

## Diagram 14 — Demand 6 (W23)
```
Prep → Forecast → Intel → Reconcile → Refine → Monitor
```
Why: supply-chain cycle + flows. Use in: SCNet/demand answers.

## Diagram 15 — Sales 7 (W28)
```
Prospect → Prepare → Approach → Present → Objections → Close → Follow-up
```
Why: most quotable numbers (6.8, 44/22/14/12, 80%, 6–7×). Use in: sales answers.

## Diagram 16 — Prospect 9 (W29)
```
ICP → Qualify → Contact → Nurture(5) → Offer → Close ↺
```
Why: awareness funnel depth. Use in: prospecting/detail answers.

---

# 15-MARK QUESTIONS → DIAGRAM MAPPING

- R1 Forecasting/series → W17 (+ W16, W21).
- R2 Lifecycle → W02 (+ W01, W03, W06, W08).
- R3 Warehouse/mart → W09 + W10 + W11.
- R4 Mix modeling → W27 (+ W26, W30).
- R5 HR analytics → W22 (+ W25).
- R6 Predictive types → W19 (+ W20, W15-association).
- R7 Consumer behavior → W29-awareness + W30 (+ shampoo/Maggi in W27).
- R8 BI/DSS → W13 + W14 (+ W09).
- R9 SCNet/demand/inventory/logistics → W23 + W24.
- R10 Four analytics → W02-types note + W19-types + W30.
- R11 Sales 7-step → W28 (+ W29, implementation in W28).
- R12 OLAP → W14-layers + W15 (+ W09).
- R13 Collection/prep → W03 + W05 (+ 7 methods in W03 notes).
- R14 SES vs MA → W17 (+ W21).
- R15 Training/development → W22-metrics + W25 (adaptive training, competency chain).
- R16 Predictive customer behavior → W30 (+ W19).
- R17 KM → W12 (+ W13-intelligence).
- R18 Hypothesis → W04 (+ W06).
- R19 ML → W20 (+ W19-algorithms).
- R20 HR-SC applications → W25 (+ W22-cases, W23–W24).

---

# EXAM DRAWING GUIDE

Drawing order for every diagram: 1. first box → 2. next box → 3. arrow ↓ → 4. branch/diamond only if sourced → 5. label inputs/outputs + numbers → 6. final result + one-line purpose underneath.

Minimum versions (smallest acceptable):
```
Lifecycle: Problem → Explore → Analyse → Predict → Decide → Optimise ↺
Hypothesis: H0/H1 → α → t → rule → calc → decide → interpret
KM: Needs → Assets → Generate → Store → Distribute → Utilize → Feedback
Simon: Intelligence → Design → Choice → Implementation ↺
Warehouse: Sources → Transform → Warehouse → BI
Mart: WH→Mart | Mart→WH | Both→Mart (label A/B/C)
OLAP: Cube → Roll/Drill/Slice/Dice/Pivot
Delphi: Panel → Question → Share → Revise → Converge
MA/SES: At → MA vs SES → metrics
V: R×F×M ÷ D
Predictive8: Clean → … → Predict
ML: Learn → Predict → 6561→27 → Bias
HRP/DDHR: Supply→…→Source | Plans→…→Value
Demand: Prep → … → Monitor
Sales7: Prospect → … → Follow-up
Prospect9: ICP → … → Close
Predictive M/S: Intake → ML → Forecast
```

---

# DIAGRAM MEMORIZATION CHAINS

- Remember: Problem → Explore → Analyse → Predict → Decide → Optimise (W02)
- Remember: H0/H1 → α → t-test → rule → 3.024 → reject → interpret (W04)
- Remember: Acquire → Explore → Cleanse → Transform ↺ (W03)
- Remember: Needs → Assets → Generate → Store → Distribute → Utilize → Feedback (W12)
- Remember: Intelligence → Design → Choice → Implementation ↺ (W13)
- Remember: Sources → Transform → Warehouse → BI (W09)
- Remember: Panel → Question → Share → Revise → Converge (W16)
- Remember: Clean → Approach → Preprocess → Train → Fit → Validate → Predict (W19)
- Remember: Learn → Predict → 6561 → 27 → Bias (W20)
- Remember: Supply → Demand → Forecast → Source (HRP)
- Remember: Plans → Metrics → What → Why → ROI → Value (DDHR)
- Remember: Prep → Forecast → Intel → Reconcile → Refine → Monitor (W23)
- Remember: Prospect → Prepare → Approach → Present → Objections → Close → Follow-up (W28)
- Remember: ICP → Qualify → Contact → Nurture → Offer → Close (W29)
- Remember: Intake → ML/tree → Forecast + action (W30)

---

# 30-MINUTE DIAGRAM REVISION

First Priority (draw blind): W02, W04, W12, W13, W17, W19, W22, W28.
Second Priority (support): W03, W06, W09–W11, W14–W15, W16, W18, W20, W23–W24, W29–W30.
Third Priority (top-up): W01, W05, W07–W08, W21, W25–W27.

Compact sequence:
```
UNIT I ↓ W02 ↓ W04 ↓ W03 ↓ W06 ↓ W01/W08
UNIT II ↓ W12 ↓ W13 ↓ W09 ↓ W10 ↓ W11 ↓ W14 ↓ W15
UNIT III ↓ W16 ↓ W17 ↓ W18 ↓ W19 ↓ W20 ↓ W21
UNIT IV ↓ W22 ↓ W23 ↓ W24 ↓ W25
UNIT V ↓ W26 ↓ W27 ↓ W28 ↓ W29 ↓ W30
→ Index table → Top 16 → R-mapping → Minimum versions
```
