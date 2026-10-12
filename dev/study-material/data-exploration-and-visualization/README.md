---
title: "README — Data Exploration and Visualization"
subject: "DEV"
tags: [DEV, data-exploration, readme, index, navigation]
---

# Data Exploration and Visualization — Study Material

Complete exam-oriented study notes for **Units I – V**, built entirely from the five course PDFs.

**Source: 182 pages** · Unit I 81pp · Unit II 41pp · Unit III 16pp · Unit IV 16pp · Unit V 28pp.

---

## How it's organised

**One file per unit.** Each unit file is **fully self-contained** — lecture notes, exam questions, formulas and diagrams all live together, so you never need a second tab.

```
data-exploration-and-visualization/
├── README.md                                  ← you are here
├── 00-Master-Index.md                         ← navigation + all cross-unit material
├── 01-Syllabus-Coverage-Matrix.md             ← topic → source page → status
├── Final-Revision-Checklist.md                ← priorities, gaps, traps, last-minute list
│
├── Unit-I-Exploratory-Data-Analysis.md        ┐
├── Unit-II-Visualizing-Using-Matplotlib.md    │ 5 self-contained units:
├── Unit-III-Univariate-Analysis.md            │ notes + questions + formulas
├── Unit-IV-Bivariate-Analysis.md              │ + diagrams + gap register
└── Unit-V-Multivariate-and-Time-Series-Analysis.md ┘
```

**Inside each unit file you will always find, in order:**
1. The lecture notes, in original source order
2. *Important Exam Points* and *Self-Test Questions*
3. **Questions for Unit N** — ranked 15-mark questions with ⬜ checkboxes
4. **Formulas for Unit N** — with symbol tables and worked interpretation
5. **Formulas and content the notes do NOT give — Unit N**
6. **Diagrams for Unit N** — with hand-drawable ASCII versions

Only genuinely cross-unit material sits outside: the coverage matrix, the index, and the checklist.

---

## Start here

| File | What it is |
|---|---|
| **[[00-Master-Index]]** | ⭐ **Start here.** Navigation, unit contents, concept map, formula table, diagram index |
| [[01-Syllabus-Coverage-Matrix]] | Which syllabus topics the notes actually support — and which they don't |
| [[Final-Revision-Checklist]] | Priority order, the 14-gap list, formula Gap Register, common traps |

### The five unit files

| File | Size | Highlights |
|---|---|---|
| [[Unit-I-Exploratory-Data-Analysis]] | 2,286 lines | 17 sections · 10 chart types · 14 transformation techniques · 9 diagrams · all pandas code executed |
| [[Unit-II-Visualizing-Using-Matplotlib]] | 2,645 lines | 66 verified code blocks · full `plt.hist()` parameter table · all 7 annotation methods |
| [[Unit-III-Univariate-Analysis]] | 1,696 lines | Standardization, inequality, Gini/Lorenz, smoothing · 6 formulas |
| [[Unit-IV-Bivariate-Analysis]] | 1,616 lines | Percentage tables · `crosstab()` · Potato Vada contingency example · batch processing |
| [[Unit-V-Multivariate-and-Time-Series-Analysis]] | 2,079 lines | The five third-variable relationships · ARIMA · Durbin–Watson · data cleaning · 16 diagrams |

---

## Reading conventions

| Marker | Meaning |
|---|---|
| `> [!warning]` | ⚠️ The syllabus names this topic but **the notes do not support it** |
| `> [!note] Correction` | 🛠️ The source listing is wrong or won't run — original + fix both shown |
| `> [!danger]` | 🔴 You must learn this from another source |
| `> [!tip]` | 💡 Exam framing — how to earn marks |
| `> [!success]` | ✅ Verified by execution |
| `⬜` | A self-check you tick yourself |
| ⚠️ GAP | A question the notes cannot answer |

**Verification status**

> [!important] What was actually checked
> **Code:** executed on **pandas 3.0.6 / matplotlib 3.11.2 / NumPy 2.5.4 / Python 3.14**. Every output shown is real — not reconstructed. Where a source listing failed, the failure and the fix are both documented.
>
> **Diagrams:** all 47 Mermaid blocks statically validated (balanced fences, valid headers, quoted labels). **Not rendered** — no mermaid renderer was installed, by decision.
>
> **Page numbers:** computed from the PDF text layer and cross-checked against `pdfinfo`. All five page counts match.
>
> **Content:** no web search, no outside sources, nothing invented. Everything traces to a PDF page.

---

## Suggested study paths

**First pass — understand the subject (≈3 h)**
[[00-Master-Index]] → Unit I §1–4 → Unit III §7 → Unit V §2 → Unit V §18

**Main pass — full syllabus (≈10 h)**
Each unit file end-to-end, ticking the ⬜ self-test questions as you go.

**Revision (≈2 h)**
Each unit's *Important Exam Points* + *Questions* → [[Final-Revision-Checklist]] → formula and diagram index in [[00-Master-Index]]

**Final night (≈45 min)**
[[Final-Revision-Checklist]] only.

---

## Know your gaps

The notes are **complete for what they cover** and **honest about what they don't**. Fourteen syllabus topics are named without supporting content. Six questions cannot be answered from these PDFs.

**Learn these from elsewhere — full list in [[01-Syllabus-Coverage-Matrix]] and [[Final-Revision-Checklist]].** The five cheapest to fix:

| Gap | Unit | Effort |
|---|---|---|
| Median formulas (odd/even) | III | 2 lines |
| Mid spread & proportion | III | 2 lines |
| Durbin–Watson formula + decision rule | V | 5 lines |
| Chi-square test of independence | IV | half a page |
| Gini coefficient formula | III | 3 lines |

Together these are **under one page** and cover **six** syllabus topics.

---

## Related notes in this workspace

- `~/sem/iva/` — Business Analytics, Deep Learning and Computer Networks study material (same house style)
- Obsidian vault: `~/Documents/.md/francis/dev-sem/` — this folder copied in, one file per unit, matching your existing `iva-sem/` convention

---

> [!note] Provenance
> Generated from the five PDFs in `~/sem/dev/`. Terminology is preserved from the lecture notes, including cases where the source is inconsistent — discrepancies are flagged inline rather than silently corrected.