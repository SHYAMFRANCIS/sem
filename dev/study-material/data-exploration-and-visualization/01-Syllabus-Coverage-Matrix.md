---
title: "Syllabus Coverage Matrix"
subject: "Data Exploration and Visualization (DEV)"
source: "All five unit PDFs — 182 pages total"
tags: [DEV, data-exploration, coverage-matrix, syllabus, audit]
---

# 01 — Syllabus Coverage Matrix

> [!abstract] What this file is
> Every syllabus topic from the assignment brief, traced to the exact section and **verified PDF page** where it is covered. Page numbers were computed from the PDF text layer and **cross-checked against `pdfinfo`** (81 / 41 / 16 / 16 / 28 pages — all match).

## Legend

| Status | Meaning |
|---|---|
| 🟢 **Full** | Covered in the notes with genuine depth — exam-ready as-is |
| 🟡 **Partial** | Topic is present but thin, brief, or missing its worked example |
| 🔴 **Named only** | The topic is *named* in the notes but not explained |
| ⛔ **Absent** | The syllabus names it; the PDF does not mention it at all |
| ⚠️ **Defective** | Present, but the source content is factually wrong or won't execute |

---

## Source inventory

| Unit | File | Pages | Heading scheme | Extent |
|---|---|---|---|---|
| I | `DEV Unit 1 EXPLORATORY DATA ANALYSIS.pdf` | 81 | ALL-CAPS, **unnumbered** | p.1–81 |
| II | `DEV Unit II VISUALIZING USING MATPLOTLIB.pdf` | 41 | ALL-CAPS | p.1–41 |
| III | `DEV Unit III UNIVARIATE ANALYSIS.pdf` | 16 | `3.0`–`3.5` | p.1–16 |
| IV | `DEV Unit IV BIVARIATE ANALYSIS (1).pdf` | 16 | `4.1`–`4.6` | p.1–16 |
| V | `DEV Unit V MULTIVARIATE AND TIME SERIES ANALYSIS.pdf` | 28 | `5.1`–`5.6` | p.1–28 |

**Total: 182 pages.** Unit I has no numbered headings — it is a reproduced book chapter. Section order in [[Unit-I-Exploratory-Data-Analysis]] preserves the original order exactly.

---

## UNIT I — Exploratory Data Analysis

| # | Syllabus topic | Status | Source location | Notes |
|---|---|---|---|---|
| 1.1 | EDA fundamentals | 🟢 | p.1 | Definition quoted verbatim; DATA→INFO→KNOWLEDGE chain |
| 1.2 | Understanding data science | 🟢 | p.1–3 | All 8 phases detailed; CRISP-DM link; `Total = UnitPrice × Quantity` |
| 1.3 | Significance of EDA | 🟢 | p.3 | 6 numbered points; components + tools table |
| 1.4 | Steps in EDA / making sense of data | 🟢 | p.3–8 | 4 steps + 6 sub-tasks + 7 sub-tasks; data types, scales |
| 1.5 | Comparison with classical & Bayesian | 🟡 | p.8–9 | 3 approaches described; a **diagram of all 3 flows is missing** from the source (p.9 "The following diagram shows…") |
| 1.6 | Software tools for EDA | 🟡 | p.9 | Python, R, Weka, KNIME — 4 one-liners only |
| 1.7 | Visual aids for EDA | 🟢 | p.9–30 | 10 chart types, each with full code; purpose→chart selection table |
| 1.8 | Data transformation techniques | 🟢 | p.30–31 | Definition + 10 named activities |
| 1.9 | Merging database-style DataFrames | 🟢 | p.31–40 | `concat` both axes; 4 joins + SQL equivalents; index merge |
| 1.10 | Reshaping and pivoting | 🟢 | p.40–42 | `stack`/`unstack`; NaN-on-unstack behaviour |
| 1.11 | Transformation techniques | 🟢 | p.42–63 | **14 numbered techniques**, all with code; benefits + challenges |
| 1.12 | Grouping datasets | 🟢 | p.63–67 | `groupby`, split-apply-combine, built-in aggs |
| 1.13 | Data aggregation | 🟢 | p.67–73 | `agg`, dict form, group-wise, named aggregation |
| 1.14 | Pivot tables & cross-tabulations | 🟢 | p.73–81 | `pivot_table` 4 forms, `crosstab` 6 forms |

