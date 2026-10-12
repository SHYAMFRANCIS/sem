---
title: "Master Index"
subject: "Data Exploration and Visualization (DEV)"
source: "Five unit PDFs — 182 pages"
tags: [DEV, data-exploration, index, navigation]
---

# 00 — Master Index

> [!abstract] What this set is
> Complete, exam-oriented study material for **Data Exploration and Visualization (DEV), Units I–V**, built entirely from the five course PDFs (182 pages). **One file per unit** — each is fully self-contained with notes, questions, formulas and diagrams. Everything cross-unit lives in the four index files.

## File map — 8 files

| File | What it is |
|---|---|
| [[README]] | Organisation + how to start |
| **[[00-Master-Index]]** | ⭐ You are here — navigation + all cross-unit material |
| [[01-Syllabus-Coverage-Matrix]] | 121 syllabus topics → source page → 🟢/🟡/🔴 status + source-defect ledger |
| [[Final-Revision-Checklist]] | Priority order, the 14-gap list, **the full formula Gap Register**, traps, last-minute list |
| **[[Unit-I-Exploratory-Data-Analysis]]** | 2,286 lines · 17 sections + questions + 4 formulas + 9 diagrams |
| **[[Unit-II-Visualizing-Using-Matplotlib]]** | 2,645 lines · 20 sections + questions + 5 diagrams |
| **[[Unit-III-Univariate-Analysis]]** | 1,696 lines · 11 sections + questions + 6 formulas + 8 diagrams + 8 gaps |
| **[[Unit-IV-Bivariate-Analysis]]** | 1,616 lines · 11 sections + questions + 2 formulas + 8 diagrams + 4 gaps |
| **[[Unit-V-Multivariate-and-Time-Series-Analysis]]** | 2,079 lines · 27 sections + questions + 6 formulas + 16 diagrams + 6 gaps |

---

## Unit contents

### [[Unit-I-Exploratory-Data-Analysis]] · `DEV Unit 1 … .pdf` (81 pp)
§1 EDA Fundamentals · §2 Understanding Data Science · §3 Significance of EDA · §4 Steps in EDA · §5 Making Sense of Data · §6 Comparing EDA with Classical and Bayesian Analysis · §7 Software Tools · §8 Visual Aids (10 chart types) · §9 Data Transformation · §10 Merging DataFrames · §11 Reshaping and Pivoting · §12 Transformation Techniques (14) · §13 Grouping Datasets · §14 Data Aggregation · §15 Pivot Tables & Cross-tabs · §16 Exam Points · §17 Self-Test · **+ Questions · Formulas · Diagrams**

### [[Unit-II-Visualizing-Using-Matplotlib]] · `DEV Unit II … .pdf` (41 pp)
Imports & styles · three contexts + saving · dual interfaces · Figure/Axes · line plots · scatter plots · visualising errors · density & contour · histograms · legends · colors · subplots · text & annotation · customization · 3-D · Basemap · Seaborn · exam points · 27 self-test · **+ Questions · Diagrams** *(no formulas — the unit contains none)*

### [[Unit-III-Univariate-Analysis]] · `DEV Unit III … .pdf` (16 pp)
Intro · distributions & variables · level of measurement · bar/pie/histogram · SPSS · numerical summaries · scaling & standardizing · inequality · smoothing time series · 37 exam points · 34 self-test · **+ Questions · Formulas · Diagrams · Gap register**

### [[Unit-IV-Bivariate-Analysis]] · `DEV Unit IV … .pdf` (16 pp)
Relationships between two variables · types & three combinations · percentage tables · `crosstab()` · contingency tables · handling several batches · scatterplots & resistant lines · transformations · exam points · 36 self-test · **+ Questions · Formulas · Diagrams · Gap register**

### [[Unit-V-Multivariate-and-Time-Series-Analysis]] · `DEV Unit V … .pdf` (28 pp)
Third variable & the five relationships · objectives · dependence vs interdependence · interpretation · parametric vs non-parametric · causal explanations · three-way tables · longitudinal data · TSA fundamentals · forecasting methods · patterns · stationarity · Durbin–Watson · Box–Jenkins ARIMA · cross-correlation · Holt–Winters · data cleaning · Mahalanobis · cleaning phases · exam points · 37 self-test · **+ Questions · Formulas · Diagrams · Gap register**

---

## How to use the question bank

Each unit file now ends with its own **Questions for Unit N** section.

- **⬜ checkboxes are empty by design.** Tick one only when you can answer it *from memory*, not after re-reading.
- Each question links to the section **in the same file** that answers it.
- **Source page** tells you where in the PDF to re-read if you need to refresh.
- **GAP** means the notes do **not** support a full answer — prepare it from another source.

### Priority legend

