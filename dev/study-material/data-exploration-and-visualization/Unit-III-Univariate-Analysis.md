---
title: "UNIT III — Univariate Analysis"
unit: 3
subject: "Data Exploration and Visualization (DEV)"
source: "DEV Unit III UNIVARIATE ANALYSIS.pdf (16 pages)"
tags: [DEV, data-exploration, univariate, unit-3, inequality, time-series]
---

# UNIT III — Univariate Analysis

> **Scope of this note.** Everything below is drawn from *DEV Unit III UNIVARIATE ANALYSIS.pdf* (16 pages). Nothing has been imported from any other source. Where the PDF is silent, incomplete, or damaged, this note says so loudly rather than filling the hole. Read the `> [!warning]` blocks as part of the syllabus, not as optional detail.

**Unit contents as printed (Unit III, p.1):**
> Introduction to Single variable: Distributions and Variables — Numerical Summaries of Level and spread — Scaling and Standardizing — Inequality — Smoothing Time Series.

---

## 1. Introduction to Single Variable

Unit III, p.1:

> Many steps are involved for data exploration and preparation. **Variable identification** is the first step in which we must identify predictor-input variable and target-output variable. Second step is **univariate analysis**. It is mainly used to highlight missing and outlier values.

Two facts to carry into every exam answer on this unit:

1. Univariate analysis is the **second** step of data exploration/preparation, and the **first** step is variable identification (splitting predictors from the target).
2. Its stated purpose is to **highlight missing and outlier values** — this is the link to the missing-value codes `-1`, `-9` and `.` in the GHS specimen table (§2.4).

```mermaid
flowchart TD
    A["Large-scale survey or web data archive<br/>e.g. 2005 General Household Survey"] --> B["Step 1 of data exploration<br/>Variable identification<br/>predictor-input vs target-output variable"]
    B --> C["Step 2: UNIVARIATE ANALYSIS<br/>purpose: highlight MISSING and OUTLIER values"]
    C --> D["Distributions and Variables<br/>cases vs variables"]
    D --> E["Level of measurement<br/>nominal / ordinal / interval / ratio"]
    E --> F["Graphical display<br/>bar chart - pie chart - histogram"]
    F --> G["Numerical summaries<br/>of level and spread"]
    G --> H["Scaling and standardizing"]
    H --> I["Inequality"]
    I --> J["Smoothing time series"]
```

> [!note] Correction
> The heading in the source PDF is printed as **"3.0 INNTRODUCTION TO SINGLE VARIABLE"** — a double **N** typo in the original. It is corrected to *INTRODUCTION* throughout this note.

---

## 2. Distributions and Variables

### 2.1 Why use archives instead of collecting data? (p.1)

> Exploring data gets started by using collection of data which is taken from large scale survey in real time but it's a time consuming process. To avoid these many data archives are available in internet. We can use those datasets for further data analysis and exploration.

**Exam line:** collecting your own data from a large-scale survey in real time is time-consuming; ready-made data archives on the internet avoid that cost.

### 2.2 The two organizing concepts of data analysis (p.1)

The source names exactly two:

> (i) **Cases** (ii) **Variables**
>
> The cases are the basic units of analysis. A dataset contain information about sample cases. Cases are objects in the collection. Variables are facts varies across different cases.

| Concept | Definition in the source | Analogy |
|---|---|---|
| **Case** | The basic unit of analysis; an *object in the collection* | A person, a household, a day, a company |
| **Variable** | A *fact that varies across different cases* | Age, sex, drinking classification |

### 2.3 The breast-cancer worked example (p.1)

> **Dataset — Breast cancer (Cases)**
> Characteristics of the patients are variables in breast cancer data set; variables are sample code number, clump thickness, uniformity of cell size, uniformity of cell shape, Marginal adhesion etc.

Read it as: each **patient** in the breast-cancer dataset is a *case*; the recorded characteristics of those patients are the *variables*.

| Breast-cancer variables named in the source |
|---|
| sample code number |
| clump thickness |
| uniformity of cell size |
| uniformity of cell shape |
| marginal adhesion |

> "…etc." — the source truncates the variable list; it is **not** a complete list.

### 2.4 Variables on the Household Survey — the 2005 GHS specimen table (p.1–3)

> The main purpose of household survey is to collect data covering household, family and individual information. The **General Household Survey (GHS)** has been conducted continuous in Britain.

**Specimen data from 2005 GHS (individual file)** — reproduced exactly as printed:

| Person id | Age | Sex | Unit of alcohol per week | Drinking classification | NSSEC |
|---|---|---|---|---|---|
| 1 | 27 | 1 | 24 | 4 | 5 |
| 2 | 27 | 2 | 8 | 3 | 1 |
| 3 | 27 | 2 | 27 | 3 | 4 |
| 4 | 6 | 1 | – | – | -6 |
| 5 | 5 | 1 | – | – | -6 |
| 6 | 75 | 1 | 8 | 2 | 1 |
| 7 | 67 | 2 | 14 | 3 | 2 |
| 8 | 51 | 2 | 3 | 2 | 2 |
| 9 | 33 | 1 | 9 | 3 | 5 |
| 10 | 25 | 1 | 9 | 2 | 5 |
| 11 | 49 | 1 | 352 | 5 | 3 |

> [!note] Correction
> The source prints the last column header as **"NG-SES 5"**, an extraction mangling of **NSSEC**. The variable is written *NSSEC* here.

> [!note] Correction
> The source's prose uses **"Unit of alcohol per week"** (singular) in the header line and **"Units of alcohol per week"** in the column glossary. Both refer to the same column; it is written *Units of alcohol per week* here.

#### Column glossary (p.1–2)

> In the above data set each column indicates variable for specific character.

| Variable | Source's explanation |
|---|---|
| **Person id** | Information about individual unique person |
| **Age** | age in years |
| **Sex** | `1` = men, `2` = women |
| **Units of alcohol per week** | "this has been calculated based on people's answer to several survey questions" — i.e. a *derived* variable, not a single direct question |
| **Drinking classification** | five ranked categories (below) |
| **NSSEC** | National Statistics Socio Economic Classification — "indicates the social class of individual based on the occupation" |

#### Drinking classification — the five ranked categories (p.2)

| Code | Category |
|---|---|
| 1 | Hardly drink at all |
| 2 | Drink a little |
| 3 | Drink a moderate amount |
| 4 | Drink quite a lot |
| 5 | Drink heavily |

The source calls these "five **ranked** categories" — that ranking is exactly what makes it an **ordinal** variable (§3).

#### NSSEC — the social-class categories (p.2–3)

The source lists these categories of NSSEC (National Statistics Socio Economic Classification):

1. Managerial and professional occupations
2. Intermediate occupations
3. Small employers and own account workers
4. Lower supervisory and technical occupations
5. Semi-routine occupations

> [!warning] Not sufficiently covered in the provided notes
> **NSSEC is incomplete in the source.** The source lists only **five** categories — "1. Managerial and professional occupations … 5. Semi-routine occupations" — and the numbered list simply stops. The full NSSEC has a **6th category, "Routine occupations"**, which is **absent from these notes entirely**. Note also that the specimen table prints `-6` in the NSSEC column for persons 4 and 5, where `-6` is the **missing-value code**, *not* a sixth class. Do not confuse the two.

#### Missing values (p.3)

> Missing values are common for any survey because many people wont answer for question have asked in survey. The numbers **-1 and -9** are indicated for missing values. **. (dot)** indicates the data has not been collected because of some characteristics issue like age is below 10 years.

| Code | Meaning (source, p.3) |
|---|---|
| `-1` | missing value — respondent did not answer |
| `-9` | missing value — respondent did not answer |
| `.` (dot) | data **not collected**, because of a characteristic issue — e.g. age is below 10 years |

In the specimen table, persons 4 and 5 are aged 6 and 5 and carry a dot for both alcohol variables — a textbook illustration of the "not collected because of age" rule.

---

## 3. Level of measurement (p.3)

> Level of measurement is used to describe information within the values.
>
> There are 4 levels of measurement.

The source gives **one line per level** and nothing more:

| # | Level | The source's exact statement | Additional detail available? |
|---|---|---|---|
| 1 | **Nominal scale** | "numbers are assigned to each variable. If the variable has least information then can use nominal scale" | ❌ none |
| 2 | **Ordinal scales** | "Higher level of measurements. It has more information than nominal scale" | ❌ none |
| 3 | **Interval scale** | "Interval scale has more information than ordinal scale" | ❌ none |
| 4 | **Ratio scale** | "Ratio scale has most information scale" | ❌ none |

The whole of the definition content is the information ordering: **nominal ⊂ ordinal ⊂ interval ⊂ ratio**, each level carrying strictly more information than the one below.

```mermaid
flowchart BT
    N["1. NOMINAL<br/>least information<br/>numbers assigned to each variable"]
    O["2. ORDINAL<br/>higher level of measurement<br/>more information than nominal"]
    I["3. INTERVAL<br/>more information than ordinal"]
    R["4. RATIO<br/>MOST information"]
    N --> O
    O --> I
    I --> R
```

> [!warning] Not sufficiently covered in the provided notes
> **Level of measurement is under-specified.** The source gives one sentence per level (quoted in the table above). It never says *what distinguishes* interval from ratio (the source never mentions a **meaningful zero**), never gives examples of variables at each level, and never warns that you may only use order-preserving statistics at each level. The only genuinely supportable statement is that the four levels form an increasing-information ladder. Everything else in this area is outside these notes.

**Anchor examples you *can* derive from the specimen table** (these follow from §2.4, not from extra reading): `Sex` is nominal (`1`/`2` are arbitrary labels); `Drinking classification` and `NSSEC` are ordinal (the source calls drinking classification "ranked"); `Age` is the natural ratio candidate.

---

## 4. Bar charts, pie charts and histograms

### 4.1 Bar charts and pie charts — the definition (p.3–5)

> One simple device is the bar chart, a visual display in which bars are drawn to represent each category of a variable such that **the length of the bar is proportional to the number of cases in the category**.

### 4.2 The source code as printed, repaired (p.3–5)

The printed code is badly damaged. Repaired for syntax only:

```python
import numpy as np
import pandas as pd
from pandas import Series, DataFrame
import matplotlib.pyplot as plt

data = [6.3, 4, 1, 1]

datal = ['hardly drink at all', 'drink a little', 'drink a moderate amount',
         'drink quite a lot', 'drink heavily']

plt.bar(datal, data)
plt.xlabel('Amounts of alcohol ')
plt.ylabel('frequency')
plt.title('Drinking classification')
plt.show()

plt.pie(data, labels=datal)
plt.title('Drinking classification')
plt.show()
```

