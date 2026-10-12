---
title: "UNIT IV — Bivariate Analysis"
unit: 4
subject: "Data Exploration and Visualization (DEV)"
source: "DEV Unit IV BIVARIATE ANALYSIS (1).pdf (16 pages)"
tags: [DEV, data-exploration, bivariate, unit-4, contingency, crosstab]
---

# UNIT IV — Bivariate Analysis

> **Source:** *DEV Unit IV BIVARIATE ANALYSIS (1).pdf* (16 pages).
> All quoted text, tables, definitions, program listings and the Potato Vada/Misal figures come from that PDF only.
> Where this note computes something the PDF never shows (percentages, expected frequencies, a chi-square figure), it is tagged **[ILLUSTRATIVE]** and the missing source content is flagged with a `[!warning] Not sufficiently covered in the provided notes` callout.
> Related: [[Unit-I-Exploratory-Data-Analysis]] (crosstab is introduced there — linked, not repeated), [[Unit-V-Multivariate-and-Time-Series-Analysis]] (three-way tables extend contingency tables).

---

## 1. Introduction & scope

The unit header lists the exact scope (Unit IV, p.1):

> Relationships between Two Variables — Percentage Tables — Analyzing Contingency Tables, Handling Several Batches — Scatterplots and Resistant Lines – Transformations.

Five ideas, in order:

| § | Topic | One-line purpose |
|---|-------|------------------|
| 4.1 | Relationship between two variables | What "bivariate" means, the three common techniques, correlation ≠ causality |
| 4.2 | Percentage tables | Cross-tabulation anatomy, percentages, direct/spurious/intervening relationships |
| 4.3 | Analyzing contingency tables | Tally counts between categorical variables; contingency coefficient |
| 4.4 | Handling several batches | Memory optimisation, chunking, lazy evaluation, Joblib |
| 4.5 | Scatter plots and resistant lines | Visual bivariate association; support/resistance levels |
| 4.6 | Transformations | Reshaping data; `pandas.DataFrame` and `.transform()` |

```mermaid
flowchart TD
    A["Raw dataset<br/>two variables in view"] --> B{"What kind of<br/>attributes?"}
    B -->|"both categorical"| C["Cross-tabulation<br/>crosstab / pivot"]
    B -->|"both numerical"| D["Scatter plot<br/>correlation coefficient<br/>simple linear regression"]
    B -->|"one categorical<br/>one numerical"| E["Box / violin / swarm<br/>by category"]
    C --> F["Percentage table<br/>row % or column %"]
    F --> G{"Association?"}
    G -->|"visual only"| H["Contingency coefficient"]
    G -->|"formal"| I["Chi-square test<br/>of independence"]
    D --> J["Read the trend<br/>from the plot"]
    E --> K["Compare distributions<br/>across categories"]
```

---

## 2. Relationships Between Two Variables

### 2.1 Definition

Unit IV, p.1:

> "The term bivariate analysis refers to the analysis of two variables. It is a methodical statistical technique applied to a pair of variables (features/attributes) of data to determine the empirical relationship between them. In other words, it is meant to determine any concurrent relations (usually over and above a simple correlation analysis)."

Two framings given in the notes:

- **Descriptive:** "Bivariate analysis is performed to find the relationship between each variable in the dataset and the target variable of interest (or) using 2 variables and finding the relationship between them. For example, Box plot, Violin plot."
- **Geometric:** "Bivariate analysis can be thought of as simple as creating a scatter plot by plotting one variable against another on a Cartesian plane (think X and Y axis)… If the data seems to fit a line or curve then there is a relationship or correlation between the two variables." The worked intuition is *caloric intake versus weight*.

Note the word **empirical**: the notes are careful to say the relationship is *observed*, not proved.

### 2.2 The three common ways

Unit IV, p.1 lists exactly three:

| # | Technique | What the notes say it gives you | Output artefact |
|---|-----------|--------------------------------|-----------------|
| 1 | **Scatter plots** | "an idea of the patterns that can be formed using the two variables" | visual pattern |
| 2 | **Correlation coefficients** | "helps to know if the data in question are related" — 0 ⇒ not related; +1 or −1 ⇒ perfectly correlated | single scalar in $[-1, +1]$ |
| 3 | **Simple linear regression** | "uses a wide range of tools to determine how the data post could be related. The post may follow an exponential curve." Gives the equation, "and it also helps to find the correlation coefficient." | line/curve equation |

The notes describe regression as *curve-capable*, not merely straight-line: "The post may follow an exponential curve."

### 2.3 Correlation vs Causality

This is a required syllabus comparison. The source's key sentence (Unit IV, p.1):

> "It is a widespread fallacy to assume that if one variable is observed to vary with a change in values of another empirically, then either of them is 'causing' the other to change or leading the other variable to change."

| Aspect | Correlation | Causality |
|--------|-------------|-----------|
| What it is | A measured strength of co-variation between two variables | A claim that a change in one variable *produces* a change in the other |
| Direction | Symmetric — correlation(X, Y) = correlation(Y, X) | Asymmetric — a causal claim names a cause and an effect |
| What it needs | Two variables and the data on both | A mechanism, plus control of confounders, plus a temporal ordering |
| Status per the notes | Legitimate output of bivariate analysis | "A widespread fallacy" to assume it from co-variation alone |
| Failure mode the notes warn about | — | X may be "an indicator and not the actual driver" |

In the supervised-learning framing, the notes write (Unit IV, p.1):

> "In the context of supervised learning, it can help determine the essential predictors when the bivariate analysis is done keeping one of the variables as the dependent variable (Y) and the other ones as independent variables (X₁, X₂, … and so on) hence plot all (Y, X) pairs. So essentially, it is a way of **feature selection and feature prioritization**."

And the crucial qualifier:

> "In bivariate analysis, it might be observed that one variable (especially the X) is causing Y to change. Still, in actuality, it might just be an indicator and not the actual driver."

> [!note] Two transcription artefacts in this paragraph
> The PDF renders the subscripts as `X,, X,,` and the pair as `all Y, X, pairs` — the subscripts and the parentheses were lost in extraction. Reconstructed above as $X_1, X_2, \dots$ and all $(Y, X)$ pairs. This is a faithful repair of clearly-lost characters, not an addition.

---

## 3. Types of variables and bivariate analysis

Unit IV, p.2 sets up the split. Quote first:

> "The, variables may be ordinal, categorical or numeric."
> "In case the dependent attribute is ordinal then the ordered probit or the ordered logit is used."

and then:

> "Further, there are two types of variables in data — Categorical and continuous (numerical). Therefore, for bivariate analysis, there are 3 possible combinations for analysis that could be carried out namely, categorical and categorical, categorical and continuous, continuous and continuous."

> [!note] Dependent/independent confusion in the source (p.2)
> The paragraph beginning "The type of bivariate analysis is dependent on the kind of attributes…" says *"The **independent** variable is categorical like a brand of a pencil. In this case, probe it regression or log it regression is used"* — then the very next bullet assigns the model on the basis of the **dependent** attribute being ordinal ("ordered probit or the ordered logit"). The source also carries the garbled phrase "probe it regression or log it regression" (almost certainly *probit regression* / *logit regression*).
> Preserved as-is above. Read as a study aid: the real lesson is **the model choice follows the scale of the *dependent/response* variable**, not the independent one — but the notes themselves do not state it that cleanly.

### 3.1 The three kinds of bivariate data

| Kind | Source definition (p.2) | Realistic example from the notes | Tools named in the notes |
|------|--------------------------|-----------------------------------|--------------------------|
| **Numerical & Numerical** | "both the variables of the bivariate data which includes the dependent and the independent variable have a numerical value" | caloric intake vs weight; exam hours vs score | scatter plot, correlation coefficient, simple linear regression; **pair plot / pair grid** (seaborn) for many features |
| **Categorical & Categorical** | "When both the variables in the bivariate data are in the static form…" | credit-card fraud vs at-hometown / away / out-of-country; **age vs gender counts** | **crosstabs (heatmaps)**, **pivots** (Excel-like) |
| **Numerical & Categorical** | "one of the variables is numerical and the other is categorical… One of the variables will be dependent and the other is independent. The variables are denoted by X and Y." | how **age varies in each segment**; how **income and expenses of a household vary by loan re-payment status** | **box plot, violin plot, swarm plot** |

Details worth memorising from p.2:

- For categorical–categorical, "the visualization / summary shows the count or some mathematical or logical aggregation of a 3rd variable / metric like revenue or cost."
- **Crosstabs:** "used to count between categories or get summaries between two categories. Pandas library has this functionality."
- **Pivots:** "Another useful functionality that can be applied to Pandas data frames to get Excel like Pivot tables. This can work for 2+ categorical variables when placed in the proper hierarchy."
- For numerical–categorical, three plot families are named: *categorical plot for aggregates* (e.g. total revenue for each month), *plots for distribution* (range and statistics across categories), and the concrete trio **box, violin, swarm**.
- For numerical–numerical with 30–70+ features: "there might not be sufficient time to run each pair of variables through bivariate analysis one by one. One could use the pair plot or pair grid from the seaborn library… It makes a grid where each cell is a bivariate graph and Pair grid also allows customizations."

### 3.2 Choosing the technique

```mermaid
flowchart TD
    S["Pick the two variables"] --> T1{"Both categorical?"}
    T1 -->|yes| U1["pd.crosstab / pivot<br/>heatmap"]
    T1 -->|no| T2{"Both numerical?"}
    T2 -->|yes| T3{"Few variables?"}
    T2 -->|no| U2["box / violin / swarm<br/>numerical grouped by category"]
    T3 -->|yes| U3["scatter plot + corr<br/>+ simple linear regression"]
    T3 -->|no, 30-70+| U4["seaborn pairplot / pairgrid<br/>grid of bivariate cells"]
```

---

## 4. Percentage Tables

### 4.1 What a bivariate table is

Unit IV, p.3:

> "A bivariate table addresses the joint distribution of two variables. Bivariate table is a table that illustrates the relationship between two variables by displaying the distribution of one variable across the categories of a second variable."

> "Cross-tabulation is a technique used to explore the relationship between two variables that have been organized in a table."

### 4.2 Anatomy

Every term is defined on p.3. Placement convention: **independent variable in the columns, dependent variable in the rows.**

| Term | Definition (source wording) |
|------|----------------------------|
| **Column variable** | "a variable whose categories comprise the columns of a bivariate table" |
| **Row variable** | "a variable whose categories comprise the rows of a bivariate table" |
| **Cell** | "the intersection of a row and a column in a bivariate table" |
| **Marginals** | "the row and column totals in a bivariate table" |

```mermaid
flowchart TB
    subgraph T["BIVARIATE TABLE ANATOMY"]
        direction TB
        H1["Row variable<br/>e.g. Drink (Curd / Coke)"] --- C1["Potato Vada<br/>COLUMN 1"]
        H1 --- C2["Misal<br/>COLUMN 2"]
        H1 --- CM["MARGINAL<br/>column totals"]
        C1 --- CELL1["CELL<br/>40"]
        C2 --- CELL2["CELL<br/>85"]
        CM --- GM["GRAND TOTAL"]
    end
    style CELL1 fill:#ffe08a
    style CELL2 fill:#ffe08a
    style CM fill:#cde8cd
    style GM fill:#f4b6b6
```

Reading it: rows are the **row variable**, columns are the **column variable**, the four inner intersections are **cells**, and the outer strips are the **marginals**. Grand total = sum of all cells.

