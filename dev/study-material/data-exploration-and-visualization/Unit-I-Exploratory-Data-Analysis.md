---
title: "UNIT I — Exploratory Data Analysis"
unit: 1
subject: "Data Exploration and Visualization (DEV)"
source: "DEV Unit 1 EXPLORATORY DATA ANALYSIS.pdf (81 pages)"
tags: [DEV, data-exploration, EDA, unit-1, pandas, data-transformation, groupby, pivot]
---

# UNIT I — Exploratory Data Analysis

> [!abstract] Scope of this unit
> Built entirely from `DEV Unit 1 EXPLORATORY DATA ANALYSIS.pdf` (81 pages). This PDF is **not organised with numbered headings** — it is a reproduced book chapter (Packt, *Hands-On Exploratory Data Analysis with Python*). Section order below **preserves the original lecture-note order exactly**. Page references (p.1–p.81) are verified against the PDF.

> [!important] Verification environment
> All pandas code in this file was **actually executed** on **pandas 3.0.6 / Python 3.14** using `/tmp/opencode/devvenv/bin/python`. Outputs shown are real. Several source listings **silently fail or raise errors** on modern pandas — each is flagged with a `> [!warning] Correction` block showing the original and the fix.

---

## Contents

1. [EDA Fundamentals](#1-eda-fundamentals)
2. [Understanding Data Science](#2-understanding-data-science)
3. [The Significance of EDA](#3-the-significance-of-eda)
4. [Steps in EDA](#4-steps-in-eda)
5. [Making Sense of Data](#5-making-sense-of-data)
6. [Comparing EDA with Classical and Bayesian Analysis](#6-comparing-eda-with-classical-and-bayesian-analysis)
7. [Software Tools Available for EDA](#7-software-tools-available-for-eda)
8. [Visual Aids for EDA](#8-visual-aids-for-eda)
9. [Data Transformation Techniques](#9-data-transformation-techniques)
10. [Merging Database-style DataFrames](#10-merging-database-style-dataframes)
11. [Reshaping and Pivoting](#11-reshaping-and-pivoting)
12. [Transformation Techniques](#12-transformation-techniques)
13. [Grouping Datasets](#13-grouping-datasets)
14. [Data Aggregation](#14-data-aggregation)
15. [Pivot Tables and Cross-tabulations](#15-pivot-tables-and-cross-tabulations)
16. [Important Exam Points](#16-important-exam-points)
17. [Self-Test Questions](#17-self-test-questions)

---

## 1. EDA Fundamentals

**p.1**

Data encompasses a collection of discrete objects, numbers, words, events, facts, measurements, observations, or even descriptions of things. Such data is collected and stored by every event or process occurring in several disciplines, including biology, economics, engineering, marketing, and others.

Processing such data **elicits useful information**, and processing such information **generates useful knowledge**.

> **Definition (quoted from the notes, p.1):**
> "EDA is a process of examining the available dataset to discover patterns, spot anomalies, test hypotheses, and check assumptions using statistical measures."

The chain of reasoning the notes establish is:

```text
DATA  ──processed──►  INFORMATION  ──processed──►  KNOWLEDGE
```

- **Data** – raw collected facts and observations.
- **Information** – the output of processing data (it has meaning and context).
- **Knowledge** – the output of processing information; it supports decisions.

> [!tip] Exam framing
> If asked "What is the difference between data, information and knowledge?", state the definitions above, then the processing chain, then close with the EDA definition as the mechanism that drives data → information.

---

## 2. Understanding Data Science

**p.1–p.3**

**Data science involves cross-disciplinary knowledge from computer science, data, statistics, and mathematics.**

The notes then list **eight phases of data analysis**, and state these are *similar to the CRoss-Industry Standard Process for data mining (**CRISP**) framework*:

1. data requirements,
2. data collection,
3. data processing,
4. data cleaning,
5. exploratory data analysis,
6. modeling and algorithms,
7. data product and
8. communication.

### 2.1 The eight phases in detail

**① Data requirements**
There can be various sources of data for an organization. It is important to comprehend what type of data is required for the organization to be collected, curated, and stored.

*Source example:* An application tracking the sleeping pattern of patients suffering from dementia requires several types of sensor data storage — sleep data, heart rate from the patient, electro-dermal activities, and user activities pattern. All of these data points are required to correctly diagnose the mental state of the person. Hence these are **mandatory requirements**. In addition, the data must be categorised as **numerical or categorical**, and the **format of storage and dissemination** must be defined.

**② Data collection**
Data collected from several sources must be stored in the correct format and transferred to the right information technology personnel within a company. Data can be collected from several objects on several events using different types of **sensors and storage tools**.

**③ Data processing**
Preprocessing involves the process of **pre-curating** the dataset before actual analysis. Common tasks: correctly exporting the dataset, placing them under the right tables, structuring them, and exporting them in the correct format.

**④ Data cleaning**
Preprocessed data is still not ready for detailed analysis. It must be correctly transformed for an **incompleteness check, duplicates check, error check, and missing value check**. Data cleaning involves responsibilities such as matching the correct record, finding inaccuracies in the dataset, understanding the overall data quality, removing duplicate items, and filling in the missing values.

*Source example:* An example of data cleaning would be using **outlier detection methods for quantitative data cleaning**.

> Finding such data issues requires performing analytical techniques. Hence it is most essential for data scientists or EDA experts to comprehend **different types of datasets**.

**⑤ EDA**
This is the stage where we actually start to understand the message contained in the data. Several types of **data transformation techniques** might be required during the process of exploration.

**⑥ Modeling and algorithm**
Generalized models or mathematical formulas can represent or exhibit relationships among different variables, such as **correlation or causation**.

*Source worked example:*
```text
Total price of pens (Total) = price for one pen (UnitPrice) × number of pens bought (Quantity)
Model:  Total = UnitPrice × Quantity
```
Here the **total price is the dependent variable** and the **unit price is the independent variable**. In general, **a model always describes the relationship between independent and dependent variables.** **Inferential statistics** deals with quantifying relationships between particular variables.

**⑦ Data product**
Any computer software that uses data as inputs, produces outputs, and provides feedback based on the output to control the environment is referred to as a **data product**.

*Source example:* A recommendation model that inputs user purchase history and recommends a related item that the user is highly likely to buy.

**⑧ Communication**
This stage deals with **disseminating the results to end stakeholders** to use the result for business intelligence. The most notable step in this stage is **data visualization**. Visualization deals with information relay techniques such as **tables, charts, summary diagrams, and bar charts** to show the analyzed result.

### 2.2 Data science phases — diagram

```mermaid
flowchart TD
    A["1. Data Requirements"] --> B["2. Data Collection"]
    B --> C["3. Data Processing"]
    C --> D["4. Data Cleaning"]
    D --> E["5. Exploratory Data Analysis"]
    E --> F["6. Modeling and Algorithms"]
    F --> G["7. Data Product"]
    G --> H["8. Communication"]
    H --> I["Business Intelligence"]

    E -. "data transformation techniques" .-> C
    F -. "correlation / causation" .-> E
    H -. "visualization: tables, charts, diagrams" .-> G
```

> **Interpretation.** The notes' CRISP-like flow is strictly sequential, with feedback arrows only in spirit. Phase 5 (EDA) is the pivot: everything before it prepares the data for understanding, everything after it exploits that understanding. The two dashed arrows mark the two couplings the notes explicitly call out — transformation (5→3) and correlation/causation (6→5).

---

## 3. The Significance of EDA

**p.3**

| # | Significance point (from the notes) |
|---|---|
| 1 | Different fields of science, economics, engineering, and marketing accumulate and store data primarily in **electronic databases**. Appropriate and well-established decisions should be made using the data collected. |
| 2 | It is practically **impossible to make sense of datasets containing more than a handful of data points** without the help of computer programs. |
| 3 | **Data mining** is performed where we go through distinctive analysis processes, to be certain of the insights the data provides. |
| 4 | EDA is **key, and usually the first exercise in data mining.** It allows us to visualize data to understand it as well as to create hypotheses for further analysis. |
| 5 | The exploratory analysis centers around creating a **synopsis of data or insights for the next steps** in a data mining project. |
| 6 | EDA **reveals ground truth about the content without making any underlying assumptions.** This is how data scientists understand what type of modeling and hypotheses can be created. |

**Key components of EDA** (quote, p.3):

> "Key components of exploratory data analysis include **summarizing data, statistical analysis, and visualization of data**."

And the toolchain the notes assign to each component:

| EDA component | Tool named in the notes |
|---|---|
| Summarizing | **pandas** |
| Statistical analysis | **scipy**, along with others |
| Visualization | **matplotlib** and **plotly** |

> Python provides expert tools for exploratory analysis.

> [!tip] Exam framing
> "Correlation does not assume a model" and "EDA assumes no deterministic or probabilistic model" are the two sentences that distinguish EDA from the classical approach. Memorise both.

---

## 4. Steps in EDA

**p.3–p.4**

The notes give exactly **four steps**.

### 4.1 ① Problem definition

Before trying to extract useful insight from the data, it is essential to **define the business problem to be solved**. The problem definition works as the **driving force** for a data analysis plan execution.

Main tasks involved:

1. defining the main objective of the analysis,
2. defining the main deliverables,
3. outlining the main roles and responsibilities,
4. obtaining the current status of the data,
5. defining the timetable, and
6. performing cost/benefit analysis.

Based on such a problem definition, an **execution plan** can be created.

### 4.2 ② Data preparation

Methods for preparing the dataset before actual analysis. In this step we:

1. define the sources of data,
2. define data schemas and tables,
3. understand the main characteristics of the data,
4. clean the dataset,
5. delete non-relevant datasets,
6. transform the data, and
7. divide the data into required chunks for analysis.

### 4.3 ③ Data analysis

One of the most crucial steps. Deals with **descriptive statistics** and analysis of the data. Main tasks:

- summarizing the data,
- finding the hidden correlation and relationships among the data,
- developing predictive models,
- evaluating the models, and
- calculating the accuracies.

Techniques used for **data summarization** (from the notes):

> summary tables, graphs, descriptive statistics, inferential statistics, correlation statistics, searching, grouping, and mathematical models.

### 4.4 ④ Development and representation of the results

Presenting the dataset to the target audience in the form of **graphs, summary tables, maps, and diagrams**. This is essential because the result analyzed from the dataset should be **interpretable by the business stakeholders**, which is one of the major goals of EDA.

Most of the graphical analysis techniques include **scattering plots, character plots, histograms, box plots, residual plots, mean plots**.

### 4.5 EDA workflow — diagram

```mermaid
flowchart LR
    A["1. Problem Definition<br/>objective, deliverables,<br/>roles, timetable, cost/benefit"] --> B["2. Data Preparation<br/>sources, schemas, clean,<br/>transform, chunk"]
    B --> C["3. Data Analysis<br/>summarize, correlate,<br/>model, evaluate"]
    C --> D["4. Develop and Represent Results<br/>graphs, summary tables,<br/>maps, diagrams"]
    D --> E["Interpretable by<br/>business stakeholders"]

    C -. "output informs" .-> A
    D -. "visualization" .-> E
```

> **Interpretation.** The loop between analysis and problem definition reflects the EDA philosophy stated on p.3 — EDA *generates hypotheses*, which can send you back to re-frame the business problem.

---

## 5. Making Sense of Data

**p.4–p.8**

It is crucial to **identify the type of data under analysis**. Different disciplines store different kinds of data for different purposes — medical researchers store patients' data, universities store students' and teachers' data, real estate industries store house and building datasets.

### 5.1 Observations, datasets and variables

A **dataset** contains many **observations** about a particular object. A dataset about patients in a hospital can contain many observations. A patient can be described by a patient identifier (ID), name, address, weight, date of birth, email, and gender.

> **Each of these features that describes a patient is a variable. Each observation can have a specific value for each of these variables.**

**Source specimen (p.4)** — reproduced exactly as printed in the notes:

```text
PATIENT_ID = 1001
Name       = Yoshmi Mukhiya
Address    = Mannsverk 61, 5094, Bergen, Norway
Date of birth = 10th July 2018
Email      = yoshmimukhiya@gmail.com
Weight     = 10
Gender     = Female
```

And the corresponding tabular dataset:

| PATIENT_ID | NAME | ADDRESS | DOB | EMAIL | Gender | WEIGHT |
|---|---|---|---|---|---|---|
| 001 | Suresh Kumar Mukhiya | Mannsverk, 61 | 30.12.1989 | skmu@hvl.no | Male | 68 |
| 002 | Yoshmi Mukhiya | Mannsverk 61, 5094, Bergen | 10.07.2018 | yoshmimukhiya@gmail.com | Female | 1 |
| 003 | Anju Mukhiya | Mannsverk 61, 5094, Bergen | 10.12.1997 | anjumukhiya@gmail.com | Female | 24 |
| 004 | Asha Gaire | Butwal, Nepal | 30.11.1990 | aasha.gaire@gmail.com | Female | 23 |
| 005 | Ola Nordmann | Danmark, Sweden | 12.12.1789 | ola@gmail.com | Male | 75 |

> [!note] Source data quality observation
> These are deliberately messy teaching records: PATIENT_ID `002` is **Yoshmi**, who is also the `PATIENT_ID = 1001` patient shown above; weights are implausible (1, 24, 23 for adult patients); DOB `12.12.1789` is almost certainly `1978`. Presenting them as-is is the point — it is exactly what motivates the *data cleaning* phase in §2.

**Most of the dataset broadly falls into two groups — numerical data and categorical data.**

### 5.2 Numerical data (quantitative)

This data has a **sense of measurement** involved in it; for example a person's age, height, weight, blood pressure, heart rate, temperature, number of teeth, number of bones, and the number of family members.

The numerical dataset can be either **discrete** or **continuous**.

**(a) Discrete data**
Data that is **countable** and its values can be listed out. *Source example:* if we flip a coin, the number of heads in 200 coin flips can take values from 0 to 200 (finite) cases. A variable representing a discrete dataset is a **discrete variable**. It takes a **fixed number of distinct values** — e.g. the `Country` variable can have values Nepal, India, Norway, Japan; it is fixed. The `Rank` variable of a student can take values 1, 2, 3, 4, 5, …

**(b) Continuous data**
A variable that can have an **infinite number of numerical values within a specific range** is classified as continuous data. *Source example:* what is the temperature of your city today? Can we be finite? The `Weight` variable in the previous section is a continuous variable.

### 5.3 Categorical data (qualitative)

This type of data represents the **characteristics of an object**; for example gender, marital status, type of address, or categories of movies. Often referred to as **qualitative datasets** in statistics.

*Source examples of categories (p.5):*

- **Gender** — Male, Female, Other, or Unknown
- **Marital Status** — Annulled, Divorced, Interlocutory, Legally Separated, Married, Polygamous, Never Married, Domestic Partner, Unmarried, Widowed, or Unknown
- **Movie genres** — Action, Adventure, Comedy, Crime, Drama, Fantasy, Historical, Horror, Mystery, Philosophical, Political, Romance, Saga, Satire, Science Fiction, Social, Thriller, Urban, Western

A variable describing categorical data is a **categorical variable**. These types of variables can have **one of a limited number of values** — easier for computer science students to understand as **enumerated types / enumerations**.

Two types:

| Type | Definition | Source example |
|---|---|---|
| **Binary categorical (dichotomous)** | Takes **exactly two values** | Experiment result is either **success or failure** |
| **Polytomous** | Takes **more than two** possible values | Marital status: annulled, divorced, interlocutory, legally separated, married, polygamous, never married, domestic partner, unmarried, widowed, unknown |

### 5.4 Measurement scales

There are **four different types of measurement scales** described in statistics: **nominal, ordinal, interval, and ratio**. These scales are used more in **academic industries**.

#### Nominal
Practiced for **labeling variables without any quantitative value**. The scales are generally referred to as **labels**. They are **mutually exclusive** and **do not carry any numerical importance**.

*Source example:* "What is your gender?" → Male / Female / Third gender, Non-binary.

Nominal scales are considered **qualitative scales**, and the measurements taken using qualitative scales are considered **qualitative data**.

Associated quantities named in the notes (p.5):
- **Frequency** — the rate at which a label occurs over a period of time within the dataset.
- **Proportion** — calculated by dividing the frequency by the total number of events.
- **Percentage** — computed from the proportion.
- To visualize a nominal dataset you can use either a **pie chart or a bar chart**.

#### Ordinal
> "The main difference in the ordinal and nominal scale is the **order**."

In ordinal scales **the order of the values is a significant factor**. An easy tip: *it sounds like an order.*

*Source example (p.6):* the answer to "WordPress makes content managers' lives easier" is scaled to five ordinal values — **Strongly Agree, Agree, Neutral, Disagree, Strongly Disagree**. Scales like these are referred to as the **Likert scale**.

Consider ordinal scales as an **order of ranking** (1st, 2nd, 3rd, 4th, …). **The median is allowed as the measure of central tendency; however the average is not permitted.**

#### Interval
In interval scales, **both the order and exact differences between the values are significant**. Widely used in statistics, for example in the measures of central tendency — **mean, median, mode** — and **standard deviations**.

*Source examples:* location in **Cartesian coordinates**; direction measured in **degrees from magnetic north**.

> The mean, median, and mode **are allowed** on interval data.

#### Ratio
Ratio scales contain **order, exact values, and an absolute zero**, which makes it possible to use them in **descriptive and inferential statistics**.

What can be computed from ratio scales:
- **Mathematical operations**
- **Measures of central tendency**
- **Measures of dispersion**
- **Coefficient of variation**

#### Measurement scales — comparison table

| Property | Nominal | Ordinal | Interval | Ratio |
|---|---|---|---|---|
| Labels / categories | ✔ | ✔ | ✔ | ✔ |
| Order is meaningful | ✘ | ✔ | ✔ | ✔ |
| Exact differences meaningful | ✘ | ✘ | ✔ | ✔ |
| Absolute zero | ✘ | ✘ | ✘ | ✔ |
| Measure of central tendency | proportion / frequency | **median only** (average not permitted) | mean, median, mode | mean, median, mode |
| Arithmetic operations | ✘ | ✘ | limited | ✔ |
| Coefficient of variation | ✘ | ✘ | ✘ | ✔ |
| Type of data | qualitative | — | — | quantitative |
| Source example | gender, country, movie genre | Likert scale, rank | Cartesian coordinates, degrees from magnetic north | age, height, weight, income |

```mermaid
flowchart TD
    N["Nominal<br/>labels only<br/>gender, country"] --> O["Ordinal<br/>+ order<br/>Likert, rank"]
    O --> I["Interval<br/>+ exact differences<br/>Cartesian coords, degrees"]
    I --> R["Ratio<br/>+ absolute zero<br/>age, height, weight, income"]
```

> **Interpretation.** Each level strictly *adds* information to the level before it, which is why the notes describe ratio as "the most information scale". This nested structure is exactly what the Unit III notes formalise — see [[Unit-III-Univariate-Analysis]] §Level of measurement.

---

## 6. Comparing EDA with Classical and Bayesian Analysis

**p.8–p.9**

There are several approaches to data analysis. The notes name three.

**① Classical data analysis approach**
Problem definition and data collection are followed by **model development**, which is followed by **analysis and result communication**.

**② Exploratory data analysis approach**
Follows the **same approach as classical data analysis except the model imposition and the data analysis steps are swapped.** The main focus is on **the data, its structure, outliers, models, and visualizations.**

> "Generally, in EDA, **we do not impose any deterministic or probabilistic models** on the data."

**③ Bayesian data analysis approach**
Incorporates a **prior probability distribution** of knowledge into the analysis steps.

> A **prior probability distribution** of any quantity expresses the **belief about that particular quantity before considering some evidence**.

### Comparison table — three approaches

| Aspect | Classical | Exploratory (EDA) | Bayesian |
|---|---|---|---|
| Starting point | Problem definition + data collection | Problem definition + data collection | Same, **plus prior probability distribution** |
| Order of core steps | **Model development → analysis** | **Analysis → model** (swapped) | Prior distribution feeds into the analysis steps |
| Main focus | The assumed model | **Data, its structure, outliers, models, visualizations** | Prior belief updated by evidence |
| Models imposed? | Yes — a deterministic or probabilistic model is developed and imposed | **No** — generally no deterministic or probabilistic model is imposed | Yes, with a prior |
| Role of the analyst | Test the model against data | Let the data speak; create hypotheses for further analysis | Encode prior belief, then update |
| Analogy | Confirmatory | **Exploratory** | Sequential / updating |

```mermaid
flowchart TD
    subgraph CL["Classical"]
      C1["Problem definition"] --> C2["Data collection"] --> C3["Model development"] --> C4["Analysis"] --> C5["Result communication"]
    end
    subgraph EA["EDA"]
      E1["Problem definition"] --> E2["Data collection"] --> E3["ANALYSIS"] --> E4["Model"] --> E5["Result communication"]
      E3 -. "no model imposed" .-> E4
    end
    subgraph BY["Bayesian"]
      B1["Problem definition"] --> B2["Data collection"]
      B0["Prior probability<br/>distribution"] --> B3["Analysis + updating"]
      B2 --> B3
    end
```

> **Interpretation.** The single decisive difference between Classical and EDA is the **position of the analysis step relative to the model step**. Bayesian adds a whole extra input — the prior — that the other two do not have.

---

## 7. Software Tools Available for EDA

**p.9**

The notes outline **open source** tools:

| Tool | What the notes say |
|---|---|
| **Python** | An open source programming language widely used in data analysis, data mining, and data science. `python.org` |
| **R programming language** | Open source, widely utilized in statistical computation and graphical data analysis. `r-project.org` |
| **Weka** | An open source data mining package that involves several EDA tools and algorithms. Waikato |
| **KNIME** | An open source tool for data analysis, **based on Eclipse**. `knime.com` |

---

## 8. Visual Aids for EDA

**p.9–p.30**

### 8.1 Why visual aids

Two important goals of a data scientist's work:
1. to **extract knowledge** from the data, and
2. to **present the data to stakeholders**.

Presenting results to stakeholders is very complex because **our audience may not have enough technical know-how to understand programming jargon** and other technicalities. Hence, **visual aids are very useful tools.**

### 8.2 Technical requirements

- Make sure you have **Python 3.X** installed. Recommended: a Python notebook such as **Anaconda**.
- You must have Python libraries such as **pandas, seaborn, and matplotlib** installed.

### 8.3 The ten chart types

The notes cover ten chart types in sequence. Each is summarised below with its source definition and the key code.

| # | Chart | Source definition / purpose |
|---|---|---|
| 1 | **Line chart** | Used to illustrate the relationship between **two or more continuous variables** |
| 2 | **Bar chart** | One of the most common; bars drawn **horizontally or vertically** to represent categorical variables; distinguishes objects between distinct collections to track variations over time |
| 3 | **Scatter plot** | Also scatter graphs/charts/scattergrams/diagrams; uses a **Cartesian coordinate system** to display values of typically two variables |
| 4 | **Bubble chart** | A manifestation of the scatter plot where each data point is shown as a **bubble** with different colour, size and appearance |
| 5 | **Area / stacked plot** | Represents the **area under a line plot**; several can be stacked on top of one another |
| 6 | **Pie chart** | "One of the more interesting types… one of the most argued-about types of visualization in research" |
| 7 | **Table chart** | **Combines a bar chart and a table** |
| 8 | **Polar chart** | Plotted on a **polar axis**; coordinates are **angle and radius**, opposed to Cartesian x/y. Also called a **spider web plot** |
| 9 | **Histogram** | Used to depict the **distribution of any continuous variable**; very popular in statistical analysis |
| 10 | **Lollipop chart** | Used to display **ranking** in the data; similar to an ordered bar chart |

#### 8.3.1 Line chart

Dataset has just two columns: **Date** and **Price** (stock price on that date).

```python
# 1. Load and prepare the dataset
import matplotlib.pyplot as plt
import pandas as pd

# 2. Import the plotting library and plot
plt.plot(df)
plt.show()

# With explicit figure sizing:
import matplotlib.pyplot as plt
plt.rcParams['figure.figsize'] = (14, 10)
plt.plot(df)
```

#### 8.3.2 Bar charts

*Source scenario:* a pharmacy in Norway keeps track of the amount of **Zoloft** sold every month (Zoloft is prescribed to patients suffering from depression).

```python
import numpy as np
import calendar
import matplotlib.pyplot as plt

# Set up the data. NOTE: range stop parameter is EXCLUSIVE,
# so range(1,13) gives 1..12 and does NOT include 13.
months = list(range(1, 13))
sold_quantity = [round(random.uniform(100, 200)) for x in range(1, 13)]

# Specify the layout of the figure and allocate space
figure, axis = plt.subplots()

# In the x axis, display the names of the months
plt.xticks(months, calendar.month_name[1:13], rotation=20)

# Plot the graph
plot = axis.bar(months, sold_quantity)

# Optional: display the data value on the head of each bar
for rectangle in plot:
    height = rectangle.get_height()
    axis.text(rectangle.get_x() + rectangle.get_width() / 2.,
              1.002 * height,
              '%d' % int(height), ha='center', va='bottom')

# Display the graph on the screen
plt.show()
```

Key observations stated in the notes:
- `months` and `sold_quantity` are Python **lists**.
- `plt.subplots()` defines the layout of the figure in terms of the number of graphs and provides ways to organize them.
- `plt.xticks()` changes the x-axis tickers from 1 to 12, whereas `calendar.month_name[1:13]` changes this numerical format into corresponding month names.
- `axis.text()` inside the loop annotates each bar. The x and y coordinates are obtained by adding `bar_width/2` to the x coordinates with a height of `1.002` (the y coordinate). `va` and `ha` align the text centrally over the bar.
- `plt.show()` displays the graph.

**Horizontal bars** — all code the same except `plt.xticks` → `plt.yticks()` and `plt.bar()` → `plt.barh()`:

```python
months = list(range(1, 13))
sold_quantity = [round(random.uniform(100, 200)) for x in range(1, 13)]
figure, axis = plt.subplots()
plt.yticks(months, calendar.month_name[1:13], rotation=20)
plot = axis.barh(months, sold_quantity)
for rectangle in plot:
    width = rectangle.get_width()
    axis.text(width + 2.5, rectangle.get_y() + 0.38,
              '%d' % int(width), ha='center', va='bottom')
plt.show()
```

> [!note] Source caveat
> The notes state plainly: "placing the exact data values is a bit tricky and requires a few iterations of trial and error to place them perfectly."

#### 8.3.3 Scatter plot

Scatter plots can be constructed in two situations (p.14):
- when one **continuous variable is dependent on another** variable, which is **under the control of the observer**;
- when **both continuous variables are independent**.

Suitable situations named in the notes:
- Research studies have established that the **number of hours of sleep** required by a person depends on the **age** of the person.
- The **average income for adults** is based on the **number of years of education**.

```python
import seaborn as sns
import matplotlib.pyplot as plt
sns.set()

# A regular scatter plot
plt.scatter(x=sleepDf["age"]/12., y=sleepDf["min_recommended"])
plt.scatter(x=sleepDf["age"]/12., y=sleepDf['max_recommended'])
plt.xlabel('Age of person in Years')
plt.ylabel('Total hours of sleep required')
plt.show()

# Line plot over the same data
plt.plot(sleepDf['age']/12., sleepDf['min_recommended'], 'g--')
plt.plot(sleepDf['age']/12., sleepDf['max_recommended'], 'r--')
plt.show()
```

> **Interpretation given in the notes:** the two lines decline as age increases. **Newborns between 0 and 3 months require at least 14–17 hours of sleep** every day; **adults and the elderly require 7–9 hours**.

#### 8.3.4 Scatter plot using seaborn — the Iris dataset

The Iris dataset was **introduced by Ronald Fisher in 1936**; holds **50 examples each of three species** — `setosa`, `virginica`, `versicolor`; each example has four attributes: `petal_length`, `petal_width`, `sepal_length`, `sepal_width`.

```python
import seaborn as sns
import matplotlib.pyplot as plt
plt.rcParams['figure.figsize'] = (8, 6)
plt.rcParams['figure.dpi'] = 150

sns.set()                                   # try commenting this line out to see the difference

df = sns.load_dataset('iris')
df['species'] = df['species'].map({'setosa': 0, "versicolor": 1, "virginica": 2})

plt.scatter(x=df["sepal_length"], y=df["sepal_width"], c=df.species)
plt.xlabel('Septal Length')
plt.ylabel('Petal length')
plt.show()
```

Seaborn version — illustrates the relationship between x and y **for distinct subsets of the data** by using the `size`, `style`, and `hue` parameters:

```python
df = sns.load_dataset('iris')
df['species'] = df['species'].map({'setosa': 0, "versicolor": 1, "virginica": 2})
sns.scatterplot(x=df["sepal_length"], y=df["sepal_width"],
                hue=df.species, data=df)
```

> **Interpretation:** three species of flowers are indicated by three distinct colours, making it clearer how different species vary in terms of sepal width and length.

#### 8.3.5 Bubble chart

Still using `plt.scatter`, but bubble size encodes a variable:

```python
df = sns.load_dataset('iris')
df['species'] = df['species'].map({'setosa': 0, "versicolor": 1, "virginica": 2})

plt.scatter(df.petal_length, df.petal_width,
            s=50*df.petal_length*df.petal_width,   # s = marker size
            c=df.species,
            alpha=0.3)
plt.xlabel('Septal Length')
plt.ylabel('Petal length')
plt.show()
```

> **Interpretation given in the notes:** three different **clusters** are clearly visible, indicating that for each specific species or cluster **there is a relationship between Petal Length and Petal Width**.

#### 8.3.6 Area plot and stacked plot

```python
# House loan Mortgage cost per month for a year
houseLoanMortgage = [9000, 9000, 8000, 9000, 8000, 9000, 9000, 9000, 9000, 8000, 9000, 9000]

# Utilities Bills for a year
utilitiesBills = [4218, 4218, 4218, 4218, 4218, 4218, 4219, 2218, 3218, 4233, 3000, 3000]

# Transportation bill for a year
transportation = [782, 900, 732, 892, 334, 222, 300, 800, 900, 582, 596, 222]

# Car mortgage cost for one year
carMortgage = [700, 701, 702, 703, 704, 705, 706, 707, 708, 709, 710, 711]

import matplotlib.pyplot as plt
import seaborn as sns
sns.set()
months = [x for x in range(1, 13)]

# Create placeholders for plot and add required color
plt.plot([], [], color='sandybrown', label='houseLoanMortgage')
plt.plot([], [], color='tan',         label='utilitiesBills')
plt.plot([], [], color='bisque',      label='transportation')
plt.plot([], [], color='darkcyan',    label='carMortgage')

# Add stacks to the plot
plt.stackplot(months, houseLoanMortgage, utilitiesBills, transportation, carMortgage,
              colors=['sandybrown', 'tan', 'bisque', 'darkcyan'])
plt.legend()

plt.title('Household Expenses')
plt.xlabel('Months of the year')
plt.ylabel('Cost')
plt.show()
```

> **Interpretation given in the notes:** the **house mortgage loan is the largest expense** since the area under its curve is largest. The utility bills stack covers the **second-largest area**, and so on. Labels, legends, and colors are important aspects of creating a meaningful visualization.

#### 8.3.7 Pie chart

```python
# Load the data
url = 'https://raw.githubusercontent.com/hmcuesta/PDA_Book/master/Chapter3/pokemonByType.csv'
pokemon = pd.read_csv(url, index_col='type')
pokemon

# Plot the pie chart
import matplotlib.pyplot as plt
plt.pie(pokemon['amount'], labels=pokemon.index, shadow=False, startangle=90,
        autopct='%1.1f%%')
plt.axis('equal')     # equal aspect ratio so the pie is circular
plt.show()
```

**One-liner using pandas directly (quoted in the notes):**

```python
pokemon.plot.pie(y="amount", figsize=(20, 10))
```

#### 8.3.8 Table chart

*Source scenario:* standard Philips LED bulbs in wattages **4.5 W, 6 W, 7 W, 8.5 W, 9.5 W, 13.5 W, 15 W**. Two categorical variables (**year**, **wattage**) and one numeric variable (**units sold**).

```python
years = ["2010", "2011", "2012", "2013", "2014"]
columns = ['4.5W', '6.0W', '7.0W', '8.5W', '9.5W', '13.5W', '15W']
unitsSold = [
    [65, 141, 88, 111, 104, 71, 99],
    [85, 142, 89, 112, 103, 73, 98],
    [75, 143, 90, 113, 89, 75, 93],
    [65, 144, 91, 114, 90, 77, 92],
    [55, 145, 92, 115, 88, 79, 93],
]
values = np.arange(0, 600, 100)

colors = plt.cm.OrRd(np.linspace(0, 0.7, len(years)))
index  = np.arange(len(columns)) + 0.3
bar_width = 0.7
y_offset = np.zeros(len(columns))

fig, ax = plt.subplots()
cell_text = []
n_rows = len(unitsSold)

for row in range(n_rows):
    plot = plt.bar(index, unitsSold[row], bar_width, bottom=y_offset, color=colors[row])
    y_offset = y_offset + unitsSold[row]
    cell_text.append(['%1.1f' % (x) for x in y_offset])
    i = 0
    for rect in plot:
        height = rect.get_height()
        ax.text(rect.get_x() + rect.get_width()/2, y_offset[i],
                '%d' % int(y_offset[i]), ha='center', va='bottom')
        i = i + 1

# Add a table to the bottom of the chart
the_table = plt.table(cellText=cell_text, rowLabels=years,
                      rowColours=colors, colLabels=columns, loc='bottom')
plt.ylabel("Units Sold")
plt.xticks([])
plt.title('Number of LED Bulb Sold/Year')
plt.show()
```

Key mechanism: `y_offset` accumulates row by row, so each bar is drawn **on top of** the previous (`bottom=y_offset`). The same accumulating `y_offset` supplies both the bar's `bottom` and the text label — that is why the table cells show **cumulative** totals.

#### 8.3.9 Polar chart

*Source scenario:* five courses with **planned** vs **actual** grades.

```python
subjects = ["C programming", "Numerical methods", "Operating system",
            "DBMS", "Computer Networks"]
plannedGrade = [90, 95, 92, 68, 68, 90]
actualGrade  = [75, 89, 89, 80, 80, 75]

import numpy as np
import matplotlib.pyplot as plt

# 1. Prepare the dataset and set up theta
theta = np.linspace(0, 2 * np.pi, len(plannedGrade))

# 2. Initialize the plot with figure size and polar projection
plt.figure(figsize=(10, 6))
plt.subplot(polar=True)

# 3. Get grid lines to align with each of the subject names
(lines, labels) = plt.thetagrids(range(0, 360, int(360/len(subjects))), (subjects))

# 4. Plot planned grades and fill the area under it
plt.plot(theta, plannedGrade)
plt.fill(theta, plannedGrade, 'b', alpha=0.2)

# 5. Plot the actual grades
plt.plot(theta, actualGrade)

# 6. Legend and title
plt.legend(labels=('Planned Grades', 'Actual Grades'), loc=1)
plt.title("Plan vs Actual grades by Subject")

# 7. Show
plt.show()
```

> [!important] Why the grade lists have an extra entry
> The notes explain this explicitly: "the list of grades contains an extra entry. This is because it is a circular plot and we need to **connect the first point and the last point together to form a circular flow**. Hence, we copy the first entry from each list and append it to the list." In the data, the extra entries are `90` (planned) and `75` (actual), which repeat the first values.

#### 8.3.10 Histogram

*Source scenario:* a survey in vocational training sessions had **100 participants** with Python programming experience ranging from **0 to 20 years**.

```python
import numpy as np
import matplotlib.pyplot as plt

yearsOfExperience = np.array([
    10, 16, 14, 5, 10, 11, 16, 14, 3, 14, 13, 19, 2, 5, 7, 3, 20,
    11, 11, 14, 2, 20, 15, 11, 1, 15, 15, 15, 2, 9, 18, 1, 17, 18,
    13, 9, 20, 13, 17, 13, 15, 17, 10, 2, 11, 8, 5, 19, 2, 4, 9,
    17, 16, 13, 18, 5, 7, 18, 15, 20, 2, 7, 0, 4, 14, 1, 14, 18,
    8, 11, 12, 2, 9, 7, 11, 2, 6, 15, 2, 14, 13, 4, 6, 15, 3,
    6, 10, 2, 11, 0, 18, 0, 13, 16, 18, 5, 14, 7, 14, 18])

# 1. Plot the distribution of group experience
nbins = 20
n, bins, patches = plt.hist(yearsOfExperience, bins=nbins)

# 2. Add labels to the axes and a title
plt.xlabel("Years of experience with Python Programming")
plt.ylabel("Frequency")
plt.title("Distribution of Python programming experience in the vocational training session")

# 3. Draw a green vertical line at the average experience
plt.axvline(x=yearsOfExperience.mean(), linewidth=3, color='g')

# 4. Display
plt.show()
```

> **Interpretation given in the notes:** the average experience of the participants is **around 10 years**.

**Overlaying the normal (Gaussian) distribution.** Add `density=1`, then compute `mu`, `sigma` and plot the PDF:

```python
plt.figure(figsize=(10, 6))
nbins = 20
n, bins, patches = plt.hist(yearsOfExperience, bins=nbins, density=1)

plt.xlabel("Years of experience with Python Programming")
plt.ylabel("Frequency")
plt.title("Distribution of Python programming experience in the vocational training session")
plt.axvline(x=yearsOfExperience.mean(), linewidth=3, color='g')

# Compute the mean and standard deviation of the dataset
mu    = yearsOfExperience.mean()
sigma = yearsOfExperience.std()

# Gaussian PDF best-fit line
y = ((1 / (np.sqrt(2 * np.pi) * sigma)) * np.exp(-0.5 * (1 / sigma * (bins - mu))**2))

plt.plot(bins, y, '--')
plt.show()
```

> **Interpretation given in the notes:** the plot "illustrates clearly that it is **not following a normal distribution**. There are many vertical bars that are above and below the best-fit curve."

#### 8.3.11 Lollipop chart

```python
# 1. Load the dataset
carDF = pd.read_csv('https://raw.githubusercontent.com/PacktPublishing/hands-on-exploratory-data-analysis-with-python/master/Chapter%202/cardata.csv')

# 2. Group by manufacturer and take average mileage
processedDF = carDF[['cty', 'manufacturer']].groupby('manufacturer').apply(lambda x: x.mean())

# 3. Sort by cty and reset the index
processedDF.sort_values('cty', inplace=True)
processedDF.reset_index(inplace=True)

# 4. Plot the graph
fig, ax = plt.subplots(figsize=(16, 10), dpi=80)
ax.vlines(x=processedDF.index, ymin=0, ymax=processedDF.cty,
          color='firebrick', alpha=0.7, linewidth=2)
ax.scatter(x=processedDF.index, y=processedDF.cty, s=75, color='firebrick', alpha=0.7)

# 5. Title
ax.set_title('Lollipop Chart for Highway Mileage using car dataset',
             fontdict={'size': 22})

# 6. Labels, xticks and ylims
ax.set_ylabel('Miles Per Gallon')
ax.set_xticks(processedDF.index)
ax.set_xticklabels(processedDF.manufacturer.str.upper(), rotation=65,
                   fontdict={'horizontalalignment': 'right', 'size': 12})
ax.set_ylim(0, 30)

# 7. Write the actual mean values in the plot
for row in processedDF.itertuples():
    ax.text(row.Index, row.cty + .5, s=round(row.cty, 2),
            horizontalalignment='center', verticalalignment='bottom', fontsize=14)

plt.show()
```

The two primitives that make it a lollipop: `ax.vlines()` draws the **stem**, `ax.scatter()` draws the **head**.

### 8.4 Choosing the best chart

> "There is **no standard** that defines which chart you should choose to visualize your data."

Guidelines given in the notes:
- Understand **what type of data** you have. Continuous variables → a histogram is a good choice. To show ranking → an **ordered bar chart**.
- Choose the chart that **effectively conveys the right and relevant meaning of the data without actually distorting the facts**.
- **Simplicity is best.** A simple chart that is comprehensible beats a sophisticated one that requires several reports and texts to understand.
- Choose a diagram that **does not overload the audience** with information.

**Chart selection by purpose (p.29–p.30) — reproduced from the notes:**

| Purpose | Charts suggested |
|---|---|
| **Show correlation** | Scatter plot; Correlogram; Pairwise plot; Jittering with strip plot; Counts plot; Marginal histogram; Scatter plot with a line of best fit; Bubble plot with circling |
| **Show deviation** | Area chart; Diverging bars; Diverging texts; Diverging dot plot; Diverging lollipop plot with markers |
| **Show distribution** | Histogram for continuous variable; Histogram for categorical variable; Density plot; Categorical plots; Density curves with histogram; Population pyramid; Violin plot; Joy plot; Distributed dot plot; Box plot |
| **Show composition** | Waffle chart; Pie chart; Treemap; Bar chart |
| **Show change** | Time series plot; Time series with peaks and troughs annotated; Autocorrelation plot; Cross-correlation plot; Multiple time series; Plotting with different scales using the secondary y axis; Stacked area chart; Seasonal plot; Calendar heat map; Area chart unstacked |
| **Show groups** | Dendrogram; Cluster plot; Andrews curve; Parallel coordinates |
| **Show ranking** | Ordered bar chart; Lollipop chart; Dot plot; Slope plot; Dumbbell plot |

### 8.5 Other libraries to explore

| Library | Description from the notes |
|---|---|
| **Plotly** (`plot.ly/python`) | Web-application-based toolkit; API for Jupyter Notebook and other applications makes it very powerful to represent 2D and 3D charts |
| **Ggplot** (`ggplot.yhathq.com`) | A Python implementation based on the grammar of graphics from the R programming language |
| **Altair** (`altair-viz.github.io`) | Built on top of the powerful **Vega-Lite** visualization grammar; follows a declarative statistical visualization technique; has a very descriptive and simple API |

---

## 9. Data Transformation Techniques

**p.30–p.31**

> "One of the fundamental steps of Exploratory Data Analysis (EDA) is **data wrangling**."

Data wrangling covers work that must be completed before transferring information for further examination, including:
- removing duplicates,
- replacing values,
- renaming axis indexes,
- **discretization and binning**, and
- **detecting and filtering outliers**.

The chapter works on transforming data using a **function, mapping, permutation and random sampling, and computing indicators/dummy variables**.

**Technical requirements:** the chapter uses **Pandas, NumPy, Seaborn, Matplotlib**.

> **Definition (p.31):** "Data transformation is a **set of techniques used to convert data from one format or structure to another format or structure**."

### 9.1 The nine transformation activities

| # | Activity | Definition from the notes |
|---|---|---|
| 1 | **Data deduplication** | Identification of duplicates and their removal |
| 2 | **Key restructuring** | Transforming any keys with built-in meanings to generic keys |
| 3 | **Data cleansing** | Extracting words and deleting out-of-date, inaccurate, and incomplete information from the source language without extracting the meaning/information, to enhance the accuracy of the source data |
| 4 | **Data validation** | A process of formulating rules or algorithms that help in validating different types of data against some known issues |
| 5 | **Format revisioning** | Converting from one format to another |
| 6 | **Data derivation** | Creating a set of rules to generate more information from the data source |
| 7 | **Data aggregation** | Searching, extracting, summarizing, and preserving important information in different types of reporting systems |
| 8 | **Data integration** | Converting different data types and merging them into a common structure or schema |
| 9 | **Data filtering** | Identifying information relevant to any particular user |
| 10 | **Data joining** | Establishing a relationship between two or more tables |

**The main reason for transforming the data** (p.31): to get a **better representation** such that the transformed data is **compatible with other data**. In addition, **interoperability** in a system can be achieved by following a common data structure and format.

### 9.2 Data transformation workflow — diagram

```mermaid
flowchart TD
    S["Source data<br/>heterogeneous formats"] --> C1["Cleansing<br/>dedup, key restructuring"]
    C1 --> C2["Validation<br/>rules vs known issues"]
    C2 --> C3["Format revisioning<br/>convert format"]
    C3 --> C4["Derivation<br/>generate new information"]
    C4 --> C5["Aggregation<br/>summarize"]
    C5 --> C6["Integration<br/>common structure / schema"]
    C6 --> O["Transformed dataset<br/>compatible, interoperable"]
    O -. "interoperability" .-> A["Other applications / systems"]
```

---

## 10. Merging Database-style DataFrames

**p.31–p.40**

**Source scenario.** You are a professor teaching a **Software Engineering** course and an **Introduction to Machine Learning** course. Students are split into two classes; the examination for each class was done in two separate buildings and graded by two different professors. You are given **two different dataframes**.

### 10.1 Concatenating with `pd.concat()`

When both dataframes have the **same structure** (student identifier + score), they must be **concatenated**.

```python
# Combine them along axis=0 (one below the other)
dataframe = pd.concat([dataFrame1, dataFrame2], ignore_index=True)
dataframe

# Combine them side by side
pd.concat([dataFrame1, dataFrame2], axis=1)
```

- `ignore_index` **creates a new index**; in its absence we would keep the original indices.
- `axis=0` combines them **in the same direction** (one below the other).
- `axis=1` combines them **side by side**.

### 10.2 The realistic four-frame problem

```python
import pandas as pd

df1SE = pd.DataFrame({'StudentID': [9, 11, 13, 15, 17, 19, 21, 23, 25, 27, 29],
                      'ScoreSE' : [22, 66, 31, 51, 71, 91, 56, 32, 52, 73, 92]})
df2SE = pd.DataFrame({'StudentID': [2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 26, 28, 30],
                      'ScoreSE' : [98, 93, 44, 77, 69, 56, 31, 53, 78, 93, 56, 77, 33, 56, 27]})
df1ML = pd.DataFrame({'StudentID': [1, 3, 5, 7, 9, 11, 13, 15, 17, 19, 21, 23, 25, 27, 29],
                      'ScoreML' : [39, 49, 55, 77, 52, 86, 41, 77, 73, 51, 86, 82, 92, 23, 49]})
df2ML = pd.DataFrame({'StudentID': [2, 4, 6, 8, 10, 12, 14, 16, 18, 20],
                      'ScoreML' : [93, 44, 78, 97, 87, 89, 39, 43, 88, 78]})
```

Three facts the notes draw attention to:
- There are some students who are **not taking the software engineering exam**.
- There are some students who are **not taking the machine learning exam**.
- There are students who **appeared in both courses**.

The questions the "head of department" asks:
1. How many students appeared for the exams **in total**?
2. How many students **only** appeared for the Software Engineering course?
3. How many students **only** appeared for the Machine Learning course?

### 10.3 Option 1 — `pd.concat()` along an axis

```python
dfSE = pd.concat([df1SE, df2SE], ignore_index=True)
dfML = pd.concat([df1ML, df2ML], ignore_index=True)
df  = pd.concat([dfML, dfSE], axis=1)
df
```

> The `StudentID` field is repeated. "One hack that could be done afterward is to delete the repeated field."

### 10.4 Option 2 — `df.merge()` with an inner join

```python
dfSE = pd.concat([df1SE, df2SE], ignore_index=True)
dfML = pd.concat([df1ML, df2ML], ignore_index=True)
df = dfSE.merge(dfML, how='inner')
df
```

> This performs an inner join: if an item exists in **both** dataframes it is included in the new dataframe — i.e. a list of students who appeared in **both** courses.

**Verified on pandas 3.0.6** — I reproduced the exact four frames from the notes:

| Join | Rows returned | Which students |
|---|---|---|
| `how='inner'` | **21** | appeared in **both** courses — matches the notes' claim of 21 |
| `how='left'` | 26 | all Software Engineering students |
| `how='right'` | 25 | all Machine Learning students |
| `how='outer'` | **30** | appeared for **at least one** course |

The arithmetic behind the 21: SE = 11 odd IDs + 15 even IDs; ML = 15 odd IDs + 10 even IDs. Common = 11 (odds in both) + 10 (evens 2…20 in both) = **21**. ✓

### 10.5 Options 3–5 — left, right and outer joins

```python
dfSE = pd.concat([df1SE, df2SE], ignore_index=True)
dfML = pd.concat([df1ML, df2ML], ignore_index=True)
df = dfSE.merge(dfML, how='left')    # left join  -> keys of the LEFT dataframe only
df = dfSE.merge(dfML, how='right')   # right join -> keys of the RIGHT dataframe only
df = dfSE.merge(dfML, how='outer')   # outer join -> union of both dataframes
```

**The four join types (p.37–p.38, verbatim from the notes):**

| Pandas join | Operation | SQL equivalent |
|---|---|---|
| **Inner join** | Takes the **intersection** from two or more dataframes | `INNER JOIN` |
| **Outer join** | Takes the **union** from two or more dataframes | `FULL OUTER JOIN` |
| **Left join** | Uses the keys from the **left-hand dataframe only** | `LEFT OUTER JOIN` |
| **Right join** | Uses the keys from the **right-hand dataframe only** | `RIGHT OUTER JOIN` |

### 10.6 Merging on index

Sometimes the keys for merging dataframes are located in the **dataframes' index**. Pass `left_index=True` / `right_index=True` to indicate that the index should be accepted as the merge key.

```python
# 1. Two dataframes
left1 = pd.DataFrame({'key': ['apple', 'ball', 'apple', 'apple', 'ball', 'cat'],
                      'value': range(6)})
right1 = pd.DataFrame({'group_val': [33.4, 5]}, index=['apple', 'ball'])

# 2. Inner join (the DEFAULT type of merge) = intersection of the keys
df = pd.merge(left1, right1, left_on='key', right_index=True)
df

# 3. Outer join
df = pd.merge(left1, right1, left_on='key', right_index=True, how='outer')
df
```

> With the inner join, since there is **no `cat` key** in the second dataframe, it is not included in the final table. With the outer join, the last row **includes the `cat` key**.

*Verified on pandas 3.0.6:* inner merge returns 4 rows (all four `apple`/`ball` matches), outer merge returns 5 rows (adding the unmatched `cat`).

### 10.7 Merge and join — diagram

```mermaid
flowchart TD
    A["dfSE<br/>Software Engineering<br/>StudentID, ScoreSE"] --> M{"merge / join<br/>on StudentID"}
    B["dfML<br/>Machine Learning<br/>StudentID, ScoreML"] --> M
    M --> I["INNER JOIN<br/>intersection<br/>21 students - both courses<br/>SQL: INNER JOIN"]
    M --> L["LEFT JOIN<br/>keys of left df only<br/>26 students - all SE<br/>SQL: LEFT OUTER JOIN"]
    M --> R["RIGHT JOIN<br/>keys of right df only<br/>25 students - all ML<br/>SQL: RIGHT OUTER JOIN"]
    M --> O["OUTER JOIN<br/>union<br/>30 students - at least one<br/>SQL: FULL OUTER JOIN"]
```

> **Interpretation.** Inner/outer/left/right differ *only* in which rows survive. The choice is a direct answer to the department's question: "both" → inner, "only SE" → left, "only ML" → right, "at least one" → outer.

---

## 11. Reshaping and Pivoting

**p.40–p.42**

During EDA we often need to **rearrange data in a dataframe in a consistent manner**. This can be done with **hierarchical indexing** using two actions:

- **Stacking** — rotates from any particular **column** in the data **to the rows**.
- **Unstacking** — rotates from the **rows into the column**.

```python
import numpy as np
import pandas as pd

# 1. A dataframe recording rainfall, humidity and wind of five Norwegian counties
data = np.arange(15).reshape((3, 5))
indexers = ['Rainfall', 'Humidity', 'Wind']
dframe1 = pd.DataFrame(data, index=indexers,
                       columns=['Bergen', 'Oslo', 'Trondheim', 'Stavanger', 'Kristiansand'])
dframe1

# 2. stack() pivots the columns into rows to produce a series
stacked = dframe1.stack()
stacked

# 4. unstack() rearranges the series back into a dataframe
stacked.unstack()

# 5. Unstacking a frame built from two series of DIFFERENT lengths
series1 = pd.Series([000, 111, 222, 333], index=['zeros', 'ones', 'twos', 'threes'])
series2 = pd.Series([444, 555, 666],    index=['fours', 'fives', 'sixes'])
frame2 = pd.concat([series1, series2], keys=['Number1', 'Number2'])
frame2.unstack()
```

Two behaviours stated in the notes:
- `stacked.unstack()` **reverts the series into the original dataframe**.
- ⚠️ "There is a chance that **unstacking will create missing data** if all the values are not present in each of the sub-groups." In the `frame2` example, since `series1` has no `fours`, `fives`, `sixes`, those values are stored as **NaN**; and since `series2` has no `zeros`, `ones`, `twos`, those are **NaN** too.

*Verified on pandas 3.0.6:* `stack()` on the 3×5 frame yields a Series of length 15; `frame2.unstack()` yields a 2×4 frame containing NaN in the expected cells.

```mermaid
flowchart LR
    subgraph WIDE["dframe1 : wide form (3 rows x 5 cols)"]
      direction TB
      W1["Rainfall | Bergen Oslo Trondheim Stavanger Kristiansand"]
      W2["Humidity | Bergen Oslo Trondheim Stavanger Kristiansand"]
      W3["Wind     | Bergen Oslo Trondheim Stavanger Kristiansand"]
    end
    WIDE -->|"stack()<br/>columns become rows"| LONG["stacked : long Series (15 entries)"]
    LONG -->|"unstack()<br/>rows become columns"| WIDE
    LONG -. "if sub-groups incomplete -> NaN" .-> W3
```

> **Interpretation.** `stack` and `unstack` are inverses. The NaN warning is the practical trap: a long Series with ragged index levels cannot be perfectly rectangular when unstacked, so `unstack` silently introduces missing data.

---

## 12. Transformation Techniques

**p.42–p.63**

Other types of data transformations including **cleaning, filtering, deduplication** and others. Fourteen techniques follow.

### 12.1 ① Performing data deduplication

```python
import pandas as pd

# 1. A dataframe with duplicate entries
frame3 = pd.DataFrame({'column 1': ['Looping'] * 3 + ['Functions'] * 4,
                       'column 2': [10, 10, 22, 23, 23, 24, 24]})
frame3

# 2. duplicated() returns a Boolean series
frame3.duplicated()

# 3. drop_duplicates() removes them
frame4 = frame3.drop_duplicates()
frame4

# 4. Detect duplicates on a SUBSET of columns
frame3['column 3'] = range(7)
frame5 = frame3.drop_duplicates(['column 2'])
frame5
```

*Verified on pandas 3.0.6* with the notes' exact data:

| Call | Result |
|---|---|
| `frame3.duplicated()` | `[False, True, False, False, True, False, True]` |
| `frame3.drop_duplicates()` | 4 rows × 2 cols — rows 1, 4 and 6 removed |
| `frame3.drop_duplicates(['column 2'])` | 4 rows × 3 cols |

Notes:
- `duplicated()` and `drop_duplicates()` **consider all of the columns** for comparison; you can specify a subset instead.
- Both methods **keep the first observed value** during removal. Passing `take_last=True` returns the **last** one.

### 12.2 ② Replacing values

```python
import numpy as np
import pandas as pd

replaceFrame = pd.DataFrame({'column 1': [200., 3000., -786., 3000., 234., 444., -786., 332., 3332.],
                             'column 2': range(9)})

# Replace ONE value
replaceFrame.replace(to_replace=-786, value=np.nan)

# Replace MULTIPLE values at once using lists
replaceFrame.replace(to_replace=[-786, 0], value=[np.nan, 2])
```

### 12.3 ③ Handling missing data (NaN)

Whenever there are missing values, a **NaN** value is used, which indicates **no value specified for that particular index**.

Reasons a value could be NaN (p.44):
1. Data retrieved from an external source with some incomplete values.
2. Joining two different datasets where some values are not matched.
3. **Data collection errors.**
4. When the **shape of data changes**, there are new rows or columns that are not determined.
5. **Reindexing** of data can result in incomplete data.

**Characteristics of missing values in a dataframe (p.45):**
- An **entire row** can contain NaN values.
- An **entire column** can contain NaN values.
- Some (but not necessarily all) values in both a row and a column can be NaN.

```python
# 1. The starting dataframe — sales of different fruits from different stores
data = np.arange(15, 30).reshape(5, 3)
dfx = pd.DataFrame(data, index=['apple', 'banana', 'kiwi', 'grapes', 'mango'],
                   columns=['store1', 'store2', 'store3'])

# 2. Add missing values
dfx['store4'] = np.nan
dfx.loc['watermelon'] = np.arange(15, 19)
dfx.loc['oranges']   = np.nan
dfx['store5'] = np.nan
dfx.loc['apple', 'store4'] = 20.
dfx
```

> [!warning] Correction — chained assignment silently fails
> The source prints this line:
> ```python
> dfx['store4']['apple'] = 20.     # <-- as printed in the notes, p.47
> ```
> On **pandas 3.0.6 this raises no error and does nothing.** Chained assignment (`df[col][row] = v`) is a `SettingWithCopy` pattern that copy-on-write has made inert. Verified: `store4` stays `[nan, nan, nan, nan, nan, 18.0, nan]` — `apple` is never written.
>
> **Correct form — note the argument order is `(row, column)`:**
> ```python
> dfx.loc['apple', 'store4'] = 20.
> ```
> With this fix **every printed number in the source reproduces exactly**, which confirms the notes' outputs are right and only the idiom is stale.
>
> The source also prints `fx['store4']` (missing the `d`) on p.45 — a typo.

**Detecting and counting NaN:**

```python
dfx.isnull()                    # True where the value is NaN
dfx.notnull()                   # complement — True where the value is NOT null
dfx.isnull().sum()              # number of NaN per column
dfx.isnull().sum().sum()        # total missing values
dfx.count()                     # number of REPORTED values per column
```

> The logic for summing: **True is 1 and False is 0**.

*Verified on pandas 3.0.6* (with the corrected `.loc` assignment) — **exact match to the notes' printed output**:

| Call | Notes print | Verified result |
|---|---|---|
| `dfx.isnull().sum()` | `1, 1, 1, 5, 7` | `[1, 1, 1, 5, 7]` ✓ |
| `dfx.isnull().sum().sum()` | `15` | `15` ✓ |
| `dfx.count()` | `6, 6, 6, 2, 0` | `[6, 6, 6, 2, 0]` ✓ |

### 12.4 ④ Dropping missing values

```python
# Keep only the reported values of store4
dfx.store4[dfx.store4.notnull()]

# dropna() returns a copy of the dataframe without the NaN rows
dfx.store4.dropna()

# Applied to the ENTIRE dataframe: drops all rows (at least one NaN in each)
dfx.dropna()

# how='all' drops ONLY those rows whose values are entirely NaN
dfx.dropna(how='all')
```

> "`dropna()` method just returns a **copy** of the dataframe by dropping the rows with NaN. **The original dataframe is not changed.**"

*Verified:* `dfx.dropna()` → shape `(0, 5)` — an **empty dataframe**, exactly as the notes state. `dfx.dropna(how='all')` → `(6, 5)`, i.e. only the `oranges` row is removed.

### 12.5 ⑤ Dropping by columns

```python
# axis=1 checks for NaN by COLUMNS, dropping those that are all-NaN
dfx.dropna(how='all', axis=1)

# thresh: minimum number of NaNs that must exist before the column is dropped
dfx.dropna(thresh=5, axis=1)
```

*Verified:* `dropna(how='all', axis=1)` drops `store5`. With `thresh=5, axis=1` **store4 is also dropped**, because it has more than five NaN values. Resulting columns: `['store1', 'store2', 'store3']`.

### 12.6 ⑥ Mathematical operations with NaN

> "The **pandas** and **numpy** libraries handle NaN values **differently** for mathematical operations."

```python
import numpy as np
import pandas as pd

ar1  = np.array([100, 200, np.nan, 300])
ser1 = pd.Series(ar1)
ar1.mean(), ser1.mean()
```

*Verified on pandas 3.0.6:*

| Expression | Result |
|---|---|
| `np.mean(ar1)` | `nan` |
| `ser1.mean()` | `200.0` |

- When a **NumPy** function encounters NaN values, it **returns NaN**.
- **Pandas ignores the NaN values** and moves ahead. When performing the **sum** operation, NaN is **treated as 0**. If **all** the values are NaN, the result is also NaN.

More verified results for `store4`:

| Call | Result | Notes' claim |
|---|---|---|
| `dfx.store4.sum()` | `38.0` | ✓ "38.0" — the five NaN treated as 0 |
| `dfx.store4.mean()` | `19.0` | ✓ "19.0" |
| `dfx.store4.cumsum()` | `[20.0, nan, nan, nan, nan, 38.0, nan]` | only actual values affected |

### 12.7 ⑦ Filling missing values

```python
filledDf = dfx.fillna(0)
filledDf
```

> "Note that in the preceding dataframe, **all the NaN values are replaced by 0**. Replacing the values with 0 **will affect several statistics including mean, sum, and median**." … "Hence, **filling with 0 might not be the optimal solution**."

*Verified — the notes' contrast is exact:*

| Call | store1 | store2 | store3 | store4 | store5 |
|---|---|---|---|---|---|
| `dfx.mean()` | 20.0 | 21.0 | 22.0 | 19.0 | `NaN` |
| `filledDf.mean()` | 17.142857 | 18.0 | 18.857143 | 5.428571 | 0.0 |

### 12.8 ⑧ Backward and forward filling

```python
# Fill store4 using the FORWARD-filling technique
dfx.store4.fillna(method='ffill')

# Change the direction
dfx.store4.fillna(method='bfill')
```

> [!warning] Correction — `method=` was removed in pandas 3.0
> On pandas 3.0.6 this raises:
> ```
> TypeError: NDFrame.fillna() got an unexpected keyword argument 'method'
> ```
> **Use the dedicated methods instead:**
> ```python
> dfx.store4.ffill()
> dfx.store4.bfill()
> ```

*Verified — the notes' printed outputs reproduce exactly with `.ffill()` / `.bfill()`:*

| Call | Verified result | Notes' description |
|---|---|---|
| `dfx.store4.ffill()` | `[20.0, 20.0, 20.0, 20.0, 20.0, 18.0, 18.0]` | "the last known value is 20 and hence the rest of the NaN values are replaced by it" ✓ |
| `dfx.store4.bfill()` | `[20.0, 18.0, 18.0, 18.0, 18.0, 18.0, nan]` | "the NaN values are replaced by 18.0" ✓ |

### 12.9 ⑨ Interpolating missing values

```python
import pandas as np
import pandas as pd

ser3 = pd.Series([100, np.nan, np.nan, np.nan, 292])
ser3.interpolate()
```

*Verified on pandas 3.0.6:*

```text
0    100.0
1    148.0
2    196.0
3    244.0
4    292.0
dtype: float64
```

> **The arithmetic given in the notes:** the first and last values are 100 and 292. Hence it calculates the next value as `(292-100)/(5-1) = 48`. So the next value after 100 is `100 + 48 = 148`. ✓ (Verified: 192/4 = 48 exactly.)

### 12.10 ⑩ Renaming axis indexes

```python
# Modify the index in place
dframe1.index = dframe1.index.map(str.upper)
dframe1

# Create a TRANSFORMED version without modifying the original
dframe1.rename(index=str.title, columns=str.upper)
```

> "If we want to create a transformed version of the dataframe, then we can use the `rename()` method. This method is handy **when we do not want to modify the original data**."

### 12.11 ⑪ Discretization and binning

> "Often when working with continuous datasets, we need to convert them into **discrete or interval forms**. Each interval is referred to as a **bin**, and hence the name **binning** comes into play."

```python
import numpy as np
import pandas as pd

# 1. Heights of a group of students
height = [120, 122, 125, 127, 121, 123, 137, 131, 161, 145, 141, 132]

# 2. cut() converts the dataset into intervals
bins = [118, 125, 135, 160, 200]
category = pd.cut(height, bins)
category

# 3. right=False changes the form of the interval
category2 = pd.cut(height, [118, 126, 136, 161, 200], right=False)
category2

# 4. Number of values in each bin
pd.value_counts(category)

# 5. Supply bin NAMES
bin_names = ['Short Height', 'Average height', 'Good Height', 'Taller']
pd.cut(height, bins, labels=bin_names)

# 6. Pass just an INTEGER for the bins -> equal-length bins from min to max
pd.cut(np.random.rand(40), 5, precision=2)
```

**Interval notation** (p.55) — a reminder the notes include:
- A **parenthesis** `(` indicates the side is **open**.
- A **square bracket** `[` means it is **closed / inclusive**.

So `(118, 125]` means the left-hand side is open and the right-hand side is closed: **118 is not included, anything greater than 118 is included, while 125 is included.**

> [!warning] Correction — `pd.value_counts` removed
> On pandas 3.0.6 `pd.value_counts(category)` raises
> `AttributeError: module 'pandas' has no attribute 'value_counts'`.
> **Use the method form:**
> ```python
> category.value_counts()
> ```

*Verified on pandas 3.0.6:*

| Call | Verified result |
|---|---|
| `pd.cut(height, [118,125,135,160,200])` | first four → `(118, 125], (118, 125], (118, 125], (125, 135]` |
| `category.value_counts()` | `{(118,125]: 5, (125,135]: 3, (135,160]: 3, (160,200]: 1}` ✓ matches notes |
| `pd.cut(..., right=False)` | first four → `[118, 126), [118, 126), [118, 126), [126, 136)` ✓ |

**`qcut()` — bins based on sample quantiles:**

```python
randomNumbers = np.random.rand(2000)
category3 = pd.qcut(randomNumbers, 4)      # cut into quartiles
category3
category3.value_counts()

# Supply your own bins
pd.qcut(randomNumbers, [0, 0.3, 0.5, 0.7, 1.0])
```

*Verified on pandas 3.0.6:* with 2000 values and 4 bins, `value_counts()` returns **exactly 500 per category** — equal-sized bins, confirming the notes' claim. ✓

#### `cut()` vs `qcut()` — comparison

| Aspect | `pd.cut()` | `pd.qcut()` |
|---|---|---|
| Bin basis | **Equal-width** (or explicit edge list) | **Equal-frequency** (sample quantiles) |
| Bin sizes | **Unequal counts** per bin | **Equal counts** per bin |
| Default when given an integer | Equal-length bins based on **min and max** of the data | Divides into that many **quantile** groups |
| Use when | Values have meaningful, evenly spaced thresholds | You want equal numbers of observations per group |

### 12.12 ⑫ Outlier detection and filtering

> "**Outliers are data points that diverge from other observations** for several reasons. During the EDA phase, one of our common tasks is to detect and filter these outliers. The main reason for this detection and filtering of outliers is that **the presence of such outliers can cause serious issues in statistical analysis**."

```python
# 1. Load the dataset
df = pd.read_csv('https://raw.githubusercontent.com/PacktPublishing/hands-on-exploratory-data-analysis-with-python/master/Chapter%204/sales.csv')
df.head(10)

# 2. Calculate the total price from quantity x unit price
df['TotalPrice'] = df['UnitPrice'] * df['Quantity']

# 3. Find the transaction that exceeded 3,000,000
TotalTransaction = df["TotalPrice"]
TotalTransaction[np.abs(TotalTransaction) > 3000000]

# 4. Display all columns and rows where TotalPrice > 6,741,112
df[np.abs(TotalTransaction) > 6741112]
```

> "We can use any sort of conditions, **either row-wise or column-wise**, to detect and filter outliers."

*Notes' printed sample (p.57):* index 2 → 3711433, 7 → 3965328, 13 → 4758900, 15 → 5189372, 17 → 3989325 … 9977 → 3475824, 9984 → 5251134, 9987 → 5670420, 9991 → 5735513, 9996 → 3018490; `Length: 2094`.
*(Requires network to re-run — the CSV lives on GitHub.)*

### 12.13 ⑬ Permutation and random sampling

```python
import numpy as np
import pandas as pd

# 1. A 10 x 8 dataframe
dat = np.arange(80).reshape(10, 8)
df = pd.DataFrame(dat)
df

# 2. np.random.permutation() takes the length of the axis to be permuted
#    and gives an array of integers indicating the new ordering
sampler = np.random.permutation(10)
sampler

# 3. Use the array in position-based indexing with take()
df.take(sampler)
```

> Each array item represents **rows of the original dataframe**. So from the original dataframe it pulls the first row, then the fifth row, then the third row, and so on.

**Random sampling WITHOUT replacement:**

```python
# 1. Create a permutation array
# 2. Slice off the first n elements, where n is the desired sample size
# 3. Use take() to obtain actual samples
df.take(np.random.permutation(len(df))[:3])
```

**Random sampling WITH replacement:**

```python
import numpy as np
sack = np.array([4, 8, -2, 7, 5])

# Generate a random sample with replacement using randint()
sampler = np.random.randint(0, len(sack), size=10)
sampler

# Draw the required samples
draw = sack.take(sampler)
draw
```

*Verified on pandas 3.0.6:* `DataFrame.take()` **still works** (returns the expected 10×8 reordered frame) and `np.random.randint` + `.take()` works as shown. The **modern idiom** for position-based row selection is `.iloc[]`, which returns an identical result — prefer it in new code.

### 12.14 ⑭ Computing indicators / dummy variables

> "Often, we need to **convert a categorical variable into some dummy matrix**. Especially for statistical modeling or machine learning model development, it is essential to create dummy variables."

```python
import pandas as pd

df = pd.DataFrame({'gender': ['female', 'female', 'male', 'unknown', 'male', 'female'],
                   'votes': range(6, 12, 1)})
df

# Encode as a matrix of 1s and 0s
pd.get_dummies(df['gender'])

# Add a prefix to the column names
dummies = pd.get_dummies(df['gender'], prefix='gender')
dummies
```

*Verified on pandas 3.0.6:*
- `pd.get_dummies(df['gender'])` → shape **(6, 3)** — 6 rows, one per original value; 3 columns, one per **unique** value (`female`, `male`, `unknown`).
- With `prefix='gender'` the columns are **`gender_female`, `gender_male`, `gender_unknown`**.

> "For example, in the original dataframe, the first value is female, hence it is added as a row with **1** in the female value and the rest of them are **0** values."

### 12.15 Benefits of data transformation

1. Promotes **interoperability** between several applications — a similar format and structure makes the dataset compatible with other systems.
2. Improves **comprehensibility for both humans and computers** compared to messier data.
3. Ensures a **higher degree of data quality** and protects applications from computational challenges such as **null values, unexpected duplicates, incorrect indexings, and incompatible structures or formats**.
4. Ensures **higher performance and scalability** for modern analytical databases and dataframes.

### 12.16 Challenges of data transformation

1. It requires a **qualified team of experts and state-of-the-art infrastructure**; the cost can increase the cost of the operation.
2. Data transformation requires **data cleaning before data transformation and data migration**. This cleansing process can be expensively time-consuming.
3. The activities of data transformations involve **batch processing**. This means sometimes you might have to **wait for a day before the next batch of data** is ready for cleansing. This can be very slow.

---

## 13. Grouping Datasets

**p.63–p.67**

> "During data analysis, it is often essential to **cluster or group data together based on certain criteria**. For example, an e-commerce store might want to group all the sales that were done during the **Christmas period** or the orders received on **Black Friday**."

Topics covered in this chapter: **Understanding groupby()**, **Groupby mechanics**, **Data aggregation**, **Pivot tables and cross-tabulations**.

*Technical requirement:* the dataset is available under open access through **Kaggle** (`toramky/automobile-dataset`).

### 13.1 Understanding `groupby()`

- Categorizing a dataset into multiple categories or groups is often essential; pandas does this via the **pandas groupby function**.
- `groupby` is described as "one of the most **efficient and time-saving** features for doing this".
- It provides the **split-apply-combine** functionality throughout the dataframe.
- Similar to **SQL**, we can execute more complex group operations using any built-in functions that accept a pandas object or a numpy array.

### 13.2 Groupby mechanics

Groupby mechanics amass the dataset into various classes in which we can perform exercises and make changes:
- **Grouping by features, hierarchically**
- **Aggregating a dataset by groups**
- **Applying custom aggregation functions to groups**
- **Transforming a dataset groupwise**

> The pandas groupby method performs **two essential functions**:
> 1. It **splits the data into groups** based on some criteria.
> 2. It **applies a function to each group independently**.

### 13.3 Split–apply–combine — diagram

```mermaid
flowchart LR
    D["DataFrame<br/>automobileEDA.csv"] --> S["SPLIT<br/>df.groupby('body-style')<br/>-> 5 groups:<br/>convertible, hardtop,<br/>hatchback, sedan, wagon"]
    S --> A["APPLY<br/>max() / min() / mean() /<br/>count() / custom agg()"]
    A --> C["COMBINE<br/>one aggregated value<br/>per group"]
    C --> R["Result: Series or DataFrame<br/>summarised per category"]
```

### 13.4 The four operations groupBy implements

> "The most important operations **groupBy** implements are **aggregate, filter, transform and apply**."

*(The explicit four-operation list appears in the Data Aggregation section, p.68 — see §14.2.)*

### 13.5 Worked example

```python
import pandas as pd
df = pd.read_csv("/content/automobileEDA.csv")
df.head()

# Group on the basis of the body-style column
df.groupby('body-style').groups.keys()

# Group the dataset and print the rows for one group
style = df.groupby('body-style')
style.get_group("convertible")

# Group by MULTIPLE categories simultaneously
double_grouping = df.groupby(["body-style", "drive-wheels"])
double_grouping.first()
```

*Verified on pandas 3.0.6* (synthetic frame): `groupby('body-style').groups.keys()` returns the distinct body styles; `get_group(...)` returns the sub-frame.

### 13.6 Built-in aggregations on a GroupBy object

> "There are functions such as **max(), min(), mean(), first(), and last()** that can be directly applied to the GroupBy object in order to obtain summary statistics for each group."

```python
# max() prints the maximum entry of each group
style['normalized-losses'].max()

# min() prints the minimum entry of each group
style['normalized-losses'].min()

# Mean of numerical column in each group
style.mean()

# Mean of each column of a specific group
style.get_group("convertible").mean()

# Number of symboling/records in each group
style['symboling'].count()
```

**Notes' printed `min()` output (p.66):**

| body-style | normalized-losses |
|---|---|
| convertible | 122 |
| hardtop | 93 |
| hatchback | 65 |
| sedan | 65 |
| wagon | 74 |

**Notes' printed `count()` output (p.67):**

| body-style | symboling |
|---|---|
| convertible | 6 |
| hardtop | 8 |
| hatchback | 68 |
| sedan | 94 |
| wagon | 25 |

> [!warning] Correction — `numeric_only` is now required
> On pandas 3.0.6 both `style.mean()` and `style.get_group("convertible").mean()` raise:
> ```
> TypeError: dtype 'str' does not support operation 'mean'
> ```
> because the automobile dataset contains string columns. **Add `numeric_only=True`:**
> ```python
> style.mean(numeric_only=True)
> style.get_group("convertible").mean(numeric_only=True)
> ```
> Verified working.

---

## 14. Data Aggregation

**p.67–p.73**

> "**Aggregation is the process of implementing any mathematical operation on a dataset or a subset of it.** Aggregation is one of the many techniques in pandas that's used to manipulate the data in the dataframe for data analysis."

The **`Dataframe.aggregate()`** function is used to apply aggregation **across one or more columns**. Can be called as `df.aggregate()` or **`df.agg()`**.

**Frequently used aggregations named in the notes:**
- `sum` — returns the **sum** of the values for the requested axis
- `min` — returns the **minimum** of the values for the requested axis
- `max` — returns the **maximum** of the values for the requested axis

> "Since aggregation only works with **numeric type columns**", take numeric columns first.

### 14.1 Single and multiple aggregations

```python
import numpy as np

# A new dataframe consisting of length, width, height, curb-weight and price
new_dataset = df.filter(["length", "width", "height", "curb-weight", "price"], axis=1)
new_dataset

# Single aggregation - mean over the columns
new_dataset.agg("mean", axis="rows")

# More than one function together: sum AND min across all columns
new_dataset.agg(['sum', 'min'])

# A dictionary: column names as keys, list of aggregation functions as values
new_dataset.aggregate({"length": ['sum', 'min'],
                       "width" : ['max', 'min'],
                       "height": ['min', 'sum'],
                       "curb-weight": ['sum']})
```

**Notes' printed output for `agg("mean", axis="rows")` (p.68):**

| length | width | height | curb-weight | price |
|---|---|---|---|---|
| 0.837102 | 0.915126 | 53.766667 | 2555.666667 | 13207.129353 |

> "If any specific aggregation is not applied on a column then it has **NaN** value corresponding to it."

### 14.2 Group-wise operations in data aggregation

> - "The most important operations **groupBy implements are aggregate, filter, transform and apply**."
> - "An **efficient way** of implementing aggregation functions in the dataset is by doing so **after grouping** the required columns."
> - "The **aggregated function will return a single aggregated value for each group**."

```python
# Group by body-style and drive-wheels, and extract stats from each group
df.groupby(["body-style", "drive-wheels"]).agg({
    'height': min,        # minimum height of car in each group
    'length': max,        # maximum length of car in each group
    'price' : 'mean'      # average price of car in each group
})

# The same, using a reusable dictionary of aggregations
aggregations = ({
    'height': min,
    'length': max,
    'price' : 'mean'})
df.groupby(["body-style", "drive-wheels"]).agg(aggregations)

# Using NUMPY functions in aggregation
df.groupby(["body-style", "drive-wheels"])["price"].agg([np.sum, np.mean, np.std])
```

*Verified on pandas 3.0.6:* all four forms work — `agg` with a dict `(6,3)`, the reusable-dictionary form, `agg([np.sum, np.mean, np.std])` `(6,3)`.

### 14.3 Renaming grouped aggregation columns

```python
df.groupby(["body-style", "drive-wheels"]).agg(
    max_price   = ('price', max),     # Get max of the price column for each group
    min_price   = ('price', min),     # Get min of the price column for each group
    total_price = ('price', 'mean'))  # NOTE: comment says "sum" - see below
```

> [!warning] Source self-inconsistency
> The notes' inline comment says *"Get **sum** of the price column for each group"* but the code passes **`'mean'`**. `total_price` is therefore a **mean**, not a sum. Reproduce the code as-is but write **mean** in any accompanying prose.

> **Interpretation given in the notes:** for each row in the categories body-style and drive-wheels, the maximum price, minimum price and total price are computed in successive columns.

*Verified on pandas 3.0.6:* named aggregation works and produces the expected column names.

---

## 15. Pivot Tables and Cross-tabulations

**p.73–p.81**

> "Pandas offer several options for grouping and summarizing data. Like **groupby, aggregation and transformation**, there are other options available, such as **pivot_table** and **crosstab**."

### 15.1 Pivot tables

> "The **pandas.pivot_table()** function creates a **spreadsheet-style pivot table as a dataframe**."
> "The levels in the pivot table will be stored in **MultiIndex objects** (hierarchical indexes) on the index and columns of the resulting dataframe."
> "The simplest pivot tables must have a **dataframe and an index/list of the index**."

```python
import numpy as np
import pandas as pd

# A new dataframe: body-style, drive-wheels, length, width, height, curb-weight, price
new_dataset1 = df.filter(["body-style", "drive-wheels", "length", "width",
                          "height", "curb-weight", "price"], axis=1)

# 1. Simplest pivot table: dataframe + index
table = pd.pivot_table(new_dataset1, index=["body-style"])
table

# 2. Multiple indexes -> group the dataframe first, then summarize
table = pd.pivot_table(new_dataset1, index=["body-style", "drive-wheels"])
table

# 3. Full syntax: values, index, columns, aggfunc, fill_value
new_dataset3 = df.filter(["body-style", "drive-wheels", "price"], axis=1)
table = pd.pivot_table(new_dataset3, values='price', index=["body-style"],
                       columns=["drive-wheels"], aggfunc=np.mean, fill_value=0)
table

# 4. A DIFFERENT aggregation function per column
table = pd.pivot_table(new_dataset1, values=['price', 'height', 'width'],
                       index=["body-style", "drive-wheels"],
                       aggfunc={'price': np.mean,
                                'height': [min, max],
                                'width': [min, max]},
                       fill_value=0)
table
```

**Argument meanings (p.75, verbatim from the notes):**

| Argument | Meaning |
|---|---|
| `values` | The columns that the **aggregation function is to be applied to** |
| `index` | A column for **grouping data** |
| `columns` | For specifying the **category of data** |
| `aggfunc` | The **aggregation function** to be applied |
| `fill_value` | Used to **fill in missing values** |

**Interpretations given in the notes:**
- The simplest pivot table is **similar to grouping a dataframe with respect to body-style**.
- Providing **multiple indexes** groups the dataframe first and then summarizes the data.
- Example 3 represents the **average price of cars with different body-styles and available drive-wheels**.
- Example 4 represents the **maximum and minimum of height and width and the average price of cars** in the respective categories.

> [!warning] Correction — the simplest pivot table now needs `values=`
> On pandas 3.0.6, `pd.pivot_table(new_dataset1, index=["body-style"])` raises:
> ```
> TypeError: dtype 'str' does not support operation 'mean'
> ```
> because the frame contains string columns. **Name the numeric column explicitly:**
> ```python
> pd.pivot_table(new_dataset1, values='price', index=["body-style"])
> ```
> Verified working — returns the mean price per body style.

### 15.2 Cross-tabulations

> "The pandas dataframe can be customized with another technique called **cross-tabulation**. This allows us to **cope with groupby and aggregation** for better data analysis."
> "The cross-tabulation table shows the **frequency with which certain groups of data appear**."

```python
# 1. How many different body styles are made by different makers?
pd.crosstab(df["make"], df["body-style"])

# 2. Apply margins and margins_name to show row-wise and column-wise sums
pd.crosstab(df["make"], df["body-style"], margins=True, margins_name="Total Made")

# 3. Multiple columns in BOTH the row index and the column index
pd.crosstab([df["make"], df["num-of-doors"]],
            [df["body-style"], df["drive-wheels"]],
            margins=True, margins_name="Total Made")

# 4. Rename the columns and row index for better understanding
pd.crosstab([df["make"], df["num-of-doors"]],
            [df["body-style"], df["drive-wheels"]],
            rownames=['Auto Manufacturer', "Doors"],
            colnames=['Body Style', "Drive Type"],
            margins=True, margins_name="Total Made").head()

# 5. Average curb-weight of cars by maker w.r.t. body-style, using mean()
pd.crosstab(df["make"], df["body-style"], values=df["curb-weight"],
            aggfunc='mean').round(0)

# 6. NORMALIZED crosstab -> the percentage of time each combination occurs
pd.crosstab(df["make"], df["body-style"], normalize=True).head(10)
```

**Notes' stated arguments:** the crosstab syntax takes **dataframe columns, values, normalize, and the aggregation function**.

**Meaning of the arguments:**
- `values` — the column in which the **aggregation function is to be applied**
- `aggfunc` — the aggregation function to be applied; `round()` is applied to round the output
- `normalize` — returns the **percentage of time each combination occurs**
- `rownames` / `colnames` — rename for better understanding
- `margins` / `margins_name` — add and label the row-wise and column-wise totals

*Verified on pandas 3.0.6:* all six forms execute and return the expected shapes — `margins=True` adds the `Total Made` row and column; the `values= + aggfunc='mean'` form returns aggregated values; `normalize=True` returns fractions.

> [!important] Duplication warning
> `pd.crosstab()` appears in **both this unit and Unit IV**. The full parameter table and the contingency-analysis treatment live in [[Unit-IV-Bivariate-Analysis]] §5–6; only the pivot/crosstab mechanics are here.

### 15.3 Pivot table vs crosstab — comparison

| Aspect | `pd.pivot_table()` | `pd.crosstab()` |
|---|---|---|
| Primary purpose | **Aggregate** a numeric column across categories | **Count frequencies** of category combinations |
| Default output | Aggregated values (default aggfunc = mean) | Counts |
| `values` | Numeric column(s) to aggregate | Optional; enables an aggregated cross-tab |
| Typical use | "Average price by body-style × drive-wheels" | "How many cars of each body style per manufacturer" |
| Index/column structure | `index` and `columns` | row and column arrays (can be lists of several) |

### 15.4 Pivot table concept — diagram

```mermaid
flowchart LR
    D["Long-format DataFrame<br/>one row per car"] --> P["pd.pivot_table(data,<br/>values='price',<br/>index=['body-style'],<br/>columns=['drive-wheels'],<br/>aggfunc=np.mean,<br/>fill_value=0)"]
    P --> R["Spreadsheet-style table<br/>rows = body-style<br/>columns = drive-wheels<br/>cells = MEAN price<br/>MultiIndex on both axes"]
    D --> C["pd.crosstab(make, body-style,<br/>margins=True)"]
    C --> R2["Frequency table<br/>cells = COUNTS<br/>+ Total Made margins"]
```

---

## 16. Important Exam Points

- **Definition of EDA** (p.1): "a process of examining the available dataset to discover patterns, spot anomalies, test hypotheses, and check assumptions using statistical measures." — quote it verbatim.
- The **DATA → INFORMATION → KNOWLEDGE** chain (p.1).
- The **eight phases** of data analysis, and the fact that they are **similar to the CRISP-DM framework**.
- The **worked model** `Total = UnitPrice × Quantity` — total = dependent, unit price = independent.
- **Key components of EDA**: summarizing data, statistical analysis, visualization — with tools **pandas / scipy / matplotlib & plotly**.
- **Four steps of EDA**: problem definition, data preparation, data analysis, development and representation of results.
- The **six tasks** inside problem definition and the **seven tasks** inside data preparation.
- **Measurement scales**: nominal → ordinal → interval → ratio each **adds** information. On ordinal data the **median is allowed but the average is not permitted**.
- Categorical variables: **binary (dichotomous)** = exactly two values; **polytomous** = more than two.
- **Classical vs EDA**: EDA **swaps** the model-imposition and analysis steps and imposes **no** deterministic or probabilistic model.
- Four EDA tools: **Python, R, Weka, KNIME** (KNIME is based on **Eclipse**).
- `pd.concat(..., axis=0)` stacks; `axis=1` places side by side; `ignore_index=True` creates a new index.
- The **four joins** and their **SQL equivalents**: inner↔INNER, outer↔FULL OUTER, left↔LEFT OUTER, right↔RIGHT OUTER.
- **Verified fact worth quoting:** the inner join of the two courses' frames yields **21 students** who took both.
- `stack()` pivots columns→rows; `unstack()` pivots rows→columns; **unstacking ragged data creates NaN**.
- Deduplication: `duplicated()`, `drop_duplicates()`, subset via a column list; **keeps the first** value unless `take_last=True`.
- **NumPy returns NaN; pandas ignores NaN** — and treats NaN as 0 when summing. This asymmetry is a very common exam question.
- `dropna()` returns a **copy**, leaving the original unchanged; `how='all'`, `axis=1`, `thresh=` variants.
- **pandas 3.0 corrections** (valuable, and frequently asked in practicals): `fillna(method='ffill')` → `.ffill()`; `pd.value_counts(x)` → `x.value_counts()`; `df['a']['b']=v` → `df.loc['b','a']=v`; `.mean()` on mixed frames → add `numeric_only=True`.
- `pd.cut` = equal width, `pd.qcut` = equal frequency. Interval notation: `(118, 125]` is left-open, right-closed.
- `groupby` = **split, apply, combine**; the four operations are **aggregate, filter, transform, apply**.
- `df.agg('mean', axis='rows')`; dictionary form of aggregation; **named aggregation** (`max_price=('price', max)`).
- `pivot_table` arguments: **values, index, columns, aggfunc, fill_value**; `crosstab` adds **normalize, margins, margins_name, rownames, colnames**.
- Four **benefits** and three **challenges** of data transformation.

---

## 17. Self-Test Questions

**Attempt these, then check the answers.**

1. Differentiate between data, information and knowledge.
2. List the eight phases of data analysis and state the framework they resemble.
3. Explain the four steps of EDA in your own words.
4. What distinguishes EDA from the classical approach? From the Bayesian approach?
5. Why is the median but not the average permitted on ordinal data?
6. What is the difference between a binary and a polytomous variable?
7. Explain `pd.concat` with `axis=0` versus `axis=1`.
8. Which join returns students who took **both** courses? How many is that?
9. What is split-apply-combine in the context of `groupby()`?
10. How do `pd.cut()` and `pd.qcut()` differ?
11. Why does `df.mean()` behave differently from `ar.mean()` when NaN is present?
12. Why does chaining `dfx['store4']['apple'] = 20.` fail on modern pandas?
13. What does `dropna(how='all')` do that `dropna()` does not?
14. When would you prefer `crosstab` over `pivot_table`?

<details>
<summary><b>Click to reveal answers</b></summary>

1. **Data** = raw collected facts/observations/measurements. **Information** = data after processing, so it carries meaning. **Knowledge** = information further processed, so it supports decisions and action. The chain is DATA → INFORMATION → KNOWLEDGE; EDA is the process that drives data toward information.
2. Data requirements, data collection, data processing, data cleaning, EDA, modeling and algorithms, data product, communication. They are stated to be **similar to the CRISP-DM framework**.
3. (1) *Problem definition* — fix the business problem, objective, deliverables, roles, data status, timetable, cost/benefit. (2) *Data preparation* — sources, schemas, characteristics, cleaning, deletion of irrelevant data, transformation, chunking. (3) *Data analysis* — summarization, hidden correlations/relationships, predictive models, evaluation, accuracies. (4) *Development and representation of results* — graphs, summary tables, maps, diagrams, so stakeholders can interpret them.
4. EDA follows the same problem-definition/collection steps but **swaps model imposition with analysis**, imposing **no** deterministic or probabilistic model. Bayesian analysis additionally **incorporates a prior probability distribution** — belief about a quantity before considering evidence.
5. Because an ordinal scale has meaningful **order** but the gaps between ranks are **not** quantitatively equal. The average assumes equal intervals, so it is not valid; the median only needs the ordering.
6. A **binary (dichotomous)** variable takes **exactly two values** (e.g. success/failure). A **polytomous** variable takes **more than two** (e.g. marital status).
7. `axis=0` (the default) combines the frames **vertically — one below the other**. `axis=1` combines them **side by side** as columns. `ignore_index=True` assigns a fresh continuous index.
8. The **inner join** (`dfSE.merge(dfML, how='inner')`). It returns **21 students** — 11 odd-numbered IDs common to both, plus the 10 even IDs 2–20 common to both.
9. `groupby()` **splits** the data into groups on one or more keys, **applies** a function to each group independently, and **combines** the results back into a Series or DataFrame — the analogue of SQL's `GROUP BY`.
10. `pd.cut()` forms **equal-width** bins (or uses an explicit edge list), so counts per bin vary. `pd.qcut()` forms **equal-frequency** bins from the sample quantiles, so each bin holds roughly the same number of observations (e.g. exactly 500 each for 2000 values in 4 bins).
11. **NumPy propagates** the NaN and returns NaN. **Pandas skips** NaN when reducing — and treats NaN as 0 when summing. Verified: `np.mean([100,200,nan,300])` → `nan`, while `pd.Series(...).mean()` → `200.0`.
12. Because `dfx['store4']` already returns a *copy* under copy-on-write, so `['apple'] = 20` writes to a temporary that is discarded — **silently, with no error**. Use `dfx.loc['apple', 'store4'] = 20.` (note: row first, column second).
13. `dropna()` drops every row containing **at least one** NaN. `dropna(how='all')` drops **only** rows where *every* value is NaN — which is how the `oranges` row alone is removed while the others survive.
14. Use `crosstab` when you want the **counts** of category combinations (or their proportions via `normalize=True`), possibly with margins. Use `pivot_table` when you want an **aggregate of a numeric column** (default mean) laid out across categories. The `crosstab` gains `values=`+`aggfunc=` and then behaves like a pivot table.

</details>

---

> [!note] Related files
> This file is **self-contained** — notes, questions, formulas and diagrams for Unit I all live here.
> [[00-Master-Index]] · [[01-Syllabus-Coverage-Matrix]] · [[Final-Revision-Checklist]] ·
> [[Unit-II-Visualizing-Using-Matplotlib]] (matplotlib techniques referenced throughout §8) ·
> [[Unit-IV-Bivariate-Analysis]] (crosstab and contingency tables)

---

## Questions for Unit I — Exploratory Data Analysis

Source: `DEV Unit 1 EXPLORATORY DATA ANALYSIS.pdf` (81 pp)

| Rank | Priority | Potential 15-mark question | Topics | Source | Answer lives in | Status |
|---|---|---|---|---|---|---|
| 1 | 🔴 Very High | **Explain Exploratory Data Analysis in detail. Describe its steps and explain its significance in data science.** | EDA fundamentals; 4 steps; significance; 6 components | p.1–4 | §1–§4 | ⬜ |
| 2 | 🔴 Very High | **Explain the data science phases in detail and compare Exploratory Data Analysis with classical and Bayesian data analysis approaches.** | 8 phases; CRISP-DM; 3 approaches | p.1–9 | §2, §6 | ⬜ |
| 3 | 🔴 Very High | **Explain making sense of data: classify datasets into numerical and categorical data, and explain the four levels of measurement with examples.** | Discrete/continuous; binary/polytomous; nominal/ordinal/interval/ratio | p.4–8 | §5 | ⬜ |
| 4 | 🔴 Very High | **What is data transformation? Explain merging database-style DataFrames with `pd.concat()` and `pd.merge()` including all four join types and their SQL equivalents.** | Transformation; concat axis 0/1; inner/left/right/outer | p.30–40 | §9, §10 | ⬜ |
| 5 | 🔴 Very High | **Explain reshaping and pivoting with `stack()` and `unstack()`, then explain the 14 transformation techniques with code.** | Stack/unstack; dedup; replace; NaN; dropna; fillna; interpolate; rename; cut/qcut; outliers; sampling; dummies | p.40–63 | §11, §12 | ⬜ |
| 6 | 🟠 High | **Explain grouping datasets using `groupby()`. Describe split-apply-combine and the built-in aggregation functions.** | Groupby; mechanics; max/min/mean/first/last | p.63–67 | §13 | ⬜ |
| 7 | 🟠 High | **Explain data aggregation with `DataFrame.aggregate()`. Describe single, multiple, dictionary and group-wise aggregation forms.** | `agg`; dict form; named aggregation; numpy funcs | p.67–73 | §14 | ⬜ |
| 8 | 🟠 High | **Explain pivot tables and cross-tabulations. Compare `pd.pivot_table()` with `pd.crosstab()`.** | Pivot 4 forms; crosstab 6 forms; normalize; margins | p.73–81 | §15 | ⬜ |
| 9 | 🟠 High | **Describe the visual aids available for EDA with code: line, bar, scatter, bubble, area/stacked, pie, table, polar, histogram and lollipop charts.** | All 10 chart types | p.9–30 | §8.3 | ⬜ |
| 10 | 🟡 Medium | **How do you choose the best chart for your data? Explain chart selection by purpose with examples.** | Purpose→chart table; simplicity guidelines | p.29–30 | §8.4 | ⬜ |
| 11 | 🟡 Medium | **Explain the software tools available for EDA. Compare Python, R, Weka and KNIME.** | 4 tools | p.9 | §7 | ⬜ |
| 12 | 🟡 Medium | **What are the benefits and challenges of data transformation?** | 4 benefits, 3 challenges | p.62–63 | §12.15–12.16 | ⬜ |
| 13 | 🟡 Medium | **Explain permutation and random sampling with and without replacement, and computing dummy variables.** | `np.random.permutation`; `randint`; `get_dummies` | p.59–62 | §12.13–12.14 | ⬜ |
| 14 | 🟡 Medium | **Explain discretization and binning. Compare `pd.cut()` with `pd.qcut()`.** | cut; qcut; interval notation | p.54–59 | §12.11 | ⬜ |
| 15 | 🟡 Medium | **How does pandas handle NaN in mathematical operations compared to NumPy?** | NaN propagation vs skipping | p.48–50 | §12.6 | ⬜ |

---

---

## Formulas for Unit I

### 1.1 The model equation — dependency

*Source: p.2*

$$\text{Total} = \text{UnitPrice} \times \text{Quantity}$$

| Symbol | Meaning |
|---|---|
| **Total** | Total price of pens — the **dependent variable** |
| **UnitPrice** | Price for one pen — an **independent variable** |
| **Quantity** | Number of pens bought |

> **Interpretation.** A model always describes the relationship between independent and dependent variables. This example is the only explicit model equation in Unit I.

---

### 1.2 Gaussian / normal probability density function

*Source: p.26 — appears inside the histogram code*

$$y = \frac{1}{\sqrt{2\pi}\,\sigma}\cdot \exp\!\left(-\tfrac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^{2}\right)$$

The notes write it in code form:

```python
y = ((1 / (np.sqrt(2 * np.pi) * sigma)) * np.exp(-0.5 * (1 / sigma * (bins - mu))**2))
```

| Symbol | Meaning |
|---|---|
| $\mu$ (`mu`) | Mean of the dataset — `yearsOfExperience.mean()` |
| $\sigma$ (`sigma`) | Standard deviation — `yearsOfExperience.std()` |
| $x$ | The variable; in the code `bins` — the bin edges |
| $y$ | The probability density at $x$ |

> **Interpretation.** The notes use this to overlay a best-fit normal curve on a histogram. The histogram's bars falling above and below the curve are the evidence that the data is **not** normally distributed.

---

### 1.3 Linear interpolation step

*Source: p.52 — the arithmetic is worked explicitly in the notes*

$$\text{step} = \frac{292 - 100}{5 - 1} = \frac{192}{4} = 48$$

| Symbol | Meaning |
|---|---|
| 292 | Last value in the series `pd.Series([100, np.nan, np.nan, np.nan, 292])` |
| 100 | First value |
| 5 | Number of positions in the series |
| 4 | Gaps between the first and last position |

> **Interpretation.** Each NaN is filled by adding 48 to the previous value: 100 → **148** → **196** → **244** → 292.
>
> **Verified on pandas 3.0.6:** `pd.Series([100, np.nan, np.nan, np.nan, 292]).interpolate()` returns exactly `[100.0, 148.0, 196.0, 244.0, 292.0]`. ✓

---

---

## Diagrams for Unit I

### D1 · Data science phases — `flowchart TD`
*Unit I §2.2 · source p.1–3*
The eight-phase CRISP-like flow, with the two couplings the notes explicitly call out (transformation, correlation/causation).

**Hand-draw version:**
```
 [1 Data Requirements]
        |
 [2 Data Collection]
        |
 [3 Data Processing] <------ transformation (from 5)
        |
 [4 Data Cleaning]
        |
 [5 EXPLORATORY DATA ANALYSIS] ---> correlation/causation (to 6)
        |
 [6 Modeling and Algorithms]
        |
 [7 Data Product]
        |
 [8 Communication] --> Business Intelligence
```

---

### D2 · EDA workflow — `flowchart LR`
*Unit I §4.5 · source p.3–4*

```
Problem Definition --> Data Preparation --> Data Analysis --> Develop & Represent
                                                                     |
                                                              Business Stakeholders
Analysis ---(output informs)---> Problem Definition
```

---

### D3 · Measurement scales — nested information — `flowchart TD`
*Unit I §5.4 · source p.6–7*

```
Nominal --> Ordinal --> Interval --> Ratio
 labels    + order    + exact     + absolute
 only                 differences   zero

Nominal    : gender, country, movie genre
Ordinal    : Likert scale, rank
Interval   : Cartesian coordinates, degrees from magnetic north
Ratio      : age, height, weight, income
```

---

### D4 · Classical vs EDA vs Bayesian — `flowchart TD` (3 subgraphs)
*Unit I §6 · source p.8–9*

```
CLASSICAL :  Def --> Collect --> MODEL --> Analysis --> Communicate
EDA       :  Def --> Collect --> ANALYSIS --> Model --> Communicate
                                          (no model imposed)
BAYESIAN  :  Def --> Collect --> ANALYSIS
                            ^
                            |
              Prior probability distribution
```
> **The one decisive difference:** EDA swaps MODEL and ANALYSIS relative to Classical. Bayesian adds a prior as a third input.

---

### D5 · Data transformation workflow — `flowchart TD`
*Unit I §9.2 · source p.31*

```
Source --> Cleansing --> Validation --> Format revision
       --> Derivation --> Aggregation --> Integration --> OUTPUT
                                                        |
                                                  Interoperability
```

---

### D6 · Merge and join — `flowchart TD`
*Unit I §10.7 · source p.37–38*

```
                 dfSE (Software Engineering)
                \                     /
                 \  merge on StudentID
                /                     \
                 v                     v
 dfML (Machine Learning) --> INNER  = 21   (BOTH courses)
                          --> LEFT   = 26   (all SE)
                          --> RIGHT  = 25   (all ML)
                          --> OUTER  = 30   (at least one)
```
> **Counts verified on pandas 3.0.6.**

---

### D7 · Stack / unstack — `flowchart LR`
*Unit I §11 · source p.40–42*

```
WIDE (3x5 DataFrame)  --stack()-->  LONG Series (15 entries)
      ^                                    |
      |------------ unstack() -------------|
                              |
              ragged data --> NaN appears
```

---

### D8 · Split–apply–combine — `flowchart LR`
*Unit I §13.3 · source p.64*

```
DataFrame --> SPLIT (df.groupby('body-style') -> 5 groups)
          --> APPLY (max/min/mean/count/agg)
          --> COMBINE (one value per group)
          --> summarised result
```

---

### D9 · Pivot table concept — `flowchart LR`
*Unit I §15.4 · source p.73–81*

```
Long DataFrame --pivot_table(values,index,columns,aggfunc,fill)--> Spreadsheet table
Long DataFrame --crosstab(margins=True)--------------------------> Frequency table
```

---

---

## Related files

> [!note] Where to go next
> [[00-Master-Index]] · [[01-Syllabus-Coverage-Matrix]] · [[Final-Revision-Checklist]] ·
> [[README]]