> [!note] Correction
> Source line `datal=[hardlydrinkatall', ' drink alittel',"' drink moderate', drink lot',' drink heavy`]` is restored to a valid Python list literal as shown above. Note the repairs: the opening quote before `hardlydrinkatall` is missing, the backtick after `heavy` is a stray character, a double-quote appears before `drink moderate`, and `drink alittel`/`drink lot` are spelling damage for `drink a little`/`drink quite a lot`. Source line `plt.bar(data l, data)` is repaired to `plt.bar(datal, data)` — the space in `data l` is extraction damage. Source lines `plt.xlabel(\`Amounts of alcohol ')` and `plt.ylabel(\`frequency' )` and `plt.title(\` Drinking classification')` have mismatched backtick/quote delimiters; the delimiters are repaired here.

> [!warning] Not sufficiently covered in the provided notes
> **The bar/pie code in the source does not run.** Even after the syntax repair above, `data = [6.3, 4, 1, 1]` has **4 values** while `datal` has **5 labels**. Running the repaired code verbatim produces:
>
> ```
> ValueError: shape mismatch: objects cannot be broadcast to a single shape.
>   Mismatch is between 'x' with shape (5,) and 'height' with shape (4,).
> ```
>
> The notes therefore contain **no working bar-chart example and no working pie-chart example**, and no output figure. Also note `plt.xlabel('Amounts of alcohol ')` is semantically odd — the x-axis of a bar chart of a *categorical* variable should carry the category (drinking class), not a quantitative "amount of alcohol". That label is reproduced above because it is what the source prints, but it is flagged as suspect rather than endorsed.

#### A working version, built from the specimen table (p.1)

Since the source's own table does contain a complete 5-category variable, the bar chart can be rebuilt honestly from it. The drinking-classification codes in the 2005 GHS specimen are 4, 3, 3, –, –, 2, 3, 2, 3, 2, 5 — i.e. counts of `0, 3, 4, 1, 1` for classes 1→5, with 2 missing.

```python
import numpy as np
import pandas as pd
from pandas import Series, DataFrame
import matplotlib.pyplot as plt

# Specimen data from 2005 GHS (individual file) -- Unit III, p.1
ghs = pd.DataFrame({
    'Person id':                 [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11],
    'Age':                       [27, 27, 27, 6, 5, 75, 67, 51, 33, 25, 49],
    'Sex':                       [1, 2, 2, 1, 1, 1, 2, 2, 1, 1, 1],
    'Units of alcohol per week': [24, 8, 27, None, None, 8, 14, 3, 9, 9, 352],
    'Drinking classification':   [4, 3, 3, None, None, 2, 3, 2, 3, 2, 5],
    'NSSEC':                     [5, 1, 4, -6, -6, 1, 2, 2, 5, 5, 3],
})
print(ghs)
print()
freq = ghs['Drinking classification'].value_counts().sort_index()
print('Drinking classification frequency:\n', freq)
print('valid cases:', int(freq.sum()), ' missing:', int(ghs['Drinking classification'].isna().sum()))

datal = ['hardly drink at all', 'drink a little', 'drink a moderate amount',
         'drink quite a lot', 'drink heavily']
data = [int(freq.get(i + 1, 0)) for i in range(5)]
print('data =', data)

plt.bar(datal, data)
plt.xlabel('Drinking classification')
plt.ylabel('frequency')
plt.title('Drinking classification (2005 GHS specimen data)')
plt.xticks(rotation=20, ha='right')
plt.show()

plt.pie(data, labels=datal, autopct='%1.1f%%')
plt.title('Drinking classification')
plt.show()
```

Actual output (executed with the `Agg` backend, so `plt.show()` warns but the figures render):

```
Drinking classification frequency:
 Drinking classification
2.0    3
3.0    4
4.0    1
5.0    1
Name: count, dtype: int64
valid cases: 9  missing: 2
data = [0, 3, 4, 1, 1]
```

Interpretation: of the 11 people in the specimen file, 2 have alcohol data not collected (aged 5 and 6), leaving **9 valid cases**. Of those 9, **4** are in class 3 ("drink a moderate amount") and **3** in class 2 ("drink a little") — no one in the specimen file is in class 1 ("hardly drink at all").

### 4.3 Histograms (p.5)

> A histogram are similar to bar charts and it plot and distribution of numerical values as sequence of bar.
>
> It allows 4 aspects of distribution
> - **Level** — Typical values in distribution
> - **Spread** — Widely spread values
> - **Shape** — Shape of distribution flat or peaked or symmetrical or skewed
> - **Outliers** — Unusual values
>
> Distribution with one peak is called **unimodal**.

```python
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(42)
x = np.random.normal(1.70, 10, 250)
print('n =', x.size)
print('min =', round(float(x.min()), 3), ' max =', round(float(x.max()), 3))
print('mean =', round(float(x.mean()), 3), '(requested mean 1.70)')
print('sd   =', round(float(x.std(ddof=0)), 3), '(requested sd 10)')
print('median =', round(float(np.median(x)), 3))

counts, bins, patches = plt.hist(x)
plt.title('Histogram of x ~ Normal(1.70, 10), n=250')
plt.xlabel('value')
plt.ylabel('frequency')
plt.show()
print('bin count =', len(counts))
print('counts    =', [int(c) for c in counts])
```

> [!note] Correction
> Source line `x=np.random.normal(1 70, 10, 250)` — the mean `1 70` is extraction damage for the decimal **1.70**. Repaired to `np.random.normal(1.70, 10, 250)`. The source also capitalises `Import matplotlib.pyplot as plt` / `Import numpy as np`, which would be a `SyntaxError`; the lowercase imports above are the repair. `np.random.seed(42)` is **added by this note** so the printed output is reproducible — it is not in the source.

Actual output:

```
n = 250
min = -24.497  max = 40.227
mean = 1.676 (requested mean 1.70)
sd   = 9.641 (requested sd 10)
median = 2.292
bin count = 10
counts    = [3, 18, 42, 56, 70, 39, 16, 4, 1, 1]
```

The single mode at frequency 70 with counts tapering off on both sides is the **unimodal**, roughly **bell-shaped** look described in the source. The realised mean (1.676) and sd (9.641) are close to, but not exactly, the requested 1.70 and 10 — that is normal sampling variation in a single draw of 250 values.

### 4.4 The four aspects of a distribution, on real GHS data (p.5 + p.1)

The source lists the four aspects but illustrates them on synthetic data. Here they are read off the specimen table's alcohol column, which is itself a good teaching example.

```python
import numpy as np
import matplotlib.pyplot as plt

alcohol = np.array([24, 8, 27, 8, 14, 3, 9, 9, 352], dtype=float)

print('level    : median =', float(np.median(alcohol)),
      ', mean =', round(float(alcohol.mean()), 2), '(pulled up by 352)')
print('spread   : min =', float(alcohol.min()), ', max =', float(alcohol.max()),
      ', IQR =', float(np.percentile(alcohol, 75) - np.percentile(alcohol, 25)))
print('shape    : strongly right-skewed (a long right tail)')
print('outliers : 352 sits far to the right of Q3 =', float(np.percentile(alcohol, 75)))
print('peak     : unimodal (one peak)')

counts, edges, patches = plt.hist(alcohol, bins=5)
print()
print('hist counts =', [int(c) for c in counts])
print('bin edges   =', [round(float(e), 2) for e in edges])
```

Actual output:

```
level    : median = 9.0 , mean = 50.44 (pulled up by 352)
spread   : min = 3.0 , max = 352.0 , IQR = 16.0
shape    : strongly right-skewed (a long right tail)
outliers : 352 sits far to the right of Q3 = 24.0
peak     : unimodal (one peak)

hist counts = [8, 0, 0, 0, 1]
bin edges   = [3.0, 72.8, 142.6, 212.4, 282.2, 352.0]
```

This single example carries every lesson the source is trying to make: **median (9) resists the outlier, mean (50.4) does not**; the **IQR (16)** describes the bulk of the data while the range (349) describes one outlier; the shape is **skewed**, not symmetric; and `352` is the outlier.

### 4.5 Aim → Concept → Syntax → Program → Output → Interpretation chain

The source gives the syntax and the program; the chain below assembles them into the exam-ready template.

| Chain element | Bar chart | Pie chart | Histogram |
|---|---|---|---|
| **Aim** | compare frequencies across categories of a variable | show the composition of a whole as parts | show the distribution/shape of a numerical variable |
| **Concept** | bar length ∝ number of cases in the category (p.3) | same categorical counts drawn as sectors | numerical values plotted as a sequence of bars (p.5) |
| **Syntax** | `plt.bar(datal, data)` | `plt.pie(data, labels=datal)` | `plt.hist(x)` |
| **Program** | §4.2 / §4.2 | §4.2 / §4.2 | §4.3 |
| **Output** | *(no working output in source — ValueError, see warning)* | *(none in source)* | 10 bins, single peak at 70 |
| **Interpretation** | which drinking class is most common | share of each class of the total | bell-shaped, unimodal |
| **Key parameters** | `x`, `height`, `width`, `align`, `color`, `width` | `labels`, `colors`, `autopct`, `startangle`, `explode`, `shadow` | `x`, `bins`, `range`, `density`, `histtype` |
| **Applications** | frequency comparison across any categorical variable; the 5-level drinking classification; NSSEC class counts | proportional composition of a categorical total; budget/portfolio share | shape, level, spread and outliers of a numeric variable such as `Age` or `Units of alcohol per week` |

### 4.6 Using SPSS to produce bar charts, pie charts and histogram (p.6) — read this before the exam

The **entire** section is:

> The graphical displays of data have been produced using SPSS (Statistical packages for social sciences).
>
> SPSS is a Powerful computer package which is used to analyses the data.
>
> SPSS has main 3 windows
> 1. The data editor window
> 2. The output window
> 3. The syntax window

And then it stops.

> [!warning] Not sufficiently covered in the provided notes
> **SPSS is a stub section — there are no procedures in these notes at all.** The section says only that the displays "have been produced using SPSS", names the package, and lists the three windows. There are **no menu paths** (no *Graphs → …*), **no chart dialogue steps**, **no syntax commands**, **no figures**, and **no output**. The section header promises bar charts, pie charts and histograms "using SPSS"; none of the three is actually demonstrated. All the graphical work in the notes is done in **Python**. If an exam question asks you to *produce* these charts in SPSS, these notes cannot answer it — the only examinable SPSS content here is the definition and the three windows.

---

## 5. Numerical Summaries of Level and Spread (p.6–7)

> The following numerical summaries:

The source lists **ten**:

1. Mean
2. Median
3. Mode
4. Percentile
5. Quartiles (five-number summary)
6. Standard Deviation
7. Variance
8. Mid Spread
9. Proportion
10. Residuals

### 5.1 Coverage audit of the ten summaries

| # | Summary | Is it **defined** in the notes? | Where | Note |
|---|---|---|---|---|
| 1 | **Mean** | ✅ Yes | p.6 | "\bar{x} — add all data values and divide by total number" |
| 2 | **Median** | ⚠️ **Partially** | p.6 | Verbal definition given; **both formulas are missing** — see §5.3 |
| 3 | **Mode** | ✅ Yes | p.7 | "the most commonly occurring data value" |
| 4 | **Percentile** | ❌ **No** | listed p.6 only | Never defined; only *used* inside the five-number summary (p.7) |
| 5 | **Quartiles (five-number summary)** | ✅ Yes | p.7 | All five components listed. **No worked example with numbers** |
| 6 | **Standard Deviation** | ✅ Yes | p.7 | Verbal definition only; **no formula printed** in §3.2 |
| 7 | **Variance** | ✅ Yes | p.7 | "same calculation of the standard deviation, but it stays in squared units" |
| 8 | **Mid Spread** | ❌ **No** | listed p.6 only | **Never defined anywhere in the unit** |
| 9 | **Proportion** | ❌ **No** | listed p.6 only | **Never defined** in the numerical-summaries context |
| 10 | **Residuals** | ✅ Yes | p.7 (and again p.15, §9.7) | "observed data value minus the predicted value" |

> [!warning] Not sufficiently covered in the provided notes
> **Mid Spread** — the notes say only "The following numerical summaries: … • Mid Spread • …". The term is listed on p.6 and **is never defined, explained, or used again anywhere in the unit**. There is no statement of what it measures, no relationship to the quartiles, and no example. Do not invent one; report it as a listed-but-undefined item.
>
> **Proportion** — the notes say only "… • Proportion • …". It is listed on p.6 and **is never defined in the numerical-summaries context**. (A notion of "share" does appear inside the inequality discussion on p.12 — quantile shares — but that is unrelated to a numerical summary of level and spread and is not offered as a definition of *proportion*.)

> [!warning] Not sufficiently covered in the provided notes
> **Percentile** — listed among the ten summaries on p.6 but **never defined**. The five-number summary on p.7 *uses* the words "25th percentile", "50th percentile", "75th percentile" and "100th percentile", but the notes give **no percentile formula, no definition, and no estimation method** (the notes say nothing about how a percentile between two order statistics should be interpolated). You can quote the four percentile *positions* used, but you cannot quote a method.

### 5.2 Mean

> Mean describe the **point of balance** and most typical value for distributed data.
>
> $\bar{x}$ — add all data values and divide by total number

$$\bar{x} = \frac{\sum_{i=1}^{n} x_i}{n}$$

```python
import numpy as np

print('np.mean([1,2,3,4,5,6,7]) =', np.mean([1, 2, 3, 4, 5, 6, 7]))
```

> [!note] Correction
> Source line `np.mean([1,2,3,4,5,6,7 |])` has a stray `|` character from extraction. Repaired to `np.mean([1, 2, 3, 4, 5, 6, 7])`.

Actual output:

```
np.mean([1,2,3,4,5,6,7]) = 4.0
```

This confirms the source's claim "the mean is 4": $\bar{x} = 28/7 = 4$.

> [!note] The source is self-inconsistent on terminology
> The notes define **Mean** (p.6) and then separately define **Arithmetic mean** (p.7) with a different sentence — "Arithmetic mean is one of the centres of distribution or average." Both headings appear in the same section. Treat them as two labels for the same quantity; quote the *Mean* definition for the summary and note the *Arithmetic mean* line as the same idea.

### 5.3 Median — ⚠️ the formulas are missing

> Median is the middle data point, where half of the data is below the median and half is above the median. **There are two formulas to compute the median. The choice of which formula to use depends on n (number of data points in the sample, or sample size) if it's even or odd.**

...and then the next heading, **Mode**. The two formulas — the odd-$n$ case and the even-$n$ case — are **absent**. They were an image that did not extract.

> [!warning] Not sufficiently covered in the provided notes
> **The median formulas are missing.** The notes state "There are two formulas to compute the median. The choice of which formula to use depends on n … if it's even or odd" and then **supply neither formula**. Both the odd-$n$ and the even-$n$ cases are unsupported by the source. The **verbal** definition ("half of the data is below the median and half is above the median") and the **dependence on the parity of $n$** *are* supported and are examinable. Do not write a formula into an exam answer and attribute it to these notes.

### 5.4 Mode

> The mode will return the most commonly occurring data value.

```python
import numpy as np
from statistics import mode

print('statistics.mode([1,2,2,2,3,3,4,5,6]) =', mode([1, 2, 2, 2, 3, 3, 4, 5, 6]))
```

> [!note] Correction
> Source line `Example in Python: statistics.mode ([1,2,2,2,3,3,4,5,6)` is damaged in three ways: the list has an **unbalanced bracket** (`[1, 2, 2, 2, 3, 3, 4, 5, 6)` opens `[` but closes `)`) and **no closing parenthesis**; and **`statistics` is never imported** anywhere in the notes. Repaired to `mode([1, 2, 2, 2, 3, 3, 4, 5, 6])` with the added import line `from statistics import mode` above.

Actual output:

```
statistics.mode([1,2,2,2,3,3,4,5,6]) = 2
```

`2` occurs three times — more often than any other value — so it is the mode.

### 5.5 Arithmetic mean

> Arithmetic mean is one of the centres of distribution or average.

### 5.6 Variance

> Variance is **the same calculation of the standard deviation, but it stays in squared units**.

The source's SD formula appears only later, in §7.5 (Unit III, p.9):

$$\sigma^2 = \frac{\sum (x - \text{mean})^2}{\text{count}(x)}$$

So variance is the SD calculation **before** the square root, and its unit is the square of the original unit.

> [!note] Population form
> The source's only formula divides by `count(x)` — the **population** standard deviation / variance, not the sample ($n-1$) form. See §7.6 for why this matters and how it is named.

### 5.7 Quartiles and the five-number summary (p.7)

> Quartiles measure the center and it's also great to describe the **spread** of the data. **Highly useful for skewed data.** There are four quartiles, and they compose the five-number summary (combined with the minimum). The Five-number summary is composed of:
>
> 1. **Minimum**
> 2. **25th percentile** (lower quartile)
> 3. **50th percentile** (median)
> 4. **75th percentile** (upper quartile)
> 5. **100th percentile** (maximum)

Note the source's own wording: the five-number summary is **four quartiles plus the minimum**. The three interior quartiles divide the ordered data into four equal parts.

```mermaid
flowchart LR
    direction LR
    subgraph AXIS["Number line of the ordered data"]
        direction LR
        MIN["① Minimum<br/>100% below"]
        Q1["② Q1 — 25th percentile<br/>lower quartile"]
        MED["③ Q2 — 50th percentile<br/>MEDIAN"]
        Q3["④ Q3 — 75th percentile<br/>upper quartile"]
        MAX["⑤ Q4 — 100th percentile<br/>maximum"]
        MIN --- Q1 --- MED --- Q3 --- MAX
    end
    SPREAD["The five-number summary describes BOTH level (median) AND spread (min to max, Q1 to Q3)"]
    Q1 --> SPREAD
    MED --> SPREAD
    Q3 --> SPREAD
```

**Exam strength of the five-number summary (source's own claim):** it is *highly useful for skewed data* — because the median and the quartiles are resistant to outliers, whereas the mean is not. §4.4 demonstrated exactly this on the GHS alcohol column.

> [!warning] Not sufficiently covered in the provided notes
> **The five-number summary has no worked example.** The five components *are* listed (p.7) and that part is covered. But the notes give **no numbers** and **no computation**, and — as noted in §5.1 — **no percentile method** by which the 25th and 75th percentiles would be located.

For completeness, here is what numpy's **default** method returns for the GHS alcohol column. *This is added by this note; the source prescribes no method.*

```python
import numpy as np

x = np.array([24, 8, 27, 8, 14, 3, 9, 9, 352], dtype=float)  # GHS units of alcohol
d = np.sort(x)
print('sorted =', d)
print('min                    =', float(np.min(d)))
print('Q1  (25th percentile)  =', float(np.percentile(d, 25)))
print('Q2  (50th percentile)  =', float(np.percentile(d, 50)))
print('Q3  (75th percentile)  =', float(np.percentile(d, 75)))
print('max (100th percentile) =', float(np.max(d)))
print()
print('numpy method = linear interpolation between order statistics (default)')
print('IQR = Q3 - Q1 =', float(np.percentile(d, 75) - np.percentile(d, 25)))
```

Actual output:

```
sorted = [  3.   8.   8.   9.   9.  14.  24.  27. 352.]
min                    = 3.0
Q1  (25th percentile)  = 8.0
Q2  (50th percentile)  = 9.0
Q3  (75th percentile)  = 24.0
max (100th percentile) = 352.0

numpy method = linear interpolation between order statistics (default)
IQR = Q3 - Q1 = 16.0
```

Note how the five-number summary survives the `352` outlier intact, while the mean (50.44, §4.4) does not.

### 5.8 Standard Deviation (p.7)

> Statistics and data analytics both make heavy use of standard deviation. It determines **how far apart the data are from the mean** in order to measure the **variation or dispersion** of a data collection. **Small numbers indicate consistency and closeness to the mean** in the data. **Larger numbers denote highly varied data.**

Two interpretive rules to memorise: **small SD = consistent / close to the mean**; **large SD = highly varied**.

> [!warning] Not sufficiently covered in the provided notes
> In **§3.2** the standard deviation is given **only as a verbal definition** — no formula is printed there. A formula does appear in **§3.3.2 on p.9**, but that is in the *standardization* context (see §7.5). Quote the p.9 formula when you need one, and attribute it to p.9, not to §3.2.

### 5.9 Residuals (p.7)

> A residual can be defined as the **difference between a data point and the observed typical, or average, value**. Another way of expressing this is to say that the residual is the **observed data value minus the predicted value**.

$$r_i = \text{observed}_i - \text{predicted}_i$$

Residuals are listed as one of the ten numerical summaries *and* reappear as §3.5.6 in the time-series material (p.15). See §9.7 for the time-series reading of the same definition.

---

## 6. Scaling and Standardizing (p.8–10)

> **Scaling**
>
> Scaling is transforming data that it fits within a specific scale, like 0-100 or 0-1. To scale data when using methods based on measures of how far apart data points, like **support vector machines, or SVM** or **k-nearest neighbours, or KNN**. With these algorithms, a change of "1" in any numeric feature is given the same importance.

### 6.1 Scaling vs Standardizing

| | **Scaling** (p.8) | **Standardizing** (p.9) |
|---|---|---|
| Goal | fit data within a **specific scale**, e.g. 0–100 or 0–1 | rescale so that **mean = 0 and standard deviation = 1** |
| Formula | $x' = a + bx$ for chosen $a, b$ | $y = \dfrac{x - \bar{x}}{\sigma}$ |
| What is fixed | the **range / target bounds** | the **centre and the spread** |
| Example given | pounds → US dollars (multiply by the exchange rate) | $y = (20.7 - 10)/5 = 2.14$ |
| Why the source raises it | methods based on **how far apart data points are** — SVM, KNN — give a change of "1" in any feature the same importance | makes variables with different units comparable |
| Effect on shape | none — a linear map | none — a linear map |

Both operations are **linear re-expressions** of the variable. Neither changes the *shape* of the distribution; they change its *location* and *scale* on the number line.

```mermaid
flowchart TD
    RAW["Raw values x<br/>e.g. Units of alcohol per week: 24, 8, 27, 8, 14, 3, 9, 9, 352"] --> S1["SCALING - shift and stretch<br/>x + a  /  x * b<br/>p.8: add or subtract a constant;<br/>multiply or divide by a constant"]
    RAW --> S2["STANDARDIZING - recentre and rescale<br/>y = (x - mean) / standard_deviation<br/>p.9"]
    S1 --> S2
    S2 --> OUT["Output: a set of values y whose<br/>MEAN IS ZERO and STANDARD DEVIATION IS ONE"]
    OUT --> USE["Now comparable across variables and datasets<br/>e.g. SVM / KNN feature comparison"]
```

### 6.2 "Data are produced, not given" (p.8)

> The word 'data' should be treated with caution, virtually translated. it means that `things that are given`.
>
> We should [not] feel absolutely free to transform the numbers in plenty of methods to gain the subsequent goals:
> - to make them more amenable to analysis
> - to promote comparability
> - to focus attention on differences.
>
> Consider various manipulations that can be applied to the data to achieve the above goals.

The three stated **goals of transformation** are examinable as a list:
1. make the numbers more amenable to analysis;
2. promote comparability;
3. focus attention on differences.

> [!note] Correction
> The source sentence is broken across lines: "We should sense absolutely free to transform the numbers…" reads as **"We should *not* feel absolutely free to transform…"** — i.e. the word `not` was lost in extraction and the sentence now says the opposite of its meaning. The heading "Data are produced not given" supports the negative reading.

### 6.3 Adding or subtracting a constant (p.8)

> One way of focusing attention on a particular feature of a dataset is to add or subtract a constant from every data value.
>
> For example, in a set of data on weekly family incomes, it would be possible to **subtract the median from each of the data values**, thus drawing attention to which families had incomes below or above a hypothetical typical family.

### 6.4 Multiplying or dividing by a constant (p.8)

> - Instead of adding a constant, we could change each data point by multiplying or dividing it by a constant.
> - A common example of this is the **re-expression of one currency in terms of another**. For example, in order to convert pounds to US dollars, the pounds are multiplied by the current exchange rate. **Multiplying or dividing each of the values has a more powerful effect than adding or subtracting.**
> - The result of multiplying or dividing by a constant is to **scale the entire variable by a factor, evenly stretching or shrinking the axis like a piece of elastic.**

Both operations verified on the GHS alcohol column:

```python
import numpy as np

x = np.array([24, 8, 27, 8, 14, 3, 9, 9, 352], dtype=float)

def report(label, v):
    print(f'{label:<28} mean = {v.mean():9.4f}   sd = {v.std(ddof=0):9.4f}')

report('x  (original)', x)
report('x + 50   (add constant)', x + 50)
report('x - 50   (subtract constant)', x - 50)
report('x * 3    (multiply constant)', x * 3)
report('x / 3    (divide constant)', x / 3)
print()
print('spread is unchanged by adding/subtracting a constant:',
      np.isclose((x + 50).std(ddof=0), x.std(ddof=0)))
print('spread scales by the factor when multiplying/dividing:',
      np.isclose((x * 3).std(ddof=0), 3 * x.std(ddof=0)))
```

Actual output:

```
x  (original)                mean =   50.4444   sd =  106.8760
x + 50   (add constant)      mean =  100.4444   sd =  106.8760
x - 50   (subtract constant) mean =    0.4444   sd =  106.8760
x * 3    (multiply constant)  mean =  151.3333   sd =  320.6279
x / 3    (divide constant)   mean =   16.8148   sd =   35.6253

spread is unchanged by adding/subtracting a constant: True
spread scales by the factor when multiplying/dividing: True
```

This is the arithmetic behind the source's "more powerful effect": adding 50 moves the mean by exactly 50 and leaves the SD untouched; multiplying by 3 moves the mean **and** triples the SD.

### 6.5 Standardized variables (p.9)

> It is a technique to calculate the statistical mean and standard deviation of the attribute values, **subtract the mean from each value, and divide the result by the standard deviation**. This process is called **standardizing a statistical variable** and results in a set of values whose **mean is zero and standard deviation is one**.
>
> Standardizing a dataset involves rescaling the distribution of values so that the mean of observed values is 0 and the standard deviation is 1.
>
> Where the mean is calculated as:
> $$\text{mean} = \frac{\text{sum}(x)}{\text{count}(x)}$$
> And the standard_deviation is calculated as:
> $$\text{standard\_deviation} = \sqrt{\frac{\sum (x - \text{mean})^2}{\text{count}(x)}}$$
> $$y = \frac{x - \text{mean}}{\text{standard\_deviation}}$$

> [!note] Correction
> The source's *first* printed version of the standardization formula is broken — it reads `y(x-mean) / standard_ deviation`, with the `=` sign and the `/` sign both dropped by extraction, leaving it as an expression that is not an equation. Two lines later the source prints the same formula **correctly** as `y = (x-mean) / standard_deviation`. The correct form is used throughout this note.

**The three formulas, together:**

$$y = \frac{x - \bar{x}}{\sigma}, \qquad \bar{x} = \frac{\sum x}{\text{count}(x)}, \qquad \sigma = \sqrt{\frac{\sum (x - \bar{x})^2}{\text{count}(x)}}$$

#### The source's worked example (p.9)

$$y = \frac{20.7 - 10}{5} = \frac{10.7}{5} = 2.14$$

The arithmetic shown step by step: $20.7 - 10 = 10.7$, and $10.7 / 5 = 2.14$.

**Interpretation:** the value under consideration is **10.7 units above the mean**, and the spread of the data is **5 units**, so this value sits **2.14 standard deviations above the mean**. A positive standardized value means *above average*; the magnitude tells you *how far*.

> [!note] The source's example is internally consistent
> The example uses mean $= 10$ and standard deviation $= 5$, and the subtraction and division that follow are arithmetically correct. Verified by execution: `(20.7 - 10)/5 = 2.1399999999999997` (floating-point representation of 2.14). The example is sound as printed.

#### Verification on the GHS alcohol column

```python
import numpy as np

# 'Units of alcohol per week' from the 2005 GHS specimen table (Unit III, p.1).
# The two '.' (not collected) cases are dropped.
x = np.array([24, 8, 27, 8, 14, 3, 9, 9, 352], dtype=float)
print('x =', x, ' n =', x.size)

mean = np.sum(x) / np.count_nonzero(x)
sd_pop = np.sqrt(np.sum((x - mean) ** 2) / np.count_nonzero(x))
print('mean                 =', round(float(mean), 4))
print('population sd        =', round(float(sd_pop), 4))
print('sample sd (ddof=1)   =', round(float(x.std(ddof=1)), 4))

y = (x - mean) / sd_pop
print('y = (x - mean)/sd    =', np.round(y, 4))
print('mean of y            =', round(float(y.mean()), 10))
print('population sd of y   =', round(float(y.std(ddof=0)), 10))

# The worked example printed in the notes (Unit III, p.9)
print()
print('source example: (20.7 - 10)/5 =', (20.7 - 10) / 5)
```

Actual output:

```
x = [ 24.   8.  27.   8.  14.   3.   9.   9. 352.]  n =  9
mean                 = 50.4444
population sd        = 106.876
sample sd (ddof=1)   = 113.3591
y = (x - mean)/sd    = [-0.2474 -0.3971 -0.2194 -0.3971 -0.341  -0.4439 -0.3878 -0.3878  2.8215]
mean of y            = 0.0
population sd of y   = 1.0

source example: (20.7 - 10)/5 = 2.1399999999999997
```

`mean of y = 0.0` and `population sd of y = 1.0` — exactly the property the source claims. Note how the outlier `352` becomes the single large positive standardized value `2.82`, while every ordinary drinker sits between roughly $-0.20$ and $-0.44$ standard deviations.

### 6.6 The Gaussian distribution (p.9)

The source's five bullets, in full:

> - Gaussian distribution is the **third feature of distributions, their shape**.
> - A distribution is simply a **collection of value and frequency observation**, like age of a population.
> - Samples of an ideal Gaussian distribution follow **bell curve** distribution meaning **values are more likely around mean over extremes**.
> - Gaussian distribution is **ubiquitous** because a dataset with finite variance **turns into Gaussian as long as dataset with independent feature-probabilities is allowed to grow in size**.
> - Gaussian distribution is the **most important probability distribution in statistic** because it fits many natural phenomena like **age, height, test-scores, IQ scores, sum of the rolls of two dices** and so on.

**Why the histogram in §4.3 is the one that matters:** a Gaussian is unimodal and symmetric, so the shape of that histogram — one peak, tapering on both sides — is the visual signature.

### 6.7 Standardizing with respect to an appropriate base (p.10)

> - Data standardization is the process of **converting data to a common format** to enable users to process and analyze it.
> - From an accuracy perspective, standardizing the way you **label** data will improve access to the most relevant and current information.
>
> Some useful steps for standardization
> 1. **Understand your data and what you need it for.**
> 2. **Understand Data entry Point**
> 3. **Define the data standard**
> 4. **Normalize the data**

> [!warning] Not sufficiently covered in the provided notes — heading/content mismatch
> **§3.3.4 "Standardizing with respect to an appropriate base" does not match its own content.** The heading promises standardising *with respect to an appropriate base* — i.e. choosing **what** to standardise against (a population reference, a prior period, a benchmark group). But the body of the section is **generic data-standardization advice about formats and labels**: "converting data to a common format", "standardizing the way you **label** data". The four steps — understand your data, understand the data entry point, define the data standard, normalize the data — are **data-preparation / metadata** steps about *labelling conventions*, not about a statistical base of comparison. There is **no mention of a base, reference group, benchmark, or comparison distribution** anywhere in §3.3.4. What is examinable here is the four-step list; the "appropriate base" idea itself is **not supported by the notes**.

---

## 7. Inequality (p.10–12)

> **Rich get richer and the poor get poorer.** The gap between the richest and the poorest in society is shifting over time via **measuring inequality**. Measuring inequality if we are to monitor the consequences of changing levels of inequality in society.

### 7.1 Prosperity and inequality (p.10)

> Data from the **British Social Attitudes Survey** (Park et al., 2004) show that whereas in **1983, 24 per cent** of people said they were living comfortably and **25 per cent** said they found it difficult or very difficult to cope, by the **early 1990s, 40 per cent** said they were comfortable while **16 per cent** said they were finding it hard to cope.

| Social Attitudes Survey group | 1983 | Early 1990s | Change |
|---|---|---|---|
| Living **comfortably** | 24% | **40%** | **+16 percentage points** |
| Finding it **difficult / very difficult** to cope | 25% | **16%** | **−9 percentage points** |

**Interpretation:** on this measure, Britain became *more* prosperous over the 1980s — a larger share felt comfortable and a smaller share felt hard-pressed. The source's framing line for the whole section is the tension between "rich get richer and the poor get poorer" and a headline improvement in prosperity.

### 7.2 Income and wealth (p.11)

The source opens with a stream-of-consciousness paragraph; the three definitional contrasts it makes are the substance:

| Term | Source's definition | Character |
|---|---|---|
| **Wealth** | "measured simply in pounds tock of such valued goods that any person owns, **regardless of whether this is growing or declining**" | a **stock** — a quantity held at a point in time |
| **Income** | "measured in pounds **per given period**, and gives a moving picture, telling us about the **flow of revenue over time**" | a **flow** — a rate per period |
| **Capital gain** | "the pro fit obtained by **selling an asset that has increased in value since it was obtained**" | realised increase in an asset's value |

The source also notes that income "usually only includes money spent on goods and services that are consumed privately at a collective level: health services, education, libraries, parks, museums, even nuclear warheads" — i.e. publicly provided services are consumption that is not priced as private income.

> [!note] Correction
> "pounds **tock**" is extraction damage for "pounds **stock**". "pro fit" is damage for "profit".

#### Income grouped into three types (p.11)

| Type | Source's definition |
|---|---|
| **Earned income** | "from either employment or self-employment" |
| **Unearned income** | "which accrues from **ownership of investments, property, rent** and so on" |
| **Transfer income** | "that is **benefits and pensions** transferred on the basis of **entitlement, not on the basis of work or ownership**, mainly by the government but occasionally by individuals (e.g. **alimony**)" |

The dividing lines are: earned ← **work**; unearned ← **ownership**; transfer ← **entitlement**.

#### Four major methodological problems in the distribution of income (p.11)

1. **How should income be defined?**
2. **What should be the unit of measurement?**
3. **What should the time period considered?**
4. **What sources of data are available?**

#### The unit of analysis: the household (p.11)

> It uses the **household** as the main unit of analysis. This is [a group of] persons who have the accommodation as their only or main residence **and share the living accommodation** — that is a living or sitting room — **or share meals together or have common housekeeping**. [It requires] a group of persons to share eating and budgeting arrangements as well as shared living accommodation in order to be considered as a household.

So the two tests for a household are: **(a)** shared living accommodation / main residence, and **(b)** shared meals or common housekeeping (shared eating and budgeting).

#### The equivalence scale (p.11)

> In order to adjust household incomes, so that it is possible to **compare households of different sizes**, an **equivalence scale** is used. An equivalence scale **assigns a value to each individual based on their age and circumstances**. The values for each household member are then **summed** to give the **total equivalence number** for that household. This number is then **divided into the disposable income** for that household to give **equivalized disposable income**.

$$\text{equivalized disposable income} = \frac{\text{household disposable income}}{\text{total equivalence number} = \sum_i (\text{equivalence weight}_i)}$$

**Why it exists:** a household of four and a household of one cannot be compared on raw income. The equivalence scale fixes this by weighting each member by age and circumstance, summing the weights, and dividing.

### 7.3 Measuring inequality: quantiles and quantile shares (p.11–12)

> An alternative technique for examining the distribution of incomes is to adopt the **quantile shares** approach.

**The four-stage income ladder** is the best-supported piece of the inequality material. Each stage is defined in the source:

| Stage | Source's definition |
|---|---|
| **Original income** | "the income **in cash of all members of the household before the deduction of taxes or the addition of any state benefits**. It therefore includes income from employment and self-employment as well as investment income, occupational pensions and annuities." |
| **Gross income** | "calculated by **adding cash benefits and tax credits** to original income. Cash benefits and tax credits include **contributory** benefits such as retirement pension, incapacity benefit and statutory maternity pay and **non-contributory** benefits such as income support, child benefit, housing benefit and working families' tax credit." |
| **Disposable income** | "Income tax, **Council tax** and **National Insurance contributions** are then **deducted** [from gross income]." |
| **Post-tax income** | "The final stage is to **deduct indirect taxes**." |

```mermaid
flowchart LR
    O["ORIGINAL INCOME<br/>cash income of all household members,<br/>BEFORE deduction of taxes and<br/>BEFORE addition of any state benefits<br/>includes employment, self-employment,<br/>investment income, occupational pensions,<br/>annuities"]
    G["GROSS INCOME<br/>= original income<br/>+ cash benefits and tax credits<br/>contributory: retirement pension,<br/>incapacity benefit, statutory maternity pay<br/>non-contributory: income support, child benefit,<br/>housing benefit, working families tax credit"]
    D["DISPOSABLE INCOME<br/>= gross income<br/>- income tax<br/>- Council tax<br/>- National Insurance contributions"]
    P["POST-TAX INCOME<br/>= disposable income<br/>- indirect taxes"]
    O -->|"+ benefits"| G
    G -->|"- direct taxes"| D
    D -->|"- indirect taxes"| P
```

**Remember the direction:** each stage moves *further from the market outcome*. Original is closest to what the household actually earns; post-tax is furthest, once the state takes its share on both sides.

> [!warning] Not sufficiently covered in the provided notes
> **The quantile-share computation is not shown.** The notes describe the four income **stages** thoroughly (and that description *is* well supported), but the **quantile shares themselves are never computed**. The paragraph refers to "The below figure summarizing data on the income received by households" — that figure is an **image which did not extract**, so the notes contain **no numbers, no quantile breakpoints, no share percentages, and no worked calculation**. "Quantile shares" as a *method* is announced and its input data are defined, but the method is never demonstrated.

### 7.4 Cumulative income shares and Lorenz curves (p.12)

> Income in a graphical form achieved by making use of **cumulative distributions**. The income distribution is displayed by **plotting cumulative income shares against the cumulative percentage of the population**; the cumulative distribution is obtained by **counting in from one end only from the lowest to the highest incomes**. The cumulative percentage of the population is then plotted against the **cumulative share of total income**. The resulting graphical display is known as a **Lorenz curve**.

**The four mechanical steps the source specifies:**
1. Build a **cumulative distribution** by counting from the **lowest incomes only**.
2. Compute the **cumulative percentage of the population**.
3. Compute the **cumulative share of total income**.
4. Plot share-of-income (vertical) against cumulative-%-of-population (horizontal).

```mermaid
flowchart TD
    BUILD["Count incomes in from ONE END ONLY:<br/>from the LOWEST to the highest"] --> CUPPOP["Cumulative percentage of the population<br/>(horizontal axis)"]
    BUILD --> CUPSHARE["Cumulative share of total income<br/>(vertical axis)"]
    CUPPOP --> PLOT["Plot cumulative share of income<br/>against cumulative % of population"]
    CUPSHARE --> PLOT
    PLOT --> LORENZ["The resulting graphical display<br/>= the LORENZ CURVE"]
    subgraph GEOM["How the curve is read - SCHEMATIC, no source data"]
        direction TB
        LZ["THE LORENZ CURVE<br/>bulges below the diagonal<br/>the further below, the greater the inequality"]
        EQ["LINE OF PERFECT EQUALITY<br/>the 45-degree diagonal:<br/>cumulative share of income =<br/>cumulative share of population"]
        A1["AREA A<br/>the area between the<br/>Lorenz curve and the<br/>line of total equality"]
        TRI["TOTAL AREA IN THE TRIANGLE<br/>formed between the perfect equality<br/>and perfect inequality lines"]
        LZ --> A1
    end
    LORENZ --> LZ
    A1 --> GINI["GINI COEFFICIENT<br/>= area A / total area in the triangle<br/>varies 0 to 1; sometimes x100"]
    TRI --> GINI
```

> [!warning] Not sufficiently covered in the provided notes
> **The Lorenz curve section is five lines of prose with no formula, no diagram, and no numbers.** The notes define the curve **verbally** (cumulative income shares vs cumulative percentage of population, counted from the lowest income upward) and that definition *is* supported. Everything beyond it is absent: there is **no algebraic form for the curve**, **no diagram in the text**, **no dataset**, **no worked cumulative-share table**, and **no computed Gini value**. The Mermaid diagram above is a *schematic of the verbal definition* drawn by this note — it is not a figure from the source.

### 7.5 Desirable properties in a summary measure of inequality (p.12)

#### (a) Scale independence

> Measure of inequality that is **insensitive to such scaling factors**. Imagine a hypothetical society containing **three individuals who earned £5,000, £10,000 and £15,000** respectively. If they all had an increase in their incomes of **£1 million**, we would expect a measure of inequality to **decline**, since the differences between these individuals would have become trivial. A popular approach is to **log income data** before calculating the numerical summaries of spread. If two distributions differ by a scaling factor, the logged distributions will differ only in **level**.

> [!note] Correction
> The source prints the three incomes as "£5,000, **£1 0,000** and **£15,00**" — digits were dropped by extraction. Repaired to **£5,000, £10,000 and £15,000**. The sentence's logic confirms the repair: the three amounts must be evenly spaced in £5,000 steps, and the "£l million" that follows is the **£1 million** equal addition.

**The two moves to remember:**
- A good inequality measure **declines** when a large equal sum is added to everyone (differences become trivial relative to the level).
- The practical fix is to **log income first**; then distributions differing only by a scale factor differ only in level, and scale-based measures become usable.

#### (b) The principle of transfers

> Inequality should **decline whenever money is given by a rich person to a poor person**, regardless of how poor or how rich, and regardless of how much money is transferred. **The decile ratio**, which simply expresses the ratio of the upper decile to the lower decile.

$$\text{decile ratio} = \frac{\text{income (or total income) of the upper decile}}{\text{income (or total income) of the lower decile}}$$

Note that the source introduces the decile ratio **inside** the principle-of-transfers paragraph, after the sentence defining the principle.

### 7.6 The Gini coefficient (p.12)

> The Gini coefficient expresses the **ratio between the area between the Lorenz curve and the line of total equality and the total area in the triangle formed between the perfect equality and perfect inequality lines**. It therefore **varies between 0** (on the line of perfect equality) **and 1**, although it is **sometimes multiplied by 100** to express the coefficient in **percentage form**.

| Gini value | Meaning |
|---|---|
| **0** | total **perfect equality** — everyone on the line of perfect equality |
| **1** | total **perfect inequality** |
| $\times 100$ | the convention for expressing it as a percentage |

> [!warning] Not sufficiently covered in the provided notes
> **The Gini coefficient has NO formula in these notes.** What is given is a **verbal/geometric definition only** — a ratio of two areas. There is **no algebraic formula**, **no sum over ranks or incomes**, **no statement of which finite-sample correction is used**, and **no worked example with data**. The range **0 to 1** and the **×100 percentage convention** *are* stated and *are* examinable. If an exam question demands the Gini formula, these notes cannot supply it.

### 7.7 Alternative measures of inequality (p.12)

**Atkinson's measures.** The source's argument is a critique of the Gini as a "technical, value-free" measure:

> Gini coefficient is **not a technical, value-free measure of inequality**, [because] society would care more about **gross income inequalities in the lower half of the income distribution** than about inequalities higher up. **Atkinson has proposed a set of measures** which allows researchers and policymakers to **make their social value judgments explicit** and to **give increased weight to inequality at the bottom end** of the distribution if they wish.

**Key exam phrasing:** the Gini weights every part of the distribution the same way; the **Atkinson family makes the ethical weighting explicit and adjustable**, and is therefore **better at highlighting change in inequality at the extremes** / at the bottom of the distribution.

**The 90th/10th percentile ratio.** The source's other alternative:

> An alternative measure of inequality that is better at highlighting change in inequality at the **extremes of the distribution** (i.e. the gap between the very rich and the very poor) is the **ratio of the income of the 90th percentile to the income of the 10th percentile**.

$$\text{90/10 ratio} = \frac{y_{90}}{y_{10}}$$

| Measure | What it is | What it emphasises |
|---|---|---|
| **Decile ratio** | upper decile ÷ lower decile | named inside the principle of transfers (p.12) |
| **Gini coefficient** | area ratio, 0–1 (×100 for %) | all of the distribution, weighted "technically" |
| **Atkinson measures** | a family with an **explicit social-value parameter** | **the bottom** of the distribution |
| **90/10 percentile ratio** | $y_{90}/y_{10}$ | the **extremes** — very rich vs very poor |

> [!note] Correction
> In §3.4.7 the source opens the Atkinson discussion with the sentence "An alternative measure of inequality that is better at highlighting change in inequality at the extremes of the distribution." and then **repeats almost the same sentence** further down to introduce the 90/10 ratio. The first occurrence is the lead-in to Atkinson; the second is the lead-in to the percentile ratio. The repetition is in the source, not an extraction error, but be careful not to attach the first sentence to the 90/10 ratio.

---

## 8. Smoothing Time Series (p.12–16)

### 8.1 Time series, definition (p.12)

> Time series is a set of data/series of values over the period or depends on time. The variations in time series data are earthquake, political movements, flood, prosperity festivals, social customs, epidemic.

**Mathematically** (p.12):

> Time series is represented below by the values $X_1, X_2, \ldots$, of a variable $X$ at times $t_1, t_2, \ldots$, as

$$\boxed{X = F(t)}$$

> [!note] Correction
> The source prints "at times $t,, t,..,$" — the subscripts on $t$ were lost in extraction. Repaired to $t_1, t_2, \ldots$.

### 8.2 The four components (p.12–14)

The source names four: **Stationary, Trend, Seasonality, Cycle** (p.12), and then explains them over p.12–14.

| Component | Source's definition | Period | Effect on the graph |
|---|---|---|---|
| **Stationary** | "The time series **will not change over the time**… The covariance, variance and average in statistics are the example for stationary." | — | flat |
| **Trend** | "The **increasing or decreasing of the time series by long term** is said trend." | long term | overall upward or downward tilt |
| **Seasonality** | "The pattern occurred in time periods is said seasonality." | **fixed / known** | repeating up-down within each period |
| **Cycle** | "It is similar like seasonality that **patterns are repeated**… In seasonality **the time period is known as fixed** but in cycle **it is not fixed** and the pattern exists whenever data rises and falls." | **not fixed** | repeating waves of unknown length |

> [!warning] Not sufficiently covered in the provided notes
> The **cycle** is defined in the source only by contrast with seasonality ("it is not fixed") and by the phrase "whenever data rises and falls could be exhibit" — which is ungrammatical in the source. There is **no business-cycle definition, no amplitude or period terminology, and no example** for the cycle. Also note the source's own set of four is **not** the standard decomposition, which separates **irregular/residual** as the fourth component; the notes use *cycle* in that slot and treat *residual* separately in §3.5.6 (p.15).

```mermaid
flowchart LR
    TREND["TREND<br/>long-term increase or decrease<br/>p.13"] --> OBS["THE OBSERVED SERIES<br/>what you actually plot"]
    SEAS["SEASONALITY<br/>fixed, known time period<br/>repeats on a schedule<br/>p.13"] --> OBS
    IRR["IRREGULAR / RESIDUAL<br/>random fluctuation left over<br/>after trend and seasonality<br/>p.15 (section 3.5.6)"] --> OBS
    OBS --> NOTE["Observed = Trend + Seasonal + Irregular<br/>the irregular part is what the smoothing leaves behind as residuals"]
    CYC["CYCLE<br/>repeats, but the period is NOT fixed<br/>p.14 -- named as the 4th component on p.12"]
    STATION["STATIONARY<br/>no change over time<br/>p.13"]
```

> **Cross-unit note.** Unit III and [[Unit-V-Multivariate-and-Time-Series-Analysis]] **both** cover the decomposition of a time series into components (trend / seasonal / cyclical / irregular). This section covers it only as far as Unit III's notes do. See [[Unit-V-Multivariate-and-Time-Series-Analysis]] for the fuller treatment; the two are deliberately not duplicated here.

### 8.3 Importance of time-series data (p.13)

The source's list, verbatim:

- Understanding the **past behavior**.
- **Business forecasting**.
- **Forecast future activities and planning**.
- **Performance evaluation** in current accomplishments.
- **Trade cycle estimation**.
- **Comparison facilitates** *(source's wording)*.

**Examples of time-series data** (p.13) — the source's list, verbatim:

| Examples given |
|---|
| Crimes recorded |
| Retail sales |
| Interest rate |
| Stock price |
| Seasonal pattern / trend |
| Number of accidents |
| Monthly unemployment |
| Gas consumption |
| Power consumption |

### 8.4 Smoothing (p.14)

> Smoothing used for **identify the trends and remove the fluctuations** in time series data. It is used in **ecology, meteorology, and economics** and also in other fields that dealing with data collected over the time. It will **smooth out the irregular roughness to see clear patterns and trends**. The diagram below shows the **original value and smoothed value** in a line chart.

**Two jobs, one sentence:** find the trend, and remove the fluctuation. **Two series to compare:** original and smoothed, on the same line chart.

> [!warning] Not sufficiently covered in the provided notes
> §3.5.2 is a **five-line paragraph**. The "diagram below shows the original value and smoothed value in line chart" is an **image that did not extract** — there is **no figure and no series in the notes**. What *is* supported is the definition and the purpose; the demonstration rests entirely on the 5-step technique in §8.7 below.

### 8.5 Tough on crime, tough on the causes of crime? (p.15)

> Famous pledge that Labour would be **'tough on crime, tough on the causes of crime'** by Labour's new leader, **John Smith**, promoted **Tony Blair** to Shadow Home Secretary after the **1992 election**. Labour strategy has managed to curb the dramatic increases in recorded crime. The figure below shows the **unsmoothed and smoothed** recorded crime rates.

The narrative, in the source's own reading of the figure:

| Period | What the source says |
|---|---|
| early 1990s | "Crime is rapidly increased early 990s" *(sic — 1990s)* |
| **last quarter of 1992 → third quarter of 1997** | "**decrease in recorded crime**" |
| 1997 → 1999 | "again **sharp increase** in crime" |
| end of 2000 → 2002 | change of direction again |
| Verdict | "**He failed in his promise to reduce crime rates.**" |

**The methodological point:** "**To see the patterns easily with the help of smoothing.**" The smoothed series removes quarter-to-quarter noise so the underlying fall (1992–97) and rise (1997–99) become visible.

> [!note] Correction
> "early 990s" is missing its leading **1** — repaired to **early 1990s**.

> [!warning] Not sufficiently covered in the provided notes
> The **figure could not be extracted**. The notes contain the *narrative reading* of the crime-rate chart (above) but **no data, no axis values, no crime rates, and no chart**. Any exam answer on this example must quote the qualitative direction of movement, not numbers.

### 8.6 Opinion polls (p.15)

> Crime statistics do not depend on the crimes committed — based on polls also. Opinion polls are the **public face of social research**; opinion polls aim to capture individuals' **political allegiances and voting intentions** in Britain on **quota samples**.

**The quota-sample method as described:**

1. **Fifty constituencies** might be selected at random.
2. Each **quota** is set based on **sex, age and employment status** within each constituency.

**The certainty scale:**

| Score | Meaning |
|---|---|
| **0–1** | "absolutely certain **not** to vote" |
| **10** | "absolutely certain to vote" |

(1–10 is a scale of *certainty of voting*; 1 is near-total certainty of abstaining, 10 is near-total certainty of voting.)

> [!note] Correction
> The source prints "vote on a scale from 1 to 10 where **01**- absolutely certain not to vote, 10-absolutely certain to vote." The leading `0` in `01` is extraction damage; the intended token is **0–1**, matching the "scale from 1 to 10" statement and the pair of anchors.

### 8.7 Techniques — the 5-step median-of-three procedure (p.15) ⭐

This is the **single most exam-ready piece of technique in the whole unit**: it is fully written out in the text, with no missing formula and no image dependency.

> The below plotted figure represents who will be certain to vote, who intended to vote Labour **over time without being smoothed**. To smooth, will **replace each data value by a smoothed value that is determined by the value itself and its neighbours**.
>
> **Recommended procedure:**
> 1. **Plot the data first**, as arithmetic smoothing may not be required.
> 2. **List the times and data in two adjacent columns**, rescaling and relocating to minimize writing and computational effort. **Judicious cutting or rounding can reduce work considerably.**
> 3. **Record the median of three consecutive data values alongside the middle value.** With a little practice, this can be done quickly and with very little effort.
> 4. **Pass through the data**, recording medians of three as many times as required.
> 5. **Copy on the two endpoint values.**

```mermaid
flowchart TD
    P1["STEP 1<br/>Plot the data first<br/>arithmetic smoothing may not be required"] --> P2["STEP 2<br/>List the times and data in two adjacent columns<br/>rescale / relocate to minimise effort<br/>judicious cutting or rounding reduces work"]
    P2 --> P3["STEP 3<br/>Record the MEDIAN OF THREE consecutive values<br/>alongside the MIDDLE value"]
    P3 --> P4["STEP 4<br/>Pass through the data, recording medians of three<br/>as many times as required"]
    P4 --> P5["STEP 5<br/>Copy on the two endpoint values"]
    P5 --> Z["SMOOTHED SERIES z<br/>each z is determined by<br/>the value itself and its neighbours"]
    Y["ORIGINAL SERIES y"] --> SUB["residual = y - z"]
    Z --> SUB
    SUB --> HIST["Histogram of the residuals<br/>shows their MAGNITUDE and their SHAPE<br/>p.15"]
```

**Worked through on a short series.** The notes supply no numbers for this, so the series below is **illustrative data added by this note**, chosen to be small enough to check by hand:

```python
import numpy as np
from statistics import median

# ILLUSTRATIVE data (NOT from the notes) used to walk through the 5-step
# median-of-three procedure on Unit III, p.15.
y = [38, 44, 40, 52, 47, 61, 55, 49, 58]
N = len(y)

print('Step 2 - two adjacent columns:')
for i, v in enumerate(y, start=1):
    print(f'  t={i:<3} y_{i} = {v}')

# Steps 3 & 4 - median of three consecutive values, recorded alongside the middle value
z = list(y)
for i in range(1, N - 1):
    z[i] = median(y[i - 1:i + 2])

# Step 5 - copy the two endpoint values
z[0] = y[0]
z[-1] = y[-1]

print('\nStep 3/4/5 - smoothed z:')
for i in range(N):
    print(f'  t={i+1:<3} y_{i+1} = {y[i]:<4} z_{i+1} = {z[i]}')

r = [a - b for a, b in zip(y, z)]
print('\nStep: residuals  r = y - z')
print('  residuals =', r)
print('  sum of residuals =', sum(r))
print('  mean of residuals =', round(sum(r) / N, 4))
print('  all |r| <= 10 ?', all(abs(v) <= 10 for v in r))
```

Actual output:

```
Step 2 - two adjacent columns:
  t=1   y_1 = 38
  t=2   y_2 = 44
  t=3   y_3 = 40
  t=4   y_4 = 52
  t=5   y_5 = 47
  t=6   y_6 = 61
  t=7   y_7 = 55
  t=8   y_8 = 49
  t=9   y_9 = 58

Step 3/4/5 - smoothed z:
  t=1   y_1 = 38   z_1 = 38
  t=2   y_2 = 44   z_2 = 40
  t=3   y_3 = 40   z_3 = 44
  t=4   y_4 = 52   z_4 = 47
  t=5   y_5 = 47   z_5 = 52
  t=6   y_6 = 61   z_6 = 55
  t=7   y_7 = 55   z_7 = 55
  t=8   y_8 = 49   z_8 = 55
  t=9   y_9 = 58   z_9 = 58

Step: residuals  r = y - z
  residuals = [0, 4, -4, 5, -5, 6, 0, -6, 0]
  sum of residuals = 0
  mean of residuals = 0.0
  all |r| <= 10 ? True
```

**How to narrate this in an exam:**
- **Step 2** produces the two adjacent columns ($t$ and $y$).
- **Step 3** slides a window of **three** along the series and writes down the **middle** one of the three at each position. So $z_2$ is the median of $\{y_1, y_2, y_3\} = \{38, 44, 40\}$, which is **40** — note $z_2 \ne y_2$.
- **Step 4** repeats the sliding window for every interior position.
- **Step 5** copies $y_1$ and $y_9$ unchanged into $z_1$ and $z_9$, because a window of three does not exist at the endpoints. **This is why the smoothed series always has the same length as the original.**
- Because the median is a robust statistic, a single spike cannot survive into $z$: the value 61 at $t=6$ is damped to 55.

**The same series plotted** (this is the "original value and smoothed value in line chart" the notes ask for):

```python
import matplotlib
matplotlib.use('Agg')          # only needed when running headless
import matplotlib.pyplot as plt
from statistics import median

y = [38, 44, 40, 52, 47, 61, 55, 49, 58]
z = list(y)
for i in range(1, len(y) - 1):
    z[i] = median(y[i - 1:i + 2])
z[0], z[-1] = y[0], y[-1]

fig, ax = plt.subplots(figsize=(7, 3.5))
ax.plot(range(1, len(y) + 1), y, '-o', label='original value')
ax.plot(range(1, len(y) + 1), z, '-s', label='smoothed value')
ax.set_xlabel('t'); ax.set_ylabel('y'); ax.grid(alpha=0.3); ax.legend()
ax.set_title('Median-of-three smoothing (illustrative data)')
plt.show()
```

### 8.8 Residuals in the time-series setting (p.15)

> Examining the residuals **between original data and smoothed** is said rough. Residuals are the **general level of variability of data over and above accounted to fit provided by the smoothed line**. Residuals shown as a **histogram** will describe the **magnitude and the shape** of their distribution. Residuals represent negligible random error and will not disturb the main patterns in the data; by removing them, [one] shows that the residuals are **small in relation to the original data**, **fairly symmetrical**, **centered on zero** and **devoid of outliers**.

> [!note] Correction
> "Examining the residuals between original data and smoothed **is said rough**" is ungrammatical in the source and almost certainly damage; the intended sense is "is said [to show] the **roughness** [left after smoothing]". The sentence is rendered above only in substance.

**The four criteria the source says good residuals must meet** — this is the memorable exam list:

| # | Criterion (source wording) |
|---|---|
| 1 | **small in relation to the original data** |
| 2 | **fairly symmetrical** |
| 3 | **centered on zero** |
| 4 | **devoid of outliers** |

Note the continuity with §5.9: the same word *residual* means "observed minus predicted" in both places — here the "predicted value" is the **smoothed** value.

### 8.9 Refinements (p.16)

> To produce better smooths [we use] the design[ed] refinement. **First and last values in a time series might also be smoothed**; it is helpful to introduce a convenient special notation $y_1, y_2, \ldots y_N$, or $y_t$; in general, $y_t$ refers to the **value of the quantity, $y$, recorded at time $t$**. It is conventional to code $t$ from **1 to $N$**, the total period of observation. **Smoothed values for times 2 and 3**, which we will call $z_2$, and $z_3$.

**The notation contract:**

| Symbol | Meaning |
|---|---|
| $y_t$ | the value of quantity $y$ recorded at time $t$ |
| $t = 1, \ldots, N$ | times are coded from 1 to $N$, the total number of observation periods |
| $z_t$ | the **smoothed** value at time $t$ (e.g. $z_2$, $z_3$) |
| $y_1, \ldots, y_N$ | the whole original series |

**The problem being solved:** §3.5.5 step 5 ("copy on the two endpoint values") leaves $z_1$ and $z_N$ unsmoothed — a blemish at both ends of the line. **Refinements** address exactly this: "**first and last values in a time series might also be smoothed**", using the convenient $y_t$ / $z_t$ notation to say so precisely.

> [!warning] Not sufficiently covered in the provided notes
> §3.5.7 is **four lines**. It **announces** that the endpoints "might also be smoothed" but **supplies no method, no rule and no formula** for doing it. The $y_t / z_t$ notation and the $1 \dots N$ time coding are the only fully specified content.

---

## 9. Important Exam Points (unit-wide)

- Univariate analysis is **step 2**; **variable identification** is step 1, and it splits **predictor-input** from **target-output** variables. Its stated purpose is to **highlight missing and outlier values**. (p.1)
- The **two organizing concepts** of data analysis are **cases** (basic units of analysis, objects in the collection) and **variables** (facts varying across cases). (p.1)
- **NSSEC** is a **variable**, not a sixth class: the 6th category "Routine occupations" is missing from the notes, and `-6` in the table is a **missing-value code**. (p.2–3)
- Missing-value codes: **`-1`, `-9`** = respondent did not answer; **`.` (dot)** = data **not collected** because of a characteristic issue, e.g. **age below 10 years**. (p.3)
- **Bar chart** definition: bar length ∝ number of cases in the category. (p.3)
- A histogram lets you read **four aspects**: **level, spread, shape, outliers**. One peak = **unimodal**. (p.5)
- **SPSS** = three windows: **Data Editor, Output, Syntax**. Nothing more. (p.6)
- **Ten numerical summaries**: mean, median, mode, percentile, quartiles (five-number summary), standard deviation, variance, mid spread, proportion, residuals. **Only six are defined.** (p.6)
- **Mean** = point of balance / most typical value; $\bar{x} = \sum x / n$; $\bar{x}$ of 1…7 is **4**. (p.6)
- **Median** = the middle point with half the data each side; **the formulas are missing from the notes**. (p.6)
- **Mode** = the most commonly occurring value; for `[1,2,2,2,3,3,4,5,6]` it is **2**. (p.7)
- **Variance** = the SD calculation **but in squared units**. (p.7)
- **Five-number summary** = minimum + four quartiles: **min, 25th, 50th, 75th, 100th percentile**. **Highly useful for skewed data.** (p.7)
- **SD**: how far data are from the mean. **Small = consistent/close to the mean; large = highly varied.** (p.7)
- **Residual** = **observed data value minus predicted value**. (p.7, p.15)
- **Scaling** fits data to a scale like 0–100 or 0–1; needed for methods based on **how far apart data points are** — **SVM** and **KNN**, where a change of "1" in any feature carries equal importance. (p.8)
- **"Data are produced, not given"** — three goals of transformation: **more amenable to analysis, promote comparability, focus attention on differences**. (p.8)
- **Multiplying/dividing has a more powerful effect than adding/subtracting**; it scales the whole variable "like a piece of elastic". (p.8)
- **Standardizing**: $y = (x - \bar{x})/\sigma$ gives a set with **mean 0 and SD 1**. Source example: $(20.7 - 10)/5 = 2.14$. (p.9)
- The source's SD formula divides by `count(x)` — that is the **population** SD, $\sigma$, not the sample SD with $n-1$. (p.9)
- **Gaussian** = the **shape** feature of distributions; bell curve; values more likely **around the mean over extremes**; fits age, height, test-scores, IQ, sum of two dice. (p.9)
- **Social Attitudes Survey (Park et al., 2004)**: comfortable **24% → 40%**; hard to cope **25% → 16%**, from 1983 to the early 1990s. (p.10)
- **Wealth = stock; income = flow**; **capital gain** = profit from selling an asset that has risen in value. (p.11)
- **Three income types**: **earned** (work), **unearned** (ownership), **transfer** (entitlement). (p.11)
- **Four methodological problems**: how income is defined; what the unit of measurement is; what time period; what data sources. (p.11)
- **Unit of analysis = the household**; **equivalence scale** weights members by age and circumstance, sums to an equivalence number, and divides into disposable income to give **equivalized disposable income**. (p.11)
- **Four income stages**: **original → gross → disposable → post-tax**. (p.11–12)
- **Lorenz curve** = **cumulative income shares vs cumulative % of population**, counted from the **lowest** income upward. (p.12)
- **Scale independence**: inequality should **decline** when everyone gains a large equal sum; practical fix = **log income first**. (p.12)
- **Principle of transfers**: inequality should decline whenever money moves **from rich to poor**. (p.12)
- **Decile ratio** = upper decile ÷ lower decile. (p.12)
- **Gini** = area ratio between the Lorenz curve and the equality line over the total triangle area; **0 = perfect equality, 1 = perfect inequality**, sometimes **×100**. (p.12)
- **Atkinson** makes **social value judgments explicit** and weights the **bottom** of the distribution; **90/10 ratio** = $y_{90}/y_{10}$ highlights the **extremes**. (p.12)
- **Time series**: $X = F(t)$; four components **stationary, trend, seasonality, cycle**. **Seasonality has a fixed period; cycle does not.** (p.12–14)
- **Smoothing** identifies trends and removes fluctuations; used in **ecology, meteorology, economics**. (p.14)
- The 5-step median-of-three procedure is the one fully-specified technique in the unit — learn it verbatim. (p.15)
- **Residuals** should be **small, symmetrical, centred on zero, devoid of outliers**. (p.15)
- **Notation**: $y_t$ = value at time $t$; $t = 1 \dots N$; $z_t$ = smoothed value. (p.16)

---

## 10. Self-test questions

1. What are the two organizing concepts of data analysis, and how do they differ?
2. What does the source give as the purpose of univariate analysis, and where does it sit in the data-exploration process?
3. Explain the three missing-value codes used in the 2005 GHS specimen table.
4. Why is `Drinking classification` an ordinal variable but `Sex` is nominal?
5. What is a bar chart, formally?
6. List the four aspects of a distribution a histogram lets you examine.
7. Name SPSS's three windows. Then say what the notes do **not** contain about SPSS.
8. List the ten numerical summaries named in §3.2, and identify which are never defined.
9. Define the mean, and state the mean of 1, 2, 3, 4, 5, 6, 7.
10. What is wrong with the source's treatment of the median?
11. What is the mode of `[1, 2, 2, 2, 3, 3, 4, 5, 6]`?
12. List the five components of the five-number summary, and state why the source calls it useful for skewed data.
13. How does the source define variance, and how does it relate to standard deviation?
14. Define a residual.
15. Distinguish scaling from standardizing, and give the source's motivation for scaling.
16. What are the three goals of transforming data, according to "Data are produced, not given"?
17. State the standardization formula and the worked example in the notes. What do the three steps of the example represent?
18. In the formula $\sigma = \sqrt{\sum(x-\bar{x})^2/\text{count}(x)}$, is $\sigma$ a population or a sample standard deviation? Why does the wording matter?
19. What is $X = F(t)$?
20. Name the four components of a time series and state the one distinction the source draws between seasonality and cycle.
21. Give the source's four criteria for judging a set of residuals.
22. State the five-step recommended smoothing procedure.
23. Why does step 5 of the smoothing procedure copy the endpoint values, and what does §3.5.7 propose to do about it?
24. What does the British Social Attitudes Survey show about prosperity between 1983 and the early 1990s?
25. Distinguish wealth from income, and define capital gain.
26. Give the three types of income and the criterion that separates each.
27. List the four methodological problems in the distribution of income.
28. What is an equivalence scale and what does it produce?
29. Put the four income stages in order and state what is added and deducted at each step.
30. How is a Lorenz curve constructed?
31. What is scale independence, and what practical technique does the source recommend?
32. State the principle of transfers, and define the decile ratio.
33. State the Gini coefficient's range and explain its geometric meaning. What is missing from the notes about it?
34. What criticism of the Gini does Atkinson address, and what is the 90/10 percentile ratio?

<details>
<summary><strong>Answers (click to reveal)</strong></summary>

1. **Cases** and **variables**. Cases are the basic units of analysis — objects in the collection. Variables are facts that vary across cases.
2. It is the **second** step, after **variable identification** (predictor-input vs target-output). Its purpose is to **highlight missing and outlier values**.
3. **`-1`** and **`-9`** = missing value, respondent did not answer. **`.` (dot)** = data **not collected** because of a characteristic issue, e.g. the person is below 10 years of age.
4. Drinking classification is **ranked** — five ordered categories — so the order carries information. Sex's `1`/`2` are arbitrary labels with no order, so only identity is carried.
5. A visual display in which bars represent each category of a variable such that **the length of the bar is proportional to the number of cases in the category**.
6. **Level, spread, shape, outliers**. A distribution with one peak is **unimodal**.
7. **Data Editor, Output, Syntax.** What the notes lack: any **menu path, procedure, syntax command, chart, or output**. The section stops after naming the windows.
8. Mean, median, mode, percentile, quartiles (five-number summary), standard deviation, variance, mid spread, proportion, residuals. **Never defined: mid spread, proportion, percentile** (median only partially).
9. $\bar{x} = \frac{\sum x}{n} = \frac{28}{7} = 4$. The source states "the mean is 4", confirmed by execution.
10. The notes say "There are two formulas to compute the median… depends on n if it's even or odd" and then **supply neither formula**. The odd-$n$ and even-$n$ cases are missing from the source.
11. **2** — it occurs three times, more than any other value.
12. Minimum; 25th percentile (lower quartile); 50th percentile (median); 75th percentile (upper quartile); 100th percentile (maximum). It is useful for skewed data because the median and quartiles **resist outliers**, unlike the mean.
13. Variance is the **same calculation as the standard deviation but stays in squared units** — the SD formula before the square root.
14. The **observed data value minus the predicted value** — equivalently, the difference between a data point and the observed typical/average value.
15. **Scaling** fits data to a fixed range like 0–100 or 0–1. **Standardizing** forces mean 0 and SD 1. Scaling is motivated by methods built on **how far apart data points are** — **SVM** and **KNN** — where a change of "1" in any numeric feature must carry equal importance.
16. To make the numbers **more amenable to analysis**; to **promote comparability**; to **focus attention on differences**.
17. $y = \dfrac{x - \text{mean}}{\text{standard\_deviation}}$. The example is $y = \frac{20.7 - 10}{5} = \frac{10.7}{5} = 2.14$. Interpretation: the value is **10.7 units above the mean**; the spread is **5 units**; so the value sits **2.14 standard deviations above the mean**.
18. **Population.** The formula divides by `count(x)`, i.e. $n$, not $n-1$. The naming matters because the sample SD (÷$(n-1)$) is a slightly **larger** number — on the GHS alcohol column, 106.876 (population) vs 113.359 (sample). Call it the **population standard deviation** to be accurate.
19. It is the mathematical representation of a time series: the values $X_1, X_2, \ldots$ of a variable $X$ recorded at times $t_1, t_2, \ldots$, written as $\boxed{X = F(t)}$.
20. **Stationary, Trend, Seasonality, Cycle.** Seasonality's time period is **known/fixed**; in a cycle it is **not fixed** — the pattern simply recurs whenever data rises and falls.
21. **Small in relation to the original data; fairly symmetrical; centred on zero; devoid of outliers.** Plotted as a histogram, residuals also reveal their **magnitude** and **shape**.
22. **1.** Plot the data first — smoothing may not be required. **2.** List times and data in two adjacent columns, rescaling/relocating to minimise effort; judicious cutting or rounding reduces work. **3.** Record the median of three consecutive values alongside the middle value. **4.** Pass through the data, recording medians of three as many times as required. **5.** Copy on the two endpoint values.
23. A window of **three** cannot be formed at $t=1$ or $t=N$, so there is no median to record there. §3.5.7 says the first and last values **might also be smoothed**, using the $y_t$ / $z_t$ notation with $t$ coded 1 to $N$.
24. In **1983**, 24% said they were living comfortably and 25% found it difficult or very difficult to cope. By the **early 1990s**, **40%** were comfortable and only **16%** found it hard to cope — comfortable up 16 points, hard-pressed down 9 points.
25. **Wealth** is measured in pounds — a **stock** of valued goods owned, regardless of whether it is growing or declining. **Income** is pounds **per given period** — a **flow** of revenue over time. **Capital gain** is the profit obtained by selling an asset that has increased in value since it was obtained.
26. **Earned** income (employment or self-employment) — criterion: **work**. **Unearned** income (ownership of investments, property, rent) — criterion: **ownership**. **Transfer** income (benefits and pensions, mainly governmental, e.g. alimony) — criterion: **entitlement, not work or ownership**.
27. (i) How should income be defined? (ii) What should be the unit of measurement? (iii) What should the time period considered? (iv) What sources of data are available?
28. A set of weights assigned to each household member **based on their age and circumstances**, summed to give the household's **total equivalence number**, then used to divide the household's disposable income to give **equivalized disposable income** — so households of different sizes can be compared.
29. **Original** → **Gross** → **Disposable** → **Post-tax**. Original = cash income of all members before tax deduction and before benefits. Gross = original **+ cash benefits and tax credits**. Disposable = gross **− income tax, Council tax, National Insurance contributions**. Post-tax = disposable **− indirect taxes**.
30. Build a **cumulative distribution counting in from one end only — from the lowest incomes upward**; compute the **cumulative percentage of the population** and the **cumulative share of total income**; plot the cumulative share of income against the cumulative percentage of the population. The result is the Lorenz curve.
31. Scale independence means the measure is **insensitive to scaling factors** — if everyone receives a large equal addition (the notes' example: three people on £5,000/£10,000/£15,000 each given £1 million), inequality should **decline**, because the differences become trivial. The recommended technique is to **log income data** before computing the spread summaries; then two distributions differing by a scale factor differ only in level.
32. Inequality should **decline whenever money is given by a rich person to a poor person**, regardless of how poor or how rich they are, and regardless of the amount transferred. The **decile ratio** is the ratio of the **upper decile to the lower decile**.
33. The Gini is the **ratio between the area between the Lorenz curve and the line of total equality and the total area in the triangle formed between the perfect equality and perfect inequality lines**. It **varies between 0 (perfect equality) and 1**, and is **sometimes multiplied by 100** for percentage form. **Missing from the notes: any algebraic formula, any finite-sample correction, and any worked example.**
34. The Gini is **not a value-free technical measure**: society cares more about inequality in the **lower half** of the distribution. **Atkinson's** measures let researchers and policymakers **make their social value judgments explicit** and **weight the bottom end** more heavily. The **90/10 percentile ratio** is $y_{90} \div y_{10}$ — the income of the 90th percentile over the income of the 10th — and highlights the gap between the **very rich and the very poor**.

</details>

---

## Appendix — source damage register

Every correction applied to this note, in one place.

| # | Location | Source text | Problem | Repair |
|---|---|---|---|---|
| 1 | p.1 heading | "3.0 **INNT**RODUCTION TO SINGLE VARIABLE" | double **N** typo in the original | corrected to *INTRODUCTION*, noted in §1 |
| 2 | p.1 table header | "NG-SES 5" | extraction mangling of **NSSEC** | written as **NSSEC** |
| 3 | p.2 | "pounds **tock**" | dropped **s** | "pounds **stock**" |
| 4 | p.3–5 | `datal=[hardlydrinkatall', ' drink alittel',"' drink moderate', drink lot',' drink heavy\`]` | broken quotes, stray backtick, spellings | valid list literal with the five categories |
| 5 | p.3–5 | `plt.bar(data l, data)` | space inside identifier | `plt.bar(datal, data)` |
| 6 | p.3–5 | backtick/quote mismatches in `xlabel`, `ylabel`, `title` | mismatched delimiters | delimiters repaired; `xlabel` value flagged as suspect |
| 7 | p.3–5 | `data = [6.3, 4, 1, 1]` vs 5 labels | **4 values, 5 labels — does not run** | flagged; `ValueError` reproduced; a working version rebuilt from the specimen table |
| 8 | p.5 | `np.random.normal(1 70, 10, 250)` | dropped decimal point | `1.70` |
| 9 | p.5 | `Import matplotlib.pyplot as plt` | capitalised keyword | lowercase `import` |
| 10 | p.6 | `np.mean([1,2,3,4,5,6,7 \|])` | stray `\|` | `[1,2,3,4,5,6,7]` |
| 11 | p.7 | `statistics.mode ([1,2,2,2,3,3,4,5,6)` | unbalanced bracket, no closing paren, `statistics` never imported | `mode([1, 2, 2, 2, 3, 3, 4, 5, 6])` with `from statistics import mode` |
| 12 | p.8 | "We should sense absolutely free to transform…" | lost **not** | "We should **not** feel absolutely free…" |
| 13 | p.9 | `y(x-mean) / standard_ deviation` | `=` and `/` dropped | `$y = (x-\text{mean})/\text{standard\_deviation}$` (as correctly printed 2 lines later) |
| 14 | p.9 | "the standard_deviation" with ÷`count(x)` | is the **population** SD | named the population standard deviation |
| 15 | p.12 | "£5,000, £1 0,000 and £15,00" | dropped digits | £5,000, **£10,000**, **£15,000** |
| 16 | p.12 | "at times $t,, t,..,$" | lost subscripts | $t_1, t_2, \ldots$ |
| 17 | p.15 | "early **990s**" | missing leading **1** | early **1990s** |
| 18 | p.15 | "**01**- absolutely certain not to vote" | stray leading **0** | **0–1** |
| 19 | p.16 | "the design[ed] refinement" | dropped letters | rendered as "designed" |

**Content that could not be recovered (images / absent from source):** the median formulas (p.6); the working bar-chart and pie-chart example and their output (p.3–5); the SPSS procedures and charts (p.6); the quantile-share figure and computation (p.11–12); the Lorenz curve figure and any Gini formula (p.12); the smoothing original-vs-smoothed line chart (p.14); the recorded-crime-rate unsmoothed/smoothed chart (p.15); the certainty-to-vote chart (p.15); the endpoint-smoothing rule (p.16). NSSEC category 6 is also absent from the printed list.

**Added by this note (clearly marked at each point):** `np.random.seed(42)` for reproducibility; the bar/pie working example rebuilt from the specimen table; the four-aspect analysis of the GHS alcohol column; the numpy percentile method note (the source prescribes none); the illustrative smoothing series; and all Mermaid diagrams, which are schematic renderings of the prose, not figures from the source.

---

## Questions for Unit III — Univariate Analysis

Source: `DEV Unit III UNIVARIATE ANALYSIS.pdf` (16 pp)

| Rank | Priority | Potential 15-mark question | Topics | Source | Answer lives in | Status |
|---|---|---|---|---|---|---|
| 1 | 🔴 Very High | **Explain distributions and variables: cases vs variables, variables on a household survey, and the four levels of measurement.** | Cases/variables; 2005 GHS; 4 scales | p.1–3 | §2–§3 | ⬜ |
| 2 | 🔴 Very High | **Explain the ten numerical summaries of level and spread.** ⚠️ *Mid spread, Proportion and Percentile are listed but never defined — see §6 audit table.* | Mean, median, mode, percentile, quartiles, SD, variance, mid spread, proportion, residuals | p.6–7 | §6 | ⬜ |
| 3 | 🔴 Very High | **Explain scaling and standardizing. Explain standardized variables with the formula and a worked example.** | Scaling; constants; standardization; $(20.7-10)/5=2.14$ | p.8–9 | §7 | ⬜ |
| 4 | 🔴 Very High | **Explain inequality: prosperity and inequality, income and wealth, and measuring income inequality with quantiles and quantile shares.** | Income vs wealth; 3 income types; 4-stage ladder; equivalence scale | p.10–11 | §8 | ⬜ |
| 5 | 🔴 Very High | **Explain cumulative income shares and Lorenz curves. Explain the Gini coefficient and alternative measures of inequality.** | Lorenz curve; scale independence; principle of transfers; Gini; Atkinson; 90/10 | p.12 | §8 | ⬜ |
| 6 | 🔴 Very High | **Explain smoothing time series: the components of a time series, smoothing techniques, residuals and refinements.** | 4 components; 5-step median-of-three; residuals; `y₁…y_N`, `z₂`, `z₃` | p.12–16 | §9 | ⬜ |
| 7 | 🟠 High | **Explain bar charts, pie charts and histograms for univariate data with Python code.** | `plt.bar`; `plt.pie`; `plt.hist`; 4 aspects of distribution | p.3–5 | §4 | ⬜ |
| 8 | 🟠 High | **Explain mean, median, mode and quartiles with the five-number summary.** ⚠️ **Median formulas are MISSING from the notes** — text promises them, they were an image. **Learn them separately.** | Mean; median; mode; five-number summary | p.6–7 | §6 | ⬜ |
| 9 | 🟠 High | **Explain variance and standard deviation with formulas and interpretation.** | Population SD; squared units; dispersion | p.7 | §6 | ⬜ |
| 10 | 🟠 High | **Explain adding or subtracting a constant, and multiplying or dividing by a constant, as data transformations.** | Shift vs scale; currency example | p.8 | §7 | ⬜ |
| 11 | 🟠 High | **Explain the Gaussian distribution and standardizing with respect to an appropriate base.** ⚠️ *3.3.4 heading/content mismatch — see the warning in the notes.* | Bell curve; 4-step standardization | p.9–10 | §7 | ⬜ |
| 12 | 🟡 Medium | **Explain using SPSS to produce bar charts, pie charts and histograms.** ⚠️ **GAP — the notes name only the 3 SPSS windows. No procedures exist. Learn the menus separately.** | SPSS Data Editor / Output / Syntax | p.6 | §5 | ⬜ |
| 13 | 🟡 Medium | **Explain the technique of smoothing using the median of three consecutive values, and how residuals are computed and interpreted.** | 5-step procedure; residual histogram | p.15 | §9 | ⬜ |
| 14 | ⚠️ GAP | **What are the formulas for the median for odd and even sample sizes?** | Median | p.6 (absent) | — **not in notes** | ⬜ |
| 15 | ⚠️ GAP | **Define mid spread and proportion, and explain how percentiles and quartiles are computed.** | Mid spread; proportion; percentile | p.6 (absent) | — **not in notes** | ⬜ |

---

---

## Formulas for Unit III

### 3.1 Mean

*Source: p.6 — described as "add all data values and divide by total number"*

$$\bar{X} = \frac{\sum x}{n}$$

| Symbol | Meaning |
|---|---|
| $\bar{X}$ | The mean — "the point of balance and most typical value for distributed data" |
| $\sum x$ | Sum of all data values |
| $n$ | Total number of data values |

*Source example (p.6):* `np.mean([1,2,3,4,5,6,7])` — the notes state the mean is **4**.
**Verified:** $\frac{1+2+3+4+5+6+7}{7} = \frac{28}{7} = 4.0$ ✓

---

### 3.2 Standardization — the three formulas

*Source: p.9 — all three are printed explicitly*

**The standardized value:**

$$y = \frac{x - \text{mean}}{\text{standard\_deviation}}$$

**The mean:**

$$\text{mean} = \frac{\sum x}{\text{count}(x)}$$

**The standard deviation (population form, as written in the notes):**

$$\text{standard\_deviation} = \sqrt{\frac{\sum (x - \text{mean})^{2}}{\text{count}(x)}}$$

| Symbol | Meaning |
|---|---|
| $y$ | The standardized value |
| $x$ | The observed value |
| `count(x)` | Number of values — the notes use the **population** divisor, not $n-1$ |

> **Interpretation.** After standardizing, the resulting set has **mean 0 and standard deviation 1**.

> [!warning] Source typo
> The notes first print `y(x-mean) / standard_ deviation` — missing the `y =`. Two lines later they give the correct form. Use the correct version.

---

### 3.3 Standardization — the worked example

*Source: p.9 — fully worked in the notes*

$$y = \frac{20.7 - 10}{5} = \frac{10.7}{5} = 2.14$$

| Step | Value |
|---|---|
| $x$ | 20.7 |
| mean | 10 |
| standard deviation | 5 |
| **Result** | **2.14** |

> **Interpretation.** A raw value of 20.7 lies **2.14 standard deviations above the mean** of 10, where the spread is 5.
>
> **Verified:** $(20.7-10)/5 = 10.7/5 = 2.14$ — the notes' arithmetic is internally consistent. ✓

---

### 3.4 Time series as a function

*Source: p.13*

$$X = F(t)$$

| Symbol | Meaning |
|---|---|
| $X$ | The variable being observed |
| $X_1, X_2, \dots$ | Values of $X$ at times $t_1, t_2, \dots$ |
| $t$ | Time |
| $F$ | The (unknown) generating function |

---

### 3.5 Ratio of the 90th to the 10th percentile income

*Source: p.12 — stated as a ratio, no algebra given*

$$\text{Alternative inequality measure} = \frac{\text{income at 90th percentile}}{\text{income at 10th percentile}}$$

> **Purpose (from the notes):** "better at highlighting change in inequality **at the extremes of the distribution**" — i.e. the gap between the very rich and the very poor.

---

---

## Formulas and content the notes do NOT give — Unit III

> [!danger] These are syllabus topics named in the PDF but never supported by it.
> Learn them from another source. The full cross-unit register is in [[Final-Revision-Checklist]].

| Missing formula / content | Where the notes fail | Why it matters |
|---|---|---|
| **Median**, odd and even $n$ | p.6 says "there are two formulas…" then stops | Trivial to learn; certain to appear |
| **Mid spread** (IQR) | Listed on p.6 among the ten summaries, never defined | One line of learning |
| **Proportion** | Listed on p.6, never defined | One line of learning |
| **Percentile** | Listed on p.6; five-number summary uses the names only | Expected for any statistics paper |
| **Quartile / interquartile range** | Components named on p.7, no computation | Pairs with mid spread |
| **Variance** (as distinct from SD) | p.7 says only "same calculation but stays in squared units" | $s^2 = \text{SD}^2$ |
| **Gini coefficient** | p.12 verbal/geometric definition only | Lorenz area ratio is expected |
| **Lorenz curve** construction | p.12 is 5 lines of prose | Plot cumulative % population vs cumulative % income |

---

## Diagrams for Unit III

### D15 · Univariate analysis workflow — `flowchart TD`
*Unit III §1 · source p.1*

```
Dataset --> Identify predictor & target (Step 1)
        --> UNIVARIATE ANALYSIS (Step 2)
        --> highlight MISSING values
        --> highlight OUTLIER values
```

---

### D16 · Levels of measurement — `flowchart BT`
*Unit III §3 · source p.3 — note bottom-to-top: least → most information*

```
   Ratio     (most information)
   Interval
   Ordinal
   Nominal   (least information)
```

---

### D17 · Five-number summary — `flowchart LR`
*Unit III §5.7 · source p.7*

```
   |----[Min]====[Q1 / 25th]====[Median / 50th]====[Q3 / 75th]====[Max]----|
        4 quartiles + minimum  =  the FIVE-NUMBER SUMMARY
```
> **⚠️** The notes list all five components but give **no worked numeric example**.

---

### D18 · Scaling vs Standardizing — `flowchart TD`
*Unit III §6.1 · source p.8–9*

```
SCALING:          fit within a specific scale (0-100, 0-1)
                  for SVM / KNN where "1" matters equally
STANDARDIZING:    y = (x - mean) / sd   ->   mean 0, sd 1
```

---

### D19 · The four-stage income ladder — `flowchart LR`
*Unit III §7.3 · source p.11 — fully supported*

```
ORIGINAL INCOME  -->  GROSS INCOME  -->  DISPOSABLE INCOME  -->  POST-TAX INCOME
  (cash, before      (+ cash benefits     (- income tax,         (- indirect
   tax/benefits)       & tax credits)       Council tax, NI)       taxes)
```
> Add deductions ↓ Add credits ↑ between the stages.

---

### D20 · Lorenz curve — `flowchart TD`
*Unit III §7.4 · source p.12*

```
   Income ^
          |        /  Line of perfect INEQUALITY
          |       /
          |      /   ___----  LORENZ CURVE (actual)
          |     /  _/
          |    / _/____
          |   / /        Line of perfect EQUALITY (diagonal)
          |  //
          | //
          +-----------------> Cumulative % of population
            0%            100%

   GINI = area between Lorenz curve and the equality line
        -------------------------------------------
         total area in the equality TRIANGLE
```
> **⚠️ Schematic only.** The notes give this verbal definition and **no formula, no numeric data**. The diagram is built from the prose, not from a source figure.

---

### D21 · Time-series components — `flowchart LR`
*Unit III §8.2 · source p.12–14 · also Unit V §10.2*

```
  OBSERVED = TREND + SEASONALITY + CYCLE + IRREGULAR
              |          |           |         |
           long-term  repeating   rises/falls  noise
           up/down    fixed period non-fixed
```
> **Trend vs Cycle (the exam distinction):** in *seasonality* the time period is **known/fixed**; in a *cycle* it is **not fixed**.

---

### D22 · Median-of-three smoothing — 5 steps — `flowchart TD`
*Unit III §8.7 · source p.15 — **fully supported, exam-ready***

```
1. Plot the data FIRST (arithmetic smoothing may not be needed)
2. List times and data in two adjacent columns; rescale/round to
   minimise writing and computational effort
3. Record the MEDIAN of 3 consecutive values alongside the middle value
4. Pass through the data, recording medians of 3 as many times as required
5. Copy on the two ENDPOINT values
```

---

---

## Related files

> [!note] Where to go next
> [[00-Master-Index]] · [[01-Syllabus-Coverage-Matrix]] · [[Final-Revision-Checklist]] ·
> [[README]]