### 4.3 Association inside a bivariate table

Three routes named on p.3:

1. "calculate percentages within the categories of the independent variable", or
2. "compare percentages across the categories of the independent variable", or
3. "perform a Chi Square test of Independence [which] formally determines the statistical significance."

> [!warning] Not sufficiently covered in the provided notes
> p.3 says one can *"perform a Chi Square test of Independence"* and "formally determines the statistical significance" — and that is the entire treatment. **There is NO test statistic, NO formula, NO critical value, NO decision rule, and NO degrees-of-freedom rule anywhere in Unit IV.** The syllabus names the chi-square test; the PDF supplies one noun phrase and nothing else. Do not expect to be able to derive a χ² procedure from these notes.

### 4.4 The common percent

Unit IV, p.3:

> "One can use a percent with any kind of data : Nominal, ordinal, interval and ratio. A percent is a standardized measure. Percent means 'per 100 cases.' Because the percent is standardized one can compare results from different population bases that have different sizes or total case-bases."

Example given: comparing "the percentage of home computer ownership among people with living in villages, urban areas and metro cities."

### 4.5 The four steps of computing a percent

| Step | Source instruction (p.3) |
|------|---------------------------|
| 1 | "isolate the case base of interest" |
| 2 | "identify the category of interest" |
| 3 | "locate the number of cases in the category of interest ONLY for the group" |
| 4 | "take the frequency in category of interest and divide that frequency by the total number of cases in my case-base of interest" |

$$
\text{Percent} \;=\; \frac{n_{\text{category of interest}}}{\;n_{\text{case base}}\;} \times 100
$$

> [!warning] Not sufficiently covered in the provided notes
> The 4-step recipe is stated as an abstract recipe, and both bases are named — "Column percentages — Column totals as base" and "Row percentages — Row totals as base" — but **no worked numeric example exists in the PDF for either basis.** Step 3's emphasis on "ONLY for the group" is precisely what distinguishes row % from column %, and the notes never demonstrate the distinction numerically. Any numbers below in this section are **[ILLUSTRATIVE]**, computed by this note from the source's own Potato Vada table.

The source also notes the convention: "Typically percentages are provided for the independent variables."

### 4.6 Row percentages vs Column percentages

| | Column percentages | Row percentages |
|---|---|---|
| Base (source wording) | "Column totals as base" | "Row totals as base" |
| Formula | $\dfrac{n_{ij}}{n_{\cdot j}} \times 100$ | $\dfrac{n_{ij}}{n_{i\cdot}} \times 100$ |
| Question answered | "Of everyone in *this column category*, what % falls in *this row category*?" | "Of everyone in *this row category*, what % falls in *this column category*?" |
| Independent variable | in the columns — so column % describes the **independent** variable's categories | in the rows — describes the row variable |
| Consistency rule | every column sums to 100% | every row sums to 100% |
| Used when | you want to compare the dependent variable *within* each independent category | you want to compare the independent variable's share *within* each dependent category |

Since the notes state "The independent variable usually goes in the columns, while the dependent variable goes in the rows", **column percentages are the default that matches the source's stated placement convention.**

```mermaid
flowchart LR
    subgraph A["PERCENTAGE-TABLE STRUCTURE"]
        direction LR
        L1["Same counts"] --> L2["Divide by<br/>COLUMN totals<br/>→ column %<br/>each column = 100"]
        L1 --> L3["Divide by<br/>ROW totals<br/>→ row %<br/>each row = 100"]
        L1 --> L4["Divide by<br/>GRAND total<br/>→ overall %"]
    end
```

### 4.7 Direct vs Spurious vs Intervening relationships

Unit IV, p.3: "Bivariate relationships come in several different flavors."

| Type | Source definition | Mechanism | Sketch |
|------|-------------------|-----------|--------|
| **Direct** | "When the variation in the dependent variable can be attributed **only** to the independent variable" | X → Y | X → Y |
| **Spurious** | "When a **third variable** affects both the independent and dependent variables" | Z → X and Z → Y, but X–Y look linked | Z → X ⇄ Y (confounding) |
| **Intervening** | "When the independent variable affects the dependent variable **only by way of a mediating variable** (sort of like a chain reaction)" | X → M → Y, X ⊣̸ Y directly | X → M → Y |

Spurious and intervening are the *trap cases*: in both, the raw X–Y association is not the whole story, and in both cases **a third variable explains it** — exogenously (spurious) or as a mechanism (intervening).

### 4.8 Elaboration and its limitations

Unit IV, p.4:

> "Elaboration is a process designed to further explore bivariate relationships by introducing additional variables called **control variables**."

Elaboration is therefore the practical answer to §4.7: if a relationship might be spurious or mediated, control for the suspect variable by making it the *row* variable and examining the X–Y association inside each of its categories (that is, stratify).

Limitations (p.4):

> "First, it tends to be a little bit tedious, especially if done by hand. Second, it's not the most precise form of analysis. Elaboration allows comparing the distribution of one variable across the categories of another, but there are other measures of association that do a better job of quantifying the relationship between two variables."

| Limitation | Source wording | Practical consequence |
|------------|-----------------|----------------------|
| Tedious | "tedious, especially if done by hand" | automate with `groupby` / `crosstab` |
| Not most precise | "it's not the most precise form of analysis" | prefer a formal association measure (contingency coefficient, χ²) |
| Descriptive only | "comparing the distribution of one variable across the categories of another" | a measured association measure "do[es] a better job of quantifying" the relationship |

---

## 5. Python `pandas.crosstab()`

Unit IV, p.5:

> "The crosstab function is used to compute a simple cross-tabulation of two (or more) factors. By default computes a frequency table of the factors unless an array of values and an aggregation function are passed."

Syntax: `pandas.crosstab(parameters)`

### 5.1 Parameter reference

| Parameter | Source description (p.5) |
|-----------|----------------------------|
| `index` | "array-like, Series or list of arrays/Series — Values to group by in the rows." |
| `columns` | "array-like, Series or list of arrays/Series — Values to group by in the columns." |
| `values` | "array-like, optional — Array of values to aggregate according to the factors. Requires `aggfunc` be specified." |
| `rownames` | "sequence, default None — If passed, must match a number of row arrays passed." |
| `colnames` | "sequence, default None — If passed, must match a number of column arrays passed." |
| `aggfunc` | "function, optional — If specified, requires 'values' be specified as well." |
| `margins` | "bool, default False — Add row/column margins (subtotals)." |
| `margin name` | "str, default 'All' — Name of the row/column that will contain the totals when margins is True." |
| `dropna` | "bool, default True — Do not include columns whose entries are all NaN." |
| `normalize` | "bool, {'all', 'index', 'columns'} or {0, 1}, default False — Normalize by dividing all values by the sum of values." |

> [!note] Correction — `margin name` is a transcription slip; the real parameter is `margins_name`
> p.5 lists the parameter as **`margin name`** and repeats it as **`margin_name`**. The actual pandas keyword is **`margins_name`** (note the plural), and it is verified against the live signature:
>
> ```python
> print(inspect.signature(pd.crosstab))
> # (index, columns, values=None, rownames=None, colnames=None, aggfunc=None,
> #  margins: 'bool' = False, margins_name: 'Hashable' = 'All',
> #  dropna: 'bool' = True, normalize: "bool | Literal[0, 1, 'all', 'index', 'columns']" = False) -> 'DataFrame'
> ```
> (pandas 3.0.6, executed.) Writing `margin_name=` raises a `TypeError: crosstab() got an unexpected keyword argument`. Use `margins_name=`.

`normalize` deserves a decode, since it is the direct code equivalent of §4.6:

| `normalize=` | Divides by | Equivalent percentage table |
|---|---|---|
| `False` (default) | nothing — raw counts | the frequency table |
| `'index'` | row totals | **row percentages** |
| `'columns'` | column totals | **column percentages** |
| `'all'` | grand total | overall percentage of $N$ |
| `True` | grand total | same as `'all'` |

### 5.2 Example program 1 — build a cross table

**Aim** — Build a cross-tabulation of two categorical columns read from a CSV file.
**Concept** — `pd.crosstab(df.<col1>, df.<col2>)` counts how many rows carry each combination.
**Syntax** — `crosstb = pd.crosstab(df.Nationality, df.Handedness)`
**Program** — as given on p.5 (the file `Data.csv` is *not* supplied in the PDF; the two rows of data needed to make it runnable are shown after it, clearly marked as added by this note).

```python
# importing the pandas library
import pandas as pd

# Reading the csv file and storing it in a variable
df = pd.read_csv('Data.csv')

# Crosstab function is called
# 2 parameters are passed
# The table is stored in a variable
crosstb = pd.crosstab(df.Nationality, df.Handedness)
```

> [!note] Correction — stand-in data so the listing actually runs
> `Data.csv` is not part of the PDF (p.5 shows only the code, and even the "Output:" figure did not survive extraction). To run and to produce real output, this note builds the same two columns inline:

```python
import pandas as pd

df = pd.DataFrame({
    'Nationality': ['Indian'] * 5 + ['American'] * 5,
    'Handedness':  ['Left', 'Right', 'Left', 'Right', 'Right',
                    'Left', 'Right', 'Left', 'Right', 'Left'],
})

crosstb = pd.crosstab(df.Nationality, df.Handedness)
crosstb
```

**Output** (real, pandas 3.0.6):

```
Handedness   Left  Right
Nationality
American        3      2
Indian          2      3
```

**Explanation** — Each cell counts rows where a `Nationality` value and a `Handedness` value co-occur. Column labels are the unique values of `df.Handedness`; row labels the unique values of `df.Nationality`. Every cell is an integer count; `margins=False` by default so no totals are added.
**Interpretation** — Within this tiny stand-in the two distributions are near-mirror images, so there is no visible association between nationality and handedness. With only 5 people per nationality, nothing could be concluded anyway — which is the honest reading.
**Parameters** — only `index` and `columns` were used; the other eight defaults apply.
**Applications** — category-vs-category counts, heatmap inputs, quick association screening before a formal test.

### 5.3 Example program 2 — cross table plus bar chart

**Aim** — Turn the same cross table into a grouped bar chart.
**Concept** — pandas `DataFrame`s expose a `.plot` accessor; `.plot.bar(rot=0)` draws one bar group per row category, so `rot=0` keeps the tick labels horizontal.
**Syntax** — `barplot = crosstb.plot.bar(rot=0)`

**Program** — p.5 gives only these lines:

```python
# importing the pandas library
import pandas as pd

# Reading the csv file and storing it in a variable
df = pd.read_csv('Data.csv')

# Creating crosstab
crosstb = pd.crosstab(df.Nationality, df.Handedness)

# Creating barplot
barplot = crosstb.plot.bar(rot=0)
```

Runnable form with the same stand-in data (and the headless switch so it works on a server):

```python
import matplotlib
matplotlib.use('Agg')          # headless rendering; no effect in a notebook
import pandas as pd
import matplotlib.pyplot as plt

df = pd.DataFrame({
    'Nationality': ['Indian'] * 5 + ['American'] * 5,
    'Handedness':  ['Left', 'Right', 'Left', 'Right', 'Right',
                    'Left', 'Right', 'Left', 'Right', 'Left'],
})

crosstb = pd.crosstab(df.Nationality, df.Handedness)

barplot = crosstb.plot.bar(rot=0)
plt.ylabel('Count')
plt.tight_layout()
```