| Priority | Meaning |
|---|---|
| 🔴 **Very High** | Broad question spanning several connected syllabus concepts — study first |
| 🟠 **High** | Substantial topic deserving a complete 15-mark answer |
| 🟡 **Medium** | Narrower topic, supporting concept, or needs supplementary preparation |
| ⚠️ **GAP** | The notes cannot answer this |

### Cross-unit concept clusters

Revise these together — they share a concept.

| Cluster | Questions | Why they cluster |
|---|---|---|
| **Merging & joining** | U1 Merging, U4 crosstab, U1 pivot | `concat` / `merge` / `crosstab` are one family; the join semantics are shared |
| **Categorical analysis** | U3 bar/pie, U4 percentage tables, U4 contingency, U4 types | Bar/pie → bivariate table → contingency table → 3-way table is a progression |
| **Visualization** | U1 visual aids, U2 all plotting, U3 charts | EDA chart catalogue → Matplotlib implementation → univariate application |
| **Standardization** | U3 scaling, U3 standardizing | Scaling vs standardizing; Gaussian base |
| **Time series** | U3 smoothing, U5 TSA, U5 patterns, U5 ARIMA, U5 forecasting | Components → patterns → modeling → ARIMA. **Unit III and V overlap — Unit V is deeper** |
| **Missing data** | U1 NaN handling, U5 data cleaning, U5 Mahalanobis | pandas-level cleaning → quality criteria → multivariate phases |
| **Causality vs correlation** | U4 correlation/causality, U5 third variable, U5 causal explanations | Bivariate fallacy → third variable → causal conditions and pitfalls |
| **Data cleaning** | U1 transformation, U2 histograms, U5 cleaning phases | pandas-level → statistical criteria → multivariate phases |

### Priority summary

| | Count |
|---|---|
| 🔴 Very High | 18 |
| 🟠 High | 32 |
| 🟡 Medium | 18 |
| ⚠️ **GAP questions — the notes cannot answer these** | 6 |

> [!warning] The 6 gap questions
> U2 Seaborn · U3 SPSS · U3 median formulas · U3 mid spread/proportion/percentile · U4 chi-square + contingency coefficient · U5 ACF/PACF · U5 VAR/VECM/Holt–Winters.

### Suggested revision order

1. **U1 Merging, Making sense of data, Transformation Techniques** — Unit I is the largest PDF (81 pp) and the most code-heavy. Start early.
2. **U1 EDA fundamentals, Data science phases, U5 third variable, U5 ARIMA, U5 data cleaning** — Unit V carries the most theory and the most exam-plausible questions.
3. **U3 standardizing, U3 inequality, U3 smoothing** — highest formula density; cheap to learn, expensive to skip.
4. **The 6 GAP questions** — learn from another source. Cheapest: median formulas + mid spread/proportion/percentile (one page, five topics).
5. **Unit II and Unit IV** — code-heavy but well supported; revise against the corrected listings.

---

## Quick formula table — all 16 the PDFs contain

| Formula | Unit | Page | In notes? |
|---|---|---|---|
| $\text{Total} = \text{UnitPrice} \times \text{Quantity}$ | I | p.2 | ✔ |
| Gaussian PDF $\frac{1}{\sqrt{2\pi}\sigma}e^{-\frac{1}{2}((x-\mu)/\sigma)^2}$ | I | p.26 | ✔ |
| Interpolation step $\frac{192}{4} = 48$ | I | p.52 | ✔ |
| $\bar{X} = \frac{\sum x}{n}$ | III | p.6 | ✔ (described) |
| $y = \frac{x - \text{mean}}{\text{sd}}$ | III | p.9 | ✔ |
| $\text{mean} = \frac{\sum x}{\text{count}(x)}$ | III | p.9 | ✔ |
| $\text{sd} = \sqrt{\frac{\sum(x-\text{mean})^2}{\text{count}(x)}}$ | III | p.9 | ✔ |
| $y = \frac{20.7-10}{5} = 2.14$ | III | p.9 | ✔ worked |
| $X = F(t)$ | III | p.13 | ✔ |
| 90th ÷ 10th percentile income ratio | III | p.12 | ✔ (verbal) |
| Percent = frequency ÷ case base × 100 | IV | p.4 | ✔ (4 steps) |
| Marginal proportion = row/col sum ÷ N | IV | p.9 | ✔ |
| $F = B_0 + B_1X_1 + \cdots + B_pX_p + \varepsilon$ | V | p.7 | ✔ |
| $\text{Died}_i = B_0 + B_1\,\text{age}_i + \varepsilon_i$ | V | p.7 | ✔ |
| $\text{ARIMA}(p, d, q)$ | V | p.22 | ✔ notation only |
| $X \in I,\; Y \in J,\; Z \in K$ | V | p.12 | ✔ |

