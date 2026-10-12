---
title: "Final Revision Checklist"
subject: "Data Exploration and Visualization (DEV)"
tags: [DEV, data-exploration, checklist, revision, last-minute]
---

# Final Revision Checklist

> [!danger] The one thing that matters most
> The five PDFs **do not support 14 syllabus topics** and **6 exam questions cannot be answered from them**. Everything else in this set is complete. Spend your remaining study time on the list in §1 first — it is the highest return per minute in the whole subject.

---

## 1. Learn from elsewhere — 14 gaps

> [!danger] These are named in the syllabus but absent from the notes
> Full analysis with page references in [[01-Syllabus-Coverage-Matrix]].

### Tier 1 — learn these today (≈1 page total, covers 6 topics)

- ⬜ **Median formulas**, odd and even $n$ — *Unit III, p.6 says "there are two formulas…" then stops*
- ⬜ **Mid spread** — *listed p.6 among the ten summaries, never defined*
- ⬜ **Proportion** — *listed p.6, never defined*
- ⬜ **Durbin–Watson formula + decision rule** — *Unit V, p.22 gives the 6 steps but no formula*
- ⬜ **Gini coefficient formula** — *Unit III, p.12 verbal definition only*
- ⬜ **Chi-square test of independence** — *Unit IV, named at p.3 and p.8, never given. **Highest risk in the subject.***

### Tier 2 — learn this week (≈2 pages, covers 5 topics)

- ⬜ **ACF and PACF** — *Unit V, p.23: one bullet, no explanation of either*
- ⬜ **ARIMA equations** — *Unit V, p.22: prose only; needed to write the model*
- ⬜ **Mahalanobis distance formula** — *Unit V, p.26: verbal only*
- ⬜ **Percentile / quartile computation** — *Unit III, p.6–7: names only*
- ⬜ **VAR and VECM** — *Unit V, p.18 table mention only*

### Tier 3 — lower risk, still worth knowing

- ⬜ **Holt–Winters** — *Unit V, p.24: one sentence*
- ⬜ **SPSS procedures** — *Unit III, p.6: only the 3 window names*
- ⬜ **Seaborn** — *Unit II, p.40: 3 sentences + one `pd.DataFrame`. No `sns` call at all*
- ⬜ **Contingency coefficient** — *Unit IV, p.8: 2 lines, no formula, questionable "Pearson's Coefficient" attribution*

---

## 2. Study priority

Ordered by return per hour. Full ranking in the *Questions* section of each unit file.

| Order | What | Where | Why |
|---|---|---|---|
| 1 | **The five third-variable relationships** | Unit V §2 | 16 of 46 diagrams; most exam-plausible cluster; clean contrast questions |
| 2 | **Data science phases + EDA steps + significance** | Unit I §1–4 | Broad, foundational, asked in almost every paper |
| 3 | **Standardization + inequality (Lorenz, Gini)** | Unit III §7–8 | Highest formula density; Unit V also asks time series |
| 4 | **Merging: concat + 4 joins + SQL equivalents** | Unit I §10 | Easy marks if you know the join↔SQL mapping |
| 5 | **14 transformation techniques** | Unit I §12 | Largest code block in Unit I; pairs with pandas practicals |
| 6 | **Time-series components + patterns + ARIMA** | Unit V §12, §18 | Core of Unit V |
| 7 | **Percentage tables + direct/spurious/intervening** | Unit IV §4 | Clean definitions, strong comparison questions |
| 8 | **Data cleaning: 5 criteria + 3 phases** | Unit V §21, §23 | Strongest prose in Unit V |
| 9 | **Matplotlib: dual interfaces + scatter vs plot** | Unit II §4, §7 | The comparison question is standard |
| 10 | **Contingency tables + `crosstab()`** | Unit IV §5–6 | Has real worked data — the Potato Vada table |

---

## 3. Must-memorise facts