**Output** — the figure itself is the output; the call returns a `matplotlib.axes._axes.Axes` object. Verified on pandas 3.0.6 / matplotlib 3.11.2 with a headless save:

```
<class 'matplotlib.axes._axes.Axes'>
PNG written successfully (13401 bytes)
```

**Explanation** — `.plot.bar()` treats each *row label* of the crosstab as a bar group and each *column* as a bar within the group. `rot=0` rotates the x tick labels by 0° so long category names stay readable.
**Interpretation** — A grouped bar chart makes the comparison across a category immediate in a way raw counts do not; equal bar heights ⇒ no association, systematically different heights ⇒ the two variables track each other.
**Parameters** — `rot` is a `matplotlib` keyword, not a `crosstab` one.
**Applications** — report-ready category comparisons; the shape you would hand to a heatmap.

### 5.4 Example program 3 — build a DataFrame then cross-tabulate it

**Aim** — Construct a tidy DataFrame from a dict of lists and cross-tabulate two of its columns.
**Concept** — `pd.DataFrame(dict, columns=[...])` fixes the column order and selects keys.
**Syntax** — `df = pd.DataFrame(d, columns=['Name','Exam','Subject','Result'])`

> [!note] Correction — the `d` literal had to be reassembled
> On p.7 the `d = {...}` literal is broken across page/line boundaries so that the four lists are each cut in half and the closing braces fall on separate lines. The lists are identical and simply concatenated below; all 12 values per key are preserved in source order.

```python
import pandas as pd
import numpy as np

#Create a DataFrame
d={
  'Name':['Alisa','Bobby','Cathrine','Alisa','Bobby','Cathrine',
          'Alisa','Bobby','Cathrine','Alisa','Bobby','Cathrine'],

  'Exam':['Semester 1','Semester 1','Semester 1','Semester 1','Semester 1','Semester 1',
          'Semester 2','Semester 2','Semester 2','Semester 2','Semester 2','Semester 2'],

  'Subject':['Mathematics','Mathematics','Mathematics','Science','Science','Science',
             'Mathematics','Mathematics','Mathematics','Science','Science','Science'],

  'Result':['Pass','Pass','Fail','Pass','Fail','Pass','Pass','Fail','Fail','Pass','Pass','Fail']}

df = pd.DataFrame(d,columns=['Name','Exam','Subject','Result'])
df
```

**Output** (real, pandas 3.0.6):

```
        Name        Exam      Subject Result
0      Alisa  Semester 1  Mathematics   Pass
1      Bobby  Semester 1  Mathematics   Pass
2  Cathrine  Semester 1  Mathematics   Fail
3      Alisa  Semester 1      Science   Pass
4      Bobby  Semester 1      Science   Fail
5  Cathrine  Semester 1      Science   Pass
6      Alisa  Semester 2  Mathematics   Pass
7      Bobby  Semester 2  Mathematics   Fail
8  Cathrine  Semester 2  Mathematics   Fail
9      Alisa  Semester 2      Science   Pass
10     Bobby  Semester 2      Science   Pass
11  Cathrine  Semester 2      Science   Fail
```

The p.7 listing stops at displaying `df`. The natural next step — and the one §4.6 needs — is to cross-tabulate two of these columns. Verified run:

```python
pd.crosstab(df.Subject, df.Result, margins=True, margins_name='All')
```

**Output** (real):

```
Result       Fail  Pass  All
Subject
Mathematics     3     3    6
Science         2     4    6
All             5     7   12
```

**Explanation** — `margins=True` adds the subtotal row and column; `margins_name='All'` renames them from the default `All` (here unchanged) — use it whenever the natural default would collide with a real category name.
**Interpretation** — Science students pass 4 of 6 (66.7%), Mathematics students 3 of 6 (50.0%). The gap exists but with 12 observations it is a difference of two people; this table *suggests*, it does not establish, an association.
**Parameters** — `margins`, `margins_name` from §5.1.
**Applications** — pass-rate breakdowns by subject, term, cohort, or any categorical outcome cross-classified against a categorical driver.

---

## 6. Analyzing Contingency Tables

### 6.1 Definition

Unit IV, p.8, verbatim:

> "Contingency table is the techniques for exploring two or even more variables. It is basically a tally of counts between two or more categorical variables."

> "A contingency table depicts the distribution of one variable in rows and another variable in columns. It is used to study the correlation between the two variables. It is a multiway table which describes a dataset in which each observation belongs to one category for each of several variables… Contingency tables are also called **crosstabs** or **two-way tables**, used in statistics to summarize the relationship between several categorical variables."

> [!warning] Not sufficiently covered in the provided notes
> §4.3 of the syllabus asks you to *analyze* contingency tables. The PDF gives the **definition only** — there is no analysis procedure, no step sequence, no worked guidance for reading a table, and no result interpretation beyond the two sentences above. The only analytical statistic named at all is the contingency coefficient (whose formula is also absent — see §6.4).

p.9 adds why they are popular:

> "Contingency tables are a quite popular method during EDA as they show relationship between two categorical fields. They are often used to see the distribution of a categorical field with respect to the class label in classification tasks. They are also used in statistical tests like chi-squared test which test for the association between two categorical variables."

### 6.2 The worked example from p.8

Unit IV, p.8 supplies the only complete numerical table in the whole unit:

> "suppose that there is data of 200 people whether they prefer Potato Vada or Misal and whether they prefer Curd or Coke. This data can be assembled into a contingency table, which might look like:"

```
                        Potato Vada       Misal
Curd                        40              85
Coke                        50              25
```

with the totals recoverable from the given figures:

| Drink ↓ / Snack → | Potato Vada | Misal | **Row total** |
|---|---|---|---|
| **Curd** | 40 | 85 | **125** |
| **Coke** | 50 | 25 | **75** |
| **Column total** | **90** | **110** | **200** |

- Column totals: $40 + 50 = 90$; $85 + 25 = 110\%$; grand total $90 + 110 = 200$. ✔
- Row totals: $40 + 85 = 125$; $50 + 25 = 75\%$; $125 + 75 = 200$. ✔

Both sets of marginals close on 200, which confirms the internal consistency of the source table.

```mermaid
flowchart TB
    subgraph CT["CONTINGENCY TABLE — 200 people (Unit IV, p.8)"]
        direction TB
        R[""] --> C1["90<br/>Potato Vada"]
        R --> C2["110<br/>Misal"]
        R --> C3["200<br/>GRAND"]
        A["Curd<br/>125"] --> D1["40"]
        A --> D2["85"]
        A --> D3["125"]
        B["Coke<br/>75"] --> E1["50"]
        B --> E2["25"]
        B --> E3["75"]
        C3 --> D3
        C3 --> E3
    end
    style D1 fill:#ffe08a
    style D2 fill:#ffe08a
    style E1 fill:#ffe08a
    style E2 fill:#ffe08a
    style C3 fill:#f4b6b6
    style D3 fill:#cde8cd
    style E3 fill:#cde8cd
```

### 6.3 Percentages and marginal proportions

Source statement (p.8):

> "When determining whether two variables are associated, it can be helpful to look at a contingency table of **proportions**. Contingency tables are often given in frequencies and can be converted to proportions by dividing each frequency by the total number of observations."

p.9 on marginal proportions:

> "A marginal proportion in a contingency table is the proportion of observations in a single category of one variable. If given a contingency table of proportions, the marginal proportion can be calculated by taking the row and column sums. If given a contingency table of frequencies, the marginal proportion can be calculated by dividing the row or column sum by the total number of observations."

Formally, for a table of frequencies $(n_{ij})$:

$$
\text{marginal proportion of row } i = \frac{n_{i\cdot}}{N}, \qquad
\text{marginal proportion of column } j = \frac{n_{\cdot j}}{N}
$$

> [!warning] Not sufficiently covered in the provided notes
> Marginal proportions are **defined** in the two sentences quoted above and that is all. **The PDF contains no worked numbers** for any marginal proportion. The values in the next block are **[ILLUSTRATIVE]** — computed by this note from the source's own frequencies using the source's own formula.

**[ILLUSTRATIVE]** — rebuilding the table in pandas and taking both percentage bases:

```python
import pandas as pd

# One row = one person (200 rows), so crosstab's row counts give the source frequencies
V = pd.DataFrame({
    'Drink': ['Curd'] * 125 + ['Coke'] * 75,
    'Snack': ['Potato Vada'] * 40 + ['Misal'] * 85
             + ['Potato Vada'] * 50 + ['Misal'] * 25,
})

# raw frequencies + marginals
pd.crosstab(V.Drink, V.Snack, margins=True, margins_name='Total')
```

Output (real, pandas 3.0.6):

```
Snack  Misal  Potato Vada  Total
Drink
Coke      25           50     75
Curd      85           40    125
Total    110           90    200
```

```python
# COLUMN percentages  -> every column sums to 100%
(pd.crosstab(V.Drink, V.Snack, normalize='columns') * 100).round(1)

# ROW percentages     -> every row sums to 100%
(pd.crosstab(V.Drink, V.Snack, normalize='index') * 100).round(1)
```

Output (real):

```
--- column % ---              --- row % ---
Snack  Misal  Potato Vada      Snack  Misal  Potato Vada
Drink                         Drink
Coke    22.7         55.6      Coke    33.3         66.7
Curd    77.3         44.4      Curd    68.0         32.0
```

The arithmetic, by hand:

| Basis | Cell | Calculation | Result |
|---|---|---|---|
| Column % | Curd ∩ Potato Vada | $40 / 90 \times 100$ | 44.4% |
| Column % | Coke ∩ Potato Vada | $50 / 90 \times 100$ | 55.6% |
| Column % | Curd ∩ Misal | $85 / 110 \times 100$ | 77.3% |
| Column % | Coke ∩ Misal | $25 / 110 \times 100$ | 22.7% |
| Row % | Curd ∩ Potato Vada | $40 / 125 \times 100$ | 32.0% |
| Row % | Curd ∩ Misal | $85 / 125 \times 100$ | 68.0% |
| Row % | Coke ∩ Potato Vada | $50 / 75 \times 100$ | 66.7% |
| Row % | Coke ∩ Misal | $25 / 75 \times 100$ | 33.3% |

Marginal proportions **[ILLUSTRATIVE]**:

| Marginal | Count | Proportion (÷ 200) |
|---|---|---|
| Curd | 125 | 0.625 |
| Coke | 75 | 0.375 |
| Potato Vada | 90 | 0.450 |
| Misal | 110 | 0.550 |

Marginal proportions in code (real run):

```python
ctf = pd.crosstab(V.Drink, V.Snack, margins=True, margins_name='Total')
row_marg = (ctf['Total'] / ctf.loc['Total', 'Total']).drop('Total')
col_marg = (ctf.loc['Total'] / ctf.loc['Total', 'Total']).drop('Total')
print(row_marg.round(3).to_dict(), col_marg.round(3).to_dict())
```

```
{'Coke': 0.375, 'Curd': 0.625} {'Misal': 0.55, 'Potato Vada': 0.45}
```

**[ILLUSTRATIVE] Interpretation** — On column percentages, 55.6% of Potato Vada drinkers drank Coke but only 22.7% of Misal eaters did; the association runs in opposite directions on the two snacks and is substantial in size. This is *exactly* the kind of pattern a percentage table is designed to expose and raw counts obscure — the counts (40 vs 50) look similar only because the two columns have different bases.