Each unit's own formulas, with symbol tables and worked interpretation, are in its **Formulas for Unit N** section. The **19 formulas the PDFs omit** are in [[Final-Revision-Checklist]].

---

## Diagram index — 47 diagrams

| Unit | Diagrams | Where |
|---|---|---|
| I | 9 | [[Unit-I-Exploratory-Data-Analysis]] → *Diagrams for Unit I* |
| II | 5 | [[Unit-II-Visualizing-Using-Matplotlib]] → *Diagrams for Unit II* |
| III | 8 | [[Unit-III-Univariate-Analysis]] → *Diagrams for Unit III* |
| IV | 8 | [[Unit-IV-Bivariate-Analysis]] → *Diagrams for Unit IV* |
| V | **16** | [[Unit-V-Multivariate-and-Time-Series-Analysis]] → *Diagrams for Unit V* |

### Ten diagrams to redraw from memory

If you can draw these without looking, you are exam-ready.

| # | Diagram | Unit |
|---|---|---|
| 1 | Data science phases (8 boxes) | I |
| 2 | Classical vs EDA (the swap) | I |
| 3 | Stack ↔ unstack | I |
| 4 | Split–apply–combine | I |
| 5 | Five-number summary number line | III |
| 6 | Four-stage income ladder | III |
| 7 | Bivariate table anatomy (row / column / cell / marginal) | IV |
| 8 | **The five third-variable relationships** | V |
| 9 | ARIMA components + Box–Jenkins loop | V |
| 10 | Screening → Diagnostic → Treatment | V |

---

## Cross-unit concept map

```mermaid
flowchart TD
    U1["UNIT I<br/>EDA"] --> U2["UNIT II<br/>Matplotlib"]
    U1 --> U4["UNIT IV<br/>Bivariate"]
    U2 --> U3["UNIT III<br/>Univariate"]
    U2 --> U5["UNIT V<br/>Multivariate + TSA"]
    U3 --> U5
    U4 --> U5
    U3 -. "time series overlap:<br/>smoothing + components" .-> U5
    U4 -. "crosstab overlap" .-> U1
    U3 -. "measurement scales<br/>revisited" .-> U1
```

| Concept | Primary home | Also appears in |
|---|---|---|
| `pd.crosstab()` | Unit I §15 | **Unit IV §5** — full parameter table there |
| Time-series components | Unit V §12 | **Unit III §9** — smoothing + 4-step median-of-three |
| Measurement scales | Unit I §5.4 | **Unit III §3** — named only; Unit I has the depth |
| Visual aids | Unit I §8 | **Unit II** — the Matplotlib implementation |
| Missing data | Unit I §12.3–12.9 | **Unit V §21** — quality criteria + phases |
| Correlation vs causality | Unit IV §2 | **Unit V §2** (third variable) and **§7** (causal pitfalls) |
| Standardization | Unit III §7 | **Unit I** — data-transformation framing |

---

## Start here

| If you have… | Go to |
|---|---|
| **Never seen this subject** | [[README]] → Unit I §1–4 → Unit III §7 → Unit V §2 |
| **~1 week** | Each unit's *Important Exam Points* + *Questions* sections |
| **~1 day** | [[Final-Revision-Checklist]] + the Quick formula table above |
| **Only 15 minutes** | [[Final-Revision-Checklist]] §"Last 15 minutes" |
| **Need the formulas** | Each unit's *Formulas* section; omitted ones in [[Final-Revision-Checklist]] |
| **Need to draw something** | Diagram index above |
| **Unsure what to self-study** | [[01-Syllabus-Coverage-Matrix]] → "The 14 topics the notes do NOT support" |

---

## Honest status

| | |
|---|---|
| **Files** | 8 — 5 self-contained units + 4 cross-unit (index set) — *see README* |
| **Syllabus topics mapped** | **121 of 121** — none unmapped |
| 🟢 Fully supported | 47 |
| 🟡 Partial (flagged) | 51 |
| 🔴 Named but unsupported | 14 |
| ⚠️ Source defects corrected | 9 categories, ~40 individual fixes |
| **Formulas** | 16 present in the PDFs, all transcribed · 19 absent, all listed as gaps |
| **Diagrams** | 47, all statically validated |
| **Code executed** | ✅ pandas 3.0.6 / matplotlib 3.11.2 / NumPy 2.5.4. Real outputs only |
| **External content used** | **None.** No web search, no outside sources. |

> [!danger] Before the exam
> Six questions are marked **GAP** — the notes cannot answer them. They need another source. See [[01-Syllabus-Coverage-Matrix]] and [[Final-Revision-Checklist]].

---

> [!note] House style
> YAML frontmatter on every file · Obsidian wiki-links throughout · `> [!warning]` = source gap · `> [!note] Correction` = source defect fixed · `> [!danger]` = must-learn externally · `> [!tip]` = exam framing · `⬜` = self-check.