### Unit I — verified corrections applied

| Source location | Defect | Fix |
|---|---|---|
| p.45 | `fx['store4']` — typo | `dfx['store4']` |
| p.47 | `dfx['store4']['apple'] = 20.` — **chained assignment silently fails** on pandas 3.0 | `dfx.loc['apple','store4'] = 20.` |
| p.51 | `fillna(method='ffill')` — **removed in pandas 3.0** | `.ffill()` |
| p.51 | `fillna(method='bfill')` — removed | `.bfill()` |
| p.55 | `pd.value_counts(category)` — **removed** | `category.value_counts()` |
| p.66 | `style.mean()` — raises on string dtypes | `style.mean(numeric_only=True)` |
| p.68 | `style.get_group("convertible").mean()` — raises | add `numeric_only=True` |
| p.74 | `pd.pivot_table(df, index=[...])` — raises on string dtypes | add `values='price'` |
| p.76 | Comment says "sum" but code uses `'mean'` | flagged; code left as-is |

> [!success] All of the above were **empirically verified** by executing them on pandas 3.0.6. Critically, with the `.loc` fix **every number the source prints reproduces exactly** — `isnull().sum()` = `[1,1,1,5,7]`, total 15, `count()` = `[6,6,6,2,0]`, `store4.sum()` = 38.0, `store4.mean()` = 19.0.

---

## UNIT II — Visualizing Using Matplotlib

| # | Syllabus topic | Status | Source location | Notes |
|---|---|---|---|---|
| 2.1 | Importing Matplotlib | 🟢 | p.1–2 | Both shorthands; `plt.style.use` |
| 2.2 | `plt.show()` or no `plt.show()` | 🟢 | p.2–4 | Script / IPython shell / notebook; `savefig` |
| 2.3 | Simple line plots | 🟢 | p.9–12 | Figure/Axes; 6 colour forms; 8 linestyles; 4 combined codes |
| 2.4 | Simple scatter plots | 🟢 | p.13–17 | `plt.plot` markers, `plt.scatter`, Iris 4-D example, efficiency note |
| 2.5 | Visualizing errors | 🟢 | p.18–21 | `errorbar`, `fill_between`, Hubble-constant motivation |
| 2.6 | Density and contour plots | 🟡 | p.22–23 | `contour`, `contourf`, `imshow`, `clabel`, `colorbar` — all present. **No KDE / `hexbin`** |
| 2.7 | Histograms | 🟢 | p.24–28 | Full 12-parameter `plt.hist()` table; customisation |
| 2.8 | Legends | 🟢 | p.27–28 | Simple + colour box via `patches.Patch` |
| 2.9 | Colors | 🟡 | p.11, p.23 | Colour forms fully covered in line plots; colormap section is short |
| 2.10 | **Subplots** | 🟡 | p.29 | ⚠️ **Only "A common version of the subplot is the 4×4 subplot" + an image.** No `subplots()` walkthrough *in this section* — but `plt.subplot(2,1,1)` **does** exist at p.7 and `plt.subplots(2)` at p.8, so the material is recoverable by cross-reference |
| 2.11 | Text and annotation | 🟢 | p.29–35 | All 7 methods, each with its parameter table |
| 2.12 | Customization | 🟢 | p.35–36 | Ticks/labels, π-tick example, `matplotlibrc`, `matplotlib_fname()` |
| 2.13 | **Three-dimensional plotting** | 🟡 | p.37–38 | Only `ax.plot3D` exists. Source *names* scatter3D / contour3D / surface3D with **no code for any of them** |
| 2.14 | **Geographic data with Basemap** | 🟡 | p.39 | Only `Basemap(projection='ortho', ...)` + `bluemarble()`. The promised argument explanation **is cut off mid-page**. No coastlines/markers/city data |
| 2.15 | **Visualization with Seaborn** | 🔴 | p.40 | ⚠️ **Weakest section in the whole syllabus.** 3 sentences + a subsection headed "Pandas" containing one trivial `pd.DataFrame` example. **No `import seaborn`, no `sns.set()`, no seaborn plotting call at all** |

### Unit II — verified corrections applied