**Unit I**
- ⬜ EDA definition, verbatim
- ⬜ **8** data science phases; they resemble **CRISP-DM**
- ⬜ **4** steps of EDA; **6** tasks in problem definition; **7** in data preparation
- ⬜ `Total = UnitPrice × Quantity`
- ⬜ EDA components: summarizing, statistical analysis, visualization
- ⬜ Tools: **Python, R, Weka, KNIME** (KNIME = Eclipse)
- ⬜ `axis=0` stacks, `axis=1` side-by-side, `ignore_index=True` resets
- ⬜ inner↔INNER, outer↔FULL OUTER, left↔LEFT OUTER, right↔RIGHT OUTER
- ⬜ `stack()` cols→rows; `unstack()` rows→cols; ragged → **NaN**
- ⬜ `groupby` = split–apply–combine; operations = **aggregate, filter, transform, apply**
- ⬜ `pivot_table` args: values, index, columns, aggfunc, fill_value
- ⬜ **Verified:** inner join of the SE/ML frames = **21 students**

**Unit II**
- ⬜ Two interfaces: **MATLAB-style (stateful)** vs **object-oriented**
- ⬜ `plt.gcf()` / `plt.gca()` get the current figure/axes
- ⬜ Six colour forms: name, short code, greyscale, hex, RGB tuple, HTML name
- ⬜ Eight linestyles: solid, dashed, dashdot, dotted + `-` `--` `-.` `:`
- ⬜ `fmt` in `errorbar` uses the same syntax as `plt.plot`
- ⬜ `fill_between(x, lower, upper)` — the area between two bounds
- ⬜ **3 gotchas of `imshow`**: no x/y grid (need `extent`); origin upper-left by default; adjusts aspect ratio
- ⬜ `plt.hist()` **12 parameters** — know the table

**Unit III**
- ⬜ Cases = basic units of analysis; Variables = facts varying across cases
- ⬜ GHS missing codes: **−1, −9** missing; **`.`** = not collected (e.g. age < 10)
- ⬜ NSSEC = social class from occupation
- ⬜ 4 scales; on **ordinal** the median is allowed, **the average is not**
- ⬜ Variance = "same calculation but stays in **squared units**"
- ⬜ Standardized value $y = \frac{x-\text{mean}}{\text{sd}}$ → mean **0**, sd **1**
- ⬜ Worked example: $\frac{20.7-10}{5} = 2.14$
- ⬜ Income ladder: **original → gross → disposable → post-tax**
- ⬜ 3 income types: **earned, unearned, transfer**
- ⬜ Gini ranges **0 to 1**; ×100 for percentage form
- ⬜ Two desirable properties: **scale independence**, **principle of transfers**
- ⬜ Alternative measure: **90th ÷ 10th percentile**; **Atkinson**
- ⬜ **5-step median-of-three smoothing procedure** (p.15) — fully supported
- ⬜ Trend vs cycle: seasonality period is **known/fixed**, cycle is **not**

**Unit IV**
- ⬜ Correlation **0** = not related; **±1** = perfectly correlated
- ⬜ "It is a widespread **fallacy** to assume…"
- ⬜ **Direct** = only the IV explains the DV; **spurious** = a third variable affects both; **intervening** = IV acts through a mediator
- ⬜ Row variable → rows; Column variable → columns; **Cell** = intersection; **Marginals** = totals
- ⬜ **4 steps to compute a percent**
- ⬜ Typically percentages are given for the **independent** variables
- ⬜ Elaboration limitations: tedious by hand; not the most precise
- ⬜ Joblib features: disk-caching + lazy re-eval · parallel · fast compressed persistence
- ⬜ 5 batch benefits: Speed/Low cost · Offline · Efficiency · Simplicity · **Improved data quality**
- ⬜ Support/resistance: "the **same price level** can be either, depending on price action"
- ⬜ K-Means for long-term levels; regression + minima-maxima for trend lines