### 6.4 The contingency coefficient

Source statement (p.8), in full:

> "The contingency coefficient is a coefficient of association which tells whether two variables or datasets are independent or dependent of each other, **also known as Pearson's Coefficient**."

> [!warning] Not sufficiently covered in the provided notes
> The contingency coefficient is given as a **two-line verbal definition with no formula at all**. There is no expression, no symbol, no range statement, no worked evaluation. Everything else in §4.3 is equally absent.
>
> The definition also does not tell you *how* the coefficient is computed from the table — which is the only hard part of the topic. Without a formula you cannot compute it, so this note does not attempt to supply one as though it came from the PDF.

> [!note] Source accuracy — "also known as Pearson's Coefficient" is questionable
> The identification is preserved above because it is in the PDF, but it should not be repeated in an exam answer. **Pearson's chi-square and the contingency coefficient are different statistics**, not two names for one thing: Pearson's $\chi^2$ is the test statistic that the chi-squared *test* compares against a critical value; the contingency coefficient $C$ is a bounded association *measure* derived from it. Calling $C$ "Pearson's coefficient" conflates the measure with the test.
>
> As worked on p.8, the formula is **absent**; the source asserts the identity without supporting it.

### 6.5 The chi-square test

> [!warning] Not sufficiently covered in the provided notes
> This is the loudest gap in the unit. The syllabus names a chi-square test, and the PDF refers to it **twice** — p.3: "can perform a Chi Square test of Independence formally determines the statistical significance"; p.9: "They are also used in statistical tests like chi-squared test which test for the association between two categorical variables."
>
> **What is entirely absent, anywhere in Unit IV:**
> - the expected-frequency formula $E_{ij} = \dfrac{(\text{row total})(\text{column total})}{N}$
> - the test statistic $\chi^2 = \sum \dfrac{(O - E)^2}{E}$
> - the degrees-of-freedom rule $df = (r-1)(c-1)$
> - any critical value or significance threshold
> - any decision rule ("reject / fail to reject independence")
> - any code calling a chi-square routine
>
> None of this is in the PDF. If an exam asks you to *perform* a chi-square test of independence, these notes cannot support the answer.

**[ILLUSTRATIVE]** — because the procedure above is missing, this note shows one *possible* route to a χ² figure so the concept is not vacuous. **This is not the source's method and must not be cited as such.** Expected counts under independence, computed from the source's own marginals:

```python
import numpy as np

T = 200                                   # grand total
rowt = {'Curd': 125, 'Coke': 75}         # row marginals  (from p.8)
colt = {'Potato Vada': 90, 'Misal': 110} # column marginals (from p.8)
obs = {('Curd', 'Potato Vada'): 40, ('Curd', 'Misal'): 85,
       ('Coke', 'Potato Vada'): 50, ('Coke', 'Misal'): 25}

chi2 = 0.0
for r, rt in rowt.items():
    for c, cs in colt.items():
        e = rt * cs / T
        contrib = (obs[(r, c)] - e) ** 2 / e
        chi2 += contrib
        print(f"{r:5s} {c:12s} obs={obs[(r,c)]:3d} exp={e:6.2f} contrib={contrib:.4f}")

print("chi2 =", round(chi2, 4), " df = (2-1)*(2-1) = 1")
print("contingency coefficient C =", round(np.sqrt(chi2 / (chi2 + T)), 4))
```

Output (real):

```
Curd  Potato Vada obs= 40 exp= 56.25 contrib=4.6944
Curd  Misal        obs= 85 exp= 68.75 contrib=3.8409
Coke  Potato Vada obs= 50 exp= 33.75 contrib=7.8241
Coke  Misal        obs= 25 exp= 41.25 contrib=6.4015
chi2 = 22.7609  df = (2-1)*(2-1) = 1
contingency coefficient C = 0.3197
```

Hand-check of one cell: $E = \frac{125 \times 90}{200} = 56.25$, contribution $\frac{(40 - 56.25)^2}{56.25} = \frac{264.06}{56.25} = 4.694$. The four contributions sum to $22.76$.

> [!note] Correction — scipy could not be used to cross-check
> `scipy` is **not installed** in the verification environment (`ModuleNotFoundError: No module named 'scipy'`), so `sci.stats.chi2_contingency` could not be run as an independent confirmation of $22.7609$. The figure above comes from the explicit loop shown, whose arithmetic is fully visible and checkable by hand. No p-value is reported because no test-and-critical-value procedure exists in the source.

Note also what is *not* concluded: without a critical value you cannot say "significant". All the percentage analysis legitimately supports is **"the two preferences are associated, and the association is not small."**

### 6.6 Example program 4 — building a contingency table in Python

> [!note] Correction — the example programs use a *different* dataset
> The **Potato Vada/Misal** table (p.8) and the **Order/Product/Country** frame (p.9) are unrelated datasets. Do not present them as one example. This section uses Example program 4's data; §6.2–§6.5 used the Potato Vada data.

**Aim** — Build a three-column order log and cross-tabulate `Country` against `Product`.
**Concept** — `pd.DataFrame({...})` from lists of equal length; `crosstab` with `margins` gives the contingency table with its marginals.
**Syntax** — `pd.crosstab(df.Country, df.Product, margins=True, margins_name='Total')`

**Program** — p.9, with the wrapped list literals reassembled into single valid Python lists:

```python
import pandas as pd

#create data
df = pd.DataFrame({'Order': [1, 2, 3, 4, 5, 6, 7, 8, 9, 10,
                             11, 12, 13, 14, 15, 16, 17, 18, 19, 20],
            'Product': ['TV', 'TV', 'Comp', 'TV', 'TV', 'Comp',
                        'Comp', 'Comp', 'TV', 'Radio', 'TV', 'Radio', 'Radio',
                        'Radio', 'Comp', 'Comp', 'TV', 'TV', 'Radio', 'TV'],
             'Country': ['A', 'A', 'A', 'A', 'B', 'B', 'B', 'B', 'B', 'B', 'B',
                         'B', 'C', 'C', 'C', 'C', 'C', 'C', 'C', 'C']})

#view data
df
```

Adding the contingency table itself (the crosstab call the section title implies but the listing does not contain — verified run):

```python
pd.crosstab(df.Country, df.Product, margins=True, margins_name='Total')
```

**Output** (real, pandas 3.0.6):

```
Product  Comp  Radio  TV  Total
Country
A           1      0   3      4
B           3      2   3      8
C           2      3   3      8
Total       6      5   9     20
```

And its row percentages, verifying the `normalize='index'` ↔ §4.6 mapping (real run):

```python
pd.crosstab(df.Country, df.Product, normalize='index').round(3)
```

```
Product  Comp  Radio     TV
Country
A        0.250  0.000  0.750
B        0.375  0.250  0.375
C        0.250  0.375  0.375
```

**Explanation** — `Product` has three levels (`Comp`, `Radio`, `TV`) so `Country × Product` yields a 3×3 table; `margins=True` appends the row and column totals plus the grand total. `normalize='index'` divides each cell by its row total, so each *row* now sums to 1.
**Interpretation** — Country A never bought a Radio (0.000) while Country C never stood above 0.375 for anything, and all three countries are identical on TV (0.750/0.375/0.375 relative shares). Country is therefore associated with *which* product is ordered, mainly through the Radio column. With 4, 8 and 8 orders per country this is a suggestive pattern, not a firm conclusion.
**Parameters** — `index`, `columns`, `margins`, `margins_name`, `normalize='index'`.
**Applications** — sales mix by region, defect type by line, churn by plan tier. Extending to three keys (`crosstab([df.Country, df.Product], df.Order)`) is verified to work and produces a multiway table — the direction taken in [[Unit-V-Multivariate-and-Time-Series-Analysis]].

---

## 7. Handling Several Batches

### 7.1 Batch processing

Unit IV, p.11:

> "Many analytics applications require frequent batch processing, which allows them to process data in batches at varying interval. Batch systems must be built to scale for all sizes of data and scale seamlessly to the size of the dataset being processed at various job runs."

> "Such data received from batch system can be referred as **big data** as it is a large data set."

> "Batch Processing is a technique for processing large amounts of data in a repeatable manner. When computational resources are available, the batch technique allows users to process data with little or no human intervention… the method through which a computer completes batches of work in a nonstop, sequential manner, typically simultaneously. It's also a command that guarantees huge jobs are broken down into smaller chunks for debugging efficiency."

Three sub-topics follow in the notes.

```mermaid
flowchart TD
    A["Large file / 'big data'"] --> B{"Fits in memory?"}
    B -->|"yes"| C["Read normally<br/>pd.read_csv"]
    B -->|"no"| D{"Which technique?"}
    D --> E["1. Optimize dtypes<br/>downcast int64→int32,<br/>object→category"]
    D --> F["2. Split into chunks<br/>read_csv(chunksize=N)<br/>→ iterator"]
    D --> G["3. Lazy evaluation<br/>build computation graph,<br/>execute only when needed"]
    E --> H["Joblib utilities"]
    F --> H
    G --> H
    H --> I["Disk-caching + memoize<br/>Simple parallel computing<br/>Fast compressed persistence"]
    I --> J["Process each batch<br/>repeatably, no intervention"]
    style B fill:#ffe08a
```

### 7.2 Technique 1 — reduce memory usage by optimizing data types

Unit IV, p.11:

> "When using Pandas to load data from a file, it will automatically infer data types unless told otherwise. Most of the times it works fine but the inferred type is not necessarily optimized. Moreover, **if a numerical column contains missing values then the inferred type will automatically be float**. For particular case, specifying the data types led to an important reduction of the used memory."

The NaN ⇒ float64 consequence is the mechanism to remember: a single missing value promotes an entire integer column to a float, costing 8 bytes per value instead of (typically) 4 or 1.

> [!note] Not in the source
> p.11 describes this in **prose only**. There is **no dtype code, no `astype`, no `read_csv(dtype=...)`, no memory-comparison snippet anywhere in the unit.** The verified snippet below is supplied by this note to make the paragraph concrete; the numbers are real but the code is not the PDF's.

```python
import numpy as np, pandas as pd

n = 200_000
big = pd.DataFrame({
    'id':    np.arange(n, dtype='int64'),
    'grade': ['A', 'B', 'C', 'D'] * (n // 4),      # low-cardinality strings
})

before = big.memory_usage(deep=True).sum()
big = big.astype({'id': 'int32', 'grade': 'category'})
after = big.memory_usage(deep=True).sum()

print('before bytes:', before)
print('after  bytes:', after)
print(dict(big.dtypes.astype(str)))
```

Output (real, pandas 3.0.6):

```
before bytes: 11600132
after  bytes: 1000332
dict: {'id': dtype('int32'), 'grade': dtype('category')}
```

An 11.6× reduction. Applying the same idea at read time — `pd.read_csv(path, dtype={'id': 'int32', 'grade': 'category'})` — avoids materializing the wide version at all. The reverse trade-off to state if asked: `category`/`int32` narrow the domain, so operations needing the full type (arbitrary-precision arithmetic, treating codes as real numbers) would need a cast back.

### 7.3 Technique 2 — split data into chunks

Unit IV, p.11:

> "When data is too large to fit into memory, one can use Pandas' chunk size option to split the data into chunks instead of dealing with one big block. Using this option creates an **iterator object** that can be used to go through the different chunks and perform filtering or analysis just like one would do when loading the full dataset."