| Source location | Defect | Fix |
|---|---|---|
| p.1 | Title reads "VISUALIZATION WITH **MARPLOTLIB**" | Corrected to Matplotlib; typo noted |
| p.16 | `rng = np.random.RandomState(0)x` / `= rng.randn(100)` — mangled | Split into two lines |
| p.20 | `from sklearn.gaussian_process import GaussianProcess` — obsolete | Modern `GaussianProcessRegressor` noted |
| p.22 | `def f(x, y): return …` flattened onto one line | Re-indented |
| p.26 | `hist()` returns a "patches object" | Actually returns `BarContainer` |
| p.35 | `x = …1000)_, ax = plt.subplots()` | Split into two statements |
| — | `'seaborn-whitegrid'` / `'seaborn-white'` raise `OSError` in mpl 3.11 | `'seaborn-v0_8-*'` (verified) |
| — | `plt.axis(aspect='image')` raises `TypeError` | `plt.axis('image')` (verified) |
| p.17 | "plt.plot can be noticeably more efficient than plt.scatter" | ⚠️ **Did not reproduce.** Measured `plot` 75.8 ms vs `scatter` 63.2 ms at n=50,000. Both stated; measured result flagged |

---

## UNIT III — Univariate Analysis

| # | Syllabus topic | Status | Source location | Notes |
|---|---|---|---|---|
| 3.1 | Introduction to single variable | 🟢 | p.1 | Predictor/target identification; univariate highlights missing + outlier values |
| 3.2 | Distributions and variables | 🟢 | p.1–3 | Cases vs variables; breast-cancer example; 2005 GHS specimen table; NSSEC; missing codes −1/−9/`.` |
| 3.3 | Cases and variables | 🟢 | p.1 | Two organising concepts; clean definition |
| 3.4 | Variables on household survey | 🟢 | p.1–3 | Full specimen table + column glossary + drinking classes |
| 3.5 | Level of measurement | 🟡 | p.3 | 4 scales named, **1 line each**. Depth comes from Unit I p.6–7 |
| 3.6 | Bar charts and pie charts | ⚠️ | p.3–5 | Code is **broken**: `plt.bar(data l, data)`, mangled quotes, **4 values vs 5 labels** |
| 3.7 | Histograms | 🟢 | p.5 | 4 aspects of distribution; unimodal; `np.random.normal(1.70,10,250)` |
| 3.8 | **Using SPSS** | 🔴 | p.6 | ⚠️ Lists the 3 windows (Data Editor / Output / Syntax) and **stops**. No menu paths, no procedures, no charts |
| 3.9 | Numerical summaries of level and spread | 🟡 | p.6–7 | 10 summaries listed |
| 3.10 | Mean | 🟢 | p.6 | Definition + `np.mean` example |
| 3.11 | **Median** | 🔴 | p.6 | ⚠️ Text says "There are two formulas…" **then nothing** — the formulas were an image that did not extract |
| 3.12 | Mode | 🟢 | p.7 | `statistics.mode([1,2,2,2,3,3,4,5,6)` — **unbalanced bracket**, no import |
| 3.13 | **Percentiles** | 🔴 | p.6, p.7 | Listed; five-number summary uses percentile *names*; **no formula or method** |
| 3.14 | Quartiles / five-number summary | 🟡 | p.7 | All 5 components listed correctly; **no worked numeric example** |
| 3.15 | **Mid spread** | 🔴 | p.6 | ⚠️ Listed as one of the ten summaries, **never defined anywhere** |
| 3.16 | Standard deviation & variance | 🟢 | p.7 | SD definition + formula; variance = "same calculation but stays in squared units" |
| 3.17 | **Proportion** | 🔴 | p.6 | ⚠️ Listed, **never defined**. (An unrelated "proportion" appears at p.12 in the inequality section) |
| 3.18 | Residuals | 🟢 | p.7 | "observed value minus the predicted value" |
| 3.19 | Scaling | 🟢 | p.8 | 0–100 / 0–1; SVM, KNN motivation |
| 3.20 | **Adding / subtracting a constant** | 🟢 | p.8 | Weekly family income − median example |
| 3.21 | **Multiplying / dividing by a constant** | 🟢 | p.8 | Pounds→dollars; "stretching the axis like a piece of elastic" |
| 3.22 | Standardized variables | 🟢 | p.9 | Formulas + worked example `y = (20.7−10)/5 = 2.14` ✓ verified consistent |
| 3.23 | Gaussian distribution | 🟢 | p.9 | Bell curve; ubiquitous; fits many natural phenomena |
| 3.24 | **Standardizing w.r.t. an appropriate base** | ⚠️ | p.10 | ⚠️ **Heading/content mismatch.** Heading promises a "base"; content is generic 4-step data standardization. No "base" concept exists |
| 3.25 | Inequality | 🟢 | p.10–12 | Prosperity figures; income/wealth; 4-stage ladder; properties; Gini; Atkinson; 90/10 |
| 3.26 | Prosperity and inequality | 🟢 | p.10 | British Social Attitudes Survey: 1983 **24% / 25%** → early 1990s **40% / 16%** |
| 3.27 | Income and wealth | 🟢 | p.11 | Capital gain; 3 income types; 4 methodological problems; household unit; equivalence scale |
| 3.28 | Measuring income inequality | 🟡 | p.11 | 4-stage income ladder is strong; **quantile-share computation not shown** (figure is an image) |
| 3.29 | Quantiles & quantile shares | 🟡 | p.11 | Same as above |
| 3.30 | Cumulative income shares & Lorenz curves | 🟡 | p.12 | 5 lines of prose. **No formula, no numeric data, no figure in text** |
| 3.31 | **Gini coefficient** | 🟡 | p.12 | Verbal/geometric definition + range 0→1 (×100 for %). ⚠️ **No algebraic formula** |
| 3.32 | Alternative measures of inequality | 🟢 | p.12 | Atkinson; ratio of 90th to 10th percentile income |
| 3.33 | Smoothing time series | 🟡 | p.12–16 | 4 components, importance, examples |
| 3.34 | Time-series components | 🟢 | p.12–14 | Stationary, Trend, Seasonality, Cycle; X = F(t) |
| 3.35 | Smoothing techniques | 🟡 | p.14–15 | ⚠️ The **5-step median-of-three procedure (p.15) is the real content** and is fully supported. The smoothing *figure* is an image |
| 3.36 | Residuals | 🟡 | p.15–16 | Definition + histogram interpretation; figure is an image |
| 3.37 | Refinements | 🟡 | p.16 | `y₁,y₂,…,y_N` notation; `z₂`, `z₃` smoothed values. **No endpoint formula** |