**Unit V**
- ⬜ The **5** relationships: covariate correlated · covariate independent · **spurious** · **mediation** · **moderation**
- ⬜ Mediation = Z on the path (X→Z→Y) · **Moderation** = Z points at the arrow
- ⬜ **5** objectives of multivariate analysis
- ⬜ Dependence (7 techniques) vs Interdependence (4 techniques)
- ⬜ **3** conditions for a causal relationship: correlation · temporal order · theoretical generalization
- ⬜ **7** logical pitfalls (correlation≠cause · effect before cause · reductionism · indiscriminate pluralism · fallacy of identity · fallacy of responsibility · mechanistic cause)
- ⬜ TSA decomposition: trend + seasonal + irregular
- ⬜ **3** simple forecasts: average · moving average · naive
- ⬜ Weak stationarity = same finite mean & variance at all times + autocovariances independent of time
- ⬜ OLS estimators stay **valid**, but SEs and tests become **invalid**
- ⬜ **ARIMA(p, d, q)** = AR lags, differencing order, MA lags
- ⬜ **5** Box–Jenkins steps
- ⬜ Durbin–Watson tests **no first-order autocorrelation**
- ⬜ Data cleaning: **5** quality criteria, **3** phases, **3** treatment options
- ⬜ Mahalanobis tested with **χ²** at **p < .001**

---

## 4. Comparison questions — know these tables cold

| # | Comparison | Where |
|---|---|---|
| 1 | Classical vs EDA vs Bayesian analysis | Unit I §6 |
| 2 | Nominal / ordinal / interval / ratio | Unit I §5.4 |
| 3 | Cases vs variables | Unit III §2 |
| 4 | Scaling vs standardizing | Unit III §6.1 |
| 5 | Bar chart vs pie chart vs histogram | Unit III §4 |
| 6 | `plt.plot()` vs `plt.scatter()` | Unit II §7 |
| 7 | MATLAB-style vs object-oriented interface | Unit II §4 |
| 8 | Direct vs spurious vs intervening | Unit IV §4 |
| 9 | Row % vs column % | Unit IV §4.6 |
| 10 | Dependence vs interdependence techniques | Unit V §4 |
| 11 | Parametric vs non-parametric tests | Unit V §6 |
| 12 | Covariate correlated vs covariate independent | Unit V §2.3–2.4 |
| 13 | Mediation vs moderation | Unit V §2.6–2.7 |
| 14 | Trend vs seasonal vs cycle vs irregular | Unit V §12 |
| 15 | Time-series vs cross-sectional vs pooled data | Unit V §15 |
| 16 | Stock vs flow series | Unit V §10 |
| 17 | `pd.cut()` vs `pd.qcut()` | Unit I §12.11 |
| 18 | `pivot_table()` vs `crosstab()` | Unit I §15.3 |
| 19 | Cross-correlation vs cross-covariance | Unit V §19 |
| 20 | `dropna()` vs `dropna(how='all')` | Unit I §12.4 |

---

## 5. Diagrams to be able to draw

All 47 are indexed in the *Diagrams for Unit N* section of each unit file. The ten to draw from memory:

- ⬜ Data science phases — 8 boxes *(Unit I)*
- ⬜ Classical vs EDA — the swap *(Unit I)*
- ⬜ Stack ↔ unstack *(Unit I)*
- ⬜ Split–apply–combine *(Unit I)*
- ⬜ Five-number summary number line *(Unit III)*
- ⬜ Four-stage income ladder *(Unit III)*
- ⬜ Bivariate table anatomy — row / column / cell / marginal *(Unit IV)*
- ⬜ **The five third-variable relationships** *(Unit V)*
- ⬜ ARIMA components + Box–Jenkins loop *(Unit V)*
- ⬜ Screening → Diagnostic → Treatment *(Unit V)*

---

## 6. Common traps

| Trap | Detail |
|---|---|
| **Pandas 3.0 removed `fillna(method=)`** | Use `.ffill()` / `.bfill()`. Raises `TypeError`. |
| **Pandas 3.0 removed `pd.value_counts`** | Use `series.value_counts()`. Raises `AttributeError`. |
| **Chained assignment silently fails** | `df['a']['b']=v` does **nothing** in pandas 3.0. Use `df.loc['b','a']=v`. *(Note: row first.)* |
| **`.mean()` on mixed frames raises** | Add `numeric_only=True`. |
| **`pivot_table` without `values=` raises** | Name the numeric column explicitly. |
| **Seaborn style names changed** | `'seaborn-whitegrid'` → `'seaborn-v0_8-*'` in matplotlib 3.11. |
| **`plt.axis(aspect='image')` raises** | Use `plt.axis('image')`. |
| **The notes' `plot` beats `scatter` claim didn't reproduce** | Measured `plot` 75.8 ms vs `scatter` 63.2 ms at n=50,000. State the notes' rule for the exam; know it didn't replicate. |
| **Unit IV "resistant lines" means stock support/resistance** | Not a regression resistant line. Flagged in the notes. |
| **Unit III and Unit V both cover time-series components** | Unit III adds smoothing; Unit V adds modeling. Don't double-count. |