> "Chunking can be used from initial exploratory analysis to model training and requires very little extra setup."

> [!note] Not in the source
> The word "chunk" appears, and the word "iterator" appears — but **there is no `chunksize=` argument, no `for chunk in ...` loop, and no code example of any kind in the unit.** The runnable snippet below is added by this note; the behaviour it demonstrates is the real pandas behaviour on pandas 3.0.6.

```python
import pandas as pd, tempfile, os

tmp = tempfile.mkdtemp()
path = os.path.join(tmp, 'orders.csv')
pd.DataFrame({'Product': ['TV', 'Comp', 'Radio'] * 40,
              'Amount': range(120)}).to_csv(path, index=False)

total, n_chunks = 0, 0
for chunk in pd.read_csv(path, chunksize=50):     # 120 rows / 50 = 3 chunks
    total += int(chunk['Amount'].sum())
    n_chunks += 1

print('chunks:', n_chunks, 'sum of Amount:', total)
print('type returned by read_csv(chunksize=...):', type(pd.read_csv(path, chunksize=50)))
```

Output (real):

```
chunks: 3 sum of Amount: 7140
type returned by read_csv(chunksize=...): <class 'pandas.io.parsers.readers.TextFileReader'>
```

Mental model: `chunksize` swaps the returned object from a `DataFrame` to an **iterator** of `DataFrame`s. Each loop body looks and filters exactly like ordinary pandas code — that is the source's "just like one would do when loading the full dataset". Two caveats the notes do not mention: a result spanning chunk boundaries (a group split across two chunks) will not be correct unless you carry partial aggregates, and the iterator holds the file open, so a `break` or early exit should be paired with `.close()`.

### 7.4 Technique 3 — take advantage of lazy evaluation

Unit IV, p.11–12:

> "Lazy evaluation refers to the strategy which delays evaluation of an expression until the value is actually needed. Lazy evaluation is an important concept (used especially in functional programming)."

> "Lazy evaluation is the basis on which distributed computation frameworks are built. Although they were designed to work on clusters one can still take advantage of them to handle large datasets on personal computer."

> "The main difference with respect to Pandas is that they do not load the data directly in memory. Instead what happens during the read command is that they scan the data, infer dtypes and split it into partitions… Computational graphs are built for these partitions independently and they are executed only when really needed (hence the Lazy)."

Compare-and-contrast worth stating in an exam:

| | Eager (pandas default) | Lazy (frameworks described on p.11–12) |
|---|---|---|
| When work happens | immediately on read | only when a value is actually needed |
| In-memory? | loads the data | "do not load the data directly in memory" |
| Structure | one monolithic DataFrame | partitions with independent computational graphs |
| Trigger | the `read` call | an action — a result being materialised |

> [!note] Not in the source
> Lazy evaluation is described in **four sentences of prose**. There is no code, no generator example, no named framework (Spark/Dask are never mentioned), and no timing comparison. The notes contrast it with "Pandas" in general terms; there is no demonstration of a lazy dataframe.

### 7.5 Joblib

The notes say (p.12) "Steps to work with Python Batch Processing using Joblib", then define it:

> "Joblib is a suite of Python utilities for lightweight pipelining. It contains unique optimizations for NumPy arrays and is built to be quick and resilient on large data. It is released under the Berkeley Source Distribution (BSD) license."

Three key features, p.12:

| # | Feature (source wording) | Meaning |
|---|---|---|
| 1 | **Transparent Disk-Caching of Functions and Lazy Re-Evaluation** | "A memoize or make-like feature for Python functions that work with any Python object, including very big NumPy arrays… one can separate persistence and flow-execution logic from the domain logic or algorithmic code. Joblib can save their computation to disc and repeat it only if required." |
| 2 | **Simple Parallel Computing** | "Joblib makes it easy to write readable parallel code and easily debug it." |
| 3 | **Fast Compressed Persistence** | "An alternative for a pickle that works well with Python objects that contain a lot of data (`joblib.dump` & `joblib.load`)." |

> [!warning] Not sufficiently covered in the provided notes
> Joblib is **entirely prose**. The unit contains **no Joblib code example at all** — no `Parallel`, no `delayed`, no `dump`/`load`, no decorator. Only the two function names `joblib.dump` and `joblib.load` appear, inside feature 3. You should be able to *describe* the three features; you cannot produce a listing from these notes.

> [!note] Verification limit — joblib is not installed in the test environment
> The verification interpreter (`/tmp/opencode/devvenv/bin/python`, pandas 3.0.6 / matplotlib 3.11.2) raises `ModuleNotFoundError: No module named 'joblib'`. No Joblib code was therefore executed and **no Joblib output is shown anywhere in this note.** The feature descriptions above are the source's, quoted verbatim.

### 7.6 Benefits of Python batch processing

The five benefits on p.12, as a table:

| # | Benefit | Source rationale (p.12) |
|---|---------|----------------------------|
| 1 | **Speed and Low Costs** | "Batch Processing can lessen a company's dependency on other pricey pieces of technology, making it a comparatively low-cost option that saves money and time. Batch procedures are executed most efficiently and feasibly without the risk of user mistakes." |
| 2 | **Offline Features** | "Batch Processing systems work in a stand-alone mode… Managers can restrict when a process begins. The software can be configured to execute specific batches overnight." |
| 3 | **Efficiency** | "When computers or other resources are readily accessible, Batch Processing allows a corporation to handle jobs. Companies can plan batch operations for activities that aren't as urgent and prioritize time sensitive jobs. Batch systems can also run in the background to reduce processor burden." |
| 4 | **Simplicity** | "a less sophisticated system that does not require particular hardware or system support for data entry. It requires less maintenance after it is set up than a stream processing system." |
| 5 | **Improved Data Quality** | "Batch Processing reduces the chances of mistakes by automating most or all components of a processing operation and minimizing user contact. To achieve a greater level of data quality, precision and accuracy are enhanced." |

The thread running through 1, 3 and 5 is the same: **less human contact ⇒ fewer mistakes.** Note the trade-off the source never states: batch jobs are non-interactive, so a defect is discovered at the *next* run rather than immediately — which is exactly why the notes emphasise scheduling around it (benefit 2).

---

## 8. Scatterplots and Resistant Lines

### 8.1 4.5.1 Bivariate analysis using scatter plot

Unit IV, p.13:

> "A scatter plot can be used to visually inspect whether there is an association between two quantitative variables. **If there is a pattern in the plot, the variables are associated; if there is no pattern, the variables are not associated.** For example, this plot shows a pair of associated variables; children who are older tend to weigh more."

That two-clause sentence is the whole decision rule: pattern ⇒ associated, no pattern ⇒ not associated. The `hours`/`score` example below exhibits the positive case.

```mermaid
flowchart LR
    subgraph P["Reading a scatter plot"]
        direction LR
        S1["Trend rises<br/>bottom-left to top-right"] --> R1["POSITIVE association<br/>as X rises, Y rises"]
        S2["Trend falls<br/>top-left to bottom-right"] --> R2["NEGATIVE association<br/>as X rises, Y falls"]
        S3["Cloud / blob<br/>no discernible shape"] --> R3["NO association<br/>pattern absent"]
        S4["Curved pattern"] --> R4["Non-linear association<br/>still a pattern"]
    end
    style R1 fill:#cde8cd
    style R2 fill:#f4b6b6
    style R3 fill:#e8e8e8
```

All three panels fall under "if there is a pattern, the variables are associated" — curvature counts too, matching p.1's remark that regression data "may follow an exponential curve."

### 8.2 Example program 5 — create the DataFrame

**Aim** — Build a two-column DataFrame of study hours and exam score.
**Concept** — `pd.DataFrame({...})` with two equal-length lists.
**Syntax** — `df = pd.DataFrame({'hours': [...], 'score': [...]})`

**Program** — p.13, list literals reassembled:

```python
import pandas as pd

#create DataFrame
df = pd.DataFrame({'hours': [1, 1, 1, 2, 2, 2, 3, 3, 3, 3,
                             3, 4, 4, 5, 5, 6, 6, 6, 7, 8],
            'score': [75, 66, 68, 74, 78, 72, 85, 82, 90, 82,
                      80, 88, 85, 90, 92, 94, 94, 88, 91, 96]})

#view first five rows of DataFrame
df.head()
```

**Output** (real, pandas 3.0.6):

```
   hours  score
0      1     75
1      1     66
2      1     68
3      2     74
4      2     78
```

**Explanation** — 20 observations; `hours` is the predictor on X, `score` the response on Y. `df.head()` returns the first five rows with the original (non-default) index preserved.
**Interpretation** — `hours` ranges 1→8 and `score` 66→96; scores generally climb as hours increase. Quantified (verified run, `df.hours.corr(df.score)`): **r ≈ 0.891**, with the least-squares line `score ≈ 69.07 + 3.847 × hours`. So each extra hour of study goes with roughly 3.8 more points — association, emphatically not a causal claim (§2.3).
**Parameters** — none beyond the constructor.
**Applications** — the canonical first look at any predictor–response pair before fitting a model.

### 8.3 Example program 6 — plot the scatter

**Aim** — Plot `score` against `hours` with labelled axes.
**Concept** — `plt.scatter(x, y)` then set title and axis labels.
**Syntax** — `plt.scatter(df.hours, df.score)`

**Program** — p.13 verbatim:

```python
import matplotlib.pyplot as plt

#create scatterplot of hours vs. score
plt.scatter(df.hours, df.score)
plt.title('Hours Studied vs. Exam Score')
plt.xlabel('Hours Studied')
plt.ylabel('Exam Score')
```

Headless-safe form (identical lines plus the Agg switch) — verified run:

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt

plt.scatter(df.hours, df.score)
plt.title('Hours Studied vs. Exam Score')
plt.xlabel('Hours Studied')
plt.ylabel('Exam Score')
plt.savefig('hours_vs_score.png', dpi=100)
```

**Output** — the PNG is the output; the file renders as 19418 bytes when written headless on matplotlib 3.11.2.

**Explanation** — `plt.scatter` takes two equal-length sequences. One point per row. `plt.title`/`xlabel`/`ylabel` name the axes so a reader knows which variable is which.

> [!note] Verification — `df.hours` attribute access still works on pandas 3.0.6
> Example program 6 relies on dot-attribute access rather than `df['hours']`. That was checked explicitly on the verifier: `type(df.hours).__name__` returns `Series`, so the listing runs unchanged. It remains fragile style in general — a column literally named `hours` still wins here, but a column name colliding with a DataFrame *method* (e.g. a column named `sum`) would shadow it — so `df['hours']` is the safer habit.

**Interpretation** — the points rise left to right in a roughly linear band, i.e. the "pattern ⇒ associated" case of §8.1. The spread at `hours = 6` (88 to 94) also shows that hours alone does not determine score, so there is residual variation for a model to explain.

### 8.4 4.5.2 Bivariate analysis — resistant lines

> [!note] Terminology divergence — this section is about stock-trading support/resistance, not a regression "resistant line"
> The source heading is "Bivariate Analysis Resistant Lines" and the first bullet says resistant lines "help[] to find trend in the data and to identify support and resistance level in the data". But everything that follows is **technical analysis of stock prices**: "Support and resistance levels are popular measures in technical analysis for **stock trading**."
>
> This is a *different concept* from a "resistant line" in EDA/regression, where a resistant line is a **robust fit line** — a line estimated by a method that resists outliers (Theil–Sen, least absolute deviations, repeated medians). They share almost nothing but the words "resist" and "line." **Both senses are flagged rather than silently reconciled**, because a reader who conflates them will answer the wrong question.
>
> This note follows the PDF, which uses only the stock-trading sense. See the gap callout immediately below for what is *not* in the source.

The source's own statements:

> "Resistance lines are technical indication tools used to determine the trend of a specific variable. They are very useful in predicting the probable movement of two variables. Resistance lines are usually drawn on a high-to-low basis. They help estimate resistance and support levels. A resistance line in an uptrend movement marks the support area and a resistance line in a downtrend movement marks the resistance area."

> "**Support levels** reflect price ranges at which a certain stock has trouble exceeding while **resistance levels** are those at which a stock's price tends not to fall below."

> "Support and resistance levels are used in technical analysis to predict reversals in price trends. A falling price might be likelier to stop falling when it nears a support level. Conversely, a rising stock price might be likelier to stop increasing when it nears a resistance level. Support and resistance levels are not infallible and that, determining such price ranges is no simple task."

> [!warning] Not sufficiently covered in the provided notes
> Despite the section title, **there is no regression-based resistant line anywhere in Unit IV** — no Theil–Sen estimator, no least-absolute-deviations fit, no robust-regression discussion, no mention of outliers or of why a robust line is needed. The heading promises an EDA technique; the body delivers stock-chart vocabulary. If an exam asks you to explain a resistant line as a robust regression method, **these notes cannot answer it.**

### 8.5 The flip: support becomes resistance when broken

This is the one genuinely memorable idea in the section (p.14):

> "Support levels become resistance levels once broken and likewise resistance levels become support levels when they are broken. As such, the same price levels can be either support or resistance depending on price action."

> "In above figure it can be seen that a rising price breaking through a previous level to find a new range of resistance, after which the previous resistance level becomes a new support level. This figure illustrates how support and resistance levels can predict price reversals."

```mermaid
flowchart TD
    A["Price falls towards a level<br/>and stalls"] --> B["SUPPORT LEVEL<br/>price has trouble going below"]
    A2["Price rises towards a level<br/>and stalls"] --> B2["RESISTANCE LEVEL<br/>price has trouble exceeding"]
    B --> C{"Does price BREAK<br/>through the level?"}
    C -->|"no"| D["Level holds<br/>trend continues"]
    C -->|"YES - broken"| E["ROLE FLIPS<br/>the same level is now<br/>RESISTANCE from below"]
    B2 --> C2{"Does price BREAK<br/>through the level?"}
    C2 -->|"no"| F["Level holds<br/>trend continues"]
    C2 -->|"YES - broken"| G["ROLE FLIPS<br/>the same level is now<br/>SUPPORT from above"]
    style E fill:#f4b6b6
    style G fill:#cde8cd