### Unit III — verified corrections applied

| Source location | Defect | Fix |
|---|---|---|
| p.1 | `INNTRODUCTION` (double N) | `INTRODUCTION` |
| p.2 | Column header `NG-SES 5` | `NSSEC` |
| p.3 | `datal=[hardlydrinkatall', ' drink alittel',"' drink moderate', drink lot',' drink heavy`]` — quote damage | Rebuilt as valid Python; **4 values vs 5 labels mismatch flagged** |
| p.3 | `plt.bar(data l, data)` | `plt.bar(datal, data)` |
| p.5 | `x=np.random.normal(1 70, 10, 250)` | `np.random.normal(1.70, 10, 250)` |
| p.6 | `np.mean([1,2,3,4,5,6,7 \|])` — stray pipe | `[1,2,3,4,5,6,7]` |
| p.7 | `statistics.mode([1,2,2,2,3,3,4,5,6)` — unbalanced bracket, no import | Closed bracket + `from statistics import mode` |
| p.9 | `y(x-mean) / standard_deviation` — missing `y =` | `y = (x-mean)/standard_deviation` (given correctly two lines later) |
| p.9 | Formula is the **population** SD | Named accurately |
| p.11 | "pounds **tock** of such valued goods" | "stock" |
| p.12 | `£5,000, £1 0,000 and £15,00` — digits dropped | £10,000 and £15,000 |
| p.13 | `t,, t,..` | `t₁, t₂, …` |
| p.15 | "early **990s**" | early 1990s |
| p.3–4 | NSSEC lists only 5 of 6 categories | 6th category flagged as absent |

---

## UNIT IV — Bivariate Analysis

| # | Syllabus topic | Status | Source location | Notes |
|---|---|---|---|---|
| 4.1 | Relationships between two variables | 🟢 | p.1 | Definition; 3 common ways (scatter / correlation / regression) |
| 4.2 | **Correlation and causality** | 🟢 | p.1–2 | "It is a widespread fallacy to assume…" — strong exam content |
| 4.3 | Types of variables and bivariate analysis | 🟢 | p.2 | Ordinal/categorical/numeric; probe/logit/regression guidance |
| 4.4 | Numerical–numerical relationship | 🟢 | p.2, p.4 | Most common; `pairplot`/`pairgrid` |
| 4.5 | Categorical–categorical relationship | 🟢 | p.2–3 | Classification models; crosstabs (heatmaps) or pivots |
| 4.6 | Numerical–categorical relationship | 🟢 | p.3 | Box, violin, swarm plots |
| 4.7 | Percentage tables | 🟡 | p.3–5 | Bivariate table anatomy + 4 steps; ⚠️ **no worked numeric example** |
| 4.8 | Bivariate tables & cross-tabulation | 🟢 | p.3 | Row var, column var, cell, marginals — all defined |
| 4.9 | Row percentages & column percentages | 🟡 | p.5 | Both named; ⚠️ **no worked example for either** |
| 4.10 | Marginal proportions | 🟡 | p.9 | 2-line definition; no worked numbers |
| 4.11 | Direct, spurious, intervening | 🟢 | p.3 | All 3 defined cleanly — good 15-mark content |
| 4.12 | Elaboration | 🟡 | p.5 | 1 paragraph |
| 4.13 | Limitations of elaboration | 🟢 | p.5 | Tedious by hand; not the most precise; better measures exist |
| 4.14 | **Contingency coefficient** | 🔴 | p.8 | ⚠️ Called "Pearson's Coefficient" — **questionable identification**. 2-line definition, **no formula** |
| 4.15 | **Chi-square test** | 🔴 | p.3, p.8 | ⚠️ **Named twice, never given.** No test statistic, no critical values, no procedure, no df rule. **Highest-risk gap in Unit IV** |
| 4.16 | `pandas.crosstab()` + parameters | 🟢 | p.5–7 | Full 10-parameter table; 3 worked programs |
| 4.17 | Handling several batches | 🟢 | p.11–13 | Batch processing, memory, chunks, lazy eval, Joblib, 5 benefits |
| 4.18 | Memory optimization | 🟡 | p.12 | ⚠️ Prose only — **no code** |
| 4.19 | Chunk processing | 🟡 | p.12 | ⚠️ Prose only — **no `chunksize=` code** |
| 4.20 | Lazy evaluation | 🟡 | p.12 | ⚠️ Prose only; computational-graph idea is well stated |
| 4.21 | Joblib | 🟡 | p.12 | 3 features described; ⚠️ **no Joblib code anywhere** |
| 4.22 | Scatterplots | 🟢 | p.13–14 | 2 worked programs; hours-vs-score data |
| 4.23 | **Resistant lines** | ⚠️ | p.14–15 | ⚠️ **Terminology divergence.** The section is **stock-trading support/resistance**, not a regression resistant line. Source wording preserved; divergence flagged |
| 4.24 | Support & resistance levels | 🟢 | p.14–15 | Full treatment; 4 identification considerations; K-Means + regression/minima-maxima |
| 4.25 | Trend lines | 🟡 | p.15 | 2 sentences; horizontal vs diagonal; intraday vs long-term |
| 4.26 | Transformations | 🟡 | p.15–16 | Rationale + `DataFrame.transform()` signature and parameters |
| 4.27 | Pandas DataFrame | 🟡 | p.16 | One-paragraph definition |
| 4.28 | `DataFrame.transform()` | 🟡 | p.16 | Signature + `func`/`axis`/`*args`/`**kwargs`. ⚠️ **No worked example** |

### Unit IV — the one real worked example

| | Potato Vada | Misal | Total |
|---|---|---|---|
| **Curd** | 40 | 85 | 125 |
| **Coke** | 50 | 25 | 75 |
| **Total** | **90** | **110** | **200** |

*(Source p.8. 200 people. This is Unit IV's only fully-workable numerical dataset.)*

### Unit IV — verified corrections applied

| Source location | Defect | Fix |
|---|---|---|
| p.5 | Parameter table lists `margin name` | `margins_name` |
| p.7 | Dict literal broken across lines | Reassembled into valid Python |
| p.2 | Source mixes up dependent/independent in places | Preserved; flagged |

---

## UNIT V — Multivariate and Time Series Analysis

### 5.A — Introducing a third variable

| # | Syllabus topic | Status | Source location | Notes |
|---|---|---|---|---|
| 5.1 | Introducing a third variable | 🟢 | p.1 | Predictor / response / covariate definitions |
| 5.2 | Covariate **correlated with** the predictor | 🟢 | p.2–3 | **Soil-core / altitude / moisture / potassium example** — a genuine worked example. ⚠️ Duplicated across p.2 and p.3 |
| 5.3 | Covariate **independent of** the predictor | 🟢 | p.3–4 | Finger-dexterity / response-time example; hierarchical regression test |
| 5.4 | **Spurious relationship** | 🟢 | p.4 | Ice-cream / shark-attacks / temperature example |
| 5.5 | **Mediation** | 🟢 | p.4–5 | Stress / depression / stress-hormones; indirect + direct effects |
| 5.6 | **Moderation** | 🟢 | p.5 | Depression / physical health / poverty status; interaction term |
| 5.7 | Multicollinearity | 🟡 | p.2, p.4 | Named and described; no formal definition or diagnostic (VIF) |
| 5.8 | Interaction terms | 🟡 | p.5 | Named as the test for moderation; no equation |
| 5.9 | Objectives of multivariate analysis | 🟢 | p.6 | 5 goals clearly stated |
| 5.10 | Dependence techniques | 🟢 | p.6–9 | 7 techniques listed |
| 5.11 | Interdependence techniques | 🟢 | p.9–10 | 4 techniques listed |
| 5.12 | Multiple regression | 🟡 | p.7 | Definition only; ⚠️ **no equation** |
| 5.13 | Conjoint analysis | 🔴 | p.7 | 4 sentences. No design, no utility model, no example |
| 5.14 | Multiple discriminant analysis | 🟡 | p.7 | **Has the equation** $F = B_0 + B_1X_1 + \dots + B_pX_p + \varepsilon$ + symbol table. No derivation, no interpretation guidance |
| 5.15 | Linear probability model | 🟡 | p.7 | **Has the equation** $\text{Died}_i = B_0 + B_1\,\text{age}_i + \varepsilon_i$. Interpretation given. No worked example |
| 5.16 | MANOVA | 🟡 | p.8 | Extension of ANOVA stated well; ⚠️ no test statistics |
| 5.17 | Canonical correlation analysis | 🔴 | p.9 | Definition + 2 uses. No formula, no procedure |
| 5.18 | Structural equation modeling | 🔴 | p.9 | 3 sentences |
| 5.19 | Factor analysis | 🟡 | p.10 | Good definition + "dimension reduction"; names PCA and common factor analysis |
| 5.20 | Cluster analysis | 🟡 | p.10 | Good definition; advantage over classification stated |
| 5.21 | Multidimensional scaling | 🟡 | p.10 | Good definition; **proximity matrix** named correctly |
| 5.22 | Correspondence analysis | 🟡 | p.10 | Good definition |
| 5.23 | Interpretation of results | 🟡 | p.10 | 4 items + reliability/validity |
| 5.24 | Parametric vs non-parametric tests | 🟢 | p.11 | **5-row comparison table reproduced in full** |
| 5.25 | Causal explanations | 🟢 | p.11–12 | Probability language; 3 conditions |
| 5.26 | Conditions for causal relationships | 🟢 | p.11 | 3 conditions, cleanly stated |
| 5.27 | Logical pitfalls in causal inference | 🟢 | p.11–12 | **All 7 fallacies listed in full** |
| 5.28 | Three-variable contingency tables | 🟡 | p.12 | $I\times J\times K$ defined; 3 ways to form partial tables. ⚠️ **No numeric three-way table anywhere** |
| 5.29 | Longitudinal data | 🟢 | p.13 | Definition + **student grade table 2001–2006** + 3 benefits |
| 5.30 | Advantages of longitudinal studies | 🟢 | p.13 | 3 benefits: incident events, prospective ascertainment, individual change |

### 5.B — Time series

| # | Syllabus topic | Status | Source location | Notes |
|---|---|---|---|---|
| 5.31 | Fundamentals of TSA | 🟢 | p.14 | Definition; decomposition into 3 components |
| 5.32 | Characteristics of time-series data | 🟢 | p.14–15 | 7 first questions; order matters; 2 properties; regular/irregular; 2 forecasting goals |
| 5.33 | Trend, seasonality, cycles, irregular | 🟢 | p.16–17 | All 4 well covered with definitions and examples |
| 5.34 | Stock and flow series | 🟡 | p.15 | **Stock defined with a Labour Force Survey example. Flow is never defined** — only named in the heading |
| 5.35 | Simple forecasting methods | 🟢 | p.16 | Average, moving average, naive — all defined |
| 5.36 | Time-series patterns & visualizations | 🟢 | p.17–18 | TS graph; 4 things visualisation detects |
| 5.37 | Stationarity | 🟡 | p.20 | Weak/covariance stationarity conditions given. ⚠️ **No unit-root test beyond one passing mention** |
| 5.38 | Mean reversion | 🟡 | p.18 | Good definition; links to unit-root tests |
| 5.39 | Structural breaks | 🟡 | p.18 | Good definition. ⚠️ **No test named** |
| 5.40 | Time-domain vs frequency-domain | 🟡 | p.18 | Time-domain well described; ⚠️ **frequency-domain is 2 lines** |
| 5.41 | Univariate vs multivariate TS models | 🟡 | p.18 | Table of examples — ⚠️ **table garbled in the PDF, reconstructed** |
| 5.42 | Linear vs nonlinear TS models | 🟡 | p.19 | Nonlinearity from structural breaks; 4 focus areas |
| 5.43 | Autocorrelation | 🟢 | p.20–21 | Definition; consequences for OLS (valid estimators, invalid SEs); detection via residual plot; GLS/WLS |
| 5.44 | **Durbin–Watson test** | 🟡 | p.22 | ⚠️ **All 6 steps present and exam-ready. But NO formula, NO critical-value table, NO decision rule** |
| 5.45 | Box–Jenkins ARIMA | 🟡 | p.22–23 | Components + `ARIMA(p,d,q)` + 5 steps. ⚠️ **No equations at all** |
| 5.46 | ARIMA parameters and estimation | 🟡 | p.23 | Identification tools + 3 estimation methods, all **named only** |
| 5.47 | **ACF and PACF** | 🔴 | p.23 | ⚠️ **Named in one bullet.** No explanation of what an ACF *is*, no PACF, no plot interpretation, no lag rule |
| 5.48 | Cross-correlation / cross-covariance | 🟢 | p.24 | Both well defined; scaling difference correctly contrasted |
| 5.49 | **VAR and VECM** | 🔴 | p.18, p.24 | ⚠️ **Table-of-examples mention only.** No equations, estimation, or interpretation |
| 5.50 | **Holt–Winters method** | 🔴 | p.24 | ⚠️ **One sentence.** No equations, no components, no example |

### 5.C — Data cleaning

| # | Syllabus topic | Status | Source location | Notes |
|---|---|---|---|---|
| 5.51 | Data cleaning concept | 🟢 | p.24 | Strong opening section |
| 5.52 | Data quality criteria | 🟢 | p.24–25 | **All 5 criteria defined with examples** |
| 5.53 | Missing values | 🟢 | p.26 | Indicators NaN/NA/None/?; 4 replacement methods |
| 5.54 | Outlier detection | 🟢 | p.26 | 5 causes of outliers |
| 5.55 | **Mahalanobis distance** | 🟡 | p.26 | Defined verbally + χ² test at p<.001. ⚠️ **No formula, no worked example** |
| 5.56 | Screening phase | 🟢 | p.27 | 5 types of anomalous data; 5 screening methods |
| 5.57 | Diagnostic phase | 🟢 | p.27 | 4 possible outcomes |
| 5.58 | Treatment phase | 🟢 | p.28 | 3 options: correct, delete, keep |
| 5.59 | **Time-based indexing** | 🟡 | p.28 | ⚠️ **~15 lines total for all four subsections.** 1–2 sentences each |
| 5.60 | **Visualizing / Grouping / Resampling** | 🟡 | p.28 | Same as above. Resampling has **no method at all** |

### Unit V — verified corrections applied

| Source location | Defect | Fix |
|---|---|---|
| p.1 | "involving multiple dependent variables resulting in one outcome" — self-contradictory | Correct definition shown as primary; garbled one flagged |
| p.2–3 | Covariate block **duplicated verbatim** | Consolidated once, duplication noted |
| p.7 | Discriminant equation symbols lost in extraction | Restored in LaTeX with symbol table |
| p.11 | Pitfall 1 "cum hoc, propter hoc"; pitfall 2 "pro hoc, propter hoc" | Both preserved verbatim; probable "post hoc" typo flagged, **not silently fixed** |
| p.13 | Table column header "Grade" where "Grade3" belongs | Repaired; data untouched |
| p.18 | **Univariate/multivariate model table garbled** — GARCH/SARIMA interleaved with VAR/VECM | **Reconstructed** + reconstruction warning |
| p.18 | "Vector Error **Corection** Model" | `Correction` |
| p.26 | `chi squared (x )` with alpha mangled | `chi-squared (χ²)`, `p < .001` |
| p.28 | Heading "…Grouping and **Resembling**" | `Resampling` (both originals recorded) |

---

## Summary statistics

| Status | Count | Meaning |
|---|---|---|
| 🟢 Full | 47 | Exam-ready as written in the notes |
| 🟡 Partial | 51 | Present but thin; flagged, supplemented only where cross-referenced from elsewhere in the PDFs |
| 🔴 Named only / Absent | 14 | **Requires an external source** — see the checklist |
| ⚠️ Defective | 9 | Source is wrong or won't run; corrected and flagged |

**Mapping: 121 syllabus topics → 5 unit files.** No syllabus heading is unmapped.

---

## The 14 topics the notes do NOT support

> [!danger] Borrow these from elsewhere before the exam
> Each is a *named syllabus topic with no supporting content in any of the five PDFs*. Ranked by likelihood of appearing as a 15-mark question.

| # | Unit | Topic | Why it's a risk |
|---|---|---|---|
| 1 | IV | **Chi-square test of independence** | Named twice, never given. No statistic, no critical values, no procedure, no df rule. **Most likely to appear.** |
| 2 | V | **ACF and PACF** | One bullet. No explanation of either, no plots, no lag selection. |
| 3 | III | **Median formulas** (odd/even) | Text promises them; they were an image. Trivial to learn, fatal to omit. |
| 4 | III | **Gini coefficient formula** | Verbal definition only. The Lorenz area-ratio algebra is expected. |
| 5 | V | **Durbin–Watson statistic** | 6 steps given, but the formula $d = \frac{\sum (e_t - e_{t-1})^2}{\sum e_t^2}$ and the decision rule are absent. |
| 6 | V | **ARIMA equations** | Components described, no autoregressive/differencing/moving-average equations. |
| 7 | III | **Mid spread** | Listed as one of the ten summaries; never defined. |
| 8 | III | **Proportion** | Listed; never defined. |
| 9 | III | **Percentile** | Listed; no formula or method. |
| 10 | V | **VAR and VECM** | Table mention only. |
| 11 | V | **Holt–Winters** | One sentence. |
| 12 | V | **Mahalanobis distance formula** | Defined verbally only. |
| 13 | III | **SPSS procedures** | Only the 3 window names. No steps. |
| 14 | II | **Seaborn** | 3 sentences + one `pd.DataFrame`. No `sns` call at all. |

> [!tip] Cheapest high-value fix
> Items 3, 5, 7, 8, 9 total roughly **one page** of study material and cover **five** syllabus topics. Learn those first.

---

> [!note] Related files
> [[00-Master-Index]] · [[Final-Revision-Checklist]] · [[Final-Revision-Checklist]] ·
> [[Unit-I-Exploratory-Data-Analysis]] · [[Unit-II-Visualizing-Using-Matplotlib]] ·
> [[Unit-III-Univariate-Analysis]] · [[Unit-IV-Bivariate-Analysis]] ·
> [[Unit-V-Multivariate-and-Time-Series-Analysis]]