---

## 6b. Formula Gap Register — all 19 the PDFs omit

> [!danger] Memorise nothing below from these notes — they are simply absent. This is the complete cross-unit register; each unit file also carries the slice relevant to it.

| Missing formula | Unit | Where the notes fail | Why it matters |
|---|---|---|---|
| **Median**, odd and even $n$ | III | p.6 says "there are two formulas…" then stops | Trivial to learn; certain to appear |
| **Mid spread** (IQR) | III | Listed on p.6 among the ten summaries, never defined | One line of learning |
| **Proportion** | III | Listed on p.6, never defined | One line of learning |
| **Percentile** | III | Listed on p.6; five-number summary uses the names only | Expected for any statistics paper |
| **Quartile / interquartile range** | III | Components named on p.7, no computation | Pairs with mid spread |
| **Variance** (as distinct from SD) | III | p.7 says only "same calculation but stays in squared units" | $s^2 = \text{SD}^2$ |
| **Gini coefficient** | III | p.12 verbal/geometric definition only | Lorenz area ratio is expected |
| **Lorenz curve** construction | III | p.12 is 5 lines of prose | Plot cumulative % population vs cumulative % income |
| **Contingency coefficient** | IV | p.8 names it "Pearson's Coefficient", gives no formula | Paired with chi-square |
| **Chi-square test statistic** | IV | Named at p.3 and p.8; no statistic, no df, no critical values | **Highest-value gap in the subject** |
| **Pearson correlation coefficient $r$** | IV | Referenced qualitatively ("when the coefficient is zero…") | No formula anywhere |
| **Simple linear regression** | IV | Referenced at p.1 as one of "three common ways" | No equation |
| **Multiple regression equation** | V | p.7 is a definition; no equation | Unlike the discriminant equation, no formula is given |
| **Durbin–Watson statistic** | V | p.22 gives 6 steps but no formula | $d = \frac{\sum (e_t - e_{t-1})^2}{\sum e_t^2}$ |
| **Mahalanobis distance** | V | p.26 verbal only | $D^2 = (x-\bar{x})^\top S^{-1}(x-\bar{x})$ |
| **AR / differencing / MA equations** | V | p.22 prose only | Needed to *write* an ARIMA model |
| **Holt–Winters** | V | p.24 one sentence | Level, trend, seasonal components |
| **ACF / PACF definitions** | V | p.23 one bullet | $r_k$, $\phi_{kk}$ |

> The **16 formulas the PDFs do contain** are transcribed with symbol tables and worked interpretation inside each unit file's *Formulas for Unit N* section, and summarised in [[00-Master-Index]].

---

## 7. Final sweep

- ⬜ Read [[01-Syllabus-Coverage-Matrix]] → confirm you've closed the Tier 1 gaps
- ⬜ Read the Formula Gap Register in §6b below → confirm those 19 formulas are covered
- ⬜ Tick the 🔴 Very High items in each unit file's *Questions* section
- ⬜ Redraw the 10 diagrams from memory
- ⬜ Re-run the self-tests in each unit file
- ⬜ Re-read every `> [!note] Correction` — the source is wrong in ~40 places and the fixes are exam-relevant

---

## Last 15 minutes

If you have only fifteen minutes, read these four things and nothing else:

1. **§1 Tier 1 above** — the six formulas the notes never give
2. **The one distinction that is always asked:** Mediation (Z on the path) vs Moderation (Z points at the arrow)
3. **The Formula Gap Register** in §6b below — 19 missing formulas
4. **The 6 ⚠️ GAP questions** — listed in §1 above and in [[01-Syllabus-Coverage-Matrix]]

---

> [!note] Related files
> [[00-Master-Index]] · [[README]] · [[01-Syllabus-Coverage-Matrix]]