```

### 8.6 Four considerations when identifying levels

p.14, listed as bare headings with no elaboration in the PDF:

| # | Consideration | Why it matters (context from the surrounding prose) |
|---|---|---|
| 1 | **Horizontal vs. Diagonal** | the source's own example: "diagonal support and resistance can be powerful in helping predict small pullbacks during an uptrend. In this case, 'breaking support' can be identified as a potential trend reversal" |
| 2 | **Intraday vs. Long Term** | trend lines suit intraday/short moves; long-term levels suit daily/weekly reversals |
| 3 | **Major vs. Minor levels** | not discussed in the PDF beyond the heading |
| 4 | **Multiple Re-tests** | not discussed in the PDF beyond the heading |

The source is explicit that the choice matters: "How one chooses to incorporate each of these considerations greatly influences the nature of how support and resistance levels are calculated."

> [!note] Verification limit — considerations 3 and 4 have no source text
> Items 3 and 4 ("Major vs. Minor levels", "Multiple Re-tests") appear **only as headings** in the PDF. Nothing further is given about them. The "Why it matters" column for those two rows is left as "not discussed" rather than filled with invented material.

### 8.7 The two primary calculation means

| # | Level type | Source wording (p.15) | Horizon |
|---|-----------|------------------------|---------|
| 1 | **Long-term support and resistance levels** | "drawn as horizontal lines" | "help predict large price reversals marking the start and completion of price movements on longer timelines such as the daily or weekly charts" |
| 2 | **Shorter-term trend lines** | "drawn as either diagonal or horizontal lines" | "more useful to predict intraday movements or shorter daily movements" |

How each is obtained (p.15), the complete extent of the source's method:

> "**K-Means clustering** can be used to identify long-term support and resistance levels. For trend lines, a **combination of linear regression and minima-maxima calculation** is used. Each offer different benefits but, as with many technical indicators, are more powerful when used together."

> [!warning] Not sufficiently covered in the provided notes
> The entire method for both means is **two sentences**. For K-Means: the clustering algorithm is named and never explained — no $k$, no initialisation, no objective function, no linkage to how clusters become levels. For trend lines: "a combination of linear regression and minima-maxima calculation" is asserted with no algorithm, no ordering of the steps, and no parameters. **There is no code and no worked numerical example for either.** The closing sentence — that indicators "are more powerful when used together" — is a claim, not a method.

---

## 9. Transformations

### 9.1 Why transform at all

Unit IV, p.15:

> "Visualization is an important tool for insight generation, but it is rare that one gets the data in exactly the correct and required form. One will often need to create some new variables or summaries, rename variables or reorder observations for the data to be easier to manage."

Three concrete motives, from that sentence: **create** (new variables or summaries), **rename**, **reorder**.

### 9.2 `pandas.DataFrame`

p.15, quoted in full:

> "Pandas DataFrame is a two-dimensional size-mutable, potentially heterogeneous tabular data structure with labeled axes (rows and columns). Arithmetic operations align on both row and column labels. It can be thought of as a dict-like container for Series objects. This is the primary data structure of Pandas."

| Property | Meaning for practice |
|----------|----------------------|
| two-dimensional | rows × columns |
| size-mutable | rows/columns can be added or dropped after construction |
| potentially heterogeneous | different columns may hold different types |
| labeled axes | columns and index carry names; `df.columns`, `df.index` |
| arithmetic aligns on labels | combining two frames matches them **by label**, not by position — a real hazard when row orders differ |
| dict-like container of Series | each column behaves like a Series with an index |

### 9.3 `DataFrame.transform()`

p.15:

> "Pandas DataFrame.transform() function call func on self producing a DataFrame with transformed values and that has the same axis length as self."

```
DataFrame.transform(func, axis=0, *args, **kwargs)
```

| Parameter | Source description (p.15) | Note |
|-----------|---------------------------|------|
| `func` | "It is a function that is used for transforming the data." | applied to each column (or row) |
| `axis` | "Refers to 0 or 'index', 1 or 'columns', default value 0." | 0 = down columns, 1 = across rows |
| `*args` | "It is a positional arguments that is to be passed to a func." | forwarded to `func` |
| `**kwargs` | "It is a keyword arguments that is to be passed to a func." | forwarded to `func` |

> [!note] Correction — two small syntax slips on p.15
> The printed signature reads `DataFrame.transform(func, axis=0, "args, **kwargs)` — the asterisk before `args` was lost in extraction. It is `*args`. The live signature confirms the doc:
> ```python
> print(inspect.signature(pd.DataFrame.transform))
> # (self, func: 'AggFuncType', axis: 'Axis' = 0, *args, **kwargs) -> 'DataFrame'
> ```
> (pandas 3.0.6, executed.)

The key promise to remember: **same shape, transformed values.** Unlike `agg`, which collapses an axis, `transform` keeps the length — so the result drops straight back into the original frame column by column.

Verified run — column-wise z-scores, using `**kwargs`-free lambda:

```python
df[['hours', 'score']].transform(lambda s: (s - s.mean()) / s.std()).round(3).head()
```

```
   hours  score
0 -1.326 -0.949
1 -1.326 -1.955
2 -1.326 -1.731
3 -0.844 -1.061
4 -0.844 -0.614
```

Verified run — `axis=1` applies across each row:

```python
df.transform(lambda s: s * 2, axis=1).head(3)
```

```
   hours  score
0      2     150
1      2     132
2      2     136
```

Verified run — `transform` on a contingency table normalises it to proportions, which is the §6.3 operation expressed through the transformation API (self-contained: it rebuilds `ct` from the `hours`/`score` frame of Example program 5):

```python
ct = pd.crosstab(df.hours > 3, df.score > 85, margins=True, margins_name='All')
ct.transform(lambda s: s / ct.values.sum()).round(3)
```

```
score  False  True   All
hours
False  0.125  0.012  0.138
True   0.012  0.100  0.112
All    0.138  0.112  0.250
```

> [!note] Not in the source
> p.15 documents the signature and its four parameters but contains **no worked example and no code for `transform()`** — the parameter list is the last content of the unit. All snippets in this subsection were written and executed by this note.

---

## 10. Important Exam Points

- **Definition (4.1):** bivariate analysis = analysis of two variables, determining the *empirical* relationship; "over and above a simple correlation analysis".
- **Three techniques (4.1):** scatter plots → pattern; correlation coefficients → 0 = unrelated, ±1 = perfectly correlated; simple linear regression → equation for a line *or curve*, and also yields the correlation coefficient.
- **Correlation ≠ causality (4.1):** it is "a widespread fallacy" to read causation from co-variation; X may be "an indicator and not the actual driver". In supervised learning, bivariate analysis is **feature selection / feature prioritization**.
- **Three kinds of data (4.2):** categorical–categorical → crosstab / pivot; categorical–continuous → box / violin / swarm; continuous–continuous → scatter, correlation, regression, and **pairplot/pairgrid** for 30–70+ features.
- **Bivariate-table vocabulary (4.2):** column variable, row variable, cell, marginals. Convention: independent variable in columns, dependent in rows.
- **Percent (4.2):** works for nominal, ordinal, interval and ratio; standardized as "per 100 cases"; lets you compare across different-sized population bases.
- **Four steps (4.2):** isolate the case base → identify the category → count cases in that category *for that group only* → divide by the case base.
- **Two bases (4.2):** column percentages (column totals as base) vs row percentages (row totals as base); percentages are typically given for the independent variables.
- **Three relationship flavours (4.2):** direct (independent only), spurious (a third variable affects both), intervening (independent acts only through a mediator).
- **Elaboration (4.4 of §4.2):** explore a bivariate relationship by introducing **control variables**; limitations — tedious by hand, not the most precise analysis.
- **`crosstab` parameters (p.5):** index, columns, values, rownames, colnames, aggfunc, margins, **`margins_name`** (source typo: "margin name"), dropna, normalize.
- **`normalize` map:** `'index'` = row %, `'columns'` = column %, `'all'`/`True` = grand total.
- **Contingency table (4.3):** a tally of counts between two or more categorical variables; also called **crosstabs** or **two-way tables**; multiway.
- **Contingency coefficient (4.3):** "a coefficient of association which tells whether two variables or datasets are independent or dependent"; the source calls it "Pearson's Coefficient" — **treat that identification with caution**.
- **Potato Vada / Misal table (p.8):** 200 people, 40/85 for Curd, 50/25 for Coke; row marginals 125 and 75, column marginals 90 and 110, grand total 200. It is the only complete numerical table in the unit — know it.
- **Marginal proportions (p.9):** proportion of observations in one category of one variable; from a proportion table take the row/column sums; from a frequency table divide the row/column sum by the total number of observations.
- **Batch processing (4.4):** large amounts of data in a repeatable manner, little or no human intervention; huge jobs "broken down into smaller chunks for debugging efficiency".
- **Three large-data techniques (4.4):** (1) optimize dtypes — a numerical column with missing values is inferred as float; (2) split into chunks — produces an **iterator**; (3) lazy evaluation — "delays evaluation of an expression until the value is actually needed".
- **Joblib (4.4):** "a suite of Python utilities for lightweight pipelining", BSD-licensed, optimized for NumPy arrays. Three features: transparent disk-caching + lazy re-evaluation; simple parallel computing; fast compressed persistence (`joblib.dump`/`joblib.load`).
- **Five benefits (4.4):** speed and low cost; offline features; efficiency; simplicity; improved data quality.
- **Scatter plot rule (4.5):** "If there is a pattern in the plot, the variables are associated; if there is no pattern, the variables are not associated."
- **Support/resistance (4.5):** support = a range the price has trouble falling below; resistance = a range it has trouble exceeding; both "not infallible". **A broken level flips role** — support becomes resistance and vice versa.
- **Four identification considerations (4.5):** horizontal vs diagonal; intraday vs long term; major vs minor; multiple re-tests.
- **Two calculation means (4.5):** long-term levels as horizontal lines via **K-Means clustering**; shorter-term trend lines via **linear regression + minima-maxima**; "more powerful when used together".
- **DataFrame (4.6):** two-dimensional, size-mutable, potentially heterogeneous, labeled axes, arithmetic aligns on labels, dict-like container of Series.
- **`transform()` (4.6):** applies `func` and returns a DataFrame **with the same axis length**; signature `transform(func, axis=0, *args, **kwargs)`; default `axis=0`.

> [!warning] Known gaps — carry this list into revision
> These are syllabus-named topics with little or no supporting content in the PDF:
> 1. **Chi-square test of independence — absent entirely** (no statistic, no expected-frequency formula, no df rule, no critical value, no decision rule). Named on p.3 and p.9.
> 2. **Contingency coefficient formula — absent**; a two-line verbal definition only.
> 3. **Row % vs column % — no worked numeric example** in the source, on either basis.
> 4. **Marginal proportions — no worked numbers**, definition only.
> 5. **"Resistant line" in the regression/EDA sense — absent**; §4.5.2 is entirely stock-trading content, with no robust-fit method.
> 6. **Trend lines — two sentences**, no algorithm.
> 7. **Joblib — prose only**, no code example.
> 8. **Chunking and lazy evaluation — prose only**, no `chunksize=` or iterator code.
> 9. **"Analyzing" contingency tables — definition only**, no analysis procedure.
> 10. **Source accuracy flags:** "Pearson's Coefficient" ≠ contingency coefficient; the p.2 dependent/independent and "probe it regression" slips; "margin name" should be `margins_name`; the p.7 broken dict literal; the p.5 lost subscripts `X₁, X₂`.
> 11. **Different datasets:** the Potato Vada/Misal example and the Order/Product/Country example are unrelated — do not merge them.

---

## 11. Self-test

1. What is bivariate analysis, and what does it add over a simple correlation analysis?
2. Name the three common ways to perform bivariate analysis and state what each produces.
3. Why is it a fallacy to infer causation from a bivariate relationship? What does X turn out to be, per the notes?
4. In supervised learning, what is bivariate analysis used for?
5. Give the three kinds of bivariate data combinations and one tool for each.
6. Which seaborn tool is recommended for datasets with 30–70+ features, and why?
7. Define: column variable, row variable, cell, marginals. Where does the independent variable conventionally go?
8. State the four steps of computing a percent.
9. Contrast column percentages and row percentages by base, question answered, and which one the notes treat as typical.
10. Define direct, spurious, and intervening relationships. What links the last two?
11. What is elaboration, what are control variables, and what are its two stated limitations?
12. What does `crosstab` return by default, and what must you pass to get an aggregated table instead?
13. What is the correct spelling of the parameter that names the totals row/column? What does the PDF print?
14. What do `normalize='index'`, `normalize='columns'`, and `normalize='all'` each divide by?
15. What is a contingency table, and what else is it called?
16. Rebuild the Potato Vada/Misal table: what are the row marginals, column marginals, and grand total?
17. Compute the column percentage for Curd ∩ Potato Vada, and the row percentage for the same cell. Do they agree?
18. How is a marginal proportion computed from a table of frequencies? From a table of proportions?
19. What does the contingency coefficient claim to tell you? What is wrong with the source's "also known as Pearson's Coefficient"?
20. Why is a χ² percentage-table analysis on the Potato Vada data **not** something these notes can support end to end?
21. Define batch processing. Why does the notes connect it to "big data"?
22. State the three techniques for handling large datasets in pandas, and the key insight of each.
23. Why does a numerical column with missing values get inferred as float, and what is the cost?
24. What object does `pd.read_csv(..., chunksize=N)` return instead of a DataFrame?
25. What is lazy evaluation, and how does it differ from pandas' eager default?
26. What is Joblib, and what are its three key features?
27. List the five benefits of Python batch processing.
28. State the scatter-plot decision rule for association, and say whether curvature counts.
29. Define support level and resistance level.
30. What happens to a level's role once price breaks through it?
31. List the four considerations for identifying support/resistance levels.
32. What are the two primary means of calculating support/resistance and trend lines?
33. Why does the term "resistant line" in this unit risk being misunderstood?
34. List the properties of a pandas DataFrame as given in the unit.
35. What guarantee does `DataFrame.transform()` make about the shape of its result, and how does that differ from `agg`?
36. What are the four parameters of `transform()` and what does the default `axis=0` mean?

---

<details>
<summary><b>Answers (click to reveal)</b></summary>

1. The methodical statistical technique of applying a pair of variables (features/attributes) to determine the **empirical** relationship between them — i.e. concurrent relations, "usually over and above a simple correlation analysis".
2. Scatter plots (patterns); correlation coefficients (are they related; 0 ⇒ not, ±1 ⇒ perfectly); simple linear regression (equation for a line or curve, and also the correlation coefficient).
3. Because co-variation is not mechanism. X may be "an indicator and not the actual driver".
4. Feature selection and feature prioritization — keeping one variable as $Y$ and the rest as $X_1, X_2, \dots$ and plotting all $(Y, X)$ pairs.
5. Categorical–categorical → crosstabs/heatmaps or pivots; numerical–categorical → box, violin, swarm; numerical–numerical → scatter/correlation/regression, or pairplot/pairgrid for many features.
6. seaborn **pair plot / pair grid**, because running 30–70+ features pairwise one at a time is too slow; a pairgrid makes a grid in which each cell is a bivariate graph and allows customisation.
7. Column variable — categories form the columns. Row variable — categories form the rows. Cell — the intersection of a row and a column. Marginals — the row and column totals. The **independent** variable conventionally goes in the columns; the dependent in the rows.
8. Isolate the case base → identify the category → count cases in that category for that group only → divide that frequency by the case base.
9. Column % uses column totals as base and answers "of people in this column category, what % sit in this row category?" (each column sums to 100). Row % uses row totals and answers "of people in this row category, what % sit in this column category?" (each row sums to 100). **Column percentages** are the typical choice, since percentages are normally given for the independent variable, which sits in the columns.
10. Direct — variation in $Y$ attributable only to $X$. Spurious — a third variable affects both. Intervening — $X$ affects $Y$ only through a mediating variable. Spurious and intervening are both explained by a **third variable** (exogenous vs. mechanistic).
11. A process for exploring a bivariate relationship further by introducing **control variables**. Limitations: it is "tedious, especially if done by hand", and it is "not the most precise form of analysis" — other association measures quantify the relationship better.
12. A **frequency table** of the factors. To aggregate instead you must pass an array of `values` **and** an `aggfunc` (each requires the other).
13. `margins_name`. The PDF prints it as "margin name" in the table and `margin_name` in the prose — both wrong; using them raises a `TypeError`.
14. `'index'` divides by row totals (row percentages); `'columns'` by column totals (column percentages); `'all'` (equivalently `True`) by the grand total.
15. A tally of counts between two or more categorical variables, showing one variable's distribution in rows and another's in columns. Also called **crosstabs** or **two-way tables**.
16. Row marginals: Curd 125, Coke 75. Column marginals: Potato Vada 90, Misal 110. Grand total 200.
17. Column %: $40/90 = 44.4\%$. Row %: $40/125 = 32.0\%$. **They disagree** — they answer different questions, which is the whole point of §4.6.
18. From **frequencies**: divide the row or column sum by the total number of observations. From a **proportion table**: take the row and column sums (they are already proportions).
19. Whether two variables or datasets are independent or dependent of each other. The problem is the identification: Pearson's $\chi^2$ is a **test statistic** compared against a critical value, whereas the contingency coefficient is a **bounded association measure** — different statistics, not two names for one thing. The formula is also absent from the source.
20. Because the notes name the test twice and never give the procedure: no expected-frequency formula, no $\chi^2$ statistic, no $df = (r-1)(c-1)$ rule, no critical value, no decision rule. One can compute percentage tables and marginal proportions from the source's own data, but cannot complete the test from these notes.
21. Processing large amounts of data in a repeatable manner with little or no human intervention, in batches at varying intervals. Data received this way is large — hence "big data".
22. (1) **Optimize dtypes** — pandas infers types automatically and a numeric column with missing values becomes float, so specifying types can cut memory. (2) **Split into chunks** — `chunksize` yields an iterator over pieces, so you can filter/analyse each part without loading the whole file. (3) **Lazy evaluation** — nothing is computed until the value is actually needed, via partitions and computational graphs.
23. Missing values have no integer representation, so the column must be promoted to a type that can hold `NaN` — `float64`, 8 bytes per value instead of 4 (int32) or 1 (int8). Demonstrated: 11.6 MB → 1.0 MB after downcasting int64→int32 and object→category.
24. An **iterator** (`pandas.io.parsers.readers.TextFileReader`) that yields one DataFrame per chunk, rather than a single DataFrame.
25. A strategy that delays evaluating an expression until its value is actually needed. Versus pandas' eager default, the frameworks described "do not load the data directly in memory": they scan, infer dtypes and split into partitions, build computational graphs, and execute only when needed.
26. "A suite of Python utilities for lightweight pipelining", optimized for NumPy arrays, quick and resilient on large data, BSD-licensed. Features: transparent disk-caching of functions with lazy re-evaluation; simple parallel computing; fast compressed persistence via `joblib.dump`/`joblib.load`.
27. Speed and low cost; offline features; efficiency; simplicity; improved data quality.
28. "If there is a pattern in the plot, the variables are associated; if there is no pattern, the variables are not associated." Curvature counts — it is still a pattern, matching p.1's remark that data may follow an exponential curve.
29. Support = a price range the stock has trouble falling below. Resistance = a price range it has trouble exceeding. Neither is infallible.
30. It flips. Support levels become resistance levels once broken, and resistance levels become support levels when broken — "the same price levels can be either support or resistance depending on price action."
31. Horizontal vs diagonal; intraday vs long term; major vs minor levels; multiple re-tests.
32. (1) **Long-term support and resistance levels**, drawn as horizontal lines, identified with **K-Means clustering**. (2) **Shorter-term trend lines**, diagonal or horizontal, from **linear regression combined with minima-maxima calculation**. "Each offer different benefits but… are more powerful when used together."
33. Because the heading says "resistant line" (an EDA/regression term for a robust fit that resists outliers) while the body is entirely **stock-trading** support/resistance vocabulary. The two concepts share only the words "resist" and "line"; the regression sense — Theil–Sen, least absolute deviations — appears nowhere in the unit.
34. Two-dimensional, size-mutable, potentially heterogeneous tabular data structure with labeled axes (rows and columns); arithmetic operations align on both row and column labels; a dict-like container for Series objects; the primary data structure of pandas.
35. It calls `func` on self and returns "a DataFrame with transformed values and that has the same axis length as self". `agg` collapses an axis to a single value per group; `transform` broadcasts a per-column/per-row value back across the full length.
36. `func` (the transform applied), `axis` (0 or `'index'` by default = down each column; 1 or `'columns'` = across each row), `*args` (positional args forwarded to `func`), `**kwargs` (keyword args forwarded to `func`).

</details>

---

*Compiled from DEV Unit IV BIVARIATE ANALYSIS (1).pdf, 16 pages. Every Python listing in this note was executed against pandas 3.0.6 / matplotlib 3.11.2 / NumPy 2.5.4; all outputs shown are real. `joblib`, `seaborn` and `scipy` are not installed in the verification environment, and no output is claimed for them. Content derived from the PDF alone — no external sources were consulted.*

---

## Questions for Unit IV — Bivariate Analysis

Source: `DEV Unit IV BIVARIATE ANALYSIS (1).pdf` (16 pp)

| Rank | Priority | Potential 15-mark question | Topics | Source | Answer lives in | Status |
|---|---|---|---|---|---|---|
| 1 | 🔴 Very High | **Explain relationships between two variables. Compare correlation and causality.** | Bivariate definition; 3 ways; the fallacy | p.1–2 | §2 | ⬜ |
| 2 | 🔴 Very High | **Explain percentage tables: bivariate tables, row percentages, column percentages, marginal proportions and direct, spurious and intervening relationships.** | Table anatomy; 4 steps; 3 relationship types | p.3–5 | §4 | ⬜ |
| 3 | 🔴 Very High | **Explain analyzing contingency tables: marginal proportions, contingency coefficients and the chi-square test.** ⚠️ **The contingency coefficient has NO formula and the chi-square test is ABSENT from the notes — learn both separately.** | Contingency tables; marginal proportions; χ² | p.8–9 | §6 | ⬜ |
| 4 | 🔴 Very High | **Explain `pandas.crosstab()` in detail with all its parameters and three worked programs.** | 10 parameters; 3 programs | p.5–7 | §5 | ⬜ |
| 5 | 🟠 High | **Explain handling several batches: batch processing, memory optimization, chunking, lazy evaluation and Joblib.** | 3 techniques; Joblib 3 features | p.11–13 | §7 | ⬜ |
| 6 | 🟠 High | **Explain scatterplots for bivariate analysis with code. Explain resistant lines, support and resistance levels, and trend lines.** ⚠️ *"Resistant lines" in these notes means stock-trading support/resistance, not a regression resistant line.* | Scatterplot; support/resistance; 4 considerations | p.13–15 | §8 | ⬜ |
| 7 | 🟠 High | **Explain the types of variables and the three kinds of bivariate analysis: numerical–numerical, categorical–categorical and numerical–categorical.** | 3 combinations; tools for each | p.2–4 | §3 | ⬜ |
| 8 | 🟠 High | **Explain transformations: why they are needed, the pandas DataFrame, and `DataFrame.transform()`.** | Transformation rationale; `transform(func, axis, *args, **kwargs)` | p.15–16 | §9 | ⬜ |
| 9 | 🟡 Medium | **Explain elaboration and its limitations.** | Elaboration; control variables; 2 limitations | p.5 | §4 | ⬜ |
| 10 | 🟡 Medium | **Explain the benefits of Python batch processing.** | 5 benefits | p.13 | §7 | ⬜ |
| 11 | 🟡 Medium | **Explain how to calculate support, resistance and trend lines.** ⚠️ *Only 2 sentences: horizontal levels vs diagonal trendlines; K-Means and regression + minima-maxima.* | Calculation methods | p.15 | §8 | ⬜ |

---

---

## Formulas for Unit IV

### 4.1 Percent

*Source: p.4 — given as a four-step procedure, not algebra*

> **The four steps (verbatim from the notes):**
> 1. Isolate the **case base of interest**.
> 2. Identify the **category of interest**.
> 3. Locate the **number of cases in the category of interest ONLY for the group**.
> 4. Take the frequency in the category of interest and **divide that frequency by the total number of cases in the case base of interest**.

$$\text{Percent} = \frac{\text{frequency in category of interest}}{\text{total cases in the case base of interest}} \times 100$$

| Symbol | Meaning |
|---|---|
| Numerator | Cases in the category, **restricted to the chosen case base** |
| Denominator | Total cases in that case base — this is what makes it a **row** or **column** percentage |

> **Key property from the notes:** a percent is a **standardized measure** — "Percent means *per 100 cases*." Because it is standardized, results from different population bases of different sizes can be compared.

---

### 4.2 Contingency table — the worked example

*Source: p.8 — real data, 200 people*

| | Potato Vada | Misal | Row total |
|---|---|---|---|
| **Curd** | 40 | 85 | **125** |
| **Coke** | 50 | 25 | **75** |
| **Column total** | **90** | **110** | **200** |

| Quantity | Curd | Misal | Total |
|---|---|---|---|
| **Curd** | 40 | 85 | **125** |
| **Coke** | 50 | 25 | **75** |
| **Total** | **90** | **110** | **200** |

**Marginal proportions** (definition + method, p.9):
- Given a table of **frequencies** → divide the row or column sum by the **total number of observations**.
- Given a table of **proportions** → simply take the **row and column sums**.

$$\text{Marginal proportion} = \frac{\text{row or column sum}}{\text{total number of observations}}$$

> [!note] Label clearly
> ⚠️ The **contingency coefficient** and the **chi-square test** are named in the notes but **no formula is given for either**. Any contingency-coefficient or χ² arithmetic you write must come from another source and be labelled as such — see the Gap Register.

---

---

## Formulas and content the notes do NOT give — Unit IV

> [!danger] These are syllabus topics named in the PDF but never supported by it.
> Learn them from another source. The full cross-unit register is in [[Final-Revision-Checklist]].

| Missing formula / content | Where the notes fail | Why it matters |
|---|---|---|
| **Contingency coefficient** | p.8 names it "Pearson's Coefficient", gives no formula | Paired with chi-square |
| **Chi-square test statistic** | Named at p.3 and p.8; no statistic, no df, no critical values | **Highest-value gap in the subject** |
| **Pearson correlation coefficient $r$** | Referenced qualitatively ("when the coefficient is zero…") | No formula anywhere |
| **Simple linear regression** | Referenced at p.1 as one of "three common ways" | No equation |

---

## Diagrams for Unit IV

### D23 · Bivariate analysis workflow — `flowchart TD`
*Unit IV §1 · source p.1*

```
Dataset --> What are the variable TYPES?
              |
        +-----+-----+------------------+
        |           |                  |
   Numerical  Categorical          Numerical +
                  +            Categorical
        |           |                  |
   Scatter/    Crosstabs /         Scatter/
   regression  Pivots              Box,Violin,Swarm
        |
   +----+----+
   |         |
Scatter   Pearson r   Simple
plot                  regression
```

---

### D24 · Variable-combination decision tree — `flowchart TD`
*Unit IV §3.2 · source p.2–4*

```
Both variables?
   |
   +-- NUMERICAL + NUMERICAL      --> scatter, regression, pairplot/pairgrid
   +-- CATEGORICAL + CATEGORICAL  --> crosstab (heatmaps), pivots
   +-- NUMERICAL + CATEGORICAL    --> box plot, violin plot, swarm plot
```

---

### D25 · Bivariate table anatomy — `flowchart TB`
*Unit IV §4.2 · source p.3*

```
            COLUMNS  <- independent variable
        +-------------------------+
        |  CELL  |  CELL  | MARGINAL
        +-------------------------+
ROWS    |  CELL  |  CELL  | MARGINAL    <- marginals = row & column
(depend.)|-------------------------|
        |MARGINAL MARGINAL  TOTAL
        +-------------------------+
```
> **Row variable** categories form the rows; **column variable** categories form the columns; a **cell** is their intersection; **marginals** are the row and column totals.

---

### D26 · Row vs column percentages — `flowchart LR`
*Unit IV §4.6 · source p.5*

```
ROW %  : denominator = ROW TOTAL    "of the cases in this row..."
COLUMN%: denominator = COLUMN TOTAL "of the cases in this column..."
```
> "Typically percentages are provided for the **independent** variables." Typically independent → **columns**.

---

### D27 · Contingency table — the p.8 worked example — `flowchart TB`
*Unit IV §6.2 · source p.8 — **real data, 200 people***

```
                 | Potato Vada |  Misal  | Total
     -------------|-------------|---------|-------
     Curd         |     40      |    85   |  125
     Coke         |     50      |    25   |   75
     -------------|-------------|---------|-------
     Total        |     90      |   110   |  200
```
> Column percentages, e.g. Curd row: 40/90 = **44.4%**, 85/110 = **77.3%** — a strong association. Row percentages: 40/125 = **32%**, 85/125 = **68%**.
> Any arithmetic here is **ILLUSTRATIVE** — the notes never compute these.

---

### D28 · Batch processing workflow — `flowchart TD`
*Unit IV §7.1 · source p.11–13*

```
LARGE DATASET / BIG DATA
   |
   +-- 1. Reduce memory: optimise dtypes (specify types; missing values
   |        force float -> declare dtype explicitly)
   +-- 2. Split into CHUNKS (iterator object; filter/analyse as you go)
   +-- 3. LAZY EVALUATION (scan, infer dtypes, split into partitions,
   |        build computational graphs, execute only when needed)
   |
   v
 PROCESS WITH LITTLE/NO HUMAN INTERVENTION
   |
 Joblib: disk-caching + lazy re-evaluation | simple parallel | fast compressed persistence
   |
 v
 BENEFITS: Speed/Low cost | Offline | Efficiency | Simplicity | Improved data quality
```
> **⚠️** All three techniques are **prose only in the notes** — no code for any of them.

---

### D29 · Scatterplot interpretation — `flowchart LR`
*Unit IV §8.1 · source p.13*

```
POSITIVE association      NO association        NEGATIVE association
  y|    /                  |                      |\
   |   /                   |    . . . .            | \
   |  /                    |                      |  \
   +------------- x        +---------- x          +----------- x
pattern = ASSOCIATED       no pattern =           pattern = ASSOCIATED
                            NOT associated
```
> Source example: "children who are older tend to weigh more."

---

### D30 · Support / resistance flip — `flowchart TD`
*Unit IV §8.5 · source p.14–15*

```
Price rises --breaks through--> previous RESISTANCE
                                   |
                            becomes new SUPPORT
                                   |
Price falls --breaks through--> previous SUPPORT
                                   |
                            becomes new RESISTANCE
```
> "The **same price level** can be either support or resistance **depending on price action**."

---

---

## Related files

> [!note] Where to go next
> [[00-Master-Index]] · [[01-Syllabus-Coverage-Matrix]] · [[Final-Revision-Checklist]] ·
> [[README]]
